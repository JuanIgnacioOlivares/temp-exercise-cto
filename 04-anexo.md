[← Volver al README](README.md)

# Anexo

## Casos de uso

Diagramas: S = secuencia, E = estado (abajo).

| CU | Caso | Quién lo dispara | Resultado | Diagramas |
| --- | --- | --- | --- | --- |
| CU1 | Depósito fiat (CVU, PIX, SPEI, PSE, TEF) | Aviso del PSP | Acreditado en `users:{usuario}`, una sola vez aunque el aviso se repita | S1, E3 |
| CU2 | Retiro fiat | Usuario | Pagado una sola vez; tránsito pasa a activo al liquidar | S3, E1, E6 |
| CU3 | Depósito fiat sin referencia de usuario | Aviso del PSP | Va a `control:sin_asignar` y a la cola de recupero | S8, E3 |
| CU4 | Depósito on-chain | Monitor de cadena | En camino en Depósitos al verlo; el ledger lo anota al llegar a finalidad/confirmaciones de su red | S2, E4 |
| CU5 | Retiro on-chain a wallet externa | Usuario | Firmado por custodia MPC con sus políticas; tránsito pasa a activo con las confirmaciones | S4, E2, E6 |
| CU6 | Depósito en red o token no soportado | Monitor de cadena | Va a `control:sin_asignar` y a la cola de recupero | S8, E4 |
| CU7 | Reorg | Monitor de cadena | Antes de confirmaciones/finalidad: Depósitos lo descarta y el ledger no lo vio. Después: reversa y `control:diferencias:reorg` | S2, E4 |
| CU8 | Swap (las 4 combinaciones) | Usuario | Un asiento; la posición queda en `puente:fx` | S5, E5 |
| CU9 | Cotización vencida | Usuario acepta tarde | Se cotiza de nuevo; no se ejecuta | S5, E5 |
| CU10 | Rebalanceo de tesorería | Tesorería (límite o tiempo de posición) | Puentes vuelven a cero; resultado en `ingreso:cobertura` o `gasto:cobertura` | S9 |
| CU11 | P2P | Usuario | Un asiento entre dos usuarios, lock corto en orden determinístico, sin hold | S10 |
| CU12 | Consumo con tarjeta | Procesador | Hold al autorizar (<300 ms p99); captura al presentar; se libera si se anula o vence | S11, E8, E6 |
| CU13 | Contracargo | Procesador | Reversa del ingreso; si ya se gastó, debita hasta cero y el faltante va a `activo:por_cobrar` | S12, E3 |
| CU14 | Timeout en un retiro | PSP o nodo sin respuesta | Estado `desconocido`; consulta por clave, nunca reenvío a ciegas | S3, E1, E2 |
| CU15 | El banco devuelve un retiro ya liquidado | Banco o PSP | Reversa con `revierte_id`; el saldo vuelve al usuario | S7, E1 |
| CU16 | Devolución PIX por fraude (MED) | PSP | Reversa del ingreso; si ya se gastó, debita hasta cero, faltante a `activo:por_cobrar`, bloqueo de retiros y caso | S12, E3 |
| CU17 | Transacción on-chain revertida o que no entra | Red | Revertida: se paga `gasto:red` y nuevo intento. No entra: mismo nonce, RBF o refirma tras vencimiento en Tron | S13, S4, E2 |
| CU18 | Asiento de ajuste | Operaciones | Asiento nuevo con doble aprobación en período abierto; nada se edita | S7, E7 |
| CU19 | Conciliación | Proceso automático | Cada diferencia en `control:diferencias:{tipo}` con dueño | S6 |
| CU20 | Asiento de apertura en la migración | Migración (fase 2) | Un asiento por usuario y moneda desde snapshot consistente | S14 |

## Diagramas de secuencia

Flechas punteadas: respuestas. Notas sobre el ledger: el asiento (Debe → Haber).

### S1. Depósito fiat (CU1)

```mermaid
sequenceDiagram
    autonumber
    participant PSP as PSP (PIX, CVU, SPEI, PSE, TEF)
    participant DEP as Servicio de depósitos
    participant LED as Ledger (Kotlin / Multi-AZ)
    participant APP as App
    PSP->>DEP: Aviso de depósito (webhook con id del PSP)
    DEP->>PSP: Consulta el estado por ese id
    PSP-->>DEP: Acreditado, con monto y cuenta del usuario
    DEP->>LED: Registrar depósito con plantilla deposito_fiat (Idempotency-Key = PSP + id)
    Note over LED: Monto entero BigInteger + moneda + precisión (10000 ARS precisión 2 = 100,00)<br/>activo:psp → users:usuario:ARS<br/>cada entry de usuario guarda saldo anterior y posterior
    LED-->>DEP: Registrado
    LED-->>APP: Evento de saldo actualizado (outbox)
    PSP->>DEP: El mismo aviso, repetido
    DEP->>LED: Registrar depósito (misma clave)
    alt Mismo pedido (mismo hash canónico)
        LED-->>DEP: Ya existe, devuelve el original
    else Misma clave con otros datos
        LED-->>DEP: Error, se revisa a mano
    end
```

### S2. Depósito on-chain con confirmaciones y reorg (CU4, CU7)

