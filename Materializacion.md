# ¿Que es?

Es el proceso mediante el cual una consulta lógica o una colección diferida (evaluada de forma perezosa) se ejecuta realmente y sus resultados se almacenan en la memoria de la aplicación como objetos concretos (como una List<T> o un arreglo)

En el desarrollo diario, este concepto se aplica principalmente en dos áreas: LINQ y el Mapeo Objeto-Relacional (ORM) como Entity Framework.

## 1. Materialización en LINQ y Ejecución Diferida

Cuando escribes una consulta en LINQ (con Where, Select, etc.), C# no procesa los datos en ese momento. Esto se conoce como ejecución diferida (deferred execution). La consulta es simplemente un "plano de instrucciones".

La materialización ocurre cuando fuerzas a la consulta a ejecutarse inmediatamente para cargar los datos en memoria. Esto se logra usando métodos como:

* .ToList()
* .ToArray()
* .First() o .FirstOrDefault()
* O al iterar la colección en un bucle foreach

## 2. Materialización en Entity Framework Core (Base de datos a C#)

Al trabajar con bases de datos, la materialización es el proceso interno que realiza Entity Framework cuando traduce las filas y columnas de una consulta SQL en objetos de C# que tu código puede manipular.

Por ejemplo, cuando haces _context.Usuarios.ToList(), Entity Framework envía la consulta a SQL, recibe la tabla de resultados y los materializa creando instancias de la clase Usuario por cada fila devuelta.

## ¿Cuándo conviene materializar y cuándo evitarlo?

Buenas prácticas de uso:

* Materializa cuando: Necesites acceder a los datos múltiples veces (para no volver a consultar la base de datos o recalcular filtros).
* Evita la materialización prematura: Si vas a seguir encadenando filtros o consultas a una base de datos, mantén la consulta como IQueryable para que el motor de la base de datos haga el trabajo pesado. Materializar antes de tiempo cargará todos los datos en la memoria RAM de tu servidor innecesariamente.