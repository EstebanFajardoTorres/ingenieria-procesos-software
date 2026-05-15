# 🎨 Mockup — NeuroTask AI

**Autor:** Juan Esteban Fajardo Torres — Ingeniería de Procesos de Software  
**Docente:** Brayan Stiven Torres — Ingeniería de Sistemas y Computación  
**Institución:** Universitaria Agustiniana, Bogotá D.C. · 2026  
**Figma:** [Ver prototipo en Figma](https://www.figma.com/make/9kciA3sN7IC2slfSNOYI1O/High-Fidelity-SaaS-App-Design?t=eKhPoyFww4vV7kWh-1&preview-route=%2Fhome)

---

## Pantallas del Prototipo

### 🔐 `/home` — Landing & Login

Pantalla de bienvenida y autenticación. Presenta la propuesta de valor de la plataforma junto al formulario de inicio de sesión.

**Elementos principales:**
- Encabezado con logo **NeuroTask AI**
- Eslogan: *"Tu productividad impulsada por Inteligencia Artificial"*
- Descripción: *"Organiza tu vida, gestiona proyectos y automatiza rutinas con la agenda más inteligente del mercado."*
- Indicador de análisis en curso: *"Optimizando agenda semanal"*

**Formulario de autenticación:**
- Inicio de sesión con Google
- Inicio de sesión con Apple
- Inicio de sesión con email y contraseña
- Enlace *"¿Olvidaste tu contraseña?"*
- Enlace *"¿No tienes cuenta? Regístrate gratis"*

---

### 🏠 `/app` — Dashboard Principal

Vista principal tras iniciar sesión. Muestra un resumen personalizado del día con asistencia de IA.

**Elementos principales:**
- Saludo dinámico: *"Buenos días, Esteban 🔥"*
- Subtítulo: *"Tienes 5 tareas pendientes y 2 reuniones hoy."*

**Resumen Diario IA:**
- Sugerencias inteligentes de bloques de trabajo y reuniones
- Botón *"Ver optimización"*

**Métricas rápidas:**
| Métrica | Valor |
|---------|-------|
| Completadas | 12 |
| Tiempo Productivo | 4h 20m |
| Mood | Óptimo |
| Próx. Reuniones | 2 |

**Prioridades del Día:**
- Rediseño de App Principal — `URGENTE` `DISEÑO`
- Reunión Sync Equipo — `MEETING`
- Preparar presentación Q3 — `PLANNING`

**Widget Calendario (vista lateral):**
- Vista mensual de Octubre 2023
- Eventos del día visibles: Daily Standup, Revisión Diseño

---

### 📅 `/app/calendar` — Calendario

Vista de agenda semanal con recomendaciones de IA integradas.

**Elementos principales:**
- Navegación entre vistas: **Semana / Mes**
- Selector de semana con navegación `< >`
- Botón `+ Nuevo Evento`

**Panel de Recomendaciones IA (derecha):**
- Sugerencias de reorganización de tareas
- Alertas de reuniones sin seguimiento
- Sección *"Tareas sin asignar"* con acciones rápidas:
  - Actualizar dependencias
  - Llamada con cliente
  - Review PR #42

**Eventos en calendario:**
- `Rediseño App Principal` — Lun 13, 10:00–12:00
- `Sync Equipo` — Lun 13, 13:00–14:00
- `Focus Time (Sugerido)` — Mar 13, 12:00–14:00 *(sugerido por IA)*

---

### 📝 `/app/notes` — Notas

Gestor de notas con organización por categorías y resumen con IA.

**Elementos principales:**
- Barra de búsqueda: *"Buscar notas, ideas, transcripciones..."*
- Botones: `Grabar Nota` · `Nueva Nota`

**Panel izquierdo — Categorías:**
- Todo (24)
- Ideas (8)
- Reuniones (12)

**Notas destacadas:**
- Ideas Producto Q4
- Sync Marketing
- Notas Personales

**Vista de nota activa — *Ideas Producto Q4*:**
- Contenido sobre retención de usuarios y simplificación del onboarding
- Sección *"Resumen generado (hace 1 min)"* con síntesis de IA
- Puntos clave: Onboarding Conversacional, Integración de Calendarios

---

### 📊 `/app/analytics` — Analíticas

Panel de rendimiento e IA con métricas semanales de productividad.

**Métricas principales:**
| Indicador | Valor |
|-----------|-------|
| Índice de Productividad | 82% |
| Horas Enfocadas | 35h |
| Tareas Completadas | 68 |
| Eficiencia IA | 94% |

**Gráficos:**
- **Productividad Semanal** — curva de puntuación basada en tareas completadas y tiempo de enfoque
- **Estado de Tareas** — gráfico circular con desglose:
  - Completadas: 68
  - Pendientes: 24
  - Atrasadas: 8

---

### ➕ Modal — Nueva Tarea

Modal de creación de tareas con soporte para entrada por voz e IA.

**Formulario manual:**
- Campo: *"¿Qué necesitas hacer?"*
- Campo de descripción/contexto/links
- Selector de Fecha (Hoy por defecto)
- Selector de Hora (Sin hora por defecto)
- Atributos: `Prioridad Alta` · `Proyecto X` · `+ Añadir etiqueta`
- Opción: 🎙️ *"Crear mediante voz — Mantén presionado para hablar"*
- Botones: `Cancelar` · `Guardar Tarea`

**Asistente IA (panel derecho):**
- Interfaz de escucha activa con animación
- Estado: *"Escuchando..."*
- Historial reciente: *"Recuérdame comprar café hoy en la tarde"*

---

## Navegación General

```
/home               → Landing + Login
└── /app            → Dashboard principal
    ├── /app/calendar   → Calendario semanal/mensual
    ├── /app/notes      → Notas inteligentes
    └── /app/analytics  → Métricas y rendimiento IA
```

---

## Componentes Globales

- **Barra lateral izquierda:** Dashboard · Calendario · Notas · Analíticas · Configuración
- **Perfil de usuario** (esquina inferior izquierda): nombre + plan
- **Botón flotante `+`** (esquina inferior derecha): abre modal de nueva tarea
- **Botón flotante `🎙️`** (esquina inferior derecha): activa asistente de voz IA
