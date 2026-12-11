# Caso Pampa · Propuesta

## Resumen ejecutivo

**Visión:** un ledger en Kotlin sobre Postgres Multi-AZ como única verdad del dinero, custodia MPC + cold 3-de-5 donde ni una persona ni la base sola pueden mover fondos, y controles auditables. Sobre esa base Pampa triplica el volumen y lanza Colombia y Chile sin multiplicar el riesgo.

- **Problema:** los saldos viven en una columna `balance` sin ledger; 340 dobles pagos en un trimestre, 0,4% del saldo en ARS sin explicar y 85% del crypto en hot con una sola clave.
- **Core de dinero:** ledger de doble partida en Kotlin sobre Postgres Multi-AZ. Corre en sombra en M5–M6 y toma el corte por país en M7, sin downtime ([Parte 1](01-core-de-dinero.md)).
- **Custodia:** MPC en hot y warm, y cold multisig 3-de-5 fuera del proveedor. Reparto 2/8/90 ([Parte 2](02-seguridad-y-riesgo.md)).
- **Riesgo:** controles antes de mover fondos, AML en tiempo real desde el outbox del ledger y reportes de operaciones sospechosas en 24 hs.
- **Equipo:** de 30 a ~46 personas en Q1–Q3, no a 60; los 14 cupos restantes quedan de reserva para el Año 2 ([Parte 3](03-liderazgo-y-organizacion.md)).
- **Hitos:** SOC 2 Tipo I y lanzamiento de Colombia en Q3; Chile y la ventana de observación SOC 2 Tipo II en Q4.
- **Qué se resigna:** no hay productos nuevos de alta complejidad contable; P2P y Tarjeta siguen en el monolito hasta el Año 2; el informe SOC 2 Tipo II se emite en el Año 2.

## Objetivos

Lo que pide el ejercicio para los próximos 12 meses, y lo que hay que arreglar del sistema actual para llegar sin multiplicar el riesgo.

**Negocio (enunciado):**

| Objetivo | Hoy | Meta a 12 meses |
| --- | --- | --- |
| Volumen | 150 TPS de pico | Triplicar el volumen transaccionado (soportando 450 TPS de pico, probado a 900 TPS, y habilitando conversión/fondeo + expansión regional) |
| Países | AR, BR, MX | Lanzar Colombia (Q3) y Chile (Q4) |
| Auditoría y regulación | Sin controles auditables. AML con reglas SQL una vez por día | Pasar revisión regulatoria de AML (trazabilidad completa y reporte de operaciones sospechosas en 24 hs). En SOC 2: emitir **Tipo I en Q3** e iniciar la ventana de observación **Tipo II en Q4** sobre arquitectura estable (emisión Tipo II en Q1–Q2 Año 2, acordado con el board para evitar salvedades) |

**Sistema (diagnóstico del enunciado):**

| Objetivo | Hoy | Meta |
| --- | --- | --- |
| Retiros sin doble pago | 340 usuarios cobraron dos veces en un trimestre | Cero dobles pagos |
| Saldos explicables | Columna `balance` con `UPDATE` directo. 0,4% del saldo en ARS sin explicar | Cada saldo se reconstruye movimiento a movimiento. Toda diferencia tiene dueño y, si hay quebranto real, plan de capitalización |
| Conciliación | Manual, en planillas, 3 días de atraso | Automática contra bancos, PSPs, exchanges y blockchain |
| Depósitos on-chain | Se acreditan con 1 confirmación en todas las redes | Se acreditan con confirmaciones y finalidad por red, escalonadas por monto acumulado |
| Retiros on-chain | Un retiro sale si la base dice que es legítimo (SEV1) | Ningún retiro sale solo porque la base lo dice |
| Migración | — | Sin downtime y sin perder consistencia |

## Roadmap de 12 meses, trimestre a trimestre


