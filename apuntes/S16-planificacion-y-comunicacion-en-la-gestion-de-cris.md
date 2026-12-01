◉

## Semana 8 · S16. Planificación y comunicación en la gestión de crisis

  1. Planificación de la gestión de crisis
  2. Propósitos y pilares de la gestión de crisis
  3. Plan de Gestión de Crisis
  4. Comunicación en crisis
  5. Aplicación a casos empresariales



### 01Planificación de la gestión de crisis

#### Ejemplo 1: caída de servidor por falla de hardware

##### Enunciado y datos

falla común de hardware. TI dispone de procedimientos de respuesta/DRP y el servicio puede recuperarse según lo planificado, dentro de la capacidad normal del equipo. No se proporcionan duraciones ni cantidades de datos perdidos.

##### Resolución

**Solución ordenada:**

  * Identificar la falla y delimitar el servicio afectado.
  * Aplicar las medidas de contención que correspondan: aislar o detener el componente para proteger la operación.
  * Ejecutar la recuperación prevista en el DRP: poner en línea el servidor alterno o restaurar el servicio, según el procedimiento real.
  * Probar conectividad, aplicación y operaciones relevantes del negocio.
  * Registrar el resultado y comunicar disponibilidad a los responsables.



**Clasificación:** incidente técnico/operativo, pues se resuelve con los recursos y mecanismos habituales. Aplicar un DRP no significa automáticamente que existe crisis.

**Cuándo cambiaría la respuesta:** si la recuperación no funciona, afecta procesos adicionales, amenaza los límites de continuidad o exige recursos extraordinarios, se reevalúa el impacto y se escala conforme a los criterios. Sin un RTO numérico no se calcula cumplimiento, y sin validación del negocio no se declara el servicio recuperado.

#### Ransomware: de la contención a la recuperación segura

##### Enunciado y datos

La sesión 15 presenta un ransomware que cifra sistemas centrales, afecta operaciones y expone datos sensibles. La sesión 16 desarrolla un atacante que cifra la base de datos de producción; el gráfico identifica base de datos, ERP, servidor de archivos y red corporativa. La evaluación señala que se afectan sistemas críticos y se compromete la continuidad.

##### Resolución

**Precisión:** son ejemplos docentes relacionados. El cifrado no demuestra por sí solo exfiltración; en el ejemplo de S15 se incluye exposición de datos, mientras que en S16 debe investigarse el alcance. No hay montos de pérdida, RTO/RPO numéricos ni tiempo de restauración confirmado. El «70%» del gráfico de S16 es una ilustración de avance, no una medición definida que permita calcular tiempos o declarar éxito.

##### Solución paso a paso

Fase| Acción del equipo técnico/operativo| Decisión o coordinación del CGC| Evidencia para avanzar  
---|---|---|---  
1\. Detectar y contener| Confirmar el incidente; aislar sistemas comprometidos; segmentar la red; detener temporalmente servicios afectados según procedimientos; proteger sistemas no afectados| Recibir reporte inicial y evaluar gravedad, alcance, incertidumbre y capacidad de respuesta| Inventario inicial de sistemas afectados, medidas de contención y estado de procesos críticos  
2\. Evaluar y escalar| Seguir conteniendo y reportar impactos técnicos| Activar el CGC si se cumplen los criterios; definir prioridades; autorizar especialistas forenses y presupuesto; revisar implicancias legales y de seguro| Criterios de crisis documentados, responsables designados, decisiones y recursos autorizados  
3\. Diagnosticar y preparar| Investigar origen y alcance; preservar evidencias; confirmar contención; validar respaldos en entorno aislado; preparar un entorno confiable| Recibir informe; acordar recuperación considerando dependencias, RTO/RPO y riesgo de reinfección| Respaldos íntegros y confiables, controles de contención efectivos, entorno de recuperación validado  
4\. Recuperar y comunicar| Restaurar progresivamente; probar datos, transacciones y funcionamiento antes de ampliar operación; monitorear estabilidad| Supervisar impacto en el negocio; ajustar prioridades; coordinar áreas y actualizar mensajes a partes interesadas| Servicios críticos probados y aceptados, situación y restricciones comunicadas, riesgos residuales registrados  
  
**Orden lógico visual:** detectar → contener → evaluar/escalar → diagnosticar → validar respaldos y entorno → restaurar → probar → ampliar operación → aprender.

##### Por qué debe escalar

