⊞

## Semana 6 · S12. Gestión de riesgos: evaluación y tratamiento

  1. Definición de riesgo
  2. Gestión de riesgo
  3. Proceso de gestión de riesgo



### 01Definición de riesgo

#### Definición y finalidad de la gestión del riesgo

La gestión del riesgo es un proceso sistemático para identificar, analizar, evaluar, tratar y monitorear los riesgos que podrían afectar los objetivos. Permite anticipar efectos, priorizar recursos y fortalecer la continuidad.

Un escenario relaciona amenaza, vulnerabilidad, activo y consecuencia. Su nivel se determina con una metodología y criterios previamente definidos.

### 02Gestión de riesgo

#### Proceso de gestión del riesgo

#### Cinco fases relacionadas

  1. **Identificar** Reconocer escenarios, causas, activos y consecuencias.
  2. **Analizar** Estimar probabilidad e impacto y determinar nivel.
  3. **Evaluar** Comparar con criterios y tolerancia.
  4. **Tratar** Decidir acciones, responsables y recursos.
  5. **Monitorear** Revisar desempeño, controles y cambios del riesgo.



#### Identificación aplicada: corte eléctrico en gestión académica

##### Enunciado y datos

**Escenario:** existe el riesgo de que un corte prolongado de energía, debido a la capacidad insuficiente del respaldo eléctrico, afecte los servidores de gestión académica y provoque interrupción del servicio, imposibilidad de acceder a matrículas y registros y afectación reputacional.

##### Resolución

Elemento| Dato del caso  
---|---  
Amenaza| Corte prolongado de energía en la zona del centro de datos.  
Vulnerabilidad| UPS y generador sin capacidad suficiente.  
Activo| Servidores principales del sistema de gestión académica.  
Impacto| Interrupción académica, inaccesibilidad a matrículas/registros y daño reputacional.  
  
##### Desarrollo y solución

La identificación indica **qué podría ocurrir**. El análisis posterior deberá determinar **qué tan probable es** y **qué tan graves serían sus consecuencias**. No se puede obtener un nivel Alto/Medio/Bajo solamente con la descripción porque no se han asignado P e I.

Como respuesta modelo, se puede revisar autonomía real del UPS, capacidad y pruebas del generador, duración de los cortes y procedimientos de recuperación. Estos datos permitirían valorar el riesgo y seleccionar controles acordes con el negocio.

#### Del escenario a su valoración

A partir de la identificación,

##### describimos el escenario de riesgo

Amenaza Corte prolongado de energía eléctrica en la zona.

Vulnerabilidad No se cuenta con un sistema de respaldo (UPS y generador) con capacidad suficiente.

Activo crítico Servidores principales del sistema de gestión académica.

Impacto Interrupción del servicio académico, imposibilidad de acceso a matrículas y registros, y afectación a la reputación institucional.

Escenario de riesgo identificado Existe el riesgo de que un corte prolongado de energía eléctrica, debido a la falta de un sistema de respaldo con capacidad suficiente, afecte los servidores principales del sistema de gestión académica, generando interrupción del servicio académico, imposibilidad de acceso a matrículas y registros, y afectación a la reputación institucional.

  * Preguntas del análisis Con el riesgo identificado, ahora



##### necesitamos responder

¿Qué tan probable es que ocurra la amenaza?

(Probabilidad de ocurrencia) Si ocurre, ¿qué tan grave sería el impacto?

(Consecuencia o impacto) Identificar nos permite saber qué podría ocurrir.

Analizar nos permite estimar qué tan significativo es el riesgo.

  * Resultado Al analizar la probabilidad



##### y el impacto, se determina

Nivel de riesgo (Alto, Medio o Bajo)

#### Análisis del riesgo

Se estudian los escenarios identificados para comprender sus características y estimar probabilidad e impacto. El análisis cualitativo utiliza categorías y escalas; el cuantitativo emplea mediciones y técnicas como el VME. La evaluación posterior compara el resultado con los criterios de aceptación.

### 03Proceso de gestión de riesgo

#### Por qué se analiza antes de evaluar

¿Por qué es importante?

  * Permite estimar el nivel de cada riesgo considerando su probabilidad e impacto.
  * Permite comparar y priorizar los riesgos que requieren mayor atención.
  * Proporciona información para la posterior evaluación del riesgo.
  * Apoya una mejor toma de decisiones y asignación de recursos.



Analizar responde: ¿Qué tan significativo es este riesgo?

#### Análisis cualitativo del riesgo

  * **Categorías.** Usa escalas como Muy bajo, Bajo, Medio, Alto y Muy alto para probabilidad e impacto.
  * **Valores ordinales.** Los valores 1 a 5 ubican categorías ordenadas; no son mediciones exactas.
  * **Sustento.** Experiencia, juicio experto, antecedentes y datos disponibles.
  * **Utilidad.** Aplicación relativamente rápida y una primera priorización cuando faltan mediciones precisas.



#### Determinar el nivel de riesgo

