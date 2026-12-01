⟳

## Semana 12 · S24. Plan de pruebas e ISO 22398

  1. Repaso de pruebas de continuidad
  2. Criterios de éxito
  3. Plan de pruebas
  4. ISO 22398
  5. Ciclo PDCA: ejercicio según ISO 22398
  6. Conclusiones



### 01Repaso de pruebas de continuidad

El walkthrough revisa el procedimiento. El tabletop observa decisiones. La prueba técnica ejecuta recuperación. El drill practica una parte de la respuesta. La prueba integral involucra varias capacidades. El alcance y la madurez orientan la elección.

### 02Criterios de éxito

El éxito incluye servicio recuperado dentro del RTO, datos dentro del RPO, ejecución de roles, documentación accesible y resolución oportuna de fallas críticas. Los resultados se documentan y pasan a acciones correctivas.

**Medición del ejercicio** RTA = hora de restauración − hora de inicio

#### Ejemplo: se recupera el servidor, pero falla la comunicación

El resultado técnico de tiempo puede cumplir el RTO y aun así dejar un hallazgo. Si el personal desconoce cómo avisar a usuarios afectados, se documenta la dificultad, se mejora el procedimiento y se capacita al personal.

  * **Hallazgo del ejemplo.** El servidor se recupera en plazo y el personal desconoce cómo avisar a los usuarios. El informe registra que el tiempo técnico se cumplió y que falló la comunicación. Se corrige el procedimiento y se practica de nuevo.



### 03Plan de pruebas

El plan identifica la capacidad a validar, los procesos y sistemas incluidos, el tipo de prueba y el escenario. También fija fecha, responsables, recursos, criterios de éxito, controles y seguimiento.

Estructura del planBloque| Contenido  
---|---  
Objetivo y alcance| Capacidad a validar, procesos, sistemas, lugares y exclusiones.  
Tipo, escenario y horario| Modalidad, evento simulado, fecha, hora y duración.  
Participantes y recursos| Roles, tareas, infraestructura, comunicaciones y documentos.  
Éxito y controles| Indicadores y medidas para controlar problemas durante la prueba.  
Registro y mejora| Observaciones, errores, lecciones aprendidas y acciones posteriores.  
  
Ejemplo de la sesión · Sistema académicoElemento| Aplicación  
---|---  
Alcance| Base académica y portal estudiantil. Ejercicio técnico o funcional.  
Escenario y fecha| Falla del servidor principal. Ejecución el 15 de junio.  
Objetivos| Servicio disponible en menos de 4 h. RPO de 0 para información crítica.  
Recursos| Equipo de TI, respaldos recientes, documentación y servidores alternos.  
Validación| Comprobar disponibilidad, integridad de notas y ejecución de procedimientos.  
Controles| Si afecta el entorno real, suspender y recuperar el servicio con el respaldo previsto.  
Registro y revisión| Documentar tiempos, incidentes y cumplimiento. El comité revisa desviaciones y acciones.  
  
### 04ISO 22398

ISO 22398 orienta el diseño y la realización de ejercicios. La sesión presenta cinco etapas.

  * **Planificación.** Definir objetivos, alcance, escenario, participantes y logística.
  * **Preparación.** Elaborar instrucciones o guion y asegurar los recursos.
  * **Ejecución.** Simular el escenario, actuar según los roles y registrar lo ocurrido.
  * **Evaluación.** Analizar el desempeño, los errores y las lecciones.
  * **Mejora continua.** Corregir lo observado, actualizar los planes y reforzar la formación.



### 05Ciclo PDCA: ejercicio según ISO 22398

El ciclo PDCA agrupa la planificación y la preparación en una sola fase. Luego separa la ejecución, la evaluación y la aplicación de mejoras.

  1. **Planificar** Definir objetivos, alcance, roles y escenario. Preparar guion, recursos y logística.
  2. **Hacer** Simular el evento, activar procedimientos y registrar lo ocurrido.
  3. **Verificar** Evaluar resultados, tiempos, comunicaciones y errores.
  4. **Actuar** Corregir debilidades, actualizar planes y reforzar la capacitación.



#### Clínica San Rafael · diseño de la prueba

##### Enunciado

La clínica atiende a más de 300 pacientes al día. Un corte eléctrico prolongado y una interrupción por ransomware podrían inutilizar las historias clínicas y la agenda. Se pide validar recuperación en menos de 3 h y atención alternativa.

##### Resolución

  * **Modalidad y alcance.** Combinar una prueba técnica controlada de historia clínica y citas con un drill de atención manual. El escenario recrea la indisponibilidad sin afectar la atención real.
  * **Roles y recursos.** TI recupera desde copias seguras y servidores alternos. El personal médico utiliza formularios e historiales impresos de emergencia. El comité observa y coordina.
  * **Éxito y control.** Medir menos de 3 h, verificar datos restaurados y comprobar que la atención puede mantenerse con el procedimiento alternativo. Detener la prueba si compromete el entorno real.
  * **Registro y seguimiento.** Conservar cronología, resultados, incidentes y observaciones. El comité acuerda acciones, responsables y una verificación posterior.



#### Universidad Horizonte · diseño de la prueba

##### Enunciado

Una universidad con más de 8.000 estudiantes quiere simular la caída del servidor principal en semana de matrícula. El objetivo es recuperar el portal en menos de 4 h y conservar la información relevante.

##### Resolución

  * **Modalidad y alcance.** Prueba técnica controlada del portal y de las transacciones de matrícula. TI activa el DRP y recupera aplicaciones y datos. Tecnologías Educativas y Atención al Estudiante comprueban acceso, operación y atención.
  * **Criterios y controles.** Registrar que el servicio se recupera en menos de 4 h y comparar registros de matrícula antes y después. Preparar respaldos y entorno alterno. Si la prueba afecta la operación, detener y aplicar el procedimiento de contingencia.
  * **Evidencia y mejora.** Anotar inicio, recuperación, incidencias, transacciones verificadas y observaciones. Revisar desviaciones y repetir el tramo afectado tras corregirlo.



### 06Conclusiones

Las pruebas estructuradas permiten verificar si se aplican los procedimientos y si se alcanzan los objetivos. Los resultados permiten mejorar el plan y volver a comprobar la preparación.
