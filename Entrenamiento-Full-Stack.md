# Arquitectura y Diseño de Software

Arquitectura por capas

Separación de una aplicación en diferentes capas, donde cada una tiene una responsabilidad específica.

Arquitectura utilizada en varios de mis proyectos:

<img width="446" height="369" alt="image" src="https://github.com/user-attachments/assets/f9101b62-d44c-4666-a932-8b35b7b6ca54" />

API -> Application -> Domain <- Infrastructure

## Domain

Contiene las reglas principales del negocio.

Conceptos:

* Entidades
* Entidades base
* Reglas de negocio
* Validaciones
* Domain Services
* Interfaces de repositorios
* Encapsulamiento

## Application

Coordina los casos de uso de la aplicación.

Conceptos:

* Application Services
* DTOs
* Request
* Response
* Mappers
* Comunicación con Domain

## Infrastructure

Implementa el acceso a recursos externos.

Ejemplos:

* Base de datos
* Entity Framework Core
* Repositories
* DbContext
* Mappings de EF Core
* Implementaciones de interfaces

## API

Expone las funcionalidades de la aplicación.

Responsabilidades:

* Endpoints
* Controllers / Minimal APIs
* HTTP
* Autenticación
* Autorización
* Swagger
* Configuración de servicios

# Domain-Driven Design (DDD)

Domain-Driven Design o Diseño Guiado por el Dominio es una forma de diseñar software colocando las reglas y necesidades del negocio como parte central de la aplicación.

## Conceptos

* Domain
* Entity
* Entity Base
* Domain Service
* Application Service
* Repository
* Reglas de negocio
* Validaciones de dominio
* Encapsulamiento
* Identidad de entidades

## Entity

Una entidad representa un objeto del negocio que posee una identidad.

```csharp
public class Usuario 
{ 
  public Guid Id { get; private set; } 
  public string Nombre { get; private set; } 
}
```

## Entity Base

Permite compartir propiedades entre distintas entidades.

```csharp
public abstract class Entity
{
  public Guid Id {get; protected set;}

  public Entity()
  {
     Id = Guid.NewGuid();
  }
}
```

## Domain Service

Contiene reglas de negocio que no pertenecen claramente a una sola entidad.

## Application Service

Coordina las operaciones necesarias para completar un caso de uso.

Ejemplo:

Endpoint
   ↓
Application Service
   ↓
Domain Service
   ↓
Repository
   ↓
Database

# Principios SOLID

SOLID es un conjunto de cinco principios utilizados para diseñar software mantenible y escalable.

## S — Single Responsibility Principle

Principio de Responsabilidad Única

Una clase debería tener una sola responsabilidad.

UsuarioService → lógica relacionada con usuarios

UsuarioRepository → acceso a datos de usuarios

## O — Open/Closed Principle

Principio Abierto/Cerrado

Una clase debería estar:

**Abierta para extensión, pero cerrada para modificación.**

Permite agregar funcionalidades sin modificar constantemente código existente.

## L — Liskov Substitution Principle

**Principio de Sustitución de Liskov**

Una clase hija debe poder utilizarse en lugar de su clase padre sin romper el funcionamiento del programa.

## I — Interface Segregation Principle

**Principio de Segregación de Interfaces.**

Es preferible tener interfaces pequeñas y específicas en lugar de una interfaz enorme.

```csharp
public interface IUsuarioRepository
{
  Task<Usuario?> Obtener(Guid id);
}
```

## D — Dependency Inversion Principle

**Principio de Inversión de Dependencias**

Las clases deberían depender de abstracciones y no directamente de implementaciones.

```csharp
private readonly IUsuarioRepository _repository;
```

En lugar de:

```csharp
private readonly IUsuarioRepository _repository;
```

# Patrones de Diseño

Los patrones de diseño son soluciones reutilizables para problemas comunes de diseño de software.

## Singleton

Garantiza que exista una sola instancia de una clase durante determinado ciclo de vida.

## Factory

Cetraliza o simplifica la creacion de objetos.

## Builder

Permite construir objetos complejos paso a paso.

## Repository

Separa la logica de acceso a datos del resto de la aplicacion.

Service 
↓ 
IRepository 
↓ 
Repository 
↓ 
Database

Ejemplo:

```csharp
public interface IUsuarioRepository 
{ 
  Task<Usuario?> Obtener(Guid id); 
  Task Registrar(Usuario usuario); 
}
```

## Extractor

Permite separar lógica encargada de extraer o interpretar información para evitar sobrecargar otras clases.

# Antipatrones

Los antipatrones son soluciones o prácticas que parecen funcionar inicialmente, pero pueden generar problemas de mantenimiento.

Ejemplos importantes para estudiar:

* God Object / God Class
* Spaghetti Code
* Copy-Paste Programming
* Hard Coding
* Magic Numbers
* Código duplicado
* Clases con demasiadas responsabilidades
* Dependencias fuertemente acopladas
* Métodos excesivamente grandes

# C#

C# es el lenguaje que utilizo principalmente para desarrollar aplicaciones backend con .NET.

## Tipos de datos primitivos

```csharp
int edad = 20;
double precio = 10.50;
decimal dinero = 100.50m;
bool activo = true;
char letra = 'A';
string nombre = "Usuario";
```

Otros tipos importantes:

* `byte`
* `short`
* `long`
* `float`
* `double`
* `decimal`
* `bool`
* `char`

## Nullable

Permite representar valores que pueden ser nulos.

```csharp
string? telefono; 
int? edad;
```

## Colecciones

### List

```csharp
List<string> nombres = new List<string>();
```

Tambien:

```csharp
var nombres = new List<string>();
```

### Dictionary

```csharp
Dictionary<int, string> usuarios = new();
```

### ICollection

```csharp
ICollection<Usuario> Usuarios { get; set; }
```

### ReadOnlyCollection

Permite exponer una colección sin permitir modificaciones directamente desde el exterior.

## Tipos genéricos

Permiten crear código reutilizable para diferentes tipos.

```csharp
List<Usuario> 
List<Producto>
```

Ejemplo generico:

```csharo
public class Repository<T>
{
}
```

## Metodos

```csharp
public int Sumar(int a, int b) 
{ 
  return a + b; 
}
```

## Métodos Lambda

Permiten escribir funciones pequeñas de manera compacta.

```csharp
x => x.Edad > 18
```

Ejemplo con LINQ:

```csharp
usuarios.Where(x => x.Activo);
```

## Interfaces

Definen un contrato que otras clases deben implementar.

```csharp
public interface IUsuarioRepository
{
    Task<Usuario?> Obtener(Guid id);
}
```

## Herencia

Permite que una clase reutilice características de otra.

```csharp
public class Usuario : Entity
{
}
```

## Encapsulamiento

Controla cómo pueden modificarse los datos de una clase.

Ejemplo:

```csharp
public string Nombre { get; private set; }
```

# .NET
.NET es la plataforma utilizada para desarrollar aplicaciones con C#.

## .NET Framework

Tecnología original de .NET enfocada principalmente en Windows.

## .NET Core

Versión moderna, modular y multiplataforma que posteriormente evolucionó hacia el .NET actual.

## .NET

Plataforma moderna unificada utilizada actualmente.

Ejemplos:

* .NET 8
* .NET 9
* .NET 10
* .NET Standard

Especificación que define APIs comunes que diferentes implementaciones de .NET pueden compartir.