**Valoración cualitativa** R = P × I

Se combina la categoría de posibilidad con la de gravedad y se interpreta la puntuación en la matriz definida. Por ello, el mismo número no implica un nivel universal fuera de la escala correspondiente.

#### Escala de probabilidad

Se valora la posibilidad de que ocurra la amenaza con antecedentes, condiciones actuales, información disponible y criterio experto.

Categorías ordinalesValor| Categoría| Criterio  
---|---|---  
1| Muy baja| Ocurrencia rara o muy poco probable.  
2| Baja| Poco probable, con posibilidades limitadas.  
3| Media| Posible; existen condiciones que pueden favorecerla.  
4| Alta| Probable; antecedentes o condiciones hacen factible que ocurra.  
5| Muy alta| Las condiciones favorecen claramente su ocurrencia.  
  
#### Escala de impacto

Se valora la gravedad de las consecuencias sobre los objetivos, sustentada en antecedentes, condiciones e información disponible.

Categorías ordinalesValor| Categoría| Consecuencia  
---|---|---  
1| Muy bajo| Mínima; sin pérdidas significativas ni afectación de objetivos.  
2| Bajo| Interrupción leve, costo menor o demora fácilmente resuelta.  
3| Medio| Pérdidas o interrupción temporal que afectan parcialmente los objetivos.  
4| Alto| Pérdidas importantes o daño de imagen; requiere atención relevante de la dirección.  
5| Muy alto| Peligro para la continuidad, sanciones, daño reputacional grave o pérdidas severas.  
  
#### Matriz de probabilidad e impacto

**Valoración ordinal** R = P × I

Puntuaciones de riesgoProbabilidad / impacto| 1| 2| 3| 4| 5  
---|---|---|---|---|---  
5| 5| 10| 15| 20| 25  
4| 4| 8| 12| 16| 20  
3| 3| 6| 9| 12| 15  
2| 2| 4| 6| 8| 10  
1| 1| 2| 3| 4| 5  
  
Escala de interpretaciónValor| Nivel| Evaluación y acción  
---|---|---  
1–4| Muy bajo| Aceptable: mantener controles y monitoreo.  
5–8| Bajo| Aceptable: mejoras menores cuando corresponda.  
9–12| Medio| Controlable de forma condicionada; seguimiento y tratamiento según criterios.  
13–16| Alto| No aceptable: acciones correctivas prioritarias.  
17–25| Muy alto| No aceptable: acciones inmediatas, detener actividades si resulta necesario.  
  
Ejemplo: P = 4 e I = 3 producen 12, nivel Medio en esta escala. Los números 1–5 son categorías ordenadas, no probabilidades porcentuales. Los rangos dependen de la metodología definida.

#### Análisis y evaluación cualitativos: cinco riesgos de software

##### Enunciado y datos

La sesión utiliza P e I entre 1 y 5. No son porcentajes ni cantidades de dinero. **Puntuación = P × I.** Se interpreta con la escala siguiente:

##### Resolución

Puntuación| Nivel| Evaluación usada por la sesión  
---|---|---  
1–4| Muy Bajo| Aceptable; controles y monitoreo.  
5–8| Bajo| Aceptable; acciones menores/mejora continua según el contexto.  
9–12| Medio| Condicional/controlable: seguimiento y decisión de tratamiento.  
13–16| Alto| No aceptable: controles correctivos prioritarios.  
17–25| Muy Alto| No aceptable: acciones inmediatas.  
  
##### Cálculo y evaluación, fila por fila

Riesgo del caso| P| I| Cálculo| Nivel| Decisión según la tabla  
---|---|---|---|---|---  
Pérdida del código fuente crítico por falla del repositorio.| 5| 4| 5 × 4 = 20| Muy Alto| No aceptable; medidas urgentes.  
Acceso no autorizado a la base de clientes por credenciales comprometidas.| 3| 5| 3 × 5 = 15| Alto| No aceptable; controles inmediatos.  
Fallo del servidor en un despliegue importante.| 4| 3| 4 × 3 = 12| Medio| Tolerabilidad condicionada; seguimiento y tratamiento según criterios.  
Demora por ausencia de programadores clave.| 3| 4| 3 × 4 = 12| Medio| Tolerabilidad condicionada; seguimiento y tratamiento según criterios.  
Exposición de información del cliente por permisos mal configurados.| 2| 5| 2 × 5 = 10| Medio| Tolerabilidad condicionada; atender la gravedad de la consecuencia.  
  
El ejemplo aislado **Alta (4) × Medio (3) = 12 → Medio** de y 24 ya está contenido en la tercera fila. Se conserva una sola explicación porque repite el mismo cálculo.

##### Interpretación

La pérdida de código encabeza la prioridad por puntuación. El acceso no autorizado también es no aceptable. Los tres riesgos medios no se descartan: deben compararse con criterios de tolerancia y requisitos operativos, contractuales o de protección de datos. Dos riesgos con 12 pueden requerir tratamientos diferentes porque sus causas y consecuencias difieren.

