# PRODUCTS.md
## Productos de Nexus

Nexus tiene dos categorías de oferta:
1. **Productos SaaS** — Software especializado por industria, recurrente, multi-tenant
2. **Desarrollo a medida** — Soluciones personalizadas para problemas específicos

Ambas categorías coexisten estratégicamente. El desarrollo a medida alimenta la innovación de productos SaaS.

---

## Productos SaaS

### 1. Nexus Gym
**Estado:** Activo en producción  
**Clientes activos:** 2 gimnasios  
**Modelo de ingresos:** SaaS recurrente (suscripción mensual)

#### Qué es
Sistema de gestión completo para gimnasios y centros de fitness. Automatiza la gestión de socios, membresías, vencimientos y recordatorios.

#### Capacidades principales
- ✅ Gestión de socios (CRUD, contacto, información médica)
- ✅ Gestión de membresías (tipos, precios, vencimientos)
- ✅ Vencimientos automáticos y renovación de membresías
- ✅ Recordatorios por WhatsApp (automáticos antes de vencer)
- ✅ Pagos y control de deudas
- ✅ Asistencia y control de acceso
- ✅ Reportes de ingresos y métricas
- ✅ Arquitectura multi-tenant (múltiples gimnasios en una plataforma)
- ✅ Roles de usuarios (super admin, dueño, personal)

#### Stack tecnológico
- Backend: PHP, MySQL
- Integración: n8n, Evolution API, WhatsApp
- Automatización: Recordatorios programados, vencimientos
- Frontend: JavaScript/HTML5/CSS3

#### Roadmap próximo
- [ ] Dashboard mejorado con gráficos de retención
- [ ] Integración de pagos en línea (MercadoPago, Stripe)
- [ ] App móvil para clientes (auto-reserva de clases)
- [ ] Sistema de cobro automático por débito
- [ ] Inteligencia: predicción de churn (quién se va a ir)

#### Métricas de éxito
- 10+ gimnasios activos en 6 meses
- 95%+ de retención anual
- $X mensuales en MRR (recurrente)

---

### 2. Nexus Secure
**Estado:** En desarrollo  
**Lanzamiento estimado:** Q1 2026  
**Modelo de ingresos:** SaaS recurrente (suscripción mensual o por cámara)

#### Qué es
Sistema de videovigilancia inteligente con IA en tiempo real. Detecta intrusiones, merodeadores, peleas y eventos de seguridad sin necesidad de GPU costosa.

#### Capacidades principales
- ✅ Detección de intrusiones en tiempo real
- ✅ Identificación de merodeadores
- ✅ Detección de peleas/altercados
- ✅ Alertas instantáneas por Telegram
- ✅ Foto de evidencia en cada alerta
- ✅ Funciona en CPU (no requiere GPU)
- ✅ Integración con cámaras estándar (RTSP)
- ✅ Dashboard de eventos
- ✅ Historial y búsqueda de eventos

#### Stack tecnológico
- IA/Visión: YOLOv11n (modelo de detección de objetos)
- Infraestructura: Python, OpenCV
- Alertas: Telegram API
- Almacenamiento: Base de datos + storage de videos
- Deployment: VPS / On-premise

#### Target inicial
- Comercios (retail, supermercados)
- Oficinas y empresas
- Estacionamientos
- Casas de seguridad
- Negocios nocturnos

#### Roadmap próximo
- [ ] MVP: Detección + alertas + dashboard
- [ ] Integración con sistemas de alarma
- [ ] Cloud recording opcional
- [ ] Reconocimiento facial (opcional para clientes enterprise)
- [ ] Análisis de comportamiento predictivo

#### Métricas de éxito
- Lanzamiento MVP en Q1 2026
- 5+ clientes beta en primer trimestre
- Precisión >95% en detección de eventos reales

---

### 3. Nexus Servicios (Próximo a considerar)
**Estado:** En conceptualización

#### Posible aplicación para
- Servicios técnicos (plomería, electricidad, etc.)
- Estética y salones de belleza
- Consultorios médicos

