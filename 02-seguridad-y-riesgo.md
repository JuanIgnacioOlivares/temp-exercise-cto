[← Volver al README](README.md)

# 2. Seguridad y riesgo (Parte 2)

## 2.1 Modelo de custodia

Hoy: una clave por hot wallet en KMS con acceso de dos ingenieros; 85% de los fondos en hot; la cold la opera solo el CFO con una hardware wallet.

| Capa | Objetivo de fondos crypto | Tecnología | Quién firma | Sube hacia | Baja hacia |
| --- | --- | --- | --- | --- | --- |
| Direcciones de depósito | Transitorio (barrido periódico) | MPC | Automático por política | — | Barrido automático a hot, o a warm si la hot está en su tope, **excepto los depósitos retenidos por KYT**, que quedan aislados en su dirección o pasan a una **wallet de cuarentena dedicada** (`activo:custodia:{red}:cuarentena`) para no contaminar la liquidez operativa |
| Hot | **2%** (unos 2 días de salidas netas en operación normal) | MPC online | Automática dentro de los topes del motor de políticas, exigiendo hold vigente y aprobación del motor de controles | Retiros de usuarios | Excedente automático, solo a la dirección fija de warm |
| Warm | **8%** (unos 7 días de salidas netas normales) | MPC | Doble aprobación de Tesorería para subir; la bajada es automática | Repone la hot | Excedente automático, solo a la dirección fija de cold |
| Cold | **Mínimo 90%** | Multisig **3 de 5** con hardware wallets propias, fuera del proveedor MPC (Safe en EVM; multisig nativo en BTC y Tron) | **Quórum 3 de 5 operativo y ejecutivo, sin miembro del board:** CTO, CFO, CEO, Head of Security y Head of Treasury/Operaciones | Solo a warm, en ventanas programadas | — |

**Decisiones operativas clave:**

- **Por qué no un miembro del board en la cold wallet:** un director externo no tiene disponibilidad operativa para firmar rebalanceos con hardware wallet y validación de calldata, ni debe asumir responsabilidad operativa diaria. Los 5 firmantes son ejecutivos y líderes internos con segregación de funciones. El protocolo documenta **rotación de firmantes ante salidas** (ceremonia de reemplazo en 5 días hábiles o menos), custodia geográfica separada de los respaldos físicos (cajas de seguridad en distintas ubicaciones) y simulacro semestral de recuperación.
- **Política de liquidez ante estrés de fin de semana, para evitar el "corralito":** en LatAm un viernes de salto cambiario puede multiplicar los retiros por 5 o por 10. La salida diaria de warm a hot opera en **dos bandas**:
  - *Banda normal:* hasta 1 vez el objetivo de hot por día, con aprobación de 2 personas de Tesorería.
  - *Banda de contingencia de liquidez:* hasta **3 veces el objetivo de hot** en el día (hasta un 6% del inventario crypto), con aprobación reforzada **2 de 3 entre CFO, CTO y Head of Security**, y restringida estrictamente en la política MPC a la dirección fija de la hot wallet. Así se absorben picos extremos de fin de semana sin depender de una ceremonia de emergencia en cold, y sin abrir la puerta a drenar la warm hacia destinos externos.
- **El firmante nunca confía solo en la base:** políticas independientes en el proveedor MPC (whitelists, timelocks a direcciones nuevas, tope horario por wallet y por red).
- **Cero firma a ciegas:** validación en la pantalla del hardware device y simulación independiente del calldata antes de cada firma de cold.
- **Tron:** se valida la compatibilidad operativa del multisig nativo de Tron con las hardware wallets elegidas; plan B, un segundo custodio independiente exclusivo para la cold de Tron.
- **Contención realista en las semanas 1 a 3, sin improvisación peligrosa:**
  - *Semana 1 (contención inmediata sin riesgo de pérdida operativa):* reducir la exposición en hot transfiriendo los excedentes a la **cold existente del CFO**, bajo protocolo presenciado y verificado en vivo por dos ejecutivos (CTO y CFO), restringir los accesos IAM de KMS, activar topes horarios estrictos y doble aprobación manual sobre los retiros altos.
  - *Semanas 2 y 3 (transición segura):* una vez recibidas las hardware wallets, adquiridas **directamente al fabricante con verificación de cadena de suministro** y nunca a revendedores locales, se constituye un multisig transitorio 2 de 3 con seed nuevo (CTO, CFO, CEO), probado con montos chicos en las 5 redes, hasta completar el MPC (M2) y el 3 de 5 definitivo (M3).

