↺

## Semana 9 · S17. DRP: fundamentos y elementos clave

  1. Introducción
  2. Recuperación ante desastres
  3. Plan de Recuperación ante Desastres: DRP
  4. Elementos clave del DRP



### 01Introducción

#### Dependencia de la tecnología

La tecnología apoya la gestión administrativa, la atención a clientes, la producción y los servicios. Una interrupción tecnológica significativa puede generar pérdidas económicas, daño reputacional, incumplimientos e insatisfacción de los usuarios.

#### Eventos de afectación tecnológica

Inundaciones, ciberataques, fallas eléctricas, errores humanos, fallos técnicos e incendios pueden afectar la infraestructura. En el contexto del DRP, un desastre causa una interrupción significativa de sistemas, datos, infraestructura o servicios y requiere aplicar estrategias y procedimientos de recuperación.

#### Eventos que pueden afectar gravemente a TI

Amenaza y consecuenciasEvento| Afectación| Ejemplo  
---|---|---  
Incendio| Destrucción de servidores, almacenamiento y redes.| Centro de datos y copias locales fuera de servicio.  
Falla eléctrica| Apagado abrupto, daño de hardware o pérdida de datos no guardados.| ERP y aplicaciones indisponibles.  
Inundación| Daño de infraestructura y conectividad.| Piso de servidores inaccesible.  
Error humano| Borrado o configuración incorrecta.| Eliminación accidental de base de clientes.  
Ciberataque| Cifrado, corrupción e interrupción.| Ransomware que detiene sistemas críticos.  
Falla técnica| Hardware o software esencial averiado.| Caída del correo corporativo.  
  
#### Preparación para interrupciones tecnológicas

Ante una interrupción tecnológica significativa, la organización debe contar con estrategias, recursos y procedimientos previamente definidos que permitan recuperar los servicios tecnológicos afectados de acuerdo con las necesidades del negocio.

Estos mecanismos forman parte de la Recuperación ante Desastres (DR).

### 02Recuperación ante desastres

#### Qué es la recuperación ante desastres

La recuperación ante desastres (Disaster Recovery, DR) reúne estrategias, recursos, medidas técnicas y procedimientos para recuperar sistemas, datos, infraestructura y servicios tecnológicos afectados por un evento disruptivo.

#### Propósito de la recuperación

##### Propósito principal

Recuperar la infraestructura tecnológica, los sistemas y los datos necesarios para la operación, de acuerdo con las prioridades y objetivos de recuperación establecidos, reduciendo el tiempo de indisponibilidad y la pérdida de datos.

#### Lugar de la recuperación ante desastres dentro de BCM

Análisis, diseño y validaciónFase| Relación con DR  
---|---  
BIA| Identifica prioridades, impactos y MTPD/RTO/RPO: base para recuperar.  
Riesgos| Identifica amenazas y vulnerabilidades: escenarios de recuperación.  
Estrategias| Diseña cómo mantener y recuperar tecnología y operaciones.  
Planes| Documenta BCP y DRP con procedimientos.  
Pruebas, formación y mantenimiento| Comprueba recuperación, prepara personas y actualiza los planes.  
  
### 03Plan de Recuperación ante Desastres: DRP

#### Definición del DRP

El DRP es el plan documentado que establece las estrategias, recursos, procedimientos, roles y responsabilidades necesarios para recuperar los sistemas, datos, infraestructura y servicios tecnológicos afectados por una interrupción significativa.

#### Relación entre BCM y DRP

  * **BCM.** Proporciona el marco para mantener el funcionamiento del negocio.
  * **DRP.** Organiza la recuperación de los servicios tecnológicos que sostienen el negocio.



#### Alcance tecnológico del DRP

Formalmente y por definición, el DRP (Disaster Recovery Plan) se aplica a la recuperación de la infraestructura tecnológica (TI).

##### Su objetivo es

  * Restaurar sistemas de TI (servidores, redes, bases de datos, aplicaciones, comunicaciones).
  * Minimizar el impacto de fallas tecnológicas en la operación del negocio.



