⇆

## Semana 7 · S13. Estrategias de recuperación según las necesidades del negocio

  1. Estrategias de recuperación
  2. Información necesaria para definir una estrategia
  3. Alineamiento con las necesidades del negocio
  4. Alternativas y estrategias de recuperación
  5. Selección de estrategias de recuperación
  6. Ejemplos aplicados
  7. Actividad en clase



### 01Estrategias de recuperación

#### Qué es una estrategia de recuperación

Es el conjunto de acciones y soluciones planificadas previamente que una organización establece para recuperar o reanudar sus actividades prioritarias y los recursos que las soportan, dentro de los requisitos de recuperación definidos por el negocio, ante una interrupción.

##### Las estrategias de recuperación buscan

Restablecer las actividades y procesos prioritarios dentro de los tiempos establecidos.

Cumplir los requisitos de recuperación definidos, como RTO y RPO.

Reducir el impacto de la interrupción y favorecer la continuidad de las operaciones.

#### De las alternativas a los procedimientos

#### Diseño de la recuperación

  1. **Alternativas** Identificar y evaluar opciones.
  2. **Estrategia** Seleccionar la combinación adecuada para las necesidades del negocio.
  3. **Procedimientos** Documentar acciones y recursos para implementarla y ejecutarla.



La estrategia constituye la base del BCP, DRP y los procedimientos de recuperación.

### 02Información necesaria para definir una estrategia

#### Información necesaria para definir estrategias

  * **Procesos y requisitos.** Actividades prioritarias identificadas en el BIA y sus RTO y RPO.
  * **Recursos y dependencias.** Personas, tecnología, instalaciones, información y proveedores necesarios para operar.
  * **Capacidad real.** Tiempo y condiciones actuales para restablecer cada recurso.
  * **Riesgos.** Amenazas naturales, tecnológicas, humanas y de terceros que pueden provocar la interrupción.



#### Requisitos por proceso

Necesidades de recuperaciónProceso| RTO| RPO  
---|---|---  
Pedidos online| 2 h| 15 min  
Facturación| 4 h| 1 h  
Gestión de clientes| 8 h| 4 h  
Reportes gerenciales| 24 h| 24 h  
  
Los objetivos se establecen con el BIA y las necesidades del negocio. Cada proceso puede requerir capacidades diferentes.

#### Recursos y dependencias del proceso

Qué debe recuperarseRecurso| Elementos  
---|---  
Infraestructura tecnológica| Servidores, redes, almacenamiento, comunicaciones y software.  
Personas| Usuarios, operadores, especialistas y equipos de soporte.  
Instalaciones| Oficinas, centros de datos, energía, climatización y seguridad física.  
Información| Bases, archivos, configuraciones, documentación y propiedad intelectual.  
Terceros| Nube, telecomunicaciones, logística y servicios tercerizados.  
  
#### Capacidad actual de recuperación

Comparación con el RTORecurso| RTO requerido| Capacidad actual| ¿Cumple?  
---|---|---|---  
Servidor de aplicaciones| 2 h| 5 h| No: brecha de 3 h.  
Base de datos| 2 h| 4 h| No: brecha de 2 h.  
Red y comunicaciones| 2 h| 2 h| Sí.  
Personal clave| 2 h| 1 h| Sí.  
  
También se revisan medios disponibles, dependencias y restricciones técnicas, operativas y contractuales. Las brechas deben cerrarse mediante alternativas viables.

#### Riesgos que orientan la recuperación

Se consideran los riesgos internos y externos que afectan la disponibilidad de las actividades y recursos prioritarios.

  * Fallas eléctricas o de hardware.
  * Ciberataques.
  * Incendios e inundaciones.
  * Fallas de proveedores.
  * Indisponibilidad de personal y otros eventos naturales, tecnológicos o sociales.



#### Pedidos online: detectar y cerrar la brecha

##### Enunciado y datos

**Situación.** El negocio requiere que el sistema de pedidos se recupere en 2 h; hoy tarda 5 h.

##### Resolución

**Fórmula:** Brecha que debe cerrarse = tiempo actual de recuperación − RTO requerido.

**Cálculo:** 5 h − 2 h = **3 h de exceso**.

**Comprobación por recurso — tabla original completada con el cálculo:**

