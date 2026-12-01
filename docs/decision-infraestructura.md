# Decisión de Infraestructura: Donde Ejecutar Tu Proyecto

La decisión más importante que no se toma en el editor de código: dónde va a vivir tu aplicación. Esta guía cubre todos los escenarios posibles, desde el prototipo local hasta la nube empresarial, con criterios de decisión claros para cada nivel de experiencia.

---

## El Problema del "Solo Funciona en Mi Máquina"

El típico flujo de vibe coding termina con una aplicación que funciona en `localhost:3000` o `localhost:8000`. El programador la muestra, todos aplauden, y luego nadie puede usarla porque no está desplegada en ningún lado. El despliegue no es un "después", es parte del diseño desde el día cero.

Preguntas que debes hacerte antes de escribir una línea de código:

1. Cuántos usuarios va a tener? (1, 100, 10,000, 1,000,000)
2. Necesita estar disponible 24/7 o puede tener downtime?
3. Cuál es el presupuesto mensual máximo?
4. Dónde están los usuarios? (un país, varios continentes)
5. La aplicación maneja datos sensibles? (regulaciones GDPR, HIPAA, etc.)
6. Necesita GPU para modelos de IA?
7. Cuál es la latencia máxima aceptable?
8. El equipo sabe administrar servidores o necesita algo gestionado?

---

## Opciones de Infraestructura (De Menos a Más Complejo)

### 1. Solo Local (localhost)

**Qué es:** La aplicación solo corre en tu computadora. Nadie más puede acceder.

**Cuándo usarlo:**
- Prototipo personal o prueba de concepto
- Herramienta de línea de comandos (CLI) que solo usas tú
- Estás aprendiendo y experimentando
- Scripts de automatización personal

**Limitaciones:**
- Nadie más puede usarlo
- Si apagas la computadora, deja de funcionar
- No hay respaldo automático
- No escala a más de un usuario

**Ejemplo de proyecto:** Un script que te resume PDFs locales usando un LLM local con Ollama.

---

### 2. Túnel Local (ngrok, Cloudflare Tunnel, LocalCan)

**Qué es:** Expone tu `localhost` a internet mediante un túnel seguro. Obtienes una URL pública temporal.

**Cuándo usarlo:**
- Mostrar un prototipo a un cliente o colega sin desplegar
- Probar webhooks de servicios externos (Stripe, GitHub, etc.)
- Desarrollo de features que requieren URL pública (OAuth callbacks)
- Demo rápida de un agente de IA o chatbot

**Pros:**
- No necesitas comprar dominio ni servidor
- Se configura en 2 minutos
- Ideal para iterar rápido con feedback

**Contras:**
- URL temporal (cambia al reiniciar en versión gratuita)
- Depende de que tu máquina esté encendida
- Latencia adicional
- No apto para producción real

**Herramientas:**
- ngrok: `ngrok http 8000`
- Cloudflare Tunnel: `cloudflared tunnel --url http://localhost:8000`
- LocalCan (alternativa a ngrok)
- Serveo (gratuito, sin instalación) `ssh -R 80:localhost:8000 serveo.net`

---

### 3. VPS (Servidor Privado Virtual)

**Qué es:** Una máquina virtual en un datacenter que tú administras. Tienes control total del sistema operativo.

**Cuándo usarlo:**
- Proyecto personal que necesita estar online 24/7
- Presupuesto limitado pero necesitas control total
- Stack no soportado por plataformas serverless (WebSockets, GPU, procesos largos)
- Quieres aprender administración de servidores
- Necesitas correr modelos de IA que requieren GPU económica

**Pros:**
- Control total del sistema operativo y software
- Más barato que cloud gestionado para cargas constantes
- Sin límites de tiempo de ejecución
- Puedes instalar lo que quieras (Ollama, bases de datos, etc.)
- IP fija

**Contras:**
- Tú eres responsable de seguridad, actualizaciones, backups
- Escalar requiere migrar a una máquina más grande (vertical)
- Si el servidor falla, tú lo arreglas
- Necesitas conocimientos de Linux y administración de sistemas

**Proveedores y precios (aproximados, 2024-2025):**

| Proveedor | Plan Básico | RAM | vCPU | Precio/mes | Ideal para |
|-----------|-------------|-----|------|------------|------------|
| Hetzner | CX22 | 4 GB | 2 | 4 EUR | Mejor relación calidad/precio en Europa |
| DigitalOcean | Basic Droplet | 1 GB | 1 | $6 USD | Fácil de usar, buena documentación |
| Linode | Nanode | 1 GB | 1 | $5 USD | Similar a DigitalOcean |
| Vultr | Regular | 1 GB | 1 | $6 USD | Buena cobertura global |
| OVHcloud | VPS Starter | 2 GB | 1 | 4 EUR | Opción económica en Europa |
| Contabo | Cloud VPS S | 8 GB | 4 | 6 EUR | Mucha RAM por poco precio |
| AWS Lightsail | Basic | 512 MB | 1 | $3.50 USD | Entrada a AWS sin complejidad |