No basta con identificar «ransomware». En el ejemplo se justifica el nivel estratégico porque afecta sistemas críticos, compromete actividades de negocio y requiere recursos extraordinarios, coordinación entre varias áreas y comunicación a clientes y otras partes interesadas. El CGC dirige esas decisiones; TI conserva la ejecución técnica. Ambas respuestas continúan coordinadas.

##### Prioridades de recuperación

  * Conocer procesos críticos y sus dependencias: identidad, redes, bases de datos, aplicaciones y servicios relacionados.
  * Comprobar que la información de respaldo permite cumplir el RPO o cuantificar la brecha real.
  * Restablecer primero las capacidades necesarias para prestar los servicios prioritarios; controlar el avance frente al RTO.
  * Validar con responsables del negocio que el servicio recuperado funciona y que los datos son utilizables.
  * Si el objetivo no puede cumplirse, informar la desviación al CGC y aplicar alternativas de continuidad.



**No es una solución válida:** restaurar de inmediato sin validar el respaldo o considerar segura la infraestructura solo porque vuelve a encender. La recuperación debe reducir la posibilidad de reinfección y comprobar la operación.

##### Mensajes modelo para el ejercicio

**A colaboradores:** «Hemos detectado un incidente que afecta servicios corporativos. El equipo especializado está conteniendo sus efectos. Utilice únicamente los canales y procedimientos alternos comunicados por su área; no conecte equipos afectados sin autorización de TI. Las actualizaciones se publicarán en el canal oficial disponible».

**A clientes:** «Estamos atendiendo un incidente que afecta parte de nuestros servicios. Hemos activado nuestros procedimientos de respuesta y recuperación. Lamentamos el impacto ocasionado. Informaremos por nuestros canales oficiales sobre la disponibilidad y las alternativas de atención. El alcance continúa en evaluación».

Estos mensajes son propuestas docentes. Deben adaptarse a hechos confirmados y a instrucciones realmente aprobadas; no aseguran que no hubo acceso a datos ni prometen una hora de recuperación no conocida.

#### Línea de mando ante una crisis

Operación y dirección estratégicaCriterio| Nivel técnico / operativo| Nivel estratégico / Comité  
---|---|---  
Enfoque| Contener y recuperar sistemas y servicios.| Proteger objetivos, personas, reputación y sostenibilidad.  
Decisiones| Acciones técnicas previamente autorizadas.| Prioridades y decisiones de alto impacto fuera de la autoridad delegada.  
Recursos| Utiliza y reporta los medios asignados.| Autoriza recursos extraordinarios.  
Comunicación| Informa hechos, acciones, tiempos y necesidades.| Define posición y lineamientos de comunicación a interesados.  
Relación| Ejecuta y verifica.| Dirige con información consolidada; no sustituye el trabajo técnico.  
  
### 02Propósitos y pilares de la gestión de crisis

#### Definición de gestión de crisis

La gestión de crisis es el conjunto de capacidades, mecanismos de coordinación y decisiones que permiten a una organización dirigir su respuesta ante una situación de alta gravedad e incertidumbre que requiere gestión a nivel estratégico.

Dirección y toma de decisiones Permite establecer prioridades y tomar decisiones estratégicas bajo condiciones de presión e incertidumbre.

Coordinación Articula a la alta dirección, áreas operativas, equipos técnicos y otras partes involucradas en la respuesta.

Continuidad y recuperación Orienta las decisiones necesarias para proteger las actividades prioritarias y favorecer la continuidad y recuperación del negocio.

##### La gestión de crisis no sustituye la respuesta operativa ni la recuperación

las dirige y coordina desde el nivel estratégico.

#### Pilares de la gestión de crisis

  * **Evaluación y escalamiento.** Determinar gravedad, alcance, impactos y capacidad de respuesta; reconocer cuándo se necesita dirección estratégica.
  * **Equipo preparado.** Grupo designado y capacitado con alta dirección, áreas críticas y apoyo especializado.
  * **Plan de Gestión de Crisis.** Lineamientos, roles, procedimientos y recursos integrados a la continuidad; actualización y prueba periódicas.
  * **Decisiones y comunicación.** Prioridades sustentadas en información confiable; mensajes claros, oportunos y coherentes.



### 03Plan de Gestión de Crisis

#### Contenido del Plan de Gestión de Crisis

Documento que establece cómo dirigir y coordinar la organización durante una crisis.

