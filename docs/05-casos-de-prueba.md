# Casos de prueba

> **Las pruebas se escriben antes que la implementación.** Este documento es el
> contrato entre la especificación y el código: un agente implementa una
> historia y estos casos deciden si terminó. No se implementa contra
> comportamiento asumido en silencio.

## Cómo leer un caso

- **P1** — rompe el flujo principal. Si falla, no se libera.
- **P2** — degrada la experiencia o una regla de negocio secundaria.
- **P3** — detalle visual o de conveniencia.
- 🔄 — regresión: algo que ya se rompió una vez.
- Cada caso referencia el criterio de aceptación que verifica.

## Niveles

| Nivel | Qué prueba | Herramienta | Dónde |
|---|---|---|---|
| **Unitario** | Lógica pura sin dependencias (evaluador, cálculos) | `pytest` | `functions/core/<módulo>/tests/unit/` |
| **Integración** | Servicio contra DynamoDB local | `pytest` + DynamoDB Local | `functions/core/<módulo>/tests/integration/` |
| **Contrato** | Forma de request/response de cada endpoint | `pytest` + eventos de API Gateway | `functions/core/<módulo>/tests/contract/` |
| **Extremo a extremo** | Flujo completo por la interfaz | Manual con guion (automatizable después) | `docs/05-casos-de-prueba.md` |

## Datos de prueba necesarios

| Necesario | Detalle |
|---|---|
| Dos empresas | `EMP-A` y `EMP-B` — **todo caso de aislamiento las usa** |
| Usuario administrador | Crea y edita promociones |
| Usuario cajero | Solo vende; no debe poder editar promociones |
| Usuario de producción | Órdenes y despachos |
| Catálogo mínimo | 5 productos, 4 colores, 6 tallas, ≥ 20 variantes |
| Clientes | Uno `Mayorista`, uno `Minorista`, uno sin categoría |
| Stock | Alguna variante en cero, para el caso de agotado |
| Series de documento | Al menos una serie de Boleta activa |

> **Regla:** ningún caso puede depender del resultado de otro. Cada uno arma y
> limpia sus datos.

---

## 1. Variantes de producto (`VAR`)

### 1.1 — Maestros de color y talla

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| VAR-COL-01 | P1 | Crear color | Crear "Rojo" con hex `#FF0000` | Se crea activo | HU-VAR-01/CA-1 |
| VAR-COL-02 | P1 | Nombre duplicado sin distinguir mayúsculas | Crear "Rojo", luego "ROJO" | Segundo rechazado con `409` en español | CA-2 |
| VAR-COL-03 | P1 | Duplicado ignorando acentos | Crear "Marrón", luego "Marron" | Segundo rechazado | CA-2 |
| VAR-COL-04 | P2 | Desactivar color en uso | Crear variante con "Rojo", desactivar "Rojo" | Rechazado; el mensaje dice cuántas variantes lo usan | CA-4 |
| VAR-COL-05 | P1 | Aislamiento entre empresas | Crear "Rojo" en `EMP-A`; listar en `EMP-B` | `EMP-B` no lo ve; puede crear su propio "Rojo" | CA-5 |
| VAR-TAL-01 | P1 | Orden de negocio, no alfabético | Crear XS,S,M,L,XL,XXL con `sortOrder` 1..6; listar | Devuelve XS,S,M,L,XL,XXL — **no** L,M,S,XL,XS,XXL | HU-VAR-02/CA-2 |
| VAR-TAL-02 | P2 | Orden estable con empate | Dos tallas con `sortOrder` 3 | Desempata por nombre; el orden no cambia entre llamadas | CA-3 |
| VAR-TAL-03 | P2 | Tallas numéricas | Crear 38,40,42 con orden 1..3 | Salen 38,40,42 | CA-2 |
| VAR-TAL-04 | P3 | Filtrar por juego de tallas | Crear juegos "Damas" y "Niños"; filtrar | Solo las del juego pedido | CA-5 |

