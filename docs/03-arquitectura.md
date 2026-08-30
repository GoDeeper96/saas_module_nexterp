# Arquitectura

> **Regla de este documento:** se distingue siempre entre **lo que ya está
> desplegado y corriendo** y **lo que es propuesta**. No mezclar las dos
> columnas al leer. Todo lo marcado como desplegado fue verificado contra la
> infraestructura real, no contra memoria.

---

## Parte A — Estado real hoy

La plataforma base ya está desplegada en AWS, en **tres ambientes
independientes** (desarrollo, QA, producción), en la región `us-west-2`, con
pipeline de CI/CD por rama.

### A.1 — Lo que ya existe

| Componente | Estado |
|---|---|
| API Gateway REST con dominio propio por ambiente | ✅ Desplegado |
| Cognito User Pool + Client | ✅ Desplegado |
| 17 tablas DynamoDB | ✅ Desplegadas |
| 9 funciones Lambda (Python 3.13) | ✅ Desplegadas |
| Lambda Layer compartido con los modelos de datos | ✅ Desplegado |
| KMS para credenciales de facturación | ✅ Desplegado |
| S3 para logos y archivos | ✅ Desplegado |
| Pipeline CI/CD (3 ramas → 3 ambientes) | ✅ Desplegado |
| Hosting del frontend | ✅ Desplegado |

### A.2 — Funciones Lambda actuales

| Función | Dominio | Estado |
|---|---|---|
| `AuthFunction` | Login, refresco, roles, permisos | ✅ Completa |
| `UserFunction` | Usuarios | ✅ Completa |
| `EnterpriseFunction` | Empresas (multi-tenant) | ✅ Completa |
| `CompanyFunction` | Sucursales / razones sociales | ✅ Completa |
| `CustomerFunction` | Clientes | ✅ Completa |
| `ProductFunction` | Productos, categorías | ⚠️ Variantes y reglas de precio devuelven `501` |
| `InventoryFunction` | Almacenes, stock, movimientos | ✅ Completa |
| `SalesFunction` | Ventas, líneas, pagos, SUNAT | ✅ Completa |
| `SettingsFunction` | Series de documento, config SUNAT | ✅ Completa |

### A.3 — Lo que este proyecto agrega

| Función nueva | Dominio | Épica |
|---|---|---|
| `PromotionsFunction` | Bonificaciones: reglas, evaluación, simulación, redenciones | 2 |
| `ProductionFunction` | Órdenes, fases, guías, despachos, conciliaciones | 4 |
| `SupplierFunction` | Proveedores | 4 |

Más el desbloqueo de variantes dentro de `ProductFunction` (Épica 1).

---

## Parte B — Principios de arquitectura

Cinco reglas que gobiernan todo lo que se construya aquí. No son preferencias.

### B.1 — Una función Lambda por dominio, no por endpoint

Cada módulo es **una** función con enrutamiento interno por método y ruta. Evita
cientos de funciones con arranque en frío propio y mantiene el despliegue de un
módulo aislado del resto.

```
API Gateway  →  PromotionsFunction  →  app.py (router)
                                          ├─> service/PromotionService.py
                                          ├─> service/RuleEvaluator.py
                                          └─> service/RedemptionService.py
```

### B.2 — Capas: handler → servicio → modelo

- `app.py` — traduce el evento de API Gateway, enruta, formatea respuesta y CORS. **Sin lógica de negocio.**
- `service/` — toda la lógica. No conoce HTTP.
- `layers/dynamodb/` — modelos de datos compartidos entre funciones.

Un servicio debe poder probarse sin construir un evento HTTP.

### B.3 — Multi-empresa en el modelo, no en la infraestructura

Toda entidad lleva `enterpriseId` y todo índice de consulta parte de él.
**Nunca** se resuelve multi-tenancy clonando el despliegue.

> Esto no es teoría: el enfoque contrario —una copia del código por cliente— es
> exactamente lo que produce sistemas imposibles de mantener. Un cliente nuevo
> debe ser un registro en una tabla.

### B.4 — Un solo camino de código para evaluar y simular

El motor de bonificaciones tiene **una** implementación con bandera `dry_run`.
Prohibido crear una función espejo para simulación.