Recurso| RTO requerido| Tiempo actual| ¿Cumple?| Exceso sobre el RTO  
---|---|---|---|---  
Servidores de aplicaciones| 2 h| 5 h| No| 3 h  
Base de datos| 2 h| 4 h| No| 2 h  
Red y comunicaciones| 2 h| 2 h| Sí, justo en el límite| 0 h  
Personal clave| 2 h| 1 h| Sí| 0 h; dispone de 1 h de margen  
  
**Interpretación.** Los servidores y la base de datos presentan brechas. Recuperar solamente la red no permite reanudar pedidos. Los 5 h, 4 h, 2 h y 1 h son capacidades de recursos; no deben sumarse automáticamente ni tomarse como independientes. El tiempo del proceso se valida con un procedimiento completo, respetando actividades secuenciales y paralelas.

**Alternativas del caso y uso en la solución:**

Alternativa| Qué aporta| Qué debe verificarse para el RTO de 2 h  
---|---|---  
Backup en nube, como AWS S3 o Azure| Copia externa para restaurar| Descarga, restauración, integridad, configuración y validación en ≤ 2 h; estar en nube no garantiza rapidez  
Hot site| Infraestructura operativa y sincronizada| Conmutación, datos, accesos y capacidad listos para operar  
Warm site| Infraestructura parcial| Las tareas pendientes de activación deben completarse dentro de 2 h  
Cold site| Espacio, energía y conectividad| Adquisición, instalación y recuperación suelen consumir más tiempo; no asumir que cumple  
Replicación en tiempo real o programada| Reduce pérdida de datos y facilita recuperación| Frecuencia/retardo compatible con RPO y copia recuperable ante corrupción  
Personal y proveedores alternos| Disponibilidad de recursos no tecnológicos| Acuerdos, accesos, capacitación y tiempos contractuales  
  
**Recomendación modelo.** Preparar aplicaciones y base de datos en un ambiente alterno con replicación y un procedimiento de conmutación; asegurar red y personal alterno. Si un warm site mejorado alcanza ≤ 2 h y el RPO requerido, puede ser suficiente; un hot site es otra opción. La elección definitiva requiere costos, RPO, pruebas de restauración y evidencia de viabilidad, datos que el ejemplo no aporta.

**Resultado esperado de una prueba:** servicio de pedidos útil para el negocio en ≤ 2 h y pérdida de datos dentro del RPO, no únicamente un servidor encendido.

#### Alternativas para cerrar brechas

Opciones y condicionesAlternativa| Beneficio| Condición o limitación  
---|---|---  
Backup externo en nube| Protege información y facilita restauración.| El tiempo depende de volumen, configuración y procedimientos.  
Hot site| Operación alterna preparada y sincronizada.| Costo mayor; probar conmutación y configuración.  
Warm site| Reduce tiempos frente al sitio frío.| Requiere habilitación, configuración y pruebas.  
Cold site| Espacio, energía y conectividad de menor costo.| Se instalan y configuran equipos y software; demora mayor.  
Replicación| Reduce pérdida de información y facilita recuperación.| Necesita enlaces y almacenamiento alterno.  
Personal y proveedores alternativos| Sostienen operaciones críticas.| Acuerdos, contratos, formación y pruebas previos.  
  
### 03Alineamiento con las necesidades del negocio

#### Alineamiento y uso eficiente de recursos

  * **Evitar sobrecostos.** No todos los procesos necesitan la misma rapidez. Una capacidad excesiva puede consumir recursos sin un beneficio necesario.
  * **Priorizar lo crítico.** Concentrar esfuerzos en actividades cuyo impacto de interrupción sea significativo.
  * **Cumplir requisitos.** Recuperar dentro del RTO y antes de alcanzar el MTPD, con protección de datos según el RPO.
  * **Optimizar.** Distribuir personas, tecnología, instalaciones y presupuesto según las necesidades reales.



#### Plataforma de soporte: estrategia alineada frente a no alineada

##### Enunciado y datos

Empresa de desarrollo de software; proceso: soporte técnico a clientes. RTO = 1 h; MTPD = 2 h. Se comparan (A) servidor redundante con datos replicados y failover dentro de 1 h y (B) restauración manual de backup de aproximadamente 5 h.

##### Resolución

