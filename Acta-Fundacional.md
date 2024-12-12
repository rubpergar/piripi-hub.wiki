## Participantes
## Índice
## Gestión de conflictos
## Políticas de mensajes de commit

Para mantener un historial de commits claro, organizado y consistente, se establece el uso obligatorio del estándar Conventional Commits. Este sistema asegura que los mensajes de commit sean descriptivos y fáciles de entender, facilitando tanto el trabajo en equipo como la automatización de procesos.

### Formato de los Mensajes de Commit

`<tipo>[alcance opcional]: <descripción corta>`

`[cuerpo opcional]`

`[nota de pie opcional]`

### Componentes del Mensaje

1. **Tipo:** El tipo es obligatorio y describe la categoría del cambio realizado. Los valores permitidos son:

    `feat`: Incorporación de una nueva funcionalidad.
    `fix`: Corrección de errores o bugs.
    `docs`: Cambios relacionados con documentación (e.g., README, comentarios).
    `style`: Cambios en el formato, espacios, puntos y comas, etc., que no afectan el código funcional.
    `refactor`: Cambios que mejoran el código sin alterar su comportamiento (e.g., refactorización).
    `test`: Adición o modificación de pruebas.
    `chore`: Cambios en tareas de mantenimiento o configuración (e.g., actualizaciones de dependencias).
    `perf`: Mejoras en el rendimiento.
    `ci`: Cambios en los procesos de integración continua.
    `build`: Cambios que afectan el sistema de construcción o dependencias externas.

2. **Alcance** (Opcional): Indica la parte específica del proyecto que se ve afectada. Ejemplo: feat(api):.

3. **Descripción Corta:** Una frase breve y concisa que describa el cambio realizado.

4. **Cuerpo del Commit** (Opcional)**:** Explicación detallada del cambio, incluyendo razones y contexto, si es necesario.

5. **Nota de Pie** (Opcional): Utilizada para referencias especiales como BREAKING CHANGE (cuando un cambio introduce incompatibilidades).

## Enumeración de los WorkItems
A cada WorkItem se le ha asociado un número específico empezando desde los que poseen dificultad `High` hasta aquellos con dificultad `Low`. Excepto el WI de Fakenodo que se comunicó posteriormente y se añadió al último elemento de la lista.

1. **Search Queries:** "_As a user I want to be able to query the repo in a way that allows me to bring me a set of models, or even download them all."_

2. **Advanced Filtering:** "_As a user I want to filter by number of features, number of products, etc. to obtain datasets according to my needs._"

3. **Download All:** "_As a user, I want a ‘Download all’ button somewhere that downloads ALL datasets with ALL models and in ALL formats._"

4. **Rate datasets / models:** "_As a user I want to be able to rate the datasets and/or feature models in the repo._"

5. **View User Profile:** "_As a user I want to be able to click on a profile and see his uploaded datasets._"

6. **Remember my password:** "_As a user, I want to remember my password._"

7. **Fakenodo**

## Política de ramificación

Con el objetivo de mantener un flujo de trabajo organizado y eficiente en el desarrollo del proyecto, se establece la siguiente política de ramificación:

### 1. **Rama por WorkItem**

Por cada WorkItem se creará una rama específica.

El nombre de la rama seguirá esta estructura: `WIn-NombreWorkItem` siendo **n** el número del WorkItem asociado anteriormente.

Una vez finalizado, probado y sus resultados sean positivos, la rama asociada al WorkItem será cerrada mediante un Pull Request (PR) hacia la rama `develop`.

### 2. **Rama por Incidencia**

Una vez las ramas correspondiente a los distintos WorkItems se hayan cerrado y surja alguna incidencia con alguno de ellos se creará una rama específica para resolverlo.

Para cada incidencia reportada, se creará una rama específica con el siguiente formato: `issueN` siendo N el número de la incidencia reportada.

Esta rama se cerrará una vez que la incidencia esté completamente resuelta y validada.

### 3. **Rama para Gestión de Workflows**

Se dispondrá de una rama específica dedicada a la gestión de workflows (automatizaciones y configuraciones relacionadas con CI).

Los cambios en esta rama se someterán a revisiones y pruebas antes de ser integrados en ramas superiores.

### 4. **Rama para Despliegue de Docker**

Se creará una rama específica para gestionar el despliegue de Docker.

Una vez completado el despliegue de Docker y verificada su correcta operación, esta rama será cerrada.

### 5. **Rama Develop**

La rama develop servirá como el punto de integración para todos los cambios implementados y aprobados.

Todos los desarrolladores deben volcar sus cambios bien implementados y probados en esta rama para que otros compañeros puedan descargarlos y trabajar con ellos.

### 6. **Rama Main**

La rama main será la rama principal del proyecto.

Cada PR mergeado a esta rama generará automáticamente una nueva release.

Solo se realizará el merge en main de cambios previamente aprobados y que hayan pasado por las etapas de desarrollo y revisión en ramas inferiores.


## Política de issues/incidencias
## Gestión del código fuente
## Pruebas automáticas
## Automatización de la entrega y despliegue
## Automatización de la integración