> Regla escrita a partir de un fallo real observado: en el sistema de origen las
> variantes "ejecución" y "consulta" divergieron hasta acumular ~4.000 líneas
> duplicadas con 55% de coincidencia literal. Es la principal deuda técnica que
> este rediseño elimina.

### B.5 — Degradación sin caída de la venta

Si el motor de promociones falla, **la venta procede sin promociones**. Nunca se
bloquea el cobro por un módulo accesorio. Aplica igual a producción y reportes.

---

## Parte C — Arquitectura AWS

```mermaid
flowchart TB
    U["Cajero / Comercial / Producción"] --> AMP["Frontend<br/>(React + Vite)"]
    AMP -->|"HTTPS + JWT"| APIGW["API Gateway REST<br/>(dominio por ambiente)"]
    APIGW -->|"Authorizer"| COG["Cognito User Pool"]

    APIGW --> AUTH["AuthFunction"]
    APIGW --> PROD["ProductFunction"]
    APIGW --> INV["InventoryFunction"]
    APIGW --> SALE["SalesFunction"]
    APIGW --> PROMO["PromotionsFunction 🆕"]
    APIGW --> PRODUC["ProductionFunction 🆕"]
    APIGW --> SUPP["SupplierFunction 🆕"]
    APIGW --> SET["SettingsFunction"]

    AUTH --> LAYER["Lambda Layer<br/>modelos compartidos"]
    PROD --> LAYER
    INV --> LAYER
    SALE --> LAYER
    PROMO --> LAYER
    PRODUC --> LAYER
    SUPP --> LAYER

    LAYER --> DDB[("DynamoDB<br/>tablas por dominio")]

    SALE -->|"emitir comprobante"| SFN["Step Functions 🆕<br/>Emisión SUNAT"]
    SFN --> SUNATFN["SunatFunction 🆕"]
    SUNATFN --> KMS["KMS<br/>credenciales"]
    SUNATFN -->|"HTTPS"| OSE["Proveedor OSE<br/>(Nubefact / ApiSunat)"]
    OSE -->|"CDR"| SUNAT["SUNAT"]

    SALE --> S3[("S3<br/>comprobantes, logos")]
    PROMO --> DDB
```

### C.1 — Servicios usados

| Servicio | Uso | Estado |
|---|---|---|
| **Lambda** | Un runtime por dominio, Python 3.13 | ✅ + 3 nuevas |
| **API Gateway REST** | Fachada única, dominio propio por ambiente | ✅ |
| **Cognito** | Autenticación, refresco de token | ✅ |
| **DynamoDB** | Todas las tablas, `PAY_PER_REQUEST` | ✅ + nuevas |
| **Lambda Layers** | Modelos compartidos | ✅ |
| **KMS** | Cifrado de credenciales de facturación | ✅ |
| **S3** | Archivos y comprobantes | ✅ |
| **Step Functions** | Orquestación de emisión SUNAT con reintentos | 🆕 Propuesta |
| **EventBridge** | Eventos de dominio entre módulos | 🆕 Propuesta |
| **SQS + DLQ** | Cola de reintentos de emisión | 🆕 Propuesta |
| **CloudWatch** | Logs y métricas | ✅ |

### C.2 — Por qué Step Functions para SUNAT

Emitir un comprobante **no es una llamada síncrona confiable**:

- El proveedor OSE puede tardar, fallar o estar caído.
- SUNAT puede aceptar, rechazar u observar.
- Un rechazo puede ser reintentable (red) o definitivo (datos mal formados) — y se tratan distinto.
- El cajero **no puede esperar** a que SUNAT responda para entregar el producto.

Por eso la emisión es un **flujo asíncrono con estado durable**: la venta se
cierra al instante, el comprobante viaja por su propia máquina de estados, y el
resultado se refleja después. Es el mismo patrón que usamos para flujos largos
en otros proyectos.

---

## Parte D — Flujo de venta: del cobro a la aceptación de SUNAT

El flujo completo, que es lo que se muestra en la demo.