Criterio| A. Redundancia y failover| B. Backup con restauración manual  
---|---|---  
Tiempo de recuperación del ejemplo| ≤ 1 h| 5 h  
Cumplimiento del RTO de 1 h| Sí, según capacidad declarada| No: excede el objetivo en 4 h  
Relación con el MTPD de 2 h| No lo supera; queda al menos 1 h de margen| Lo supera en 3 h  
Efecto en el negocio| Continúa la atención dentro del objetivo| Clientes sin atención, impacto contractual y pérdida de confianza  
  
**Solución.** Seleccionar A, si la replicación incluye la información necesaria y la capacidad ha sido probada. B puede conservarse como respaldo de datos o alternativa secundaria, pero no satisface como recuperación principal este objetivo.

**Esquema temporal:** interrupción → 1 h: objetivo RTO → 2 h: límite MTPD → 5 h: recuperación manual demasiado tarde.

**Pendiente:** el caso no proporciona el RPO, por lo que no puede afirmarse su cumplimiento; debe definirse y validarse además del RTO.

#### Características de una estrategia efectiva

  * **Alineada.** Responde a RTO, RPO y MTPD del BIA y al análisis de riesgos.
  * **Realista.** Considera disponibilidad y capacidad de personas, tecnología, instalaciones y presupuesto.
  * **Priorizada.** Concentra inversión en actividades con mayor impacto de interrupción.
  * **Adaptable.** Se ajusta a cambios del negocio, riesgos, tecnología y requisitos.
  * **Probada y vigente.** Se valida mediante pruebas apropiadas y se revisa periódicamente.



### 04Alternativas y estrategias de recuperación

#### Clasificaciones complementarias

Dos criterios de clasificaciónCriterio| Para qué sirve  
---|---  
Según RTO/RPO| Relaciona rapidez y capacidad con lo que exige cada proceso y evita superar el MTPD.  
Según recurso| Organiza recuperación de tecnología, personas, instalaciones, información, procesos y proveedores.  
  
#### Exigencia de recuperación y alternativas

Sensibilidad del procesoRequisitos| Características| Ejemplos  
---|---|---  
RTO minutos a pocas horas; RPO muy bajo.| Servicios críticos, ingresos y mínima pérdida de datos.| Pagos, atención digital, bases de datos y servicios médicos.  
RTO de horas a 1–2 días; RPO moderado.| Impacto que puede absorberse temporalmente.| Gestión de proyectos, calidad o RR. HH., según el BIA.  
RTO varios días; RPO alto.| Menor criticidad en el contexto evaluado.| Reportes históricos, determinados ambientes de desarrollo y documentación.  
  
Los ejemplos no sustituyen el BIA de cada organización. Menor RTO/RPO exige capacidades más rápidas; mayores tiempos pueden admitir procedimientos menos inmediatos.

#### Dos procesos con exigencias diferentes

##### Enunciado y datos

**Ejemplo 1. Plataforma de atención a clientes.** RTO = 30 min; RPO = 5 min. Las alternativas propuestas en el caso son sitio espejo (mirror site), failover automático en nube, replicación en tiempo real e infraestructura redundante.

##### Resolución

**Desarrollo.** Se requiere un ambiente alterno ya preparado, datos con retraso recuperable ≤ 5 min y una conmutación que deje el servicio operativo en ≤ 30 min. La estrategia puede combinar espejo, replicación y failover: esas opciones cumplen funciones complementarias. Las pruebas deben incluir detección, autorización, cambio de tráfico y validación de la aplicación. No basta con indicar que la replicación es “en tiempo real”; se verifica el retraso y el estado recuperable.

**Ejemplo 2. Sistema de RR. HH.** RTO = 24 h; RPO = 8 h. Alternativas del caso: restauración de backups, cold site, recuperación manual y recursos compartidos.

**Desarrollo.** Proteger la información con intervalos de copia y retención que permitan recuperar un punto con antigüedad ≤ 8 h y ejecutar la restauración completa en ≤ 24 h. Un backup solo diario puede perder hasta 24 h de datos y no cumple por sí solo este RPO. Un cold site únicamente resulta adecuado si sus tiempos reales de preparación, instalación y restauración caben en 24 h. Los recursos compartidos deben tener capacidad y accesos disponibles.

**Conclusión del par:** la primera situación requiere mayor inmediatez; la segunda permite opciones menos rápidas, aunque conserva límites concretos para datos y servicio. No se dispone de costos para demostrar cuál opción es la más rentable.

#### Estrategias según el recurso