Elementos del planElemento| Qué define  
---|---  
Roles y responsabilidades| Quién dirige, ejecuta y brinda apoyo.  
Activación| Cuándo el incidente se considera crisis y quién tiene autoridad.  
Coordinación| Relación del Comité, equipos de soporte y áreas.  
Comunicación| Qué informar, a quién, cuándo, cómo y por qué canal.  
Procedimientos y recursos| Acciones, formatos y medios necesarios.  
  
#### Mantenimiento y soporte del plan de crisis

  * **Monitoreo y evaluación.** Seguir evolución e impactos y revisar decisiones mediante informes e indicadores.
  * **Herramientas.** Reportes de situación, listas de verificación, directorios y plantillas de comunicación.
  * **Pruebas y actualización.** Ejercicios periódicos, revisión del plan, lecciones y adaptación a cambios del contexto.



#### Relación entre plan de crisis y BCP

Planes que actúan coordinadamentePlan de Gestión de Crisis| Plan de Continuidad del Negocio  
---|---  
Define prioridades y autoriza recursos.| Mantiene actividades prioritarias a un nivel aceptable.  
Dirige y alinea áreas de la respuesta.| Ejecuta estrategias de continuidad, sitios y formas alternas de trabajo.  
Gestiona mensajes a públicos internos y externos.| Recupera procesos y recursos según RTO, RPO y MTPD.  
  
#### Incendio en el centro de distribución de comercio electrónico

##### Enunciado y datos

Incendio a las 6:30 a. m. en el centro principal; el local se evacúa y bomberos restringen el acceso. La instalación procesa el **70% de los pedidos diarios**. Hay pedidos pendientes y clientes esperando entregas; se desconoce cuándo podrá volver a utilizarse. El ejemplo contempla centro alterno y operadores logísticos previamente considerados.

##### Resolución

##### Diagnóstico

Se justifica una gestión de crisis por riesgo físico, pérdida de una capacidad principal, incertidumbre de disponibilidad y afectación a compromisos con clientes. La primera prioridad es la seguridad y el control del acceso. No se informa el estado de las personas, daños, cantidad de pedidos, inventario perdido o capacidad real del alterno.

##### Cálculo que sí permiten los datos

Si **N** representa los pedidos diarios, la carga habitualmente procesada por el centro afectado es:

**Pedidos expuestos a la interrupción = 0,70 × N.**

Ejemplo exclusivamente didáctico: si se supusieran 1.000 pedidos/día, la carga expuesta sería 700 pedidos/día. Ese total no es un dato del caso. El 70% no demuestra que todos esos pedidos se perderán o retrasarán; el efecto final depende de la recuperación y la capacidad alterna.

##### Solución: dos niveles que actúan coordinados

Prioridad| Dirección estratégica: CGC| Ejecución de continuidad: BCP  
---|---|---  
Seguridad| Coordinar con responsables y autoridades; impedir decisiones que expongan personas| Evacuar según protocolos, controlar acceso y verificar situación del personal  
Impacto| Evaluar compromisos, clientes, recursos y riesgos| Identificar pedidos pendientes, inventario disponible y capacidades de otras ubicaciones  
Alternativa| Autorizar capacidad adicional y presupuesto; definir prioridades| Activar centro alterno previsto; redistribuir personal, inventario y pedidos accesibles; habilitar operadores considerados  
Atención prioritaria| Dar criterios para pedidos comprometidos y necesidades críticas| Preparar y despachar según esos criterios y capacidad real  
Recuperación| Supervisar requisitos RTO/RPO/MTPD y restricciones| Medir tiempos, integridad de información y rendimiento; recuperar progresivamente  
Comunicación| Aprobar mensajes, responsables y actualizaciones| Proporcionar datos confirmados de pedidos, plazos y opciones de atención  
  
**Condición esencial:** no se puede trasladar inventario desde una instalación cuyo acceso está restringido sin autorización competente. La solución utiliza los recursos que realmente estén disponibles y evalúa brechas de capacidad.

##### Mensaje modelo a clientes

«Un incendio en nuestro centro principal de distribución está afectando la preparación de algunos pedidos. La instalación fue evacuada y el acceso permanece restringido por las autoridades. Hemos activado alternativas logísticas y estamos revisando los pedidos comprometidos. Lamentamos las molestias; informaremos a cada cliente sobre el estado de su pedido y las opciones disponibles por nuestros canales oficiales».

