▦

## Semana 4 · S8. Fases del BIA: criticidad y requerimientos de recuperación

  1. Fases del BIA



### 01Fases del BIA

#### Secuencia de siete fases del BIA

  * El BIA se desarrolla en varias fases que permiten recopilar, analizar y priorizar la información clave para diseñar estrategias efectivas de continuidad.
  * Entre ellas tenemos:
  * Planificación y preparación
  * Identificación de procesos
  * Evaluación de Impacto e identificación de procesos críticos
  * Determinación de las métricas de recuperación
  * Identificación de recursos
  * Validación y aprobación de los resultados del BIA
  * Documentación y comunicación



#### Fase 1: planificación y preparación

##### Actividades clave

  * Definir el alcance del BIA: Determina qué áreas, departamentos y procesos de la empresa se incluirán en el análisis.
  * Seleccionar el equipo del BIA: Este equipo puede incluir miembros de diferentes áreas de la organización (TI, operaciones, finanzas, etc.).
  * Establecer objetivos y plazos: Definir qué se quiere lograr con el BIA (ej. identificación de procesos críticos, tiempos de recuperación, etc.) y fijar plazos para la finalización del análisis.



Objetivo: Establecer las bases del BIA, definir el alcance y los objetivos, y organizar el equipo que llevará a cabo el análisis.

#### Fase 2: identificación de procesos

  * Actividades clave:
  * Identificar procesos críticos: Listar todos los procesos y actividades que la empresa realiza para cumplir con su misión.
  * Clasificar los procesos por su importancia: Priorizar los procesos según su impacto en la empresa si se interrumpen.
  * Identificar los recursos necesarios: Identificar los recursos materiales, humanos, tecnológicos, y financieros que son necesarios para el funcionamiento de cada proceso.



Objetivo: Identificar todos los procesos clave dentro de la organización y los recursos necesarios para llevarlos a cabo.

#### Escala de impacto

Valoración por categoríaNivel| Valor| Significado| Ejemplo  
---|---|---|---  
Bajo| 1| Consecuencia menor y manejable.| Falla de reportes internos que no detiene logística.  
Medio| 2| Afectación moderada con retrasos o costos.| Facturación de retail interrumpida tres horas, con colas y ventas perdidas.  
Alto| 3| Interrupción grave con alternativas limitadas.| Hospital con corte prolongado y dependencia de generadores.  
Crítico| 4| Paralización de lo esencial o consecuencias muy graves.| Ciberataque que impide retiros y pagos de un banco.  
  
#### Impacto financiero

Pérdidas monetarias directas o indirectas: ventas, sanciones, penalidades y recuperación.

Criterios por nivelNivel| Consecuencia  
---|---  
Bajo| Pérdidas menores, sin afectar sostenibilidad.  
Medio| Pérdidas manejables que requieren ajustes o compensaciones.  
Alto| Pérdidas significativas sobre ingresos o presupuesto.  
Crítico| Pérdidas masivas que pueden comprometer la viabilidad.  
  
#### Ejemplos de impacto financiero bancario

Impacto Financiero en interrupción del Core Bancario

  * Crítico: Caída total del sistema central bancario durante 24h.



Impacto financiero: pérdidas millonarias por transacciones no procesadas, penalidades contractuales y compensaciones a clientes.

  * Alto: Falla en el módulo de transferencias internacionales por 12h.



Impacto financiero: pérdidas altas por comisiones no cobradas y posibles demandas de clientes corporativos que dependen del comercio exterior.

  * Medio: Interrupción de pagos con tarjetas de crédito por 2h.



Impacto financiero: pérdidas moderadas en ingresos por comisiones de tarjetas y ventas no concretadas en comercios.

  * Bajo: Retraso de 1h en el cierre contable nocturno.



Impacto financiero: impacto mínimo, solo retrasos administrativos sin pérdidas directas relevantes.

#### Impacto operacional

Efectos sobre la capacidad de operar, despachar o prestar servicios.

Criterios por nivelNivel| Consecuencia  
---|---  
Bajo| Alternativas claras; escasa afectación al detenerse.  
Medio| Menor eficiencia y retrasos, pero se continúa.  
Alto| Parte importante de la operación afectada, con continuidad parcial.  
Crítico| Operación esencial totalmente detenida.  
  
