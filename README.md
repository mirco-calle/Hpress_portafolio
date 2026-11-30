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

| Revit Home & Proyectos Recientes | Presupuesto WBS, Moneda Dual & Agente IA | Gestión de Base de Datos (APUs e Insumos) |
| :---: | :---: | :---: |
| ![Revit Home — Proyectos Recientes](assets/panel%20principal.png) | ![Presupuesto WBS y Copiloto IA](assets/Panel%20de%20Proyectos.png) | ![Gestión de Base de Datos](assets/gestion%20de%20base%20de%20datos.png) |

| Cómputos Métricos + Receptor BIM Revit | Cronograma Gantt, Ruta Crítica (CPM) & Curva S |
| :---: | :---: |
| ![Planilla de Cómputos Métricos y BIM Revit](assets/computos%20metricos.png) | ![Cronograma Gantt, Ruta Crítica (CPM) y Curva S](assets/diagrama%20de%20gantt.png) |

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
│   • Tauri v2 (Rust + WebView2) — un solo código React 19    │
│   • Motor determinista local (decimal.js / localEngine)     │
│   • Presupuestos, APUs (Fases 1-4), Gantt CPM, Avance B-1   │
│   • Operación Local-First (.hpress en Documents/OneDrive)   │
│   • SQLite local con restauración de fábrica no destructiva │
│   • Tokens cifrados en Windows Credential Manager           │
│   • Receptor local BIM en Rust / Axum (127.0.0.1:47800)     │
└───────────────▲──────────────────────────────▲──────────────┘
                │ HTTP Local + Idempotencia    │ REST / LangGraph
┌───────────────┴──────────────┐ ┌─────────────┴──────────────┐
│  PLUGINS BIM (Revit / CAD)   │ │  BACKEND & COPILOTO IA     │
│  • Conector en C# (.NET)     │ │  • Django 5 + multi-tenant │
│  • Extracción métrica        │ │  • Copiloto Multi-Dominio  │
│    (m, m², m³)               │ │  • Tool-Calling tipado     │
└──────────────────────────────┘ └────────────────────────────┘
```

---

## ⚙️ Características de Ingeniería

### 1. Motor de Presupuestos, APU (Fases 1–4) y Productividad AEC
* **Precisión financiera estricta:** Cálculos ejecutados con aritmética decimal (`Decimal` en backend y `decimal.js` en el motor local `localEngine`) para eliminar errores de punto flotante.
* **Estructura normativa de Análisis de Precios Unitarios (APU):**
  * **Fase 1:** Insumos directos (Materiales, Mano de Obra, Equipos).
  * **Fase 2:** Cargas sociales (`55%`) e IVA de mano de obra (`14.94%`).
  * **Fase 3:** Herramientas menores (`5%` sobre total de mano de obra).
  * **Fase 4:** Costo Directo Total, más módulos de cómputos métricos, cronograma Gantt (CPM), Curva S, Avance de Obra (B-1) y exportación PDF/Excel saneada.
* **Snapshot arquitectónico:** Al importar recursos del catálogo global a un proyecto, se realiza una copia independiente para que futuros cambios del catálogo no alteren presupuestos históricos.
* **Integridad de moneda y edición de alta velocidad:**
  * Unificación estricta de moneda (`BOB` / `USD`) en todo el panel APU (`APUResourceTable` + `APUFinancialSummary` en bloques D/G/I/J/Q), evitando inconsistencias de conversión o visualización mixta.
  * **Edición inline tipo spreadsheet:** Renombrado y ajuste directo de módulos (doble clic + `Enter`), unidades de partida y nombre/unidad de APU sin abrir modales intermedios.
  * **Flujo seguro sin fricción:** Confirmaciones contextuales embebidas dentro del mismo panel lateral (al cerrar con cambios pendientes o eliminar un insumo), recuperación inmediata con `Deshacer`, guardado de nuevos insumos directo en *"Mis Insumos"* e indicador de estado diferenciado según plataforma (`Guardado local` en Desktop vs `Sincronizado` en Web).

### 2. Copiloto IA Multi-Dominio e Instructor Técnico (LangGraph + Tool-Calling Determinista)
* **Orquestación Multi-Dominio (`POST /api/v1/agents/copilot/`):** Evolución desde un asistente aislado de presupuestos hacia un Copiloto que opera sobre **Presupuesto, Diagrama de Gantt (CPM), Avance de Obra (B-1), Parámetros Financieros y Resumen Ejecutivo**, además de actuar como **Instructor técnico** respaldado por una base de conocimiento canónica (`hpress_manual.md`).
* **Principio de Cero Invención (Guardrail financiero):** El LLM (Gemini vía LangGraph) **nunca calcula precios ni fórmulas financieras**. En su lugar, emite acciones tipadas validadas contra una lista blanca estricta (`schemas.py`) que un `AgentActionDispatcher` ejecuta en vivo sobre los motores deterministas locales (`decimal.js` / `localEngine`), garantizando trazabilidad y exactitud matemática.
* **UX no bloqueante (`AgentSidebar`):** Panel lateral acoplado en flujo `flex` que recorre el área de trabajo sin difuminado ni overlays modales, permitiendo operar junto al presupuesto en tiempo real con **previsualización y confirmación explícita** antes de aplicar mutaciones.

### 3. Diseño Técnico Estándar Autodesk Revit (HIG)
* Interfaz inspirada en las paletas nativas de **Autodesk Revit** y **Autodesk Construction Cloud (ACC)** (alta densidad de datos, tipografía compacta `12px`, radios técnicos de `3px` y acento oficial `#0696D7`).
* **Separación de contextos:** *Revit Home* (gestión de empresa, catálogos maestros y obras) separado del *Project Browser* (entorno aislado de una obra activa).
* **Tema bidireccional:** Soporte instantáneo para Modo Oscuro y Modo Claro mediante tokens CSS semánticos.

