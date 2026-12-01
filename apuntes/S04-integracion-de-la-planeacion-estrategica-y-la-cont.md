⇄

## Semana 2 · S4. Integración de la planeación estratégica y la continuidad

  1. Los niveles de la planeación estratégica y su relación con la continuidad
  2. Caso de aplicación
  3. Actividad en clase



### 01Los niveles de la planeación estratégica y su relación con la continuidad

#### Niveles de planeación

Alcance y responsablesNivel| Función| Horizonte habitual| Responsables  
---|---|---|---  
Estratégico| Define dirección, misión, visión, valores y objetivos de largo alcance.| 3 a 10 años.| Directorio y Gerencia General.  
Táctico| Traduce la estrategia en planes, prioridades y recursos; coordina áreas.| 1 a 3 años.| Gerencias y jefaturas.  
Operativo| Ejecuta tareas y procedimientos; monitorea y reporta resultados.| Días, semanas o meses.| Supervisores, responsables y equipos operativos.  
  
Los horizontes son habituales, no límites rígidos de la autoridad durante una interrupción.

#### Nivel estratégico: orientar y respaldar la continuidad

  * **Política y objetivos.** La Alta Dirección establece objetivos de continuidad alineados con misión, visión y estrategia.
  * **Prioridades.** Considera BIA, riesgos y contexto para respaldar actividades esenciales y requisitos como RTO, RPO y MTPD.
  * **Recursos.** Aprueba presupuesto e inversiones y asegura personas, tecnología, logística y terceros necesarios.
  * **Gobierno.** Designa responsables y define roles, responsabilidades y autoridad para decidir.
  * **Base de decisión.** Utiliza información objetiva, demuestra liderazgo y sostiene la preparación de la organización.



#### Nivel táctico: convertir las directrices en capacidades

  * **Análisis.** El Coordinador BCM facilita el BIA con las áreas, consolida impactos, dependencias y requisitos, y considera la evaluación de riesgos.
  * **Estrategias.** Identifica alternativas tecnológicas, organizativas y logísticas; evalúa requisitos, capacidad y viabilidad; eleva propuestas que necesitan aprobación estratégica.
  * **Planes.** Desarrolla y mantiene BCP, DRP, planes específicos y procedimientos asociados.
  * **Recursos y terceros.** Coordina personal, tecnología, infraestructura e información y gestiona proveedores críticos.
  * **Preparación.** Organiza capacitación, sensibilización, comunicación interna, ejercicios, simulacros y revisión de planes.
  * **Articulación.** Conecta dirección y operación con TI, gerencias funcionales, RR. HH., Comunicaciones, Legal, Cumplimiento y terceros críticos.



#### Nivel operativo: ejecutar y responder

Responsabilidades operativasAcción| Desarrollo  
---|---  
Detectar y reportar| Identificar anomalías y comunicar por los canales establecidos.  
Ejecutar| Aplicar guías y acciones de su rol, respetando tiempos y prioridades.  
Operar recursos| Usar sistemas, equipos, configuraciones, respaldos y conmutación autorizados.  
Comunicar y coordinar| Mantener informados a su equipo y al nivel táctico sobre avances y necesidades.  
Asegurar y controlar| Proteger datos y recursos, controlar accesos y conservar trazabilidad.  
Registrar y aprender| Documentar el evento y participar en la revisión y mejora.  
  
Participan administradores de sistemas, redes y bases de datos, soporte, operaciones, producción, logística, atención al cliente y mantenimiento. En un banco, el equipo detecta la caída de banca digital, aplica recuperación y failover, verifica el servicio, protege los datos y reporta al Coordinador BCM.

#### Articulación dinámica entre niveles

#### Dirección y ejecución

  1. **Estratégico** Define políticas, objetivos, autoridad, prioridades e inversiones; respalda recursos y supervisa mejoras.
  2. **Táctico** Coordina BIA y riesgos; evalúa estrategias; mantiene BCP y DRP; prepara recursos, proveedores, comunicación y ejercicios.
  3. **Operativo** Ejecuta procedimientos, aplica respuestas, usa recursos autorizados y registra resultados.



  * **Información que sube.** La operación reporta resultados y necesidades. El nivel táctico analiza y eleva recomendaciones y decisiones relevantes.
  * **Decisiones que bajan.** La dirección establece lineamientos y recursos; el nivel táctico los convierte en planes y coordina la ejecución.
  * **Retroalimentación.** Las lecciones de la ejecución permiten ajustar estrategias, recursos y preparación.



### 02Caso de aplicación

