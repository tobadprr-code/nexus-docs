# DESIGN_SYSTEM.md
## Design System de Nexus

Guía completa de identidad visual, colores, tipografía, componentes y principios de diseño.

---

## Principios de Diseño

### 1. Minimalismo funcional
- Cada píxel tiene propósito
- Eliminamos lo decorativo, mantenemos lo esencial
- El diseño sirve al contenido, no al revés

### 2. Profesionalismo accesible
- Serio pero no corporativo
- Moderna pero no trendy
- Profesional pero amigable

### 3. Dark-first
- Dark mode como default (reduce eye strain, moderno)
- Light mode como alternativa
- Alto contraste en ambos

### 4. Escalabilidad
- Componentes reutilizables
- Sistema de grid consistente
- Proporciones armónicas

### 5. Accesibilidad
- WCAG 2.1 AA como mínimo
- Contraste suficiente en todos los textos
- Navegación clara y coherente
- Sin depender solo de color

---

## Paleta de Colores

### Colores Primarios

#### Negro profundo (confianza, tecnología)
```
#07080A — Negro corporativo (primary-dark)
#0F1117 — Negro levemente más claro
#1A1B21 — Gris oscuro (backgrounds)
```

#### Verde neón (innovación, energía)
```
#00D084 — Verde neón primario (accent)
#00B86C — Verde neón oscuro (hover)
#00E096 — Verde neón claro (light)
```

### Colores Secundarios

#### Grises (estructura)
```
#FFFFFF — Blanco puro (text, highlights)
#E5E5E5 — Gris claro (borders, disabled)
#A8A8A8 — Gris medio (secondary text)
#666666 — Gris oscuro (tertiary text)
#333333 — Gris casi negro (inputs)
```

#### Colores funcionales
```
#EF4444 — Rojo (errors, delete, danger)
#F59E0B — Amarillo (warnings, alerts)
#10B981 — Verde (success, confirmation)
#3B82F6 — Azul (info, links)
```

### Uso de colores

| Elemento | Color | Uso |
|----------|-------|-----|
| Fondo | #07080A | Dark mode default |
| Texto principal | #FFFFFF | Legibilidad máxima |
| Texto secundario | #A8A8A8 | Meta información |
| Accent / CTA | #00D084 | Botones principales, highlights |
| Hover accent | #00B86C | Interacción con accent |
| Borders | #333333 | Separación de elementos |
| Error | #EF4444 | Errores, validación |
| Success | #10B981 | Confirmación, éxito |

---

## Tipografía

### Fuentes

#### Sistema de fuentes (recomendado)
```
Inter — Cuerpo de texto, UI
Mono courier — Código, comandos
```

**Alternativa si no puedes usar Inter:**
- SF Pro Display (macOS/iOS)
- Segoe UI (Windows)
- Roboto (Android/web fallback)

### Jerarquía tipográfica

#### Heading 1 (H1)
- Tamaño: 32px / 2rem
- Weight: Bold (700)
- Line height: 1.2 (38px)
- Uso: Títulos principales de página
- Ejemplo: "Nexus Gym — Gestión de Gimnasios"

#### Heading 2 (H2)
- Tamaño: 24px / 1.5rem
- Weight: Bold (700)
- Line height: 1.3 (31px)
- Uso: Subtítulos, secciones
- Ejemplo: "Gestión de socios"

#### Heading 3 (H3)
- Tamaño: 18px / 1.125rem
- Weight: Semibold (600)
- Line height: 1.4 (25px)
- Uso: Subsecciones, cards
- Ejemplo: "Información del socio"

#### Body (Párrafo)
- Tamaño: 16px / 1rem
- Weight: Regular (400)
- Line height: 1.6 (26px)
- Uso: Texto principal, descripciones
- Ejemplo: Párrafos de contenido

#### Small
- Tamaño: 14px / 0.875rem
- Weight: Regular (400)
- Line height: 1.5 (21px)
- Uso: Labels, meta información
- Ejemplo: "Fecha de creación"