| Trimestre | Entregables principales | Criterios de éxito |
| --- | --- | --- |
| **Q1 (M1–M3)** | • Fases 0 y 1 cerradas (`moverDinero()` + outbox en los 6 flujos) + auditoría base multi-moneda (ARS, BRL, MXN y crypto).<br>• Diseño SQL/contratos del Ledger (M1) + construcción avanzada de **Ledger v1 (Kotlin)** sobre schema aislado en RDS Multi-AZ (M2–M4).<br>• Custodia MPC en hot/warm (M2) + **Cold 3-de-5** operativa (M3, reparto 2/8/90).<br>• Servicio de Conciliación construido y en producción en solo lectura al cierre de M3 + Monitor de cadena actualizado.<br>• On-call formal, controles base SOC 2 (desde M2) y primeras contrataciones (\~35 personas). | `DPN = 0`; `CDA` diaria multi-moneda desde M3; ≥90% en cold; build Ledger v1 en marcha con Staff/seniors JVM incorporados |
| **Q2 (M4–M6)** | • Cierre de **Ledger v1** con `INV = 100%` y carga a 900 TPS (M4).<br>• **Sombra del Ledger (M5–M6, 2 meses)** + Ledger v2 (hash chain + fotos inmutables) + integración de holds de **Tarjeta** (<300 ms p99).<br>• Salen servicios sin escritura de saldos en EKS: `Gateway de ruteo`, `Motor de controles`, `AML y reportes` y `Conector PSPs y bancos`.<br>• Conciliación automática migrada a la réplica dedicada del Ledger; saneamiento del 0,4% ARS y diferencias base.<br>• Trenes de release semanales en la app, con el freeze de viernes vigente; equipo en \~41 personas. | `INV = 100%` y `CDP` (900 TPS) en M4; `DSE = 0` durante M5–M6 + conciliación externa en verde; ROS ≤24 hs; latencia tarjeta <300 ms p99 |
| **Q3 (M7–M9)** | • **Corte lecturas y escrituras por país (M7)** sin downtime ni dual-write: cada operación se resuelve en una sola transacción dentro del Ledger.<br>• **Fase 5 (M8–M9):** se borra la columna `balance` tras cierre mensual limpio con Finanzas y se extrae el Ledger a su instancia RDS Multi-AZ física dedicada vía replicación lógica.<br>• Gap Assessment SOC 2 (M7), remediación (M7–M8), assessment de cierre sobre la topología final y emisión de **SOC 2 Tipo I (M9)**.<br>• Se extraen en EKS los flujos core: `Retiros` (Kotlin), `Depósitos` (Kotlin) y `Usuarios y KYC`.<br>• **Lanzamiento de Colombia** directo sobre el Ledger (PSE / Transfiya / Bre-B, KYC comprado, reportes UIAF).<br>• Prueba de carga end-to-end (450–900 TPS) cubriendo gateway, ledger, tarjeta y P2P; equipo alcanza meta de **\~46 personas**. | Corte M7 sin incidentes; `LCV = 0` antes de borrar `balance`; **SOC 2 Tipo I aprobado**; Colombia operando sobre el Ledger; prueba E2E aprobada |
| **Q4 (M10–M12)** | • **Arranca ventana de observación SOC 2 Tipo II (M10–M12 + Q1 Año 2)** con el core de dinero, custodia y accesos estables (emisión Tipo II en Q1–Q2 Año 2).<br>• **Revisión regulatoria de AML aprobada** (tras revisión externa independiente).<br>• **Lanzamiento de Chile** directo sobre el Ledger (TEF / bancos locales, KYC, UAF / Ley Fintec).<br>• Se extraen en EKS `Swaps`, `Tesorería` y `Conector exchanges y OTC` bajo controles de cambio ya auditados.<br>• Verificación de capacidad x3 y simulacro completo de failover Multi-AZ + restauración PITR. | Ventana Tipo II corriendo con cero excepciones críticas; revisión AML aprobada; Chile operando sobre el Ledger; capacidad x3 validada |

## Qué se deja de hacer este año (y cómo se llega al 3x de volumen)