#### EcoGestion · Negocio e infraestructura

TecSolution ofrece EcoGestion, un servicio en la nube para que las pymes gestionen contabilidad, inventarios y facturación electrónica en tiempo real.

  * **Objetivo estratégico.** Estar entre las cinco empresas líderes de soluciones en la nube para pymes en Latinoamérica en cinco años y aumentar en 25 % la participación de mercado.
  * **Sede central.** En las oficinas administrativas trabajan 45 colaboradores de Gerencia, Ventas, Recursos Humanos y Finanzas.
  * **Infraestructura.** Aloja el servicio en AWS y conserva servidores locales para desarrollo y copias de seguridad críticas.
  * **Ingeniería.** El equipo de software despliega actualizaciones cada semana.



#### EcoGestion · Datos críticos y crecimiento

La empresa custodia datos financieros de más de 2 500 clientes. Su pérdida o indisponibilidad afectaría la facturación, expondría al negocio a multas y dañaría su reputación y retención de suscriptores.

La dirección busca crecer 25 % en el próximo semestre y ha digitalizado los procesos de venta. TI registra un aumento del 40 % en los intentos de intrusión desde redes externas durante el último mes.

#### EcoGestion · Escenario de ransomware

El cifrado de los datos podría impedir que los clientes accedan al servicio. La organización necesita prepararse para mantener la continuidad de EcoGestion y proteger su objetivo de crecimiento.

**Pregunta del caso.** ¿Cómo intervienen los niveles estratégico, táctico y operativo en la preparación y la respuesta?

#### EcoGestion: actuación de los tres niveles

Preparación y respuesta al ransomwareNivel| Actuación en el caso  
---|---  
Estratégico| Gerencia y Directorio priorizan disponibilidad de EcoGestion y protección de datos. Aprueban recursos para ciberseguridad avanzada, seguro digital y capacitación.  
Táctico| El Coordinador BCM articula TI, Operaciones, Finanzas, Legal y Seguridad. Coordina BIA y riesgos: RTO 4 h y RPO 1 h. Evalúa copias aisladas o inmutables, backups cada hora, recuperación en nube alternativa y acceso por mínimo privilegio. Documenta BCP y DRP y prepara recursos.  
Operativo: preparación| Verifica backups, mantiene credenciales según el cronograma y practica los procedimientos con soporte, administradores y programadores.  
Operativo: evento| A las 10:00 detecta el ransomware, reporta, contiene y aísla los sistemas. Restaura desde copias limpias en la nube aislada; verifica la operación y comunica avances.  
Retroalimentación| Resultados y lecciones de la recuperación regresan al nivel táctico y a la dirección para mejorar decisiones y capacidades.  
  
### 03Actividad en clase

#### Respaldo de datos y continuidad integral

##### Enunciado

Un terremoto destruye la oficina principal. Los datos están respaldados en nube. ¿Es suficiente para operar al día siguiente?

##### Resolución

Los datos son solo un recurso. También se necesitan personas disponibles, equipos, conectividad, accesos seguros, aplicaciones, instalaciones alternativas o teletrabajo, proveedores, autoridad y procedimientos probados. El BIA identifica qué se debe recuperar y el nivel táctico coordina la preparación; la operación aplica las alternativas autorizadas.

#### Preguntas de repaso resueltas

#### ¿Por qué deben articularse los tres niveles?

La dirección define prioridades y recursos; el táctico los convierte en preparación; el operativo ejecuta y reporta. La información de resultados permite corregir decisiones y capacidades.

#### Conclusiones

  * La Gestión de la Continuidad del Negocio debe estar alineada con la planeación estratégica, porque busca proteger las actividades, recursos y capacidades necesarios para alcanzar los objetivos de la organización.
  * Los niveles estratégico, táctico y operativo cumplen funciones diferentes pero complementarias: el estratégico orienta y decide; el táctico analiza, articula, coordina y prepara; y el operativo ejecuta y responde.
  * La preparación para la continuidad se sustenta en información objetiva, como el BIA y el análisis de riesgos, que permiten establecer requisitos de continuidad y orientar la selección de estrategias y capacidades.
  * La articulación entre los niveles es dinámica y continua: las decisiones estratégicas orientan la preparación, la preparación permite la ejecución y los resultados obtenidos retroalimentan la gestión y favorecen la mejora continua.
  * La continuidad contribuye a proteger los objetivos estratégicos frente a interrupciones, fortaleciendo la capacidad de la organización para responder, recuperarse y continuar prestando sus servicios prioritarios.


