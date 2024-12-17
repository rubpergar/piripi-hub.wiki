# Indicadores del proyecto
| Miembro del equipo      | Horas | Commits | LoC   | Test | Issues | WorkItem              |
|-------------------------|-------|---------|-------|------|--------|-----------------------|
|ALORS ROMERO, DANIEL     | 52    |   44    | 1186  | 8    |  8     |  Rate Datasets        |
|BAÑOS BOTÓN, JOSÉ RAMÓN  | 59    |   26    |1183   | 13   |  6     |  Remember My Password, Fakenodo |
|NUNES RUIZ, JAVIER       | 51    |   39    | 3349    | 14   |  7    |  View User Profile    |
|PEREZ GARRIDO, RUBÉN     | 48    |   36    | 554   | 10   |  3     |  Search Queries       |
|RUS MORALES, SONIA MARÍA | 48    |   34    | 758   | 10   |  5     |  Advanced Filtering   |
|SÁNCHEZ MÁRQUEZ, JULIA   | 61    |   36    | 1910  | 10   |  7     |  Download All Datasets|



Horas: número de horas empleadas en el proyecto. Para ello se ha usado la herramienta Clockify, cuyo informe se adjunta aquí: [Clockify Report](https://github.com/user-attachments/files/18172263/Clockify_Time_Report_Summary_17_09_2024-20_12_2024-2.pdf)


Commits: solo contar los commits hechos por miembros del equipo, no los commits previos. Para obtener esta información hay que ubicarse en "Insights" > "Contributors"

LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros. Esta métrica se puede observar de la misma forma que con los commits.
![commits](https://github.com/user-attachments/assets/225e4102-8d21-4a41-9c2e-2696eb0a4ab7)

En el caso de Rubén aparece +12k líneas pues fue el creador del repositorio y se le adjudican todas las líneas que requiere esa tarea automáticamente.

Test: solo contar los test realizados por el equipo nuevos.

Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo. Para acceder a las issues creadas hay que dirigirse a "Project" [Pulsa aquí para verlo](https://github.com/users/rubpergar/projects/2)

Work Item: principal WI del que se ha hecho cargo el miembro del proyecto.

# Resumen ejecutivo
Este documento presenta el progreso alcanzado en el desarrollo de la plataforma UVLHub, concebida como una solución que mejore la administración de conjuntos de datos científicos. El proyecto pone el foco en la preservación, accesibilidad y calidad de los datos, ofreciendo un entorno modular orientado a la Ciencia Abierta, donde la colaboración y la reutilización de información son ejes centrales.

La construcción de UVLHub se efectuó mediante una planificación meticulosa, dividiendo el trabajo en componentes autónomos que, a su vez, funcionan de manera integrada. Los resultados confirman la capacidad del sistema para procesar diferentes tipos de datasets, brindando herramientas para filtrarlos, analizarlos y visualizarlos de manera sencilla y eficiente. Además, se incluyen detalles sobre los obstáculos encontrados a lo largo del desarrollo y las estrategias adoptadas para superarlos con éxito.

Este informe sienta las bases para futuras expansiones, permitiendo incorporar nuevos formatos de datos, integrar procesos de análisis automatizado y mejorar funcionalidades orientadas a la colaboración científica.


# Descripción del sistema
UVLHub es un repositorio especializado en la consolidación y administración de datasets de diversas áreas científicas (desde genómica hasta series temporales o información geoespacial). Fiel a los principios de la Ciencia Abierta, UVLHub promueve la transparencia, la reproducibilidad y la colaboración. Entre sus principales características destacan:

- **Subida de datasets:** Los usuarios pueden cargar datos verificando su formato y coherencia.
- **Gestión de metadatos:** Cada conjunto de datos cuenta con información completa sobre su procedencia, formato, contexto y utilidad.
- **Búsqueda avanzada:** Posibilita filtrar el contenido por tipo de dato, fecha de carga, origen u otras palabras clave.
- **Análisis y visualización:** Se incluyen herramientas gráficas e interactivas que facilitan la interpretación de los datos.
- **Extensibilidad:** El diseño modular permite añadir nuevas funcionalidades conforme evolucione la comunidad o surjan nuevas necesidades.

La plataforma proporciona una interfaz intuitiva apta para usuarios con diferentes niveles técnicos, garantizando la eficiencia en el manejo y aprovechamiento de la información.

## Visión General
El propósito de UVLHub es ofrecer un repositorio unificado para la gestión, creación y exploración de modelos de características en formato UVL. Este sistema integra tecnologías web y APIs REST, en una arquitectura modular que permite incorporar nuevas capacidades sin alterar su base.


## Arquitectura del Sistema
UVLHub adopta una arquitectura cliente-servidor basada en Flask para el backend, conectando diferentes servicios:

- **Aplicación Web (Flask + HTML/JS):** Núcleo funcional donde el usuario interactúa con el sistema.
- **Almacenamiento (MariaDB):** Base de datos que resguarda la información.
- **API REST Interna:** Interfaz que comunica el sistema con servicios externos, como Zenodo para ciencia abierta y Flamapy para análisis especializados.
- **Integración con Flamapy:** Herramientas adicionales para examinar modelos de características.
- **Interfaz de Usuario Web:** Permite la interacción fluida con el navegador, brindando una experiencia ágil y dinámica.


El sistema se divide en módulos que gestionan distintas funcionalidades:

- **Auth:** Controla autenticación, registro y seguridad de los accesos.
- **Profile:** Permite a los usuarios consultar y modificar información personal.
- **Dataset:** Módulo principal para la creación, edición y exploración de datasets.
- **Public y Teams:** Facilitan la creación de comunidades y el trabajo colaborativo.
- **Flamapy:** Ofrece análisis avanzados de modelos.
- **Webhook:** Soporta la integración con servicios externos y la automatización.


# Visión global del proceso de desarrollo

El proceso de desarrollo se articuló en torno a la planificación modular, integración continua, revisiones de código y retroalimentación constante. Este enfoque garantizó la calidad del producto final y la adaptación a medida que las necesidades evolucionaban.

# Entorno de desarrollo

El equipo empleó un entorno de desarrollo con herramientas modernas, integración continua, control de versiones y entorno de pruebas automatizadas. Esto promovió un ciclo de desarrollo más ágil, con retroalimentación temprana y reducción de riesgos.

# Ejercicio de propuesta de cambio

La gestión de cambios siguió un procedimiento colaborativo:

1. **Identificación:** Los integrantes proponían mejoras o nuevas características en reuniones periódicas.
2. **Evaluación:** Cada propuesta se valoraba según su impacto, complejidad y plazo.
3. **Implementación:** Si la idea era aceptada, se desarrollaba siguiendo pautas de codificación y control de calidad.
4. **Documentación:** Cada ajuste o nueva funcionalidad se registraba, asegurando trazabilidad y mantenimiento a largo plazo.

Un ejemplo fue la incorporación de filtros avanzados que agilizaron la búsqueda de datasets, mejorando notablemente la experiencia del usuario.

# Conclusiones y trabajo futuro
La experiencia acumulada durante el desarrollo de UVLHub ha permitido comprobar la relevancia de una plataforma centralizada para la gestión de datos científicos, favoreciendo la colaboración, transparencia y eficiencia en su manejo. El enfoque modular y escalable del sistema, junto con sus capacidades de búsqueda, análisis y visualización, han demostrado ser un punto de partida sólido para abordar las crecientes demandas de la comunidad científica.

De cara al futuro, se vislumbran diversas líneas de mejora y expansión:

- **Mejora de la Experiencia de Usuario:**  
  Incorporar elementos de diseño más intuitivos y accesibles, así como nuevas herramientas de asistencia que orienten al usuario en la explotación óptima de los datos.

- **Integración de Algoritmos de IA:**  
  Implementar métodos de aprendizaje automático y análisis avanzado, permitiendo la detección automática de patrones, anomalías o relaciones complejas en los datasets.

- **Mayor Énfasis en la Seguridad y Privacidad:**  
  Reforzar las medidas de protección de datos, asegurando la confidencialidad y el cumplimiento de normativas científicas y legales, especialmente al manejar información sensible.

- **Ampliación de Módulos Especializados:**  
  Desarrollar y añadir módulos orientados a dominios específicos (e.g., datos climáticos, genómicos, satelitales), adaptando la plataforma a campos de investigación con necesidades particulares.

- **Incremento de la Escalabilidad:**  
  Optimizar la arquitectura para manejar volúmenes de datos en constante crecimiento, manteniendo la velocidad de respuesta y la estabilidad del sistema aun en escenarios de alta demanda.

Estas propuestas apuntan a que UVLHub continúe evolucionando y consolidándose como una referencia en la gestión de datos científicos, ofreciendo un entorno flexible, seguro y escalable para las necesidades cambiantes de la investigación actual y futura.