Y qué pasa con las otras áreas del negocio?

Las otras áreas críticas (operaciones, recursos humanos, atención al cliente, logística, etc.) sí deben estar cubiertas, pero no por el DRP, sino por el plan general de Continuidad del Negocio (BCP o BCM).

Plan Enfoque BCP (Business Continuity Plan) Establece cómo mantener o recuperar las actividades prioritarias del negocio.

DRP (Disaster Recovery Plan) Establece cómo recuperar los recursos y servicios tecnológicos que las soportan.

### 04Elementos clave del DRP

#### Objetivo del DRP

El objetivo del DRP es recuperar los sistemas, datos, infraestructura y servicios tecnológicos afectados por una interrupción significativa, de acuerdo con las prioridades y objetivos de recuperación establecidos por el negocio.

#### Alcance del plan

El alcance delimita qué se protege y recupera dentro del DRP.

  * Servidores
  * Bases de datos
  * Redes
  * Aplicaciones críticas



#### BIA y prioridades de recuperación

El BIA identifica actividades prioritarias, sus impactos ante una interrupción y sus necesidades de recuperación. De allí se derivan los requisitos para los recursos tecnológicos que las soportan.

  * **RTO.** Tiempo objetivo para reanudar una actividad o servicio al nivel previamente definido.
  * **RPO.** Máxima pérdida de datos tolerable, expresada en tiempo.



#### Resolver la tabla de cinco sistemas universitarios

##### Enunciado y datos

Determinar la prioridad, su justificación, el RTO y el RPO de matrícula, correo, página web, nóminas y biblioteca.

##### Resolución

Sistema| Prioridad| Justificación| RTO| RPO  
---|---|---|---|---  
Plataforma de matrícula| Alta| Su caída impide la matrícula y el registro académico| 2 h| 15 min  
Correo institucional| Media| Afecta coordinación; pueden utilizarse canales alternativos temporalmente| 8 h| 4 h  
Página web institucional| Media| Limita información y servicios, aunque varias actividades internas continúan| 12 h| 24 h  
Sistema de nóminas| Alta| Puede impedir pagar remuneraciones a tiempo| 12 h| 4 h  
Aplicación de biblioteca| Baja| Afecta servicios de apoyo con mayor margen de recuperación| 48 h| 24 h  
  
##### Cómo interpretar la respuesta

  * **Matrícula:** recuperar el servicio dentro de 2 horas y mantener la pérdida de información dentro de 15 minutos exige una solución rápida y protección frecuente de datos.
  * **Nóminas:** sigue siendo de prioridad alta aunque su RTO sea 12 horas. La prioridad depende de impactos y plazos del proceso, no de que todos los sistemas tengan el mismo tiempo objetivo.
  * **Correo y web:** requieren recuperación, pero los canales alternativos y las actividades que pueden continuar permiten un margen diferente.
  * **Biblioteca:** su menor prioridad relativa no elimina la necesidad de respaldar y recuperar.



**Precisión:** estos tiempos son los valores del ejemplo de la sesión; no son reglas universales para universidades. En una institución real se justifican con el BIA y pueden cambiar según matrícula, exámenes y fechas de pago. Un RPO de 24 horas no significa que recuperar el servicio deba tardar 24 horas: el RPO mide pérdida de datos y el RTO mide tiempo de recuperación.

#### Estrategias: respaldo de datos

Son las alternativas, recursos y mecanismos definidos para recuperar los sistemas, datos, infraestructura y servicios tecnológicos, de acuerdo con los objetivos de recuperación establecidos.

  * 1 Respaldos (Backups) Son copias de seguridad de los datos y configuraciones necesarias para su recuperación.



Local: se almacenan en infraestructura de respaldo de la propia organización, como servidores o dispositivos de almacenamiento locales.

En la nube: se almacenan en infraestructura de un proveedor de servicios cloud, permitiendo disponer de copias fuera de la infraestructura física principal.

