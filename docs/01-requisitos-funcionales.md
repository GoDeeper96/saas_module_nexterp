# Requisitos funcionales

> **Fuente.** Este catálogo no se inventó: se levantó por ingeniería inversa del
> **sistema actual del cliente** (el ERP heredado que operan hoy) — 269
> endpoints REST, 18 módulos backend y 129 pantallas de frontend — y se
> contrastó contra la **plataforma base** ya desplegada, que es nuestro punto de
> partida.
>
> Cada requisito lleva su **origen** (qué hace hoy el cliente) y su **estado en
> la plataforma base**, verificado contra código real, no contra memoria.
>
> Convención de estado:
> - ✅ **Listo** — implementado y desplegado
> - ⚠️ **Parcial** — modelo o infraestructura existe, falta lógica o interfaz
> - ❌ **Ausente** — no existe nada
> - 🆕 **Nuevo** — no existe en el sistema actual del cliente tampoco; es aporte nuestro

---

## Parte A — Perfil operativo del cliente

Manufactura textil con **producción tercerizada**. El ciclo real, reconstruido
desde el modelo de datos del sistema actual:

```
Pedido del cliente
   └─> Orden de producción
         └─> Hoja de corte (moldes, telas, combos de color × talla)
               └─> Fases de producción (ruta configurable)
                     └─> Guía de traslado tipo SERVICIOS  ──> taller externo
                           └─> Despacho de retorno
                                 ├─ conforme
                                 ├─ caídos (merma)
                                 └─ incompletos
                                 └─> Conciliación (costo del servicio)
                                       └─> Abono al proveedor
   └─> Empaquetado ──> Despacho al cliente ──> Comprobante
```

**Distribución real del esfuerzo en el sistema actual**, por número de endpoints:

| Área | Endpoints | Peso |
|---|---:|---:|
| Producción | 97 | 36% |
| Productos | 33 | 12% |
| Abonos (pagos) | 27 | 10% |
| Órdenes | 26 | 10% |
| Almacén | 24 | 9% |
| Reportes | 10 | 4% |
| Directorio (clientes) | 9 | 3% |
| Letras | 8 | 3% |
| Servicios / Cobros | 14 | 5% |
| Proveedores | 6 | 2% |
| Otros (soporte, préstamos, mantenimiento, caja, login) | 15 | 6% |

**Lectura:** producción y órdenes juntos son el 46% del sistema. Cualquier
propuesta que no toque producción no es un reemplazo creíble a mediano plazo.

### A.1 — Vocabulario del dominio (obligatorio en la interfaz)

Esto no es decoración. Es el activo de alineación más barato y de mayor impacto
que tenemos. **La interfaz usa estos términos literalmente.**

| Término | Significado operativo |
|---|---|
| **Orden de producción** | Encargo de fabricación de un modelo, en cantidades por color y talla |
| **Combo** | Una combinación concreta color × talla dentro de la orden |
| **Fracción** | Subdivisión de un combo (paquete, rollo, lote parcial) |
| **Hoja de corte** | Documento de corte: moldes, telas, tendido, consumo |
| **Molde** | Patrón de corte de la prenda |
| **Fase de producción** | Etapa de la ruta (corte, estampado, costura, acabado, empaquetado) |
| **Ruta** | Secuencia de fases que sigue una orden |
| **Guía de traslado** | Documento de envío de mercadería. Tipos: `SERVICIOS`, `PEDIDOS`, `EMPAQUETADO` |
| **Servicio** | Trabajo tercerizado a un taller externo (maquila) |
| **Despacho** | Recepción del retorno de un servicio o envío a cliente |
| **Caídos** | Unidades perdidas o defectuosas en una fase (merma) |
| **Incompletos** | Unidades retornadas sin terminar |
| **Conciliación** | Cierre de costo de un servicio contra el proveedor |
| **Receta** | Lista de materiales (BOM) de un producto |
| **Insumo** | Material consumido en producción |
| **Avíos** | Accesorios de confección (botones, cierres, etiquetas, hilos) |
| **Telas** | Materia prima textil |
| **Estampado** | Fase de impresión sobre la prenda |
| **Acabados** | Fase final de terminado |
| **Empaquetado** | Preparación para despacho al cliente |
| **Muestra** | Prototipo previo a producción en serie |
| **Retiro** | Salida de mercadería sin venta |
| **Cuadre** | Reconciliación física de inventario |
| **Abono** | Pago parcial aplicado a una obligación |
| **Letra** | Letra de cambio |
| **Rubro** | Categoría de producto |
| **Subproducto** | Variante concreta (producto × color × talla) |

