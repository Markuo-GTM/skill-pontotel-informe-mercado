---
name: customer-dossier-builder
description: Construye o enriquece el dossier.md de un cliente B2B (Markuo) — la Parte 1 Descriptiva del GTM Plan, secciones 1-7 Contexto/Soluciones/Competencia/ICP/Buyer Persona/Buyer Journey/Señales. Es un research-harness con sub-agentes (estilo Asymmetry Engine de Jordan Crawford): ingiere las fuentes del cliente (transcripts de reuniones, formularios de onboarding, decks/contenido, listas, web pública), corre fan-out de research en paralelo, sintetiza, verifica claims contra fuentes y escribe el dossier con provenance y trust hierarchy (acciones > voz > CRM). Solo DESCRIBE qué es verdad del cliente; las decisiones de estrategia van al strategy.md. Enriquecimiento incremental sobre markdown, sin RAG. Usá esta skill siempre que haya que armar, generar, migrar o actualizar el dossier o el conocimiento descriptivo de un cliente — por ejemplo "armemos el dossier de <cliente>", "generá el dossier.md", "corré el customer-dossier-builder para <cliente>", "migrá el dossier a la estructura nueva", o al cerrar la sesión de profundización (0.7) del onboarding — aunque no se diga la palabra "dossier" explícitamente. NO usar para la Parte 2 deductiva (TAM, PQS, Oferta, MMF, Plan → eso es customer-strategy-builder) ni para redactar copies de campaña.
user-invocable: true
argument-hint: "[slug del cliente, ej: acme]"
---

# Customer Dossier Builder (Markuo)

Genera la **Parte 1 (Descriptiva) del GTM Plan**: el `dossier.md` del cliente, como un **research-harness con sub-agentes**. Es la base sobre la que después corre `customer-strategy-builder` (Parte 2) y de la que sale el Google Doc "GTM Plan — <Cliente>".

> **Referencias (TODAS embebidas en la skill — es autocontenida, no depende del workspace Markuo):**
> - `references/frameworks.md` — reglas: describir≠razonar, trust hierarchy, Concentric, Gold Standards, meta-prompting.
> - `references/dossier-structure.md` — las 7 secciones y cómo se llena cada una.
> - `references/dossier-template.md` — esqueleto exacto del output (copiar y llenar).
> - `references/research-sources.md` — dónde minar por fuente y qué extraer.
> - `references/subagent-prompts.md` — los prompts de los sub-agentes (fan-out + synthesizer + verifier).
> - `knowledge/` — textos fuente completos (Outbound Playbook, artículos de Jordan/Bell).
>
> **Referencias internas Markuo (OPCIONALES — NO se necesitan para correr la skill; solo si trabajás dentro del workspace Markuo):** teoría ampliada en `dpto-strategy/sistema-outbound/sources.md`; guía de validación en Notion (`37af3566…`). Si no las tenés a mano, la skill funciona igual: todo lo necesario está embebido arriba.

## Portabilidad (importante para mantenerla)

Esta skill se distribuye como **plugin** al escritorio de cada GTM Engineer (modelo "escritorio sin memoria"). El GTME NO tiene el workspace Markuo (`dpto-strategy/`, `_template/`, otras skills, Notion). Por eso **todo lo que la skill necesita para correr vive adentro de su propia carpeta** (`references/` + `knowledge/`). Las únicas rutas externas que toca son las del **repo del cliente** que está abierto (`00-resources/`, `01-knowledge/`), que sí viajan con el repo del cliente. **Regla:** nunca metas en esta skill una dependencia de runtime a un path del workspace Markuo — embebela en `references/` o `knowledge/`.

## Por qué existe

El 80% de la calidad de un GTM Plan se decide en el dossier: si la descripción del cliente es pobre o inventada, la estrategia que se deduce encima también lo será. El harness fuerza profundidad real (fan-out de research), **provenance** (cada claim con fuente), **trust hierarchy** (acciones > voz > CRM) y la disciplina de **describir, no razonar**.

Inspirado en el Customer Dossier / Asymmetry Engine de Jordan Crawford (decisión de arquitectura del Sistema Outbound, 2026-05-25). V1: markdown, enriquecimiento incremental, sin RAG.

## Inputs

