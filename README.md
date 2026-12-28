# Veltika

<p align="center">
  <img src="saas/wwwroot/brand/logos/veltika-logo-horizontal.svg" alt="Veltika" width="260">
</p>

<p align="center">
  Sistema SaaS de gestión para comercios, desarrollado con ASP.NET Core MVC y arquitectura multiempresa.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Estado-Piloto-15558d" alt="Estado: Piloto">
  <img src="https://img.shields.io/badge/.NET-10%20LTS-512bd4" alt=".NET 10 LTS">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-MVC-512bd4" alt="ASP.NET Core MVC">
  <img src="https://img.shields.io/badge/Entity%20Framework-Core-6c3483" alt="Entity Framework Core">
  <img src="https://img.shields.io/badge/SQL%20Server-Database-cc2927" alt="SQL Server">
</p>

## Descripción

**Veltika** centraliza la operación cotidiana de pequeños comercios en una única plataforma: ventas, compras, inventario, caja, clientes, proveedores y reportes.

El producto utiliza una arquitectura **multiempresa**. Cada organización trabaja con sus propios usuarios y datos, con aislamiento por empresa y autorización basada en roles. Veltika se encuentra en una etapa de **validación y piloto**, con foco en consolidar la versión 1.0 a partir del uso real.

El proyecto nació como una iniciativa de aprendizaje y evolucionó hasta convertirse en un producto SaaS funcional, desplegado en ambientes separados de producción y QA.

## Propuesta de valor

- Reunir la información comercial y operativa en un solo lugar.
- Mantener trazabilidad de ventas, compras, stock y movimientos financieros.
- Ofrecer una experiencia consistente y accesible para tareas frecuentes.
- Facilitar la toma de decisiones mediante indicadores y reportes.
- Permitir que distintas empresas operen de forma aislada sobre la misma aplicación.

## Módulos actuales

- **Empresas y usuarios:** administración de empresas, usuarios, roles, estados y permisos.
- **Productos y categorías:** catálogo, precios, costos, imágenes, categorías e importación de productos.
- **Clientes y proveedores:** datos comerciales, estado, historial y búsqueda.
- **Ventas / POS:** búsqueda de productos y clientes, múltiples pagos, cobros y seguimiento de saldos.
- **Compras:** registro de compras, productos, proveedores, pagos y seguimiento de deuda.
- **Stock:** control de existencias, ajustes e historial de movimientos.
- **Caja:** cajas, medios de pago, turnos, movimientos, transferencias y regularizaciones.
- **Devoluciones y reintegros:** devoluciones de compras, reintegros de ventas y proveedores, con sus anulaciones.
- **Reportes:** análisis de ventas, stock, productos y clientes, con filtros y exportación cuando corresponde.
- **Dashboard:** resumen operativo, indicadores y evolución reciente del negocio.
- **Configuración de empresa:** identidad visual y preferencias propias de cada comercio.
- **Notificaciones:** avisos internos vinculados con eventos relevantes del sistema.

## Experiencia de uso

- Diseño responsive y consistente entre módulos.
- Buscadores dinámicos y filtros combinables.
- Tablas paginadas y ordenables.
- Formularios con validaciones y mensajes en español.
- Guías de ayuda contextuales.
- Conservación del contexto de navegación al volver de una operación.
- Interfaz alineada con la identidad visual de Veltika.

## Stack técnico

- .NET 10 LTS (`net10.0`)
- ASP.NET Core MVC 10
- Entity Framework Core 10
- ASP.NET Core Identity 10
- SQL Server
- LINQ
- Bootstrap 5
- Razor Views y View Components
- ClosedXML para generación de archivos Excel
- MailKit para correo electrónico
- SkiaSharp para procesamiento de imágenes

## Arquitectura

La aplicación mantiene el patrón MVC y separa las responsabilidades principales en:

```text
saas/
├── Controllers/       # Entrada HTTP, autorización y coordinación de operaciones
├── Services/          # Lógica compartida y servicios de aplicación
├── Models/            # Entidades del dominio
├── ViewModel/         # Modelos específicos para vistas y operaciones
├── Views/             # Interfaz Razor MVC
├── ViewComponents/    # Componentes visuales reutilizables
├── Data/              # DbContext, configuración y datos iniciales controlados
├── Migrations/        # Evolución versionada del esquema de base de datos
├── Configuracion/     # Configuración transversal de la aplicación
├── Helpers/           # Utilidades compartidas
├── Settings/          # Opciones tipadas de configuración
└── wwwroot/           # Estilos, scripts y recursos públicos
```

Entre las decisiones implementadas se encuentran:

- Entity Framework Core con migraciones y configuración Fluent API.
- Servicios reutilizables para operaciones compartidas entre módulos.
- ViewModels específicos para no exponer directamente las entidades en formularios complejos.
- Bajas lógicas y trazabilidad en los módulos donde corresponde.
- Componentes y estilos centralizados para mantener consistencia visual.

## Seguridad y aislamiento

