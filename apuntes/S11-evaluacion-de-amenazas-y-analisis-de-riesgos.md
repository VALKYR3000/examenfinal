△

## Semana 6 · S11. Evaluación de amenazas y análisis de riesgos

  1. Introducción
  2. Concepto de amenaza
  3. Clasificación de amenazas
  4. Análisis de riesgos y elementos clave



### 01Introducción

#### Del impacto de la interrupción a sus causas

La evaluación de amenazas es una actividad fundamental dentro del análisis de riesgo Una vez que se han identificado las funciones críticas o procesos críticos de una organización y evaluado el impacto que tendría su interrupción, ya sea por la presencia de algún evento disruptivo, esto gracias a un Análisis de Impacto al Negocio es

##### momento de preguntarse

¿Qué puede poner en peligro esos procesos y activos?

### 02Concepto de amenaza

#### Qué es una amenaza

  * Características:
  * Es posible, puede ocurrir.
  * Se identifica y analiza antes de que provoque una interrupción.
  * Puede tener origen natural, tecnológico, humano o externo.
  * Un corte prolongado de energía eléctrica en la ciudad.
  * Un ataque cibernético contra la red corporativa.
  * Un terremoto en la zona donde está ubicada la empresa.



#### Amenaza e incidente: el apagón del centro de datos

##### Enunciado y datos

El caso menciona cortes eléctricos, ciberataques y terremotos como amenazas, y los compara con eventos que efectivamente interrumpen las operaciones. El ejemplo principal distingue tres situaciones en un centro de datos.

##### Resolución

Situación| Clasificación| Explicación  
---|---|---  
Existe la posibilidad de un apagón prolongado.| Amenaza potencial.| Se analiza antes de que ocurra para anticipar consecuencias.  
Ocurre el apagón, pero el UPS y el generador mantienen los servicios.| Amenaza materializada sin interrupción significativa del negocio.| Los controles funcionan. El evento eléctrico requiere registro y seguimiento, pero en el sentido de continuidad usado por el caso no es un incidente disruptivo.  
Ocurre el apagón, falla el generador, se detienen los servidores y no se procesan pagos.| Incidente disruptivo.| La interrupción ya afecta un proceso del negocio; corresponde responder y recuperar.  
  
##### Variantes que también presenta la sesión

Antes del evento: amenaza| Cuando produce interrupción: incidente  
---|---  
Posible ataque contra la red corporativa.| Ransomware que cifra la información y deja los servicios indisponibles.  
Posible terremoto en la zona de la empresa.| Terremoto ocurrido que daña las oficinas y afecta sus operaciones.  
Posible corte prolongado de energía en la ciudad.| Apagón que efectivamente detiene los servidores.  
  
**Regla de decisión:** posibilidad → amenaza; evento ocurrido con interrupción significativa → incidente disruptivo. **Error típico:** asumir que toda amenaza materializada exige activar el DRP completo. La respuesta depende de la afectación y de los criterios de activación del plan.

### 03Clasificación de amenazas

#### Clasificación de amenazas: dos criterios y once ejemplos

##### Enunciado y datos

Una amenaza puede admitir más de una lectura causal. Por ejemplo, el phishing es una técnica de ataque tecnológica que depende de la acción humana. La clasificación elegida debe justificarse con el contexto.

##### Resolución

##### Paso 1. Clasificar por fuente o causa

Grupo| Ejemplos del caso| Criterio de identificación  
---|---|---  
Naturales| Terremotos, inundaciones, tormentas, incendios forestales y erupciones volcánicas.| Fenómeno de la naturaleza que origina la amenaza.  
Humanas| Sabotaje, terrorismo, fraude, errores humanos y huelgas.| Acción intencional o involuntaria de personas.  
Tecnológicas| Malware/ransomware, DDoS, fallas de hardware, phishing y robo de credenciales, fallas de sistemas/aplicaciones e interrupciones de servicios tecnológicos.| Afectación relacionada con sistemas, equipos, infraestructura o servicios TI.  
Sociales o sanitarias| Pandemias, conflictos sociales, inestabilidad política, paros/protestas y emergencias de salud pública.| Evento del entorno social o de salud pública.  
  
##### Paso 2. Clasificar por procedencia