**Cómo se habilita el 3x de volumen sin abrir frentes destructivos:** triplicar volumen no se logra solo escalando TPS, pero tampoco lanzando productos complejos sobre un core roto. El acuerdo con CEO y CPO se apoya en tres palancas reales:

1. **Proteger \~35–40% de capacidad en App & Growth para conversión y volumen en AR/BR/MX:** mejoras de UX en onboarding, fondeo instantáneo, cotización/swap sin fricción y retención de los 400k MAU actuales (1,5M registrados = enorme base ya adquirida para activar).
2. **Eliminar el techo operativo:** cero caídas en picos cambiarios, liquidación confiable sin dobles pagos ni bloqueos innecesarios y tiempos de depósito optimizados.
3. **Expansión comercial a Colombia (Q3) y Chile (Q4)** con rieles locales instantáneos.

*Trade-off explícito con CEO y CPO (fricción en Q1–Q2 vs. crecimiento):* en el corto plazo, las medidas de seguridad indispensables (finalidad real en depósitos crypto, cooldowns en retiros, spreads más anchos y límites de posición los fines de semana) introducen fricción operativa. Ingeniería garantiza habilitar la capacidad técnica para el 3x (900 TPS, cero caídas, cero bloqueos falsos), proteger \~35–40% de `App & Growth` para conversión y entregar CO/CL; alcanzar el 3x comercial de volumen es una meta compartida que requiere además la palanca de Producto y Marketing para activar la base ya adquirida de 1,5M de usuarios registrados.

**Qué SÍ queda afuera este año (trade-offs explícitos):**

- **Producto:** no se lanzan productos financieros nuevos de alta complejidad contable (staking, yield/lending, derivados), ni nuevas redes/tokens, ni cambio de procesador de tarjeta.
- **Arquitectura:** `P2P`, `Tarjeta`, `Notificaciones` y el BFF completo siguen dentro del monolito hasta Año 2 (aunque conectados al Ledger); no se separan 12 instancias físicas RDS en Año 1 (el Ledger comparte instancia Multi-AZ en schema aislado durante M1–M8 y se extrae a su instancia dedicada vía replicación lógica tras Fase 5).
- **Auditoría:** Confidencialidad y Privacidad de SOC 2 pasan al Año 2; la emisión del **informe SOC 2 Tipo II** pasa a Q1–Q2 Año 2 (con Tipo I emitido en Q3 y observación iniciada en Q4).
- **Prácticas que se apagan:** reintentos ciegos, conciliación en planillas, incidentes por grupo de chat, reglas AML batch en SQL, los deploys manuales sin CI/CD ni tests en verde y `UPDATE`s directos a `balance`.

## Riesgos y mitigaciones

