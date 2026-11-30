# Networking y Seguridad: DNS, CDN, HTTPS, WAF, Firewalls

Mientras escribes código en VSCode, todo funciona en `localhost`. Pero en el mundo real hay DNS, HTTPS, firewalls, CDNs y una capa completa de infraestructura de red que tu aplicación necesita para ser accesible y segura. Esto es lo que el editor no te muestra.

---

## 1. Dominio y DNS

### Cómo funciona

Cuando un usuario escribe `tudominio.com` en el navegador:

```
Usuario escribe "tudominio.com"
    |
[DNS Resolver] -> Que IP tiene tudominio.com?
    |
[Nameservers] -> tudominio.com tiene IP 192.168.1.100
    |
[Navegador] -> Conecta a 192.168.1.100 (tu servidor)
```

### Comprar un dominio

Registradores recomendados (2024-2025):

| Registrador | Precio .com | DNS incluido | Privacy gratis | Notas |
|-------------|-------------|--------------|----------------|-------|
| Cloudflare | Precio de costo | Sí | Sí | Mejor opción global |
| Namecheap | $10-14/ano | Sí | Sí | Buen soporte |
| Porkbun | $10/ano | Sí | Sí | Barato y simple |
| GoDaddy | $12-20/ano | Sí | No (cuesta extra) | Evitar: upsells agresivos |

Regla: nunca compres dominio y hosting en el mismo lugar. Si el hosting falla, puedes apuntar el dominio a otro lado en minutos.

### Configuración de DNS

Registros DNS comunes:

