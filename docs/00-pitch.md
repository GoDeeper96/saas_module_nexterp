# Pitch comercial — Plataforma SaaS de Manufactura + POS + Bonificaciones

> Documento de posicionamiento. Define **qué vendemos, a quién, por qué nos
> eligen y qué mostramos en la demo**. Todo lo que se afirma aquí sobre el
> estado del producto está verificado contra la base de código desplegada — lo
> que todavía no existe está marcado como tal. No vendemos humo: vendemos
> velocidad de adaptación, y eso solo funciona si el cliente confía en lo que
> le decimos.

---

## Parte A — A quién le vendemos

Una empresa **manufacturera del rubro textil/confección** que opera con
**producción tercerizada (maquila)**. Hoy corren un ERP a medida que cubre bien
su operación de planta, pero:

1. **Su POS no es viable de refactorizar.** Ya lo evaluaron internamente y
   decidieron moverse a otra cosa. Ese es el hueco por el que entramos.
2. **No tienen módulo de bonificaciones/promociones.** Nada. Ni un campo de
   descuento configurable.
3. **Están apurados.** Están evaluando ERPs *ahora*. El que llegue primero con
   algo tangible y adaptable se lleva el trato.
4. **Quieren un ERP que se diseñe como ellos quieren**, no un paquete rígido al
   que tengan que doblarse.

El punto 4 es el que define toda nuestra estrategia. No están comprando
funcionalidades: están comprando **capacidad de adaptación**.

---

## Parte B — El gancho

> **"Ustedes no necesitan otro ERP que les diga cómo trabajar.
> Necesitan uno que ya sepa cómo trabajan ustedes."**

Ese es el mensaje. Y podemos respaldarlo con algo que ningún competidor puede:
**ya entendemos su proceso, en su vocabulario, antes de la primera reunión.**

Cuando en la demo aparezcan las palabras *orden de producción*, *hoja de corte*,
*fases*, *guía de servicios*, *despacho*, *caídos*, *conciliación*, *avíos*,
*receta*, *empaquetado* — sin que ellos las hayan explicado — el mensaje que
reciben no es "este software tiene features". Es **"esta gente ya sabe de qué
hablo"**.

Ese es el gancho. Todo lo demás es soporte de ese momento.

### Los tres golpes de la demo, en orden

| # | Momento | Qué ven | Qué piensan |
|---|---|---|---|
| 1 | **Reconocimiento** | Su propio flujo productivo en pantalla, con su vocabulario | "Ya nos conocen" |
| 2 | **Diferenciación** | Motor de bonificaciones configurable, sin tocar código | "Esto no lo tenemos, y lo necesitamos" |
| 3 | **Confianza** | Venta en POS → boleta aceptada por SUNAT, en vivo, en segundos | "Esto es real, no una maqueta" |

---

## Parte C — Qué vendemos exactamente

Una **plataforma SaaS multi-empresa, serverless**, con cuatro piezas:

### 1. POS moderno — *listo hoy*

Venta con carrito, búsqueda inteligente, lector de código de barras, atajos de
teclado, múltiples medios de pago (efectivo, tarjeta, Yape, Plin,
transferencia), impresión de comprobante.

**Su ERP actual no tiene esto y ya decidieron que el suyo no se puede
recuperar.** Entramos exactamente por ahí.

### 2. Facturación electrónica SUNAT — *listo hoy*

Factura, Boleta, Nota de Crédito y Nota de Débito. Doble proveedor (Nubefact y
ApiSunat) con credenciales cifradas en KMS y series con correlativo atómico —
sin saltos ni duplicados aunque haya varias cajas vendiendo a la vez.

### 3. Motor de bonificaciones configurable — *el diferenciador*

No es un campo de descuento. Es un **motor de reglas** donde el área comercial
arma la promoción sola:

- Descuentos por volumen, escala, categoría de cliente, marca, línea o producto
- Combos y promociones tipo 2x1 / 3x2
- Obsequios automáticos (bonificación en producto, no solo en precio)
- Promociones por monto de pedido (por soles)
- Promociones basadas en histórico de compra del cliente
- Límites por promoción, por cliente y por stock disponible
- **Simulación antes de activar**: ver el impacto sin afectar ventas reales

Todo esto configurable desde la interfaz. **Sin desplegar código. Sin
depender de nosotros.**

> Este motor no es un diseño en papel: es la reimplementación de una lógica de
> bonificaciones que ya operó en producción en distribución de consumo masivo,
> con 8 casos de promoción distintos ya resueltos. Lo que traemos es esa
> lógica, reescrita limpia sobre arquitectura serverless.

### 4. Núcleo de manufactura — *lo construimos con ellos*

La columna vertebral de su operación, modelada tal cual la ejecutan:

```
Orden de producción → Fases (ruta) → Guía de servicio (sale al taller)
   → Despacho (retorna: conforme / caídos / incompletos)
   → Conciliación (costo del servicio y su pago)
```

Con trazabilidad de merma por fase y por proveedor — que es exactamente donde
se les va el margen.

---

## Parte D — Por qué nos eligen a nosotros

### D.1 — Multi-empresa de verdad

Toda entidad del sistema está aislada por `enterpriseId` desde el diseño. Un
cliente nuevo es **un registro**, no un despliegue nuevo.

Esto importa comercialmente por una razón concreta: significa que
**personalizarles algo no nos obliga a mantener una copia del sistema solo para
ellos**. Podemos decirles que sí a los pedidos específicos sin que el costo
explote. Esa es, literalmente, la razón por la que podemos prometer adaptación
rápida y cumplirla.

