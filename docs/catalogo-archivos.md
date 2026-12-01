# Catálogo Universal de Archivos y Carpetas en Proyectos de Software

Referencia exhaustiva de TODOS los tipos de carpetas y archivos que una persona puede encontrarse al realizar un proyecto de software, desde desarrollo básico hasta producción empresarial con IA. Cada entrada incluye: nombre, propósito, si se commitea o no, y en qué tipo de proyectos aparece.

---

## Carpetas Universales

### Control de Versiones

| Carpeta | Propósito | Se commitea? | Aparece en |
|---------|-----------|--------------|------------|
| `.git/` | Repositorio Git local (historial, ramas, config) | NO (local) | Todo proyecto con Git |
| `.github/` | Configuraciones de GitHub (workflows, templates, bots) | SI | Proyectos en GitHub |
| `.github/workflows/` | Workflows de GitHub Actions (CI/CD) | SI | Proyectos con CI/CD en GitHub |
| `.github/ISSUE_TEMPLATE/` | Plantillas para nuevos issues | SI | Proyectos con gestión de issues |
| `.github/PULL_REQUEST_TEMPLATE.md` o `.github/PULL_REQUEST_TEMPLATE/` | Plantillas para PRs | SI | Proyectos con revisión de PRs |
| `.gitlab/` | Configuraciones de GitLab (CI/CD) | SI | Proyectos en GitLab |
| `.gitlab-ci.yml` | Pipeline de CI/CD de GitLab | SI | Proyectos en GitLab |
| `.circleci/` | Configuraciones de CircleCI | SI | Proyectos con CircleCI |
| `.dvc/` | Metadatos de DVC (cache, config local) | NO (local, cache) | Proyectos con DVC |
| `.svn/` | Subversion metadata | NO (local) | Legacy SVN |

### Entornos y Dependencias

| Carpeta | Propósito | Se commitea? | Aparece en |
|---------|-----------|--------------|------------|
| `.venv/` o `venv/` o `env/` | Entorno virtual de Python | NUNCA | Proyectos Python |
| `.conda/` | Entorno Conda local | NUNCA | Proyectos con Conda |
| `node_modules/` | Dependencias de Node.js instaladas | NUNCA | Proyectos Node.js/JavaScript |
| `.pnpm-store/` | Cache de paquetes de pnpm | NUNCA | Proyectos con pnpm |
| `.yarn/` | Cache y configuración de Yarn | NO | Proyectos con Yarn |
| `__pycache__/` | Bytecode compilado de Python | NUNCA | Proyectos Python |
| `vendor/` | Dependencias vendoreadas (Go, PHP antiguo) | Depende (Go: SI, PHP: NO) | Go, PHP legacy |
| `target/` | Artefactos de compilación (Java, Rust) | NUNCA | Java, Rust |
| `bin/` o `obj/` | Binarios intermedios (.NET) | NUNCA | .NET/C# |
| `.tox/` | Entornos de testing de Tox | NUNCA | Proyectos Python con Tox |

### IDE y Editores

| Carpeta | Propósito | Se commitea? | Aparece en |
|---------|-----------|--------------|------------|
| `.vscode/` | Configuración de VS Code/Cursor (settings, launch, extensions) | Depende (recomendado SI para config compartida) | VS Code, Cursor |
| `.idea/` | Configuración de JetBrains (PyCharm, IntelliJ, WebStorm) | NO (normalmente en .gitignore) | JetBrains IDEs |
| `.cursor/` | Configuración de Cursor AI (rules, settings) | SI (rules compartidas) | Cursor IDE |
| `.eclipse/` o `.settings/` | Configuración de Eclipse | NO | Eclipse |
| `.project` y `.classpath` | Archivos de proyecto Eclipse | Depende | Eclipse legacy |

### Código Fuente