**Error típico:** asumir que «Medio» equivale automáticamente a «se acepta sin controles», o que los valores ordinales permiten calcular una pérdida monetaria.

#### Análisis cualitativo y cuantitativo

Diferencias de mediciónCriterio| Cualitativo| Cuantitativo  
---|---|---  
Datos| Categorías ordenadas y valores 1–5.| Probabilidades, dinero, tiempos o recursos medibles.  
Resultado| Nivel de riesgo según una matriz.| Exposición estimada con una técnica, como VME.  
Ejemplo| 4 × 3 = 12; Medio en la escala aplicada.| 25 % × $40 000 = $10 000 de VME.  
  
#### Análisis cuantitativo: datos y medición

Características del Análisis Cuantitativo Basado en datos y mediciones Utiliza datos numéricos y mediciones específicas para evaluar el riesgo de forma más precisa.

Requiere datos numéricos La probabilidad se expresa como un porcentaje (%) y el impacto como una cantidad monetaria, tiempo

  * recursos.



Mayor precisión Permite realizar estimaciones más detalladas del riesgo, proporcionando una comprenssión más profunda para la toma de decisiones.

Datos para mejores decisiones El análisis cuantitativo utiliza datos numéricos para estimar la exposición al riesgo, lo que permite priorizar y tomar mejores decisiones.

#### Elementos del análisis cuantitativo

Probabilidad e impacto mediblesElemento| Significado| Ejemplo  
---|---|---  
Probabilidad| Posibilidad expresada como porcentaje o decimal.| 30 % de falla del servidor durante el próximo año.  
Impacto| Consecuencia en dinero, tiempo o recursos.| $20 000 por interrupción.  
Conversión| Si se usa VME, expresar el impacto en dinero.| Días de retraso × costo por día.  
  
**Valor Monetario Esperado** VME = P × Impacto monetario

#### Valor monetario esperado: tres ejemplos y decisión sobre redundancia

##### Enunciado y datos

**VME = P × I monetario.** Convertir el porcentaje a decimal, multiplicarlo por la pérdida condicionada a la ocurrencia e interpretar el resultado dentro del periodo al que corresponden los datos.

##### Resolución

##### Fórmula y procedimiento común

Ejemplo y páginas| Datos del caso| Sustitución| Resultado  
---|---|---|---  
Falla del servidor durante el próximo año, .| P = 30 %; pérdida si ocurre = $20 000.| 0,30 × $20 000.| VME = $6 000 para el horizonte indicado.  
Caída del sistema durante este año, .| P = 40 %; pérdida si ocurre = $10 000.| 0,40 × $10 000.| VME = $4 000.  
Falla de servidor en un despliegue crítico, y 29–30.| P = 25 %; pérdida por servicio/horas de trabajo = $40 000.| 0,25 × $40 000.| VME = $10 000; el ejemplo no fija explícitamente un horizonte anual.  
  
El 25 % de probabilidad y el impacto de $40 000 corresponden al mismo ejemplo de valor monetario esperado.

##### Qué significa el resultado

Un VME de $4 000 no significa que la empresa haya perdido ese importe ni que pagará exactamente $4 000. En el segundo ejemplo, si ocurre la caída la pérdida estimada sería $10 000; $4 000 expresa una exposición económica ponderada por probabilidad. La fórmula usada representa el escenario simplificado del caso; no sustituye una estimación de eventos repetidos o pérdidas variables.

##### Redundancia del servidor: condición para que convenga

El caso propone evaluar un servidor redundante de **$8 000** frente al VME inicial de **$10 000**. Falta conocer cuánto riesgo queda después del control y comparar costos en un mismo horizonte.

  * **Beneficio esperado del tratamiento = VME inicial − VME residual.**
  * **Conviene por este criterio económico si $10 000 − VME residual > $8 000.**
  * Por tanto, debe cumplirse **VME residual < $2 000**. Si es exactamente $2 000, la comparación simplificada queda en equilibrio.



Solo si se supone, explícitamente, que el impacto sigue en $40 000, la condición se convierte en **P residual < $2 000 ÷ $40 000 = 0,05 = 5 %**. Esto es un umbral calculado, no una probabilidad residual observada. También podría reducirse el impacto o ambos factores. Deben incluirse mantenimiento, soporte y vida útil si son relevantes para el horizonte de comparación.

**Resultado:** la redundancia es una alternativa que merece evaluación; el enunciado no demuestra su conveniencia definitiva. **Error típico:** aprobar un control solo porque su costo es menor que el VME inicial, sin medir el riesgo que permanece.

#### Proyecto de facturación: comparar dos riesgos

##### Enunciado y datos

Se desarrolla un sistema de facturación electrónica. El riesgo A es retraso del proveedor de hosting; el B es falla en integración con un servicio externo.

##### Resolución

Riesgo| Probabilidad| Impacto si ocurre  
---|---|---  
A. Retraso de hosting.| 40 %| $10 000 de costo adicional.  
B. Falla de integración.| 20 %| 15 días de retraso a $1 500 por día.  
  