**Seguimiento sugerido:** pedidos pendientes, capacidad alterna disponible, pedidos despachados, restricciones de acceso y tiempo restante frente a objetivos de continuidad. No se promete una hora de entrega sin respaldo operativo.

### 04Comunicación en crisis

Conjunto de mensajes, canales, responsables y mecanismos para proporcionar información oportuna, clara y coherente a los interesados internos y externos.

  * **Informar.** Explicar lo ocurrido, las acciones en curso y lo que necesita conocer cada público.
  * **Orientar.** Indicar acciones concretas cuando las personas deben actuar.
  * **Coordinar y preservar confianza.** Reducir contradicciones, rumores e incertidumbre con información confiable y actualizada.



#### Por qué la comunicación influye en la respuesta

  * Reduce rumores y versiones incorrectas con información confirmada.
  * Permite que áreas y personas actúen con mensajes comunes.
  * Orienta sobre seguridad, alternativas y continuidad del servicio.
  * Protege confianza y credibilidad con transparencia y coherencia.



La demora, contradicción o falta de información puede agravar la crisis.

#### Características de un buen mensaje

Criterios de comunicaciónCualidad| Aplicación  
---|---  
Claro| Lenguaje simple, directo y sin ambigüedades ni tecnicismos innecesarios.  
Oportuno| Comunicar rápido lo confirmado e indicar qué sigue en evaluación.  
Transparente| Dar información relevante con honestidad; reconocer errores cuando corresponda.  
Empático| Reconocer preocupación e impacto sobre las personas con respeto.  
Coherente| Mantener consistencia entre voceros, canales y áreas.  
Accionable| Indicar instrucciones concretas de seguridad o uso de alternativas.  
  
#### Samsung Galaxy Note7: adaptar el mensaje a nueva evidencia

##### Enunciado y datos

El caso describe problemas de sobrecalentamiento de la batería del Galaxy Note7, con incendios, quemaduras y daños materiales. Indica 92 incidentes de sobrecalentamiento en EE. UU., 26 reportes de quemaduras y 55 de daños materiales. Presenta un retiro inicial de aproximadamente un millón de equipos y, tras nuevos incidentes en equipos de reemplazo, un retiro ampliado de aproximadamente 1,9 millones de equipos en EE. UU.

##### Resolución

**Precisión numérica:** las cifras corresponden a categorías de reportes y pueden solaparse. No se suman 92 + 26 + 55 como si fueran incidentes distintos, ni se suman un millón y 1,9 millones como si fueran lotes adicionales independientes. La sesión no proporciona información suficiente para calcular tasas de falla.

##### Evolución que presenta la sesión

Momento indicado| Información nueva| Consecuencia para la comunicación  
---|---|---  
2 de septiembre de 2016| Se comunica el problema y el retiro inicial| Reconocer el riesgo y explicar cómo proceder con equipos afectados  
19 de septiembre| Se inicia reemplazo de equipos| Explicar procedimiento y evitar asegurar seguridad más allá de la evidencia disponible  
10 de octubre| Se reportan incidentes en reemplazos| Corregir el mensaje anterior y reconocer que la solución no ha resuelto el riesgo como se esperaba  
11 de octubre, según el caso| Se amplía el retiro y se emite instrucción de apagar/dejar de usar| Emitir una acción clara, uniforme y difundida por canales oficiales  
  
##### Pregunta: ¿Por qué no podía mantener el mensaje inicial?

**Respuesta desarrollada:** el mensaje inicial que presentaba los equipos de reemplazo como seguros perdió sustento cuando aparecieron incidentes en esos mismos equipos. Mantenerlo habría creado una falsa sensación de seguridad, contradicho la evidencia nueva y expuesto a usuarios a un riesgo todavía vigente. La organización debía reconocer el cambio, actualizar instrucciones y alinear todos sus canales.

**Secuencia correcta:** evidencia nueva → revisión del riesgo → decisión actualizada → mensaje corregido → instrucciones claras → seguimiento. La coherencia no exige repetir una afirmación equivocada; exige que la información actualizada sea consistente entre voceros y canales.

##### Aplicar las seis características de un buen mensaje

Característica| Cómo cumplirla en este caso  
---|---  
Claro| Identificar el modelo y el problema de sobrecalentamiento con lenguaje comprensible  
Oportuno| Actualizar al conocerse información relevante, sin esperar a tener todos los detalles de la investigación  
Transparente| Reconocer los reportes en reemplazos y los aspectos aún investigados  
Empático| Priorizar la seguridad y reconocer preocupación y molestias de usuarios  
Coherente| Difundir el mismo alcance e instrucciones por web, voceros, operadores y atención al cliente  
Accionable| Indicar apagar y dejar de usar el equipo, y acudir al canal oficial de devolución/cambio indicado  
  
