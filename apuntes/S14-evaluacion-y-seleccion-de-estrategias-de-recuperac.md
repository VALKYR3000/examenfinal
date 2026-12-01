≋

## Semana 7 · S14. Evaluación y selección de estrategias de recuperación

  1. Retroalimentación
  2. Criterios para seleccionar estrategias de recuperación
  3. Evaluación y justificación de alternativas
  4. Aplicación práctica



### 01Retroalimentación

#### Necesidades del negocio: aportes del BIA

El BIA identifica actividades prioritarias, impactos, dependencias y requisitos de recuperación: MTPD, RTO, WRT y RPO. El WRT expresa el tiempo para completar trabajo pendiente y estabilizar después de reanudar al nivel objetivo. Sus resultados orientan la selección de estrategias.

#### Escenarios de interrupción: aportes del análisis de riesgos

Identifica amenazas, vulnerabilidades, probabilidad, impacto y nivel de riesgo sobre los procesos y recursos críticos. Estos escenarios complementan los requisitos del BIA y ayudan a elegir estrategias apropiadas.

### 02Criterios para seleccionar estrategias de recuperación

#### Selección según necesidades y capacidades

Se parte de BIA, escenarios de riesgo y realidad de la organización. Se comparan requisitos, capacidad actual, brechas, recursos, viabilidad técnica y operativa y costo-beneficio. La estrategia puede requerir adquirir o desarrollar recursos adicionales; no se limita a lo disponible hoy.

#### Ejemplo integrador: campaña de e-commerce

##### Enunciado y datos

Plataforma web de ventas; alta demanda en campañas como Black Friday; genera el mayor porcentaje de ingresos. RTO = 2 h; RPO = 15 min; MTPD = 8 h. Recursos: servidores, base de datos y equipo TI. Amenaza: sobrecarga por aumento de tráfico. Vulnerabilidad: infraestructura sin escalabilidad suficiente. Probabilidad alta en campañas, impacto alto y riesgo alto, según la clasificación cualitativa del caso.

##### Resolución

**Solución ordenada:**

  * **Necesidad:** reanudar ventas en ≤ 2 h, perder ≤ 15 min de datos y evitar prolongar la interrupción hasta 8 h.
  * **Causa a atender:** capacidad insuficiente ante demanda; aumentar y distribuir capacidad puede reducir la probabilidad de interrupción, además de preparar recuperación.
  * **Estrategia del caso:** alta disponibilidad en nube con escalabilidad automática + replicación de base de datos a sitio alterno + soporte de emergencia 24/7 + pruebas periódicas de conmutación.
  * **Validación:** probar carga esperada, capacidad de escalado, conmutación, tiempo del servicio completo y punto de datos recuperado; verificar atención del proveedor y personal disponible.



**Esquema:** interrupción → objetivo a 2 h → margen de 6 h → límite MTPD a 8 h. Ese margen no autoriza planear la recuperación para la hora 8: la estrategia debe cumplir el RTO de 2 h.

**Límite:** no hay costos ni mediciones de desempeño. El ejemplo describe una selección adecuada; su cumplimiento real requiere prueba. “Alta” no equivale a una probabilidad numérica para calcular una pérdida esperada.

#### Proceso para seleccionar y justificar

#### Comparación de alternativas

  1. **Identificar** Plantear opciones que respondan a la necesidad.
  2. **Evaluar** Aplicar criterios objetivos.
  3. **Comparar** Contrastar ventajas y limitaciones.
  4. **Seleccionar** Elegir una alternativa viable y adecuada.
  5. **Justificar** Sustentar cumplimiento de requisitos y conveniencia para el negocio.



#### Criterios para comparar alternativas

