# Glosario del dominio

> El vocabulario del cliente **es** la interfaz. Este glosario es normativo: si
> un término aparece aquí, se usa así en pantallas, mensajes de error y
> documentación. Los identificadores de código van en inglés; el texto que ve
> el usuario, en español.

## Manufactura

| Término (interfaz) | Identificador (código) | Significado |
|---|---|---|
| Orden de producción | `productionOrder` | Encargo de fabricación de un modelo en cantidades por color y talla |
| Combo | `orderItem` | Combinación concreta color × talla dentro de una orden |
| Fracción | `itemFraction` | Subdivisión de un combo (paquete, rollo, lote parcial) |
| Fase de producción | `productionPhase` | Etapa de la ruta: corte, estampado, costura, acabado, empaquetado |
| Ruta | `productionRoute` | Secuencia de fases que sigue una orden |
| Hoja de corte | `cuttingSheet` | Documento de corte: moldes, telas, tendido y consumo |
| Molde | `pattern` | Patrón de corte de la prenda |
| Guía de traslado | `transferGuide` | Documento de envío de mercadería. Tipos: `SERVICIOS`, `PEDIDOS`, `EMPAQUETADO` |
| Servicio | `service` | Trabajo tercerizado a un taller externo (maquila) |
| Despacho | `dispatch` | Recepción del retorno de un servicio, o envío al cliente |
| Conforme | `conforme` | Unidades retornadas en buen estado |
| Caídos | `caidos` | Unidades perdidas o defectuosas en una fase (merma) |
| Incompletos | `incompletos` | Unidades retornadas sin terminar |
| Conciliación | `reconciliation` | Cierre de costo de un servicio contra el proveedor |
| Penalidad | `penalty` | Descuento al proveedor por incumplimiento |
| Estampado | `printing` | Fase de impresión sobre la prenda |
| Acabados | `finishing` | Fase final de terminado |
| Empaquetado | `packing` | Preparación para despacho al cliente |
| Muestra | `sample` | Prototipo previo a la producción en serie |
| Retiro | `withdrawal` | Salida de mercadería sin venta |
| Cuadre | `stockCount` | Reconciliación física de inventario |

## Catálogo

| Término | Identificador | Significado |
|---|---|---|
| Producto | `product` | Artículo del catálogo |
| Subproducto / Variante | `productVariant` | Combinación concreta producto × color × talla |
| Rubro / Categoría | `category` | Clasificación del producto |
| Receta | `billOfMaterials` | Lista de materiales de un producto |
| Insumo | `material` | Material consumido en producción |
| Avíos | `trims` | Accesorios de confección: botones, cierres, etiquetas, hilos |
| Telas | `fabric` | Materia prima textil |
| Talla | `size` | Talla, con orden de negocio propio |
| Color | `color` | Color, con muestra visual |

## Bonificaciones

| Término | Identificador | Significado |
|---|---|---|
| Bonificación / Promoción | `promotion` | Regla configurable de beneficio comercial |
| Condición | `condition` | Fila `campo / operador / valor` que decide si la promoción aplica |
| Grupo | `conditionGroup` | Conjunto de condiciones con su propio operador lógico |
| Beneficio | `reward` | Lo que otorga la promoción: descuento u obsequio |
| Obsequio | `gift` | Producto regalado, a precio cero |
| Descuento | `discount` | Rebaja: porcentaje, monto fijo o precio fijo |
| Por cada | `porCada` | Escalonamiento: por cada N unidades, un beneficio |
| Redención | `redemption` | Registro de una aplicación real de la promoción |
| Simulación | `simulation` / `dry_run` | Evaluación sin efectos reales |
| Acumulable | `stackable` | Si admite aplicarse junto a otras promociones |
| Límite | `limit` | Tope de unidades: global, por cliente o por stock |

## Ventas y facturación

| Término | Identificador | Significado |
|---|---|---|
| Venta | `sale` | Transacción de venta |
| Comprobante | `document` | Documento tributario emitido |
| Boleta de venta | tipo `03` | Comprobante a consumidor final |
| Factura | tipo `01` | Comprobante con crédito fiscal |
| Nota de crédito | tipo `07` | Corrige o anula un comprobante |
| Nota de débito | tipo `08` | Incrementa el importe de un comprobante |
| Serie | `documentSeries` | Serie con correlativo atómico por empresa y tipo |
| CDR | `cdr` | Constancia de recepción de SUNAT |
| OSE | `ose` | Operador de servicios electrónicos (proveedor de emisión) |
| IGV | `tax` | Impuesto general a las ventas (18%) |

## Finanzas

| Término | Identificador | Significado |
|---|---|---|
| Abono | `payment` | Pago parcial aplicado a una obligación |
| Letra | `promissoryNote` | Letra de cambio |
| Cobro | `collection` | Cobranza a cliente |
| Préstamo | `loan` | Préstamo otorgado o recibido |
| Caja | `cashRegister` | Caja física, con turno y arqueo |

## Plataforma

| Término | Identificador | Significado |
|---|---|---|
| Empresa | `enterprise` | Inquilino del sistema. Aísla **todos** los datos |
| Sucursal / Razón social | `company` | Entidad emisora dentro de una empresa |
| Almacén | `warehouse` | Ubicación de inventario. Puede ser física o virtual (taller de proveedor) |
| Proveedor | `supplier` | Tercero que presta servicios o vende insumos |
| Cliente | `customer` | Comprador |

## Estados

| Estado | Uso |
|---|---|
| `PENDIENTE` | Creado, aún no cerrado |
| `FINALIZADO` | Completado |
| `ANULADO` | Anulado — **nunca se borra físicamente** |

Para comprobantes SUNAT, además: `pendiente`, `enviado`, `aceptado`,
`rechazado`, `observado`.
