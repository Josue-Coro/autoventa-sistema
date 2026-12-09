# UI_UX.md — Guía de Interfaz y Experiencia de Usuario

**Proyecto:** CARSYS / AutoVenta — Next.js + TypeScript + Tailwind + shadcn/ui

| Campo | Valor |
| --- | --- |
| Versión | 1.0 |
| Fecha | 2026-08-03 |
| Reemplaza | SB Admin 2 · Bootstrap 5 · jQuery · DataTables · SweetAlert2 |
| Documentos relacionados | [REQUERIMIENTOS.md](REQUERIMIENTOS.md) · [TRD.md](TRD.md) · [BACKEND.md](BACKEND.md) |

---

## 1. Principios de diseño

| # | Principio | Qué significa en CARSYS |
| --- | --- | --- |
| P-1 | **Continuidad para el operador** | Los usuarios llevan años con el sistema actual. Se conservan nombres, agrupación del menú y secuencia de pasos. La estética cambia; el modelo mental no. |
| P-2 | **Densidad de datos** | Es un backoffice, no una landing. Prioriza filas visibles sobre espacio en blanco decorativo. |
| P-3 | **El dinero se lee sin esfuerzo** | Montos alineados a la derecha, tabulares, con moneda explícita. Nunca truncados. |
| P-4 | **Confirmar lo irreversible** | Eliminar, anular y pagar comisión siempre pasan por diálogo con el dato concreto en el texto. |
| P-5 | **Un error, un mensaje claro** | El mensaje dice qué pasó y qué hacer, en español y en lenguaje del negocio. |
| P-6 | **Sin callejones sin salida** | Toda tabla vacía, error o falta de permiso ofrece la siguiente acción posible. |
| P-7 | **El estado vive en la URL** | Filtros, página y orden son compartibles y sobreviven al refresco. |

---

## 2. Sistema visual

### 2.1 Paleta

Tomando como base el azul del sistema actual, con roles semánticos definidos:

| Token | Claro | Oscuro | Uso |
| --- | --- | --- | --- |
| `--fondo` | `#F7F8FA` | `#0E1116` | Fondo de la aplicación |
| `--superficie` | `#FFFFFF` | `#171B21` | Tarjetas, tablas, modales |
| `--borde` | `#E3E6EB` | `#2A2F37` | Divisiones, bordes de campo |
| `--texto` | `#111827` | `#E8EAED` | Texto principal |
| `--texto-suave` | `#6B7280` | `#9AA0A6` | Etiquetas, ayudas, metadatos |
| `--primario` | `#2A5CE0` | `#6E93FF` | Acción principal, enlaces, activo |
| `--exito` | `#128A4A` | `#3FBF7F` | Pagado, venta confirmada |
| `--advertencia` | `#B25E00` | `#E39A3C` | Pendiente, parcial, reservado |
| `--peligro` | `#C1372C` | `#F1786B` | Eliminar, anular, error |
| `--info` | `#0E7490` | `#3FB6CE` | Conversor de moneda, notas |

**Regla de uso del color:** el color nunca es el único portador de significado. Todo estado lleva además texto y, cuando aplica, un ícono.

### 2.2 Tipografía

| Rol | Fuente | Tamaño / Peso |
| --- | --- | --- |
| Interfaz | Inter (variable) | — |
| Título de página | Inter | 24 px / 600 |
| Título de sección o tarjeta | Inter | 16 px / 600 |
| Cuerpo | Inter | 14 px / 400 |
| Etiqueta de campo | Inter | 13 px / 500 |
| Ayuda y metadatos | Inter | 12 px / 400 |
| **Cifras y montos** | Inter con `font-variant-numeric: tabular-nums` | 14 px / 500 |
| KPI del dashboard | Inter | 30 px / 700, tabular |

Los números tabulares son obligatorios en toda columna monetaria: sin ellos las cifras no se alinean y la lectura de una tabla de ventas se vuelve lenta.

### 2.3 Espaciado, radios y sombras

- Escala de 4 px: `4 · 8 · 12 · 16 · 24 · 32 · 48`.
- Radios: `6 px` en controles, `10 px` en tarjetas, `12 px` en modales.
- Sombras discretas: una sola elevación para tarjetas, otra para popovers. Nada de sombras marcadas al estilo del tema actual.
- Ancho máximo de contenido: `1440 px`, centrado.

### 2.4 Iconografía