Ámbito de recuperaciónRecurso| Alternativas  
---|---  
Tecnología| Backups, replicación, redundancia, virtualización e infraestructura alterna.  
Personas| Personal multifuncional, suplencias y reasignación de roles.  
Instalaciones| Sitio alterno y teletrabajo planificado.  
Información| Protección, copia y restauración de datos.  
Procesos| Procedimientos alternativos o manuales.  
Proveedores| Acuerdos previos y terceros alternativos.  
  
#### Estrategias tecnológicas

  * **Backups automáticos y verificados.** Copias realizadas sin intervención manual y comprobadas para poder restaurar información perdida o corrupta. Ejemplo: copia diaria en nube con verificación de integridad.
  * **Servidores redundantes o clúster.** Varios servidores preparados para asumir el servicio cuando falla el principal; el failover reduce la interrupción.
  * **Replicación y virtualización.** Alternativas complementarias para mantener datos y capacidad tecnológica recuperables según los requisitos.



#### Cuatro microejemplos tecnológicos desarrollados

##### Enunciado y datos

**Resultado común:** demostrar recuperación del proceso, no solamente disponibilidad de un componente. El caso no asigna cifras a estos cuatro microejemplos; no se inventan tiempos garantizados.

##### Resolución

Ejemplo original| Resolución ordenada| Verificación y límite  
---|---|---  
Copia diaria automática a nube y verificación de integridad| Programar copia → comprobar integridad → conservar registro → probar restauración → recuperar datos y servicio| Una copia diaria puede implicar hasta 24 h de datos perdidos. Solo es compatible si el RPO lo tolera; integridad del archivo no equivale por sí sola a una restauración funcional  
Un nodo de un clúster de base de datos falla y otro asume| Detectar falla → aislar nodo afectado → ejecutar failover configurado → verificar lecturas/escrituras y conexiones| Medir interrupción y pérdida de datos; evitar asumir que clustering protege de corrupción o de cualquier desastre común  
Datos replicados en tiempo real a infraestructura alternativa| Detectar indisponibilidad → comprobar que la copia es utilizable → activar aplicación y conexiones alternas → validar transacciones| Reduce RPO; necesita cómputo, red y configuración de aplicación. Si se replica cifrado/corrupción, se requiere un punto limpio de respaldo  
Iniciar VM alternativa previamente preparada tras la falla de una VM| Seleccionar imagen actualizada → iniciar en infraestructura alterna → conectar datos/red → validar servicio| La imagen reduce preparación, pero su antigüedad, datos asociados, licencias y capacidad afectan RTO/RPO  
  
#### Tres microejemplos organizativos desarrollados

##### Enunciado y datos

**A. Administrador de TI ausente.** Un técnico alterno asume temporalmente las funciones. Solución: identificar tareas críticas → activar suplente capacitado → proporcionar accesos autorizados y documentación → comunicar la reasignación → registrar acciones. El relevo falla si el suplente carece de conocimientos o credenciales; por eso se prepara y ensaya previamente.

##### Resolución

**B. Sistema de registro no disponible.** Se utilizan formatos manuales y luego se cargan las transacciones. Solución: activar formulario controlado con número único, fecha, responsable y datos mínimos → registrar y proteger información → priorizar operaciones esenciales → recuperar el sistema → cargar y conciliar para evitar pérdidas y duplicidades. La capacidad manual es limitada; debe conocerse qué volumen y cuánto tiempo soporta.

**C. Equipo de Gestión de Continuidad.** Coordina recuperación, comunicación interna y planes. Solución: activar responsables y suplentes → evaluar alcance → priorizar según BIA → asignar recursos y acciones → mantener registro y actualizaciones → validar recuperación y retorno. La coordinación debe integrar TI y dueños del proceso; no sustituye la recuperación técnica.

#### Tres microejemplos logísticos desarrollados

##### Enunciado y datos

**A. Desastre natural que inhabilita la sede.** Trasladar operaciones críticas a un sitio alterno previamente habilitado. Secuencia: proteger y ubicar al personal → verificar disponibilidad del sitio → movilizar recursos y activar accesos → recuperar servicios → validar capacidad mínima. La sede alterna debe disponer de energía, conectividad, puestos, datos y recursos suficientes, y no quedar expuesta al mismo evento.

##### Resolución