N.º| Ejemplo del caso| Procedencia indicada| Justificación  
---|---|---|---  
1| Falla de servidor o hardware crítico de la organización.| Interna| Se origina en su infraestructura.  
2| Error al configurar un firewall o sistema de red.| Interna| Proviene de la administración interna del sistema.  
3| Inyección SQL contra la aplicación web pública y la base de clientes.| Externa| El ejemplo presupone un atacante externo.  
4| Robo de un equipo corporativo con información confidencial.| Externa| Así lo clasifica el caso; presupone autor externo. Si lo roba un empleado, cambia a interna.  
5| Sabotaje de un empleado descontento.| Interna| La persona pertenece a la organización.  
6| Corte prolongado del suministro eléctrico del centro de datos.| Externa| Se presupone falla del suministro del proveedor.  
7| Indisponibilidad de un servicio cloud/SaaS contratado.| Externa| El origen está en un proveedor.  
8| Renuncia masiva o pérdida de personal clave.| Interna| Afecta la disponibilidad del propio personal.  
9| Malware que entra mediante correo de phishing.| Externa| El ataque llega desde fuera en el ejemplo.  
10| DDoS contra servicios web.| Externa| El ataque procede del entorno externo.  
11| Deepfake de un directivo para solicitar una transferencia.| Externa| El ejemplo presupone suplantación por un tercero.  
  
La clasificación general de añade el **uso inadecuado de recursos propios** como amenaza interna y los **sismos** como externos. La falla de infraestructura interna y el sabotaje de un empleado también son internos; los ataques de ciberdelincuentes, el corte eléctrico del proveedor y la indisponibilidad cloud/SaaS son externos. Son variantes del mismo criterio, no nuevos cálculos.

**Resultado:** cada amenaza puede describirse con dos etiquetas: causa y procedencia. Un corte del proveedor eléctrico es tecnológico/infraestructural y externo; un error de configuración es humano y de procedencia interna. **Error típico:** pensar que «tecnológica» significa «externa» o que una amenaza solo puede tener una clasificación.

### 04Análisis de riesgos y elementos clave

#### Reconocer los cuatro elementos del riesgo

##### Enunciado y datos

Identificar qué es la amenaza, qué debilidad facilita el daño, qué recurso se afecta y qué consecuencia tiene para el negocio. La mención breve de malware/ransomware en y los ejemplos de se desarrollan con este esquema, sin asignar probabilidades que el caso no proporciona.

##### Resolución

Elemento| Ejemplos del caso| Cómo reconocerlo  
---|---|---  
Amenaza| Sismo, ransomware, error humano y corte prolongado de energía.| Evento o condición que podría causar la afectación.  
Vulnerabilidad tecnológica| Servidor sin parches, software desactualizado, falta de redundancia, configuración insegura o por defecto.| Debilidad del sistema que permite el daño o agrava sus consecuencias.  
Vulnerabilidad organizacional| Personal sin capacitación, falta de políticas de respaldo, dependencia de una sola persona.| Debilidad de gestión, procesos o capacidades humanas.  
Vulnerabilidad física| Edificio sin adecuada protección antisísmica, ubicación expuesta, acceso físico sin controles, ausencia de detección/protección contra incendios.| Condición de instalaciones y entorno que incrementa la exposición.  
Activo crítico| Servidores, bases de clientes, personal especializado, oficinas/centro de datos e información financiera.| Recurso necesario para procesos importantes, cuya afectación genera consecuencias significativas.  
Impacto financiero| Pérdida de ingresos y costos adicionales.| Consecuencia económica.  
Impacto operativo| Interrupción de servicios y paralización del proceso de pagos.| Consecuencia sobre la operación.  
Impacto legal/regulatorio| Multas por incumplimiento de protección de datos.| Consecuencia por obligaciones incumplidas.  
Impacto reputacional| Pérdida de confianza de clientes y deterioro de imagen.| Consecuencia sobre confianza y reputación.  
  
##### Activos críticos en tres organizaciones

