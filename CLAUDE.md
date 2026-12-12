# Notas para Claude (sesiones en la nube)

## Remotion (skill `remotion-motion-graphics`)
Remotion no puede descargar su propio Chrome aquí (remotion.media está bloqueado). Usa el Chromium preinstalado en todo comando `remotion render`, `remotion still` y `remotion compositions`:

    --browser-executable=/opt/pw-browsers/chromium --chrome-mode=chrome-for-testing

Usa el Chromium completo, no el `chrome-headless-shell`: solo el completo confía en el certificado del proxy y carga Google Fonts.