- Autenticación y gestión de usuarios mediante ASP.NET Core Identity.
- Autorización basada en roles.
- Aislamiento de información por empresa.
- Validaciones de permisos y pertenencia del lado servidor.
- Validaciones de entrada mediante ViewModels, Data Annotations y reglas de negocio.
- Protección de cookies, bloqueo por intentos fallidos y limitación de solicitudes de autenticación.
- Encabezados de seguridad HTTP y HTTPS obligatorio fuera del ambiente de desarrollo.
- Configuración sensible mediante variables de entorno o User Secrets, sin valores reales en el repositorio.
- Inicialización controlada de roles, sin credenciales predeterminadas versionadas.

## Instalación local

### Requisitos

- [SDK de .NET 10 LTS](https://dotnet.microsoft.com/es-es/download/dotnet/10.0) y SQL Server o SQL Server Express.
- Para trabajar con Visual Studio, usar Visual Studio 2026. También se puede usar la CLI de .NET.

### Preparar la solución

Si ya tenés el repositorio, abrí PowerShell en la carpeta de `Sistema_Gestion.sln` y omití la clonación.

```powershell
git clone https://github.com/Mcardoso92/sistema_gestion.git
Set-Location sistema_gestion
```

Ejecutá los comandos desde la raíz. `dotnet tool restore` instala la versión local de `dotnet-ef` declarada en [dotnet-tools.json](dotnet-tools.json). No hace falta instalarla globalmente.

```powershell
dotnet --version
dotnet tool restore
dotnet ef --version
dotnet restore Sistema_Gestion.sln
dotnet build Sistema_Gestion.sln -c Release --no-restore
dotnet test Sistema_Gestion.sln -c Release --no-build
```

Las pruebas de persistencia de `saas.Tests` usan EF Core InMemory. Para verificar consultas y transacciones de SQL Server, hace falta probar también la aplicación con una base local.

### Base de desarrollo y ejecución

El perfil `https` usa `Development`. La configuración local apunta a `.\SQLEXPRESS` y `Saas_DB` con autenticación integrada de Windows. Revisá también User Secrets y las variables de entorno que puedan sobrescribir `ConnectionStrings:SaasDbContext`. Nunca uses una base de QA o producción para estos pasos.

Si necesitás otra instancia local, configurala con User Secrets desde la raíz. Sustituí el marcador por tu conexión de desarrollo y evitá incluir contraseñas en el historial de la terminal.

```powershell
dotnet user-secrets set "ConnectionStrings:SaasDbContext" "<conexion-local>" --project saas
```

1. Comprobá las migraciones registradas en la base local.

   ```powershell
   dotnet ef migrations list --project saas --startup-project saas --context SaasDbContext --configuration Release --no-build -- --environment Development
   ```

2. Solo para inicializar una base local nueva o aplicar migraciones pendientes revisadas, confirmá el destino y ejecutá el siguiente comando. Si la base está al día, omití este paso.

   ```powershell
   dotnet ef database update --project saas --startup-project saas --context SaasDbContext --configuration Release --no-build -- --environment Development
   ```

3. Iniciá Veltika y abrí [https://localhost:7215](https://localhost:7215).

   ```powershell
   dotnet run --project saas --configuration Release --no-build --launch-profile https
   ```

Al iniciar, la aplicación crea los roles faltantes. Las cuentas se registran mediante los flujos del sistema. El repositorio no incluye credenciales predeterminadas.

## Configuración sensible

Los valores reales de conexión, correo y demás secretos deben configurarse mediante:

- **User Secrets** durante el desarrollo local.
- **Variables de entorno** en QA y producción.

No deben incorporarse al repositorio cadenas de conexión reales, contraseñas, certificados, backups ni paquetes de despliegue. El `.gitignore` incluye protecciones para estos archivos.

## Capturas

Esta sección está preparada para incorporar capturas actuales del producto durante el piloto. Antes de publicar una imagen se deben utilizar datos ficticios y verificar que no aparezcan usuarios, comercios, correos, documentos ni información operativa real.

Capturas previstas:

- Dashboard general.
- Punto de venta.
- Control de stock.
- Gestión de caja.
- Reportes.

## Estado y roadmap

### Veltika 1.0

La etapa actual está enfocada en consolidación funcional, QA, estabilización, centralización de componentes y validación con usuarios reales.

### Programa Piloto 2026

El piloto permitirá validar los flujos principales, detectar oportunidades de mejora y priorizar el backlog con evidencia de uso.

### Próximas etapas

- Mejoras post-MVP registradas y priorizadas en el backlog del proyecto.
- Evolución continua de rendimiento, seguridad, experiencia de uso y operación.
- **Facturación** como próximo gran módulo previsto; todavía no forma parte de las funcionalidades implementadas.

## Autor

**Mariano Cardoso** · [GitHub](https://github.com/Mcardoso92)

---

Veltika es un producto en evolución. La documentación refleja el estado actual del sistema y se actualiza junto con sus funcionalidades.