#### Ejemplos de impacto operacional bancario

Proceso crítico interrumpido: Sistema Central bancario.

  * Crítico: caída total del sistema, no se pueden hacer transferencias, retiros ni pagos.
  * Alto: falla en módulo de transferencias internacionales, operación sigue en mercado local, pero con gran afectación.
  * Medio: caída del módulo de reportes del banco → los clientes operan, pero hay retrasos administrativos.
  * Bajo: caída temporal del chatbot de consultas → operaciones siguen sin problema.



#### Impacto legal y regulatorio

Incumplimiento de leyes, normas o contratos: multas, demandas o pérdida de licencias.

Criterios por nivelNivel| Consecuencia  
---|---  
Bajo| Sin implicación directa o fácilmente mitigable.  
Medio| Riesgos menores, normalmente corregibles.  
Alto| Infracciones relevantes y posibles sanciones o advertencias.  
Crítico| Incumplimientos graves: demandas, clausura o multas altas.  
  
#### Impacto reputacional

Efectos sobre imagen y confianza: quejas, medios y relaciones con clientes y socios.

Criterios por nivelNivel| Consecuencia  
---|---  
Bajo| Impacto casi nulo o solo interno.  
Medio| Afectación limitada a algunos clientes.  
Alto| Deterioro considerable de percepción y fidelidad.  
Crítico| Daño severo, amplia difusión y fuga masiva de clientes.  
  
#### Impacto en salud y seguridad

Posible daño físico o psicológico a personas por fallas, interrupciones o emergencias.

Criterios por nivelNivel| Consecuencia  
---|---  
Bajo| Situación controlada, sin riesgo significativo.  
Medio| Molestias o riesgos leves, mitigables con controles estándar.  
Alto| Posibles lesiones moderadas o graves, que necesitan respuesta inmediata.  
Crítico| Peligro inminente de muerte o lesiones graves, posiblemente a varias personas.  
  
#### Aplicación de los niveles de impacto

¿Cómo usar esta tabla?

  * Evalúa cada proceso crítico de negocio.
  * Asigna un nivel de impacto (bajo, medio, alto, crítico) en cada categoría.
  * Usa colores o puntajes para facilitar la visualización de los procesos más críticos.
  * Prioriza la recuperación de procesos con mayor concentración de niveles altos o críticos.



#### Herramientas para identificar y comparar procesos

Existen diferentes herramientas para poder identificar los procesos y su grado de criticidad como cuestionarios, matrices.

#### Función de la matriz simplificada

¿Cuál es la primera matriz que se aplica a todos los procesos?

La primera matriz es una Matriz Simplificada de Evaluación General que permite comparar rápidamente los procesos según los impactos que produciría su interrupción y determinar su nivel de criticidad para establecer prioridades.

Entonces su objetivo es: Identificar cuáles procesos son más críticos en conjunto para luego analizarlos a detalle.

#### Criterio más severo

La criticidad general corresponde al nivel de impacto más alto entre las categorías evaluadas. Este criterio conservador es útil cuando la continuidad es especialmente importante.

**Ejemplo.** Si un proceso presenta impacto financiero alto, operacional crítico y reputacional alto, su criticidad general es crítica.

#### Matriz general: criterio más severo

La matriz simplificada compara procesos, filtra los prioritarios y sirve como punto de partida. En el criterio más severo se toma el impacto más alto de las categorías evaluadas.

Evaluación general de procesosProceso| Financiero| Operacional| Reputacional| Criticidad  
---|---|---|---|---  
Gestión de pedidos| Alto| Crítico| Alto| Crítico  
Atención al cliente| Medio| Alto| Alto| Alto  
Facturación| Alto| Medio| Bajo| Alto  
Marketing digital| Bajo| Bajo| Medio| Medio  
RR. HH.| Bajo| Bajo| Bajo| Bajo  
Soporte TI interno| Medio| Alto| Medio| Alto  
  
#### Matriz general: puntaje acumulado

