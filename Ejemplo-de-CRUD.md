Para este CRUD estaremos usando clean architecture, usando las DDD (Domain-Drive Desing), primero empezaremos por la capa de Domain que no depende de nadie.

# Capa Domain

```CSharp
// Entities/Producto.cs
// ------------------------------------------------------------------
// PROPÓSITO: Representa el concepto de negocio "Producto" y protege sus reglas.
// Es el corazón de la aplicación: no depende de EF, de HTTP ni de ninguna otra capa.
// ------------------------------------------------------------------
namespace CleanCrud.Domain.Entities;

public class Producto
{
    // Los setters son privados: nadie fuera de la entidad puede modificar
    // el estado directamente. Así se evita que quede en un estado inválido.
    public int Id { get; private set; }                   // Lo asigna la BD al insertar
    public string Nombre { get; private set; } = default!;
    public decimal Precio { get; private set; }

    // Constructor vacío privado: EF Core lo necesita para reconstruir
    // la entidad al leer de la BD. El resto del código no puede usarlo.
    private Producto() { }

    // Constructor público: es la ÚNICA forma de crear un producto desde el código,
    // y obliga a pasar por las validaciones de Actualizar().
    public Producto(string nombre, decimal precio) => Actualizar(nombre, precio);

    // Método de dominio: concentra las reglas de negocio en un solo lugar.
    // Si mañana cambia una regla (ej. precio máximo), solo se toca aquí.
    public void Actualizar(string nombre, decimal precio)
    {
        // Regla: todo producto debe tener nombre
        if (string.IsNullOrWhiteSpace(nombre)) throw new ArgumentException("Nombre requerido");
        // Regla: el precio no puede ser negativo
        if (precio < 0) throw new ArgumentException("Precio inválido");

        Nombre = nombre;
        Precio = precio;
    }
}
```

```CSharp
// Interfaces/IProductoRepository.cs
// ------------------------------------------------------------------
// PROPÓSITO: Contrato que define QUÉ operaciones de persistencia necesita el negocio,
// sin decir CÓMO se hacen. Esto es la "inversión de dependencias":
// Domain define la interfaz e Infrastructure la implementa (flecha Domain <- Infrastructure).
// ------------------------------------------------------------------
namespace CleanCrud.Domain.Interfaces;

public interface IProductoRepository
{
    Task<IEnumerable<Producto>> GetAllAsync();   // Obtener todos los productos
    Task<Producto?> GetByIdAsync(int id);        // Buscar uno por Id (null si no existe)
    Task AddAsync(Producto producto);            // Insertar uno nuevo
    Task UpdateAsync(Producto producto);         // Guardar cambios de uno existente
    Task DeleteAsync(Producto producto);         // Eliminar
}
```

# Capa Application

```CSharp
// DTOs/ProductoDto.cs
// ------------------------------------------------------------------
// PROPÓSITO: Objetos de transferencia de datos (DTO). Son lo que entra y sale
// de la aplicación hacia el exterior (API). Así NUNCA se expone la entidad
// de dominio directamente y puedes cambiar una sin romper la otra.
// Se usan "record" porque son inmutables y solo transportan datos.
// ------------------------------------------------------------------

// Respuesta: lo que el cliente recibe al consultar un producto
public record ProductoDto(int Id, string Nombre, decimal Precio);

// Petición: lo que el cliente envía para crear o actualizar.
// No incluye Id porque el cliente no debe decidirlo.
public record CrearProductoDto(string Nombre, decimal Precio);
```

```CSharp
// Interfaces/IProductoService.cs
// ------------------------------------------------------------------
// PROPÓSITO: Contrato de los casos de uso disponibles para Producto.
// La API depende de esta interfaz, no de la clase concreta, lo que facilita
// las pruebas unitarias (se puede simular con un mock).
// ------------------------------------------------------------------
public interface IProductoService
{
    Task<IEnumerable<ProductoDto>> ObtenerTodosAsync();          // Caso de uso: listar
    Task<ProductoDto?> ObtenerPorIdAsync(int id);                // Caso de uso: consultar uno
    Task<ProductoDto> CrearAsync(CrearProductoDto dto);          // Caso de uso: crear
    Task<bool> ActualizarAsync(int id, CrearProductoDto dto);    // Caso de uso: editar (false = no existe)
    Task<bool> EliminarAsync(int id);                            // Caso de uso: borrar (false = no existe)
}
```