### 1.2 — Creación de variantes

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| VAR-CRE-01 | P1 | Alta individual | Variante Rojo/M sobre producto | Creada con SKU y stock cero | HU-VAR-03/CA-1 |
| VAR-CRE-02 | P1 | SKU autogenerado | Crear sin SKU sobre producto `POL-001`, Rojo, M | SKU = `POL-001-ROJO-M` | CA-3 |
| VAR-CRE-03 | P1 | SKU duplicado | Crear dos con el mismo SKU | Segundo devuelve `409` en español | CA-2 |
| VAR-CRE-04 | P2 | Etiqueta de despliegue | Crear Rojo/M | `attributeValues` = `"Rojo / M"`, calculado por el servidor | CA-4 |
| VAR-CRE-05 | P2 | `attributeValues` no se acepta del cliente | Enviar `attributeValues: "HACKEADO"` | Se ignora; se recalcula | CA-4 |
| VAR-CRE-06 | P1 | Precio heredado | Variante sin precio sobre producto de S/ 25 | Vale S/ 25 | CA-5 |
| VAR-CRE-07 | P1 | Precio propio | Variante con precio S/ 30 | Vale S/ 30 | CA-5 |
| VAR-CRE-08 | P1 | Producto de otra empresa | `EMP-B` crea variante sobre producto de `EMP-A` | `404`, **no** `403` | CA-7 |
| VAR-CRE-09 | P2 | Inventario inicial | Crear variante con 2 almacenes activos | Dos registros de inventario en cero | CA-8 |

### 1.3 — Generación masiva

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| VAR-MAS-01 | P1 | Matriz completa | 3 colores × 4 tallas | 12 variantes; respuesta dice `creadas: 12` | HU-VAR-04/CA-1 |
| VAR-MAS-02 | P1 | Idempotencia | Ejecutar la misma matriz dos veces | Segunda: `creadas: 0, omitidas: 12`; total sigue en 12 | CA-4 |
| VAR-MAS-03 | P1 | Parcialmente existente | Crear Rojo/M, luego matriz que la incluye | `creadas: 11, omitidas: 1` | CA-2 |
| VAR-MAS-04 | P2 | Fallo parcial no aborta | Matriz donde un SKU choca con uno externo | Resto se crea; respuesta lista el fallo y su motivo | CA-3 |
| VAR-MAS-05 | P2 | Tope de tamaño | Matriz de 15 × 15 = 225 | Rechazada con mensaje que menciona el límite de 200 | CA-5 |

### 1.4 — Variantes en POS

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| VAR-POS-01 | P1 | Selector al agregar | Agregar producto con variantes | Abre selector color/talla | HU-VAR-05/CA-1 |
| VAR-POS-02 | P1 | Producto sin variantes | Agregar producto simple | Se agrega directo, sin selector 🔄 | CA-7 |
| VAR-POS-03 | P1 | Stock visible | Abrir selector | Cada combinación muestra su stock | CA-2 |
| VAR-POS-04 | P1 | Agotado deshabilitado | Variante con stock 0 | Aparece deshabilitada, **no oculta** | CA-3 |
| VAR-POS-05 | P1 | Código de barras de variante | Escanear código de Rojo/M | Se agrega directo, sin selector | CA-4 |
| VAR-POS-06 | P1 | Descuento de stock correcto | Vender 2 de Rojo/M | Baja stock de Rojo/M; el resto de variantes no cambia | CA-6 |
| VAR-POS-07 | P2 | Comprobante con variante | Emitir boleta de Rojo/M | Línea dice `"Polo Básico — Rojo / M"` | CA-5 |

---

## 2. Motor de bonificaciones (`BON`)

