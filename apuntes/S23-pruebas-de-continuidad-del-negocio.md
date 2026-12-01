✓

## Semana 12 · S23. Pruebas de continuidad del negocio

  1. Pruebas de continuidad del negocio
  2. Objetivos de las pruebas de continuidad
  3. Tipos de pruebas
  4. Enfoque progresivo
  5. Frecuencia de las pruebas
  6. Evaluación de resultados: RTA, RTO, RPO y lecciones aprendidas
  7. Actividad
  8. Conclusiones



### 01Pruebas de continuidad del negocio

Las pruebas son actividades planificadas y controladas para evaluar el BCP y el DRP. Pueden consistir en revisar, simular decisiones o ejecutar procedimientos, según su objetivo y alcance.

### 02Objetivos de las pruebas de continuidad

  * **Procedimientos.** Comprobar que se pueden aplicar y que producen el resultado previsto.
  * **Recuperación.** Si la prueba permite medirlo, comparar el tiempo real con el RTO y el punto recuperado con el RPO.
  * **Personas.** Evaluar funciones, coordinación y comunicación de los responsables.
  * **Mejora y cumplimiento.** Detectar brechas y reunir evidencia para los requisitos aplicables.



### 03Tipos de pruebas

La modalidad se selecciona por la capacidad que se quiere comprobar. La preparación, los recursos y el riesgo determinan el alcance que se puede ensayar.

#### Qué cambia con el objetivo y la madurez

El objetivo define si se revisa el plan, se discuten decisiones o se ejecuta recuperación. La madurez indica el nivel de experiencia y preparación para asumir mayor alcance, coordinación y riesgo.

Comparación de modalidadesModalidad| Qué se hace| Qué se observa  
---|---|---  
Walkthrough| Recorrer el documento con sus responsables.| Claridad de instrucciones, pasos y responsables.  
Tabletop| Discutir decisiones ante un escenario.| Escalamiento, comunicación y coordinación prevista.  
Técnica o funcional| Restaurar o conmutar un recurso definido.| Funcionamiento, tiempos e integridad dentro del alcance.  
Drill| Ejecutar acciones en una simulación acotada.| Respuesta y coordinación de los equipos involucrados.  
Integral| Coordinar procesos, equipos y servicios.| Aplicación conjunta del plan. Una interrupción real exige controles y autorización.  
  
  * **Participantes y controles.** El facilitador presenta el escenario o guía el recorrido. Los participantes responden o ejecutan según su función. Los evaluadores registran observaciones, decisiones y tiempos. Las pruebas con ejecución requieren alcance, autorización y medidas para controlar el impacto.
  * **Límites de la evidencia.** Un componente restaurado acredita la función probada. Una prueba integral evalúa la coordinación de varias funciones. El corte total de los servicios incluidos es una modalidad de mayor riesgo y exige preparación y reversión.



#### Walkthrough · universidad privada

##### Enunciado

El equipo revisa el DRP ante una falla de red. El paso 3 indica avisar al proveedor de internet y el paso 5 restaurar desde respaldo. ¿Qué se debe comprobar?

##### Resolución

  * **Revisión.** Confirmar proveedor y teléfono, ubicación y disponibilidad de respaldos, responsables y permisos. Registrar cambios y omisiones. El resultado es un procedimiento corregido, sin medir restauración real.



#### Tabletop · base de clientes en la nube

##### Enunciado

El lunes a las 09:00 la base de clientes queda inaccesible. Se desconoce el tiempo de solución. Participan Operaciones, TI, Atención al Cliente y Comunicaciones. ¿Qué decisiones se ejercitan?

##### Resolución

  * **Respuesta.** TI verifica alcance y opciones con el proveedor. Operaciones evalúa las alternativas disponibles y su capacidad de ajustarse al RTO. Atención y Comunicaciones definen destinatarios, canal y frecuencia de actualización. Se registran brechas de coordinación y se evita presentar como medido un tiempo que solo se discutió.



#### Prueba técnica · base de datos financiera

##### Enunciado

Se requiere verificar si el respaldo más reciente de la base de clientes es recuperable. ¿Cómo se comprueba?

##### Resolución

  * **Ejecución y evidencia.** Restaurar manualmente en el entorno de prueba. Comprobar disponibilidad e integridad del respaldo, validar los datos y registrar el tiempo y el desempeño del personal técnico. El caso no proporciona un tiempo observado para declarar cumplimiento.



#### Drill · admisión clínica

##### Enunciado