Evaluación de la estrategiaCriterio| Qué debe verificarse  
---|---  
Requisitos| Que permita cumplir RTO, RPO y demás necesidades del proceso.  
Capacidad y recursos| Personas, tecnología, instalaciones, terceros y brechas que deban adquirirse, contratarse o desarrollarse.  
Viabilidad técnica| Disponibilidad de tecnología, compatibilidad, integración, complejidad y tiempo de despliegue.  
Viabilidad operativa| Personal capacitado, procesos, soporte, mantenimiento, dependencias externas y sostenibilidad.  
Costo-beneficio| Inversión, operación, mantenimiento, personas y capacitación frente a pérdidas e impactos evitados.  
  
#### Viabilidad técnica y operativa

#### ¿Está disponible la tecnología?

Verificar si existe o puede adquirirse o contratarse; analizar hardware, software, integración y tiempo de implementación.

#### ¿Hay capacidad para implementarla y operarla?

Confirmar conocimientos del personal o posibilidad de formar o contratar, así como procedimientos, soporte, mantenimiento y costos sostenibles.

#### ¿Pueden sostenerse las dependencias?

Evaluar proveedores, servicios en nube y acuerdos necesarios. La falta actual de un recurso requiere analizar cómo cerrar la brecha; no implica descartar automáticamente la alternativa.

#### Relación costo-beneficio

  * **Costos.** Inversión inicial en equipos, software, licencias y servicios; operación y mantenimiento; personal y capacitación.
  * **Beneficios.** Menores pérdidas, inactividad y daño reputacional; cumplimiento de requisitos contractuales y legales; resiliencia.
  * **Decisión.** Comparar costo total y efectos evitados, verificar justificación y sostenibilidad. La opción más barata o costosa no garantiza la mejor recuperación.



**Modelo anual con probabilidad** Pérdida esperada = pérdida por hora × horas de interrupción × probabilidad anual

**Costo y ahorro anual** Costo total = pérdida residual esperada + costo anual de la estrategia  
Ahorro = pérdida esperada sin estrategia − costo total con estrategia

### 03Evaluación y justificación de alternativas

#### Ejemplo costo-beneficio de un solo evento

##### Enunciado y datos

e-commerce; pérdida de $2.000/h; interrupción sin estrategia = 24 h; con alternativa = 6 h; costo de implementación = $10.000. Se considera un solo evento, sin probabilidad anual.

##### Resolución

Paso| Operación| Resultado  
---|---|---  
1\. Pérdida sin estrategia| 24 × $2.000| $48.000  
2\. Pérdida con alternativa| 6 × $2.000| $12.000  
3\. Costo total con alternativa| $12.000 + $10.000| $22.000  
4\. Beneficio neto del escenario| $48.000 − $22.000| $26.000  
  
**Interpretación.** Se evitan 18 h de interrupción, equivalentes a $36.000 de pérdida; después de pagar la inversión de $10.000, el beneficio neto es $26.000 para este escenario. El ejemplo justifica económicamente la inversión ante ese evento; no demuestra por sí mismo ahorro anual ni cumplimiento de RTO/RPO, que no se indican.

#### Mismo caso con probabilidad anual del 10 %

##### Enunciado y datos

$2.000/h; p anual = 10 % = 0,10; interrupción 24 h sin estrategia y 6 h con alternativa; costo anual de estrategia = $10.000. Los $10.000 se consideran como costo anual de la estrategia.

##### Resolución

Paso| Operación| Resultado anual  
---|---|---  
1\. Pérdida esperada sin estrategia| $2.000 × 24 × 0,10| $4.800  
2\. Pérdida residual esperada| $2.000 × 6 × 0,10| $1.200  
3\. Costo total de alternativa| $1.200 + $10.000| $11.200  
4\. Ahorro esperado| $4.800 − $11.200| −$6.400  
  
**Interpretación.** La reducción esperada de pérdidas es $3.600/año y cuesta $10.000/año; por tanto, añade $6.400/año de costo monetario esperado. El resultado no contradice : una considera un solo evento sin ponderar probabilidad, mientras la otra incorpora la probabilidad anual de que ocurra.

