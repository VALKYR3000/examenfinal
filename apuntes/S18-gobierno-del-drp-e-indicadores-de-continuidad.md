▥

## Semana 9 · S18. Gobierno del DRP e indicadores de continuidad

  1. Gobierno del plan en el DRP
  2. Componentes del gobierno del plan



### 01Gobierno del plan en el DRP

#### Qué es el gobierno del DRP

El Gobierno del Plan de Recuperación ante Desastres (DRP) es el conjunto de políticas, roles, responsabilidades, niveles de autoridad y mecanismos de control que permiten dirigir, supervisar y mantener el DRP alineado con las necesidades del negocio.

#### Dirección, supervisión y control del plan

##### El Gobierno del DRP establece cómo se dirige, supervisa y controla el plan para

Definir quién toma decisiones y quién supervisa.

Asignar responsabilidades y niveles de autoridad.

Establecer reglas y mecanismos de control.

Supervisar las pruebas, revisiones y actualizaciones.

V Mantener el DRP alineado con las necesidades del negocio.

DRP En síntesis: establece quién decide, quién supervisa, quién ejecuta, qué autoridad posee cada responsable y bajo qué reglas se gestiona el DRP.

#### Caso comparativo: base de datos migrada a AWS

##### Enunciado y datos

Una empresa de ventas en línea migra únicamente su base de datos de ventas a AWS dos años después de desarrollar el DRP. Los servidores de autenticación y la conexión a Internet permanecen locales.

##### Resolución

Sin gobierno del plan| Con gobierno del plan  
---|---  
Se migra la base de datos sin revisar el DRP| El cambio se evalúa por su impacto en recuperación  
Un incidente afecta la disponibilidad de la base de datos| Se verifica si la nueva arquitectura cumple RTO/RPO  
El DRP sigue describiendo la arquitectura anterior| Se actualizan estrategia, instrucciones y responsables  
El equipo improvisa la restauración en nube| Se aprueban recursos y se prueba antes de retirar la alternativa anterior  
Se retrasa la recuperación| Se conserva una capacidad validada y coherente con la arquitectura  
  
##### Desarrollo razonado

  * **Identificar el cambio:** la ubicación y el mecanismo de recuperación de la base de datos dejan de ser los mismos.
  * **Revisar dependencias:** si la autenticación o Internet local fallan, la base de datos en nube puede estar disponible y aun así el usuario no acceder al sistema.
  * **Actualizar recuperación:** documentar copias, restauración, accesos, configuración, responsables internos y relación con el proveedor.
  * **Verificar objetivos:** medir el servicio completo y la pérdida de datos frente a RTO/RPO, incluyendo dependencias locales.
  * **Aprobar y probar:** la dirección autoriza recursos dentro de sus competencias; el coordinador organiza; TI ejecuta y documenta; auditoría revisa evidencias sin asumir la ejecución.



**Conclusión:** cambiar de ubicación tecnológica no elimina la obligación de recuperar el servicio completo. La prueba debe demostrar que aplicaciones, datos, identidad y conectividad funcionan conjuntamente.

#### Nivel estratégico del gobierno del DRP

La Alta Dirección y los responsables con autoridad estratégica establecen prioridades, aprueban políticas y recursos, revisan resultados relevantes de pruebas y auditorías y resuelven decisiones que exceden los niveles inferiores.

#### Nivel táctico del gobierno del DRP

El responsable o Coordinador del DRP articula revisión y actualización, organiza pruebas y capacitación, sigue indicadores y resultados y coordina a los equipos técnicos. Mantiene el plan preparado y escala las decisiones que corresponden.

#### Nivel operativo del gobierno del DRP

Infraestructura, redes, bases, aplicaciones, seguridad y soporte ejecutan procedimientos, recuperan recursos asignados y verifican el servicio. Informan avances e incidencias y escalan cuando superan su autoridad.

#### Auditoría como evaluación independiente

Verifica cumplimiento de políticas y procedimientos, revisa evidencias de pruebas y actualizaciones, identifica hallazgos y oportunidades, informa resultados y sigue las acciones correspondientes. Evalúa la gestión y los controles; no ejecuta la recuperación.

#### Roles en normalidad y recuperación

Responsabilidades según el momentoActor| Normalidad| Interrupción  
---|---|---  
Alta Dirección| Políticas, prioridades, recursos y revisión de resultados.| Decisiones estratégicas y autorizaciones extraordinarias.  
Coordinación DRP| Revisión, actualización, pruebas, formación y seguimiento.| Coordinación de ejecución, información consolidada y escalamiento.  
Equipos técnicos| Preparación, pruebas y procedimientos técnicos vigentes.| Recuperación, verificación y reportes.  
Auditoría| Evaluación periódica y evidencias.| Participación según el mecanismo de evaluación, conservando independencia.  
  
### 02Componentes del gobierno del plan

#### Tres componentes de gobierno

Para comprender el Gobierno del DRP, podemos organizar sus principales elementos en

##### tres componentes relacionados con los requisitos de ISO 22301

