# Crear un Nuevo Proyecto Angular

* Navegar al Directorio de Trabajo:
   * En la terminal integrada de Visual Studio Code, navega al directorio donde deseas crar tu nuevo proyecto. Puedes usar el siguiente comando para cambiar de directorio: `cd ruta/del/directorio`
<img width="376" height="99" alt="image" src="https://github.com/user-attachments/assets/1a391c77-c8d4-4d2f-a637-ad922172806b" />

* Crear el proyecto Angular:
   * Una vez que estés en el directorio deseado, ejecuta el siguiente comando para crear un nuevo proyecto Angular: `ng new nombre-del-proyecto`
   * Reemplaza nombre-del-proyecto con el nombre que desees para tu proyecto.
   * Esto crea un nuevo proyecto de angular con las ultimas caracteristicas disponibles en la última versión.
   * Si deseas crear un proyecto de angular que utiliza la sintaxis clásica (Ej. Manejo de Modulos en lugar de componentes Standalone), y no las últimas características por default, entonces debes crear tu proyecto usando el siguiente comando: `ng new nombre-del-proyecto --standalone=false`.
   * El parámetro standalone=false es para hacer compatible los proyectos que crees con las versiones anteriores de angular. Si deseas usar la ultimas características de Angular por default (como componentes standalone) entonces puedes evitar el uso de este parámetro.

<img width="484" height="85" alt="image" src="https://github.com/user-attachments/assets/493181b4-dbb9-466b-bd61-028f330227b0" />


* Configuración del Proyecto:
   * Angualar CLI te hará algunars preguntas para configurar tu proyecto: Would you like to share pseudonymous usage data about this project with the Angular Team at Google under Google's Privacy Policy at https://policies.google.com/privacy. For more details and how to change this setting, see https://angular.dev/cli/analytics. (y/N) Proporciona: N

* Estilo de hojas de estilo: Selecciona el formato de hojas de estilo
que prefieras (CSS, SCSS, SASS, etc.). Ej. Selecciona CSS (con las
flechas hacia arriba o hacia abajo) y da enter.

<img width="658" height="244" alt="image" src="https://github.com/user-attachments/assets/891278d8-e17c-429d-86b2-f95cb41e5052" />

* Do you want to enable Server-Side Rendering (SSR) and Static Site
Generation (SSG/Prerendering)? (y/N). De momento no necesitamos
agregar esta característica, por lo tanto proporciona N. 

<img width="858" height="144" alt="image" src="https://github.com/user-attachments/assets/dea8ff03-4d5d-4c9b-805e-fdceedd1acbe" />

* ¿Deseas agregar Angular routing?: Si te pregunta por esta opción,
esto permite agregar usar rutas en tu aplicación (navegación entre
diferentes páginas o componentes). De momento proporciona N.
Por default se agrega Angular routing a tus proyectos, así que puede
ser que en las últimas versiones ya no te pregunta por esta opción.

* Por ultimo te va preguntar si desear algun agnete de IA:

<img width="749" height="272" alt="image" src="https://github.com/user-attachments/assets/b73fffbb-8756-4202-a419-c5749cf4fcb0" />


1. Angular CLI Genere el Proyecto:
   * Angular CLI generá el proyecto y descargará las dependencias necesarias. Esto puede tardar unos minutos.
1. Abrir el Proyecto en Visual Studio Code:
   * Si no lo has hecho ya, abre VSC y selecciona File > Open Folder...
   * Navega a la carpeta del proyecto que acabas de crear y ábrela.
1. Ejecutar el proyecto Angular.
   * Iniciar el servidor de Desarrollo:
     * Con el proyecto abierto en Visual Studio Code, abre la terminal integrada(Ctrl + o Cmd + en macOS).
     * Ejecuta el siguiente comando para iniciar el servidor de desarrollo:  `ng serve`
     * Angular CLI compilará la aplicación y lanzará un servidor de desarrollo en `http://localhost:4200.`
1. Ver la aplicación en el Navegador:
   * Una vez que el servidor de desarrollo esté ejecutandose, abre tu navegador y visita `http://localhost:4200`
   * Deberías ver la aplicación Angular por defecto, con una pantalla de bienvenida de Angualar.
1. Monitoreo de Cambios:
   * El servidor de desarrollo continuará ejecutandose y observará cualquier cambio que realices en el código. Cualquier modificación se reflejará automáticamente en el navegador sin necesidad de recargar la página.
1. Editar y personalizar tu proyecto:
   * Abre src/app/app.component.html en el editor de Visual Studio Code.
   * Modifica el contenido de este archivo para cambiar lo que se muestra en la
página principal de tu aplicación Angular
   * Guarda los cambios y observa cómo se actualiza automáticamente en el
navegador
1. Agregar nuevos componentes:
   * Puedes agregar nuevos componentes a tu proyecto utilizando Angular CLI.
Por ejemplo, para crear un nuevo componente llamado mi-componente: `ng generate component mi-componente`
   * Esto creará un nuevo componente y lo registrará automáticamente en tu aplicación.

# Conclusión:

Con esto hemos creado y ejecutado con éxito un proyecto angular utilizando Visual Studio Codo, este editor de codigo nos proporcionara todas las herramientas necesarias para escribir, depurar y gestionar tu código de manera eficiente, así que estamos listos para empezar a trabajar con Angular.