# Telecom X — Churn de Clientes (README)

Este repositorio contiene el desafío de análisis de evasión (churn) de clientes de Telecom X. El documento guía está basado en los requerimientos solicitados en el tablero de Trello y su resolución práctica se encuentra en el cuaderno `Challenge2_X.ipynb`.

## 1. Objetivo
- Importar y preparar datos de clientes (JSON) aplicando un proceso ETL.
- Realizar un EDA con visualizaciones que revelen patrones de evasión.
- Entregar un informe ejecutivo con hallazgos y recomendaciones.

## 2. Requisitos
- Python 3.9+ (recomendado 3.10 o superior)
- Bibliotecas: `pandas`, `matplotlib`, `seaborn`, `jupyter`

## 3. Instalación (Windows / PowerShell)
Link Google Collab: https://colab.research.google.com/drive/1QU1pKqeaQx95btAOl9dhmj5klV3L0jI-#scrollTo=7EDQupMJRsEY

- Cuaderno de resolucion en: 'Challenge2_X.ipynb'

## 4. Estructura del repositorio
- `Challenge2_X.ipynb` → cuaderno principal con ETL y EDA.
- `TelecomX_data.json` → fuente de datos en formato JSON.
- `TelecomX_data_dict.md` → diccionario de datos.
- `Informe-breve.md` → informe de hallazgos y recomendaciones.


## 5. Cómo ejecutar
```powershell
# Lanzar Jupyter
jupyter notebook  # o: jupyter lab
```
- Abrir `Challenge2_X.ipynb` y ejecutar todas las celdas en orden.
- Las figuras se guardarán en una carpeta `figs_churn_<timestamp>/` dentro del proyecto.


## 6. Mapeo de tareas y resolución
- **Extracción (E de ETL)**
  - Lectura del JSON `TelecomX_data.json` y carga en `pandas`.
  - Normalización de estructuras/columnas anidadas para análisis tabular.

- **Transformación (T de ETL)**
  - Exploración de columnas y tipos, apoyándose en `TelecomX_data_dict.md`.
  - Limpieza: tratamiento de nulos, consistencia de categorías, tipificación.
  - Estandarización de variables binarias (Sí/No → 1/0) y renombres legibles.
  - Creación de variables derivadas sugeridas en el prompt (p. ej., `Cuentas_Diarias` a partir de facturación mensual), documentado en `Challenge2_X.ipynb`.
  - Nota: se documentan en el cuaderno y procedimientos las decisiones de filtrado (por ejemplo, exclusión de registros sin etiqueta de churn cuando aplica a los análisis).

- **Carga + EDA (L y análisis)**
  - Análisis descriptivo inicial.
  - Visualizaciones clave de churn: distribución general, por `Contract`, `InternetService`, `PaymentMethod` y otras variables demográficas.
  - Exportación de gráficos a `figs_churn_<timestamp>/` para su uso en el informe.

## 7. Resultados y entregables
- Carpeta de figuras con visualizaciones del churn, por ejemplo:
  - `churn_distribucion.png`
  - `churn_por_contract.png`
  - `churn_por_internetservice.png`
  - `churn_por_paymentmethod.png`
- Informe: `Informe-breve.md` (resumen de métricas, hallazgos y recomendaciones).
- Cuaderno ejecutable: `Challenge2_X.ipynb` (código reproducible del ETL/EDA).