```mermaid
sequenceDiagram
    autonumber
    participant RED as Red (nodo propio)
    participant PROV as Segundo proveedor RPC
    participant MON as Monitor de cadena
    participant DEP as Servicio de depósitos
    participant LED as Ledger
    RED-->>MON: Transferencia nueva a una dirección de Pampa
    MON->>PROV: ¿Ve la misma transacción?
    PROV-->>MON: Sí, mismo hash y mismo bloque
    MON->>DEP: Depósito detectado (red, hash, índice, monto en unidad mínima)
    Note over DEP: Se guarda en camino: la app lo muestra,<br/>pero no suma al disponible. El ledger todavía no anota nada.<br/>Mientras tanto corre el KYT del origen y se evalúa acumulado 1h por usuario
    loop Hasta finalidad/confirmaciones (Polygon: milestone, Tron: 19, Arbitrum: finalized, BTC: 4/6, ETH: 12/finalized según acumulado 1h)
        MON->>RED: ¿Alcanzó confirmaciones/finalidad?
    end
    alt Confirmado y KYT limpio
        MON->>DEP: Confirmado
        DEP->>LED: Registrar depósito con plantilla deposito_cripto (Idempotency-Key = red + hash + índice)
        Note over LED: activo:custodia:red:depositos:USDT → users:usuario:USDT, confirmada<br/>monto en precisión de moneda (USDT 6, ETH 18)
    else El KYT dio alerta
        Note over DEP: No se acredita, no se devuelve y NO se barre a hot/warm:<br/>activo:custodia:red:depositos (o :cuarentena) → control:retenido_aml y se abre caso
    else Un reorg sacó la transacción
        MON->>DEP: Ya no está en la cadena
        Note over DEP: Se descarta, el ledger nunca lo vio
    end
```

### S3. Retiro fiat con timeout del PSP (CU2, CU14)

```mermaid
sequenceDiagram
    autonumber
    participant APP as App
    participant RET as Servicio de retiros
    participant LED as Ledger
    participant CTL as Motor de controles
    participant PSP as PSP
    APP->>RET: Pedido de retiro (clave única)
    RET->>LED: Crear retención (Idempotency-Key = id del retiro)
    Note over LED: Lock corto de la fila de saldo en cuenta de usuario: valida disponible<br/>e inserta hold en transacción corta. Después se libera.
    LED-->>RET: Retenido, baja el disponible
    RET->>CTL: Límites, fraude y AML
    CTL-->>RET: Aprobado
    RET->>LED: Marcar hold en_envio (desde acá no vence)
    RET->>PSP: Enviar pago (referencia = id del retiro)
    alt Aceptado
        PSP-->>RET: Aceptado
        RET->>LED: Capturar hold con plantilla retiro_fiat
    else Timeout
        PSP--xRET: Timeout
        Note over RET: Estado desconocido. No se reenvía a ciegas.<br/>El hold sigue en_envio y no vence. Ningún lock queda tomado.
        loop Backoff exponencial con jitter
            RET->>PSP: Consultar estado por la referencia
        end
        PSP-->>RET: Existe y fue aceptado
        RET->>LED: Capturar hold con plantilla retiro_fiat
        Note over RET: Si no existe y pasó su ventana de proceso,<br/>se reenvía con la misma referencia
    else Rechazado
        PSP-->>RET: Rechazado
        RET->>LED: Liberar hold, el disponible vuelve
    end
    Note over LED: Captura = hold capturado + users:usuario:BRL → transito:retiros:psp:BRL,<br/>en la misma transacción
    opt La plata ya está en tránsito
        alt Liquidado
            PSP-->>RET: Liquidado (aviso verificado con consulta)
            RET->>LED: Liquidar: transito:retiros:psp:BRL → activo:psp:celcoin:BRL
        else Rechazado después de aceptar
            PSP-->>RET: Rechazado
            RET->>LED: Reversa: transito:retiros:psp:BRL → users:usuario:BRL
        end
    end
```

### S4. Retiro on-chain (CU5)

```mermaid
sequenceDiagram
    autonumber
    participant APP as App
    participant RET as Servicio de retiros
    participant LED as Ledger
    participant CTL as Motor de controles
    participant MPC as Custodia MPC
    participant RED as Red
    participant MON as Monitor de cadena
    APP->>RET: Retiro a dirección externa (clave única)
    RET->>LED: Crear retención (Idempotency-Key = id del retiro)
    Note over LED: Lock corto de la fila de saldo al crear el hold
    RET->>CTL: Límites, KYT del destino y velocidad
    opt Monto alto
        CTL->>CTL: Espera aprobación de dos personas
    end
    CTL-->>RET: Aprobado
    RET->>LED: Marcar hold en_envio (desde acá no vence)
    RET->>MPC: Pedir firma y transmisión (con retención y aprobación)
    MPC->>MPC: Políticas propias (whitelists, tope horario)
    MPC->>RED: Firma y transmite en un solo paso
    MPC-->>RET: Transmitida (hash, nonce y externalTxId)
    RET->>LED: Capturar hold con plantilla retiro_cripto y cobrar comisión
    Note over LED: En una transacción: hold capturado +<br/>users:usuario:USDT → transito:retiros:ethereum:USDT + ingreso:comisiones:USDT
    opt No entra por fee baja
        RET->>MPC: Reemplazar con el mismo nonce y más fee
        MPC->>RED: Transmite el reemplazo
    end
    RED-->>MON: Transacción incluida
    MON->>RET: Llegó a finalidad/confirmaciones de su red
    RET->>LED: Liquidar
    Note over LED: transito:retiros:ethereum:USDT → activo:custodia:ethereum:hot:USDT (precisión 6)<br/>gas de red en moneda nativa: gasto:red:ETH → activo:custodia:ethereum:hot:ETH (precisión 18)
```

