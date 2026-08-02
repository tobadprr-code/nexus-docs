# TECH_STACK.md
## Tech Stack de Nexus

Decisiones técnicas, arquitectura y razones detrás de cada tecnología elegida.

---

## Principios de Selección Tecnológica

### 1. Confiabilidad > Novedad
- Elegimos tecnologías probadas, no las nuevas
- Mejor usar algo de 5 años que funciona que algo de 6 meses que puede morir

### 2. Mantenibilidad > Velocidad
- Código que otros (o futuro yo) puedan entender
- Documentación clara, no "clever code"

### 3. Escalabilidad desde inicio
- Arquitectura que aguante 10 usuarios, 1000, 10000
- No "optimizamos cuando crezca"

### 4. Arquitectura agnóstica
- Máxima flexibilidad para cambiar tecnologías sin perder datos
- Nunca lock-in a vendor

### 5. Stack mínimo
- Menos dependencias = menos problemas
- Agregar tech solo cuando sea necesario

---

## Backend

### Lenguaje
**Decisión:** PHP (legacy) + migración gradual a FastAPI (Python)

#### PHP (Nexus Gym actual)
**Razones:**
- Conocimiento previo del founder
- Rápido para MVP
- Hosting commodity (barato)
- Bueno para automaciones y scripts

**Limitaciones:**
- No es escalable tipo modern SaaS
- Cultura de code quality variable
- Menos ideal para IA/ML

**Plan:**
- Mantener Nexus Gym en PHP mientras funcione
- Nuevos productos en Python/FastAPI
- Migración gradual en el futuro si es necesario

#### FastAPI (Python) — Próximos productos
**Razones:**
- Moderno y tipado (type hints)
- Excelente documentación automática (OpenAPI/Swagger)
- Perfecto para APIs REST
- Mejor para IA/LLMs
- Escalable horizontalmente

**Estructura:**
```
/backend
  /app
    /finance (módulo 1)
    /gym (módulo 2)
    /secure (módulo 3)
    /shared (enums, exceptions, utils)
  /tests
  /migrations (Alembic)
  requirements.txt
  .env.example
```

### Base de datos

#### Primaria: PostgreSQL
**Razones:**
- ACID compliance (transacciones seguras)
- Escalable
- Soporte para JSON nativo
- Replicación y backup maduro
- Standard en SaaS

**Decisiones de esquema:**
- UUIDs para IDs (no auto-increment)
- Soft deletes (deleted_at timestamps)
- Auditoría de cambios en tablas sensibles
- Índices en campos de búsqueda frecuente

#### Secundaria: Redis
**Uso:** Caché, sesiones, rate limiting

**Razones:**
- Velocidad (in-memory)
- Excelente para sesiones de usuario
- Rate limiting nativo
- Pub/sub para eventos

**Decisión:** Agregar solo cuando sea necesario (MVP no lo necesita)

#### No vamos a usar: Mongo, DynamoDB, etc.
- Relational es mejor para negocio (transacciones, reports)
- Overhead de NoSQL no es necesario

### ORMs y Migrations

**ORM:** SQLAlchemy + Alembic
**Razones:**
- SQLAlchemy es el estándar en Python
- Type hints para seguridad
- Queries complejas fácilmente
- Agnostic a DB (fácil migrar)

**Alembic:**
- Versionamiento de schema
- Rollbacks seguros
- Colaboración en equipo

### Authentication & Authorization

#### JWT (JSON Web Tokens)
**Stack:**
- Access Token (15 min)
- Refresh Token (7 días)
- httpOnly cookies (protección contra XSS)

**Razones:**
- Stateless (escalable)
- Standard en APIs REST
- Seguro si se implementa bien

#### Password hashing
**Algoritmo:** Bcrypt
**Razones:**
- Lento (resistente a brute force)
- Adaptativo (costo aumenta con el tiempo)
- No salting manual (lo hace bcrypt)

