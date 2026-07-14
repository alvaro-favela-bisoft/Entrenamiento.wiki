# ¿Que es?

Es un mapeador de objetos, es una herramienta que automatiza la transferencia de datos de un tipo de clase a otro. Se usa principalmente para transformar entidades de base de datos en modelos expuestos al cliente (DTOs) sin tener que escribir código repetitivo para copiar propiedad por propiedad.

## En el ecosistema de .NET, existen tres librerías principales para realizar esta tarea:

* AutoMapper: Es la más veterana y popular. Funciona mediante convenciones, copiando automáticamente propiedades que tienen el mismo nombre.
* Mapperly: Una alternativa moderna de alto rendimiento que genera el código de mapeo en tiempo de compilación utilizando Source Generators.
* Mapster: Conocida por ser extremadamente rápida y eficiente, convirtiéndose en una de las mejores opciones para reemplazar a AutoMapper.