```mermaid
sequenceDiagram
    autonumber
    participant C as Cajero (POS)
    participant API as API Gateway
    participant S as SalesFunction
    participant P as PromotionsFunction
    participant I as InventoryFunction
    participant D as DynamoDB
    participant SF as Step Functions
    participant O as Proveedor OSE
    participant SU as SUNAT

    C->>API: agregar producto al carrito
    API->>P: evaluar(carrito, cliente) [dry_run]
    P-->>C: promociones aplicables + obsequios + ahorro
    Note over C,P: se repite en cada cambio del carrito<br/>objetivo < 300 ms

    C->>API: cobrar (medio de pago, monto)
    API->>S: crearVenta(...)

    rect rgb(238,246,255)
    Note over S,D: Transacción de cierre
    S->>P: evaluar(carrito, cliente) [definitivo]
    P->>D: registrar redenciones + incrementar límites (atómico)
    P-->>S: descuentos y obsequios confirmados
    S->>D: guardar Venta + Líneas + Pago
    S->>I: descontar stock (productos + obsequios)
    I->>D: registrar movimientos de salida
    S->>D: reservar correlativo de serie (atómico)
    end

    S-->>C: venta cerrada + comprobante impreso
    Note over C: el cliente ya se puede ir

    S->>SF: iniciar emisión (async)

    rect rgb(240,248,240)
    Note over SF,SU: Emisión asíncrona con reintentos
    SF->>O: enviar comprobante (credenciales desde KMS)
    O->>SU: transmitir
    SU-->>O: CDR (aceptado / rechazado / observado)
    O-->>SF: resultado
    alt aceptado
        SF->>D: estado = aceptado + guardar CDR
    else error de red o timeout
        SF->>SF: reintento con espera exponencial (máx. 5)
        Note over SF: al agotarse → DLQ + alerta
    else rechazado por datos
        SF->>D: estado = rechazado + motivo
        Note over SF: no se reintenta; requiere corrección humana
    end
    end

    SF-->>C: actualización de estado del comprobante
```

### D.1 — Garantías del flujo

| # | Garantía | Cómo se cumple |
|---|---|---|
| G1 | El cajero nunca espera a SUNAT | La emisión arranca después de cerrar la venta |
| G2 | El correlativo no salta ni se duplica | Contador atómico en DynamoDB por empresa+tipo+serie |
| G3 | El precio final lo calcula el servidor | Reevaluación definitiva al cerrar; el carrito es vista previa |
| G4 | Los límites de promoción no se pasan | Incremento atómico condicional; falla la venta si se excede |
| G5 | Stock y venta son consistentes | Falla el descuento de stock → se revierte la venta completa |
| G6 | Un fallo del OSE no pierde el comprobante | Estado durable en Step Functions + reintentos + DLQ |
| G7 | Un rechazo por datos no se reintenta en bucle | Se distinguen errores reintentables de definitivos |
| G8 | Las credenciales nunca viajan en claro | Cifradas con KMS, descifradas solo en memoria de Lambda |

### D.2 — Estados del comprobante

```mermaid
stateDiagram-v2
    [*] --> pendiente: venta cerrada
    pendiente --> enviado: transmitido al OSE
    enviado --> aceptado: CDR conforme
    enviado --> observado: CDR con observaciones
    enviado --> rechazado: CDR de rechazo
    enviado --> pendiente: error reintentable
    rechazado --> pendiente: corregido y reenviado
    observado --> aceptado: subsanado
    aceptado --> anulado: nota de crédito
    anulado --> [*]
    aceptado --> [*]
```

**Regla:** un comprobante `aceptado` **jamás** se borra ni se edita. Se corrige
con Nota de Crédito, como exige SUNAT.

---

## Parte E — Flujo de producción

El proceso central del cliente, modelado tal cual lo ejecutan.

```mermaid
flowchart LR
    OP["Orden de producción<br/>PENDIENTE"] --> RUTA{"Ruta de fases"}
    RUTA --> F1["Fase: Corte"]
    F1 --> G1["Guía SERVICIOS<br/>→ taller"]
    G1 -->|"transferencia de inventario"| ALM["Almacén virtual<br/>del proveedor"]
    ALM --> DES["Despacho de retorno"]
    DES --> CONF["conforme →<br/>fase siguiente"]
    DES --> CAI["caídos →<br/>salida por merma"]
    DES --> INC["incompletos →<br/>quedan pendientes"]
    CONF --> F2["Fase: Estampado"]
    F2 --> MAS["… resto de la ruta"]
    MAS --> FIN["Orden FINALIZADO"]
    DES --> CONC["Conciliación<br/>(costo sobre conformes)"]
    CONC --> PAGO["Pago al proveedor"]
```