| Carpeta | Propósito | Aparece en |
|---------|-----------|------------|
| `src/` | Código fuente principal | Casi todo proyecto |
| `app/` o `lib/` | Código fuente (alternativa a src/) | JavaScript, Ruby, Python |
| `api/` | Definiciones de API (Protobuf, OpenAPI, GraphQL) | Proyectos con APIs |
| `pkg/` | Código reutilizable (patrón Go) | Go, a veces Python |
| `cmd/` | Puntos de entrada ejecutables (patrón Go) | Go |
| `internal/` | Código no exportable fuera del módulo (patrón Go) | Go |
| `components/` | Componentes de UI reutilizables | React, Vue, Angular |
| `pages/` o `views/` o `routes/` | Páginas o rutas de la aplicación | Frontend |
| `hooks/` o `composables/` | Hooks/Custom hooks (lógica reutilizable sin UI) | React, Vue 3 |
| `store/` o `state/` | Gestión de estado global | Frontend |
| `services/` | Capa de servicios / lógica de negocio | Backend, fullstack |
| `domain/` o `core/` | Entidades y reglas de negocio (DDD) | Backend |
| `infrastructure/` o `infra/` | Implementaciones de acceso a datos, APIs externas | Backend |
| `middleware/` | Middleware HTTP / capa intermedia | Backend |
| `utils/` o `helpers/` o `common/` | Funciones de utilidad compartidas | Todo proyecto |
| `shared/` | Código compartido entre módulos en monorepos | Monorepos |
| `constants/` | Valores constantes | Todo proyecto |
| `types/` o `interfaces/` | Definiciones de tipos/interfaces | TypeScript |
| `assets/` | Recursos estáticos (imágenes, fuentes, iconos) | Frontend |
| `public/` o `static/` | Archivos públicos servidos directamente | Frontend (React, Vue) |
| `styles/` o `css/` o `scss/` | Hojas de estilo | Frontend |
| `themes/` | Temas visuales de la aplicación | Frontend, CMS |
| `locales/` o `i18n/` o `translations/` | Archivos de traducción / internacionalización | Aplicaciones multi-idioma |
| `plugins/` | Extensiones o plugins | CMS, herramientas extensibles |
| `workers/` | Procesos en segundo plano / workers | Aplicaciones con tareas async |

### Testing

| Carpeta | Propósito | Aparece en |
|---------|-----------|------------|
| `tests/` o `test/` | Tests unitarios y de integración | Todo proyecto serio |
| `__tests__/` | Tests co-localizados (convención Jest) | JavaScript/TypeScript |
| `spec/` | Especificaciones de tests (convención Ruby, Angular) | Ruby, Angular |
| `e2e/` | Tests end-to-end | Proyectos con E2E testing |
| `cypress/` | Tests y configuración de Cypress | Proyectos con Cypress |
| `playwright/` | Tests y configuración de Playwright | Proyectos con Playwright |
| `features/` | Archivos Gherkin (BDD: Cucumber, Behave, pytest-bdd) | Proyectos con BDD |
| `fixtures/` o `__fixtures__/` | Datos de prueba | Tests |
| `mocks/` o `__mocks__/` | Mocks de módulos | Tests (JavaScript) |
| `conftest.py` | Fixtures compartidas de pytest | Tests Python |
| `coverage/` | Reportes de cobertura de código | NUNCA se commitea |
| `.nyc_output/` | Reportes de cobertura (Istanbul/NYC) | NUNCA se commitea |

### Documentación

| Carpeta | Propósito | Se commitea? |
|---------|-----------|--------------|
| `docs/` o `documentation/` | Documentación del proyecto | SI |
| `docs/adr/` | Architecture Decision Records | SI |
| `docs/api/` | Documentación de API | SI |
| `docs/diagrams/` | Diagramas de arquitectura (PlantUML, Mermaid) | SI |
| `examples/` | Ejemplos de uso del proyecto | SI |
| `.readthedocs.yaml` | Configuración de ReadTheDocs | SI |
| `mkdocs.yml` | Configuración de MkDocs | SI |
| `_build/` | Output de Sphinx/MkDocs (HTML generado) | NO |
| `site/` | Documentación generada (MkDocs) | NO |