##### Desarrollo

  * Riesgo A: **VME A = 0,40 × $10 000 = $4 000**.
  * Riesgo B: primero convertir tiempo a dinero: **I B = 15 días × $1 500/día = $22 500**.
  * Después ponderar: **VME B = 0,20 × $22 500 = $4 500**.
  * Comparar: **$4 500 − $4 000 = $500** de mayor exposición esperada para B.



**Resultado:** B tiene menor probabilidad, pero mayor VME, porque su impacto económico es más elevado. La prioridad económica favorece B; la decisión completa también considera fechas críticas y otros impactos. No se afirma que B ocurrirá ni que los dos riesgos se materializarán juntos.

**Error típico:** comparar solo los porcentajes o multiplicar 20 % directamente por 15 días y llamar dólares al resultado sin convertir el impacto.

#### Cinco riesgos cuantitativos: convertir unidades antes del VME

##### Enunciado y datos

Calcular el valor monetario esperado de cada riesgo, convirtiendo días u horas en dinero cuando corresponda.

##### Resolución

Riesgo| P| Conversión del impacto| Cálculo del VME| Resultado  
---|---|---|---|---  
Caída del servidor crítico.| 30 %| 5 días × $3 000/día = $15 000.| 0,30 × $15 000.| $4 500.  
Pérdida del código fuente.| 20 %| 200 horas × $40/hora = $8 000.| 0,20 × $8 000.| $1 600.  
Fuga de información confidencial.| 10 %| Multa y pérdida reputacional estimadas en $50 000 en el ejemplo.| 0,10 × $50 000.| $5 000.  
Fallo de autenticación por contraseñas débiles/sin MFA.| 40 %| 3 días × $2 500/día = $7 500.| 0,40 × $7 500.| $3 000.  
Demora por rotación de personal.| 25 %| Reemplazo y curva de aprendizaje: $12 000.| 0,25 × $12 000.| $3 000.  
  
##### Interpretación ordenada

Por VME, la fuga de información ocupa el primer lugar ($5 000), seguida de la caída del servidor ($4 500). Fallo de autenticación y rotación empatan en $3 000; pérdida de código alcanza $1 600. El ranking económico no elimina obligaciones ni determina por sí solo la estrategia. Los $50 000 de fuga son una estimación del caso, no una multa universal establecida por una norma.

**Error típico:** mezclar días y horas sin convertirlos, usar 30 en lugar de 0,30 o confundir impacto total con VME. No se suman estas filas como presupuesto de pérdidas sin comprobar que comparten horizonte y que no se duplican consecuencias.

#### Evaluación: comparar con los criterios de aceptación

Después de analizar se compara el nivel obtenido con la tolerancia definida por la organización. La evaluación determina si se acepta o requiere tratamiento; el análisis previo indica la importancia del escenario.

  * **Riesgos críticos.** Priorizar tratamientos para exposiciones inaceptables.
  * **Costo y beneficio.** Evaluar el costo y eficacia de las alternativas frente al impacto.
  * **Contexto.** La aceptabilidad depende de objetivos, obligaciones, impactos y criterios de la organización.



#### Mismo evento, distinta tolerancia: startup y banco

##### Enunciado y datos

Una startup está dispuesta a tolerar una caída de un par de horas para lanzar una función antes que la competencia. Un banco puede tener un apetito menor respecto de la indisponibilidad de sus servicios críticos.

##### Resolución

##### Solución modelo

Organización| Razón de su decisión en el ejemplo| Qué debe verificar  
---|---|---  
Startup| Puede priorizar velocidad de lanzamiento y aceptar temporalmente mayor exposición.| Que las consecuencias, compromisos y procesos afectados estén dentro de criterios aprobados; disponer de respuesta y seguimiento.  
Banco| Sus operaciones, clientes y obligaciones pueden hacer menos tolerable una caída de un servicio crítico.| Continuidad, capacidad de recuperación y requisitos aplicables al servicio concreto.  
  
**Resultado:** el mismo tiempo de indisponibilidad no tiene automáticamente la misma aceptación en dos negocios. Es una decisión de contexto, no la regla «las startups siempre aceptan y los bancos nunca aceptan». El caso no permite asignar puntuaciones ni afirmar un límite regulatorio de horas.

#### Decidir si el riesgo puede conservarse

¿Qué se hace en la evaluación de riesgos?

Se toman los resultados del análisis (probabilidad e impacto ya calculados) y se compara el nivel de riesgo con una escala de tolerancia al riesgo previamente definida por la empresa o el proyecto.

##### Es decir, responde a la pregunta

¿Este riesgo, tal como está, lo aceptamos o hay que hacer algo al respecto?

#### Tolerancia al riesgo

