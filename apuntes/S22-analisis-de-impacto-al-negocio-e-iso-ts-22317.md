◎

## Semana 11 · S22. Análisis de impacto al negocio e ISO/TS 22317

  1. Introducción a las normas ISO aplicadas a BCM
  2. Importancia de las normas ISO
  3. ISO/TS 22317



### 01Introducción a las normas ISO aplicadas a BCM

ISO 22301 establece los requisitos del sistema de gestión de continuidad. La sesión presenta otras referencias que orientan tareas específicas.

Marcos de continuidadReferencia| Enfoque de la sesión  
---|---  
ISO/TS 22317| Análisis de impacto al negocio (BIA).  
ISO 31000| Gestión del riesgo.  
ISO/IEC 27031| Preparación de las tecnologías de información y comunicación.  
ISO/IEC 27001| Seguridad de la información.  
ISO 22320| Gestión de incidentes y respuesta a emergencias.  
ISO 22330| Personas en situaciones de interrupción.  
ISO 19011| Auditoría de sistemas de gestión.  
  
### 02Importancia de las normas ISO

Las normas ayudan a organizar la preparación ante interrupciones. La ISO 22301 establece qué debe lograr el sistema de gestión. Las referencias complementarias orientan cómo analizar el impacto, tratar riesgos, proteger información, preparar tecnología o coordinar personas y comunicaciones.

### 03ISO/TS 22317

El análisis de impacto al negocio (BIA) evalúa cómo evolucionan las consecuencias de una interrupción. La ISO/TS 22317 es una especificación técnica que orienta este proceso. Sirve para establecer prioridades, dependencias, recursos y objetivos de recuperación.

  * **Requisitos y alcance.** Delimitar actividades, áreas, recursos e interesados. Definir quién dirige y con qué propósito.
  * **Recolección.** Entrevistar a las áreas y registrar qué hacen, sus entradas, salidas, dependencias y momentos críticos.
  * **Análisis.** Valorar el impacto financiero, operativo, legal y reputacional a medida que pasa el tiempo. Establecer cuándo se vuelve inaceptable y qué recuperación se necesita antes de ese límite.
  * **Priorización.** Ordenar la recuperación según urgencia e impacto. Considerar dependencias que deben estar disponibles antes de reanudar un proceso.
  * **Reporte y validación.** Documentar alcance, metodología, prioridades, tiempos y recursos. Revisar el resultado con responsables y dirección para utilizarlo en el diseño de estrategias.



#### Cuantificación del impacto y objetivos

Evaluar efectos financieros, operativos, legales o reputacionales según el tiempo de interrupción. El periodo máximo tolerable sitúa el umbral de impacto inaceptable. El RTO orienta cuándo recuperar y el RPO cuánta antigüedad de datos es tolerable. La especificación técnica orienta cómo organizar el análisis.

  1. **Alcance y requisitos** Definir objetivos, áreas y quién dirige.
  2. **Recolección** Identificar actividades, entradas, salidas y dependencias.
  3. **Análisis** Valorar efectos por horizonte y establecer necesidades.
  4. **Priorización** Ordenar por impacto, urgencia y dependencias.
  5. **Reporte y validación** Documentar y revisar con los responsables.



#### Ejemplo desarrollado: Soluciones SAC

En la fase de alcance, la gerencia identifica las áreas involucradas. Se entrevista al personal de soporte para registrar cómo funciona la gestión de tickets y de qué depende. El ejemplo estima un impacto de $8.000 por hora, con RTO de 2 h y MTPD de 6 h. La atención de tickets recibe prioridad por su impacto directo. El reporte consolida criticidad, objetivos y recursos y se valida antes de usarlo para diseñar la recuperación.

  * **Variables del BIA.** El MTPD indica hasta cuándo se puede tolerar la interrupción. El RTO indica cuándo debe restablecerse la actividad en el nivel previsto. El RPO indica el periodo de pérdida de datos que se puede tolerar. Se registran además los recursos y las dependencias necesarios.
  * **Soluciones SAC.** Para atención de tickets, la sesión estima $8.000 por hora, MTPD de 6 h y RTO de 2 h. Se prioriza la atención frente a actividades cuyo impacto no es inmediato. Antes hay que considerar conectividad, plataforma y personal.
  * **Contenido del informe.** Presenta alcance, metodología, actividades, impactos, prioridades, objetivos y dependencias. El reporte se valida con las áreas y sirve de entrada para estrategia y preparación de planes.



#### Alimentos Frescos · impactos y prioridades

##### Enunciado

A las 04:00, el incendio destruye el centro de datos y el almacén refrigerado. El ERP queda fuera de servicio y las cintas están en el mismo edificio. TI necesita al menos 72 h solo para conseguir servidor e instalar el software base. Identifica tres actividades críticas, sus límites y prioridades, y propone cómo reducir la dependencia.

##### Resolución

  * **Supermercados.** La entrega se espera a las 06:00. El retraso de 6 h sitúa el impacto contractual y reputacional a las 12:00, 8 h después del incidente. Un RTO propuesto para sostener la entrega prevista es 2 h desde el incidente. Se debe confirmar con el responsable si es viable.
  * **Nómina.** El plazo es 17:00, 13 h después del incidente. El RTO debe ser inferior a 13 h y dejar tiempo para procesar la nómina de 300 personas.
  * **Hospitales.** El caso fija consecuencias graves al superar 24 h de incumplimiento diario. El RTO debe ser menor que ese límite y dejar tiempo para producir y entregar. La hora exacta del compromiso diario debe confirmarse antes de fijar un valor más preciso.
  * **Prioridad.** Con los límites anteriores, el primer compromiso es supermercados, seguido por nómina y hospitales. La prioridad definitiva debe validarse con los horarios de cada operación y la gravedad del impacto. El ERP no se recupera en ninguno de esos horizontes con una preparación de al menos 72 h.
  * **Estrategia.** Reducir la dependencia de la única planta: prever acceso a pedidos e inventario desde un entorno alternativo y respaldos disponibles fuera del edificio. La recuperación tecnológica debe acompañarse de alternativas para insumos refrigerados, producción y distribución.