**Lucide**, tamaño 16 px en línea y 20 px en el menú. Mapeo estable por dominio:

| Dominio | Ícono |
| --- | --- |
| Dashboard | `layout-dashboard` |
| Vehículos | `car` |
| Ventas | `shopping-cart` |
| Clientes | `users` |
| Asesores | `user-check` |
| Pagos | `credit-card` |
| Gastos | `receipt` |
| Comisiones | `hand-coins` |
| Reportes | `bar-chart-3` |
| Catálogos | `tags` |
| Usuarios | `user-cog` |
| Roles y permisos | `shield-check` |
| Bitácora | `history` |
| Configuración | `settings` |

---

## 3. Estructura de la aplicación

### 3.1 Esqueleto

```
┌────────────┬──────────────────────────────────────────────────────┐
│            │  Barra superior: migas · buscador · usuario · salir   │
│  Sidebar   ├──────────────────────────────────────────────────────┤
│  240 px    │  Encabezado de página: título + acción principal      │
│  colapsa   ├──────────────────────────────────────────────────────┤
│  a 64 px   │  Filtros                                             │
│            ├──────────────────────────────────────────────────────┤
│            │  Contenido: tabla / formulario / reporte              │
└────────────┴──────────────────────────────────────────────────────┘
```

### 3.2 Menú lateral

Se conservan **los mismos cuatro grupos** del sistema actual. Cada entrada se muestra solo si el usuario tiene el permiso correspondiente; si un grupo entero queda vacío, el encabezado del grupo no se renderiza.

| Grupo | Entradas | Permiso |
| --- | --- | --- |
| — | Dashboard | *(sesión)* |
| **Gestión Comercial** | Clientes | `clientes.gestionar` |
| | Asesores | `asesores.gestionar` |
| | Vehículos | `vehiculos.gestionar` |
| | Ventas | `ventas.realizar` |
| | Pagos | `pagos.gestionar` |
| | Comisiones | `comisiones.generar` |
| | Gastos de Vehículo | `gastos.gestionar` |
| | Gastos de Venta | `gastos.gestionar` |
| **Catálogos** | Marcas | `marcas.gestionar` |
| | Tipos de Vehículo | `tipos_vehiculo.gestionar` |
| | Tipos de Pago | `tipos_pago.gestionar` |
| | Tipos de Gasto | `tipos_gasto.gestionar` |
| **Administración** | Usuarios | `usuarios.gestionar` |
| | Roles | `roles.gestionar` |
| | Permisos | `roles.gestionar` |
| | Bitácora | `bitacora.ver` |
| | Configuración | `roles.gestionar` |
| **Reportes** | Reporte de Ventas | `reportes.ver` |
| | Ganancia por Venta | `reportes.ganancia_venta` |
| | Rentabilidad por Vehículo | `reportes.ganancia_vehiculo` |

La entrada activa se marca con fondo tenue del primario y una barra de 3 px a la izquierda. El estado colapsado persiste en `localStorage`.

### 3.3 Barra superior

- **Migas de pan** — `Inicio / Ventas / Nueva venta`.
- **Buscador global** (`Ctrl+K`) — busca vehículos por placa, clientes por nombre o CI, y ventas por número.
- **Menú de usuario** — nombre, correo, rol y *Cerrar sesión*. El rol siempre visible: en un sistema con permisos granulares, el usuario necesita saber con qué rol opera.

### 3.4 Puntos de quiebre

| Rango | Comportamiento |
| --- | --- |
| ≥ 1280 px | Diseño completo, sidebar expandido — **caso de uso principal** |
| 1024–1279 px | Sidebar colapsado a íconos |
| 768–1023 px | Sidebar en cajón; tablas con desplazamiento horizontal y columnas clave fijas |
| < 768 px | Consulta y aprobaciones; el flujo de venta no está optimizado para móvil |

---

## 4. Patrones de interacción

### 4.1 Página de listado (patrón maestro)

Aplica a vehículos, clientes, asesores, ventas, pagos, gastos, comisiones, usuarios y catálogos.

```
Título de la entidad                                [+ Nuevo <Entidad>]
──────────────────────────────────────────────────────────────────────
[ Buscar…        ] [ Filtro ▾ ] [ Filtro ▾ ] [ Fechas ▾ ]  [Limpiar]
──────────────────────────────────────────────────────────────────────
│ Col A │ Col B │ Estado │        Monto │ Acciones │
│ …     │ …     │ ●Badge │     1.250,00 │  ⋯       │
──────────────────────────────────────────────────────────────────────
Mostrando 1–25 de 340            [Filas: 25 ▾]   ‹ 1 2 3 … 14 ›
```

