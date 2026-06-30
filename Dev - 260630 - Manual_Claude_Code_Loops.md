# Manual — Trabajar con Claude Code mediante Loops

**Versión:** 1.0 · **Fecha:** 2026-06-30 · **Autor:** Intralix / Dev
**Alcance:** Operación cotidiana de Claude Code (CLI, web, IDE) usando ciclos recurrentes en lugar de prompts puntuales.

---

## 1. Concepto

Un **loop** en Claude Code es la ejecución repetida de una misma instrucción —prompt o slash command— bajo una cadencia o condición controlada. A diferencia de un prompt único (one-shot), el loop:

- Mantiene continuidad de contexto entre iteraciones.
- Permite vigilar estados externos (CI, PRs, métricas).
- Convierte tareas de "supervisión humana periódica" en automatización ligera.

> **Regla base:** un loop se justifica cuando la tarea es **recurrente, observable y con condición de salida**. Si no cumple los tres requisitos, conviene un prompt normal.

---

## 2. Tipos de Loop disponibles

### 2.1 Loop con intervalo fijo — skill `/loop`
- Ejecuta un prompt o slash command cada N minutos (por defecto 10).
- Útil para polling ligero ("revisa CI cada 5m", "audita logs cada 30m").
- Sintaxis: `/loop 5m /code-review` · `/loop 15m "checa si llegó respuesta al PR #42"`.

### 2.2 Loop dinámico — `ScheduleWakeup`
- Claude decide cuándo despertar según el estado observado.
- Cadencia adaptativa (60 s a 3600 s).
- Ideal cuando los eventos externos son impredecibles.

### 2.3 Loop autónomo — `CronCreate`
- Disparador con expresión cron (mínimo horario).
- Se ejecuta en sesión persistente o sesión fresca.
- Indicado para rutinas de negocio ("cada lunes 9:00 resumir issues abiertos").

### 2.4 Loops programáticos dentro de Workflows
Patrones canónicos:
- **loop-until-count** — repetir hasta acumular N resultados.
- **loop-until-budget** — repetir mientras quede presupuesto de tokens.
- **loop-until-dry** — repetir hasta que K rondas consecutivas no aporten algo nuevo.

---

## 3. Pasos para configurar un loop

1. **Define el objetivo** en una sola frase: qué observa, qué decide, qué entrega.
2. **Elige el tipo de loop** según la naturaleza de la cadencia (fija, adaptativa, programada o programática).
3. **Determina la condición de salida** explícita (tiempo, conteo, evento o presupuesto).
4. **Redacta el prompt como standalone** — cada iteración debe interpretarse sin contexto previo de la conversación humana.
5. **Activa el loop** con el comando correspondiente (`/loop`, `CronCreate`, etc.).
6. **Registra el loop** en bitácora interna del área (nombre, cadencia, responsable, fecha de revisión).
7. **Monitoriza las primeras 2–3 iteraciones** antes de dejarlo desatendido.
8. **Define cómo cerrarlo**: comando manual (`/loop` sin argumento, `CronDelete`) o autocierre por condición.

---

## 4. Mejores prácticas

### Diseño del prompt
- Escríbelo como instrucción completa: no asumas memoria de iteraciones previas salvo lo que persistas en archivos o PRs.
- Sé explícito en el formato de salida deseado (lista, JSON, comentario en PR, etc.).
- Incluye criterios de **"no hagas nada si…"** para evitar acciones innecesarias.

### Cadencia
- **Menor a 5 min** sólo para polling muy específico (CI activo, deploy en curso).
- **5–60 min** para vigilancia normal de PRs, colas, builds.
- **Horario o diario** para rutinas de negocio.
- Evita 5 minutos exactos: o quédate bajo cache (≤ 4.5 min) o sube a 20–30 min.

### Costos y control
- Cada iteración consume tokens — establece presupuesto con `+500k` u otro tope si el loop es largo.
- Para rutinas autónomas en sesión fresca, configura notificaciones (`push`/`email`) sólo en eventos accionables.
- Revisa consumo semanal; un loop olvidado es deuda silenciosa.

### Seguridad y cumplimiento (Intralix)
- Los loops que toquen CRM, expedientes o información financiera **no salen de la organización**; valida que el output se quede dentro.
- Prohibido configurar loops que extraigan datos masivos del CRM sin autorización de Dirección.
- Loops sobre datos personales: aplica el principio LFPDPPP — resguardo en lugar de omisión, pero con control de acceso al output.
- Loops que tomen decisiones definitivas (médicas, legales, financieras, RR.HH.) requieren supervisión humana antes de actuar.

### Robustez
- **Idempotencia:** el loop debe poder repetir la misma acción sin causar duplicados (p. ej. no crear el mismo comentario dos veces en un PR).
- **Detección de "nada cambió":** si el estado externo no varió, el loop debe terminar la iteración en silencio, no notificar.
- **Manejo de fallos:** ante error transitorio, re-intenta con backoff exponencial; ante error persistente, detén el loop y notifica.
- **No anidar loops** salvo dentro de un Workflow estructurado.

### Mantenimiento
- Nomenclatura sugerida: `[Área] - [AAMMDD] - [Loop_Función]`.
- Documenta en el repositorio o proyecto: propósito, frecuencia, responsable, fecha de alta y de revisión.
- Revisa todos los loops activos cada 30 días: pausa los que no aportaron valor.

---

## 5. Cuándo **no** usar un loop

- Tarea única que no se repite.
- Tarea que requiere juicio humano en cada paso.
- Cuando el costo de la iteración supera el valor del resultado esperado.
- Cuando los datos involucrados son sensibles y no hay condición de salida automática segura.
- Cuando un webhook o evento empuje sería más eficiente que el polling.

---

## 6. Comandos y herramientas clave

| Propósito | Herramienta |
|---|---|
| Loop con intervalo fijo | Skill `/loop` |
| Loop con auto-pacing | `ScheduleWakeup` |
| Loop programado (cron) | `CronCreate` / `CronList` / `CronDelete` |
| Loop dentro de un script | Workflow con `pipeline()` / `parallel()` |
| Despertar único futuro | `send_later` |
| Cancelar un trigger | `delete_trigger` |
| Suscripción a PR | `subscribe_pr_activity` / `unsubscribe_pr_activity` |

---

## 7. Ejemplo mínimo de loop bien diseñado

> **Propósito:** vigilar un PR hasta que merge o cierre.
> **Tipo:** dinámico (`ScheduleWakeup`) + suscripción a eventos.
> **Salida:** sin mensaje si nada cambió; resumen breve cuando cambie estado.
> **Cierre:** automático al detectar `merged` o `closed`.
> **Responsable:** owner del PR.

---

## 8. Revisión

Este manual se revisa cada 6 meses o ante cambios mayores en Claude Code. Responsable: Admin de Claude Teams Intralix.
