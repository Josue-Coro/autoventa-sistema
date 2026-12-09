# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

AutoVenta / "CARSYS" — an ASP.NET MVC 5 (.NET Framework 4.7.2, C#) vehicle dealership management system: inventory, sales, payments, expenses, advisors, commissions, reports and an audit log. UI text, entity/column names and messages are in Spanish; keep new code in Spanish to match.

## Build & run

Visual Studio 2022 solution (`AutoVenta.sln`), NuGet `packages.config` style (packages restored into `packages/`). No .NET CLI — use MSBuild.

```bash
msbuild AutoVenta.sln /p:Configuration=Debug
```

```bash
nuget restore AutoVenta.sln
```

Run by launching `CapaPresentacion` from Visual Studio (IIS Express). Default route lands on `Login/Login`.

There is **no test project and no linter** in this solution. Do not invent test commands.

## Database

SQL Server (`Data Source=...\SQLEXPRESS`, catalog `CARSYS`), connection string `cadena` in [CapaPresentacion/Web.config](CapaPresentacion/Web.config). Schema + stored procedures live in [BD CARSYS.sql](CapaPresentacion/BD%20SQL/BD%20CARSYS.sql) — this script is the source of truth for the data model and must be updated alongside any data-layer change.

Two schemas: `administracion` (usuario, rol, permiso, rolespermisos, asesor, tipo_vehiculo, bitacora) and `comercial` (vehiculo, marca, venta, detalle_venta, cliente, pago, tipo_pago, gasto, tipo_gasto, comision).

**All data access goes through stored procedures — never inline SQL.** Two SP conventions:

- `esquema.CRUD_<ENTIDAD>` — a single multi-operation proc dispatched by `@Operacion` (`SELECT` / `INSERT` / `UPDATE` / `DELETE`), with `@Mensaje VARCHAR(500) OUTPUT` and `@Resultado INT OUTPUT`. The C# side reads `@Resultado` (new id or 0/1) and surfaces `@Mensaje` verbatim to the user.
- Purpose-specific procs for transactions and reporting: `comercial.RegistrarVenta`, `RegistrarPago`, `RegistrarGastos`, `ObtenerResumenDashboard`, `Reporte*`, `administracion.sp_login`, `CONSULTAR_BITACORA`.

Write operations take `@IdUsuarioAuditoria` — the proc writes the `administracion.bitacora` audit row. Always pass the logged-in user's id from the session; never omit it.

## Architecture — 4 layers

Strict one-way dependency chain; do not shortcut it.

| Project | Role |
| --- | --- |
| `CapaEntidad` | POCO entities + report DTOs. No dependencies. Nested objects (`oMarca`, `oTipoVehiculo`, `oCliente`…) mirror the joined columns returned by the SPs. |
| `CapaDato` | `CD_<Entidad>` — ADO.NET only (`SqlConnection`/`SqlCommand`/`SqlDataReader`), one class per entity, calls the stored procs, maps readers to entities. `Conexion.cn` holds the connection string. |
| `CapaNegocio` | `CN_<Entidad>` — thin wrappers over `CD_*` that hold **all field validation** and return `out string Mensaje`. `CN_Recursos` does SHA256 hashing. |
| `CapaPresentacion` | ASP.NET MVC — controllers, Razor views, filters. Only ever talks to `CN_*`. |

Validation belongs in `CapaNegocio`, not in controllers and not in the data layer.

`CD_*` methods swallow exceptions (`catch { }` returning an empty list or `Mensaje = ex.Message`) rather than propagating — follow the existing pattern when adding methods so callers keep the `(bool/int resultado, string mensaje)` contract.

## Auth & permissions

- Forms authentication (`loginUrl = ~/Login/Login`). `LoginController.ValidarLogin` posts JSON, and on success stores `Session["Usuario"]` (a `Usuario_Activo` including `ListaPermisos`), plus `Session["NombreUsuario"]`, `["Email"]`, `["RolUsuario"]`, and calls `FormsAuthentication.SetAuthCookie`.
- `administracion.sp_login` returns **two result sets**: the user row, then that role's permission rows. `CD_Login` reads both via `dr.NextResult()`.
- Passwords are SHA256 uppercase-hex (`CN_Recursos.EncriptarSHA256`); hashing happens in `CN_Login`, the controller passes plaintext. (`ConvertirSha256` is the lowercase-hex variant — not used for login.)
- Controllers are `[Authorize]`; each view action additionally carries `[ValidarPermisos(NombrePermiso = "…")]` ([CapaPresentacion/Filtros/ValidarPermisosAttribute.cs](CapaPresentacion/Filtros/ValidarPermisosAttribute.cs)), which matches case-insensitively against `Session["Usuario"].ListaPermisos[].accion` and redirects to `Login/AccesoDenegado`, or to `Login/Login` if the session expired.
- Permission strings are data in `administracion.permiso` and must match the attribute exactly. Existing ones: `Gestionar Vehiculo`, `Gestionar Marcas`, `Gestionar Tipos de Vehiculo`, `Gestionar Cliente`, `Gestionar Usuarios`, `Gestionar Asesores`, `Gestionar Roles y Permisos`, `Gestionar Gasto`, `Gestionar Tipos de Gasto`, `Gestionar Pagos`, `Gestionar Tipos de Pago`, `Realizar Venta`, `Generar Comisiones`, `Visualizar Reportes`, `Visualizar Bitacora`, `Visualizar Ganancias por Vehiculo`, `Visualizar Ganancias por Ventas`.
- [_Layout.cshtml](CapaPresentacion/Views/Shared/_Layout.cshtml) reads the same `ListaPermisos` to show/hide sidebar entries — adding a permission-gated action means updating the layout too.

## Controller / view conventions

Each module is one controller + one view per entity, following a consistent AJAX-CRUD shape:

- A `[ValidarPermisos]`-decorated `ActionResult <Entidad>()` returning the page; dropdown sources passed via `ViewBag` as `List<SelectListItem>`.
- `JsonResult Listar<X>()` returning `Json(new { data = lista }, JsonRequestBehavior.AllowGet)` — consumed directly by DataTables' `ajax` option.
- `[HttpPost] JsonResult Guardar<X>(string objeto)` — the entity arrives as a JSON **string** and is deserialized with `new JavaScriptSerializer().Deserialize<T>(objeto)`; id `0` means insert, otherwise update.
- `[HttpPost] JsonResult Eliminar<X>(int id)`.
- All write actions return `Json(new { resultado, mensaje })` and pull `((Usuario_Activo)Session["Usuario"]).id_usuario` for auditing.

Views are Razor + Bootstrap 5 (SB Admin 2 theme), jQuery, DataTables and SweetAlert2, with all page JS inline in a `<script>` block at the bottom of the `.cshtml`. Note that views load DataTables/SweetAlert2/jsPDF from CDNs *in addition* to the local bundles registered in [BundleConfig.cs](CapaPresentacion/App_Start/BundleConfig.cs) — check what a view already loads before adding a script tag.

Vehicle images are stored **outside the web root** at the hard-coded `C:\imagenes\`, named `<id_vehiculo><ext>`; they are served through `VehiculoController.ObtenerImagen` (`[AllowAnonymous]`) with a `default.png` fallback from `~/Content/imagenes/`. The record is inserted first, then the file is saved using the generated id, then `comercial.sp_ActualizarRutaImagen` stores the filename.

## Migration docs

`docs/` holds reverse-engineered specs written for a planned rewrite to Next.js + TypeScript + PostgreSQL/Supabase — [REQUERIMIENTOS.md](docs/REQUERIMIENTOS.md) (functional requirements), [TRD.md](docs/TRD.md) (technical requirements) and [UI_UX.md](docs/UI_UX.md) (interface guide, replacing SB Admin 2/Bootstrap/jQuery with Tailwind + shadcn/ui). They describe the *target* stack, not this codebase — treat them as the spec for that migration, and keep editing the MVC 5 app here unless asked otherwise. They also document the domain in Spanish (Bolivia), with Boliviano (Bs.) as base currency.

## Notes

- `MySql.Data` is referenced and imported in a few files but unused — the app is SQL Server only.
- `CapaDato/Connected Services` contains generated boilerplate with sample `Customers`/`Contact` queries; it is not part of the application.
- `bin/` and `obj/` directories are checked into the working tree; ignore them when searching.
