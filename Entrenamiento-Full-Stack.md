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

## Instancia

Es objeto individual y concreto que se crea a partir de una clase.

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

## .NET Standard

Especificacion que define APIs comunes que diferentes implementaciones de .NET pueden compartir.

# Programacion Asíncrona

Permite realizar operaciones sin bloquear innecesariamente la ejecucion mientras se espera una tarea.

## Métodos síncronos

```csharp
var usuario = await ObtenerUsuarioAsync();
```

Conceptos:

* `async`
* `await`
* `Task`
* `Tast<T>`

Ejemplo:

```csharp
public async Task<Usuario?> ObtenerUsuario(Guid id)
{
  return await_context.Usuarios.FindAsync(id);
}
```

# LINQ

**Language Integrated Query** permite consultar colecciones y fuentes de datos utilizando C#.

## Where
```csharp
usuarios.Where(x => x.Activo);
```

## FirstOrDefault

```csharp
usuarios.FirstOrDefault(x => x.Id == id);
```

## Any

```csharp
usuarios.Any(x => x.Email == email);
```

## Select 

```csharp
usuarios.Select(x => x.Nombre);
```

## OrderBy

```csharpe
usuarios.OrderBy(x => x.Nombre);
```

Otros métodos importantes:

* `OrderByDescending`
* `Count`
* `Contains`
* `Skip`
* `Take`
* `SingleOrDefault`
* `ToList`
* `ToListAsync`

# IQueryable

`IQueryable` permite contruir consultas que pueden ser traducidas
por un proveedor como Entity Framework Core.

```csharp
IQueryable<Usuario> query = _context.Usuarios;

query = query.Where(x => x.Activo);
```

La consulta puede seguir contruyendose antes de ejecutarse.

# Entity Framework Core

Entity Framework Core es un ORM para .NET.

## ORM 

**Object-Relational Mapper**

Permite trabajar con bases de datos utilizando objetos de C#.

C#

Usuario
Nombre
Email

↓ ORM ↓

Database

Usuarios
Nombre
Email

## DbContext

Representa la conexion y contexto de trabajo con la base de datos.

```csharp
public class AppDbContext : DbContext
{
}
```

## DbSet

Representa una colección de entidades.

```csharp
public DbSet<Usuario> Usuarios{get;set;}
```

## Mapping

Permite configurar cómo una entidad se almacena en la base de datos.

```csharp
builder
    .Property(x => x.Nombre)
    .HasMaxLength(100);
```

## Relaciones

Conceptos estudiados/aplicados:

* `Primary Key`
* `Foreing Key`
* `One-to-One`
* `One-to-Many`
* `Many-to-Many`

## Loading de relaciones

## Lazy Loading

Carga informacion relacionada cuando se necesita.

## Eager Loading

Carga explícitamente las relaciones desde la consulta.

```csharp
_context.Usuarios.Include(x => x.Perfil);
```

## Explicit Loading

Carga manualmente una relacion despues de obtener una entidad.

## Base de Datos.

Base de datos utilizadas:

* `SQLite`
* `PostgreSQL`
* `SQL Server`

## Conceptos

* `Tabla`
* `Registro`
* `Columna`
* `Primary Key`
* `Foreing Key`
* `Relaciones`
* `Constraints`
* `Consultas`
* `CRUD`

## SQL

Operaciones principales:

* `SELECT`
* `INSERT`
* `UPDATE`
* `DELETE`

# Mapeo de Objetos.

El mapeo permite convertir objetos entre diferentes capas.

Ejemplo:

Entity 
↓ 
DTO 
↓ 
Response

Herramientas:

## AutoMapper

Biblioteca para mapear automaticamente objetos.

## Mapster

Alternativa ligera para realizar mapeos.

```csharp
var response = usuario.Adapt<UsuarioResponse>();
```

## Mapperly

Generador de codigo para realizar mapeos entre objetos.

# Inyección de Dependencias

La **Dependency Injection** permite proporcionar las dependencias que necesita una clase desde el exterior.

```csharp
public UsuarioService(IUsuarioRepository repository)
{
  _repository = repository;
}
```

Registro:

```csharp
builder.Service.AddScoped<IUsuarioRepository, UsuarioRepository>();
```

## Service Lifetime

Define cuanto timepo vive una instancias registrada en el contenedor de dependencias.

## Singleton

Una instancia durante toda la vida de la aplicación.

```csharp
AddSingleton<>();
```

## Scoped