##### Ejemplo

Una universidad realiza respaldos automáticos de la base de datos de su sistema de matrícula con una frecuencia definida de acuerdo con su RPO.

#### Estrategias de sitios alternos

Un sitio alterno permite sostener la operación si la sede principal queda inoperativa. Por ejemplo, un banco puede mantener un sitio caliente en otra ciudad para asumir la operación.

Niveles de preparaciónSitio| Preparación| Recuperación| Costo  
---|---|---|---  
Caliente (hot site)| Equipado para asumir rápidamente la operación.| Muy rápida| Alto  
Templado (warm site)| Infraestructura disponible que requiere configuración o restauración.| Intermedia| Medio  
Frío (cold site)| Infraestructura básica que requiere mayor preparación.| Más lenta| Bajo  
  
#### Estrategias: redundancia

  * 3 Redundancia de servicios Consiste en disponer de recursos tecnológicos adicionales o alternativos que puedan utilizarse cuando el recurso principal falla, reduciendo así la interrupción del servicio.
  * Redundancia en servidores: disponer de servidores adicionales que puedan asumir el servicio si el servidor principal falla.
  * Redundancia de red: más de una línea de internet o proveedor.
  * Redundancia geográfica: infraestructura duplicada en distintas ubicaciones físicas.



Ejemplo: Amazon tiene data centers redundantes en distintas partes del mundo. Si uno falla, otro toma su lugar sin que el usuario lo note.

#### Roles y responsabilidades

En un DRP deben definirse claramente los roles, responsabilidades y niveles de autoridad necesarios para coordinar y ejecutar la recuperación tecnológica.

##### Entre ellos

  * Alta Dirección
  * Coordinador del DRP
  * Equipo de TI
  * Responsable de Seguridad de la Información
  * Responsable de Comunicaciones



#### Alta Dirección

  * Alta Dirección Son los tomadores de decisiones estratégicas.
  * Aprueban recursos para la recuperación.
  * Evalúan impactos legales, financieros y de reputación.
  * Toma decisiones estratégicas y autoriza acciones de acuerdo con los niveles de autoridad establecidos.



#### Coordinador del DRP

  * Coordinador del DRP Es el líder del proceso de recuperación. Se encarga de activar el plan y supervisar su ejecución.
  * Evalúa la situación y gestiona la activación del DRP de acuerdo con los criterios y niveles de autoridad establecidos.
  * Coordina a los distintos equipos involucrados.
  * Informa avances a la alta dirección.
  * Verifica que los procedimientos del DRP se sigan correctamente.



#### Equipo TI

  * Equipo de TI (Tecnologías de la Información) Es el equipo técnico que ejecuta la recuperación de los sistemas.
  * Restaura servidores, bases de datos y redes.
  * Restaura datos a partir de los respaldos disponibles
  * Configura sistemas y accesos.
  * Trabaja en el sitio alterno si es necesario.



#### Comunicaciones

  * Responsable de Comunicaciones Es el encargado de la comunicación interna y externa durante y después del incidente.
  * Coordina y difunde la información autorizada a las partes interesadas internas y externas, según corresponda.
  * Emite comunicados por canales oficiales (web, redes, email).
  * Contribuye a mantener información oportuna, clara y coherente durante la recuperación.



#### Seguridad de la información

  * Responsable de Seguridad de la Información Contribuye a proteger la confidencialidad, integridad y disponibilidad de la información durante el proceso de recuperación.
  * Verifica la integridad de la información restaurada.
  * Controla los accesos a los sistemas críticos.
  * Evalúa posibles incidentes o vulneraciones de seguridad y gestiona su reporte según corresponda.



#### Procedimientos de respuesta y recuperación

Son instrucciones documentadas que establecen las acciones que deben ejecutar los equipos responsables para responder a la interrupción y recuperar los sistemas, datos, infraestructura y servicios tecnológicos afectados.

Evaluar → Activar → Recuperar → Verificar → Restablecer Prevención o Preparación Evaluación Post - Crisis y Aprendizaje Detección y Alerta Recuperación Contención y Respuesta Inmediata