Componente 3: Estructura Organizacional, roles y responsabilidades Componente 2: Gestión del Cambio y Actualización Continua Componente 1: Política de Continuidad y el Compromiso de la Alta Dirección

#### Política y compromiso de la Alta Dirección

La política expresa orientación y compromiso con la continuidad. El liderazgo, la rendición de cuentas y la provisión de recursos respaldan capacidades de recuperación tecnológica y participación de áreas en pruebas, capacitación y mantenimiento. Se relaciona con la cláusula 5 de ISO 22301.

#### Gestión del cambio y actualización

Evaluar cada cambio tecnológico, organizacional u operativo que pueda afectar la recuperación. Actualizar estrategias, procedimientos, responsables y documentación y probar que la capacidad sigue siendo efectiva. Un DRP desactualizado puede describir infraestructura que ya no existe.

#### Estructura, responsabilidades y autoridad

Definir formalmente quién participa, qué debe hacer y hasta dónde puede decidir, tanto en la preparación como durante la recuperación. Se relaciona con la cláusula 5.3 de ISO 22301.

  * En normalidad: coordinar revisiones, pruebas, contactos y formación.
  * En recuperación: ejecutar procedimientos y escalar lo que supera la autoridad delegada.



#### Medición del desempeño del DRP

  * En la Gestión de Continuidad del Negocio y en el Gobierno del DRP, no basta con tener un plan documentado.
  * La organización necesita saber si realmente el plan funciona, si está preparado y si puede responder ante una interrupción.
  * ISO 22301 requiere realizar seguimiento, medición, análisis y evaluación del desempeño y la eficacia del BCMS.
  * Los KPIs constituyen una herramienta que puede utilizarse para apoyar esta evaluación.



#### Por qué se necesitan indicadores

¿Por qué son importantes los KPIs en continuidad?

##### Porque permiten

  * evaluar si el DRP es efectivo,
  * demostrar resultados a la gerencia,
  * detectar debilidades,
  * tomar decisiones de mejora,
  * y controlar el nivel de preparación organizacional.



#### Seguimiento, medición, análisis y evaluación

¿Qué busca ISO 22301 con los KPIs?

La ISO 22301 requiere que la organización realice: seguimiento, medición, análisis y evaluación del desempeño y la eficacia del BCMS, y utilice los resultados para apoyar su mejora continua.

##### Es decir

la continuidad debe gestionarse con evidencia y datos, no solo con percepciones.

#### Dos tipos de indicadores

Cómo evaluar el DRPTipo| Qué mide  
---|---  
Cumplimiento| Verifica que se realicen las actividades planificadas.  
Efectividad| Evalúa si las capacidades de recuperación logran los resultados previstos.  
  
#### Qué miden los indicadores de cumplimiento

Permiten seguir el avance, verificar el cumplimiento de tareas y comprobar si se realizan las actividades de mantenimiento previstas.

#### Preguntas de cumplimiento

¿Qué responden estos indicadores?

##### Preguntas como

¿Se realizaron las pruebas programadas?

¿El DRP fue actualizado?

¿El personal fue capacitado?

¿Se revisaron los respaldos?

¿Se ejecutaron simulacros?

#### Limitación de los indicadores de cumplimiento

Característica principal

  * Estos indicadores No demuestran por sí solos que la capacidad de recuperación sea efectiva.
  * Solo verifican:
  * si las actividades de gestión se están realizando.



#### KPIs de cumplimiento

Medición de actividades planificadasIndicador| Medición  
---|---  
Pruebas ejecutadas| (Pruebas realizadas / programadas) × 100.  
Personal capacitado| (Personal capacitado / total de personal crítico) × 100.  
Planes revisados| (Planes revisados / programados para revisión) × 100.  
Simulacros realizados| Cantidad por período.  
Respaldos verificados| (Respaldos validados / programados) × 100.  
  
#### Ejercicio resuelto: dos de cuatro simulacros

##### Enunciado y datos

4 simulacros programados al año y 2 ejecutados.

##### Resolución

##### Cálculo paso a paso

  * Numerador: simulacros realizados = 2.
  * Denominador: simulacros programados = 4.
  * Proporción: 2 ÷ 4 = 0,50.
  * Porcentaje: 0,50 × 100 = **50 %**.
  * Pendientes: 4 − 2 = **2 simulacros** ; representan el otro 50 % de la programación.



**Resultado:** se cumplió el 50 % del calendario. Deben analizarse las causas y reprogramarse o gestionarse los pendientes. No significa que la recuperación haya sido “50 % efectiva”: este indicador mide ejecución de actividades.

#### Qué miden los indicadores de efectividad

  * Los indicadores de efectividad evalúan si las capacidades de recuperación logran los resultados esperados durante una prueba, ejercicio o interrupción.



#### Preguntas de efectividad

¿Qué responden?

  * Preguntas como:
  * ¿La recuperación se logró dentro del tiempo objetivo?



¿Los sistemas críticos fueron recuperados?

¿Se cumplió el RTO establecido?

