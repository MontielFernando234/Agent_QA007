# Resumen de Exportación a Azure DevOps — HU [ID_HU]

- **Fecha de Exportación:** `[YYYY-MM-DD]` *(Última sincronización incremental: `[YYYY-MM-DD]` si aplica)*
- **Organización / Proyecto:** `[ORGANIZATION]` / `[PROJECT]`
- **User Story Padre:** `#[ID_HU]` — `[NOMBRE_HU]` *(vínculo `TestedBy-Reverse` / `tests` en los `[TOTAL_CASES]` casos)*
- **Area Path:** `[AREA_PATH]`
- **Iteration Path:** `[ITERATION_PATH]`
- **Assigned To:** `[ASSIGNED_TO]`
- **Plataforma (`Custom.BPlataformaPrueba`):** `[PLATAFORMA]` · **State:** `Design`
- **Total de Casos en ADO:** **`[TOTAL_CASES]` Test Cases**

---

## 1. Jerarquía de Suites en Test Plan `[PLAN_ID]`

```text
[ROOT_SUITE_ID] — [ROOT_SUITE_NAME]
└── [HU_SUITE_ID] — HU [ID_HU] - [NOMBRE_HU]
    └── [FE_SUITE_ID] — FE
        ├── [CORE_SUITE_ID] — CORE       ([N_CORE] Test Cases)
        ├── [IOS_SUITE_ID] — iOS         ([N_IOS] Test Cases)
        └── [TABLET_SUITE_ID] — UI_TABLET ([N_TABLET] Test Cases)
```

---

## 2. Tabla de Mapeo Caso por Caso — Test Cases en Azure DevOps

> **Regla obligatoria:** Listar cada Test Case individualmente (prohibido resumir únicamente en rangos) para habilitar el mapeo 1 a 1 en sincronizaciones incrementales (`Modo 3`).

### Suite `CORE` (`suiteId = [CORE_SUITE_ID]` — `[N_CORE]` casos)
| # | ID ADO | Tipo ADO | Título | URL Directa |
| :---: | :---: | :---: | :--- | :--- |
| 001 | `#[ID_TC_1]` | `[TIPO_1]` | `[TITULO_TC_1]` | [Abrir #[ID_TC_1]](https://dev.azure.com/[ORGANIZATION]/[PROJECT]/_workitems/edit/[ID_TC_1]) |

### Suite `iOS` (`suiteId = [IOS_SUITE_ID]` — `[N_IOS]` casos)
| # | ID ADO | Tipo ADO | Título | URL Directa |
| :---: | :---: | :---: | :--- | :--- |
| iOSS-001 | `#[ID_TC_IOS_1]` | `[TIPO_IOS_1]` | `[TITULO_TC_IOS_1]` | [Abrir #[ID_TC_IOS_1]](https://dev.azure.com/[ORGANIZATION]/[PROJECT]/_workitems/edit/[ID_TC_IOS_1]) |

### Suite `UI_TABLET` (`suiteId = [TABLET_SUITE_ID]` — `[N_TABLET]` casos)
| # | ID ADO | Tipo ADO | Título | URL Directa |
| :---: | :---: | :---: | :--- | :--- |
| TA-001 | `#[ID_TC_TA_1]` | `[TIPO_TA_1]` | `[TITULO_TC_TA_1]` | [Abrir #[ID_TC_TA_1]](https://dev.azure.com/[ORGANIZATION]/[PROJECT]/_workitems/edit/[ID_TC_TA_1]) |

---

## 3. Verificación de Vínculos, Pasos XML e Índice
- **Vínculo con User Story:** Todos los Test Cases poseen relación `TestedBy-Reverse` (`tests`) hacia `#[ID_HU]`.
- **Pasos XML (`Microsoft.VSTS.TCM.Steps`):** Serializados en `&lt;DIV&gt;&lt;P&gt;...&lt;/P&gt;&lt;/DIV&gt;` sin doble escape HTML (`'` y `→`).
- **Trazabilidad local:** IDs sincronizados (merge completo) en `input/index.json` con ruta relativa en `export_summary_file`.
