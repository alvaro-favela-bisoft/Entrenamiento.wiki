# ORM

## ¿Que es?

Es una técnica y herramienta de programación que actúa como puente entre tu código y la base de datos. Permite manipular tablas y registros como si fueran objetos o clases, evitando escribir directamente código SQL.

## Ventajas principales

* Rapidez: Escribes menos líneas de código y automatizas operaciones repetitivas de tipo CRUD (Crear, Leer, Actualizar y Eliminar).
* Independencia: Al no escribir SQL puro, puedes cambiar de motor de base de datos (por ejemplo, de MySQL a PostgreSQL) sin tener que reescribir tus consultas.
* Mantenimiento: La estructura de los datos está mejor organizada y sincronizada.

## Herramientas populares por lenguaje

Dependiendo del lenguaje de programación que utilices, existen diferentes frameworks ORM:

* **JavaScript/TypeScript:** Prisma, Sequelize, TypeORM.
* **Python:** SQLAlchemy, Django ORM.
* **Java:** Hibernate.
* **.NET (C#):** Entity Framework Core.
* **PHP:** Eloquent (en Laravel) o Doctrine.

# Entity Framework

Es un mapeador objeto-relacional (ORM) de Microsoft que permite a los desarrolladores de .NET interactuar con bases de datos usando objetos C# en lugar de escribir código SQL directo. Abstrae la lógica de acceso a datos, simplificando operaciones CRUD, migraciones de esquema y consultas LINQ.

# LINQ

Es un componente clave de la plataforma .NET de Microsoft que añade capacidades de consulta nativas a los lenguajes de programación como C# y Visual Basic. Su propósito principal es unificar el acceso a diferentes fuentes de datos bajo una misma sintaxis estructurada. De esta forma, evita tener que aprender lenguajes independientes como SQL o XQuery para tareas del día a día

## Variantes de LINQ

## Permite consultar múltiples formatos de datos utilizando siempre el mismo modelo de programación:

* LINQ to Objects: Manipula colecciones en memoria como List<T>, arreglos o diccionarios.
* LINQ to Entities: Reemplazo moderno de SQL que interactúa con bases de datos relacionales a través de Entity Framework.
* LINQ to XML: Facilita la consulta, modificación y creación de documentos estructurados XML.
* LINQ to DataSet: Permite consultar estructuras de datos desconectadas tipo DataTable.

# IQueryable

Es una interfaz de .NET utilizada para construir consultas dinámicas orientadas a proveedores de datos externos (como bases de datos SQL). A diferencia de otras colecciones, no almacena datos ni ejecuta la consulta inmediatamente. En su lugar, traduce operaciones de LINQ (Language Integrated Query) a un lenguaje nativo como SQL mediante un árbol de expresiones.

# Task

En C#, una Task es una clase de Microsoft Learn que representa una operación asincrónica o una tarea en segundo plano. Permite ejecutar procesos pesados o de Entrada/Salida sin bloquear el hilo principal (como la interfaz de usuario).

# Métodos Sincrónicos

Los métodos sincrónicos son aquellos procesos o técnicas donde la interacción entre emisor y receptor ocurre en tiempo real. Requieren que los participantes coincidan simultáneamente, lo que fomenta una comunicación fluida, la retroalimentación inmediata y el debate activo.

# Métodos Asincrónicos

Un método asincrónico es un proceso que permite iniciar una tarea y continuar con la ejecución del programa sin esperar a que esta finalice. Mejora drásticamente el rendimiento y la capacidad de respuesta, ya que los recursos del sistema no se bloquean mientras se realizan operaciones de larga duración.