**Decisión.** Desde este único criterio monetario no hay ahorro esperado. Se deben evaluar RTO/RPO, impactos graves, contratos, obligaciones y viabilidad. No se descarta automáticamente si resulta necesaria para satisfacer requisitos críticos.

#### Caso completo: Soluciones SAC, tienda de productos electrónicos

##### Enunciado y datos

Plataforma de ventas online; pérdida indicada = $3.000/h; probabilidad anual de interrupción importante = 50 % = 0,50. Tiempos por evento: manual 48 h; cold 24 h; warm 6 h; hot 1 h. Costos anuales: manual $0; cold $4.000; warm $12.000; hot $45.000.

##### Resolución

**Paso 1. Pérdidas esperadas:**

  * Manual: $3.000 × 48 × 0,50 = **$72.000/año**.
  * Cold: $3.000 × 24 × 0,50 = **$36.000/año**.
  * Warm: $3.000 × 6 × 0,50 = **$9.000/año**.
  * Hot: $3.000 × 1 × 0,50 = **$1.500/año**.



**Paso 2. Comparación económica completa:**

Alternativa| Pérdida residual anual| Costo estrategia anual| Costo total anual| Ahorro frente a manual  
---|---|---|---|---  
Manual, sin estrategia| $72.000| $0| $72.000| $0, referencia  
Cold site| $36.000| $4.000| $40.000| $32.000  
Warm site| $9.000| $12.000| $21.000| $51.000  
Hot site| $1.500| $45.000| $46.500| $25.500  
  
**Solo en términos económicos:** warm tiene el menor costo total y el mayor ahorro esperado. Hot reduce más la interrupción, pero su costo total es mayor que el de warm.

**Paso 3. Incorporar requisito del negocio — y :** RTO = 4 h.

Criterio original| Cold| Warm| Hot  
---|---|---|---  
Recuperación estimada| 24 h| 6 h| 1 h  
¿Cumple RTO 4 h?| No; exceso 20 h| No; exceso 2 h| Sí; margen 3 h  
Recursos requeridos| Menores| Intermedios| Altos  
Viabilidad técnica/operativa| Alta| Alta| Requiere mayores capacidades  
Costo anual| $4.000| $12.000| $45.000  
Ahorro anual| $32.000| $51.000| $25.500  
  
**Paso 4. Selección justificada.** La empresa cuenta con presupuesto y capacidad para contratar hot site, mediante un proveedor externo/servicios en nube. Se selecciona **hot site** : es la única de las opciones dadas que satisface el RTO de 4 h, es viable con la contratación planteada y aún produce $25.500 de ahorro esperado frente a manual. Warm no se selecciona por su mayor ahorro, porque recupera 2 h tarde respecto del objetivo.

**¿Qué pasa si no hay presupuesto?** Si no puede obtenerse ni financiarse la capacidad hot, se debe evaluar mejorar warm o una solución híbrida para cerrar su brecha de 2 h. No se cambia RTO de 4 h a 6 h solo para justificar presupuesto insuficiente. Cualquier cambio formal del requisito debe responder a una reevaluación del negocio y su tolerancia, no a la etiqueta de la alternativa.

**Dato pendiente:** no se indica RPO para este caso. La selección demostrada satisface el RTO; se debe confirmar el RPO y los demás requisitos antes de declarar cumplimiento completo.

#### Costos de arquitectura tecnológica bancaria

