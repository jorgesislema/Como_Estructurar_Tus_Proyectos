# Observabilidad: Logs, Métricas, Traces y Alertas

Tu aplicación está en producción. ¿Cómo sabes si está funcionando? ¿Cómo sabes si está funcionando *bien*? ¿Cómo detectas un problema ANTES de que un usuario te lo reporte? Esto es observabilidad. Y es lo más olvidado por quien solo programa en VSCode.

---

## Los Tres Pilares de la Observabilidad

### 1. Logs (Registros)

**Qué son:** Mensajes que tu aplicación emite durante su ejecución. "Usuario 123 inicio sesión", "Error al conectar a la base de datos", "Pago procesado: $50".

**Buenas prácticas de logging:**

- Usa niveles: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Usa logging estructurado (JSON) en lugar de texto plano
- Incluye contexto: request ID, user ID, timestamp
- NUNCA loguees secretos, contraseñas, tokens, o datos personales (PII)
- En producción, log level mínimo: WARNING o INFO

**Logging estructurado vs texto plano:**

Mal (texto plano):
```
User 123 logged in from 1.2.3.4
```

Bien (JSON estructurado):
```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "level": "INFO",
  "event": "user_login",
  "user_id": 123,
  "ip": "1.2.3.4",
  "request_id": "abc-def-123"
}
```

El logging estructurado permite buscar, filtrar y analizar logs eficientemente.

### Herramientas de Logging

| Herramienta | Precio | Ideal para |
|-------------|--------|-----------|
| Mezmo (antes LogDNA) | Gratis (hasta 500MB/mes) | Logs centralizados simple |
| Papertrail | $7/mes | Logs de servidores VPS |
| Axiom | Gratis (hasta 500MB) | Logs + dashboards |
| Grafana Loki | Gratis (self-hosted) | Si ya usas Grafana |
| Datadog | Caro | Empresas |
| CloudWatch (AWS) | Pago por uso | Si estás en AWS |
| Console del VPS | Gratis | Malo: no persiste, difícil buscar |

---

### 2. Metrics (Métricas)

**Qué son:** Valores numéricos medidos a lo largo del tiempo. "Requests por segundo: 150", "Latencia promedio: 45ms", "Uso de CPU: 67%".

**Métricas esenciales (las 4 de oro - Google SRE):**

| Métrica | Qué mide | Ejemplo | Alerta si |
|---------|---------|---------|-----------|
| Latencia | Tiempo de respuesta | p99 < 200ms | > 1 segundo |
| Tráfico | Requests por segundo | 500 req/s | Sube 3x de repente (ataque?) |
| Errores | Tasa de requests fallidos | < 1% | > 5% |
| Saturación | Qué tan "lleno" está el sistema | CPU 40% | > 80% |

**Métricas adicionales para proyectos con IA:**

| Métrica | Qué mide | Alerta si |
|---------|---------|-----------|
| Costo por llamada LLM | USD por request | > presupuesto diario |
| Tokens por request | Eficiencia de prompts | Promedio sube > 20% |
| Latencia del LLM | Tiempo de respuesta del modelo | p99 > 10 segundos |
| Cache hit rate | % de respuestas servidas de cache | < 50% |
| Tasa de guardrails activados | Contenido bloqueado | > 1% (posible jailbreak) |
| Puntuación de evaluación | Calidad de outputs | Degrada > 5% de baseline |

### Herramientas de Metrics

| Herramienta | Precio | Ideal para |
|-------------|--------|-----------|
| Prometheus + Grafana | Gratis (self-hosted) | Estándar open source |
| Grafana Cloud | Gratis (10K series) | Prometheus gestionado |
| Datadog | Desde $15/host/mes | Empresas, all-in-one |
| New Relic | Gratis (100GB/mes) | APM completo |
| VictoriaMetrics | Gratis (self-hosted) | Alternativa ligera a Prometheus |

---

### 3. Traces (Trazas Distribuidas)

**Qué son:** El recorrido completo de un request a través de todos los servicios que toca. "El request de login pasó por: API Gateway (10ms) -> Auth Service (50ms) -> PostgreSQL (5ms) -> Redis (2ms) -> Respuesta".

Sin traces, cuando algo va lento no sabes qué componente es el culpable.

**Cuándo necesitas traces:**
- Tienes más de 2 servicios (microservicios, API + worker + DB)
- Hay operaciones lentas que no sabes dónde se atascan
- Usas colas de mensajes y necesitas seguir el flujo completo

**Herramientas de Tracing**

| Herramienta | Precio | Ideal para |
|-------------|--------|-----------|
| Jaeger | Gratis (self-hosted) | Open source, compatible con OpenTelemetry |
| Grafana Tempo | Gratis (self-hosted) | Si ya usas Grafana |
| Honeycomb | Desde $100/mes | Análisis avanzado de traces |
| Datadog APM | Caro | Empresas, all-in-one |
| Sentry | Gratis (errores) / $26/mes | Errores + performance |

---

## 4. Alertas: Qué Hacer Cuando Algo Falla

### Niveles de Alerta

**P1 - Crítico:** El servicio está caído. Usuarios no pueden acceder.
- Notificar por teléfono/llamada + mensaje + email
- Tiempo de respuesta esperado: < 15 minutos

