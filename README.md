# Antonia — Estrategia de textos WhatsApp

Estrategia conversacional para el agente de WhatsApp de una asesora independiente
en seguros. Cliente de DomoIA.

**Entregable:** `index.html` — documento autocontenido (CSS inline, sin dependencias
externas). Se abre directo en el navegador o se publica en cualquier hosting estático.

## Qué contiene

- Reglas transversales: definición de "interacción", calificación por póliza vigente,
  restricciones de WhatsApp/Meta, cadena de no-respuesta, guardarraíles de cumplimiento.
- Tres guiones completos de 3 turnos cada uno:
  - **A — La segunda opinión** (aversión a la pérdida). Recomendada como control.
  - **B — El chequeo express** (compromiso progresivo).
  - **C — Cupo y filtro** (escasez legítima).
- Tabla comparativa, plan de medición y configuración del prompt de sistema.

## Pendientes antes de producción

1. Confirmar el producto. Los guiones están escritos para **seguro de vida**; la
   estructura de 3 turnos aguanta cualquier producto, pero los ejemplos concretos del
   turno 2 hay que reescribirlos para salud complementario, APV o seguro con ahorro.
2. Confirmar el origen del lead. Si llegan por **Lead Ads** y no por Click-to-WhatsApp,
   el turno 1 debe ser plantilla aprobada por Meta (las versiones-plantilla están
   incluidas en el documento).
3. Definir las variables: `{{asesora}}`, `{{producto}}`, `{{día1}}`, `{{día2}}`, `{{n}}`.
4. Validación de cumplimiento con la asesora antes de salir a producción.

## Relación con whatsapp-agentkit

Este documento es la fuente para poblar `knowledge/` al instanciar el agente con
[`whatsapp-agentkit`](../whatsapp-agentkit). No se commitea dentro del toolkit: el
toolkit es genérico, esto es de una clienta.