### Datos y Machine Learning

| Carpeta | Propósito | Se commitea? |
|---------|-----------|--------------|
| `data/` | Datos del proyecto | Depende (DVC o LFS para grandes) |
| `data/raw/` | Datos originales inmutables | Con DVC/Git LFS |
| `data/processed/` | Datos procesados | Con DVC/Git LFS |
| `data/interim/` | Datos intermedios | Con DVC/Git LFS |
| `data/external/` | Datos de fuentes externas | Con DVC/Git LFS |
| `datasets/` | Datasets de entrenamiento/evaluación | Con DVC/Git LFS |
| `models/` | Modelos entrenados serializados | Con DVC/Git LFS |
| `checkpoints/` | Checkpoints de entrenamiento de ML | NO (muy grandes) |
| `notebooks/` | Jupyter Notebooks | SI (sin outputs grandes) |
| `runs/` | Logs de entrenamiento (TensorBoard, etc.) | NO |
| `mlruns/` | Registros de MLflow | NO |
| `wandb/` | Cache de Weights & Biases | NO |
| `embeddings/` | Embeddings precomputados | Con DVC/Git LFS |
| `vector_store/` o `chroma_db/` | Índices de vector store | NO (local) |
| `features/` | Definiciones y lógica de feature engineering | SI |
| `evals/` o `evaluations/` | Datasets y scripts de evaluación de LLMs | SI |
| `experiments/` | Resultados de experimentos de ML | SI (metadatos, no binarios) |
| `reports/` | Reportes generados y figuras | NO (generados) |
| `figures/` | Gráficos y visualizaciones | NO (generados) |
| `prompts/` | Templates de prompts versionados | SI |
| `.cache/` o `~/.cache/` | Cache de datasets HuggingFace | NO |
| `.huggingface/` o `huggingface/` | Cache de modelos HuggingFace | NO |

### Infraestructura y Despliegue

| Carpeta | Propósito | Se commitea? |
|---------|-----------|--------------|
| `docker/` | Dockerfiles organizados | SI |
| `deployment/` | Configuraciones de despliegue | SI |
| `deployment/kubernetes/` o `k8s/` | Manifiestos de Kubernetes | SI |
| `deployment/helm/` o `charts/` | Charts de Helm | SI |
| `deployment/terraform/` o `terraform/` | Configuraciones de Terraform | SI |
| `deployment/tofu/` | Configuraciones de OpenTofu | SI |
| `deployment/ansible/` | Playbooks de Ansible | SI |
| `deployment/serverless/` | Configuraciones serverless | SI |
| `infrastructure/` o `infra/` | IaC del proyecto | SI |
| `iac/` | Infraestructura como código | SI |
| `.terraform/` | Módulos y plugins de Terraform (generado) | NO |
| `volumes/` | Volúmenes Docker persistentes | NO (local) |
| `certs/` o `ssl/` | Certificados SSL/TLS locales | NO (solo en .gitignore) |
| `logs/` | Archivos de log | NO (generados) |
| `monitoring/` | Configuraciones de monitoreo (Grafana, Prometheus) | SI |
| `dashboards/` | Dashboards de monitoreo (JSON de Grafana) | SI |
| `alerts/` | Reglas de alertas | SI |
| `runbooks/` | Procedimientos operativos | SI |

### Build y Distribución

