# 🎯 Escenarios de Calidad

## Escenario 1 – Desempeño
- **Fuente**: Usuario ciudadano.
- **Estímulo**: Consulta del estado de su trámite.
- **Ambiente**: Alta demanda (primeros días de pago de impuestos).
- **Artefacto**: Módulo de consultas.
- **Respuesta**: El sistema muestra el estado del trámite.
- **Medida de la respuesta**: Tiempo de respuesta < 3 segundos.

---

## Escenario 2 – Disponibilidad
- **Fuente**: Ciudadano.
- **Estímulo**: Intenta radicar una solicitud.
- **Ambiente**: Horario hábil.
- **Artefacto**: Servidor principal.
- **Respuesta**: El sistema permite radicar la solicitud.
- **Medida de la respuesta**: Disponibilidad ≥ 99% del tiempo.

---

## Escenario 3 – Seguridad
- **Fuente**: Atacante externo.
- **Estímulo**: Intento de acceso no autorizado.
- **Ambiente**: Normal (funcionamiento diario).
- **Artefacto**: Sistema de autenticación.
- **Respuesta**: Bloqueo del acceso y registro del intento.
- **Medida de la respuesta**: 100% de intentos no autorizados detectados y bloqueados.