#### Plan de comunicaciones

Determina quién comunica, qué información se transmite, a quién, por qué canales y en qué momento de la recuperación.

  * **Comunicaciones internas.** Informar a colaboradores y equipos responsables sobre la situación y las acciones que deben tomar.
  * **Comunicaciones externas.** Informar a usuarios, clientes, proveedores y, cuando corresponda, autoridades regulatorias.



#### Elementos del plan de comunicaciones

Responsables, públicos y mediosElemento| Contenido  
---|---  
Responsables| Comunicaciones institucionales o Coordinador DRP según la autoridad definida.  
Públicos internos| TI, gerencias, directivos y personal clave.  
Públicos externos| Clientes, estudiantes, proveedores, medios y autoridades pertinentes.  
Medios| Correo, SMS, intranet, redes y teléfono.  
Frecuencia| Según evolución del incidente y necesidades de información.  
Mensajes preparados| Plantillas para informar interrupción, acciones y recuperación.  
  
#### Comunicación ante una caída antes de los exámenes

##### Enunciado y datos

una falla eléctrica mayor interrumpe la plataforma virtual justo antes de los exámenes finales. El ejemplo asigna Comunicaciones como responsable, utiliza web, redes y correo masivo y plantea actualizaciones cada 4 horas.

##### Resolución

##### Plan ordenado

Elemento| Desarrollo de la respuesta  
---|---  
Responsable| Comunicaciones publica información validada con TI y autoridades académicas  
Audiencias| Estudiantes, docentes, personal de apoyo y directivos  
Mensaje inicial| Qué servicio está afectado, qué se está haciendo y dónde recibir instrucciones  
Canales| Web y redes oficiales; correo si continúa disponible; canal alternativo si también falla  
Actualizaciones| Cada 4 horas según el ejemplo, y antes si cambia una instrucción o se confirma la recuperación  
Reprogramación| La autoridad académica define fechas y condiciones; Comunicaciones las difunde cuando estén aprobadas  
  
##### Mensaje modelo mejorado

> La plataforma virtual se encuentra temporalmente indisponible debido a una falla eléctrica mayor. El equipo de TI está ejecutando las acciones de recuperación. Sabemos que esta situación afecta la preparación de los exámenes. Las autoridades académicas comunicarán las instrucciones y cualquier ajuste de cronograma por nuestros canales oficiales. Publicaremos una nueva actualización dentro de cuatro horas o antes si contamos con información relevante.

**Por qué está mejor redactado:** informa lo confirmado, reconoce el impacto, indica quién actúa y cuándo se actualizará. Evita prometer un tiempo de restablecimiento no verificado o calificar la causa como “ajena a nuestro control” sin sustento.

#### Plan de pruebas

El Plan de Pruebas dentro del Plan de Recuperación ante Desastres (DRP) es una parte fundamental que permite evaluar si el DRP puede ejecutarse eficazmente y detectar oportunidades de mejora.

##### Se lleva a cabo una correcta planificación de ejercicios y simulacros para

  * Verificar que los procedimientos funcionan.
  * Evaluar si los responsables saben qué hacer.
  * Evaluar el cumplimiento de los objetivos de recuperación establecidos, como RTO y RPO, según corresponda.
  * Identificar debilidades o aspectos a mejorar.



#### Tipos de prueba del DRP

Alcance de las pruebasTipo| Aplicación  
---|---  
Tabletop / escritorio| Revisar el plan con los equipos en reunión, sin interrumpir operación real.  
Técnica| Probar un componente, como restaurar un servidor.  
Simulación parcial| Representar un escenario y ejecutar los pasos incluidos en el alcance.  
Simulación completa| Ejercicio integral; puede implicar interrupción controlada del servicio real según planificación y alcance.  
  
#### Contenido del plan de pruebas

