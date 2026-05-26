# Ejemplos de uso — AACTIC

## Preguntas dentro del dominio

**Pregunta:** ¿Cuál es la multa por conducir sin licencia en Colombia?
**Respuesta esperada:** El agente consulta el vector store y responde con la categoría de infracción y el valor en salarios mínimos según el Código Nacional de Tránsito.

**Pregunta:** ¿Qué documentos debo portar cuando conduzco?
**Respuesta esperada:** Lista los documentos requeridos por ley (licencia, SOAT, revisión técnico-mecánica, tarjeta de propiedad).

## Preguntas fuera del dominio (rechazo esperado)

**Pregunta:** ¿Cuál es la capital de Francia?
**Respuesta esperada:** El agente indica que solo responde preguntas sobre tránsito en Colombia.

## Prueba de memoria conversacional

```
Usuario: ¿Qué pasa si me detienen por exceso de velocidad?
AACTIC:  [explica la infracción]

Usuario: ¿Y si es la segunda vez?
AACTIC:  [responde en contexto, recordando la conversación anterior]
```

## Métricas de evaluación

| Métrica | Descripción |
|---|---|
| Respuestas en dominio | % de preguntas de tránsito respondidas correctamente |
| Rechazo fuera de dominio | % de preguntas no relacionadas rechazadas |
| Coherencia conversacional | % de preguntas de seguimiento respondidas en contexto |