### S5. Swap con cotización, vencimiento y cobertura (CU8, CU9)

```mermaid
sequenceDiagram
    autonumber
    participant APP as App
    participant SWP as Servicio de swaps
    participant MKT as Exchanges y OTC
    participant LED as Ledger
    participant TES as Tesorería
    APP->>SWP: Cotizar 100 USDT con ARS
    SWP->>MKT: Precios y profundidad para ese monto (libro en memoria WS)
    SWP-->>APP: Cotización (id, precio con spread, vence en segundos)
    APP->>SWP: Aceptar (id de la cotización)
    alt Cotización vencida
        SWP-->>APP: Vencida, pedir otra
    else Vigente
        SWP->>LED: Un asiento con plantilla swap (Idempotency-Key = id de la cotización)
        Note over LED: Lock corto en cuentas de usuario en orden determinístico de id<br/>N postings atómicos con moneda y precisión<br/>users:usuario:ARS → puente:fx:ARS e ingreso:spread<br/>puente:fx:USDT → users:usuario:USDT
        LED-->>TES: Evento (outbox), crece la posición del puente
    end
    opt La posición neta pasa el límite
        TES->>MKT: Comprar USDT (clientOrderId propio)
        MKT-->>TES: Ejecutada
        TES->>LED: Asiento con plantilla cobertura
        Note over LED: Diferencia contra referencia va a ingreso o gasto de cobertura
    end
```

### S6. Conciliación automática (CU19)

```mermaid
sequenceDiagram
    autonumber
    participant EXT as Bancos, PSPs, exchanges y cadena
    participant CON as Servicio de conciliación
    participant LED as Ledger (réplica física dedicada)
    participant OPS as Operaciones
    participant MPC as Custodia MPC
    CON->>EXT: Bajar extractos, ejecuciones y saldos de wallets (guarda crudo + hash)
    CON->>LED: Leer fotos de saldo del día y asientos por referencia externa
    CON->>LED: Verificar cadena de hashes (v2)
    CON->>CON: Cruce en 2 pasadas (1:1, 1:N, N:1)
    alt Todo cuadra
        CON->>LED: Marcar como conciliado
    else Hay diferencia
        CON->>OPS: Caso con dueño y SLA
        OPS->>LED: Asiento con plantilla ajuste en período abierto, doble aprobación
        Note over LED: Contra control:diferencias, con fecha_efecto informativa
    end
    opt Salida on-chain sin asiento ni hold en_envio, o cadena de hashes rota
        CON->>OPS: Alerta SEV1 (on-call)
        CON->>MPC: Pausar hot wallet
    end
```

### S7. Corrección o devolución (CU15, CU18)

```mermaid
sequenceDiagram
    autonumber
    participant OPS as Operaciones o servicio de dominio
    participant LED as Ledger
    participant APP as App
    OPS->>LED: Revertir la transacción T (Idempotency-Key = reversa de T)
    LED->>LED: Lee T y arma el asiento inverso
    Note over LED: Transacción nueva con revierte_id = T en período abierto<br/>mismas cuentas y monedas, debe y haber invertidos<br/>fecha_registro = hoy, fecha_efecto informativa (no reescribe cierres cerrados)
    opt Ajuste manual (no devolución automática)
        LED->>OPS: Requiere aprobación de segunda persona
        OPS-->>LED: Aprobado
    end
    LED-->>OPS: Reversa registrada, T queda enlazada
    LED-->>APP: Evento de saldo actualizado (outbox)
```

### S8. Depósito sin asignar (CU3, CU6)

```mermaid
sequenceDiagram
    autonumber
    participant EXT as PSP o monitor de cadena
    participant DEP as Servicio de depósitos
    participant LED as Ledger
    participant OPS as Operaciones
    EXT->>DEP: Depósito fiat sin referencia de usuario, o en red/token no soportado
    DEP->>LED: Registrar con clave del aviso o red + hash + índice
    Note over LED: activo:psp o activo:custodia → control:sin_asignar
    DEP->>OPS: Caso en cola de recupero
    alt Operaciones identifica al usuario
        OPS->>LED: Asignar (doble aprobación)
        Note over LED: control:sin_asignar → users:usuario:moneda
    else No se identifica
        OPS->>DEP: Devolver al origen
        Note over LED: Sale de control:sin_asignar contra el activo de origen
    end
```

### S9. Rebalanceo de tesorería (CU10)

```mermaid
sequenceDiagram
    autonumber
    participant LED as Ledger
    participant TES as Tesorería
    participant MKT as Exchange A
    participant CON as Conciliación
    LED-->>TES: Eventos de swaps (outbox): puente:fx:USDT corto en 50.000
    TES->>TES: La posición pasa el límite por activo
    opt Falta ARS en el exchange
        TES->>LED: activo:banco:ar:{banco}:ARS → activo:exchange:A:ARS
    end
    TES->>MKT: Comprar 50.000 USDT (clientOrderId propio)
    alt Timeout
        TES->>MKT: Consultar orden por ese id, nunca crear una nueva
    end
    MKT-->>TES: Ejecutada a 1.490 promedio
    TES->>LED: Asiento con plantilla cobertura (Idempotency-Key = id de la orden)
    Note over LED: activo:exchange:A:USDT 50.000 contra puente:fx:USDT<br/>puente:fx:ARS 74.250.000 + gasto:cobertura:ARS 250.000<br/>contra activo:exchange:A:ARS 74.500.000
    CON->>MKT: Ejecuciones y saldos
    CON->>LED: Cruce por id de orden
```

