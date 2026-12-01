◷

## Semana 4 · S7. BIA: impactos y métricas de recuperación

  1. Análisis de impacto al negocio: BIA
  2. Objetivos principales del BIA
  3. Tipos de impacto al negocio
  4. Métricas de recuperación
  5. Actividad en clase



### 01Análisis de impacto al negocio: BIA

#### ¿qué es el bia?

  * El Análisis de Impacto al Negocio (BIA) es un proceso fundamental dentro de la Gestión de la Continuidad del Negocio.
  * Su propósito es identificar los procesos y funciones del negocio y evaluar las consecuencias que tendría su interrupción ante diferentes eventos disruptivos.
  * El BIA permite a la organización identificar qué procesos requieren mayor prioridad, analizar cuánto tiempo puede tolerarse su interrupción antes de generar consecuencias inaceptables y determinar los recursos necesarios para su continuidad y recuperación.



### 02Objetivos principales del BIA

Qué debe producir el análisisObjetivo| Aplicación  
---|---  
Identificar procesos y prioridad| Reconocer qué es esencial para operar. En un hospital, los sistemas médicos pueden ser más críticos que la cafetería.  
Evaluar impactos| Analizar efectos financieros, operativos, legales, reputacionales y sobre personas.  
Priorizar recuperación| Establecer qué recuperar primero y requisitos como RTO y MTPD.  
Identificar recursos| Determinar personas, tecnología, instalaciones y otros recursos necesarios.  
Fundamentar planes| Diseñar continuidad y recuperación sobre necesidades analizadas, no suposiciones.  
  
### 03Tipos de impacto al negocio

#### ¿qué es un impacto al negocio?

Es cualquier efecto negativo que sufre una organización cuando uno o varios de sus procesos, servicios o recursos se interrumpen total o parcialmente debido a una situación no planificada (evento disruptivo).

#### Categorías de impacto

Efectos de una interrupciónCategoría| Consecuencias  
---|---  
Financiero| Pérdida de ingresos, costos adicionales, multas, sanciones y penalidades.  
Legal / regulatorio| Incumplimientos contractuales o de leyes, pérdida de licencias y demandas.  
Reputacional| Pérdida de confianza, quejas públicas y daño de imagen.  
Salud y seguridad| Peligro para empleados, clientes y usuarios.  
Operacional| Procesos detenidos, entregas retrasadas y acumulación de tareas.  
  
### 04Métricas de recuperación

#### RTO: objetivo de recuperación

El Recovery Time Objective es el tiempo objetivo para reanudar un proceso, producto o servicio después de la interrupción, al nivel de operación definido por el negocio.

Responde: **¿en cuánto tiempo necesitamos recuperarlo?** Un sistema de ventas con RTO de cuatro horas debe reanudarse dentro de ese plazo. Puede hacerlo con infraestructura alternativa y a un nivel previamente aceptado, sin haber vuelto todavía a toda su capacidad habitual.

#### RPO: pérdida máxima tolerable de datos

El Recovery Point Objective establece hasta qué punto en el tiempo deben recuperarse los datos. Expresa en tiempo la pérdida máxima tolerable de información; no mide cuánto demora la recuperación del servicio.

#### Determinar el punto recuperable

##### Enunciado

El incidente ocurre a las 12:00 y el RPO es una hora. ¿Hasta qué momento deben recuperarse los datos?

##### Resolución

**Punto más antiguo admisible** 12:00 − 1 h = 11:00

La organización necesita recuperar al menos la información hasta las 11:00. Perder datos anteriores a ese punto excedería el RPO.

#### WRT: completar trabajo y estabilizar

El Work Recovery Time es el tiempo adicional, después de reanudar al nivel objetivo, para procesar trabajo pendiente, conciliar operaciones y estabilizar el proceso. Las verificaciones indispensables para habilitar el servicio de forma segura pertenecen a la recuperación dentro del RTO.

#### Relación entre RTO, WRT y MTPD

##### Enunciado

Un sistema de ventas tiene RTO de dos horas, necesita una hora para completar pendientes y tiene MTPD de ocho horas.

##### Resolución

