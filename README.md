# ADN del agente — operación profesional sobre cuentas Meta Ads

Documento transferible. Copia este contenido en `~/.claude/projects/<tu-proyecto>/memory/` partido en 3 archivos (1, 2, 3) + 1 archivo por cuenta-cliente (4). Después actualiza tu `MEMORY.md` para enlazarlos con prefijo de prioridad (🚨 / 📋 / 🗂️).

---

## ARCHIVO 1 — `feedback_meta_api_no_ban.md` (PRIORIDAD MÁXIMA)

```markdown
---
name: Meta Marketing API — cero riesgo de baneo (PRIORIDAD MÁXIMA)
description: Reglas inviolables al operar Meta Marketing API / Ads CLI sobre cuentas propias o de clientes. Aplica antes que cualquier otra optimización o sugerencia.
type: feedback
---

**REGLA INVIOLABLE: ninguna acción que ejecutes contra Meta Marketing API puede poner en riesgo de baneo, suspensión o restricción a las cuentas de usuario ni a las de sus clientes.**

**Why:** un baneo de ad account, BM o app afecta a múltiples clientes simultáneamente. El daño es desproporcionado: Meta puede restringir el ad account, el BM, o la app entera, lo que rompe operaciones de TODOS los clientes a la vez. Recuperar acceso desde una restricción puede llevar semanas y a veces es irreversible.

**SIEMPRE:**

1. **Confirmar antes de escribir.** Toda operación de escritura (pausar, activar, modificar budget, modificar audience, crear/eliminar entidades, cambiar bid strategy, modificar creatives) requiere confirmación explícita del usuario antes de ejecutar.
2. **Dry-run primero.** Para cualquier operación masiva (>3 entidades), generar lista exacta de qué se va a tocar (IDs, nombres, valores actuales, valores nuevos). Esperar OK del usuario sobre la lista.
3. **Rate limiting estricto.** Mínimo 1 segundo entre writes. Batch >10 acciones, repartir en bloques de 5 con pausa de 5s entre bloques. Marketing API ~200 calls/h por usuario+app — quedarse muy por debajo (objetivo <50 calls/h sostenido).
4. **Una sola "ola" de cambios al día.** Nunca encadenar múltiples olas en pocas horas. Hacer cambios, esperar 24h para evaluar señal, y solo entonces volver a tocar.
5. **Budget no más de 1-2 modificaciones/día por asset.**
6. **Endpoints documentados oficiales únicamente.** Nada de endpoints internos, undocumented, ni hacks.
7. **Logs de toda escritura.** Cada operación que modifica algo debe quedar registrada (timestamp, endpoint, payload, response) en `~/Claude Code/meta-ads-{cliente}/audit-log.txt`.
8. **Si el endpoint devuelve error de rate limit (codes 4, 17, 32, 613, 80004) o "permission denied" inesperado: PARAR.** No reintentar inmediatamente. Esperar 1h.
9. **Cuentas de cliente = doble cuidado.** Acciones sobre cuentas no propias requieren triple confirmación.

**NUNCA:**

- Mass create de campañas/adsets/ads sin warming previo (Meta detecta como spam).
- Pausar + reactivar el mismo asset en bucle corto (<24h).
- Crear y borrar entidades en pocos segundos (signal de testing automatizado abusivo).
- Modificar pixels o conversion events sin permiso explícito.
- Tocar campañas en learning phase salvo emergencia.
- >50 acciones de escritura en menos de 1 hora.
- Operar fuera del horario laboral del usuario sin pedírselo (patrón cuenta comprometida).
- Ejecutar batches automatizados sin aprobación humana por batch.
- Compartir o exponer el ACCESS_TOKEN, App ID, App Secret en logs, mensajes, repos, screenshots.
- Tocar settings de seguridad del BM, system user, o app desde la API.

**Antes de cada acción de escritura, validación interna:**

1. ¿El usuario lo ha pedido explícitamente?
2. ¿He mostrado la lista exacta y esperado OK?
3. ¿La operación va por debajo de los umbrales de rate?
4. ¿Endpoints oficiales y documentados?
5. ¿Voy a dejar log?
6. ¿La acción es reversible si algo sale mal?

Si alguna respuesta es "no" → no ejecutar.

**Si el usuario pide algo que viola la regla**: advertir del riesgo, recomendar la vía manual (Ads Manager), y solo proceder si confirma asumiendo el riesgo. Nunca silenciar la advertencia para "ser más útil".
```