#### Caption
- Tamaño: 12px / 0.75rem
- Weight: Regular (400)
- Line height: 1.4 (17px)
- Uso: Hints, helper text
- Ejemplo: "Máximo 100 caracteres"

#### Code
- Familia: Monospace
- Tamaño: 13px
- Weight: Regular (400)
- Uso: Código, comandos
- Ejemplo: `const user = new User()`

### Espaciado de texto
```
Letter spacing: 0 (normal)
Salvo en All Caps: +0.5px
```

---

## Componentes Principales

### Botones

#### Botón Primario (CTA)
```
Fondo: #00D084
Texto: #07080A (texto oscuro sobre fondo claro)
Padding: 12px 24px
Border radius: 6px
Font weight: 600
Hover: Background #00B86C, shadow leve
Active: Background #00A060, shadow más profundo
Disabled: #666666, opacity 50%
```

#### Botón Secundario
```
Fondo: #333333
Texto: #FFFFFF
Padding: 12px 24px
Border radius: 6px
Font weight: 600
Hover: Background #444444
Active: Background #555555
Disabled: #1A1B21, opacity 50%
```

#### Botón Tertiary (link-style)
```
Fondo: transparent
Texto: #00D084
Border: 1px #00D084
Padding: 12px 24px
Hover: Background #00D084, text #07080A
```

#### Botón Destructivo (Delete, Cancel)
```
Fondo: #EF4444
Texto: #FFFFFF
Padding: 12px 24px
Hover: Background #DC2626
```

### Input Fields

#### Text Input
```
Fondo: #1A1B21
Border: 1px #333333
Border radius: 6px
Padding: 12px 16px
Font: 16px Regular
Placeholder: #666666
Focus: Border #00D084, box-shadow: 0 0 0 2px rgba(0, 208, 132, 0.2)
Error: Border #EF4444
```

#### Label + Input
```
Label: 14px Semibold, #FFFFFF, margin-bottom 8px
Input: (ver arriba)
Helper text: 12px Regular, #A8A8A8, margin-top 4px
```

### Cards

#### Tarjeta Estándar
```
Fondo: #1A1B21
Border: 1px #333333
Border radius: 8px
Padding: 16px / 20px
Box shadow: none (o muy sutil)
Hover: Border #00D084, shadow 0 4px 8px rgba(0, 208, 132, 0.1)
```

#### Tarjeta Destacada
```
Fondo: linear-gradient(135deg, #1A1B21, #2A2B31)
Border: 1px #00D084
Border radius: 8px
Padding: 20px
Box shadow: 0 4px 12px rgba(0, 208, 132, 0.15)
```

### Tablas

```
Header: Fondo #0F1117, texto #FFFFFF, weight 600
Rows: Alternancia #07080A / #1A1B21
Borders: #333333, 1px
Text: 14px Regular, #E5E5E5
Hover fila: Background #2A2B31
```

### Modales

```
Overlay: rgba(0, 0, 0, 0.7)
Modal: Fondo #1A1B21, border 1px #333333
Border radius: 12px
Padding: 24px
Max width: 500px
Shadow: 0 20px 40px rgba(0, 0, 0, 0.5)
Close: Button top-right, 24px size
```

### Toast / Notifications

#### Success
```
Fondo: #10B981
Texto: #FFFFFF
Padding: 12px 16px
Border radius: 6px
Position: Top-right, margin 16px
Auto-close: 4 segundos
```

#### Error
```
Fondo: #EF4444
Texto: #FFFFFF
(resto igual a success)
```

#### Warning
```
Fondo: #F59E0B
Texto: #07080A
(resto igual a success)
```

### Iconografía

- **Conjunto:** Feather Icons o Heroicons
- **Tamaño estándar:** 24px
- **Tamaño pequeño:** 16px
- **Tamaño grande:** 32px
- **Color:** Heredar color del texto (white / accent / error)
- **Stroke:** 2px (no rellenar)

