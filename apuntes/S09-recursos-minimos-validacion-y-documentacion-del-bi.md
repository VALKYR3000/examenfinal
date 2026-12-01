▤

## Semana 5 · S9. Recursos mínimos, validación y documentación del BIA

  1. Identificación de recursos necesarios
  2. Validación y aprobación
  3. Documentación y comunicación
  4. Actividad en clase



### 01Identificación de recursos necesarios

#### Objetivo de identificar recursos

Objetivo: Para cada proceso crítico se identifican los recursos necesarios para su funcionamiento es decir todos aquellos recursos que son esenciales para la continuidad operativa de las funciones dentro de una organización y en caso de una interrupción o desastre.

#### Recursos humanos: tres pilares

No se trata de toda la planilla, sino de los roles indispensables o capacidades críticas.

##### Evaluar 3 pilares del Recurso Humano en el BIA

  * Estructura de Roles: Identificación por Roles (comité de crisis, personal operativo crítico, sustitutos (backups.)
  * Mapa de Competencias (Polifuncionalidad): busca identificar si la organización tiene la capacidad instalada (conocimientos y permisos legales) para ejecutar un proceso crítico cuando el titular está y no está (backups).



##### Se divide en dos dimensiones

  * Dimensión del conocimiento (El Saber) : conocimiento explicito y conocimiento tácito
  * Dimensión de la potestad.



#### Conocimiento explícito y sustitución

  * Dimensión del conocimiento:
  * Conocimiento explicito (técnico): Es el conocimiento que está en manuales, procedimientos y libros.
  * Conocimiento tácito (experiencia): Es el "saber hacer" que no está escrito en manuales. La intuición y experiencia.



##### Ejemplo

Escenario: Ataque de Ransomware en curso

  * Conocimiento Explícito (Lo que dice el DRP)



##### El plan es la regla general que debe seguir cualquier técnico. Dice

  * Identificación: Revise los registros (logs) del antivirus para confirmar la presencia de malware.
  * Contención: Una vez identificado el equipo infectado, proceda a apagarlo y desconectarlo del switch de red para evitar la propagación.
  * Comunicación: "Informe al Coordinador de BCM, Jefe de TI y al departamento legal inmediatamente.



¿Qué hace el Backup (el sustituto)? Revisa el plan y empieza a leer los registros del antivirus, puede tardar 15 minutos en confirmar el ataque. Para ese entonces, el virus ya infectó a más dispositivos.

#### Conocimiento tácito y experiencia

##### El experto, lo que él sabe es

  * El Patrón Visual: El experto observa que los ventiladores de tres servidores empezaron a girar al máximo al mismo tiempo y que los archivos en la carpeta compartida cambiaron de ícono. En 5 segundos sabe que es un ataque.
  * El Atajo de Emergencia: El experto sabe que ese virus específico se mueve por la red antes de que el antivirus lo detecte. En lugar de buscar el equipo infectado él sabe que debe desconectar el cable principal del servidor central de inmediato.
  * El Cuidado Crítico: El experto sabe que si desconecta el cable de la Base de datos (como dice el plan de apagar todo), los archivos se corrompen y el respaldo no servirá. Él sabe que tiene que ejecutar un comando antes de desconectar cable. Esa pausa de 3 segundos salva la información de la empresa.



#### Potestad: facultad para actuar

  * Dimensión de la potestad: Es la facultad legal, jurídica o administrativa otorgada a un rol para validar, firmar o autorizar acciones que comprometen a la organización ante terceros (bancos, gobiernos, clientes).



En continuidad, hay que poder legalmente.

  * Certificaciones Técnicas: Hay tareas que solo puede hacer alguien certificado (ejemplo un soldador de alta presión o un auditor certificado). Si el backup sabe hacerlo pero no tiene el título vigente, el proceso es ilegal o inseguro.
  * Firmas y Autorizaciones: Es la capacidad legal de representar a la empresa ante terceros (bancos, entidades del gobierno). Sin la firma autorizada, el proceso está bloqueado.



#### Caso: conocimiento técnico y potestad

#### Restauración después de un ciberataque

##### Enunciado

Un programador domina la limpieza y restauración de la base. En el supuesto del caso, la política aplicable exige que una persona con CISSP valide cambios en producción; el titular certificado está ausente.

##### Resolución

Existe capacidad técnica, pero falta la potestad requerida para validar el cambio. El BIA debe registrar esta dependencia y preparar un sustituto que cumpla la condición establecida por la organización, con formación, certificación y autoridad necesarias. La exigencia de CISSP pertenece al supuesto del caso.

#### Caso: autorización de pagos y nómina

  * Dimensión de la potestad: Caso Práctico: Continuidad en el Proceso de Pagos
  * Situación de Crisis: Inaccesibilidad a la sede central e indisponibilidad del Gerente de Finanzas durante la fecha de cierre de la nómina mensual.
  * El Conocimiento (Rol Operativo): El Analista de Tesorería posee el conocimiento técnico para estructurar y cargar el lote de pagos en la plataforma de la banca corporativa.
  * La Potestad (Rol Legal): El Subgerente de finanzas(o el Gerente de RRHH) cuenta con poderes notariales y credenciales bancarias de respaldo (Firma B/C) para autorizar transferencias de alta cuantía.
  * El Riesgo en el BIA: Si el Gerente de Finanzas (Firma A) se encuentra ausente y no se han registrado formalmente los flujos de aprobación alternos en el banco, el analista podrá preparar el pago, pero los fondos quedarán congelados. La potestad legal es el cuello de botella.
  * Solución de Continuidad: Implementar una Política de Delegación de Autoridad Financiera en Cascada.



Los tokens digitales y las facultades legales se configuran previamente en el sistema bancario para activarse automáticamente a favor del Contralor ante la ausencia del titular.

#### Para qué sirve la matriz de polifuncionalidad

Matriz de Polifuncionalidad Es una herramienta de gestión visual que permite identificar quiénes son las personas capacitadas para ejecutar las tareas de un proceso crítico y qué nivel de dominio tienen sobre ellas.

##### En el contexto del BIA sirve específicamente para

  * Identificar Puntos Únicos de Fallo (SPOF - Single Point of Failure)
  * Gestionar la Redundancia Humana
  * Planificar la Transferencia de Conocimiento
  * Facilitar la Toma de Decisiones en Crisis



#### Matriz de polifuncionalidad: servicio en la nube

Titulares, sustitutos y brechasTarea crítica| Titular| Backup 1| Backup 2| Observación de continuidad  
---|---|---|---|---  
Respuesta a ciberataques (SOC)| Jefe de Seguridad| Ing. de Redes: apto.| Analista junior: en formación.| El junior requiere conocimiento tácito y práctica de escenarios nuevos.  
Restaurar base de datos| DBA sénior| Ing. de Sistemas: apto.| No disponible.| Solo el DBA tiene la clave maestra: saber restaurar no basta sin acceso autorizado.  
Incidencias de nivel 3| Líder de Soporte| Desarrollador sénior: apto.| Jefe de Seguridad: consulta.| El Jefe de Seguridad también es titular en otra tarea: posible sobrecarga simultánea.  
Parches de emergencia| DevOps Engineer| Desarrollador sénior: apto.| Ing. de Redes: en formación.| La VPN administrativa solo está habilitada al titular y al primer backup.  
  
#### Dependencia de una sola persona

Se detecta una dependencia crítica de una única persona, lo que puede impedir la recuperación del proceso dentro del RTO.

Si solo el contador sabe cómo cerrar el mes contable y no está disponible durante el desastre, el proceso muere. La estrategia aquí es la transferencia de conocimiento previa al evento.

##### Se debe implementar estrategias para revertir este riesgo

Job Shadowing (Acompañamiento) Es la transferencia directa del conocimiento del experto al backup

  * La solución: El Backup se sienta con el Titular durante una jornada completa de trabajo (o durante un cierre mensual). Su única tarea es observar y preguntar Documentación de Pasos Críticos El experto debe documentar solo los puntos de decisión o excepciones.
  * Ejemplo: No escribas cómo usar el software, escribe qué hacer si el software muestra el Error 404 a fin de mes.



Eso es lo que el experto sabe y el backup no.

#### Rotación práctica de funciones

Rotación de Puestos Es la solución más agresiva y efectiva.

  * El Backup ejecute el proceso crítico mientras el Titular solo observa (sin intervenir a menos que sea necesario).
  * Esto garantiza que el conocimiento tácito pase a ser experiencia práctica para el sustituto.



#### Tecnología: sistemas y bases de datos

servidores de contingencia) se utilizarán?