**Reglas**

- Paginación en servidor; 25 filas por defecto (opciones 10 / 25 / 50 / 100).
- Búsqueda con *debounce* de 300 ms, reflejada en `?q=`.
- Filtros en `searchParams`; botón *Limpiar* visible solo si hay filtros activos.
- Ordenamiento por clic en cabecera, en `?orden=campo&dir=asc`.
- Columnas monetarias alineadas a la derecha, numéricas tabulares.
- Acciones por fila en un menú `⋯`: Ver · Editar · Eliminar. La eliminación siempre en rojo y al final, separada.
- Al recargar tras una mutación se conserva la posición de scroll y la página.

**Estados**

| Estado | Presentación |
| --- | --- |
| Cargando | Skeleton de filas (misma altura), nunca un spinner que salte |
| Vacío sin filtros | Ilustración + "Aún no hay vehículos registrados" + botón de alta |
| Vacío con filtros | "Ningún resultado para estos filtros" + botón *Limpiar filtros* |
| Error | Mensaje + botón *Reintentar*; el error técnico no se muestra al usuario |
| Sin permiso | No se llega a la página: la ruta responde *Acceso Denegado* |

### 4.2 Formularios

- **Diálogo modal** para entidades simples (catálogos, cliente, asesor, tipo de gasto).
- **Página completa** para entidades complejas (vehículo, venta, carga de gastos).
- Una columna en modales; dos columnas en páginas anchas.
- Campos obligatorios marcados con `*`; la validación se dispara al salir del campo y al enviar.
- El error se muestra **bajo el campo**, en rojo, con el mensaje que devuelve el esquema Zod — el mismo mensaje que valida el servidor.
- Botón de envío deshabilitado mientras se procesa, con texto "Guardando…".
- El foco entra al primer campo al abrir; `Esc` cierra; `Ctrl+Enter` envía.
- Cerrar con cambios sin guardar pide confirmación.

### 4.3 Confirmaciones

Reemplazan a SweetAlert2. El texto **siempre incluye el dato concreto**:

| Acción | Texto |
| --- | --- |
| Eliminar vehículo | ¿Eliminar el vehículo **ABC-123 · Toyota Corolla**? Esta acción no se puede deshacer. |
| Pagar comisión | ¿Registrar el pago de **Bs. 1.500,00** al asesor **Juan Pérez**? |
| Anular venta | ¿Anular la venta **N° 142**? Los vehículos volverán a *En Venta* y la comisión quedará anulada. |
| Eliminar gasto | ¿Eliminar el gasto **"Cambio de aceite" · Bs. 320,00**? |

El botón destructivo es rojo y **nunca** es el que recibe el foco por defecto.

### 4.4 Notificaciones

`sonner`, esquina inferior derecha, 4 s:

- **Éxito** — "Venta N° 142 registrada correctamente."
- **Error** — mensaje del servidor tal cual; permanece hasta que se cierra.
- Operaciones largas (PDF, exportación) muestran un toast de progreso que se resuelve solo.

### 4.5 Badges de estado

| Entidad | Estado | Color |
| --- | --- | --- |
| Vehículo | En Venta | Éxito |
| | Reservado | Advertencia |
| | Vendido | Neutro |
| | En Mantenimiento | Info |
| Venta (pago) | Pagado | Éxito |
| | Parcial | Advertencia |
| | Pendiente | Peligro suave |
| | Anulada | Neutro tachado |
| Comisión | Pendiente | Advertencia |
| | Pagada | Éxito |
| | Anulada | Neutro |
| Usuario / Rol | Activo · Inactivo | Éxito · Neutro |

---

## 5. Pantallas

### 5.1 Login

Panel centrado sobre fondo sobrio; sin ilustraciones cargadas.

- Logo y nombre "CARSYS".
- Campos: correo, contraseña (con botón mostrar/ocultar).
- Enlace *¿Olvidaste tu contraseña?*.
- Error genérico en banner sobre el formulario: "Correo o contraseña incorrectos, o el usuario no está habilitado."
- `Enter` envía. Foco inicial en el correo.