Una instancia por solicitud HTTP.

```csharp
AddScoped<>();
```

Muy utilizado para:

* Service
* Repositories
* DbContext

## Transient

Crear una nueva instancia cada vez que se solicita.

```csharp
AddTransient<>();
```

## Logging

Logging permite registrar información sobre lo que sucede dentro de una aplicación.

Herramientas:

* ILogger
* Serilog
* NLog

## Niveles de Logging

### Trace

Informacion extremendamente detallada.

### Debug

Información utilizada durante desarrollo y depuración.

### Information

Eventos normales de la aplicación.

### Warning

Situaciones inesperadas que no necesariamente detienen el sistema.

### Error

Errores durante una operación.

### Critical

Errores graves que pueden comprometer la aplicación.

Orden aproximado:

Trace 
↓ 
Debug 
↓ 
Information 
↓ 
Warning 
↓ 
Error 
↓ 
Critical

# Desarrollo de APIs

**API**

Una API permite que diferentes aplicaciones se comuniquen entre sí.

Angular 
↓ 
HTTP 
↓ 
.NET API 
↓ 
Database

## API REST

Una API REST utiliza HTTP para trabajar con recursos.

Ejemplos:

* `/api/users`
*`/api/users/{id}`
* `/api/challenges` 
* `/api/challenges/{id}`

# Métodos HTTP

## GET

Consultar información.

`GET  /api/users`

## POST

Crear información.

`POST /api/users`

## PUT

Actualizar un recurso.

`PUT /api/users/1`

## PATCH

Actualizar parcialmente un recurso.

`PATCH /api/users/1`

## DELETE

Eliminar un recurso.

`DELETE /api/users/1`

# Códigos HTTP

Códigos importantes utilizados en APIs:

`200` ok
`201` Created
`204` No Content
`400` Bad Request
`401` Unauthorized
`403` Forbidden
`404` Not Found
`409` Conflict

`500` Internal Server Error

# DTOs

**Data Transfer Objects** permiten controlar la información que entra y sale de una API.

Ejemplos:

RegistrarusuarioRequest
ActualizarUsuarioRequest
ConsultarUsuarioResponse

Ayudan a evitar exponer directamente las entidades del dominio.

# Autenticacion y Seguridad

## Authentication

Determina:

`¿Quien eres?`

## Authorization

Determina:

`¿Qué tienes permitido hacer?`

## JWT

### JSON Web Token

Permite autenticar usuarios mediante tokens.

Flujo

Usuario
↓
Login
↓
API
↓
Validate credenciales
↓
Genera JWT
↓
Frontend guarda token
↓
Token enviado en próximas peticiones

## Access Token

Token utilizado para acceder a recursos protegidos.

Normalmente se envía mediante:

Authorization: Berer TOKEN

## API Key

Clave utilizada para identificar o autorizar aplicaciones que consumen una API

## Password Hashing

Las contraseñas no deberían almacenar directamente.

Password
↓
Hash
↓
Database

# Swagger/ OpenAPI

Swagger permite visualizar, documentar y probar los endpoints de una API.

Permite probar operaciones como:

`GET`
`POST`
`PUT`
`DELETE`

Tambien puede configurarse para trabajar con autenticacion JWT.

# CORS

## Cross-Origin Resource Sharing

Controla qué aplicaciones pueden realizar solicitudes haci una API

Es especialmente importante cuando tenemos:

Angular
↓
.NET API

ejecutandose desde diferentes direcciones o puertos.

# Angular

Angular es el framework frontend que utilizo para crear aplicaciones web.

He trabajado con Angular para contruir interfaces, consumir APIs REST, manejar autenticación con JWT, controlar navegación mediante Guards, interceptar peticiones HTTP y manejar estado reactivo utilizando Signals.

## Componentes

Un componente normalmente está formado por:

componente.ts
componente.html
componente.css

## Clase TypeScript

Contiene la lógica.

```csharp
export class UsuarioComponent{
    nombre = "Usuario";
}
```

## Plantilla HTML

Representa la interfaz.

```html
<h1>{{ nombre }}</h1>
```

## Estilos CSS

Controlan la presentación visual del componente.

# Directivas

Permiten modificar el comportamiento o apariencia del HTML.

## ngClass

Permite aplicar clases dinámincamente.

```html
<div [ngClass]="{activo: usuarioActivo}">
```

## ngStyle

Permite modificar estilos dinámicamente.
```html
<div [ngStyle]="{'font-size': tamano + 'px'}">
```