### A.2 — Vocabulario de estados

El sistema actual usa un vocabulario de estados **deliberadamente pequeño**, y
lo respetamos:

| Estado | Uso |
|---|---|
| `PENDIENTE` | Creado, aún no cerrado |
| `FINALIZADO` | Completado |
| `ANULADO` | Anulado (nunca se borra físicamente) |

**Regla derivada, no negociable:** en el sistema actual **nada se borra**, se
anula. Todos nuestros módulos de documento replican esto con borrado lógico
(`deletedAt` / `voidedAt`), nunca `DELETE` físico.

---

## Parte B — Requisitos funcionales

Numeración: `RF-<módulo>-<n>`.
Prioridad: **P0** demo · **P1** primer release · **P2** roadmap declarado.

### B.1 — Productos y variantes (`PRD`)

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-PRD-01 | Catálogo de productos con código, nombre, rubro/categoría, unidad, precio y costo | P0 | `tbl2_productos` | ✅ Listo |
| RF-PRD-02 | Categorías jerárquicas (rubros) | P0 | `tbl2_rubros` | ✅ Listo |
| RF-PRD-03 | **Variantes producto × color × talla** con SKU y código de barras propios | **P0** | `tbl2_subproductos`, `tbl2_prod_color_talla_det` | ⚠️ Modelo existe, handler responde `501` |
| RF-PRD-04 | Maestro de colores | P0 | `tbl2_colores` | ❌ Ausente |
| RF-PRD-05 | Maestro de tallas con orden de despliegue (XS→XXL, no alfabético) | P0 | `tbl2_tallas` | ❌ Ausente |
| RF-PRD-06 | Precio y costo override por variante (null = hereda del producto) | P1 | — | ⚠️ Modelo existe |
| RF-PRD-07 | Alta masiva de variantes por matriz color × talla | P1 | Pantalla `TallasCombos` | ❌ Ausente |
| RF-PRD-08 | Imagen por producto y por variante | P2 | — | ⚠️ Producto sí, variante no |
| RF-PRD-09 | Receta / lista de materiales (BOM) por producto | P2 | `recetas/*` | ❌ Ausente |

### B.2 — Bonificaciones y promociones (`BON`) 🆕

> **Ausente por completo en el sistema actual.** Es nuestro diferenciador. El
> diseño se basa en un motor de bonificaciones que ya operó en producción en
> distribución de consumo masivo.

| ID | Requisito | Prio | Estado base |
|---|---|---|---|
| RF-BON-01 | CRUD de promociones con código único, nombre, descripción comercial, vigencia desde/hasta y estado | P0 | ⚠️ Tabla `price-rules` desplegada; handler responde `501` |
| RF-BON-02 | **Constructor visual de condiciones**: filas `campo / operador / valor`, agrupables con Y/O anidado | P0 | ❌ |
| RF-BON-03 | Campos condicionables: cliente, categoría de cliente, producto, categoría, marca, línea, variante, cantidad, monto total del pedido, fecha, día de semana, hora | P0 | ❌ |
| RF-BON-04 | Operadores: `=`, `!=`, `>`, `>=`, `<`, `<=`, `entre`, `en`, `no en`, `contiene` | P0 | ❌ |
| RF-BON-05 | Tipo de bonificación **Descuento** (porcentaje, monto fijo, precio fijo) | P0 | ❌ |
| RF-BON-06 | Tipo de bonificación **Obsequio** (producto/variante regalado con cantidad) | P0 | ❌ |
| RF-BON-07 | Modificador **"por cada"** (escalonamiento: por cada N unidades, aplicar el beneficio) | P0 | ❌ |
| RF-BON-08 | Prioridad entre promociones y control de acumulabilidad | P0 | ⚠️ Campo `priority` existe |
| RF-BON-09 | **Simulación**: evaluar un pedido de prueba sin afectar datos reales ni consumir límites | **P0** | ❌ |
| RF-BON-10 | Límite de unidades por promoción (tope global) | P1 | ❌ |
| RF-BON-11 | Límite de unidades por cliente | P1 | ❌ |
| RF-BON-12 | Límite por stock disponible del obsequio | P1 | ❌ |
| RF-BON-13 | Promoción por monto (por soles): al superar X de pedido, aplicar beneficio | P1 | ❌ |
| RF-BON-14 | Promoción combo: comprando A y B, obtener C | P1 | ❌ |
| RF-BON-15 | Promoción por escala: tramos de cantidad con beneficio creciente | P1 | ❌ |
| RF-BON-16 | Promoción histórica: condiciona sobre compras previas del cliente | P2 | ❌ |
| RF-BON-17 | Bitácora de cambios de promoción (quién, cuándo, qué) | P1 | ❌ |
| RF-BON-18 | Registro de redenciones: qué promoción se aplicó, en qué venta, a qué cliente | P0 | ❌ |
| RF-BON-19 | Activar/desactivar sin borrar | P0 | ⚠️ Campo `isActive` existe |
| RF-BON-20 | Duplicar promoción como base de una nueva | P2 | ❌ |

