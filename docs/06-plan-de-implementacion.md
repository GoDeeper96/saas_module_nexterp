# Plan de implementación

> Cómo se ejecuta el trabajo con agentes. **El criterio de aceptación es el
> contrato**: un agente sabe que terminó porque sus CA pasan, no porque le
> parezca.

---

## Parte A — Flujo de trabajo

Es el mismo que usamos en nuestros otros proyectos, sin atajos:

```
1. Spec aprobada          → docs/02-epicas-y-criterios-de-aceptacion.md
2. Pruebas escritas       → contra la spec, ANTES del código
3. Implementación         → guiada por las pruebas
4. Verificación           → todos los CA en verde
5. Revisión               → contra la definición de terminado
```

**Prohibido:** escribir la implementación primero y las pruebas después para
que pasen. La prueba se escribe leyendo el CA, no leyendo el código.

### A.1 — Definición de terminado

Repetida aquí porque es lo que un agente debe verificar antes de reportar:

1. Todos los CA de la historia pasan de forma verificable.
2. Existen pruebas automatizadas por cada CA.
3. Aislamiento por `enterpriseId` probado con dos empresas.
4. Anulación lógica, nunca borrado físico.
5. Textos en español, identificadores en inglés.
6. Interfaz con la librería de componentes del proyecto; sin CSS utilitario.
7. Errores con mensaje accionable en español, nunca stack trace.
8. Cobertura mínima del componente alcanzada.

---

## Parte B — Reparto entre agentes

Las épicas 1→2→3 son secuenciales. La 4 es independiente tras la 1.

```
FASE 1 ──────────── Agente A: Épica 1 (Variantes)
                          │
        ┌─────────────────┴──────────────────┐
        ▼                                    ▼
FASE 2  Agente B: Épica 2                Agente D: Épica 4
        (Motor de bonificaciones)        (Producción)
        │                                (en paralelo, no bloquea)
        ▼
FASE 3  Agente C: Épica 3
        (Bonificaciones en POS)
        │
        ▼
FASE 4  Agente E: Épica 5 (Datos de demo) + endurecimiento
```

### B.1 — Contrato de cada agente

| Agente | Épica | Entrega | Depende de |
|---|---|---|---|
| **A** | 1 — Variantes | Modelos de color/talla, `VariantService`, matriz masiva, selector en POS | — |
| **B** | 2 — Motor | `promotions_models.py`, `RuleEvaluator`, `RewardCalculator`, `LimitService`, `PromotionsFunction`, constructor visual | A (variantes como objetivo de regla) |
| **C** | 3 — POS | Integración en carrito, panel de bonificaciones, cierre transaccional | B |
| **D** | 4 — Producción | `production_models.py`, `ProductionFunction`, `SupplierFunction`, tablero, despacho con merma | A |
| **E** | 5 — Demo | Seed idempotente de dos empresas, pulido, verificación E2E | B, C |

### B.2 — Reglas para todos los agentes

1. **No inventar comportamiento.** Si un CA es ambiguo, se marca como pregunta abierta y se sigue con lo demás — no se adivina.
2. **No tocar módulos de otro agente.** Si hace falta un cambio ajeno, se anota como dependencia.
3. **No romper lo que ya funciona.** El POS, inventario y facturación están en producción. Cualquier cambio ahí exige que sus pruebas sigan verdes.
4. **Sin código muerto.** Nada de archivos `_backup`, `_old`, `_v2`. El control de versiones es para eso.
5. **Sin duplicar el motor.** Regla B.4 de arquitectura: un solo camino con `dry_run`.
6. **Sin secretos en el código.** Nunca una credencial en un archivo fuente.
7. **Sin SQL ni consultas por concatenación de texto.**

> Las reglas 4, 6 y 7 salen de problemas concretos observados en los sistemas de
> origen que analizamos: archivos de respaldo versionados, secretos embebidos en
> archivos de configuración, y consultas construidas concatenando entrada del
> usuario. No se repiten.

---

## Parte C — Secuencia detallada

### Fase 1 — Variantes (Agente A)

