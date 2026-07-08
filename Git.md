# Git Flow

Es un modelo estructurado de ramificación para Git, ideal para proyectos con ciclos de lanzamiento programados. Utiliza dos ramas principales de larga duración (main para producción y develop para integración), y ramas temporales para desarrollar nuevas funciones (feature/), preparar lanzamientos (release/) y solucionar errores urgentes (hotfix/)

## Ramas Principales

* **main:** Almacena el código listo y desplegado en producción.
* **develop:** Es la rama central donde se integran todas las nuevas funciones en desarrollo.

## Ramas de Soporte

* feature/*: Creadas a partir de develop para construir nuevas funcionalidades. Al terminar, se fusionan de nuevo en develop.
* release/*: Creadas a partir de develop cuando se prepara una nueva versión. Permite hacer pruebas finales y correcciones menores antes de pasar a main y develop.
* hotfix/*: Creadas a partir de main para solucionar errores críticos en producción de manera inmediata. Se fusionan tanto en main como en develop.

## Flujo

feature

↓

develop

↓

release

↓

main

# Nomenclatura de ramas

La nomenclatura de ramas en desarrollo de software (especialmente en Git) es un estándar que permite organizar los flujos de trabajo. La estructura más recomendada y adoptada por equipos es usar minúsculas, separar palabras con guiones y usar prefijos descriptivos seguidos del ID del ticket y una breve descripción.

`tipo/issue-descripcion`

## Buenas Prácticas y Convenciones

Es fundamental seguir ciertas reglas al nombrar las ramas.

* Minúsculas y guiones: Utiliza únicamente caracteres alfabéticos (a-z) y números, separando las palabras con guiones. Evita espacios o caracteres especiales.
* Identificación clara: Asigna un prefijo que indique la naturaleza del cambio.

## Prefijos más comunes

* feature/ : Para nuevas funcionalidades. Ejemplo: `feature/login-google-123`
* bugfix/ o fix/ : Para corregir errores en el código existente. Ejemplo: `bugfix/boton-pago-45`
* hotfix/ : Para correcciones urgentes que deben ir directo a producción. Ejemplo: `hotfix/crash-checkout-89`
* docs/ : Exclusivo para cambios en la documentación.
* refactor/ : Para mejorar la estructura del código sin cambiar su funcionalidad.