### 2.1 — Lenguaje de condiciones

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| BON-LEN-01 | P1 | Regla simple | Guardar `cantidad ≥ 6` | Se guarda; recargada es idéntica | HU-BON-01/CA-9 |
| BON-LEN-02 | P1 | `entre` sin cota superior | Guardar `entre` con solo `valorDesde` | Rechazado; error en español menciona la cota faltante | CA-5 |
| BON-LEN-03 | P1 | `en` con lista vacía | Guardar `en` con `[]` | Rechazado | CA-6 |
| BON-LEN-04 | P1 | Campo inexistente | Guardar `producto.inventado` | Rechazado **al guardar**, no al evaluar | CA-8 |
| BON-LEN-05 | P2 | Operador inválido para el tipo | `>` sobre campo de texto | Rechazado con el motivo | CA-3 |
| BON-LEN-06 | P1 | Grupos anidados | Guardar `A Y (B O C)` | Recargada conserva la estructura exacta | CA-2 |
| BON-LEN-07 | P2 | Ida y vuelta sin pérdida | Guardar regla de 3 niveles; recargar; volver a guardar | Estructura byte a byte igual | CA-9 |

### 2.2 — Evaluador

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| BON-EVA-01 | P1 | Determinismo | Evaluar el mismo pedido 10 veces | Resultado idéntico las 10 veces | HU-BON-02/CA-1 |
| BON-EVA-02 | P1 | Precedencia lógica | `A Y (B O C)` con A=v, B=f, C=v | Aplica | CA-2 |
| BON-EVA-03 | P1 | Precedencia lógica (negativo) | `A Y (B O C)` con A=f, B=v, C=v | No aplica | CA-2 |
| BON-EVA-04 | P1 | Campo ausente | Condición sobre `cliente.categoria`, venta sin cliente | Evalúa falso; **no lanza excepción** 🔄 | CA-3 |
| BON-EVA-05 | P1 | Texto sin distinguir mayúsculas | Condición `= "mayorista"`, cliente `"MAYORISTA"` | Coincide | CA-4 |
| BON-EVA-06 | P2 | Texto sin distinguir acentos | Condición `= "linea"`, valor `"línea"` | Coincide | CA-4 |
| BON-EVA-07 | P1 | Fuera de vigencia | Promoción vencida ayer, condiciones se cumplen | No aplica | CA-6 |
| BON-EVA-08 | P1 | Vigencia futura | Promoción que inicia mañana | No aplica hoy | CA-6 |
| BON-EVA-09 | P1 | Promoción inactiva | Marcada inactiva, condiciones se cumplen | No aplica | CA-7 |
| BON-EVA-10 | P1 | Frontera de vigencia | Promoción vence hoy 23:59; evaluar hoy 23:58 | Aplica | CA-5 |
| BON-EVA-11 | P1 | Zona horaria | Vigencia hasta hoy; evaluar a las 20:00 hora local | Aplica (no se corta por UTC) 🔄 | CA-5 |
| BON-EVA-12 | P2 | Rendimiento | 50 líneas × 100 promociones activas | Responde en < 500 ms | CA-8 |
| BON-EVA-13 | P1 | Traza de decisión | Evaluar promoción que no aplica | La respuesta dice qué condición falló y con qué valor | CA-9 |

### 2.3 — Descuentos

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| BON-DES-01 | P1 | Porcentaje | 10% sobre línea de S/ 100 | Descuento S/ 10.00 | HU-BON-03/CA-1 |
| BON-DES-02 | P1 | Monto fijo | S/ 15 sobre línea de S/ 100 | Descuento S/ 15.00 | CA-1 |
| BON-DES-03 | P1 | Precio fijo | Precio fijo S/ 20 sobre producto de S/ 25 | Línea a S/ 20.00 | CA-1 |
| BON-DES-04 | P1 | Porcentaje fuera de rango | Guardar 150% | Rechazado al guardar | CA-2 |
| BON-DES-05 | P1 | No baja de cero | Monto fijo S/ 200 sobre línea de S/ 100 | Línea en S/ 0.00, nunca negativa | CA-3 |
| BON-DES-06 | P1 | Base de cálculo | Dos promos acumulables de 10% sobre S/ 100 | Ambas sobre S/ 100 → S/ 20 total, **no** S/ 19 | CA-4 |
| BON-DES-07 | P1 | Redondeo | 33% sobre S/ 10.00 | S/ 3.30, redondeado una sola vez al final | CA-5 |
| BON-DES-08 | P2 | Redondeo media hacia arriba | Descuento que da S/ 3.335 | S/ 3.34 | CA-5 |

