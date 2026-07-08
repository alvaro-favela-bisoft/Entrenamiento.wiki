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

# Principios SOLID

Son cinco reglas de oro del diseño y desarrollo de software orientado a objetos, ideadas para crear código más limpio, fácil de mantener y escalable.

## S - Single Responsibility Principle (Principio de Responsabilidad Única)

Cada clase o módulo debe tener una única responsabilidad y, por tanto, una única razón para cambiar.

Ejemplo Incorrecto:

```csharp
class Usuario
{
    public void Guardar(){}
    public void EnviarCorreo(){}
}
```

Ejemplo Correcto:

```csharp
class UsuarioRepository{}
class EmailService{}
```

## O - Open/Closed Principle (Principio de Abierto/Cerrado)

Las entidades de software deben estar abiertas a la extensión, pero cerradas a la modificación. Esto permite añadir nuevas funciones sin alterar el código existente.

## L - Liskov Substitution Principle (Principio de Sustitución de Liskov)

Los objetos de un programa deben ser reemplazables por instancias de sus subtipos sin alterar el correcto funcionamiento del sistema.

## I - Interface Segregation Principle (Principio de Segregación de Interfaz)

Es mejor tener muchas interfaces pequeñas y específicas para cada cliente, que una sola interfaz grande y genérica.

## D - Dependency Inversion Principle (Principio de Inversión de Dependencia)

Los módulos de alto nivel no deben depender de los módulos de bajo nivel. Ambos deben depender de abstracciones

# Patrones de Diseño

Los patrones de diseño son soluciones estandarizadas a problemas comunes en el desarrollo de software. Ayudan a que el código sea más reutilizable, escalable y mantenible, actuando como planos reutilizables que puedes adaptar a las necesidades de tu arquitectura.

Se clasifican en:

* Creacionales
* Estructurales
* Comportamiento

## Singleton
El patrón Singleton garantiza que una clase tenga una única instancia en toda la aplicación y proporciona un punto de acceso global a la misma.

* Problema que resuelve: Evita la creación innecesaria de múltiples objetos que consumen memoria y garantiza la consistencia de recursos compartidos.
* Cuándo usarlo: Gestión de conexiones a bases de datos, administradores de colas, registros de eventos (logging) o lectura de archivos de configuración.

```csharp
public sealed class Logger
{
    private static readonly Logger instancia = new Logger();

    public static Logger Instancia => instancia;

    private Logger(){}
}
```
## Factory / Factory Method
El Factory Method define una interfaz o clase abstracta para crear objetos, pero permite a las subclases decidir qué clase concreta instanciar.

* Problema que resuelve: Permite delegar la creación de objetos, evitando que el código principal dependa de clases concretas
* Cuándo usarlo: Cuando tienes múltiples objetos que comparten una funcionalidad base pero su creación es distinta. Por ejemplo, conectar a diferentes tipos de bases de datos (MySQL, Oracle, PostgreSQL) a través de una misma interfaz.

## Builder
El patrón Builder permite la construcción paso a paso de objetos complejos.

* Problema que resuelve: Evita tener constructores con demasiados parámetros y soluciona el problema de tener muchos parámetros opcionales. Permite generar diferentes representaciones de un objeto utilizando el mismo código de construcción.
* Cuándo usarlo: Muy útil al configurar objetos complejos donde algunos atributos son obligatorios y otros opcionales (por ejemplo, al configurar un objeto de configuración de red o construir un documento complejo).

## Repository

El Repository actúa como un puente entre la capa de dominio y la capa de acceso a datos, utilizando una interfaz similar a una colección de objetos para acceder a las entidades.

* Problema que resuelve: Centraliza y abstrae la lógica de persistencia. Permite que el resto de la aplicación interactúe con los datos sin importar si estos provienen de una base de datos SQL, una API externa o un archivo en disco.
* Cuándo usarlo: En arquitecturas de software modernas (como DDD o Clean Architecture) para mantener desacoplada la lógica de negocio de la tecnología de bases de datos específica.

## Extractor

Extractor (o patrón de extracción) hace referencia a componentes o servicios diseñados específicamente para analizar y extraer información estructurada o semiestructurada.

* Problema que resuelve: Facilita el procesamiento de archivos pesados (como CSV, XML o PDF) o la obtención de datos desde fuentes externas (Web Scraping).
* Cuándo usarlo: Al procesar payloads complejos, ingestar datos para un ETL (Extract, Transform, Load), o normalizar información desde diversas fuentes de entrada.