**B. Emergencia que impide acceder a la oficina.** Activar teletrabajo con las herramientas preparadas. Secuencia: identificar personal y actividades aptas → entregar equipos disponibles → habilitar autenticación y accesos seguros → coordinar trabajo y soporte → comprobar operación. Requiere conexión del personal, capacidad de acceso remoto y sistemas funcionales; el teletrabajo por sí solo no recupera servidores caídos.

**C. Falla del proveedor principal de Internet.** Activar el servicio del proveedor alternativo. Secuencia: detectar y confirmar falla → realizar conmutación definida → validar conectividad de aplicaciones → monitorizar → coordinar retorno. Deben comprobarse capacidad contratada, independencia del recorrido, tiempo de activación y acuerdo de soporte. Dos contratos sobre el mismo enlace físico pueden conservar un punto común de falla.

### 05Selección de estrategias de recuperación

#### Tecnológicas, organizativas y logísticas

Tres familias que pueden combinarseFamilia| Recurso principal| Opciones  
---|---|---  
Tecnológica| Infraestructura digital.| Respaldos, redundancia, replicación y recuperación de sistemas, aplicaciones, redes y bases.  
Organizativa| Personas, roles y procedimientos.| Reasignación de funciones, operación manual y equipos de respuesta y coordinación.  
Logística| Instalaciones, ubicación y terceros.| Sedes alternas, teletrabajo preparado y acuerdos con proveedores.  
  
#### Caso integrado: e-commerce sin centro de datos principal

##### Enunciado y datos

Una plataforma de ventas en línea queda fuera de servicio por una falla del centro de datos principal. El objetivo indicado es restablecer ventas lo antes posible y minimizar el impacto en clientes. No se proporcionan RTO/RPO ni costos.

##### Resolución

**Plan de recuperación modelo que conserva todas las estrategias del caso:**

Paso| Acción| Estrategia involucrada| Evidencia de avance  
---|---|---|---  
1| Activar equipo de continuidad y asignar responsabilidades| Organizativa| Responsables, prioridad y decisiones registrados  
2| Confirmar integridad y activar réplica de aplicación en nube alternativa; restaurar base desde backups verificados cuando proceda| Tecnológica| Aplicación y datos recuperables disponibles  
3| Coordinar recursos adicionales con proveedores de nube y conectividad| Logística| Capacidad y conectividad confirmadas  
4| Validar el entorno y redirigir tráfico mediante balanceo de carga| Tecnológica| Navegación, pedidos y operaciones de prueba correctos  
5| Mantener atención alternativa manual o telefónica y comunicación interna/externa| Organizativa| Clientes informados y operaciones registradas  
6| Habilitar sitio alterno para personal crítico si es necesario y teletrabajo para áreas aptas| Logística| Personal con acceso y capacidad de operación  
7| Conciliar transacciones, monitorizar y planificar retorno controlado| Integración de estrategias| Servicio estable, datos conciliados y aceptación del negocio  
  
**Aclaración.** Si una base replicada está íntegra y actualizada, se utiliza el punto que mejor cumpla el RPO; restaurar un backup más antiguo sin necesidad podría aumentar la pérdida de datos. El ejemplo presenta varias alternativas, no obliga a restaurar siempre sobre una réplica válida.

**Conclusión.** El proceso requiere tecnología, personal y proveedores coordinados. Sin RTO/RPO ni mediciones, no se puede afirmar cuantitativamente que la estrategia cumple; se define el objetivo y se prueba.

### 06Ejemplos aplicados

#### Tres ejemplos de recuperación

##### Enunciado y datos

**A. Empresa de software: pérdida de datos o ransomware.** Objetivo: recuperar información. RTO = 4 h; RPO = 24 h. Estrategia del caso: backups automáticos diarios en nube y copia offline periódica.

##### Resolución

**Resolución.** Aislar el entorno afectado → seleccionar una copia limpia y verificable → preparar infraestructura y equipos seguros → restaurar código, bases y herramientas → validar aplicación y datos → reabrir acceso. Un backup diario es compatible con un RPO de 24 h si se completa correctamente, hay una copia limpia con esa antigüedad máxima y la restauración se prueba dentro de 4 h. La copia offline periódica protege de ataques, pero puede ser más antigua: si el único punto limpio offline supera 24 h, no se cumple el RPO y debe explicitarse la pérdida.

