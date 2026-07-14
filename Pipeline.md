En el desarrollo de software, un pipeline (o canalización) es una línea de producción automatizada. Toma el código fuente escrito por los programadores y lo traslada de forma segura y repetible a través de distintas fases —como compilación, pruebas y despliegue— hasta que llega al usuario final.

## Los pipelines suelen dividirse en dos enfoques principales según su uso:

### 1. Pipeline de CI/CD (Integración y Despliegue Continuos)

Es el más común en desarrollo web y de aplicaciones. Su objetivo es automatizar la entrega de software para evitar errores manuales y acelerar los lanzamientos. Las etapas típicas de este flujo son:

* Integración Continua (CI): Cada vez que un desarrollador guarda o sube su código, el pipeline lo compila automáticamente y ejecuta pruebas unitarias para asegurar que los nuevos cambios no rompan funcionalidades existentes.
* Entrega Continua (CD): Una vez que el código pasa las pruebas, el pipeline empaqueta la aplicación (por ejemplo, creando una imagen Docker) y la prepara para ser desplegada.
* Despliegue Continuo (CD): El pipeline coloca automáticamente la nueva versión del software en los servidores de producción para que esté disponible inmediatamente para los usuarios.

### 2. Pipeline de Datos (Data Pipelines)

Se enfoca exclusivamente en el flujo de información, muy utilizado en Big Data y proyectos de Inteligencia Artificial. Sus etapas se resumen en las siglas ETL:

* Extracción: Recopila datos en bruto desde diversas fuentes (bases de datos, APIs, archivos).
* Transformación: Limpia, filtra, valida y formatea los datos para que sean compatibles con el destino final.
* Carga: Guarda la información procesada en un almacén de datos (Data Warehouse) o base de datos centralizada para su posterior análisis.