### S10. P2P (CU11)

```mermaid
sequenceDiagram
    autonumber
    participant APP as App
    participant P2P as Módulo/Servicio P2P
    participant LED as Ledger
    participant NOT as Notificaciones
    APP->>P2P: Enviar a otro usuario (clave única)
    P2P->>LED: Asiento con plantilla p2p (Idempotency-Key = clave del envío)
    Note over LED: Lock corto en las dos cuentas de usuario en orden determinístico de id<br/>users:usuarioA:ARS → users:usuarioB:ARS
    alt Disponible alcanza
        LED-->>P2P: Confirmada
        LED-->>NOT: Evento (outbox) a ambos usuarios
    else No alcanza
        LED-->>P2P: Rechazada, no se anota nada
    end
```

### S11. Consumo con tarjeta (CU12)

```mermaid
sequenceDiagram
    autonumber
    participant PRO as Procesador de tarjeta
    participant TAR as Módulo/Servicio Tarjeta
    participant CTL as Motor de controles
    participant LED as Ledger (Multi-AZ)
    PRO->>TAR: Autorización (id del procesador)
    TAR->>CTL: Límites y fraude en memoria (presupuesto total <300 ms p99 para evitar stand-in)
    TAR->>LED: Crear hold (Idempotency-Key = id de la autorización)
    alt Disponible alcanza
        LED-->>TAR: Retenido
        TAR-->>PRO: Aprobada
    else No alcanza
        TAR-->>PRO: Rechazada
    end
    alt El procesador presenta el consumo
        PRO->>TAR: Presentación
        TAR->>LED: Capturar hold
        Note over LED: users:usuario:ARS → pasivo:liquidacion:procesador
    else El clearing llega por más que el hold
        PRO->>TAR: Presentación mayor (propina, hotel o diferencia de cambio)
        TAR->>LED: Capturar hold y debitar diferencia del disponible
        Note over LED: Si el disponible no alcanza, faltante a activo:por_cobrar y bloqueo de tarjeta
    else Se anula o vence
        TAR->>LED: Liberar hold, el disponible vuelve
    end
    Note over LED: Archivo de clearing diario se cruza contra capturas<br/>y pasivo:liquidacion:procesador
```

### S12. Contracargo o devolución PIX (MED) con la plata ya gastada (CU13, CU16)

```mermaid
sequenceDiagram
    autonumber
    participant EXT as PSP o procesador
    participant DEP as Servicio de depósitos
    participant LED as Ledger
    participant CTL as Motor de controles
    participant OPS as Operaciones
    EXT->>DEP: Devolución del ingreso T (MED o contracargo)
    DEP->>LED: Reversa de T con revierte_id (Idempotency-Key = id del evento)
    Note over LED: El usuario nunca queda negativo<br/>users:usuario:BRL → activo:psp
    alt El saldo alcanzaba
        LED-->>DEP: Revertido
    else No alcanza el saldo
        LED-->>DEP: Debitado hasta cero, faltante a activo:por_cobrar
        DEP->>CTL: Bloquear retiros del usuario
        DEP->>OPS: Caso: compensa con depósitos futuros. Incobrable a gasto:perdidas con doble aprobación
    end
```

### S13. Retiro on-chain revertido (CU17)

```mermaid
sequenceDiagram
    autonumber
    participant RET as Servicio de retiros
    participant MPC as Custodia MPC
    participant RED as Red
    participant MON as Monitor de cadena
    participant LED as Ledger
    RED-->>MON: Transacción incluida con status fallido
    MON->>RET: Retiro fallido (hash)
    RET->>LED: Gas pagado
    Note over LED: gasto:red:ETH → activo:custodia:ethereum:hot:ETH<br/>users:usuario:USDT sigue en transito:retiros:ethereum:USDT
    alt El retiro sigue vigente
        RET->>MPC: Nuevo intento del mismo retiro
        MPC->>RED: Transmite
    else El retiro se cancela
        RET->>LED: Reversa: transito:retiros:ethereum:USDT → users:usuario:USDT
    end
```

### S14. Asiento de apertura en la migración (CU20)

```mermaid
sequenceDiagram
    autonumber
    participant MIG as Proceso de migración
    participant MONO as Monolito (Postgres)
    participant LED as Ledger
    participant CMP as Comparador + Conciliación externa
    MIG->>MONO: Foto en transacción de solo lectura (posición del outbox)
    MONO-->>MIG: Saldos por usuario y moneda
    loop Por usuario y moneda
        MIG->>LED: Asiento de apertura (Idempotency-Key = usuario + moneda + foto)
    end
    MONO-->>LED: Eventos estructurados del outbox posteriores a la foto
    loop Continuo (2 meses)
        CMP->>MONO: Saldo viejo
        CMP->>LED: Saldo del ledger
        CMP->>CMP: Cruza contra saldo viejo Y contra extractos externos (no circular)
    end
```

## Diagramas de estado

### E1. Retiro fiat (CU2, CU14, CU15)

