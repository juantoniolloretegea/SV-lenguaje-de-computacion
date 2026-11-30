# NVIDIA

Documentación de dispositivos NVIDIA examinados mediante el Selector del Árbitro - Director CPU/GPU/TPU/NPU.

| Dispositivo | Plataforma | Alcance comprobado |
|---|---|---|
| [Tesla T4](tesla-t4/readme.md) | Kaggle | Carga Qwen3-8B Q4_K_M en una GPU; [producto matricial y selección individual de dos T4](tesla-t4/ensayo-dos-gpu-20261016.md) en un ensayo posterior |

El ensayo con Qwen3-8B del 14/10/2026 utilizó la GPU de índice 0 y observó por separado la segunda T4. El ensayo del 16/10/2026 identificó y seleccionó individualmente ambos dispositivos para productos matriciales: obtuvo 120 resultados exactos entre CPU, GPU 0 y GPU 1. Las pruebas no acreditan ejecución distribuida entre tarjetas ni compatibilidad de otras GPU NVIDIA.

[Volver al catálogo de hardware](../readme.md).

© 2026 Juan Antonio Lloret Egea. Algunos derechos reservados. | ORCID: 0000-0002-6634-3351 | Instituto Tecnológico Virtual de la Inteligencia Artificial para el Español™ (ITVIA) | IA eñ™ – La Biblia de la IA™ | ISSN 2695-6411 | Licencia Creative Commons Atribución-NoComercial-SinDerivadas 4.0 Internacional (CC BY-NC-ND 4.0).