Organización| Ejemplos del caso| Explicación del carácter crítico  
---|---|---  
Empresa de software| Base de clientes, servidores de aplicaciones, código fuente y personal con conocimiento del producto.| Permiten operar, desarrollar y mantener los servicios.  
Hospital| Historias clínicas, personal médico especializado y equipos de soporte vital.| Sostienen la atención y decisiones clínicas; su indisponibilidad puede impedir servicios esenciales.  
Banco| Sistema de transacciones electrónicas, red de cajeros y bases de clientes/transacciones.| Permiten ejecutar y registrar operaciones financieras.  
  
Los activos incluyen bienes físicos, sistemas, información, personas y otros intangibles como propiedad intelectual o relaciones clave. **Error típico:** llamar «riesgo» a una lista de activos o llamar «vulnerabilidad» al ransomware. El ransomware es la amenaza; la falta de parches es una vulnerabilidad.

#### Ejemplo de redacción: ransomware y base de clientes

##### Enunciado y datos

La amenaza aprovecha una debilidad, afecta un activo y genera consecuencias. Por ello, una redacción coherente es:

##### Resolución

Elemento| Dato del ejemplo  
---|---  
Amenaza| Ataque de ransomware.  
Vulnerabilidad| Falta de actualización de parches de seguridad.  
Activo crítico| Base de datos de clientes.  
Impacto| Indisponibilidad de información, interrupción del servicio y pérdidas económicas.  
  
##### Desarrollo y resultado

**Existe el riesgo de que un ataque de ransomware aproveche la falta de actualización de parches de seguridad y afecte la base de datos de clientes, generando indisponibilidad de la información, interrupción del servicio y pérdidas económicas.**

No se afirma que el ataque ya haya ocurrido. Después de redactarlo, falta valorar probabilidad e impacto y decidir el tratamiento. **Error típico:** escribir solo «riesgo de ransomware» y omitir la debilidad, el recurso afectado y las consecuencias.

#### Ejercicio propuesto: escenario DDoS en comercio electrónico

##### Enunciado y datos

Ordenar cuatro elementos: interrupción de ventas y pérdidas económicas; plataforma de comercio electrónico; ataque DDoS; falta de mecanismos adecuados de protección y mitigación frente a DDoS.

##### Resolución

##### Solución paso a paso

Paso| Pregunta| Respuesta  
---|---|---  
1| ¿Qué puede ocurrir?| Ataque DDoS: amenaza.  
2| ¿Qué facilita que cause daño?| Protección y mitigación insuficientes: vulnerabilidad.  
3| ¿Qué recurso se afecta?| Plataforma de comercio electrónico: activo crítico.  
4| ¿Qué sucede al negocio?| Interrupción de ventas y pérdidas económicas: impacto.  
  
**Redacción final:** existe el riesgo de que un ataque DDoS, debido a la falta de mecanismos adecuados de protección y mitigación, afecte la plataforma de comercio electrónico y genere interrupción del servicio de ventas y pérdidas económicas.

**Resultado:** están presentes los cuatro componentes y su relación causal. El enunciado no proporciona frecuencia, probabilidades ni montos; por eso la solución no añade una puntuación ficticia. Como tratamiento modelo podría evaluarse protección DDoS y procedimientos de respuesta, pero su capacidad y costo requieren análisis posterior.

#### Finalidad del análisis de riesgos

¿Qué es el análisis de riesgo?

Es el proceso que permite analizar las amenazas que podrían afectar a la organización y estimar su probabilidad de ocurrencia y el impacto que ocasionarían, con el fin de determinar el nivel de riesgo y establecer prioridades para su tratamiento..

Probabilidad: ¿Qué tan probable es que ocurra la amenaza?

Impacto: Si ocurre, ¿qué tan graves serían sus consecuencias?

#### Valoración cualitativa del riesgo

**Combinación de las categorías** Riesgo = Probabilidad × Impacto

Se aplican escalas y una matriz definidas. El resultado permite priorizar la exposición; los rangos no son universales.

#### Componentes de la valoración

Probabilidad, impacto y nivelElemento| Significado  
---|---  
Probabilidad| Posibilidad de que ocurra la amenaza según una escala definida.  
Impacto| Gravedad de las consecuencias si ocurre.  
Nivel de riesgo| Resultado combinado que se interpreta mediante la matriz y criterios de prioridad.  
  
#### Ejemplo cualitativo: fallo de disco sin backups automáticos

##### Enunciado y datos

