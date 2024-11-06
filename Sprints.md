# SPRINT 2

El Sprint 2 se centró en continuar con el desarrollo de la aplicación móvil food_ispc, asegurando la conexión e interacción con la base de datos remota a través de una API REST. Durante este ciclo de trabajo, se completaron varias tareas clave que abarcan tanto el desarrollo funcional como las pruebas y las medidas de seguridad.

Desarrollo y Funcionalidades

Conexión con la API REST: 

Implementamos el sistema CRUD básico para productos/servicios y clientes/usuarios, permitiendo a la aplicación realizar las operaciones de Crear, Leer, Actualizar y Eliminar de manera efectiva.

Exportación y respaldo: Se exportó la aplicación en un archivo .apk para su posterior prueba y se subió todo el proyecto actualizado en GitHub como respaldo.


Implementación de seguridad: 

Se implementaron medidas de seguridad, como la autenticación con JWT, y se ajustaron las políticas de seguridad para proteger los datos y asegurar la integridad de las solicitudes y respuestas.


**Actualización en GitHub:** Se mantuvo el proyecto actualizado en la rama main para asegurar la estabilidad y preparar el código para producción.
Pruebas y Calidad


**Casos de Prueba:** Se ejecutaron los casos de prueba previamente definidos, incluyendo pruebas funcionales y pruebas de seguridad. Además, se documentaron las evidencias de las pruebas en la wiki.


**Accesibilidad:** Se evaluó la accesibilidad de la aplicación móvil, cumpliendo con los estándares requeridos y documentando los resultados y mejoras necesarias.


**Ciberseguridad**
Reformulación de Políticas de Seguridad: Se actualizaron las políticas de seguridad, estableciendo un sistema de gestión de riesgos específico para la aplicación móvil, con responsables asignados para cada tarea.

Autenticación y Autorización: Se implementó la autenticación utilizando JWT y se definieron perfiles y permisos de usuarios para garantizar el acceso adecuado a las funcionalidades.

Pruebas de Seguridad: Se planificaron y ejecutaron casos de prueba de seguridad, con un enfoque en la protección de datos personales y la implementación de buenas prácticas, como el botón de arrepentimiento y la aceptación de términos y condiciones.
Gestión del Proyecto

Documentación y Actualizaciones: Se mantuvo actualizado el IEEE830, la wiki y el kanban con los avances del proyecto. Además, se registraron las cuatro ceremonias del sprint y se completó el release final.

_**Pendientes:**_ Continuar con la implementación de funcionalidades avanzadas y mejoras de seguridad.
Realizar la validación final en el archivo .apk antes de la entrega y despliegue.
Mantener la documentación actualizada y seguir con las pruebas en producción.

# Sprint Review EN VIVO CON PROFES - Sprint 2 


La Sprint Review fue clave para revisar y ajustar varios aspectos de la aplicación food_ispc antes del cierre del sprint. 

A continuación, se detallan los puntos más destacados y las correcciones realizadas tras la retroalimentación recibida:

_Puntos Destacados:_
Demostración de Funcionalidades: Se presentó el progreso en el CRUD de productos/servicios y usuarios. El equipo mostró cómo la aplicación interactúa correctamente con la base de datos remota mediante la API REST, y se verificaron las funcionalidades esenciales de crear, leer, actualizar y eliminar datos.


_Revisión de Seguridad:_ Se evaluaron las medidas de seguridad implementadas, destacando la autenticación con JWT y la autorización basada en roles. Además, se validó la aplicación de las políticas de seguridad y la gestión de riesgos. - Faltan agregar políticas


_Pruebas Funcionales y de Seguridad: _El equipo demostró la ejecución de pruebas tanto funcionales como de seguridad, con evidencia documentada en la wiki y capturas de pantalla que reflejan los resultados y mejoras implementadas. Faltan testCases de ciberseguridad


## Correcciones Realizadas Tras la Revisión:
Mejoras en la Seguridad: Se ajustaron algunas políticas de seguridad para incluir una revisión más exhaustiva de las respuestas de la API, garantizando que las medidas de validación y autenticación fueran más robustas. Se resolvieron posibles vulnerabilidades detectadas durante la revisión del flujo de autorización de usuarios.

Optimización de Casos de Prueba: Tras la revisión, se ajustaron varios casos de prueba para cubrir situaciones adicionales de seguridad y accesibilidad. Se ampliaron las pruebas de regresión para asegurar que las nuevas funcionalidades no afectaran otras áreas críticas de la aplicación.

