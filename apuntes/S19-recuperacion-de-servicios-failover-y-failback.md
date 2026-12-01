↔

## Semana 10 · S19. Recuperación de servicios: failover y failback

  1. Conceptos fundamentales de recuperación de servicios
  2. Métricas de continuidad aplicadas (RTO, RPO y RTA)
  3. Flujo técnico operativo: failover y failback
  4. Riesgos críticos: split-brain y pérdida de datos



### 01Conceptos fundamentales de recuperación de servicios

La recuperación de servicios de TI restablece los recursos tecnológicos que sostienen procesos críticos y verifica que el servicio vuelva al nivel operativo definido.

  * **Cuándo se activa el DRP.** La respuesta inicial empieza con la detección. Se comprueba el impacto, se contiene o aísla cuando corresponde, se notifica y se escala. La autoridad definida en el DRP decide la activación. Si el incidente escala a crisis, el comité establece prioridades y decisiones estratégicas.
  * **Qué se comprueba en el alterno.** Después de recuperar los sistemas y, si aplica, redirigir el tráfico, se verifican conectividad, aplicación y consistencia de datos.
  * **Cuándo procede el retorno.** El servicio debe estar estable en el alterno y el destino debe estar disponible. Tras sincronizar y autorizar el retorno, se verifica nuevamente la operación.


  1. **Respuesta inicial** Detectar, evaluar el impacto, contener cuando corresponda, notificar y decidir si se activa el DRP.
  2. **Recuperación activa** Ejecutar procedimientos. Si es necesario, activar el alterno y redirigir el tráfico. Validar aplicaciones y datos.
  3. **Estabilización y retorno** Confirmar estabilidad, preparar el destino, sincronizar datos y verificar el servicio después del retorno.


  * **Condición de inicio de cada fase.** La respuesta inicial comienza al detectar que la disponibilidad está amenazada. La recuperación activa comienza cuando se autoriza el procedimiento. La estabilización comienza cuando el servicio funciona en el alterno y existen condiciones para evaluar el retorno.



### 02Métricas de continuidad aplicadas (RTO, RPO y RTA)

El RTO indica el tiempo objetivo para restablecer el servicio. El RTA mide lo que realmente tardó. El RPO expresa cuánto tiempo de datos se puede perder como máximo antes de la interrupción.

**Cumplimiento de tiempo** RTA ≤ RTO

#### Arquitecturas de recuperación

El sitio caliente (hot site) tiene infraestructura y servicios preparados para asumir la operación con rapidez. El sitio tibio (warm site) dispone de recursos parcialmente preparados y exige configuración, activación o restauración adicional. Las soluciones se evalúan frente al RTO y al RPO.

#### Qué decisiones orientan el RTO y el RPO

El RTO condiciona la rapidez del mecanismo de recuperación. Los ejemplos de clase comparan objetivos de 30 min y 24 h: un objetivo corto puede requerir conmutación rápida o automatización, mientras que un plazo mayor puede admitir procedimientos manuales si estos cumplen el tiempo. El RPO orienta respaldos, registros y replicación. Un RPO de cero busca conservar datos confirmados y puede requerir replicación síncrona y controles de consistencia.

#### Transferencias bancarias · RTO

##### Enunciado

Las transferencias se interrumpen a las 10:00. El RTO es 2 h. En A se recuperan a las 11:30 y en B a las 12:45. Determina cuánto tardó cada recuperación y si cumple.

##### Resolución

  * **Límite.** 10:00 + 2 h = 12:00.
  * **Caso A.** 11:30 − 10:00 = 1 h 30 min. Cumple y deja un margen de 30 min.
  * **Caso B.** 12:45 − 10:00 = 2 h 45 min. Incumple por 45 min.



#### Antigüedad del punto recuperado · RPO

##### Enunciado

La falla ocurre a las 14:00 y el RPO es 4 h. La alternativa A recupera datos hasta las 12:00 y la B hasta las 08:00. Determina qué recuperación cumple.

##### Resolución

  * **Límite.** 14:00 − 4 h = 10:00. Ese es el punto más antiguo admisible.
  * **Caso A.** 14:00 − 12:00 = 2 h de datos potencialmente expuestos. Cumple.
  * **Caso B.** 14:00 − 08:00 = 6 h de datos potencialmente expuestos. Excede el RPO en 2 h. La ventana mide exposición temporal y no confirma qué registros se perdieron.