Se refiere a todo lo que es tecnología y que permite ejecutar, mantener o recuperar los procesos importantes de la organización. Esto incluye tanto los elementos activos en operación como los preparados para contingencia o respaldo.

##### Entre ellos tenemos

  * Sistemas principales como ERP (SAP) , CRM, Plataformas web o aplicaciones empresariales Usados directamente en la operación diaria de procesos críticos.
  * Bases de datos:
  * Bases de datos en producción (MySQL, SQL Server, Oracle DB)
  * Respaldos periódicos de las bases de datos.



Son claves para restaurar la información en caso de pérdida o corrupción.

#### Sistemas de respaldo e infraestructura alternativa

  * **Copias de seguridad.** Programar respaldos automáticos de la información.
  * **Infraestructura de contingencia.** Disponer de un centro alterno, con servidores físicos o en la nube, que pueda asumir la operación.
  * **Recuperación en la nube (DRaaS).** Usar un servicio que permita restablecer la operación en otro entorno cuando el principal quede inutilizado.



#### Redes y acceso seguro

  * Servicio de internet
  * VPNs (para conexión remota segura)
  * Firewalls y sistemas de detección de intrusos Permiten que el acceso a los sistemas sea confiable incluso desde fuera de la oficina.



##### Importante

Además de los sistemas que se usan en el día a día, también se deben identificar los recursos tecnológicos de respaldo, como backups automáticos, servidores alternos o servicios en la nube.