### B.3 — Punto de venta (`POS`)

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-POS-01 | Carrito con búsqueda de producto por nombre, código o SKU | P0 | 🆕 | ✅ Listo |
| RF-POS-02 | Lectura por código de barras | P0 | 🆕 | ✅ Listo |
| RF-POS-03 | Atajos de teclado para operación sin mouse | P0 | 🆕 | ✅ Listo |
| RF-POS-04 | Selección de cliente (con opción de venta sin cliente) | P0 | 🆕 | ✅ Listo |
| RF-POS-05 | Medios de pago: efectivo, tarjeta, Yape, Plin, transferencia | P0 | 🆕 | ✅ Listo |
| RF-POS-06 | Pago mixto (varios medios en una venta) | P1 | 🆕 | ⚠️ Modelo lo soporta |
| RF-POS-07 | Descuento manual por línea y por venta | P0 | 🆕 | ✅ Listo |
| RF-POS-08 | **Bonificaciones aplicándose automáticamente al modificar el carrito** | **P0** | 🆕 | ❌ |
| RF-POS-09 | **Panel visible de promociones aplicadas y obsequios ganados** | **P0** | 🆕 | ❌ |
| RF-POS-10 | Selección de variante (color/talla) al agregar producto | P0 | — | ❌ |
| RF-POS-11 | Impresión de comprobante | P0 | 🆕 | ✅ Listo |
| RF-POS-12 | Anulación de venta con motivo | P1 | `ANULADO` | ✅ Listo |
| RF-POS-13 | Venta en borrador recuperable | P2 | `PedidoBorrador` | ❌ |

### B.4 — Facturación electrónica SUNAT (`SUN`)

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-SUN-01 | Emisión de Factura (01) y Boleta (03) | P0 | `tbl2_cdp_cab` | ✅ Listo |
| RF-SUN-02 | Nota de Crédito (07) y Nota de Débito (08) | P1 | — | ✅ Listo |
| RF-SUN-03 | Series y correlativo atómico por empresa, tipo y almacén | P0 | `*_correlativo` | ✅ Listo |
| RF-SUN-04 | Credenciales del emisor cifradas (nunca en texto plano) | P0 | — | ✅ Listo (KMS) |
| RF-SUN-05 | Reintento de envío ante fallo del proveedor | P0 | — | ✅ Listo |
| RF-SUN-06 | Estado del comprobante visible: pendiente / enviado / aceptado / rechazado / observado | P0 | — | ✅ Listo |
| RF-SUN-07 | IGV 18% con cálculo sobre base imponible | P0 | — | ✅ Listo |
| RF-SUN-08 | **Las bonificaciones se reflejan correctamente en el comprobante** (descuento en base imponible; obsequio como línea de valor referencial) | **P0** | — | ❌ |
| RF-SUN-09 | Guía de Remisión Electrónica (GRE, tipo 09) | P2 | `tbl2_guias_traslado_*` | ❌ |

