# Épicas y criterios de aceptación

> **Este es el documento que gobierna la implementación.** Un agente que
> implemente una historia debe poder verificar por sí mismo si terminó, sin
> preguntar. Si un criterio no es verificable, es un criterio mal escrito y hay
> que corregirlo antes de codificar.
>
> **Proceso (heredado de nuestro flujo de trabajo estándar):**
> `spec aprobada → pruebas escritas contra la spec → las pruebas guían la
> implementación`. Nada se implementa contra comportamiento asumido en
> silencio.

## Cómo leer una historia

- **ID** `HU-<épica>-<n>`. Los criterios son `CA-<n>`.
- **Dado / Cuando / Entonces.** Si no se puede escribir así, no está lista.
- **P0** entra en la demo · **P1** primer release · **P2** roadmap.
- ⛔ **Bloquea a:** historias que no pueden empezar hasta que esta cierre.

## Definición de "terminado" (aplica a toda historia)

Una historia está terminada cuando **todas** se cumplen:

1. Todos sus CA pasan de forma verificable.
2. Tiene pruebas automatizadas que cubren cada CA (ver [`06-casos-de-prueba.md`](06-casos-de-prueba.md)).
3. Respeta el aislamiento por `enterpriseId` (RF-PLT-01) — probado con dos empresas.
4. Respeta anulación lógica, nunca borrado físico (RF-PLT-08).
5. Textos de interfaz en español; identificadores de código en inglés.
6. Interfaz construida con la librería de componentes del proyecto, sin frameworks CSS utilitarios.
7. Errores devuelven mensaje accionable en español, nunca un stack trace.

---

# ÉPICA 1 — Variantes de producto (color × talla)

**Por qué primero.** Es una confeccionista: sin color y talla no hay demo
creíble, no hay POS realista y las bonificaciones no tienen a qué apuntar.
Hoy el endpoint responde `501`.

⛔ **Bloquea a:** Épica 2, Épica 3, Épica 5.
**Requisitos:** RF-PRD-03..07, RF-POS-10

---

### HU-VAR-01 — Maestro de colores · P0

**Dado** que soy administrador de catálogo
**Cuando** gestiono colores
**Entonces** puedo crear, editar, listar y desactivar colores de mi empresa.

| CA | Criterio |
|---|---|
| CA-1 | Un color tiene nombre (obligatorio), código hex opcional y estado activo/inactivo |
| CA-2 | El nombre es único por empresa, sin distinguir mayúsculas ni acentos ("Rojo" = "rojo" = "ROJO") |
| CA-3 | Desactivar un color no lo borra ni afecta variantes existentes que lo usan |
| CA-4 | Un color en uso por al menos una variante activa no se puede desactivar; el error dice cuántas variantes lo usan |
| CA-5 | Listar colores de otra empresa devuelve vacío, nunca datos ajenos |

---

### HU-VAR-02 — Maestro de tallas con orden propio · P0

**Dado** que las tallas no ordenan alfabéticamente (`XS < S < M < L < XL < XXL`, y `38 < 40 < 42`)
**Cuando** listo tallas en cualquier pantalla
**Entonces** aparecen en orden de negocio, nunca alfabético.

| CA | Criterio |
|---|---|
| CA-1 | Una talla tiene nombre, `sortOrder` numérico y estado |
| CA-2 | Toda lista de tallas —interfaz y API— sale ordenada por `sortOrder` ascendente |
| CA-3 | Con `sortOrder` empatado, desempata por nombre para que el orden sea estable |
| CA-4 | El nombre es único por empresa, sin distinguir mayúsculas |
| CA-5 | Se pueden agrupar en juegos de tallas (ej. "Damas", "Niños") y filtrar por juego |
| CA-6 | Una talla en uso por una variante activa no se puede desactivar |

---

### HU-VAR-03 — Alta de variante individual · P0

**Dado** un producto existente
**Cuando** le agrego una variante
**Entonces** queda con SKU propio y stock independiente.

