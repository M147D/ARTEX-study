# ESTUDIO — ARTEX (red team / blue team)

Notas propias para estudiar ARTEX. **No** es documentación oficial del proyecto
(esa está en `README.md`, `INSTALL.md`, `SECURITY.md` y `docs/`). Este fork es
para aprender; `main` sigue a `upstream` (BaaRai/ARTEX) y las notas viven en la
rama `estudio`.

## Qué es

Plataforma **self-hosted de pentesting autónomo dirigido por LLM**, en Go (un
binario con la UI Next.js embebida) + PostgreSQL. Un *planner* descompone un
objetivo en intents, *workers* ejecutan herramientas reales en contenedores por
tarea, y los resultados se escriben en dos grafos enlazados (activos conocidos ↔
progreso de la exploración). Cada hallazgo queda atado al tráfico HTTP que lo
prueba. Modelo-agnóstico (Anthropic/OpenAI-compatible/Ollama).

## ⚠️ Uso autorizado

Es una herramienta **ofensiva autónoma**. Solo ejecutarla contra sistemas
**propios o con autorización escrita explícita** (laboratorio, CTF, engagement
con alcance). Para *estudiar el código no hace falta ningún objetivo*: leer y
documentar es la mayor parte del valor. Al ejecutar, usar siempre su sandbox y
sus controles de egress; nunca contra terceros ni en barrido masivo.

## Mapa para red team (el motor de ataque)

| Área | Dónde | Qué aprender |
|---|---|---|
| Bucle agente (goal→intent→worker→write-back) | `agent/assembly.go`, `agent/attack_state.go`, `agent/capability*.go`, `agent/budget.go` | Cómo se planifica y avanza un ataque autónomo con presupuesto |
| Recon / OSINT | `agent/bbot_ingest*.go`, `enrich/`, `sourceintel/`, `knowledge/` | Ingesta de BBOT y construcción del grafo de activos |
| Evidencia / tráfico | `traffic/`, `intercept/`, `extension/` | Proxy MITM que graba request/response para probar hallazgos |
| Ingeniería inversa | `ghidra/`, `Dockerfile.jepa`, `jepa*/` | Integración con Ghidra y análisis |
| Scoring / reporte | `cvss/`, `report/`, `evidence/` | De hallazgo a CVSS y reporte con pruebas |
| Fuzzing | `wordlists/` | Diccionarios usados por los workers |

## Mapa para blue team (las frenos — lo más interesante defensivamente)

Estudiar **cómo se confina a un atacante autónomo** es la mejor parte para azul:

| Control | Dónde | Qué aprender |
|---|---|---|
| Sandboxing de FS (Linux LSM) | `landlock/` | Confinar un proceso con Landlock |
| Filtrado de salida | `egress/`, `egress-guard/`, `Dockerfile.egress-proxy`, `docker-compose.egress.yml` | Impedir que el agente llame fuera del alcance |
| Política sobre el LLM | `llmpolicy/`, `llmpool/`, `llmrec/` | Reglas sobre qué puede pedir/hacer el modelo |
| Aislamiento por tarea | `sandbox/`, `docker-compose.sandbox.yml`, `Dockerfile.worker`/`.runner` | Un contenedor efímero por tarea desde el socket Docker |
| Gates de alcance y aprobación | `agent/auth_matrix.go`, `agent/auth_select.go`, `agent/bash_preempt.go`, `agent/antipoll.go` | Reglas argv-prefix, scope/deny, human-in-the-loop, gobernador de ruido |
| Anti prompt-injection | `agent/` (framing de salida de herramientas) | Tratar la salida de herramientas como datos, no instrucciones |
| Endurecimiento / auditoría | `hardening/`, `guard/`, `telemetry/`, `SECURITY.md` | Threat model y rastro de auditoría |

## Ruta de estudio sugerida

1. Leer `README.md` → `SECURITY.md` (threat model) → `INSTALL.md`.
2. **Azul primero:** recorrer la pila de contención (`landlock/`, `egress-guard/`,
   `llmpolicy/`, `sandbox/`) y los gates en `agent/auth_*`. Entender qué pasaría
   si se quitara cada freno.
3. **Rojo:** seguir el bucle en `agent/assembly.go` y `attack_state.go`; de ahí a
   recon (`bbot_ingest`) y evidencia (`traffic/`/`intercept/`).
4. Solo entonces, si se quiere ver corriendo: levantarlo en **su** Docker
   (`docker compose`, ver `INSTALL.md`) contra un objetivo de laboratorio propio.

## Flujo git de este fork

- `main` espeja upstream: `git fetch upstream && git merge upstream/main` (o `pull`).
- Notas/experimentos propios en ramas (`estudio`, `estudio/<tema>`); nunca en `main`.
- `origin` = tu fork (SSH), `upstream` = BaaRai/ARTEX (lectura).