```mermaid
stateDiagram-v2
    [*] --> pedido: El usuario pide el retiro (clave única)
    pedido --> retenido: Ledger crea el hold (lock corto, disponible alcanza)
    pedido --> rechazado: Disponible insuficiente
    retenido --> en_revision: Monto alto o alerta de fraude/AML
    retenido --> aprobado: Controles OK
    en_revision --> aprobado: Aprueban dos personas
    en_revision --> rechazado: Se rechaza, el hold se libera
    retenido --> vencido: Vence el hold antes de pasar a en_envio
    aprobado --> en_transito: Hold en_envio → PSP acepta → hold capturado (usuario a tránsito)
    aprobado --> desconocido: Timeout del PSP, hold sigue en_envio y no vence
    aprobado --> rechazado: PSP rechaza, el hold se libera
    desconocido --> en_transito: Consulta dice aceptado, hold se captura
    desconocido --> aprobado: Consulta confirma inexistencia tras ventana, reenvío con misma referencia
    en_transito --> liquidado: PSP confirma liquidación (tránsito a activo:psp)
    en_transito --> devuelto: PSP rechaza tras aceptar, reversa al usuario
    liquidado --> conciliado: Cruza contra extracto
    liquidado --> devuelto: Banco devuelve días después, asiento de reversa
    conciliado --> [*]
    rechazado --> [*]
    vencido --> [*]
    devuelto --> [*]
```

### E2. Retiro on-chain (CU5, CU14, CU17)

```mermaid
stateDiagram-v2
    [*] --> pedido: El usuario pide el retiro a una dirección
    pedido --> retenido: Ledger crea el hold (lock corto)
    pedido --> rechazado: Disponible insuficiente
    retenido --> en_revision: Monto alto, destino nuevo o KYT con alerta
    retenido --> aprobado: Límites, KYT y velocidad OK
    en_revision --> aprobado: Aprueban dos personas
    en_revision --> rechazado: Se rechaza, el hold se libera
    aprobado --> firmado: Hold en_envio → MPC firma → hold capturado (usuario a tránsito)
    aprobado --> desconocido: Timeout del MPC, hold sigue en_envio y no vence
    aprobado --> rechazado: MPC rechaza por política, el hold se libera
    firmado --> transmitido: Transmisión a la red con wallet y nonce
    transmitido --> transmitido: Reemplazo con mismo nonce y mayor fee (o RBF en BTC)
    transmitido --> desconocido: Timeout del nodo
    desconocido --> firmado: Consulta al MPC confirma firma/envío
    desconocido --> rechazado: Consulta al MPC confirma inexistencia, hold se libera
    desconocido --> transmitido: Consulta por hash/nonce antes de reenviar
    transmitido --> incluido: Entra en un bloque
    incluido --> final: Llega a finalidad/confirmaciones, tránsito a activo:custodia
    incluido --> fallido: Status fallido en EVM, el gas se paga igual
    fallido --> firmado: Nuevo intento del mismo retiro, plata sigue en tránsito
    fallido --> devuelto: Retiro cancelado, reversa de tránsito al usuario
    incluido --> transmitido: Reorg la saca del bloque
    final --> conciliado: Cuadra saldo de wallet
    conciliado --> [*]
    rechazado --> [*]
    devuelto --> [*]
```

### E3. Depósito fiat (CU1, CU3, CU16)

```mermaid
stateDiagram-v2
    [*] --> avisado: Webhook del PSP
    avisado --> descartado: Consulta al PSP no lo confirma
    avisado --> verificado: Consulta al PSP lo confirma
    verificado --> acreditado: Tiene usuario, asiento con plantilla deposito_fiat
    verificado --> sin_asignar: Sin referencia, va a control:sin_asignar
    sin_asignar --> acreditado: Operaciones lo asigna (doble aprobación)
    sin_asignar --> devuelto: No se identifica, devuelto al origen
    acreditado --> conciliado: Aparece en el extracto
    acreditado --> revertido: Devolución MED o contracargo, asiento de reversa
    revertido --> por_cobrar: Ya estaba gastado, faltante a activo:por_cobrar y bloqueo de retiros
    conciliado --> [*]
    descartado --> [*]
    devuelto --> [*]
```

### E4. Depósito on-chain (CU4, CU6, CU7)

```mermaid
stateDiagram-v2
    [*] --> detectado: Monitor ve transferencia a dirección de Pampa
    detectado --> en_camino: Segundo RPC confirma mismo hash; vive en Depósitos, sin asiento
    detectado --> sin_asignar: Red o token no soportado, va a control:sin_asignar
    en_camino --> en_camino: Bloque nuevo, aún sin finalidad/confirmaciones
    en_camino --> acreditado: Alcanza finalidad/confirmaciones y KYT limpio → asiento confirmado
    en_camino --> en_revision: KYT con alerta → control:retenido_aml (no se devuelve)
    en_camino --> descartado: Reorg sacó la transacción, ledger no anotó nada
    acreditado --> conciliado: Cuadra contra saldo de wallet
    acreditado --> revertido: Reorg anómalo post-política → reversa con revierte_id
    conciliado --> [*]
    descartado --> [*]
    revertido --> [*]
    note right of en_camino
        Polygon, Tron y Arbitrum esperan finalidad
        para todos los montos. En BTC y ETH el corte
        de USD 10.000 es acumulado por usuario en 1h
    end note
```

### E5. Swap (CU8, CU9)

```mermaid
stateDiagram-v2
    [*] --> cotizado: El usuario pide precio
    cotizado --> vencido: Vencen los segundos de validez
    cotizado --> aceptado: Usuario acepta citando id de cotización
    aceptado --> rechazado: Disponible insuficiente (lock corto)
    aceptado --> ejecutado: Un asiento atómico con plantilla swap vía puente:fx
    ejecutado --> cubierto: Tesorería cubre al pasar límite de posición
    ejecutado --> [*]: Compensado por flujo opuesto
    cubierto --> [*]
    vencido --> [*]
    rechazado --> [*]
```