| CA | Criterio |
|---|---|
| CA-1 | La variante guarda `attributes` con al menos `{color, talla}` |
| CA-2 | El SKU es único por empresa; el intento duplicado devuelve `409` con mensaje en español |
| CA-3 | Si no se envía SKU, se genera como `<códigoProducto>-<color>-<talla>` normalizado sin espacios ni acentos |
| CA-4 | `attributeValues` se calcula para mostrar (ej. `"Rojo / M"`) y no se recibe del cliente |
| CA-5 | `price` y `costPrice` nulos significan heredar del producto padre |
| CA-6 | El código de barras, si se envía, es único por empresa |
| CA-7 | Crear variante sobre un producto de otra empresa devuelve `404`, no `403` (no revelar existencia) |
| CA-8 | Toda variante nace con registro de inventario en cero para los almacenes activos |

---

### HU-VAR-04 — Generación masiva por matriz · P0

**Dado** un producto y una selección de colores y tallas
**Cuando** genero la matriz
**Entonces** se crean todas las combinaciones en una sola operación.

| CA | Criterio |
|---|---|
| CA-1 | Seleccionando 3 colores × 4 tallas se crean 12 variantes |
| CA-2 | Las combinaciones que ya existen se omiten sin error; la respuesta informa cuántas se crearon y cuántas se omitieron |
| CA-3 | Si alguna falla por SKU duplicado, las demás igual se crean; la respuesta lista los fallos con su motivo |
| CA-4 | La operación es idempotente: repetirla con la misma selección no duplica nada |
| CA-5 | Se rechaza una matriz de más de 200 combinaciones con mensaje explícito |
| CA-6 | La vista previa muestra la matriz antes de confirmar |

---

### HU-VAR-05 — Consumo de variantes en POS e inventario · P0

**Dado** un producto con variantes
**Cuando** lo agrego al carrito o consulto stock
**Entonces** debo elegir variante y el stock es el de esa variante.

| CA | Criterio |
|---|---|
| CA-1 | Agregar al POS un producto con variantes abre el selector color/talla |
| CA-2 | El selector muestra el stock disponible de cada combinación |
| CA-3 | Una combinación sin stock se muestra deshabilitada, no oculta |
| CA-4 | Escanear el código de barras de una variante la agrega directo, sin abrir el selector |
| CA-5 | La línea de venta guarda `variantId`; el comprobante muestra `"Producto — Rojo / M"` |
| CA-6 | Al cerrar la venta el stock descuenta de la variante, no del producto padre |
| CA-7 | Un producto sin variantes se agrega directo, sin selector (no se rompe el flujo actual) |

---

# ÉPICA 2 — Motor de bonificaciones

**El diferenciador.** La tabla ya está desplegada y las rutas cableadas; el
handler responde `501`. Esta épica lo llena.

⛔ **Bloquea a:** Épica 3.
**Requisitos:** RF-BON-01..20

---

### HU-BON-01 — Lenguaje de condiciones · P0

**Dado** que el área comercial define promociones sin programador
**Cuando** construyo una condición
**Entonces** se guarda como estructura declarativa evaluable, no como código.

Estructura de una fila de condición:

```json
{
  "campo":    "producto.categoria",
  "operador": "en",
  "valorDesde": ["cat-polos", "cat-camisas"],
  "valorHasta": null,
  "tipoDato": "listaSeleccion",
  "grupo":    "G1",
  "operadorLogico": "Y",
  "porCada":  null
}
```

| CA | Criterio |
|---|---|
| CA-1 | Una condición es una lista de filas más un operador raíz (`Y` / `O`) |
| CA-2 | Las filas se agrupan por `grupo`, y cada grupo tiene su operador lógico propio |
| CA-3 | Operadores soportados: `=`, `!=`, `>`, `>=`, `<`, `<=`, `entre`, `en`, `noEn`, `contiene` |
| CA-4 | Tipos de dato: `texto`, `numero`, `fecha`, `booleano`, `listaSeleccion` |
| CA-5 | `entre` exige `valorDesde` y `valorHasta`; sin ambos, error de validación en español |
| CA-6 | `en` / `noEn` exigen que `valorDesde` sea lista no vacía |
| CA-7 | Campos disponibles: `cliente.id`, `cliente.categoria`, `producto.id`, `producto.categoria`, `producto.marca`, `producto.linea`, `variante.id`, `linea.cantidad`, `pedido.total`, `pedido.fecha`, `pedido.diaSemana`, `pedido.hora` |
| CA-8 | Un campo no reconocido se rechaza al guardar, nunca en tiempo de evaluación |
| CA-9 | La estructura viaja igual entre interfaz, API y almacenamiento — sin traducción intermedia |

