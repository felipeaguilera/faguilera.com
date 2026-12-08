# AGENTS.md: faguilera.com

Sitio personal de Felipe Aguilera (Astro 4, Netlify desde `main`). Ensayos, reseñas de cine y notas, en inglés y español. Contexto técnico en `SPEC.md`; algunas partes de ese archivo son de la migración inicial y ya no aplican (deploy primera vez, DNS, importación de 3 artículos).

## Cómo trabajamos

Felipe aprueba, el agente implementa. No hacer commit ni push: Felipe corre `C:\EVO\EVO-Dev\commit.ps1 faguilera.com "mensaje"`.

Planificar antes de programar. Para cualquier cambio que toque más de un archivo o meta un servicio externo, escribir el plan y esperarlo aprobado.

Antes de trabajar: `git fetch` y confirmar que HEAD coincide con `origin/main`. Si el remoto va adelante, parar y avisar.

Idioma español para comentarios y commits. Sin em dash.

## Marca y tipografía

Una marca, dos modos. Paper (papel y tinta) para el sitio, viajes y ensayos. Screen (oscuro sobre el still) para el encabezado de las reseñas de cine. No hay tercer modo.

- Fraunces: títulos.
- Literata: texto.
- Courier Prime: rótulos, fechas, etiquetas, botones, números de sección.
- Acento naranja `#c0461f`.

Fuente de la decisión: `C:\EVO\EVO-Lab\20-29 Clients\21.14 FAguilera\202612-FA-SiteTypography\FA-SiteTypography-SPEC.md`.

Reseñas: el título con " Review: " se separa en el kicker `Review · Película` (`.t-kick.t-film`) y el titular. Las reseñas en español aún no tienen kicker.

## Contenido

- Artículos en `src/content/notebook/*.md` (inglés) y `src/content/notebook/es/*.md` (español). `draft: true` no se publica.
- El texto de Felipe no se reescribe. Cualquier texto que proponga el agente se marca como propuesta en el chat antes de entrar.
- Imágenes en `public/assets/images/`. La carpeta pesa más de 400 MB: no copiarla entera a sandboxes.

## Reglas técnicas de la casa

1. Ordenar explícitamente cualquier lista que salga de leer un directorio (Windows y Linux ordenan distinto).
2. Fin de línea: los archivos del working tree están en CRLF y el repo aún no tiene `.gitattributes`. Al editar, conservar el fin de línea del archivo. Agregar `.gitattributes` solo en un commit aparte, nunca mezclado con contenido.
3. Los scripts que regeneran datos son idempotentes.
4. Verificar el formato real de las imágenes, no la extensión.
5. Los JPG pesados para web se comprimen antes de publicar (ver `EVO-Dev/AGENTS.base.md`, regla 9); los PNG nunca.
6. No agregar dependencias sin necesidad. No mover el bilingüe a un sistema i18n.

## Build y revisión

No instalar sobre el repo montado. Copiar sin `node_modules`, `.git` ni `dist` a un directorio propio en `/tmp`, correr `npm ci` y `npx astro build`. En producción las imágenes pasan por `/.netlify/images?url=`; para revisar localmente, servir `dist` traduciendo esa ruta a la imagen original. Revisar a 390 y 1280 px.

## Antes de dar algo por terminado

- [ ] El build pasa sin errores
- [ ] `git diff --stat --ignore-all-space` muestra solo lo que tocaste
- [ ] Revisaste las páginas afectadas abiertas en el navegador, no solo el build
