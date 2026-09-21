# 1. Crear un nuevo proyecto

Abriremos la termina de Visual Studio Code y ejecutamos el siguiente comando para crear un nuevo proyecto:

`ng new hola-mundo`

Durante la creación del proyecto, Angular CLI te preguntará si desear añadir SSR y qué estilo CSS prefieres. Puedes responder según tus preferencias. Este comando generará un nuevo proyecto Angular con standalone components por defecto.

# 2. Navegar al directorio del proyecto

Después de que se haya creado el proyecto, navega al directorio del proyecto recien creado: `cd hola-mundo`

# 3. Servir la aplicació 

Para verificar que todo está funcionando correctamente, puedes servir la aplicación utilizando el siguiente comando: `ng serve`

Esto lanzará un servidor local y tu aplicación estará disponible en `http://localhost:4200`. Abre esa URL en tu navegador para ver la aplicación en ejecución. Por defecto, verás la página de bienvenida generada por Angular.

# 4. Modificar el componente principal para mostrar "Hola Mundo"

En VSC, abre el archivo del componente principal. Dado que el proyecto se crea por
defecto con standalone components, el archivo a modificar estará ubicado en `scr/app/app.component.ts`

Modifica el archivo `app.component.ts` para que quede de la siguiente manera:

```ts
@Component({
 selector: 'app-root',
 template: `<h1>{{ title }}</h1>`,
 standalone: true
})
export class AppComponent {
 title = 'Hola Mundo con Angular';
}
```

Este cambio hará que el componente principal (`AppComponent`) muestre "Hola Mundo" en la pantalla.

# 5. Visualizar el resultado

Guardar los cambios en el archivo (activa la opción de File -Auto Save de Visual Studio para que los cambios se guarden en automático) y vuelve al navegador donde se está ejecutando la aplicación (`http://localhost:4200`)

Deberías ver "Hola Mundo con Angular"

# Conclusión:

Con esto ya hemos creado nuestro primer "Hola Mundo" utilizando la ultima versión de Angular al día de hoy utilizando standalone components.