---

### HU-BON-02 — Evaluador de condiciones · P0

**Dado** una promoción y un pedido
**Cuando** el motor evalúa
**Entonces** decide de forma determinista si aplica.

| CA | Criterio |
|---|---|
| CA-1 | Evaluar dos veces el mismo pedido y promoción da idéntico resultado |
| CA-2 | Grupos anidados se resuelven respetando precedencia de `Y` sobre `O` |
| CA-3 | Un campo ausente en el pedido evalúa a falso, nunca lanza excepción |
| CA-4 | Comparación de texto ignora mayúsculas y acentos |
| CA-5 | Fechas se comparan en la zona horaria de la empresa, no en UTC |
| CA-6 | Promoción fuera de su vigencia no aplica, aunque las condiciones se cumplan |
| CA-7 | Promoción inactiva no aplica |
| CA-8 | Evaluar un pedido de 50 líneas contra 100 promociones activas responde en menos de 500 ms |
| CA-9 | El resultado incluye **por qué** aplicó o no: qué filas se cumplieron y cuáles no |

> CA-9 no es un lujo. Es lo que permite depurar en la demo cuando alguien
> pregunta "¿y por qué no se aplicó?".

---

### HU-BON-03 — Beneficio tipo Descuento · P0

| CA | Criterio |
|---|---|
| CA-1 | Modalidades: `porcentaje`, `montoFijo`, `precioFijo` |
| CA-2 | `porcentaje` acepta 0–100; fuera de rango se rechaza al guardar |
| CA-3 | El descuento nunca deja el precio de línea por debajo de cero |
| CA-4 | El monto se calcula sobre el precio de lista, no sobre un precio ya descontado por otra promo |
| CA-5 | El redondeo es a 2 decimales, media hacia arriba, aplicado una sola vez al final |
| CA-6 | El descuento se refleja en la base imponible del comprobante, no como línea aparte |
| CA-7 | La línea del carrito muestra precio original tachado y precio final |

---

### HU-BON-04 — Beneficio tipo Obsequio · P0

| CA | Criterio |
|---|---|
| CA-1 | Un obsequio especifica producto o variante y cantidad |
| CA-2 | El obsequio se agrega al carrito marcado como tal, con precio cero |
| CA-3 | Un obsequio no se puede editar ni eliminar manualmente del carrito |
| CA-4 | Si se rompe la condición que lo originó, el obsequio desaparece solo |
| CA-5 | Sin stock suficiente del obsequio, no se otorga y se informa el motivo en el panel |
| CA-6 | Al cerrar la venta el stock del obsequio se descuenta igual que cualquier producto |
| CA-7 | En el comprobante el obsequio va como línea de valor referencial, sin afectar la base imponible |
| CA-8 | El obsequio no vuelve a disparar la evaluación (no genera promociones en cascada) |

> CA-8 evita el bucle infinito: un obsequio que cumple la condición de otra
> promoción que a su vez regala otro obsequio.

---

### HU-BON-05 — Modificador "por cada" · P0

**Dado** una promoción "por cada 6 unidades, 1 de obsequio"
**Cuando** el cliente lleva 20 unidades
**Entonces** recibe 3 obsequios (parte entera de 20/6).

| CA | Criterio |
|---|---|
| CA-1 | El beneficio se multiplica por `piso(cantidad / porCada)` |
| CA-2 | Cantidad menor a `porCada` no otorga beneficio |
| CA-3 | `porCada = 0` o negativo se rechaza al guardar |
| CA-4 | Con tope máximo configurado, se aplica el menor entre lo calculado y el tope |
| CA-5 | Funciona igual sobre cantidad de línea y sobre monto de pedido |
| CA-6 | El panel muestra el cálculo: "20 unidades ÷ 6 = 3 obsequios" |

---

### HU-BON-06 — Prioridad y acumulabilidad · P0

| CA | Criterio |
|---|---|
| CA-1 | Las promociones se evalúan en orden ascendente de `priority` (menor = primero) |
| CA-2 | Una promoción marcada como no acumulable detiene la evaluación de las de menor prioridad sobre la misma línea |
| CA-3 | Dos promociones acumulables aplican ambas, en orden de prioridad |
| CA-4 | Prioridad empatada desempata por fecha de creación ascendente, para que el resultado sea estable |
| CA-5 | El panel muestra las promociones aplicadas en el orden en que se aplicaron |
| CA-6 | El descuento total nunca supera el 100% del valor de la línea |