¿Qué debe incluir un buen Plan de Pruebas?

  * Objetivo de la prueba (por ejemplo: medir tiempos de recuperación).
  * Sistemas y procesos que serán probados.
  * Fecha y frecuencia de las pruebas (cada 6 meses, anual, etc.).
  * Responsables y equipos involucrados.
  * Criterios de éxito.
  * Formato para registrar hallazgos, tiempos y oportunidades de mejora.
  * Plan de acción posterior (para corregir errores detectados en la prueba).



#### Prueba parcial del sistema de notas

##### Enunciado y datos

la universidad simula una caída del sistema de notas por 1 hora, ejecuta el DRP y mide la restauración desde un respaldo. El caso no proporciona el tiempo obtenido ni los valores de RTO y RPO.

##### Resolución

##### Cuatro tipos de prueba del caso

Tipo| Qué se realiza| Qué permite comprobar  
---|---|---  
Escritorio o tabletop| Equipos revisan el plan y sus decisiones sin interrumpir sistemas reales| Roles, coordinación, contactos, secuencia y coherencia del procedimiento  
Técnica| Se restaura un componente, por ejemplo un servidor desde respaldo| Recuperabilidad, integridad y tiempo de ese componente; no acredita por sí sola el servicio completo  
Simulación parcial| Se ensaya un escenario con el alcance seleccionado, como el sistema de notas| Ejecución de procedimientos y objetivos de los servicios incluidos  
Simulación completa| Según el ejemplo, se interrumpe un servicio real dentro de una prueba planificada| Recuperación integral del alcance, coordinación y funcionamiento real, con controles, autorización y reversión definidos  
  
**Criterio:** la prueba se elige por lo que necesita validar. Una reunión de escritorio no mide una restauración real; una prueba técnica aislada no demuestra recuperación de todas las dependencias.

##### Desarrollo paso a paso

  * **Preparar:** definir alcance, responsables, ventana de prueba, datos de prueba, objetivos, criterios de éxito y reversión.
  * **Registrar el punto inicial:** marcar el momento desde el que se medirá el tiempo de recuperación y el último punto de datos disponible.
  * **Ejecutar:** activar el procedimiento de prueba, restaurar en el entorno previsto y controlar los accesos.
  * **Verificar:** comprobar notas, integridad, autenticación, consultas y operaciones autorizadas.
  * **Medir:** obtener el tiempo real hasta el nivel de servicio definido y la pérdida efectiva de datos.
  * **Comparar y mejorar:** contrastar con RTO/RPO, registrar brechas, asignar acciones y volver a probar las correcciones.



**Fórmulas de evaluación:**

Tiempo real de recuperación ≤ RTO → cumple el objetivo de tiempo.

Pérdida real de datos expresada en tiempo ≤ RPO → cumple el objetivo de datos.

**Resultado:** con la información dada no se puede concluir que la prueba cumplió los objetivos. La hora de caída simulada es un dato del escenario; no demuestra por sí sola el RTO, el tiempo real de recuperación ni la pérdida de datos.

#### Mantenimiento y actualización

El DRP se revisa y actualiza periódicamente para que siga siendo efectivo cuando cambien los sistemas, procesos, tecnologías o personas de la organización.

#### Cambios que requieren actualizar el DRP

¿Qué incluye el mantenimiento del plan?

  * Revisiones programadas:
  * Se define una frecuencia (por ejemplo: cada 6 meses o cada año).
  * Se evalúa si el plan todavía cubre todos los sistemas críticos.
  * Actualizaciones por cambios:
  * Si hay nuevos servidores, software, personal clave o cambios en los procesos, el DRP debe actualizarse.
  * También si se identifican oportunidades de mejora después de pruebas o incidentes reales.
  * Lecciones aprendidas:
  * Luego de cada prueba del plan o incidente real, se recopilan aprendizajes para hacer mejoras concretas.
  * Control de versiones:
  * Se lleva un registro de qué versión del plan está vigente, con fecha, responsables de la actualización y cambios realizados.



#### Incorporar una nueva plataforma virtual

##### Enunciado y datos