Costos estimados y costos que deben presupuestarseCategoría| Descripción| Rango estimado| Costos asociados  
---|---|---|---  
Infraestructura física| Servidores, almacenamiento, redes y hardware.| $500 000–$2 000 000| Reparación y reemplazo; espacio, alquiler y climatización; consumo de energía.  
Licencias| Sistemas operativos, bases y seguridad.| $100 000–$500 000| Renovaciones, cambios de versión y auditorías de licencias.  
Plataformas cloud| Nube pública o privada.| $200 000–$1 000 000| Uso variable de cómputo y almacenamiento; falta de optimización.  
Desarrollo de software| Creación y personalización bancaria.| $300 000–$1 500 000| Integración, compatibilidad, pruebas, actualización y mantenimiento.  
Ciberseguridad| Herramientas y procesos de protección.| $150 000–$500 000| Formación continua, revisión de seguridad y respuesta a incidentes.  
Redes| Equipos, routers, switches y conectividad.| $100 000–$500 000| Actualización, mantenimiento y costos de caídas y reparación.  
Personal TI| Arquitectura, ingeniería, desarrollo y otras funciones.| $500 000–$3 000 000| Rotación, selección y formación de reemplazos; horas extra y contratación externa.  
Capacitación| Formación continua técnica y no técnica.| $50 000–$200 000| Tiempo de menor productividad y cursos especializados.  
Backup y DR| Protección de datos y continuidad.| $100 000–$500 000| Almacenamiento de grandes volúmenes y ejecución de pruebas.  
Consultoría y auditoría| Evaluación externa y planificación.| $50 000–$300 000| Auditorías periódicas y asesoría estratégica para implementación.  
Cumplimiento| Regulaciones bancarias y protección de datos.| $200 000–$1 000 000| Asesoría jurídica, políticas de privacidad y mantenimiento de protección de datos.  
Integración de legados| Conexión de infraestructura nueva y sistemas antiguos.| $100 000–$800 000| Adaptación, reestructuración y soporte a largo plazo.  
  
La comparación económica debe considerar la inversión y los costos de operación y mantenimiento. Los rangos son estimaciones del ejemplo y no cotizaciones de una alternativa concreta.

### 04Aplicación práctica

#### Probabilidad y frecuencia: dos ejemplos cortos

##### Enunciado y datos

**Ejemplo de lectura:** probabilidad anual 5 % significa posibilidad de ocurrencia en el año; 4 eventos/año expresa cuántas interrupciones se esperan. Una probabilidad no permite inferir por sí sola la cantidad media de múltiples incidentes; si estos pueden repetirse se necesita frecuencia. No hay pérdidas por hora ni duración en esta página, por lo que no corresponde inventar una pérdida monetaria.

##### Resolución

Caso| Dato del caso| Cómo utilizarlo  
---|---|---  
Incendio de centro de datos| Probabilidad anual 5 % = 0,05| Multiplicar pérdida por evento por 0,05 en el modelo de evento anual usado en la sesión  
Fallas de Internet en call center| Frecuencia 4 interrupciones/año| Multiplicar pérdida por incidente por 4; son cuatro eventos esperados, no 400 % de probabilidad  
  
#### Ejercicio 1 resuelto: servidor de pagos

##### Enunciado y datos

Plataforma de pagos con ingresos promedio/pérdida indicada de $2.000/h; frecuencia = 1 interrupción/año; sin estrategia, cada interrupción dura 24 h; replicación en nube reduce a 6 h; costo anual = $10.000. Calcular pérdidas sin/con estrategia, costo total, ahorro e interpretación.

##### Resolución

Dato| Valor  
---|---  
Pérdida por hora| $2.000/h  
Frecuencia esperada| 1 evento/año  
Tiempo sin estrategia| 24 h/evento  
Tiempo con replicación| 6 h/evento  
Costo anual de replicación| $10.000/año  
  
**1\. Pérdida anual sin estrategia:** $2.000/h × 24 h/evento × 1 evento/año = **$48.000/año**.

**2\. Pérdida anual con alternativa:** $2.000 × 6 × 1 = **$12.000/año**.

**3\. Costo total anual:** $12.000 + $10.000 = **$22.000/año**.

**4\. Ahorro anual esperado:** $48.000 − $22.000 = **$26.000/año**.

