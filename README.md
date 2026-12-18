# HPress — Plataforma Integral de Presupuestos, Avance de Obra y Ecosistema AEC

**HPress** es una suite de ingeniería de costos, programación y control de obra compuesta por cuatro capas integradas:

1. **Portal Web:** Plataforma comercial con landing pública, catálogo de referencia abierto, simulador financiero inmobiliario (*Construir vs. Comprar*), registro con Google OAuth / OTP, administración de cuentas y planes, y descarga directa del instalador Desktop (`hpress://open`).
2. **HPress Desktop (Workstation Windows x64):** Estación de trabajo nativa (*local-first* y **100% offline**) sobre **Tauri v2 (Rust + WebView2)**. Ejecuta el cálculo completo de presupuestos, APUs (Fases 1 a 4), cómputos métricos, cronogramas Gantt (CPM + Curva S), control de avance B-1, reportes oficiales PDF/Excel y copiloto IA, guardando cada proyecto en archivos portables **`.hpress`** y catálogo local **SQLite**.
3. **HPress Campo Móvil (`mobile/` — Expo SDK 58):** Aplicación Android / iOS *local-first* para residentes y supervisores en terreno: cotizador asistido offline/online, captura de avances con notas de voz y **2 fotografías GPS obligatorias**, consulta de precios reales y sincronización inteligente al recuperar señal.
4. **Backend API Liviana (`backend/` — Django 5.2 + DRF + `django-tenants`):** Gestión multi-empresa por schemas en PostgreSQL, autenticación segura, catálogo maestro, respaldo en la nube, flujo de planillas de avance con geocerca, agentes IA (Gemini), distribución de releases Desktop y API de Realidad Aumentada (`apps.ar`).

> ⚠️ **Nota de Arquitectura:** Por rendimiento masivo en matrices de costos, confidencialidad de licitaciones y operación sin internet, **en la web pública no se ejecutan presupuestos ni cálculos de obra**. Toda la ingeniería de costos reside en **HPress Desktop** y **HPress Campo Móvil**.

---

## 🏗️ Arquitectura del Ecosistema

```text
┌──────────────────────────────────────────────────────────────────────┐
│                      PORTAL WEB & API CLOUD                          │
│   • Landing comercial, Simulador "Construir vs. Comprar" y Catálogo  │
│   • Auth (Google OAuth + OTP 6 dígitos vía Gmail API) y Roles        │
│   • Planes (Free / Pro / Empresa), Cloud Backup y Releases Desktop   │
│   • Agentes IA (Gemini), Avance B-1 + Geocerca y API AR (Unity)      │
└───────────────────┬──────────────────────────────┬───────────────────┘
                    │ Descarga (.exe / hpress://)  │ Sync API + Offline Queue
┌───────────────────▼──────────────────┐ ┌─────────▼───────────────────┐
│      HPRESS DESKTOP (Workstation)    │ │   HPRESS CAMPO (App Móvil)    │
│   • Tauri v2 (Rust + WebView2)       │ │ • React Native + Expo SDK 58  │
│   • Obras portables .hpress (Docs)   │ │ • Cotizador offline/online    │
│   • Catálogo SQLite (hpress_catalog) │ │ • Avances + 2 fotos GPS + Voz │
│   • Presupuesto, APU, Cómputos,      │ │ • Precios Desktop / Catálogo  │
│     Gantt CPM, Curva S, B-1 y PDFs   │ │ • Cola local AsyncStorage     │
│   • Windows Credential Manager       │ └─────────────────────────────┘
│   • Receptor BIM Axum (127.0.0.1)    │
└───────────────────▲──────────────────┘
                    │ HTTP POST /v1/revit/elements (Infraestructura lista)
┌───────────────────┴──────────────────┐
│     CONECTOR BIM EXTERNO (En prep.)  │
│   • Especificación: docs/bim-receptor-api.md                         │
└──────────────────────────────────────┘
```

---

## 🚀 Capacidades Principales Implementadas

