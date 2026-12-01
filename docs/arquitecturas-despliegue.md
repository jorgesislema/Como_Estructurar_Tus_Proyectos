# Arquitecturas de Despliegue: Monolito, Microservicios, Serverless, Edge y Patrones Híbridos

Esta guía cubre los patrones de despliegue más comunes, con criterios de decisión, pros/contras, y recomendaciones por nivel de experiencia y tipo de proyecto.

---

## 1. Monolito

**Definición:** Una sola aplicación que contiene toda la lógica de negocio, UI, acceso a datos y configuración en un único despliegue.

**Estructura típica:**
```
[Usuario] --> [Load Balancer] --> [App Server 1]
                               --> [App Server 2]
                               --> [App Server N]
                                       |
                                  [Base de Datos]
```

### Cuándo usar monolito

- Proyecto nuevo o MVP (no sabes aún cómo dividirlo)
- Equipo pequeño (1-5 desarrolladores)
- Dominio simple o bien conocido
- No necesitas escalar componentes independientemente
- Tiempo de mercado es la prioridad

### Ventajas
- Desarrollo más rápido (un solo repo, un solo deploy)
- Debugging más simple (todo en un proceso)
- Testing más simple (no hay llamadas de red entre componentes)
- Operaciones más simples (un solo artefacto)
- Latencia mínima entre módulos (llamadas en memoria, no HTTP)

### Desventajas
- Escalar requiere escalar toda la aplicación (no solo la parte con más carga)
- Acoplamiento tiende a crecer con el tiempo
- Un bug en un módulo puede tirar toda la aplicación
- Deploys más lentos a medida que crece
- Difícil que múltiples equipos trabajen simultáneamente

### El "Monolito Modular"

No todo monolito es una bola de barro. Un monolito bien diseñado tiene módulos claramente separados por dominio, con interfaces explícitas entre ellos. Es la arquitectura recomendada para empezar.

```
src/
├── usuarios/       # Módulo de usuarios (independiente)
├── productos/      # Módulo de productos (independiente)
├── pedidos/        # Módulo de pedidos
├── pagos/          # Módulo de pagos
└── shared/         # Código compartido (cuidado con el acoplamiento)
```

### Recomendación

Empieza siempre con un monolito modular. Solo divídelo en servicios separados cuando tengas una razón demostrable (no especulativa).

---

## 2. Microservicios

**Definición:** Múltiples servicios independientes, cada uno con su propia base de datos, que se comunican via API (HTTP, gRPC, mensajería).

**Estructura típica:**
```
                               [API Gateway]
                              /      |       \
                    [Servicio A] [Servicio B] [Servicio C]
                         |           |           |
                    [DB A]      [DB B]      [DB C]
                         
                    [Message Queue / Event Bus]
```

### Cuándo usar microservicios

- Equipos grandes (20+ desarrolladores) organizados por dominio
- Necesitas escalar componentes independientemente
- Diferentes partes tienen requerimientos tecnológicos distintos
- Necesitas deploy independiente por equipo
- La aplicación es tan grande que el monolito es inmanejable

### NO usar microservicios cuando

- El equipo es pequeño (< 10 personas)
- El dominio es simple
- No tienes automatización de CI/CD sólida
- No tienes experiencia con sistemas distribuidos
- Es tu primer proyecto (empieza con monolito)

### Patrones comunes en microservicios

**API Gateway:**
Punto único de entrada que enruta requests al servicio correcto, maneja autenticación, rate limiting, y agregación de respuestas.

**Service Discovery:**
Los servicios necesitan encontrarse entre sí. Opciones: DNS (Kubernetes), Consul, etcd, o el propio API Gateway.

**Comunicación entre servicios:**
- Síncrona: HTTP/REST, gRPC (respuesta inmediata, pero acopla servicios)
- Asíncrona: RabbitMQ, Kafka, SQS/SNS, Pub/Sub (desacopla, pero añade complejidad)

**Saga Pattern (transacciones distribuidas):**
En un monolito, una transacción de BD es atómica. En microservicios, una operación que afecta varios servicios necesita Saga: secuencia de pasos con compensación si algo falla.

