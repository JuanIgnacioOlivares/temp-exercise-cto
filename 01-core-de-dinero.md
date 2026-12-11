[← Volver al README](README.md)

# 1. Análisis del problema y propuesta (Parte 1)

## 1.1 Problema hoy

![Arquitectura actual de Pampa · componentes y fallas](05-diagramas/01-arquitectura-actual.png)

*Arquitectura actual de Pampa · componentes y fallas* · [SVG](05-diagramas/01-arquitectura-actual.svg) · [código fuente](05-diagramas/01-arquitectura-actual.jsx)

| Problema | Por qué | Cómo se resuelve |
| --- | --- | --- |
| 1. Mutable balances (no double-entry ledger) | No queda historia ni contrapartida: un saldo no se puede explicar ni reconstruir. Evidencia: una columna `balance` por moneda, con `UPDATE` directo | Ledger de doble partida append-only (1.3); migración sin downtime (1.8) |
| 2. Non-idempotent retries (double payouts) | Ante un timeout del PSP se reintentó como si hubiera fallado, pero el PSP ya había pagado. No hay clave por retiro ni estado "desconocido". Evidencia: 340 usuarios cobraron dos veces un retiro en un trimestre | Clave por retiro, estado desconocido y consulta antes de reintentar (1.4, 1.5) |
| 3. Insufficient finality (reorg risk) | Un reorg puede borrar un depósito ya acreditado: el usuario retira plata que nunca llegó. Evidencia: se acredita con 1 confirmación en todas las redes | Finalidad y confirmaciones por red, escalonadas por monto acumulado (1.5) |
| 4. Single point of key compromise | Un solo punto de compromiso expone casi todo el inventario crypto. Evidencia: una clave por hot wallet en KMS, 85% de los fondos en hot, dos ingenieros con acceso | Custodia MPC en hot y warm, cold en multisig 3 de 5 fuera del proveedor (2.1); controles sobre fondos (2.2) |
| 5. Batch AML monitoring (no real-time) | No llega a reportar en 24 hs ni da trazabilidad completa. Evidencia: reglas en SQL que corren una vez por día | AML en tiempo real desde el outbox del ledger (2.3); revisión de AML (2.5) |
| Unreconciled breaks | Conciliación manual con 3 días de atraso y movimientos sin contrapartida; los dobles pagos son una causa probable. Evidencia: 0,4% del saldo en ARS sin explicar | Conciliación automática, cuenta de diferencias con dueño y política de saneamiento (1.7) |
| Blind signing (signer trusts the database) | Si la base o el servicio se comprometen, nada frena la firma. Evidencia: la alerta SEV1, con retiros que "parecen legítimos" en la base | Firmante MPC con políticas propias (2.1); alerta de salida sin asiento y plan de incidente (2.4) |

**Objetivos de negocio: ¿son viables con lo que hay hoy?**