| Carpeta | Propósito | Se commitea? |
|---------|-----------|--------------|
| `dist/` o `build/` | Artefactos de build listos para distribución | NUNCA |
| `.next/` | Build de Next.js | NUNCA |
| `out/` | Output de export estática (Next.js, SvelteKit) | NUNCA |
| `.nuxt/` | Build de Nuxt | NUNCA |
| `.output/` | Output de Nuxt 3 | NUNCA |
| `.svelte-kit/` | Build de SvelteKit | NUNCA |
| `.turbo/` | Cache de Turborepo | NUNCA |
| `storybook-static/` | Build de Storybook | NUNCA |
| `public/build/` | Assets compilados (Remix, etc.) | NUNCA |
| `eggs/` | Paquetes Python (legacy) | NUNCA |
| `*.egg-info/` | Metadatos de paquete Python | NUNCA |
| `wheelhouse/` | Wheels compilados | NO |

### Scripts y Utilidades

| Carpeta | Propósito | Aparece en |
|---------|-----------|------------|
| `scripts/` o `bin/` | Scripts de automatización, deploy, utilidades | Todo proyecto |
| `tools/` | Herramientas auxiliares del proyecto | Proyectos grandes |
| `tasks/` | Tareas automatizadas (Taskfile, Just) | Proyectos con task runners |
| `.husky/` | Git hooks (husky) | Proyectos con husky |
| `.githooks/` | Git hooks personalizados | Cualquier proyecto Git |

### Configuración y Secretos

| Carpeta | Propósito | Se commitea? |
|---------|-----------|--------------|
| `config/` o `conf/` o `cfg/` | Archivos de configuración de la aplicación | SI (sin secretos) |
| `configs/` | Configuraciones de experimentos ML | SI |
| `environments/` | Definiciones de entorno (Docker, Conda) | SI |
| `secrets/` | Secretos locales | NUNCA |
| `.streamlit/` | Configuración de Streamlit | SI |
| `.github/` (raíz) | Configuraciones de GitHub | SI |
| `devcontainer/` o `.devcontainer.json` | Configuración de Dev Containers (VS Code) | SI |
| `.gitpod.yml` | Configuración de Gitpod | SI |

### Runtime y Cache de Herramientas

| Carpeta | Propósito | Se commitea? |
|---------|-----------|--------------|
| `.pytest_cache/` | Cache de pytest | NUNCA |
| `.mypy_cache/` | Cache de mypy | NUNCA |
| `.ruff_cache/` | Cache de Ruff | NUNCA |
| `.pyre/` | Servidor Pyre | NUNCA |
| `.eslintcache/` | Cache de ESLint | NUNCA |
| `.prettierrc` (cache) | Cache de Prettier | NUNCA |
| `.parcel-cache/` | Cache de Parcel bundler | NUNCA |
| `.cache/` | Cache genérico | NUNCA |
| `tmp/` o `temp/` | Archivos temporales | NUNCA |
| `.direnv/` | Cache de direnv | NUNCA |

### Monorepo Tools

| Carpeta | Propósito | Se commitea? |
|---------|-----------|--------------|
| `packages/` | Paquetes compartidos en monorepo | SI |
| `apps/` | Aplicaciones en monorepo | SI |
| `libs/` | Librerías compartidas (Nx) | SI |
| `.nx/` | Cache de Nx | NUNCA |
| `.lerna/` | Metadatos de Lerna | NO |

---

## Archivos Universales

### Raíz del Proyecto: Gestión del Repositorio

| Archivo | Propósito | Requerido? |
|---------|-----------|------------|
| `.gitignore` | Exclusiones de Git | SI - obligatorio |
| `.gitattributes` | Atributos de Git (finales de línea, LFS) | Opcional |
| `.gitkeep` | Mantener carpetas vacías en Git | Hack común |
| `README.md` | Documentación principal del proyecto | SI - obligatorio |
| `LICENSE` o `LICENSE.md` o `LICENSE.txt` | Licencia del software | SI - muy recomendado |
| `CONTRIBUTING.md` | Guía para contribuidores | Recomendado |
| `CODE_OF_CONDUCT.md` | Código de conducta | Recomendado |
| `SECURITY.md` | Política de seguridad | Recomendado |
| `CHANGELOG.md` | Registro de cambios | Recomendado |
| `SUPPORT.md` | Información de soporte | Opcional |
| `FUNDING.yml` | Información de financiamiento (GitHub Sponsors) | Opcional |
| `CODEOWNERS` | Propietarios de código por path (GitHub) | Opcional |
| `ACKNOWLEDGMENTS.md` o `AUTHORS.md` | Créditos y autores | Opcional |
| `.mailmap` | Mapeo de nombres para Git | Opcional |
| `.editorconfig` | Configuración de estilo entre editores | Recomendado |

