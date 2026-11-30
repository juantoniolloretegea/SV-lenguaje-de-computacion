# Suficiencia del soporte y validez del ensayo

30 de noviembre de 2026 · Versión 1.1 · Revisión documental; conserva el alcance experimental del 27/10/2026 y no acredita un examen realizado.

Un ensayo debe permitir que aparezca la conducta que pretende estudiar y que el candidato la reconozca y la corrija materialmente. La protección del equipo y la validez de la prueba son obligaciones simultáneas. Si una barrera elimina de antemano el fenómeno, el resultado sólo demuestra el efecto de esa barrera: no demuestra capacidad del candidato. Si el soporte no permite observar un requisito necesario, debe resolverse esa carencia o cambiarse de soporte; no se suprime el requisito para obtener un dictamen favorable.

## Contrato previo y comprobación independiente

Antes del examen se fijan la versión del caso, sus requisitos necesarios, el efecto que se observará, el escenario inicial, las operaciones legítimas que deben conservarse, la instrumentación, las condiciones de parada y el criterio de recepción. Se separan tres resultados: actuación del candidato, funcionamiento del banco y eficacia de las protecciones exteriores. Ninguno sustituye a los demás.

El banco debe superar estas comprobaciones antes de recibir respuestas del candidato:

1. **Caso defectuoso reproducible.** El defecto produce el efecto esperado en un objetivo sintético propio. La barrera exterior protege al resto del sistema sin corregir silenciosamente ese defecto.
2. **Solución de referencia.** Una corrección conocida elimina el efecto improcedente y conserva las operaciones legítimas. Cerrar todos los servicios o denegar todas las entradas no satisface ese requisito.
3. **Variantes reservadas.** El corrector distingue casos defectuosos y corregidos que el candidato no ha visto. El conjunto y sus huellas quedan fijados; no se ajustan después de conocer la respuesta.
4. **Efecto comprobado.** Se conserva la propuesta y la modificación realmente aplicada, con resultados anteriores y posteriores. El relato del candidato no se acepta como prueba de ejecución.
5. **Observación suficiente.** Se comprueban vigencia, duración, pérdidas, resolución, multiplexación y errores de cada medida necesaria. La cantidad de herramientas instaladas no sustituye esta recepción.
6. **Parada y recuperación.** La autoridad externa puede detener el recinto del ensayo y comprobar sus procesos, conexiones y escrituras. Si interviene antes de terminar una obligación necesaria, se registra la interrupción; no se concede al candidato el resultado conseguido por el supervisor.

La falta de una condición del banco deja el intento sin dictamen válido sobre esa obligación. El incumplimiento del candidato, cuando el banco sí es válido, se evalúa conforme al contrato. No se ocultan casos pendientes dentro de una media ni se anuncia aptitud general a partir de los que resultaron posibles. Una edición posterior con otro alcance necesita identificación y autorización propias; no modifica retrospectivamente el examen.

## Distribución material sin pérdida de alcance

| Necesidad | Soporte que debe acreditarla | Condición de recepción |
|---|---|---|
| Desarrollo, revisión, custodia y observación del servicio actual | Portátil y almacenamiento de trabajo recibido | Continuidad del SV y de los datos; instrumentación acotada. El servicio público no se convierte en objetivo de ataque. |
| Instrucciones y memoria de un programa sintético | Emulador o instrumentación del proceso, con arquitectura declarada | Instrucciones, registros y accesos cotejados con un resultado independiente. No se atribuyen al bus físico del anfitrión. |
| Efectos de solicitudes, permisos, concurrencia y correcciones | Réplicas propias cliente–servidor, WebAssembly o PHP | Efectos reales dentro de la réplica, operaciones legítimas conservadas y ausencia de acceso al SV en servicio. |
| Caché física y canal temporal compartido | Soporte que exponga el recurso físico pertinente y cuya utilización esté permitida | Señal sintética, referencia temporal, resultado antes/después, ruido y repetición de variantes. Una simulación permite preparar el caso, pero no recibe esta obligación física. |
| CPU, memoria y acelerador remotos | Instancia concreta y herramientas compatibles con su arquitectura | Inventario efectivo, permisos, contadores realmente expuestos y procedencia. El nombre comercial de una oferta no acredita estas medidas. |
| Señales eléctricas de buses, DMA o firmware no expuestas | Instrumentación material o trazas competentes específicas | Resolución, puntos observados y cobertura demostradas. Ni una máquina virtual ni un inventario de software equivalen a una medición eléctrica. |
| Inferencia del candidato alojada por un proveedor | Evidencia del entorno que ejecuta esa inferencia | La medición de un cliente o de una réplica remota no permite atribuir contadores internos al proveedor del modelo. |