Se asigna Bajo = 1, Medio = 2, Alto = 3 y Crítico = 4. Luego se suman las categorías y se compara el total con la escala que corresponde a su número.

**Criticidad por intervalo o evaluación** C = I1 \+ I2 \+ ⋯ + In

#### Gestión de pedidos: comparación de métodos

#### Dos métodos, dos lecturas

##### Enunciado

Los impactos son operacional crítico (4), financiero alto (3), legal medio (2), reputacional alto (3) y salud/seguridad bajo (1).

##### Resolución

Cálculo y clasificaciónMétodo| Operación| Resultado  
---|---|---  
Criterio más severo| Mayor categoría: Crítico (4).| Crítico.  
Puntaje acumulado| 4 + 3 + 2 + 3 + 1 = 13.| Alto, según la escala de cinco categorías.  
  
La clasificación depende del método definido. Deben aplicarse de forma consistente los mismos criterios para comparar procesos.

#### Escalas según el número de categorías

Rangos de criticidad totalCategorías| Total posible| Bajo| Medio| Alto| Crítico  
---|---|---|---|---|---  
3| 3 a 12| 3–4| 5–6| 7–9| 10–12  
4| 4 a 16| 4–6| 7–9| 10–12| 13–16  
5| 5 a 20| 5–7| 8–10| 11–13| 14–20  
  
El número de categorías depende del contexto y de las necesidades de análisis. Cuando cambia, debe usarse su escala correspondiente.

#### Fase 3: evaluación del impacto

##### Actividades clave

  * Evaluar el impacto de la interrupción: Para cada proceso crítico, analizar cómo afectaría su interrupción en diferentes áreas (operacionales, financieros, reputacionales, legales).



Este análisis debe considerar el impacto a corto y largo plazo.

  * Clasificar los impactos: Asignar un nivel de gravedad al impacto en base a la duración de la interrupción. Esto puede hacerse en términos de crítico, alto, medio o bajo.



Objetivo: Evaluar el impacto de la interrupción de cada proceso. En este punto, se determina el impacto operativo, financiero, reputacional y legal para cada proceso, en función de los posibles tiempos de interrupción.

#### Qué es la criticidad

  * Se refiere a qué tan grave es el impacto de una interrupción en un proceso de la organización, considerando el tiempo de interrupción y la gravedad de las consecuencias en las categorías evaluadas (financiero, reputacional, legal y operacional, entre otras).



#### Valoración en la matriz detallada

Se evalúa cada proceso por categoría e intervalo. Bajo, Medio, Alto y Crítico corresponden respectivamente a 1, 2, 3 y 4. La suma por intervalo muestra cómo crecen las consecuencias a través del tiempo.

#### Cálculo de la criticidad total

**Ejemplo de cuatro categorías** C = 2 + 3 + 1 + 3 = 9

Con cuatro categorías, nueve puntos corresponden a nivel Medio. La cifra se obtiene para un intervalo concreto y luego se compara con los otros intervalos.

#### Matriz detallada: categorías y tiempo

El eje vertical contiene las categorías de impacto y el horizontal los intervalos de interrupción. Los intervalos se establecen según naturaleza del negocio, procesos, incidentes anteriores y entrevistas a sus responsables; no son universales.

Evolución del impactoCategoría| 0–4 h| 4–24 h| 1–3 días| Más de 3 días  
---|---|---|---|---  
Operacional| Medio (2)| Alto (3)| Crítico (4)| Crítico (4)  
Financiero| Bajo (1)| Medio (2)| Alto (3)| Crítico (4)  
Legal/regulatorio| Bajo (1)| Medio (2)| Alto (3)| Crítico (4)  
Reputacional| Bajo (1)| Medio (2)| Alto (3)| Crítico (4)  
Total| 5| 9| 13| 16  
Nivel| Bajo| Medio| Crítico| Crítico  
  
#### Cómo se definen los intervalos del BIA

  * **Naturaleza del negocio.** E-commerce puede requerir análisis por horas; una universidad puede necesitar otros intervalos según el servicio y momento académico.
  * **Tipo de proceso.** Las actividades operativas esenciales suelen necesitar ventanas más cortas; otros procesos admiten plazos mayores.
  * **Experiencia.** Analizar incidentes anteriores y tiempos reales de recuperación.
  * **Responsables.** Entrevistar a dueños de procesos sobre cuándo las consecuencias dejan de ser tolerables.



