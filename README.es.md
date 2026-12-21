# Guía de modelos de video IA (Diciembre 2026): Kling 4.5, Seedance 2.6, Muse Video 2 y HappyWan

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · **Español** · [Português](README.pt.md) · [한국어](README.ko.md)

Referencia técnica de especificaciones oficiales, límites de referencias multimodales y costos reales en créditos/USD de los cuatro modelos insignia de video IA de diciembre de 2026 disponibles en un solo espacio de trabajo en [MixVio AI](https://mixvio.ai/es/models).

## Tabla comparativa (verificada el 20/12/2026)

| Modelo | Proveedor | Duración | Resolución | Entradas y límites de referencias | Audio nativo | Edición / Extensión | Créditos MixVio (USD aprox. $0.027–$0.04/cr) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[Kling 4.5 Preview](https://mixvio.ai/es/models/kling-4-5)** | Kuaishou | **3–45 s** | Borrador 480p, 1080p HD | Texto (22,000 car.), fotograma inicial y final opcional | Siempre activo (diálogo multilingüe, SFX, música) | Borrador 480p → renderizado 1080p bloqueado | 6–311 créditos (5s 480p = 9 cr / ~$0.24–$0.36; 5s 1080p = 35 cr / ~$0.93–$1.40) |
| **[Seedance 2.6](https://mixvio.ai/es/models/seedance-2-6)** | ByteDance | **4–30 s** | 720p, 1080p, **4K nativo** | Texto, fotogramas inicio/fin o **50 ref.** (30 imágenes, 10 videos ≤30s, 10 audios ≤30s) | Activo por defecto (alternable) | Edición Video a Video (4–30s) + Extender | 31–1,266 créditos (5s 720p = 43 cr; 5s 4K = 171 cr / ~$4.56–$6.84) |
| **[Muse Video 2](https://mixvio.ai/es/models/muse-video-2)** | Meta | **4–30 s** | 720p (24 fps) | Texto (10,000 car.), foto inicial, **20 imágenes + 5 audios**; edición **1–5 videos** (≤30s) | Siempre activo (diálogo, SFX, ambiente) | Edición por instrucciones (1–5 videos) + continuación nativa | 7–173 créditos (4s = 7 cr; 5s = 9 cr / ~$0.24–$0.36; 10s = 17 cr / ~$0.45–$0.68) |
| **[HappyWan / Prime](https://mixvio.ai/es/models/happy-wan)** | Alibaba | **2–45 s** | 480p, 720p, 1080p | Texto (25,000 car.), inicio/fin o **70 ref.** (50 fotos, 10 videos ≤45s, 10 audios ≤45s) | Activo por defecto (30+ idiomas) | Edición guiada por texto y continuación | 4–315 créditos Standard (5–441 créditos Prime) |

En [MixVio AI](https://mixvio.ai/es/models) ves el costo exacto en créditos antes de generar, tus exportaciones son privadas por defecto y las ejecuciones fallidas devuelven los créditos automáticamente.
