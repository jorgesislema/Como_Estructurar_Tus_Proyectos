# RULES.md -- Plantilla de Reglas de Desarrollo

Copiar este archivo a la raíz del proyecto y adaptar los valores entre corchetes.

---

```markdown
# Reglas del Proyecto [NOMBRE_DEL_PROYECTO]

## Lenguaje y Estilo
- Lenguaje: [Python 3.12 | TypeScript 5.x | etc.]
- Formateo: [Ruff | Prettier | Black | ESLint]
- Longitud máxima de línea: [88 | 100 | 120] caracteres
- Nombres de variables: [snake_case | camelCase]
- Nombres de clases: [PascalCase]
- Constantes: [UPPER_SNAKE_CASE | UPPER_CASE]

## Tipos y Validación
- [mypy --strict | TypeScript strict: true]
- [Prohibir `Any` | Prohibir `any`]
- Todas las funciones públicas con anotaciones de tipo
- [Pydantic v2 | Zod | Yup] para validación de datos

## Arquitectura
- [Clean Architecture | Hexagonal | MVC | Vertical Slices]
- Capas: [presentación -> aplicación -> dominio -> infraestructura]
- [Inyección de dependencias | Service Locator]
- [Repository pattern | Active Record]
- Dependencias siempre apuntan hacia adentro (capas internas)

## Documentación
- Docstrings en formato [Google | NumPy | JSDoc]
- Todo módulo público debe tener docstring
- Toda función pública debe tener docstring con parámetros y retorno
- Mantener [README.md | CONTEXTO.md] actualizado
- [ADRs para decisiones arquitectónicas | No requerido]

## Testing
- Framework: [Pytest | Vitest | Jest | Mocha]
- Cobertura mínima: [70% | 80% | 90%]
- Toda nueva funcionalidad requiere tests
- Nombrar tests: test_[módulo]_[funcionalidad]_[escenario]
- [Fixtures en conftest.py | Test fixtures en archivo compartido]
- Mocking de servicios externos

## Git y Commits
- Conventional Commits: feat:, fix:, docs:, test:, refactor:, chore:, ci:
- [GitHub Flow | GitFlow | Trunk-Based Development]
- No hacer commit si los tests no pasan
- No hacer commit de secretos, claves API, .env, .venv/
- No hacer commit de archivos generados (build/, dist/, __pycache__/)

## Seguridad
- Claves API y secretos en variables de entorno (NUNCA en código fuente)
- Usar [.env + python-dotenv | .env + dotenv | Doppler | Infisical]
- [Dependabot | Renovate] para actualizaciones de seguridad
- [pip-audit | npm audit | cargo audit] en CI
- No usar eval(), exec(), Function()

## Performance
- Evitar consultas N+1 en base de datos
- [Paginación | Cursor-based pagination] para listados grandes
- [Redis | Memcached] para cache
- Cerrar conexiones y archivos explícitamente

## Prohibiciones
- NO usar [Any | any | unknown sin validación]
- NO usar [print() | console.log] para debugging (usa logging)
- NO hardcodear valores de configuración
- NO dependencias circulares
- NO imports relativos (usar imports absolutos)
- NO modificar pyproject.toml / package.json sin consultar
- NO introducir nuevas dependencias sin consultar
- NO eliminar tests existentes

## Herramientas de IA (si aplica)
- [Cursor rules en .cursor/rules]
- [Copilot instructions en .github/copilot-instructions.md]
- [AGENTS.md con instrucciones para agentes]
- Al pedirle a la IA: incluir contexto del proyecto
```

---

## Instrucciones de Uso

1. Copiar esta plantilla a `RULES.md` en la raíz del proyecto
2. Eliminar las opciones que no aplican (dejando la que usas)
3. Completar los valores entre corchetes
4. Adaptar secciones según el stack del proyecto
5. Committear y mantener actualizado