## ngModel

Permite enlazar un input con una propiedad.

```html
<input [(ngModel)]="nombre">
```

# Control Flow de Angular

## @if

```TS
@if (usuarioActivo){
    <p>Usuario activo</p>
}
```

## @for

```TS
@for (usuario of usuario; track usuario.id){
     <p>{{ usuario.nombre }}</p>
}
```

# Service en Angular

Los servicios permiten separar lógica reutilizable de los componentes.

Ejemplo:

Component
↓
Service
↓
API

Son especialmente útiles para:

* Consumir APIs
* Autenticación
* Compatir datos
* Centralizar lógica

# HttpClient

Permite contecar Angular con una API.

```TS
this.http.get<Usuario[]>(url);
```

Operaciones comunes:

* `http.get()`
* `http.post()`
* `http.put()`
* `http.patch()`
* `http.delete()`

# Observables

Angular utiliza Observables frecuentemente para manejar operaciones asíncronas.

```TS
this.usuarioService.obtenerUsuarios()
    .subscribe(usuarios => {
      this.usuarios = usuarios;
})
```

# Routing

Permite navegar entre diferentes páginas o componentes.

Ejemplo:

* `/login`
* `/usuarios`
* `gastos`
* `/presupuestos`

Configuración básica:

```TS
export const routes: Routes = [
    {
        path: 'login',
        component: LoginComponent
    },
    {
        path: 'usuarios',
        component: UsuariosComponent
    }
];
```

# Guards

Los **Guards** permiten controlar si un usuario puede acceder o no a una ruta.

Son especialmente útiles para proteger páginas que requieren autenticación.

Ejemplo:

Usuario
   ↓
Intenta entrar a /presupuestos
   ↓
Auth Guard
   ↓
¿Tiene sesión?
   ↓
Sí → permite entrar
No → envía al login

Ejemplo:

```TS
export const authGuard: CanActivateFn = () => {

    const authService = inject(AuthService);
    const router = inject(Router);

    if (authService.estaAutenticado()) {
        return true;
    }

    return router.createUrlTree(['/login']);
};
```

En las rutas:

```TS
{
    path: 'presupuestos',
    component: PresupuestosComponent,
    canActivate: [authGuard]
}
```

## Usos de Guards

Los Guards pueden utilizarse para:

* Proteger páginas privadas.
* Verificar si el usuario inició sesión.
* Verifica roles.
* Evitar accesos no autorizados.
* Redirigir al login.
* Controlar navegación.

Algunos tipos de Guards que existen en Angular:

* CanActivate
* CanActivateChild
* CanDeactivate
* CanMatch

# Interceptors

Los HTTP interceptors permiten interceptar las peticiones HTTP antes de enviarlas hacia la API.

Son especiales útiles cuando se trabaja con autenticación mediante JWT.

Flujo:

Component
   ↓
Service
   ↓
HttpClient
   ↓
Interceptor
   ↓
Agrega JWT
   ↓
.NET API

## Interceptor para JWT

Ejemplo:

```TS
export const authInterceptor: HttpInterceptorFn =
    (req, next) => {

        const token = localStorage.getItem('token');

        if (token) {

            const request = req.clone({
                setHeaders: {
                    Authorization: `Bearer ${token}`
                }
            });

            return next(request);
        }

        return next(req);
    };
```

De esta manera no es necesario agregar manualmente el token en cada petición.

## Configuración del Interceptor

Puede registrarse utilizando:

```TS
provideHttpClient(
    withInterceptors([
        authInterceptor
    ])
)
```

# Otros usos de Interceptors

Tambien pueden utilizarse para:

* Agregar JWT
* Agregar headers
* Registrar peticiones
* Manejar errores HTTP
* Detectar errores `401`
* Mostrar indicadores de carga
* Modificar requests
* Modificar responses

# Signals

Los signals permiten manejar estado reactivo.

```TS
contador =  signal(0);
```

Leer:

```TS
this.contador.set(10);
```

También existen conceptos como:

* `signal`
* `computed`
* `effect`

# Formularios

* Inputs
* Validaciones
* Template-driven Forms
* Reactive Forms
* FormControl
* FormGroup

# Autenticación Angular + JWT

Login Angular

↓

Post /login

↓

.NET API

↓

JWT

↓

Angular

↓

Peticiones autenticadas

También es importante estudiar:

* Auth Service
* Guards
* Interceptors
* Manejo del token
* Cerrar sesión

# AuthService