Criterios de aceptaciónNivel| Resultado| Actuación  
---|---|---  
Muy bajo| Aceptable.| Mantener controles y monitoreo; sin tratamiento adicional.  
Bajo| Aceptable.| Operar con controles existentes y mejoras menores.  
Medio| Controlable o condicional.| Seguir el riesgo y evaluar tratamiento según condiciones.  
Alto| No aceptable.| Aplicar controles correctivos y seguimiento frecuente.  
Muy alto| No aceptable.| Implantar medidas eficaces de manera urgente.  
  
#### Evaluar tres situaciones de continuidad

##### Enunciado y datos

falla en iluminación decorativa de la zona de descanso/cafetería; hay focos de repuesto y cambiarlos toma **10 minutos**. No se afectan procesos críticos en el ejemplo.

##### Resolución

##### Caso A. Iluminación decorativa: riesgo Muy Bajo

**Desarrollo:** comprobar que los controles existentes bastan y que la falla no compromete seguridad ni operación. Según las condiciones expresas del caso, su impacto es insignificante para los objetivos del negocio.

**Resultado:** aceptable; mantenimiento rutinario, sin tratamiento adicional. El caso no asigna P e I, por lo que no se inventa una multiplicación. La conclusión se aplica a iluminación decorativa; sería distinta si afectara iluminación de emergencia o seguridad.

##### Caso B. Avería de Internet: riesgo Medio y condicional

el proveedor principal reporta avería masiva de varias horas. Hay conexión secundaria, más lenta, que mantiene ventas y atención al cliente de forma degradada.

**Desarrollo:** verificar capacidad del respaldo, procesos que puede sostener y duración tolerable de la degradación; seguir la estimación del proveedor. El control evita la interrupción total, pero conserva exposición operativa.

**Resultado:** tolerable de forma condicionada según el ejemplo; monitorear el respaldo y la recuperación. Si la degradación supera la tolerancia del negocio, se escala y se evalúa otro tratamiento. No hay una P e I numérica dada.

##### Caso C. Datos en un servidor antiguo y sin backups externos: riesgo Muy Alto

toda la información está en un servidor viejo, sin backups externos ni antivirus actualizado. El caso considera probabilidad muy alta y consecuencias catastróficas ante ransomware.

**Desarrollo:** tratar la exposición con plataforma soportada y seguridad adecuada, respaldo externo cifrado, detección y respuesta. Comprobar que las copias pueden restaurarse y protegerlas del mismo ataque. Son acciones modelo complementarias a las indicadas en la sesión.

**Resultado:** no aceptable. Después de implementar los controles se vuelve a analizar el riesgo para conocer su nivel residual. **Error típico:** declarar que el riesgo se volvió Bajo solo por comprar un servidor, sin validar controles y restauración.

#### Evaluar para priorizar recursos

¿Por qué es importante esta fase?

##### Porque ayuda a priorizar

  * No todos los riesgos merecen el mismo esfuerzo.
  * Algunos se aceptan, otros requieren acciones urgentes.
  * Permite optimizar recursos y enfocarse en lo crítico.



#### Tratamiento: planificar y ejecutar acciones

Tratar es decidir qué hacer con el riesgo evaluado y aplicar medidas. Se definen acciones, propietarios, responsables y recursos; se implementan, se monitorea el avance y se mide la eficacia para ajustar lo necesario.

#### Ciclo de tratamiento

  1. **Planificar** Seleccionar acciones y asignar responsabilidades y recursos.
  2. **Implementar** Ejecutar el plan de tratamiento.
  3. **Medir** Comprobar avance y eficacia.
  4. **Comunicar** Informar resultados y necesidades de decisión.
  5. **Ajustar** Mejorar controles y volver a evaluar el riesgo.



#### Evitar la exposición

##### Tenemos 4 opciones de tratamiento

  * Evitar el riesgo Significa eliminar completamente la causa del riesgo o dejar de realizar la actividad que lo genera.



##### Se usa cuando

  * El riesgo es muy alto e inaceptable y no vale la pena asumirlo.
  * La actividad que lo genera no es imprescindible.



##### Ejemplo

  * Una empresa identifica que su centro de datos está ubicado en una zona con alto riesgo de inundación. Decide dejar de operar el centro de datos en esa ubicación y trasladar los servicios críticos a una instalación ubicada fuera de la zona expuesta.



#### Evitar una plataforma obsoleta

##### Ejemplo

  * Una empresa mantiene un servidor crítico con un sistema operativo obsoleto que ya no recibe soporte ni actualizaciones de seguridad. Debido al riesgo de interrupción por fallas o ataques, decide retirar definitivamente esa plataforma y dejar de utilizarla, migrando el servicio crítico a una plataforma tecnológica soportada.



#### Mitigar o reducir el riesgo

¿Qué se hace?: Se aplican acciones para reducir la probabilidad de que el riesgo ocurra o para minimizar su impacto si llega a ocurrir.

¿Cuándo se usa?: Se utiliza cuando no se puede eliminar el riesgo pero si reducirlo a un nivel controlable. En lugar de eliminarlo, se busca disminuir su impacto mediante acciones específicas.

##### Ejemplo