Una empresa de software enfrenta un fallo del disco duro de su servidor y no realiza backups automáticos. El activo es la base de datos. El caso contempla pérdida total de la base e interrupción de servicios, y asigna probabilidad **3 (Media)** e impacto **4 (Alto)**.

##### Resolución

##### Desarrollo

  * La amenaza es la falla del disco; la vulnerabilidad es no disponer de backups automáticos adecuados.
  * El activo crítico es la base de datos y el impacto es su pérdida, acompañada de interrupción del servicio.
  * Se multiplican los valores ordinales ya asignados: **puntuación = P × I = 3 × 4 = 12**.
  * Se interpreta la puntuación según la matriz del propio ejemplo.



**Resultado en la sesión 11: 12 → riesgo Alto.** La sesión 12 utiliza otros umbrales y ubica 12 en Medio. No hay error aritmético: el nivel depende de la matriz adoptada. Nunca debe trasladarse una etiqueta entre matrices sin comprobar sus rangos.

##### Interpretación y respuesta modelo

El resultado exige priorizar medidas según los criterios del ejemplo. Un tratamiento modelo es implementar copias automáticas, independientes y comprobadas mediante restauraciones, además de valorar redundancia. El respaldo reduce principalmente las consecuencias de perder el disco; no impide por sí mismo que el hardware falle. **Error típico:** interpretar 3 como 30 % o 12 como dinero. Son categorías ordinales y una puntuación de priorización.

#### Diferencia entre BIA y análisis de riesgos

Dos análisis complementariosCriterio| BIA| Análisis de riesgos  
---|---|---  
Objeto| Procesos y funciones, consecuencias y evolución temporal.| Amenazas, vulnerabilidades, activos y exposición.  
Objetivo| Prioridades y requisitos de recuperación.| Probabilidad, impacto y nivel de riesgo.  
Pregunta| ¿Qué ocurre si se interrumpe y cuánto tiempo puede tolerarse?| ¿Qué puede causarlo y qué tan probable y grave es?  
Resultado| MTPD, RTO, RPO, WRT y recursos.| Escenarios valorados y prioridades de tratamiento.  
Repositorio de código| Impacto de perder acceso y tiempo requerido para recuperarlo.| Posibilidad de DDoS y preparación frente al ataque.  
  
#### Caso de estudio: aplicación web para una clínica privada

##### Enunciado y datos

La aplicación permite agendar citas, almacenar historias clínicas y realizar pagos online. El equipo trabaja de forma híbrida y aloja la app en servicios cloud. Se pide identificar activos críticos, amenazas internas/externas y posibles vulnerabilidades.

##### Resolución

##### Paso 1. Identificar los activos

La base de datos clínica, los datos de salud, el servidor de autenticación, el código fuente, las credenciales de acceso y la plataforma de pagos son activos señalados por la solución orientativa. También dependen de la disponibilidad de la app y de los servicios cloud. Una aplicación en la nube sigue teniendo riesgos de acceso, configuración, proveedor y recuperación.

##### Paso 2. Construir los cinco escenarios del caso

Amenaza| Vulnerabilidad| Activo crítico| Impacto principal  
---|---|---|---  
Ransomware.| Sistemas sin parches y controles de seguridad insuficientes.| Base de datos clínica.| Cifrado/indisponibilidad e interrupción del servicio.  
Error humano en producción.| Acceso sin control de cambios ni revisiones.| Servidor de autenticación.| Caída del sistema, bloqueo de usuarios o acceso indebido.  
Sabotaje interno de un ex empleado.| Repositorio sin control de accesos ni auditoría.| Código fuente.| Fuga de propiedad intelectual o introducción de código malicioso.  
Phishing.| Personal sin capacitación y ausencia de MFA.| Credenciales y plataforma de pagos.| Pérdida financiera y robo de datos bancarios.  
Ingeniería social que provoca fuga.| Empleados sin capacitación en seguridad.| Datos de salud del paciente.| Exposición de datos sensibles, incumplimientos y posibles multas.  
  
La tabla del caso es una respuesta orientativa: las vulnerabilidades se plantean como posibles, no como hechos comprobados en una auditoría. La procedencia del ransomware, phishing e ingeniería social se considera externa en esta solución modelo; el error de producción es interno. El caso llama «interno» al sabotaje del ex empleado: operativamente conviene distinguir que ya es externo a la plantilla, aunque conserve conocimiento o accesos de origen interno.