### 5.2 Acceso denegado

Pantalla clara, sin dramatismo: ícono de escudo, "No tienes permiso para acceder a esta sección", el nombre del permiso requerido, y dos botones: *Volver al inicio* y *Cerrar sesión*.

### 5.3 Dashboard

```
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ Stock        │ Ventas del   │ Clientes     │ Comisiones   │
│ disponible   │ mes          │ registrados  │ pendientes   │
│    18        │ Bs 245.300   │    120       │ Bs 12.400    │
└──────────────┴──────────────┴──────────────┴──────────────┘
┌───────────────────────────────┬──────────────────────────┐
│ Ingresos por mes (12 meses)   │ Inventario por estado    │
│ [barras]                      │ [dona]                   │
└───────────────────────────────┴──────────────────────────┘
┌───────────────────────────────┬──────────────────────────┐
│ Últimas ventas (5)            │ Accesos rápidos          │
└───────────────────────────────┴──────────────────────────┘
```

- Cada KPI: etiqueta, valor grande tabular, ícono, y comparación con el mes anterior cuando aplica.
- Los KPIs son enlaces a su listado filtrado (comisiones pendientes → `/comisiones?estado=Pendiente`).
- Los accesos rápidos respetan permisos.

### 5.4 Vehículos

**Listado** — columnas: miniatura, placa, modelo, marca, tipo, año, precio de venta, estado, acciones. Filtros: búsqueda, marca, tipo, estado, rango de precio. Alternancia tabla / cuadrícula de tarjetas con foto.

**Formulario (página completa, 3 columnas)**

| Columna 1 — Identificación | Columna 2 — Clasificación | Columna 3 — Precios |
| --- | --- | --- |
| Placa | Marca | **Conversor de moneda** |
| Modelo | Tipo de vehículo | Precio de compra (Bs.) |
| Año | Estado | Precio de venta (Bs.) |
| Color | Fecha de ingreso *(auto)* | Margen calculado *(solo lectura)* |
| Imagen | | |

**Conversor de moneda** — se conserva la funcionalidad reciente del sistema actual, mejorada:

```
┌─ Conversor USD → Bs. ───────────────┐
│ Tipo de cambio  [ 7,00 ]  vigente   │
│ USD  [        ]  ⇅  Bs [        ]   │
│ [Usar en Compra]  [Usar en Venta]   │
└─────────────────────────────────────┘
```

- El tipo de cambio se precarga del valor vigente configurado y es editable puntualmente.
- La conversión es bidireccional e instantánea.
- Aplicar rellena el campo destino y limpia la calculadora.
- **La conversión es una ayuda de captura: solo se persisten bolivianos.**

**Carga de imagen** — zona de arrastrar y soltar con vista previa, formatos y tamaño máximo indicados, y botón de quitar. Si no hay imagen se muestra el marcador por defecto.

**Detalle** — galería, ficha, badge de estado, **desglose de gastos** con total, y la venta asociada si existe.

### 5.5 Nueva venta

La pantalla más crítica. Asistente de tres pasos en una sola página, con resumen fijo a la derecha.

```
① Cliente          ② Vehículos          ③ Comisión y pago
────────────────────────────────────────┬──────────────────
                                        │  RESUMEN
[Buscar cliente por nombre o CI…]       │  Cliente: …
[+ Nuevo cliente]                       │  Vehículos: 2
                                        │  ──────────────
Vehículos disponibles                   │  Subtotal  85.000
[Buscar por placa o modelo…]            │  Comisión   2.000
┌────────────────────────────────────┐  │  ──────────────
│ ☑ ABC-123 Corolla   45.000 [edit] │  │  TOTAL     85.000
│ ☑ XYZ-987 Hilux     40.000 [edit] │  │  Pago      20.000
└────────────────────────────────────┘  │  Saldo     65.000
                                        │
Asesor  [ ▾ ]   Comisión [ 2.000 ]      │  [ Registrar venta ]
Pago inicial: Tipo [ ▾ ]  Monto [     ] │
Observaciones [                      ]  │
```

**Reglas de la pantalla**

