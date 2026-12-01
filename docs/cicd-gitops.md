# CI/CD y GitOps: Automatización de Despliegues

CI/CD (Continuous Integration / Continuous Deployment) es lo que convierte tu código en un servicio funcionando en producción sin intervención manual. GitOps lleva esto un paso más allá: Git es la única fuente de verdad, y herramientas automatizadas sincronizan el estado deseado (definido en Git) con el estado real (tu infraestructura).

---

## 1. CI (Integración Continua): Qué Pasa al Hacer Push

Cada vez que haces push o abres un PR, un pipeline automático ejecuta verificaciones. Si algo falla, el PR no se mergea.

### Pipeline mínimo recomendado

```yaml
# .github/workflows/ci.yml (version conceptual)
# Cada push y PR ejecuta:

1. Checkout del código
2. Instalar dependencias
3. Linting (Ruff, ESLint, etc.)
4. Type checking (mypy, TypeScript)
5. Tests unitarios
6. Tests de integración (con base de datos real)
7. Cobertura de código (mínimo configurable)
8. Análisis de seguridad (dependencias vulnerables)
```

### Lo que SIEMPRE debe estar en CI

| Paso | Herramienta Python | Herramienta Node.js | Propósito |
|------|-------------------|--------------------|-----------|
| Lint | Ruff | ESLint | Estilo de código consistente |
| Formato | Ruff format | Prettier | Formato automático |
| Tipos | mypy | tsc --noEmit | Detectar errores de tipo |
| Tests | pytest | Vitest/Jest | Verificar que el código funciona |
| Cobertura | pytest-cov | c8/istanbul | Qué porcentaje del código está testeado |
| Seguridad | pip-audit | npm audit | Dependencias con vulnerabilidades |
| Build | (empaquetado) | npm run build | Verificar que la app compila |

### Lo que NO debe estar en CI (pero mucha gente lo pone)

- Deploy a producción automático desde CI (usar CD separado)
- Pruebas que dependen de secretos de producción
- Scans de seguridad que tardan horas (hacerlos programados, no en cada PR)
- Pruebas E2E largas (ejecutarlas en un pipeline separado o programado)

---

## 2. CD (Entrega/Despliegue Continuo)

### Diferencia entre Continuous Delivery y Continuous Deployment

**Continuous Delivery:** Cada merge a main produce un artefacto listo para desplegar. El despliegue a producción requiere aprobación manual.

**Continuous Deployment:** Cada merge a main se despliega automáticamente a producción. Sin intervención humana.

Recomendación: empieza con Continuous Delivery. Cuando tengas confianza en tus tests y monitoreo, pasa a Continuous Deployment.

### Estrategias de Despliegue

**Big Bang (todo de golpe):**
El más simple. Apagas la versión vieja, enciendes la nueva. Hay downtime.

Usar solo si: el downtime es aceptable (app personal, proyecto interno).

**Rolling Update:**
Reemplazas instancias una por una. Sin downtime. La versión vieja y nueva coexisten brevemente.

Usar cuando: tienes múltiples instancias y los cambios de DB son compatibles hacia atrás.

**Blue/Green:**
Mantienes dos entornos idénticos (blue = actual, green = nuevo). Despliegas en green, validas, y cambias el tráfico. Si algo falla, vuelves a blue instantáneamente.

Usar cuando: necesitas rollback instantáneo, cambios de DB complejos.

**Canary:**
Despliegas la nueva versión para un porcentaje pequeño de usuarios (5%). Monitoreas. Si funciona, aumentas gradualmente al 100%.

Usar cuando: tienes muchos usuarios y necesitas validar en producción real con riesgo controlado.

**Feature Flags:**
Despliegas el código "apagado" y lo activas por configuración. Permite separar deploy (técnico) de release (negocio).

Usar cuando: necesitas lanzar features a subconjuntos de usuarios, hacer A/B testing, o que marketing controle cuando se activa algo.

---

## 3. GitOps

### Qué es

Git es la única fuente de verdad de tu infraestructura. No haces `kubectl apply` manual, no tocas servidores por SSH. Defines el estado deseado en archivos YAML en Git, y un operador (ArgoCD, Flux) sincroniza automáticamente.

### Principios de GitOps

1. **Declarativo**: describes el estado deseado, no los pasos para llegar a él
2. **Versionado**: todo cambio en infraestructura es un commit en Git
3. **Automatizado**: el operador aplica cambios automáticamente
4. **Auditable**: cada cambio tiene autor, timestamp, y mensaje de commit
5. **Reversible**: rollback = revertir un commit

### Herramientas GitOps

| Herramienta | Plataforma | Complejidad |
|-------------|-----------|-------------|
| ArgoCD | Kubernetes | Media |
| Flux | Kubernetes | Media |
| Terraform Cloud | Multi-cloud | Media |
| Pulumi | Multi-cloud | Media |
| Ansible (pull mode) | VPS, servidores | Baja |

### Ejemplo conceptual de GitOps

```
Repositorio Git:
├── apps/
│   ├── api/
│   │   ├── deployment.yaml   # "Quiero 3 replicas de la API"
│   │   └── service.yaml
│   └── worker/
│       └── deployment.yaml
├── infrastructure/
│   ├── database.yaml         # "Quiero PostgreSQL 16"
│   └── redis.yaml            # "Quiero Redis 7"
└── environments/
    ├── staging/
    │   └── values.yaml        # Replicas: 1, CPU: 0.5
    └── production/
        └── values.yaml        # Replicas: 3, CPU: 2

[ArgoCD/Flux monitorea el repo]
    |
[Compara estado deseado (Git) con estado real (Cluster)]
    |
[Si hay diferencia, aplica cambios para sincronizar]
```