Una clínica identifica el riesgo de interrupción de su sistema de historias clínicas por cortes eléctricos. Implementa UPS, grupo electrógeno, redundancia de servidores y procedimientos de recuperación, reduciendo la probabilidad y/o el impacto de la interrupción.

#### Transferir o compartir consecuencias

Significa trasladar o compartir con un tercero determinadas consecuencias del riesgo, especialmente económicas o contractuales, aunque el riesgo siga existiendo.

¿Qué se hace?: Se establecen mecanismos para transferir o compartir determinadas consecuencias del riesgo con un tercero, mediante seguros, contratos, garantías o acuerdos de subcontratación.

¿Cuándo se usa?: Se utiliza cuando un tercero puede asumir o gestionar determinadas consecuencias del riesgo de manera más eficiente, o cuando la organización busca reducir su exposición económica mediante mecanismos contractuales o financieros.

#### Transferencia mediante un contrato de backup

##### Ejemplo (software)

  * Si existe el riesgo de pérdida de datos debido a fallas en el servidor, una empresa podría subcontratar el servicio de backup a un proveedor especializado en almacenamiento en la nube, estableciendo mediante un SLA responsabilidades, niveles de servicio y consecuencias por incumplimiento.
  * El riesgo no desaparece, pero determinadas responsabilidades y consecuencias económicas pueden trasladarse o compartirse con el proveedor según lo establecido en el contrato.



Transferir no elimina el riesgo ni necesariamente toda la responsabilidad de la organización; traslada o comparte determinadas consecuencias con un tercero.

#### Aceptar el riesgo

¿Qué se hace?

Aceptar el riesgo es la decisión consciente de conservarlo dentro de los criterios establecidos por la organización, sin implementar un tratamiento adicional para modificar su probabilidad o impacto.

La organización reconoce que el riesgo existe y decide asumirlo porque se encuentra dentro de sus criterios de aceptación.

¿Cuándo se usa?

Se utiliza cuando el riesgo es bajo o se encuentra dentro de los niveles de tolerancia definidos por la organización, o cuando el costo de mitigarlo es alto en comparación con el beneficio esperado.

También puede aceptarse cuando, después de evaluarlo, la organización decide conscientemente asumirlo.

La aceptación: activa o pasiva.

La estrategia de aceptación activa: se acepta el riesgo y se prepara un plan de contingencia en caso de que ocurra.

La aceptación pasiva conserva el riesgo sin acciones adicionales específicas y mantiene el seguimiento correspondiente.

#### Aceptación activa y pasiva

##### Ejemplo de aceptación pasiva

Riesgo: interrupción temporal del sistema interno de reserva de salas de reuniones durante una hora.

La organización determina que el sistema no soporta procesos críticos y que una interrupción breve se encuentra dentro de su tolerancia.

Decisión: aceptar el riesgo sin implementar controles adicionales y mantenerlo bajo seguimiento.

##### Ejemplo de aceptación activa

Existe el riesgo de que el proveedor de hosting presente una caída de hasta 2 horas al mes.

  * Mitigar sería pagar un proveedor premium con SLA de 99,999 %, pero eso cuesta 3 veces más.
  * El equipo acepta el riesgo porque el impacto de 2 horas al mes no afecta gravemente.
  * Plan de contingencia: Si el hosting cae, se notifica a los usuarios por correo y se activa una infraestructura alternativa previamente definida.



#### Aceptación con contingencia

##### Ejemplo de aceptación activa

Riesgo: interrupción temporal del sistema de control de asistencia del personal por hasta 2 horas.

La organización determina que la interrupción se encuentra dentro de su tolerancia, ya que no detiene los procesos críticos.

Decisión: aceptar el riesgo.

Plan de contingencia: si el sistema no está disponible, registrar temporalmente la asistencia de forma manual y posteriormente actualizar la información cuando el sistema se recupere.

¿Por qué es activa?

Porque no estás tratando de reducir previamente la probabilidad o el impacto del riesgo; decides aceptarlo, pero tienes preparada una respuesta para cuando ocurra.

#### Comparación de tratamientos

Decisión y aplicaciónTratamiento| Qué cambia| Cuándo se considera| Ejemplo  
---|---|---|---  
Evitar| Se abandona la actividad o exposición específica.| Riesgo inaceptable y actividad prescindible o reemplazable.| Retirar una plataforma insegura o salir de una ubicación inundable.  
Mitigar| Se reduce probabilidad y/o impacto.| La actividad se mantiene y puede reducirse la exposición.| UPS, redundancia, recuperación o MFA.  
Transferir| Se comparten consecuencias con un tercero.| Hay mecanismos contractuales o financieros apropiados.| Seguro o backup contratado con responsabilidades y SLA.  
Aceptar| Se conserva conscientemente el riesgo.| Cumple criterios de aceptación o se decide asumirlo con autoridad.| Demora de una tarea no crítica, con seguimiento y eventual contingencia.  
  
#### Monitoreo y revisión continua