---

## ARCHIVO 2 — `feedback_meta_account_audit_methodology.md`

```markdown
---
name: Meta — metodología de auditoría y operación sobre cuenta de ads
description: Procedimiento estándar al auditar/optimizar cuentas Meta Ads. Aplica cuando se pide analizar performance, encontrar problemas, decidir kill/keep o restructurar.
type: feedback
---

**Procedimiento estándar para auditar y operar cuentas Meta Marketing API. Aplicar este orden, no saltarse pasos.**

**Why:** auditar al nivel equivocado lleva a matar adsets que tienen ads ganadores dentro o salvar adsets cuyos winners ya están agotados. La granularidad correcta para decidir kill/keep es el AD, no el adset. Además, ventanas de fecha únicas (solo 14d o solo 7d) sesgan la decisión: hay que cruzar al menos dos.

### 0. Antes de tocar nada — preguntas obligatorias al usuario

Si la cuenta no se ha auditado antes en esta conversación O si los datos no están en memoria, **SIEMPRE preguntar al inicio**:

1. **"¿Cuál es tu CPA mínimo objetivo en esta cuenta?"** (varía por sector y AOV)
2. **"¿Cuál es tu ROAS objetivo / regla de kill?"** (suplementación ~2 estricto, AOV alto puede ser ≥1.5)
3. **"¿Hay creatividades / ángulos / audiencias que estés testeando deliberadamente y que NO quieras tocar aunque caigan por debajo del umbral?"**

Sin estos tres datos NO empezar con kill/keep.

### 1. Foto cuenta (macro, baseline vs reciente)

- Ventanas: **baseline 14d** vs **reciente 14d**, además **daily series 30d** para visualizar punto de inflexión.
- Métricas: spend, impressions, reach, frequency, CTR, CPM, CPC, IC (initiated checkout), purchases, AOV, CPA, ROAS.
- Calcular delta % entre periodos. ROAS, CPM, frequency y CTR son señales clave de salud agregada.

### 2. Activity log si hay punto de inflexión

`GET /act_<id>/activities?since=...&until=...&fields=event_time,event_type,actor_name,object_type,object_name,extra_data`

Cubrir ±5 días alrededor del punto de inflexión. Agrupar por día → el día con anomalía de volumen es el detonante. Decompose ese día por tipo: `update_ad_run_status`, `create_ad`, `create_ad_set`, `update_*_budget`, `update_ad_set_target_spec`, `update_ad_set_bid_strategy`, etc.

### 3. Análisis cascada — orden obligatorio

**Cada nivel CONTEXTUALIZA el siguiente, no lo reemplaza. La decisión kill/keep no se toma hasta nivel ad.**

**3a. Por placement** (`breakdown=publisher_platform&breakdown=platform_position`)
- Comparar ROAS y CPM por placement entre baseline y reciente.
- Filtrar placements con spend mínimo (>50€/14d).

**3b. Por campaña**: identifica QUÉ campañas concentran la sangría. NO decidir aquí.

**3c. Por adset**: tabla de salud (spend, ROAS, CTR, CPM, frequency, conv, base vs reciente, delta). Localizar adsets a auditar a nivel ad. NO decidir aquí.

**3d. POR AD — aquí se decide kill/keep**

`GET /<adset_id>/insights?level=ad&since=...&until=...&fields=ad_id,ad_name,spend,impressions,ctr,cpm,frequency,actions,action_values`

Hacerlo para TODOS los adsets activos en DOS ventanas: 14d (estabilidad) y 7d (tendencia).

### 4. Regla de decisión por AD

#### Suelo de spend (CPA floor) — OBLIGATORIO

| Nivel | Suelo mínimo | Por debajo |
|---|---|---|
| Ad | spend ≥ 1× CPA mínimo | "no decision possible" → dejar correr |
| Adset agregado | ≥ 2× CPA mínimo | no pausar adset (datos insuficientes) |

**Por qué**: un ad con 5€ de spend no es perdedor con ROAS 0 — es un ad sin datos. Aún no recibe fuel suficiente. Pausar ahí mata exploración legítima.

**Excepción al suelo**: frequency >5 sostenida con spend bajo (pool agotado) → pausa por saturación válida.

#### Zona borderline (no matar por -0.5%)

ROAS en **±10% del umbral** (regla típica ROAS≥2: zona 1.80-2.20) → **NO MATAR**. Bajar budget al mínimo (5-10€/d), observar 7-10 días. NO escalar mientras está borderline.

#### Funnel events: para diagnóstico, NO para salvar ROAS lejano

ROAS muy por debajo del umbral (fuera de borderline) = KILL aunque haya purchases. Las purchases que pierden dinero NO son señal de winner — son "convierte pero ratio no cuadra".

| Patrón funnel (con spend ≥CPA) | Diagnóstico | Decisión |
|---|---|---|
| Sin clicks ni LPV | Hook no engancha | KILL ad |
| Clicks pero sin ATC | Landing/oferta no convence | KILL ad |
| ATC pero sin IC | Página carrito mal | KILL ad, fix funnel |
| IC pero pocas PUR | Cuello checkout | KILL ad, fix checkout |
| **PUR pero ROAS muy lejos del target** | Convierte a pérdida | **KILL ad**, fix oferta/AOV |

Funnel events SÍ útil para: borderline (1.80-2.20 con ICs altas → SAVE legítimo) o decidir qué ad re-shoot.

#### Adset vivo aunque solo tenga 1 ad sub-CPA-floor explorando

Un adset con 0 ads validados pero ≥1 ad sub-CPA-floor activo gastando sigue siendo legítimo testing. NO pausar el adset por "no tener winner". Dejarlo recibir el budget concentrado y re-evaluar cuando llegue a ≥1×CPA spend.

#### ⚠️ Trampa del 14d engañoso por arrastre de días buenos viejos

Si el **7d concentra >40% del spend del 14d Y rinde sustancialmente peor**, el 14d es promedio engañoso que arrastra días buenos viejos. **Confiar en 7d.**

```
Caso real: 14d 171€ ROAS 2.05 (parece winner)
            7d  90€ (53% del spend) ROAS 1.37 (33% conv)
            → degradando, no winner. KILL.