**Para IA/ML en VPS:**
- Lambda Labs: GPU cloud desde $0.50/hora
- RunPod: GPU cloud con precios spot
- Vast.ai: marketplace de GPUs (las más baratas)

---

### 4. PaaS (Platform as a Service)

**Qué es:** Subes tu código y la plataforma lo ejecuta. No administras servidores. Ideal para el 80% de los proyectos.

**Cuándo usarlo:**
- No quieres administrar servidores
- Necesitas deploy rápido y simple
- El tráfico es variable (escala automáticamente)
- Presupuesto medio
- Quieres enfocarte en el código, no en la infraestructura

**Comparativa de PaaS populares:**

| Plataforma | Ideal para | Precio inicial | Escala | Soporte IA/ML |
|------------|-----------|----------------|--------|---------------|
| **Railway** | Proyectos fullstack, APIs | $5/mes | Auto | Limitado |
| **Fly.io** | Apps con Docker, edge | Gratis (3 apps) | Auto, global | Bien (GPU bajo demanda) |
| **Render** | APIs, web apps, cron jobs | Gratis | Manual/Auto | Limitado |
| **Heroku** | Legacy, equipos grandes | $5/mes | Manual | No |
| **Koyeb** | Apps globales, buena free tier | Gratis | Auto | Limitado |
| **Zeabur** | Frontend, Next.js, Django | $5/mes | Auto | No |

**Para proyectos con IA:**
- **Modal**: Python serverless con GPU. Ideal para inferencia de LLMs, fine-tuning, procesamiento con GPU. Paga por segundo de GPU usada.
- **Replicate**: API para correr modelos de ML (Stable Diffusion, Llama, etc.). Solo pagas por inferencia.
- **Hugging Face Spaces**: Despliega demos de modelos ML con Gradio/Streamlit. Free tier generoso.
- **Banana.dev**: Serverless GPU para inferencia de modelos.

---

### 5. Serverless (FaaS - Function as a Service)

**Qué es:** Escribes funciones que se ejecutan bajo demanda. Solo pagas por el tiempo de ejecución, no por servidor inactivo.

**Cuándo usarlo:**
- APIs con tráfico impredecible o esporádico
- Tareas que se ejecutan por eventos (upload de archivo, webhook, cron)
- Prototipos y MVPs con presupuesto mínimo
- Microservicios individuales, no aplicaciones completas

**Pros:**
- Cuesta $0 cuando no hay tráfico
- Escala automáticamente de 0 a miles de requests/segundo
- Cero administración de servidores
- Ideal para startups y MVPs

**Contras:**
- Tiempo máximo de ejecución (15 min en AWS, 60 min en GCP)
- Cold start: latencia en primera ejecución (100ms-2s)
- No apto para WebSockets (sin workarounds)
- No apto para procesos largos de ML/entrenamiento
- Vendor lock-in: cada proveedor tiene su propia API

**Proveedores serverless:**
- AWS Lambda (+ API Gateway para HTTP)
- Google Cloud Functions / Cloud Run
- Azure Functions
- Cloudflare Workers (edge, ultra-rápido, ideal para APIs ligeras)
- Vercel Functions (para frontend + API)
- Netlify Functions

---

### 6. Cloud Completo (AWS, GCP, Azure)

**Qué es:** Infraestructura como servicio. Acceso a cientos de servicios gestionados.

**Cuándo usarlo:**
- Proyecto empresarial o startup con inversión
- Necesitas servicios avanzados (Kubernetes, GPUs, data warehouses)
- Requisitos de compliance (SOC2, HIPAA, GDPR)
- Escala masiva o global
- Equipo de DevOps/SRE disponible

**Los tres grandes comparados:**

| Servicio | AWS | GCP | Azure |
|----------|-----|-----|-------|
| Compute | EC2, Lambda, ECS/EKS | Compute Engine, Cloud Run, GKE | VMs, Functions, AKS |
| Base de datos | RDS, DynamoDB, Aurora | Cloud SQL, Firestore, Spanner | SQL Database, Cosmos DB |
| IA/ML | SageMaker, Bedrock | Vertex AI, Gemini API | Azure AI, OpenAI Service |
| Serverless | Lambda | Cloud Run/Functions | Functions |
| Kubernetes | EKS | GKE (mejor) | AKS |
| Free tier | 12 meses | $300/90 días + siempre gratis | $200/30 días + siempre gratis |

---

### 7. Edge Computing

**Qué es:** Tu código se ejecuta en servidores distribuidos globalmente, cerca del usuario.

**Cuándo usarlo:**
- Necesitas latencia mínima global (< 50ms)
- API ligera o middleware que procesa requests cerca del usuario
- Aplicación que sirve contenido estático con lógica simple
- Redirecciones, A/B testing, autenticación en el borde

