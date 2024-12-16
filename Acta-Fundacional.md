## 1. Participantes

- ALORS ROMERO, DANIEL
- BAÑOS BOTÓN, JOSÉ RAMÓN
- NUNES RUIZ, JAVIER
- PEREZ GARRIDO, RUBÉN
- RUS MORALES, SONIA MARÍA
- SÁNCHEZ MÁRQUEZ, JULIA

## 2. Índice

1. [Participantes](#1-participantes)
2. [Índice](#2-índice)
3. [Gestión de conflictos](#3-gestión-de-conflictos)
4. [Políticas de mensajes de commit](#4-políticas-de-mensajes-de-commit)
5. [Enumeración de los WorkItems](#5-enumeración-de-los-workitems)
6. [Política de ramificación](#6-política-de-ramificación)
7. [Política de issues/incidencias](#7-política-de-issuesincidencias)
8. [Gestión del código fuente](#8-gestión-del-código-fuente)
9. [Pruebas Automáticas](#9-pruebas-automáticas)
10. [Automatización de la entrega y despliegue](#10-automatización-de-la-entrega-y-despliegue)
11. [Automatización de la integración](#11-automatización-de-la-integración)
12. [Plantilla PR](#12-plantilla-pr)
13. [Plantilla Issues](#13-plantilla-issues)

## 3. Gestión de conflictos


## 4. Políticas de mensajes de commit

Para mantener un historial de commits claro, organizado y consistente, se establece el uso obligatorio del estándar Conventional Commits. Este sistema asegura que los mensajes de commit sean descriptivos y fáciles de entender, facilitando tanto el trabajo en equipo como la automatización de procesos.

### Formato de los Mensajes de Commit

`<tipo>[alcance opcional]: <descripción corta>`

`[cuerpo opcional]`

`[nota de pie opcional]`

### Componentes del Mensaje

1. **Tipo:** El tipo es obligatorio y describe la categoría del cambio realizado. Los valores permitidos son:

    - `feat`: Incorporación de una nueva funcionalidad.
    - `fix`: Corrección de errores o bugs.
    - `docs`: Cambios relacionados con documentación (e.g., README, comentarios).
    - `style`: Cambios en el formato, espacios, puntos y comas, etc., que no afectan el código funcional.
    - `refactor`: Cambios que mejoran el código sin alterar su comportamiento (e.g., refactorización).
    - `test`: Adición o modificación de pruebas.
    - `chore`: Cambios en tareas de mantenimiento o configuración (e.g., actualizaciones de dependencias).
    - `perf`: Mejoras en el rendimiento.
    - `ci`: Cambios en los procesos de integración continua.
    - `build`: Cambios que afectan el sistema de construcción o dependencias externas.

2. **Alcance** (Opcional): Indica la parte específica del proyecto que se ve afectada. Ejemplo: feat(api):.

3. **Descripción Corta:** Una frase breve y concisa que describa el cambio realizado.

4. **Cuerpo del Commit** (Opcional)**:** Explicación detallada del cambio, incluyendo razones y contexto, si es necesario.

5. **Nota de Pie** (Opcional): Utilizada para referencias especiales como BREAKING CHANGE (cuando un cambio introduce incompatibilidades).

## 5. Enumeración de los WorkItems
A cada WorkItem se le ha asociado un número específico empezando desde los que poseen dificultad `High` hasta aquellos con dificultad `Low`. Excepto el WI de Fakenodo que se comunicó posteriormente y se añadió al último elemento de la lista.

1. **Search Queries:** "_As a user I want to be able to query the repo in a way that allows me to bring me a set of models, or even download them all."_

2. **Advanced Filtering:** "_As a user I want to filter by number of features, number of products, etc. to obtain datasets according to my needs._"

3. **Download All:** "_As a user, I want a ‘Download all’ button somewhere that downloads ALL datasets with ALL models and in ALL formats._"

4. **Rate datasets / models:** "_As a user I want to be able to rate the datasets and/or feature models in the repo._"

5. **View User Profile:** "_As a user I want to be able to click on a profile and see his uploaded datasets._"

6. **Remember my password:** "_As a user, I want to remember my password._"

7. **Fakenodo**

## 6. Política de ramificación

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


## 7. Política de issues/incidencias

A continuación se describen los aspectos acordados para la gestión de tareas e incidencias, con el objetivo de organizar, priorizar y resolver problemas de manera eficiente.

### Plantilla de Issues

Es imprescindible leer detenidamente el documento “Plantilla issues” antes de comenzar a trabajar.

### Gestión de tareas

Para la gestión de tareas se utilizará el tablero kanban de GitHub disponible en la pestaña “Projects” del repositorio. En el contexto de desarrollo de software, las **tareas** son equivalentes a **issues**.

#### Prioridad

La prioridad determina el orden de realización de las tareas según su urgencia. Está relacionada con la dificultad de la tarea: a mayor dificultad, mayor prioridad, para garantizar el cumplimiento de plazos.

- High
- Medium
- Low

#### Estado

El estado refleja la situación actual de la tarea en su ciclo de vida:

- **To Do**: Tareas definidas pendientes de realizar.
- **In Progress**: Tareas en desarrollo. Al entrar en este estado, se deberá crear una rama asociada. Una misma persona no puede tener dos tareas en este estado simultáneamente.
- **In Review**: Tareas pendientes de revisión por al menos un miembro distinto al autor de la tarea. Aquí se creará la pull request asociada para aprobación y aceptación.
- **Done**: Tareas finalizadas y revisadas. Cuando se acepte la pull request, la tarea pasará automáticamente a este estado, cerrándose.

#### Tipo (label)

Las tareas se etiquetarán según su tipo:

- **enhancement**
- **test**
- **bug**
- **ci**
- **documentation**

#### Roles

- **Coordinador**: Persona encargada de la gestión de tareas y el cumplimiento de plazos.
- **Desarrollador/Documentador**: Todos los miembros del equipo desempeñarán estos roles.

### Gestión de incidencias

La gestión de incidencias se realizará mediante una plantilla que detallará la incidencia detectada, permitiendo su pronta solución. A partir de la información de la plantilla, se realizarán los pasos para reproducir el error.

Se empleará la estrategia de hipótesis-experimento para diagnosticar el origen del error. Una vez identificado, se procederá a su corrección y, tras el merge de los cambios, se analizará el proceso de resolución para mejorar la agilidad y eficacia en futuras incidencias.

> Leer detenidamente el apartado “Plantilla Issues”.

## 8. Gestión del código fuente

A continuación se describen los aspectos acordados para la gestión del código fuente del proyecto, con el objetivo de trabajar de manera homogénea, ordenada y garantizar la máxima calidad.

### Idioma

- **Inglés**: se utilizará el inglés para el código, los commits, las ramas, las issues y cualquier descripción que se realice.

### Política de versionado

Se utilizará el versionado semántico (MAJOR.MINOR.PATCH):

- **MAJOR**: Se incrementa cuando se rompe la compatibilidad con versiones anteriores.
- **MINOR**: Se incrementa cuando se añade funcionalidad compatible con la versión MAJOR actual.
- **PATCH**: Se incrementa cuando se corrigen errores en la versión MAJOR.MINOR actual.

A partir de las versiones establecidas, se crearán las tags y, posteriormente, las releases. Se espera la creación de al menos **dos releases** a lo largo del proyecto.

**Ejemplo:**
`// MAJOR.MINOR.PATCH 
2.12.7 
// 2 -> MAJOR 
// 12 -> MINOR 
// 7 -> PATCH`

Se utilizará **Conventional Commits**, una convención en el formato de los mensajes para facilitar su lectura y armonizar el historial del repositorio.

- **fix**: Indica un parche de un error, asociado con la versión PATCH del proyecto.
- **feat**: Indica la adición de una nueva funcionalidad, asociada con la versión MINOR del proyecto.
- **BREAKING CHANGE**: En el pie del commit, o usando `!` después del tipo, indica que se rompe la compatibilidad con la versión actual, asociado con la versión MAJOR del proyecto.


### Política de pull requests

- Una vez finalizados los cambios en una rama **feature**, para integrarlos en **develop**, se creará una pull request.
  - La pull request debe ser aprobada con un comentario positivo por **al menos un miembro distinto** al desarrollador de la funcionalidad.
  - Si no se aprueba, se rechazará la pull request con un comentario explicando el motivo.

- Para integrar los cambios desde **develop** a **main**, se seguirá el mismo proceso, pero deberán aprobarlo positivamente **al menos dos personas**.

> Leer detenidamente el apartado “Plantilla PR”.

Se usará GitHub y Git (integrado en Visual Studio Code) para la gestión de versiones, además como convención se usará `snake_case`.

## 9. Pruebas Automáticas

A continuación se detalla la estrategia de pruebas automáticas que se empleará para asegurar la calidad, fiabilidad y rendimiento del software en cada etapa del proyecto.

### 🎯 Objetivo

El objetivo de las pruebas automáticas es validar el correcto funcionamiento de las funcionalidades, garantizar la robustez ante situaciones adversas y asegurar una alta cobertura de código. De esta forma, se facilita la detección temprana de errores y se mejora la mantenibilidad del proyecto.

### 🧪 Tipos de Pruebas

#### 🧪 Pruebas Unitarias con Pytest

Se realizarán pruebas unitarias utilizando **pytest** para evaluar funciones y módulos individuales:

- **Casos positivos:** Verificar el comportamiento esperado bajo condiciones normales.
- **Casos negativos:** Cuando sea posible, probar situaciones de error, entradas inválidas y escenarios extremos, garantizando así la robustez del sistema.

#### 🏗️ Pruebas de Carga y Rendimiento con Locust

Con **Locust** se evaluará el rendimiento de la aplicación bajo distintas cargas de trabajo. Estas pruebas permiten identificar cuellos de botella y asegurar una experiencia fluida para el usuario final.

#### 👀 Pruebas de Interfaz con Selenium IDE

Se empleará **Selenium IDE** para validar el correcto funcionamiento y la experiencia de usuario en la interfaz gráfica. Esto incluye verificar flujos, interacciones y la usabilidad general en navegadores web.

#### 📊 Cobertura de Código con Codacy

Por cada **workitem**, se analizará la cobertura de código utilizando **Codacy**. Esta herramienta proporcionará métricas claras para identificar áreas que requieran mayor atención, asegurando así una cobertura adecuada y una mayor calidad del software.

# 10. Automatización de la entrega y despliegue

# 11. Automatización de la integración
Para mantener la calidad del código y garantizar una integración coherente a lo largo del proyecto, se utilizarán **GitHub Actions** como plataforma principal de CI/CD.

## 🎯 Objetivo

El objetivo de la automatización de la integración es **facilitar a los desarrolladores la incorporación de nuevo código**, automatizar pruebas y todos aquellos procesos repetitivos, con el fin de **trabajar con mayor agilidad y eficiencia en el desarrollo de funcionalidades**. De este modo, evitamos la introducción de errores en la rama principal (**main**) y mantenemos un flujo de trabajo fluido y seguro.

## ⚙️ Workflows

- **Validación antes de integración en main y develop:**  
  Se configurarán **workflows** que se activarán al intentar fusionar cambios en la rama **main** y **develop**, verificando la calidad del código, la ejecución correcta de las pruebas, que no haya conflictos para los demás desarrolladores y el cumplimiento de los criterios definidos antes de generar una nueva versión.

- **Cobertura con Codacy:**  
  Adicionalmente, se implementarán **workflows** para integrar **Codacy**, analizando la cobertura de código y generando reportes que ayuden a identificar áreas de mejora en cuanto a pruebas y calidad.

- **Despliegue con Docker:**  
  Para el proceso de despliegue, se emplearán **workflows** que, una vez aprobados y validados todos los cambios, construirán y publicarán las imágenes Docker necesarias. De esta forma, garantizamos un entorno de ejecución homogéneo y fácil de replicar en distintos entornos.

### 🚀 Beneficios

La automatización de la integración con GitHub Actions, junto con el análisis de cobertura de Codacy y la distribución a través de Docker, nos proporcionará un flujo de trabajo más confiable, reduciremos así la intervención manual, también se minimizarán errores y asegura entregas regulares y de calidad.

# 12. Plantilla PR
## 📝 Título de la Pull Request

Utiliza la convención de Conventional Commits para el título.  
**Ejemplo:** `feat: add auth user`

## 📄 Descripción

Proporciona una breve explicación de la Pull Request que incluya:
- ¿Qué problema o funcionalidad se está abordando?
- ¿Se han realizado pruebas? ¿Qué se ha probado? ¿Qué tipo de pruebas?
- Resumen de los cambios más importantes realizados.

**Ejemplo:**  
*Esta PR implementa la funcionalidad de autenticación de usuarios, permitiendo iniciar sesión con correo electrónico y contraseña. Este cambio es esencial para brindar seguridad y control de acceso al usuario.*  
*Se han añadido pruebas de integración para la autenticación, evaluando credenciales válidas e inválidas.*

## ➕ Contexto Adicional

Proporciona cualquier información adicional que pueda ser útil para probar los cambios realizados en la rama.

## ✔️ Lista de Verificación (a ser completada por el/los revisor(es))

- [ ] It has been verified that the application is running locally.
- [ ] It has been verified that the changes are well integrated into the application.
- [ ] It has been verified that the changes correspond to those requested in the task.
- [ ] It has been verified that the tests are executed and everything passes correctly.

## 🔗 Issues Relacionados

Referencia a los issues relacionados para facilitar el seguimiento. Utiliza palabras clave para que GitHub los cierre automáticamente si corresponde.

**Ejemplo:**  
Closes #<nº-issue>

# 13. Plantilla Issues
Esta plantilla se proporciona en formato YAML en GitHub para issues de tipo bug (incidencia) y feature (funcionalidad), disponibles para seleccionar en *Issues > New issue*.

## 📝 Título del Issue

Usar la convención de Conventional Commits para el título con el tipo entre corchetes.  
**Ejemplo:** `[feat] WI1-SearchQueries`

## 📄 Descripción

Describe en detalle el propósito del issue usando imperativo. Explica qué se necesita hacer y por qué es necesario.

**Ejemplo:**  
*Necesitamos implementar un sistema de autenticación de usuarios que permita iniciar sesión con correo electrónico y contraseña.*

## 👣 Pasos a Reproducir (para bugs)

Detalla cada uno de los pasos necesarios para reproducir el error, con el fin de que pueda resolverse de manera más ágil.

## ➕ Contexto Adicional

Proporciona cualquier información adicional que pueda ser útil para resolver la tarea o incidencia.

## 👥 Asignados y Revisores

Especifica quiénes serán los responsables de completar y revisar el issue.  
**Asignados:** `@usuario1, @usuario2`  
**Revisores:** `@usuario3`

## 📈 Prioridad

Clasifica la prioridad en el apartado “Importance” en GitHub (definido por el equipo) para que los integrantes puedan organizarse según el impacto y la urgencia. Antes de asignar la prioridad, ten en cuenta:

- ¿Qué tan crítico es para el proyecto? → Impacto  
- ¿Qué tan pronto se necesita? → Urgencia

**Niveles de prioridad:**

- 🔴 **High**: Alto Impacto - Alta Urgencia. Estas tareas afectan a múltiples áreas y requieren atención inmediata.
- 🟣 **Medium**: Bajo Impacto - Alta Urgencia. Rápidas de realizar con plazos ajustados. Se abordan después de que las de prioridad High estén controladas.
- 🟠 **Low**: Alto Impacto - Baja Urgencia. Son necesarias, pero aplazarlas no afectará gravemente el progreso general a corto plazo.

Si se trata de un workitem, se clasifican las issues de la misma forma, teniendo en cuenta también la complejidad del código:

- **Low:** Baja complejidad en el código.
- **Medium:** Complejidad moderada en el código.
- **High:** Alta complejidad en el código.

## 🏷️ Labels

Cada issue se clasificará con una de estas etiquetas:

- `bug`: Algo que no funciona como se espera.
- `ci`: Integración Continua.
- `documentation`: Mejoras o nuevas incorporaciones en la documentación.
- `enhancement`: Nueva funcionalidad o petición de mejora.
- `test`: Nuevas pruebas para validar alguna funcionalidad.