- Solo aparecen vehículos `En Venta`.
- El precio de cada línea es editable y se precarga con el precio de lista; si difiere, se muestra la diferencia.
- El total se recalcula en vivo, pero **el total autoritativo lo calcula el servidor**.
- El botón *Registrar venta* permanece deshabilitado hasta que haya cliente, ≥ 1 vehículo, asesor, comisión válida, tipo de pago y monto > 0. Al lado, en texto pequeño, se indica qué falta.
- Confirmación previa con el resumen completo.
- Al confirmar: toast de éxito, redirección al detalle de la venta y opción de descargar el comprobante.
- Si el servidor rechaza, **no se pierde nada de lo capturado**.

### 5.6 Pagos

Listado global con filtros por venta, tipo de pago y rango de fechas.

Registrar pago (modal): se busca la venta y se muestra su tarjeta de resumen — cliente, total, **pagado**, **saldo**, barra de progreso. El campo de monto se precarga con el saldo y no lo puede exceder; botón *Pagar saldo completo*.

### 5.7 Gastos

Dos pantallas equivalentes (por vehículo y por venta) con el mismo patrón de **captura por lote**:

```
Destino:  [ Vehículo ABC-123 · Toyota Corolla     ▾ ]
──────────────────────────────────────────────────────
Descripción [           ] Tipo [ ▾ ] Monto [      ] [+ Agregar]
──────────────────────────────────────────────────────
│ Descripción      │ Tipo      │      Monto │ ✕ │
│ Cambio de aceite │ Mecánica  │     320,00 │ ✕ │
│ Pintura puerta   │ Carrocería│   1.150,00 │ ✕ │
──────────────────────────────────────────────────────
                       TOTAL DEL LOTE:  Bs 1.470,00
                       [Cancelar]  [Registrar 2 gastos]
```

- Las líneas se acumulan en el cliente y se envían en una sola transacción.
- El total se actualiza en cada cambio, en grande.
- Salir con líneas sin guardar pide confirmación.

### 5.8 Comisiones

Listado con filtros por asesor, estado y fechas, y una tira superior con totales: pendiente, pagado y total del período.

Fila: N° venta, asesor, monto, fecha de generación, fecha de pago, estado. Acción *Pagar* solo visible en estado `Pendiente`. Al expandir la fila se ve el detalle de la venta que originó la comisión.

### 5.9 Reportes

Estructura común: **parámetros → previsualización → exportar**.

- Los parámetros se validan antes de consultar (fecha fin ≥ fecha inicio).
- La previsualización es la misma tabla/ficha que se exporta: sin sorpresas al descargar.
- Botones *PDF* y *Excel/CSV* arriba a la derecha; el PDF se genera en el servidor.
- Encabezado del documento: logo, nombre de la concesionaria, título del reporte, período, usuario que lo generó y fecha de emisión.

**Ganancia por venta** — ficha con: ingreso total, costo de los vehículos, gastos, comisión y **ganancia neta** destacada (verde si positiva, roja si negativa), más el desglose de gastos en tabla.

**Rentabilidad por vehículo** — ficha similar; si el vehículo no se vendió, en lugar de ganancia se muestra "Inversión acumulada" con una nota explicativa.

### 5.10 Roles y permisos

Dos paneles: a la izquierda la lista de roles; a la derecha los permisos del rol seleccionado, **agrupados por módulo**, con casilla por permiso y un "seleccionar todo" por grupo.

- Los cambios no se aplican hasta pulsar *Guardar permisos*; una barra fija abajo indica "N cambios sin guardar".
- El permiso `roles.gestionar` del rol Administrador aparece deshabilitado, con la explicación de por qué.

### 5.11 Bitácora

Solo lectura. Filtros obligatorios de rango de fechas más selector de usuario (con opción "Todos los usuarios"). Columnas: fecha y hora, usuario, acción, entidad, id afectado. Al expandir la fila se muestra el payload de cambios formateado. Exportación a CSV.

---

## 6. Accesibilidad

| # | Requisito |
| --- | --- |
| A-1 | Contraste mínimo WCAG AA (4.5:1 en texto, 3:1 en elementos gráficos) |
| A-2 | Toda la aplicación operable por teclado; anillo de foco visible en todo control |
| A-3 | Los modales atrapan el foco y lo devuelven al elemento que los abrió |
| A-4 | Todo campo tiene `<label>` asociado; los errores se enlazan con `aria-describedby` |
| A-5 | Tablas con `<th scope>` y `<caption>` accesible |
| A-6 | Los toasts se anuncian en una región `aria-live="polite"` |
| A-7 | El estado nunca se comunica solo por color (texto + ícono siempre) |
| A-8 | Zoom al 200 % sin pérdida de contenido ni funcionalidad |
| A-9 | Se respeta `prefers-reduced-motion` |
| A-10 | Los íconos sin texto llevan `aria-label` |