### 2.4 — Obsequios

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| BON-OBS-01 | P1 | Obsequio otorgado | Cumplir condición de obsequio | Aparece en carrito a precio cero, marcado OBSEQUIO | HU-BON-04/CA-2 |
| BON-OBS-02 | P1 | No editable | Intentar cambiar cantidad del obsequio | Rechazado con explicación | CA-3 |
| BON-OBS-03 | P1 | Desaparece al romper condición | Bajar cantidad por debajo del mínimo | El obsequio se retira solo | CA-4 |
| BON-OBS-04 | P1 | Sin stock | Obsequio con stock 0 | No se otorga; el panel dice el motivo | CA-5 |
| BON-OBS-05 | P1 | Stock justo | Stock 1, corresponden 2 obsequios | Se otorga 1 y se informa | CA-5 |
| BON-OBS-06 | P1 | Descuento de stock | Cerrar venta con 2 obsequios | Stock del obsequio baja 2 | CA-6 |
| BON-OBS-07 | P1 | **Sin cascada** | Obsequio que cumpliría la condición de otra promo | **No** dispara la segunda promoción 🔄 | CA-8 |
| BON-OBS-08 | P2 | Valor referencial en comprobante | Emitir boleta con obsequio | Línea de valor referencial; no altera la base imponible | CA-7 |

### 2.5 — "Por cada"

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| BON-PC-01 | P1 | Cálculo entero | Por cada 6, llevar 20 | 3 obsequios (`piso(20/6)`) | HU-BON-05/CA-1 |
| BON-PC-02 | P1 | Justo el umbral | Por cada 6, llevar 6 | 1 obsequio | CA-1 |
| BON-PC-03 | P1 | Bajo el umbral | Por cada 6, llevar 5 | 0 obsequios | CA-2 |
| BON-PC-04 | P1 | Múltiplo exacto | Por cada 6, llevar 18 | 3 obsequios | CA-1 |
| BON-PC-05 | P1 | `porCada` inválido | Guardar `porCada = 0` | Rechazado al guardar | CA-3 |
| BON-PC-06 | P2 | Tope máximo | Por cada 6, llevar 60, tope 5 | 5 obsequios, no 10 | CA-4 |
| BON-PC-07 | P2 | Sobre monto | Por cada S/ 100, con pedido de S/ 350 | 3 beneficios | CA-5 |

### 2.6 — Prioridad y acumulabilidad

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| BON-PRI-01 | P1 | Orden de aplicación | Promos con prioridad 10 y 20, ambas aplican | Se aplica primero la de 10 | HU-BON-06/CA-1 |
| BON-PRI-02 | P1 | No acumulable corta | Prio 10 no acumulable + prio 20 | Solo se aplica la de 10 | CA-2 |
| BON-PRI-03 | P1 | Acumulables suman | Dos acumulables | Ambas se aplican | CA-3 |
| BON-PRI-04 | P2 | Empate estable | Dos con prioridad 10 | Desempata por fecha de creación; el orden se repite igual | CA-4 |
| BON-PRI-05 | P1 | Tope del 100% | Dos descuentos acumulables de 60% | Total 100%, línea en cero, nunca negativa 🔄 | CA-6 |

