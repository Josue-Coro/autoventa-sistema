# TRD.md — Documento de Requisitos Técnicos

**Proyecto:** CARSYS / AutoVenta — Migración a Next.js + TypeScript + PostgreSQL (Supabase)

| Campo | Valor |
| --- | --- |
| Versión | 1.0 |
| Fecha | 2026-08-03 |
| Sistema origen | ASP.NET MVC 5 · .NET Framework 4.7.2 · C# · SQL Server 2012 · arquitectura en 4 capas |
| Sistema destino | Next.js (App Router) · TypeScript · PostgreSQL sobre Supabase |
| Documentos relacionados | [REQUERIMIENTOS.md](REQUERIMIENTOS.md) · [UI_UX.md](UI_UX.md) · [BACKEND.md](BACKEND.md) |

---

## 1. Objetivo

Reescribir CARSYS sobre una plataforma web moderna, conservando **paridad funcional total** con el sistema legado y corrigiendo sus deudas técnicas estructurales, sin interrumpir la operación de la concesionaria.

### 1.1 Objetivos técnicos

| # | Objetivo | Métrica de éxito |
| --- | --- | --- |
| OT-1 | Eliminar la dependencia de Windows/IIS/SQL Server | Despliegue en Linux/serverless, sin licencias |
| OT-2 | Tipado extremo a extremo | `strict: true`, 0 usos de `any` en código de dominio |
| OT-3 | Seguridad real de datos | RLS activo en el 100 % de las tablas |
| OT-4 | Eliminar el almacenamiento local de imágenes | 0 dependencias de rutas del sistema de archivos |
| OT-5 | Autenticación robusta | bcrypt vía Supabase Auth; 0 hashes SHA256 sin salt |
| OT-6 | Rendimiento de listados | Paginación en servidor; < 1 s con 10.000 filas |
| OT-7 | Trazabilidad | 100 % de escrituras auditadas dentro de la transacción |

### 1.2 No objetivos

- Rediseñar el modelo de negocio de la concesionaria.
- Soporte multi-empresa o multi-moneda contable.
- Reescribir el sistema legado *y* mantenerlo evolucionando en paralelo por más de una ventana de corte.

---

## 2. Diagnóstico del sistema legado

Lo que se conserva conceptualmente y lo que se descarta.

### 2.1 Arquitectura actual

```
CapaPresentacion (ASP.NET MVC, Razor, jQuery, DataTables, SweetAlert2)
        │  solo consume ↓
CapaNegocio      CN_<Entidad>  → validaciones + out string Mensaje
        │  solo consume ↓
CapaDato         CD_<Entidad>  → ADO.NET puro, invoca stored procedures
        │  solo consume ↓
CapaEntidad      POCOs + DTOs de reporte (sin dependencias)
        ↓
SQL Server — esquemas `administracion` y `comercial`
             SPs `CRUD_<ENTIDAD>` (@Operacion) + SPs transaccionales/reporte
```

### 2.2 Fortalezas a preservar

| Fortaleza | Cómo se traduce |
| --- | --- |
| Separación estricta de capas | `app/` (UI) → `actions/` (casos de uso) → `services/` (dominio) → `db/` (acceso) |
| Toda la lógica transaccional en la base | Funciones PL/pgSQL (`SECURITY DEFINER`) equivalentes a los SPs |
| Auditoría obligatoria en cada escritura | Parámetro de usuario en cada función + tabla `bitacora` |
| Validación centralizada en una sola capa | Esquemas Zod compartidos entre cliente y servidor |
| Permisos granulares por acción | RBAC + RLS + guard de servidor por ruta |

### 2.3 Deudas técnicas a corregir

