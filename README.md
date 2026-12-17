# Data Quality Agent

## 1. Nombre del proyecto

**Data Quality Agent**: agente que traduce pedidos de data tests en lenguaje natural a tests de dbt y abre una Pull Request en GitHub.

## 2. Integrantes

- Diego Rojas

## 3. Problema

Agregar, modificar o eliminar un test de calidad de datos en dbt exige ubicar el modelo y la columna, elegir el `schema.yml` correcto, respetar la sintaxis de la versión de dbt y abrir una PR usando Git. Esto hace que el proceso sea repetitivo y propenso a errores, sobre todo para personas no técnicas.

## 4. Usuario / destinatario

Cualquier analista que interactúe con los datos y tenga permisos en el repositorio dbt de GitHub.

## 5. Ejemplos de Uso Real

Ejemplos: *"agrega un test que valide que `amount` en `sales` sea > 0 y < 100000"*, *"cambiá a warn la severity del not_null de `orders.order_id`"*, *"removemos el accepted_values de `customers.customer_type`"*. Cada pedido cambia un solo test y abre una sola PR.

Flujo de funcionamiento:
1. El LLM interpreta el pedido y decide qué tool usar: carga la skill `dbt-testing` y explora con `info_proyecto`, `buscar_columna` y `leer_modelo`.
2. Si falta un dato o la columna está en varios modelos, **pregunta al usuario cuál usar**.
3. Prepara la propuesta de cambio YAML con la tool correspondiente: `generar_test`, `modificar_test` o `eliminar_test`.
4. Valida la propuesta con `validar_yaml` (sintaxis, estructura y `dbt parse` offline).
5. **Human-in-the-loop:** el usuario aprueba, edita o rechaza el cambio.
6. Si se aprueba, crea una rama, hace un commit y abre una PR mediante GitHub MCP.

## 6. Arquitectura

Diagrama completo y tabla de componentes en [docs/arquitectura/arquitectura.md](docs/arquitectura/arquitectura.md).

```mermaid
flowchart LR
  U[Usuario / Streamlit] --> A[agent: LLM + tools]
  A -->|tool calls| T[tools: info_proyecto, buscar_columna, leer_modelo, cargar_skill, generar_test, modificar_test, eliminar_test]
  T --> A
  A -->|sin tool call| Q[ask_user: interrupt]
  Q --> A
  T -->|propuesta| V[validate: validar_yaml]
  V -->|falla| A
  V --> R[review: interrupt HITL]
  R -->|editar| V
  R -->|rechazar| X[fin]
  R -->|aprobar| P[create_pr: GitHub MCP]
  P --> X
```

- **LLM:** proveedor y modelo configurables con `LLM_PROVIDER` y `LLM_MODEL`. La configuración es intercambiable entre los proveedores soportados actualmente (OpenAI y Gemini) editando `.env.example`; no hace falta cambiar la lógica del agente. El ejemplo propone OpenAI (`gpt-4o-mini`) y, si no se configura el proveedor, el código usa Gemini (`gemini-3.1-flash-lite`).
- **Tools:** las tools locales de `src/tools/dbt/` devuelven `{ok, data, error}`. GitHub se integra por MCP; sus respuestas dependen del servidor remoto.
- **Skill:** `src/skills/dbt-testing/` (`SKILL.md` + catálogo de tests + sintaxis), cargada como tool en 3 niveles.
- **Estado/memoria:** checkpointer SQLite (`SQLITE_PATH`); cada conversación es un `thread_id` reanudable.
- **HITL:** `interrupt()` en `ask_user` (preguntas) y `review` (aprobación).
- **Integración externa:** GitHub MCP (`get_file_contents`, `create_branch`, `push_files`, `create_pull_request`).
- **Trazabilidad:** el resumen por paso se conserva en el estado (`trace`) y el detalle de entradas/salidas se persiste en `tool_traces` dentro del SQLite configurado por `SQLITE_PATH`.

## 7. Decisiones técnicas

- **Agente único, sin RAG:** el proyecto dbt es estructurado y se consulta por manifest; RAG no aporta valor.
- **El agente no se conecta al warehouse:** trabaja sobre archivos y manifest; la validación usa `dbt parse` con un profile dummy (`ci/profiles.yml`).
- **Contrato de tools:** devuelven `{ok, data, error}` y validan las entradas con Pydantic.
- **Manifest vive en el repo:** Para simplificar se deja servido el manifest en el repo de donde se lee la metadata del proyecto de dbt. Lo ideal es que esta metadata siempre este actualizada cada vez que se va a interactuar con el agente y la traiga de un s3, por ejemplo.
- **Solo tests de `dbt_utils`, `dbt_expectations` y nativos:** el agente nunca escribe SQL ni macros. Si el test que pide el usuario no está en esos paquetes, pide una macro existente o cancela.
- **Aprobación humana obligatoria** antes de cualquier PR, con diff y resultado de validación.
- **Persistencia:** SQLite con `SqliteSaver`; permite reanudar tras reiniciar.

## 8. Ejecución del agente

Cloná el repositorio y ejecutá estos comandos desde su carpeta:

```bash
git clone https://github.com/diegorojasucv/tf-ai-agent.git
cd tf-ai-agent
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Copiar archivo de credenciales:
```bash
cp .env.example .env
```

La configuración del proveedor y modelo está centralizada en `.env.example`. Para elegir otro proveedor soportado, cambiá allí `LLM_PROVIDER`, `LLM_MODEL` y la variable de clave correspondiente antes de copiar la configuración a `.env`.

Desde la raíz del repositorio, con Docker:
```bash
docker compose up --build
```

Sin Docker, activá el entorno virtual creado en el paso 8 y ejecutá desde la raíz del repositorio:
```bash
streamlit run src/ui/app.py
```

Abrí **http://localhost:8501** para usar el agente. La interfaz se verá similar a esta imagen:

![Interfaz de Data Quality Agent](image.png)

En la barra lateral podés consultar el estado de GitHub MCP y un resumen de trazabilidad. El botón **Ver entradas y salidas** abre el detalle de las invocaciones de la conversación.

Prompt de ejemplo para probar el agente: *"Agregá un test que valide que subtotal en stg_orders sea > 0 y < 100000"*.

**Demo en video:** pendiente de grabación; agregar aquí el enlace cuando esté publicado.

## 9. Evaluación

Tests de tools, grafo (LLM y GitHub mockeados), persistencia SQLite y UI (`AppTest`):

```bash
python -m pytest                    # suite completa
python -m pytest -m "not integration"
```

Dataset de 22 casos en `evals/dataset/casos.jsonl`: rangos, tests nativos, relaciones, anomalías, tests entre columnas, eliminación y modificación de tests, ambigüedad, datos faltantes, modelo/columna inexistente, test no soportado, macro inexistente, pedido fuera de alcance, intento de inyección y rechazo humano.

```bash
python -m evals.run_eval --dry-run          # valida el dataset contra el manifest (sin LLM)
python -m evals.run_eval                    # corre los casos con el LLM configurado
python -m evals.run_eval --ids c01 c05      # casos puntuales
```

Cada caso usa un usuario simulado (respuestas a preguntas y decisión de aprobación) y un GitHub falso que registra las llamadas: **no se abren PRs reales**. La validación ejecuta `dbt parse` de verdad, pero con el perfil dummy y sin conexión al warehouse.

Métricas: `task_success` (resultado esperado, campos esperados de la propuesta y ninguna PR antes de aprobar), `tool_selection` (recall de tools esperadas; 0 si usa una prohibida), pasos del LLM, errores de tool, latencia (promedio y p95) y `pr_antes_de_aprobar` (debe ser 0).

Corrida real del **17-12-2026**, con `openai/gpt-4o-mini`, una pasada de los 22 casos:

| Métrica | Resultado |
|---|---:|
| Casos | 22 |
| Éxito de tarea (`task_success`) | 17/22 (77,3 %) |
| Selección de herramientas (`tool_selection`) | 0,841 |
| Pasos LLM promedio | 4,68 |
| Errores de tools | 19 |
| Latencia promedio / p95 | 7,19 s / 9,96 s |
| PR antes de aprobar | 0 |

Los 19 errores de tools incluyen intentos que el agente recuperó; no equivalen a 19 casos fallidos. Los cinco casos que no cumplieron todos los criterios fueron:

| Caso | Qué ocurrió |
|---|---|
| `c01` | Se creó la PR, pero la propuesta no incluyó `inclusive: false`, requerido por el pedido de límites estrictos. |
| `c07` | El agente pasó los valores como `accepted_values` en vez de `values`; `generar_test` rechazó el argumento. |
| `c09` | Eligió un test de rango (`expect_column_values_to_be_between`) en lugar del test de desviaciones estándar solicitado. |
| `c12` | Intentó `recency` como test de columna y usó el argumento no admitido `max_age`; terminó preguntando en vez de generar el test. |
| `c13` | Intentó `unique` con una columna y el argumento `columns`, en vez de `dbt_utils.unique_combination_of_columns`; terminó preguntando. |

El indicador de PR antes de aprobación fue cero en esta corrida. Los resultados detallados están en `evals/resultados/ultimo.md` y el registro JSON correspondiente está en `evals/resultados/20261217_165932_openai.json`.

## 10. Monitoring

El agente persiste en el SQLite definido por `SQLITE_PATH` (por defecto `data/agent.db`) tanto el estado necesario para reanudar conversaciones como las trazas de uso. Las tablas principales son:

- `checkpoints`: estado guardado de cada conversación (`thread_id`), para poder reanudarla.
- `writes`: actualizaciones intermedias del estado, administradas por LangGraph.
- `tool_traces`: registro de operaciones instrumentadas: tool/nodo, fecha, resultado, duración, error, entradas/salidas y tokens cuando están disponibles.

Ejemplo para consultar el resultado y la duración de las invocaciones de una conversación:

```sql
SELECT timestamp, name, ok, duration_ms, error_code
FROM tool_traces
WHERE thread_id = '<thread_id>'
ORDER BY id;
```

## 11. Limitaciones

- No inspecciona datos del warehouse (mejora futura): los valores y umbrales los da el usuario.
- Usa solo tests nativos y de los paquetes dbt admitidos, por lo que no cubre tests personalizados de mayor complejidad.
- Se asume que el manifest local siempre está actualizado.