##### Mensaje modelo para el análisis académico

«Hemos recibido reportes de sobrecalentamiento en algunos Galaxy Note7 de reemplazo. Esta información modifica nuestra evaluación anterior. Para proteger su seguridad, apague el Galaxy Note7 y deje de utilizarlo. Consulte el canal oficial de su operador o punto de compra para conocer el procedimiento de devolución o cambio. Lamentamos la preocupación y las molestias ocasionadas; actualizaremos la información conforme avance la investigación».

Es un modelo redactado para el ejercicio histórico, no un comunicado atribuido a Samsung ni una instrucción actual de retiro. En el documento final conviene evitar comillas de cita atribuidas a la empresa cuando se utiliza este texto nuevo.

#### Canales internos

Coordinación del personalCanal| Uso  
---|---  
Correo institucional| Comunicados, instrucciones oficiales, estado, documentos y lineamientos.  
Mensajería corporativa| Coordinación en tiempo real, alertas e información compartida.  
Teléfono o SMS| Avisos urgentes y contacto directo; alternativa si fallan otros medios.  
Reuniones de emergencia| Coordinación, decisiones y seguimiento, presencial o virtual.  
Intranet y sistemas de alerta| Información oficial, procedimientos, preguntas frecuentes y recursos si están disponibles.  
  
Se elige según urgencia, audiencia y disponibilidad de los medios durante la crisis.

#### Canales externos

Información a interesados externosCanal| Uso  
---|---  
Web corporativa| Comunicados oficiales y actualizaciones de situación accesibles a los interesados.  
Redes oficiales| Difusión rápida, actualizaciones y aclaración de dudas frecuentes.  
Comunicados de prensa| Posición formal para medios basada en información validada.  
Vocero oficial| Representación autorizada, mensajes consistentes y prevención de contradicciones.  
Atención al cliente| Líneas, chat y formularios para consultas, reclamos e instrucciones específicas.  
  
Todos deben transmitir información coherente, oportuna y veraz, emitida por personas autorizadas.

#### Errores que agravan la comunicación

  * **Demorar.** Deja espacio a rumores y desinformación.
  * **Ocultar o distorsionar.** Deteriora credibilidad y confianza.
  * **No designar vocero.** Provoca versiones contradictorias.
  * **Usar lenguaje confuso.** Impide comprender la situación y actuar.
  * **No monitorear medios.** Retrasa la detección de rumores y preocupaciones nuevas.
  * **Ignorar emociones.** Genera mensajes poco sensibles al impacto sobre trabajadores y clientes.



#### Plan de comunicación de crisis

  * **Responsables.** Coordinador de comunicación, vocero y equipo de apoyo.
  * **Interesados y contactos.** Públicos internos y externos, roles y directorio vigente.
  * **Canales.** Medios internos y externos por tipo y nivel de crisis.
  * **Aprobación y difusión.** Quién valida y cómo se autoriza y publica cada mensaje.
  * **Mensajes preparados.** Plantillas para interrupción, recuperación, preguntas y prensa.
  * **Monitoreo y actualización.** Seguimiento de medios, redes y necesidades de los públicos; frecuencia de actualización según la evolución.



### 05Aplicación a casos empresariales

#### Preguntas de repaso resueltas

#### ¿Qué es gestión de crisis?

Capacidades, mecanismos y procedimientos para dirigir y coordinar una situación grave e incierta, tomar decisiones estratégicas y comunicar a los interesados.

#### ¿Qué etapas comprende la gestión de riesgos?

Identificación, análisis, evaluación, tratamiento y monitoreo/revisión. Sus resultados alimentan la preparación de crisis y continuidad.

#### Conclusiones

  * La gestión de crisis permite dirigir y coordinar la respuesta ante situaciones de alta gravedad e incertidumbre, facilitando la toma de decisiones estratégicas y la continuidad del negocio.
  * La planificación previa permite definir responsables, criterios de actuación y mecanismos de coordinación, reduciendo la improvisación cuando ocurre una crisis.
  * Una comunicación de crisis clara, oportuna, coherente y transparente contribuye a orientar a las partes interesadas, reducir la desinformación y mantener la confianza durante la evolución de la crisis.


