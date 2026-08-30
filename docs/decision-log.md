# Registro de decisiones

Bitácora del *por qué* detrás de la arquitectura. La arquitectura vigente vive
en [`03-arquitectura.md`](03-arquitectura.md); esto es el razonamiento y lo que
quedó como pregunta abierta.

---

## Posicionamiento del producto

**No vendemos un reemplazo total del ERP del cliente.** Vendemos el punto de
venta que ya decidieron reemplazar, más un motor de bonificaciones que no
tienen, sobre una plataforma multi-empresa que crece hacia manufactura por
fases.

El análisis del sistema actual del cliente arrojó 269 endpoints en 18 módulos.
Contra ese universo, la plataforma base cubre hoy alrededor del 20–30% de la
superficie funcional. **Esa cifra se declara abiertamente en el pitch.** La
razón es comercial, no ética únicamente: todo proveedor de ERP promete cobertura
total y el cliente ya sabe que es mentira porque ya lo vivió. El que dice
exactamente qué está listo y qué no es el único creíble en la sala.

## Por qué la plataforma base y no refactorizar lo existente

Se evaluaron tres caminos: (a) refactorizar el ERP heredado del cliente,
(b) fusionar el ERP heredado con el sistema de bonificaciones que ya
construimos, (c) portar el modelo de bonificaciones a la plataforma base ya
desplegada.

Se eligió (c). Motivos:

- **No hay código fusionable.** Los tres sistemas usan motores de base de datos
  distintos, sin esquema ni módulo compartido. La coincidencia es conceptual,
  no técnica.
- **La plataforma base ya está desplegada** en tres ambientes con CI/CD,
  autenticación gestionada y facturación electrónica operativa.
- **Ya tiene multi-empresa real.** El sistema de bonificaciones de origen
  resolvía "multi-cliente" clonando el repositorio completo por cliente — se
  verificaron dos copias byte a byte idénticas. Ese enfoque es insostenible
  para un SaaS.
- **El hueco ya estaba cortado.** La tabla de reglas de precio está desplegada,
  las rutas cableadas, y el handler responde `501`. Los directorios de los
  módulos de bonificación existen vacíos.

## Qué se porta del sistema de bonificaciones de origen

**El modelo declarativo, no el código.**

El motor de origen tiene ~38.700 líneas de backend, de las cuales un solo
archivo concentra 19.728. Dentro de ese archivo se midió duplicación literal
severa: los pares de funciones "ejecución" y "consulta" rondan el 55% de
coincidencia línea a línea, del orden de 4.000 líneas duplicadas.

Lo valioso es el **lenguaje de condiciones**: filas
`campo / operador / valorDesde / valorHasta / tipoDato / grupo / operadorLógico / porCada`
más la taxonomía de casos de promoción. Esa estructura es declarativa y portable;
se compila igual a un evaluador en el lenguaje de la plataforma base.

**Decisión derivada (regla B.4 de arquitectura):** un solo camino de código con
bandera `dry_run`. Prohibido crear una función espejo para simulación. Es la
principal deuda técnica que este rediseño elimina.

## Qué se toma del ERP heredado del cliente

**Requisitos y vocabulario, nunca código.**

El ERP heredado es la mejor especificación disponible de lo que el cliente hace
todos los días. Se extrajo de él: el modelo de proceso productivo, la taxonomía
de estados (`PENDIENTE` / `FINALIZADO` / `ANULADO`), los tipos de guía
(`SERVICIOS` / `PEDIDOS` / `EMPAQUETADO`), el modelo de merma
(`conforme` / `caídos` / `incompletos`) y el glosario completo.

No se porta código por tres razones: motor de base de datos distinto, patrones
de seguridad inaceptables (secretos embebidos en archivos fuente, consultas
construidas por concatenación de entrada de usuario), y disciplina de repositorio
ausente (archivos de respaldo versionados en la rama principal).

## El taller de un proveedor es un almacén

Decisión de modelado con alto retorno: un proveedor tercerizado se representa
como **almacén virtual**. Enviar mercadería a un taller pasa a ser una
transferencia entre almacenes — funcionalidad ya implementada y probada en la
plataforma base.

Da tres cosas sin código nuevo: trazabilidad física de cada unidad, valorización
de mercadería en poder de terceros, y merma como salida de inventario normal con
motivo, en vez de un concepto paralelo.

## La emisión SUNAT es asíncrona

El cajero no puede esperar a SUNAT para entregar el producto. La venta se cierra
al instante y el comprobante viaja por su propia máquina de estados con
reintentos y cola de fallos.

Se distinguen **errores reintentables** (red, timeout del proveedor) de
**definitivos** (datos mal formados, rechazo tributario). Reintentar un rechazo
por datos en bucle es un fallo de diseño, no resiliencia.

## El motor de promociones nunca bloquea la venta

Si el servicio de bonificaciones falla, **la venta procede sin promociones** con
un aviso no intrusivo. Es preferible perder un descuento a perder la venta.
Aplica igual a producción y reportes: ningún módulo accesorio puede impedir
cobrar.

## El servidor calcula el precio, siempre

El carrito del navegador es una vista previa. Al cerrar la venta el servidor
reevalúa y **ignora** cualquier descuento enviado por el cliente. Sin esta regla
el motor de promociones es una vulnerabilidad de manipulación de precios.

## Nada se borra

El ERP heredado nunca borra: anula. Se adopta como regla de plataforma. Toda
entidad de documento usa anulación lógica. Un comprobante aceptado por SUNAT
jamás se edita ni se borra: se corrige con nota de crédito.

## Las tallas no ordenan alfabéticamente

Parece trivial y no lo es: `XS < S < M < L < XL < XXL` no es orden alfabético, y
`38 < 40 < 42` no es orden de texto. Toda talla lleva `sortOrder` explícito y
toda lista —interfaz y API— ordena por él. Un selector de tallas que muestre
`L, M, S, XL, XS` delante de una confeccionista destruye la credibilidad de la
demo en un segundo.

## Los obsequios no generan promociones en cascada

Un obsequio agregado al carrito **no** vuelve a entrar en la evaluación. Sin esta
regla, una promoción que regala un producto que a su vez cumple la condición de
otra promoción produce un bucle infinito.

## Preguntas abiertas

Se responden con el cliente, no inventando. Bloquean estimación de fecha.

| # | Pregunta | Impacto |
|---|---|---|
| 1 | ¿La guía de remisión electrónica es bloqueante para el día 1? | Alto — mueven mercadería a talleres constantemente |
| 2 | ¿Cuáles tipos de promoción usarían realmente? | Medio — define el orden de construcción |
| 3 | ¿Necesitan cuentas por cobrar desde el inicio? | Alto — es el 13% de su sistema actual |
| 4 | ¿Cuántas empresas o sucursales operan bajo el mismo grupo? | Medio — valida el modelo multi-empresa |
| 5 | ¿Migran histórico o arrancan en limpio? | Alto — la migración puede superar al desarrollo |
| 6 | ¿El POS es para tienda propia, venta mayorista, o ambas? | Alto — cambia el diseño de bonificaciones |