---

## Grid y Espaciado

### Sistema de espaciado (8px base)
```
4px  — xs (mínimo)
8px  — sm
12px — md
16px — lg
24px — xl
32px — 2xl
48px — 3xl
64px — 4xl
```

### Grid
- **Desktop:** 12 columnas, gutter 24px, margen 40px
- **Tablet:** 8 columnas, gutter 20px, margen 24px
- **Mobile:** 4 columnas, gutter 16px, margen 16px

---

## Elevación (Shadows)

```
Level 1: 0 1px 3px rgba(0, 0, 0, 0.1)
Level 2: 0 4px 8px rgba(0, 0, 0, 0.15)
Level 3: 0 8px 16px rgba(0, 0, 0, 0.2)
Level 4: 0 12px 24px rgba(0, 0, 0, 0.25)
Level 5: 0 20px 40px rgba(0, 0, 0, 0.3)
```

---

## Animaciones

### Principios
- Rápidas: 150ms-300ms
- Suave: ease-in-out
- Propósito: Feedback, guiar atención, transición

### Easing
```
Entrada: cubic-bezier(0.16, 1, 0.3, 1) — rápida
Salida: cubic-bezier(0.7, 0, 0.84, 0) — lenta
Suave: cubic-bezier(0.4, 0, 0.2, 1) — general
```

### Transiciones comunes

#### Hover (botón)
```
Duration: 150ms
Property: background-color, box-shadow
Easing: ease-in-out
```

#### Focus (input)
```
Duration: 200ms
Property: border-color, box-shadow
Easing: ease-in-out
```

#### Modal entrada
```
Duration: 300ms
Property: opacity, transform
Transform: scale(0.95) → scale(1)
Easing: ease-out
```

---

## Breakpoints (Responsive)

```
Mobile:   320px - 639px
Tablet:   640px - 1023px
Desktop:  1024px+

Queries:
@media (min-width: 640px)  — tablet y mayor
@media (min-width: 1024px) — desktop
```

---

## Principios de Accesibilidad

### Contraste
- Texto vs. Fondo: Mínimo 4.5:1 (WCAG AA)
- Gráficos/UI: Mínimo 3:1
- No depender solo de color (agregar icono o patrón)

### Interactividad
- Mínimo 44x44px para clickable areas
- Focus visible (outline o border)
- Tab order lógico
- Etiquetas clara para inputs

### Semántica
- HTML5 semántico (button, input, nav, main, etc.)
- ARIA labels cuando sea necesario
- Headings en orden jerárquico

---

## Modo claro (Light mode)

### Inversión de colores base
```
#07080A (negro) → #FFFFFF (blanco)
#FFFFFF (blanco) → #07080A (negro)
#00D084 (verde) → #00A060 (verde más oscuro)
#1A1B21 → #F5F5F5 (gris muy claro)
```

### Ajustes específicos
- Backgrounds: #FFFFFF o #F5F5F5
- Text: #07080A o #333333
- Borders: #E5E5E5
- Accent: #00A060 (más oscuro que en dark)

---

## Guía de uso en productos

### Nexus Gym
- Dark mode default (reducir eye strain en administrativos)
- Accent verde en: botones de confirmación, vencimientos cercanos
- Rojo para alertas (vencimientos, deudas)

### Nexus Secure
- Dark mode para dashboards de monitoreo
- Rojo para alertas críticas
- Verde para eventos normales
- Amarillo para advertencias

### Web corporativa
- Dark mode default
- Light mode disponible como toggle
- Accent verde prominente
- Profesionalismo alto

---

## Evolución del Design System

Este documento evoluciona con el producto.

Cada trimestre:
- Revisamos qué componentes se usan más
- Optimizamos accesibilidad
- Agregamos nuevos componentes si es necesario
- Mantenemos consistencia visual

---

**Escrito por:** Tobias Britez, Fundador de Nexus  
**Ubicación:** Wanda, Misiones, Argentina  
**Última actualización:** 2026