### Desventajas reales de microservicios

- Complejidad operativa masiva (red, latencia, fallos parciales)
- Debugging mucho más difícil (tracing distribuido obligatorio)
- Consistencia de datos compleja (cada servicio tiene su DB)
- Testing end-to-end casi imposible
- Costo de infraestructura mayor
- Se necesita un equipo con experiencia en sistemas distribuidos

---

## 3. Arquitectura Orientada a Eventos (Event-Driven)

**Definición:** Los servicios se comunican mediante eventos asíncronos. Un servicio publica un evento ("PedidoCreado") y otros servicios reaccionan.

```
[Servicio Pedidos] --(publica)--> [Message Queue]
                                       |
                    [Servicio Inventario] --(suscribe)-->
                    [Servicio Facturación] --(suscribe)-->
                    [Servicio Notificaciones] --(suscribe)-->
```

### Cuándo usar
- Flujos de negocio naturalmente asíncronos
- Necesitas desacoplar servicios completamente
- Procesamiento de datos en tiempo real
- Integración con múltiples sistemas

### Herramientas
- RabbitMQ (colas tradicionales, fácil)
- Apache Kafka (event streaming, alta escala)
- AWS SQS/SNS (gestionado, simple)
- Google Pub/Sub (gestionado, simple)
- Redis Streams (ligero, si ya usas Redis)

---

## 4. Serverless

**Definición:** Funciones individuales que se ejecutan bajo demanda. No hay servidores que administrar.

**Estructura típica:**
```
[API Gateway] --> [Función Auth]
              --> [Función GetUsers] --> [DynamoDB]
              --> [Función CreateOrder] --> [SQS] --> [Función ProcessOrder]
              --> [Función UploadFile] --> [S3] --> [Función ProcessFile]
```

### Cuándo usar serverless
- APIs con tráfico variable o esporádico
- Procesamiento de eventos (uploads, webhooks, cron)
- Microservicios muy pequeños y enfocados
- Startup/MVP con presupuesto limitado
- Componentes que no se usan constantemente

### Cuándo NO usar serverless
- Aplicaciones con tráfico constante predecible (VPS o contenedores son más baratos)
- Procesos de larga duración (> 15 minutos)
- Aplicaciones con estado (WebSockets, sesiones largas)
- Aplicaciones con cold start inaceptable (latencia < 100ms garantizada)
- Si no quieres vendor lock-in

### Cold Start: el enemigo silencioso

Cuando una función serverless no se ha ejecutado en minutos, la plataforma la "apaga". La siguiente llamada tiene que iniciar el runtime, cargar dependencias, y conectar a la DB. Eso puede tomar de 100ms a 2 segundos.

Soluciones:
- Lambda SnapStart (AWS, para Java)
- Provisioned Concurrency (pagas por mantener funciones "calientes")
- Cloudflare Workers (aislamiento V8, cold start < 5ms)
- Usar un runtime ligero (Python/Node.js tienen cold start más rápido que Java/.NET)

---

## 5. Edge Computing

**Definición:** El código se ejecuta en servidores distribuidos globalmente, en el borde de la red, cerca del usuario final.

```
[Usuario en Tokyo] --> [Edge Tokyo]
[Usuario en Londres] --> [Edge Londres]
[Usuario en Sao Paulo] --> [Edge Sao Paulo]
```

### Cuándo usar edge
- APIs que necesitan latencia mínima global
- Procesamiento de requests en el borde antes de llegar al origen
- A/B testing, feature flags, redirecciones geográficas
- Autenticación en el borde (verificar JWT sin ir al servidor principal)
- Respuesta a ataques DDoS (filtrar en el borde)

### Limitaciones del edge
- Tiempo de ejecución muy limitado (10-50ms en workers, 30s en funciones edge)
- APIs limitadas (no tienes acceso al sistema de archivos, no todas las librerías de Node.js)
- Memoria limitada (128 MB típico)
- No apto para procesamiento pesado o acceso a bases de datos relacionales

---

## 6. Patrones Híbridos (lo que realmente se usa)

