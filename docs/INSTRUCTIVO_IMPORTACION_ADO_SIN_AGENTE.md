# Instructivo: Importación de Casos de Prueba a Azure DevOps (Modo Standalone — Sin Agente AI ni MCP)

Este documento explica cómo ejecutar de forma **100% autónoma desde terminal** los scripts de Node.js para transformar e importar casos de prueba hacia **Azure DevOps (ADO)**, sin depender de ningún agente de IA ni servidor MCP.

---

## 1. Alcance y Aclaración Importante (Estructura de Carpetas / Suites)

Antes de comenzar, tené en cuenta qué **sí** hacen estos scripts y qué **no** hacen cuando se ejecutan sin agente/MCP:

| Capacidad | ¿Lo hace el script sin agente? | Detalle |
|---|---|---|
| Convertir CSV funcional a CSV de 18 columnas (RFC 4180) | **Sí** (`convert_to_ado_csv.js`) | Listo para subir manualmente desde la web de ADO. |
| Convertir pasos a XML (`Microsoft.VSTS.TCM.Steps`) y armar payloads | **Sí** (`export_to_ado_api.js prepare`) | Generación local (dry-run) para revisión previa. |
| Crear Work Items `Test Case` vía API REST y vincularlos a la HU | **Sí** (`export_to_ado_api.js execute`) | Crea los casos en estado `Design` con vínculo `TestedBy-Reverse`. |
| **Crear carpetas / Test Suites en Test Plans (`HU -> FE -> CORE/iOS/UI_TABLET`, `BFF`, `API`)** | **NO** | La creación de suites estáticas y la asignación de casos a un Test Plan se realiza manualmente en la web de ADO (o mediante agente + MCP). |

> [!IMPORTANT]
> Como estos scripts **no crean la estructura de carpetas (Test Suites)** ni asignan los casos a un Test Plan:
> - Si usás **Opción A (CSV Manual)**: primero creá las Test Suites en Azure DevOps Web y luego ejecutá *Import Test Cases from CSV* parado dentro de cada suite destino.
> - Si usás **Opción B (API REST)**: primero creá los Work Items con el script y luego, desde Azure DevOps Web (en tu Test Plan / Suite destino), usá **Add existing test cases** buscando por los IDs generados en `export_summary_<ID_HU>.md`.

---

## 2. Requisitos Previos (Precondiciones)

### 2.1 Entorno y Archivos Locales
1. **Node.js** instalado y disponible en la terminal (`node -v`).
2. **Ubicación de ejecución:** Abrir la terminal en la raíz del proyecto (`c:\Users\u903569\Documents\Fer\Agent_QA007`), ya que los scripts resuelven [qa.config.json](./qa.config.json) e [input/index.json](./input/index.json) desde el directorio de trabajo actual (`process.cwd()`).
3. **Archivo CSV de entrada:** Contar con un CSV funcional (por ejemplo `output/testCases/consulta_echeq/58664/casos_prueba_58664_CORE.csv`) que tenga:
   - Fila 1 de cabecera con columnas reconocibles por nombre:
     - Título: `nombre` o `title`
     - Descripción: `objetivo` o `descrip`
     - Precondiciones: `precondic`
     - Pasos: `paso` o `action` (separados por saltos de línea `\n` o `\r\n`)
     - Resultado esperado: `resultado` o `expected`
     - Metadatos opcionales: `prioridad`/`priority`, `complejidad`/`complexity`, `tipo`/`type`, `camino`/`path`, `tag`
   - Al menos 1 fila de datos.
4. **Configuración por defecto en [qa.config.json](./qa.config.json)** (se usa si no pasás los parámetros por línea de comandos):
   - `organization`: `"BancorDigital"`
   - `project`: `"Soluciones"`
   - `default_area_path`: `"Soluciones\\TRB-CashManagement\\PRD-VALORES\\SCT-Valores NVA_APP"`
   - `default_iteration_path`: `"Soluciones\\PI 7\\PI7 - Sprint 5"`
   - `default_assigned_to`: `"Montiel, Fernando Javier"`
   - `default_feature_tag`: `"qa_feature_echeq"`

### 2.2 Requisitos Adicionales para Opción B (Ejecución por API REST)
1. **Personal Access Token (PAT)** de Azure DevOps con permiso **Work Items (Read & Write)**.
   - Para ejecutar sin MCP, cargalo en la variable de entorno `PERSONAL_ACCESS_TOKEN` de tu sesión de terminal.