### E6. Hold en el ledger (CU2, CU5, CU12, CU14)

```mermaid
stateDiagram-v2
    [*] --> activo: Crear hold (lock por cuenta, valida disponible)
    activo --> en_envio: Retiro antes de llamar a PSP/MPC (desde acá no vence)
    en_envio --> capturado: Plata sale (PSP acepta o MPC firma), pasa a tránsito
    en_envio --> liberado: Consulta confirma que el envío no existe
    activo --> capturado: Tarjeta, procesador presenta consumo
    activo --> capturado_parcial: Captura menor (ej. fee menor), resto vuelve al disponible
    activo --> liberado: Rechazado antes de salir
    activo --> vencido: Pasa vence_en sin pasar a en_envio
    capturado --> [*]
    capturado_parcial --> [*]
    liberado --> [*]
    vencido --> [*]
```

### E7. Transacción en el ledger (todos)

```mermaid
stateDiagram-v2
    [*] --> confirmada: Toda transacción se anota confirmada y es inmutable
    confirmada --> [*]
    note right of confirmada
        Nunca se edita ni borra.
        Las correcciones entran en período abierto
        con revierte_id apuntando a esta transacción.
    end note
```

### E8. Consumo con tarjeta (CU12)

```mermaid
stateDiagram-v2
    [*] --> autorizada: Procesador autoriza → hold sobre saldo (<300 ms p99)
    [*] --> rechazada: Disponible insuficiente o control de fraude
    autorizada --> capturada: Presentación → hold capturado (usuario a pasivo:liquidacion:procesador)
    autorizada --> capturada_mayor: Clearing mayor al hold → diferencia del disponible o activo:por_cobrar
    capturada_mayor --> liquidada: Cruza contra archivo de clearing
    autorizada --> anulada: Comercio anula → hold liberado
    autorizada --> vencida: No se presenta a tiempo → hold liberado
    capturada --> liquidada: Cruza contra archivo de clearing
    liquidada --> [*]
    anulada --> [*]
    vencida --> [*]
    rechazada --> [*]
```

## Confirmaciones por red: referencias y alternativas

