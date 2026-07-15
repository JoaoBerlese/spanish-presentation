# CLAUDE.md — Reglas para construir esta presentación

> Estas son las **reglas permanentes** para el agente (Claude Code). Evitan el
> "drift" a lo largo de muchas iteraciones. El *qué* está en `IDEA.md`; aquí va el *cómo*.

## Idioma y voz
- **Todo el deck y el guión van en ESPAÑOL.**
- Registro **rioplatense**: voseo ("vos", "tenés", "jugarías"), natural y cercano.
- Nivel accesible (~A2/B1): frases cortas, presente/pretérito simples. Nada rebuscado.
- Tono **divertido y curioso**, nunca corporativo ni acartonado.
- Pasada "humanizadora": que suene **hablado**, no traducido ni pulido por una IA.

## Reglas de los slides
- **Máximo ~20 palabras por slide.** Lo demás se dice, va en el guión.
- Estética Presentation Zen: un titular fuerte + un apoyo visual (emoji o imagen).
- Cada slide es un bloque separado por `---` en `slides/el-pato.md`.
- Clases de tema disponibles (ver `themes/pato.css`):
  `title`, `center`, `curioso`, `statement`, `vocab`, `cierre`.
- Presenter notes al final de cada slide, dentro de `<!-- ... -->`, empezando por
  `Restan: ~MM:SS (Ds)` (tiempo restante del total de 5:00 + duración del slide).

## Sincronización (regla de oro del método)
Cuando cambia el contenido, se mueven JUNTOS:
- `slides/el-pato.md` (lo que se ve)
- `guion/guion.md` (lo que se dice)
- los presenter notes dentro del slide (señales de escenario)
Si tocás uno, revisá los otros dos.

## Datos: nada de inventar
Los hechos históricos (fechas, nombres) salen de `research/fuentes.md`. Si un dato
no está ahí, se busca y se cita antes de ponerlo en un slide.

## Build y validación
- Previsualizar: `bin/serve` → abre un servidor local con el deck.
- Exportar: `bin/build` → genera HTML, PDF y PPTX en `build/`.
- El PDF es más estricto que el HTML: revisar que nada se corte tras exportar.
- Node 25 + Marp CLI v4.4.1: funciona. (Usamos `npx`, sin instalación global.)

## Imágenes
- Preferir imágenes de **Wikimedia Commons** (libres) guardadas en `assets/`.
- Nada de imágenes remotas en el deck: rompen el PDF y el modo `--allow-local-files`.
- Ver la lista curada de imágenes en `research/fuentes.md`.