### GitOps NO es para todos

GitOps es potente pero complejo. Solo lo necesitas si:

- Usas Kubernetes
- Tienes múltiples entornos y servicios
- El equipo es de 5+ personas
- Necesitas auditoría de cambios en infraestructura

Para el 80% de proyectos, CI/CD con GitHub Actions + deploy automático es suficiente.

---

## 4. Infraestructura como Código (IaC)

En lugar de crear recursos cloud haciendo click en la consola, los defines en código.

### Herramientas IaC

| Herramienta | Enfoque | Curva de aprendizaje |
|-------------|---------|---------------------|
| Terraform | Multi-cloud, declarativo | Media |
| Pulumi | Multi-cloud, lenguajes de prog | Media |
| AWS CDK | Solo AWS, lenguajes de prog | Baja (si conoces AWS) |
| Ansible | Configuración de servidores | Baja |

### Ejemplo conceptual de Terraform

No se trata de escribir código aquí, sino de entender que defines recursos en archivos `.tf` versionados en Git. Cuando ejecutas `terraform apply`, la herramienta compara lo que tienes definido con lo que existe en la nube y solo crea/modifica/destruye lo necesario.

---

## 5. Pipeline de CI/CD por Nivel

### Nivel 1: Proyecto Personal (Vibe Coder)

```
Push a main
    |
[GitHub Actions: test]
    |
[Push a Railway/Render (automático)]
```

No necesitas más. Simplicidad máxima.

### Nivel 2: Proyecto Profesional Pequeño

```
PR abierto
    |
[GitHub Actions: lint + type-check + unit tests]
    |
[Merge a main]
    |
[GitHub Actions: tests + build Docker image]
    |
[Push image a registry (GHCR, DockerHub)]
    |
[Deploy a staging (automático)]
    |
[Smoke tests en staging]
    |
[Aprobación manual]
    |
[Deploy a producción]
```

### Nivel 3: Startup / Equipo Mediano

```
PR abierto
    |
[GitHub Actions: lint + type-check + unit tests + integration tests]
[Entorno efímero para el PR]
    |
[Merge a main]
    |
[CI: build + test + push image]
[CD: deploy a staging (automático)]
    |
[Smoke tests + E2E tests en staging]
[Aprobación manual en GitHub]
    |
[Despliegue Canary a producción (10% -> 50% -> 100%)]
    |
[Monitoreo post-deploy (alertas si aumentan errores)]
[Rollback automático si error rate > umbral]
```

### Nivel 4: Empresa / Gran Escala

Incluye todo lo del Nivel 3 más:
- GitOps con ArgoCD/Flux para Kubernetes
- Feature flags para deployments desacoplados de releases
- A/B testing automático
- Compliance checks (SOC2, HIPAA) en el pipeline
- Múltiples stages de validación (dev -> staging -> canary -> prod-us -> prod-eu)
- Rollback con un click o revert de commit

---

## 6. Herramientas de CI/CD por Plataforma

| Plataforma | CI/CD | Complejidad | Precio |
|-----------|-------|-------------|--------|
| GitHub | GitHub Actions (recomendado) | Baja | Gratis (2000 min/mes) |
| GitLab | GitLab CI | Media | Gratis (400 min/mes) |
| Vercel | Incluido | Muy baja | Gratis |
| Railway | Incluido | Muy baja | Desde $5/mes |
| Render | Incluido | Muy baja | Gratis |
| Fly.io | `fly deploy` | Baja | Gratis |
| VPS | GitHub Actions + rsync/SSH | Media | Gratis (acciones) |
| Kubernetes | ArgoCD + GitHub Actions | Alta | Gratis (ArgoCD) |

---

## 7. Lo Que El Vibe Coder No Sabe de CI/CD

1. **Los secretos en CI/CD son diferentes**: no uses el mismo `.env` de desarrollo en CI. Configura los secretos en GitHub Secrets / GitLab Variables. Se inyectan en el pipeline, no están en el código.

2. **La base de datos en CI**: tus tests de integración necesitan una base de datos. Opciones: SQLite en memoria (rápido pero no idéntico a prod), PostgreSQL en Docker (más lento pero idéntico a prod), o servicios gestionados de CI (GitHub Actions service containers).

3. **El cache acelera todo**: sin cache, cada pipeline instala dependencias desde cero (2-5 minutos). Con cache, < 30 segundos. Configurar cache de dependencias es lo primero que debes hacer.

4. **No hagas deploy los viernes**: los despliegues a producción un viernes a las 6 PM son mala idea. Si algo falla, nadie está disponible para arreglarlo hasta el lunes.

5. **Siempre ten un plan de rollback**: antes de desplegar, sabe exactamente cómo volver atrás. Idealmente, un revert de commit + deploy automático.

6. **Los smoke tests post-deploy son obligatorios**: después de cada deploy, ejecuta una prueba básica (health check, login, funcionalidad crítica). Si falla, rollback automático.

---

## Referencias Cruzadas

- [Decisión de Infraestructura](./decision-infraestructura.md) -- Donde ejecutar
- [Arquitecturas de Despliegue](./arquitecturas-despliegue.md) -- Qué patrón usar
- [Entornos y Stages](./entornos-y-stages.md) -- Pipeline entre entornos
- [Observabilidad](./observabilidad.md) -- Monitorear despliegues
