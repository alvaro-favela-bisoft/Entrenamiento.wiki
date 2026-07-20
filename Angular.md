Es un framework web de codigo abierto desarrollado y mantenido por Google. Se utiliza principalmente para crear aplicaciones web rapidas, escalables y complejas de una sola pagina(SPA). Esta contruido sobre typeScript.

# Componentes.

Los componentes son los bloques de construcción fundamentales de cualquier aplicación Angular. Funcionan como piezas de LEGO independientes, controlando una sección específica de la pantalla (vista). Cada uno encapsula su propia estructura visual, estilos y comportamiento lógico.
Son las pieza fundamentales de la interfaz de usuario en Angular. Cada componente controla una parte especifica de la pantalla y consta de tres elementos principales:

* Una plantilla (HTML) que define lo que ve el usuario
* Una clase (TypeScript) que contiene la logica y los dato.
* Unos estilos (CSS) que define el diseño visual.

## Cada componente consta de tres elementos principales:

* Clase TypeScript: La lógica que dicta el comportamiento del componente (manejo de datos y eventos del usuario).
* Plantilla HTML: La estructura visual que define lo que se muestra en el navegador.
* Estilos CSS: El diseño y formato aplicado exclusivamente a ese componente.

Se enlazan y configuran utilizando el decorador `@Component`, el cual incluye el selector que indica cómo utilizarlo en el HTML.

# Directivas.

Las directivas en Angular son clases que modifican el aspecto o el comportamiento de los elementos del DOM (Document Object Model). Son fundamentales para extender las capacidades del HTML, permitiéndote crear interfaces dinámicas y reutilizables. Se dividen en tres tipos principales.

* Estructurales: Alteran la estructura del DOM añadiendo, eliminando o manipulando elementos. Siempre se identifican porque llevan un asterisco (*) como prefijo. Ejemplos: ngIf (para mostrar/ocultar elementos), ngFor (para iterar listas).
* De atributo: Modifican el comportamiento o la apariencia de un elemento existente sin alterar su estructura. Ejemplos: `ngClass` (para añadir/quitar clases CSS) y `ngStyle`  (para aplicar estilos dinámicos).
* De componente: Son un tipo especial de directiva que incluye una plantilla (HTML) asociada. Son los bloques de construcción básicos de la interfaz de usuario en Angular.

Puedes crear tus propias directivas personalizadas usando el comando `ng generate directive <nombre>` ng generate directive <nombre> en el CLI de Angular.

Las directivas son las clases que permite añadir un nuevo comportamiento a los elementos del DOM(Document Object Model) en tus plantillas. Se divides en tres tipos principales:

1. Componentes: Son, de hecho, directivas que tienen su propia plantilla asociada.
1. Directivas estructurales: Modifican la estructura del DOM añadiendo o eliminando elementos (ejemplos: `*ngIf`, `*ngFor`).
1. Directivas de atributo: Modifican la apariencia o el comportamiento de un elemento existente sin cambiar su estructura(ejemplo: `[ngClass]`, `[ngStyle]`).

# Pipes.

Los pipes se utilizan en el HTML para transformar y dar formato a los datos antes de mostrarlo al usuario. Son reutilizados y no alteran el valor original de los datos en tu codigo, solo la forma en que se presentan. Ejemplo comunes incluyen transformar text a mayusculas `uppercase`, `date`, `currency`.