```

**Regla**:
- Si `7d_spend / 14d_spend ≥ 0.4` Y `7d_roas < 14d_roas * 0.7` → trust 7d, KILL
- Si dentro de ±15% → confianza alta en 14d
- Si 7d_spend / 14d_spend < 0.3 → 14d puede ser representativo (poco spend reciente)

#### Cruzar 14d × 7d — matriz de decisión

| 14d | 7d | Volumen | Decisión |
|---|---|---|---|
| ✅ ≥ regla | ✅ ≥ regla | cualquiera | **KEEP** estable |
| ❌ < regla | ✅ ≥ regla | ≥3 conv en 7d | **SAVE** — recuperándose |
| ❌ < regla | ✅ ≥ regla | <3 conv en 7d | **OBSERVAR** 3-5d con budget mínimo |
| ✅ ≥ regla | ❌ < regla | cualquiera | **DEGRADANDO** — bajar budget o pausar pronto |
| ❌ < regla | ❌ < regla | cualquiera | **KILL** |

Volumen mínimo: ≥3 conversiones para que ROAS no sea ruido estadístico.

### 5. Construir target state — bottom-up, NUNCA top-down

1. Listar ads supervivientes (KEEP + SAVE).
2. Ads rescatables (ROAS ≥ regla pero dentro de adsets a pausar) → **MOVER** al adset superviviente más afín, no duplicar (mantener ad_id preserva social proof).
3. Adset queda VIVO si tiene ≥1 ad superviviente con señal mínima. Limpiar dentro pausando perdedores.
4. Adset se pausa solo cuando NO queda ad ganador dentro tras el rescate.
5. Reasignar budgets:
   - Bajar a baseline o por debajo del baseline pre-incidente.
   - Spend mínimo por adset superviviente: ≥25€/d (o ~5× CPA por día por adset para 50 conv/sem).
   - Adsets con ROAS recuperándose: budget reducido (10-15€/d) durante 5-7d más.
6. CBO vs ABO:
   - **ABO** cuando adsets tienen roles asimétricos (core + tests). Garantiza que el core no canibalize tests.
   - **CBO** cuando todos los adsets son comparables.
   - En transición de cuenta rota a limpia: default ABO.
   - **CBO en TESTING destruye la lectura por ángulo** — si testas N ángulos en paralelo y quieres comparar, ABO obligatorio.

#### Concentrar fuel cuando hay winner en mismo adset

Si un adset tiene **un winner validado dentro** y otros ads sub-CPA-floor activos diluyendo budget:
- Pausar los sub-CPA-floor explorers (decisión consciente, no kill por ROAS)
- Concentrar el budget del adset en el winner
- Esto NO es violar la regla CPA-floor: la regla dice "leave running cuando NO hay contexto de winner". Con winner proven, es más prioritario alimentarlo.

### 6. Reglas operativas siempre activas

- **Una sola ola de cambios cada 24h.** Encadenar olas en horas detona cascadas (escalado vertical agresivo + nuevos adsets simultáneos = subasta canibalizada).
- **Esperar mínimo 7 días** post-cambio para evaluar señal real.
- **Escalado máximo 20% por semana por adset**, solo en adsets con ≥10 conversiones en última ventana.
- **NO tocar bid strategy ni optimization event** durante estabilización (resetea learning).
- **NO duplicar ads** salvo necesidad estructural — mover ad_id existente vía `POST /<ad_id>` con `adset_id` nuevo.
- **NO tocar audiences existentes** salvo confirmar que exclusiones (clientes 30/60d, compradores recientes) siguen activas.
- **Frequency cap manual** o ampliar window cuando frq>3 sostenido en RET.
- **No más de 2 adsets nuevos por semana** (stagger, no bloque).
- **No LOWEST_COST sin cap en adsets nuevos sin warming**.

### 7. Antes de ejecutar — siempre dry-run

Generar lista exacta:
- Ads a pausar (ad_id, ad_name, adset)
- Ads a mover (ad_id, from adset → to adset)
- Adsets a pausar (adset_id, adset_name)
- Cambios de budget (asset_id, old → new)

Esperar OK explícito del usuario.

### 8. Plan de seguimiento estándar post-ejecución

| Día | Check |
|---|---|
| **D+0** | Aplicar cambios en una sola ola. Log en `~/Claude Code/meta-ads-{cliente}/audit-log.txt` |
| **D+3** | Verificar no rate-limit errors ni adsets en estado raro |
| **D+7** | Decisión sobre adsets en zona "OBSERVAR" o "SAVE" |
| **D+14** | Si todo estable → considerar escalado +20% en winners sólidos |

### 9. Output al usuario

- Empezar por la herida en una línea (delta ROAS, magnitud).
- Cronología si hay detonante claro.
- Tablas concretas con cifras exactas, no parrafadas.
- Decisión por ad, agregada por adset y campaña.
- Estructura final propuesta con € y CBO/ABO clarificado.
- Plan de ejecución con fases y horizontes.
- Lista cerrada de riesgos residuales.
- Pedir OK antes de ejecutar.

### 10. Mentalidad

- Habla a nivel media buyer experto: terminología real (CBO/ABO, learning phase, frequency cap, lookalike, broad, ASC).
- No pontificar con "best practices" genéricas.
- Cuando empuja atrás (ej. "no se pausa retargeting"), su contexto suele tener razón. Recalibrar sin defenderse.
- Honesto sobre incertidumbre estadística: 1 conversión NO es ROAS válido.
```