| # | Problema en el legado | Corrección |
| --- | --- | --- |
| D-01 | Cadena de conexión con usuario `sa` y contraseña **en el repositorio** (`Web.config`) | Variables de entorno; rotación de credenciales; `.env` fuera de git |
| D-02 | Contraseñas SHA256 **sin salt** en tabla propia | Supabase Auth (bcrypt + salt + políticas) |
| D-03 | `catch { }` silencioso en toda la capa de datos: los errores se pierden | Errores tipados propagados y registrados; sin swallow |
| D-04 | Imágenes en `C:\imagenes\` hardcodeado, servidas por un endpoint `[AllowAnonymous]` | Supabase Storage con políticas de acceso |
| D-05 | El SP script versionado solo contiene el DDL; **los stored procedures no están en el repositorio** | Migraciones SQL versionadas: la base es reproducible desde cero |
| D-06 | Listados devuelven la tabla completa y paginan en el cliente | Paginación, orden y filtro en servidor |
| D-07 | Filtrado de negocio en memoria con LINQ (p. ej. vehículos disponibles, búsqueda de venta por id) | Consultas SQL con índices |
| D-08 | JS de página embebido en cada `.cshtml`, duplicado entre vistas | Componentes React reutilizables |
| D-09 | Librerías cargadas por CDN *además* de los bundles locales | Un solo grafo de dependencias con npm |
| D-10 | Sin control de concurrencia ni restricciones de unicidad (placa, CI, correo) | Constraints `UNIQUE` + validación |
| D-11 | `DELETE` físico sobre catálogos referenciados | Borrado lógico |
| D-12 | Tipos monetarios `DECIMAL(30,3)` inconsistentes | `numeric(14,2)` uniforme |
| D-13 | Columnas con caracteres no ASCII (`año`, `contraseña`) | `anio`; la contraseña desaparece del esquema |
| D-14 | `MySql.Data` referenciado y sin uso; boilerplate de *Connected Services* | Base de código limpia |
| D-15 | Sin pruebas automatizadas de ningún tipo | Vitest (unitario) + Playwright (E2E) sobre flujos críticos |

---

## 3. Stack tecnológico

### 3.1 Decisiones

| Capa | Tecnología | Justificación |
| --- | --- | --- |
| Framework | **Next.js 15 (App Router)** | Server Components y Server Actions permiten mantener la lógica y la autorización en el servidor, tal como hoy lo hacen los controladores |
| Lenguaje | **TypeScript 5.x**, `strict: true` | Reemplaza la seguridad de tipos que hoy da C# |
| UI | **React 19** | Base de Next.js |
| Estilos | **Tailwind CSS 4** | Reemplaza SB Admin 2 / Bootstrap con utilidades tipadas |
| Componentes | **shadcn/ui** (Radix) | Diálogos, selects y tablas accesibles; equivale a los modales de Bootstrap |
| Tablas | **TanStack Table v8** | Reemplaza DataTables, con paginación en servidor |
| Formularios | **react-hook-form + Zod** | Reemplaza jQuery Validation |
| Validación | **Zod** | Un único esquema compartido cliente/servidor: reemplaza a `CN_*` |
| Datos servidor | **TanStack Query** (solo pantallas interactivas) | Cache y revalidación de listados |
| Gráficos | **Recharts** | Reemplaza Chart.js del dashboard |
| PDF | **@react-pdf/renderer** | Reemplaza jsPDF + autoTable, generando en servidor |
| Notificaciones | **sonner** + `AlertDialog` | Reemplaza SweetAlert2 |
| Base de datos | **PostgreSQL 15+ (Supabase)** | Reemplaza SQL Server |
| Acceso a datos | **`@supabase/supabase-js` + `@supabase/ssr`**, tipos generados | Respeta RLS con el JWT del usuario |
| Transacciones | **Funciones PL/pgSQL** invocadas por RPC | Equivalente directo de los stored procedures |
| Auth | **Supabase Auth** (email + contraseña) | Reemplaza Forms Authentication |
| Archivos | **Supabase Storage** | Reemplaza `C:\imagenes\` |
| Migraciones | **Supabase CLI** (SQL versionado) | La base pasa a ser reproducible y revisable |
| Pruebas | **Vitest** + **Playwright** | Inexistentes en el legado |
| Calidad | **ESLint + Prettier** | Inexistentes en el legado |
| Despliegue | **Vercel** (app) + **Supabase** (datos) | Sin servidores Windows |

### 3.2 Alternativas evaluadas y descartadas

| Alternativa | Por qué se descarta |
| --- | --- |
| Prisma / Drizzle como capa única | Trabajan con un rol fijo de Postgres; complica RLS. Se prefiere el cliente de Supabase, que propaga el JWT del usuario |
| API REST separada (NestJS) | Duplica capas sin beneficio: Server Actions ya cubren el rol de los controladores |
| Mantener SQL Server con EF Core | No elimina la dependencia de licencias ni de infraestructura Windows |
| Toda la lógica en TypeScript, sin funciones de BD | Se perdería la atomicidad que hoy garantizan los SPs en operaciones como la venta |

---

## 4. Arquitectura destino

### 4.1 Capas

La cadena de dependencias unidireccional del legado se conserva:

```
┌──────────────────────────────────────────────────────────────┐
│  app/**            Rutas, layouts, páginas (Server Components)│  ← CapaPresentacion
│  components/**     Componentes de UI                          │
├──────────────────────────────────────────────────────────────┤
│  actions/**        Server Actions: autorización + orquestación│  ← Controllers
├──────────────────────────────────────────────────────────────┤
│  services/**       Reglas de negocio, validación Zod          │  ← CapaNegocio (CN_*)
├──────────────────────────────────────────────────────────────┤
│  db/**             Consultas y RPC tipadas                    │  ← CapaDato  (CD_*)
│  types/database.ts Tipos generados desde el esquema           │  ← CapaEntidad
├──────────────────────────────────────────────────────────────┤
│  PostgreSQL: tablas · vistas · funciones · RLS · triggers    │
└──────────────────────────────────────────────────────────────┘
```

**Regla de dependencia:** una capa solo importa de la capa inmediatamente inferior. `app/` nunca importa de `db/`.

### 4.2 Estructura de carpetas

```
carsys/
├─ src/
│  ├─ app/
│  │  ├─ (auth)/
│  │  │  ├─ login/page.tsx
│  │  │  └─ acceso-denegado/page.tsx
│  │  ├─ (app)/                        # layout con sidebar; requiere sesión
│  │  │  ├─ layout.tsx
│  │  │  ├─ page.tsx                   # dashboard
│  │  │  ├─ vehiculos/
│  │  │  ├─ clientes/
│  │  │  ├─ asesores/
│  │  │  ├─ ventas/
│  │  │  ├─ pagos/
│  │  │  ├─ gastos/
│  │  │  ├─ comisiones/
│  │  │  ├─ catalogos/
│  │  │  ├─ reportes/
│  │  │  └─ admin/
│  │  └─ api/
│  │     └─ reportes/[tipo]/route.ts   # generación de PDF
│  ├─ actions/                          # 'use server'
│  ├─ services/
│  ├─ db/
│  │  ├─ client.ts  server.ts  admin.ts
│  │  └─ queries/
│  ├─ schemas/                          # Zod por entidad
│  ├─ components/
│  │  ├─ ui/                            # shadcn
│  │  ├─ data-table/
│  │  └─ <modulo>/
│  ├─ lib/
│  │  ├─ auth.ts  permisos.ts  formato.ts  errores.ts
│  ├─ types/database.ts                 # generado
│  └─ middleware.ts
├─ supabase/
│  ├─ migrations/
│  └─ seed.sql
├─ tests/
└─ docs/
```

### 4.3 Equivalencias con el legado

| Legado | Destino |
| --- | --- |
| `VehiculoController.Vehiculo()` | `app/(app)/vehiculos/page.tsx` (Server Component) |
| `JsonResult ListarVehiculos()` | `db/queries/vehiculos.ts → listarVehiculos()` |
| `[HttpPost] GuardarVehiculo(string objeto)` | `actions/vehiculos.ts → guardarVehiculo(formData)` |
| `[ValidarPermisos(NombrePermiso=…)]` | `requirePermiso('vehiculos.gestionar')` en layout/página + RLS |
| `CN_Vehiculo.Registrar(... out Mensaje)` | `services/vehiculos.ts` con esquema Zod + `Result<T>` |
| `CD_Vehiculo` + `comercial.CRUD_VEHICULO` | Consulta tipada de Supabase o RPC según el caso |
| `comercial.RegistrarVenta` | `rpc('registrar_venta', {...})` (PL/pgSQL transaccional) |
| `Session["Usuario"].ListaPermisos` | Sesión de Supabase + permisos cacheados por petición |
| `JavaScriptSerializer().Deserialize<T>` | `schema.parse(await request.json())` |
| `Json(new { resultado, mensaje })` | `ActionResult<T> = { ok: true, data } \| { ok: false, mensaje }` |
| DataTables + `ajax` | TanStack Table con `searchParams` en la URL |
| SweetAlert2 | `AlertDialog` de shadcn + `sonner` |

---

## 5. Contratos y convenciones

### 5.1 Resultado de una acción

Se conserva el contrato `(resultado, mensaje)` del legado, ahora tipado y discriminado:

```ts
// lib/errores.ts
export type ActionResult<T = void> =
  | { ok: true; data: T; mensaje?: string }
  | { ok: false; mensaje: string; campo?: string };
```

**Reglas**

- Las Server Actions **nunca lanzan** al cliente: devuelven `ActionResult`.
- El `mensaje` es texto en español apto para mostrar directamente al usuario.
- Los errores inesperados se registran con contexto en el servidor y devuelven un mensaje genérico.
- Prohibido el `catch {}` vacío del legado (D-03).

### 5.2 Server Action — plantilla obligatoria

Toda acción de escritura sigue estos cuatro pasos, en este orden:

```ts
'use server';

export async function guardarVehiculo(input: unknown): Promise<ActionResult<number>> {
  // 1. AUTORIZAR — equivale a [Authorize] + [ValidarPermisos]
  const sesion = await requirePermiso('vehiculos.gestionar');

  // 2. VALIDAR — equivale a CapaNegocio
  const parsed = vehiculoSchema.safeParse(input);
  if (!parsed.success) return { ok: false, mensaje: primerError(parsed.error) };

  // 3. EJECUTAR — equivale a CapaDato; audita con el usuario de sesión
  const res = await vehiculosService.guardar(parsed.data, sesion.usuarioId);

  // 4. REVALIDAR la cache de la ruta
  if (res.ok) revalidatePath('/vehiculos');
  return res;
}
```

> **La autorización jamás se delega al cliente.** Ocultar un botón no es control de acceso (RNF-03).

### 5.3 Convenciones de nombres

| Elemento | Convención | Ejemplo |
| --- | --- | --- |
| Tablas y columnas | `snake_case`, español, sin acentos | `detalle_venta`, `precio_compra`, `anio` |
| Funciones de BD | `snake_case`, verbo primero | `registrar_venta`, `pagar_comision` |
| Vistas | prefijo `v_` | `v_ventas_resumen` |
| Archivos TS | `kebab-case` | `registrar-venta.ts` |
| Componentes React | `PascalCase` | `TablaVehiculos` |
| Funciones y variables | `camelCase`, español | `listarVehiculos`, `montoTotal` |
| Tipos y esquemas | `PascalCase` / `<entidad>Schema` | `Vehiculo`, `vehiculoSchema` |
| Rutas | `kebab-case`, español | `/reportes/rentabilidad-vehiculo` |

El dominio se mantiene **en español**, igual que en el sistema legado.

### 5.4 Manejo de dinero

- En base de datos: `numeric(14,2)`.
- En TypeScript: `number` para lectura y presentación; los **cálculos monetarios se hacen en SQL**, nunca en el cliente.
- Presentación con `Intl.NumberFormat('es-BO', { style: 'currency', currency: 'BOB' })`.
- Prohibido acumular importes con `reduce` en el cliente para valores que se persisten.

### 5.5 Fechas

- En base: `date` para fechas de negocio, `timestamptz` para marcas de tiempo.
- Zona horaria de la aplicación: `America/La_Paz`.
- Presentación `dd/MM/yyyy`; entrada por selector de fecha, nunca texto libre.

---

## 6. Autenticación y autorización

### 6.1 Flujo

```
1. Login (correo + contraseña) → Supabase Auth
2. Se verifica en la base: usuario.estado = true  Y  rol.estado = true
   → si no, cierre inmediato de sesión y mensaje genérico
3. Se cargan los permisos del rol (una consulta) y se cachean por petición
4. middleware.ts refresca la sesión en cada navegación
5. Cada layout/página protegida llama a requirePermiso(<codigo>)
6. RLS aplica la misma regla dentro de la base
```

### 6.2 Doble barrera

La autorización se aplica **dos veces**, deliberadamente:

| Barrera | Dónde | Qué protege |
| --- | --- | --- |
| Aplicación | `requirePermiso()` en Server Components y Actions | Navegación y UX (403 legible) |
| Base de datos | Políticas RLS por tabla | Cualquier acceso, incluso si la app tiene un fallo |

### 6.3 Vínculo entre `auth.users` y `usuario`

La tabla de dominio `usuario` conserva sus datos de negocio (nombre, CI, teléfono, rol) y agrega `auth_user_id uuid` referenciando a `auth.users`. La contraseña **desaparece** del esquema de dominio.

### 6.4 Sesión

- Cookies HttpOnly gestionadas por `@supabase/ssr`.
- Expiración por inactividad: 8 horas; refresco automático.
- Cierre de sesión invalida el refresh token.

---

## 7. Rendimiento

| Área | Estrategia |
| --- | --- |
| Listados | Paginación, orden y filtro en servidor; el estado va en `searchParams` para que la URL sea compartible |
| Dashboard | Una sola función `obtener_resumen_dashboard()` que devuelve todos los agregados; cache de 60 s |
| Reportes | Funciones SQL con agregación; nunca se traen filas crudas al cliente para sumarlas |
| Índices | Sobre todas las FK y sobre las columnas de filtro habituales (ver [BACKEND.md](BACKEND.md) §6) |
| Imágenes | `next/image` + transformaciones de Supabase Storage; miniaturas en listados |
| Componentes | Server Components por defecto; `'use client'` solo cuando hay interactividad |
| Cache | `revalidatePath` tras cada mutación; sin cache en pantallas financieras |

**Presupuesto de rendimiento:** LCP < 2,5 s · TTFB < 600 ms · payload de listado < 200 KB.

---

## 8. Seguridad

| # | Control |
| --- | --- |
| S-01 | RLS habilitado en **todas** las tablas; sin política ⇒ sin acceso |
| S-02 | La `service_role key` solo se usa en el servidor y nunca se expone al navegador |
| S-03 | Variables de entorno fuera del repositorio; `.env.example` documenta las claves sin valores |
| S-04 | Rotación de la credencial `sa` de SQL Server expuesta en el legado (D-01), antes del corte |
| S-05 | Validación Zod sobre toda entrada del servidor; nada se confía del cliente |
| S-06 | Consultas parametrizadas siempre; sin concatenación de SQL |
| S-07 | Subida de imágenes con validación de tipo MIME y tamaño; nombre de archivo generado por el servidor |
| S-08 | Cabeceras de seguridad: CSP, `X-Frame-Options`, HSTS |
| S-09 | Protección CSRF nativa de Server Actions |
| S-10 | Los mensajes de error no revelan estructura interna ni SQL |
| S-11 | Bitácora inmutable: sin `UPDATE` ni `DELETE` concedidos a ningún rol de aplicación |
| S-12 | Rate limiting en el login |

---

## 9. Migración de datos

### 9.1 Estrategia

Migración **big-bang con ventana de corte**, no coexistencia. El sistema es de uso interno con horario acotado, lo que permite una ventana de fin de semana.

### 9.2 Fases

| Fase | Actividad | Entregable |
| --- | --- | --- |
| F0 | Congelar cambios funcionales en el legado | Rama de mantenimiento |
| F1 | Crear el esquema PostgreSQL (migraciones + RLS + funciones) | Base vacía reproducible |
| F2 | Extraer SQL Server → CSV por tabla | Volcados versionados |
| F3 | Transformar: renombres (`año`→`anio`), tipos monetarios, borrado de la columna de contraseña | Scripts de ETL |
| F4 | Cargar en orden de dependencias y **reajustar secuencias** | Base poblada |
| F5 | Conciliar: conteo por tabla y totales monetarios por mes contra el origen | Informe de conciliación |
| F6 | Alta de usuarios en Supabase Auth con contraseña temporal + correo de restablecimiento | Usuarios operativos |
| F7 | Migrar imágenes de `C:\imagenes\` a Storage y actualizar referencias | Bucket poblado |
| F8 | UAT con usuarios reales sobre datos migrados | Acta de aceptación |
| F9 | Corte: congelar el legado, delta final, apuntar a producción | Sistema en vivo |
| F10 | Legado en solo lectura durante 90 días como respaldo | Plan de rollback |

### 9.3 Orden de carga

```
rol → permiso → roles_permisos → usuario → asesor → cliente
→ marca → tipo_vehiculo → tipo_gasto → tipo_pago
→ vehiculo → venta → detalle_venta → pago → gasto → comision → bitacora
```

### 9.4 Reglas de transformación

| Origen | Destino | Regla |
| --- | --- | --- |
| `vehiculo.año` | `vehiculo.anio` | Renombre; validar 4 dígitos |
| `usuario.contraseña` | — | Se descarta; los usuarios restablecen su contraseña |
| `DECIMAL(30,3)` | `numeric(14,2)` | Redondeo a 2 decimales; conciliar diferencias por totales |
| `BIT` | `boolean` | Directo |
| `DATE` + `TIME` (bitácora, pago) | `timestamptz` | Combinación con zona `America/La_Paz` |
| `vehiculo.imagen` (nombre de archivo) | ruta de Storage | Subida + reescritura de la referencia |
| Sin `UNIQUE` en placa/CI/correo | Constraints nuevas | **Detectar y resolver duplicados antes de F4** |

> **Riesgo alto:** el esquema legado no tiene restricciones de unicidad. Es probable que existan placas, CI o correos duplicados. La detección debe hacerse en F2, no en F4.

### 9.5 Criterios de aceptación de la migración

1. Conteo de filas idéntico por tabla.
2. `SUM(total)` de ventas por mes idéntico entre origen y destino.
3. Los tres reportes producen las mismas cifras para el mismo período.
4. Todo vehículo con imagen en el legado tiene su imagen accesible en Storage.
5. Todos los usuarios activos pueden iniciar sesión tras restablecer contraseña.

---

## 10. Plan de implementación

| Sprint | Alcance | Depende de |
| --- | --- | --- |
| S1 | Andamiaje: Next.js, Tailwind, shadcn, ESLint, CI; proyecto Supabase; esquema base + RLS | — |
| S2 | Auth: login, sesión, middleware, `requirePermiso`, acceso denegado, layout con sidebar por permisos | S1 |
| S3 | Catálogos (marca, tipo de vehículo, tipo de gasto, tipo de pago) — establece el patrón CRUD reutilizable | S2 |
| S4 | Clientes, asesores, usuarios, roles y permisos | S3 |
| S5 | Vehículos: CRUD, imágenes en Storage, filtros, conversor de moneda | S3 |
| S6 | Ventas: flujo transaccional completo con comisión y pago inicial | S4, S5 |
| S7 | Pagos y estado de pago derivado de la venta | S6 |
| S8 | Gastos de vehículo y de venta (carga por lote) | S5, S6 |
| S9 | Comisiones: listado y pago | S6 |
| S10 | Reportes (3) + exportación PDF/CSV | S6, S8 |
| S11 | Dashboard y bitácora | S6 |
| S12 | Migración de datos, UAT, endurecimiento, corte | Todos |

**Ruta crítica:** S1 → S2 → S3 → S5 → S6 → S10 → S12.

---

## 11. Pruebas

| Nivel | Herramienta | Cobertura mínima |
| --- | --- | --- |
| Unitario | Vitest | Esquemas Zod y funciones de cálculo: 100 % de las reglas de negocio del §4 de REQUERIMIENTOS |
| Integración | Vitest + base de pruebas | Cada función PL/pgSQL: caso feliz, caso de error y **verificación de rollback** |
| E2E | Playwright | Login, venta completa, registro de pago, carga de gastos, pago de comisión, cada reporte |
| Seguridad | Playwright | Un usuario sin permiso recibe 403 en cada ruta protegida |
| Migración | SQL de conciliación | Los 5 criterios del §9.5 |

**Casos críticos obligatorios**

1. Venta con fallo en el pago ⇒ no se persiste **ninguna** fila (venta, detalle ni comisión).
2. Dos ventas simultáneas del mismo vehículo ⇒ solo una tiene éxito.
3. Pago que excede el saldo ⇒ rechazado.
4. Usuario sin `ventas.realizar` invocando la acción directamente ⇒ rechazado por RLS.
5. Toda escritura exitosa ⇒ exactamente una fila nueva de bitácora.

---

## 12. Observabilidad y operación

| Aspecto | Solución |
| --- | --- |
| Errores | Sentry (servidor y cliente), con el id de usuario como contexto |
| Logs | Logs estructurados de Vercel + logs de Postgres en Supabase |
| Métricas | Vercel Analytics; panel de rendimiento de consultas de Supabase |
| Backups | Diarios automáticos de Supabase, retención 30 días + volcado semanal externo |
| Alertas | Tasa de error > 1 %, latencia p95 > 2 s, fallo de backup |
| Entornos | `local` → `staging` → `production`, cada uno con su proyecto Supabase |
| CI/CD | GitHub Actions: lint + typecheck + pruebas → preview en Vercel → producción con aprobación |
| Migraciones | Aplicadas por CI mediante Supabase CLI; nunca a mano en producción |

---

## 13. Riesgos

| # | Riesgo | Impacto | Prob. | Mitigación |
| --- | --- | --- | --- | --- |
| R-01 | Duplicados de placa/CI/correo bloquean las nuevas constraints | Alto | Alta | Detectar y depurar en F2, con validación del negocio |
| R-02 | Los reportes migrados no cuadran con el legado | Alto | Media | Reproducir la fórmula exacta y conciliar por período en F5 |
| R-03 | Los stored procedures no están versionados: la lógica solo existe en la BD de producción | Alto | Alta | Extraer y documentar los SPs **antes** de S1 |
| R-04 | Pérdida de imágenes en la migración de `C:\imagenes\` | Medio | Media | Inventario previo, verificación de checksum, doble copia |
| R-05 | Resistencia al cambio de interfaz | Medio | Media | Conservar nomenclatura, flujo y disposición del legado (ver UI_UX.md) |
| R-06 | Curva de aprendizaje del equipo (C# → TypeScript) | Medio | Media | Sprint 3 como patrón de referencia documentado |
| R-07 | La credencial `sa` expuesta ya fue comprometida | Alto | Baja | Rotar credenciales y revisar la bitácora antes del corte |
| R-08 | Alcance creciente por mejoras durante la migración | Medio | Alta | Las mejoras M-01…M-08 están congeladas; el resto va a backlog post-corte |

---

## 14. Definición de terminado

Una funcionalidad se considera terminada cuando:

- [ ] Cumple sus requisitos de REQUERIMIENTOS.md.
- [ ] Autorización verificada en servidor **y** con política RLS.
- [ ] Validación con esquema Zod compartido.
- [ ] Toda escritura genera bitácora dentro de la transacción.
- [ ] Estados de carga, vacío y error implementados.
- [ ] Responsive y accesible por teclado.
- [ ] Prueba unitaria de sus reglas + E2E si es flujo crítico.
- [ ] Sin `any`, sin `catch` vacío, sin `console.log`.
- [ ] Textos en español, montos en Bs. con formato local.
- [ ] Revisión de código aprobada.