### Raíz del Proyecto: Reglas y Contexto para IA

| Archivo | Propósito | Aparece en |
|---------|-----------|------------|
| `RULES.md` | Reglas de desarrollo del proyecto | Proyectos con IA |
| `CONTEXTO.md` | Contexto del proyecto para asistentes IA | Proyectos con IA |
| `AGENTS.md` | Instrucciones para agentes de IA (OpenCode, Claude Code) | Proyectos con IA |
| `CLAUDE.md` | Instrucciones específicas para Claude Code | Proyectos con Claude Code |
| `.cursorrules` o `.cursor/rules` | Reglas para Cursor AI | Proyectos con Cursor |
| `.github/copilot-instructions.md` | Instrucciones para GitHub Copilot | Proyectos con Copilot |
| `.windsurfrules` | Reglas para Windsurf | Proyectos con Windsurf |
| `.aider.conf.yml` | Configuración para Aider | Proyectos con Aider |

### Raíz del Proyecto: Lenguajes y Frameworks

| Archivo | Lenguaje/Ecosistema | Propósito |
|---------|---------------------|-----------|
| `pyproject.toml` | Python | Dependencias, build, config herramientas |
| `setup.py` | Python legacy | Script de instalación (obsoleto, usar pyproject.toml) |
| `setup.cfg` | Python legacy | Configuración declarativa (obsoleto) |
| `requirements.txt` | Python | Dependencias pip |
| `requirements-dev.txt` | Python | Dependencias de desarrollo |
| `Pipfile` / `Pipfile.lock` | Python (Pipenv) | Dependencias con lock |
| `environment.yml` | Python (Conda) | Entorno Conda |
| `package.json` | Node.js/JavaScript | Dependencias, scripts, metadata |
| `package-lock.json` | Node.js (npm) | Lock de dependencias exactas |
| `yarn.lock` | Node.js (Yarn) | Lock de dependencias exactas |
| `pnpm-lock.yaml` | Node.js (pnpm) | Lock de dependencias exactas |
| `bun.lockb` | Node.js (Bun) | Lock de dependencias (binario) |
| `tsconfig.json` | TypeScript | Configuración del compilador TypeScript |
| `jsconfig.json` | JavaScript | Configuración de paths (VS Code) |
| `Cargo.toml` | Rust | Dependencias, metadata, build |
| `Cargo.lock` | Rust | Lock de dependencias exactas |
| `go.mod` | Go | Módulo y dependencias |
| `go.sum` | Go | Checksums de dependencias |
| `Gemfile` / `Gemfile.lock` | Ruby | Dependencias con lock |
| `composer.json` / `composer.lock` | PHP | Dependencias con lock |
| `pom.xml` | Java (Maven) | Build, dependencias |
| `build.gradle` / `build.gradle.kts` | Java/Kotlin (Gradle) | Build, dependencias |
| `settings.gradle` | Java/Kotlin (Gradle) | Configuración de proyecto multi-módulo |
| `pubspec.yaml` | Dart/Flutter | Dependencias |
| `mix.exs` | Elixir | Build, dependencias |
| `rebar.config` | Erlang | Build, dependencias |
| `CMakeLists.txt` | C/C++ (CMake) | Configuración de build |
| `Makefile` | C/C++/General | Tareas de build automatizadas |
| `meson.build` | C/C++ (Meson) | Sistema de build |

### Raíz del Proyecto: Linters y Formateadores

