# Glosario de Términos para Ingeniería de Software e IA

Glosario completo de todos los términos técnicos usados en este repositorio y en la práctica profesional de ingeniería de software e inteligencia artificial.

---

## A

**ABAC (Attribute-Based Access Control):** Control de acceso basado en atributos del usuario, recurso, acción y contexto. Más flexible que RBAC. Ver `docs/control-acceso.md`.

**ACID (Atomicity, Consistency, Isolation, Durability):** Propiedades que garantizan que las transacciones de base de datos se procesen de forma confiable. Fundamental en bases de datos relacionales como PostgreSQL.

**ADN de un proyecto:** Metáfora para referirse a los archivos y configuraciones fundamentales que definen cómo se construye, prueba y despliega un proyecto. Incluye `.gitignore`, `pyproject.toml`, `Dockerfile`, workflows CI/CD, etc.

**ADR (Architecture Decision Record):** Documento breve que registra una decisión arquitectónica, el contexto, las alternativas consideradas y las consecuencias. Se almacena en `docs/adr/`.

**Aider:** Herramienta de pair programming con IA que funciona desde la terminal. Se configura con `.aider.conf.yml`. Ver `docs/archivos-ia-esenciales.md`.

**Alembic:** Herramienta de migraciones para SQLAlchemy (Python). Gestiona cambios de esquema de base de datos de forma versionada. Carpeta típica: `alembic/`.

**API Gateway:** Servicio que actúa como punto único de entrada para todas las APIs. Maneja autenticación, rate limiting, enrutamiento y agregación de respuestas. Ejemplos: Kong, AWS API Gateway, Traefik.

**ArgoCD:** Herramienta de GitOps para Kubernetes que sincroniza el estado deseado (definido en Git) con el estado real del cluster. Ver `docs/cicd-gitops.md`.

---

## B

**Blue/Green Deployment:** Estrategia de despliegue donde se mantienen dos entornos idénticos (blue = actual, green = nuevo). El tráfico se cambia instantáneamente al nuevo entorno tras validación. Permite rollback inmediato.

**Branch (rama):** Línea de desarrollo independiente en Git. Permite trabajar en funcionalidades sin afectar la rama principal (`main` o `master`).

---

## C

**Caddy:** Servidor web y reverse proxy que automáticamente obtiene y renueva certificados HTTPS via Let's Encrypt. Alternativa moderna y simple a Nginx. Ver `docs/networking-seguridad.md`.

**Cache Semántica:** Sistema de cache que almacena respuestas de LLMs basándose en la similitud semántica de las preguntas (usando embeddings), no en la igualdad exacta de texto. Permite reutilizar respuestas para preguntas similares.

**Canary Deployment:** Estrategia de despliegue donde la nueva versión se libera gradualmente a un porcentaje pequeño de usuarios (5%, 10%, 50%, 100%) mientras se monitorean métricas.

**CDN (Content Delivery Network):** Red de servidores distribuidos globalmente que almacenan copias de contenido estático cerca de los usuarios para reducir latencia.

**CI/CD (Continuous Integration / Continuous Deployment):** Prácticas para automatizar la integración de cambios de código y su despliegue a producción. Ver `docs/cicd-gitops.md`.

**Claude Code:** Herramienta de agente de IA de Anthropic que trabaja directamente en el repositorio desde la terminal. Lee `CLAUDE.md` para instrucciones del proyecto.

**Clean Architecture:** Patrón arquitectónico propuesto por Robert C. Martin que organiza el código en capas concéntricas con dependencias hacia adentro: entidades -> casos de uso -> adaptadores -> frameworks.

**Cold Start:** Latencia adicional que ocurre cuando una función serverless o contenedor se ejecuta por primera vez después de un periodo de inactividad. El runtime necesita inicializarse. Típico: 100ms a 2 segundos.