### 2.7 — Simulación

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| BON-SIM-01 | P1 | **No crea venta** | Simular pedido; listar ventas | No hay venta nueva | HU-BON-07/CA-2 |
| BON-SIM-02 | P1 | **No mueve stock** | Anotar stock; simular con obsequio; verificar | Stock idéntico | CA-2 |
| BON-SIM-03 | P1 | **No consume límites** | Límite en 10; simular 5 veces; verificar contador | Contador sigue en 0 | CA-2 |
| BON-SIM-04 | P1 | **No registra redención** | Simular; consultar redenciones | Ninguna | CA-2 |
| BON-SIM-05 | P1 | Simular inactivas | Simular contra promoción inactiva | Devuelve resultado marcándola como inactiva | CA-3 |
| BON-SIM-06 | P1 | Motivo del descarte | Simular con promoción que no aplica | Dice qué condición falló y el valor esperado vs. recibido | CA-4 |
| BON-SIM-07 | P1 | Costo del beneficio | Simular con 2 obsequios de S/ 25 | Informa costo S/ 50.00 | CA-5 |
| BON-SIM-08 | P1 | **Mismo motor** | Simular pedido X; luego venderlo real | Descuentos y obsequios idénticos 🔄 | CA-6 |

> **BON-SIM-08 es el caso más importante de la suite.** Es el que impide que
> simulación y ejecución se separen. Si falla, la arquitectura se rompió.

### 2.8 — Límites

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| BON-LIM-01 | P1 | Límite global | Tope 10; vender 10 | La 11ª venta no recibe la promoción | HU-BON-08/CA-1 |
| BON-LIM-02 | P1 | Límite por cliente | Tope 2 por cliente; cliente A usa 2 | Cliente A no recibe más; cliente B sí | CA-2 |
| BON-LIM-03 | P1 | Solo cuenta al confirmar | Agregar al carrito sin cobrar; ver contador | Contador en 0 | CA-4 |
| BON-LIM-04 | P1 | **Concurrencia** | Tope 1; dos ventas simultáneas | Solo una recibe la promoción; la otra se cierra sin ella | CA-5 |
| BON-LIM-05 | P1 | Anulación devuelve | Tope 10; vender 1; anular la venta | Contador vuelve a 0 | CA-6 |
| BON-LIM-06 | P2 | Aviso de agotamiento | Tope 100, consumidos 95 | El panel avisa que quedan pocas | CA-7 |

### 2.9 — Redenciones

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| BON-RED-01 | P1 | Se registra | Vender con promoción | Redención con promoción, venta, cliente, monto y fecha | HU-BON-09/CA-1 |
| BON-RED-02 | P1 | Inmutable | Intentar editar o borrar una redención | Rechazado | CA-3 |
| BON-RED-03 | P1 | Anulación revierte sin borrar | Anular la venta | Redención marcada revertida, sigue existiendo | CA-4 |
| BON-RED-04 | P2 | Consulta por promoción | Consultar redenciones de una promoción | Solo las suyas, paginadas | CA-5 |

### 2.10 — Aislamiento entre empresas

| ID | Pri | Caso | Pasos | Resultado esperado |
|---|---|---|---|---|
| BON-AIS-01 | P1 | No se ven promociones ajenas | Crear promo en `EMP-A`; listar en `EMP-B` | `EMP-B` no la ve |
| BON-AIS-02 | P1 | No se evalúan promociones ajenas | Venta en `EMP-B` que cumpliría la promo de `EMP-A` | No se aplica |
| BON-AIS-03 | P1 | Código repetible entre empresas | `PROMO-001` en `EMP-A` y en `EMP-B` | Ambas válidas, independientes |
| BON-AIS-04 | P1 | Acceso directo por id ajeno | `EMP-B` pide por id la promo de `EMP-A` | `404`, **no** `403` |
| BON-AIS-05 | P1 | Contadores independientes | Misma promo en ambas; consumir en `EMP-A` | El contador de `EMP-B` no cambia |

---