---

### HU-BON-07 — Simulación · P0

**Dado** que activar una promoción mal calibrada cuesta dinero real
**Cuando** simulo un pedido de prueba
**Entonces** veo el resultado exacto sin tocar nada real.

| CA | Criterio |
|---|---|
| CA-1 | La simulación acepta un pedido de prueba (cliente, líneas, fecha) y devuelve el resultado completo |
| CA-2 | **No** crea venta, **no** mueve stock, **no** consume límites, **no** registra redención |
| CA-3 | Puede simular contra promociones inactivas o aún no vigentes, indicándolo en la respuesta |
| CA-4 | Devuelve el desglose: promociones evaluadas, aplicadas, descartadas y el motivo de cada descarte |
| CA-5 | Devuelve el costo del beneficio: total de descuento y valor de los obsequios |
| CA-6 | El motor es exactamente el mismo que en venta real — un solo camino de código con bandera `dry_run` |

> CA-6 es una regla de arquitectura, no un detalle. En el sistema de origen
> existían funciones espejo para "ejecución" y "consulta" que divergieron: cerca
> de 4.000 líneas duplicadas con ~55% de coincidencia literal. **No se repite
> ese error.**

---

### HU-BON-08 — Límites · P1

| CA | Criterio |
|---|---|
| CA-1 | Límite global: al agotarse las unidades, la promoción deja de aplicar |
| CA-2 | Límite por cliente: se cuenta solo lo consumido por ese cliente |
| CA-3 | Límite por stock: no se otorga obsequio sin existencias |
| CA-4 | El contador se incrementa **solo** al confirmar la venta, nunca en simulación ni al agregar al carrito |
| CA-5 | El incremento es atómico: dos cajas vendiendo a la vez no pueden pasarse del tope |
| CA-6 | Anular una venta devuelve las unidades al contador |
| CA-7 | El panel muestra cuánto queda cuando está por debajo del 10% |

---

### HU-BON-09 — Registro de redenciones · P0

| CA | Criterio |
|---|---|
| CA-1 | Cada aplicación real registra promoción, venta, cliente, beneficio otorgado, monto y fecha |
| CA-2 | La simulación no registra nada |
| CA-3 | El registro es inmutable: no se edita ni se borra |
| CA-4 | Anular la venta marca la redención como revertida, sin borrarla |
| CA-5 | Se puede consultar por promoción, por cliente y por rango de fechas |

---

### HU-BON-10 — Constructor visual de reglas · P0

| CA | Criterio |
|---|---|
| CA-1 | Agregar y quitar filas de condición sin recargar |
| CA-2 | Agrupar filas y anidar grupos con operador propio |
| CA-3 | El selector de campo ofrece solo campos válidos; el de operador, solo los del tipo de dato elegido |
| CA-4 | El editor de valor cambia según el tipo (texto, número, fecha, selección múltiple) |
| CA-5 | Se muestra la regla en lenguaje natural en vivo: *"Si categoría del producto está en (Polos, Camisas) Y cantidad ≥ 6, entonces 1 obsequio por cada 6"* |
| CA-6 | Guardar con una regla incompleta muestra el error junto a la fila que falla, no un mensaje global |
| CA-7 | Hay un botón de simulación en el mismo formulario, sin salir de la pantalla |
| CA-8 | La regla guardada se recarga idéntica al reabrir |

> CA-5 es el momento de la demo. Que el cliente vea su regla escrita en español
> mientras la arma es lo que comunica "esto lo puede hacer mi jefa comercial".

---

# ÉPICA 3 — Bonificaciones en el POS

**Requisitos:** RF-POS-08, RF-POS-09, RF-INV-06, RF-SUN-08

---

### HU-POS-01 — Aplicación automática en el carrito · P0

