# Domain Driven Design o Diseño Guiado por el Dominio (DDD)

---

## ¿Qué es?

Es un enfoque de desarrollo de software que prioriza modelar el sistema para que coincida exactamente con las reglas, procesos y el lenguaje del negocio.
La idea principal consiste en que el código represente el lenguaje y las reglas del negocio, en lugar de enfocarse únicamente en la base de datos.

## Objetivos

* Comprender el problema del negocio.
* Separar responsabilidades.
* Facilitar el mantenimiento.
* Mejorar la escalabilidad.
* Crear código fácil de entender.

## Componentes principales

Entidades (Entities)

Objetos que poseen una identidad única.

Ejemplo:

```csharp
public class Cliente
{
    public Guid Id { get; set; }
    public string Nombre { get; set; }
}
```

## Value Objects

No tienen identidad.

Dos objetos iguales representan exactamente el mismo valor.

Ejemplo:
```csharp
public class Direccion
{
    public string Calle { get; set; }
    public string Ciudad { get; set; }
}
```

Repositories

Encapsulan el acceso a los datos.

```csharp
public interface IClienteRepository
{
    Task<Cliente> ObtenerPorId(Guid id);
}
```

## Services

Contienen lógica del negocio cuando no pertenece a una entidad.

## Aggregate

Grupo de entidades tratadas como una sola unidad.

## Ventajas

* Código organizado.
* Fácil mantenimiento.
* Alta escalabilidad.
* Muy utilizado en proyectos empresariales.