En la práctica, la mayoría de los proyectos usan combinaciones:

### Patrón 1: Monolito + Serverless para tareas específicas
```
[Monolito (API principal)] --> [SQS] --> [Función Serverless: Procesar Imagen]
                            --> [S3] --> [Función Serverless: Generar Thumbnail]
```
La lógica de negocio central en monolito. Tareas intensivas o esporádicas en serverless.

### Patrón 2: API Gateway + Microservicios + Serverless
```
[API Gateway] --> [Servicio Usuarios (contenedor)]
              --> [Servicio Pedidos (contenedor)]
              --> [Función Serverless: Enviar Email]
              --> [Función Serverless: Generar Reporte]
```
Servicios principales siempre corriendo. Funciones auxiliares serverless.

### Patrón 3: Frontend Edge + Backend Serverless + DB Gestionada
```
[Vercel/Cloudflare (frontend estático + edge functions)]
        |
[API Gateway + Lambda/Cloud Run]
        |
[RDS/PlanetScale/Supabase (base de datos)]
```
Stack completo sin servidores que administrar. Ideal para equipos sin DevOps.

### Patrón 4: VPS Único (el clásico)
```
[VPS Único (Hetzner $4/mes)]
  ├── Nginx (reverse proxy + HTTPS)
  ├── Aplicación (Django, FastAPI, Next.js)
  ├── PostgreSQL (local)
  └── Redis (local)
```
Todo en una máquina. Simple, barato, suficiente para el 90% de proyectos personales y MVPs. Usa Docker Compose para organizar los servicios dentro del VPS.

---

## Mapa de Decisión por Tipo de Proyecto

### API REST sencilla (CRUD)
- Pocos usuarios: VPS (Hetzner) o PaaS (Railway)
- Muchos usuarios: Serverless (Lambda + API Gateway) o Cloud Run

### Aplicación Web con IA (LLMs, chatbots)
- Prototipo: PaaS (Railway/Fly.io) + API de OpenAI
- Producción pequeña: VPS con GPU (RunPod) + API Gateway
- Producción grande: Kubernetes + microservicios + colas para tareas de IA

### Pipeline de Datos / ETL
- Batch: Funciones serverless disparadas por cron o eventos
- Streaming: Kafka + microservicios

### Agente de IA autónomo
- Ejecución bajo demanda: Modal o RunPod (pago por uso de GPU)
- Ejecución 24/7: VPS con GPU (Lambda Labs desde $0.50/hr)

### Frontend estático + API
- Vercel/Netlify (frontend) + Railway/Fly.io (backend)
- Cloudflare Pages (frontend) + Cloudflare Workers (API)

---

## Lo Que Debes Saber Antes de Elegir

1. **No hay arquitectura perfecta**. Todas tienen trade-offs. La arquitectura correcta es la que resuelve tu problema hoy y puede evolucionar mañana.

2. **Empieza simple**. Monolito modular. Si funciona, no lo toques. Si duele, extrae servicios.

3. **El costo de operar microservicios es alto**. No lo subestimes. Necesitas CI/CD, observabilidad, service mesh, manejo de fallos, consistencia eventual.

4. **Serverless es barato... hasta que no lo es**. Si tienes tráfico constante, un VPS de $4/mes es más barato que Lambda. Haz las cuentas.

5. **La latencia de red existe**. En localhost, una llamada entre módulos toma microsegundos. En producción, una llamada HTTP entre servicios toma milisegundos. Si encadenas 5 servicios, el usuario espera.

6. **El edge es un complemento, no un reemplazo**. No puedes correr toda tu app en el edge. Es para tareas específicas de baja latencia.

---

## Referencias Cruzadas

- [Decisión de Infraestructura](./decision-infraestructura.md) -- VPS, Cloud, Serverless, PaaS
- [Entornos y Stages](./entornos-y-stages.md) -- Dev, staging, producción
- [CI/CD y GitOps](./cicd-gitops.md) -- Automatización de despliegues
- [Costos y FinOps](./costos-finops.md) -- Cuánto cuesta cada arquitectura
