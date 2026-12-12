# Notas para Claude (sesiones en la nube)

## Remotion (skill `remotion-motion-graphics`)
Remotion no puede descargar su propio Chrome aquí (remotion.media está bloqueado). Usa el Chromium preinstalado en todo comando `remotion render`, `remotion still` y `remotion compositions`:

    --browser-executable=/opt/pw-browsers/chromium --chrome-mode=chrome-for-testing

Usa el Chromium completo, no el `chrome-headless-shell`: solo el completo confía en el certificado del proxy y carga Google Fonts.

## HyperFrames (skills `hyperframes`, `hyperframes-cli` y relacionadas)
Funciona sin ajustes: `node <skills>/hyperframes/scripts/plugin-cli.mjs render --quality draft -o out.mp4` usa el Chrome y el FFmpeg del contenedor. Al crear proyectos pasa `--skip-skills` a `init` (las skills ya están en este repo). Su telemetría (posthog) está bloqueada por la red; es normal.

## earshot (skills `earshot` y `real-sound`)
El programa `earshot` se instala con el script de inicio del entorno `mis-skills`. Si falta: `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"`. Crear sonidos (`earshot make`) funciona solo con CPU y sin descargas. Escuchar (`describe`, `match`, `make --listen`...) necesita modelos de Hugging Face, que la red de este entorno no permite: no los prometas.

## openverse-sfx
La red del entorno `mis-skills` permite `api.openverse.org` (búsqueda) y `cdn.freesound.org` (descarga). Los resultados de Jamendo (música) usan otros servidores que la red puede bloquear: si una descarga de Jamendo falla, elige un resultado de Freesound. Las dependencias de Python (`librosa`, `matplotlib`) no vienen instaladas: `pip install librosa matplotlib`.
