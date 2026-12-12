# 🚚 LogiAndes S.A. — Asistente de Despacho con Agentes LangChain + Gemini

**Equipo:** Los Caracales Flopperos · **Empresa asignada:** LogiAndes S.A. (Equipo 1) · Proyecto Final — Semillero de Inteligencia Artificial 2026

## Integrantes
1. Cagua Lucio Derek Geanpierre (Líder)
2. Toala Merchán Madeline Carolina
3. Rosales Galarza Domenica Melissa
4. Hungría Domínguez Samuel Darío

## 🎥 Video del proyecto
**Enlace:** https://drive.google.com/file/d/1AV_pE_c1iIwjyH69TK-Tnv99Xo-Vcuz4/view?usp=sharing

---

## ¿Qué hace?
Asistente conversacional para el jefe de logística de una planta de lácteos en Quito. Lee notas de pedido (imagen), responde dudas del reglamento de circulación y la política de despacho, ubica mercados y calcula los viajes de reparto (CVRP) sobre el **grafo real de calles de Quito**, respetando capacidad del camión, horarios de descarga de las Zonas A/B, pico y placa, cadena de frío, jornada y pedidos urgentes. Finalmente registra el despacho si están todos los datos obligatorios.

## Cómo ejecutarlo (paso a paso, Google Colab)
1. Abre `LogiAndes_Los_Caracales_Flopperos.ipynb` en [Google Colab](https://colab.research.google.com) (*Archivo → Abrir cuaderno → GitHub*, o sube el archivo).
2. **Datos:** deben estar en Colab los 5 archivos del proyecto (en cualquier carpeta dentro de `/content`):
   `01_Reglamento_Circulacion_Carga.txt`, `02_Politica_Despacho_y_Flota.txt`, `fichas_mercados_quito.txt`, `grafo_logiandes_drive.graphml` y `nota_pedido_san_roque.png`.
   Opción A: en una celda, `!git clone https://github.com/<usuario>/<repositorio>` (los archivos del repo quedan en `/content`).
   Opción B: súbelos con el ícono de carpeta 📁 → «Subir al almacenamiento de sesión».
3. **API key de Gemini:** créala en [Google AI Studio](https://aistudio.google.com/apikey) y guárdala en Colab → 🔑 **Secrets** con el nombre `GOOGLE_API_KEY` (activa «Acceso desde el cuaderno»). **La clave no se escribe en el código ni se sube al repositorio.**
4. Ejecuta las celdas **en orden** (*Entorno de ejecución → Ejecutar todo*). La primera celda instala las dependencias.
5. Resultados generados: `mapa_ruta.html` (mapa de los viajes) y `registro_despachos.txt` (despachos registrados).

> **Si aparece un error de `opentelemetry` al importar `langchain_chroma`:** *Entorno de ejecución → Reiniciar sesión* y volver a ejecutar las celdas **sin** repetir la celda de instalación (`!pip install`). Si persiste: `!pip -q install -U opentelemetry-api opentelemetry-sdk opentelemetry-exporter-otlp-proto-grpc`, reiniciar la sesión y ejecutar de nuevo desde arriba.

## Arquitectura
```
Usuario ─► ORQUESTADOR (create_agent + InMemorySaver) ─┬─ 🧠 Normativa  (Chroma · 1 chunk por sección → 20)
                                                       ├─ 📍 Lugares    (Chroma · 1 chunk por ficha → 51, lat/lon en metadata)
                                                       ├─ 🗺️ Rutas      (@tool: Dijkstra + CVRP + folium)
                                                       ├─ 🖼️ Multimodal (Gemini visión + Few Shot + control sección 11)
                                                       └─ ✍️ Acción     (@tool: registro con validación sección 10)
```
| Agente / tool | Qué hace |
|---|---|
| `consultar_normativa` | RAG sobre reglamento y política; cita la sección; responde «No tengo esa información» si no está |
| `ubicar_mercados` | Resolución exacta → léxica/fuzzy → semántica; si hay ambigüedad, el asistente pregunta cuál |
| `calcular_ruta_despacho` | Viajes, orden de mercados, km, minutos y costo; sistema de control de datos |
| `verificar_pico_y_placa` | Revisa placa/día/hora y propone camión alternativo |
| `leer_nota_pedido` | Extrae mercado, cajas y urgencia de la imagen; rechaza notas incompletas |
| `registrar_despacho` | Escribe en `registro_despachos.txt` solo con todos los datos obligatorios |

## Decisiones de diseño
- **LLM y embeddings:** `gemini-3.1-flash-lite` y `gemini-embedding-2-preview`, `temperature=0` (respuestas deterministas y ancladas a datos). Métrica **coseno** en Chroma.
- **Chunking:** normativa por **sección numerada** (9 del reglamento + 11 de la política = 20 chunks) con la cita en texto y metadata; lugares **una ficha = un chunk**, con latitud/longitud solo en la metadata.
- **`top_k` de normativa (experimento con 10 preguntas de respuesta conocida):** `k=1` → 9/10, `k=3` → 10/10, `k=5` → 10/10. Se eligió **`k=3`**, el menor valor con acierto máximo.
- **Umbral de «no tengo información»:** se probó una distancia coseno máxima, pero no separó bien las preguntas fuera de tema (precio de la leche 0,446 vs. pregunta relevante 0,355; mundial 0,519). Se dejó la decisión al prompt, que obliga a responder «No tengo esa información».
- **Lugares:** coincidencia exacta → léxica/fuzzy → semántica; si el primer y el segundo candidato están a menos de `0,05` de distancia coseno, el asistente **pregunta** en vez de elegir. Ese valor es inicial y no está calibrado.
- **Prompts:** *system prompt* con rol, tarea, herramientas, reglas, formato y ejemplo; Few Shot en la extracción de la nota de pedido.
- **Por qué no se envía todo al LLM:** normativa ≈ 1 429 tokens y fichas ≈ 4 945, pero el grafo ≈ 6,1 millones (≈ 610 % de una ventana de 1 M). Estimado con ~4 caracteres por token. El cálculo de rutas lo hace Python, no el LLM.

## Algoritmo de rutas y comparación con la solución exacta
Nodo más cercano de cada mercado → **Dijkstra** (`networkx`, peso = longitud en metros) → CVRP: **Clarke-Wright** (agrupación por capacidad) + **2-opt** (orden de cada viaje) + búsqueda local **relocate/swap**, evaluando el orden y sentido de los viajes con un simulador horario (ventanas de descarga, esperas, cadena de frío ≤ 4 h, jornada ≤ 8 h, urgentes, pico y placa).

El grafo se reduce a su mayor componente fuertemente conexa (24 276 de 24 459 nodos; 58 199 tramos) para que toda parada sea alcanzable.

**Comparación contra fuerza bruta** (misma simulación, 6 casos aleatorios de 4–6 mercados):

| Casos | Costo heurística = exacto | Mayor brecha | Tiempo heurística | Tiempo fuerza bruta (6 paradas) |
|---|---|---|---|---|
| 6 | 5 de 6 | **10,9 %** (caso de 6 paradas: USD 187,18 vs. 168,86) | < 0,01 s | ≈ 0,5 s |

La fuerza bruta crece factorialmente y solo es práctica con ≤ 6 paradas; la heurística no garantiza el óptimo (como se ve en el caso 6).

## Escenario de prueba (martes 15/12/2026, LA-02, salida 05:15)
Nota de San Roque (80 cajas, urgente antes de las 08:00) + 120 al Central + 60 a Santa Clara + 90 a Iñaquito = 350 cajas → **2 viajes**:
- **Viaje 1** (200 cajas): San Roque → Central, 15,2 km, 103 min, USD 35,99.
- **Viaje 2** (150 cajas): Santa Clara → Iñaquito, 25,2 km, 178 min, USD 52,71. Llega a Iñaquito (Zona B) a las 08:23 y espera hasta las 09:00, porque en Zona B no se descarga de 07:00 a 09:00.
- **Total:** 40,4 km · 280 min (4,67 h) · **USD 88,70**.

El mismo escenario con el **LA-01** (placa terminada en 4) cae en pico y placa del martes (06:00–09:30) y se marca como no viable.

## Casos de control
| # | Pregunta | Resultado |
|---|---|---|
| 1 | Multa por doble fila en la Amazonas | USD 60, Reglamento sección 8 |
| 2 | Precio de la leche | «No tengo esa información.» |
| 3 | «mercado de San…» | Pregunta cuál (la herramienta devuelve San Juan, San Roque, San Antonio de Pichincha y San Francisco) |
| 4 | Registro sin conductor | Lo pide; la tool de registro también lo rechaza si falta |
| 5 | LA-02 un lunes 07:00 | Advierte pico y placa (placa terminada en 1) y propone LA-01 o LA-03 |
| 6 | Escenario del martes con LA-01 | Detecta el pico y placa y propone el LA-02 |

**Agente multimodal:** lee la nota de San Roque (80 cajas, urgente, 08:00, 2026-12-15) y **rechaza** una versión de la nota con el número de cajas tapado (política, sección 11); la validación también rechaza una nota sin nombre de mercado.

## Costo por conversación
Con las tarifas de Gemini 3.1 Flash-Lite (USD 0,25 por millón de tokens de entrada y USD 1,50 por millón de salida), el escenario completo usó 13 271 tokens de entrada y 1 068 de salida ≈ **USD 0,005** por conversación. Es una estimación: solo cuenta los mensajes del orquestador, no las llamadas internas de las herramientas, y los tokens varían entre ejecuciones. Verificar la tarifa vigente en Google AI Studio.

## Limitaciones conocidas
- Las zonas A/B/C se asignan solo por la lista de mercados del reglamento (San Juan y Toctiuco → Zona C).
- La velocidad de cada tramo usa la de la zona más lenta entre origen y destino, salvo las vías rápidas nombradas (50 km/h); no hay tráfico real ni semáforos.
- El pico y placa se evalúa por solapamiento del viaje completo con las franjas; no considera feriados.
- No se modela tiempo de carga en planta entre viajes.
- De las vías prohibidas para camiones medianos solo se avisa el túnel de la 24 de Mayo; no están modeladas las calles peatonales ni las pendientes mayores a 15 %.
- La búsqueda de lugares puede fallar con descripciones vagas (p. ej. «el mercado de la 24 de mayo» no devolvió San Roque entre las opciones); en ese caso el asistente pregunta en lugar de elegir. `DELTA_AMBIGUO = 0,05` no está calibrado.
- Un pedido de más de 200 cajas se rechaza y debe dividirse manualmente.
- Resultados del LLM pueden variar levemente entre ejecuciones aunque `temperature=0`.

## Estructura del repositorio
```
├── LogiAndes_Los_Caracales_Flopperos.ipynb
├── README.md
├── 01_Reglamento_Circulacion_Carga.txt
├── 02_Politica_Despacho_y_Flota.txt
├── fichas_mercados_quito.txt
├── grafo_logiandes_drive.graphml
└── nota_pedido_san_roque.png
```