Estos recursos no operan todo el tiempo, pero son clave cuando ocurre un incidente que interrumpe el proceso crítico.

#### Infraestructura física

  * Se refiere al lugar físico desde donde se llevan a cabo las operaciones y en caso de que el sitio principal esté dañado o inaccesible.
  * Pueden ser oficinas, centros de datos, almacenes ( condiciones normales) o una oficina alterna, centro de datos secundario o de respaldo, o acceso remoto desde casa con medidas de seguridad, en caso se vea afectado la continuidad del negocio.



#### Información y datos

  * Son los datos necesarios para continuar con el proceso.
  * Datos de clientes.
  * Historial de pagos y facturación.
  * Configuraciones del sistema.
  * Respaldos periódicos.
  * Aquí es donde entra el RPO: necesitas tener una copia actualizada de las transacciones, datos de clientes y configuraciones del sistema.



#### Equipos y herramientas

  * Son el medio físico que permite ejecutar tareas. La recuperación es imposible sin estos elementos.
  * Entre ellos:
  * Laptops, módems, impresoras
  * Dispositivos de autenticación o tokens.
  * Teléfonos corporativos o líneas de emergencia.



#### Servicios de terceros

  * Empresas externas o proveedores que proporcionan servicios, suministros o tecnología que soportan las operaciones del proceso crítico.
  * Pasarela de pagos. Si ellos no están disponibles, tampoco se podrá procesar pagos.
  * Proveedores de internet
  * Plataformas de correo o almacenamiento en la nube Muchas empresas no son autosuficientes, dependen de terceros para operar. Si estos fallan, se requiere un plan alterno o acuerdos SLA robustos ( Acuerdo de nivel de servicio).



#### Documentación para actuar

  * Es la información estructurada que guía al personal sobre qué hacer ante la interrupción.
  * Entre ellos: guías, manuales técnicos, listas de verificación, plan de continuidad del negocio (BCP), plan de recuperación de TI (DRP).
  * Estos documentos deben estar impresos o accesibles, con instrucciones claras de qué hacer, quién lo hace y en qué orden.



#### Recursos financieros

  * Fondos económicos que permiten ejecutar la estrategia de recuperación.
  * Se utilizan para :
  * Presupuesto de emergencia para activar planes de continuidad.
  * Pago a proveedores alternativos.
  * Contratación de servicios externos (DRaaS, técnicos, consultores).
  * Compra o alquiler de equipos temporales.
  * Gastos logísticos (transporte, alimentación, hospedaje si fuera necesario).Coberturas de seguros aplicables (si están previstas en el plan).



#### Prioridades, contingencias y responsables