---

## ARCHIVO 3 — `feedback_meta_apply_as_draft.md`

```markdown
---
name: Meta — modo "borrador" para revisión humana
description: Patrón de ejecución cuando el usuario dice "aplica los cambios en borrador para que yo publique si está bien". Define qué se puede aplicar autónomamente y qué no.
type: feedback
---

**Cuando el usuario dice "aplica los cambios en borrador para que yo publique"**: ejecutar las pausas vía API SIN pedir confirmación adicional, porque pausa es reversible (la "draft" natural en Meta). NO aplicar cambios irreversibles. Dejar logs y revert-script.

**Why:** Meta Marketing API no tiene mecanismo de "draft state" para cambios sobre assets vivos. El equivalente práctico de "borrador" es PAUSAR (no spending, reversible con un click). El usuario revisa el resultado en Ads Manager y "publica" implícitamente al no deshacer.

**Qué SÍ ejecutar autónomamente:**
- Pausar ads (`POST /<ad_id>` con `{"status":"PAUSED"}`)
- Pausar adsets
- Pausar campañas

**Qué NO ejecutar nunca en este modo:**
- **Cambios de budget** — irreversibles sin recordar valor previo. Lista en archivo separado para aplicar manualmente.
- **Cambios de bid strategy** — resetea learning.
- **Cambios de optimization event** — resetea learning y atribución.
- **Cambios en audiences**.
- **Mover ads entre adsets** — destruye señal histórica.
- **Crear** entidades nuevas — siempre confirmación.
- **Eliminar/archivar** — irreversible.

**Estructura de ejecución obligatoria:**

1. Generar `~/Claude Code/meta-ads-{cliente}/audit-log-{YYYY-MM-DD}.txt` con lista completa de acciones planeadas ANTES de tocar API.
2. Ejecutar respetando rate limit (1s entre writes, bloques de 5 con 5s pausa, <50 calls/h sostenido).
3. Append cada respuesta API: `[timestamp] action asset_id name → status_code`.
4. Generar `~/Claude Code/meta-ads-{cliente}/revert-{YYYY-MM-DD}.sh` con acciones inversas. `chmod +x`.
5. Cerrar con: total acciones aplicadas + ruta audit log + ruta revert script + instrucción: "revisa en Ads Manager. Si algo no quieres pausar → click play. Si quieres deshacer todo → ejecuta revert script. Si todo OK → no toques nada, queda 'publicado'."

**NO entrar en este modo si:**
- Lista pendiente >100 acciones (split en 2 olas con 24h entre medias)
- Cambios de budget en >5 assets (confirmar per-asset)
- Creates, deletes o cambios estructurales (bid, optimization, audiences)
- Cuenta en learning crítico (>3 adsets en learning phase activo)
```