---

## 7. Formatos y textos

### 7.1 Formatos

| Dato | Formato | Ejemplo |
| --- | --- | --- |
| Moneda | `Bs 1.250,00` — símbolo, punto de miles, coma decimal | `Bs 45.000,00` |
| Número | `es-BO` | `1.250` |
| Fecha | `dd/MM/yyyy` | `03/08/2026` |
| Fecha y hora | `dd/MM/yyyy HH:mm` | `03/08/2026 14:35` |
| Fecha relativa | Solo en bitácora y actividad reciente | `hace 2 horas` |
| Placa | Mayúsculas, monoespaciada | `ABC-123` |
| Porcentaje | 1 decimal | `12,5 %` |

### 7.2 Tono de los mensajes

Directo, en segunda persona, sin jerga técnica.

| Situación | ❌ Evitar | ✅ Usar |
| --- | --- | --- |
| Validación | "El campo modelo es inválido" | "Ingresa el modelo del vehículo" |
| Conflicto | "Violación de restricción única" | "Ya existe un vehículo con la placa ABC-123" |
| Error de servidor | "Error 500: NullReferenceException" | "No se pudo registrar la venta. Intenta nuevamente; si persiste, avisa al administrador." |
| Sin permiso | "403 Forbidden" | "No tienes permiso para registrar ventas" |
| Vacío | "Sin datos" | "Aún no hay vehículos registrados" |
| Éxito | "Operación exitosa" | "Venta N° 142 registrada correctamente" |

**Etiquetas de botones:** verbo + objeto — *Registrar venta*, *Guardar vehículo*, *Pagar comisión*. Nunca "Aceptar" ni "OK" a secas en acciones con consecuencia.

---

## 8. Rendimiento percibido

| Técnica | Aplicación |
| --- | --- |
| Skeletons | Tablas y KPIs, con la geometría final para evitar saltos de layout |
| Actualización optimista | Solo en acciones no financieras (marcar activo/inactivo) — **nunca** en ventas, pagos ni comisiones |
| Prefetch | Enlaces del menú y filas del listado al pasar el cursor |
| Debounce | 300 ms en búsquedas |
| Bloqueo de doble envío | Todo botón de envío se deshabilita durante la operación |
| Imágenes | `next/image`, miniaturas en listado, carga diferida y `blur` de marcador |
| Paginación | Siempre en servidor; nunca se traen 10.000 filas para paginar en el navegador |

---

## 9. Componentes reutilizables

| Componente | Responsabilidad |
| --- | --- |
| `<DataTable>` | Tabla con paginación/orden/filtro en servidor, estados vacío y de error |
| `<PageHeader>` | Título, migas y acción principal |
| `<FiltersBar>` | Filtros sincronizados con `searchParams` |
| `<EntityDialog>` | Modal de formulario con confirmación de cierre sin guardar |
| `<ConfirmDialog>` | Confirmación destructiva con dato concreto |
| `<Money>` | Renderiza un monto con formato y números tabulares |
| `<EstadoBadge>` | Badge de estado por entidad, con color e ícono |
| `<CurrencyConverter>` | Conversor USD → Bs. reutilizable |
| `<EmptyState>` | Vacío con acción sugerida |
| `<PermissionGate>` | Oculta UI por permiso — **solo cosmético**, nunca sustituye la verificación de servidor |
| `<KpiCard>` | Tarjeta de indicador con enlace al listado filtrado |
| `<ReportShell>` | Estructura común de reporte: parámetros, previsualización, exportación |

---

## 10. Lista de verificación por pantalla

Antes de dar una pantalla por terminada:

- [ ] Estados de carga, vacío, error y sin permiso implementados
- [ ] Filtros y paginación reflejados en la URL
- [ ] Montos con formato `es-BO` y números tabulares
- [ ] Acciones destructivas con confirmación que nombra el registro
- [ ] Formulario con validación Zod compartida con el servidor
- [ ] Navegable completamente por teclado, con foco visible
- [ ] Contraste AA verificado en tema claro y oscuro
- [ ] Sin salto de layout al cargar
- [ ] Textos en español, tono según §7.2
- [ ] La UI oculta por permiso está **además** protegida en el servidor
