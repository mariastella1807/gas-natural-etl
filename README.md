# Tarifas de Gas Natural en Colombia 2004-2023

**Proyecto Final — Curso ETL y Ciencia de Datos**  
**Semestre 2026-1 — Universidad Autónoma de Occidente**  
**Estudiante:** Maria Stella Fuentes Diaz  
**Línea:** Analítica de Negocios  

---

## Descripción del proyecto

Este proyecto construye un pipeline ETL completo sobre el dataset oficial de tarifas de gas natural en Colombia, publicado por la Comisión de Regulación de Energía y Gas (CREG) en el portal de datos abiertos del Gobierno Nacional (datos.gov.co, ID: ek3f-5wn4).

El objetivo es transformar 165.360 registros administrativos crudos en un dataset limpio, estructurado y trazable, que sirva como base para un dashboard interactivo con indicadores clave (KPIs) tarifarios.

**Preguntas de negocio respondidas:**

1. ¿Cómo han evolucionado las tarifas de gas natural en Colombia a lo largo del tiempo?
2. ¿Qué empresas presentan mayores costos para los usuarios?
3. ¿Existen diferencias significativas entre empresas prestadoras?
4. ¿Se observan brechas relevantes entre estratos socioeconómicos?

---

## Fuente de datos

| Campo | Detalle |
|---|---|
| Publicador | Comisión de Regulación de Energía y Gas (CREG) |
| Portal | datos.gov.co |
| ID del dataset | ek3f-5wn4 |
| Licencia | Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0) |
| Acceso | API REST Socrata SODA — público y gratuito |
| Cobertura | Nacional — 2004 a 2023 |
| Registros originales | 165.360 |

**Dataset limpio en Zenodo:**  
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19362729.svg)](https://doi.org/10.5281/zenodo.19362729)

---

## Estructura del repositorio

```
gas-natural-etl/
├── notebooks/
│   ├── 01_exploracion_datos.ipynb    # Exploración y diagnóstico de calidad
│   ├── 02_etl_completo.ipynb         # Pipeline ETL completo
│   └── 03_dashboard.ipynb            # Análisis y generación del dashboard
├── dashboard_gas_natural.html        # Dashboard interactivo (abrir en Chrome)
└── README.md
```

---

## Notebooks

### 01 — Exploración de datos
Exploración sistemática del dataset con diagnóstico de calidad en 7 dimensiones.
Identifica 19 problemas con evidencia cuantitativa y define la decisión de tratamiento
(CORREGIR, CONSERVAR, DOCUMENTAR) para cada uno.

### 02 — ETL Completo
Pipeline reproducible con extracción automática desde la API Socrata, 8 transformaciones
con trazabilidad completa, validación programática (V1-V8) y carga en SQLite.

Produce dos archivos:
- `gas_natural_limpio.csv` — 162.972 registros, 21 columnas
- `gas_natural_municipios_expandidos.csv` — ~912.000 registros, un municipio por fila

### 03 — Dashboard
Calcula los KPIs principales y genera el archivo `dashboard_gas_natural.html`
con 5 visualizaciones interactivas construidas con Plotly.

---

## Dashboard

El archivo `dashboard_gas_natural.html` incluye:

- Panel de KPIs con cifras clave del dataset
- Sección de hallazgos principales con números reales
- Evolución temporal del cargo fijo por estrato (2004-2023)
- Ranking de empresas por tarifa promedio
- Distribución de tarifas por empresa (boxplot)
- Brechas tarifarias entre estratos socioeconómicos
- Panel de alertas documentadas en el ETL

**Para verlo:** descarga el archivo y ábrelo en Google Chrome.

---

## Hallazgos principales

- Las tarifas crecieron un **44,8%** en términos nacionales entre 2004 y 2022
- Los estratos 1 y 2 redujeron su cargo en un **25%** por política de subsidios de la CREG
- La Empresa de Energía de Casanare presenta la tarifa más alta con **$44.535 COP** — 11 veces el promedio nacional
- La brecha entre estrato 6 y estrato 1 se redujo un **73%** en 18 años (de $4.446 a $1.205 COP)

---

## Cómo reproducir el proyecto

> Los notebooks están diseñados para correr en Google Colab.

1. Descarga los tres notebooks y súbelos a Google Colab
2. Crea una carpeta en Google Drive llamada `Proyecto final ETL`
3. En el Notebook 02, ajusta la ruta si tu carpeta tiene un nombre diferente:
   ```python
   ruta_base = '/content/drive/My Drive/Proyecto final ETL/'
   ```
4. Corre el Notebook 02 — extrae los datos desde la API y genera `gas_natural_limpio.csv`
5. Corre el Notebook 03 — genera el dashboard HTML en la misma carpeta

Alternativamente, descarga el dataset limpio directamente desde Zenodo:  
[https://doi.org/10.5281/zenodo.19362729](https://doi.org/10.5281/zenodo.19362729)

---

## Tecnologías utilizadas

| Herramienta | Uso |
|---|---|
| Python 3.10 | Lenguaje principal |
| pandas | Manipulación de datos |
| Plotly | Visualizaciones interactivas |
| SQLite | Carga del dataset limpio |
| Google Colab | Entorno de ejecución |
| API Socrata SODA | Extracción de datos |
| Zenodo | Repositorio de datos |
| GitHub | Repositorio de código |

---

## Licencia

El código de este proyecto está disponible bajo licencia MIT.  
Los datos utilizados están publicados bajo licencia CC BY-SA 4.0 por la CREG.

---

*Proyecto Final ETL — Semestre 2026-1 — Universidad Autónoma de Occidente*
