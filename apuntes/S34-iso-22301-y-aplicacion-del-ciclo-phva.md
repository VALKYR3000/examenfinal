↻

## Semana 17 · S34. ISO 22301 y aplicación del ciclo PHVA

  1. Integración del ciclo PDCA con ISO 22301
  2. Aplicación de las fases Planificar, Hacer, Verificar y Actuar
  3. Caso práctico de continuidad del negocio
  4. Conclusiones



### 01Integración del ciclo PDCA con ISO 22301

#### Cómo se organiza el ciclo de mejora

ISO 22301 utiliza el ciclo PHVA, también llamado PDCA por sus siglas en inglés, para organizar el SGCN. Planificar establece las bases y objetivos. Hacer desarrolla y pone en práctica las capacidades de continuidad. Verificar evalúa su desempeño. Actuar corrige deficiencias y aprovecha los resultados para mejorar el sistema.

Fases del ciclo y requisitos de ISO 22301Fase| Cláusulas| Aplicación al SGCN  
---|---|---  
Planificar · Plan| 4\. Contexto, 5. Liderazgo, 6. Planificación y 7. Apoyo.| Definir bases, objetivos y recursos.  
Hacer · Do| 8\. Operación.| Desarrollar, mantener y probar las capacidades de continuidad.  
Verificar · Check| 9\. Evaluación del desempeño.| Evaluar resultados, conformidad y eficacia.  
Actuar · Act| 10\. Mejora.| Corregir deficiencias y mejorar el sistema.  
  
### 02Aplicación de las fases Planificar, Hacer, Verificar y Actuar

#### Planificar · Cláusulas 4 a 7

  * **4\. Contexto.** Comprender el entorno y determinar el alcance del SGCN.
  * **5\. Liderazgo.** Establecer la política y asignar responsabilidades.
  * **6\. Planificación.** Definir objetivos y abordar riesgos y oportunidades que afectan al SGCN.
  * **7\. Apoyo.** Prever recursos, competencias, comunicación e información documentada.



#### ComercialTech S.A.C. · Planificar

##### Enunciado

La empresa vende productos en línea. Identifica su dependencia de la plataforma digital y define el alcance del SGCN. La gerencia aprueba la política y asigna responsabilidades. La empresa busca fortalecer la continuidad de las ventas ante interrupciones tecnológicas y asigna presupuesto, personal competente y recursos tecnológicos. ¿Por qué estas actividades corresponden a Planificar?

##### Resolución

Cada decisión establece una base para operar el sistema: alcance en contexto (4), política y responsabilidades en liderazgo (5), objetivo en planificación (6) y recursos en apoyo (7). Con esas bases, la empresa podrá analizar, diseñar y probar la recuperación en Operación (8).

#### Hacer · Cláusula 8

  * Realizar el BIA y la evaluación de riesgos de interrupción.
  * Determinar e implementar estrategias y soluciones de continuidad.
  * Desarrollar planes y procedimientos de respuesta y recuperación.
  * Ejecutar ejercicios y pruebas, y evaluar la documentación y las capacidades de continuidad.



#### ComercialTech S.A.C. · Hacer

##### Enunciado

El BIA determina que la plataforma de ventas es prioritaria y fija un RTO de 4 horas. La empresa identifica riesgos de fallas del servidor principal y de conectividad, habilita un servidor alternativo en la nube y documenta los pasos y responsables para activarlo. La prueba simula la falla del servidor principal y registra 6 horas de recuperación. ¿Qué se evaluará en Verificar?

##### Resolución

Se comparará el tiempo real de 6 horas con el RTO de 4 horas. Ejecutar la prueba produce la evidencia operativa. Analizar qué indica esa evidencia sobre el desempeño del sistema corresponde a Verificar.

#### Verificar · Cláusula 9

  * **Seguimiento, medición, análisis y evaluación.** Comprobar los resultados del SGCN frente a sus objetivos.
  * **Auditoría interna.** Revisar si cumple los requisitos aplicables y funciona conforme a lo planificado.
  * **Revisión por la dirección.** Analizar el desempeño del sistema y tomar decisiones a partir de la evidencia.



#### ComercialTech S.A.C. · Verificar

##### Enunciado

El equipo de recuperación presenta el informe de la prueba, los registros técnicos y sus observaciones. ¿Qué evidencia muestra que se incumplió el objetivo y qué se debe analizar antes de decidir mejoras?

##### Resolución

Evaluación de la recuperaciónIndicador| Resultado  
---|---  
RTO establecido| 4 horas  
Tiempo obtenido en la prueba| 6 horas  
Diferencia| 2 horas adicionales  
  
  * **1\. Evidencia del incumplimiento.** Los registros e informe de la prueba respaldan las 6 horas observadas. La comparación con las 4 horas del objetivo demuestra la desviación.
  * **2\. Análisis previo a las mejoras.** Revisar el informe, los registros técnicos y las observaciones del equipo para ubicar en qué pasos se produjo la demora y qué la causó.



#### Actuar · Cláusula 10

La organización trata las no conformidades, determina e implementa acciones correctivas y evalúa si son eficaces. Con los resultados de esa evaluación sigue mejorando el SGCN.

#### ComercialTech S.A.C. · Actuar

##### Enunciado

El análisis identifica dos causas de la demora: una configuración incompleta del servidor alternativo y retrasos en pasos del procedimiento. La empresa corrige la configuración, actualiza el procedimiento, capacita a los responsables y repite la prueba. ¿Qué puede concluir si obtiene un tiempo de 3 horas?