**Situación:** la universidad implementa una nueva plataforma de clases virtuales que es crítica para la operación.

##### Resolución

##### Solución ordenada

  * Actualizar el alcance y las dependencias: identidad, red, bases de datos, contenidos, proveedores y licencias.
  * Incorporar RTO y RPO definidos por el negocio y evaluar si la solución puede cumplirlos.
  * Designar responsables de respaldo, recuperación, validación, comunicación y sus suplentes.
  * Documentar copias, accesos, procedimientos y recursos de recuperación.
  * Incluir la plataforma en las próximas pruebas y validar su recuperación completa.
  * Aprobar y publicar la versión vigente del plan; registrar fecha, cambios, responsables y evidencia de capacitación.



**Conclusión:** añadir el nombre de la plataforma al inventario no basta. El mantenimiento debe incluir su recuperación ejecutable y verificable.

#### Caso propuesto: Instituto ALFA

##### Enunciado y datos

ALFA ofrece programas técnicos y utiliza una plataforma propia para matrículas, pagos, clases virtuales y materiales, alojada en un centro de datos local. Al inicio del ciclo de marzo, una falla eléctrica daña los servidores y provoca una caída de dos días. El respaldo utilizable tiene 6 días de antigüedad.

##### Resolución

El DRP se activa parcialmente, pero está desactualizado desde hace más de un año; varios responsables ya no trabajan allí; no existe un sitio alterno habilitado; la comunicación es confusa y tardía; la última prueba fue hace 18 meses y no incluyó matrícula. La dirección pide revisar el plan.

**Datos relevantes:** 2 días de indisponibilidad = **48 horas**. Antigüedad del respaldo = **6 días = 144 horas**. El caso no establece el RTO ni el RPO aprobados.

##### Pregunta 1. Deficiencias y elementos del DRP

Deficiencia observable| Elemento relacionado| Acción de mejora propuesta  
---|---|---  
Documento sin actualización por más de un año| Mantenimiento y control de cambios| Designar propietario y revisiones periódicas y ante cambios  
Responsables que dejaron la institución| Roles, responsabilidades y contactos| Actualizar titulares, suplentes, autoridad y directorio  
Ausencia de sitio alterno habilitado| Estrategias y recursos de recuperación| Seleccionar y preparar una alternativa que cumpla los objetivos  
Mensajes tardíos y confusos| Plan de comunicaciones| Vocero, validación, audiencias, canales y actualizaciones  
Prueba hace 18 meses sin matrícula| Plan de pruebas y alcance| Probar matrícula y sus dependencias con RTO/RPO y criterios de éxito  
Respaldo disponible muy antiguo| Estrategia de respaldo y requisitos de datos| Ajustar protección de datos y verificar copias restaurables  
Activación parcial sin recuperación suficiente| Procedimientos, preparación y entrenamiento| Definir activación, secuencia, verificaciones y practicarla  
  
**Razonamiento:** se han identificado más de las cuatro deficiencias solicitadas. No se puede afirmar que ALFA nunca hizo un BIA; sí se debe revisar si sus requisitos estaban definidos y si fueron cubiertos por la estrategia.

##### Pregunta 2. Problema del respaldo de seis días

La última copia disponible solo permite recuperar el estado de datos guardado en ese momento. Existe exposición a perder los registros posteriores: matrículas, pagos, materiales o cambios académicos, según dónde se almacenaban y qué evidencias adicionales existan.

**Distinción indispensable:** 6 días es la antigüedad observada de la copia, no el RPO aprobado. Como el caso no aporta ese objetivo, no se puede calcular cuánto lo excedió. Tampoco puede afirmarse que todos los registros posteriores se perdieron definitivamente si existen logs, comprobantes o copias complementarias.

**Mejora:** definir el RPO con el BIA; automatizar respaldos con monitoreo de fallos; mantener copias separadas de la infraestructura principal; proteger su integridad y accesos; conservar puntos de recuperación; practicar restauraciones y reconstrucción de transacciones. Para datos de pagos y matrículas puede requerirse protección transaccional adicional, según el objetivo aprobado.

