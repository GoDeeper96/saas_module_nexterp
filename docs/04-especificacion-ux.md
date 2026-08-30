# Especificación de interfaz y experiencia

> Solo cubre **pantallas nuevas**. Las existentes (POS, productos, inventario,
> clientes) se respetan tal como están; lo que aquí se especifica es lo que se
> agrega sobre ellas.
>
> **Convenciones obligatorias:** librería de componentes ya adoptada por el
> proyecto; sin frameworks CSS utilitarios; estilos con el sistema de tokens de
> la librería; textos de interfaz en español, identificadores de código en
> inglés.

---

## Parte A — Principios

### A.1 — El vocabulario del cliente es la interfaz

Ningún término genérico donde el cliente usa uno propio:

| ✅ Se escribe | ❌ Nunca |
|---|---|
| Orden de producción | Work order |
| Guía de traslado | Transfer |
| Caídos | Merma / Scrap / Pérdidas |
| Conforme | OK / Bueno |
| Bonificación | Promoción genérica |
| Obsequio | Regalo / Gift |
| Conciliación | Liquidación |
| Combo | Variante de orden |
| Fase | Etapa / Step |

Esto no es cosmético: es el mecanismo por el que el producto se siente hecho
para ellos.

### A.2 — Tres distancias de lectura

| Contexto | Distancia | Consecuencia |
|---|---|---|
| POS | ~1 metro, de pie, con prisa | Tipografía grande, alto contraste, objetivos táctiles amplios |
| Escritorio (promociones, producción) | ~50 cm, sentado | Densidad normal, tablas ricas |
| Tablero de producción | ~2 metros, pantalla de pared | Solo color y número; nada de texto pequeño |

### A.3 — Nunca una pantalla vacía sin salida

Todo estado vacío dice **qué pasó** y **qué hacer ahora**, con la acción a mano.

---

## Parte B — Constructor de reglas de bonificación

**La pantalla más importante del producto.** Es donde se gana la demo.

### B.1 — Disposición

```
┌──────────────────────────────────────────────────────────────────────┐
│  Nueva bonificación                        [Simular]  [Guardar]      │
├──────────────────────────────────────────────────────────────────────┤
│  DATOS GENERALES                                                     │
│  Código*  [PROMO-001    ]   Nombre*  [Verano 2x1 Polos          ]    │
│  Descripción comercial   [Llevando 6 polos, 1 de regalo         ]    │
│  Vigencia   Desde [01/09/2026]  Hasta [30/09/2026]                   │
│  Prioridad  [10 ▾]   ☑ Activa   ☐ Acumulable con otras               │
├──────────────────────────────────────────────────────────────────────┤
│  CONDICIONES                                              [+ Regla]  │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Se cumplen  [TODAS ▾]  de las siguientes:                      │  │
│  │                                                                │  │
│  │  [Categoría producto ▾] [está en ▾] [Polos ×] [Camisas ×]  [🗑] │  │
│  │  [Cantidad línea    ▾] [≥        ▾] [6           ]         [🗑] │  │
│  │                                                                │  │
│  │  ┌─ Grupo 1 ─ [CUALQUIERA ▾] ───────────────────── [+] [🗑] ─┐  │  │
│  │  │  [Categoría cliente ▾] [=  ▾] [Mayorista ▾]          [🗑] │  │  │
│  │  │  [Total del pedido  ▾] [≥  ▾] [500.00     ]          [🗑] │  │  │
│  │  └──────────────────────────────────────────────────────────┘  │  │
│  │                                              [+ Regla] [+ Grupo]│  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ╭─ En palabras ────────────────────────────────────────────────╮    │
│  │ Si la categoría del producto está en (Polos, Camisas)        │    │
│  │ Y la cantidad de línea es mayor o igual a 6                  │    │
│  │ Y (la categoría del cliente es Mayorista                     │    │
│  │    O el total del pedido es mayor o igual a S/ 500.00)       │    │
│  │ entonces: 1 obsequio de Polo Básico por cada 6 unidades      │    │
│  ╰──────────────────────────────────────────────────────────────╯    │
├──────────────────────────────────────────────────────────────────────┤
│  BENEFICIO                                                           │
│  Tipo  ( ) Descuento   (•) Obsequio                                  │
│  Producto* [Polo Básico — Blanco / M ▾]   Cantidad* [1]              │
│  ☑ Por cada [6] unidades      ☐ Tope máximo [   ]                    │
├──────────────────────────────────────────────────────────────────────┤
│  LÍMITES                                                             │
│  ☐ Máximo total [    ]  ☐ Máximo por cliente [    ]  ☑ Limitar a stock│
└──────────────────────────────────────────────────────────────────────┘
```

