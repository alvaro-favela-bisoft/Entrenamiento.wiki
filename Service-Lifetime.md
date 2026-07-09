# Inyección de Dependencias 
La Inyección de Dependencias (Dependency Injection o DI) es un patrón de diseño que consiste en proporcionar a una clase los objetos o servicios que necesita para funcionar, en lugar de que la propia clase los cree. En ASP.NET Core, esto se realiza mediante un contenedor de servicios que administra la creación y el ciclo de vida de las dependencias.

Su principal objetivo es reducir el acoplamiento entre las clases, facilitando el mantenimiento, las pruebas y la reutilización del código.

En la inyección de dependencias, Singleton, Scoped y Transient definen el ciclo de vida de un servicio; es decir, cuándo el contenedor crea una nueva instancia y durante cuánto tiempo se reutiliza.

# Singleton

Se crea una única instancia la primera vez que se solicita y se reutiliza en todas las peticiones y usuarios. Úsalo para servicios que no almacenan estado o para configuraciones globales.

## Características

* Existe una única instancia.
* Comparte datos entre todos los usuarios.
* Reduce el consumo de memoria.
* Muy rápido porque no crea objetos constantemente.
* Debe ser thread-safe (seguro para múltiples hilos).

Cuándo utilizar Singleton

## Es recomendable para servicios que:

* Configuración de la aplicación.
* Registro de logs.
* Servicios de configuración.
* Clientes HTTP reutilizables.
* Servicios sin estado o con estado compartido controlado.

# Scoped

Un servicio Scoped crea una instancia por cada petición HTTP. Todos los componentes que utilizan ese servicio durante la misma solicitud comparten la misma instancia, pero cada nueva petición obtiene una diferente.

## Características
* Una instancia por request.
* No comparte datos entre usuarios.
* Muy utilizado en aplicaciones web.
* Ideal para acceso a bases de datos.

## Cuándo utilizar Scoped
* Entity Framework.
* Unit of Work.
* Repository.
* Servicios de negocio.
* Manejo de sesiones.
* Servicios relacionados con una petición específica.

# Transient 

Un servicio Transient crea una nueva instancia cada vez que el servicio es solicitado. No importa si la solicitud proviene de la misma petición HTTP o de otra; siempre se genera un objeto nuevo.

## Características
* Nueva instancia en cada inyección.
* No comparte estado.
* Muy útil para servicios ligeros.

## Cuándo utilizar Transient

* Envío de correos.
* Generación de reportes.
* Conversión de archivos.
* Validaciones.
* Cálculos.
* Servicios sin estado y de corta duración.