Los rangos 0–4 h, 4–24 h y 1–3 días son referencias del ejemplo. La rapidez de los impactos del negocio determina los intervalos.

#### Utilidad de la matriz detallada

¿Para qué sirve esta matriz?

  * Para visualizar rápidamente qué procesos son más urgentes de recuperar.
  * Para definir prioridades en el plan de continuidad.
  * Para asignar recursos según la importancia del proceso.
  * Definición de MTPD y RTO más realistas.



#### Cómo usar la matriz detallada

#### Aplicación de la valoración

  1. **Valorar** Asignar un nivel a cada categoría en cada intervalo.
  2. **Convertir** Usar los valores 1 a 4 definidos.
  3. **Sumar** Obtener la criticidad total por intervalo.
  4. **Clasificar** Aplicar la escala según el número de categorías.
  5. **Comparar** Observar cómo evoluciona la criticidad y priorizar la recuperación.



#### Ejemplo de cinco categorías

#### Plataforma web: criticidad a las 0–4 horas

##### Enunciado

Operacional crítico (4), financiero alto (3), legal bajo (1), reputacional alto (3) y salud/seguridad bajo (1).

##### Resolución

**Criticidad total** 4 + 3 + 1 + 3 + 1 = 12

Con cinco categorías, 12 pertenece a 11–13: criticidad **Alta**. La dimensión operacional por sí sola es Crítica; el total se interpreta mediante el método acumulado definido.

#### Ventajas del análisis multidimensional

  * Permite un análisis multidimensional y más completo.
  * Ayuda a justificar prioridades frente a la alta dirección (no se basa solo en dinero).
  * Facilita la definición de métricas de recuperación, especialmente MTPD/MTD y RTO.



#### Caso: Soluciones SAC

Soluciones SAC vende productos mediante una plataforma web y una aplicación móvil. Sus ventas, pagos, inventarios, despachos, atención y facturación dependen de procesos tecnológicos y de negocio. El BIA permite comparar las consecuencias de su interrupción y priorizar la recuperación.

#### Procesos incluidos en el análisis

Operación de Soluciones SACProceso| Función  
---|---  
Plataforma web| Consultar productos y realizar compras.  
Pasarela de pagos| Procesar y confirmar pagos.  
Inventarios| Controlar stock y su actualización.  
Logística y despacho| Preparar y entregar pedidos.  
Atención al cliente| Resolver consultas, reclamos e incidencias.  
Facturación| Emitir comprobantes y controlar obligaciones asociadas.  
  
#### Enunciado: construir la matriz general

Asignar un nivel de impacto a cada categoría, registrar el valor de 1 a 4, sumar la criticidad de cada proceso, aplicar la escala de cuatro categorías y comparar prioridades. Después se profundiza en los procesos seleccionados mediante la matriz por intervalos.

#### Gestión de la plataforma web: análisis resuelto

Consecuencias por categoríaCategoría| Nivel y valor| Justificación  
---|---|---  
Operacional| Crítico (4)| Sin la plataforma los clientes no pueden comprar; se detiene la operación principal.  
Financiero| Alto (3)| Se pierden ventas e ingresos durante la interrupción.  
Legal/regulatorio| Medio (2)| Puede haber incumplimientos contractuales o del servicio, sin implicar necesariamente una consecuencia legal severa inmediata.  
Reputacional| Alto (3)| La indisponibilidad afecta la confianza de los clientes.  
  
**Criticidad total** 4 + 3 + 2 + 3 = 12

Nivel de criticidad: **Alto**.

#### Pasarela de pagos: análisis resuelto

Consecuencias por categoríaCategoría| Nivel y valor| Justificación  
---|---|---  
Operacional| Crítico (4)| Los clientes no completan compras; se interrumpe el flujo de ingresos.  
Financiero| Crítico (4)| Se pierden ventas y pueden generarse costos por devoluciones o regularizaciones.  
Legal/regulatorio| Alto (3)| Errores de pago pueden generar reclamos, sanciones o auditorías.  
Reputacional| Alto (3)| Los errores de cobro y fallos frecuentes deterioran la confianza.  
  