> **Convención de paths:** `<cliente>/` = la raíz del repo del cliente que está abierto. En el workspace Markuo es `dpto-fulfillment/Customers/<slug>/`; en el escritorio de un GTM Engineer es el repo del cliente clonado. Todos los paths de abajo son relativos a esa raíz.

- **Slug** (obligatorio, ej: `acme`). Identifica al cliente; el output se escribe dentro de `<cliente>/`.
- **`<cliente>/00-resources/`**: `transcripts/`, `forms/`, `content/`, `lists/`. Es lo principal — se lee TODO.
- **Web del cliente** (para el fan-out público).
- **Dossier previo** (`<cliente>/01-knowledge/dossier.md`) si existe → modo incremental / migración.

Desacoplada de `icp-onboarding`/`icps.yaml`: el §4 ICP lo construye esta skill.

## Output

`<cliente>/01-knowledge/dossier.md` (7 secciones + Provenance + Historial) + `<cliente>/01-knowledge/changelog.md`. Es un archivo **interno** (lo lee el GTME y Claude antes de copies); conserva metodología, el que va limpio es el Google Doc del cliente.

## Workflow — 5 fases

Usá `TodoWrite` para trackear las fases. Patrón: **intake → fan-out → synthesize → verify → write**.

### Fase 1 — Intake

1. Listá `<cliente>/00-resources/` completo. Leé transcripts + forms + content; abrí las lists para entender segmentos. Detectá si ya hay `<cliente>/01-knowledge/dossier.md` (incremental) y la web del cliente para el Intake.
2. Devolvé un **resumen-ancla** al usuario: "Leí <N transcripts, N forms, web>. Esto entiendo de <cliente>: <una oración> · posicionamiento real: <…> · detecté <N> ICPs y <N> soluciones · huecos: <lista>. ¿Confirmás o corregís antes del research?" Usá `AskUserQuestion` si hay decisiones de alcance.
3. **Trabajá hacia atrás** (`frameworks.md §9`): escribí mentalmente el email ideal al prospect perfecto del cliente → eso enfoca qué datos necesita el research.

### Fase 2 — Fan-out research (sub-agentes en paralelo)

Lanzá los 4 sub-agentes con la tool de sub-agentes (`Task` en Claude Code estándar; `Agent` en versiones nuevas) **en un solo mensaje** (paralelos), cada uno con su prompt de `references/subagent-prompts.md` + el contexto del Intake (reemplazá los `{{...}}`). Aplicá meta-prompting si el cliente lo amerita (`frameworks.md §8`).

- **Transcript Miner** — VoC de transcripts/forms.
- **Public Web Intelligence** — web + jobs + funding del cliente.
- **Competitive Intelligence** — competidores, white space, win/loss.
- **Dollar-Pain Scanner** — eventos costosos / señales del mercado del cliente (alimenta §4 pains y §7 catálogo de señales).

Cada uno devuelve hallazgos con el **schema común** (`claim`, `evidence`, `source`, `date`, `trust_tier`, `section`, `confidence`). Filtrá los `null`/vacíos.

Escalá según el cliente: si una sección queda pobre, lanzá un agente extra enfocado (ej. watering-holes de `research-sources.md §E`).

> **Costo y modelos.** Una corrida completa son ~6 llamadas de agente (4 fan-out + synthesizer + verifier) y **facturan al mismo lugar que tu sesión** (tu suscripción de Claude o tu API key — no es una API aparte). Para controlar costo, **tiering de modelos** vía el parámetro `model` del tool `Agent`: **Sonnet** para los 4 de fan-out (extracción/research, alcanza de sobra) y **Opus** para el Synthesizer y el Verifier (juicio). Si no pasás `model`, heredan el modelo de la sesión.

### Fase 3 — Synthesize

Pasá todos los hallazgos (+ dossier previo si incremental) al **Synthesizer** (`subagent-prompts.md §5`). Mapea a las 7 secciones siguiendo `dossier-structure.md`, resolviendo conflictos por trust hierarchy, marcando `(inferido)/(dudoso)/(falta)`, sin colar decisiones. §4 = un cuadro por ICP; §5 = cada persona con su ICP; §7 = catálogo de señales con fuente de datos y disponibilidad por país (sin priorizar — eso es strategy). Produce el borrador del dossier.md + tabla de Provenance.

### Fase 4 — Verificación adversarial

