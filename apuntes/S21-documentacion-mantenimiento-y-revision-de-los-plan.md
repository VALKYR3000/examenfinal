▤

## Semana 11 · S21. Documentación, mantenimiento y revisión de los planes

  1. Documentación de los planes de continuidad: estructura y usabilidad
  2. Mantenimiento de los planes: actualización y gestión de cambios
  3. Revisión de los planes de continuidad: alcance y métodos de verificación
  4. Control documental: distribución, confidencialidad y versiones
  5. Actividad de clase



### 01Documentación de los planes de continuidad: estructura y usabilidad

La documentación del BCP se organiza según la responsabilidad de quien la usa. La dirección necesita criterios para decidir. Los coordinadores necesitan listas de verificación. Los equipos de recuperación necesitan pasos ejecutables.

  * **Guía estratégica.** Ayuda a evaluar el incidente, escalarlo y decidir si se activa el plan. Incluye autorizaciones y protocolos de comunicación.
  * **Coordinación táctica.** Confirma disponibilidad de responsables y recursos, comunica decisiones y da seguimiento al estado de las actividades.
  * **Ejecución operativa.** Los runbooks del DRP indican cómo recuperar recursos de TI. Los procedimientos del BCP describen cómo reanudar procesos del negocio. Pueden formar parte de un documento principal con anexos o mantenerse por separado.



Niveles de responsabilidadNivel| Quién lo utiliza| Qué consulta  
---|---|---  
Estratégico| Alta dirección y comité de crisis| Resumen, criterios de escalamiento, autorizaciones y comunicación.  
Táctico| Coordinación y responsables de áreas| Listas de verificación, recursos, seguimiento y coordinación.  
Técnico u operativo| Recuperación de TI y responsables de procesos| Runbooks, dependencias y pasos para recuperar sistemas o procesos.  
  
### 02Mantenimiento de los planes: actualización y gestión de cambios

El mantenimiento puede ser programado o responder a cambios relevantes. Se evalúa qué parte del plan resulta afectada antes de modificarla.

  * **Organizacionales.** Cambios de personal clave, de procesos, de estructura, de productos o de estrategia.
  * **Tecnológicos.** Migración a la nube, renovación de aplicaciones, cambio de infraestructura o de la estrategia de respaldo.
  * **Externos.** Proveedores, contratos y acuerdos de servicio, requisitos regulatorios o cambios en el entorno de negocio.


  1. **Registrar** Documentar el cambio.
  2. **Evaluar** Revisar efecto en procesos, recursos, responsables y objetivos.
  3. **Actualizar** Ajustar planes y procedimientos afectados.
  4. **Verificar** Confirmar coherencia y aplicabilidad.
  5. **Comunicar** Publicar la versión vigente para usuarios autorizados.



### 03Revisión de los planes de continuidad: alcance y métodos de verificación

  * **Vigencia.** Contactos, responsables, proveedores, recursos y acuerdos actualizados.
  * **Coherencia.** Procedimientos compatibles con la arquitectura, los procesos y la estrategia actuales.
  * **Integridad.** Instrucciones y responsabilidades completas.
  * **Alineación.** El plan incorpora procesos críticos, necesidades y objetivos del BIA.



La revisión de escritorio detecta deficiencias de documentación. Para medir si una restauración cumple los objetivos se debe ejecutar y observar una prueba apropiada.

  1. **Preparar** Delimitar alcance, documentos y responsables.
  2. **Examinar** Revisar vigencia, coherencia, integridad y alineación.
  3. **Contrastar** Comparar con la situación actual.
  4. **Registrar** Documentar hallazgos.
  5. **Dar seguimiento** Asignar responsables y plazos.



### 04Control documental: distribución, confidencialidad y versiones

  * **Confidencialidad.** Clasifica la información y limita el acceso a lo necesario para cada función. El DRP puede incluir configuraciones sensibles.
  * **Distribución.** Identifica destinatarios y medios autorizados. Prevé acceso seguro si fallan los canales habituales, por ejemplo con una copia controlada fuera de línea.
  * **Versiones.** Registra código, fecha, responsable, cambios y aprobación. Publica la versión vigente, retira las obsoletas del uso operativo y conserva el historial según política.



#### Ejemplo de cambio de proveedor

Se modifican los contactos y procedimientos afectados, se registra la razón del cambio y quién lo hizo, se consigue la aprobación y se distribuye la versión vigente. Los registros históricos se conservan según la política documental.

  * **Acceso durante una caída.** El plan debe estar protegido y disponible. Los medios previstos incluyen un repositorio seguro, copias fuera de línea o acceso desde un sitio alterno. Una copia antigua se retira del uso operativo y puede mantenerse en el historial.



### 05Actividad de clase

SolucionesTecno contrasta sus planes con la situación actual. La plataforma transaccional tiene RTO de 4 h y RPO de 30 min. La matriz distingue qué falla en cada documento y cómo corregirlo. Los tiempos y el punto restaurado se validan con una prueba técnica.

#### Qué debe responder el análisis

Comprueba para cada observación qué criterio se afecta, qué evidencia lo demuestra y qué acción corresponde. La revisión puede detectar que el documento está desactualizado o que la estrategia escrita se aparta del BIA. Determinar si la plataforma se recupera en 4 h y qué punto de datos se obtiene requiere ejecución técnica.

#### Matriz de hallazgos y acciones

Matriz de análisis · actividad de SolucionesTecnoSituación| Criterio| Hallazgo| Acción  
---|---|---|---  
A| Vigencia| El responsable de bases de datos dejó la empresa hace tres meses.| Actualizar el responsable y verificar los datos de contacto.  
B| Coherencia| Las instrucciones describen el servidor local anterior a la migración.| Revisar los procedimientos para reflejar la recuperación en la nube.  
C| Integridad| El DRP no asigna la autorización ni la ejecución de la restauración.| Completar responsables y pasos de autorización y ejecución.  
D| Alineación| El BIA fija 4 h y el DRP conserva 8 h.| Alinear el procedimiento con el objetivo vigente y verificar la capacidad mediante prueba.  
  
#### SolucionesTecno · revisión de escritorio

##### Enunciado

La plataforma transaccional tiene RTO de 4 h y RPO de 30 min. El BCP conserva como responsable a un excolaborador. El DRP describe un servidor local tras la migración a la nube, omite quién autoriza y ejecuta la restauración, y fija 8 h pese a que el BIA establece 4 h. Clasifica cada hallazgo y explica cómo comprobar la recuperación.

##### Resolución

  * **Criterios y acciones.** La matriz identifica, respectivamente, vigencia, coherencia, integridad y alineación. Cada problema exige corregir el elemento concreto del plan y validar el cambio con los responsables.
  * **Verificación.** La revisión comprueba lo que dice el plan. Ejecutar una recuperación controlada permite medir el RTA frente a 4 h, comprobar la antigüedad del punto restaurado frente a 30 min y verificar que las transacciones funcionan.


