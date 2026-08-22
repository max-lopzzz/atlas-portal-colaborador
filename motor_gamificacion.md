# Motor de Gamificación — Diseño de datos

**Proyecto:** ATLAS · Portal del Colaborador · Top-Down Studios
**Responsable:** Maximiliano
**Estado:** Sprint 1 · Base para que Gregor arme las tablas reales y Oscar conecte la UI en Unity

## 1. Propósito y alcance

Este documento define la estructura de datos genérica del motor de gamificación: un solo conjunto de tablas reutilizado por todas las estaciones, en vez de una mecánica distinta por acción (ver "Decisiones de alcance clave" en la Propuesta de Proyecto).

Cubre 4 mecánicas base — **puntos, insignias, rachas y misiones** — más la **tienda de recompensas**, y la tabla de mapeo de qué acción del Kiosco dispara cuál mecánica.

**Principio no negociable** (validado con la propuesta de gamificación del socio formador): el saldo de puntos, las insignias y las recompensas **nunca** se usan para evaluar desempeño laboral, ni requieren datos sensibles de RH para funcionar. Es una capa de reconocimiento, no de evaluación.

## 2. Entidades

### 2.1 `puntos_transaccion`
Ledger aditivo — cada evento de puntos es una fila, no un contador que se sobreescribe. Así queda trazabilidad de por qué alguien tiene el saldo que tiene.

| Campo | Tipo | Notas |
|---|---|---|
| id | string | PK |
| employeeId | string | FK a Usuarios |
| cantidad | int | Positivo al ganar, negativo al canjear |
| razon | string | Código de la acción que lo generó (ver tabla de mapeo, columna `codigo`) |
| estacionId | string | Estación de origen (ej. `tareas`, `recompensas`) |
| timestamp | datetime | |

El **saldo actual** de un usuario = `SUM(cantidad)` de sus filas. No se guarda como campo separado para evitar que se desincronice del ledger; si por rendimiento hace falta cachearlo, que sea una vista o un campo recalculado, nunca la fuente de verdad.

### 2.2 `insignia_catalogo`
| Campo | Tipo | Notas |
|---|---|---|
| id | string | PK |
| nombre | string | |
| descripcion | string | |
| icono | string | |
| criterioDesbloqueo | string | Legible para humanos, ej. "Completar 5 capacitaciones" |

### 2.3 `insignia_obtenida`
| Campo | Tipo | Notas |
|---|---|---|
| id | string | PK |
| employeeId | string | FK |
| insigniaId | string | FK a `insignia_catalogo` |
| fechaObtenida | datetime | |

### 2.4 `racha`
| Campo | Tipo | Notas |
|---|---|---|
| id | string | PK |
| employeeId | string | FK |
| tipo | string | Ej. `clock_in_diario` |
| diasConsecutivos | int | Se resetea a 0 si se rompe la cadena |
| ultimaFecha | date | Última fecha que contó para la racha |
| rachaMaxima | int | Récord histórico (no se resetea) |

### 2.5 `mision_catalogo`
| Campo | Tipo | Notas |
|---|---|---|
| id | string | PK |
| nombre | string | |
| descripcion | string | |
| meta | int | Valor objetivo, ej. `1` para "confirma que leíste el reglamento" |
| unidad | string | Qué se está contando, ej. `documentos_pendientes` |
| recompensaPuntos | int | |

### 2.6 `mision_progreso`
| Campo | Tipo | Notas |
|---|---|---|
| id | string | PK |
| employeeId | string | FK |
| misionId | string | FK a `mision_catalogo` |
| progresoActual | int | |
| completada | bool | |
| fechaCompletada | datetime | Null si no completada |

### 2.7 `recompensa_catalogo` (tienda de recompensas)
| Campo | Tipo | Notas |
|---|---|---|
| id | string | PK |
| nombre | string | Ej. "Salida temprano" |
| costoPuntos | int | |
| tipo | string | `dia_libre` \| `permiso` \| `bono` \| `vale` |
| disponible | bool | RH puede desactivar una recompensa sin borrarla |