| CA | Criterio |
|---|---|
| CA-1 | Toda modificación del carrito (agregar, quitar, cambiar cantidad, cambiar cliente) reevalúa promociones |
| CA-2 | La reevaluación es completa, no incremental: se parte del carrito limpio cada vez |
| CA-3 | La respuesta se refleja en pantalla en menos de 300 ms |
| CA-4 | Mientras se evalúa, la interfaz no se bloquea |
| CA-5 | Si el servicio de promociones falla, la venta **continúa sin promociones** y se avisa de forma no intrusiva |
| CA-6 | Cambiar el cliente recalcula (las promos por categoría de cliente dependen de él) |

> CA-5 es deliberado: **una caída del motor de promociones nunca puede impedir
> vender.** Es la regla de degradación del sistema.

---

### HU-POS-02 — Panel de promociones aplicadas · P0

| CA | Criterio |
|---|---|
| CA-1 | Lista las promociones aplicadas con su nombre comercial y el ahorro de cada una |
| CA-2 | Muestra el ahorro total de la venta, destacado |
| CA-3 | Los obsequios aparecen diferenciados de los productos comprados |
| CA-4 | Sin promociones aplicables, el panel se oculta (no muestra estado vacío) |
| CA-5 | Cuando una promoción casi aplica, sugiere: *"Agrega 2 unidades más y llévate 1 de obsequio"* |
| CA-6 | El panel es legible desde un metro de distancia (es una pantalla de caja) |

> CA-5 convierte el motor de un centro de costo en una herramienta de venta
> incremental. Es el argumento comercial más fuerte del módulo.

---

### HU-POS-03 — Cierre de venta con bonificaciones · P0

| CA | Criterio |
|---|---|
| CA-1 | Al cerrar se reevalúa por última vez en el servidor; el cliente nunca decide el descuento |
| CA-2 | Si el resultado difiere de lo mostrado, se avisa y se pide confirmar de nuevo |
| CA-3 | La venta persiste qué promociones se aplicaron y cuánto descontó cada una |
| CA-4 | El stock de obsequios se descuenta en la misma operación que el resto |
| CA-5 | Los contadores de límite se incrementan atómicamente |
| CA-6 | Si falla el descuento de stock del obsequio, la venta se revierte completa |
| CA-7 | El comprobante refleja descuentos en base imponible y obsequios como valor referencial |

> CA-1 es una regla de seguridad: el precio final **siempre** lo calcula el
> servidor. El carrito del navegador es una vista previa, nunca la fuente de
> verdad.

---

# ÉPICA 4 — Núcleo de producción

**Requisitos:** RF-PRO-01..10, RF-PRV-01..02
**Se apoya en:** la maquinaria de transferencias de inventario, ya implementada.

---

### HU-PRO-01 — Maestro de proveedores · P1

| CA | Criterio |
|---|---|
| CA-1 | Proveedor con RUC, razón social, contacto, dirección y estado |
| CA-2 | RUC único por empresa, validado en 11 dígitos |
| CA-3 | Se clasifica por tipo de servicio que presta (corte, estampado, costura, acabado) |
| CA-4 | Un proveedor con guías abiertas no se puede desactivar |
| CA-5 | Opcionalmente se le asocia un almacén virtual para rastrear mercadería en su poder |

---

### HU-PRO-02 — Catálogo de fases · P1

| CA | Criterio |
|---|---|
| CA-1 | Fase con nombre, código, orden en la ruta e identificador de color para tableros |
| CA-2 | Las fases se ordenan por su posición en la ruta |
| CA-3 | Una fase se marca como interna o tercerizada |
| CA-4 | Una fase en uso por una orden abierta no se puede desactivar |

---

### HU-PRO-03 — Orden de producción · P1

| CA | Criterio |
|---|---|
| CA-1 | Orden con correlativo propio, cliente, modelo, marca, fecha de emisión, fecha de entrega y precio |
| CA-2 | Detalle por combo color × talla con cantidad |
| CA-3 | La cantidad total es la suma de los combos y no se edita a mano |
| CA-4 | Estados `PENDIENTE` / `FINALIZADO` / `ANULADO`; nunca se borra |
| CA-5 | Al crearla se le asigna una ruta de fases |
| CA-6 | Anular una orden con guías despachadas se rechaza con el motivo |
| CA-7 | El correlativo es atómico: no hay saltos ni duplicados con usuarios concurrentes |

---

### HU-PRO-04 — Guía de traslado a servicio · P1

