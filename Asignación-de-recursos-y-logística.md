# Gestión de Recursos, Logística y Estimación

Este documento detalla la asignación de recursos humanos, la metodología de estimación de esfuerzo y las herramientas logísticas utilizadas durante el desarrollo del proyecto, garantizando una carga de trabajo equilibrada y una ejecución eficiente del Sprint.

## 1. Definición de Perfiles y Roles del Equipo

Para maximizar la eficiencia, hemos asignado roles específicos basados en las fortalezas de cada integrante, aunque mantenemos flexibilidad para apoyarnos mutuamente. El rol de Scrum Master es asumido de forma colaborativa y rotativa por todos los miembros para fomentar la responsabilidad compartida en el cumplimiento de los objetivos.

| Miembro del Equipo | Perfil Principal | Responsabilidades Clave |
| :--- | :--- | :--- |
| **Juan** | Backend & DevOps | Arquitectura del servidor, configuración de Docker, gestión de despliegues, optimización de bases de datos y seguridad. |
| **Víctor** | Frontend & QA/Testing | Diseño UX/UI, desarrollo de componentes React, estilos, validación de experiencia de usuario y control de calidad (Testing). |
| **Manuel** | Full Stack Developer | Desarrollo integral, conexión back-front, lógica de negocio en API, implementación de vistas complejas y gestión de datos. |

## 2. Metodología de Estimación y Planificación

Para la planificación de los Sprints en GitHub Projects, hemos seguido un proceso estructurado para asegurar que las tareas sean alcanzables dentro del plazo.

### Técnica de Estimación
Utilizamos una adaptación de Planning Poker para consensuar el esfuerzo necesario de cada tarea.

* **Unidad de Medida:** Las estimaciones finales se reflejan en **Horas Reales** de trabajo efectivo.
* **Registro:** En nuestro tablero Kanban, cada Issue cuenta con dos campos numéricos clave (visibles en las vistas de "Sprint"):
    1. **Estimación (horas):** Tiempo previsto para completar la tarea.
    2. **Prioridad:** Valor numérico para ordenar la importancia de la tarea dentro del Sprint.

> **Como se observa en el tablero del proyecto, todas las tareas tienen asignado su valor de esfuerzo y un responsable único.**

## 3. Asignación y Balanceo de Carga

El objetivo es mantener un equilibrio sostenible de trabajo. El equipo, actuando como Scrum Master conjunto, monitoriza el sumatorio de horas asignadas a cada miembro en cada Sprint.

### Estrategia de Asignación
1. Las tareas se crean en el Product Backlog.
2. Durante el Sprint Planning, se asignan al miembro con el perfil técnico más adecuado (ej. Tareas de Docker a Juan).
3. Se verifica que nadie exceda su capacidad máxima de horas semanales.

### Mecanismo de Re-balanceo (Caso Real)
Mantenemos una vigilancia activa sobre el progreso. Si un miembro se encuentra bloqueado o sobrecargado, redistribuimos tareas dinámicamente.

* **Ejemplo de adaptación:** Durante la Semana 2, se detectó una sobrecarga en las tareas de Frontend. Para evitar cuellos de botella y cumplir con el Sprint, **Juan** asumió tareas que originalmente correspondían al perfil de **Víctor**, demostrando la flexibilidad del equipo y el compromiso con el objetivo común.

## 4. Inventario de Recursos y Herramientas

Para la ejecución del proyecto se han identificado y configurado los siguientes recursos materiales y tecnológicos:

### Herramientas de Gestión y Comunicación
* **GitHub Projects:** Tablero Kanban principal para seguimiento de tareas, hitos y estimaciones.
* **WhatsApp:** Comunicación síncrona diaria para resolución rápida de dudas y coordinación.
* **Wiki de GitHub:** Documentación centralizada del proyecto.

### Diseño y Experiencia de Usuario (UX/UI)
* **Figma:** Herramienta principal para wireframes, mockups de alta fidelidad, paleta de colores y prototipado.

### Entorno de Desarrollo (IDE & Stack)
* **VS Code:** Editor de código unificado para todo el equipo con extensiones compartidas.
* **Control de Versiones:** Git y GitHub.

### Tecnologías del Proyecto (Recursos Técnicos)
* **Backend:** Node.js, Express.
* **Frontend:** React, CSS puro/módulos.
* **Base de Datos:** MongoDB (gestión vía MongoDB Atlas).
* **Infraestructura/DevOps:** Docker (para contenerización de servicios y entorno de desarrollo consistente).