### 1. Presupuestos, APUs y Precisión Contable (`Desktop`)
- **Cálculo de Precisión Decimal (`decimal.js` / `i128`):** Cero aritmética flotante y **cierre centesimal exacto** (`costo directo + gastos generales + utilidad + IVA APU + IT + redondeo = subtotal`).
- **Fórmulas Oficiales Fases 1–4:** Materiales ($D$), Mano de Obra Neta ($E$), Cargas Sociales $55\% \times E$ ($F$), IVA M.O. $14.94\% \times (E+F)$ ($O$), Mano de Obra Total ($G$), Herramientas Menores $5\% \times G$ ($H$), Equipo Total ($I$) y Costo Directo Total ($J = D+G+I$).
- **3 Regímenes Oficiales:** **Estándar Licitación Bolivia** (`bolivia_estandar`), **D.S. 0181 / HPress B-2** (`ds0181_b2`) y **SABS Neto / FDI** (`sabs_neto`).
- **Edición Ágil e Inmutabilidad:** Capítulos y subcapítulos multinivel (`parent_id`), edición *inline*, Panel APU con precio adoptado manual, actualización de insumos en cascada, función *Deshacer* y **Snapshot completo** al importar del catálogo (cambios futuros en el catálogo nunca alteran obras creadas).
- **Multi-Moneda:** Visualización en `BOB` o `USD` con tipo de cambio configurable.

### 2. Cómputos Métricos, Cronograma Gantt y Resumen Ejecutivo
- **10 Figuras Geométricas Paramétricas:** Libre, Rectángulo, Cilindro, Triángulo, Trapecio, En L, En T, Piramidal, Irregular y Acero (con pesos nominales por diámetro `6–32 mm` y ganchos), más deducciones (`+`/`-`) y atajos de teclado.
- **Cronograma Gantt (CPM) & Curva S:** Cálculo automático de ruta crítica, holguras, encadenamiento secuencial de capítulos y **Curva S histórica** programado vs. real por fecha de corte.
- **Resumen Ejecutivo & Pareto ABC:** Gráficos comparativos por capítulo/familia y clasificación **A / B / C (80/20)** de partidas críticas.

### 3. Avance de Obra (Planillas B-1), Evidencia GPS y App Móvil
- **Flujo Formal de Planillas:** `Borrador → Enviado a Supervisión → Observado ⇄ Aprobado por Fiscal → Pagada` (con bloqueo tras aprobación), Contrato Original, Orden de Cambio, anticipos y retenciones.
- **Geocerca Haversine y Trazabilidad Fotográfica:** Regla estricta de **2 fotografías GPS obligatorias por ítem**, verificación de distancia, metadatos EXIF, hash **SHA-256** y compresión JPEG.
- **HPress Campo (`mobile/`):** App móvil *local-first* con pestañas **Calcular | Obra | Precios | Perfil**, cotizador asistido offline/online, notas de voz con extracción automática de cantidades y cola offline en `AsyncStorage` con reenvío idempotente al reconectar.

### 4. Centro Documental, Carimbo Dual e Inteligencia Artificial
- **Carimbo Dual Institucional (`institucional_dual`):** Soporte para doble logotipo (**Logo de Institución** + **Logo de Empresa**), además de estilos *Clásico Licitación* y *HPress Moderno*, persistidos dentro de cada `.hpress`.
- **11 Reportes Oficiales (Vista Previa, Impresión y PDF Limpio sin marcas de agua):** Presupuesto (`FORM B-1`), Incidencias (`A–Q`), APU (`FORM B-2`), Materiales, Mano de Obra, Equipos, Explosión Consolidada, Cómputos Métricos, Cronograma Gantt horizontal, Especificaciones Técnicas y Certificado de Avance B-1 (con Anexos A de Memoria Dimensional y B de Registro Fotográfico GPS).
- **Excel Multi-hoja con Fórmulas Vivas (`ExcelJS`):** Exportación completa e importación de obras desde `.hpress`, Plantillas y Excel/CSV.
- **Agente Copiloto IA (Gemini):** Panel lateral técnico multi-dominio en Desktop, generador de borradores de presupuesto, parser IA de cómputos (texto, foto de plano y `.fbx`), redactor de conclusiones de avance B-1 y cotizador móvil.

