# piripi-hub
- Grupo 1
- Curso escolar: 2024/2025
- Asignatura: Evolución y gestión de la configuración

# Miembros del grupo
- [Alors Romero, Daniel](https://github.com/DanielAlors)
- [Baños Botón, José Ramón](https://github.com/Joserra24)
- [Nunes Ruiz, Javier](https://github.com/javiernr02)
- [Pérez Garrido, Rubén](https://github.com/rubpergar)
- [Rus Morales, Sonia María](https://github.com/SoniaRM)
- [Sánchez Márquez, Julia](https://github.com/juliasxez)

# Resumen de total de reuniones empleadas en el equipo
- Total de reuniones: 11
- Total de reuniones presenciales: 6
- Total de reuniones virtuales: 5
- Total de tiempo empleado en reuniones presenciales: 8 horas
- Total de tiempo empleado en reuniones virtuales: 7 horas y 30 minutos

# Actas de acuerdos de las reuniones en las que se tomaron decisiones importantes
## ACTA 2024-01
- Asistentes: Daniel Alors Romero, José Ramón Baños Botón, Javier Nunes Ruiz, Rubén Pérez Garrido, Sonia María Rus Morales, Julia Sánchez Márquez 
- Acuerdos tomados:
  - Acuerdo 2024-01-01: Autorización para el uso del código desarrollado por todos los miembros del grupo Piripi-hub de la asignatura Evolución y Gestión de la Configuración. La decisión se basa en la premisa de tener un proyecto más completo, resaltando el beneficio de reutilizar el código y los conocimientos entre los integrantes del grupo.
  - Acuerdo 2024-01-02: Compromiso de repartir equitativamente todas las actividades para mantener una carga de trabajo igualitaria entre los miembros. Se permitirá que, en momentos puntuales, algún integrante asuma una mayor carga de trabajo por voluntad propia o para obtener mejores resultados, pero se buscará compensar esa carga en futuras entregas.
  - Acuerdo 2024-01-03: Todos los integrantes desempeñarán tanto tareas de desarrollo como tareas de documentación. No se permitirá dividir al equipo en roles exclusivos de documentación o desarrollo.
  - Acuerdo 2024-01-04: Una vez aceptadas las tareas por los integrantes, no se permitirá retrasos, desentendimientos o negativa a realizarlas. El incumplimiento conllevará sanciones, que podrán incluir mayor carga de trabajo en otros entregables o incluso la expulsión del grupo, siempre en coordinación con el profesorado.
  - Acuerdo 2024-01-05: Compromiso de todos los integrantes de realizar y finalizar el proyecto con, al menos, la nota mínima establecida.
  - Acuerdo 2024-01-06: En caso de que algún integrante decida abandonar el grupo, los demás integrantes se comprometen a comunicarlo al profesorado o coordinador para buscar una solución que permita cumplir con el alcance del proyecto. Se intentará mantener todos los WIs fijados, y de no ser posible, se eliminará un WI Low.
  - Acuerdo 2024-01-07: Acuerdo para la [política de commits](https://github.com/rubpergar/piripi-hub/wiki/Acta-Fundacional#4-pol%C3%ADticas-de-mensajes-de-commit)
  - Acuerdo 2024-01-08: Acuerdo para la [política de ramas](https://github.com/rubpergar/piripi-hub/wiki/Acta-Fundacional#6-pol%C3%ADtica-de-ramificaci%C3%B3n)
  - Acuerdo 2024-01-09: Acuerdo para la [política de issues/incidencias](https://github.com/rubpergar/piripi-hub/wiki/Acta-Fundacional#7-pol%C3%ADtica-de-issuesincidencias)

## ACTA 2024-02
- Asistentes: Daniel Alors Romero, José Ramón Baños Botón, Javier Nunes Ruiz, Rubén Pérez Garrido, Sonia María Rus Morales, Julia Sánchez Márquez 
- Acuerdos tomados:
  - Acuerdo 2024-02-01: Se decide que el despliegue del render del proyecto se realizará desde la rama develop en lugar de la rama main. Esta decisión se toma con el objetivo de evitar un ciclo de vida iterativo y optar por un enfoque de desarrollo continuo. Al emplear la rama develop como principal para el despliegue, el equipo busca adaptarse mejor a los objetivos del proyecto y optimizar el flujo de trabajo. La rama main queda descartada para este fin en el contexto del despliegue.

## ACTA 2024-03
- Asistentes: Daniel Alors Romero, José Ramón Baños Botón, Javier Nunes Ruiz, Rubén Pérez Garrido, Sonia María Rus Morales, Julia Sánchez Márquez 
- Acuerdos tomados:
  - Acuerdo 2024-03-01: Se establece la creación de un workflow de migraciones para resolver problemas de conflictos entre versiones. En caso de que dos migraciones entren en conflicto, se creará una nueva versión que combine ambas migraciones conflictivas. Este archivo combinado será subido como una nueva migración, asegurando la integridad y continuidad del desarrollo del proyecto.

## ACTA 2024-04
- Asistentes: Daniel Alors Romero, José Ramón Baños Botón, Javier Nunes Ruiz, Rubén Pérez Garrido, Sonia María Rus Morales, Julia Sánchez Márquez 
- Acuerdos tomados:
  - Acuerdo 2024-04-01: Para garantizar la privacidad de los contenidos que suben los usuarios, se acuerda implementar una funcionalidad que permita a cada usuario decidir si desea privatizar su cuenta. En caso de optar por privatizarla, otros usuarios no podrán acceder a la información del perfil del usuario en cuestión. Con esta medida, se busca ofrecer una experiencia más segura y personalizada para el usuario final, asegurando que su información no sea accesible sin su consentimiento. Este acuerdo está vinculado al WI5 "View User Profile".

## ACTA 2024-05
- Asistentes: Daniel Alors Romero, José Ramón Baños Botón, Javier Nunes Ruiz, Rubén Pérez Garrido, Sonia María Rus Morales, Julia Sánchez Márquez 
- Acuerdos tomados:
  - Acuerdo 2024-05-01: Se discutió la posibilidad de crear un hook para controlar las migraciones. Sin embargo, el equipo decidió no implementar esta solución, ya que los hooks están principalmente orientados al trabajo en local, lo cual no se alinea con el objetivo de fomentar el trabajo remoto y los despliegues en diferentes entornos. En su lugar, se acordó implementar un workflow que cubriera esta necesidad de manera más adecuada y flexible.