2. **Conectividad HTTPS** saliente hacia `dev.azure.com` (puerto `443`).
3. **ID de la User Story padre** en Azure DevOps (por ejemplo `58664`) para generar la relación `Microsoft.VSTS.Common.TestedBy-Reverse`.

### 2.3 Requisitos Previos en Azure DevOps Web (Manual)
Antes de importar (Opción A) o luego de crear por API (Opción B), asegurate de tener creada en **Azure DevOps > Test Plans** la estructura de carpetas/suites donde quieras alojar los casos, por ejemplo:
- `HU <ID_HU> - <Nombre HU>`
  - `FE` (en Mobile con sub-suites `CORE`, `iOS`, `UI_TABLET`)
  - `BFF` *(si aplica)*
  - `API` *(si aplica)*

---

## 3. Opción A: Generar CSV de 18 Columnas para Importación Manual en ADO

Script: [convert_to_ado_csv.js](./.agents/skills/qa_ado_exporter/scripts/convert_to_ado_csv.js)

No requiere conexión a internet, ni PAT, ni MCP. Transforma tu CSV funcional en formato multi-paso RFC 4180 compatible con la web de Azure DevOps.

### Sintaxis
```powershell
node .agents/skills/qa_ado_exporter/scripts/convert_to_ado_csv.js <input_csv_path> <output_csv_path> [area_path] [assigned_to] [iteration_path] [platform] [feature_tag]
```

### Ejemplo de Ejecución (PowerShell)
```powershell
node .agents/skills/qa_ado_exporter/scripts/convert_to_ado_csv.js `
  "output/testCases/consulta_echeq/58664/casos_prueba_58664_CORE.csv" `
  "output/testCases/consulta_echeq/58664/casos_prueba_58664_CORE_ado_import.csv" `
  "Soluciones\TRB-CashManagement\PRD-VALORES\SCT-Valores NVA_APP" `
  "Montiel, Fernando Javier" `
  "Soluciones\PI 7\PI7 - Sprint 5" `
  "Mobile" `
  "qa_feature_echeq"
```
*(Si omitís los argumentos opcionales `[area_path]` en adelante, toma los valores de `qa.config.json` y usa `"Web"` como plataforma por defecto).*

### Salida Esperada en Consola
```json
{
  "status": "SUCCESS",
  "cases_processed": 10,
  "output_rows": 31,
  "output_path": "output/testCases/consulta_echeq/58664/casos_prueba_58664_CORE_ado_import.csv"
}
```

### Estructura del CSV Generado (18 Columnas)
- **Fila 1 de cada caso (Metadatos):** `ID` (vacío), `Work Item Type` (`Test Case`), `Title`, `Description`, `BPrecondiciones`, `BCaminoPrueba`, `BTipoPrueba`, `BPlataformaPrueba`, `Area Path`, `Iteration Path`, `Assigned To`, `State` (`Design`), `BPrioridadTC`, `BComplejidad`, `Tags` (deja vacíos `Test Step`, `Step Action`, `Step Expected`).
- **Filas 2+ de cada caso (Pasos):** solo completan `Test Step` (`1`, `2`, ...), `Step Action` y `Step Expected`.

### Carga Final en Azure DevOps Web
1. Ingresá a **Azure DevOps > Test Plans** y seleccioná la Test Suite destino (ej. `CORE`).
2. Hacé clic en **Import test cases from CSV**.
3. Seleccioná el archivo `*_ado_import.csv` generado y confirmá la importación.

---

## 4. Opción B: Creación Directa en ADO vía API REST (Sin MCP)

Script: [export_to_ado_api.js](./.agents/skills/qa_ado_exporter/scripts/export_to_ado_api.js)

Se ejecuta en **2 pasos**: primero `prepare` (offline, genera el JSON y XML para revisar) y luego `execute` (online, envía los `POST` a la API de ADO).

### Paso 1: Preparar Payloads y XML de Pasos (`prepare`)

#### Sintaxis
```powershell
node .agents/skills/qa_ado_exporter/scripts/export_to_ado_api.js prepare --csv <path> --hu-id <ID_HU> [--platform <web|mobile>] [--org <org>] [--project <project>] [--feature-tag <tag>] [--output <path>]
```

#### Ejemplo de Ejecución (PowerShell)
```powershell
node .agents/skills/qa_ado_exporter/scripts/export_to_ado_api.js prepare `
  --csv "output/testCases/consulta_echeq/58664/casos_prueba_58664_CORE.csv" `
  --hu-id 58664 `
  --platform mobile `
  --output "output/testCases/consulta_echeq/58664/ado_payloads_58664.json"