Un servicio de autenticación puede encargase de:

* Login
* Registro
* Guardar token
* Consultar token
* Saber si existe una sesión
* Cerrar sesión

Ejemplo:

```TS
login(datos: LoginRequest) {

    return this.http
        .post<LoginResponse>('/api/login', datos);
}
```

# Guard + Interceptor + AuthService

Estas tres partes suelen trabajar juntas.

                AuthService
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
       Guard             Interceptor
          ↓                   ↓
Protege rutas          Agrega JWT
          ↓                   ↓
      Angular              API

### AuthService

Administra la autenticación.

### Guard

Decide si el usuario puede entrar a una página.

### Interceptor

Agrega automáticamente el JWT a las peticiones.

# Cerrar Sesión

Para cerrar una sesión normalmente se elimina el token.

```TS
logout() {
    localStorage.removeItem('token');
}

Después se puede redirigir al usuario:

this.router.navigate(['/login']);
```

# TypeScript

TypeScript agrega tipado y otras caracteristicas sobre JavaScript.

Conceptos estudiados:

* Variables
* Tipos
* Arrays
* Objetos
* Interfaces
* Clases
* Funciones
* Métodos
* Parámetros
* Tipos opcionales
* Promises
* Arrow Functions
* Imports/Exports

Ejemplo:

```TS
interface Usuario{
    id: number;
    nombre: string;
}
```

# HTML y CSS

## HTML

Utilizado para definir la estructura de las aplicaciones web.

Conceptos:

* Etiquetas
* Formularios
* Inputs
* Buttons
* Div
* Tables
* Semantic HTML

## CSS

Utilizado para controlar la apariencia.

Conceptos:

* Selectores
* Clases
* IDs
* Flexblox
* Grid
* Responsive Desing
* Media Queries
* Tailwind CSS
* Angular Material

# Git y GitHub

Git es un sistema de control de versiones.

GitHub permite almacenar y colaborar en repositorios Git.

## Comandos fundamentales

* git status
* git add .
* git commit -m "mensaje"
* git push
* git pull
* git fetch
* git merge
* git checkout
* git switch

# Branches

Las ramas permiten trabajar en funcionalidades de manera independiente.

`git switch -c feature/login`

# Git Flow

Git Flow define una estrategia para organizar las ramas.

## Ramas principales

## main

Contiene código estable o de producción.

## develop

Contiene los cambios integrados para la siguiente versión.

# Ramas de Soporte

## Feature

Para nuevas funcionalidades.

* `feature/login`
* `feature/register-user`
* `feature/challeges`

## Relese

Preparación de una versión.

`release/1.0.0`

## Hotfix

Correcciones urgentes de producción.

## Nomenclatura de ramas

Ejemplos:

* `feature/user-login`
* `feature/create-challenge`
* `fix/login-validation`
* `hotfix/authentication-error`
* `release/1.0.0`

# Merge

Permite integrar cambios de una rama en otra.

`git merge feature/login`

# Pull

Obtiene e integra cambios del repositorio remoto.

`git pull`

# Push

Envía commits al repositorio remoto.

`git push`

# Merge Conflicts

Suceden cuando Git no puede determinar automáticamente qué cambios conservar.

Es necesario:

1. Revisar los archivos afectados.
1. Elegir los cambios correctos.
1. Guardar el archivo.
1. Agregarlo nuevamente.
1. Realizar el commit.

# Testing

Las pruebas permiten comprobar automáticamente que el código funciona correctamente.

## Unit Testing

Prueba pequeñas partes del sistema de forma aislada.

`[Fact]`

```csharp
public void Suma_DosNumeros_RegresarResultadoCorrecto()
{
   var resultado = Sumar(2, 3);
   Assert.Equal(5, resultado);
}
```

# Buenas Prácticas

* Fácil de leer
* Fácil de mantener
* Con nombres descriptivos
* Con métodos pequeños
* Sin código duplicado
* Con responsabilidades claras

## Validaciones

Las reglas importantes deben validarse en el lugar adecuado.

Ejemplo:

```csharp
if (fechaFin <= fechaInicio) 
{ 
    throw new ArgumentException( "La fecha final debe ser mayor a la fecha inicial" ); 
}
```

## Separación de responsabilidades

Evitar:

Endpoint
 ├── valida negocio
 ├── consulta database
 ├── transforma objetos
 └── genera lógica

Preferir:

Endpoint
   ↓
Application Service
   ↓
Domain
   ↓
Repository

