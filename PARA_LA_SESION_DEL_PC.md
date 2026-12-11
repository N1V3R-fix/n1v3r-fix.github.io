# Para la sesión de Claude Code del PC (C:\DRAFTLAB)

Resumen preparado el 11-12-2026 en una sesión en la nube (solo ve el repositorio del sitio, no `draftlab`).
Pégalo en la sesión del PC. Nada de esto está publicado: los cambios están en la rama `claude/hopeful-clarke-tuqlj2`
del repositorio `N1V3R-fix/n1v3r-fix.github.io` (el sitio publicado sale de `main` y no cambió).

## 1. Urgente: la captura del sitio está desactualizada

`sitio/img/captura-draft.png` (la de la portada) todavía dice **"DRAFT HELPER"** y muestra solo 3 pestañas
(sin Rival). Cualquiera que entre al sitio ve el nombre antiguo.
- Volver a sacarla con `herramientas/captura_sitio.py --paso 1` con la versión actual (LockIn, 4 pestañas).
- `captura-equipos.png` y `captura-build.png` son aún más antiguas (diseño "Draft Lab", 480 × 860) y no se usan
  en ninguna página: sacarlas de nuevo si se quiere una galería (Draft · Equipos · Build · Rival) o borrarlas.

## 2. Cambios del sitio probados en la nube (hacerlos en `sitio/index.html` y `sitio/estilo.css`)

Ojo: `publicar_sitio.py` borra de `publicacion/` lo que no esté en `sitio/`, así que van en `sitio/`. Para traerlos,
en `publicacion/`: `git fetch origin claude/hopeful-clarke-tuqlj2` y luego
`git diff main FETCH_HEAD -- index.html estilo.css` (o copiar esos dos archivos de la rama a `sitio/`,
revisando antes que `sitio/` no tenga cambios más nuevos).

- **Vista previa al compartir el enlace** (Discord, WhatsApp): etiquetas `og:*`, `twitter:card` y `theme-color`
  en `index.html`. Usa `img/icono.png` (la tortuga). Si se quiere una imagen más grande (1200 × 630 con el logo y
  una captura), agregarla y cambiar `og:image` + `twitter:card` a `summary_large_image`.
- **Datos que se actualizan solos**: la portada lee `datos/version.json` y pone el número de partidas, el parche y
  la fecha ("Estadísticas del parche 16.23, actualizadas el 7 de diciembre"). Si no puede leerlo, queda el texto fijo.
- **Ayuda para el aviso de Windows**: un desplegable bajo el botón de descarga con los dos pasos
  ("Más información" → "Ejecutar de todas formas") y por qué aparece. En español e inglés.
- **Arreglo de estilo**: la nota bajo el botón ("Gratis · Windows 10 y 11 …") salía a 19 px porque `.heroe p`
  le ganaba a `.nota`; ahora es `.heroe p.nota` (14 px, como se quería).
- Probado con Chromium: sin errores en la consola, en los dos idiomas.

## 3. Publicación: evitar commits repetidos

El 2-12-2026 hubo commits con el mismo `generado` (13:17 tres veces, 21:40 dos, 19:33 dos). Cada uno vuelve a
subir `estadisticas.json` (3,4 MB). Propuesta para `herramientas/publicar_sitio.py`: si `git status --porcelain`
está vacío después de copiar, no hacer commit ni push. Y si solo cambió `generado` pero no el contenido, tampoco.

## 4. Dato medido: la mayoría de los matchups tienen pocas partidas

Con las estadísticas publicadas (16.23, 240.000 partidas):

| Rol | Matchups | Con < 100 partidas | Con < 30 | Con 400+ |
| --- | ---: | ---: | ---: | ---: |
| Top | 4.338 | 2.852 (66 %) | 1.388 | 124 |
| Jungla | 3.664 | 2.288 (62 %) | 746 | 182 |
| Mid | 3.656 | 2.366 (65 %) | 1.180 | 248 |
| ADC | 1.808 | 1.074 (59 %) | 440 | 282 |
| Support | 2.684 | 1.662 (62 %) | 790 | 314 |

El suavizado ya los acerca a 0, pero el usuario no ve cuánto confiar en cada número. Ideas:
- Una marca chica de confianza junto a "+0,4 vs Jinx" (por ejemplo un punto tenue o "pocas partidas" en el título
  emergente) cuando el matchup tiene menos de ~100 partidas.
- La idea que ya estaba en "Pendiente 9": acercar los matchups con pocas partidas al promedio de su clase
  (asesino contra mago) en vez de a 0. Con estos números afectaría a ~60 % de los matchups.

## 5. Ideas nuevas para la app (para conversar con el usuario antes de hacerlas)

1. **Curva de poder de las dos composiciones** en Equipos: un gráfico simple inicio / mitad / final de partida con
   el atributo de escalado que ya existe (`esc`). Sigue la regla de "poco texto, más gráficos".
2. **Modo dúo**: si juegas con un amigo, sugerir picks que combinen con su campeón (ya están las sinergias).
3. **Inicio de parche**: con pocas partidas del parche nuevo, mezclarlas con las del anterior con un peso que baje
   a medida que llegan partidas nuevas.
4. Pendientes que ya estaban en CLAUDE.md: pool manual por rol, lista propia de bans, razón de cada objeto
   situacional (antisanación), columnas `poke` y `split` en `atributos.csv`.

Recordar las reglas del proyecto: solo lectura del cliente, nada de analítica ni conteo de uso (el usuario lo
rechazó el 3-12-2026), y no correr `probar_escritorio.py` con una partida abierta.