**5\. Interpretación.** La alternativa reduce 18 h/año esperadas de interrupción, evita $36.000/año de pérdidas y, después de su costo, ahorra $26.000/año. Es favorable económicamente. La frecuencia de 1/año no equivale a afirmar certeza de exactamente un incidente cada año: es el número esperado usado por el modelo. La selección final necesita RTO/RPO y pruebas; el caso no los especifica.

#### Ejercicio 2 resuelto: almacén logístico de baja probabilidad

##### Enunciado y datos

Sistema logístico; pérdida $5.000/h; probabilidad anual de incendio/desastre mayor = 5 % = 0,05; sin estrategia, interrupción 120 h; sitio alterno reduce a 24 h; costo anual $40.000. Calcular pérdidas, costo total, ahorro e interpretar si un resultado negativo obliga a descartar.

##### Resolución

**1\. Pérdida esperada anual sin estrategia:** $5.000 × 120 × 0,05 = **$30.000/año**.

**2\. Pérdida residual con sitio alterno:** $5.000 × 24 × 0,05 = **$6.000/año**.

**3\. Costo total anual:** $6.000 + $40.000 = **$46.000/año**.

**4\. Ahorro esperado:** $30.000 − $46.000 = **−$16.000/año**.

**5\. Interpretación y recomendación.** La estrategia reduce la pérdida esperada en $24.000/año, pero cuesta $40.000/año, por lo que añade $16.000/año de costo esperado. **No se descarta automáticamente.** Deben evaluarse criticidad, RTO/RPO, penalidades, requisitos legales/contractuales, efectos en cadena y capacidad de sobrevivir al desastre.

**Por qué la baja probabilidad no elimina el problema:** si el evento ocurre, la pérdida del escenario sin estrategia es $5.000 × 120 = $600.000; con sitio alterno es $5.000 × 24 = $120.000, antes del costo anual. Son montos por evento, distintos de $30.000 y $6.000 esperados anuales. Estos cálculos adicionales explican la diferencia entre impacto severo y promedio esperado; no sustituyen el análisis del RTO.

**Decisión posible.** Si el negocio puede tolerar la interrupción y no hay obligaciones adicionales, el criterio monetario invita a comparar opciones de menor costo. Si el sitio alterno es necesario para cumplir requisitos, se justifica por el conjunto de criterios y se busca una implementación viable. No hay RTO/RPO ni presupuesto declarados para elegir definitivamente.

#### Ejercicio 3 resuelto: call center con alta frecuencia

##### Enunciado y datos

Ingresos/pérdida promedio $500/h; históricamente 4 interrupciones de Internet al año; sin estrategia, 10 h por incidente; línea redundante reduce a 1 h; costo anual $2.000.

##### Resolución

**1\. Pérdida anual sin estrategia:** $500 × 10 × 4 = **$20.000/año**.

**2\. Pérdida anual con redundancia:** $500 × 1 × 4 = **$2.000/año**.

**3\. Costo total anual:** $2.000 + $2.000 = **$4.000/año**.

**4\. Ahorro anual:** $20.000 − $4.000 = **$16.000/año**.

**5\. Interpretación de la frecuencia.** Se evitan 9 h por incidente × 4 = 36 h/año esperadas. El beneficio bruto es 36 × $500 = $18.000/año; tras pagar $2.000 queda ahorro neto de $16.000. Al repetirse el incidente, la reducción por evento se acumula cuatro veces; eso fortalece la justificación económica de una línea cuyo costo anual se paga una sola vez.

**Recomendación.** Contratar y probar la redundancia si satisface los objetivos del servicio; confirmar rutas/proveedores sin punto común de falla y conmutación, capacidad y soporte. RTO/RPO no se indican; no se atribuyen al caso objetivos inventados.

#### Ejercicio 4 resuelto: consultoría y selección de alternativa

##### Enunciado y datos