```

#### Salida Esperada en Consola
```json
{
  "status": "SUCCESS",
  "hu_id": 58664,
  "cases_prepared": 10,
  "output_file": "output/testCases/consulta_echeq/58664/ado_payloads_58664.json",
  "sample_steps_xml": "<steps id=\"0\" last=\"2\">\n  <step id=\"1\" type=\"ActionStep\">\n    <parameterizedString isformatted=\"true\">...</parameterizedString>\n    <parameterizedString isformatted=\"true\">...</parameterizedString>\n  </step>\n</steps>"
}
```
> Revisá `ado_payloads_58664.json` para confirmar `area_path`, `iteration_path`, `cases` y el vínculo `Microsoft.VSTS.Common.TestedBy-Reverse` antes de ejecutar el Paso 2.

---

### Paso 2: Crear los Test Cases en ADO (`execute`)

#### Sintaxis
```powershell
node .agents/skills/qa_ado_exporter/scripts/export_to_ado_api.js execute --payloads <payloads_json> --hu-id <ID_HU> [--org <org>] [--project <project>]
```

#### Ejemplo de Ejecución (PowerShell)
```powershell
$env:PERSONAL_ACCESS_TOKEN = "<TU_PAT_DE_ADO>"

node .agents/skills/qa_ado_exporter/scripts/export_to_ado_api.js execute `
  --payloads "output/testCases/consulta_echeq/58664/ado_payloads_58664.json" `
  --hu-id 58664
```

#### Salida Esperada en Consola
```text
Starting export of 10 Test Cases to Azure DevOps (BancorDigital/Soluciones)...
Created Test Case #224901: [R1] FE-MB-AS (CSM_SIF-consulta_echeq) ...
Created Test Case #224902: ...
{
  "status": "SUCCESS",
  "hu_id": 58664,
  "created_count": 10,
  "summary_file": "C:\\Users\\...\\output\\testCases\\consulta_echeq\\58664\\export_summary_58664.md",
  "created_cases": [
    {
      "index": 1,
      "id": 224901,
      "title": "[R1] FE-MB-AS (CSM_SIF-consulta_echeq) ...",
      "url": "https://dev.azure.com/BancorDigital/Soluciones/_workitems/edit/224901"
    }
  ]
}
```

#### Artefactos Generados y Paso Manual Posterior
1. **Resumen Markdown:** Se crea `export_summary_<ID_HU>.md` en la misma carpeta del `--payloads` con los IDs asignados en ADO (`#224901`, etc.) y sus URLs.
2. **Índice Local:** Si la HU existe en `input/index.json`, actualiza `test_case_ids` y `export_summary_file`.
3. **Asignación manual a Test Suites:** Abrí tu Test Plan en Azure DevOps Web, parate en la suite destino (ej. `CORE`), elegí **Add existing test cases** e ingresá los IDs listados en `export_summary_<ID_HU>.md`.

---

## 5. Solución de Problemas Comunes

| Error en consola | Causa | Solución |
|---|---|---|
| `Error: Input CSV contains no data rows.` / `CSV file contains no data.` | El CSV de entrada está vacío o solo tiene la cabecera. | Verificá que el archivo CSV exista y contenga filas de datos. |
| `Error: Could not retrieve Azure DevOps PAT from environment or mcp_config.json` | No se definió `PERSONAL_ACCESS_TOKEN`. | Ejecutá `$env:PERSONAL_ACCESS_TOKEN = "<TU_PAT>"` en PowerShell antes de correr `execute`. |
| `Azure DevOps API error (401)` o `(403)` | El PAT venció o no tiene permisos suficientes. | Generá un PAT en ADO con scope **Work Items (Read & Write)**. |
| `Azure DevOps API error (400)` | `Area Path`, `Iteration Path` o algún campo `Custom.*` no es válido en el proyecto destino. | Corregí el valor en `qa.config.json` (o en el CSV) y volvé a ejecutar `prepare`. |
