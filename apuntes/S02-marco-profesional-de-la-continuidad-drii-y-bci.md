◎

## Semana 1 · S2. Marco profesional de la continuidad: DRII y BCI

  1. Continuidad del negocio desde una perspectiva histórica
  2. Componentes clave de la planeación estratégica
  3. Actividad en clase



### 01Continuidad del negocio desde una perspectiva histórica

#### De la reacción a la gestión estructurada

El enfoque reactivo depende de la improvisación y de decisiones de último momento. La gestión estructurada prepara una respuesta coordinada y basada en información.

#### Secuencia de continuidad

  1. **Anticipar** Comprender el contexto, identificar riesgos y actividades esenciales.
  2. **Preparar** Definir estrategias, planes, roles y capacidades.
  3. **Responder** Activar los mecanismos previstos ante la interrupción.
  4. **Recuperar** Restablecer operaciones al nivel definido.
  5. **Mejorar** Evaluar resultados y fortalecer capacidades con lo aprendido.



#### Evolución del alcance de la continuidad

El enfoque se amplió conforme crecieron la dependencia tecnológica, la complejidad de las operaciones y los riesgos de las organizaciones.

De la recuperación técnica a la resilienciaPeríodo| Enfoque| Aplicación  
---|---|---  
1950-1970| Recuperación ante desastres| Recuperar computadoras, datos y sistemas. El foco está en la infraestructura tecnológica.  
1980-1990| Continuidad del negocio| Mantener las actividades críticas. Se incorporan herramientas como el BIA y los sitios alternos.  
Desde 2000| Resiliencia organizacional| Integrar la continuidad a la estrategia y a las responsabilidades de la dirección. Se consideran ciberseguridad, cadena de suministro y terceros, además de marcos como ISO 22301.  
  
#### Por qué se amplió el enfoque

  * **Dependencia tecnológica.** Las fallas de TI afectan directamente clientes, ingresos, reputación y operación.
  * **Diversidad de interrupciones.** Sismos, huracanes, errores, fraudes y ciberataques muestran que recuperar datos no cubre todos los escenarios.
  * **Protección del negocio.** El BIA identifica actividades críticas y requisitos, a partir de los cuales se preparan estrategias y recursos.



El foco evoluciona desde recuperar tecnología hacia asegurar actividades prioritarias.

#### La continuidad se integra a la estrategia

A partir de los años 2000 se amplía su relevancia estratégica.

  * **Alta Dirección.** Asume liderazgo e integra la continuidad al gobierno y la sostenibilidad.
  * **Complejidad.** Ciberseguridad, terceros, suministro y eventos globales amplían los escenarios.
  * **Sistema de gestión.** ISO 22301, publicada en 2012, promueve procesos, roles, métricas, revisión y ciclo PHVA.
  * **Resiliencia.** Anticiparse, adaptarse y aprender requiere cultura de preparación y mejora permanente.



#### Sincronización operativa

“Gestionar es asegurar que el plan (BCP) nunca sea más viejo que el último cambio importante de la empresa”.

“¿Qué riesgo existe si la organización cambia, pero su continuidad permanece igual?

#### Sincronización del BCP con los cambios del negocio

#### Tres cambios que exigen revisar la continuidad

##### Enunciado

El BCP tiene seis meses de antigüedad. La base de recaudación migró a SaaS, la matrícula ahora opera 24/7 y genera el 80 % de los ingresos en una semana, y el personal de continuidad trabaja de forma remota.

  * El DRP todavía indica ir al centro de datos para reiniciar el servidor físico.
  * El BCP conserva un tiempo de recuperación de 24 horas para matrícula.
  * La coordinación de emergencia exige reunirse presencialmente en el campus.



##### Resolución

#### Migración a SaaS

Actualizar la estrategia, los procedimientos técnicos, los contactos y responsabilidades del proveedor. La recuperación debe responder a la infraestructura actual y comprobarse mediante pruebas.

#### Nueva criticidad de matrícula

Revisar el BIA y los impactos de la interrupción antes de confirmar o modificar el RTO. Un proceso 24/7 que concentra ingresos requiere requisitos coherentes con su nueva importancia.

#### Trabajo remoto

Actualizar canales de contacto, directorios, mecanismos de convocatoria y coordinación, acceso remoto y suplencias. La respuesta no puede depender exclusivamente de reunirse en el campus.

#### Problema común

El negocio cambió y los planes dejaron de representar la operación real. El mantenimiento debe acompañar los cambios tecnológicos, organizativos y de criticidad.

### 02Componentes clave de la planeación estratégica

#### DRI International

El DRI International es una organización profesional especializada en continuidad del negocio y resiliencia.

Disaster Recovery Institute International: Instituto Internacional de Recuperación ante Desastres

#### Professional Practices for BCM