## 2.2 Controles sobre movimientos de fondos

**Controles de dinero**

| Control | Qué hace | Dónde se aplica |
| --- | --- | --- |
| Límites, velocidad, fraude y KYT | Evalúa cada retiro antes de firmar | Motor de controles |
| Retiros de alto monto | Doble aprobación sobre un umbral por país y activo, definido con CFO y Compliance en M1 | Motor de controles |
| Topes del firmante | Whitelists, demora para direcciones nuevas, tope horario por wallet | Plataforma MPC |
| Segregación de funciones | Quien tiene acceso a producción no puede aprobar ni mover fondos | Roles MPC, AWS IAM y Ledger |
| Asientos de ajuste | Doble aprobación obligatoria | Ledger |
| Acceso a producción | Just-in-time: se pide, se aprueba, vence solo y queda la sesión grabada; cero acceso permanente | AWS (IAM Identity Center / PAM) |
| Controles equivalentes en fiat | Cuenta operativa acotada por PSP, límites de transferencia configurados en el PSP o el banco sponsor, mTLS e IP allowlisting | PSP y banco sponsor |
| Cambios de política MPC y de firmantes | Quórum 3 de 5 más timelock de 24 a 48 hs. Los límites operativos intradía: 2 de 3 entre Riesgo, Tesorería y Seguridad | Plataforma MPC y cold multisig |
| Cambio de credenciales o de 2FA | Cooldown de retiros de 24 a 48 hs para frenar la toma de cuentas (ATO) | Motor de controles |
| Reanudar retiros tras un kill-switch | Requiere 2 personas, una obligatoriamente de Seguridad | Motor de controles |

**Controles base para SOC 2 (arrancan en el mes 2, auditables desde M7):**

| Control | Evidencia |
| --- | --- |
| Revisión trimestral de accesos | Registro fechado y firmado por el dueño del sistema |
| Altas y bajas de accesos | Ticket aprobado previo al alta; revocación el mismo día del offboarding |
| Gestión de cambios | PR con code review obligatorio, CI/CD con tests pasando y logs inmutables; los hotfixes, con aprobación posterior documentada |
| Logs centralizados | Enviados en tiempo real a una cuenta AWS separada de seguridad, con retención inmutable |
| Gestión de proveedores críticos | Revisión anual de los reportes SOC 2 o ISO de AWS, MPC, KYC, KYT y el procesador |

## 2.3 Fraude y AML

El `outbox` del ledger alimenta el monitoreo en tiempo real vía SNS + SQS. Las reglas previas bloquean en el `Motor de controles`; las posteriores alertan y crean casos en la herramienta AML.

| Qué se mira | Cuándo | Qué pasa |
| --- | --- | --- |
| Señales de dispositivo y ATO (emuladores, dispositivo nuevo, anomalías) | Pre | Bloquea o exige step-up auth |
| KYT de la dirección de destino | Pre | Bloquea o deriva a revisión |
| Listas de sanciones y PEPs | Pre | Bloquea sanciones; PEP pasa a seguimiento reforzado |
| Límites y velocidad | Pre | Bloquea |
| Dirección o cuenta nueva | Pre | Cooldown y revisión |
| Monto alto | Pre | Doble aprobación |
| KYT de depósitos entrantes on-chain | Pre (corre en paralelo durante las confirmaciones, latencia neta cero) | Si da alerta, no acredita al usuario ni se barre a hot o warm: asiento a `control:retenido_aml`, aislado en la dirección de depósito o en la wallet de cuarentena, y abre caso |
| In-and-out rápido, estructuración (smurfing), redes P2P y acumulación por cliente | Post (tiempo real desde el outbox) | Alerta, caso AML y alimentación de los reportes por umbral |

**Operación.** Toda regla nueva corre primero en *shadow mode* para calibrar falsos positivos. Desbloquear una cuenta retenida exige doble aprobación. Política diferenciada: un ingreso fiat sospechoso se devuelve al origen según la normativa local; un depósito crypto sancionado o con alerta grave de KYT **no se devuelve**, porque movería fondos ilícitos, **ni se mezcla en hot o warm**: permanece aislado en su dirección de depósito o en la wallet de cuarentena (`control:retenido_aml`), a disposición del regulador o de una orden judicial.