| Objetivo | ¿Viable hoy? | Por qué | Cómo se resuelve |
| --- | --- | --- | --- |
| Triplicar el volumen (de 150 a \~450 TPS de pico) | No | Saldos con `UPDATE` directo sobre una sola base y llamadas a terceros dentro del request: más volumen es más dobles pagos, más diferencias y más contención. 30% de cobertura de tests y deploys semanales con freeze los viernes | Ledger con locks cortos en cuentas de usuario y RDS Multi-AZ (1.3); microservicios en EKS con eventos (1.2); prueba de carga a 900 TPS (1.8), más la continuidad de las mejoras de conversión en App & Growth y la expansión regional ([Qué se deja de hacer](README.md#qué-se-deja-de-hacer-este-año-y-cómo-se-llega-al-3x-de-volumen)) |
| Lanzar Colombia y Chile | No | Cada país suma banco sponsor, rails locales, PSPs y regulador. Sin ledger y con conciliación manual, cada país multiplica las diferencias y el riesgo | Nacen directo sobre el ledger (1.8); conectores desacoplados con clave por operación (1.4); KYC comprado para los 5 países (1.9); Colombia en Q3 y Chile en Q4 ([Roadmap](README.md#roadmap-de-12-meses-trimestre-a-trimestre)) |
| Pasar la auditoría tipo SOC 2 | No | No hay controles auditables: dos ingenieros con acceso a la clave, incidentes por grupo de chat, sin on-call formal ni evidencia de cambios | Controles base desde M2 (2.2); RDS Multi-AZ para Disponibilidad (A1); Tipo I en Q3 e inicio de observación Tipo II en Q4 sobre entorno estable (2.5) |
| Pasar la revisión de AML (trazabilidad completa y reportes en 24 hs) | No | Reglas una vez por día sobre la réplica; los saldos no tienen historia ni trazabilidad completa | AML en tiempo real desde el ledger (2.3); requisitos de la revisión por país (2.5) |

## 1.2 Arquitectura objetivo

![Arquitectura a fin del año 1 · servicios extraídos, monolito restante y ledger](05-diagramas/02-arquitectura-fin-anio-1.png)

*Arquitectura a fin del año 1 · servicios extraídos, monolito restante y ledger* · [SVG](05-diagramas/02-arquitectura-fin-anio-1.svg) · [código fuente](05-diagramas/02-arquitectura-fin-anio-1.jsx)

**Qué cambia respecto de hoy**

| Qué | Hoy | Objetivo | Tipo de cambio | Por qué |
| --- | --- | --- | --- | --- |
| Forma del sistema | Monolito Node.js | Microservicios en EKS, uno por dominio, extraídos por etapas | Arquitectura | Aislar lo que mueve dinero, escalar y desplegar cada parte con independencia, y dar ownership claro por squad (3.1) |
| Saldos y stack del core | Columna `balance` con `UPDATE` directo en Node.js | Servicio Ledger de doble partida en **Kotlin (JVM)** sobre Postgres | Arquitectura, stack y modelo de datos | Saldos explicables, no negativo e idempotencia en un solo lugar; aritmética entera y decimal exacta sin el riesgo IEEE-754 de JS (1.3, 1.9) |
| Base de datos y alta disponibilidad | Una Postgres única (Single-AZ) y una réplica | **RDS Postgres Multi-AZ desde el día 1**: durante M1–M8 el Ledger corre en su **propio schema aislado con credenciales propias** (sin tablas compartidas) dentro de la instancia RDS Multi-AZ del core, con réplica física dedicada para conciliación y reportes; tras la fase 5 se extrae a su **instancia RDS Multi-AZ física dedicada vía replicación lógica**, sin downtime | Tecnología e infraestructura | Garantiza **RPO = 0** y failover automático (\~60 s) para SOC 2 Disponibilidad (A1), y evita operar 12 instancias físicas separadas en el año 1. La atomicidad del corte por país no depende de compartir instancia: cada operación que toca pools compartidos o P2P entre países se resuelve en una sola transacción dentro del Ledger, sin 2PC ni dual-write |
| Comunicación entre partes | Llamadas síncronas dentro del request, con reintentos del cliente HTTP | REST/gRPC interno con clave de idempotencia para el dinero; eventos por SNS + SQS desde el outbox para el resto | Tecnología | Cortar los dobles pagos (1.4) y desacoplar a quienes solo leen |
| Custodia | KMS con una clave por hot wallet; el monolito firma | Plataforma MPC comprada para hot y warm, con políticas propias; cold en multisig 3 de 5 fuera del proveedor | Tecnología (compra) | Sacar el punto único de compromiso y que la firma no confíe en la base (2.1) |
| AML | Reglas SQL una vez por día sobre la réplica | Servicio AML que consume eventos en tiempo real, con KYT y herramienta de casos comprados | Tecnología y proceso | Reportar en 24 hs con trazabilidad completa (2.3) |
| Conciliación | Manual, en planillas | Servicio de conciliación automática | Servicio nuevo | Explicar el 0,4% y que toda diferencia tenga dueño (1.7) |
| Controles antes de pagar | No hay un paso propio | Motor de controles antes de cada retiro y autorización de tarjeta | Servicio nuevo | Límites, fraude y KYT antes de firmar, con reglas rápidas en memoria para tarjeta (2.2) |
| Monitor de cadena | Acredita con 1 confirmación llamando a la API del monolito | Confirmaciones y finalidad por red, segundo proveedor RPC; avisa a Depósitos | Cambio de lógica | Que un reorg no borre plata ya acreditada (1.5) |
| Entrada de la app | La app llama al monolito | API gateway (ruteo en Q2) y BFF (año 2) | Componente nuevo | Un solo punto de entrada mientras el monolito se reparte en servicios (Strangler Fig) |

**Servicios: 15 nuevos y 1 que se adapta (11 más el gateway de ruteo en el año 1, alineados con la auditoría).** Cada uno tiene un squad dueño, base lógica propia sin tablas compartidas y despliegue independiente sobre EKS.

Se separan en etapas por riesgo y capacidad real:

- **Q1 (M1–M3):** diseño de esquema SQL y contratos del Ledger (M1) e inicio de construcción de `Ledger v1` en Kotlin/JVM (M2–M4, alineado al ingreso del Staff y los seniors), nace `Conciliación` (fase 0, solo lectura) y se adapta `Monitor de cadena`.
- **Q2 (M4–M6):** cierre de `Ledger v1` probado a 900 TPS (M4); **sombra de 2 meses (M5–M6)** junto con `Ledger v2` y la integración de holds para `Tarjeta` dentro del monolito. En paralelo salen las piezas que **no escriben saldos** (`AML y reportes`, `Motor de controles`, `Conector PSPs y bancos` y `Gateway de ruteo`).
- **Q3 (M7–M9):** **corte de lecturas y escrituras por país en M7** (el Ledger pasa a ser fuente de verdad y resuelve cada operación en una sola transacción propia, sin 2PC ni dual-write); en M8–M9 se borra `balance` (fase 5), se extrae el Ledger a su instancia RDS dedicada vía replicación lógica y salen `Retiros`, `Depósitos` y `Usuarios y KYC`, junto con Colombia. Al cierre de M9 se emite **SOC 2 Tipo I** sobre esta topología.
- **Q4 (M10–M12):** arranca la ventana de observación **SOC 2 Tipo II** con el core de dinero congelado en alcance. `Swaps`, `Tesorería` y `Conector exchanges y OTC` se extraen en Q4 bajo los mismos controles de cambio (PR, CI/CD, accesos temporales) ya auditados en el Tipo I, sin tocar el Ledger ni los flujos de custodia y retiros.
- **Año 2:** `P2P`, `Tarjeta`, `Notificaciones` y el BFF completo quedan como módulos desacoplados dentro del monolito.

| Servicio | Estado | Stack | Squad | Cuándo se separa | Por qué existe |
| --- | --- | --- | --- | --- | --- |
| Ledger | Nuevo | Kotlin (JVM) | Money Core | Diseño M1; v1 M2–M4; sombra y v2 M5–M6; fuente de verdad M7 (1.8) | Única fuente de saldos (1.3) |
| Conciliación | Nuevo | TypeScript / Node | Risk & Trust | M1–M3: se construye durante la fase 0 y entra en producción, solo lectura, al cierre de M3 | Cruce automático contra fuentes externas, separado de quien opera el ledger (1.7) |
| Monitor de cadena | Se adapta | TypeScript / Node | Chain & Markets | M1–M3 (ya corre aparte) | Finalidad por red y segundo proveedor RPC (1.5) |
| Motor de controles | Nuevo | TypeScript / Node | Risk & Trust | Q2 (no escribe saldos) | Controles pre-transacción para retiros y tarjeta (2.2) |
| Conector PSPs y bancos | Nuevo | TypeScript / Node | Money Core | Q2 (no escribe saldos) | Reintentos con clave por país y PSP (1.4) |
| AML y reportes | Nuevo | TypeScript / Node | Risk & Trust | Q2 (consume outbox) | Monitoreo post-transacción y reportes en 24 hs (2.3) |
| API gateway / BFF | Nuevo | Managed / Node | App & Growth | Gateway de ruteo en Q2; BFF completo en el año 2 | Fachada Strangler Fig y entrada única |
| Retiros | Nuevo | Kotlin (JVM) | Money Core | Q3 (M8–M9), tras la fase 4 | Hold, envío y estado desconocido (1.4, 1.5) |
| Depósitos | Nuevo | Kotlin (JVM) | Money Core | Q3 (M8–M9), tras la fase 4 | Ciclo de vida de depósitos fiat y on-chain (1.5) |
| Usuarios y KYC | Nuevo | TypeScript / Node | Risk & Trust | Q3, con Colombia | Identidad y verificación con el proveedor de KYC |
| Swaps | Nuevo | TypeScript / Node | Chain & Markets | Q4 (M10–M11) | Cotización con vencimiento y un asiento por swap (1.6) |
| Tesorería | Nuevo | TypeScript / Node | Chain & Markets | Q4 (M10–M11) | Posición y cobertura con exchanges y OTC (1.6) |
| Conector exchanges y OTC | Nuevo | TypeScript / Node | Chain & Markets | Q4 (M10–M11) | Órdenes con id propio y consulta antes de reintentar (1.4) |
| P2P | Nuevo | TypeScript / Node | App & Growth | Año 2 | Un asiento entre dos usuarios |
| Tarjeta | Nuevo | TypeScript / Node | App & Growth | Año 2 (holds integrados en M5–M7) | Autorización con hold (menos de 300 ms p99) y captura al presentar |
| Notificaciones | Nuevo | TypeScript / Node | App & Growth | Año 2 | Avisos a usuarios y alertas |

## 1.3 Modelo de ledger

**Elección de stack y alcance por fases (v1 y v2).** El Ledger, junto con `Retiros` y `Depósitos` en `Money Core`, se construye en **Kotlin sobre JVM** contra Postgres Multi-AZ. Se evaluó mantener Node.js/TypeScript y adoptar Go; la comparativa completa está en el [Anexo](04-anexo.md#evaluación-de-stack-para-el-ledger-kotlin-vs-typescript-vs-go).

- **Por qué Kotlin (JVM) solo en `Money Core`:** maneja `BigInteger` y `BigDecimal` nativos, sin el riesgo de pérdida de precisión de `Number` (en JS `Number.MAX_SAFE_INTEGER` se rompe apenas en 0,009 ETH con 18 decimales); ofrece tipado estricto con *value classes* y *sealed classes*, que impiden mezclar monedas o transiciones ilegales en tiempo de compilación; tiene un ecosistema maduro de transacciones SQL (JDBC/jOOQ con HikariCP) y de testing de propiedades (Kotest/jqwik); y en LatAm hay un mercado amplio de ingenieros senior JVM/Kotlin con experiencia en pagos y banca (Mercado Libre, Nubank, bancos) para cubrir el Staff Engineer y los seniors del core.
- **Trade-off controlado:** un segundo runtime suma carga operativa en CI/CD y observabilidad. Queda acotado al squad `Money Core`, donde entran los especialistas externos; el monolito y el resto de los squads siguen en TypeScript/Node.js para no frenar a los 30 ingenieros actuales.
- **Alcance en dos incrementos, alineado al ingreso de talento JVM:**
  - **v1 (diseño SQL y contratos en M1; construcción M2–M4, listo para entrar en sombra en M5):** doble partida, `NUMERIC(38,0)` con `BigInteger`, plantillas fijas versionadas en código Kotlin (sin DSL propio), holds con `en_envio`, idempotencia transaccional con hash canónico, locks cortos en cuentas de usuario, `external_refs`, outbox transaccional, y pruebas de propiedades y de carga a 900 TPS.
  - **v2 (M5–M6, durante la sombra y antes del corte en M7):** cadena de hashes por lotes con huella en S3 Object Lock cross-account, fotos diarias versionadas para el cierre contable, tabla de períodos que marca los cierres y consultas históricas bitemporales.

**Modelo de datos**

![Modelo entidad-relación del ledger y de los servicios que lo usan](05-diagramas/03-modelo-entidad-relacion-ledger.png)

*Modelo entidad-relación del ledger y de los servicios que lo usan* · [SVG](05-diagramas/03-modelo-entidad-relacion-ledger.svg) · [código fuente](05-diagramas/03-modelo-entidad-relacion-ledger.jsx)

**Componentes**

| Componente | Qué guarda | Para qué |
| --- | --- | --- |
| `ledgers` | Id y nombre de cada libro | Agrupa cuentas. Uno global: el país va en el nombre de la cuenta |
| `monedas` | Código y precisión (ARS 2, USDT 6, ETH 18) | Los montos se guardan enteros con esa precisión, en `NUMERIC(38,0)` (mapeado a `BigInteger` en Kotlin y serializado como string en JSON): sin redondeos y sin desborde |
| `plantillas` | Catálogo: tipo de operación, versión y hash de la clase Kotlin que la implementa. La lógica vive en código y se versiona por deploy; la tabla no guarda definiciones | Nadie arma asientos a mano y no se introduce un DSL frágil en la v1; el hash deja evidencia de qué versión de código generó cada asiento y el ledger rechaza una plantilla no registrada |
| `accounts` | Dirección `grupo:dueño:moneda`, una sola moneda, tipo (activo, pasivo, patrimonio, ingreso, gasto, control o posición), lado normal (nulo en control y posición) y estado (activa o bloqueada) | Saber de quién es cada saldo y sumar por grupo |
| `transactions` | El asiento: clave de idempotencia y hash canónico del pedido, plantilla y versión, `revierte_id`, `fecha_efecto`, `fecha_registro` y metadata (incluye el id de aprobación cuando aplica) | Un pedido repetido no mueve plata dos veces; nada se edita, se corrige con una reversa |
| `lotes_hash` *(v2, M5–M6)* | Rango de transacciones por `fecha_registro`, hash del lote, hash anterior y huella publicada | Evidencia tamper-evident: encadena lotes cada pocos segundos y publica la huella en S3 con Object Lock, en una cuenta AWS separada de auditoría |
| `entries` | Cada pata: cuenta, moneda, debe o haber, monto, saldo anterior y posterior (en cuentas de usuario) | Cada asiento suma cero por moneda; cada saldo de usuario se explica movimiento a movimiento |
| `balances` | Saldo confirmado y monto retenido en holds por cuenta de usuario, con versión | Leer saldos rápido; se actualiza en la misma transacción que las patas en cuentas de usuario (las cuentas de sistema calientes usan subcuentas particionadas o consolidación por lotes) |
| `holds` | Plata apartada: monto, vencimiento y estado (`activo`, `en_envio`, `capturado`, `liberado`, `vencido`) | Retener antes de pagar; capturar, liberar o vencer |
| `fotos_saldo` *(v2, M5–M6)* | Saldo confirmado de cada cuenta al cierre diario, **inmutable una vez cerrado el período contable** | Consultas históricas, conciliación y reportes de cierre con Finanzas sin reescribir historia cerrada |
| `periodos`* (v2, M5–6)* | Período contable por ledger y mes, con estado abierto o cerrado, quién lo cerró y cuándo | El ledger valida contra esta tabla: un confirmado con fecha\_efecto en un período cerrado se rechaza y el ajuste entra en el período abierto |
| `external_refs` | Referencia externa única por fuente (aviso del PSP, hash on-chain, orden del exchange) | Un aviso repetido no acredita dos veces; enlaza cada asiento con su origen |
| `outbox` | Eventos escritos en la misma transacción del asiento | Avisar por SNS + SQS a conciliación, AML, notificaciones y tesorería sin perder eventos |

**Chart of accounts.** Cada cuenta se identifica con una dirección jerárquica `grupo:dueño:moneda`, única en `accounts`. El último nivel es siempre la moneda: una cuenta tiene una sola moneda, y el ledger rechaza un posting en otra.

![Chart of accounts como árbol · rama, tipo y una cuenta de ejemplo](05-diagramas/04-chart-of-accounts.png)

*Chart of accounts como árbol · rama, tipo y una cuenta de ejemplo* · [SVG](05-diagramas/04-chart-of-accounts.svg) · [código fuente](05-diagramas/04-chart-of-accounts.jsx)

| Grupo | Patrón de dirección | Tipo y lado normal | Qué modela | Cuándo se mueve |
| --- | --- | --- | --- | --- |
| Custodia | `activo:custodia:{red}:{depositos, hot, warm, cold o cuarentena}:{moneda}` | Activo, debe | Saldo de cada wallet de custodia de Pampa: MPC en hot y warm, multisig en cold, direcciones de depósito y **wallet de cuarentena dedicada** para fondos retenidos por KYT | Sube con un depósito confirmado; barrido a hot o warm (nunca los fondos retenidos por KYT); baja cuando liquida un retiro; rebalanceo entre capas |
| Bancos y PSPs | `activo:banco:{pais}:{banco}:{moneda}`, `activo:psp:{nombre}:{moneda}` | Activo, debe | Saldo en las cuentas ómnibus y de PSP a nombre de Pampa | Sube con un depósito fiat verificado; baja cuando liquida un retiro fiat |
| Exchanges y OTC | `activo:exchange:{nombre}:{moneda}`, `activo:otc:{contraparte}:{moneda}` | Activo, debe | Saldo prefondeado en el exchange, o lo que debe el OTC hasta liquidar | Movimientos de tesorería y coberturas (1.6) |
| Usuarios | `users:{usuario}:{moneda}` | Pasivo, haber | Lo que Pampa le debe a cada usuario | Depósitos, retiros, swaps, P2P y tarjeta. Los holds van sobre esta cuenta |
| Por cobrar | `activo:por_cobrar:{usuario}:{moneda}` | Activo, debe | Lo que un usuario le debe a Pampa tras una reversa con la plata ya gastada | Contracargo, MED o clearing mayor al hold; se compensa con depósitos futuros o pasa a `gasto:perdidas` con doble aprobación |
| Tránsito de retiros | `transito:retiros:{rail o red}:{moneda}` | Pasivo, haber | Plata que ya salió del usuario y todavía no liquidó | Captura del hold (el PSP acepta o el MPC firma); se cierra al liquidar o con la reversa |
| Liquidaciones | `pasivo:liquidacion:procesador:{moneda}`, `pasivo:liquidacion:otc:{contraparte}:{moneda}` | Pasivo, haber | Plata que sigue en Pampa pero ya está comprometida con un tercero | Captura de tarjeta; operación pactada con el OTC; se cierra al pagar |
| Puente de cambio | `puente:fx:{moneda}` | Posición (patrimonio), sin lado fijo | Posición abierta de Pampa por los swaps | Cada swap; se cierra con la cobertura de tesorería |
| Ingresos | `ingreso:spread:{moneda}`, `ingreso:comisiones:{moneda}`, `ingreso:cobertura:{moneda}` | Ingreso, haber | Resultado del spread, las comisiones de retiro y las coberturas a favor | Cada swap, cada retiro con comisión y cada cobertura |
| Gastos | `gasto:red:{moneda}`, `gasto:psp:{nombre}:{moneda}`, `gasto:cobertura:{moneda}`, `gasto:perdidas:{moneda}` | Gasto, debe | Gas, comisiones de proveedores, coberturas en contra e incobrables | Retiros on-chain, cobros de PSP, coberturas y quebrantos |
| Impuestos y retenciones | `pasivo:impuestos:{pais}:{tipo}:{moneda}`, `gasto:impuestos:{pais}:{tipo}:{moneda}` | Pasivo (haber) y gasto (debe) | Impuestos transaccionales y retenciones bancarias locales (impuesto al cheque y SIRCREB/SIRCUPA en AR, IOF en BR, GMF 4x1000 en CO) | Débitos fiscales en cuentas ómnibus, retenciones sobre operaciones y pagos al fisco; evita falsos quiebres diarios en la conciliación |
| Control | `control:diferencias:{tipo}`, `control:sin_asignar:{rail}`, `control:retenido_aml:{moneda}`, `control:migracion` | Control, sin lado fijo | Plata real sin dueño o motivo claro todavía | Depósitos sin referencia, retenidos por KYT, diferencias de conciliación y la apertura de la migración; se cierran con doble aprobación |

**Principios y garantías**

| # | Garantía | Cómo |
| --- | --- | --- |
| 1 | Double-entry | Cada transacción suma cero en cada moneda, o no entra (CU8) |
| 2 | Append-only (immutable ledger) | Nada se edita. Un error se corrige con una reversa enlazada por `revierte_id` (CU15, CU18) |
| 3 | Integer amounts (minor units) | Montos en unidad mínima en `NUMERIC(38,0)` (`BigInteger` en Kotlin, string en las APIs JSON), con la precisión de cada moneda |
| 4 | Single-currency accounts | La moneda es el último nivel de la dirección; un posting en otra moneda se rechaza (CU8) |
| 5 | Idempotency | `Idempotency-Key` más hash canónico del pedido, única en la misma transacción del asiento. Misma clave con otros datos: error (CU1, CU14) |
| 6 | Atomic balance updates (cuentas de usuario) | En cuentas de usuario, el saldo (`balances`) y los movimientos (`entries`) se actualizan en la misma transacción de base, guardando saldo anterior y posterior. En cuentas de sistema calientes (`puente:fx`, `ingreso:spread`) no se actualiza una fila única en línea: usan subcuentas particionadas (*sharding*) o consolidación asíncrona por lotes, para no serializar a 900 TPS |
| 7 | Short locks (row lock en cuentas de usuario) | En cuentas de usuario, cada escritura toma `SELECT ... FOR UPDATE` en orden determinístico de `account_id`, sin deadlocks. Las cuentas de sistema no se bloquean (CU2, CU11) |
| 8 | Two-phase transfers (hold y capture) | El hold aparta, `en_envio` impide que venza durante el envío, la captura pasa a tránsito y la liquidación cierra tránsito contra activo (CU2, CU5, CU12) |
| 9 | Non-negative balances | Validado en el ledger: ninguna cuenta de usuario queda negativa. Ante la reversa de un ingreso ya gastado (MED, contracargo o reorg) o un clearing mayor al hold, se debita hasta cero y el faltante pasa a `activo:por_cobrar` (CU13, CU16) |
| 10 | Bitemporal y cierres inmutables | `fecha_efecto` y `fecha_registro`. No se aceptan confirmados con efecto futuro. Los períodos ya cerrados con Finanzas, marcados en la tabla de períodos, **nunca se reescriben**: un ajuste con efecto pasado se asienta en el período abierto con `fecha_efecto` informativa y aparece en el reporte de variaciones (CU15) |
| 11 | Transactional outbox | Eventos escritos en la misma transacción del asiento. Los consumidores toleran duplicados y desorden (CU19) |
| 12 | Hash chain (tamper-evident log, v2) | Cadena de hashes por lotes ordenados por `fecha_registro`, con huella en S3 Object Lock en la cuenta AWS de auditoría (CU19) |
| 13 | External references (traceability) | Cada asiento guarda su referencia externa, única por fuente (`external_refs`) (CU1, CU3) |

**Trade-offs**

| Decisión | Trade-off | Mitigación |
| --- | --- | --- |
| Synchronous ledger sobre **RDS Postgres Multi-AZ** | Si cae el primario hay una ventana de failover de unos 60 segundos en la que se frenan retiros, swaps, P2P y autorizaciones de tarjeta; además Multi-AZ duplica el costo de cómputo de la instancia | **RPO = 0** (replicación síncrona entre zonas, cero pérdida de transacciones confirmadas), failover automático, backups y PITR con restauración mensual probada. Si el ledger no responde durante el failover, los depósitos se encolan con su `fecha_efecto` y se reintentan, y los retiros devuelven un error transitorio seguro |
| Segundo runtime (Kotlin/JVM) solo en `Money Core` | Dos stacks que mantener en CI/CD y observabilidad | Acotado a los 3 servicios críticos de dinero (`Ledger`, `Retiros`, `Depósitos`), con el Staff y los primeros seniors contratados en JVM y pagos. El resto de la organización sigue en TypeScript/Node |
| Cuentas de sistema en cada asiento | Hot accounts: `puente:fx` y similares concentran escrituras | Sin row lock, sin actualización síncrona sobre una fila única de `balances` y sin validación de no negativo; usan subcuentas particionadas (*sharding*) o saldo consolidado por lotes |
| Fee bumping y gas on-chain | Reemplazar una transacción on-chain puede costar más que el fee estimado | En retiros de tokens (por ejemplo USDT sobre Ethereum) el usuario paga comisión en la moneda retirada (`ingreso:comisiones:USDT`) con margen, y Pampa absorbe el gas real en moneda nativa (`gasto:red:ETH`). La retención de gas con devolución del remanente aplica solo cuando el retiro y el gas comparten moneda nativa (ETH o BTC) |
| Backdated entries y cierres contables | Recalcular fotos cerradas invalida estados financieros ya auditados | Períodos cerrados inmutables: el ajuste exige doble aprobación, entra en el período abierto con `fecha_efecto` pasada y genera un anexo de ajustes |
| Eventos por SNS + SQS | Eventual consistency en los consumidores | La app y los controles leen el saldo del ledger, nunca de los eventos; los consumidores son idempotentes y descartan versiones viejas |

## 1.4 Reintentos en integraciones

**Problema hoy: non-idempotent retries.** Cuando un PSP o un banco da timeout, Pampa lo trata como fallido y reenvía, y genera pagos duplicados: la evidencia son los 340 dobles pagos. **Regla:** cada operación externa lleva una clave de idempotencia propia, igual en cada intento, y ante un timeout se consulta el estado antes de reintentar.

| Operación | Qué puede salir mal | Qué hace Pampa si no hay respuesta | Cuándo vuelve a intentar | Paso a paso |
| --- | --- | --- | --- | --- |
| Retiro fiat (PSP o banco) | Pagar dos veces el mismo retiro (340 casos) | Envía el retiro con su id como referencia y consulta al PSP si el pago existe | Con el mismo id si el PSP deduplica; si no, solo tras confirmar que no existe y vencida la ventana de procesamiento | CU2, CU14 · S3 · E1 |
| Retiro por otro PSP del mismo país (failover) | Que salgan los dos pagos | No usa el segundo PSP mientras el primero siga en estado `desconocido` | Solo cuando el primero confirmó rechazo o anulación | Sin diagrama propio |
| Compra o venta de tesorería (exchanges y OTC) | Comprar o vender dos veces | Cada orden lleva `clientOrderId` propio; consulta por ese id | Nunca una orden nueva sin confirmar el estado de la anterior | CU10 · S9 |
| Retiro on-chain en Ethereum, Polygon y Arbitrum | Mandar la plata dos veces | Nonce reservado por envío; consulta por nonce y hash | Reenvía la misma transacción o la reemplaza con el mismo nonce y más fee; nunca un nonce nuevo sin confirmar la caída | CU5, CU14, CU17 · S4 · S13 · E2 |
| Retiro on-chain en Tron | Mandar la plata dos veces | La transacción firmada expira sola (`expiration`); se consulta hasta el vencimiento | Firma un nuevo intento solo después del vencimiento | CU17 · S13 |
| Retiro on-chain en Bitcoin | Mandar la plata dos veces | Consulta por txid | El reemplazo (RBF) gasta los mismos UTXO: solo una transacción puede confirmar | CU17 · E2 |
| Avisos entrantes (PSPs, procesador de tarjetas) | Acreditar dos veces | Registra el id externo en `external_refs` con constraint único | Un aviso repetido devuelve el resultado original | CU1, CU12 · S1 · S11 |

Mecánica común:

- **Backoff exponencial con jitter** y tope de intentos; al agotarse, el caso pasa a una cola manual con dueño y SLA.
- **Circuit breaker por proveedor:** si un PSP supera el umbral de error, los pagos *nuevos* se derivan al segundo PSP del rail; los que están en vuelo se siguen consultando contra el primero.
- **Bitácora inmutable de intentos** (request, response, timestamp) para soporte, auditoría SOC 2 y trazabilidad regulatoria.
- **Prueba obligatoria en CI:** simulador de PSP que paga y responde timeout; el gate solo pasa con cero dobles pagos.

**Diagramas del flujo de reintentos:** S3, S9, E1, E2 y E6.

## 1.5 Ciclo de vida de depósitos y retiros

Los estados de dominio viven en los servicios de Depósitos o Retiros; el ledger registra únicamente movimientos de dinero. Cada transición lleva su clave de idempotencia, y un proceso revisa cada hora las operaciones estancadas en estados intermedios.

**Depósitos**

El usuario dispone de un depósito solo tras la verificación: en fiat, la confirmación consultada al PSP; en crypto, al alcanzar la finalidad o las confirmaciones de la tabla. Paso a paso: fiat en CU1 y CU3, S1, S8 y E3; on-chain en CU4, CU6 y CU7, S2 y E4.

| Tipo | Estado | Qué lo dispara | Qué ve el usuario | En el ledger |
| --- | --- | --- | --- | --- |
| Fiat (CVU, PIX, SPEI, PSE/Transfiya, TEF) | avisado | Aviso del PSP | Nada todavía | Nada. El id del aviso es único en `external_refs` |
| Fiat | verificado y acreditado | La consulta al PSP confirma el aviso | Saldo disponible | `activo:psp` a `users:{usuario}:{moneda}`, confirmado. Sin referencia de usuario: `control:sin_asignar` |
| Fiat | conciliado | Cruce contra el extracto bancario o el reporte del PSP | Sin cambios | Nada |
| On-chain | detectado | El monitor ve la transacción, validada por el segundo proveedor RPC | Nada todavía | Nada |
| On-chain | en_camino | Entra en un bloque | Depósito en camino, no disponible | Nada. Vive en Depósitos |
| On-chain | en_revision | Llegó a las confirmaciones pero el KYT de origen dio alerta | Depósito retenido en revisión | `activo:custodia:{red}:depositos` (o `:cuarentena`) a `control:retenido_aml`: cuadra con la cadena, pero no acredita al usuario y **nunca se barre a hot o warm** |
| On-chain | acreditado | Llega a las confirmaciones o la finalidad de su red y el KYT da limpio | Saldo disponible | `activo:custodia:{red}:depositos` a `users:{usuario}:{moneda}`, confirmado |
| On-chain | descartado | Reorg antes de las confirmaciones | Desaparece de "en camino" | Nada: el ledger nunca lo anotó |
| On-chain | conciliado | Cruce contra la cadena | Sin cambios | Nada |

**Confirmaciones por red.** Hoy Pampa acredita con 1 confirmación en todas las redes. Polygon PoS sufrió un reorg de 157 bloques en febrero de 2023 ([Protos](https://protos.com/polygon-hit-by-157-block-reorg-despite-hard-fork-to-reduce-reorgs)): usar un conteo bajo fijo, como 50 bloques, deja expuesto al riesgo de reorg profundo si un atacante parte un monto grande en varios depósitos por debajo del corte.

**Regla reforzada:**

1. En **Polygon PoS, Tron y Arbitrum** se espera **finalidad real de red** para *todos* los montos. En Polygon PoS el último **milestone finalizado** tarda segundos o pocos minutos y elimina el riesgo de reorg de 157 bloques incluso en montos chicos.
2. En **Bitcoin y Ethereum**, el corte de **USD 10.000 se calcula por monto acumulado por usuario en una ventana móvil de 1 hora**, para que no sirva partir USD 50.000 en depósitos de USD 9.500 y esquivar la finalidad.

| Red | Montos chicos (menos de USD 10.000 acumulados en 1 h) | Montos altos (USD 10.000 o más acumulados en 1 h) | Referencia |
| --- | --- | --- | --- |
| Bitcoin | 4 confirmaciones | 6 confirmaciones | [Circle Mint](https://developers.circle.com/circle-mint/blockchain-confirmations) usa 4; 6 es el estándar para montos altos |
| Ethereum | 12 confirmaciones (unos 3 min) | Bloque `finalized` (unos 13 min) | [Circle Mint](https://developers.circle.com/circle-mint/blockchain-confirmations); finalidad de Ethereum en [Arbitrum docs](https://docs.arbitrum.io/how-arbitrum-works/reference/finality-and-reorgs) |
| Polygon PoS | Último milestone finalizado (finalidad Heimdall/Bor) | Último milestone finalizado | Cierra la exposición a reorgs profundos, como el de 157 bloques, para cualquier monto; Circle Mint opera por milestones |
| Tron | 19 (bloque solidificado) | 19 (bloque solidificado) | 19 de 27 productores: ya es final ([TRON docs](https://developers.tron.network/docs/blocks)) |
| Arbitrum One | Bloque `finalized` | Bloque `finalized` | El lote está publicado y finalizado en L1 Ethereum ([Arbitrum docs](https://docs.arbitrum.io/how-arbitrum-works/reference/finality-and-reorgs)) |

Si el nodo propio y el segundo proveedor RPC divergen en altura o hash de cadena, se pausan automáticamente las acreditaciones de esa red y se dispara una alerta.

**Retiros**

Al pedir el retiro, el monto deja de estar disponible de inmediato. Antes de llamar al PSP o al MPC, el hold pasa a `en_envio` y no vence. Paso a paso: fiat en CU2, CU14 y CU15, S3, S7 y E1; on-chain en CU5 y CU17, S4, S13 y E2; el hold en E6.

| Estado | Qué lo dispara | Qué ve el usuario | En el ledger |
| --- | --- | --- | --- |
| pedido | El usuario pide el retiro (clave única) | Retiro en proceso | Nada |
| retenido | Pedido válido | Baja el disponible | Hold `activo` sobre `users:{usuario}:{moneda}` |
| aprobado | Pasa el motor de controles (límites, fraude, KYT, AML). Monto alto: doble aprobación | Retiro en proceso | El hold pasa a `en_envio` antes de llamar al PSP o al MPC |
| en_transito | Fiat: el PSP acepta. On-chain: el MPC firma y transmite | Retiro enviado | El hold se captura a tránsito |
| transmitido e incluido (on-chain) | Transmisión y entrada en un bloque | Retiro enviado | Nada |
| desconocido | Timeout del PSP o del nodo | Retiro en proceso | Nada. El hold sigue `en_envio` y no vence. Se consulta por clave (1.4) |
| rechazado | Los controles, el PSP o la política del MPC rechazan antes de salir | Rechazado; el disponible vuelve | Se libera el hold. Si ya había salido: reversa con `revierte_id` |
| liquidado | Fiat: confirmación o extracto del PSP. On-chain: confirmaciones o finalidad | Retiro completado | El tránsito pasa a activo |
| conciliado | Cruce contra el extracto o la cadena | Sin cambios | Nada |

![Ciclo de vida de un retiro · fiat y on-chain](05-diagramas/05-ciclo-de-vida-retiro.png)

*Ciclo de vida de un retiro · fiat y on-chain* · [SVG](05-diagramas/05-ciclo-de-vida-retiro.svg) · [código fuente](05-diagramas/05-ciclo-de-vida-retiro.jsx)

## 1.6 Swaps fiat/crypto

El usuario opera a precio fijo (RFQ) contra el inventario de Pampa, y tesorería cubre después la posición neta. Paso a paso: CU8, CU9 y CU10, S5, S9 y E5.

**Cotización.** El precio de referencia sale de un libro consolidado en memoria alimentado por WebSocket de los dos exchanges y el OTC, descartando fuentes con más de 2 s de atraso o desvíos fuera de banda, y mirando la profundidad real para el monto pedido. Sobre un umbral de monto se solicita RFQ firme al OTC antes de cotizar. Encima va un spread dinámico por par, monto y volatilidad. Los pares fiat de LatAm se construyen en dos patas (cripto/USDT y USDT/moneda local), sumando el costo de fondeo fiat.

**Vencimiento.** Cada cotización guarda id, precio, monto y vencimiento corto, de segundos. El usuario acepta citando ese id, que es la clave de idempotencia. Si venció, se recotiza.

**Límites de posición y liquidez de fin de semana.** Cada moneda tiene un límite blando, que ensancha el spread, y un límite duro con corte unilateral, que frena solo el lado que aumenta la exposición. **Aclaración operativa LatAm:** aunque los rieles minoristas locales (CVU, PIX, SPEI) liquidan 24/7, el **fondeo corporativo bancario, las transferencias en USD y las mesas OTC** cierran los fines de semana y feriados, y atrapan inventario en moneda local hasta el día hábil siguiente; por eso los límites de posición se ajustan a la baja y el spread se ensancha los fines de semana, para reflejar el costo de liquidez y de cobertura diferida.

**Ejecución y ejemplo.** Compra de 100 USDT con ARS, cotización 1.500 ARS por USDT, referencia 1.485:

| Cuenta | Debe | Haber |
| --- | --- | --- |
| `users:{usuario}:ARS` | 150.000 ARS |  |
| `puente:fx:ARS` |  | 148.500 ARS |
| `ingreso:spread:ARS` |  | 1.500 ARS |
| `puente:fx:USDT` | 100 USDT |  |
| `users:{usuario}:USDT` |  | 100 USDT |

**Ejemplo de rebalanceo: tesorería compra 50.000 USDT en el Exchange A a 1.490 promedio**, contra una referencia acumulada de 1.485:

| Cuenta | Debe | Haber |
| --- | --- | --- |
| `activo:exchange:A:USDT` | 50.000 USDT |  |
| `puente:fx:USDT` |  | 50.000 USDT |
| `puente:fx:ARS` | 74.250.000 ARS |  |
| `gasto:cobertura:ARS` | 250.000 ARS |  |
| `activo:exchange:A:ARS` |  | 74.500.000 ARS |

Ambos puentes vuelven a cero y el reporte separa `ingreso:spread` (unos 750.000 ARS) de `gasto:cobertura` (250.000 ARS).

**Valuación de `puente:fx` ante netting de flujos opuestos.** Cuando compras y ventas opuestas de usuarios se netean sin disparar cobertura externa, la posición crypto vuelve a cero pero queda un saldo residual en moneda local en `puente:fx`, que es PnL de inventario por diferencia de tasas de referencia. El motor aplica **costo promedio ponderado (WAC)** y ejecuta un asiento diario o mensual de revaluación (*mark-to-market*) contra `ingreso:cobertura` o `gasto:cobertura`, para que los cierres contables no acumulen residuos.

**Fase 2, después del corte del ledger:** skew dinámico de spread por inventario y detección de arbitraje de latencia, con markout a 5 s y 30 s degradando la cotización a las cuentas con ganancia sistemática.

**Por qué así y alternativas:**

| Decisión | Definido | Alternativa | Por qué |
| --- | --- | --- | --- |
| Contraparte | Principal model (inventario propio) | Agency model (orden por swap) | Desacopla latencia y caídas de exchanges; netea compras y ventas opuestas. Costo: riesgo de inventario, acotado por límites |
| Precio | Firm quote (RFQ) de pocos segundos | Indicativo a precio de mercado | Certidumbre exacta para el usuario; el riesgo lo cubre el spread |
| Referencia | Dos exchanges y el OTC, por profundidad | Un solo exchange al top of book | Evita slippage en montos grandes y un punto único de falla |
| Registro | Un asiento atómico vía `puente:fx` | Dos transacciones separadas | Atomicidad total y posición abierta visible directo en el balance de `puente:fx` |
| Cobertura | Netting por umbral o tiempo | Cobertura 1 a 1 | Menor costo de comisiones y de ejecución |

## 1.7 Conciliación automática

| Contra qué | Qué se compara | De dónde sale el dato | Frecuencia |
| --- | --- | --- | --- |
| Banco sponsor por país | Extracto contra `activo:banco:{pais}:{banco}:{moneda}`, por referencia | Archivo diario o API | Diaria (T+1); intradía si hay API |
| PSPs (dos por país) | Pagos, cobros, comisiones y liquidaciones al banco (N a 1) | API de estado y reporte diario | Continua, con cierre diario |
| Exchanges y OTC | Ejecuciones por `clientOrderId` y saldos contra `activo:exchange:*` y `activo:otc:*` | API de ejecuciones y saldos; confirmaciones del OTC | Continua |
| Blockchain | Saldo de cada wallet contra `activo:custodia:*`; depósitos y retiros por hash, y gas | Nodo propio y segundo proveedor RPC | Continua: una salida on-chain sin asiento ni hold `en_envio` dispara alerta SEV1 inmediata, con una ventana corta de gracia por transmisión |
| Procesador de tarjeta | Archivo de clearing contra capturas y `pasivo:liquidacion:procesador` | Archivo diario | Diaria |
| Interna | Saldos guardados contra la suma de `entries`; activos = pasivos + patrimonio | Réplica del ledger | Diaria |

**Aislamiento y evidencia.** Conciliación lee únicamente de una **réplica física dedicada** del ledger, nunca del primario, y archiva el payload crudo de cada fuente externa con su hash SHA-256 en almacenamiento inmutable para auditoría. El cruce corre en dos pasadas: primero por referencia exacta y después, para los extractos que truncan referencias, por monto, fecha y origen. Cada diferencia cae en `control:diferencias:{tipo}` con dueño y antigüedad.

**Plan de saneamiento para el 0,4% en ARS y auditoría base multi-moneda (contabilidad y solvencia):**

1. **Reconstrucción histórica multi-moneda (M1–M2):** además de investigar el 0,4% ya conocido en ARS, en M1–M2 se corre una auditoría base manual asistida por scripts sobre extractos de banco sponsor, PSPs y wallets, sin esperar al servicio de Conciliación, que recién se construye en M1–M3. Cubre **BRL, MXN y wallets crypto** antes del asiento de apertura en M5, para no importar quebrantos ocultos al Ledger. En ARS se cruzan extractos del banco sponsor y de los PSPs desde el último cierre limpio, o los últimos 12 meses, contra `balance`, clasificando dobles pagos (los 340 casos son la principal hipótesis), comisiones, impuestos y retenciones no registrados, devoluciones y redondeos. Para los 340 casos se evalúa primero la recuperación o la compensación contra saldos vigentes del usuario, antes de reconocer incobrabilidad.
2. **Aislamiento en la apertura:** lo explicado se corrige; lo no explicado entra al ledger en `control:migracion` con dueño y plazo de cierre, nunca escondido en saldos de usuarios.
3. **Política de solvencia:** si el análisis confirma un **quebranto real irrecuperable** en ARS o en cualquier otra moneda (pasivos con usuarios mayores que el efectivo o el crypto real en banco, PSP o custodia), el **CFO y el board deben fondear o capitalizar el faltante desde el patrimonio de Pampa**, registrando la pérdida en `gasto:perdidas`, antes del cierre de auditoría, para garantizar el respaldo del 100% de los fondos de usuarios.

## 1.8 Plan de migración del ledger

**Principio rector: primero frenar la hemorragia, después migrar sin validación circular y sin romper pools compartidos.**

El roadmap de migración corre en **9 meses**: diseño SQL y contratos en M1, construcción del Ledger v1 en M2–M4, sombra y v2 en M5–M6, corte por país en M7, y borrado de la columna vieja más extracción a RDS dedicado en M8–M9.

![Plan de migración del ledger · 9 meses](05-diagramas/06-plan-migracion-ledger.png)

*Plan de migración del ledger · 9 meses* · [SVG](05-diagramas/06-plan-migracion-ledger.svg) · [código fuente](05-diagramas/06-plan-migracion-ledger.jsx)

**Detalle por fase**

| Fase | Cuándo | Qué se hace | Métricas de salida | Rollback |
| --- | --- | --- | --- | --- |
| 0. Frenar el daño (independiente del ledger) | M1–M2 | Clave única por retiro, estado `desconocido` y consulta antes de reintentar; apagar los reintentos ciegos; acreditar depósitos on-chain con finalidad o confirmaciones por red; primer cruce de conciliación contra bancos, PSPs y cadenas en todas las monedas, manual y asistido por scripts, mientras se construye el servicio de Conciliación (en producción, solo lectura, al cierre de M3) | `DPN = 0`; `CDA` diaria desde M3; cruce manual desde M1 | Flags independientes por cambio |
| 1. Instrumentación contable del monolito | M1–M2 | Refactorizar los **6 flujos que mueven dinero** en el monolito (depósitos, retiros, swaps, P2P, tarjeta y ajustes) para que pasen por un único gateway `moverDinero()`, que emite eventos contables estructurados (con tipo de plantilla, contrapartidas y referencia externa) en una tabla `outbox`, en la misma transacción SQL. En paralelo se diseña el esquema SQL del Ledger y la integración de **holds para Tarjeta** | `UDB = 0` (bloqueado en CI y por trigger o test); `EPC = 100%` | Apagar la publicación del outbox no afecta el flujo actual |
| Construcción del Ledger v1 | M1 (diseño) y M2–M4 (build) | Diseño de esquema SQL y contratos en M1; servicio Ledger v1 en Kotlin (JVM) en M2–M4, alineado al ingreso del Staff y los seniors JVM, desplegado en su **propio schema aislado con credenciales propias dentro de la instancia RDS Multi-AZ del core**: doble partida, holds, idempotencia, outbox, `external_refs`, locks cortos y pruebas de propiedades más carga a 900 TPS | `INV = 100%`; `CDP` (900 TPS) superada | Sin tráfico productivo todavía |
| 2. Sombra, Ledger v2 e integración de holds de Tarjeta | M5–M6 | El Ledger arranca con el asiento de apertura (CU20) desde un snapshot consistente en solo lectura y consume el `outbox` del monolito. Se suma la v2 (hash chain y fotos inmutables). Se reescribe la integración de **Tarjeta** para probar autorizaciones contra holds del Ledger en sombra, con menos de 300 ms p99. **Validación no circular:** además de comparar saldos contra el monolito (`DSE = 0`), la conciliación cruza el Ledger directamente contra extractos externos (bancos, PSPs, cadena) y corre escenarios sintéticos de holds y concurrencia que el monolito no soporta | `DSE = 0` durante 2 meses, con al menos un cierre mensual y una liquidación de tarjeta; conciliación externa desde el Ledger mejor que la del monolito; latencia de holds de Tarjeta menor a 300 ms p99 | El sistema viejo sigue siendo fuente de verdad; el ledger se puede reconstruir desde cero |
| 3. Lecturas desde el ledger | M7 (primera mitad) | La app lee saldos desde el ledger por porcentaje de usuarios y por país, del más chico al más grande | `DSE = 0`; `TSS` sin suba contra la línea base | Flag por usuario o por país |
| 4. Escrituras en el ledger (atomicidad dentro del Ledger) | M7 (segunda mitad) | **Corte por país**, del más chico al más grande, sin downtime ni dual-write: el Ledger pasa a decidir holds (incluida Tarjeta), no negativo e idempotencia. Las operaciones de pools compartidos (crypto, exchanges, `puente:fx`) y el P2P entre países se resuelven en una sola transacción dentro del Ledger, sin 2PC ni dual-write, mientras conviven países migrados y no migrados. El schema aislado comparte instancia RDS con el monolito por costo y operación, no para dar atomicidad entre los dos | `INV = 100%`; `CDA` diaria desde el Ledger; `CDP` superada; latencia de tarjeta menor a 300 ms p99 | Flag por país; la columna `balance` se mantiene como proyección derivada durante la transición |
| 5. Apagar lo viejo y separar la instancia RDS | M8–M9 | Se borra la columna `balance` tras al menos un cierre mensual limpio firmado con Finanzas; una vez que el monolito deja de tocar `balance`, se migra el schema del Ledger a su **instancia RDS Multi-AZ física dedicada vía replicación lógica de Postgres**, sin downtime. Colombia (Q3) y Chile (Q4) nacen directo sobre el Ledger | `LCV = 0` antes de borrar; replicación lógica y cutover físico validados | Ya no aplica sobre `balance` |

| Sigla | Métrica | Meta |
| --- | --- | --- |
| DPN | Dobles pagos nuevos desde el cambio | 0 |
| CDA | Conciliación diaria automática contra bancos, PSPs y cadena | Todos los días desde M3 (manual desde M1) |
| UDB | `UPDATE`s directos a `balance` fuera de `moverDinero()` | 0 |
| EPC | Eventos contables estructurados en el outbox por cambio de saldo | 100% |
| DSE | Diferencias sin explicar entre el saldo viejo y el ledger, por usuario y moneda | 0 durante 2 meses |
| TSS | Tickets de soporte por saldos | Sin suba contra la línea base |
| INV | Invariantes contables (suma cero, no negativo, ecuación patrimonial) | 100% en verde |
| CDP | Prueba de carga del Ledger al doble del pico objetivo (900 TPS) | Superada antes de la fase 4 |
| LCV | Lecturas restantes de la columna vieja `balance` | 0 antes de borrarla |

**Cómo se garantiza la correctitud antes del corte, evitando la validación circular:**

1. **Validación contra la realidad externa:** la conciliación cruza los asientos del Ledger en sombra directo contra extractos de bancos, PSPs, tarjeta y blockchain, no solo contra el monolito.
2. **Sombra en cero y replay:** 2 meses de `DSE = 0` y replay de la historia reciente con las plantillas v1.
3. **Pruebas de propiedades y concurrencia (Kotest/jqwik):** miles de secuencias aleatorias concurrentes que validan que ningún hilo viole la suma cero, el no negativo o el `en_envio`.
4. **Chaos y fallas provocadas:** simulador de timeouts de PSP, failover forzado de RDS Multi-AZ validando RPO = 0, y caídas del consumidor del outbox sin pérdida ni duplicación.
5. **Carga y latencia:** 900 TPS en el Ledger (M4), prueba de autorización de tarjeta con menos de 300 ms p99 (M6) y carga end-to-end (Q3).

## 1.9 Build vs buy

Se construye lo que es núcleo diferencial y margen de Pampa; se compra criptografía de alto riesgo, compliance multipaís y commodities operativos.

| Pieza | Decisión | Justificación |
| --- | --- | --- |
| Tarjeta | Mantener el procesador actual, reescribiendo solo la integración a holds en M5–M7 | Funciona, y cambiar de procesador en el año 1 agrega riesgo innecesario |
| Ledger y motor de asientos | **Construir en Kotlin (JVM) sobre RDS Postgres Multi-AZ** | Es el corazón del negocio; migración por fases y plantillas adaptadas a Pampa, sin lock-in de terceros. [Opciones open source](04-anexo.md#ledgers-open-source-y-competidores) y [comparativa de stack](04-anexo.md#evaluación-de-stack-para-el-ledger-kotlin-vs-typescript-vs-go) en el Anexo |
| Conciliación | Construir sobre la réplica dedicada del ledger (evaluar un SaaS tipo Simetrik si escalan a más de 15 fuentes) | Con `external_refs` en cada asiento, el motor de cruce es acotado y auditable |
| Cotizador y tesorería | Construir | Es donde vive el spread y el margen financiero |
| Fraude pre-transacción | Comprar señales de dispositivo y ATO (por ejemplo SEON, Sardine o Incognia) más motor de reglas propio en memoria | El fraude de LatAm (emuladores, ATO, mulas en PIX, CVU y SPEI) exige inteligencia de dispositivo; las reglas propias permiten iterar en horas y cumplir los 300 ms p99 de tarjeta |
| Nodos blockchain | Mixto: nodo propio y proveedor RPC comercial | Dos fuentes independientes para detectar desvíos y reorgs |
| Custodia crypto | Comprar plataforma MPC con motor de políticas para hot y warm (por ejemplo Fireblocks, BitGo o Cobo), con cold en multisig propio | Con medio ingeniero de seguridad hoy, un MPC propio es suicidio técnico; además acelera los controles para SOC 2 |
| KYC | Comprar (por ejemplo Sumsub, Onfido o Truora) | Cobertura documental de los 5 países (AR, BR, MX, CO, CL) |
| KYT on-chain | Comprar (Chainalysis, TRM Labs o Elliptic) | Inteligencia de atribución on-chain imposible de construir en casa |
| Monitoreo AML fiat y casos | Comprar la herramienta de casos y reglas, y construir la ingestión desde el outbox del ledger | Permite llegar a reportes en 24 hs sin construir un case manager desde cero |
| Observabilidad y guardias | Comprar (por ejemplo Datadog o Grafana Cloud, con PagerDuty u Opsgenie) | Necesario desde el mes 1 para el on-call formal y la evidencia SOC 2 |

*Proveedores nombrados: ilustrativos.*