| Tipo | Nombre | Valor | Propósito |
|------|--------|-------|-----------|
| A | @ | 192.168.1.100 | IP del servidor (dominio raíz) |
| A | www | 192.168.1.100 | IP para www.tudominio.com |
| CNAME | api | tudominio.com | Subdominio api.tudominio.com |
| CNAME | app | vercel.app | Subdominio apunta a Vercel |
| MX | @ | aspmx.l.google.com | Servidor de correo |
| TXT | @ | v=spf1... | Verificación de email (SPF) |
| TXT | _acme-challenge | ... | Verificación de SSL (Let's Encrypt) |

### Patrón típico para proyecto con frontend + API

```
tudominio.com         -> CNAME -> Vercel/Netlify (frontend)
www.tudominio.com     -> CNAME -> Vercel/Netlify
api.tudominio.com     -> A      -> IP del VPS (backend API)
                      -> CNAME -> Railway/Render (backend PaaS)
```

---

## 2. HTTPS y SSL/TLS

### Por qué es obligatorio

- Navegadores marcan sitios HTTP como "No seguro"
- APIs externas (OpenAI, Stripe, Google) rechazan requests desde orígenes HTTP
- Los datos viajan encriptados (contraseñas, tarjetas, datos personales)
- Es gratis (Let's Encrypt)

### Cómo obtener HTTPS

**Si usas PaaS (Railway, Render, Vercel, Fly.io, Heroku):**
Automático. La plataforma gestiona los certificados. No tienes que hacer nada.

**Si usas VPS:**

Opción 1: Caddy (recomendado, el más simple)
```bash
# Caddyfile
tudominio.com {
    reverse_proxy localhost:8000
}
```
Caddy obtiene y renueva certificados SSL automáticamente. Cero configuración.

Opción 2: Nginx + Certbot
Nginx como reverse proxy + Certbot para certificados Let's Encrypt. Más configuración pero más control.

Opción 3: Traefik (si usas Docker)
Reverse proxy que detecta contenedores automáticamente y les asigna HTTPS.

**Si usas Cloudflare:**
Puedes usar el proxy de Cloudflare que automáticamente provee HTTPS entre el usuario y Cloudflare. Entre Cloudflare y tu servidor puedes usar HTTP (si es seguro en tu red) o HTTPS con certificado de Cloudflare.

---

## 3. CDN (Content Delivery Network)

### Qué es

Una red de servidores distribuidos globalmente que almacenan copias de tu contenido estático (imágenes, CSS, JS, HTML) cerca de los usuarios.

Sin CDN: un usuario en Tokyo descarga una imagen desde tu servidor en Virginia (200ms de latencia).
Con CDN: el usuario en Tokyo descarga la imagen desde el nodo CDN en Tokyo (5ms de latencia).

### Cuándo necesitas CDN

- Tu audiencia es global (usuarios en múltiples continentes)
- Sirves archivos estáticos grandes (imágenes, videos, PDFs)
- Necesitas protección básica contra DDoS
- Tu sitio es público (no una app interna)

### Cuándo NO necesitas CDN
- API que devuelve JSON (no se cachea bien en CDN)
- App con solo usuarios locales (todo en un país)
- Prototipo o MVP (optimización prematura)

### Proveedores de CDN

| Proveedor | Precio | Ideal para |
|-----------|--------|-----------|
| Cloudflare | Gratis (plan básico) | Todo. La mejor opción para empezar |
| AWS CloudFront | Pago por uso | Si ya estás en AWS |
| Vercel Edge Network | Incluido | Si usas Vercel |
| Netlify Edge | Incluido | Si usas Netlify |
| Fastly | Pago por uso | Alto tráfico, personalización avanzada |
| BunnyCDN | Pay-as-you-go | Barato y simple |

---

## 4. WAF (Web Application Firewall)

### Qué es

Un firewall que analiza tráfico HTTP y bloquea ataques comunes: inyección SQL, XSS, CSRF, fuerza bruta, bots maliciosos.

### Cuándo necesitas WAF

- Tu aplicación maneja datos sensibles o pagos
- Eres objetivo de ataques (proyecto visible públicamente)
- Necesitas compliance (PCI DSS, SOC2, HIPAA)
- Recibes tráfico significativo (> 10K requests/día)

### Soluciones WAF

| Solución | Precio | Complejidad |
|----------|--------|-------------|
| Cloudflare WAF | Gratis (5 reglas) / Pro $20/mes | Baja |
| AWS WAF | Pago por regla/request | Media |
| OWASP ModSecurity | Gratis | Alta (auto-gestionado) |
| Fastly WAF | Pago por uso | Media |

Para el 95% de proyectos: Cloudflare WAF gratuito es suficiente. Actívalo desde el día 1.

---

## 5. Firewalls de Red

El VPS que alquilas viene con puertos abiertos. Si no los cierras, cualquiera puede intentar conectarse.

### Puertos mínimos necesarios

| Puerto | Servicio | Recomendación |
|--------|----------|---------------|
| 22 | SSH | Cambiar a puerto no estándar o usar VPN |
| 80 | HTTP | Abierto (redirige a HTTPS) |
| 443 | HTTPS | Abierto |
| 5432 | PostgreSQL | CERRADO al mundo. Solo localhost o red interna |
| 6379 | Redis | CERRADO al mundo. Solo localhost |
| 27017 | MongoDB | CERRADO al mundo. Solo localhost |

### Reglas básicas de firewall en VPS

1. Solo abrir puertos 80 y 443 al mundo
2. SSH (22) solo desde tu IP o mediante VPN
3. Bases de datos solo aceptan conexiones desde localhost o IPs de tu aplicación
4. Usar `ufw` (Linux) o el firewall del proveedor cloud para configurarlo

---

## 6. VPN y Acceso Seguro

Cuando tu aplicación crece, necesitas acceder a recursos internos de forma segura:

- Acceder a la base de datos de producción para debugging
- Conectarte a servidores de staging
- Administrar infraestructura

### Opciones

**Tailscale (recomendado):** VPN mesh basada en WireGuard. Gratis para hasta 100 dispositivos. Instalas el agente en cada servidor y máquina, y crea una red privada entre ellas. La forma más simple de acceso seguro.

**Cloudflare Zero Trust / Tunnel:** Acceso a servicios internos sin exponer puertos públicos. Gratis para hasta 50 usuarios.

**WireGuard:** VPN tradicional, rápida, pero requiere más configuración manual.

---

## 7. Secretos y Variables de Entorno en Producción

### El problema

En local usas `.env`. En producción necesitas:

1. No exponer secretos en el código fuente
2. No exponer secretos en logs
3. Rotar secretos periódicamente
4. Diferentes secretos para diferentes entornos
5. Saber quién accedió a qué secreto (audit trail)

### Soluciones por nivel

**Nivel básico (proyecto personal):**
Variables de entorno del sistema operativo o del gestor de procesos (systemd, Docker env, PaaS dashboard).

**Nivel intermedio (startup):**
- GitHub Secrets + GitHub Actions (inyecta en CI/CD)
- Vercel/Railway/Render Environment Variables (panel de la plataforma)
- Doppler (gestión centralizada de secretos, free tier generoso)

**Nivel avanzado (empresa):**
- AWS Secrets Manager / Parameter Store
- GCP Secret Manager
- Azure Key Vault
- HashiCorp Vault

### Reglas de seguridad con secretos

1. **NUNCA** commitear secretos en el código fuente
2. Usar `.env.example` (sin valores reales) para documentar qué variables se necesitan
3. Si accidentalmente commiteaste un secreto, rótalo inmediatamente (cambiarlo en el proveedor)
4. Usar `git-secrets` o `detect-secrets` en pre-commit hooks para evitar leaks
5. Limitar acceso a secretos por necesidad (solo CI/CD y admin)
6. Auditar quién accede a secretos

---

## 8. Checklist de Seguridad Básica (Imprescindible)

```
[ ] HTTPS activo (no aceptar HTTP, redirigir a HTTPS)
[ ] Firewall configurado (solo puertos necesarios abiertos)
[ ] SSH solo con clave (no contraseña)
[ ] Base de datos NO expuesta a internet
[ ] .env en .gitignore
[ ] API keys de producción diferentes a las de desarrollo
[ ] Dependencias actualizadas (Dependabot/Renovate activo)
[ ] Rate limiting activo en la API
[ ] CORS configurado (solo orígenes de confianza, no *)
[ ] Cabeceras de seguridad (HSTS, X-Frame-Options, CSP)
[ ] Backups automáticos de base de datos
[ ] Cloudflare (o similar) como proxy delante del servidor
```

---

## Referencias Cruzadas

- [Decisión de Infraestructura](./decision-infraestructura.md) -- Donde ejecutar
- [Arquitecturas de Despliegue](./arquitecturas-despliegue.md) -- Cómo estructurar
- [Entornos y Stages](./entornos-y-stages.md) -- Separación de entornos
- [Bases de Datos](./bases-datos-almacenamiento.md) -- Almacenamiento seguro
- [CI/CD y GitOps](./cicd-gitops.md) -- Automatización segura
