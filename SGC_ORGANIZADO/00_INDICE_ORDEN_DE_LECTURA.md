# SGC CALAIRE-EA — Copia organizada por flujo operativo

Esta carpeta es una **copia organizada por orden real de operación** de los documentos vigentes del SGC del Programa de Ensayos de Aptitud (PEA) de CALAIRE (ISO/IEC 17043:2023 e ISO 13528:2022). Los archivos originales en `01_bloque_general/` no se movieron ni modificaron.

---

## Orden de uso (de principio a fin)

### `01_marco_y_control_documental/` — Base del programa y manejo documental
1. **`P-PSEA-01`** Protocolo General EA *(marco general del programa y métodos estadísticos)*.
2. **`P-PSEA-02`** Matriz documental básica del PEA *(lista maestra oficial de documentos vigentes y retirados)*.
3. **`P-PSEA-03`** Control de registros y evidencias del PEA *(procedimiento de manejo documental de cada ronda, estructura de carpetas, control de cambios y cierre de expediente)* + auxiliares `plantilla_checklist_ronda.docx` y `crear_estructura_ronda.sh`.
4. **`DG-PSEA-02`** Aplicativo `calaire-app` y **`DG-PSEA-03`** Aplicativo `pt_app`.

### `02_planificacion_y_apertura_de_ronda/` — Antes y al abrir la ronda
- **Procedimientos:** `P-PSEA-04` (Planificación), `P-PSEA-05` (Comunicaciones), `P-PSEA-24` (Apertura de ronda).
- **Instructivos:** `I-PSEA-01` (Embalaje), `I-PSEA-02` (Participante `calaire-app`), `I-PSEA-03` (Administración `calaire-app`).
- **Formatos:** `F-PSEA-01` (Calendario en fechas), `F-PSEA-02` (Cronograma en horas), `F-PSEA-03` (Registro de participación), `F-PSEA-04` (Equipos del participante), `F-PSEA-05` (Ficha básica), `F-PSEA-06` (Planificación completa), `F-PSEA-18` (Comunicaciones), `F-PSEA-19` (Acta de inicio de ronda).

### `03_preparacion_item_y_ejecucion_tecnica/` — Generación del ítem y operación en sitio
- **Procedimientos:** `P-PSEA-06` (Preparación y control del ítem), `P-PSEA-10` (NO-NO₂), `P-PSEA-11` (CO), `P-PSEA-12` (O₃), `P-PSEA-13` (SO₂), `P-PSEA-22` (Estimación de incertidumbre).
- **Formatos:** `F-PSEA-07` (Preparación del ítem), `F-PSEA-20` (Rotulado anónimo — interno), `F-PSEA-21` (Relación de instrumentos CALAIRE — interno).

### `04_datos_homogeneidad_estabilidad_y_analisis/` — Flujo digital, H/E y estadística
- **Procedimiento e instructivos:** `P-PSEA-08` (Flujo técnico de datos), `I-PSEA-04` (Preprocesador `pt_app`), `I-PSEA-05` (Módulo de análisis `pt_app`).
- **Formatos:** `F-PSEA-08` (Datos reportados), `F-PSEA-09` (Exportación `calaire-app` → `pt_app`), `F-PSEA-10` (Registro de preprocesamiento), `F-PSEA-11` + `11A..11D` (Insumos experimentales H/E medidos por CALAIRE + preprocesamiento y resultados en `pt_app`), `F-PSEA-12` (Dataset consolidado oficial).

### `05_informe_de_resultados/` — Cierre técnico y emisión de informes
- **`P-PSEA-09`** Generación y emisión del informe de resultados + **`F-PSEA-13`** Informe final de resultados.

### `06_gobernanza_confidencialidad_quejas_y_apelaciones/` — Transversales de integridad y casos
- **`P-PSEA-19`** Confidencialidad operativa interna e imparcialidad + **`F-GPE-08`** Declaración de Conflicto de Interés (institucional UNAL/CALAIRE v02).
- **`P-PSEA-14`** Prevención y manejo de colusión y falsificación.
- **`P-PSEA-17`** Quejas del PEA + **`F-PSEA-14`** Registro de queja o NC.
- **`P-PSEA-18`** Apelaciones del PEA + **`F-PSEA-15`** Registro de apelaciones.

### `07_recursos_personal_proveedores_y_riesgos/` — Soporte permanente del PEA
- **`P-PSEA-20`** Competencia y autorización operativa + **`F-PSEA-16`** Matriz de competencia.
- **`P-PSEA-21`** Proveedores críticos + **`F-PSEA-17`** Evaluación de proveedores.
- **`F-PSEA-22`** Matriz de riesgos y oportunidades del PEA.

### `08_apoyo_interno_no_controlado/` — Herramientas personales de consulta
- Mapa HTML, matrices de consulta y plantillas base institucionales (no hacen parte del expediente auditable de ronda).

---

## Documentos retirados (en `para_quitar/`) y cobertura por el SGC institucional de CALAIRE
- **`DG-PSEA-01`** *(duplicaba `P-PSEA-01`)* → cubierto por `P-PSEA-01`, `P-PSEA-05` y `F-PSEA-18`.
- **`P-PSEA-07`** *(Diseño estadístico)* → cubierto por `P-PSEA-01`, `P-PSEA-22`, `ISO 13528:2022` y `DG-PSEA-03` (`pt_app`).
- **`P-PSEA-15`** *(TNC/NC/Acciones correctivas)* y **`P-PSEA-23`** *(Mejora continua)* → cubiertos por el **SGC institucional vigente de CALAIRE (ISO/IEC 17025)**.
- **`P-PSEA-16`** *(Valores sensibles)* → integrado en **`P-PSEA-19`**.
