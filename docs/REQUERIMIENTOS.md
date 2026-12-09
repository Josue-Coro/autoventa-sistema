# REQUERIMIENTOS.md — CARSYS / AutoVenta

**Sistema de gestión de concesionaria de vehículos**
Documento de requisitos funcionales — base para la migración de ASP.NET MVC 5 + SQL Server a **Next.js + TypeScript + PostgreSQL (Supabase)**.

| Campo | Valor |
| --- | --- |
| Producto | CARSYS (repositorio `AutoVenta`) |
| Versión del documento | 1.0 |
| Fecha | 2026-08-03 |
| Origen | Ingeniería inversa del sistema legado en producción (ASP.NET MVC 5, 4 capas, SQL Server) |
| Idioma del dominio | Español (Bolivia) |
| Moneda base | Boliviano (Bs.) — con conversión referencial a USD |

---

## 1. Contexto y alcance

CARSYS administra el ciclo completo de una concesionaria de vehículos usados/nuevos:

```
Compra del vehículo → Inventario → Gastos de acondicionamiento → Venta
        → Pagos del cliente → Comisión al asesor → Reportes de rentabilidad
```

Todo el sistema es **de uso interno** (backoffice). No existe portal público de clientes ni e-commerce. Los usuarios son empleados de la concesionaria con roles diferenciados.

### 1.1 Dentro del alcance

- Gestión de inventario de vehículos con imagen.
- Registro transaccional de ventas (multi-vehículo por venta).
- Registro de pagos parciales sobre una venta.
- Registro de gastos, asociables a un vehículo o a una venta.
- Generación y pago de comisiones a asesores.
- Reportes de ventas, ganancia por venta y rentabilidad por vehículo.
- Dashboard con KPIs operativos.
- Administración de usuarios, roles y permisos granulares.
- Bitácora de auditoría de todas las operaciones de escritura.

### 1.2 Fuera del alcance (esta versión)

- Facturación fiscal / integración con impuestos.
- Multi-sucursal o multi-empresa.
- Aplicación móvil nativa.
- Portal público de catálogo.
- Integración con pasarelas de pago.

### 1.3 Mejoras incorporadas en la migración

Estas no existen en el sistema legado y se agregan como parte del alcance nuevo:

| # | Mejora | Módulo |
| --- | --- | --- |
| M-01 | Tabla de **tipo de cambio** persistido (hoy es un input manual en el formulario de vehículo) | Configuración |
| M-02 | **Borrado lógico** (`activo`/`eliminado_en`) en catálogos y entidades maestras, en vez de DELETE físico | Transversal |
| M-03 | **Estado de pago de la venta** calculado (`Pendiente` / `Parcial` / `Pagado`) | Ventas / Pagos |
| M-04 | **Almacenamiento de imágenes en Supabase Storage** (hoy en `C:\imagenes\` fuera del webroot) | Vehículos |
| M-05 | Autenticación con **Supabase Auth** (hoy SHA256 sin salt en tabla propia) | Seguridad |
| M-06 | **Historial de estados del vehículo** para trazabilidad | Vehículos |
| M-07 | Bitácora con **entidad, id afectado y payload** (hoy solo texto libre) | Auditoría |
| M-08 | **Paginación y filtrado del lado del servidor** en todos los listados | Transversal |

---

## 2. Roles y permisos

### 2.1 Modelo

El control de acceso es **RBAC con permisos granulares**:

```
usuario → rol (1:1)   ·   rol → permisos (N:M vía roles_permisos)
```

Un usuario tiene exactamente **un** rol. El rol acumula permisos. En login se cargan los permisos del rol y se usan para:

1. Autorizar el acceso a cada página/acción (equivalente a `[ValidarPermisos]`).
2. Mostrar u ocultar entradas del menú lateral.

### 2.2 Catálogo de permisos

Los 17 permisos existentes se conservan **con el mismo nombre visible**, y se les asigna un `codigo` estable (slug) para usar en código:

| Código (nuevo) | Nombre visible (existente) | Habilita |
| --- | --- | --- |
| `vehiculos.gestionar` | Gestionar Vehiculo | ABM de vehículos e inventario |
| `marcas.gestionar` | Gestionar Marcas | ABM de marcas |
| `tipos_vehiculo.gestionar` | Gestionar Tipos de Vehiculo | ABM de tipos de vehículo |
| `clientes.gestionar` | Gestionar Cliente | ABM de clientes |
| `usuarios.gestionar` | Gestionar Usuarios | ABM de usuarios |
| `asesores.gestionar` | Gestionar Asesores | ABM de asesores |
| `roles.gestionar` | Gestionar Roles y Permisos | ABM de roles y asignación de permisos |
| `gastos.gestionar` | Gestionar Gasto | Registro/eliminación de gastos |
| `tipos_gasto.gestionar` | Gestionar Tipos de Gasto | ABM de tipos de gasto |
| `pagos.gestionar` | Gestionar Pagos | Consulta y registro de pagos |
| `tipos_pago.gestionar` | Gestionar Tipos de Pago | ABM de tipos de pago |
| `ventas.realizar` | Realizar Venta | Registro de ventas |
| `comisiones.generar` | Generar Comisiones | Consulta y pago de comisiones |
| `reportes.ver` | Visualizar Reportes | Reporte de ventas por rango |
| `bitacora.ver` | Visualizar Bitacora | Consulta de auditoría |
| `reportes.ganancia_vehiculo` | Visualizar Ganancias por Vehiculo | Reporte de rentabilidad por vehículo |
| `reportes.ganancia_venta` | Visualizar Ganancias por Ventas | Reporte de ganancia por venta |

> **RQ-PERM-01** — El nombre visible es dato editable; el `codigo` es inmutable y es el que valida el código de aplicación.
> **RQ-PERM-02** — Si el usuario no tiene el permiso, la ruta responde con la pantalla *Acceso Denegado* (403), no con un 404 ni con una redirección silenciosa.
> **RQ-PERM-03** — Si la sesión expiró, se redirige a login conservando la URL de retorno.

### 2.3 Roles sugeridos (semilla)

| Rol | Permisos |
| --- | --- |
| Administrador | Todos |
| Vendedor | `vehiculos.gestionar`, `clientes.gestionar`, `ventas.realizar`, `pagos.gestionar`, `gastos.gestionar`, `reportes.ver` |
| Contador | `pagos.gestionar`, `gastos.gestionar`, `comisiones.generar`, `reportes.*` |
| Consulta | `reportes.ver`, `reportes.ganancia_venta`, `reportes.ganancia_vehiculo` |

---

## 3. Módulos del sistema

### MOD-01 · Autenticación y sesión

| ID | Requisito |
| --- | --- |
| RQ-AUTH-01 | El usuario inicia sesión con **correo + contraseña**. |
| RQ-AUTH-02 | Solo puede ingresar si el **usuario está activo** *y* su **rol está activo**. |
| RQ-AUTH-03 | Al autenticarse se cargan: datos del usuario, nombre del rol y la lista de permisos del rol. |
| RQ-AUTH-04 | Mensaje de error genérico ante credenciales inválidas o usuario/rol inactivo (no revelar cuál falló). |
| RQ-AUTH-05 | Cierre de sesión que invalida la sesión del lado servidor. |
| RQ-AUTH-06 | Toda ruta salvo login y assets requiere sesión válida. |
| RQ-AUTH-07 | *(nuevo)* La contraseña se gestiona con Supabase Auth (bcrypt + salt). Se elimina el SHA256 sin salt del legado. |
| RQ-AUTH-08 | *(nuevo)* Recuperación de contraseña por correo. |

**Pantallas:** Login, Acceso Denegado.

---

### MOD-02 · Dashboard

Pantalla de inicio tras el login. Se alimenta de una consulta agregada única.

| ID | Requisito |
| --- | --- |
| RQ-DASH-01 | KPI **Stock disponible**: cantidad de vehículos en estado `En Venta`. |
| RQ-DASH-02 | KPI **Ventas del mes**: suma de `venta.total` del mes calendario en curso. |
| RQ-DASH-03 | KPI **Total de clientes** registrados. |
| RQ-DASH-04 | KPI **Comisiones pendientes**: suma de comisiones en estado `Pendiente`. |
| RQ-DASH-05 | Gráfico de **ingreso total por mes** (últimos 12 meses). |
| RQ-DASH-06 | Gráfico de **distribución del inventario por estado**. |
| RQ-DASH-07 | Los KPIs monetarios se muestran en Bs. con 2 decimales y separador de miles. |
| RQ-DASH-08 | *(nuevo)* Accesos rápidos a Nueva Venta / Nuevo Vehículo, filtrados por permiso. |

---

### MOD-03 · Vehículos (inventario)

| ID | Requisito |
| --- | --- |
| RQ-VEH-01 | Alta, edición, baja y listado de vehículos. |
| RQ-VEH-02 | Campos: modelo, año, placa, color, estado, fecha de ingreso, precio de compra, precio de venta, marca, tipo de vehículo, imagen. |
| RQ-VEH-03 | Estados válidos: `En Venta`, `Vendido`, `Reservado`, `En Mantenimiento`. |
| RQ-VEH-04 | La **placa es única** en el sistema. |
| RQ-VEH-05 | `precio_compra` > 0 y `precio_venta` > 0. |
| RQ-VEH-06 | `año` numérico, 4 dígitos, entre 1900 y el año en curso + 1. |
| RQ-VEH-07 | Marca y tipo de vehículo son obligatorios (selección de catálogo). |
| RQ-VEH-08 | `fecha_ingreso` se asigna automáticamente al registrar. |
| RQ-VEH-09 | Se registra el usuario que dio de alta el vehículo. |
| RQ-VEH-10 | Imagen opcional; si no se carga se muestra una imagen por defecto. |
| RQ-VEH-11 | Formatos de imagen aceptados: JPG, PNG, WEBP. Tamaño máx. 5 MB. |
| RQ-VEH-12 | No se puede eliminar un vehículo que participa en una venta. |
| RQ-VEH-13 | Desde el detalle del vehículo se consulta el **desglose de gastos** asociados. |
| RQ-VEH-14 | **Conversor de moneda** integrado al formulario: se ingresa un monto en USD y un tipo de cambio, y se aplica el resultado en Bs. a Precio Compra o Precio Venta. |
| RQ-VEH-15 | *(nuevo)* El tipo de cambio se precarga desde el valor vigente configurado, editable puntualmente. |
| RQ-VEH-16 | *(nuevo)* Al vender un vehículo, su estado pasa automáticamente a `Vendido`. |
| RQ-VEH-17 | *(nuevo)* Historial de cambios de estado consultable. |

**Filtros del listado:** texto libre (placa/modelo), marca, tipo, estado, rango de precio.

---

### MOD-04 · Catálogos maestros

Todos comparten el mismo comportamiento ABM simple.

| Catálogo | Campos | Reglas |
| --- | --- | --- |
| Marca | nombre | Nombre único, obligatorio. No se elimina si tiene vehículos. |
| Tipo de vehículo | descripción | Descripción única, máx. 20 caracteres. No se elimina si tiene vehículos. |
| Tipo de gasto | nombre | Nombre único. No se elimina si tiene gastos. |
| Tipo de pago | nombre | Nombre único (Efectivo, Transferencia, Cheque, QR…). No se elimina si tiene pagos. |

| ID | Requisito |
| --- | --- |
| RQ-CAT-01 | Cada catálogo tiene su propio permiso de gestión. |
| RQ-CAT-02 | *(nuevo)* La eliminación es **lógica**: el registro deja de ofrecerse en los selectores pero sigue resolviendo en los históricos. |

---

### MOD-05 · Clientes

| ID | Requisito |
| --- | --- |
| RQ-CLI-01 | ABM de clientes. |
| RQ-CLI-02 | Campos: nombre completo, CI/NIT, teléfono, dirección (opcional). |
| RQ-CLI-03 | CI/NIT único y obligatorio. |
| RQ-CLI-04 | Teléfono obligatorio, solo dígitos y símbolos telefónicos. |
| RQ-CLI-05 | No se elimina un cliente con ventas asociadas. |
| RQ-CLI-06 | Búsqueda por nombre o CI/NIT desde el flujo de venta, con alta rápida en modal. |

---

### MOD-06 · Asesores

| ID | Requisito |
| --- | --- |
| RQ-ASE-01 | ABM de asesores comerciales. |
| RQ-ASE-02 | Campos: nombre, apellidos, teléfono, CI, dirección. |
| RQ-ASE-03 | CI único y obligatorio. |
| RQ-ASE-04 | No se elimina un asesor con comisiones asociadas. |
| RQ-ASE-05 | El asesor es **entidad distinta del usuario**: no inicia sesión, solo recibe comisiones. |

---

### MOD-07 · Usuarios

| ID | Requisito |
| --- | --- |
| RQ-USU-01 | ABM de usuarios del sistema. |
| RQ-USU-02 | Campos: nombre, apellido, CI, correo, teléfono, estado, rol. |
| RQ-USU-03 | Correo único, formato válido; se usa como identificador de login. |
| RQ-USU-04 | El rol es obligatorio. |
| RQ-USU-05 | Alta: se envía invitación / contraseña temporal. La contraseña nunca se muestra ni se almacena en claro. |
| RQ-USU-06 | Edición: no se modifica la contraseña desde el ABM; se usa "restablecer contraseña". |
| RQ-USU-07 | Desactivar un usuario le impide iniciar sesión pero conserva su historial. |
| RQ-USU-08 | Un usuario no puede desactivarse ni eliminarse a sí mismo. |
| RQ-USU-09 | No se elimina un usuario con ventas, vehículos o bitácora asociados: se desactiva. |

---

### MOD-08 · Roles y permisos

| ID | Requisito |
| --- | --- |
| RQ-ROL-01 | ABM de roles (nombre, estado). |
| RQ-ROL-02 | Pantalla de asignación: se selecciona un rol y se marcan/desmarcan sus permisos. |
| RQ-ROL-03 | El guardado de permisos es **reemplazo total** del conjunto asignado al rol. |
| RQ-ROL-04 | Un rol inactivo impide el login de todos sus usuarios. |
| RQ-ROL-05 | No se elimina un rol con usuarios asignados. |
| RQ-ROL-06 | *(nuevo)* El rol Administrador no puede quedar sin el permiso `roles.gestionar` (protección anti-bloqueo). |
| RQ-ROL-07 | Los cambios de permisos aplican al usuario en su siguiente petición, sin requerir re-login. |

---

### MOD-09 · Ventas

Módulo transaccional principal.

| ID | Requisito |
| --- | --- |
| RQ-VTA-01 | El registro de venta es **una sola transacción atómica** que crea: la venta, su detalle, la comisión del asesor y el pago inicial. Si un paso falla, no se persiste nada. |
| RQ-VTA-02 | Una venta puede incluir **uno o varios vehículos**. |
| RQ-VTA-03 | Solo se ofrecen vehículos en estado `En Venta`. |
| RQ-VTA-04 | Cada línea del detalle guarda el **precio de venta pactado**, que puede diferir del precio de lista del vehículo. |
| RQ-VTA-05 | El **total** de la venta es la suma de los precios del detalle. |
| RQ-VTA-06 | Cliente obligatorio. |
| RQ-VTA-07 | Asesor obligatorio (para generar la comisión). |
| RQ-VTA-08 | Monto de comisión obligatorio, ≥ 0, y no mayor al total de la venta. |
| RQ-VTA-09 | Se registra el **usuario** que efectúa la venta. |
| RQ-VTA-10 | Se exige un **pago inicial**: tipo de pago obligatorio y monto > 0. |
| RQ-VTA-11 | El pago inicial no puede superar el total de la venta. |
| RQ-VTA-12 | Al confirmar: los vehículos vendidos pasan a `Vendido` y se crea la comisión en estado `Pendiente`. |
| RQ-VTA-13 | Campo de observaciones libre, opcional. |
| RQ-VTA-14 | Listado de ventas con: N°, fecha, cliente, CI/NIT, vehículos vendidos (concatenados), total, vendedor. |
| RQ-VTA-15 | *(nuevo)* La venta muestra su **estado de pago** derivado: `Pendiente`, `Parcial` o `Pagado`. |
| RQ-VTA-16 | *(nuevo)* Las ventas **no se eliminan**; se anulan con motivo, revirtiendo el estado de los vehículos y anulando la comisión. |
| RQ-VTA-17 | *(nuevo)* Comprobante de venta descargable en PDF. |

---

### MOD-10 · Pagos

| ID | Requisito |
| --- | --- |
| RQ-PAG-01 | Una venta admite **múltiples pagos** (cuotas). |
| RQ-PAG-02 | Campos del pago: venta, tipo de pago, monto, fecha, hora, descripción/referencia. |
| RQ-PAG-03 | Fecha y hora se registran automáticamente al momento del pago. |
| RQ-PAG-04 | Monto > 0. |
| RQ-PAG-05 | *(nuevo)* La suma de pagos de una venta **no puede exceder** el total de la venta. |
| RQ-PAG-06 | Al seleccionar una venta se muestra su resumen: cliente, total, vehículos, **pagado** y **saldo**. |
| RQ-PAG-07 | Listado global de pagos con filtro por venta, tipo de pago y rango de fechas. |
| RQ-PAG-08 | *(nuevo)* Al completarse el total, la venta pasa a estado de pago `Pagado`. |

---

### MOD-11 · Gastos

Dos flujos separados con la misma mecánica:

- **Gastos de vehículo** — costos de acondicionamiento (mecánica, pintura, trámites) que se imputan al vehículo y reducen su rentabilidad.
- **Gastos de venta** — costos asociados a una operación de venta concreta.

| ID | Requisito |
| --- | --- |
| RQ-GAS-01 | Se registran **varios gastos en un solo envío** (carga por lote), en una transacción. |
| RQ-GAS-02 | Cada gasto: descripción, monto, tipo de gasto, fecha. |
| RQ-GAS-03 | El gasto se asocia a **un vehículo o a una venta**, nunca a ambos ni a ninguno. |
| RQ-GAS-04 | Monto > 0 y descripción obligatoria. |
| RQ-GAS-05 | El formulario muestra el **total acumulado** del lote antes de confirmar. |
| RQ-GAS-06 | Listados separados de gastos por vehículo y gastos por venta. |
| RQ-GAS-07 | Eliminación individual de un gasto con confirmación. |
| RQ-GAS-08 | *(nuevo)* La fecha del gasto no puede ser anterior a la fecha de ingreso del vehículo. |

---

### MOD-12 · Comisiones

| ID | Requisito |
| --- | --- |
| RQ-COM-01 | La comisión se genera **automáticamente al registrar la venta**, en estado `Pendiente`. |
| RQ-COM-02 | Campos: monto, fecha de generación, fecha de pago, estado, observaciones, venta, asesor. |
| RQ-COM-03 | Estados: `Pendiente`, `Pagada`, `Anulada`. |
| RQ-COM-04 | Acción **Pagar comisión**: fija la fecha de pago y cambia el estado a `Pagada`. |
| RQ-COM-05 | Una comisión ya pagada no se vuelve a pagar. |
| RQ-COM-06 | Antes de pagar se muestra confirmación con monto y asesor. |
| RQ-COM-07 | Desde la comisión se consulta el detalle de la venta que la originó. |
| RQ-COM-08 | Listado con filtro por asesor, estado y rango de fechas, y totalizador de pendientes. |
| RQ-COM-09 | *(nuevo)* Anular una venta anula su comisión. |

---

### MOD-13 · Reportes

#### R-01 · Reporte de ventas por rango de fechas
Permiso `reportes.ver`.

| ID | Requisito |
| --- | --- |
| RQ-REP-01 | Entrada: fecha inicio y fecha fin. |
| RQ-REP-02 | Salida: N° venta, fecha, cliente, CI/NIT, vehículos vendidos, total, comisión, vendedor. |
| RQ-REP-03 | Totalizadores de importe y comisión al pie. |
| RQ-REP-04 | Exportación a PDF y Excel/CSV. |
| RQ-REP-05 | La fecha fin no puede ser anterior a la fecha inicio. |

#### R-02 · Ganancia por venta
Permiso `reportes.ganancia_venta`.

| ID | Requisito |
| --- | --- |
| RQ-REP-06 | Se selecciona una venta de un listado. |
| RQ-REP-07 | Muestra: ingreso total, cliente, vendedor, vehículos, comisión del asesor, gastos totales de los vehículos vendidos y **ganancia neta**. |
| RQ-REP-08 | Fórmula: `Ganancia Neta = Total Venta − Σ precio_compra de los vehículos − Σ gastos asociados − Comisión`. |
| RQ-REP-09 | Incluye el **desglose de gastos** (descripción, tipo, monto, vehículo). |
| RQ-REP-10 | Exportable a PDF. |

#### R-03 · Rentabilidad por vehículo
Permiso `reportes.ganancia_vehiculo`.

| ID | Requisito |
| --- | --- |
| RQ-REP-11 | Se selecciona un vehículo de un listado. |
| RQ-REP-12 | Muestra: placa, modelo, estado, precio de compra, precio de venta real, total de gastos y **ganancia neta exacta**. |
| RQ-REP-13 | Si el vehículo no se vendió, el precio de venta es nulo y se informa la inversión acumulada. |
| RQ-REP-14 | Muestra la venta asociada (N°, fecha, cliente) cuando existe. |
| RQ-REP-15 | Incluye el desglose de gastos del vehículo. |
| RQ-REP-16 | Exportable a PDF. |

---

### MOD-14 · Bitácora / Auditoría

| ID | Requisito |
| --- | --- |
| RQ-BIT-01 | Toda operación de **escritura** (alta, edición, baja, venta, pago, gasto, comisión) registra una entrada de bitácora. |
| RQ-BIT-02 | La entrada guarda: acción, fecha, hora y usuario responsable. |
| RQ-BIT-03 | La bitácora es **solo lectura**: no se edita ni se elimina desde la aplicación. |
| RQ-BIT-04 | Consulta filtrada por rango de fechas y usuario (o "todos los usuarios"). |
| RQ-BIT-05 | El registro de bitácora ocurre **dentro de la misma transacción** que la operación auditada. |
| RQ-BIT-06 | *(nuevo)* Se registran además: entidad afectada, id del registro y payload de cambios (JSON). |
| RQ-BIT-07 | *(nuevo)* Exportación del resultado filtrado a CSV. |

---

### MOD-15 · Configuración *(nuevo)*

| ID | Requisito |
| --- | --- |
| RQ-CFG-01 | Registro histórico de **tipos de cambio** USD → Bs. con fecha de vigencia. |
| RQ-CFG-02 | El sistema usa el tipo de cambio vigente a la fecha como valor por defecto en los conversores. |
| RQ-CFG-03 | Parámetros generales: nombre de la concesionaria, logo, moneda, porcentaje de comisión sugerido. |

---

## 4. Reglas de negocio transversales

| ID | Regla |
| --- | --- |
| RN-01 | Toda operación de escritura se ejecuta con el **id del usuario autenticado** y queda auditada. Ninguna escritura es anónima. |
| RN-02 | Los montos son **numéricos con 2 decimales** en Bs. Nunca se opera con punto flotante binario para dinero. |
| RN-03 | Las operaciones multi-tabla (venta, gastos por lote, pago de comisión) son **atómicas**. |
| RN-04 | Las validaciones de negocio viven en el servidor. La validación del cliente es solo asistencia de UX. |
| RN-05 | Un vehículo `Vendido` no puede volver a venderse. |
| RN-06 | Los mensajes de éxito y error se muestran al usuario en español, con lenguaje del dominio. |
| RN-07 | El borrado de entidades maestras es lógico; el histórico nunca pierde integridad referencial. |
| RN-08 | Las fechas se manejan en la zona horaria `America/La_Paz`. |

---

## 5. Requisitos no funcionales

| ID | Categoría | Requisito |
| --- | --- | --- |
| RNF-01 | Rendimiento | Los listados responden en < 1 s con 10.000 registros, usando paginación en servidor. |
| RNF-02 | Rendimiento | El dashboard carga en < 2 s. |
| RNF-03 | Seguridad | Autorización verificada en el servidor en **cada** petición; ocultar el menú no es control de acceso. |
| RNF-04 | Seguridad | Row Level Security activo en todas las tablas. |
| RNF-05 | Seguridad | Sin credenciales en el repositorio; toda configuración sensible por variables de entorno. |
| RNF-06 | Seguridad | Las imágenes se sirven por URL firmada o bucket público controlado, nunca desde ruta del sistema de archivos del servidor. |
| RNF-07 | Usabilidad | Interfaz responsive: usable en escritorio (principal) y tablet. |
| RNF-08 | Usabilidad | Toda acción destructiva pide confirmación explícita. |
| RNF-09 | Accesibilidad | Contraste AA, navegación por teclado, etiquetas asociadas a los controles. |
| RNF-10 | Mantenibilidad | TypeScript en modo estricto; tipos de base de datos generados, no escritos a mano. |
| RNF-11 | Trazabilidad | Bitácora inmutable con retención mínima de 5 años. |
| RNF-12 | Disponibilidad | Backups diarios automáticos de la base de datos. |
| RNF-13 | i18n | Todo el texto de interfaz en español (Bolivia); formato de fecha `dd/MM/yyyy`, decimal con coma en presentación. |
| RNF-14 | Navegadores | Últimas 2 versiones de Chrome, Edge y Firefox. |

---

## 6. Matriz módulo → permiso → ruta

| Módulo | Permiso | Ruta propuesta |
| --- | --- | --- |
| Dashboard | *(solo sesión)* | `/` |
| Vehículos | `vehiculos.gestionar` | `/vehiculos` |
| Marcas | `marcas.gestionar` | `/catalogos/marcas` |
| Tipos de vehículo | `tipos_vehiculo.gestionar` | `/catalogos/tipos-vehiculo` |
| Clientes | `clientes.gestionar` | `/clientes` |
| Asesores | `asesores.gestionar` | `/asesores` |
| Usuarios | `usuarios.gestionar` | `/admin/usuarios` |
| Roles y permisos | `roles.gestionar` | `/admin/roles` |
| Ventas | `ventas.realizar` | `/ventas`, `/ventas/nueva` |
| Pagos | `pagos.gestionar` | `/pagos` |
| Tipos de pago | `tipos_pago.gestionar` | `/catalogos/tipos-pago` |
| Gastos de vehículo | `gastos.gestionar` | `/gastos/vehiculo` |
| Gastos de venta | `gastos.gestionar` | `/gastos/venta` |
| Tipos de gasto | `tipos_gasto.gestionar` | `/catalogos/tipos-gasto` |
| Comisiones | `comisiones.generar` | `/comisiones` |
| Reporte de ventas | `reportes.ver` | `/reportes/ventas` |
| Ganancia por venta | `reportes.ganancia_venta` | `/reportes/ganancia-venta` |
| Rentabilidad por vehículo | `reportes.ganancia_vehiculo` | `/reportes/rentabilidad-vehiculo` |
| Bitácora | `bitacora.ver` | `/admin/bitacora` |
| Configuración | `roles.gestionar` | `/admin/configuracion` |

---

## 7. Criterios de aceptación de la migración

La migración se considera completa cuando:

1. Los 15 módulos anteriores están operativos con paridad funcional respecto del sistema legado.
2. Los datos históricos (vehículos, ventas, pagos, gastos, comisiones, clientes, bitácora) están migrados y cuadran contra SQL Server: mismo conteo de filas y mismos totales monetarios por mes.
3. Los 17 permisos existen y respetan el mismo comportamiento de bloqueo.
4. Los 3 reportes producen **cifras idénticas** a las del sistema legado para el mismo período.
5. Ninguna escritura ocurre sin su correspondiente registro de bitácora.
6. Ninguna ruta protegida es accesible sin el permiso correspondiente, verificado desde el servidor.