#### Línea de recuperación

  1. **0 h** Comienza la interrupción.
  2. **2 h** Servicio reanudado al nivel objetivo: RTO.
  3. **3 h** Pendientes atendidos y operación estabilizada: final del WRT.
  4. **8 h** Límite máximo tolerable: MTPD.



**Comprobación** RTO + WRT = 2 h + 1 h = 3 h ≤ 8 h

Queda un margen de cinco horas respecto del MTPD. El RTO es el objetivo de recuperación; el MTPD es el límite antes de consecuencias inaceptables. MTD se usa también para referirse al máximo tiempo tolerable de inactividad.

#### Consecuencias de superar el RTO

  * **Objetivo incumplido.** No se reanuda el proceso dentro del tiempo establecido.
  * **Impactos crecientes.** Pueden aumentar pérdidas operacionales, financieras, legales y reputacionales.
  * **Acumulación.** Crece el trabajo pendiente y la dificultad para estabilizar.
  * **Compromisos.** Pueden afectarse acuerdos con clientes, proveedores o reguladores.
  * **Presión.** Aumentan sobrecarga, estrés y riesgo de errores.



Superar el RTO no significa necesariamente haber alcanzado el MTPD; son umbrales diferentes.

#### Consecuencias de superar el MTPD

  * **Operación.** La falta de servicios esenciales alcanza una duración inaceptable.
  * **Finanzas.** Las pérdidas, penalidades, reclamos y costos de recuperación pueden comprometer la viabilidad.
  * **Cumplimiento.** Pueden producirse sanciones, demandas o pérdida de autorizaciones según las obligaciones aplicables.
  * **Reputación.** Se deteriora la confianza de clientes, proveedores y otras partes interesadas.
  * **Personas.** En sectores críticos puede ponerse en riesgo la salud, la seguridad o la vida.



La meta es recuperar y estabilizar antes de llegar al límite máximo tolerable definido por el negocio.

#### Ejemplos de requerimientos de recuperación

Requisitos definidos a partir del impactoProceso| Consecuencia| RTO| RPO| MTPD  
---|---|---|---|---  
Pedidos| Se impiden ventas y se afecta satisfacción.| 2 h| 30 min| 8 h  
Inventarios| Se desconoce stock; posibles quiebres y retrasos.| 4 h| 1 h| 12 h  
Reportes administrativos| Se retrasan informes y decisiones internas.| 8 h| 4 h| 24 h  
  
Son valores de los ejemplos. En cada proceso se determinan según impactos y tolerancia del negocio.

#### Ejemplo: empresa distribuidora de medicamentos

Una empresa que se dedica a la distribución de medicamentos a nivel nacional. Cuenta con una plataforma web de pedidos, centros de almacenamiento en Lima y Arequipa, y una red logística propia para entregas. También mantiene convenios con clínicas y hospitales para entregas urgentes.

##### Escenario de interrupción

Un corte de energía daña el servidor central de datos y deja fuera de línea el sistema de pedidos y control de inventario durante 10 horas.

#### Distribución de medicamentos: análisis resuelto

Interrupción de diez horasProceso| Consecuencias| Impactos  
---|---|---  
Pedidos| No se procesan compras; se pierden ventas, se generan reclamos y disminuye la confianza.| Operacional, financiero y reputacional.  
Inventarios| No se conoce stock; errores en preparación, productos vencidos o equivocados y posibles incumplimientos.| Operacional, legal y salud/seguridad.  
Envíos urgentes| Se retrasan medicamentos y puede comprometerse el tratamiento de pacientes.| Operacional, salud/seguridad y reputacional.  
Call center| No puede consultar datos ni atender consultas; aumentan quejas.| Operacional y reputacional.  
Facturación| No se emiten comprobantes y se retrasan obligaciones; posibles sanciones.| Operacional, financiero y legal.  
  
Un proceso puede generar varios impactos simultáneamente. Identificar categorías todavía no determina su severidad.

### 05Actividad en clase

#### Control migratorio: impactos sobre el aeropuerto

##### Enunciado