| # | Tarea | Historias | Verifica |
|---|---|---|---|
| 1.1 | Modelos `Color` y `Size` en la capa compartida | HU-VAR-01, 02 | VAR-COL-*, VAR-TAL-* |
| 1.2 | `ColorService` y `SizeService` con CRUD | HU-VAR-01, 02 | VAR-COL-*, VAR-TAL-* |
| 1.3 | Rutas de color/talla en `ProductFunction` | — | Contrato |
| 1.4 | `VariantService`: alta individual, SKU autogenerado | HU-VAR-03 | VAR-CRE-* |
| 1.5 | Generación masiva por matriz, idempotente | HU-VAR-04 | VAR-MAS-* |
| 1.6 | **Reemplazar el `501` de variantes por la implementación** | HU-VAR-03, 04 | Contrato |
| 1.7 | Inventario inicial automático por variante | HU-VAR-03 | VAR-CRE-09 |
| 1.8 | Interfaz: maestros de color y talla | HU-VAR-01, 02 | UX |
| 1.9 | Interfaz: matriz de variantes en el producto | HU-VAR-04 | UX-VAR-* |
| 1.10 | Interfaz: selector de variante en POS | HU-VAR-05 | VAR-POS-* |

**Cierre de fase:** todos los `VAR-*` P1 en verde y el POS vende una variante
descontando su stock.

### Fase 2 — Motor de bonificaciones (Agente B)

| # | Tarea | Historias | Verifica |
|---|---|---|---|
| 2.1 | `promotions_models.py`: 5 tablas | — | — |
| 2.2 | Tablas y rutas en la plantilla de infraestructura | — | Despliegue |
| 2.3 | **`RuleEvaluator`** — el corazón. Solo lógica pura, sin dependencias | HU-BON-01, 02 | BON-LEN-*, BON-EVA-* |
| 2.4 | `RewardCalculator`: descuento, obsequio, por cada | HU-BON-03, 04, 05 | BON-DES-*, BON-OBS-*, BON-PC-* |
| 2.5 | Prioridad y acumulabilidad | HU-BON-06 | BON-PRI-* |
| 2.6 | `LimitService` con incremento atómico | HU-BON-08 | BON-LIM-* |
| 2.7 | `RedemptionService` | HU-BON-09 | BON-RED-* |
| 2.8 | `PromotionService`: CRUD + validación al guardar | HU-BON-01 | BON-LEN-04 |
| 2.9 | **Endpoint de simulación (`dry_run` del mismo motor)** | HU-BON-07 | BON-SIM-* |
| 2.10 | `PromotionsFunction` con enrutamiento | — | Contrato |
| 2.11 | Caché en memoria con clave de versión | — | BON-EVA-12 |
| 2.12 | Interfaz: lista de bonificaciones | — | UX-LB-* |
| 2.13 | **Interfaz: constructor visual de reglas** | HU-BON-10 | UX-RB-* |
| 2.14 | Interfaz: panel de simulación | HU-BON-07 | UX-SIM-* |

**Orden dentro de la fase:** 2.3 primero y con su suite completa antes de seguir.
Todo lo demás depende de que el evaluador sea correcto.

**Cierre de fase:** `BON-SIM-08` en verde (simulación y venta real dan idéntico
resultado) y una promoción creada por la interfaz evalúa bien.

### Fase 3 — Bonificaciones en POS (Agente C)

| # | Tarea | Historias | Verifica |
|---|---|---|---|
| 3.1 | Llamada de evaluación desde el carrito, con anti-rebote | HU-POS-01 | POS-BON-01..04 |
| 3.2 | Obsequios en el carrito, no editables | HU-BON-04 | BON-OBS-02, 03 |
| 3.3 | Panel de bonificaciones aplicadas | HU-POS-02 | POS-PAN-* |
| 3.4 | Sugerencia de venta incremental | HU-POS-02 | POS-PAN-02 |
| 3.5 | **Degradación: el motor cae, la venta sigue** | HU-POS-01 | POS-BON-05 |
| 3.6 | Cierre transaccional con reevaluación en servidor | HU-POS-03 | POS-CIE-* |
| 3.7 | Descuento de stock de obsequios en la misma transacción | HU-POS-03 | POS-CIE-04 |
| 3.8 | Reflejo correcto en el comprobante SUNAT | RF-SUN-08 | BON-OBS-08 |
| 3.9 | Reversión de redenciones y contadores al anular | HU-BON-09 | BON-RED-03, BON-LIM-05 |

**Cierre de fase:** `E2E-01` a `E2E-05` y `E2E-08` en verde.

### Fase 4 — Producción (Agente D, en paralelo)

