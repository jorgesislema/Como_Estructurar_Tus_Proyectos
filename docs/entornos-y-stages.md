# Entornos y Stages: Dev, Staging, Producción y Entornos Efímeros

Un error clásico del desarrollo con IA: pruebas todo en tu máquina, funciona, lo subes "a producción", y explota. La razón: no hay entornos intermedios. Esta guía cubre cómo configurar entornos de desarrollo, pruebas y producción para minimizar sorpresas.

---

## Por Qué Necesitas Múltiples Entornos

Imagina este escenario:
1. Desarrollas una feature en local. Funciona.
2. La despliegas directamente a producción.
3. La nueva feature requiere una migración de base de datos.
4. La migración falla porque en producción hay datos que no esperabas.
5. La aplicación está caída. Los usuarios se quejan.

Con un entorno de staging intermedio, ese fallo habría ocurrido en un ambiente sin usuarios reales, y lo habrías arreglado antes de tocar producción.

---

## Los Entornos Estándar

### 1. Desarrollo (Development / Dev)

**Propósito:** Donde escribes y pruebas código localmente.

**Características:**
- Corre en tu máquina (localhost)
- Base de datos local (SQLite, o PostgreSQL en Docker)
- Variables de entorno de desarrollo (.env con DEBUG=true)
- Sin SSL/HTTPS
- Hot reload activado (cambios se reflejan instantáneamente)
- Datos falsos o de prueba (seed data)
- Puedes romper cosas sin consecuencias

**Configuración típica:**
```
APP_ENV=development
DEBUG=true
LOG_LEVEL=DEBUG
DATABASE_URL=sqlite:///./dev.db
REDIS_URL=redis://localhost:6379
OPENAI_API_KEY=sk-dev-...  # Usar una API key de desarrollo
CORS_ORIGINS=*
```

**Herramientas útiles para dev:**
- Docker Compose: levanta todos los servicios (DB, Redis, etc.) con un comando
- Mailpit/Mailhog: captura emails en desarrollo sin enviarlos realmente
- Stripe CLI: testea webhooks de pago localmente
- ngrok: expone tu localhost para probar webhooks de servicios externos

---

### 2. Staging (Pre-producción)

**Propósito:** Entorno idéntico a producción, pero sin usuarios reales. Es donde validas que todo funciona antes del deploy final.

**Características:**
- Infraestructura idéntica a producción (mismo proveedor, mismas versiones)
- Base de datos con datos similares a producción (anonimizados o generados)
- HTTPS habilitado
- Variables de entorno de staging (DEBUG=false, pero puede tener flags especiales)
- Monitoreo activo
- Acceso restringido (VPN o autenticación básica)
- Aquí ejecutas migraciones de BD, pruebas de carga, y smoke tests

**Lo que se prueba en staging:**
- Migraciones de base de datos
- Integraciones con servicios externos
- Performance con datos realistas
- Despliegues (para validar que el script de deploy funciona)
- Rollbacks (practicar cómo volver atrás)
- Nuevas variables de entorno o configuraciones

**Staging NO es opcional si:**
- Tienes usuarios pagando
- Tu aplicación maneja datos sensibles
- Haces cambios frecuentes en infraestructura
- El equipo es de 3+ personas

---

### 3. Producción (Production / Prod)

**Propósito:** El entorno real. Donde están tus usuarios.

**Características:**
- Infraestructura optimizada para carga real
- Base de datos con datos reales
- HTTPS obligatorio
- DEBUG=false (siempre, sin excepción)
- Monitoreo completo (logs, metrics, traces, alertas)
- Backups automáticos
- Rate limiting activo
- CDN activo
- Variables de entorno de producción (claves de API con límites de producción)

**Configuración típica:**
```
APP_ENV=production
DEBUG=false
LOG_LEVEL=WARNING
DATABASE_URL=postgresql://user:pass@prod-db.internal:5432/app
REDIS_URL=redis://prod-redis.internal:6379
OPENAI_API_KEY=sk-prod-...  # Cuota y límites de producción
CORS_ORIGINS=https://tudominio.com
SENTRY_DSN=https://...@sentry.io/...
```

**Reglas de oro de producción:**
- Nadie hace deploy manual a producción. Solo CI/CD.
- Nadie accede directamente a la base de datos de producción sin un proceso.
- Todo cambio en producción tiene un runbook de rollback.
- Las alertas de producción son prioridad máxima.
- Las API keys de producción son diferentes a las de desarrollo.

---

### 4. Entornos Efímeros (Preview / PR Environments)

**Propósito:** Entorno temporal que se crea para cada Pull Request y se destruye al mergear.

**Características:**
- Se crea automáticamente al abrir un PR
- Contiene solo los cambios de esa rama
- URL única (ej: `pr-123.tudominio.dev`)
- Base de datos temporal (seeded con datos de prueba)
- Se destruye al cerrar o mergear el PR
- Ideal para que revisores prueben cambios sin bajarse el código

**Cuándo usarlos:**
- Equipo de 3+ personas
- Necesitas que diseñadores/PMs revisen cambios visuales
- Los cambios son complejos y difíciles de revisar solo con código