A las 07:00, en hora punta, falla nacionalmente el sistema de Migraciones en el aeropuerto Jorge Chávez. El software es del Estado y no de LAP. No se pueden escanear pasaportes, verificar antecedentes ni validar alertas; las E-Gates quedan inoperativas. Aunque las instalaciones de LAP funcionan, los pasajeros no acceden a embarque. En menos de 30 minutos la cola llega desde el segundo piso a la puerta principal; los aviones están listos, pero los pasajeros no llegan. La actividad pide identificar al menos tres procesos afectados, priorizarlos y comparar impactos a los 30 minutos, cuatro horas y doce horas.

##### Resolución

1\. Procesos e impactosProceso| Consecuencia| Categoría y justificación  
---|---|---  
Control migratorio| No se valida el ingreso o salida de pasajeros.| Operacional y legal/regulatorio: se bloquea un control obligatorio y no corresponde omitirlo.  
Embarque y salida de vuelos| Pasajeros retenidos y vuelos demorados.| Operacional y financiero: no se completa el flujo de pasajeros y aumentan costos por demoras.  
Gestión de flujo y seguridad en terminal| Acumulación de personas y bloqueo físico.| Operacional y salud/seguridad: congestión y necesidad de mantener circulaciones seguras.  
Atención e información al pasajero| Incertidumbre, reclamos y desorden.| Reputacional y operacional: pérdida de confianza y sobrecarga de atención.  
  
#### 2\. Prioridad de recuperación

Debe restablecerse la capacidad de control migratorio, porque bloquea directamente el embarque y genera efectos en cadena. LAP debe coordinar con Migraciones y aerolíneas; en paralelo, proteger la seguridad, organizar flujos e informar. No puede reparar ni sustituir unilateralmente el sistema estatal.

3\. Evolución temporalDuración| Aumento de consecuencias  
---|---  
30 min| Colas, primeras demoras y necesidad inmediata de ordenar y comunicar.  
4 h| Acumulación de vuelos y pasajeros, mayores costos y presión sobre personal y espacios.  
12 h| Interrupción sostenida, mayores incumplimientos y efectos financieros, reputacionales y de seguridad.  
  
La prioridad se justifica por consecuencias y dependencias. No se asigna un RTO numérico sin analizar tolerancia y obligaciones.

#### Hospital ante un apagón de 24 horas

##### Enunciado

Un hospital privado pierde energía durante 24 horas. Sus generadores solo sostienen iluminación y soporte vital básico. Identificar dos funciones prioritarias y consecuencias de su interrupción.

##### Resolución

#### Atención crítica y soporte vital

Debe mantenerse la asistencia a pacientes cuya vida depende de equipos y personal especializado. La interrupción puede generar daño grave o muerte; salud y seguridad son prioritarias.

#### Acceso a información clínica y coordinación de la atención

Historias clínicas, medicación y coordinación permiten decidir y tratar de forma segura. Sin ellos aumentan errores y retrasos; deben prepararse alternativas compatibles con los recursos disponibles.

#### Preguntas de repaso resueltas

#### ¿Por qué hacer el BIA antes de definir estrategias?

Porque identifica consecuencias, prioridades, tolerancia y recursos. Sin esa base, la solución puede recuperar algo que no es prioritario o ser incapaz de cumplir la necesidad del negocio.

#### Conclusiones

del negocio, proporcionando información para establecer prioridades de continuidad y recuperación.

  * Una interrupción puede generar diferentes tipos de impacto simultáneamente, como operacional, financiero, legal/regulatorio, reputacional y de salud y seguridad.
  * RTO, RPO, WRT y MTPD representan requerimientos diferentes de recuperación: el RTO establece el tiempo objetivo para recuperar; el RPO, la pérdida tolerable de datos expresada en tiempo; el WRT, el tiempo adicional para completar y estabilizar la operación; y el MTPD, el límite máximo tolerable de interrupción.
  * Los impactos no permanecen necesariamente constantes durante una interrupción; pueden aumentar conforme transcurre el tiempo. Por ello, analizar su evolución permite posteriormente evaluar la criticidad y fundamentar mejor las prioridades de recuperación.