### B.2 — Criterios de aceptación

| ID | Criterio |
|---|---|
| UX-RB-01 | El panel **"En palabras"** se actualiza en cada cambio, sin recargar ni pulsar nada |
| UX-RB-02 | El selector de operador ofrece solo los operadores válidos para el tipo de dato del campo elegido |
| UX-RB-03 | El editor de valor cambia de control según el tipo: texto, número, fecha, selección múltiple con búsqueda |
| UX-RB-04 | Cambiar el campo limpia el valor y reajusta el operador si el anterior ya no aplica |
| UX-RB-05 | Los grupos se distinguen con borde e indentación; se anidan hasta 3 niveles |
| UX-RB-06 | Intentar anidar un cuarto nivel muestra un aviso explicando el límite |
| UX-RB-07 | Un error de validación se muestra **junto a la fila que falla**, no como mensaje global |
| UX-RB-08 | **[Simular]** abre panel lateral sin salir de la pantalla ni perder cambios sin guardar |
| UX-RB-09 | **[Guardar]** se deshabilita si hay errores, con tooltip que dice cuántos hay |
| UX-RB-10 | Salir con cambios sin guardar pide confirmación |
| UX-RB-11 | Al reabrir una promoción, la regla se reconstruye idéntica |
| UX-RB-12 | Con `Por cada` marcado, el panel en palabras incluye el escalonamiento |
| UX-RB-13 | El selector de producto para obsequio permite elegir variante concreta (color/talla) |
| UX-RB-14 | Es operable solo con teclado: Tab recorre en orden lógico |

### B.3 — Panel de simulación

```
┌─ Simulación ─────────────────────────────────────┐
│ Cliente  [Distribuidora Lima SAC ▾]              │
│ Fecha    [15/09/2026]                            │
│                                                  │
│ Productos del pedido de prueba        [+ Línea]  │
│  Polo Básico — Rojo / M      [12]  S/ 25.00  [🗑]│
│  Camisa Lino — Blanco / L    [ 3]  S/ 80.00  [🗑]│
│                                                  │
│                              [Simular pedido]    │
├──────────────────────────────────────────────────┤
│ RESULTADO                                        │
│                                                  │
│ ✅ Verano 2x1 Polos — APLICA                     │
│    12 unidades ÷ 6 = 2 obsequios                 │
│    Obsequio: Polo Básico — Blanco / M ×2         │
│    Costo del beneficio: S/ 50.00                 │
│                                                  │
│ ❌ Descuento Mayorista — NO APLICA                │
│    Motivo: categoría del cliente es "Minorista",│
│            se requiere "Mayorista"               │
│                                                  │
│ ─────────────────────────────────────────────    │
│ Subtotal            S/ 540.00                    │
│ Descuentos          S/   0.00                    │
│ Obsequios (ref.)    S/  50.00                    │
│ Total a cobrar      S/ 540.00                    │
│                                                  │
│ ⚠ Simulación — no afecta ventas ni stock         │
└──────────────────────────────────────────────────┘
```

| ID | Criterio |
|---|---|
| UX-SIM-01 | Cada promoción evaluada se muestra como APLICA o NO APLICA |
| UX-SIM-02 | Un NO APLICA **siempre** dice el motivo concreto, en español, señalando la condición que falló |
| UX-SIM-03 | Se muestra el costo del beneficio (descuento + valor de obsequios) |
| UX-SIM-04 | El aviso de que no afecta datos reales está siempre visible |
| UX-SIM-05 | Se puede simular sin haber guardado la promoción |
| UX-SIM-06 | Se puede simular contra promociones inactivas, indicándolo |

