<div align="center">

<img src=".github/readme/header.svg" width="100%" alt="Regression Testing — Urban Routes"/>

[![Manual Testing](https://img.shields.io/badge/Manual-Regression%20Testing-2E5FA3?style=flat-square&labelColor=000000)](.) [![Status](https://img.shields.io/badge/Status-Complete-3fb950?style=flat-square&labelColor=000000)](.) [![Pass Rate](https://img.shields.io/badge/Pass%20Rate-75%25-ffb86c?style=flat-square&labelColor=000000)](.) [![Bugs](https://img.shields.io/badge/Bugs%20Found-6-ff5f56?style=flat-square&labelColor=000000)](.)

</div>

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

<a id="-at-a-glance--en-resumen"></a>
<img src=".github/readme/s01.svg" width="100%" alt="At a glance · En resumen"/>

| Field · Campo | Detail · Detalle |
|---|---|
| **Type · Tipo** | Manual regression testing · Pruebas manuales de regresión |
| **Context · Contexto** | TripleTen QA Engineering bootcamp, Sprint 1 |
| **Tools · Herramientas** | Google Chrome, Jira, Excel |
| **Scope · Alcance** | 24 test cases across 7 areas · 24 casos en 7 áreas |
| **Result · Resultado** | 6 bugs (4 major, 2 minor), 75% pass rate · 6 bugs (4 mayores, 2 menores), 75% de aprobación |
| **Skills · Habilidades** | Regression cycle, test case writing, severity assessment, bug reporting with evidence · Ciclo de regresión, redacción de casos, severidad, reporte de bugs con evidencia |

<a id="-english"></a>
<img src=".github/readme/s02.svg" width="100%" alt="English"/>


### The Problem

**Urban Routes** had just launched a core navigation feature — but no one had tested it yet.

The app lets users browse maps, search addresses, view 3D buildings, switch between satellite and street views, and get directions. If the map doesn't zoom when you type an address, or the "To" field doesn't show subway stations, the feature is useless. Worse: users lose trust and leave.

The problem wasn't "write test cases." The problem was: **does this actually work for a real person?**

### Why This Matters

24 interactions determine whether a user can navigate the city or gives up. A map that doesn't zoom. A 3D view that glitches. A logo that does nothing when clicked. Individually they're small. Together they define whether the app feels broken.

4 of the 6 bugs found were classified **Major** — functional blockers that prevent a user from completing their task.

### The Approach — Scope & Cuts

I ran a **manual regression cycle** in Google Chrome — 24 test cases across 7 functional areas:

| Area | Cases | Result |
|---|---|---|
| Map interactions (scroll, zoom, headers) | 4 | ✅ All passed |
| Address fields ("From" / "To") | 6 | ⚠️ 2 failed |
| 3D rendering & map objects | 1 | ❌ Failed |
| View modes (full-screen, relief, satellite) | 4 | ✅ All passed |
| Map element visibility | 4 | ✅ All passed |
| Object info & Street View | 4 | ⚠️ 1 failed |
| Application logo | 1 | ❌ Failed |

**What was cut:**
- No automation — first cycle establishes the baseline manually
- No cross-browser — scope limited to Chrome to isolate functional defects before introducing browser variables
- No mobile — the feature targets desktop users first

> "If you're not a little embarrassed by how basic your first version is, you've added too much." — 24 cases, 1 browser, 1 environment. Just enough to catch the critical failures.

### Tools — Chosen by Need

| Tool | Why, Not Just What |
|---|---|
| **Google Chrome** | The primary browser for Urban Routes' target audience. No other browser until cross-browser testing is validated. |
| **Excel / Google Sheets** | Shareable, reviewable, zero setup. A spreadsheet is better than a fancy test management tool when the team needs to read and approve cases fast. |
| **Jira** | Chosen because the team already used it. No new tool adoption needed. |
| **Urban Routes (web app)** | The actual application. No mock, no staging workaround. |

Everything was chosen as a **consequence of the project's needs**, not because it was trendy.

### How It Was Broken Down

The work was split into 4 independent sessions:

1. **Map interactions & address fields** (TC-1 to TC-10) — the core flow. Done first because if this fails, nothing else matters.
2. **3D rendering & view modes** (TC-11 to TC-15) — visual features. Isolated session because 3D rendering bugs need visual evidence.
3. **Elements & Street View** (TC-16 to TC-23) — secondary features. Lower risk, faster execution.
4. **Logo & final review** (TC-24 + bug report cleanup) — closing the cycle.

Each session was completable in **one sitting**. 24 cases across 4 sessions = 6 cases per session. Fast progress, constant motivation.

### The Results

| Metric | Value |
|---|---|
| Total cases | 24 |
| ✅ Passed | 18 |
| ❌ Failed | 6 |
| **Pass rate** | **75%** |

**6 bugs found — 4 Major, 2 Minor:**

| Bug | What happened | Why it matters |
|---|---|---|
| **BR1** | "To" field doesn't show subway stations | 🚨 **Major** — users can't navigate to transit |
| **BR2** | Map doesn't zoom when typing "From" | 🚨 **Major** — no visual feedback, user is blind |
| **BR3** | Map doesn't zoom when typing "To" | 🚨 **Major** — same as BR2 |
| **BR4** | 3D objects don't render on zoom | Minor — visual only, doesn't block navigation |
| **BR5** | Clicking a map object shows only the address | 🚨 **Major** — hides useful info from users |
| **BR6** | Logo is not interactive | Minor — cosmetic polish |

All bugs documented in `evidence/bug-reports/` with reproduction steps and screenshots.

<a id="-español"></a>
<img src=".github/readme/s03.svg" width="100%" alt="Español"/>


### El Problema

**Urban Routes** acababa de lanzar una función de navegación — pero nadie la había probado.

La app permite ver mapas, buscar direcciones, visualizar edificios en 3D, cambiar entre vista satélite y callejera, y obtener indicaciones. Si el mapa no hace zoom cuando escribís una dirección, o el campo "Hasta" no muestra las estaciones de metro, la función es inservible. Peor: los usuarios pierden confianza y se van.

El problema no era "escribir casos de prueba". El problema era: **¿esto realmente funciona para una persona real?**

### Por Qué Importa

24 interacciones determinan si un usuario puede navegar la ciudad o abandona. Un mapa que no hace zoom. Una vista 3D que falla. Un logo que no hace nada. Individualmente son pequeños. Juntos definen si la app se siente rota.

4 de los 6 bugs encontrados fueron clasificados **Graves** — bloqueantes funcionales que impiden al usuario completar su tarea.

### El Enfoque — Alcance y Recortes

Ejecuté un **ciclo de regresión manual** en Google Chrome — 24 casos en 7 áreas funcionales:

| Área | Casos | Resultado |
|---|---|---|
| Interacciones del mapa (scroll, zoom, encabezados) | 4 | ✅ Todos aprobados |
| Campos de dirección ("Desde" / "Hasta") | 6 | ⚠️ 2 fallidos |
| Renderizado 3D y objetos del mapa | 1 | ❌ Fallido |
| Modos de vista (pantalla completa, relieve, satélite) | 4 | ✅ Todos aprobados |
| Visibilidad de elementos del mapa | 4 | ✅ Todos aprobados |
| Info de objetos y Street View | 4 | ⚠️ 1 fallido |
| Logotipo de la aplicación | 1 | ❌ Fallido |

**Lo que se recortó:**
- Sin automatización — el primer ciclo establece la línea base manual
- Sin cross-browser — alcance limitado a Chrome para aislar defectos funcionales
- Sin mobile — la función apunta a escritorio primero

> "Si no te da un poco de vergüenza lo básica que es tu primera versión, has metido demasiadas cosas." — 24 casos, 1 navegador, 1 entorno. Justo lo necesario para encontrar los fallos críticos.

### Stack — Elegido por Necesidad

| Herramienta | Por Qué, No Solo Qué |
|---|---|
| **Google Chrome** | El navegador principal del usuario objetivo. Sin otros navegadores hasta validar el ciclo funcional. |
| **Excel / Google Sheets** | Compartible, revisable, sin configuración. Una planilla es mejor que una herramienta fancy cuando el equipo necesita leer y aprobar rápido. |
| **Jira** | El equipo ya lo usaba. Sin adopción de herramientas nuevas. |
| **Urban Routes (web)** | La app real. Sin mock, sin staging. |

Todo fue elegido como **consecuencia de las necesidades del proyecto**, no por moda.

### Cómo se Fragmentó

El trabajo se dividió en 4 sesiones independientes:

1. **Interacciones del mapa y campos de dirección** (TC-1 a TC-10) — el flujo principal. Primero porque si esto falla, nada más importa.
2. **Renderizado 3D y modos de vista** (TC-11 a TC-15) — características visuales. Sesión aislada porque los bugs 3D necesitan evidencia visual.
3. **Elementos y Street View** (TC-16 a TC-23) — funciones secundarias. Menor riesgo, ejecución más rápida.
4. **Logo y cierre** (TC-24 + limpieza de reportes) — cerrando el ciclo.

Cada sesión se completaba en **una sentada**. 24 casos en 4 sesiones = 6 casos por sesión. Progreso rápido, motivación constante.

### Los Resultados

| Métrica | Valor |
|---|---|
| Casos totales | 24 |
| ✅ Aprobados | 18 |
| ❌ Fallidos | 6 |
| **Tasa de aprobación** | **75%** |

**6 bugs encontrados — 4 Graves, 2 Menores:**

| Bug | Qué pasó | Por qué importa |
|---|---|---|
| **BR1** | Campo "Hasta" no muestra estaciones de metro | 🚨 **Grave** — usuarios no pueden navegar |
| **BR2** | Mapa no hace zoom al escribir "Desde" | 🚨 **Grave** — sin feedback visual |
| **BR3** | Mapa no hace zoom al escribir "Hasta" | 🚨 **Grave** — igual que BR2 |
| **BR4** | Objetos 3D no se renderizan al hacer zoom | Menor — visual, no bloquea |
| **BR5** | Click en objeto del mapa solo muestra dirección | 🚨 **Grave** — oculta información útil |
| **BR6** | Logo no es interactivo | Menor — detalle estético |

Todos los bugs documentados en `evidence/bug-reports/` con pasos de reproducción y capturas.

<a id="-deliverables--entregables"></a>
<img src=".github/readme/s04.svg" width="100%" alt="Deliverables · Entregables"/>


| File · Archivo | What it contains · Qué contiene |
|---|---|
| [`test-cases/sprint1_regression_bilingual.xlsx`](test-cases/sprint1_regression_bilingual.xlsx) | Bilingual workbook: test cases and bug reports · Libro bilingüe: casos de prueba y reportes de bugs |
| [`evidence/bug-reports/BR-1.png`](evidence/bug-reports/BR-1.png) | Screenshot of bug BR1 · Captura del bug BR1 |
| [`evidence/bug-reports/BR-2.png`](evidence/bug-reports/BR-2.png) | Screenshot of bug BR2 · Captura del bug BR2 |
| [`evidence/bug-reports/BR-3.png`](evidence/bug-reports/BR-3.png) | Screenshot of bug BR3 · Captura del bug BR3 |
| [`evidence/bug-reports/BR-4.png`](evidence/bug-reports/BR-4.png) | Screenshot of bug BR4 · Captura del bug BR4 |
| [`evidence/bug-reports/BR-5.png`](evidence/bug-reports/BR-5.png) | Screenshot of bug BR5 · Captura del bug BR5 |
| [`evidence/bug-reports/BR-6.png`](evidence/bug-reports/BR-6.png) | Screenshot of bug BR6 · Captura del bug BR6 |

<br>

<div align="center">

<a href="https://github.com/AMluisXVI"><img src="https://img.shields.io/badge/MORE_PROJECTS-000000?style=flat-square&logo=github&logoColor=e6edf3"/></a>
<a href="https://amluisxvi.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-000000?style=flat-square&logo=googlechrome&logoColor=ffb86c"/></a>
<a href="https://www.linkedin.com/in/amluis16/"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=flat-square&logo=linkedin&logoColor=58a6ff"/></a>

<br><br>
<img src=".github/readme/footer.svg" width="100%"/>

</div>