**B. E-commerce: falla de servidor.** Objetivo: mantener o recuperar rápidamente el servicio. Estrategia: servidores redundantes en ubicaciones distintas, con distribución de carga o conmutación. Solución: retirar el servidor fallido → transferir o distribuir tráfico a instancia sana → validar capacidad y transacciones → reparar el componente. No hay cifras de RTO/RPO; se deben definir, probar y asegurar que la base y demás dependencias también sobreviven a la falla.

**C. Terremoto que impide usar oficinas.** Estrategia: teletrabajo con laptops, VPN, herramientas colaborativas y accesos seguros. Solución: atender seguridad de personas → confirmar capacidad de trabajar → activar equipos y comunicación → habilitar acceso seguro → priorizar entregables. Se conserva continuidad si los servicios y datos siguen disponibles; si también cayó la infraestructura central, se combina con recuperación tecnológica.

#### Sitios de recuperación: tres ejemplos comparados

##### Enunciado y datos

**Conclusión.** La etiqueta no garantiza un RTO/RPO concreto. La selección se realiza con tiempos medidos, datos recuperables, capacidad, riesgos comunes y presupuesto. La sede hot del ejemplo tampoco elimina la necesidad de backups para corrupción o ransomware.

##### Resolución

Ejemplo del caso| Tipo| Qué ocurre al activar| Decisión razonada  
---|---|---|---  
Oficina alterna contratada sin equipamiento| Cold site| Hay espacio, energía y conexión, pero debe adquirirse/instalarse equipo y software| Menor costo y mayor preparación; elegir solo si el tiempo completo cumple el requisito  
Centro de cómputo alterno con servidores listos para configurar y restaurar backups| Warm site| Completar configuración, recuperar datos y validar| Costo y rapidez intermedios; medir tareas pendientes y pérdida de datos  
Centro de datos en otra ubicación, con replicación en tiempo real y listo para operar| Hot site| Conmutar y validar operación| Mayor costo y recuperación muy rápida; útil para procesos con RTO exigente  
  
#### Combinación de alternativas

  * Sitio alterno de recuperación según el RTO/RPO.
  * Teletrabajo para actividades que no necesitan la sede física.
  * Respaldos periódicos y restauración ante pérdida o corrupción.
  * Alta disponibilidad y balanceo de carga frente a falla de componentes.
  * Nube para escalabilidad, flexibilidad y acceso remoto.
  * Tercerización temporal de funciones críticas.
  * Equipos de emergencia y reasignación de personas y recursos.



### 07Actividad en clase

#### Actividad resuelta: ransomware en Soluciones SAC

##### Enunciado y datos

Soluciones SAC desarrolla aplicaciones para clientes externos desde su sede central. Tiene desarrolladores, servidores locales con proyectos, código fuente, bases de clientes y herramientas de integración y pruebas. Un ransomware cifra los servidores y muestra solicitudes de rescate en criptomonedas. Los desarrolladores pierden acceso al repositorio, las bases, las herramientas locales y los correos corporativos sincronizados con servidores internos. Sus computadoras también quedan cifradas. Aunque están en la oficina, no pueden avanzar proyectos, responder clientes, probar ni entregar versiones. Si no recuperan operaciones en menos de 48 h, podrían incumplir contratos con penalidades económicas graves.

##### Resolución

**1\. Incidente disruptivo, activos y procesos prioritarios afectados.**

  * **Incidente:** ataque de ransomware con cifrado e indisponibilidad de servidores y equipos; no es una falla de acceso a la sede.
  * **Activos:** código y repositorios, proyectos, bases de clientes, servidores, equipos de desarrolladores, herramientas de integración/pruebas y correo corporativo.
  * **Procesos:** desarrollo y mantenimiento de software, control de versiones, integración, pruebas, entregas, soporte y comunicación con clientes. También se debe investigar integridad y posible compromiso de credenciales; el enunciado no confirma exfiltración.



**2\. Necesidades de recuperación del negocio.**

  * Recuperar atención a clientes y capacidad mínima de desarrollar, probar y entregar versiones antes del umbral de impacto grave de 48 h.
  * Definir RTO por cada proceso mediante BIA y responsables; dejar margen para validar y atender compromisos. **Las 48 h del caso son un umbral de penalidades, no un RTO formal declarado** ni necesariamente un MTPD formal aprobado.
  * Definir RPO para código, bases y entregables; el caso no lo proporciona. Elegir puntos de copia limpios y recientes y reconstruir cambios recuperables.
  * Asegurar equipos limpios, acceso autorizado, infraestructura, personal, comunicación y capacidad contractual. Recuperar un servidor sin las estaciones ni las herramientas no permite volver a desarrollar.