Las Professional Practices for Business Continuity Management (PPBCM) del DRI International reúnen prácticas profesionales para gestionar la continuidad del negocio.

#### gestión del programa de continuidad del negocio

Un programa de BC no puede ser un esfuerzo aislado, debe ser un proyecto formal con el respaldo de la alta dirección.

  * Componentes clave: Establecer el alcance, definir roles y responsabilidades, asegurar el financiamiento y obtener la aprobación de los líderes. El éxito de todo el programa depende de este primer paso.



##### Ejemplo

La empresa asigna los roles responsables de la continuidad: comité de crisis, coordinador de BCM que revisa el BCP cuando se considere pertinente.

#### evaluación de riesgos

Este dominio se centra en identificar y evaluar las amenazas que podrían interrumpir las operaciones. Es el "saber a qué te enfrentas".

  * Componentes clave: Identificar las amenazas (naturales, tecnológicas, humanas) y las vulnerabilidades de la organización. Luego, se evalúa la probabilidad y el impacto de cada riesgo.



##### Ejemplo

Se detecta que una caída de internet afecta la matrícula virtual.

#### análisis de impacto en el negocio (bia)

El BIA es el corazón del programa de continuidad. Se utiliza para identificar los procesos y activos más críticos para la supervivencia de la organización.

  * Componentes clave:
  * RTO (Recovery Time Objective): El tiempo máximo aceptable para recuperar un proceso o recurso después de una interrupción.
  * RPO (Recovery Point Objective): La cantidad máxima de datos que se puede perder sin causar un daño significativo.
  * MTPOD (Maximum TolerablePeriod of Disruption): El tiempo máximo que un proceso puede estar inactivo antes de que el negocio sufra un daño inaceptable.



##### Ejemplo

La matrícula virtual genera 80% de ingresos → se vuelve proceso crítico. RTO < 1hr

#### desarrollo de la estrategia de continuidad

Con el BIA en mano, se definen las estrategias para recuperar las operaciones críticas.

  * Componentes clave:
  * Elegir soluciones para la recuperación de datos (ej. replicación), las instalaciones (ej.



oficinas alternas) y los recursos humanos.

  * Las estrategias deben ser coherentes con los RTO y RPO definidos.



##### Ejemplo

Usar servidores en la nube para evitar depender del campus físico.

#### 5\. Preparación y respuesta ante incidentes

Esta práctica define la estructura de mando y las acciones de los primeros minutos u horas. La prioridad es proteger a las personas y los activos y estabilizar la situación.

#### Ejemplo · Respuesta inmediata ante un ciberataque

  * Detectar y evaluar el incidente.
  * Aislar los sistemas comprometidos y proteger los sistemas que siguen operativos.
  * Activar a los responsables y coordinar las comunicaciones y acciones de respuesta previstas.



#### desarrollo e implementación del plan

Este dominio se trata de convertir las estrategias en planes de acción detallados y documentados.

  * Componentes clave: Crear planes específicos para la respuesta a incidentes, la gestión de crisis, la recuperación de desastres (TI) y la continuidad del negocio (procesos). Los planes deben ser claros, concisos y fáciles de usar en una situación de estrés. Deben incluir listas de contactos, procedimientos paso a paso y la asignación de responsabilidades.



##### Ejemplo

“En caso de caída del sistema, contactar al proveedor cloud en menos de 10 minutos”.

#### concientización y capacitación

  * Un plan es tan efectivo como las personas que lo ejecutan.
  * Este dominio asegura que todo el personal esté preparado.
  * El programa de capacitación debe ser continuo, con talleres y simulacros para que los empleados conozcan su rol y sepan cómo actuar en una crisis.



##### Ejemplo

Simulacros de caída del sistema para que todos practiquen.

#### ejercicios, mantenimiento y pruebas

  * La única manera de saber si un plan funciona es probándolo.
  * Este dominio se centra en la realización de pruebas, desde simulacros de escritorio hasta ejercicios completos, para identificar fallas y corregir errores antes de que ocurra un desastre real.



##### Ejemplo

Detectar que el BCP dice “ir al servidor físico” cuando ya todo está en la nube

#### gestión de la crisis y la comunicación

  * En una crisis, la comunicación es vital.
  * Este dominio se centra en la gestión del incidente en sí mismo, estableciendo un equipo de crisis y un plan de comunicación para interactuar con empleados, clientes, medios y autoridades.



##### Ejemplo

Uso de Teams o WhatsApp corporativo para coordinar al equipo remoto.

#### coordinación con entidades externas

  * La continuidad del negocio no ocurre en el vacío.
  * Este dominio subraya la importancia de coordinarse con proveedores, socios, clientes y autoridades para asegurar una recuperación fluida y completa.



#### Business Continuity Institute

Es una asociación profesional internacional especializada en continuidad del negocio y resiliencia, que desarrolla conocimiento, formación y buenas prácticas para orientar a profesionales y organizaciones en la gestión de la continuidad.