### D.2 — Serverless: adaptarse es barato

Cada módulo es una función Lambda independiente. Agregar un módulo no toca los
demás. No hay servidor que escalar, ni licencia por usuario, ni ventana de
mantenimiento.

**Traducción comercial:** cuando pidan un cambio, la respuesta es *"la próxima
semana"*, no *"lo vemos en el release de marzo"*.

### D.3 — Infraestructura ya desplegada y corriendo

No arrancamos de cero. Hay tres ambientes (desarrollo, QA, producción) en AWS,
con pipeline de CI/CD, autenticación gestionada, y base de datos operativa.

**Traducción comercial:** el tiempo que otros gastan en montar infraestructura,
nosotros lo gastamos en su operación.

### D.4 — Cuentas claras sobre el alcance

Y aquí va lo que **sí** vamos a decirles, porque es la diferencia entre cerrar y
que nos descubran en la implementación:

> "Su operación de planta la conocemos y la vamos a construir con ustedes por
> fases. Lo que ya está listo y en producción hoy es el punto de venta, la
> facturación electrónica y el control de inventario. La producción la
> levantamos sobre esa base — y la primera fase la ven funcionando en la
> demo."

Decir esto **nos hace ganar**, no perder. Todo proveedor de ERP promete
cobertura total; el cliente ya sabe que es mentira porque ya lo vivió. El que
dice exactamente qué está listo y qué no es el único creíble en la sala.

---

## Parte E — La objeción que va a venir

**"¿Y por qué cambiaríamos un sistema que ya conocemos por uno que todavía no
cubre toda mi planta?"**

Respuesta:

> "No les pedimos que cambien su planta el día uno. Les pedimos que reemplacen
> la parte que ya decidieron reemplazar — el punto de venta — por algo que
> además les da promociones configurables y facturación electrónica desde el
> primer día.
>
> Y mientras eso ya les está dando valor, construimos producción sobre la misma
> plataforma, con ustedes, por fases. Sin big bang. Sin un fin de semana de
> migración con la planta parada.
>
> La diferencia con lo que tienen hoy no es la lista de módulos. Es que **cuando
> pidan un cambio, lo van a tener**."

---

## Parte F — Guion de demo (25 minutos)

| Min | Bloque | Qué se muestra | Mensaje |
|---:|---|---|---|
| 0–3 | **Su proceso** | Diagrama de su flujo productivo, con su vocabulario | "Ya los conocemos" |
| 3–8 | **Bonificaciones** | Crear una promo real desde cero en la interfaz, sin código | "Esto es lo que no tienen" |
| 8–13 | **POS** | Venta con esa promo aplicándose sola en el carrito | "Y ya funciona junto" |
| 13–17 | **SUNAT** | La boleta de esa venta, aceptada, con su número | "Es real" |
| 17–22 | **Producción** | Orden → fase → guía → despacho con caídos | "Su planta también entra acá" |
| 22–25 | **Multi-empresa + roadmap** | Cambio de empresa en vivo; qué sigue y cuándo | "Y se adapta a ustedes" |

### Reglas de la demo

- **La promoción se crea en vivo, delante de ellos.** El momento en que ven que
  no hace falta un programador es el momento en que se cierra la venta.
- **La boleta se emite de verdad.** Un número de SUNAT real vale más que
  cualquier lámina.
- **Nunca mostrar una pantalla vacía o un `501`.** Lo que no está construido no
  se abre: se cuenta en el roadmap.
- **Si preguntan por algo que no existe, se dice que no existe** y se dice
  cuándo estaría. Una sola respuesta evasiva y perdemos la credibilidad que
  construimos en los primeros 3 minutos.

---

## Parte G — Qué necesitamos tener listo para la demo

| Prioridad | Entregable | Por qué |
|---|---|---|
| **P0** | Variantes de producto (color × talla) | Sin esto no hay demo creíble para una confeccionista |
| **P0** | Motor de bonificaciones + interfaz de reglas | Es el diferenciador; sin esto no hay pitch |
| **P0** | POS aplicando bonificaciones en vivo | Es el golpe #2 → #3 |
| **P0** | Emisión SUNAT funcionando en el ambiente de demo | Es la prueba de que es real |
| **P1** | Núcleo de producción (orden → fase → guía → despacho) | Es el golpe #4 |
| **P1** | Proveedores | Lo necesita el flujo de servicios |
| **P2** | Datos de demo con su vocabulario y productos verosímiles | Multiplica el efecto de reconocimiento |

El detalle de cada entregable está en
[`01-requisitos-funcionales.md`](01-requisitos-funcionales.md) y
[`02-epicas-y-criterios-de-aceptacion.md`](02-epicas-y-criterios-de-aceptacion.md).

---

## Parte H — Lo que no prometemos

Para que quede por escrito y nadie lo prometa en una reunión:

- **Guía de Remisión Electrónica (GRE / tipo 09)** — no está. Es roadmap.
- **Letras, abonos y cobranzas (cuentas por cobrar)** — no está. Es roadmap.
- **Caja con turno y arqueo** — el POS cobra, pero no hay cierre de caja aún.
- **Recetas / lista de materiales (BOM)** — modelado, no construido.
- **Planillas, contabilidad, activos fijos** — fuera de alcance. No es nuestro
  producto y no lo va a ser.

Si alguno de estos es **bloqueante** para el cliente, hay que saberlo antes de
comprometer fecha. Preguntarlo en la primera reunión es más barato que
descubrirlo en la implementación.