### 2.8 `recompensa_canje`
| Campo | Tipo | Notas |
|---|---|---|
| id | string | PK |
| employeeId | string | FK |
| recompensaId | string | FK |
| fecha | datetime | |
| estado | string | `solicitado` \| `entregado` — simple a propósito, no requiere el flujo de aprobación dual de Solicitudes a RH |

### 2.9 Objetivos de equipo — caso especial

Los objetivos de equipo **no** usan `puntos_transaccion` por persona. Solo existe un valor agregado por equipo:

| Campo | Tipo | Notas |
|---|---|---|
| equipoId | string | |
| metaNombre | string | |
| avancePorcentaje | int | 0–100, **agregado** |

No hay tabla de "aporte individual" expuesta al resto del equipo — si internamente se necesita calcular el agregado a partir de datos individuales, esos datos individuales nunca se sirven vía API a otros usuarios que no sean la propia persona, su gerente o RH (regla de privacidad ya validada con RH).

## 3. Reglas generales

- **Rachas**: si pasa un día sin el evento correspondiente (ej. sin clock-in), `diasConsecutivos` vuelve a 0 al siguiente evento. `rachaMaxima` nunca baja.
- **Insignias**: se evalúan de forma asíncrona después de cada `puntos_transaccion` o evento relevante — no bloquean la acción del usuario. Una insignia obtenida no se puede perder.
- **Misiones**: `progresoActual` se actualiza con cada evento relacionado; al llegar a `meta`, se marca `completada = true`, se otorgan `recompensaPuntos` una sola vez, y no se vuelve a evaluar.
- **Canjes**: se valida `costoPuntos <= saldo actual` antes de crear el registro en `recompensa_canje`. Si no alcanza, se rechaza con un mensaje claro (ver `Te faltan N puntos` en el prototipo web).

## 4. Tabla de mapeo — acción → mecánica → puntos

Valores de puntos ya probados en el prototipo web; ajustables, pero úsenlos como punto de partida para no discutir números desde cero.

| Código | Acción | Estación | Mecánica | Puntos |
|---|---|---|---|---|
| `datos_actualizados` | Actualizar datos personales | Mis datos personales | Barra de progreso + puntos | 5 |
| `solicitud_enviada` | Enviar una solicitud a RH | Solicitudes a RH | Puntos | 5 |
| `reglamento_confirmado` | Confirmar "leí y entendí" | Documentos | Misión + puntos | 5 |
| `documento_pendiente_resuelto` | Subir documento pendiente | Documentos | Misión ("Documentación pendiente") | 5 |
| `aviso_leido` | Marcar un aviso como leído | Avisos | Puntos o distintivo | 2 |
| `tarea_completada` | Tarea llega a 100% de progreso | Tareas | Puntos (solo al completar, no por cada cambio de %) | 10 |
| `capacitacion_completada` | Marcar capacitación como completada | Capacitaciones | Insignia + nivel | — (otorga insignia, no puntos directos) |
| `evaluacion_aprobada` | Terminar la evaluación de una capacitación | Capacitaciones | Puntos + certificado simulado | 20 |
| `encuesta_respondida` | Responder una encuesta | Encuestas | Racha o meta colectiva + puntos | 10 |
| `kudos_enviado` | Reconocer a un compañerx en el Muro | Muro | Puntos sociales + insignia | 5 |
| `idea_propuesta` | Proponer una idea de mejora | Ideas de mejora | Puntos | 5 |
| `idea_votada` | Votar una idea existente | Ideas de mejora | Sin puntos (evita farmear votos); cuenta para métricas de participación | 0 |
| `actividad_asistida` | Registrar asistencia a una actividad interna | Actividades internas | Sello de pasaporte + puntos | 10 |
| `clock_in` | Marcar entrada | Clock-in/out | Racha + insignia de adopción | 3 |
| `recompensa_canjeada` | Canjear puntos en la tienda | Tienda de recompensas | Resta puntos | −costoPuntos |

`objetivos_equipo` no está en esta tabla porque no otorga puntos individuales — ver sección 2.9.

## 5. Catálogo inicial sugerido

**Insignias:**
- 🎓 *Aprendiz dedicadx* — completar 5 capacitaciones
- 🔥 *Constancia* — racha de clock-in de 10 días
- 💬 *Buen compañerx* — enviar 5 kudos en el Muro
- 📋 *Al día* — cero documentos pendientes