| Red | Pampa | Circle | Kraken |
| --- | --- | --- | --- |
| Bitcoin | 4 (< USD 10k en 1h) / 6 (≥ USD 10k en 1h) | 4 ([Circle Mint](https://developers.circle.com/circle-mint/blockchain-confirmations)) | 3 ([Kraken](https://support.kraken.com/hc/en-us/articles/203325283)) |
| Ethereum | 12 (< USD 10k en 1h) / `finalized` (≥ USD 10k en 1h) | 12 ([Circle Mint](https://developers.circle.com/circle-mint/blockchain-confirmations)) | \~20 min |
| Polygon PoS | Último milestone finalizado (todos los montos) | 50 (Wallets) / 2–3 con milestones (Mint) | 250 |
| Tron | 19 (bloque solidificado) | 19 ([TRON docs](https://developers.tron.network/docs/blocks)) | 20 |
| Arbitrum One | Bloque `finalized` | 12 bloques de Ethereum | \~20 min |

| Alternativa | A favor | En contra | Estado |
| --- | --- | --- | --- |
| 1 confirmación en todas las redes (hoy) | Acredita en segundos | Expuesto a reorgs (ej. 157 bloques en Polygon PoS) | Reemplazada |
| Número fijo bajo en Polygon (ej. 50) para montos chicos | Rápido | Vulnerable a particionar montos grandes en depósitos < USD 10k durante reorg profundo | Descartada: se usa finalidad por milestones para todo monto |
| Finalidad leída del nodo (`finalized`, milestone, solidificado) | Inmune a reorgs por diseño | En Ethereum tarda \~13 min vs \~3 min | Aplicada siempre en Polygon, Tron y Arbitrum; en ETH para acumulado ≥ USD 10k en 1h |
| Corte USD 10.000 acumulado por usuario en 1h (BTC/ETH) | Velocidad en retail sin habilitar smurfing contra reorgs | Requiere acumulador simple por usuario | Elegida |

## Ledgers open source y competidores

| Parte del diseño | TigerBeetle | Formance Ledger | Blnk | pgledger | Decisión para Pampa |
| --- | --- | --- | --- | --- | --- |
| Qué es | Motor DB dedicado a saldos | Servicio sobre Postgres (K8s) | Servicio sobre Postgres + Redis | Esquema/librería Postgres | Servicio dedicado en **Kotlin (JVM)** sobre RDS Postgres Multi-AZ |
| Montos | Enteros grandes sin decimales | Enteros + decimales | Enteros + decimales | Decimales exactos | `NUMERIC(38,0)` + `BigInteger` (string en JSON) + tabla `monedas` |
| Chart of accounts | Numérico (nombres afuera) | Jerárquico sumable por prefijo | Sin niveles | Sin niveles | Jerárquico (`grupo:dueño:moneda`) sumable por grupo |
| Idempotencia | Rechaza repetido | Devuelve original / error en conflicto | Control en app, no en DB | Devuelve original / error | En la misma transacción SQL (`Idempotency-Key` + hash canónico) |
| Holds | Nativo dos fases + vencimiento | Manual vía cuenta intermedia | Nativo + vencimiento | No tiene | Nativo con estado `en_envio` (no vence en vuelo) |
| Plantillas | No | DSL propio (Numscript) | No | No | Plantillas tipadas en código Kotlin versionadas por deploy (sin DSL propio en v1) |
| Registro tamper-evident | Integridad en disco | Hash chain | Hash chain | No | Hash chain por lotes (v2) con huella en S3 Object Lock cross-account |

## Evaluación de stack para el Ledger (Kotlin vs. TypeScript vs. Go)

| Criterio | TypeScript / Node.js (actual) | **Kotlin (JVM) — Elegido para `Money Core`** | Go |
| --- | --- | --- | --- |
| Precisión numérica (18 dec. ETH) | Riesgo alto: `Number` pierde precisión sobre 2^53–1 (\~0,009 ETH); requiere disciplina estricta con `BigInt`/strings | **Nativa (`BigInteger` / `BigDecimal`)** + *value classes* tipadas para `Money(amount, currency)` | Requiere `math/big` o `shopspring/decimal` (más verboso, menos ergonómico en modelos contables) |
| Modelo de dominio y estados | Tipado estructural (se borra en runtime) | **Tipado fuerte en compilación y runtime**, `sealed classes` ideales para máquinas de estado de holds y plantillas | Sin sum types nativos; más boilerplate para invariantes |
| Concurrencia y latencia p99 (Tarjeta <300 ms) | Single-thread event loop (sensible a serialización pesada) | **Muy predecible** con pools JDBC (HikariCP), threads virtuales/coroutines y GC moderno (ZGC/G1) | Excelente latencia y baja memoria |
| Mercado de talento fintech en LatAm | Muy alto en web/producto, menor en core bancario/ledger | **Muy alto en core financiero/pagos** (ecosistema Mercado Libre, Nubank, bancos regionales) | Creciendo, pero más escaso para roles Staff de ledger en AR/CO/CL |
| Costo de segundo runtime | Cero (mismo stack) | **Medio** — mitigado acotándolo solo a los 3 servicios de `Money Core` (`Ledger`, `Retiros`, `Depósitos`) | Medio — y menor pool local de seniors de pagos que JVM |

## Referencias de custodia

- [CertiK vía Cointelegraph](https://cointelegraph.com/news/crypto-exchanges-need-dollar-caps-on-hot-wallets-certik): tope de hot por activo y red; mínimos en cold (Corea 80%, Singapur 90%, Japón 95%, Hong Kong 98%).
- [Coincub, Japón](https://coincub.com/blog/japan-crypto/): al menos 95% en cold y tope de 5% en hot.
- [ACAMS](https://www.acams.org/en/opinion/whats-in-my-wallet): exchanges suelen mantener 95%–99% en cold.
- [Forklog, Bybit](https://forklog.com/en/bitcoin-cold-storage-on-exchanges-surpasses-90/): el robo de 2025 ocurrió durante una firma a ciegas de cold a hot.
- [CNV, RG 1058/2025](https://www.argentina.gob.ar/normativa/nacional/norma-410635/texto): custodia segura y separación contable.
- [Fireblocks, caso Bitso](https://www.fireblocks.com/customers/bitso): niveles de seguridad con MPC.
- [Mercado, Ripio](https://mercado.com.ar/tecnologia/ripio-obtuvo-la-certificacion-ccss-level-iii-full-system-para-su-custodia-cripto): certificación CCSS Nivel III.

## Referencias de AML

- [UIF Argentina, sujetos obligados](https://www.argentina.gob.ar/uif/sujetos-obligados), [Res. UIF 49/2024](https://www.argentina.gob.ar/normativa/nacional/norma-397597/texto) y [Res. UIF 132/2024](https://www.argentina.gob.ar/normativa/nacional/norma-403326/texto) (revisor externo independiente).
- [UIF, reporte sistemático mensual](https://www.argentina.gob.ar/uif/instructivos/reporte-de-operaciones) (≥6 SMVM) y [Boletín Oficial, plazo ROS 24 hs](https://www.boletinoficial.gob.ar/pdf/aviso/primera/305169/20250604).
- [Chambers, Res. BCB 520](https://chambers.com/articles/o-novo-marco-regulatório-do-banco-central-para-ativos-virtuais-análise-das-resoluções) y [Res. BCB 588](https://chambers.com/articles/banco-central-reforça-regras-de-pld-ft-para-ativos-virtuais) (Brasil / COAF).
- [EY, reforma antilavado México](https://www.ey.com/content/dam/ey-unified-site/ey-com/es-mx/technical/tax/documents/ey-tax-flash-reforma-ley-antilavado-2025.pdf) y [reglamento LFPIORPI](https://www.ey.com/es_mx/technical/tax/boletines-fiscales/ey-law-flash-reformas-reglamento-lfpiorpi) (aviso 24 hs incluyendo intentos).
- Colombia: reportes ROS a UIAF y rieles PSE / Transfiya / Bre-B. Chile: Ley Fintec (CMF), reportes UAF y transferencias TEF.

## Referencias de auditoría tipo SOC 2

- [CSA, Trust Services Criteria](https://cloudsecurityalliance.org/blog/2023/10/05/the-5-soc-2-trust-services-criteria-explained) y [Baker Tilly](https://www.bakertilly.com/insights/soc-2-trust-services-criteria).
- [Sprinto, período de observación Tipo II](https://sprinto.com/hub/soc-2-observation-period/) (mínimo 3 meses; 3–6 meses típico para primer informe).
- [Scrut, proceso SOC 2](https://www.scrut.io/post/how-soc-2-audit-process-works).

## Referencias de incidentes

- [CSA, Binance 2026](https://cloudsecurityalliance.org/articles/the-6-3-billion-binance-signing-compromise-and-agentic-ai-threat-analysis): compromiso de firma interno desde estación de DevOps.
- [Crypto Briefing, Binance](https://cryptobriefing.com/tether-freezes-usdt-suspected-binance-hack/) y [Decrypt, Bitget](https://decrypt.co/379365/circle-tether-freeze-stablecoins-bitget-hack): tiempos de freeze de Circle y Tether.
- [DEV, Bybit](https://dev.to/shilika/crypto-exchange-hack-communications-the-first-6-hours-playbook-post-bybit-7d): protocolo de comunicación en crisis.

## Referencias de costos

- [Markaicode / Vendr, Fireblocks](https://markaicode.com/pricing/fireblocks-pricing/): planes desde USD 36.000/año.
- [CostBench / Vendr, Chainalysis](https://costbench.com/software/crypto-compliance/chainalysis/hidden-costs/): USD 50.000 a 200.000/año.
- [FintechSpecs, Unit21](https://fintechspecs.com/?p=2110): USD 33.000 a 80.000/año.
- [Sumsub](https://sumsub.com/pricing/): USD 1,35 a 1,85 por verificación.
- [Scrut, SOC 2](https://www.scrut.io/soc-2/cost-of-soc-2-audit): USD 30.000 a 100.000.
- [Revelo, Argentina](https://www.revelo.com/salaries/back-end-developer-salary-argentina): costo total estimado por ingeniero senior \~USD 103.000/año.

## Ejercicio conceptual de priorización: iniciativas priorizadas, FTEs y presupuesto

Ejercicio conceptual para ordenar prioridades y dimensionar esfuerzo, no un presupuesto aprobado: los FTE son asignación pico sobre la organización objetivo y los costos son rangos públicos de referencia sujetos a cotización.

| # | Iniciativa | Equipo(s) | FTE pico | Proveedores (USD/año, rango público, a cotizar) |
| --- | --- | --- | --- | --- |
| 1 | Frenar el daño (Fase 0) | Money Core, Chain & Markets | 4 (M1–M2) | — |
| 2 | Ledger v1/v2 (Kotlin/Multi-AZ) + migración fases 1–5 + holds Tarjeta | Money Core (+ apoyo App & Growth en Tarjeta) | 7–8 (M1–M9) | — *(infra presupuestada en iniciativa 7)* |
| 3 | Custodia MPC y reparto 2/8/90 | Chain & Markets, Security | 3 (M1–M3) | MPC: desde 36k; segundo RPC: \~15k–30k |
| 4 | Controles base, SOC 2 Tipo I (Q3) y observación Tipo II (Q4) | Security, Platform | 4 | Auditoría (Tipo I + II): 40k–100k; vCISO Q1: \~30k–45k |
| 5 | AML en tiempo real y Motor de controles | Risk & Trust | 3 | KYT: 50k–200k; casos AML: 33k–80k; fraude dispositivo: \~30k–60k |
| 6 | Conciliación automática y saneamiento multi-moneda (0,4% ARS + base) | Risk & Trust | 2 | — |
| 7 | EKS, RDS Multi-AZ (+ réplica dedicada y extracción lógica), nodos, on-call, observabilidad y carga E2E | Platform | 4–5 | Infra incremental (EKS + RDS Multi-AZ + réplica + nodos): \~80k–140k; observabilidad/on-call: \~35k–70k |
| 8 | Lanzamiento Colombia (Q3) y Chile (Q4) | App & Growth, Risk & Trust, Money Core (conectores) | 6–7 (M5–M12) | KYC: USD 1,35–1,85 por verificación |
| 9 | Extracción de servicios en EKS (Q2, Q3 y Q4) | Money Core, Chain & Markets, Risk & Trust | 4 (escalonado) | — |
| 10 | Motor de Recruiting (foco de la gente de Talent en el plan de hiring y hunting de los EMs, Q1–Q3) | RR.HH. + Liderazgo Eng | — | Sin fees de agencia: se usa la gente de Talent que ya está en el headcount de RR.HH. |

## Supuestos

1. Los 150 TPS de pico son operaciones de negocio, no consultas. Triplicar da \~450 TPS de pico; se diseña y prueba el Ledger para el doble (\~900 TPS).
2. Pampa opera sobre AWS (RDS Postgres, AWS KMS y contenedores), consistente con el stack actual de Node.js + Postgres + KMS cloud descrito en el enunciado.
3. El monolito actual llama a PSPs, exchanges y nodos de forma síncrona dentro del request, con reintentos del cliente HTTP.
4. El monitor on-chain actual acredita llamando directo a la API del monolito.
5. El monolito actual firma retiros on-chain usando AWS KMS y transmite al nodo.
6. Las reglas AML actuales corren una vez al día sobre la réplica de lectura de Postgres.
7. Los costos de proveedores del ejercicio de priorización son rangos públicos de referencia sujetos a cotización formal. Los FTE por iniciativa indican asignación pico sobre la organización objetivo de 46 personas.
8. Pampa ya tiene una cuenta root de emergencia (break-glass) de AWS, con MFA físico en manos de CEO y CTO y separada de los accesos operativos de los ingenieros. La respuesta al SEV1 (2.4) la usa para deshabilitar las claves KMS y revocar roles IAM.