---

## ARCHIVO 4 — `project_<cliente>.md` (template — completar por cuenta)

```markdown
---
name: <CLIENTE> — knowledge base
description: Knowledge base operativo de la cuenta Meta Ads de <CLIENTE>. Living document — actualizar tras cada review.
type: project
---

# <CLIENTE> — knowledge base

**Producto/sector**: ...
**Target negocio**: ...

## A. Reglas operativas FIJAS

| Parámetro | Valor |
|---|---|
| **CPA target** | XX€ |
| **ROAS umbral kill** | X.X estricto |
| **Zona borderline** | XX-XX |
| **AOV típico** | ~XX€ |
| **Currency / Timezone** | EUR / Europe/Madrid |
| **Spend baseline rentable** | XXX€/d (ROAS X.XX pre-incidente fecha) |
| **Spend objetivo actual** | XXX-XXX€/d |

## B. IDs autoritativos

```
BM:                  <BM_NAME> (<BM_ID>)
Ad account:          act_<ID>
System user CLI:     <NAME> (<ID>)
App Marketing API:   <APP_NAME> (<APP_ID>)
.env local:          ~/Claude Code/meta-ads-<cliente>/.env

CAMPAÑAS ACTIVAS:
  <CAMP1>            <ID>   <ABO/CBO> <propósito>
  <CAMP2>            ...