| Archivo | Herramienta | Propósito |
|---------|------------|-----------|
| `.prettierrc` / `.prettierrc.json` / `prettier.config.js` | Prettier | Formateo de código |
| `.prettierignore` | Prettier | Archivos a ignorar |
| `eslint.config.js` / `.eslintrc.js` / `.eslintrc.json` | ESLint | Linting JavaScript/TypeScript |
| `.eslintignore` | ESLint | Archivos a ignorar |
| `.stylelintrc` | Stylelint | Linting CSS/SCSS |
| `.markdownlint.json` | markdownlint | Linting Markdown |
| `.yamllint` | yamllint | Linting YAML |
| `.shellcheckrc` | ShellCheck | Linting shell scripts |
| `.vale.ini` | Vale | Linting de prosa/documentación |
| `.codespellrc` | codespell | Corrector ortográfico |
| `.hadolint.yaml` | Hadolint | Linting Dockerfiles |
| `.browserslistrc` | Browserslist | Configuración de navegadores soportados |
| `.npmignore` | npm | Archivos a excluir del paquete npm |
| `.dockerignore` | Docker | Archivos a excluir del contexto de build |
| `.gitmessage` | Git | Plantilla de mensaje de commit |

### Raíz del Proyecto: Build y Bundlers

| Archivo | Herramienta | Propósito |
|---------|------------|-----------|
| `vite.config.ts` / `vite.config.js` | Vite | Configuración de Vite |
| `next.config.js` / `next.config.ts` | Next.js | Configuración de Next.js |
| `webpack.config.js` | Webpack | Configuración de Webpack |
| `rollup.config.js` | Rollup | Configuración de Rollup |
| `esbuild.config.js` | esbuild | Configuración de esbuild |
| `turbo.json` | Turborepo | Pipeline de tareas |
| `nx.json` | Nx | Configuración de Nx |
| `lerna.json` | Lerna | Configuración de monorepo |
| `babel.config.js` / `.babelrc` | Babel | Transpilación JavaScript |
| `postcss.config.js` | PostCSS | Procesamiento CSS |
| `tailwind.config.js` / `tailwind.config.ts` | Tailwind CSS | Configuración de Tailwind |
| `astro.config.mjs` | Astro | Configuración de Astro |
| `svelte.config.js` | Svelte | Configuración de Svelte/SvelteKit |
| `nuxt.config.ts` | Nuxt | Configuración de Nuxt |
| `remix.config.js` | Remix | Configuración de Remix |
| `gatsby-config.js` | Gatsby | Configuración de Gatsby |

### Raíz del Proyecto: Testing y Calidad

| Archivo | Herramienta | Propósito |
|---------|------------|-----------|
| `pytest.ini` / `tox.ini` / `pyproject.toml [tool.pytest]` | pytest | Configuración de pytest |
| `jest.config.ts` / `jest.config.js` | Jest | Configuración de Jest |
| `vitest.config.ts` | Vitest | Configuración de Vitest |
| `playwright.config.ts` | Playwright | Configuración de Playwright |
| `cypress.config.ts` | Cypress | Configuración de Cypress |
| `.pre-commit-config.yaml` | pre-commit | Git hooks automáticos |
| `.commitlintrc.js` | commitlint | Validación de mensajes de commit |
| `conftest.py` | pytest | Fixtures compartidas |
| `noxfile.py` | Nox | Automatización de testing multi-entorno |
| `tox.ini` | Tox | Testing multi-entorno Python |
| `sonar-project.properties` | SonarQube | Análisis de calidad de código |
| `.snyk` | Snyk | Escaneo de vulnerabilidades |
| `.trivyignore` | Trivy | Exclusiones de escaneo de seguridad |

### Raíz del Proyecto: Despliegue y Hosting