¿La pérdida de datos estuvo dentro del RPO establecido?

¿Los servicios recuperados funcionaron al nivel esperado?

Característica principal

  * Estos indicadores sí evalúan la capacidad real de recuperación.
  * Indicadores de Efectividad



#### KPIs de efectividad

Resultados reales de recuperaciónIndicador| Qué evalúa  
---|---  
RTA| Tiempo realmente empleado en recuperar el servicio.  
Cumplimiento del RTO| Si se recuperó dentro del tiempo objetivo.  
Cumplimiento del RPO| Si los datos recuperados satisfacen el punto objetivo.  
Recuperaciones exitosas| Proporción que alcanza los criterios definidos.  
Servicios críticos recuperados| Servicios recuperados respecto de los previstos en el evento o prueba.  
  
**Comparación del desempeño** RTA ≤ RTO  
Pérdida temporal de datos ≤ RPO

#### Ejercicio resuelto: recuperación en cuatro horas

##### Enunciado y datos

RTO = 2 horas; recuperación real durante el simulacro = 4 horas.

##### Resolución

##### Cálculo y conclusión

Tiempo real 4 h > RTO 2 h → **no cumple el objetivo**.

Brecha = 4 − 2 = **2 horas de exceso**.

El tiempo real equivale al doble del objetivo. Para cumplir, el proceso probado debe reducir al menos 2 horas y volver a validarse al nivel de servicio requerido.

**Acción:** revisar dónde se consumió tiempo: detección, activación, preparación, restauración, configuración, verificación o accesos. Aplicar mejoras y repetir la prueba. No aumentar el RTO solo para declarar conforme una capacidad insuficiente; cualquier revisión del objetivo debe venir de necesidades justificadas del negocio.

**Límite:** el caso no da datos de pérdida de información; no se puede concluir si cumplió el RPO. Tampoco existe un porcentaje global de efectividad deducible solo de la razón 2/4.

#### Caso integrador y pregunta final

##### Enunciado y datos

la empresa realiza sus simulacros y capacitaciones y presenta indicadores altos de cumplimiento. Sin embargo, una prueba muestra recuperación demasiado lenta y pérdida de información crítica. ¿Por qué puede cumplir todas las actividades y no alcanzar los objetivos de recuperación?

##### Resolución

##### Respuesta ordenada

  * **Se están midiendo dos cosas distintas:** ejecutar una actividad no demuestra que produjo la capacidad esperada.
  * **Lo observado:** el calendario y la capacitación se ejecutaron; la recuperación y los datos no alcanzaron los resultados esperados.
  * **Posibles causas a investigar:** escenarios de prueba poco representativos, restauraciones no verificadas, dependencias omitidas, infraestructura insuficiente, procedimientos desactualizados o capacitación sin práctica. Son hipótesis de diagnóstico, no hechos adicionales del caso.
  * **Medidas:** medir RTA, pérdida de datos y operación del servicio; ubicar las causas; asignar mejoras, responsables y fechas; corregir; repetir pruebas con criterios claros.
  * **Seguimiento:** mantener los indicadores de cumplimiento y agregar resultados de efectividad para comprobar que las mejoras funcionan.



Pregunta| Indicador apropiado| Interpretación  
---|---|---  
¿Se hizo lo programado?| Cumplimiento| Control de preparación y mantenimiento  
¿La recuperación alcanzó lo exigido?| Efectividad| Capacidad real frente a objetivos  
  
**Conclusión:** ambos grupos se complementan. La gestión debe demostrar que las actividades se realizaron y que la capacidad resultante permite recuperar dentro de los requisitos del negocio.

#### Medir para dirigir y mejorar

  * Los KPIs en continuidad transforman el DRP en un sistema medible y gestionable.
  * Los indicadores permiten convertir los resultados de la gestión del DRP en información medible para apoyar la toma de decisiones y la mejora.



Tipo Finalidad Indicadores de cumplimiento Verificar que las actividades se ejecuten Indicadores de efectividad Evaluar si las capacidades de recuperación logran los resultados esperados.

#### Preguntas de repaso resueltas

#### ¿Por qué cumplir actividades no garantiza recuperar?

Ejecutar pruebas y formación mide cumplimiento. La efectividad depende del resultado: tiempo real, integridad y datos recuperados frente a RTO, RPO y criterios de aceptación. Se necesitan ambos tipos de indicadores.

#### Conclusiones

  * El Gobierno del DRP permite dirigir, supervisar y mantener la preparación de la organización ante interrupciones tecnológicas significativas, mediante políticas, responsabilidades y niveles de autoridad claramente definidos.
  * Una gestión eficaz del DRP requiere el compromiso de la Alta Dirección, la coordinación entre los niveles estratégico, táctico y operativo, y la actualización permanente del plan ante cambios relevantes.
  * El seguimiento mediante indicadores de cumplimiento y efectividad permite evaluar tanto la ejecución de las actividades planificadas como los resultados de recuperación, facilitando la toma de decisiones y la mejora continua.


