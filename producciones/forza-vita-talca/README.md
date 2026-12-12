# FORZA VITA · «Muy pronto en Talca»

Video vertical 9:16 de 10 s hecho con las skills de open-higgsfield (`video-director` + `google-colab-runner`).

| toma | tiempo | qué pasa | modelo |
|---|---|---|---|
| s01 (imagen) | — | se agrega al chico moreno atlético saliendo por la puerta, en la foto real de la tienda | Qwen-Image-Edit 2511 |
| s01 (video) | 0–3 s | camina hacia la cámara y se detiene en plano medio | LTX-2.5 imagen→video |
| voz | — | «Muy pronto en Talca, algo nuevo está por llegar para el cuidado de la salud y bienestar de todos.» | Chatterbox Multilingual (español) |
| s02 | 3–10 s | habla a cámara con los labios sincronizados con la voz | LTX-2.3 lip-sync |

## Cómo generarlo en Google Colab
1. Abre `dist/forza-vita-talca-google-colab/forza-vita-talca.ipynb` en Google Colab.
2. Entorno de ejecución → Cambiar tipo → **A100** (recomendado; L4 de 24 GB puede quedarse corta con LTX 22B).
3. Sube `dist/forza-vita-talca-google-colab-assets.zip` cuando el cuaderno lo pida.
4. Deja `MODE = package` y ejecuta todas las celdas. Descarga ~116 GB de modelos (~30 min) y luego renderiza.
5. Al final descarga `forza-vita-talca-google-colab-outputs.zip` y desconecta el entorno (Colab cobra mientras está conectado).

Con ese zip se hace aquí el montaje final: unión de las 2 tomas y subtítulos quemados.

## Archivos de entrada
- `inputs/tienda_9x16.png`: recorte vertical de la foto de la tienda.
- `inputs/voz_referencia.wav`: voz a imitar. Es un clip CC0 de Freesound («Hombre 1 hablando», ID 364033) limpiado y normalizado. Es mejor reemplazarlo por 10–15 s de la voz que quieras (por ejemplo, la tuya) y volver a empaquetar.

Uso interno (prueba). Los pesos de LTX-2 están bajo la Lightricks LTX-2 Community License (no OSI).