```CSharp
// Services/ProductoService.cs
// ------------------------------------------------------------------
// PROPÓSITO: Implementa los casos de uso. Orquesta el flujo:
// recibe DTOs -> usa entidades de Domain -> persiste con el repositorio -> devuelve DTOs.
// Solo conoce la INTERFAZ IProductoRepository, no sabe que existe EF Core ni SQL Server.
// ------------------------------------------------------------------

// Constructor primario (C# 12): el repositorio llega por inyección de dependencias.
public class ProductoService(IProductoRepository repo) : IProductoService
{
    // LISTAR: obtiene las entidades y las convierte a DTO
    public async Task<IEnumerable<ProductoDto>> ObtenerTodosAsync() =>
        (await repo.GetAllAsync()).Select(Map);

    // CONSULTAR: si encuentra el producto lo mapea a DTO, si no devuelve null
    public async Task<ProductoDto?> ObtenerPorIdAsync(int id) =>
        await repo.GetByIdAsync(id) is { } p ? Map(p) : null;

    // CREAR
    public async Task<ProductoDto> CrearAsync(CrearProductoDto dto)
    {
        // Se crea la entidad con su constructor: aquí se aplican las reglas de negocio
        var p = new Producto(dto.Nombre, dto.Precio);
        await repo.AddAsync(p);   // Se persiste; después de esto p.Id ya tiene valor
        return Map(p);            // Se devuelve el DTO con el Id generado
    }

    // ACTUALIZAR
    public async Task<bool> ActualizarAsync(int id, CrearProductoDto dto)
    {
        var p = await repo.GetByIdAsync(id);
        if (p is null) return false;            // No existe: la API responderá 404

        p.Actualizar(dto.Nombre, dto.Precio);   // La entidad valida y aplica el cambio
        await repo.UpdateAsync(p);              // Se guardan los cambios
        return true;
    }

    // ELIMINAR
    public async Task<bool> EliminarAsync(int id)
    {
        var p = await repo.GetByIdAsync(id);
        if (p is null) return false;   // No existe: la API responderá 404

        await repo.DeleteAsync(p);
        return true;
    }

    // Conversión Entidad -> DTO en un solo lugar.
    // En proyectos grandes se puede sustituir por AutoMapper o Mapster.
    private static ProductoDto Map(Producto p) => new(p.Id, p.Nombre, p.Precio);
}
```

# Infraestructure

```CSharp
// Persistence/AppDbContext.cs
// ------------------------------------------------------------------
// PROPÓSITO: Contexto de EF Core. Es el puente entre las entidades de Domain
// y las tablas de la base de datos. Solo existe en Infrastructure.
// ------------------------------------------------------------------
public class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    // Representa la tabla "Productos". Expresión de solo lectura que usa Set<T>().
    public DbSet<Producto> Productos => Set<Producto>();

    // Configuración del mapeo con Fluent API.
    // Se hace aquí y NO con atributos [Key], [MaxLength] en la entidad,
    // para que Domain no dependa de EF Core.
    protected override void OnModelCreating(ModelBuilder b) =>
        b.Entity<Producto>(e =>
        {
            e.HasKey(x => x.Id);                                       // Llave primaria
            e.Property(x => x.Nombre).HasMaxLength(150).IsRequired();  // NVARCHAR(150) NOT NULL
            e.Property(x => x.Precio).HasPrecision(18, 2);             // DECIMAL(18,2) para dinero
        });
}
```

```CSharp
// Repositories/ProductoRepository.cs
// ------------------------------------------------------------------
// PROPÓSITO: Implementación CONCRETA del contrato IProductoRepository de Domain.
// Aquí está el "cómo": usa EF Core para leer y escribir en la BD.
// Si cambias de motor de BD, solo reemplazas esta clase.
// ------------------------------------------------------------------
public class ProductoRepository(AppDbContext db) : IProductoRepository
{
    // AsNoTracking: EF no rastrea cambios porque solo se van a leer.
    // Es más rápido y consume menos memoria en consultas.
    public async Task<IEnumerable<Producto>> GetAllAsync() =>
        await db.Productos.AsNoTracking().ToListAsync();

    // FindAsync busca por llave primaria (primero en memoria, luego en BD).
    // Aquí SÍ se rastrea la entidad, porque normalmente se va a modificar o borrar después.
    public Task<Producto?> GetByIdAsync(int id) => db.Productos.FindAsync(id).AsTask();

    // Add marca la entidad como nueva; SaveChangesAsync ejecuta el INSERT
    public async Task AddAsync(Producto p) { db.Productos.Add(p); await db.SaveChangesAsync(); }

    // Update marca la entidad como modificada; SaveChangesAsync ejecuta el UPDATE
    public async Task UpdateAsync(Producto p) { db.Productos.Update(p); await db.SaveChangesAsync(); }

    // Remove marca la entidad para borrar; SaveChangesAsync ejecuta el DELETE
    public async Task DeleteAsync(Producto p) { db.Productos.Remove(p); await db.SaveChangesAsync(); }
}
```