**Plataformas que lo soportan nativamente:**
- Vercel (Preview Deployments)
- Railway (PR Environments)
- Render (Preview Environments)
- Heroku (Review Apps)
- Netlify (Deploy Previews)
- Fly.io (con scripts personalizados)

**Si usas VPS:** puedes implementar entornos efímeros con Docker y Traefik/Caddy, pero requiere más trabajo de automatización.

---

## Configuración por Entorno: Patrones

### Patrón 1: Archivos .env por Entorno

```
.env.development
.env.staging
.env.production
.env.example           # Committeado, muestra la estructura
```

La aplicación carga el archivo según `APP_ENV`. Más simple, pero menos seguro (los archivos de staging/prod contienen secretos).

### Patrón 2: Variables de Entorno del Sistema (Recomendado para producción)

En desarrollo usas `.env`. En staging y producción, las variables se inyectan desde la plataforma:

- Railway: Variables panel
- Render: Environment variables
- Vercel: Environment variables
- AWS: Parameter Store / Secrets Manager
- GCP: Secret Manager
- VPS: systemd environment o Docker secrets

### Patrón 3: Configuración Centralizada

Un archivo de configuración por entorno (YAML, TOML) y un sistema que selecciona cuál cargar:

```python
# config.py
import os
import yaml

env = os.getenv("APP_ENV", "development")

with open(f"config/{env}.yaml") as f:
    config = yaml.safe_load(f)
```

---

## Pipeline de Promoción de Entornos

El flujo típico de cómo el código avanza entre entornos:

```
[Developer escribe código]
        |
[PR abierto] --> [Entorno efímero (PR #123)] --> [CI: lint, test, type-check]
        |
[Merge a main]
        |
[Build automático] --> [Deploy a Staging]
        |
[Smoke tests en Staging] --> [Pruebas manuales o E2E]
        |
[Aprobación manual] --> [Deploy a Producción]
        |
[Monitoreo post-deploy] --> [Rollback si algo falla]
```

---

## Errores Comunes con Entornos

### Error 1: Staging no es igual a Producción

"En staging funciona" pero en producción explota. Causa: diferencias sutiles entre entornos.

Cómo evitarlo:
- Usa exactamente las mismas versiones de software en staging y prod
- Usa el mismo tipo de base de datos (no SQLite en dev y PostgreSQL en prod)
- Usa Infrastructure as Code (Terraform, Pulumi) para garantizar que staging y prod son idénticos

### Error 2: DEBUG=true en Producción

Muestra stack traces completos a los usuarios, expone información interna, y consume más recursos.

Regla: `DEBUG=false` en producción. Sin excepciones. Bloquealo en CI si es necesario.

### Error 3: Usar la misma API Key para dev y prod

Si tu key de desarrollo alcanza el rate limit, también afectas producción. O peor: si expones la key de producción en desarrollo, la comprometes.

Usa keys separadas para cada entorno.

### Error 4: No tener datos realistas en staging

Si staging tiene 10 registros y producción tiene 10 millones, las queries que van rápido en staging pueden ser lentísimas en prod.

Poblar staging con datos anonimizados de producción, o generados con volúmenes similares.

### Error 5: Acceso a producción sin restricciones

Cualquier desarrollador puede hacer SSH al servidor de producción. Cualquier error humano causa outage.

Acceso a producción: solo CI/CD y SREs. Todo cambio por PR y pipeline.

---

## Entornos para Proyectos de IA

Los proyectos con LLMs tienen necesidades adicionales:

### Entorno de Evaluación
Además de dev/staging/prod, necesitas un entorno donde ejecutar evaluaciones de calidad de outputs del LLM.

- Usa un subset de datos de producción anonimizados
- Ejecuta evaluaciones automáticas (LLM-as-judge, métricas)
- Programa evaluaciones periódicas (semanales)
- Alerta si la calidad degrada más de un umbral

### Entorno de Fine-tuning
Si fine-tuneas modelos, necesitas un entorno con GPU:
- Datos de entrenamiento versionados
- Jobs de fine-tuning que se ejecutan bajo demanda o programados
- Evaluación automática del modelo resultante
- A/B testing entre modelo base y modelo fine-tuned antes de promover a prod

---

## Checklist de Entornos

```
[ ] Desarrollo local funciona con Docker Compose
[ ] .env.example documenta todas las variables
[ ] Las variables de entorno se inyectan, no están en archivos (staging/prod)
[ ] Staging es idéntico a producción en infraestructura
[ ] Las migraciones de BD se prueban en staging antes de prod
[ ] Hay smoke tests automáticos post-deploy
[ ] DEBUG=false en staging y producción
[ ] API keys separadas por entorno
[ ] Monitoreo y alertas activos en staging y producción
[ ] Backups automáticos en producción
[ ] Procedimiento de rollback documentado y probado
[ ] Entornos efímeros para PRs (si equipo >= 3 personas)
```

---

## Referencias Cruzadas

- [Decisión de Infraestructura](./decision-infraestructura.md) -- Donde ejecutar
- [Arquitecturas de Despliegue](./arquitecturas-despliegue.md) -- Monolito, microservicios, serverless
- [CI/CD y GitOps](./cicd-gitops.md) -- Automatización del pipeline
- [Observabilidad](./observabilidad.md) -- Monitoreo y alertas
