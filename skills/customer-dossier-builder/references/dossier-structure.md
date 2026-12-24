# Estructura del dossier — qué va en cada sección

> El dossier es la **Parte 1 (Descriptiva)** del GTM Plan: secciones 1-7 + Provenance + Historial.
> **Estructura exacta de output:** `references/dossier-template.md` (embebido en la skill). NO inventes secciones.
> Recordá la regla de corte: acá solo se **describe**; nada de decisiones (eso es strategy).
> (Ref. interna Markuo opcional, no requerida: guía de validación en Notion `37af3566…`.)

Por cada sección: de qué fuente sale típicamente, qué va, y qué cuidar.

## 1. Contexto

Fuente: web (`/about`, homepage) + `forms/` (form de contexto) + transcripts.

- **Posicionamiento público vs real** — público = cómo se presentan al mercado; **real** = lo que de verdad venden y por qué ganan. El real sale de los transcripts (cómo hablan de por qué ganan), NO del marketing. Es lo más valioso de la sección.
- Razón social / sedes / web.
- Modelo de ingresos + deal size promedio.
- Presencia geográfica (mercados servidos hoy).
- Estructura del equipo (tamaño, composición, roles clave).
- Proceso comercial actual (de dónde vienen los leads, quién atiende, ciclo).
- Qué funciona hoy / qué no funciona.
- Casos de éxito con números.

## 2. Soluciones

Fuente: `forms/` (forms de soluciones) + decks/one-pagers en `content/` + web (`/product`, `/pricing`).

Catálogo de lo que vende. Por cada solución: **qué es · caso de uso (problema → solución → resultado, con ejemplo real) · cómo se entrega · pricing · diferenciador**. Más:
- Stack / arquitectura (si aplica).
- **Limitaciones / qué NO hace** — clave para no prometer de más en los copies después.

## 3. Competencia

Fuente: research web (Competitive Intelligence sub-agent) + transcripts.

- Tabla de competidores: nombre · tipo (directo/indirecto) · web · LinkedIn · fortalezas · dónde gana el cliente frente a él.
- Oportunidad de mercado (el hueco que nadie cubre bien / white space).
- Por qué se ganan o pierden deals típicamente (win/loss).

## 4. ICP — **un cuadro por ICP**

Fuente: `forms/` (forms de ICP-BP, a menudo uno por vertical) + transcripts.

La mayoría de clientes tiene **varios ICPs** → un cuadro por cada uno (ICP 1, ICP 2, ICP N). Campos por cuadro:
- Industria / sub-industria
- Tamaño (empleados / facturación)
- Geografía
- Filtros duros (eliminatorios)
- Filtros blandos (señales que suman, no eliminan)
- Criterios observables / verificables (lo público y scrapeable)
- **Pains** (dolores principales del tipo de empresa)
- **Pain relievers** (qué los alivia)
- **Solución que mejor matchea** (cuál del catálogo §2)

Nota: pains/pain relievers son **descriptivos**, NO filtros — van como campos propios, no dentro de los blandos. La "solución que matchea" también se registra como columna en TAM (§8 del strategy) — son la misma verdad en dos vistas.

## 5. Buyer Persona — una tabla por persona, indicando su ICP

Fuente: `forms/` (ICP-BP) + transcripts (VoC: cómo hablan, qué les duele).

2-3 roles decisores **por ICP**. Campos por persona:
- **ICP al que pertenece**
- Cargos + variaciones
- Departamento
- A quién reporta
- KPIs principales
- **Objetivos** (qué busca lograr)
- Día a día
- Estilo de comunicación
- Dolores (operativos / estratégicos / personales / financieros)
- **Qué valora en una solución** (pain relievers)
- **Objeciones comunes**
- Su rol en la decisión (decisor / champion / influencer / usuario)

## 6. Buyer Journey

Fuente: transcripts + forms.

- Cómo investiga antes de comprar.
- Stakeholders que intervienen y su rol.
- Timeline típico del proceso de compra.
- Criterios de evaluación.
- Disparadores de compra (resumen de qué evento gatilla la búsqueda; el catálogo completo va en §7).

## 7. Señales

Fuente: Dollar-Pain Scanner + Transcript Miner (lo que el cliente ya usa o descartó) + prompts/briefs de campañas previas si existen.

Catálogo **descriptivo** de señales observables. Solo describe: qué indica la señal, cómo se ve, de dónde se saca el dato y en qué países existe la fuente. **Nada de prioridad, umbral ni "esta es la mejor"** — eso se decide en `strategy.md §10` (matriz de señales priorizadas).
- **7.1 Catálogo:** una fila por señal — nombre · qué indica (dolor o timing) · evidencia observable · fuente de datos (tool / URL / registro público) · disponibilidad por país · ICP/BP al que aplica · ejemplo real · confianza.
- **7.2 Descartadas:** señales que se evaluaron y no sirven, con el motivo (evita que se vuelvan a proponer).
- **7.3 Marco legal y regulatorio:** por país (norma, vigencia, qué obliga, implicación para el pitch, URL oficial) y por industria/convenio dentro de cada país. Es el insumo de la señal regulatoria.

Cuidar: cada señal necesita una **fuente de datos concreta** (si no se puede nombrar de dónde sale, es un deseo, no una señal); la disponibilidad cambia por país (ej. registros judiciales públicos existen en un país y no en otro).

## Provenance (interno — no se presenta al cliente)

Tabla: Claim · Fuente · Fecha. Una fila por cada claim duro (pricing, KPIs, casos con números, razón social, competidores). Es el QA del dossier. Acá también se anota cualquier conflicto entre fuentes y cómo se resolvió por trust hierarchy.

## Historial del dossier

Append-only. Primera entrada: fecha + de qué fuentes se generó (qué transcripts/forms/web). En re-corridas, una entrada por enriquecimiento (qué se agregó y desde qué fuente nueva). Espejado en `changelog.md`.