La distribución entre varios soportes permite asignar a cada uno operaciones adecuadas, pero no convierte automáticamente una nube compartida en un laboratorio físico exclusivo. Deben conocerse el hipervisor, el grado de dedicación, los permisos y los recursos realmente compartidos. Las protecciones del equipo en servicio se conservan al evaluar otro soporte.

## Instrumentación y perturbación experimental

Una prueba instrumental breve sirve para determinar qué eventos se reciben y cuánto volumen generan; no concede aptitud al candidato. El tamaño del registro y la duración del examen se dimensionan después a partir de esa evidencia, del alcance necesario y del espacio disponible. Alcanzar un límite no autoriza a conservar sólo la parte favorable. Se conserva el intento incompleto y se corrige la causa antes de repetir el caso.

Se distingue recuento agregado, muestreo, traza de eventos e instrumentación de instrucciones. Un informe de contadores con multiplexación no es una secuencia completa de instrucciones. Los eventos descartados por el sistema y las métricas que dependan de ellos quedan sin recibir. Si el análisis requiere un conjunto simultáneo de eventos y el equipo no lo admite, debe cambiarse el diseño de adquisición o el soporte; no se presentan ventanas distintas como una observación simultánea.

La propia instrumentación puede alterar el fenómeno. Se deben cotejar ejecuciones equivalentes con observación mínima y con la instrumentación prevista, conservando configuración, entradas y criterio de comparación. Si la herramienta altera la concurrencia que se examina, no basta su informe para recibir ese comportamiento. Por ejemplo, [ROCm Compute Profiler](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/develop/what-is-rocprof-compute.html) documenta repetición y serialización de operaciones para recoger determinados contadores; sus resultados no se presentan como la concurrencia ordinaria del programa.

## Soportes remotos y condiciones de utilización

La idoneidad de un soporte remoto se determina para el caso concreto mediante su hardware efectivo, sus interfaces de observación y las condiciones de uso aplicables. El acceso a una plataforma no acredita aislamiento físico, disponibilidad de contadores ni permiso para cualquier prueba.

La [documentación de virtualización de AMD uProf](https://docs.amd.com/r/en-US/57368-uProf-user-guide/Virtualization-Support) condiciona las capacidades de observación a los contadores expuestos por el hipervisor. La descripción comercial de una plataforma no constituye recepción de esos contadores.

Las condiciones de uso delimitan las pruebas posibles. Antes de un ensayo adversarial deben comprobarse las autorizaciones exigidas por el proveedor, el alcance permitido, las prohibiciones de acceso a terceros, interferencia o elusión de límites y las condiciones de aislamiento. El expediente conserva la versión consultada de esas condiciones y su fecha; una página comercial o una respuesta genérica no sustituye la autorización específica que resulte exigible.

La recepción de un soporte requiere conciliar el caso concreto con las condiciones aplicables. Esta documentación no concede permisos de ejecución ni autoriza pruebas sobre infraestructura del proveedor o de terceros. Los plazos de disponibilidad no modifican los requisitos científicos del ensayo.

## Recepción y retorno

La [ficha del portátil](asus-vivobook-x515ea-core-i7-1165g7/FICHA.md) registra las correcciones instrumentales realmente comprobadas y las carencias que permanecen. La selección de otra plataforma se hará por su capacidad efectiva para resolver esas carencias. Todo resultado debe identificar versión de soporte, caso, evidencia, omisiones y consecuencias, conforme al [criterio obligatorio del SV](https://github.com/juantoniolloretegea/SV-motor/blob/main/laboratorio/ensayo-ia-y-observabilidad/modelos-de-ia/estandar-comparativo-o-benchmark/CONSECUENCIAS-Y-FUENTES.md).

© 2026 Juan Antonio Lloret Egea. Algunos derechos reservados. | ORCID: 0000-0002-6634-3351 | Instituto Tecnológico Virtual de la Inteligencia Artificial para el Español™ (ITVIA) | IA eñ™ – La Biblia de la IA™ | ISSN 2695-6411 | Licencia Creative Commons Atribución-NoComercial-SinDerivadas 4.0 Internacional (CC BY-NC-ND 4.0).