### E.1 — Decisión clave: el taller es un almacén

Un proveedor tercerizado se modela como un **almacén virtual**. Enviar mercadería
a un taller es una **transferencia entre almacenes** — que ya está implementada y
probada.

Esto da tres cosas gratis:

1. Trazabilidad de dónde está físicamente cada unidad, en todo momento.
2. Valorización de la mercadería en poder de terceros.
3. La merma es una salida de inventario normal, con motivo — no un concepto aparte.

### E.2 — Ecuación de merma

Por cada línea de despacho:

```
enviado = conforme + caídos + incompletos + pendiente
```

- `conforme + caídos + incompletos > enviado` → **se rechaza** (HU-PRO-05, CA-3)
- `pendiente = 0` → la guía pasa a `FINALIZADO`
- `% merma = caídos / enviado`, acumulable por fase y por proveedor

El costo del servicio se calcula sobre **conformes**, no sobre enviados: el
taller cobra por lo que entregó bien.

---

## Parte F — Modelo de datos nuevo

Sigue las convenciones ya vigentes: `PAY_PER_REQUEST`, índices secundarios que
arrancan por `enterpriseId`, auditoría con `createdAt`/`updatedAt`/`createdBy`, y
anulación lógica.

### F.1 — Bonificaciones

| Tabla | Clave | Índices | Propósito |
|---|---|---|---|
| `promotions` | `promotionId` | `enterpriseId`+`priority`, `enterpriseId`+`code` | Cabecera de promoción con condiciones y vigencia |
| `promotion-rewards` | `rewardId` | `promotionId` | Beneficios (descuento u obsequio) |
| `promotion-redemptions` | `redemptionId` | `promotionId`+`createdAt`, `saleId`, `customerId`+`createdAt` | Registro inmutable de aplicaciones reales |
| `promotion-counters` | `counterId` | `promotionId` | Contadores atómicos de límite global y por cliente |
| `promotion-audit` | `auditId` | `promotionId`+`createdAt` | Bitácora de cambios |

**Nota:** la tabla `price-rules` ya desplegada se conserva para reglas de precio
simples. `promotions` es el motor de reglas completo. No se fuerza todo en una
tabla: son dos conceptos distintos con ciclos de vida distintos.

### F.2 — Producción

| Tabla | Clave | Índices | Propósito |
|---|---|---|---|
| `production-orders` | `orderId` | `enterpriseId`+`createdAt`, `customerId`, `status` | Orden de producción |
| `production-order-items` | `itemId` | `orderId` | Detalle por combo color × talla |
| `production-phases` | `phaseId` | `enterpriseId`+`sortOrder` | Catálogo de fases |
| `production-routes` | `routeId` | `orderId` | Ruta de fases asignada a una orden |
| `transfer-guides` | `guideId` | `enterpriseId`+`createdAt`, `orderId`, `supplierId`, `status` | Guía de traslado |
| `transfer-guide-items` | `itemId` | `guideId` | Detalle enviado |
| `dispatches` | `dispatchId` | `guideId`, `enterpriseId`+`createdAt` | Despacho de retorno |
| `dispatch-items` | `itemId` | `dispatchId` | Conforme / caídos / incompletos |
| `reconciliations` | `reconciliationId` | `supplierId`+`createdAt`, `guideId` | Conciliación de costo |
| `suppliers` | `supplierId` | `enterpriseId`+`name`, `taxId` | Proveedores |

### F.3 — Catálogo

| Tabla | Clave | Índices | Propósito |
|---|---|---|---|
| `colors` | `colorId` | `enterpriseId`+`name` | Maestro de colores |
| `sizes` | `sizeId` | `enterpriseId`+`sortOrder` | Maestro de tallas con orden propio |

---

## Parte G — Estructura del repositorio