| # | Tarea | Historias | Verifica |
|---|---|---|---|
| 4.1 | `Supplier` + `SupplierFunction` | HU-PRO-01 | — |
| 4.2 | `production_models.py` | — | — |
| 4.3 | Catálogo de fases y rutas | HU-PRO-02 | — |
| 4.4 | Orden de producción con combos y correlativo atómico | HU-PRO-03 | PRO-ORD-* |
| 4.5 | Guía de traslado sobre la transferencia existente | HU-PRO-04 | PRO-GUI-* |
| 4.6 | **Despacho con conforme / caídos / incompletos** | HU-PRO-05 | PRO-DES-* |
| 4.7 | Conciliación sobre unidades conformes | HU-PRO-06 | PRO-CON-* |
| 4.8 | Interfaz: orden, guía y despacho | — | UX-DES-* |
| 4.9 | Interfaz: tablero de producción | HU-PRO-07 | PRO-TAB-*, UX-TAB-* |

### Fase 5 — Demo (Agente E)

| # | Tarea | Verifica |
|---|---|---|
| 5.1 | Seed idempotente de dos empresas con datos verosímiles | HU-DEM-01 |
| 5.2 | 5 promociones que cubran los tipos principales | HU-DEM-01/CA-6 |
| 5.3 | Órdenes en fases distintas para poblar el tablero | HU-DEM-01/CA-7 |
| 5.4 | Recorrido completo del guion de demo | E2E-01..08 |
| 5.5 | Verificar que ninguna ruta de la demo muestre `501` o pantalla vacía | — |
| 5.6 | Despliegue a ambiente de demo y prueba de emisión SUNAT real | E2E-03 |

---

## Parte D — Puntos de fallo conocidos

Registrados por adelantado para que ningún agente los descubra tarde.

| # | Riesgo | Señal temprana | Qué hacer |
|---|---|---|---|
| D.1 | El evaluador se vuelve un monolito | Un archivo pasa de 800 líneas | Extraer por tipo de operador, no por caso de promoción |
| D.2 | Simulación y ejecución divergen | Aparece un segundo método "…Simulacion" | Rechazar en revisión. Regla B.4 |
| D.3 | Obsequios en cascada infinita | El evaluador no termina | Los obsequios no reingresan a la evaluación (BON-OBS-07) |
| D.4 | Redondeo aplicado varias veces | Diferencias de céntimos | Un solo redondeo, al final (BON-DES-07) |
| D.5 | Fechas cortadas por UTC | Promoción vence 6 horas antes | Zona horaria de la empresa (BON-EVA-11) |
| D.6 | Carrera en contadores de límite | Se supera el tope con dos cajas | Escritura condicional atómica (BON-LIM-04) |
| D.7 | Aislamiento roto en un índice nuevo | Aparecen datos de otra empresa | Todo índice arranca por `enterpriseId` |
| D.8 | La evaluación bloquea el POS | Retraso al teclear | Anti-rebote + caché + degradación (POS-BON-05) |
| D.9 | Orden de tallas alfabético | Sale L, M, S | Ordenar siempre por `sortOrder` (VAR-TAL-01) |
| D.10 | El cliente decide el precio | Descuento aceptado del navegador | Recalcular en servidor (POS-CIE-01) |

---

## Parte E — Qué se entrega al final

| Entregable | Estado esperado |
|---|---|
| Variantes color × talla | Funcionando, sin `501` |
| Motor de bonificaciones | Funcionando con simulación |
| Constructor visual de reglas | Usable por alguien no técnico |
| Bonificaciones en POS | Aplicación automática + panel |
| Emisión SUNAT con bonificaciones | Boleta aceptada con descuentos correctos |
| Núcleo de producción | Orden → guía → despacho con merma |
| Datos de demo | Dos empresas pobladas |
| Suite de pruebas | Todos los P1 en verde |
| Documentación | Este repositorio, actualizado |

---

## Parte F — Qué queda fuera y se declara

Para que nadie lo prometa en una reunión:

- Guía de Remisión Electrónica (GRE / tipo 09)
- Letras, abonos, cobros y préstamos
- Caja con turno y arqueo
- Recetas / lista de materiales
- Kardex valorizado
- Hoja de corte, moldes, estampado, empaquetado, muestras
- Planillas, contabilidad, activos fijos — **fuera del producto, permanentemente**

Todo lo anterior tiene sus requisitos catalogados en
[`01-requisitos-funcionales.md`](01-requisitos-funcionales.md) como P2, listos
para estimar cuando el cliente los priorice.