**Misiones (ejemplos):**
- "Completa tu perfil al 100%" — meta 1, recompensa 15 pts
- "Resuelve tu documentación pendiente" — meta = documentos pendientes actuales, recompensa 10 pts
- "Usa tus prestaciones este trimestre" — misión informativa ligada a antigüedad (uso oportuno de prestaciones)

## 6. Notas de implementación

**Para Gregor (base de datos):** las 8 tablas de la sección 2 son el punto de partida. Si la base de datos dummy ya trae algo parecido a `puntos`/`insignias`, adaptar sus nombres de campo a esta convención (`employeeId`, camelCase) para mantener consistencia con la especificación de vacaciones del socio formador.

**Para Oscar (Unity):** el saldo de puntos que se muestra en el HUD es `SUM(puntos_transaccion.cantidad)` para el usuario actual — no hace falta traer todo el historial al cliente, solo el total (endpoint agregado) y, si se quiere mostrar un historial, un endpoint paginado aparte.

**Para Ximena (API):** al menos 3 endpoints nuevos: `POST /puntos` (registrar transacción), `GET /puntos/saldo/:employeeId`, `POST /recompensas/canjear`. El resto (insignias, rachas, misiones) puede vivir detrás de un solo `GET /gamificacion/:employeeId` que regrese todo junto para simplificar el primer corte.

## 7. Vista resumen por usuario (`gamificacion_usuario_resumen`)

Aparte del ledger crudo de la sección 2, conviene tener una vista derivada por usuario que junte el estado actual de las 4 mecánicas en una sola fila — es lo que Oscar necesita traer con **una sola llamada** para pintar el HUD, y le sirve a Gregor como forma concreta de probar sus tablas con datos de ejemplo.

| Campo | Tipo | De dónde sale |
|---|---|---|
| employeeId | string | PK |
| nombre | string | `usuarios` |
| saldoPuntos | int | `SUM(puntos_transaccion.cantidad)` |
| insigniasObtenidas | int | `COUNT(insignia_obtenida)` |
| ultimaInsignia | string | Insignia más reciente por `fechaObtenida` |
| rachaActivaTipo | string | Racha con `diasConsecutivos > 0` más larga (si hay varias activas) |
| rachaActivaDias | int | |
| misionesCompletadas | int | `COUNT(mision_progreso WHERE completada)` |
| misionesEnProgreso | int | `COUNT(mision_progreso WHERE NOT completada AND progresoActual > 0)` |

**No es una tabla que se escribe directo** — se recalcula (o se cachea como vista materializada) a partir de las tablas base de la sección 2. Escribir aquí sin pasar por `puntos_transaccion`, `insignia_obtenida`, etc. rompe la trazabilidad del ledger.

### Datos de ejemplo (para que Gregor pruebe la vista)

| employeeId | nombre | saldoPuntos | insigniasObtenidas | ultimaInsignia | rachaActivaTipo | rachaActivaDias | misionesCompletadas | misionesEnProgreso |
|---|---|---|---|---|---|---|---|---|
| u001 | Ana García | 145 | 3 | Constancia | clock_in_diario | 12 | 4 | 1 |
| u002 | Luis Torres | 60 | 1 | Al día | — | 0 | 1 | 2 |
| u003 | Sofía Ramírez | 210 | 4 | Aprendiz dedicadx | encuesta_semanal | 6 | 6 | 0 |
| u004 | Diego Herrera | 15 | 0 | — | — | 0 | 0 | 1 |

`u004` queda a propósito con casi todo en cero: es el caso de un colaborador recién ingresado, útil para probar que la vista no truene con valores nulos/vacíos (sin insignias, sin racha activa, sin misiones completadas).

## 8. Preguntas abiertas

- ¿Las insignias y misiones son iguales para toda la empresa o configurables por RH (como la paleta de colores)? Por ahora se asume catálogo fijo para el PoC.
- ¿Se necesita un límite de puntos ganables por día para evitar que alguien "farmee" leyendo y desleyendo avisos? Sugerido: sí, pero queda fuera del alcance del PoC — anotarlo como mejora futura.