Durante 30 min se simula la indisponibilidad de las historias clínicas en admisión, en un entorno controlado. ¿Qué se practica y se registra?

##### Resolución

  * **Ejecución y evidencia.** Activar formularios físicos. El jefe registra el incidente y se observa cuánto tiempo puede continuar la admisión. Anotar formularios desactualizados, dificultades y pasos del flujo manual que el personal no domina.



#### Interrupción total · banco

##### Enunciado

Un banco con respaldo en otra ciudad realiza un corte autorizado de servicios definidos en el centro principal. ¿Qué comprueba?

##### Resolución

  * **Ejecución y evidencia.** Activar el plan, recuperar servicios en el alterno y comprobar atención y comunicaciones. Medir RTA, contrastar con RTO y verificar la antigüedad de datos frente al RPO. Por su alcance, requiere autorización, planificación y reversión.



### 04Enfoque progresivo

El enfoque progresivo comienza con modalidades de menor riesgo, como el walkthrough y el tabletop. Después incorpora ejecución técnica y simulaciones parciales. Con mayor preparación se consideran pruebas integrales. La progresión permite corregir deficiencias antes de aumentar complejidad.

### 05Frecuencia de las pruebas

El programa fija la frecuencia. Influyen la criticidad, los cambios, el riesgo y los requisitos contractuales o regulatorios. Si una prueba revela fallas graves, se repite la verificación después de corregirlas.

Frecuencia orientativaModalidad| Cuándo priorizarla  
---|---  
Walkthrough| Periódicamente y cuando cambien los planes, responsables o pasos.  
Tabletop| Según los escenarios prioritarios y el programa de ejercicios.  
Técnica| Ante cambios tecnológicos o para verificar mecanismos críticos.  
Drill| Según riesgos y necesidad de practicar procedimientos.  
Integral| Según criticidad, alcance, recursos y requisitos aplicables.  
  
### 06Evaluación de resultados: RTA, RTO, RPO y lecciones aprendidas

  * **Medición.** Contar el tiempo desde el inicio de la interrupción hasta alcanzar el nivel operativo acordado. Comparar el RTA con el RTO y, si se restauran datos, el punto recuperado con el RPO.
  * **Lecciones aprendidas.** Examinar qué funcionó, dónde hubo retrasos o errores y qué debe corregirse. Registrar responsables y seguimiento.



### 07Actividad

Medical S.A.C. ofrece historia clínica electrónica y teleconsulta en la nube, con respaldo diario y datos sensibles. Tiene BCP y DRP actualizados y solo hizo una revisión de escritorio hace dos años. Duplicó usuarios, cambió la base y el proveedor. Una auditoría observó la falta de pruebas recientes. En otra empresa del sector, un incidente interrumpió el servicio durante 48 horas.

  * **Consigna.** Diseñar un programa de 12 meses con al menos tres modalidades de menor a mayor complejidad. Indicar tipo, frecuencia, objetivo, procesos o sistemas y roles.



#### Medical S.A.C. · programa de 12 meses

##### Enunciado

La empresa usa nube y respaldo diario para historias clínicas y teleconsulta. Duplicó usuarios, cambió base de datos y proveedor, y solo hizo una revisión de escritorio hace dos años. Diseña un plan de menor a mayor complejidad.

##### Resolución

  * **Diagnóstico.** El caso muestra procedimientos documentados, pero evidencia limitada de recuperación ejecutada. El crecimiento, la migración y la sensibilidad de los datos justifican comprobar procedimientos, capacidad y coordinación.
  * **Meses 1–2 · Walkthrough.** Revisar contactos, accesos, pasos y dependencias de la nueva arquitectura. Participan continuidad, TI y los responsables clínicos.
  * **Meses 3–4 · Tabletop.** Discutir una interrupción de la nube, escalamiento, comunicación y alternativas para la atención. Participan Operaciones, TI, continuidad y el proveedor cuando corresponda.
  * **Meses 5–8 · Técnica.** Restaurar datos y recuperar una función del servicio en entorno controlado. TI y el proveedor ejecutan. El responsable del proceso valida acceso, integridad y operación.
  * **Meses 9–12 · Ejercicio integrado.** Practicar coordinación de TI, continuidad y responsables clínicos. Registrar tiempos y hallazgos. Repetir verificaciones fallidas antes de cerrar acciones. Los meses son una programación propuesta para el caso.



### 08Conclusiones

La preparación se demuestra con ejercicios cuyo alcance permite observar y medir el resultado. Las lecciones aprendidas sirven para ajustar los planes y volver a verificar las mejoras.