**3\. Al menos tres alternativas para restablecer actividades.**

Alternativa| Aplicación al caso| Condición o limitación  
---|---|---  
Restauración desde backups verificados, externos/offline/inmutables| Recuperar repositorios, bases, proyectos y configuraciones en entorno limpio| El caso no confirma que existan; revisar integridad, antigüedad y tiempo de restauración  
Infraestructura limpia temporal en nube o proveedor especializado| Desplegar servidores y herramientas de desarrollo/pruebas sin esperar la reparación completa local| Requiere acceso, presupuesto, configuraciones y datos recuperables  
Equipos alternos o reinstalados con imágenes seguras| Permitir que desarrolladores y soporte vuelvan a trabajar| Deben limpiarse, validar seguridad y evitar reinfección  
Réplica o hot/warm site ya preparado, si existe| Conmutar servicios prioritarios con rapidez| Puede replicar el cifrado o estar comprometido; verificar un punto limpio  
Herramientas colaborativas y comunicaciones alternas| Atender clientes y coordinar desde servicios autorizados independientes| Es un apoyo operativo; no reemplaza código y bases perdidos  
Apoyo de proveedor o tercerización temporal| Conseguir capacidad de recuperación, soporte y tareas urgentes| Deben definirse alcance, acceso seguro, confidencialidad y tiempos  
  
**4\. Estrategia seleccionada y justificación.**

**Solución modelo condicionada a disponibilidad:** recuperación en infraestructura limpia temporal desde copias verificadas, combinada con estaciones limpias y comunicación alternativa. Se priorizan repositorio y bases necesarias para entregas; luego integración/pruebas, correo y herramientas restantes según BIA. Una réplica existente se utiliza únicamente si está limpia y ofrece un punto compatible con el RPO.

**Secuencia de ejecución:**

  * Contener: aislar equipos/servidores afectados, limitar propagación, conservar evidencias y activar coordinación.
  * Evaluar: identificar alcance, credenciales comprometidas, copias limpias y compromisos de clientes; definir prioridades y objetivos explícitos.
  * Preparar: levantar infraestructura alterna segura y estaciones limpias; corregir la vía de entrada y controlar accesos.
  * Recuperar: restaurar repositorio, datos y herramientas por dependencias; validar integridad y ejecutar pruebas.
  * Reanudar: habilitar trabajo y soporte, comunicar estado y plazos sustentados y cumplir entregas prioritarias.
  * Estabilizar: conciliar cambios, monitorizar y planificar retorno controlado; documentar lecciones y actualizar la estrategia.



**Criterio de aceptación:** personal puede acceder de forma segura a versiones y datos válidos, desarrollar/probar/entregar y atender clientes dentro de los objetivos aprobados. Estar nuevamente en la oficina o tener un equipo encendido no acredita continuidad.

**Si no existen copias limpias:** investigar repositorios remotos o copias autorizadas y reconstrucción factible, negociar recuperación prioritaria de compromisos y estimar pérdidas. No se puede prometer recuperar todo ni cumplir 48 h con los datos disponibles. Pagar un rescate no figura entre las estrategias justificadas del caso y no garantiza un resultado de recuperación.

#### Preguntas de repaso resueltas

#### ¿Qué es una estrategia de recuperación?

Conjunto de soluciones y acciones preparadas para reanudar actividades prioritarias y sus recursos dentro de los requisitos del negocio.

#### ¿Qué debe conocerse para definirla?

Procesos e impactos del BIA, RTO/RPO, recursos y dependencias, capacidad actual, brechas y escenarios de riesgo.

#### Conclusiones

  * Las estrategias de recuperación deben alinearse con las necesidades reales del negocio y con los requisitos de recuperación definidos para sus actividades prioritarias.
  * La selección de una estrategia considera el RTO, RPO, los recursos y dependencias, los riesgos y la capacidad real de recuperación de la organización.
  * No todos los procesos requieren la misma estrategia: las alternativas deben evaluarse y seleccionarse según sus requisitos de recuperación y las características del negocio.
  * Una estrategia debe definirse previamente y desarrollarse mediante planes y procedimientos que permitan su implementación y ejecución.