**Proveedores:**
- Cloudflare Workers
- Vercel Edge Functions
- Deno Deploy
- Netlify Edge Functions
- AWS Lambda@Edge / CloudFront Functions

---

## Árbol de Decisión: Qué Infraestructura Elegir

```
Pregunta 1: Cuántos usuarios tendrá?
  ├── Solo yo / < 10 personas
  │   └── Pregunta 2: Necesita estar 24/7?
  │       ├── No -> Localhost o Túnel (ngrok)
  │       └── Sí -> VPS barato (Hetzner $4/mes) o PaaS free tier
  │
  ├── 10 - 1000 usuarios
  │   └── Pregunta 3: Cuál es el presupuesto?
  │       ├── < $20/mes -> VPS (Hetzner, DigitalOcean)
  │       ├── $20-$100/mes -> PaaS (Railway, Render, Fly.io)
  │       └── > $100/mes -> Cloud gestionado (AWS/GCP/Azure)
  │
  └── > 1000 o crecimiento rápido
      └── Pregunta 4: Tienes equipo de DevOps?
          ├── No -> PaaS con auto-scaling (Railway, Fly.io)
          └── Sí -> Cloud con Kubernetes o serverless

Pregunta adicional: El proyecto usa IA/ML con GPU?
  ├── Prototipo/Desarrollo -> Local (Ollama) o Google Colab
  ├── Producción esporádica -> Modal, Replicate, RunPod (pago por uso)
  ├── Producción constante baja -> VPS con GPU (Lambda Labs, Vast.ai)
  └── Producción empresarial -> AWS SageMaker, GCP Vertex AI, Azure AI
```

---

## Qué NO Considera el Vibe Coder (y Debería)

Cuando estás codeando en VSCode con IA, estas son las cosas invisibles que determinan si tu proyecto vive o muere:

1. **Dominio y DNS**: cómo comprar un dominio, configurar DNS, apuntar a tu servidor. Sin dominio, tu app es una IP o URL fea que nadie recuerda.

2. **HTTPS y certificados SSL**: Let's Encrypt es gratis, pero hay que configurarlo. Sin HTTPS, los navegadores marcan tu sitio como "no seguro" y muchas APIs (como OpenAI) rechazan requests desde orígenes no seguros.

3. **Backups**: si tu base de datos desaparece, perdiste todo. Un VPS de $4 no hace backups automáticos.

4. **Monitoreo básico**: al menos saber si tu app está viva. Un health check simple que te avise por Telegram/Discord si algo falla.

5. **Límites de la plataforma**: cada plataforma tiene límites (tiempo de ejecución, tamaño de request, memoria, almacenamiento). Si no los conoces, tu app falla en producción de formas misteriosas.

6. **Variables de entorno en producción**: en local usas `.env`. En producción necesitas configurarlas en la plataforma. Si usas VPS, necesitas un sistema para gestionarlas.

7. **Cold starts en serverless**: tu función serverless puede tardar 2 segundos en arrancar si no recibe tráfico hace rato. El usuario ve un spinner. Eso no pasa en `localhost`.

8. **Rate limits de APIs externas**: OpenAI, Anthropic, Google tienen límites de requests por minuto. En local nunca los alcanzas. En producción con 100 usuarios, sí.

---

## Recomendación por Perfil

### Vibe Coder Principiante (Nivel 0-1)
- **Desarrollo**: localhost
- **Mostrar a otros**: Túnel (ngrok) 
- **Producción simple**: Railway ($5/mes) o Render (gratis para empezar)
- **No intentes**: VPS, Kubernetes, AWS desde cero

### Vibe Coder Intermedio (Nivel 2-3)
- **Desarrollo**: localhost + Docker
- **Producción**: PaaS (Fly.io, Railway) o VPS (Hetzner + Coolify)
- **IA/ML**: Modal o Replicate para inferencia

### Ingeniero de IA Avanzado (Nivel 4)
- **Desarrollo**: localhost + Docker Compose + entornos efímeros
- **Staging**: Cloud gestionado (GCP Cloud Run, AWS ECS)
- **Producción**: Kubernetes (GKE, EKS) o serverless para componentes específicos
- **IA/ML**: SageMaker/Vertex AI para fine-tuning, Modal/Replicate para inferencia

---

## Referencias Cruzadas

- [Arquitecturas de Despliegue](./arquitecturas-despliegue.md) -- Monolito, microservicios, serverless, edge
- [Entornos y Stages](./entornos-y-stages.md) -- Dev, staging, producción, efímeros
- [Bases de Datos y Almacenamiento](./bases-datos-almacenamiento.md) -- SQL, NoSQL, vector stores, cache
- [Networking y Seguridad](./networking-seguridad.md) -- DNS, CDN, HTTPS, WAF
- [CI/CD y GitOps](./cicd-gitops.md) -- Pipelines y despliegues progresivos
- [Observabilidad](./observabilidad.md) -- Logs, metrics, traces, alertas
- [Costos y FinOps](./costos-finops.md) -- Estimación y optimización de costos
