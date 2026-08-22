# ATLAS — Portal del Colaborador

> ⚠️ **Repositorio privado — contiene información bajo NDA.** No hacer público, no forkear fuera del equipo. Ver [`LICENSE`](./LICENSE).

Plataforma gamificada de autoservicio de RH, desarrollada en **Unity (WebGL)** como proyecto de socio formador con **PeopleTech / Eslabón Systems (Módulo Kiosco)**, en el Tecnológico de Monterrey.

ATLAS le permite a cualquier colaborador de la empresa —desde un mismo hub 2D navegable— pedir vacaciones, consultar su nómina, resolver documentación pendiente, capacitarse, y participar en un sistema de reconocimiento por puntos, insignias y misiones, sin que eso se use nunca para evaluar su desempeño real.

## Equipo — Top-Down Studios

| Integrante | Rol | Frente principal |
|---|---|---|
| **Andrea** | Líder de equipo | Coordinación, configurador de empresa (marca/accesibilidad) |
| **Oscar** | Videojuego | Avatar, movimiento, minijuegos gamificados en Unity |
| **Gregor** | Base de datos | Modelo de datos, tablas, integración con la BD dummy del socio formador |
| **Ximena** | Web / API | Capa de servicios, integración cliente-servidor |
| **Maximiliano** | Reto (IA + accesibilidad) | Asistente/NPC de IA, motor de gamificación, accesibilidad |

## Contexto del proyecto

- **Curso:** Reto — Tecnológico de Monterrey
- **Socio formador:** PeopleTech / Eslabón Systems — Módulo Kiosco
- **Duración:** 10 semanas, 5 sprints
- **Confidencialidad:** parte del contenido (reglas de negocio, entrevistas, encuestas a personal real) se comparte bajo NDA — ver [`LICENSE`](./LICENSE)

## Repositorios del proyecto

El proyecto está dividido en **dos repositorios separados**, ambos privados:

| Repo | Contenido |
|---|---|
| [`atlas-portal-colaborador`](https://github.com/max-lopzzz/atlas-portal-colaborador) | Este repo — proyecto Unity, documentación (propuesta, plan, GDD, motor de gamificación), backlog |
| [`atlas-prototipo-web`](https://github.com/max-lopzzz/atlas-prototipo-web) | Prototipo web de referencia de UX (`prototipo_atlas_fusion.html`), entregado para el checkpoint del jueves 27 |

## Estructura de este repositorio (`atlas-portal-colaborador`)

```
/docs
  propuesta_plataforma_rrhh.docx      # Propuesta de proyecto
  plan_de_trabajo.docx                # Plan de trabajo por semana/persona
  design_thinking_atlas.docx          # Entregable de Design Thinking
  motor_gamificacion.md               # Diseño de datos: puntos/insignias/rachas/misiones
  encuesta_validacion_empleados.docx  # Encuesta de validación + resultados
/backlog
  top-down-studios_actualizado.xlsx   # Backlog (formato Trello/Jira), asignado por persona
/unity
  (proyecto de Unity — WebGL)
```

> Ajusta esta estructura a como esté organizado el repo real; es la referencia sugerida a partir de lo ya construido por el equipo.

## Prototipo web

El prototipo vive en su propio repositorio, [`atlas-prototipo-web`](https://github.com/max-lopzzz/atlas-prototipo-web) — un solo archivo HTML autocontenido que sirve como referencia de UX de las 15 estaciones del Kiosco, antes de construir la versión final en Unity. Ábrelo directo en el navegador — no requiere instalación. Detalles completos en el README de ese repo.

## Proyecto Unity

*(completar cuando arranque la implementación en Unity — versión de Unity, cómo abrir el proyecto, requisitos de WebGL build)*

## Cómo contribuir (equipo)

1. Crear una rama por tarea/tarjeta del backlog (`feature/nombre-corto`).
2. Abrir un Pull Request hacia `main` para revisión de al menos otra persona del equipo antes de mergear.
3. No subir credenciales, tokens ni datos reales de empleados — solo datos dummy/simulados.
4. Cualquier documento que incluya contenido proporcionado por el socio formador debe mantenerse dentro de `/docs`, nunca en un canal público.

## Documentos relacionados

- Propuesta de Proyecto, Plan de Trabajo, Design Thinking, Encuesta de Validación — en `/docs`
- Especificación de reglas de vacaciones y propuesta de gamificación del socio formador (confidenciales, bajo NDA)
- Backlog completo (Trello/Excel) — en `/backlog`

## Licencia

Todos los derechos reservados — ver [`LICENSE`](./LICENSE). No es un proyecto de código abierto; el NDA firmado con el socio formador impide el uso de licencias públicas tipo MIT/Apache/GPL.