### 4. Desktop Nativo, Resiliencia Local-First y Receptor BIM
* **Código único Web + Desktop:** Capa adaptadora de plataforma en React 19 que carga APIs nativas de Tauri v2 de forma dinámica en tiempo de ejecución, sin contaminar el bundle web.
* **Soporte inteligente Windows / OneDrive:** Detección automática de rutas `Documents` y `OneDrive\Documents` para almacenar archivos portables `.hpress`, con acceso directo desde la UI (`Carpeta de Obras`) para respaldo, portabilidad y trabajo sin conexión.
* **Resiliencia del Catálogo Maestro (`catalog_restore_factory`):** Comando nativo en Rust/SQLite que restaura los ítems e insumos originales de fábrica en un clic, preservando intactos los registros creados por el usuario y evitando reinstalaciones.
* **Receptor local Axum (Rust):** Expone un endpoint local protegido contra CSRF (rechazo de cabeceras `Origin`/`Referer`), con archivo de conexión efímero, deduplicación idempotente por `messageId` y almacenamiento seguro de credenciales en el *Windows Credential Manager*.

### 5. Backend Multi-Tenant
* **Aislamiento por empresa y por proyecto:** Arquitectura multi-tenant basada en schemas independientes de PostgreSQL (`django-tenants`) con aprovisionamiento rápido de tenants mediante clonación de schema maestro.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Frontend & UI** | React 19, TypeScript, Vite, Tailwind CSS v4, HeroUI, Framer Motion |
| **Estado & Motor Local** | Zustand, Immer, `decimal.js` (`localEngine`), TanStack Table v8, React Hook Form, Zod, Recharts |
| **Arquitectura Frontend** | Feature-Sliced Design (FSD) + Capa adaptadora Web/Desktop + `AgentActionDispatcher` |
| **Desktop Nativo** | Tauri v2, Rust, Axum, SQLite (`catalog_restore_factory`), `keyring` (Windows Credential Manager), `rfd`, NSIS |
| **Backend & API** | Django 5 / 5.2, Django REST Framework, SimpleJWT, Celery, Redis |
| **Base de Datos** | PostgreSQL (`django-tenants` multi-schema), SQLite (catálogo local offline) |
| **IA & Documentos** | LangGraph, Google Gemini API, Tool-Calling Determinista (`schemas.py`), OpenPyXL / SheetJS, jsPDF |

---

## 📄 Licencia

Copyright © 2026 **Mirco Calle — HPress**. Todos los derechos reservados.  
El código fuente, diseño, base de datos de referencia y marca están protegidos. Consulta el archivo [`LICENSE`](LICENSE).
