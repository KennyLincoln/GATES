# Gate 2: servicio RAG modular de WATERisLIFE

Asistente que responde preguntas sobre la ONG **WATERisLIFE** (agua segura, saneamiento e higiene) usando solo su corpus autorizado. Cada respuesta cita su fuente, cada etapa queda registrada en JSON con un `trace_id` y las consultas delicadas pasan por una persona antes de entregarse.

Es la entrega del Gate 2 (Módulo 2) de la Especialización en Desarrollo con IA Generativa (Accenture y Skillnest). Esta carpeta reúne solo lo necesario para instalar, indexar y consultar el servicio de punta a punta. El desarrollo completo, bloque por bloque, está en https://github.com/KennyLincoln/ProyectoIA.

## Cómo funciona

```
pregunta -> sanitizar_entrada (anti prompt injection; si es ataque, se bloquea sin gastar tokens)
         -> recuperar_contexto (Chroma persistido, k=3, filtro de fragmentos sospechosos)
         -> generar_respuesta (Gemini gemini-3.5-flash-lite + prompt versionado v2, cita [docXX.md])
         -> evaluar_supervision (¿donación corporativa, convenio, datos bancarios o sin contexto?)
         -> supervision_humana (LangGraph interrupt(); se reanuda con Command(resume=True/False))
         -> registrar_telemetria (tokens, costo, latencia y estado, con el mismo trace_id)
```

| Pieza de la rúbrica | Dónde está |
|---|---|
| Índice persistido y actualización incremental (Bloques 24 y 25) | `src/indexar_corpus.py` (`actualizar_indice`) |
| Recuperación con citas (Bloque 26) | `src/recuperacion.py` |
| Precisión, exhaustividad y F1 con el corpus propio (Bloque 27) | `src/evaluar_recuperacion.py`, `docs/resultados_evaluacion_recuperacion.json` |
| Costo y latencia, con corridas reales (Bloque 28) | `src/registro_rag.py`, `registros_latencia_costo.jsonl` |
| Dataset para PEFT y decisión RAG / fine-tuning / PEFT (Bloques 29 y 30) | `src/dataset_tuning.py`, `decision_personalizacion_modelo.md` |
| Logs JSON con `trace_id` y filtro de inyección (Bloque 31) | `src/logger.py`, `src/seguridad.py`, `logs_sistema.jsonl` |
| Versiones de prompt, matriz de riesgos y supervisión humana (Bloque 32) | `src/prompts/__init__.py`, `matriz_riesgos_ia.md`, `src/gobernanza.py` |
| Orquestación con LangGraph (`interrupt()`, `Command`, `InMemorySaver`) | `src/orquestador_gate2.py` |
| Punto de entrada único | `servicio_rag.py` |
| Los 4 criterios no compensables | `tests/test_gate2.py` |
| Checklist con la evidencia de cada dimensión | `docs/checklist_gate2_waterislife.md` |

## Requisitos

- **Python 3.12 o superior** (probado con 3.13 y 3.14). Con 3.10 o 3.11 la instalación falla, porque `numpy` 2.5.4 exige 3.12. Revisa tu versión con `py --version`.
- Git, para clonar el repositorio.
- Una API key de Gemini para el modo real (opcional). Sin clave, el servicio corre en **modo simulado**: embeddings y modelo falsos, sin llamadas a la API, y lo avisa en pantalla. Las pruebas y la autoevaluación nunca usan la API.

## Paso a paso (Windows PowerShell)

En macOS o Linux usa `python3`, `source venv/bin/activate` y `cp` en vez de `Copy-Item`.

0. **Clonar el repositorio y entrar en esta carpeta.** Todos los comandos siguientes se ejecutan dentro de `Gate2`:

```powershell
git clone https://github.com/KennyLincoln/GATES.git
cd GATES\Gate2
```

1. **Crear y activar el entorno virtual e instalar dependencias** (tarda unos minutos la primera vez):

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Si PowerShell dice que la ejecución de scripts está deshabilitada, corre `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` (solo afecta a esa terminal) y vuelve a activar. Al activarse verás `(venv)` al inicio de la línea.

2. **Configurar la clave:** copia la plantilla y escribe tu clave en `.env`. Ese archivo nunca se sube a GitHub.

```powershell
Copy-Item .env.example .env
notepad .env
```

Si no tienes clave, deja `GEMINI_API_KEY=` vacío y salta a la sección **Probar sin API key** más abajo.

3. **Indexar el corpus** (`data/waterislife_corpus/`): la primera vez crea `vectorstore/`. Las siguientes solo calculan embeddings de lo que cambió (`indice_reutilizado` si nada cambió).

```powershell
python src/indexar_corpus.py
```

El corpus del repositorio trae 5 documentos `.md` y los 3 reportes anuales en PDF: son unos 415 fragmentos. Para no superar el límite de la capa gratuita de Gemini, se indexan en lotes de 50 con una pausa de 65 segundos entre lotes, así que la primera vez tarda **unos 9 minutos** (verás `Lote 1 indexado (50/415)`, etc.). Las siguientes veces es casi inmediato, porque solo se indexa lo que cambió. Si Gemini responde `429`, el script reintenta solo con espera creciente; si aun así se detiene, vuelve a correr el mismo comando.

4. **Revisar el entorno** (paquetes, clave sin mostrarla e índice):

```powershell
python verificar_entorno.py
```

Debe terminar con `Entorno listo para la corrida final`.

5. **Correr el servicio de punta a punta:**

