# Flujo de una aplicación Angular

1. Configuración Inicial
   * **package.json:** Define las dependencias del proyecto y scripts esenciales. Es el archivo que gestiona la instalación de todos los paquetes necesarios a través de `npm install`.
   * **angular.json:** Este archivo siendo fundamental para la configuración del proyecto, incluyendo detalles sobre la compilación, los entornos, y la estructura de archivos.

1. Bootstrap de la Aplicación
   * **main.ts:** Este archivo sigue siendo el punto de entrada de la aplicación. Sin embargo, en lugar de hacer bootstrap a un módulo (`AppModule`) como se hace con aplicaciones basadas en Módulos, ahora se hace directamente a un componente standalone. El código podría verse así:

```ts
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppComponent } from './app/app.component';
platformBrowserDynamic().bootstrapComponent(AppComponent)
.catch(err => console.error(err));
```
   * Aquí, `AppComponent` es un standalone component que se usa para arrancar la aplicación directamente, eliminando la necesidad de un módulo raíz (App Module).

3. Componente Standalone Principal
   * **app.componetn.ts:** Este componente raíz de la aplicación. Dado que es un standalone component, se define con standalone: true y se importa directamente en `main.ts` Su selector (`<app-root>`) se utiliza en `index.html` para renderizar la aplicación.

```ts
import { Component } from '@angular/core';
@Component({
selector: 'app-root',
standalone: true,
templateUrl: './app.component.html',
styleUrls: ['./app.component.css'],
imports: [/* otros componentes o módulos standalone */]
})
export class AppComponent {
title = 'Mi Aplicación Angular';
}
```

4. Renderizado en el Navegador
   * **Carga Inicial:** El navegador carga el archivo `index.html`, que contiene el elemento `<app-root>`. Angular lo reemplaza con el contenido del `AppComponent`.
   * **Angular CLI:** Utilizando `ng serve`, Angular CLI compila la aplicación, convirtiendo TypeScript en JavaScript, y sirve la aplicación en un servidor de desarrollo.
   * **Rutas y Navegación:** Las rutas siguen funcionando de manera similar, pero ahora pueden ser definidas dentro de los standalone components o en un archivo de configuración de rutas.

5. Ciclo de vida de los componentes

* **Creación:** Los componentes standalone son instanciados y preparados para su renderizado.
* **Inicialización:** Los hooks de ciclo de vida (`ngOnInit`, etc) se ejecutan para configurar los componentes. La mayoría de estos métodos(hooks) se ejecutan de manera automática por Angular.
* **Detección de Cambios:** Angular monitorea los cambios en los datos vinculados a la vista y actualiza el DOM en consecuencia.
* **Destrucción:** Los componentes que ya no son necesarios se eliminan del DOM, y Angualar limpia los recursos asociados.

6. Archivos Opcionales
* **polyfills.ts:** Este archivo asegura la compatibilidad con navegador más antiguos, permitiendo que la aplicación funcione en entornos más diversos.
* **Styles.css:** Aquí se define los estilos globales que se aplican a toda la aplicación.

## Diagrama Conceptual del Flujo de Ejecución para Standalone Components

El siguiente diagrama conceptual ilustra cómo funciona el flujo de una aplicación Angular 18 utilizando standalone components:

```
.json + angular.json (Configuración Inicial)
 |
 main.ts (Punto de entrada)
 |
 bootstrapComponent(AppComponent)
 |
 AppComponent (Componente raíz standalone)
 |
 index.html (Renderiza <app-root>)
 |
 Angular CLI (Compila y sirve la app)
 |
 Browser (Carga y Renderizado)
 |
 Componente -> Servicio -> Rutas
 |
 Ciclo de Vida de Componentes
```

Este flujo actualizado refleja el enfoque más modular y directo de Angular, donde se elimina los módulos tradicionales en favor de standalone components, permitiendo una estructura más ligera y sencilla para aplicaciones.