> UX-SIM-02 es el criterio que decide la demo. Cuando alguien pregunte "¿y por
> qué no aplicó?", la respuesta tiene que estar en pantalla.

---

## Parte C — Lista de bonificaciones

```
┌────────────────────────────────────────────────────────────────────┐
│  Bonificaciones                    [Buscar...]  [+ Nueva]          │
│  Estado [Todas ▾]  Vigencia [Vigentes ▾]  Tipo [Todos ▾]           │
├────┬──────────────┬──────────────────┬────────┬──────────┬────────┤
│ ●  │ Código       │ Nombre           │ Tipo   │ Vigencia │ Usos   │
├────┼──────────────┼──────────────────┼────────┼──────────┼────────┤
│ 🟢 │ PROMO-001    │ Verano 2x1 Polos │Obsequio│ hasta30/9│ 142    │
│ 🟢 │ PROMO-002    │ Desc. Mayorista  │Descuent│ hasta31/1│ 89     │
│ 🟡 │ PROMO-003    │ Combo Escolar    │Obsequio│ desde1/10│ 0      │
│ ⚫ │ PROMO-004    │ Liquidación      │Descuent│ venció   │ 512    │
└────┴──────────────┴──────────────────┴────────┴──────────┴────────┘
```

| ID | Criterio |
|---|---|
| UX-LB-01 | Semáforo: 🟢 vigente y activa · 🟡 programada · ⚫ vencida o inactiva |
| UX-LB-02 | "Usos" cuenta redenciones reales, no simulaciones |
| UX-LB-03 | Se filtra por estado, vigencia y tipo de beneficio |
| UX-LB-04 | Acciones por fila: editar, duplicar, activar/desactivar, ver redenciones |
| UX-LB-05 | Desactivar pide confirmación indicando si hay ventas en curso |
| UX-LB-06 | Duplicar abre el formulario precargado con código vacío |
| UX-LB-07 | Sin promociones, el estado vacío explica qué son y ofrece **[+ Nueva]** |
| UX-LB-08 | Con más de 50, hay paginación conservando filtros |

---

## Parte D — Panel de bonificaciones en el POS

**Segunda pantalla más importante.** Es donde el cliente ve el motor funcionando.

```
┌─ CARRITO ────────────────────────────┐
│ Polo Básico — Rojo / M               │
│   12 × S/ 25.00           S/ 300.00  │
│ Camisa Lino — Blanco / L             │
│    3 × S/ 80.00           S/ 240.00  │
│ ─────────────────────────────────    │
│ 🎁 Polo Básico — Blanco / M          │
│    2 × S/  0.00      OBSEQUIO        │
├──────────────────────────────────────┤
│ ╭─ Bonificaciones aplicadas ───────╮ │
│ │ ✓ Verano 2x1 Polos               │ │
│ │   2 obsequios                    │ │
│ │                                  │ │
│ │ 💡 Agrega 2 camisas más y llévate│ │
│ │    1 camisa de obsequio          │ │
│ │                                  │ │
│ │ Ahorro total       S/ 50.00      │ │
│ ╰──────────────────────────────────╯ │
├──────────────────────────────────────┤
│ Subtotal                  S/ 540.00  │
│ Descuentos                S/   0.00  │
│ IGV (18%)                 S/  82.37  │
│ TOTAL                     S/ 540.00  │
│                    [ COBRAR  F12 ]   │
└──────────────────────────────────────┘
```

