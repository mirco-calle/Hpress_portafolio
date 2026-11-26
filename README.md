<div align="center">
  <!-- <img src="assets/logo.png" alt="HPress Logo" width="90" /> -->
  <h1>HPress — Plataforma Híbrida de Presupuestos, Cómputos Métricos y Ecosistema AEC</h1>
  <p>
    Ecosistema de ingeniería de costos de construcción compuesto por un <strong>Portal Web comercial</strong> y una <strong>Workstation Desktop nativa (Windows)</strong> con interoperabilidad BIM (Autodesk Revit).
  </p>

  <p>
    <a href="https://hpress.mircodev.com"><strong>🌐 Ver Web en Vivo</strong></a>
    ·
    <a href="#-arquitectura-del-ecosistema">Arquitectura</a>
    ·
    <a href="#-características-de-ingeniería">Características</a>
    ·
    <a href="#-stack-tecnológico">Stack</a>
  </p>
</div>

---

> [!NOTE]
> Este repositorio es un **Showcase técnico y de portafolio**. El código fuente del producto comercial y del conector propietario de Autodesk Revit se mantiene en repositorios privados. Puedes probar la experiencia web pública directamente en **[`https://hpress.mircodev.com`](https://hpress.mircodev.com)**.

---

## 🖼️ Vista Previa

<!-- Reemplaza estas rutas con tus capturas reales en la carpeta assets/ -->
| Revit Home & Gestión de Obras | Matriz APU (Fases 1–4) y Presupuesto |
| :---: | :---: |
| ![Revit Home](assets/revit-home.png) | ![Matriz APU](assets/apu-matrix.png) |

| Cómputos Métricos + Receptor BIM | Modo Oscuro / Claro (Autodesk HIG) |
| :---: | :---: |
| ![Cómputos Métricos](assets/computos-bim.png) | ![Dark and Light Mode](assets/theme-toggle.gif) |

---

## 🏗️ Arquitectura del Ecosistema

HPress separa responsabilidades entre la **Web pública** (prospección, catálogo de referencia, cuentas y suscripciones) y **HPress Desktop** (cálculo pesado de ingeniería, operación *Local-First* y comunicación directa con software BIM):

```text
┌─────────────────────────────────────────────────────────────┐
│                    PORTAL WEB (Público)                     │
│   • Landing comercial y descarga abierta (PLG)              │
│   • Catálogo maestro de precios de referencia               │
│   • Gestión de cuenta, licencias y asientos (Seats)         │
└──────────────────────────────┬──────────────────────────────┘
                               │ Descarga e Instalación (NSIS)
┌──────────────────────────────▼──────────────────────────────┐
│                  HPRESS DESKTOP (Workstation)               │
│   • Tauri v2 (Rust + WebView2) — un solo código React       │
│   • Presupuestos, APUs (Fases 1-4), Cómputos, Gantt/Curva S │
│   • Operación Local-First (hasta 7 días offline)            │
│   • Tokens cifrados en Windows Credential Manager           │
│   • Receptor local BIM en Rust / Axum (127.0.0.1:47800)     │
└──────────────────────────────▲──────────────────────────────┘
                               │ HTTP Local + Idempotencia
┌──────────────────────────────┴──────────────────────────────┐
│               PLUGINS BIM EXTERNOS (Revit / CAD)            │
│   • Conector independiente en C# (.NET)                     │
│   • Extracción y conversión métrica (m, m², m³)             │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Características de Ingeniería

### 1. Motor de Presupuestos y APU (Fases 1 a 4)
* **Precisión financiera estricta:** Cálculos ejecutados con aritmética decimal (`Decimal`) para evitar errores de punto flotante.
* **Estructura normativa de Análisis de Precios Unitarios (APU):**
  * **Fase 1:** Insumos directos (Materiales, Mano de Obra, Equipos).
  * **Fase 2:** Cargas sociales (`55%`) e IVA de mano de obra (`14.94%`).
  * **Fase 3:** Herramientas menores (`5%` sobre total de mano de obra).
  * **Fase 4:** Costo Directo Total, más módulos de cómputos métricos, cronograma Gantt, Curva S y reportes PDF/Excel.
* **Snapshot arquitectónico:** Al importar recursos del catálogo global a un proyecto, se realiza una copia independiente para que futuros cambios del catálogo no alteren presupuestos históricos.

### 2. Diseño Técnico Estándar Autodesk Revit (HIG)
* Interfaz inspirada en las paletas nativas de **Autodesk Revit** y **Autodesk Construction Cloud (ACC)** (alta densidad de datos, tipografía compacta `12px`, radios técnicos de `3px` y acento oficial `#0696D7`).
* **Separación de contextos:** *Revit Home* (gestión de empresa, catálogos maestros y obras) separado del *Project Browser* (entorno aislado de una obra activa).
* **Tema bidireccional:** Soporte instantáneo para Modo Oscuro y Modo Claro mediante tokens CSS semánticos.

### 3. Desktop Nativo, Seguridad y Receptor BIM
* **Código único Web + Desktop:** Capa adaptadora de plataforma en React que carga APIs nativas de Tauri de forma dinámica en tiempo de ejecución, sin contaminar el bundle web.
* **Receptor local Axum (Rust):** Expone un endpoint local protegido contra CSRF (rechazo de cabeceras `Origin`/`Referer`), con archivo de conexión efímero y deduplicación idempotente por `messageId`.
* **Paquetes offline `.hpress`:** Intercambio completo de obras sin conexión a internet y almacenamiento seguro de credenciales en el *Windows Credential Manager*.

### 4. Backend Multi-Tenant e Inteligencia Artificial
* **Aislamiento por empresa y por proyecto:** Arquitectura multi-tenant basada en schemas independientes de PostgreSQL (`django-tenants`) con aprovisionamiento rápido de tenants mediante clonación de schema maestro.
* **Asistentes IA (`LangGraph` + Gemini):** Módulos desacoplados para asistencia en presupuestos y traducción de lenguaje natural a instrucciones estructuradas de modelado BIM.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Frontend & UI** | React 19, TypeScript, Vite, Tailwind CSS v4, HeroUI, Framer Motion |
| **Estado & Datos** | Zustand, Immer, TanStack Table v8, React Hook Form, Zod, Recharts |
| **Arquitectura Frontend** | Feature-Sliced Design (FSD) + Capa adaptadora Web/Desktop |
| **Desktop Nativo** | Tauri v2, Rust, Axum, `keyring` (Windows Credential Manager), `rfd`, NSIS |
| **Backend & API** | Django 5.2, Django REST Framework, SimpleJWT, Celery, Redis |
| **Base de Datos** | PostgreSQL (`django-tenants` multi-schema), SQLite (catálogo local offline) |
| **IA & Documentos** | LangGraph, Google Gemini API, OpenPyXL / SheetJS, jsPDF |

---

## 📄 Licencia

Copyright © 2026 **Mirco Calle — HPress**. Todos los derechos reservados.  
El código fuente, diseño, base de datos de referencia y marca están protegidos. Consulta el archivo [`LICENSE`](LICENSE).