Accesibilidad Mejorada: La revisión resaltó algunas áreas de la interfaz de usuario que no cumplían completamente con los estándares de accesibilidad. Se implementaron mejoras en la navegación y se ajustaron los contrastes de colores para asegurar la inclusividad y cumplimiento de las normativas.

Refinamiento en la Interfaz de Usuario: A partir de los comentarios recibidos, se hicieron pequeños ajustes en la UI, mejorando la experiencia de usuario y haciendo que la interfaz sea más intuitiva y fácil de usar, en especial en el flujo de pedidos y la visualización de productos.

ENTREGABLES PACTADOS EN EL SPRINT REVIEW:

* Video ciberseguridad: https://drive.google.com/file/d/1KmDBZbZwU9RK6ImnRkDI2FR41vqAYfWQ/view?usp=sharing

* Video presentacion de la app: https://drive.google.com/file/d/1Svk4r-9p7WzuqEmYLPPBUBFmjQ8eiMRB/view?usp=sharing

* Planilla cases (testing y ciberseguridad): https://docs.google.com/spreadsheets/d/1IgE7OTSp5ltrjPzj6ygV_R-lefP_NII2ZW_7slSoLFs/edit?usp=sharing

* Políticas Reformuladas: https://docs.google.com/spreadsheets/d/1VSTPEpyVw86mZRefRLN3Uh93Azy2Ka7bPPxbKruTN84/edit?usp=sharing

Otros links:

* Planilla de Ceremonias de Scrum: https://docs.google.com/spreadsheets/d/1DMleyvEWJq_XPK5QzoVR2cYGmK_oDlvwsSB2a4ed49s/edit?gid=1314411145#gid=1314411145






***

# SPRINT 1 - Resumen de Actividades

Video secuencia de pantallas: https://drive.google.com/file/d/11tr3PX3xgYvgFo9rgows3nV08MdclY_J/view

**Objetivo del Sprint:**

* Crear estructura basica del proyecto 

* Centrarse en el diseño de las pantallas y preparar los elementos fundamentales para la navegabilidad de la app, además de avanzar en la seguridad del sistema.

**Tareas**

- **Frontend**  
   - [x] Presentar las activities permitiendo la navegabilidad de la aplicación propuesta (sin funcionalidad).
   - [x] Incluir una pantalla para contacto.
   - [x] Revisar la navegabilidad y hacer un video breve (máximo 5 minutos) donde se observe el recorrido.
   - [x] Documentar las capturas de las Activities (diseño - print screen) en un ANEXO II del IEEE830.

-  **Testeador de Software**  
   - [x] Planificar 2 casos de prueba por cada integrante para la app, de acuerdo a la plantilla de test case, basándose en los criterios de aceptación de las Historias de Usuarios.
   - [x] Registrar los test cases en una nueva página de la WIKI denominada "Testing" (decidir si usar el mismo archivo md o enlazar un Google Docs o Sheet).

- **Ciberseguridad**  
   - [x] Diseñar un plan de seguridad detallando las políticas a implementar, fundamentando ante qué vulnerabilidades y ataques se previene con cada política.
   - [x] Diseñar la autenticación con Auth0 o JWT, fundamentando la elección.
   - [x] Publicar ambos puntos en la wiki.

-  **Gestión de Proyecto**  
   - [x] Realizar el merge a la rama main. La rama “MAIN” o “MASTER” debe mantener versiones estables (listas para producción) al cierre del Sprint.
   - [x] Respetar el sistema de branching: main, develop y release. (Opcional: definir ramas por desarrollador o funcionalidad).
   - [x] Mantener actualizado el documento IEEE830.
   - [x] Registrar las ceremonias del sprint con herramientas apropiadas en la WIKI.
   - [x] Crear milestones, issues y actualizar el kanban (P. Backlog, ToDo, In Progress, Testing (QA), Done).
   - [x] Crear/Actualizar la WIKI para reflejar los avances individuales y de equipo.


**Pendientes:**

* Completar la navegabilidad entre pantallas.
* Realizar ajustes de seguridad y autenticación con base en las políticas creadas.
* Continuar con pruebas de accesibilidad.
* Continuar con implementaciones y funcionalidades de las pantallas



***

# SPRINT 0
Documentacion y organización del proyecto