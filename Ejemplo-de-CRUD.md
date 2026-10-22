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