### 5. Planes Oficiales y Seguridad
- **Free (`$0 USD`):** Workstation Desktop offline ilimitada (`.hpress`, Presupuestos, APUs Fases 1–4, Cómputos, Gantt, PDF sin marca de agua con Carimbo Dual, Excel con fórmulas vivas).
- **Pro (`$20 USD/mes` · `$200/año`):** 1 usuario, hasta 5 obras en la nube, App Móvil de Campo y 100 créditos IA/mes (recargas desde `$25 USD`).
- **Empresa (`$100 USD/mes` · `$1,000/año`):** Hasta **2 usuarios por empresa** (`owner` + `supervisor/residente`), obras ilimitadas en nube, flujo completo B-1 con geocerca y 2 fotos GPS, y 500 créditos IA/mes (recargas desde `$25 USD`).
- **Endurecimiento de Seguridad:** Roles `owner | supervisor | residente`, Google OAuth + OTP con *rate limiting*, tokens cifrados en **Windows Credential Manager**, validación de `Origin` en receptor local y aislamiento por tenant en PostgreSQL.

---

## 🖥️ HPress Desktop: Instalación y Rutas en Windows

HPress Desktop utiliza un instalador **NSIS** configurado en modo `currentUser` (sin requerir permisos de administrador UAC):

### 1. Ejecutable de la Aplicación
- **Ruta de instalación:** `%LOCALAPPDATA%\Programs\HPress Desktop\`
- **Archivos:** `HPress Desktop.exe`, `uninstall.exe` y accesos directos en Escritorio / Menú Inicio.

### 2. Datos Locales, Proyectos y Credenciales
- **Proyectos locales portables (`.hpress`):** `%USERPROFILE%\Documents\HPress\Projects\*.hpress` *(detecta automáticamente `Documentos` y `OneDrive\Documentos`)*.
- **Catálogo SQLite offline:** `%LOCALAPPDATA%\HPress\hpress_catalog.db` *(copiado desde recursos de la app al iniciar y actualizable desde la nube o restaurable de fábrica)*.
- **Archivo de conexión BIM (efímero):** `%LOCALAPPDATA%\HPress\connection.json` *(creado al iniciar y eliminado al salir)*.
- **Caché WebView2 / IndexedDB:** `%LOCALAPPDATA%\com.hpress.desktop\`
- **Tokens JWT y secretos:** Almacenados cifrados en el **Administrador de Credenciales de Windows** (*Windows Credential Manager* → `com.hpress.desktop`).

---

## 🛠 Tech Stack Consolidado

### Backend (API Liviana & Multitenancy)
- **Framework:** Django 5.2 + Django REST Framework (DRF).
- **Base de Datos:** PostgreSQL (`pgvector/pgvector:pg14`) + schemas independientes por empresa (`django-tenants` con `CloneSchema`).
- **Autenticación e Integraciones:** SimpleJWT, Google OAuth2, Gmail API (OTP), Gemini API (Copiloto IA) y Supabase Storage (`SupabasePublicStorage`).

### Frontend & Desktop (Single Codebase Web + Tauri)
- **UI & Core:** React 19 + TypeScript + Vite + TailwindCSS v4 + HeroUI (`@heroui/react`).
- **Cálculo & Documentos:** `decimal.js`, `mathjs`, `exceljs`, `@react-pdf/renderer`, `recharts`, `@tanstack/react-table`, `zustand` + `immer` (arquitectura FSD).
- **Desktop Wrapper:** Tauri v2 (Rust + WebView2), SQLite embebido (`rusqlite`), servidor local BIM (`axum` en `127.0.0.1:{47800..=47810}`), `keyring` (Windows Credential Manager) y `rfd` (diálogos nativos).

### Mobile (`mobile/`)
- **Core:** React Native `0.88.2` + Expo SDK `58` + React `19.3.0` + TypeScript.
- **Capacidades nativas:** `decimal.js`, `@react-native-community/netinfo`, `@react-native-async-storage/async-storage`, `expo-location`, `expo-image-picker`, `expo-secure-store`, `expo-navigation-bar`.

---

## 🚀 Cómo Ejecutar y Probar en Desarrollo

### A. Contenedores Docker (Backend, PostgreSQL y Frontend Vite)
```bash
# 1. Levantar contenedores
docker compose up -d