**Requisitos regulatorios clave en los 5 países** ([referencias en el Anexo](04-anexo.md#referencias-de-aml)):

- Guardar originante y receptor (Travel Rule) en envíos y recepciones on-chain.
- Registrar también los **intentos bloqueados**, exigido en México y útil en auditorías.
- Timestamp exacto de la conclusión de sospecha en el caso: dispara el SLA de 24 hs para el ROS o reporte (UIF AR, COAF BR, UIF MX, UIAF CO, UAF CL).

## 2.4 Incidente: SEV1 en la hot de Ethereum

Escenario: sábado 03:00, salieron USD 1,2M en 20 minutos hacia 14 direcciones nuevas; en la base de datos los retiros parecen legítimos. Se asume compromiso de la base, del monolito o de los accesos privilegiados de KMS, un patrón similar al compromiso de firma interno de Binance en 2026.

La respuesta trabaja **con lo que Pampa tiene hoy**, sin asumir herramientas del futuro: una clave por hot wallet en KMS con acceso de dos ingenieros, 85% de los fondos en hot, sin ledger y sin on-call formal.

| Cuándo | Técnico | Usuarios | Regulador | Board |
| --- | --- | --- | --- | --- |
| Min 0–10 (contención total fuera de banda) | La alerta llega al grupo de chat, **pero la respuesta no se coordina ahí**, porque los dos ingenieros con acceso a KMS están en ese chat: si una laptop está comprometida, el atacante lee todo. El CTO toma el rol de Incident Commander y abre un **puente de voz o canal aislado** con CEO, CFO y el ingeniero de Infra o Seguridad no involucrado. En paralelo, usando la **cuenta admin o root de emergencia de AWS**, custodiada con MFA físico por CEO y CTO: (1) **se deshabilitan todas las claves KMS de todas las hot wallets** (ETH, Tron, Polygon, Arbitrum y BTC), no solo la de ETH, porque comparten el mismo KMS y los mismos accesos; (2) se revocan sesiones y roles IAM del monolito y de los 2 ingenieros; (3) se pausan los retiros crypto en la app; y (4) se exportan snapshots inmutables de CloudTrail y KMS, logs de app y DB a un bucket S3 aislado |  |  |  |
| Min 10–20 (triaje y congelamiento externo) | War-room con CEO, CFO, CTO y Legal. Se evalúa si cortar los retiros fiat, solo si hay indicio de compromiso en la DB o el monolito que afecte a los retiros fiat. Se disparan pedidos de **freeze de USDT y USDC a Tether y Circle** por canal de emergencia y se contacta a los exchanges principales para bloquear depósitos de las 14 direcciones |  |  | El CEO notifica al presidente del board: incidente SEV1 activo, contención en curso |
| Min 20–40 (decisión técnica sobre el barrido, sin pánico) | **Se distingue qué tipo de clave está en KMS antes de tocar fondos.** *Caso A (clave asimétrica nativa de AWS KMS, no exportable):* con la clave deshabilitada y el IAM revocado, los fondos remanentes están congelados y seguros. **No se rehabilita la clave a ciegas a las 3:20 AM** antes del diagnóstico forense: rehabilitarla sin saber si un proceso comprometido sigue activo pondría en riesgo el 85% restante. *Caso B (clave privada exportable o cifrada en Secrets Manager con riesgo de filtración en claro):* solo si el triaje confirma que existe una clave cruda fuera de KMS, se ejecuta el barrido de emergencia desde una máquina limpia, con dos personas en vivo, vía RPC privado anti-MEV (primero stablecoins, después ETH para el gas), hacia la **dirección cold existente del CFO, verificada de viva voz**, nunca a una wallet improvisada bajo estrés. Se aíslan las laptops de los 2 ingenieros y se rotan las sesiones privilegiadas | Aviso en la app y redes: "Se detectó actividad anómala y se pausaron preventivamente los retiros crypto mientras se investiga. Habrá novedades en 60 minutos." (**sin promesas prematuras todavía**) |  |  |
| Min 40–60 (forense inicial) | Con los logs preservados y la hemorragia frenada, arranca el cruce forense: salidas on-chain de las 5 redes contra la tabla de retiros en Postgres, contra los logs de autenticación, sesión y dispositivo, y contra CloudTrail de KMS, para determinar si fue compromiso interno o de KMS, compromiso del servicio de retiros, o robo masivo de 14 cuentas (ATO) |  |  |  |
| Hora 1–4 (forense externo y dimensión real) | Firma forense externa contratada; verificación completa del saldo real en las 5 cadenas, descartando pérdidas silenciosas en Tron, Polygon o BTC. Con los freezes solicitados y el OK de Legal, se publican las 14 direcciones comprometidas. CFO y CTO concilian el monto exacto de la pérdida contra el patrimonio y la liquidez disponible | Página de estado actualizada cada 2 horas; guión alineado con Legal para soporte |  | CEO, CFO y CTO presentan: monto verificado en todas las redes, estado de contención, **análisis de solvencia** y propuesta de cobertura de la pérdida para aprobación del board |
| Hora 4–24 (recuperación controlada) | Creación de nuevas hot wallets fuera del entorno comprometido, con límites bajos y paso del excedente a cold. Antes de reabrir: se apagan los reintentos automáticos y se concilian 1 a 1 las transacciones pendientes en mempool. Reapertura gradual por red, con topes estrictos y revisión manual. **Solo tras la aprobación formal de CFO, board y Legal sobre solvencia**, se registra la pérdida contra el patrimonio de Pampa, sin afectar los saldos de usuarios | **Una vez aprobada la cobertura por board y CFO:** comunicación transparente confirmando que los saldos de usuarios están intactos y que Pampa absorbe la pérdida, con cronograma de reapertura | Notificación regulatoria en cada país según los plazos legales confirmados por Legal; reporte de las 14 direcciones a la UIF, el COAF y la UIF de México; denuncia penal; aviso a la aseguradora si existe póliza | Reporte ejecutivo de cierre de 24 hs y plan de remediación inmediata |

**Post-mortem (entregado en 5 días hábiles o menos):** sin culpables (*blameless*); timeline minuto a minuto; causa raíz verificada por el forense; controles que fallaron y los que funcionaron; qué hubiera prevenido la arquitectura objetivo (MPC con políticas independientes, alerta de cadena contra ledger, acceso JIT, on-call); monto perdido y recuperado; acciones correctivas con dueño y fecha, seguidas mensualmente por el board.

## 2.5 Auditoría SOC 2 y revisión de AML

**SOC 2: alcance y negociación honesta con el board.**

- **Alcance año 1:** 3 criterios de riesgo financiero y operativo: **Seguridad (obligatorio), Disponibilidad (A1, respaldada por RDS Multi-AZ desde el día 1) e Integridad del Procesamiento (PI1)**. Confidencialidad y Privacidad pasan a la renovación del año 2, para no mezclar las regulaciones de datos personales de 5 países con la migración del core.
- **Por qué Tipo I en Q3 y Tipo II en Q1–Q2 del año 2, y no forzar el Tipo II en M12:** un informe SOC 2 Tipo II requiere un período de observación mínimo de 3 meses, idealmente de 4 a 6, sobre un entorno de controles **estable**, más 4 a 8 semanas de testing y emisión del auditor. Forzar la observación mientras se borra la columna `balance` y se extraen `Retiros` y `Depósitos` en Q3 garantiza excepciones o una opinión con salvedades. La propuesta al board es clara y defendible:

| Cuándo | Hito SOC 2 |
| --- | --- |
| Meses 2–6 | Controles base operando en producción (accesos JIT, PR y CI/CD, on-call, logs inmutables, MPC, Multi-AZ) |
| Mes 7–8 | **Gap assessment formal**, con el Ledger ya en producción tras el corte de M7, más **6 a 8 semanas reales de remediación** |
| Mes 9 (fin de Q3) | **Assessment de cierre** acotado a lo que cambió en M8–M9 (borrado de `balance`, Ledger en su instancia RDS dedicada y extracción de `Retiros`, `Depósitos` y `Usuarios y KYC`) e **informe SOC 2 Tipo I emitido**, fechado al cierre de M9 sobre esa topología final |
| Meses 10–12 (Q4) y Q1 del año 2 | **Ventana de observación Tipo II (4 a 6 meses)** con el alcance congelado en el core de dinero, accesos y custodia, para un **informe SOC 2 Tipo II limpio en Q1–Q2 del año 2** |

*Palanca ejecutiva ante un requerimiento estricto del board:* si un banco sponsor o una ronda de inversión exigieran el SOC 2 Tipo II emitido en M12 sin margen, la palanca de recorte es **congelar la extracción de microservicios no críticos** (`Retiros`, `Depósitos`, `Swaps` y `Tesorería` quedan como módulos desacoplados del monolito operando sobre el Ledger) para estabilizar la topología y abrir la ventana de observación 3 meses antes.

**Seguridad (AICPA TSP 100, CC1 a CC9) y criterios adicionales:**

| Grupo o criterio | Qué pide | Cómo se cumple | Evidencia para el auditor | Dueño |
| --- | --- | --- | --- | --- |
| CC1–CC2 (entorno y comunicación) | Políticas aprobadas, roles y capacitación | Políticas anuales aprobadas por la dirección; estructura de squads y Security; capacitación anual; página de estado | Políticas firmadas, organigrama, registros de capacitación | CTO y Security |
| CC3–CC4 (riesgos y monitoreo) | Matriz de riesgos y evaluación continua | Matriz revisada cada trimestre; reportes mensuales al board; gap assessment y Tipo I | Matriz fechada, actas de revisión | CTO |
| CC5 (actividades de control) | Controles que mitiguen los riesgos | Motor de controles, políticas MPC, plantillas tipadas del ledger | Configuraciones exportadas y logs de políticas | Security y Money Core |
| CC6 (accesos) | MFA, mínimo privilegio, altas, bajas y revisiones | Acceso JIT a producción, tickets de alta y baja, revisión trimestral, segregación de funciones (el acceso físico lo cubre AWS con su propio SOC 2) | Tickets, actas trimestrales, logs de IAM | Platform y Security |
| CC7 (operación) | Detección y respuesta a incidentes | On-call formal, alerta de salida on-chain sin asiento, runbooks, logs inmutables cross-account | Alertas, post-mortems, simulacros | Platform y Security |
| CC8 (cambios) | Cambios autorizados y probados | PR con aprobación obligatoria, CI/CD con cobertura mayor al 80% en el core, deploys con flags | Historial de PRs y pipelines | Platform y los squads |
| CC9 (proveedores) | Continuidad y riesgo de terceros | Revisión anual del SOC 2 de AWS, MPC, KYC, KYT y el procesador; plan de continuidad probado | Reportes de terceros, actas de pruebas | Security |
| A1 (disponibilidad) | Capacidad, backups y recuperación | **RDS Postgres Multi-AZ (RPO = 0)** desde el día 1, pruebas de carga a 900 TPS y pruebas mensuales de restauración PITR | Configuración Terraform Multi-AZ, resultados de carga y de restauraciones | Platform |
| PI1 (integridad del procesamiento) | Procesamiento completo, exacto y autorizado | Doble partida, idempotencia, hash chain (v2) en S3 Object Lock y conciliación automática diaria | Invariantes en verde, reportes de conciliación y verificación de la cadena | Money Core y Risk & Trust |
| C1 y P1–P8 (año 2) | Confidencialidad y privacidad | Clasificación de datos, retención alineada a AML y avisos por país | Inventario de datos y flujo DSAR | Platform, App & Growth y Legal |

**Revisión regulatoria de AML (los 5 países):**

| Requisito | Cómo se cumple | Evidencia | Dueño | Particularidades por país |
| --- | --- | --- | --- | --- |
| Política, manual, Oficial de Cumplimiento y autoevaluación anual | Manual basado en riesgo aprobado por el directorio; oficial designado; autoevaluación anual | Manual aprobado, designación e informe anual | Compliance y Legal | AR: Res. UIF 49/2024; BR: Res. BCB 520 (PLD de instituciones de pago); MX: LFPIORPI; CO: marco UIAF; CL: UAF y Ley Fintec |
| Debida diligencia (KYC, PEP y sanciones) | Proveedor KYC multipaís, matriz de riesgo y screening previo | Legajo completo y score por cliente | Risk & Trust | MX y BR: seguimiento reforzado estricto a alto riesgo y PEPs |
| Monitoreo y reportes sospechosos en 24 hs | Eventos en tiempo real desde el outbox y casos con timestamp de conclusión | Casos auditables y constancias de envío en 24 hs o menos | Risk & Trust (técnico) y Oficial de Cumplimiento (envío) | AR: ROS 24 hs (tope 90 días); BR: COAF (Res. BCB 588); MX: aviso de 24 hs incluyendo **intentos no concretados**; CO: ROS UIAF; CL: ROS UAF |
| Reportes sistemáticos y trazabilidad | Generación automática mensual; Travel Rule (originante y receptor) y `external_refs` en cada asiento | Constancias de envío y linaje asiento-origen | Risk & Trust y Money Core | AR: 6 SMVM o más, mensual; MX: acumulación en 6 meses |
| Conservación y revisión externa independiente | Ledger append-only más S3 Object Lock; auditor externo independiente previo a la inspección | Verificación de la cadena e informe del revisor (Res. UIF 132/2024) | Money Core y Compliance | Plazo de guarda confirmado por país con Legal, típicamente de 5 a 10 años |