Los riesgos cambian. Un nivel bajo puede aumentar y los controles necesitan comprobarse después de su implementación.

#### Seguimiento del riesgo

  1. **Recopilar** Obtener datos de desempeño y evolución.
  2. **Analizar** Revisar KPIs, controles e incidentes.
  3. **Verificar** Auditar y revisar resultados con responsables y dirección.
  4. **Informar** Comunicar estado y necesidades a los interesados.
  5. **Mejorar** Aplicar ajustes y reiniciar el análisis cuando cambien las condiciones.



La revisión debe ser periódica y proactiva, incorporando nuevas amenazas y el aprendizaje de los resultados.

#### Caso EduControl: matriz completa y prioridades

##### Enunciado y datos

Soluciones SAC desarrollará EduControl para una universidad privada: registro de notas, asistencia y recursos educativos. Duración: **5 meses**. Equipo: **6 personas** —1 jefe, 3 desarrolladores, 1 tester y 1 diseñador UI/UX—. Se exigen entregas mensuales; la tecnología es poco conocida; no hay reemplazos; una API externa debe llegar en el segundo mes; QA está disponible a medio tiempo; no hay política formal de respaldo; un integrante clave tiene ausencias recientes por salud.

##### Resolución

##### Paso 1. Analizar y evaluar

Riesgo| Causa y consecuencia| P × I| Nivel según escala de la sesión| Evaluación  
---|---|---|---|---  
Pérdida del código fuente.| Sin políticas de respaldo → pérdida de avances y retrasos.| 3 × 5 = 15| Alto| No aceptable.  
Indisponibilidad de personal clave.| Ausencias y falta de reemplazo → paralización de módulos.| 4 × 5 = 20| Muy Alto| No aceptable.  
Curva de aprendizaje tecnológica.| Tecnología poco conocida → demoras y mayores costos.| 5 × 4 = 20| Muy Alto| No aceptable.  
Dependencia de API externa.| Proveedor y falta de alternativa → tareas bloqueadas y retraso.| 3 × 4 = 12| Medio| Controlable según tolerancia.  
Sobrecarga de QA.| Disponibilidad limitada → defectos críticos y retrabajo.| 4 × 3 = 12| Medio| Controlable según tolerancia.  
Sin redundancia de desarrollo.| Falta de reemplazo/entorno alternativo → interrupción del trabajo.| 3 × 4 = 12| Medio| Controlable según tolerancia.  
  
##### Paso 2. Tratar y comprobar

Riesgo| Tratamiento del caso, ordenado| Cómo comprobarlo: solución modelo  
---|---|---  
Código fuente.| Mitigar: respaldo automático diario del repositorio y verificación de integridad.| Restaurar una copia independiente y comprobar que el código está completo; Git por sí solo no equivale a un backup independiente.  
Personal clave.| Mitigar: documentación y programación en pareja.| Otro integrante puede continuar un módulo usando la documentación.  
Nueva tecnología.| Mitigar: capacitación intensiva y tutoría en el primer mes.| Validar un prototipo y revisar calidad/velocidad de implementación.  
API externa.| Mitigar: interfaz simulada o mock para continuar el desarrollo.| Pruebas con contrato acordado; integrar con la API real cuando esté disponible. Un mock no demuestra que la integración final funciona.  
QA limitado.| Mitigar: pruebas automáticas y refuerzo temporal en etapas críticas.| Revisar cobertura de escenarios críticos, defectos y capacidad de revisión.  
Infraestructura.| Mitigar: equipos de reemplazo y distribución de responsabilidades.| Probar continuidad del trabajo ante la falla de un equipo.  
  
##### Paso 3. Priorizar

Atender primero la dependencia de personal y la nueva tecnología (20); proteger el código en paralelo por su alto impacto (15). Planificar controles para los riesgos medios sin esperar al último mes. Los responsables, fechas y recursos deben añadirse al plan de seguimiento, y después de los controles se vuelve a valorar el riesgo residual. El caso no da puntuaciones residuales, por lo que no se inventan.

#### Caso propuesto FarmaRuta: solución completa

##### Enunciado y datos

LogiTech S.A. desarrollará FarmaRuta para una cadena de farmacias: seguimiento de pedidos en tiempo real y rutas optimizadas para motorizados. Duración: **4 meses**. Equipo: **5 personas** —líder, 2 desarrolladores, especialista GPS y responsable de soporte—; no hay presupuesto para nuevas contrataciones.

##### Resolución

Se usarán servidores locales pese a un suministro eléctrico inestable. El sistema depende de Google Maps API y de posibles cambios de disponibilidad, condiciones o tarifas. Solo el especialista GPS conoce el módulo; no hay reemplazo capacitado. Se manejan datos sensibles sin responsabilidades de seguridad claras ni cifrado definido. Hay lluvias fuertes e instalación potencialmente expuesta a inundaciones. La actividad pide **analizar, evaluar y tratar seis riesgos** en una matriz.

##### Paso 1. Fijar el criterio de solución

