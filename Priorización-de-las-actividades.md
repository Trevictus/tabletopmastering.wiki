# 3Priorización de Actividades

Este documento detalla la metodología utilizada por el equipo para organizar el Product Backlog, definir dependencias y establecer un sistema de prioridades claro para la ejecución de los Sprints, cumpliendo con los criterios de evaluación del proyecto.

## 1. Criterio de Priorización Numérica

Para garantizar un flujo de trabajo ordenado y evitar el *context switching* (cambio de contexto) ineficiente, hemos implementado un campo personalizado en GitHub Projects llamado **`Priority`**.

* **Valores:** Numéricos enteros (1, 2, 3, 4...).
* **Regla de asignación:** Cada miembro del equipo tiene asignadas prioridades únicas secuenciales dentro de un mismo Sprint.
    * *Ejemplo:* Si el desarrollador `Aranaaa00` tiene 4 tareas asignadas en el Sprint, estas estarán numeradas estrictamente del 1 al 4.
    * **Unicidad:** No existen dos tareas con la misma prioridad para una misma persona en un sprint activo.
* **Objetivo:** Eliminar la incertidumbre. El desarrollador siempre sabe cuál es la siguiente tarea crítica que debe abordar sin necesidad de consultar constantemente al Product Owner.

> **Evidencia en Sprints:** Como se refleja en nuestros tableros de planificación (Sprint 1, 3, 4, 5 y 6), todas las tareas poseen un número en la columna de prioridad que dicta el orden de ejecución diario.

## 2. Gestión de Dependencias y Secuenciación

El Product Backlog ha sido ordenado cronológicamente basándonos en dependencias técnicas (arquitectura) y funcionales (lógica de negocio). Las tareas se han distribuido en Sprints siguiendo la lógica de: **Infraestructura → Backend Core → Frontend Core → Integración → MVP → Refactorización/Polish.**

A continuación, se documentan las dependencias clave identificadas y resueltas durante la planificación:

### Fase 1: Fundamentos (Sprint 1)
* **Dependencia Crítica Backend:** No se podía iniciar el desarrollo de endpoints sin la configuración base del servidor.
    * *Bloqueantes:* `Configuración del entorno de desarrollo` (#2) y `Crear servidor Express inicial` (#4).
    * *Dependiente:* `Implementar primer endpoint de prueba` (#5).
* **Dependencia de Diseño:** Los `Mockups de alta fidelidad` (#16) dependían estrictamente de la aprobación previa de los `Wireframes en Figma` (#13) y la `Definición de paleta de colores` (#14).

### Fase 2: Lógica de Negocio y Auth (Sprint 3)
* **Backend:** La `Implementación de lógica de ranking` (#39) dependía de la existencia previa del `Modelo Match en MongoDB` (#38).
* **Integración Frontend-Backend:** La tarea `Integrar Auth con backend` (#52) en el cliente no podía realizarse hasta que el backend tuviera los modelos de usuario listos (Fase previa) y el `Contexto de autenticación` (#53) estuviera definido en React.

### Fase 3: MVP y Funcionalidades Complejas (Sprint 4)
* **Testing:** La tarea `Testing end-to-end` (#66) tiene una dependencia total de que los flujos de `Registro`, `Crear Juego` y `Crear Partida` estuvieran finalizados y funcionales en tareas anteriores.
* **Despliegue:** El `Despliegue de frontend` (#74) y `Despliegue de backend` (#75) dependen de la correcta `Configuración de variables de entorno` (#69) para producción.

### Fase 4: Refactorización y Finalización (Sprint 5 y 6)
* **DevOps:** La `Refactorización SSL/HTTPS` (#83) dependía de tener una infraestructura ya desplegada y accesible.
* **Legal y Cierre:** Las `Páginas legales y gestión` (#97) se priorizaron para el final (Sprint 6) ya que no bloqueaban el desarrollo funcional del MVP, pero son obligatorias para el lanzamiento público.

## 3. Flujo de Trabajo en GitHub Projects

Para visualizar el estado de la secuenciación, utilizamos las siguientes columnas en nuestro tablero Kanban:

1.  **Backlog:** Tareas priorizadas pendientes de asignar a un Sprint específico.
2.  **To Do:** Tareas del Sprint actual listas para comenzar. Los desarrolladores toman la tarea con el número de **Prioridad (1)** más bajo disponible.
3.  **In Progress:** Tarea en la que se está trabajando activamente. (Limitamos el WIP - Work In Progress).
4.  **In Review:** Tareas terminadas con una Pull Request (PR) abierta, esperando revisión de código por otro compañero.
5.  **Done:** Tareas completadas, fusionadas a la rama principal y verificadas.

## 4. Resumen de Secuenciación por Sprints

La priorización a alto nivel del proyecto ha seguido este orden lógico:

* **Semana 1 (Sprint 1):** Configuración de entorno MERN, aprendizaje de tecnologías, Wireframes y configuración de repositorio.
* **Semana 3 (Sprint 3):** Desarrollo del núcleo de la API (Partidas, Grupos), integración de Autenticación (JWT) y conexión inicial Front-Back.
* **Semana 4 (Sprint 4):** Finalización de características del MVP (Calendario, Ranking, Perfil), Dockerización y primeros Despliegues.
* **Semana 5 (Sprint 5):** Refactorización de código, Mejoras de Seguridad (SSL), Infraestructura Docker avanzada y páginas de gestión de Grupos.
* **Semana 6 (Sprint 6):** Pulido final de UX/UI, optimización de rendimiento, páginas legales, documentación final y cierre del proyecto.