#### Capacidades previstas
- Agenda de citas
- Gestión de clientes y historial
- Facturación de servicios
- Recordatorios por WhatsApp
- Fotos de antes/después
- Reseñas de clientes

#### Decisión pendiente
- ¿Es prioritario vs. mejorar Nexus Gym?
- ¿Recursos disponibles para un tercer producto?

---

## Servicios de Desarrollo a Medida

### Modelo
- Proyectos personalizados para resolver necesidades específicas
- Presupuesto fijo, plazo definido, sin sorpresas
- Generan ingresos puntuales + validación de nuevas ideas

### Proceso
1. **Diagnóstico digital** — Entendemos cómo trabaja tu negocio
2. **Propuesta concreta** — Qué hacemos, cuánto cuesta, cuánto tarda
3. **Construcción iterativa** — Desarrollo visible, feedback constante
4. **Entrega y soporte** — Publicación, capacitación, soporte post-lanzamiento

### Plazo típico
- Proyectos pequeños/medianos: 1-3 semanas
- Proyectos complejos: 4-12 semanas

### Servicios específicos

#### Sistemas de gestión personalizados
Construimos software específico para tu negocio:
- Gestión de stock y inventario
- Gestión de clientes y cartera
- Facturación y cobros
- Dashboards personalizados
- Integración con tus sistemas actuales

#### Automatización con WhatsApp
Bots conversacionales que:
- Reciben consultas de clientes
- Reservan turnos
- Responden preguntas frecuentes
- Notifican vencimientos
- Generan remisiones automáticas

#### Integración de IA
Implementamos lenguaje natural en tus sistemas:
- Respuestas inteligentes a mensajes
- Clasificación automática de consultas
- Análisis de sentimiento
- Generación de reportes automáticos

#### Diseño y desarrollo web
- Landing pages y sitios institucionales
- Portales de clientes
- Integraciones con WhatsApp
- Optimización de conversión

#### Apps móviles
- Aplicaciones Android nativas
- Aplicaciones iOS
- Conexión con tu backend

---

## Estrategia de Productos

### Corto plazo (6 meses)
- [ ] Stabilizar Nexus Gym con 5+ clientes activos
- [ ] Lanzar MVP de Nexus Secure
- [ ] Generar $X mensuales en MRR
- [ ] Documentar todos los procesos de producto

### Mediano plazo (12 meses)
- [ ] Nexus Gym: 15+ clientes activos, revenue sostenida
- [ ] Nexus Secure: Establecido con 10+ clientes
- [ ] Definir tercer producto vertical
- [ ] Infraestructura compartida de IA y automatización

### Largo plazo (24+ meses)
- [ ] 3-5 productos SaaS verticalizados
- [ ] Cada producto con 50+ clientes activos
- [ ] Ecosistema integrado (datos compartidos donde tenga sentido)
- [ ] Automatización y IA como features estándar

---

## Criterios de decisión para nuevos productos

Antes de construir un nuevo producto SaaS, validamos:

1. **Problema real** — ¿Hay demanda real o es asunción?
2. **TAM (Total Addressable Market)** — ¿Hay miles de potenciales clientes?
3. **Diferenciación** — ¿Podemos hacerlo mejor que competencia?
4. **Escalabilidad** — ¿Funciona en 1 usuario y en 1000?
5. **Rentabilidad** — ¿El margen permite escalar?
6. **Capacidad** — ¿Tenemos recursos para hacerlo bien?

---

## Métricas de Productos

Monitoreamos:
- **MRR** (Monthly Recurring Revenue) — Ingresos recurrentes por producto
- **Churn Rate** — Porcentaje de clientes que se van por mes
- **NPS** (Net Promoter Score) — Satisfacción de clientes
- **CAC** (Customer Acquisition Cost) — Costo de traer un cliente
- **LTV** (Lifetime Value) — Valor total que aporta un cliente
- **Ratio LTV/CAC** — Debe ser >3 para ser sustentable

---

**Escrito por:** Tobias Britez, Fundador de Nexus  
**Ubicación:** Wanda, Misiones, Argentina  
**Última actualización:** 2026