Pasá el borrador + hallazgos al **Verifier** (`subagent-prompts.md §6`). Los claims duros (pricing, KPIs, casos, competidores, headcount) sostenidos por una sola fuente → `(dudoso)`; contradicciones → resolver por trust hierarchy o marcar; claims que son decisiones disfrazadas → sacar. Aplicá las correcciones.

### Fase 5 — Gate + Write + QA + changelog

0. **🚦 GATE — antes de tocar el disco.** Mostrá al usuario un resumen del borrador verificado: 3-5 bullets por sección, la lista de `(falta)` / `(dudoso)`, los conflictos entre fuentes y cómo se resolvieron, y qué se descartó del dossier previo (si lo había). Esperá el OK explícito. El gate no es opcional: un dossier escrito sin revisión humana contamina strategy y copies.
1. Escribí `<cliente>/01-knowledge/dossier.md` con la estructura de `references/dossier-template.md` (7 secciones + Provenance + Historial). En Historial: fecha + fuentes usadas.
2. **Modo incremental:** si había dossier previo, no lo pises a ciegas — enriquecé (sumá lo nuevo, conservá lo válido) y escribí una entrada en `changelog.md` (qué se agregó/cambió y desde qué fuente nueva).
3. Corré la **QA checklist** (abajo) y arreglá lo que falle.
4. Cerrá con handoff: "Dossier en `…/dossier.md`. Huecos marcados: <(falta)/(dudoso)>. Próximo paso: `customer-strategy-builder <slug>` para la Parte 2."

## QA checklist (antes de cerrar)

- [ ] Las 7 secciones están y siguen la estructura de `references/dossier-template.md`
- [ ] §7 con catálogo de señales (cada una con fuente de datos y disponibilidad por país), señales descartadas y marco legal por país con URL oficial — **sin prioridad ni umbral** (eso es strategy §10)
- [ ] §4 con un cuadro por cada ICP (con Pains, Pain relievers, Solución que matchea)
- [ ] Cada Buyer Persona indica su ICP
- [ ] Ningún claim duro sin fuente o sin marca de incertidumbre
- [ ] **Ninguna decisión/priorización colada** (eso es de strategy)
- [ ] Claims duros (pricing, KPIs, casos) verificados contra ≥2 fuentes o marcados `(dudoso)`
- [ ] Tabla de Provenance completa + conflictos resueltos por trust hierarchy anotados
- [ ] `changelog.md` actualizado (si fue re-corrida)

## Gotchas

- **Describir, no razonar** es el error #1. Si te sale "el mejor ICP es…" → frená, va a strategy.
- **Posicionamiento real ≠ homepage.** El valor está en lo que el cliente NO dice en su marketing — sale de los transcripts.
- **Binarios no se leen.** La skill no accede a Drive ni lee PDF/xlsx/docx/pptx: antes de correrla, todo se convierte a `.md`/`.csv` dentro de `00-resources/` (ver `research-sources.md §A`).
- **Leé las fuentes internas primero y completas.** El fan-out web complementa y verifica, no reemplaza a los transcripts/forms.
- **Migración:** un dossier viejo con otra estructura (ej. Acme tiene 9 secciones distintas) se reestructura a las 7 canónicas SIN perder nuggets. Mapear, no reescribir de cero.
- **Multi-vertical:** si hay forms por vertical (ferias/misiones/Brasil), consolidá en un dossier, etiquetando qué aplica a qué ICP/segmento.
- **No personalices ni armes copies** — el dossier no escribe mensajes; solo describe.

## Qué hacer después

- `customer-strategy-builder <slug>` → `strategy.md` (Parte 2).
- Render del Google Doc "GTM Plan — <Cliente>" (dossier + strategy → `markuo-gdocs-styles`).

## Archivos

```
customer-dossier-builder/
├── SKILL.md                      # este archivo
├── references/
│   ├── frameworks.md             # reglas y marcos (embebidos)
│   ├── dossier-structure.md      # las 7 secciones + cómo se llena
│   ├── dossier-template.md       # esqueleto exacto del output (embebido)
│   ├── research-sources.md       # dónde minar por fuente
│   └── subagent-prompts.md       # prompts fan-out + synthesizer + verifier
└── knowledge/                    # textos fuente (Outbound Playbook, Jordan, Bell) — viajan con la skill
```