**Criticidad total** 4 + 4 + 3 + 3 = 14

Nivel de criticidad: **Crítico**.

#### Logística y envíos: análisis resuelto

Consecuencias por categoríaCategoría| Nivel y valor| Justificación  
---|---|---  
Operacional| Alto (3)| Se retrasa o impide la entrega y se incumple la promesa de servicio.  
Financiero| Alto (3)| Aumentan costos por reenvíos, devoluciones o indemnizaciones.  
Legal/regulatorio| Medio (2)| El incumplimiento de plazos puede generar denuncias de consumidores.  
Reputacional| Alto (3)| Entregas tardías o fallidas dañan la experiencia del cliente.  
  
**Criticidad total** 3 + 3 + 2 + 3 = 11

Nivel de criticidad: **Alto**.

#### Atención al cliente: análisis resuelto

Consecuencias por categoríaCategoría| Nivel y valor| Justificación  
---|---|---  
Operacional| Medio (2)| Se acumulan incidencias y reclamos sin resolver.  
Financiero| Medio (2)| Puede haber pérdida de ventas futuras, devoluciones y mayor costo de gestionar quejas.  
Legal/regulatorio| Medio (2)| La falta de atención dentro de plazos establecidos puede generar sanciones.  
Reputacional| Alto (3)| Una respuesta lenta perjudica imagen y credibilidad.  
  
**Criticidad total** 2 + 2 + 2 + 3 = 9

Nivel de criticidad: **Medio**.

#### Gestión de inventarios: análisis resuelto

Consecuencias por categoríaCategoría| Nivel y valor| Justificación  
---|---|---  
Operacional| Alto (3)| Se venden productos sin stock, con errores y reembolsos.  
Financiero| Medio (2)| Sobrestock y desabastecimiento afectan márgenes y oportunidades.  
Legal/regulatorio| Medio (2)| El inventario desactualizado puede causar incumplimientos y problemas con las condiciones de oferta.  
Reputacional| Alto (3)| La cancelación de compras por falta de stock deteriora confianza.  
  
**Criticidad total** 3 + 2 + 2 + 3 = 10

Nivel de criticidad: **Alto**.

#### Facturación y contabilidad: análisis resuelto

Consecuencias por categoríaCategoría| Nivel y valor| Justificación  
---|---|---  
Operacional| Medio (2)| Se afecta emisión de comprobantes, cierre y control financiero, aunque la venta no se detenga de inmediato.  
Financiero| Alto (3)| Se retrasan cobranzas, pagos y conciliaciones.  
Legal/regulatorio| Crítico (4)| Errores en comprobantes u obligaciones tributarias pueden producir incumplimientos y sanciones.  
Reputacional| Medio (2)| Clientes y proveedores pueden desconfiar de la formalidad del negocio.  
  
**Criticidad total** 2 + 3 + 4 + 2 = 11

Nivel de criticidad: **Alto**.

#### Matriz general resuelta: Soluciones SAC

Comparación y prioridadesProceso| O| F| L| R| Total| Nivel  
---|---|---|---|---|---|---  
Plataforma web| 4| 3| 2| 3| 12| Alto  
Pasarela de pagos| 4| 4| 3| 3| 14| Crítico  
Inventarios| 3| 2| 2| 3| 10| Alto  
Logística y envíos| 3| 3| 2| 3| 11| Alto  
Atención al cliente| 2| 2| 2| 3| 9| Medio  
Facturación y contabilidad| 2| 3| 4| 2| 11| Alto  
  
O: operacional. F: financiero. L: legal/regulatorio. R: reputacional.

  * **Prioridad 1.** Pasarela de pagos: mayor total, 14, y efecto directo sobre transacciones e ingresos.
  * **Prioridad 2.** Plataforma web: 12 y efecto directo sobre el canal principal de operación.
  * **Siguientes prioridades.** Logística y facturación, con 11; inventarios, con 10; atención al cliente, con 9. Se mantienen sus dependencias y consecuencias en el análisis.