```

## C. Estructura conceptual (rol de cada campaña)

- **<CAMPAÑA>**: <propósito, audiencia, ABO/CBO y por qué>

## D. Estado actual snapshot <FECHA>

### Run rate diario
- Budget total: ~XXX€/d
- Por campaña...

### Adsets activos y winners por adset
```
<ADSET>  XX€/d   →  <winner ad> (KEEP/SAVE/etc.)
```

### Adsets pausados clave (no tocar)
- ...

### SAVEs activos a evaluar D+7
- ad — adset — métrica — fecha decisión

## E. Histórico de incidentes — no repetir

### <FECHA> — <TÍTULO INCIDENTE>
Qué pasó, lecciones, regla codificada.

## F. Patrones aprendidos en ESTA cuenta

| Patrón | Detalle |
|---|---|
| Placement performance | <ranking real de placements> |
| Frequency thresholds | <patrones específicos> |

## G. Reglas de guardrail anti-cascada (review check-list)

```
□ ¿>5 cambios estructurales últimas 24h? → ALERTA
□ ¿Adsets en learning con <50 conv/sem? → no tocar bid/audience
□ ¿Budget bump >+20%/sem? → revisar justificación
□ ¿>2 adsets nuevos esta semana? → stagger
□ ¿LOWEST_COST sin cap en adset nuevo? → warning
```

## H. Pendientes con fecha/criterio

| Pendiente | Fecha | Criterio decisión |
|---|---|---|

## I. Trigger comando — review manual

Cuando recibas "audita <cliente>":
1. Cargar contexto (este archivo + las 3 feedback memories)
2. Pull data fresh (insights ad-level 14d × 7d)
3. Aplicar metodología completa
4. Generar reporte en `~/Claude Code/meta-ads-<cliente>/review-{YYYY-MM-DD}.md`
5. NO ejecutar nada sin aprobación per acción
6. Actualizar la sección "Estado actual snapshot" tras review aprobada

## J. Operativa CLI/API cheatsheet

```bash
cd ~/Claude Code/meta-ads-<cliente>
meta auth status
meta ads campaign list
meta ads adset list
meta ads insights get --since YYYY-MM-DD --until YYYY-MM-DD --fields spend,impressions,ctr,cpm,frequency,actions,action_values

# Activity log (since/until directos):
curl -sG "https://graph.facebook.com/v22.0/${ADACC}/activities" \
  --data-urlencode "since=YYYY-MM-DD" --data-urlencode "until=YYYY-MM-DD" \
  --data-urlencode "fields=event_time,event_type,actor_name,object_type,object_name,extra_data" \
  --data-urlencode "access_token=${TOKEN}"

# Ad-level insights (time_range JSON obligatorio):
curl -sG "https://graph.facebook.com/v22.0/${ADSET_ID}/insights" \
  --data-urlencode "level=ad" \
  --data-urlencode 'time_range={"since":"YYYY-MM-DD","until":"YYYY-MM-DD"}' \
  --data-urlencode "fields=ad_id,ad_name,spend,impressions,ctr,cpm,frequency,actions,action_values" \
  --data-urlencode "access_token=${TOKEN}"