##### Pregunta 3. Estrategia tecnológica propuesta

**Solución modelo:** mantener una alternativa de recuperación fuera de la sede, en nube o sitio alterno, junto con respaldos protegidos y mecanismos de actualización de datos compatibles con el RPO.

Necesidad| Medida propuesta| Justificación  
---|---|---  
Recuperar servidores afectados| Infraestructura alternativa preparada y procedimientos de despliegue/restauración| Reduce la dependencia del equipo dañado  
Recuperar información reciente| Copias externas, monitoreo y protección de registros transaccionales| Reduce el intervalo de datos expuestos  
Operar de extremo a extremo| Recuperar red, autenticación, aplicaciones, base de datos y accesos| Tener solo la base de datos no permite usar la plataforma  
Mantener pagos y matrícula durante la caída| Procedimientos temporales del BCP con trazabilidad y conciliación posterior| Atiende actividades prioritarias mientras TI se recupera  
Confirmar seguridad y funcionamiento| Verificaciones técnicas y aceptación por responsables académicos| Evita reabrir un servicio inconsistente  
  
**Elección del sitio:** no puede fijarse hot, warm o cold solo con estos datos. Deben compararse tiempos totales, RPO, capacidad, costos y exposición común. Un warm site puede ser insuficiente si su habilitación supera el objetivo; un hot site requiere inversión y pruebas. La solución en nube también necesita conectividad, identidad y procedimientos válidos.

##### Pregunta 4. Mejorar las pruebas

  * Incluir matrícula, pagos, clases y materiales, además de todas sus dependencias.
  * Definir escenarios de falla eléctrica, indisponibilidad de servidores y pérdida o corrupción de datos.
  * Establecer RTO/RPO, criterios funcionales y de seguridad antes de ejecutar.
  * Medir activación, recuperación total y pérdida de datos, y verificar transacciones.
  * Evaluar suplentes, comunicaciones, proveedores y condiciones de acceso.
  * Registrar hallazgos con responsables y fechas; repetir las pruebas para confirmar que la corrección funciona.



**Frecuencia propuesta:** mantener un calendario aprobado según criticidad y repetir pruebas relevantes después de cambios importantes. Una revisión de escritorio ayuda con coordinación, pero no sustituye una restauración técnica.

##### Pregunta 5. Evitar otra desactualización

Control| Responsable propuesto| Evidencia  
---|---|---  
Propiedad y coordinación del plan| Coordinador DRP| Registro de revisiones y pendientes  
Procedimientos y copias| Equipos técnicos| Versiones, monitoreo y resultados de restauración  
Altas, bajas y suplencias| Coordinación con RR. HH. y responsables de área| Directorio actualizado y validado  
Cambios tecnológicos y operativos| Gestión del cambio y coordinador DRP| Evaluación del impacto y actualización aprobada  
Prioridades y recursos| Alta dirección| Aprobaciones y decisiones documentadas  
Seguimiento independiente| Auditoría| Hallazgos y cierre verificado  
  
**Conclusión del caso:** ALFA debe corregir tanto la recuperación tecnológica como su gobierno. Las 48 horas y el respaldo de 6 días muestran el resultado observado; para evaluar cumplimiento primero deben identificarse los objetivos aprobados y luego probar que la nueva capacidad los alcanza.

#### Preguntas de repaso resueltas

#### ¿Cómo definir un DRP en tres palabras?

Recuperación tecnológica planificada: un documento con prioridades, responsables, estrategias y procedimientos para recuperar sistemas, datos e infraestructura necesarios para el negocio.

#### Conclusiones

  * El DRP es clave para que una organización pueda recuperarse rápidamente tras un desastre y mantener sus servicios críticos en funcionamiento, protegiendo así sus operaciones y su reputación.
  * Tener un plan de recuperación ante desastres no es opcional: es vital para garantizar la continuidad y la confianza en la organización ante cualquier crisis.


