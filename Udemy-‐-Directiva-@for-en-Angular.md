# 1. ¿Qué es @for en Angular?

La directiva @for nos permite iterar sobre colecciones directamente en la plantilla HTML. Esta sintaxis es limpia y expresiva, integrándose muy bien con los bloques de control de flujo como @if y @else. La directiva @for permite generar dinámicamente contenido en la plantilla según los elementos de una colección.

# 2. Sintaxis Básica de @for

La sintaxis básica para usar @for en Angular es la siguiente:

```html
@for (elemento of coleccion) {
<!-- Código HTML que se repite para cada elemento de la colección -->
}
```

* elemento of coleccion: Declara una variable elemento que representa el elemento actual de la iteración y coleccion es la colección sobre la que estás iterando.

# 3. Ejemplo Práctico con @for en Angular

Vamos a crear un ejemplo donde se itera sobre una lista de tareas y se muestran en la interfaz.

<img width="440" height="279" alt="image" src="https://github.com/user-attachments/assets/3070646e-23e0-437d-ae75-4800f4286eeb" />

Primero creamos el componente:

`ng g c componente-for --skip-tests`

## Componente (tareas.component.ts)

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-componente-for',
  standalone: true,
  imports: [],
  templateUrl: './componente-for.component.html',
  styleUrl: './componente-for.component.css',
})
export class ComponenteForComponent {
  tareas: string[] = ['Aprender Angular', 'Desarrollar una App', 'Aprender TypeScript'];
  agregarTarea(nuevaTarea: string): void {
    if (nuevaTarea) {
      this.tareas.push(nuevaTarea);
    }
  }
}
```

## plantilla(tarea.componente.html)

```html
<div class="container mt-5">
  <h2 class="text-center">Lista de Tareas</h2>
  <ul class="list-group w-50 mx-auto">
    @for (tarea of tareas; track tarea) {
      <li class="list-group-item text-center">{{ tarea }}</li>
    }
  </ul>
  <div class="mt-3 d-flex justify-content-center">
    <input type="text" #tareaInput class="form-control mb-2 w-50" placeholder="Nueva tarea" />
  </div>
  <div class="d-flex justify-content-center">
    <button class="btn btn-primary w-50" (click)="agregarTarea(tareaInput.value); tareaInput.value = ''">Agregar Tarea</button>
  </div>
</div>
```

