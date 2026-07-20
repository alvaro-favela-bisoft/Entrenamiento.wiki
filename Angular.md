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

## Directivas de atributos integradas

Las directivas de atributos escuchan y modifican el comportamiento de otros elementos, atributos propiedades y componentes de HTML.

Las directivas de atributos mas comunes son las siguientes:

Directivas Comunes:

* `NgClass`: Agrega y elimina un conjunto de clases CSS.
* `NgStyle`: Agrega y elimina un conjuto de estilos HTML.
* `NgModel`: Agrega enlace de datos bidireccionales a un elemento de formulario HTML.

### NgClass

Importar NgClass en el componente.

Para usarlo `NgClass`, agreguelo a la `imports` lista de componente.

```TypeScript
import {NgClass} from '@angular/common';
@Component({
  /* ... */
  imports: [NgClass],
})
export class AppComponent {}
```

## Usando `NgClass` con una expresion

En el elemento que deseas estilizar, agrega `[ngClass]` y establecelo igual a una expresion. En este caso, `isSpecial` es un valor booleano establecido `[true]`, en `app.component.ts`. Como `isSpecial` es verdadero, `ngClass` aplica de `special`, al `<div>`.

```TypeScript
<!-- toggle the "special" class on/off with a property -->
<div [ngClass]="isSpecial ? 'special' : ''">This div is special</div>
```

## Utilizando `NgClass` con un metodo.

1. Para usarlo `NgClass` con un metodo, agreguelo a la clase del componente. En el siguiente ejemplo, `setCurrentClasses()` se establece la propiedad `currentClasses` con un objeto que agrega o elimina tres segun el `true` estado `flase` de otras tres propiedades del componente.

Cafa clase del objeto es un nombre CSS. si una clave es `true`, `ngClass` agregra la clase. Si una clave es `false`, `ngClass` elimine, la clase.

```TypeScript
currentClasses: Record<string, boolean> = {};
  /* . . . */
  setCurrentClasses() {
    // CSS classes: added/removed per current state of component properties
    this.currentClasses = {
      saveable: this.canSave,
      modified: !this.isUnchanged,
      special: this.isSpecial,
    };
  }
```

1. En la plantilla, agregue la `ngClass` Vinculacion de propiedades para `currentClasses` establecer las clases del elemento: 

```TypeScript
<div [ngClass]="currentClasses">This div is initially saveable, unchanged, and special.</div>
```

Para este caso de uso, Angular aplica las clases en la inicializacion y en caso de cambios causados por la reasignacion del currentClasses objeto. El ejemplo completo llama `setCurrentClasses()` inicialmente `ngOnInit()` cuando el usuario hace clic en el `Refresh` `currentClasses()` boton. Estos pasos no son necesarios para implementar `ngClasses`.

## Establecer estilos en linea con `NgStyle`

Importar `NgStyle` en el componente

para usarlo `NgStyle`, agreguelo a la `imports` lista del componente

```componente.ts
import {NgStyle} from '@angular/common';
@Component({
  /* ... */
  imports: [NgStyle],
})
export class AppComponent {}
```

Se utiliza `NgStyle` para establecer varios estilos en linea simultaneamente, en funcion del estado del componente. 

1. Para usarlo `NgStyle` , agregue un metodo a la clase del componente. 

En el siguiente ejemplo, `setCurrentStyle()`, se estable la propiedad `currentStyle` con objeto que define tres estilos, basados en el estado de otras tres propiedades del componente.

```componente.ts
currentStyles: Record<string, string> = {};
  /* . . . */
  setCurrentStyles() {
    // CSS styles: set per current state of component properties
    this.currentStyles = {
      'font-style': this.canSave ? 'italic' : 'normal',
      'font-weight': !this.isUnchanged ? 'bold' : 'normal',
      'font-size': this.isSpecial ? '24px' : '12px',
    };
  }
```

1. Para establecer los estilos del elemento, agregue un `ngStyle` enlace de propiedad a  `currentStyle`. 

```HTML
<div [ngStyle]="currentStyles">
  This div is initially italic, normal weight, and extra large (24px).
</div>
```

Para este caso de uso, Angular aplica los estilos al inicializarse y en caso de cambios. Para ello, el ejemplo llama `setCurrentStyles()` inicialmente con `ngOnInit()` y cuando las propiedades dependientes cambian al hacer clic en un boton. Sin embargo, estos pasos no son necesarios para su implementacion `ngStyle` por si solos.

# Pipes.

Son operadores especiales en las expresiones de plantilla de angular que permiten tranformar datos de forma declarativa en la plantilla. Las pipes permiten declarar una funcion de transformacion una sola vez y luego esa transformacion una sola vez y luega usar esa transformacion en varias plantillas. Las pipes de angular usan el caracter de barra vertical (`|`), inspirado en la Unix pipe.

Los pipes se utilizan en el HTML para transformar y dar formato a los datos antes de mostrarlo al usuario. Son reutilizados y no alteran el valor original de los datos en tu codigo, solo la forma en que se presentan. Ejemplo comunes incluyen transformar text a mayusculas `uppercase`, `date`, `currency`.


Ejemplo de que utiliza algunas de las funcioes integradas que propociona angular:

```TypeScript
import {Component} from '@angular/core';
import {CurrencyPipe, DatePipe, TitleCasePipe} from '@angular/common';
@Component({
  selector: 'app-root',
  imports: [CurrencyPipe, DatePipe, TitleCasePipe],
  template: `
    <main>
      <!-- Transform the company name to title-case and
       transform the purchasedOn date to a locale-formatted string -->
      <h1>Purchases from {{ company | titlecase }} on {{ purchasedOn | date }}</h1>
      <!-- Transform the amount to a currency-formatted string -->
      <p>Total: {{ amount | currency }}</p>
    </main>
  `,
})
export class ShoppingCart {
  amount = 123.45;
  company = 'acme corporation';
  purchasedOn = '2024-07-08';
}
```

Cuando angular renderiza el componente, se asegura de que el formato de fecha y la moneda adecuados se basen en la configuracion regional del usuario. Si el usuario se encuentra en USA, se renderiza lo siguiente:

```HTML
<main>
  <h1>Purchases from Acme Corporation on Jul 8, 2024</h1>
  <p>Total: $123.45</p>
</main>
```
## Built-in Pipes

Angular incluye un conjunto de pipes integrados en el `@angular/common` paquete:

* `AsyncPipe` = Lee el valor de un `Promise` o un RxJS `Observable`
* `CurrencyPipe` = Transforma un numero en una cadena de texto que representa una moneda, formateada segun las reglas de la configuracion regional.
* `DatePipe` = Formatea un `Date` valor segun lass reglas de configuracion regional.
* `DacimalPipe` = Transforma un numero en una cadena de texto con un punto decimal, formateada segun las reglas de la configuracion regional.
* `I18nPluralPipe` = Asigna un valora de una cadena que lo pluraliza segun las reglas de configuracion regional.
* `I18nSelectPipe` = Asigna una clase a un selector personalizado que devuelve el valor deseado.
* `JsonPipe` = Transforma un objeto en una representacion de cadena mediante `JSON.stringify`.
* `KeyValuePipe` = Transforma un objeto o mapa en una matriz de pares clave-valor.
* `LowerCasePipe` = Transforma el texto a minusculas.
* `PercentPipe` = Transforma un numero en una cadena de porcentaje, formateada segun las reglas de la configuracion regional.
* `SlicePipe` = Crea una nueva matriz o cadena que contiene un subconjunto (segmento) de los elementos.
* `UpperCasePipe` = Transforma el texto a mayusculas. 