## 3. Bonificaciones en POS (`POS`)

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| POS-BON-01 | P1 | Recalcula al agregar | Agregar producto que dispara promo | Promoción aparece sin recargar | HU-POS-01/CA-1 |
| POS-BON-02 | P1 | Recalcula al quitar | Quitar para romper la condición | Promoción y obsequio desaparecen | CA-1 |
| POS-BON-03 | P1 | Recalcula al cambiar cliente | Cambiar de Minorista a Mayorista | Aplica la promo de mayorista | CA-6 |
| POS-BON-04 | P1 | Evaluación completa, no incremental | Agregar A, B, C y luego quitar B | Resultado igual a haber agregado solo A y C 🔄 | CA-2 |
| POS-BON-05 | P1 | **Degradación sin caída** | Simular caída del motor; cobrar | La venta se completa sin promociones; aviso no intrusivo 🔄 | CA-5 |
| POS-BON-06 | P2 | Respuesta ágil | Carrito de 20 líneas, cambiar cantidad | Refleja en < 300 ms | CA-3 |
| POS-BON-07 | P2 | Interfaz no se bloquea | Durante el recálculo, escribir en búsqueda | La interfaz responde | CA-4 |
| POS-PAN-01 | P2 | Panel oculto sin promos | Carrito sin promociones aplicables | El panel no se muestra | HU-POS-02/CA-4 |
| POS-PAN-02 | P2 | Sugerencia de venta incremental | Llevar 4 con promo de por cada 6 | Sugiere agregar 2 más | CA-5 |
| POS-CIE-01 | P1 | **El servidor manda** | Manipular el descuento en la petición de cierre | El servidor recalcula e ignora lo enviado 🔄 | HU-POS-03/CA-1 |
| POS-CIE-02 | P1 | Cambio entre vista previa y cierre | Promo se agota entre agregar y cobrar | Avisa y pide confirmar de nuevo | CA-2 |
| POS-CIE-03 | P1 | Persistencia | Cerrar venta con 2 promos | La venta guarda ambas y su descuento | CA-3 |
| POS-CIE-04 | P1 | **Reversión total** | Forzar fallo al descontar stock del obsequio | La venta se revierte completa; sin venta ni redención ni movimiento | CA-6 |

---

## 4. Producción (`PRO`)

| ID | Pri | Caso | Pasos | Resultado esperado | CA |
|---|---|---|---|---|---|
| PRO-ORD-01 | P1 | Crear orden | Orden con 3 combos | Total = suma de combos | HU-PRO-03/CA-3 |
| PRO-ORD-02 | P1 | Total no editable | Enviar total distinto de la suma | Se ignora y se recalcula | CA-3 |
| PRO-ORD-03 | P1 | Correlativo atómico | 20 órdenes concurrentes | 20 correlativos únicos, sin saltos | CA-7 |
| PRO-ORD-04 | P1 | Anulación protegida | Anular orden con guía despachada | Rechazado con el motivo | CA-6 |
| PRO-ORD-05 | P1 | Nunca se borra | Anular orden | Estado `ANULADO`, el registro sigue existiendo | CA-4 |
| PRO-GUI-01 | P1 | Guía genera transferencia | Emitir guía de 800 unidades | Transferencia al almacén del proveedor | HU-PRO-04/CA-3 |
| PRO-GUI-02 | P1 | No exceder saldo | Enviar 900 con saldo de 800 | Rechazado indicando el saldo | CA-2 |
| PRO-GUI-03 | P1 | Anular revierte inventario | Anular guía emitida | La transferencia se revierte | CA-6 |
| PRO-DES-01 | P1 | Suma no supera lo enviado | Enviado 400; conforme 390 + caídos 20 | Rechazado con el detalle | HU-PRO-05/CA-3 |
| PRO-DES-02 | P1 | Retorno parcial | Enviado 100; conforme 60 | Guía sigue `PENDIENTE` con 40 pendientes | CA-4 |
| PRO-DES-03 | P1 | Cierre al completar | Completar los 40 restantes | Guía pasa a `FINALIZADO` | CA-7 |
| PRO-DES-04 | P1 | Solo conforme avanza | Conforme 385, caídos 12, incompletos 3 | Solo 385 entran a la fase siguiente | CA-5 |
| PRO-DES-05 | P1 | Caídos salen del inventario | Registrar 12 caídos | Movimiento de salida con motivo de merma | CA-6 |
| PRO-DES-06 | P2 | Cálculo de merma | Enviado 800, caídos 14 | 1.75% | CA-8 |
| PRO-CON-01 | P1 | Costo sobre conformes | Enviado 800, conforme 743, costo unitario S/ 2 | Costo S/ 1,486 — **no** S/ 1,600 | HU-PRO-06/CA-2 |
| PRO-CON-02 | P2 | Finalizada no se edita | Editar conciliación finalizada | Rechazado | CA-5 |
| PRO-TAB-01 | P2 | Columnas por fase | Abrir tablero | Una columna por fase, en orden de ruta | HU-PRO-07/CA-1 |
| PRO-TAB-02 | P2 | Atraso destacado | Orden con entrega vencida | Resaltada con días de atraso | CA-4 |
| PRO-TAB-03 | P3 | Rendimiento | 200 órdenes abiertas | Carga en < 2 s | CA-6 |

