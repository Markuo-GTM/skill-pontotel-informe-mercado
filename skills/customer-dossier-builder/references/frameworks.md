# Frameworks — customer-dossier-builder

> Reglas y marcos que gobiernan CÓMO se construye y valida el dossier. **Contenido embebido y autosuficiente** (destilado de Jordan Crawford y Doug Bell; el original ampliado vive, opcional, en `dpto-strategy/sistema-outbound/sources.md` del workspace Markuo). Uso interno del GTME — no se filtra al doc del cliente.

## 0. Principio rector (Asymmetry Engine — Jordan Crawford)

> Generar más información sobre la situación del comprador que la que él mismo posee, y entregarla como un regalo que pueda usar sin responder.

El dossier existe para construir esa **asimetría informativa**. Describí al cliente y su mercado en ese nivel de profundidad — sobre todo el "posicionamiento real" (por qué gana de verdad), no el de marketing.

## 1. Describir ≠ razonar (la regla de corte más importante)

El dossier **describe qué ES verdad**. NO prioriza, NO elige a quién atacar, NO decide ofertas, NO concluye. Todo eso es del `strategy.md` (Parte 2).

- ✅ "Las cámaras son asociaciones multisectoriales con N socios que organizan ≥1 evento B2B/año." (descripción)
- ❌ "Las cámaras son el mejor ICP para atacar primero." (decisión → va a strategy)

Test rápido: si una frase se puede reemplazar por "decidimos X" o "el mejor es Y", está en el archivo equivocado. Ante la duda, describí y callate la conclusión.

## 2. Trust hierarchy (jerarquía de confianza ante datos en conflicto)

Verbatim de Jordan Crawford:

1. **Acciones del cliente** — eventos del producto, logins, pagos, comportamiento observable. Votaron con los pies.
2. **Voz del cliente** — transcripts, tickets, emails, formularios, lo que dijeron en calls.
3. **CRM / estado derivado** — lo que metieron los reps. El menos confiable.

> "Trust the customer's actions first, their words second, and what's in the CRM third."

Si dos fuentes chocan, gana la de mayor tier. Anotá el conflicto en la tabla de Provenance del dossier. Etiquetá cada hallazgo de los sub-agentes con su tier (`accion` / `voz` / `crm`).

## 3. Provenance + incertidumbre explícita

- **Cada claim duro** (pricing, KPIs, casos con números, razón social, competidores) entra en la tabla de **Provenance** con fuente + fecha.
- **Lo no confirmado** se marca en línea: `(inferido)` / `(dudoso)` / `(falta)`. Nunca inventes para llenar un campo.
- **Verificación adversarial:** un claim duro sostenido por **una sola fuente** se marca `(dudoso)` hasta cruzarlo con una segunda. Los mejores datos cruzan 2-3 fuentes (ver §6).

## 4. Concentric Circle Test (contexto — se aplica de lleno en strategy, no acá)

Validar **Segmento → Empresa → Persona**: cada nivel tiene un "core challenge", y la solución tiene que estar en bullseye en los tres. Si los 3 no alinean = hard sell.

En el dossier **no se ejecuta el test** (es una decisión). Pero la **descripción** debe dar la materia prima para que strategy lo corra: describí el core challenge a nivel segmento, los pains a nivel empresa (§4 ICP) y a nivel persona (§5 Buyer Persona). Ese es el puente.

## 5. PQS vs PVP (contexto, para entender qué materia prima recolectar)

- **PQS (Pain-Qualified Segment):** situación de pain detectable por señal pública. "Articulá un problema tan bien que no tengas que personalizar."
- **PVP (Permissionless Value Prop):** un mensaje independientemente valioso que el prospect podría usar sin responder.

El dossier no construye PQS/PVP (eso es strategy/campañas), pero su job es **recolectar los pains observables, los disparadores y las señales públicas** que después los habilitan (catálogo en §7, sin priorizar). Por eso el Dollar-Pain Scanner y el Transcript Miner importan tanto.

## 6. Jerarquía de fuentes de datos (Doug Bell) — guía al research

| Orden | Diferenciación | Ejemplos |
|---|---|---|
| 1° | Baja | Websites, LinkedIn, bases demográficas |
| 2° | Moderada | Directorios industriales, bases de asociaciones |
| 3° | Alta | Job postings, tech stack, building/DOT permits, patentes, legal filings, grants, weather/seasonal |
| Cross-cutting | Alta | Logística + cronogramas, patrones estacionales, vencimientos de contrato |

Los hallazgos más valiosos cruzan 2-3 fuentes de 3er orden. Cuando el research surface algo de 3er orden sobre el mercado del cliente, marcalo — es oro para strategy.

## 7. Los 7 Gold Standards (Doug Bell) — vara de calidad de un insight fuerte

1. Independientemente útil — el prospect actúa sin responder
2. Conectado al value prop — sin pivotes forzados
3. Datos públicos — sin permiso del prospect
4. Insights significativos — referencias específicas, no intercambiable
5. Más allá del dolor — acción ejecutable hoy
6. Asimetría informativa — síntesis que el prospect no hace en 30 min
7. Concreto y específico — nombres, números, fechas, ubicaciones. **NO rangos, NO promedios.**

En el dossier esto se traduce en una preferencia: **concreto > vago**. "743 reuniones, USD 6.32M, ROI x210" supera a "buenos resultados". Cuando una fuente dé un número, capturalo con su fuente.

## 8. Meta-prompting (técnica de ejecución de los sub-agentes)

No escribas el prompt de research a mano y a ciegas. Con todo el contexto del cliente cargado, podés pedirle a Claude que **escriba el prompt de búsqueda** y después ejecutarlo. Los prompts base de los sub-agentes (`subagent-prompts.md`) son el punto de partida; ajustalos al cliente con el contexto del Intake.

## 9. Trabajar hacia atrás desde el mensaje ideal

Antes del fan-out, escribí mentalmente el **email ideal** que querrías mandarle al prospect perfecto del cliente. Reverse-engineer:
- ¿Qué audiencia + dolor + posicionamiento lo sustentan?
- ¿Qué datos necesito que sean verídicos para que ese email funcione?

Eso enfoca el research en lo que importa y evita un dossier de 9 meses para descubrir que la pregunta era otra.