**Conventional Commits:** Especificación para mensajes de commit que siguen el formato `tipo(scope): descripción`. Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`. Ver `docs/convenciones-nombres.md`.

**CORS (Cross-Origin Resource Sharing):** Mecanismo de seguridad que controla qué dominios pueden acceder a los recursos de tu API desde un navegador.

**Cursor:** IDE basado en VS Code con capacidades de IA integradas. Lee `.cursor/rules` o `.cursorrules` para personalizar su comportamiento.

---

## D

**Dependabot:** Herramienta de GitHub que automáticamente crea PRs para actualizar dependencias con vulnerabilidades conocidas o nuevas versiones. Se configura en `.github/dependabot.yml`.

**Docker:** Plataforma para crear, distribuir y ejecutar aplicaciones en contenedores aislados. Usa `Dockerfile` para definir la imagen y `docker-compose.yml` para orquestar múltiples servicios.

**DNS (Domain Name System):** Sistema que traduce nombres de dominio (ej: `google.com`) a direcciones IP (ej: `142.250.80.46`). Ver `docs/networking-seguridad.md`.

**DRY (Don't Repeat Yourself):** Principio que establece que cada pieza de conocimiento debe tener una representación única dentro del sistema. Evita duplicación de lógica.

**DVC (Data Version Control):** Herramienta para versionar datos, modelos y pipelines de machine learning. Complementa Git para archivos grandes. Usa archivos `.dvc` y `dvc.yaml`.

---

## E

**Egress:** Transferencia de datos que sale de la nube hacia internet. La mayoría de proveedores cloud cobran por GB de egress. Cloudflare R2 es la excepción notable (egress gratuito).

**Embedding:** Representación vectorial de texto, imágenes u otros datos. Los embeddings capturan significado semántico y permiten búsqueda por similitud. Usados en RAG y búsqueda semántica.

**Entorno Efímero:** Entorno de despliegue temporal que se crea para cada Pull Request y se destruye al mergear. Permite probar cambios en un ambiente aislado sin afectar staging o producción.

**ESLint:** Herramienta de análisis de código estático para JavaScript/TypeScript. Encuentra problemas de estilo y errores potenciales.

---

## F

**Feature Flag:** Técnica que permite activar o desactivar funcionalidades en producción sin necesidad de desplegar código nuevo. Separa el deploy (técnico) del release (negocio).

**FinOps (Financial Operations):** Práctica de gestión financiera de la nube que combina finanzas, operaciones y tecnología para optimizar costos. Ver `docs/costos-finops.md`.

**Fly.io:** Plataforma PaaS que convierte aplicaciones Docker en instancias corriendo cerca de los usuarios globalmente. Comparable a Railway o Render.

**Function Calling:** Capacidad de los LLMs de devolver una llamada a función estructurada (en JSON) en lugar de texto libre. Permite que agentes de IA usen herramientas externas.

---

## G

**GitHub Actions:** Plataforma de CI/CD integrada en GitHub. Los workflows se definen en `.github/workflows/*.yml` y se disparan por eventos como push, PR, schedule, etc.

**GitHub Copilot:** Asistente de IA para código integrado en editores. Lee `.github/copilot-instructions.md` para personalizar sugerencias.

**GitFlow:** Estrategia de branching con ramas principales (`main`, `develop`) y ramas de soporte (`feature`, `release`, `hotfix`). Más estructurado que GitHub Flow.

**GitOps:** Práctica donde Git es la única fuente de verdad de la infraestructura. Herramientas como ArgoCD o Flux sincronizan automáticamente el estado deseado con el cluster.

**gRPC:** Framework RPC de alto rendimiento de Google que usa Protocol Buffers. Alternativa moderna a REST para comunicación entre servicios.

---

## H

**Helm:** Gestor de paquetes para Kubernetes. Los charts de Helm definen, instalan y actualizan aplicaciones en Kubernetes.

**Hexagonal Architecture (Ports and Adapters):** Patrón arquitectónico que aísla la lógica de negocio del mundo exterior mediante puertos (interfaces) y adaptadores (implementaciones concretas).

**Hot Reload:** Funcionalidad de desarrollo que recarga la aplicación automáticamente al detectar cambios en el código fuente, sin necesidad de reiniciar manualmente.

**Hugging Face:** Plataforma para modelos de machine learning, datasets y espacios de demostración. Principal repositorio de modelos open-source de IA.

---

## I

**IaC (Infrastructure as Code):** Práctica de definir infraestructura (servidores, redes, bases de datos) mediante archivos de configuración versionables en lugar de configuración manual. Herramientas: Terraform, Pulumi, CloudFormation.

**IDE (Integrated Development Environment):** Editor de código con funcionalidades integradas como debugger, terminal, control de versiones. Ejemplos: VS Code, Cursor, IntelliJ.

---

## J

**Jinja2:** Motor de plantillas para Python. Usado frecuentemente para gestión de prompts de LLMs donde se necesita interpolación de variables.

**JSON Web Token (JWT):** Estándar para transmitir información de autenticación como un objeto JSON firmado digitalmente. Usado para autenticación stateless en APIs.

---

## K

**KISS (Keep It Simple, Stupid):** Principio que establece que la simplicidad debe ser un objetivo clave en el diseño. Evitar complejidad innecesaria.

**Kubernetes (K8s):** Plataforma de orquestación de contenedores que automatiza el despliegue, escalado y gestión de aplicaciones en contenedores.

**KV Store (Key-Value Store):** Base de datos que almacena pares clave-valor. Extremadamente rápida para lecturas/escrituras simples. Ejemplo: Redis, DynamoDB, Cloudflare KV.

---

## L

**Lambda:** Servicio de computación serverless de AWS. Ejecuta código en respuesta a eventos sin aprovisionar servidores.

**LangChain / LangGraph:** Frameworks para construir aplicaciones con LLMs. LangChain para cadenas de procesamiento, LangGraph para agentes con estado.

**Let's Encrypt:** Autoridad certificadora gratuita que emite certificados SSL/TLS. Usada por Caddy, Certbot y la mayoría de PaaS.

**Living Documentation:** Documentación que se genera o valida automáticamente a partir del código fuente, pruebas o configuraciones. Ver `docs/documentacion-viva.md`.

**LLM (Large Language Model):** Modelo de lenguaje de gran escala entrenado con vastas cantidades de texto. Ejemplos: GPT-4, Claude, Gemini, Llama, Mistral.

**LLM-as-Judge:** Técnica de evaluación donde un LLM evalúa la calidad de las respuestas de otro LLM según criterios predefinidos. Usado en evaluación de outputs de IA.

**Load Balancer (Balanceador de Carga):** Componente que distribuye el tráfico entrante entre múltiples instancias de una aplicación para mejorar disponibilidad y escalabilidad.

---

## M

**MCP (Model Context Protocol):** Protocolo abierto de Anthropic (2024) que estandariza cómo los LLMs se conectan a fuentes de datos y herramientas externas. Similar a un "USB-C para IA".

**Microservicios:** Arquitectura donde la aplicación se divide en servicios independientes, cada uno con su propia base de datos, que se comunican via API.

**Migración (de base de datos):** Cambio controlado y versionado del esquema de una base de datos. Herramientas: Alembic (Python), Prisma (Node.js), Flyway (Java).

**MkDocs:** Generador de documentación estática basado en Markdown. Popular para documentación de proyectos Python. Se configura con `mkdocs.yml`.

**MLflow:** Plataforma open-source para gestionar el ciclo de vida de machine learning: seguimiento de experimentos, versionado de modelos y despliegue.

**MLOps (Machine Learning Operations):** Conjunto de prácticas para desplegar, gestionar y monitorear modelos de ML en producción de forma fiable. Ver `por-dominio/ml-ops.md`.

**Modal:** Plataforma serverless para Python con soporte de GPU. Ideal para inferencia y fine-tuning de modelos de IA. Pago por segundo de uso.

**Monolito Modular:** Aplicación desplegada como una unidad pero con módulos internos claramente separados por dominio. Recomendado como punto de partida antes de migrar a microservicios.

**Monorepo:** Estrategia donde el código de múltiples proyectos, librerías o servicios coexiste en un único repositorio. Herramientas: Turborepo, Nx, Bazel.

**Mypy:** Type checker estático para Python. Verifica anotaciones de tipo sin ejecutar el código.

---

## N

**N+1 Query Problem:** Problema de rendimiento donde se ejecutan N consultas adicionales para cargar datos relacionados. Se resuelve con eager loading (joins, prefetch).

**NAT Gateway:** Servicio de red en la nube que permite que recursos en una subred privada accedan a internet. Tiene costo fijo mensual + costo por tráfico.

**Nginx:** Servidor web y reverse proxy de alto rendimiento. Tradicionalmente usado para servir aplicaciones web y como proxy inverso.

**NoSQL:** Bases de datos no relacionales. Tipos: documentales (MongoDB), clave-valor (Redis, DynamoDB), grafos (Neo4j), columnares (Cassandra).

---

## O

**Object Storage:** Almacenamiento para archivos no estructurados (imágenes, videos, backups). Ejemplos: AWS S3, Cloudflare R2, Backblaze B2.

**Observabilidad:** Capacidad de entender el estado interno de un sistema a partir de sus salidas externas. Tres pilares: logs, metrics, traces. Ver `docs/observabilidad.md`.

**Ollama:** Herramienta para ejecutar modelos de lenguaje localmente (Llama, Mistral, Gemma, etc.) sin conexión a internet. Ideal para desarrollo y prototipado.

**OpenAPI (Swagger):** Especificación para describir APIs REST. Permite generar documentación interactiva y código de cliente/servidor automáticamente.

**OpenCode:** Herramienta CLI de agente de IA que trabaja directamente en repositorios. Lee `AGENTS.md` para instrucciones del proyecto.

**OpenTelemetry:** Estándar open-source para generar, recolectar y exportar datos de telemetría (traces, metrics, logs). Soporta múltiples backends.

**ORM (Object-Relational Mapping):** Técnica que mapea objetos de programación a tablas de base de datos relacional. Ejemplos: SQLAlchemy, Prisma, Hibernate.

---

## P

**PaaS (Platform as a Service):** Plataforma que abstrae la infraestructura y permite desplegar aplicaciones sin administrar servidores. Ejemplos: Railway, Render, Fly.io, Heroku.

**pgvector:** Extensión de PostgreSQL para búsqueda vectorial por similitud. Permite usar PostgreSQL como vector store para RAG sin infraestructura adicional.

**Pinecone:** Base de datos vectorial gestionada en la nube. Optimizada para búsqueda por similitud a gran escala.

**Poetry:** Gestor de dependencias y empaquetado para Python. Define dependencias en `pyproject.toml`.

**Polyrepo / Multi-repo:** Estrategia donde cada proyecto, servicio o librería tiene su propio repositorio Git independiente.

**Pre-commit Hooks:** Scripts que se ejecutan automáticamente antes de cada commit para verificar estilo, tipos, o ejecutar pruebas rápidas. Se configuran en `.pre-commit-config.yaml`.

**Prompt Injection:** Ataque de seguridad donde un usuario malicioso inyecta instrucciones en el prompt para hacer que el LLM ignore sus instrucciones originales o realice acciones no deseadas.

**Pydantic:** Librería de validación de datos para Python usando type hints. Base de FastAPI. Pydantic v2 es la versión actual (2024+).

---

## R

**RAG (Retrieval-Augmented Generation):** Técnica que combina búsqueda de información (retrieval) con generación de texto (LLM). El modelo aumenta sus respuestas con documentos relevantes recuperados de una base de conocimiento.

**Railway:** Plataforma PaaS que permite desplegar aplicaciones desde Git con detección automática de lenguaje, variables de entorno y base de datos incluida.

**Rate Limiting:** Técnica para limitar el número de requests que un cliente puede hacer en un periodo de tiempo. Previene abusos y controla costos.

**RBAC (Role-Based Access Control):** Control de acceso basado en roles. Los permisos se asignan a roles y los roles a usuarios.

**ReAct (Reasoning + Acting):** Patrón de agente de IA que alterna entre razonamiento (pensar qué hacer) y acción (ejecutar herramienta). Ver `por-dominio/agentes-ia.md`.

**Redis:** Base de datos en memoria usada como cache, broker de mensajes y almacén de sesiones. Extremadamente rápida.

**Render:** Plataforma PaaS para desplegar aplicaciones web, APIs, workers y sitios estáticos. Similar a Railway.

**Repository Pattern:** Patrón de diseño que abstrae el acceso a datos detrás de una interfaz, permitiendo cambiar la implementación (SQL, NoSQL, mock) sin afectar la lógica de negocio.

**Reverse Proxy:** Servidor que recibe requests de internet y los redirige al servidor de aplicación interno. Maneja SSL, balanceo de carga, compresión. Ejemplos: Nginx, Caddy, Traefik.

**Rollback:** Proceso de revertir un despliegue a una versión anterior cuando la nueva versión causa problemas.

**Ruff:** Linter y formateador de código extremadamente rápido para Python, escrito en Rust. Reemplaza a flake8, isort, black y otros en una sola herramienta.

---

## S

**Saga Pattern:** Patrón para manejar transacciones distribuidas en microservicios mediante una secuencia de pasos locales con compensación si algo falla.

**SemVer (Semantic Versioning):** Estándar de versionado `MAJOR.MINOR.PATCH`. MAJOR: cambios incompatibles. MINOR: funcionalidad nueva compatible. PATCH: correcciones. Ver `docs/versionado-semver.md`.

**Sentry:** Plataforma de monitoreo de errores que agrupa, rastrea y alerta sobre excepciones en aplicaciones. Ofrece free tier generoso.

**Serverless:** Modelo de computación donde el proveedor cloud gestiona los servidores y tú solo escribes funciones. Pagas por ejecución, no por servidor inactivo.

**Service Mesh:** Capa de infraestructura que gestiona la comunicación entre microservicios (descubrimiento, balanceo, cifrado, observabilidad). Ejemplos: Istio, Linkerd.

**Sharding / Particionado:** Técnica para dividir datos entre múltiples bases de datos para escalar horizontalmente. Común en bases de datos grandes.

**Sphinx:** Generador de documentación para Python. Usa reStructuredText. El estándar para documentación de paquetes Python publicados en PyPI.

**SQLAlchemy:** ORM y toolkit SQL para Python. Soporta operaciones síncronas y asíncronas. Versión 2.0+ usa estilo declarativo moderno.

**SSH (Secure Shell):** Protocolo para acceder de forma segura a servidores remotos. Usa cifrado para proteger la conexión.

**SSL/TLS:** Protocolos criptográficos que proporcionan comunicación segura en internet. El certificado SSL (hoy TLS) es lo que activa HTTPS y el candado verde en el navegador.

**Supabase:** Alternativa open-source a Firebase. Provee PostgreSQL gestionado, autenticación, almacenamiento, funciones edge y soporte para pgvector.

---

## T

**Tailscale:** VPN basada en WireGuard que crea una red privada entre tus dispositivos y servidores. Gratis para uso personal (hasta 100 dispositivos).

**Terraform:** Herramienta de Infraestructura como Código (IaC) para aprovisionar y gestionar recursos en múltiples proveedores cloud. Usa lenguaje HCL.

**Trunk-Based Development:** Estrategia de branching donde los desarrolladores trabajan en ramas de corta duración (máximo 1-2 días) y mergean frecuentemente a `main`.

**Turborepo:** Herramienta para gestionar monorepos JavaScript/TypeScript con cache inteligente de builds y tests.

---

## U

**uv:** Gestor de paquetes y entornos Python extremadamente rápido, escrito en Rust. Reemplaza a pip, pip-tools, virtualenv y Poetry en un solo binario. Desarrollado por Astral (los mismos que Ruff).

---

## V

**Vector Store:** Base de datos optimizada para almacenar y buscar embeddings vectoriales. Usada en RAG para encontrar documentos relevantes por similitud semántica.

**Vercel:** Plataforma para desplegar aplicaciones frontend y funciones serverless. Especialmente optimizada para Next.js.

**Vibe Coding:** Paradigma de desarrollo donde el programador usa asistentes de IA como herramienta principal para escribir código, delegando la sintaxis a la IA. Ver `docs/guia-vibe-coding.md`.

**Virtualenv / venv:** Herramienta para crear entornos Python aislados con sus propias dependencias. El directorio `.venv/` nunca se commitea.

**VPS (Virtual Private Server):** Máquina virtual en un datacenter que tú administras completamente. Alternativa económica al cloud gestionado. Ejemplos: Hetzner, DigitalOcean, Linode.

---

## W

**WAF (Web Application Firewall):** Firewall que analiza tráfico HTTP y bloquea ataques comunes como inyección SQL, XSS y fuerza bruta. Cloudflare WAF es el más popular.

**Webhook:** Callback HTTP que un servicio externo llama cuando ocurre un evento (ej: Stripe notifica un pago, GitHub notifica un push).

**WebSocket:** Protocolo de comunicación bidireccional entre cliente y servidor sobre una única conexión TCP. Ideal para aplicaciones en tiempo real (chat, notificaciones).

**WireGuard:** Protocolo de VPN moderno, simple y rápido. Base de Tailscale.

---

## Y

**YAGNI (You Ain't Gonna Need It):** Principio que establece que no debes implementar funcionalidades que no necesitas ahora, basándote en especulación sobre el futuro.

**YAML:** Formato de serialización de datos legible por humanos. Usado en CI/CD (GitHub Actions), configuración (docker-compose.yml) y IaC (Helm, Ansible).

---

## Referencias Cruzadas

- [Catálogo de Archivos y Carpetas](./catalogo-archivos.md) -- todos los archivos posibles en un proyecto
- [Tipos de Licencias](./tipos-licencias.md) -- guía de licencias de software
- [Principios Arquitectónicos](./principios-arquitectonicos.md) -- fundamentos teóricos
- [Guía de Vibe Coding](./guia-vibe-coding.md) -- niveles de desarrollo con IA