```CSharp
// DependencyInjection.cs
// ------------------------------------------------------------------
// PROPÓSITO: Registra todo lo técnico de esta capa (DbContext y repositorios).
// Aquí se "conecta" la interfaz de Domain con su implementación real.
// ------------------------------------------------------------------
public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(this IServiceCollection services, IConfiguration config)
    {
        // Registra el DbContext con SQL Server, leyendo la cadena "Default" de la configuración
        services.AddDbContext<AppDbContext>(o =>
            o.UseSqlServer(config.GetConnectionString("Default")));

        // Cuando alguien pida IProductoRepository (ej. ProductoService),
        // el contenedor le entregará un ProductoRepository
        services.AddScoped<IProductoRepository, ProductoRepository>();

        return services;
    }
}
```

# Api

```CSharp
// Controllers/ProductosController.cs
// ------------------------------------------------------------------
// PROPÓSITO: Expone los casos de uso por HTTP. Su única responsabilidad es
// recibir la petición, llamar al servicio y traducir el resultado a un código HTTP.
// NO contiene lógica de negocio ni acceso a datos.
// ------------------------------------------------------------------
[ApiController]                    // Valida el modelo automáticamente y habilita binding inteligente
[Route("api/[controller]")]        // Ruta base: /api/productos
public class ProductosController(IProductoService service) : ControllerBase
{
    // GET /api/productos -> 200 con la lista
    [HttpGet]
    public async Task<IActionResult> GetAll() => Ok(await service.ObtenerTodosAsync());

    // GET /api/productos/5 -> 200 si existe, 404 si no
    [HttpGet("{id:int}")]          // ":int" restringe la ruta a ids numéricos
    public async Task<IActionResult> GetById(int id) =>
        await service.ObtenerPorIdAsync(id) is { } p ? Ok(p) : NotFound();

    // POST /api/productos -> 201 Created con el recurso creado
    [HttpPost]
    public async Task<IActionResult> Create(CrearProductoDto dto)
    {
        var creado = await service.CrearAsync(dto);
        // CreatedAtAction devuelve 201 y agrega el header "Location" con la URL del nuevo recurso
        return CreatedAtAction(nameof(GetById), new { id = creado.Id }, creado);
    }

    // PUT /api/productos/5 -> 204 si se actualizó, 404 si no existe
    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(int id, CrearProductoDto dto) =>
        await service.ActualizarAsync(id, dto) ? NoContent() : NotFound();

    // DELETE /api/productos/5 -> 204 si se eliminó, 404 si no existe
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id) =>
        await service.EliminarAsync(id) ? NoContent() : NotFound();
}
```

```CSharp
// Program.cs
// ------------------------------------------------------------------
// PROPÓSITO: "Composition Root". Es el único lugar donde se juntan todas las capas.
// Por eso API referencia a Infrastructure: solo para registrarla aquí.
// ------------------------------------------------------------------
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();                          // Habilita los controllers
builder.Services.AddApplication();                          // Registra los servicios de Application
builder.Services.AddInfrastructure(builder.Configuration);  // Registra EF Core y los repositorios

var app = builder.Build();

app.MapControllers();   // Mapea las rutas definidas con [Route] y [HttpGet], etc.
app.Run();              // Arranca el servidor web
```

```CSharp
// appsettings.Development.json
// PROPÓSITO: Configuración del entorno de desarrollo.
// Usa autenticación integrada de Windows, así que no lleva credenciales.
// Si tu servidor necesita usuario y contraseña, guárdalos con "dotnet user-secrets"
// (o en un gestor de secretos en producción), nunca en este archivo.
{
  "ConnectionStrings": {
    "Default": "Server=localhost;Database=CleanCrud;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```