Plataforma crítica de consultoría; ingresos/pérdida promedio $3.500/h; frecuencia ≈ 2 interrupciones/año; sin estrategia, 48 h por incidente; BIA establece RTO = 4 h. Alternativa A: backup remoto, $15.000/año, recuperación 12 h, recursos actuales, viabilidad alta, presupuesto disponible. Alternativa B: hot site, $100.000/año, recuperación 2 h, proveedor especializado, viabilidad alta mediante ese proveedor y presupuesto necesario disponible.

##### Resolución

**1\. Pérdida anual sin estrategia:** $3.500 × 48 × 2 = **$336.000/año**.

**2\. Cálculo de las dos alternativas:**

Cálculo| A. Backup remoto| B. Hot site  
---|---|---  
Pérdida anual residual| $3.500 × 12 × 2 = $84.000| $3.500 × 2 × 2 = $14.000  
Costo anual de estrategia| $15.000| $100.000  
Costo total anual| $84.000 + $15.000 = $99.000| $14.000 + $100.000 = $114.000  
Ahorro frente a no implementar| $336.000 − $99.000 = $237.000| $336.000 − $114.000 = $222.000  
  
**3\. Cumplimiento del RTO:** A tarda 12 h y **no cumple** 4 h: brecha de 8 h. B tarda 2 h y **sí cumple** , con 2 h de margen respecto del objetivo.

**4\. Comparación de todos los criterios solicitados:**

Criterio| A. Backup remoto| B. Hot site  
---|---|---  
RTO de 4 h| Incumple| Cumple  
Recursos/capacidades| Recursos actuales| Requiere proveedor especializado  
Viabilidad técnica/operativa| Alta| Alta mediante proveedor especializado  
Presupuesto| Disponible| Empresa dispone del necesario  
Costo-beneficio| Mayor ahorro: $237.000/año| Ahorro positivo: $222.000/año  
Costo total| Menor: $99.000/año| $114.000/año  
  
**5\. Selección justificada: B, hot site.** Es la única alternativa dada que recupera el proceso dentro del RTO, tiene viabilidad técnica/operativa mediante el proveedor y cuenta con presupuesto. Su ahorro anual sigue siendo positivo. A, aunque tiene mejor resultado monetario, mantiene la plataforma 8 h más allá del objetivo y no sirve como estrategia principal para el requisito planteado.

**Explicación del intercambio económico:** B cuesta en total $15.000/año más que A, a cambio de reducir la recuperación de 12 h a 2 h por incidente. Esto no equivale a pagar $100.000 adicionales: se comparan los costos totales, que ya incluyen pérdidas residuales y estrategias. Los datos no cuantifican penalidades u otros impactos por superar el RTO; no se inventan.

**Validación final pendiente:** acordar SLA, capacidad, seguridad, integración y pruebas de conmutación con proveedor; confirmar RPO, no proporcionado. Conservar backups puede ser complementario a hot site para proteger datos frente a corrupción, aunque no reemplaza la selección B requerida por este ejercicio.

#### Preguntas de repaso resueltas

#### ¿Cómo justificar la estrategia seleccionada?

Demostrar cumplimiento de requisitos, cierre viable de brechas, sostenibilidad técnica y operativa y relación costo-beneficio. El ahorro económico es un criterio junto con impactos, obligaciones y criticidad.

#### Conclusiones

  * Las estrategias de recuperación deben responder a las necesidades reales del negocio, considerando los procesos prioritarios y sus requisitos de recuperación, como RTO y RPO.
  * Antes de seleccionar una estrategia, se deben identificar, evaluar y comparar diferentes alternativas de recuperación.
  * La selección debe considerar en conjunto el cumplimiento de RTO/RPO, los recursos y capacidades requeridos, la viabilidad técnica y operativa y la relación costo-beneficio.
  * La alternativa con menor costo, mayor ahorro o recuperación más rápida no necesariamente será la seleccionada; la decisión debe justificarse considerando los criterios definidos y las necesidades de recuperación del negocio.