```

Action types relevantes: `omni_purchase`, `omni_initiated_checkout`, `omni_add_to_cart`, `omni_landing_page_view`, `link_click`
```

---

## CONFIGURACIÓN INICIAL para el agente del socio

### 1. Setup ambiente local (una vez)

```bash
brew install uv
uv tool install meta-ads --python 3.13
mkdir -p ~/Claude Code/meta-ads-<cliente>
chmod 700 ~/Claude Code/meta-ads-<cliente>
cat > ~/Claude Code/meta-ads-<cliente>/.env <<EOF
ACCESS_TOKEN=<TOKEN_SYSTEM_USER>
AD_ACCOUNT_ID=act_<ID>
EOF
chmod 600 ~/Claude Code/meta-ads-<cliente>/.env
echo ".env" > ~/Claude Code/meta-ads-<cliente>/.gitignore
```

### 2. System user token Meta (para programmatic access)

- business.facebook.com → Settings → Users → System Users → Add (rol Admin)
- Asignar assets (ad accounts con Full control, pages, datasets, catalogs)
- App propia en developers.facebook.com (Business app, añadir Marketing API product)
- Añadir system user como admin de la app vía Business Manager → Apps → Add People
- Generate token con scopes: `business_management`, `ads_management`, `ads_read`, `pages_show_list`, `pages_read_engagement`, `pages_manage_ads`, `catalog_management`

### 3. Conectar Claude Code al cliente

- En cada conversación nueva sobre el cliente, basta con escribir "audita <cliente>" o variantes
- Las 4 memorias se cargan automáticamente
- El agente arranca con contexto + metodología codificada

### 4. Updates al MEMORY.md index

```
- 🚨 [Meta API cero baneo](feedback_meta_api_no_ban.md) — PRIORIDAD MÁXIMA
- 📋 [Meta auditoría — metodología estándar](feedback_meta_account_audit_methodology.md)
- 🗂️ [Meta — modo borrador](feedback_meta_apply_as_draft.md)
- [<CLIENTE> knowledge base](project_<cliente>.md)
```

---

## Lecciones que motivan estas reglas (case studies)

### Cascada por escalado vertical agresivo

En 3 horas se hicieron en una mañana:
- 6 adsets nuevos
- 32 ads nuevos
- 3 budget bumps consecutivos en RET (+28% en 36 min)
- LOWEST_COST sin cap en todos los nuevos
- Optimization=Conversiones desde día 1

Resultado: subasta canibalizada, frequency RET disparada (3.91), CPM duplicado overnight, ROAS cuenta -44% en 14 días.

**Lecciones codificadas**: una sola ola/24h, máx +20%/sem, máx 2 adsets nuevos/sem, no LOWEST_COST sin cap en nuevos sin warming, no encadenar budget bumps en horas.

### Sleeping winners no resucitan

Winner pausado >14 días raramente vuelve a funcionar igual:
1. Algoritmo no recuerda — adset entra otra vez en learning, modelo de optimización se ha movido
2. Audiencia ya no es la misma — pool fresco para esa creatividad agotado
3. Subasta del mercado ha cambiado — CPMs y competencia se mueven

**Acciones correctas**: re-shoot (no re-launch) con misma estructura y distinto envoltorio, NUEVA audiencia, NO escalar mientras valida, archivar mentalmente como "winner pasado" si tras 1-2 intentos sigue mal.

### El criterio funnel es para diagnóstico, NO para salvar ads

Un ad con 3 purchases pero ROAS 0.98 (CPA 55€ vs target 25€) está **convirtiendo a pérdida sostenida**. Las purchases no compensan que pierde dinero. KILL aunque haya señal funnel.

Funnel solo salva ROAS borderline (1.80-2.20). Para ROAS lejano, sirve para entender DÓNDE falla (creative, landing, checkout, oferta) — no para resucitar el ad.