Business Continuity Institute: Instituto de Continuidad del Negocio

#### Good Practice Guidelines

El BCI desarrolla las Good Practice Guidelines (GPG), una guía profesional de buenas prácticas que proporciona una metodología para desarrollar y fortalecer la gestión de continuidad del negocio

#### Requisitos y buenas prácticas

  * Business Continuity Institute



##### Tener en cuenta

ISO 22301 nos establece requisitos para un BCMS.

DRII y BCI aportan buenas prácticas y metodologías profesionales que ayudan a orientar cómo desarrollar y gestionar la continuidad."

Organización de las buenas prácticas del BCIGrupo| Prácticas  
---|---  
Gestión| PP1: establecimiento del SGCN. PP2: adopción de la continuidad en la cultura organizacional.  
Técnicas| PP3: análisis. PP4: diseño de soluciones. PP5: habilitación de soluciones. PP6: validación.  
  
Las GPG, edición 7.0 de 2023, organizan estas seis prácticas bajo un enfoque de sistema de gestión. ISO 22301 establece requisitos; DRII y BCI ofrecen buenas prácticas y metodologías para desarrollarlos.

#### Bci 1. establecimiento de un sistema de gestión de continuidad del

Negocio Esta práctica establece las bases del BCMS.

Incluye aspectos relacionados con política, gobernanza, alcance, responsabilidades y mantenimiento del sistema mediante un ciclo continuo de actividades

#### Bci 2. adopción de la continuidad del negocio

BCI busca ir más allá de simplemente imponer que las personas cumplan una política.

El objetivo es desarrollar una cultura de continuidad, mediante educación, concientización y comprensión de por qué la continuidad es importante.

#### Bci 3.análisis

  * Esta fase es el corazón del ciclo. Incluye el Análisis de Impacto en el Negocio (BIA) y la evaluación de riesgos, similar a las prácticas profesionales del DRII, pero en este contexto se enmarcan como parte de un proceso continuo de entendimiento de la organización.



#### Bci 4. diseño de soluciones de continuidad del negocio

  * Se desarrollan las estrategias.
  * El BCI se enfoca en una amplia gama de soluciones, incluyendo la recuperación tecnológica, la respuesta de emergencia y las estrategias de regreso a la normalidad, basándose en los resultados de la fase de análisis.



#### Bci 5. habilitación de soluciones

  * Se implementa las soluciones acordadas en PP4, además de desarrollar la estructura de respuesta y los planes de continuidad necesarios para que puedan utilizarse cuando se necesiten.



#### Bci 6.validación

  * Es la fase de pruebas y auditorías.
  * El BCI enfatiza la importancia de probar los planes para identificar fallos y asegurar que sean efectivos. Es una validación continua, no un evento único.



### 03Actividad en clase

#### Aplicación de las prácticas del DRII

#### Cambio tecnológico: ¿qué práctica se relaciona principalmente?

Ejercicios, evaluación y mantenimiento del plan permiten detectar y corregir la desactualización. También intervienen el desarrollo e implementación de planes y la estrategia de continuidad. Tras migrar a SaaS se revisan procedimientos, dependencias, contratos, contactos y recuperación.

#### Cambio de criticidad: ¿cómo revisar las 24 horas?

La práctica de Análisis de Impacto al Negocio determina el impacto y los requisitos de recuperación. Antes de modificar el tiempo se analizan consecuencias, tolerancia, prioridades y necesidades del proceso de matrícula.

#### Trabajo remoto: ¿qué debe actualizarse?

Las comunicaciones de crisis y el mantenimiento del plan deben adaptar canales, convocatorias, contactos y coordinación al personal disperso. Los responsables deben conocer y practicar el mecanismo actualizado.

#### Preguntas de repaso resueltas

#### ¿Cuántas prácticas propone cada marco?

DRII desarrolla diez prácticas profesionales. BCI organiza seis buenas prácticas: establecimiento del sistema, adopción de la continuidad, análisis, diseño, habilitación y validación.

#### ¿Qué permite una gestión estructurada?

Preparar capacidades, probarlas y mantenerlas alineadas con cambios del negocio, en lugar de depender de decisiones improvisadas.

#### Conclusiones

  * Las prácticas profesionales del DRII y las buenas prácticas del BCI son importantes porque proporcionan un marco estructurado y probado para garantizar la continuidad del negocio es decir minimizan interrupciones, facilitan la recuperación rápida, fortalecen la resiliencia organizacional.
  * DRII y BCI no sustituyen a ISO 22301. Son referentes profesionales que proporcionan buenas prácticas para ayudarnos a gestionar la continuidad. DRI organiza su conocimiento en 10 Professional Practices y BCI, en su GPG 7.0, lo estructura en 6 Professional Practices orientadas al desarrollo de un BCMS.