**P2 - Alto:** Funcionalidad principal degradada.
- Notificar por mensaje + email
- Tiempo de respuesta: < 1 hora

**P3 - Medio:** Funcionalidad no crítica afectada.
- Notificar por email o ticket
- Tiempo de respuesta: < 24 horas

**P4 - Bajo:** issue cosmético, mejora futura.
- Se crea un issue en el backlog

### Canales de Alerta

- Email (básico, para P3/P4)
- Slack/Discord/Teams (equipo)
- Telegram/WhatsApp (personal, rápido)
- PagerDuty/Opsgenie (profesional, escalado, guardias)
- Llamada telefónica (solo P1 crítico)

### Buenas Prácticas de Alertas

1. **Alerta por síntoma, no por causa**: alerta si "usuarios no pueden hacer login", no si "CPU > 80%". La CPU alta es la causa, el login fallido es el síntoma que afecta al usuario.

2. **Evita fatiga de alertas**: si recibes 50 alertas al día que nunca requieren acción, eventualmente las ignoras todas. Solo alerta lo que requiere acción humana inmediata.

3. **Toda alerta debe tener un runbook**: documenta paso a paso qué hacer cuando se dispara. En medio de un outage a las 3 AM no es momento de pensar.

4. **Alerta por umbrales, no por valores absolutos**: "error rate > 5% durante 5 minutos", no "hubo 1 error". Un error aislado no es una alerta.

5. **Prueba tus alertas**: simula un fallo y verifica que la alerta se dispara y llega por el canal correcto.

---

## 5. Monitoreo de Errores (Error Tracking)

No es lo mismo logs que error tracking. Los logs son todos los mensajes. El error tracking agrupa errores similares, muestra el stack trace, y te dice cuántos usuarios están afectados.

**Sentry (recomendado):**
- Gratis para proyectos pequeños (5000 eventos/mes)
- Agrupa errores automáticamente
- Muestra el código que falló y las variables en ese momento
- Funciona con Python, JavaScript, Go, Rust, etc.
- Integración con GitHub/GitLab: crea issues automáticamente

---

## 6. Monitoreo Específico para LLMs

Los proyectos con IA necesitan monitoreo adicional:

### Qué monitorear en LLMs

| Métrica | Herramienta |
|---------|------------|
| Costo por request | Custom + Grafana |
| Latencia del modelo | OpenTelemetry |
| Tasa de errores de API | Sentry |
| Calidad de outputs | LLM-as-judge periódico |
| Token usage | Custom metrics |
| Cache hit rate | Redis/Vector store metrics |
| Guardrail activations | Custom metrics |
| User feedback (thumbs up/down) | Base de datos + analytics |

### Herramientas especializadas en monitoreo de LLMs

| Herramienta | Enfoque | Precio |
|-------------|---------|--------|
| LangSmith | Trazas y evaluación de cadenas LLM | Desde $39/mes |
| LangFuse | Open source, tracing de LLMs | Gratis (self-hosted) |
| Helicone | Monitoreo de APIs LLM (proxy) | Gratis (100K req/mes) |
| Weights & Biases Prompts | Evaluación y monitoreo de prompts | Desde $50/mes |
| Parea | Evaluación y debugging de LLMs | Desde $99/mes |
| Galileo | Evaluación de calidad de LLM | Bajo demanda |

---

## 7. Dashboard Mínimo Recomendado

Un dashboard básico que todo proyecto en producción debería tener:

```
Panel 1: Requests por minuto (línea)
Panel 2: Latencia p50, p95, p99 (línea)
Panel 3: Tasa de errores % (línea con umbral)
Panel 4: Uso de CPU y memoria (línea)
Panel 5: Conexiones a base de datos (número)
Panel 6: Costo de LLM últimas 24h (barra, si aplica)
```

Si solo pudieras tener un panel: latencia + errores. Con esos dos sabes si la app está viva y saludable.

---

## 8. Lo Que el Vibe Coder Ignora de Observabilidad

1. **Sin logs, estás ciego**: si un usuario reporta un error y no tienes logs, no puedes diagnosticarlo. Tienes que intentar reproducirlo a ciegas.

2. **Los logs en el servidor desaparecen**: si tu VPS se reinicia o el proceso de la app muere, los logs en memoria/console se pierden. Necesitas logs persistentes (archivo, servicio externo).

3. **Los logs cuestan dinero en serverless**: CloudWatch cobra por GB de logs ingeridos y almacenados. Loggea lo necesario, no todo.

4. **No toda métrica necesita alerta**: mide todo lo que puedas, pero solo alerta lo que requiere acción.

5. **La observabilidad es cultura, no herramienta**: puedes instalar Grafana, pero si el equipo no lo mira, no sirve. Designa a alguien responsable de revisar dashboards regularmente.

---

## Referencias Cruzadas

- [Decisión de Infraestructura](./decision-infraestructura.md) -- Donde ejecutar herramientas de monitoreo
- [Entornos y Stages](./entornos-y-stages.md) -- Monitoreo por entorno
- [CI/CD y GitOps](./cicd-gitops.md) -- Integrar monitoreo en el pipeline
- [Costos y FinOps](./costos-finops.md) -- Monitorear costos
