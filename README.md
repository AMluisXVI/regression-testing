# 🧪 Regression Testing — Urban Routes

**TripleTen QA Engineering Bootcamp**
👤 Luis Manco

[![Manual Testing](https://img.shields.io/badge/Manual-Regression%20Testing-2E5FA3?style=flat-square)](.)
[![Status](https://img.shields.io/badge/Status-Complete-green?style=flat-square)](.)
[![Pass Rate](https://img.shields.io/badge/Pass%20Rate-75%25-orange?style=flat-square)](.)
[![Bugs](https://img.shields.io/badge/Bugs%20Found-6-red?style=flat-square)](.)

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

---

## 🇺🇸 English

### Project Description

This project covers the first regression testing cycle on **Urban Routes** — an urban navigation web application. The goal was to validate the core map interactions, navigation features, and UI components against the design specifications.

No automation was used — this is a pure manual testing cycle executed in Google Chrome, with results documented in a structured Excel workbook.

### Test Environment

| Field | Value |
|---|---|
| Application | Urban Routes (web) |
| Browser | Google Chrome (latest stable) |
| Testing Type | Manual Regression Testing |
| Test Design | Black-box functional testing |

### Results Summary

| Total Cases | ✅ Passed | ❌ Failed | Pass Rate |
|---|---|---|---|
| 24 | 18 | 6 | **75%** |

### Test Coverage

| Area | Cases | Result |
|---|---|---|
| Map interactions (scroll, zoom, headers) | TC-1 to TC-4 | ✅ All passed |
| Address fields ("From" / "To") | TC-5 to TC-10 | ⚠️ 2 failed |
| 3D rendering & map objects | TC-11 | ❌ Failed |
| View modes (full-screen, relief, satellite) | TC-12 to TC-15 | ✅ All passed |
| Map element visibility (buildings, stations, parks) | TC-16 to TC-19 | ✅ All passed |
| Object info & Street View | TC-20 to TC-23 | ⚠️ 1 failed |
| Application logo | TC-24 | ❌ Failed |

### Bug Reports

| Bug ID | Title | Severity | TC |
|---|---|---|---|
| BR1 | "To" field does not display subway station list | **Major** | TC-6 |
| BR2 | Map does not zoom when entering address in "From" field | **Major** | TC-7 |
| BR3 | Map does not zoom when entering address in "To" field | **Major** | TC-8 |
| BR4 | 3D objects do not render when zooming in | Minor | TC-11 |
| BR5 | Clicking map object shows address only, not full info panel | **Major** | TC-20 |
| BR6 | Application logo is not interactive | Minor | TC-24 |

> 4 Major bugs · 2 Minor bugs — all documented with steps to reproduce, expected vs. actual results.

### Project Files

| File | Description |
|---|---|
| `test-cases/sprint1_regression_bilingual.xlsx` | Full test workbook: Index, 24 test cases (EN/ES), 6 bug reports (EN/ES) |
| `evidence/bug-reports/` | Screenshots documenting each bug found (BR-1 to BR-6) |

### Skills Demonstrated

- ✅ Writing formal test cases with preconditions, numbered steps, and expected results
- ✅ Severity classification (Major / Minor) based on functional impact
- ✅ Structured bug reporting with clear reproduction steps
- ✅ Regression testing cycle execution
- ✅ Distinguishing actual vs. expected behavior

### Tools Used

| Tool | Purpose |
|---|---|
| Google Chrome | Test execution environment |
| Google Sheets / Excel | Test case and bug report documentation |
| Urban Routes (web app) | Application under test |

---

## 🇪🇸 Español

### Descripción del Proyecto

Este proyecto cubre el primer ciclo de pruebas de regresión sobre **Urban Routes** — una aplicación web de navegación urbana. El objetivo fue validar las interacciones principales del mapa, funciones de navegación y componentes de UI contra las especificaciones de diseño.

No se utilizó automatización — es un ciclo de pruebas manuales ejecutado en Google Chrome, con resultados documentados en un libro de Excel estructurado.

### Entorno de Prueba

| Campo | Valor |
|---|---|
| Aplicación | Urban Routes (web) |
| Navegador | Google Chrome (última versión estable) |
| Tipo de prueba | Pruebas de regresión manuales |
| Diseño de prueba | Pruebas funcionales de caja negra |

### Resumen de Resultados

| Total de casos | ✅ Aprobados | ❌ Fallidos | Tasa de aprobación |
|---|---|---|---|
| 24 | 18 | 6 | **75%** |

### Cobertura de Pruebas

| Área | Casos | Resultado |
|---|---|---|
| Interacciones del mapa (desplazamiento, zoom, encabezados) | TC-1 a TC-4 | ✅ Todos aprobados |
| Campos de dirección ("Desde" / "Hasta") | TC-5 a TC-10 | ⚠️ 2 fallidos |
| Renderizado 3D y objetos del mapa | TC-11 | ❌ Fallido |
| Modos de vista (pantalla completa, relieve, satélite) | TC-12 a TC-15 | ✅ Todos aprobados |
| Visibilidad de elementos (edificios, estaciones, parques) | TC-16 a TC-19 | ✅ Todos aprobados |
| Información de objetos y Street View | TC-20 a TC-23 | ⚠️ 1 fallido |
| Logotipo de la aplicación | TC-24 | ❌ Fallido |

### Informes de Error

| ID | Título | Severidad | Caso |
|---|---|---|---|
| BR1 | El campo "Hasta" no muestra la lista de estaciones de metro | **Grave** | TC-6 |
| BR2 | El mapa no hace zoom al ingresar dirección en el campo "Desde" | **Grave** | TC-7 |
| BR3 | El mapa no hace zoom al ingresar dirección en el campo "Hasta" | **Grave** | TC-8 |
| BR4 | Los objetos 3D no se renderizan al ampliar el mapa | Menor | TC-11 |
| BR5 | Al hacer clic en un objeto solo se muestra la dirección, no el panel completo | **Grave** | TC-20 |
| BR6 | El logotipo de la aplicación no es interactivo | Menor | TC-24 |

> 4 errores graves · 2 errores menores — todos documentados con pasos de reproducción, resultado esperado vs. resultado actual.

### Archivos del Proyecto

| Archivo | Descripción |
|---|---|
| `test-cases/sprint1_regression_bilingual.xlsx` | Libro completo: Índice, 24 casos de prueba (EN/ES), 6 informes de error (EN/ES) |
| `evidence/bug-reports/` | Capturas documentando cada error encontrado (BR-1 a BR-6) |

### Habilidades Demostradas

- ✅ Redacción de casos de prueba formales con precondiciones, pasos numerados y resultados esperados
- ✅ Clasificación de severidad (Grave / Menor) según el impacto funcional
- ✅ Informes de errores estructurados con pasos de reproducción claros
- ✅ Ejecución de ciclo de pruebas de regresión
- ✅ Distinción entre comportamiento real y esperado

---

> 📚 Project developed as part of the **TripleTen QA Engineering Bootcamp**
