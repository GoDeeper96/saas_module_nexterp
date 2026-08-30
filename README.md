# SaaS ERP — Manufactura + POS + Bonificaciones

Especificaciones, requisitos y arquitectura de una plataforma SaaS serverless
que integra **punto de venta**, **facturación electrónica SUNAT**, **motor de
bonificaciones configurable** y **núcleo de manufactura con producción
tercerizada**.

> **Este repositorio contiene documentación, no código.** Es la especificación
> que gobierna la implementación. El código vive en el repositorio de la
> plataforma base.

---

## Por dónde empezar

| Si eres… | Lee primero |
|---|---|
| Comercial / dirección | [`00-pitch.md`](docs/00-pitch.md) |
| Producto / analista | [`01-requisitos-funcionales.md`](docs/01-requisitos-funcionales.md) |
| Desarrollador o agente | [`02-epicas-y-criterios-de-aceptacion.md`](docs/02-epicas-y-criterios-de-aceptacion.md) |
| Arquitecto | [`03-arquitectura.md`](docs/03-arquitectura.md) |
| Diseño | [`04-especificacion-ux.md`](docs/04-especificacion-ux.md) |
| QA | [`05-casos-de-prueba.md`](docs/05-casos-de-prueba.md) |

## Índice

| Documento | Contenido |
|---|---|
| [00 — Pitch](docs/00-pitch.md) | Posicionamiento, gancho comercial, guion de demo, y qué **no** prometemos |
| [01 — Requisitos funcionales](docs/01-requisitos-funcionales.md) | 89 requisitos con origen y estado verificado |
| [02 — Épicas y criterios de aceptación](docs/02-epicas-y-criterios-de-aceptacion.md) | 26 historias con CA verificables. **Gobierna la implementación** |
| [03 — Arquitectura](docs/03-arquitectura.md) | AWS, módulos, flujo de venta→SUNAT, flujo de producción, modelo de datos |
| [04 — Especificación de interfaz](docs/04-especificacion-ux.md) | Pantallas nuevas con criterios de aceptación |
| [05 — Casos de prueba](docs/05-casos-de-prueba.md) | Suite completa por nivel y prioridad |
| [06 — Plan de implementación](docs/06-plan-de-implementacion.md) | Reparto entre agentes, secuencia y puntos de fallo conocidos |
| [Glosario](docs/glosario.md) | Vocabulario normativo del dominio |
| [Registro de decisiones](docs/decision-log.md) | El *por qué* detrás de la arquitectura |

---

## El producto en una línea

> Un ERP que ya habla el idioma de una confeccionista, con el punto de venta y
> las promociones que hoy no tiene, sobre una plataforma que se adapta rápido
> porque es multi-empresa de verdad.

## Alcance

**Listo y desplegado:** POS, facturación electrónica (Factura, Boleta, NC, ND),
inventario multi-almacén, clientes, productos, usuarios con roles y permisos,
multi-empresa, CI/CD en tres ambientes.

**Se construye aquí:** variantes color × talla, motor de bonificaciones con
simulación, bonificaciones en el POS, núcleo de producción (orden → fases →
guía → despacho con merma → conciliación), proveedores.

**Roadmap declarado, no prometido:** guía de remisión electrónica, cuentas por
cobrar (letras/abonos/cobros), caja con arqueo, recetas/BOM, kardex valorizado.

**Fuera del producto, permanentemente:** planillas, contabilidad, activos fijos.

---

## Cómo se trabaja aquí

```
spec aprobada  →  pruebas escritas contra la spec  →  las pruebas guían el código
```

Nada se implementa contra comportamiento asumido en silencio. Una historia está
terminada cuando sus criterios de aceptación pasan de forma verificable — no
cuando parece que funciona.

### Reglas no negociables

1. Un solo camino de código para evaluar y simular (bandera `dry_run`).
2. Aislamiento por empresa en toda entidad e índice.
3. Nada se borra: todo se anula lógicamente.
4. El servidor calcula el precio; el navegador solo muestra una vista previa.
5. Un fallo del motor de promociones nunca impide vender.
6. Sin secretos en el código. Sin consultas por concatenación de texto.
7. Sin archivos de respaldo versionados.

## Convenciones de código

- **Spanglish:** identificadores en inglés, texto de usuario en español.
- Backend serverless en Python, una función por dominio, capas handler → servicio → modelo.
- Frontend en React con la librería de componentes ya adoptada; sin CSS utilitario.
- Estado global con la librería de estado del proyecto; nunca contexto de React para estado de aplicación.

---

## Estado

| | |
|---|---|
| Documentación | ✅ Completa |
| Implementación | ⏳ Pendiente — ver [plan](docs/06-plan-de-implementacion.md) |