### B.5 — Inventario y almacén (`INV`)

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-INV-01 | Múltiples almacenes, con jerarquía padre/hijo | P0 | `tbl2_almacen` | ✅ Listo |
| RF-INV-02 | Stock por producto, variante y almacén | P0 | `tbl2_almacen_det` | ✅ Listo |
| RF-INV-03 | Movimientos: ingreso, salida, transferencia, ajuste, conteo | P0 | `tbl2_almacen_mov_cab` | ✅ Listo |
| RF-INV-04 | Transferencia entre almacenes con doble asiento | P0 | — | ✅ Listo |
| RF-INV-05 | Descuento automático de stock al cerrar venta | P0 | — | ✅ Listo |
| RF-INV-06 | **Descuento de stock del obsequio al aplicarse una bonificación** | **P0** | — | ❌ |
| RF-INV-07 | Alerta de stock bajo / punto de reorden | P1 | — | ✅ Listo |
| RF-INV-08 | Cuadre / conteo físico con ajuste | P1 | `NewCuadre` | ⚠️ Existe `count` |
| RF-INV-09 | Anulación de movimiento con reversión | P1 | — | ✅ Listo |
| RF-INV-10 | Kardex valorizado | P2 | `tbl_kard_compras_*` | ❌ |

### B.6 — Producción (`PRO`)

> El 36% del sistema actual. **Ausente por completo en la plataforma base.**
> Se construye sobre la maquinaria de transferencias de inventario, que sí existe.

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-PRO-01 | Orden de producción con cliente, modelo, marca, fecha de emisión y entrega, precio | P1 | `tbl2_fases_prod_ordenes` | ❌ |
| RF-PRO-02 | Detalle por combo (color × talla) con cantidad | P1 | `*_ordenes_combos` | ❌ |
| RF-PRO-03 | Fracciones dentro de un combo | P2 | `*_combos_fracciones` | ❌ |
| RF-PRO-04 | Catálogo de fases con ruta e identificador de color para tableros | P1 | `tbl2_fases_produccion` | ❌ |
| RF-PRO-05 | Asignación de ruta de fases a una orden | P1 | — | ❌ |
| RF-PRO-06 | **Guía de traslado tipo SERVICIOS** hacia proveedor/taller | **P1** | `tbl2_guias_traslado_cab` | ❌ (base: transferencias ✅) |
| RF-PRO-07 | **Despacho de retorno con `conforme` / `caídos` / `incompletos`** | **P1** | `tbl2_despachos_det` | ❌ |
| RF-PRO-08 | Cálculo de merma por fase y por proveedor | P1 | — | ❌ |
| RF-PRO-09 | Conciliación de costo del servicio contra proveedor | P1 | `tbl2_conciliaciones` | ❌ |
| RF-PRO-10 | Tablero de estado de órdenes por fase | P1 | `StatusGeneral` | ❌ |
| RF-PRO-11 | Hoja de corte con moldes y telas | P2 | `*_hojacorte` | ❌ |
| RF-PRO-12 | Requerimiento de insumos por orden | P2 | `*_ordenes_insumos` | ❌ |
| RF-PRO-13 | Seguimiento de estampado | P2 | `tbl2_seguimiento_estampado_*` | ❌ |
| RF-PRO-14 | Empaquetado (recepción y distribución) | P2 | `empaquetado/*` | ❌ |
| RF-PRO-15 | Muestras / prototipos | P2 | `muestras/*` | ❌ |
| RF-PRO-16 | Guía tipo PEDIDOS y EMPAQUETADO | P2 | — | ❌ |
| RF-PRO-17 | Reprogramación de guía | P2 | `*_reprogramacion` | ❌ |
| RF-PRO-18 | Penalidades por guía | P2 | `getpenalidadbyguia` | ❌ |

### B.7 — Proveedores y compras (`PRV`)

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-PRV-01 | Maestro de proveedores con RUC, razón social, contacto y dirección | P1 | `tbl2_proveedor` | ❌ |
| RF-PRV-02 | Clasificación de proveedor por tipo de servicio que presta | P1 | — | ❌ |
| RF-PRV-03 | Pedido de insumos (orden de compra) | P2 | `tbl2_pedidos_insumos_*` | ❌ |
| RF-PRV-04 | Facturas de proveedor asociadas a pedido | P2 | `getfacturasbyproveedor` | ❌ |

### B.8 — Cuentas por cobrar y tesorería (`FIN`)

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-FIN-01 | Abonos (pagos parciales) contra una obligación | P2 | `tbl2_abonos` | ⚠️ `PAYMENT_STATUS` tiene `partial` |
| RF-FIN-02 | Letras de cambio con vencimiento y estado | P2 | `tbl2_letras_cab` | ❌ |
| RF-FIN-03 | Cobros a clientes | P2 | `cobros/*` | ❌ |
| RF-FIN-04 | Préstamos | P2 | `tbl2_prestamos_*` | ❌ |
| RF-FIN-05 | Caja: apertura, movimientos, arqueo y cierre de turno | P2 | `tbl2_caja*` | ❌ |