```powershell
python servicio_rag.py
python servicio_rag.py "¿En qué países trabaja WATERisLIFE?"
python servicio_rag.py --simulado
```

Primero responde una consulta estándar: la respuesta trae su cita `[docXX.md]`, la lista `fuentes` (con título y url) y la `auditoria` con cada evento. Después prueba una consulta de donación corporativa: el grafo se pausa y pide aprobación (`s` o `n`). Con `s` se entrega la respuesta; con `n` queda `pendiente_revision` y deriva a una persona. Sin consola interactiva no se aprueba nada (valor seguro). `--aprobar` o `--rechazar` deciden sin preguntar. Termina con `Proceso terminado sin errores.`

6. **Pruebas y autoevaluación** (no usan la API):

```powershell
python -m pytest -v
python -m pytest tests/test_gate2.py -v
python autoevaluacion_gate2.py
```

Resultado esperado: `95 passed, 2 skipped` si aún no existe `vectorstore/` (las 2 pruebas omitidas necesitan el índice real), y `97 passed` después del paso 3. La autoevaluación termina con `Listo para entregar.`

`tests/test_gate2.py` comprueba los 4 criterios no compensables: el pipeline corre de punta a punta, cada respuesta cita su fuente, los logs no exponen contenido crudo y la supervisión humana funciona de verdad.

## Probar sin API key

Quien revise el proyecto puede comprobarlo completo sin clave ni costo, después de los pasos 0 y 1:

```powershell
Copy-Item .env.example .env
python verificar_entorno.py
python servicio_rag.py --simulado --aprobar
python -m pytest -q
python autoevaluacion_gate2.py
```

Aquí `verificar_entorno.py` termina con `Pendiente: definir GEMINI_API_KEY...` (es lo esperado sin clave, no es un error del código). El servicio simulado crea su propio índice en `vectorstore_simulado/`, recorre todo el grafo y termina con `Proceso terminado sin errores.` Esto se probó en un clon nuevo sin `.env` ni índice: `81 passed, 2 skipped` y autoevaluación 86,8 (antes de agregar `tests/test_robustez.py`; con esas 14 pruebas son `95 passed, 2 skipped`).

## Resiliencia y salida validada

- **Reintentos:** `buscar_contexto()` (`src/recuperacion.py`) llama a `similarity_search` dentro de `con_reintento`, porque convertir la pregunta en vector usa la API de embeddings. `src/clients/reintentos.py` también reconoce los 429 y 5xx que los embeddings de Gemini entregan solo como texto (`429 RESOURCE_EXHAUSTED`, `503 UNAVAILABLE`). Una clave inválida no se reintenta.
- **Errores registrados:** si algo falla en `ejecutar_consulta()` o `resolver_supervision()` (`src/orquestador_gate2.py`), se escribe un evento `error_capturado` en `logs_sistema.jsonl` con el mismo `trace_id` de la consulta, la etapa, el tipo, la categoría y la acción sugerida, sin la pregunta del usuario. Luego el error se relanza. `servicio_rag.py` lo muestra en una línea (`ERROR (TimeoutError, categoría red): ...`) y termina con código 1.
- **Salida validada con Pydantic:** la respuesta pública pasa por el modelo `RespuestaServicio` (`trace_id`, `thread_id`, `respuesta`, `fuentes`, `estado`, `prompt_version`, `supervision`, `auditoria` y `pendiente`). Un estado inventado o un campo faltante lanzan `ValidationError`.

```powershell
python -m pytest tests/test_robustez.py -v   # 14 pruebas, sin API
```

## Otros comandos útiles

```powershell
python src/evaluar_recuperacion.py      # precision, recall y F1 para k=1, 3 y 5 (usa embeddings reales)
python src/registro_rag.py              # latencia por etapa y costo por consulta (usa Gemini)
python src/prompts/__init__.py          # historial de versiones del prompt y versión activa
python src/gobernanza.py                # qué consultas piden supervisión e indicadores de la matriz
python src/indexar_corpus.py --desde-cero   # reconstruye el índice completo
```

## Agregar documentos al corpus

Guarda archivos `.md`, `.txt` o `.pdf` en `data/waterislife_corpus/` y vuelve a correr `python src/indexar_corpus.py`: solo se indexa lo nuevo. En los `.md` y `.txt`, agrega una línea `Fuente: https://...` con la página oficial, para que la respuesta pueda citar su url.

**Reportes en PDF.** El repositorio incluye los 3 reportes anuales públicos de WATERisLIFE (`2023-impact-report.pdf`, `WATERisLIFE-Annual-Report-2024.pdf` y `WATERisLIFE-Annual-Report-2025.pdf`), descargados de https://waterislife.org/impact/#impact-report. Su título, url, idioma y año vienen de `data/waterislife_corpus/metadatos_extra.json`. El `.gitignore` bloquea cualquier otro PDF de esa carpeta y de todo `data/`. Los Form 990 públicos de 2023 y 2024 se pueden descargar desde https://waterislife.org/financials/ y guardar como `WATERisLIFE-Global-2023-990.pdf` y `WATERisLIFE-Global-2024-990.pdf` para indexarlos en tu copia local, pero no se suben. Usa solo versiones públicas: la copia que entrega el contador de un Form 990 puede traer datos confidenciales de donantes.

## Seguridad

- La clave vive solo en `.env`, excluido por `.gitignore`. `.env.example` no trae claves reales.
- Los logs (`logs_sistema.jsonl`) no guardan el texto de las preguntas ni de los documentos, y ocultan API keys, correos y teléfonos.
- `vectorstore/` no se sube: se regenera con el paso 3.