#### Roles & Permissions
**Modelo:** RBAC (Role-Based Access Control)
**Roles típicos:** Admin, Manager, Viewer, Client

```python
# Estructura
User -> Role -> Permissions
# Ej: Admin tiene permission.delete_user
```

### API Design

#### Principios
- RESTful cuando sea posible
- Versionless (en arquitectura mantenemos compatibilidad)
- Errores con HTTP status codes claros
- JSON como standard

#### Endpoints estándar
```
GET /api/resource          — Listar
GET /api/resource/:id      — Detalle
POST /api/resource         — Crear
PUT /api/resource/:id      — Actualizar (replace)
PATCH /api/resource/:id    — Actualizar (partial)
DELETE /api/resource/:id   — Eliminar
```

#### Response format
```json
{
  "success": true,
  "data": { },
  "error": null,
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100
  }
}
```

#### Error handling
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "details": [
      {"field": "email", "error": "required"}
    ]
  }
}
```

### Automatización & Integraciones

#### n8n (Workflow automation)
**Uso:**
- Recordatorios automáticos (Nexus Gym)
- Procesamiento de eventos
- Integraciones externas

**Razones:**
- UI visual (no code)
- Webhooks nativos
- Triggers automáticos
- Fácil de escalar

#### Evolution API (WhatsApp)
**Uso:**
- Envío de mensajes a clientes
- Webhooks de mensajes recibidos
- Bot de respuestas automáticas

**Razones:**
- Estable y confiable
- Buena documentación
- Soporte local
- Precio accesible

#### Telegram API
**Uso:** Alertas de Nexus Secure

**Razones:**
- API simple
- Instant notifications
- Fácil integración

---

## Frontend

### Web

#### Framework: Next.js (React)
**Razones:**
- React es standard
- Next.js: SSR, SSG, API routes, file-based routing
- TypeScript nativo
- Optimización automática (images, code splitting)

**Stack:**
```
Framework: Next.js 14+
Lenguaje: TypeScript
Styling: Tailwind CSS
Componentes: shadcn/ui (no reinventar)
State: TanStack Query + Zustand
Forms: React Hook Form + Zod
Router: Next.js App Router
```

#### TypeScript
**Razones:**
- Type safety (evita bugs)
- Better IDE support
- Self-documenting
- Refactoring seguro

#### Styling: Tailwind CSS
**Razones:**
- Utility-first (consistencia)
- Pequeño bundle size
- Adaptable al design system
- Fácil dark mode

#### Componentes: shadcn/ui
**Razones:**
- Componentes copy-paste (no node_modules)
- Basado en Radix UI (accesible)
- Customizable
- No vendor lock-in

#### State Management
- **TanStack Query:** Server state (datos del API)
- **Zustand:** Client state (UI state)
- **No Redux:** Demasiado boilerplate para nuestro caso

#### Validación: Zod
**Razones:**
- TypeScript-first
- Runtime validation
- Mensajes de error personalizables
- Pequeño bundle

#### Testing
```
Unit: Vitest + Testing Library
E2E: Playwright
Coverage: >80%
```

### Mobile (Próximo)

#### Framework: React Native (Expo)
**Razones:**
- Código compartido (JS)
- Rápido de desarrollar
- Buen performance
- Menos mantenimiento que nativo

**Alternativa:** Flutter (si React Native no aguanta rendimiento)

**No hacemos:** 2 apps nativas separadas (mantenimiento imposible)

---

## DevOps & Infrastructure

### Hosting

#### Actual: Vercel
**Razones:**
- Gratuito para MVP
- Automático (git → production)
- Good performance
- Escalable

#### Producción: VPS + Managed DB
**Plan:**
- Backend: DigitalOcean App Platform o Heroku
- DB: DigitalOcean Managed PostgreSQL o RDS
- Storage: S3 o Cloudflare R2 (para images, videos)
- CDN: Cloudflare (caché, DDOS, DNS)

**Razones:**
- Control y escalabilidad
- Redundancia posible
- Menos vendor lock-in
- Margen de ganancia mejor

### CI/CD

#### GitHub Actions
```yaml
# En cada push a main:
1. Test
2. Build
3. Deploy (si todo pasa)
4. Smoke test en producción
```

**Razones:**
- Gratuito (para open source/privado pequeño)
- Integrado en GitHub
- Documentación excelente
- Suficiente para nuestro tamaño

### Monitoreo

#### Error tracking: Sentry
**Razones:**
- Captura excepciones automáticas
- Stack traces legibles
- Alerts en Slack
- Free tier generoso

#### Logging: LogRocket (frontend)
**Razones:**
- Session replay
- Network monitoring
- Performance metrics

#### Uptime: Freshping o similar
**Razones:**
- Alertas si el sitio cae
- Report de SLA
- Historial

### Backups

**Estrategia:**
- DB: Daily automated backup (7 días retenidos)
- Code: GitHub (redundancia automática)
- Files: S3 replication

**Testing:** Restore test mensual (no queremos sorpresas)

---

## Seguridad

### OWASP Top 10 Compliance

| Risk | Mitigación |
|------|-----------|
| SQL Injection | ORM + Parametrized queries |
| XSS | React sanitization + CSP headers |
| CSRF | CSRF tokens, SameSite cookies |
| Authentication | JWT + Bcrypt, 2FA (próximo) |
| Sensitive Data | HTTPS, encryption at rest |
| XML Injection | No XML, JSON solo |
| Broken Access | RBAC, test permisos |
| SSRF | Allowlist URLs externas |
| Deserialization | No pickle/eval, JSON safe |
| Logging | Logs = no passwords, PII limitado |

### SSL/TLS
- HTTPS everywhere (no HTTP)
- Certificado automático (Let's Encrypt)
- TLS 1.2+ mínimo

### Secrets Management
```
.env local (nunca en git)
Environment variables en producción (Vercel/App Platform)
Never commit secrets
```

### Rate Limiting
- Redis + middleware
- API: 100 req/min por IP
- Login: 5 intentos/15min

---

## Escalabilidad

### Load testing
- Simular 1000 usuarios concurrentes
- Identificar bottlenecks
- Autoescaling configurado

### Horizontal Scaling
- Stateless backend (fácil replicar)
- DB connection pooling
- Redis para sesiones compartidas

### Optimizaciones
- Code splitting (frontend)
- Image optimization
- Database indexes
- Query optimization

---

## Decisiones Deferred (Próximo año)

- [ ] GraphQL (API es suficiente ahora)
- [ ] Microservicios (monolito es más fácil)
- [ ] Kubernetes (VPS simple funciona)
- [ ] Machine Learning (cuando tenga datos)
- [ ] Mobile app (cuando web esté madura)

**Razón:** No construir para problemas que no tenemos.

---

## Tech Debt Management

**Revisión trimestral:**
- Dependencias desactualizadas (security updates)
- Code smells / refactor urgente
- Performance degradation
- Test coverage

**Allocate:** 20% del tiempo a tech debt, 80% a features

---

## Stack Summary

| Layer | Technology | Why |
|-------|-----------|-----|
| API | FastAPI (Python) | Modern, scalable, great for IA |
| Database | PostgreSQL | ACID, reliable, mature |
| Cache | Redis | Speed, simple |
| Frontend | Next.js + React | Proven, scalable, TS |
| Styling | Tailwind CSS | Utility-first, consistent |
| Components | shadcn/ui | Accessible, no lock-in |
| Deployment | Vercel / VPS | Easy, scalable |
| CI/CD | GitHub Actions | Integrated, free |
| Monitoring | Sentry | Error tracking |
| Auth | JWT + Bcrypt | Stateless, secure |
| Automation | n8n | Visual workflows |
| Messaging | WhatsApp API | Customer reach |

---

**Escrito por:** Tobias Britez, Fundador de Nexus  
**Ubicación:** Wanda, Misiones, Argentina  
**Última actualización:** 2026