##### Resolución

**Cumplimiento del RTO en la nueva prueba** 3 h ≤ 4 h

La recuperación cumple el objetivo con una hora de margen y tarda tres horas menos que la primera prueba. El resultado aporta evidencia de la eficacia de las acciones para el escenario ensayado.

#### Qué aporta aplicar el ciclo continuamente

  * **Gestión sistemática.** Organiza las actividades de continuidad.
  * **Evaluación permanente.** Permite identificar deficiencias y oportunidades de mejora.
  * **Adaptación.** Ayuda a actualizar las capacidades de continuidad cuando cambian las necesidades.
  * **Resiliencia.** Fortalece la preparación, la respuesta y la recuperación.



### 03Caso práctico de continuidad del negocio

#### Soluciones SAC · Interrupción eléctrica y continuidad del servicio

##### Enunciado

Soluciones SAC es una empresa de desarrollo de software con 60 trabajadores en Lima. Desarrolla aplicaciones para salud y mantiene sistemas críticos para hospitales. El lunes 13 de mayo, a las 10:00 a. m., un corte eléctrico prolongado afectó su sede. El generador de emergencia falló por falta de mantenimiento.

  * **Durante la interrupción.** Se detuvieron todos los servicios de soporte a clientes y la base de datos principal del sistema de un hospital quedó inactiva durante 4 horas.
  * **Respuesta del personal.** No fue posible contactar con algunos líderes. Los empleados desconocían qué hacer y no tenían un plan de recuperación disponible.
  * **Respaldos y antecedentes.** TI tenía copias de seguridad, aunque desconocía si estaban actualizadas. La empresa carecía de BIA y de un plan de continuidad formalizado. Nunca había probado el generador.


  * Planificar. ¿Qué bases del SGCN debe establecer o fortalecer?
  * Hacer. ¿Qué actividades operativas necesita desarrollar?
  * Verificar. ¿Qué evaluaciones y evidencias permitirían comprobar la eficacia?
  * Actuar. ¿Qué acciones correctivas y mejoras debe implementar?



##### Resolución

#### 1\. Planificar · Cláusulas 4 a 7

  * **Contexto y alcance · 4.** Identificar a hospitales y clientes como partes interesadas. Delimitar los servicios de soporte, los sistemas hospitalarios atendidos y sus dependencias de energía, bases de datos y personal.
  * **Liderazgo · 5.** Aprobar una política, designar a los responsables y comunicar sus funciones y autoridad durante interrupciones.
  * **Planificación · 6.** Definir objetivos de continuidad para soporte y recuperación de servicios prioritarios, y planificar cómo lograrlos. Abordar debilidades de recursos y coordinación que afectan el SGCN.
  * **Apoyo · 7.** Asignar recursos y capacitación, definir canales de comunicación y mantener disponibles los procedimientos.



#### 2\. Hacer · Cláusula 8

  * **BIA y riesgos · 8.2.** Priorizar servicios y dependencias, definir requisitos de recuperación y evaluar escenarios como pérdida de energía, falla del generador e indisponibilidad de la base de datos.
  * **Soluciones y procedimientos · 8.3 y 8.4.** Asegurar una solución de energía de respaldo y la recuperación de datos. Documentar la activación, el escalamiento, los contactos alternos y los pasos para restablecer el soporte y los sistemas.
  * **Ejercicios y revisión · 8.5 y 8.6.** Probar el generador, la restauración de copias y la comunicación. Revisar si los procedimientos están disponibles y son ejecutables.



#### 3\. Verificar · Cláusula 9

  * **Medir y analizar · 9.1.** Revisar registros de mantenimiento y pruebas del generador, evidencias del estado y restauración de respaldos, tiempos reales y registros de contacto. Comparar los tiempos con los objetivos derivados del BIA. Las 4 horas son el tiempo de afectación observado. Para evaluar el cumplimiento hace falta un objetivo definido.
  * **Auditar y revisar · 9.2 y 9.3.** Auditar evidencias de implementación y conformidad. Presentar los resultados a la dirección para que revise brechas, recursos y decisiones pendientes.



#### 4\. Actuar · Cláusula 10

  * **Tratar las causas · 10.1.** Corregir la falla del generador y establecer su mantenimiento y pruebas. Investigar por qué quedó pendiente el mantenimiento y por qué fallaron los contactos y el control de los respaldos.
  * **Sostener las mejoras · 10.2.** Actualizar el plan, entrenar al personal y dejar registros de mantenimiento, respaldos y comunicaciones. Repetir un ejercicio y demostrar la eficacia con tiempos y evidencias de restauración, contacto y respuesta.



### 04Conclusiones

#### ¿Qué cláusulas corresponden a cada fase?

Planificar reúne 4 a 7. Hacer corresponde a 8. Verificar corresponde a 9. Actuar corresponde a 10.

#### ¿Qué diferencia hay entre implementar y evaluar?

Implementar crea y pone en funcionamiento las capacidades, como un servidor alternativo y su procedimiento. Evaluar compara sus resultados con objetivos y requisitos, por ejemplo, el tiempo obtenido en una prueba frente al RTO.

#### Mejora continua de las capacidades

Los resultados de pruebas, revisiones y auditorías orientan las acciones correctivas y los ajustes del SGCN. Al volver a medir la capacidad después de los cambios, la organización comprueba si ganó preparación para responder y recuperarse de interrupciones.