##### Paso 3. Redactar y proponer controles

Escenario redactado| Tratamiento modelo que responde a la debilidad  
---|---  
Un ransomware podría aprovechar sistemas sin parches, afectar la base clínica y dejar la atención digital indisponible.| Actualizar sistemas, limitar privilegios, segmentar y comprobar respaldos/restauración.  
Un error de producción podría aprovechar cambios sin revisión y dejar inoperativo el servidor de autenticación.| Revisar cambios, aprobar despliegues y disponer de reversión.  
Un ex empleado podría conservar accesos al repositorio, alterar o extraer código y causar daño operativo o intelectual.| Revocar accesos al desvincular personal, revisar privilegios y auditar el repositorio.  
El phishing podría aprovechar falta de capacitación y MFA, comprometer las credenciales de pagos y generar pérdidas.| MFA, capacitación, verificación de operaciones y gestión segura de credenciales.  
La ingeniería social podría inducir al personal a divulgar datos de salud y producir afectación legal/reputacional.| Verificar identidad y solicitudes, aplicar acceso mínimo y capacitar sobre manejo de datos.  
  
**Resultado:** una matriz con activos, amenazas, debilidades y consecuencias claramente relacionados. No hay valores de P e I en el enunciado; asignarlos requeriría antecedentes y una escala definida. **Error típico:** considerar que usar cloud transfiere todas las responsabilidades o que una multa tiene un importe conocido cuando el caso no lo da.

#### Según lo aprendido el día de hoy:

¿Qué es una amenaza?

¿Que es una vulnerabilidad?

¿Qué es un activo crítico?

#### Hospital Solidaridad: activos, amenaza, vulnerabilidad e impacto

##### Enunciado

El hospital gestiona historias electrónicas, citas, camas y recursos, facturación y seguros mediante un servidor interno con acceso desde Internet. TI no aplicó los parches recomendados el mes anterior. Un empleado abrió un adjunto de phishing que aparentaba provenir de una aseguradora; el ransomware se propagó y cifró la base. Durante dos días no se accedió a historias, se retrasaron cirugías y citas, hubo reclamos por atención y medicinas, quejas públicas e investigación por protección de datos.

##### Resolución

Identificación resueltaActivo crítico| Amenaza| Vulnerabilidad| Impacto  
---|---|---|---  
Base de historias clínicas| Ransomware que cifra información.| Parches sin aplicar y entrada mediante adjunto de phishing.| Dos días sin consulta clínica; afectación de la atención y exposición a investigación.  
Programación de citas y cirugías| Indisponibilidad del sistema por ransomware.| Dependencia del servidor y base afectados; protección insuficiente frente al escenario.| Retrasos de intervenciones y citas y reclamos de pacientes.  
Información de camas y recursos| Propagación del malware y cifrado.| Acceso al mismo entorno comprometido.| Limitación de la información necesaria para organizar la atención.  
Datos de pacientes y operación hospitalaria| Compromiso por el ataque.| Parches pendientes y apertura del adjunto.| Daño reputacional, quejas e investigación de protección de datos.  
  
El ransomware es la amenaza; la falta de parches es la vulnerabilidad. La información y los sistemas son activos; la indisponibilidad, retrasos y reclamos son consecuencias. El enunciado confirma cifrado, pero no demuestra una extracción de datos.

#### Preguntas de repaso resueltas

#### ¿Qué es amenaza?

Evento o condición potencial que puede causar daño o interrumpir actividades.

#### ¿Qué es vulnerabilidad?

Debilidad que facilita que una amenaza afecte un activo o agrave sus consecuencias.

#### ¿Qué es activo crítico?

Recurso indispensable para actividades prioritarias, cuya indisponibilidad o afectación genera consecuencias importantes.

#### Conclusiones

  * procesos críticos de la organización.
  * Analizar la relación entre amenaza, vulnerabilidad, activo crítico e impacto permite comprender los escenarios de riesgo que podrían afectar la continuidad del negocio.
  * La valoración de la probabilidad de ocurrencia de la amenaza y del impacto que ocasionaría permite determinar el nivel de riesgo y establecer prioridades para su tratamiento.