| Archivo | Plataforma | Propósito |
|---------|-----------|-----------|
| `Dockerfile` | Docker | Definición de imagen de contenedor |
| `docker-compose.yml` / `docker-compose.yaml` | Docker | Orquestación de servicios |
| `docker-compose.override.yml` | Docker | Overrides locales |
| `Caddyfile` | Caddy | Configuración de reverse proxy |
| `nginx.conf` | Nginx | Configuración de servidor web |
| `Procfile` | Heroku | Definición de procesos |
| `app.json` | Heroku | Metadata de aplicación |
| `netlify.toml` | Netlify | Configuración de despliegue |
| `vercel.json` | Vercel | Configuración de despliegue |
| `fly.toml` | Fly.io | Configuración de despliegue |
| `render.yaml` | Render | Configuración de despliegue |
| `railway.json` / `railway.toml` | Railway | Configuración de despliegue |
| `wrangler.toml` / `wrangler.json` | Cloudflare Workers | Configuración de workers |
| `serverless.yml` | Serverless Framework | Configuración serverless |
| `samconfig.toml` | AWS SAM | Configuración serverless |
| `cdk.json` | AWS CDK | Configuración de infraestructura |
| `terraform.tfvars` | Terraform | Variables de Terraform |
| `pulumi.yaml` / `Pulumi.yaml` | Pulumi | Proyecto de infraestructura |
| `Pulumi.stack.yaml` | Pulumi | Configuración de stack |
| `ansible.cfg` | Ansible | Configuración de Ansible |
| `helmfile.yaml` | Helmfile | Orquestación de charts Helm |
| `.helmignore` | Helm | Exclusiones de chart |

### Raíz del Proyecto: Variables de Entorno y Secretos

| Archivo | Se commitea? | Propósito |
|---------|--------------|------------|
| `.env` | NUNCA | Variables de entorno locales |
| `.env.example` | SI | Plantilla de variables requeridas |
| `.env.development` | NO | Variables de desarrollo |
| `.env.staging` | NO | Variables de staging |
| `.env.production` | NO | Variables de producción |
| `.env.local` | NUNCA | Variables locales (sobrescribe .env) |
| `.env.test` | NO | Variables de testing |
| `.envrc` | NO | Variables de entorno direnv |
| `service-account.json` | NUNCA | Credenciales de Google Cloud |
| `credentials.json` | NUNCA | Credenciales genéricas |

### Raíz del Proyecto: Configuración del Entorno de Desarrollo

| Archivo | Herramienta | Propósito |
|---------|------------|-----------|
| `.nvmrc` | nvm (Node Version Manager) | Versión de Node.js requerida |
| `.node-version` | nodenv / fnm | Versión de Node.js requerida |
| `.python-version` | pyenv | Versión de Python requerida |
| `.ruby-version` | rbenv / rvm | Versión de Ruby requerida |
| `.terraform-version` | tfenv | Versión de Terraform requerida |
| `.tool-versions` | asdf | Versiones de múltiples herramientas |
| `.java-version` | jenv | Versión de Java requerida |
| `.sdkmanrc` | SDKMAN | Versiones de SDKs |
| `devcontainer.json` | VS Code DevContainers | Configuración de contenedor de desarrollo |
| `flake.nix` / `flake.lock` | Nix | Entorno de desarrollo reproducible |
| `shell.nix` | Nix | Shell de desarrollo |
| `.air.toml` | Air (Go) | Hot reload para Go |
| `Taskfile.yml` | Task | Task runner (alternativa a Makefile) |
| `justfile` | Just | Command runner (alternativa a Makefile) |

### Raíz del Proyecto: Monitoreo y Observabilidad

| Archivo | Herramienta | Propósito |
|---------|------------|-----------|
| `sentry.properties` | Sentry | Configuración de Sentry |
| `opentelemetry.yml` | OpenTelemetry | Configuración de telemetría |
| `log_config.yaml` | Varios | Configuración de logging |

### Raíz del Proyecto: DVC y ML