| ID | Criterio |
|---|---|
| UX-POS-01 | El panel aparece solo si hay promociones aplicadas o sugerencias; si no, se oculta |
| UX-POS-02 | Los obsequios van en el carrito con icono 🎁, precio cero y etiqueta OBSEQUIO |
| UX-POS-03 | Un obsequio no se puede editar ni eliminar a mano; intentarlo explica por qué |
| UX-POS-04 | El ahorro total se destaca visualmente |
| UX-POS-05 | La sugerencia 💡 aparece cuando falta ≤ 30% para alcanzar una promoción |
| UX-POS-06 | Al recalcular hay indicador sutil, sin bloquear la interfaz |
| UX-POS-07 | Si el motor falla, aparece aviso discreto y **se puede seguir cobrando** |
| UX-POS-08 | Todo el panel es legible a 1 metro |
| UX-POS-09 | Cambiar el cliente recalcula y refleja el cambio en menos de 300 ms |
| UX-POS-10 | Un obsequio sin stock no se muestra como otorgado; se explica en el panel |

> UX-POS-05 es la función que convierte el módulo en herramienta de venta. Vale
> la pena mostrarla explícitamente en la demo.

---

## Parte E — Selector de variante en POS

```
┌─ Polo Básico ─────────────────────────────┐
│  Color                                    │
│  [🔴 Rojo] [⚪ Blanco] [⚫ Negro] [🔵 Azul] │
│                                           │
│  Talla                                    │
│  [ XS ] [ S ] [ M ] [ L ] [ XL ] [ XXL ]  │
│    12     8    24    15    ─       4      │
│                                           │
│  Seleccionado: Rojo / M — 24 disponibles  │
│  Cantidad  [ − ] [  1  ] [ + ]            │
│                                           │
│              [Cancelar]  [Agregar  Enter] │
└───────────────────────────────────────────┘
```

| ID | Criterio |
|---|---|
| UX-VAR-01 | Las tallas salen en orden de negocio, nunca alfabético |
| UX-VAR-02 | Bajo cada talla se ve el stock de la combinación seleccionada |
| UX-VAR-03 | Sin stock se muestra `─` y el botón queda deshabilitado, **no oculto** |
| UX-VAR-04 | Cada color muestra su muestra de color real |
| UX-VAR-05 | Operable solo con teclado: flechas para elegir, Enter para agregar |
| UX-VAR-06 | Escanear el código de barras de una variante omite el selector por completo |
| UX-VAR-07 | Un producto sin variantes no abre el selector |
| UX-VAR-08 | Se puede cambiar la cantidad sin cerrar el diálogo |

---

## Parte F — Tablero de producción

Pensado para pantalla de pared, lectura a 2 metros.

```
┌──────────────────────────────────────────────────────────────────────┐
│  Producción            [Cliente ▾] [Fase ▾] [Proveedor ▾]  🔄 30s    │
├───────────┬───────────┬───────────┬───────────┬──────────────────────┤
│  CORTE    │ ESTAMPADO │  COSTURA  │  ACABADO  │     EMPAQUETADO      │
│    🟦     │    🟪     │    🟩     │    🟨     │         🟧           │
├───────────┼───────────┼───────────┼───────────┼──────────────────────┤
│ ╔═══════╗ │ ┌───────┐ │ ┌───────┐ │           │  ┌───────┐           │
│ ║OP-1042║ │ │OP-1039│ │ │OP-1035│ │           │  │OP-1030│           │
│ ║⚠ 2 días║ │ │Textil │ │ │Conf.SA│ │           │  │  ✓    │           │
│ ║  1,200 ║ │ │  800  │ │ │ 2,400 │ │           │  │ 1,500 │           │
│ ║ ▓▓░ 3% ║ │ │▓░  1% │ │ │▓▓░ 4% │ │           │  │▓░  2% │           │
│ ╚═══════╝ │ └───────┘ │ └───────┘ │           │  └───────┘           │
└───────────┴───────────┴───────────┴───────────┴──────────────────────┘
```

