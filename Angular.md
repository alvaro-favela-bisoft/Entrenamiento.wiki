Es un framework web de codigo abierto desarrollado y mantenido por Google. Se utiliza principalmente para crear aplicaciones web rapidas, escalables y complejas de una sola pagina(SPA). Esta contruido sobre typeScript.

# Componentes.

Son las pieza fundamentales de la interfaz de usuario en Angular. Cada componente controla una parte especifica de la pantalla y consta de tres elementos principales:

* Una plantilla (HTML) que define lo que ve el usuario
* Una clase (TypeScript) que contiene la logica y los dato.
* Unos estilos (CSS) que define el diseño visual.

# Directivas.

Las directivas son las clases que permite añadir un nuevo comportamiento a los elementos del DOM(Document Object Model) en tus plantillas. Se divides en tres tipos principales:

1. Componentes: Son, de hecho, directivas que tienen su propia plantilla asociada.
1. Directivas estructurales: Modifican la estructura del DOM añadiendo o eliminando elementos (ejemplos: `*ngIf`, `*ngFor`).
1. Directivas de atributo: Modifican la apariencia o el comportamiento de un elemento existente sin cambiar su estructura(ejemplo: `[ngClass]`, `[ngStyle]`).

# Pipes.

Los pipes se utilizan en el HTML para transformar y dar formato a los datos antes de mostrarlo al usuario. Son reutilizados y no alteran el valor original de los datos en tu codigo, solo la forma en que se presentan. Ejemplo comunes incluyen transformar text a mayusculas `uppercase`, `date`, `currency`.