¿Por qué es importante identificar los recursos necesarios?

  * Priorización en la recuperación: Una vez identificados, podemos priorizar qué recursos deben ser restaurados primero durante una crisis.
  * Planificación de contingencias: Conocer los recursos ayuda a desarrollar planes de contingencia adecuados para asegurar que todos los elementos necesarios para los procesos críticos puedan ser accesibles en caso de una interrupción.
  * Asignación de responsabilidades: Identificar quién tiene la responsabilidad de cada recurso garantiza que en caso de un incidente, las personas adecuadas actúen rápidamente



#### Ejemplo: recursos para pedidos online

Proceso crítico: Gestión de pedidos de una plataforma de compras en línea.

##### Recursos para la recuperación

  * Personal de soporte técnico: Personas que restauran los sistemas en caso de caída.
  * Backup de datos: Copias de seguridad de órdenes, inventarios y clientes.
  * Recursos alternativos: Servidores o infraestructura en la nube para garantizar la operación en caso de fallo del sistema principal.
  * Proveedores alternativos: Si el proveedor principal de entregas falla, otro proveedor debe estar disponible para garantizar que los pedidos se entreguen.
  * Financiamiento: Recursos financieros para cubrir los costos adicionales de la recuperación.



### 02Validación y aprobación

#### Validar y aprobar los resultados del BIA

  * Los resultados del análisis, que incluyen la identificación de procesos críticos, la evaluación de su impacto, los tiempos de recuperación necesarios (RTO, RPO), y las dependencias de recursos, sean aprobados por las partes interesadas clave de la



##### organización, tales como

  * Gerencia de alto nivel (por ejemplo, ejecutivos, directores generales).
  * Responsables de operaciones y departamentos críticos (por ejemplo, directores de TI, responsables de producción, etc.).
  * Equipos de continuidad del negocio o gestión de riesgos.
  * El propósito de esta aprobación es asegurar que los procesos críticos identificados realmente sean clave para la organización y que su impacto, tanto financiero, operacional, reputacional y legal hayan sido correctamente evaluado.



### 03Documentación y comunicación

#### Documentar y comunicar el BIA

##### Actividades clave

  * Documentar el BIA: Redactar un informe detallado con los hallazgos del análisis, incluyendo la identificación de los procesos críticos, su impacto, tiempos de recuperación (RTO/RPO) y recursos necesarios.
  * Comunicar los resultados: Informar a los responsables de la organización sobre los hallazgos del BIA y asegurarse de que todos los stakeholders estén al tanto de las prioridades de recuperación y los planes para garantizar la continuidad del negocio.



Objetivo: Después de la aprobación, se documenta todo el análisis realizado y asegurar que los resultados sean accesibles y comprendidos por las partes interesadas.

### 04Actividad en clase

#### Recuperación de facturación y recursos que faltan

##### Enunciado

Una empresa tiene sitio alterno, computadoras e Internet, pero no puede reanudar facturación. ¿Qué recursos pueden seguir faltando?

##### Resolución

  * **Personas.** Operadores y sustitutos con conocimientos, experiencia y autoridad.
  * **Datos.** Clientes, operaciones, configuración y copias recuperables según el RPO.
  * **Servicios y aplicaciones.** Sistema de facturación, bases de datos y servicios de terceros necesarios.
  * **Accesos y potestad.** Credenciales, tokens, permisos y facultades para autorizar operaciones.
  * **Documentación y fondos.** Procedimientos claros y accesibles y presupuesto para ejecutar la contingencia.



Disponer de infraestructura no garantiza recuperar un proceso si falta alguna dependencia esencial.

#### Preguntas de repaso resueltas

#### ¿Qué aporta la matriz de polifuncionalidad?

Muestra titulares y sustitutos, dominio de tareas y brechas de conocimiento, experiencia, accesos o autoridad. Detecta personas únicas y sobrecargas y orienta transferencia de conocimiento y capacitación.

#### Conclusiones

  * Los recursos necesarios permiten recuperar y mantener operativos los procesos priorizados.
  * Identificar dependencias y brechas ayuda a detectar obstáculos para cumplir los requerimientos de recuperación.
  * La validación y aprobación aseguran que los resultados del BIA sean aceptados por la organización.
  * La documentación y comunicación permiten que los resultados del BIA sean conocidos por las partes involucradas.