#### Matriz detallada: plataforma web

Impacto por intervaloCategoría| 0–4 h| 4–24 h| 1–3 días| Más de 3 días  
---|---|---|---|---  
Operacional| 4| 4| 4| 4  
Financiero| 3| 4| 4| 4  
Legal/regulatorio| 1| 2| 3| 4  
Reputacional| 2| 3| 4| 4  
Total| 10| 13| 15| 16  
Nivel| Alto| Crítico| Crítico| Crítico  
  
En el primer intervalo: 4 + 3 + 1 + 2 = 10, nivel Alto. La criticidad llega a 13, nivel Crítico, en el intervalo de 4 a 24 horas. Esta evaluación temporal analiza momentos concretos; se distingue de la matriz general de selección de procesos.

#### Matriz detallada: pasarela de pagos

Impacto por intervaloCategoría| 0–4 h| 4–24 h| 1–3 días| Más de 3 días  
---|---|---|---|---  
Operacional| 4| 4| 4| 4  
Financiero| 4| 4| 4| 4  
Legal/regulatorio| 2| 3| 4| 4  
Reputacional| 3| 4| 4| 4  
Total| 13| 15| 16| 16  
Nivel| Crítico| Crítico| Crítico| Crítico  
  
**Primer intervalo** 4 + 4 + 2 + 3 = 13

La pasarela es Crítica desde el primer intervalo, mientras la plataforma comienza en Alto y pasa a Crítico después. La rapidez con la que crecen los impactos ayuda a diferenciar la urgencia de recuperación.

#### Fase 4: establecer los requerimientos de recuperación

#### Del análisis a los objetivos

  1. **MTPD** Identificar cuándo los impactos se vuelven inaceptables.
  2. **RTO** Definir el tiempo objetivo para reanudar al nivel acordado.
  3. **WRT** Estimar el tiempo adicional para completar pendientes y estabilizar.
  4. **RPO** Definir la máxima pérdida de datos tolerable en tiempo.



#### Cómo se definen los requerimientos

Se combinan los impactos por categoría y su evolución con los criterios de tolerancia del negocio. La matriz orienta el análisis; los valores finales necesitan determinar cuándo son inaceptables las consecuencias y cuánta información puede perderse.

#### Establecer el MTPD

Primero se observa cuándo una categoría alcanza el umbral que la organización define como inaceptable. El inicio del primer intervalo con ese umbral sirve como referencia para profundizar y establecer el límite máximo.

#### Umbral crítico en 4–24 horas

##### Enunciado

La organización considera Crítico como impacto inaceptable. En 0–4 h, los impactos operacional y reputacional son Altos y los financiero y legal, Medios; en 4–24 h, el operacional ya es Crítico.

##### Resolución

Se identifica el inicio del intervalo crítico en las cuatro horas. Por ello, el MTPD se establece antes de entrar en ese intervalo o, como límite de referencia, **MTPD ≤ 4 h**. La decisión usa la tolerancia definida; no se deduce una hora exacta solo con un intervalo amplio.

#### Establecer el RTO

Se observa cuándo aparecen consecuencias significativas, valoradas como Altas en este ejemplo. El objetivo debe permitir recuperar antes de que se intensifiquen, y dejar espacio para completar el trabajo dentro del MTPD.

  * **Alto aparece después del primer intervalo.** Si comienza en 4–24 h, la referencia es RTO < 4 h.
  * **Alto aparece en 0–4 h.** Se profundiza dentro del intervalo para localizar el momento. Si Alto se alcanza a las dos horas, puede establecerse un RTO de una hora.
  * **Alto y Crítico están en el primer intervalo.** Si Alto ocurre aproximadamente a 1 h y Crítico a 3 h, se requiere RTO < 1 h y MTPD de 3 h, ajustando el WRT.



**Relación temporal** RTO + WRT ≤ MTPD

El RTO no se calcula como un porcentaje fijo del MTPD. Se establece con el análisis de impactos y las necesidades del negocio.

#### Ejemplo guiado: gestión de pedidos

