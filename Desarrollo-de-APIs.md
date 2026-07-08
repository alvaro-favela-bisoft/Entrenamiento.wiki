# ¿Que es una API?

Es un conjunto de reglas y protocolos que permite que diferentes aplicaciones de software se comuniquen e intercambien datos entre sí. Actúa como un puente o intermediario, facilitando que un sistema utilice funciones o información de otro sin necesidad de conocer su código interno

## Ejemplos cotidianos de uso

* Aplicaciones del clima: Cuando abres una app en tu teléfono, esta utiliza una API para solicitarle los datos meteorológicos en tiempo real a una agencia especializada y mostrarlos en tu pantalla
* Iniciar sesión con Google/Facebook: En lugar de crear una cuenta nueva en una página web, la página utiliza una API de Google para verificar tu identidad y conectarte de forma segura.
* Ubicaciones y mapas: Cuando una aplicación de delivery (como Uber Eats o Rappi) te muestra un mapa y la ruta de tu pedido, utiliza la API de Google Maps para integrar esa función sin tener que construir un sistema de mapas desde cero

# ¿Que es una API Rest?

es una interfaz de software que permite a dos sistemas comunicarse a través de internet utilizando el protocolo HTTP. Funciona mediante reglas estandarizadas donde los datos se solicitan y modifican mediante verbos HTTP (como GET o POST), devolviendo respuestas ligeras en formato JSON.

## Principios Fundamentales

Para que una API sea considerada REST, debe cumplir con ciertas restricciones arquitectónicas clave:

* Cliente-Servidor: La interfaz separa la interfaz de usuario (el cliente) del almacenamiento de datos (el servidor), lo que permite que ambos evolucionen de forma independiente.
* Sin estado (Stateless): Cada petición HTTP que realiza el cliente contiene toda la información necesaria para que el servidor la procese. El servidor no guarda registro ni contexto de peticiones anteriores.
* Basada en Recursos: Toda la información o servicios se tratan como "recursos" identificables mediante una URL única (por ejemplo, /usuarios/123)

Manipulación mediante verbos HTTP: Las acciones sobre los recursos se realizan usando métodos estandarizados:
1. GET: Obtener los datos de un recurso.
1. POST: Crear un nuevo recurso.
1. PUT o PATCH: Actualizar un recurso existente.
1. DELETE: Eliminar un recurso.

# JWT

Es un estándar abierto que permite transmitir información segura y compacta entre dos partes mediante un objeto JSON. Se utiliza principalmente para la autenticación y autorización en aplicaciones web, permitiendo a un usuario mantener su sesión activa sin que el servidor necesite consultar una base de datos en cada petición.

## Funciona mediante una cadena de texto dividida en tres partes:

* Encabezado (Header): Define el tipo de token y el algoritmo criptográfico utilizado.
* Carga útil (Payload): Contiene la información relevante del usuario (como su ID o permisos).
* Firma (Signature): Cifra los datos usando una clave secreta del servidor para garantizar que el token no fue alterado por terceros.

## Se utiliza para:

* Login
* APIs
* Microservicios

# Access Token

Es una credencial digital (una cadena de caracteres única) que actúa como una llave de seguridad. Sirve para autorizar a una aplicación o usuario a acceder a recursos protegidos, permitiéndole realizar acciones específicas sin tener que revelar o ingresar sus credenciales originales constantemente.

* Autorización: Le indica al servidor qué permisos tiene el portador (conocidos como scopes o alcances), como leer información, escribir datos o realizar pagos.
* Seguridad: Se comunica mediante API en lugar de enviar tu usuario y contraseña. Además, suele tener una fecha de expiración por lo que, si es interceptado, dejará de funcionar en poco tiempo.

Login

↓

Servidor genera Access Token

↓

Cliente lo guarda

↓

Lo envía en cada petición

# API keys

Es un código alfanumérico único que actúa como una credencial digital. Permite a los desarrolladores y aplicaciones identificarse y autenticarse al conectarse con un servicio externo

## ¿Para qué sirve?

Las API Keys se utilizan para cumplir tres funciones principales:

* Autenticación: Comprueba que la aplicación o usuario que realiza la solicitud tiene permiso para utilizar el servicio.
* Control de uso y cuotas: Permite al proveedor de la API limitar cuántas peticiones puede hacer una aplicación por minuto o por mes.
* Facturación: Vincula el consumo de datos con una cuenta específica para fines de pago.

# Diferencia entre API, API Rest y API keys

Una API es el puente que permite que dos aplicaciones se comuniquen. Una API REST es un tipo específico de API que sigue reglas de diseño web estándar (usando HTTP) para intercambiar datos. Una API Key es una contraseña o credencial digital que autoriza a un programa a usar ese puente.

# Inyección de dependencias

Es un patrón de diseño que consiste en pasar los objetos o servicios que una clase necesita (sus dependencias) desde el exterior, en lugar de permitir que la propia clase los cree. Esto reduce el acoplamiento, facilita las pruebas unitarias y mejora la mantenibilidad del código.

## ¿Por qué usar la inyección de dependencias?

En la programación tradicional, si una clase necesita comunicarse con una base de datos, suele crear su propia instancia de conexión internamente. Esto crea un "acoplamiento fuerte" si la conexión cambia, debes modificar la clase. Con la inyección de dependencias, la clase simplemente declara qué necesita para funcionar (generalmente a través de su constructor), y el entorno o framework se encarga de suministrárselo.

## Ventajas principales

* Desacoplamiento: Las clases no dependen de implementaciones concretas, sino de abstracciones o interfaces.
* Pruebas más fáciles: Puedes pasar dependencias "simuladas" (mocks) para realizar pruebas unitarias fácilmente.
* Mantenimiento: Al modificar una dependencia, no tienes que alterar decenas de clases que la utilizan.