---

## 5. Extremo a extremo (`E2E`)

Guion de la demo. **Si alguno falla, no hay demo.**

| ID | Pri | Flujo | Resultado esperado |
|---|---|---|---|
| E2E-01 | P1 | Crear promoción desde cero por la interfaz → simular → activar | La promoción queda activa y la simulación mostró el resultado correcto |
| E2E-02 | P1 | Venta en POS con la promoción recién creada | Descuento u obsequio aparece solo; el ahorro se muestra |
| E2E-03 | P1 | Cerrar la venta y emitir boleta | Boleta emitida; estado pasa a `aceptado`; correlativo correcto |
| E2E-04 | P1 | Verificar efectos de la venta | Stock descontado (producto y obsequio); redención registrada; contador incrementado |
| E2E-05 | P1 | Anular la venta | Comprobante anulado por nota de crédito; stock devuelto; redención revertida; contador devuelto |
| E2E-06 | P1 | Cambio de empresa en vivo | Los datos cambian por completo; no se filtra nada de la otra empresa |
| E2E-07 | P2 | Orden de producción → guía → despacho con caídos | Merma calculada; inventario coherente; tablero refleja el avance |
| E2E-08 | P1 | Caída del motor de promociones durante una venta | **La venta se completa igual**, sin promociones |

---

## 6. Seguridad y permisos (`SEG`)

| ID | Pri | Caso | Resultado esperado |
|---|---|---|---|
| SEG-01 | P1 | Cajero intenta crear promoción | `403`; el mensaje no revela estructura interna |
| SEG-02 | P1 | Petición sin token | `401` |
| SEG-03 | P1 | Token vencido | `401` con indicación de refrescar |
| SEG-04 | P1 | Token de `EMP-A` sobre recurso de `EMP-B` | `404` |
| SEG-05 | P1 | Inyección en campo de búsqueda | Se trata como texto literal; sin efecto lateral |
| SEG-06 | P1 | Descuento manipulado en el cierre | El servidor recalcula e ignora lo enviado |
| SEG-07 | P2 | Credenciales de facturación en respuesta | Nunca aparecen, ni cifradas |
| SEG-08 | P2 | Error interno | Mensaje genérico en español; el detalle solo va al log |

---

## Cobertura mínima exigida

| Componente | Mínimo | Motivo |
|---|---:|---|
| `RuleEvaluator` | **95%** | Es el corazón; un fallo aquí cobra mal a un cliente real |
| `RewardCalculator` | **95%** | Calcula dinero |
| `LimitService` | **90%** | Concurrencia y dinero |
| Servicios de promoción | 85% | |
| Servicios de producción | 80% | |
| Handlers (`app.py`) | 70% | Poca lógica por diseño |
| Componentes de interfaz | 60% | El grueso se cubre en E2E |

**Ninguna historia se da por terminada sin sus casos P1 en verde.**
