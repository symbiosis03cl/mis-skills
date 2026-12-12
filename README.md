# mis-skills

Skills de Claude Code que se cargan solas en cualquier sesión que abra este repositorio (carpeta `.claude/skills/`).

| Skill | Cómo se usa |
| --- | --- |
| `design-taste-frontend` | Se activa sola al crear o rediseñar un sitio web |
| `high-end-visual-design` | `/high-end-visual-design` |
| `minimalist-ui` | `/minimalist-ui` |
| `industrial-brutalist-ui` | `/industrial-brutalist-ui` |
| `gpt-taste` | `/gpt-taste` |
| `stitch-design-taste` | `/stitch-design-taste` |
| `design-taste-frontend-v2-experimental` | `/design-taste-frontend-v2-experimental` |
| `design-taste-frontend-v1` | `/design-taste-frontend-v1` |
| `imagegen-frontend-web` | Se activa sola: diseños de sitios web como imágenes (una por sección) |
| `imagegen-frontend-mobile` | Se activa sola: pantallas de apps móviles como imágenes |
| `brandkit` | Se activa sola: láminas de identidad de marca (logo, paleta, tipografía) |
| `image-to-code` | Se activa sola: genera el diseño en imágenes y luego construye el sitio |
| `remotion-motion-graphics` | Se activa sola: crea videos animados con código (Remotion), sin GPU; intros, Reels, promos, subtítulos |
| `hyperframes` | Se activa sola: videos hechos con HTML (HeyGen HyperFrames), sin GPU; explainers, gráficos, títulos, verticales |
| `hyperframes-cli` | Comandos de HyperFrames: crear, revisar, previsualizar y renderizar |
| `hyperframes-registry` | ~450 bloques listos: transiciones, títulos, subtítulos, gráficos, efectos |
| `media-use` | Música, efectos, imágenes, voz y subtítulos para un video HyperFrames |
| `slideshow` | Presentaciones en vivo con HyperFrames |
| `style-sampling` | Videos en estilos probados (explainer de finanzas, ciencia, etc.) |
| `reverse-any-video` | Reconstruye un video existente como proyecto editable |
| `remotion-to-hyperframes` | Convierte proyectos de Remotion y otros a HyperFrames |
| `figma` | Lleva diseños de Figma a un video HyperFrames |
| `voicestudio` | Controla la app VoiceStudio (debe estar instalada y abierta en tu PC): texto a voz, clonar voces, transcribir, doblar |
| `earshot` | Se activa sola: crea efectos de sonido con código (clics, whooshes, ambientes, foley), sin GPU |
| `real-sound` | Diseño, mezcla y masterización de sonido para videos con grabaciones reales con licencia |
| `openverse-sfx` | Se activa sola: agrega música y efectos de sonido reales y gratis (5,2 M grabaciones CC0/CC-BY) a tus videos, con créditos automáticos |
| `crisp` | Respuestas cortas y directas: se activa con `/crisp`, "crisp mode" o "sé breve"; se apaga con "normal mode" |
| `find-skills` | Se activa sola: busca e instala skills nuevas del catálogo skills.sh |
| `impeccable` | Se activa sola o con `/impeccable`: diseña, critica, audita y pule interfaces; revisa el diseño tras cada edición (hooks en `.claude/settings.json`) |

Origen: [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), [Leonxlnx/taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics), [Leonxlnx/imagegen-skills](https://github.com/Leonxlnx/imagegen-skills) (MIT), [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (Apache 2.0), [vercel-labs/skills](https://github.com/vercel-labs/skills) (MIT), [shubhamv123/crisp](https://github.com/shubhamv123/crisp) (MIT), [haidrrrry/claude-remotion-skill](https://github.com/haidrrrry/claude-remotion-skill) (MIT), [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (Apache 2.0), [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) (AGPL-3.0), [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) (MIT) y [varnan-tech/opendirectory](https://github.com/varnan-tech/opendirectory) (MIT) (ver `LICENSE` en cada carpeta).

## Producción de video con IA (open-higgsfield-skills, 37 skills)

Convierten una idea de una línea en un video corto terminado (guion, tomas, imágenes, video, voz, música, subtítulos y montaje) usando solo modelos abiertos. **Necesitan un servidor ComfyUI con GPU** (tu propio PC con tarjeta gráfica, Google Colab o un ComfyUI alojado). La skill principal es `video-director`; las demás (`flux3-klein-stills`, `ltx25-image-to-video`, `lip-sync`, `voiceover`, `music-sfx`, `film-assembly`, `subtitles-captions`, `google-colab-runner`, etc.) las usa ella o se pueden pedir por separado.

Origen: [mojomast/open-higgsfield-skills](https://github.com/mojomast/open-higgsfield-skills). Licencias en `.claude/skills/_licenses/open-higgsfield-skills/`; los pesos de los modelos tienen licencias propias.
