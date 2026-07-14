# ¿Que es?

Es una técnica de programación y diseño de bases de datos que consiste en cargar los datos relacionados de una entidad justo en el mismo momento en que se solicita la entidad principal, en lugar de hacerlo más tarde cuando se necesiten, esta estrategia previene el famoso problema de consultas N+1, mejorando drásticamente el rendimiento de las aplicaciones.

## ¿Cómo funciona el Eager Loading?

Imagina que tienes una tabla de Usuarios y cada usuario tiene Pedidos. Si quieres mostrar una lista de 10 usuarios y los pedidos que ha realizado cada uno:
* Sin Eager Loading (Lazy Loading): Se realiza 1 consulta para obtener los 10 usuarios. Luego, por cada uno de esos 10 usuarios, la aplicación ejecuta 1 consulta adicional para buscar sus pedidos. Esto genera un total de 11 consultas (1 + 10).
* Con Eager Loading: La aplicación solicita a la base de datos que traiga a los usuarios y sus pedidos en una sola operación combinada (usando un comando como .Include() o with()). El resultado es exactamente 1 sola consulta.