| CA | Criterio |
|---|---|
| CA-1 | Guía tipo `SERVICIOS` con orden origen, fase, proveedor destino y detalle por combo |
| CA-2 | La cantidad enviada no puede superar el saldo disponible de la fase anterior |
| CA-3 | Al emitirla se genera transferencia de inventario al almacén del proveedor |
| CA-4 | Correlativo propio por tipo de guía |
| CA-5 | Estados `PENDIENTE` / `FINALIZADO` / `ANULADO` |
| CA-6 | Anular revierte la transferencia de inventario |
| CA-7 | Es imprimible |

---

### HU-PRO-05 — Despacho de retorno con merma · P1

**El corazón del control de producción.**

| CA | Criterio |
|---|---|
| CA-1 | El despacho referencia su guía de origen |
| CA-2 | Por cada línea se registra `conforme`, `caídos` e `incompletos` |
| CA-3 | La suma de los tres no puede superar lo enviado; el exceso se rechaza con el detalle |
| CA-4 | El retorno parcial se permite: la guía queda abierta hasta completarse |
| CA-5 | Solo lo `conforme` ingresa a la fase siguiente |
| CA-6 | Los `caídos` generan salida de inventario con motivo de merma |
| CA-7 | Al cubrirse el total enviado, la guía pasa a `FINALIZADO` |
| CA-8 | Se calcula el % de merma de la guía y se acumula por proveedor y por fase |

---

### HU-PRO-06 — Conciliación de servicio · P1

| CA | Criterio |
|---|---|
| CA-1 | Se genera desde una guía finalizada, con proveedor, servicio, costo y fechas |
| CA-2 | El costo se calcula sobre unidades conformes, no sobre unidades enviadas |
| CA-3 | Admite costos adicionales y penalidades con motivo |
| CA-4 | Estados `PENDIENTE` / `FINALIZADO` / `ANULADO` |
| CA-5 | Una conciliación finalizada no se edita |
| CA-6 | Se puede consultar por proveedor y rango de fechas |

---

### HU-PRO-07 — Tablero de producción · P1

| CA | Criterio |
|---|---|
| CA-1 | Muestra órdenes abiertas en columnas por fase |
| CA-2 | Cada tarjeta lleva el color identificador de su fase |
| CA-3 | Se ve cantidad en proceso, conforme y caída por orden |
| CA-4 | Una orden atrasada respecto de su fecha de entrega se destaca |
| CA-5 | Se filtra por cliente, fase, proveedor y rango de fechas |
| CA-6 | Con 200 órdenes abiertas, carga en menos de 2 segundos |

---

# ÉPICA 5 — Datos y pulido de demo

### HU-DEM-01 — Juego de datos de demo · P0

| CA | Criterio |
|---|---|
| CA-1 | Una empresa de demo con nombre y RUC verosímiles del rubro confección |
| CA-2 | Al menos 40 productos con variantes reales de color y talla |
| CA-3 | Colores y tallas del rubro (no "Color 1", "Talla A") |
| CA-4 | Clientes con categorías que permitan lucir segmentación |
| CA-5 | Stock distinto por variante, con algunas agotadas para mostrar el caso |
| CA-6 | Al menos 5 promociones que cubran descuento, obsequio, por cada, combo y por monto |
| CA-7 | Órdenes de producción en fases distintas, para que el tablero se vea poblado |
| CA-8 | El seed es idempotente y se puede reejecutar limpio |
| CA-9 | Una segunda empresa con datos distintos, para demostrar el aislamiento en vivo |

---

## Resumen de planificación

| Épica | Historias | P0 | Bloquea a |
|---|---:|---:|---|
| 1 — Variantes | 5 | 5 | 2, 3, 5 |
| 2 — Motor de bonificaciones | 10 | 8 | 3 |
| 3 — Bonificaciones en POS | 3 | 3 | — |
| 4 — Núcleo de producción | 7 | 0 | — |
| 5 — Datos de demo | 1 | 1 | — |
| **Total** | **26** | **17** | |

### Orden de ejecución

```
Épica 1 (variantes)
   └─> Épica 2 (motor)  ──┐
                          ├─> Épica 3 (POS)  ──> Épica 5 (datos demo) ──> DEMO
   Épica 4 (producción) ──┘        (en paralelo, no bloquea)
```

La Épica 4 no bloquea la demo y puede ejecutarse en paralelo por un agente
distinto una vez cerrada la Épica 1.