| ID | Criterio |
|---|---|
| UX-TAB-01 | Una columna por fase, en el orden de la ruta |
| UX-TAB-02 | Cada columna lleva el color identificador de su fase |
| UX-TAB-03 | La tarjeta muestra número de orden, proveedor, cantidad en proceso y % de merma |
| UX-TAB-04 | Una orden atrasada respecto de su fecha de entrega se resalta con borde grueso y ⚠ con días de atraso |
| UX-TAB-05 | Se filtra por cliente, fase y proveedor, conservando el filtro al refrescar |
| UX-TAB-06 | Refresca solo cada 30 segundos; el contador es visible |
| UX-TAB-07 | Clic en tarjeta abre el detalle de la orden |
| UX-TAB-08 | Con 200 órdenes abiertas carga en menos de 2 segundos |
| UX-TAB-09 | Una fase sin órdenes muestra la columna vacía, no la oculta |
| UX-TAB-10 | Legible a 2 metros: números grandes, sin texto secundario |

---

## Parte G — Registro de despacho con merma

La pantalla donde se captura el retorno del taller. **Precisión sobre velocidad.**

```
┌─ Despacho de retorno — Guía G-SER-00412 ──────────────────────┐
│  Orden OP-1039   Fase ESTAMPADO   Proveedor Textiles Lima SAC │
├────────────────┬────────┬─────────┬────────┬───────┬──────────┤
│ Combo          │Enviado │Conforme │ Caídos │Incomp.│Pendiente │
├────────────────┼────────┼─────────┼────────┼───────┼──────────┤
│ Rojo / M       │   400  │ [ 385 ] │ [ 12 ] │ [ 3 ] │      0   │
│ Rojo / L       │   300  │ [ 298 ] │ [  2 ] │ [ 0 ] │      0   │
│ Blanco / M     │   100  │ [  60 ] │ [  0 ] │ [ 0 ] │     40   │
├────────────────┼────────┼─────────┼────────┼───────┼──────────┤
│ TOTAL          │   800  │    743  │     14 │     3 │     40   │
│                │        │         │ 1.75%  │       │          │
└────────────────┴────────┴─────────┴────────┴───────┴──────────┘
   ⓘ Retorno parcial: la guía queda abierta con 40 pendientes.
                                      [Cancelar]  [Registrar]
```

| ID | Criterio |
|---|---|
| UX-DES-01 | `Pendiente` se calcula solo: `enviado − conforme − caídos − incompletos` |
| UX-DES-02 | Si la suma supera lo enviado, la fila se marca en error y **[Registrar]** se deshabilita |
| UX-DES-03 | El % de merma se calcula en vivo sobre el total |
| UX-DES-04 | Merma sobre 5% muestra advertencia visual, sin impedir el registro |
| UX-DES-05 | Con pendientes > 0 se informa que la guía quedará abierta, antes de confirmar |
| UX-DES-06 | Tab avanza celda por celda en orden de lectura, para captura rápida |
| UX-DES-07 | Los campos aceptan solo enteros no negativos |
| UX-DES-08 | Un botón llena `Conforme` con todo lo enviado (caso feliz, un clic) |
| UX-DES-09 | Al registrar se muestra el resumen de movimientos de inventario generados |

---

## Parte H — Accesibilidad y comportamiento transversal

| ID | Criterio |
|---|---|
| UX-GEN-01 | Toda pantalla es operable solo con teclado |
| UX-GEN-02 | El foco es siempre visible |
| UX-GEN-03 | El contraste cumple AA (4.5:1 en texto normal) |
| UX-GEN-04 | El color nunca es el único portador de información: siempre hay icono o texto |
| UX-GEN-05 | Los errores de formulario se anuncian a lectores de pantalla |
| UX-GEN-06 | Toda acción destructiva pide confirmación nombrando qué se afecta |
| UX-GEN-07 | Toda operación de más de 500 ms muestra indicador de carga |
| UX-GEN-08 | Los errores de red ofrecen reintentar, sin perder lo escrito |
| UX-GEN-09 | Los importes se muestran con `S/` y 2 decimales |
| UX-GEN-10 | Las fechas se muestran como `dd/mm/aaaa` |
| UX-GEN-11 | Las tablas anchas hacen scroll horizontal dentro de su contenedor, nunca la página |