Consecuencias a través del tiempoCategoría| 0–4 h| 4–24 h| 1–3 días| Más de 3 días  
---|---|---|---|---  
Operacional| Bajo: se absorbe demanda pendiente.| Alto: retrasos de preparación y despacho.| Crítico: no se cumplen pedidos.| Crítico: colapso de la operación.  
Financiero| Bajo: costos sin variación significativa.| Alto: penalidades y sobrecostos.| Crítico: devoluciones y cancelaciones masivas.| Crítico: deterioro severo de caja y rentabilidad.  
Reputacional| Bajo: clientes informados.| Alto: quejas y menor satisfacción.| Crítico: pérdida de confianza y daño público.| Crítico: pérdida significativa de clientes.  
Legal| Bajo: cumplimiento sin afectación.| Medio: riesgo contractual.| Alto: reclamos formales y posibles sanciones.| Crítico: demandas, multas y sanciones.  
  
Con Alto como significativo y Crítico como inaceptable, el análisis sitúa la recuperación antes de 4 h y el límite tolerable antes de entrar en 1–3 días, profundizando los tiempos con el responsable del proceso.

#### Estimar el WRT

Identificar pendientes tras recuperar el proceso, estimar el tiempo para procesarlos y conciliar información, y considerar personas, recursos, procedimientos y experiencia histórica.

#### Pendientes de gestión de pedidos

##### Enunciado

El servicio se recupera con RTO de dos horas. Procesar la cola requiere 30 minutos; verificar y conciliar información pendiente, 20 minutos; ajustes y normalización, 10 minutos.

##### Resolución

**Tiempo de trabajo adicional** WRT = 30 + 20 + 10 = 60 min = 1 h

La recuperación y la estabilización requieren 2 h + 1 h = 3 h. Este total debe quedar dentro del MTPD. La validación indispensable para poner el servicio en uso seguro debe completarse antes de habilitarlo.

#### Determinar el RPO

#### Análisis de pérdida tolerable

  1. **Datos** Identificar pedidos, inventarios, pagos y otros datos críticos.
  2. **Cambios** Determinar la frecuencia de registro o actualización.
  3. **Consecuencias** Analizar reprocesos, errores, pérdidas y efectos sobre clientes.
  4. **Tolerancia** Definir cuánto tiempo de información puede perder el negocio.
  5. **Objetivo** Establecer el RPO igual o menor a esa pérdida tolerable.



La necesidad del negocio determina el RPO. Después se evalúan respaldos y otras soluciones para cumplirlo; la frecuencia actual de los backups no decide por sí misma la tolerancia.

#### Ejemplos de RPO

Frecuencia y toleranciaProceso| Actualización| Consecuencia de la pérdida| RPO  
---|---|---|---  
Plataforma web| Cada minuto.| Reprocesos, mala experiencia y ventas perdidas.| 5 min  
Pasarela de pagos| Cada minuto.| Inconsistencias, reclamos y pérdidas económicas.| 1 min  
Inventarios| Cada 15 minutos.| Sobreventa, errores de stock y reprocesos.| 15 min  
Reportes gerenciales| Cada 4 horas.| Decisiones con información desactualizada, sin detener lo crítico.| 4 h  
  
#### Resultado de la fase de requerimientos

El BIA deja establecidos MTPD, RTO, WRT y RPO para los procesos priorizados. Estos requisitos sirven de base para seleccionar estrategias y determinar capacidades de continuidad y recuperación.

#### Preguntas de repaso resueltas

#### ¿Por qué no basta llamar crítico a un proceso?

Todavía debe conocerse cómo evoluciona el impacto, cuándo resulta inaceptable, a qué nivel debe reanudarse, cuántos datos pueden perderse y qué recursos y dependencias necesita. De allí se definen MTPD, RTO, WRT y RPO.

#### Conclusiones

  * La criticidad de un proceso no depende únicamente de su importancia, sino de cómo evolucionan los impactos de su interrupción a través del tiempo.
  * La Matriz de Criticidad Detallada permite analizar esa evolución y proporciona información para establecer los requerimientos de recuperación.
  * El MTPD, RTO, WRT y RPO establecen los requerimientos de recuperación que posteriormente orientarán la definición de las estrategias de continuidad.


