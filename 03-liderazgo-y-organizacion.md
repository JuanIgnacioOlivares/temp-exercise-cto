[← Volver al README](README.md)

> El roadmap técnico de 12 meses y qué se deja de hacer, que también son consignas de esta parte, están en el README: [Roadmap de 12 meses](README.md#roadmap-de-12-meses-trimestre-a-trimestre) y [Qué se deja de hacer este año](README.md#qué-se-deja-de-hacer-este-año-y-cómo-se-llega-al-3x-de-volumen).

# 3. Organización, primeros 90 días y métricas (Parte 3)

## 3.1 Organización

Hoy: 30 personas en 4 equipos (App, Backend, Crypto, Infra), 25% de rotación anual en backend, el VP de Ingeniería se va en 2 meses y seguridad es medio ingeniero.

**Meta: \~46 personas en 9 meses (Q1 a Q3).** El board aprobó hasta 60, pero duplicar headcount en 12 meses en plena migración rompe el onboarding y la cultura; los 14 cupos restantes quedan como reserva para el Año 2. A diferencia de un plan agresivo que comprimiría todas las búsquedas en 6 meses, se distribuyen las **16 incorporaciones netas (+ reposición estimada de 5–6 salidas = \~21–22 contrataciones totales)** a lo largo de **Q1, Q2 y Q3** (\~2–2,5 contrataciones/mes), respaldadas por capacidad dedicada de Recruiting desde Semana 1.

| Squad | Personas a 12 meses (incl. liderazgo) | Liderazgo | Scope |
| --- | --- | --- | --- |
| **Money Core** | 9 (1 EM + 1 Staff Kotlin/Ledger + 7 ICs) | EM (promoción interna o búsqueda externa) + Staff Ledger (búsqueda externa) | **Servicios:** Ledger, Retiros, Depósitos, Conector PSPs y bancos. **Dueño de:** migración fases 0–5, reintentos idempotentes, holds de Tarjeta. *Conciliación queda afuera por segregación de funciones* |
| **Chain & Markets** | 8 (1 EM + 1 TL + 6 ICs) | EM (promoción interna o búsqueda externa) | **Servicios:** Monitor de cadena, Swaps, Tesorería, Conector exchanges y OTC. **Dueño de:** nodos/RPC, integración MPC, cotizador, cobertura y liquidez |
| **Risk & Trust** | 7 (1 EM + 1 TL + 5 ICs) | EM (promoción interna o búsqueda externa), con experiencia en riesgo/fintech | **Servicios:** Motor de controles, AML y reportes, Usuarios y KYC, Conciliación. **Dueño de:** fraude, KYT, conciliación independiente y evidencia técnica AML. *Lo legal de prevención corresponde a Compliance/Legal (fuera de ingeniería)* |
| **App & Growth** | 11 (1 EM + 1 TL + 9 ICs) | EM (promoción interna o búsqueda externa) | **Servicios:** App mobile, Gateway/BFF, P2P, Tarjeta, Notificaciones. **Dueño de:** UX, mejoras de conversión/fondeo para el 3x y lanzamiento de Colombia y Chile |
| **Security** | 4 (Head of Security  / Expert of Security + 1 TL + 2 ICs) | Head of Security / Expert of Security (externo; vCISO en Q1) | **Reporta directo al CTO.** Accesos JIT, revisiones trimestrales, respuesta a incidentes, políticas MPC/cold y coordinación de auditoría SOC 2 |
| **Platform** | 7 (1 EM + 1 TL + 5 ICs) | EM (promoción interna o búsqueda externa) | **Infraestructura:** AWS, EKS, RDS Multi-AZ (+ réplica dedicada y extracción del Ledger vía replicación lógica en M8–M9), SNS+SQS, CI/CD, observabilidad, on-call, pruebas de carga y soporte a controles SOC 2 |

**Modelo de liderazgo y recruiting realista:**

- El VP que se va **no se reemplaza 1 a 1**: el CTO asume el rol operativo con 6 reportes directos (5 EMs + Head of Security).
- **Un EM por squad, sin promociones prometidas de antemano:** cada squad tiene un EM, que puede salir de una promoción interna o de una búsqueda externa. La decisión se toma squad por squad después de la revisión de desempeño del mes 2, según haya o no un candidato interno listo; quien ascienda entra con coaching ejecutivo externo, y las búsquedas externas corren en paralelo para no depender de que aparezca. El **Head of Security** y el **Staff Engineer de Ledger (Kotlin/pagos)** se buscan afuera desde el día 1.
- **Motor de Recruiting (condición habilitante):** se acuerda con RR.HH. en **Semana 1** **dedicar foco de la gente de Talent para apalancar el plan de hiring, sin agencias ni RPO**, priorizando talento JVM/fintech LatAm. El sourcing es parte del rol de cada EM y del CTO (referidos, hunting directo en comunidades y empresas objetivo, y entrevistas técnicas propias), con un bloque semanal de hunting agendado para sostener el ritmo de \~2–2,5 contrataciones/mes durante Q1–Q3.
- **Primeras 6 búsquedas (abiertas desde Días 1–7):** 1 Staff Engineer de Ledger (Kotlin/pagos), 2 Seniors backend Kotlin/dinero, 1 Head of Security, 1 EM Risk & Trust y 1 SRE/Platform senior.

**Retención y gestión de desempeño (sin desarmar el conocimiento crítico):**

- **Mes 1:** 1 a 1 con las 30 personas, entrevistas de salida históricas y ajuste inmediato de bandas salariales contra mercado USD junto con RR.HH.
- **Retención de talento clave:** autonomía técnica real en la migración, guardias formales desde el mes 1 (rotación, escalamiento, compensación y runbooks) en lugar del chat informal, y plan de carrera dual (Staff / EM).
- **Gestión de desempeño (Mes 2–3, con criterio de continuidad):** se identifican casos de bajo desempeño crónico con planes de mejora claros (60 días), **asegurando antes transferencia de conocimiento de flujos legacy** para no perder contexto del monolito en medio de la Fase 1.

**Qué no se contrata este año:** equipo propio de datos/ML; QA manual separado (calidad automatizada dentro de cada squad); equipo criptográfico para construir custodia propia.

## 3.2 Primeros 90 días

Pampa es un turnaround con crecimiento acelerado. Los 90 días siguen los principios de [The First 90 Days, de Michael Watkins](https://www.library.hbs.edu/working-knowledge/a-fast-start-on-your-new-job).

| Tramo | Principios | Qué se ejecuta | Criterio de éxito |
| --- | --- | --- | --- |
| **Días 0–30** *(Escuchar, contener y alinear)* | *Accelerate learning*, *Secure early wins*, *Negotiate success* | • 1 a 1 con las 30 personas y traspaso estructurado con el VP saliente, con **offboarding de privilegios el mismo día de su salida** (AWS, RDS, KMS, GitHub y rotación de secretos compartidos).<br>• **Custodia Semanas 1–3:** bajar excedente de hot a cold existente con verificación dual (S1) + encargar hardware wallets al fabricante y armar multisig transitorio 2-de-3 (S2–3).<br>• **Fase 0:** clave única por retiro, apagar reintentos ciegos, finalidad/confirmaciones por red y primer cruce de conciliación manual asistido por scripts en ARS, BRL, MXN y crypto, con el servicio de Conciliación en construcción.<br>• **Fase 1 y diseño Ledger:** arranca instrumentación de los 6 flujos a `moverDinero()` + outbox, y **diseño del esquema SQL y contratos del Ledger** sobre RDS Multi-AZ.<br>• Guardias formales operativas dentro de los 30 días: rotación, escalamiento, compensación y runbooks, con observabilidad y paging. vCISO contratado, foco de Talent asignado al plan de hiring y bloque semanal de hunting para EMs y CTO, con **6 primeras búsquedas abiertas en Semana 1 (Días 1–7)** + propuesta de ajuste de bandas USD con RR.HH./CFO.<br>• Acuerdo con CEO/Board/CPO: presupuesto (46 personas + vendors), alcance SOC 2 (Tipo I Q3 / Tipo II Q1 Año 2), protección de capacidad de conversión para el 3x y **línea base de todas las métricas de 3.3** | `DPN = 0`; `CDA` manual corriendo; hot reducida y multisig transitorio operativo; esquema SQL del Ledger diseñado; 6 búsquedas abiertas y Talent enfocado en el plan de hiring desde S1; guardias formales operativas y línea base de métricas publicada |
| **Días 31–60** *(Cerrar fugas, estrenar MPC y arrancar build Kotlin)* | *Achieve alignment*, *Build your team*, *Create coalitions* | • Fases 0 y 1 cerradas (`UDB = 0`, `EPC = 100%`).<br>• **Construcción Ledger v1 (Kotlin)** arranca sobre schema aislado en RDS Multi-AZ (si al Día 30 no hay finalistas cerrados de Staff JVM, se activa puente con 1–2 contractors senior JVM o fallback a TS estricto sobre el mismo esquema SQL).<br>• **MPC en producción** para hot y warm, con política de dos bandas de liquidez y alerta de cadena vs. retiros del monolito.<br>• Anuncio de los 5 squads + Security, con el EM definido por squad tras la revisión de desempeño: promoción interna con coaching ejecutivo, o búsqueda externa en curso.<br>• Arrancan controles base SOC 2 (acceso JIT, PRs obligatorios, logs inmutables) y plan de cobertura de tests en core.<br>• Coaliciones formales: CFO (cold, saneamiento ARS/multi-moneda y tesorería), Compliance/Legal (AML y licencias CO/CL) y CPO (roadmap de conversión vs. fricción de Q1–Q2) | Fases 0 y 1 en verde; build de Ledger v1 en marcha; MPC operando; squads y líderes anunciados; controles base activos |
| **Días 61–90** *(Consolidar build y cold 3-de-5)* | *Second wave of change* | • **Ledger v1 (Kotlin)** en etapa final de construcción e integración con primeras incorporaciones clave ya operando (cierre con `INV = 100%` y carga a 900 TPS en M4, listo para iniciar sombra en M5).<br>• **Cold 3-de-5 operativa** (sin miembro del Board) y reparto 2/8/90 completo.<br>• El deploy freeze de viernes se mantiene; la app pasa a trenes de release semanales, con fecha de corte y ventana fija de publicación.<br>• Primer reporte mensual completo al Board | Build Ledger v1 en recta final hacia M4; 90%+ en cold; primeras incorporaciones clave operando; primer Board pack entregado |

## 3.3 Métricas de salud de ingeniería y reporte al board

Todas las métricas quedan instrumentadas y con su línea base en los primeros 30 días. Se dividen en dos tableros complementarios: **riesgo y negocio** (para Board/CFO) y **salud de ingeniería** (gestionado por CTO y EMs, resumido en el semáforo mensual del Board).

**A. Dinero, riesgo y negocio (Board y CFO)**

| Grupo | Métrica | Meta |
| --- | --- | --- |
| Dinero y riesgo | Dobles pagos | 0 |
| Dinero y riesgo | Salidas on-chain sin asiento ni hold `en_envio` | 0 |
| Dinero y riesgo | % que concilia automático y antigüedad de diferencias abiertas | >99,5% automático; 0 diferencias >7 días sin dueño |
| Dinero y riesgo | % de fondos crypto en cold | Mínimo 90% |
| Dinero y riesgo | % de reportes sospechosos (ROS) dentro de las 24 hs | 100% |
| Dinero y riesgo | Dinero perdido por incidentes (recuperado vs. no recuperado) | Baja trimestre a trimestre |
| Dinero y riesgo | Exposición abierta y PnL de swaps (spread vs. cobertura) | Dentro de límites; PnL positivo |
| Negocio | Costo de infraestructura por transacción | Baja mientras el volumen se triplica |

**B. Salud de ingeniería y personas (CTO, EMs y resumen ejecutivo al Board)**

| Dimensión | Métrica | Línea base hoy | Meta a 12 meses |
| --- | --- | --- | --- |
| Entrega (DORA) | Frecuencia de deploy | Semanal, con freeze los viernes | Diaria en servicios críticos, **el freeze de viernes se mantiene; la app sale por trenes de release semanales** |
| Entrega (DORA) | Lead time for changes | Por medir en M1 | < 24 horas en servicios extraídos |
| Calidad (DORA) | Change Failure Rate (CFR) | Por medir en M1 | < 5% |
| Resiliencia (DORA) | MTTR en incidentes SEV1/SEV2 | Informal (chat) | < 60 min (SEV1) con 100% de post-mortems cerrados |
| Calidad técnica | Cobertura de tests automatizados | 30% global | **>80% en core de dinero, holds y migración** (propiedades + concurrencia + simulador PSP); todo servicio nuevo nace con >80% y no se despliega por debajo de ese umbral |
| Sostenibilidad operativa | Carga de on-call (páginas fuera de horario por persona/semana) | Guardias informales por chat, sin rotación ni compensación | < 2 alertas accionables/semana; < 10% falsos positivos |
| Personas | Rotación no deseada (*regretted attrition*) | 25% anual en backend | < 12% anual |
| Crecimiento | Velocidad de contratación vs. plan (30 → 46 en Q1–Q3) | — | Time-to-fill < 60 días; >90% cumplimiento trimestral |

**Cadencia de gobierno:**

- **Board (mensual):** una página ejecutiva con semáforo de 4 ejes (dinero/riesgo, seguridad/SOC 2, entrega/salud de ingeniería, personas), métricas vs. meta, post-mortems y decisiones que requieren al Board.
- **CFO (semanal):** reunión de 30 min de riesgo financiero: diferencias abiertas, avance del 0,4% en ARS, exposición de swaps y PnL de cobertura. Evita sorpresas en el Board mensual.
