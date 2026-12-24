# Fuentes de research — dónde minar y qué extraer

> Mapa de fuentes para los sub-agentes de fan-out. Para cada fuente: qué extraer, a qué sección del dossier alimenta, y su trust-tier (ver `frameworks.md §2`). **Contenido embebido** (adaptado de `coreyhaines31/marketingskills`, `b2b-sales-closer/01-prospect-research` y la jerarquía de datos de Doug Bell — son créditos, no dependencias de runtime).

> Importante: estamos investigando **al cliente de Markuo** (su negocio, mercado y compradores) para armar SU dossier — NO a una cuenta prospecto individual. La unidad de análisis es la empresa-cliente y su mercado.

## A. Fuentes internas (las primeras y más confiables)

| Fuente | Qué extraer | Alimenta | Tier |
|---|---|---|---|
| `00-resources/transcripts/` (kickoff, weeklies, deep-dive 0.7) | VoC: posicionamiento real, pains de sus clientes, casos, cómo venden, qué funciona/no, vocabulario, money quotes | §1, §2, §4, §5, §6 | voz |
| `00-resources/forms/` (contexto, soluciones, ICP-BP por vertical) | Datos estructurados que el cliente declaró: soluciones, pricing, ICPs, personas | §1-§6 | voz |
| `00-resources/content/` (decks, one-pagers, casos, pricing, comparativos, análisis legales) | Casos con números, pricing oficial, posicionamiento, competidores, marco legal | §1, §2, §3, §7 | voz/acción |
| `00-resources/lists/` (bases que comparte el cliente) | Qué segmentos/cuentas considera target — pista de ICPs reales (lo que hacen, no lo que dicen) | §4 | acción |

Las internas se leen **primero y completas**. El fan-out web complementa y verifica, no reemplaza.

> **Binarios.** La skill no lee Drive ni PDF/xlsx/docx/pptx. Todo lo que el cliente comparte en esos formatos se **convierte a `.md`/`.csv` dentro de `00-resources/` antes de correr la skill** (una sección por pestaña/slide, encabezado con fuente + id + fecha). Lo pesado (videos, pptx de 60 MB) se linkea por id en `00-resources/README.md`; el texto extraído sí se versiona.

## B. Web pública del cliente (Public Web Intelligence)

| Fuente | Qué extraer | Alimenta | Tier |
|---|---|---|---|
| Homepage + `/about` | Posicionamiento público, razón social, sedes, equipo | §1 | voz |
| `/product` `/solutions` `/pricing` | Catálogo de soluciones, pricing público, diferenciadores | §2 | voz |
| `/customers` `/case-studies` | Casos con logos y números, verticales servidas | §1, §2 | acción |
| LinkedIn de la empresa | Headcount real, crecimiento, contenido, foco actual | §1 | acción |
| **Job postings** (careers, LinkedIn Jobs) | Admisiones de pain (qué roles abren = dónde duele), foco de inversión, tech stack | §1, §3 | acción (3er orden) |
| Prensa / funding / news | Eventos recientes, etapa, momentum | §1 | acción |

## C. Competencia (Competitive Intelligence)

| Fuente | Qué extraer | Alimenta | Tier |
|---|---|---|---|
| Webs de competidores | Offerings, pricing, posicionamiento | §3 | voz |
| G2 / Capterra / reviews | 3★ primero (tradeoffs honestos), 1★ (failure modes), 5★ (proof points). Qué piden los usuarios | §3, §5 | acción |
| Comparaciones "X vs Y" (web, foros) | Dónde el cliente gana/pierde, white space | §3 | voz |
| LinkedIn de competidores | Tamaño, foco, mensajería | §3 | acción |

## D. Dollar-Pain / triggers (Dollar-Pain Scanner)

Eventos costosos y disparadores del **mercado del cliente** (lo que les pasa a SUS compradores), últimos ~18 meses. Fuentes de 3er orden (alta diferenciación, ver Bell):

| Fuente | Qué extraer | Alimenta | Tier |
|---|---|---|---|
| Legal filings, lawsuits, layoffs, shutdowns | Eventos costosos que crean urgencia en el segmento | §4 (pains), §7 (señales) | acción (3er orden) |
| Directorios industriales / bases de asociaciones | Estructura del segmento, tamaño, criterios | §4 | acción (2°) |
| Permits, patentes, grants, licitaciones | Señales de actividad/intención públicas | §4, §7 | acción (3er orden) |
| Patrones estacionales / vencimientos de contrato | Timing de compra | §7 | cross-cutting |
| Leyes, decretos, reformas laborales, convenios colectivos (sitios oficiales) | Marco regulatorio por país e industria: qué obliga, desde cuándo, implicación para el pitch | §7.3 | acción (registro público) |

## E. Watering holes (opcional, si el ICP del cliente vive ahí)

Solo si aporta señal real para los compradores del cliente. Guía por tipo de ICP:

- **Reddit** — subreddits del rubro; buscar "frustrated with", "alternatives to", "tool recommendations". Pains en crudo.
- **Hacker News** — ICP técnico; "Show HN" de competidores, debates de pricing/arquitectura.
- **YouTube comments** — en demos/tutoriales del rubro: confusiones, edge cases, objeciones.
- **SparkToro / podcasts / influencers** — dónde pasa tiempo el ICP (insumo para §6, no para el dossier core).

## Reglas de extracción (todas las fuentes)

1. **Verbatim cuando importa** — money quotes, números, nombres, fechas. Concreto > vago (Gold Standard 7).
2. **Cada hallazgo lleva su fuente + fecha + trust-tier** → alimenta la tabla de Provenance.
3. **Cruzá** — un dato duro de una sola fuente se marca `(dudoso)` hasta verificar con una segunda (ver Verificación adversarial).
4. **No personalices ni decidas** — solo describí lo que la fuente dice del cliente/su mercado.