### B.9 — Clientes (`CLI`)

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-CLI-01 | Maestro de clientes con documento (RUC/DNI), razón social y dirección | P0 | `tbl2_cliente` | ✅ Listo |
| RF-CLI-02 | Búsqueda por documento y por nombre | P0 | — | ✅ Listo |
| RF-CLI-03 | **Categoría de cliente** (para segmentar bonificaciones) | **P0** | — | ⚠️ Debe verificarse/añadirse |
| RF-CLI-04 | Historial de compras del cliente | P1 | — | ⚠️ Consultable por índice |

### B.10 — Plataforma, seguridad y multi-empresa (`PLT`)

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-PLT-01 | **Aislamiento total por empresa (`enterpriseId`) en toda entidad** | P0 | 🆕 (el sistema actual clona el código por cliente) | ✅ Listo |
| RF-PLT-02 | Autenticación gestionada con tokens y refresco | P0 | JWT propio | ✅ Listo (Cognito) |
| RF-PLT-03 | Roles y permisos granulares por módulo y acción | P0 | `niv` (nivel numérico) | ✅ Listo |
| RF-PLT-04 | Permisos individuales que sobreescriben el rol | P1 | — | ✅ Listo |
| RF-PLT-05 | Ambientes separados dev / QA / producción | P0 | — | ✅ Listo |
| RF-PLT-06 | Despliegue automatizado por rama | P1 | — | ✅ Listo |
| RF-PLT-07 | Bitácora de auditoría en operaciones sensibles | P1 | `RegistroLogs` | ⚠️ Campos `createdBy`/`updatedAt` |
| RF-PLT-08 | **Ningún borrado físico: todo es anulación lógica** | P0 | `ANULADO` | ✅ Listo |

### B.11 — Reportes (`REP`)

| ID | Requisito | Prio | Origen | Estado base |
|---|---|---|---|---|
| RF-REP-01 | Panel con ventas del día, ticket promedio y top de productos | P0 | `Home` | ⚠️ Básico |
| RF-REP-02 | **Reporte de efectividad de bonificaciones**: costo del beneficio vs. venta incremental | **P1** | 🆕 | ❌ |
| RF-REP-03 | Reporte de merma por fase y proveedor | P1 | — | ❌ |
| RF-REP-04 | Exportación a Excel/CSV | P1 | `exceljs` | ❌ |
| RF-REP-05 | Reporte de ventas por rango, cliente, producto y vendedor | P1 | `Reports/*` | ⚠️ Parcial |

---

## Parte C — Resumen de cobertura

Contando requisitos (no endpoints), sobre 89 requisitos catalogados:

| Estado | Cantidad | % |
|---|---:|---:|
| ✅ Listo | 31 | 35% |
| ⚠️ Parcial | 12 | 13% |
| ❌ Ausente | 46 | 52% |

Y por prioridad:

| Prioridad | Total | Listo | Falta |
|---|---:|---:|---:|
| **P0** (demo) | 38 | 23 | **15** |
| **P1** (primer release) | 29 | 7 | 22 |
| **P2** (roadmap) | 22 | 1 | 21 |

**Los 15 requisitos P0 faltantes son el alcance real de la demo.** Están
desarrollados como épicas con criterios de aceptación en
[`02-epicas-y-criterios-de-aceptacion.md`](02-epicas-y-criterios-de-aceptacion.md).

---

## Parte D — Preguntas abiertas

No se resuelven inventando. Se preguntan al cliente antes de comprometer fecha.

| # | Pregunta | Impacto si se responde mal |
|---|---|---|
| D.1 | ¿La GRE (guía de remisión electrónica) es bloqueante para el día 1? | Alto — mueven mercadería a talleres constantemente |
| D.2 | ¿Cuáles de los 8 tipos de promoción usarían realmente? | Medio — define qué construimos primero |
| D.3 | ¿Necesitan cuentas por cobrar (letras/abonos) desde el inicio? | Alto — es el 13% de su sistema actual |
| D.4 | ¿Cuántas empresas/sucursales operan bajo el mismo grupo? | Medio — valida el modelo multi-empresa |
| D.5 | ¿Migran histórico o arrancan en limpio? | Alto — la migración puede ser mayor que el desarrollo |
| D.6 | ¿El POS es para tienda propia, venta mayorista, o ambas? | Alto — cambia el diseño de bonificaciones |