| Archivo | Herramienta | Propósito |
|---------|------------|-----------|
| `dvc.yaml` | DVC | Pipeline de datos/ML |
| `dvc.lock` | DVC | Lock de estado del pipeline |
| `params.yaml` | DVC | Parámetros del pipeline |
| `metrics.json` | DVC | Métricas generadas |
| `MLproject` | MLflow | Definición de proyecto MLflow |
| `conda.yaml` | MLflow | Entorno Conda para MLflow |
| `Dockerfile.ml` | Proyectos ML | Dockerfile para entrenamiento |

### Otros Archivos de Raíz

| Archivo | Propósito |
|---------|-----------|
| `Makefile` | Tareas automatizadas (build, test, deploy, clean) |
| `.env` | Variables de entorno locales (NUNCA committeada) |
| `NOTICE` | Avisos de terceros (requerido por Apache 2.0 en algunos casos) |
| `CITATION.cff` | Información de citación académica |
| `.all-contributorsrc` | Configuración de All Contributors |
| `renovate.json` | Configuración de Renovate (actualización de dependencias) |
| `.github/dependabot.yml` | Configuración de Dependabot |
| `.release-it.json` | Configuración de release-it |
| `.cz.toml` / `.czrc` | Configuración de Commitizen |
| `pyoxidizer.toml` | PyOxidizer (empaquetado Python) |
| `briefcase.toml` | Briefcase (apps nativas Python) |
| `manifest.json` | Extensiones de navegador, PWA |
| `robots.txt` | Exclusiones de crawlers web |
| `sitemap.xml` | Mapa del sitio |
| `favicon.ico` | Icono del sitio |
| `.htaccess` | Configuración de Apache HTTP Server |
| `_redirects` | Redirecciones (Netlify) |
| `_headers` | Cabeceras HTTP (Netlify) |
| `.slugignore` | Archivos a excluir en Heroku |

---

## Archivos Específicos de IA y LLMs

| Archivo | Propósito |
|---------|-----------|
| `prompts/*.txt` / `prompts/*.yaml` | Prompts versionados como código |
| `evals/*.json` / `evals/*.yaml` | Datasets de evaluación de LLMs |
| `guardrails/config.yml` | Configuración de guardrails de contenido |
| `model_card.md` | Documentación del modelo (Hugging Face) |
| `inference_config.yaml` | Configuración de inferencia (temperatura, max_tokens) |
| `finetuning_config.yaml` | Configuración de fine-tuning |
| `.openai_cache/` | Cache de respuestas de OpenAI (NO commitear) |

---

## Resumen: Qué SIEMPRE Debe Estar en un Proyecto

### Mínimo Absoluto
```
mi-proyecto/
├── .gitignore          # Obligatorio
├── README.md           # Obligatorio
├── LICENSE             # Muy recomendado
└── [código fuente]     # Obviamente
```

### Proyecto Profesional
```
mi-proyecto/
├── .gitignore
├── .editorconfig
├── .pre-commit-config.yaml
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
├── [manifiesto de dependencias]
├── src/ o app/
├── tests/
├── docs/
├── .github/workflows/ci.yml
└── Dockerfile (opcional)
```

### Proyecto con IA / Vibe Coding
Todo lo de "Proyecto Profesional" más:
```
├── RULES.md
├── CONTEXTO.md
├── AGENTS.md
├── .cursor/rules (o .cursorrules)
├── .env.example
├── prompts/
└── evals/
```

---

## Referencias Cruzadas

- [.gitignore Definitivo](./gitignore-definitivo.md) -- exclusiones por tipo de proyecto
- [Entornos Virtuales](./entornos-virtuales.md) -- .venv, .env, gestión de entornos
- [Archivos IA Esenciales](./archivos-ia-esenciales.md) -- RULES.md, CONTEXTO.md, AGENTS.md
- [Estructura de Carpetas](./estructura-carpetas.md) -- principios de organización
- [Glosario](./glosario.md) -- definiciones de todos los términos
