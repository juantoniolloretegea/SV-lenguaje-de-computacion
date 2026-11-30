# Selector del Árbitro - Director CPU/GPU/TPU/NPU

El Selector elige un destino de cálculo compatible y disponible para una carga admitida, conforme a la política del Árbitro - Director. Su función es comparar recursos identificados y capacidades comprobadas, conservar la decisión y explicar los descartes.

## Funcionamiento delimitado

1. Recibe una solicitud identificada, una política y un inventario aportados por los componentes responsables.
2. Comprueba destino permitido, clase, residencia, disponibilidad, vigencia, memoria y cobertura de la carga exacta.
3. Elige el menor tiempo total estimado cuando la política solicita esa comparación y todos los candidatos aptos disponen de estimaciones comparables.
4. Si faltan estimaciones, aplica el orden explícito y declara esa limitación; no presenta esa decisión como prueba de superioridad temporal.
5. Devuelve el destino, criterio, referencia de capacidad y motivos de descarte. Los adaptadores revalidan y ejecutan; la observación permite cotejar el destino con el cálculo realizado.

El [Explorador Tensorial del SV](explorador-tensorial-sv/readme.md), subordinado al Selector, obtiene las observaciones de hardware. Su integración experimental se documenta por separado de los ensayos anteriores. La biblioteca de selección, por sí sola, no descubre hardware, reserva memoria, carga un modelo ni ejecuta sus operaciones. No admite reparto parcial implícito ni traslada una sesión con residencia obligatoria. GPU, TPU y NPU no tienen prioridad automática sobre CPU.

```mermaid
flowchart TD
    A["Solicitud y política del Árbitro - Director"] --> B["Inventario y capacidades comprobadas"]
    B --> C["Selector CPU/GPU/TPU/NPU"]
    C --> D["Decisión y motivos de descarte"]
    D --> E["Revalidación y ejecución mediante el adaptador"]
    E --> F["Resultado y telemetría vinculados a la solicitud"]
    F --> G["Cotejo de la decisión y del dispositivo utilizado"]
```

## Comprobaciones físicas documentadas

| Plataforma y carga | Destinos examinados | Resultado |
|---|---|---|
| Kaggle; Qwen3-8B Q4_K_M | [CPU Intel Xeon](../intel/xeon-kaggle-20261014/readme.md) / [GPU NVIDIA T4](../nvidia/tesla-t4/readme.md) | Ocho solicitudes gobernadas: tres CPU y cinco GPU. Las dos automáticas eligieron GPU. |
| Google Cloud; Helsinki-NLP/opus-mt-en-es | [CPU AMD EPYC 7B13](../amd/epyc-7b13/readme.md) / [TPU Google v5e](../google/tpu-v5e/readme.md) | Seis decisiones ejecutadas y dos rechazos lógicos. Las dos automáticas eligieron CPU al medir el recorrido completo instrumentado. |
| Kaggle; producto matricial, 16/10/2026 | [CPU y dos GPU NVIDIA T4](../nvidia/tesla-t4/ensayo-dos-gpu-20261016.md) | 120 resultados exactos, treinta decisiones y doce rechazos lógicos; identidad y selección individual de ambas GPU. |
| AMD Developer Cloud; producto matricial, 16/10/2026 | [CPU Intel Xeon Platinum 8568Y+](../intel/xeon-platinum-8568y-plus/readme.md) / [GPU AMD Instinct MI300X VF](../amd/instinct-mi300x-vf/readme.md) | 168 resultados exactos en dos ejecuciones, 36 decisiones y 24 rechazos lógicos. Recuperación del resultado GPU medida por separado. |
| Samsung Remote Test Lab; producto matricial, 16/10/2026 | [Galaxy S25 Ultra SM-S938B](../samsung/galaxy-s25-ultra-sm-s938b/readme.md) | Cuatro resultados CPU exactos y doce rechazos de solicitudes a aceleradores. GPU enumerada; ejecución GPU/NPU no acreditada. |

El contraste Kaggle con Qwen3-8B utilizó un perfil experimental del Árbitro - Director. La realización CPU/TPU conectó el mismo Selector con el adaptador de traducción. No se atribuye a ambos ensayos una integración productiva idéntica. Los informes posteriores identifican sus propias fuentes, dependencias y evidencias; sus resultados no se trasladan a las versiones anteriores.

## Código Rust identificado

La fuente de selección conservada en los dos ensayos con modelos del 14/10/2026 es idéntica: SHA-256 `2b6cd91da365f15ab314ea69ef6eeec1b12826ddf0de01fcca58191ef5afff05`.

- [Fuente utilizada en Kaggle](https://github.com/juantoniolloretegea/SV-motor/blob/32239f974af3a6367efd75d36ba984a6c2fc747e/laboratorio/ensayo-ia-y-observabilidad/modelos-de-ia/qwen/qwen3-8b-cuantizacion-q4_k_m-gguf/codigo/gobierno-20261014/selector/src/lib.rs).
- [Fuente utilizada en Google Cloud](https://github.com/juantoniolloretegea/SV-motor/blob/32239f974af3a6367efd75d36ba984a6c2fc747e/laboratorio/ensayo-ia-y-observabilidad/modelos-de-ia/helsinki-nlp/codigo/contraste-cpu-tpu/src/lib.rs).
- [Reproducción del ensayo CPU/GPU](https://github.com/juantoniolloretegea/SV-motor/blob/32239f974af3a6367efd75d36ba984a6c2fc747e/laboratorio/ensayo-ia-y-observabilidad/modelos-de-ia/qwen/qwen3-8b-cuantizacion-q4_k_m-gguf/codigo/gobierno-20261014/REPRODUCCION.md).
- [Reproducción del ensayo CPU/TPU](https://github.com/juantoniolloretegea/SV-motor/blob/32239f974af3a6367efd75d36ba984a6c2fc747e/laboratorio/ensayo-ia-y-observabilidad/modelos-de-ia/helsinki-nlp/codigo/contraste-cpu-tpu/LEAME-SV.md).

Los expedientes conservan las dependencias y licencias de cada adaptador. La selección es Rust; la realización física mantiene dependencias específicas: controlador CUDA y NVML en T4, PJRT/libtpu en TPU y HIP en MI300X VF. Las interfaces Android documentan por separado reconocimiento y ejecución. La identidad del Selector no convierte esas dependencias en Rust.

## Alcance de aplicación

El criterio de aplicación es que el SV gestione la ejecución de la carga. Incluye modelos ejecutados bajo su control y motores de traducción que apoyen consultas a IAs externas. La selección de los dispositivos de un servicio de IA externo corresponde a su proveedor.

Cada prueba acredita exclusivamente las operaciones y configuraciones descritas en su informe. El nombre de una clase de dispositivo no constituye evidencia de compatibilidad con todos sus integrantes.

[Volver al catálogo de hardware](../readme.md).

© 2026 Juan Antonio Lloret Egea. Algunos derechos reservados. | ORCID: 0000-0002-6634-3351 | Instituto Tecnológico Virtual de la Inteligencia Artificial para el Español™ (ITVIA) | IA eñ™ – La Biblia de la IA™ | ISSN 2695-6411 | Licencia Creative Commons Atribución-NoComercial-SinDerivadas 4.0 Internacional (CC BY-NC-ND 4.0).