| Riesgo | Mitigación |
| --- | --- |
| Cuello de botella en contratación (21–22 contrataciones totales en 9 meses con 25% de rotación en backend) | Ramp-up extendido a Q1–Q3 (no 6 meses); foco de la gente de Talent en el plan de hiring y hunting de los EMs desde Semana 1; EMs cubiertos por promoción interna donde haya candidato listo, con búsqueda externa en paralelo; ajuste de bandas USD en M1; compra de custodia/KYC/KYT/AML |
| Costo cognitivo y timing de introducir Kotlin (JVM) como segundo runtime | Acotado estrictamente a `Money Core` (3 servicios); búsquedas abiertas desde Semana 1 y diseño de esquema SQL/contratos en M1 mientras ingresan los perfiles JVM; build M2–M4. Si al Día 30 no hay finalistas cerrados para Staff JVM, se activa puente con 1–2 contractors senior JVM o fallback a TypeScript estricto sobre el mismo esquema Postgres (sin descartar el diseño de M1) |
| El VP se va antes de completar el traspaso | Traspaso estructurado en Días 0–30 + offboarding completo el día de salida; CTO asume liderazgo directo |
| Sobrecarga operativa del CTO sin VP de Ingeniería (6 reportes directos, con EMs que pueden ser primerizos) | Coaching ejecutivo externo para los EMs que asciendan internamente, foco de la gente de Talent para descargar el sourcing operativo; el Director/VP of Engineering se incorpora en el Año 2, una vez estabilizado el core, con uno de los 14 cupos que quedan de reserva |
| Sombra del ledger con diferencias persistentes que atrasen M7 | El sistema viejo sigue siendo verdad; lo no explicado va a `control:migracion` con dueño; conciliación externa multi-moneda, manual desde M1 y automatizada desde M3, acelera el diagnóstico |
| Desvío de alcance durante ventana de observación SOC 2 Tipo II | Tipo I en Q3 sobre entorno consolidado; observación Tipo II inicia en Q4 con el core congelado; extracción de trading (`Swaps`/`Tesorería`) sigue controles CC8 ya auditados. Si el Board exigiera Tipo II en M12, palanca de recorte congelando extracción de microservicios no críticos |
| Demora en banco sponsor (Colombia) o autorización CMF / Ley Fintec (Chile) | Readiness técnico entregado en Q3/Q4 desacoplado del alta bancaria; plan B acordado con Legal y Comercial para lanzamiento por fases (operación vía partner regulado local o versión *crypto-only* mientras cierra el rail fiat) |
| Crisis de liquidez crypto en fin de semana (picos x5–x10 en LatAm) | Banda de contingencia en Warm → Hot (hasta 3x objetivo de hot con 2-de-3 CFO/CTO/Head of Sec) sin romper whitelists ni esperar ceremonia en Cold |
| Dependencia de un solo proveedor MPC | Exposición acotada al 10% (hot+warm); 90% en cold multisig propio fuera del proveedor; cláusula y prueba de recuperación de claves (disaster recovery shares) antes de firmar |

## Dependencias externas

- **Legal y Compliance:** licencias/registros PSAV, contratos de bancos sponsor y PSPs en Colombia y Chile; confirmación de plazos de notificación de incidentes y retención de datos por país.
- **Finanzas y Tesorería:** cuentas prefondeadas en exchanges y OTC; límites de posición por moneda y fin de semana; definición de umbrales de doble aprobación y decisión de capitalización si el 0,4% ARS resulta quebranto irrecuperable.

## Decisiones abiertas

1. **Umbral de doble aprobación en retiros (2.2):** monto por país y activo, a definir con CFO y Compliance en Mes 1.
2. **Aprobación del calendario SOC 2 con el Board (2.5):** confirmar el acuerdo de emitir Tipo I en Q3 e iniciar observación Tipo II en Q4 (informe Tipo II en Q1–Q2 Año 2) priorizando un informe sin salvedades —o activar la palanca de recorte de microservicios si Tipo II en M12 fuera un requisito no negociable.
3. **Tratamiento de capital del 0,4% en ARS y hallazgos de auditoría base multi-moneda (1.7):** definir con CFO y auditores la política de recuperación/capitalización de la porción que resulte irrecuperable tras la reconstrucción en M1–M2.

## Qué dejé afuera de este entregable

Con 8 a 10 horas prioricé lo que el enunciado marca como crítico: que el dinero cierre, que la custodia no dependa de la base y el plan para llegar. Quedó afuera:

- **Recuperación ante la caída de una región completa.** La propuesta corre en una región de AWS con Multi-AZ, PITR y RPO = 0 dentro de la región. Los riesgos del enunciado son de consistencia y custodia, no de disponibilidad regional; un plan multi-región, con su costo, se evalúa en el Año 2.
- **Modelo de amenazas formal (STRIDE o similar).** Cubrí los dos vectores que plantea el caso, una clave comprometida y una base que no es confiable, con custodia, controles y el incidente SEV1. Un modelo de amenazas completo sería un entregable temprano del área de Seguridad.
- **Privacidad de datos personales por país** (por ejemplo, la LGPD en Brasil). El enunciado pone el foco regulatorio en AML. La base propia por servicio, con los datos de KYC en `Usuarios y KYC`, permite aplicar después los requisitos de cada país sin rediseñar el core.
- **Actividades formales de seguridad**, como pentests externos, ejercicios de red team o un programa de bug bounty. La propuesta se limita a los controles, los simulacros de custodia y lo que exige SOC 2.
- **Chaos engineering como práctica continua**, con game days o inyección de fallas en producción. Solo hay pruebas de fallas provocadas para validar el corte del ledger ([1.8](01-core-de-dinero.md#18-plan-de-migración-del-ledger)).
- **Un assessment del equipo de ingeniería para aumentar la productividad** con desarrollo guiado por especificaciones (SDD) u otras prácticas similares. La Parte 3 cubre estructura, contratación y métricas, pero no un plan de productividad.

## Dónde se responde cada consigna

| Consigna del enunciado | Dónde |
| --- | --- |
| **Parte 1** · Modelo de ledger | [1.3 Modelo de ledger](01-core-de-dinero.md#13-modelo-de-ledger) |
| **Parte 1** · Reintentos en integraciones | [1.4 Reintentos en integraciones](01-core-de-dinero.md#14-reintentos-en-integraciones) |
| **Parte 1** · Ciclo de vida de depósitos y retiros | [1.5 Ciclo de vida de depósitos y retiros](01-core-de-dinero.md#15-ciclo-de-vida-de-depósitos-y-retiros) |
| **Parte 1** · Swaps fiat/crypto | [1.6 Swaps fiat/crypto](01-core-de-dinero.md#16-swaps-fiatcrypto) |
| **Parte 1** · Conciliación automática | [1.7 Conciliación automática](01-core-de-dinero.md#17-conciliación-automática) |
| **Parte 1** · Plan de migración | [1.8 Plan de migración del ledger](01-core-de-dinero.md#18-plan-de-migración-del-ledger) |
| **Parte 1** · Build vs buy | [1.9 Build vs buy](01-core-de-dinero.md#19-build-vs-buy) |
| **Parte 1** · Diagramas: arquitectura objetivo y ciclo de un retiro | [1.2 Arquitectura objetivo](01-core-de-dinero.md#12-arquitectura-objetivo) y [1.5](01-core-de-dinero.md#15-ciclo-de-vida-de-depósitos-y-retiros) |
| **Parte 2** · Modelo de custodia | [2.1 Modelo de custodia](02-seguridad-y-riesgo.md#21-modelo-de-custodia) |
| **Parte 2** · Controles sobre movimientos de fondos | [2.2 Controles sobre movimientos de fondos](02-seguridad-y-riesgo.md#22-controles-sobre-movimientos-de-fondos) |
| **Parte 2** · Fraude y AML | [2.3 Fraude y AML](02-seguridad-y-riesgo.md#23-fraude-y-aml) |
| **Parte 2** · Incidente SEV1 | [2.4 Incidente: SEV1 en la hot de Ethereum](02-seguridad-y-riesgo.md#24-incidente-sev1-en-la-hot-de-ethereum) |
| **Parte 3** · Organización de 30 a 60 | [3.1 Organización](03-liderazgo-y-organizacion.md#31-organización) |
| **Parte 3** · Roadmap de 12 meses | [Roadmap de 12 meses](#roadmap-de-12-meses-trimestre-a-trimestre) |
| **Parte 3** · Qué dejás de hacer | [Qué se deja de hacer este año](#qué-se-deja-de-hacer-este-año-y-cómo-se-llega-al-3x-de-volumen) |
| **Parte 3** · Primeros 90 días | [3.2 Primeros 90 días](03-liderazgo-y-organizacion.md#32-primeros-90-días) |
| **Parte 3** · Métricas y reporte al board | [3.3 Métricas de salud de ingeniería y reporte al board](03-liderazgo-y-organizacion.md#33-métricas-de-salud-de-ingeniería-y-reporte-al-board) |
| **Reglas** · Supuestos explícitos | [Supuestos](04-anexo.md#supuestos) |
| **Reglas** · Qué dejaste afuera | [Qué dejé afuera de este entregable](#qué-dejé-afuera-de-este-entregable) |

## Mapa de lectura

- **[Parte 1: core de dinero](01-core-de-dinero.md)**: 1. Análisis del problema y propuesta (Parte 1)
  - [1.1 Problema hoy](01-core-de-dinero.md#11-problema-hoy)
  - [1.2 Arquitectura objetivo](01-core-de-dinero.md#12-arquitectura-objetivo)
  - [1.3 Modelo de ledger](01-core-de-dinero.md#13-modelo-de-ledger)
  - [1.4 Reintentos en integraciones](01-core-de-dinero.md#14-reintentos-en-integraciones)
  - [1.5 Ciclo de vida de depósitos y retiros](01-core-de-dinero.md#15-ciclo-de-vida-de-depósitos-y-retiros)
  - [1.6 Swaps fiat/crypto](01-core-de-dinero.md#16-swaps-fiatcrypto)
  - [1.7 Conciliación automática](01-core-de-dinero.md#17-conciliación-automática)
  - [1.8 Plan de migración del ledger](01-core-de-dinero.md#18-plan-de-migración-del-ledger)
  - [1.9 Build vs buy](01-core-de-dinero.md#19-build-vs-buy)
- **[Parte 2: seguridad y riesgo](02-seguridad-y-riesgo.md)**: 2. Seguridad y riesgo (Parte 2)
  - [2.1 Modelo de custodia](02-seguridad-y-riesgo.md#21-modelo-de-custodia)
  - [2.2 Controles sobre movimientos de fondos](02-seguridad-y-riesgo.md#22-controles-sobre-movimientos-de-fondos)
  - [2.3 Fraude y AML](02-seguridad-y-riesgo.md#23-fraude-y-aml)
  - [2.4 Incidente: SEV1 en la hot de Ethereum](02-seguridad-y-riesgo.md#24-incidente-sev1-en-la-hot-de-ethereum)
  - [2.5 Auditoría SOC 2 y revisión de AML](02-seguridad-y-riesgo.md#25-auditoría-soc-2-y-revisión-de-aml)
- **[Parte 3: liderazgo y organización](03-liderazgo-y-organizacion.md)**: 3. Organización, primeros 90 días y métricas (Parte 3)
  - [3.1 Organización](03-liderazgo-y-organizacion.md#31-organización)
  - [3.2 Primeros 90 días](03-liderazgo-y-organizacion.md#32-primeros-90-días)
  - [3.3 Métricas de salud de ingeniería y reporte al board](03-liderazgo-y-organizacion.md#33-métricas-de-salud-de-ingeniería-y-reporte-al-board)
- **[Anexo](04-anexo.md)**: Anexo
  - [Casos de uso](04-anexo.md#casos-de-uso)
  - [Diagramas de secuencia](04-anexo.md#diagramas-de-secuencia)
  - [Diagramas de estado](04-anexo.md#diagramas-de-estado)
  - [Confirmaciones por red: referencias y alternativas](04-anexo.md#confirmaciones-por-red-referencias-y-alternativas)
  - [Ledgers open source y competidores](04-anexo.md#ledgers-open-source-y-competidores)
  - [Evaluación de stack para el Ledger (Kotlin vs. TypeScript vs. Go)](04-anexo.md#evaluación-de-stack-para-el-ledger-kotlin-vs-typescript-vs-go)
  - [Referencias de custodia](04-anexo.md#referencias-de-custodia)
  - [Referencias de AML](04-anexo.md#referencias-de-aml)
  - [Referencias de auditoría tipo SOC 2](04-anexo.md#referencias-de-auditoría-tipo-soc-2)
  - [Referencias de incidentes](04-anexo.md#referencias-de-incidentes)
  - [Referencias de costos](04-anexo.md#referencias-de-costos)
  - [Ejercicio conceptual de priorización: iniciativas priorizadas, FTEs y presupuesto](04-anexo.md#ejercicio-conceptual-de-priorización-iniciativas-priorizadas-ftes-y-presupuesto)
  - [Supuestos](04-anexo.md#supuestos)
- **[Diagramas](05-diagramas/)**: los 6 diagramas de arquitectura en PNG, SVG y código fuente (`.jsx`)
