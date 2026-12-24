# Informe de mercado y competidores · skill de Markuo para Claude Code

La skill que usa Markuo para armar el informe de una empresa B2B: contexto, soluciones, competidores, perfil de cliente ideal, buyer personas, recorrido de compra y señales. Claude la sigue paso a paso: lee el material que le dejes, investiga en internet, te muestra lo que encontró y te pide validación antes de escribir cada parte.

## Instalación (una sola vez)

1. Abrí en Visual Studio Code tu carpeta de trabajo y abrí Claude Code.
2. Pedile a Claude, tal cual:

   > Cloná https://github.com/Markuo-GTM/skill-pontotel-informe-mercado.git en la carpeta `.claude/skills/outbound` de este proyecto y avisame cuando esté.

3. Escribí `/reload-plugins` en el chat (o cerrá y abrí Claude Code). La skill queda disponible como `/outbound:customer-dossier-builder`.

Si Claude pregunta si confiás en la carpeta, respondé que sí: sin eso no carga las skills.

## Cómo pedir el informe

Antes de correrla, dejá en tu carpeta el material que quieras que lea: notas de reuniones con prospectos, el buyer persona, material de producto y cualquier documento del mercado que tengas. Cuanto más material real tenga, mejor sale.

Después pedile, por ejemplo:

> Usá /outbound:customer-dossier-builder para armar el informe de Pontotel enfocado solo en México: competidores, qué tiene cada uno y qué tan saturado está el mercado.

El resultado es un archivo `dossier.md` con las siete secciones. Si un texto de la skill menciona carpetas como `dpto-fulfillment/Customers/<cliente>/`, es la estructura interna de Markuo: en tu caso es simplemente tu carpeta de trabajo. La skill también nombra un paso siguiente (`customer-strategy-builder`) que no está en este repositorio; el informe se completa sin él.

## Contenido

```
.claude-plugin/plugin.json                nombre del plugin (outbound)
skills/customer-dossier-builder/          la skill: SKILL.md y sus referencias
```