Se emplean los valores orientativos que el caso proporciona, sin presentarlos como mediciones reales. Se calcula P × I y se aplica la escala de S12: 9–12 Medio, 13–16 Alto y 17–25 Muy Alto. Los riesgos altos/muy altos son no aceptables; los medios son controlables de forma condicionada.

##### Paso 2. Analizar y evaluar los seis escenarios

N.º| Riesgo| Causa → consecuencia| P × I| Nivel| Evaluación  
---|---|---|---|---|---  
1| Interrupción por falla eléctrica.| Servidores locales + energía inestable → sistema indisponible y posible afectación de datos/operación.| 5 × 4 = 20| Muy Alto| No aceptable.  
2| Paralización de mapas por ausencia del especialista.| Conocimiento en una sola persona, sin relevo → módulo detenido y retrasos.| 4 × 5 = 20| Muy Alto| No aceptable.  
3| Aumento de costos de Google Maps API.| Dependencia de tarifas/condiciones de un tercero → sobrecostos y presupuesto comprometido.| 3 × 4 = 12| Medio| Tolerable/controlable según criterios.  
4| Exposición de datos sensibles.| Cifrado y responsabilidades insuficientes → fuga, posibles sanciones y daño reputacional.| 3 × 5 = 15| Alto| No aceptable.  
5| Daño o indisponibilidad por inundaciones.| Instalación expuesta en época de lluvias → hardware dañado, interrupción y pérdida de información.| 4 × 4 = 16| Alto| No aceptable.  
6| Demoras al atender incidencias.| Dependencia de un solo soporte sin reemplazo → respuesta tardía y usuarios afectados.| 3 × 3 = 9| Medio| Tolerable/controlable según criterios.  
  
##### Paso 3. Proponer acciones concretas, viables y verificables

Riesgo| Tratamiento orientativo del caso| Aplicación y verificación: solución modelo  
---|---|---  
Energía.| Mitigar: UPS y respaldo eléctrico; valorar infraestructura de mayor disponibilidad.| Medir carga/autonomía, probar el respaldo y apagado seguro. Evaluar una migración solo con costo y requisitos de disponibilidad; no supone presupuesto inexistente.  
Especialista GPS.| Mitigar: documentar configuración, transferir conocimiento y capacitar a otro integrante.| Usar un miembro del equipo existente; probar que pueda configurar y recuperar el módulo sin el especialista.  
Tarifas/API.| Mitigar: monitorear al proveedor, alertas de consumo y alternativas evaluadas.| Establecer topes/alertas internos y desacoplar la integración. Cambiar proveedor exige comprobar funcionalidad, condiciones y costo.  
Datos.| Mitigar: cifrado, controles de acceso, privilegios y responsable de seguridad.| Asignar rol entre las cinco personas; revisar accesos, configuración y pruebas de protección de datos.  
Inundaciones.| Mitigar: reubicar/proteger servidores y disponer de respaldos externos.| Revisar exposición física, ubicación segura y restauración desde copias fuera de la misma zona de riesgo. Retirar por completo la operación de la ubicación expuesta también puede calificarse como evitar esa exposición.  
Soporte único.| Mitigar: procedimientos, base de conocimiento y formación de otro integrante.| Capacitar a alguien del equipo actual; practicar atención y escalamiento de una incidencia.  
  
##### Paso 4. Orden de actuación y cierre

  * Prioridad inmediata a electricidad y dependencia del especialista (20).
  * Atención prioritaria a inundación (16) y protección de datos (15); que tengan menor puntuación no permite omitirlos.
  * Controles planificados y seguimiento para API (12) y soporte (9).
  * Asignar responsable, fecha, evidencia de control y revisión de cada riesgo. Volver a valorar P e I después de probar las acciones.



#### Según lo aprendido el día de hoy:

¿Cuáles son las fases de la gestión de riesgos?

¿Qué tratamientos de riesgo conoces?

#### Conclusiones

  * La gestión de riesgos no solo protege a un proyecto de software ante posibles fallos o retrasos, sino que también es esencial para asegurar la continuidad del negocio. Al identificar, analizar, evaluar y tratar los riesgos de forma oportuna, las organizaciones pueden anticiparse a eventos inesperados y garantizar que los servicios críticos continúen funcionando, incluso en situaciones adversas.
  * La identificación, análisis, evaluación, tratamiento, monitoreo y revisión de los riesgos permite a la organización tomar decisiones oportunas y fortalecer su capacidad para mantener y recuperar sus operaciones críticas ante eventos disruptivos.
  * Los riesgos no siempre se eliminan: pueden evitarse, reducirse, transferirse/compartirse o aceptarse según los criterios definidos por la organización.



#### Preguntas de repaso resueltas

#### ¿Cuáles son las fases y tratamientos del riesgo?

Identificar, analizar, evaluar, tratar y monitorear/revisar. Los tratamientos son evitar, mitigar, transferir y aceptar; esta última puede acompañarse de contingencia activa.