# 2. Ejecutar migraciones multi-tenant (primera vez)
docker compose exec backend python manage.py migrate_schemas
```

Al abrir `http://localhost:5173`:
- **Modo Web Comercial:** `http://localhost:5173/?mode=web` (o `/landing`, `/catalogo`, `/simulador`, `/precios`, `/account`).
- **Modo Estación de Trabajo Desktop:** **`http://localhost:5173/?mode=desktop`**

### B. App Nativa de Escritorio en Windows (Tauri Dev)
```bash
cd frontend
npm run tauri dev
```

### C. App Móvil HPress Campo (Expo)
```bash
cd mobile
npm run typecheck
npx expo start
```

### D. Generar el Instalador `.exe` de Windows (NSIS)

#### Opción 1: Compilación local
```bash
cd frontend
npm run build
npx tauri build
```
Salida en: `frontend/src-tauri/target/release/bundle/nsis/HPress_Desktop_1.0.0_x64-setup.exe`

#### Opción 2: GitHub Actions
Al publicar un tag de versión (`git tag v1.0.0` y `git push origin v1.0.0`), el workflow [`.github/workflows/desktop-release.yml`](.github/workflows/desktop-release.yml) compila y publica el instalador en **Releases**.

---

## 📐 Receptor Local BIM (Infraestructura Técnica)

HPress Desktop incorpora un receptor local HTTP (`axum` en `127.0.0.1:{47800..=47810}`) que lee/genera `%LOCALAPPDATA%\HPress\connection.json` y valida mediciones métricas en metros, m² y m³ (especificación en [`docs/bim-receptor-api.md`](docs/bim-receptor-api.md)). *(Nota: la activación comercial del conector BIM en planes se encuentra en preparación).*

Para simular envíos locales hacia el receptor sin abrir software BIM externo:
```bash
python scripts/simulate_plugin.py ok
```

---

## 📁 Estructura del Monorepo

```text
/ (Root)
├── backend/                     # API Django 5.2 (users, tenants, catalogo, projects, progress, agents, ar, desktop, simulator)
├── frontend/                    # Aplicación React 19 + Tauri v2 (FSD)
│   ├── src/
│   │   ├── shared/platform/     # Adaptador único Web vs Desktop
│   │   ├── features/            # budget, computos, progress, financial, license, auth, settings
│   │   ├── pages/               # Landing, Simulator, Catalogo, Home, Budget, Gantt, Progress, Summary, Documents
│   │   └── widgets/             # RevitHome, ProjectLayout, Landing, Dashboard, DatabaseManagement
│   └── src-tauri/               # Backend nativo Rust (db.rs SQLite, projects_fs.rs .hpress, server.rs Axum)
├── mobile/                      # App móvil HPress Campo (React Native + Expo SDK 58)
├── docs/                        # Especificaciones BIM y suites de auditoría Golden
├── scripts/                     # Utilidades y simulador BIM (simulate_plugin.py)
├── .github/workflows/           # CI/CD para release del instalador Desktop
├── docker-compose.yml           # Infraestructura local de desarrollo
├── MEMORY.md                    # Memoria técnica consolidada del proyecto
└── README.md                    # Guía principal del repositorio
```

---

## 📄 Licencia

© 2026 HPress — Todos los derechos reservados.