### 03Flujo técnico operativo: failover y failback

  * **Failover.** El entorno alternativo asume el servicio. Puede activarse de forma automática o controlada, según la arquitectura y el DRP. El aislamiento del principal puede realizarse mediante la red, el almacenamiento o el apagado cuando corresponda. La redirección puede hacerse mediante balanceadores o DNS.
  * **Failback.** Devuelve la operación del alterno al principal recuperado o a un destino definitivo. Antes de conmutar se incorporan las operaciones realizadas en el alterno y se confirma la integridad de los datos. La autorización y las comprobaciones posteriores forman parte del retorno.


  1. **Detección y evaluación** Confirmar la interrupción y las condiciones para conmutar.
  2. **Aislamiento o fencing** Evitar que el entorno afectado siga efectuando operaciones incompatibles.
  3. **Activación y redirección** Habilitar el alterno y dirigir las solicitudes hacia él.
  4. **Verificación** Comprobar conectividad, aplicaciones y consistencia de datos.


  1. **Preparar destino** Comprobar estabilidad, infraestructura y dependencias.
  2. **Sincronizar datos** Trasladar lo generado en el alterno y verificar su integridad.
  3. **Autorizar y conmutar** Ejecutar el retorno controlado según el procedimiento.
  4. **Verificar después del retorno** Comprobar accesos, aplicaciones y consistencia.


  * **Punto de control.** Activar el alterno o redirigir el tráfico todavía no demuestra recuperación. La fase termina cuando se valida que el servicio alcanza el nivel operativo previsto.



### 04Riesgos críticos: split-brain y pérdida de datos

Un split-brain produce escrituras divergentes porque dos entornos actúan como principal. Un retorno sin sincronizar deja al servicio funcionando con datos anteriores a los movimientos de contingencia.

Transacciones durante la contingenciaHora| Operación| Importe| Saldo  
---|---|---|---  
10:00| Transferencia| − S/300| S/700  
11:00| Depósito| \+ S/200| S/900  
12:00| Pago de servicio| − S/150| S/750  
13:00| Retiro| − S/250| S/500  
  
#### Split-brain · saldo divergente

##### Enunciado

Dos servidores actúan como principales sobre una cuenta con S/1.000. A procesa una transferencia de S/300 y B un retiro de S/500, sin conocer la operación del otro. ¿Qué saldo se registra y cuál corresponde a ambas operaciones?

##### Resolución

  * **Registros separados.** A registra S/700. B registra S/500. Los dos partieron del mismo saldo.
  * **Conciliación.** Si ambas operaciones son válidas, S/1.000 − S/300 − S/500 = S/200. La conmutación debe impedir que los dos servidores sigan actuando como principales sin coordinación.



#### Failback · operaciones omitidas

##### Enunciado

Durante cinco horas de contingencia, el alterno registra cuatro operaciones. El principal retorna con el saldo inicial de S/1.000 porque no se sincronizó. ¿Qué queda fuera?

##### Resolución

  * **Conciliación.** La transferencia, el depósito, el pago y el retiro dejan un saldo de S/500, según la tabla. El principal vuelve a mostrar S/1.000 y omite las cuatro operaciones.
  * **Control.** Sincronizar los movimientos registrados en el alterno y verificar la integridad antes del cambio. Después del retorno, comprobar de nuevo el servicio y los datos.



#### PrestaYa · cumplimiento y estrategia

##### Enunciado

La pasarela de desembolso tiene RTO de 2 h y RPO de 0 min. Un incendio afecta el centro principal el martes a las 15:00. El sitio tibio tarda 5 h en recuperar el servicio con la copia del lunes a las 23:00. Evalúa los objetivos y propone una estrategia.

##### Resolución

  * **Tiempo.** El límite era martes 17:00. El servicio vuelve a las 20:00. El RTA de 5 h supera el RTO en 3 h.
  * **Datos.** Entre la última copia y el incendio hay 16 h. Si se usa solo esa copia, las transacciones confirmadas en esa ventana podrían quedar fuera. No se satisface el objetivo de cero pérdida con la recuperación descrita.
  * **Estrategia.** Evaluar un sitio caliente y replicación síncrona con controles de consistencia para proteger transacciones confirmadas. Comprobar mediante una prueba el tiempo desde la caída hasta la operación y verificar los desembolsos recuperados.