```
backend/sam/
├── template.yaml
├── samconfig.toml
├── layers/dynamodb/python/
│   ├── models.py
│   ├── auth_models.py          # existente
│   ├── base_models.py          # existente
│   ├── products_models.py      # existente + colores, tallas
│   ├── inventory_models.py     # existente
│   ├── sales_models.py         # existente
│   ├── sunat_models.py         # existente
│   ├── promotions_models.py    # 🆕 Épica 2
│   └── production_models.py    # 🆕 Épica 4
└── functions/core/
    ├── auth/  user/  enterprise/  company/  customer/
    ├── product/                 # + VariantService, ColorService, SizeService
    ├── inventory/  sales/  settings/
    ├── promotions/              # 🆕
    │   ├── app.py
    │   ├── service/
    │   │   ├── PromotionService.py
    │   │   ├── RuleEvaluator.py      # el corazón
    │   │   ├── RewardCalculator.py
    │   │   ├── LimitService.py
    │   │   └── RedemptionService.py
    │   ├── type/routerPromotions.py
    │   └── tests/
    ├── production/              # 🆕
    └── supplier/                # 🆕

frontend/src/app/
├── auth/ users/ roles/ customers/ products/ inventory/ sales/ settings/
├── promotions/                  # 🆕
│   ├── components/RuleBuilder/
│   ├── pages/  services/  stores/  types/
└── production/                  # 🆕
```

Cada módulo replica la estructura ya vigente: `components/`, `pages/`,
`services/`, `stores/`, `types/`. Estado global con la librería de estado ya
adoptada; nunca contexto de React para estado de aplicación.

---

## Parte H — Rendimiento

| Operación | Objetivo | Estrategia |
|---|---|---|
| Evaluar carrito | < 300 ms | Promociones activas en caché en memoria de Lambda, invalidadas por versión |
| Cerrar venta | < 1 s | Escrituras agrupadas; SUNAT fuera del camino crítico |
| Simulación | < 500 ms | Mismo motor, sin escrituras |
| Tablero de producción | < 2 s (200 órdenes) | Índice por `enterpriseId`+`status`, proyección parcial |

**Caché de promociones.** Cada Lambda mantiene en memoria las promociones
activas de la empresa con TTL corto y una clave de versión que se incrementa al
guardar una promoción. Evita leer DynamoDB en cada tecla del cajero sin dejar la
caché rancia tras un cambio.

---

## Parte I — Lo que NO se hace

| Decisión | Motivo |
|---|---|
| No migrar el motor de reglas línea por línea | ~19.700 líneas con ~4.000 duplicadas. Se porta el **modelo declarativo**, se reescribe el evaluador |
| No portar código del sistema actual del cliente | Otro motor de base de datos, otro lenguaje, y problemas de seguridad conocidos (secretos embebidos, SQL concatenado) |
| No usar frameworks CSS utilitarios | El proyecto ya tiene librería de componentes definida |
| No usar contexto de React para estado global | Convención ya establecida |
| No una Lambda por endpoint | Arranque en frío y complejidad de despliegue |
| No borrado físico en ninguna entidad | Requisito del dominio (RF-PLT-08) |
| No confiar en el cliente para calcular precios | Riesgo de manipulación |
| No duplicar el motor para simular | Regla B.4 |

---

## Parte J — Riesgos abiertos

| # | Riesgo | Impacto | Mitigación |
|---|---|---|---|
| J.1 | La GRE (guía 09) puede ser bloqueante | Alto | Preguntar antes de comprometer fecha (pregunta D.1 de requisitos) |
| J.2 | El evaluador puede volverse el nuevo monolito | Alto | Regla B.4 + cobertura de pruebas por caso de promoción |
| J.3 | DynamoDB no hace consultas analíticas | Medio | Reportes pesados a un almacén aparte cuando aparezcan |
| J.4 | Migración de datos históricos no estimada | Alto | Preguntar si migran o arrancan limpio (pregunta D.5) |
| J.5 | Concurrencia en límites de promoción | Medio | Escritura condicional atómica; probado con carga concurrente |
| J.6 | Producción es el 36% del sistema del cliente | Alto | Alcance por fases, declarado abiertamente en el pitch |
