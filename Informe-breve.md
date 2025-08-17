# Informe Final — Telecom X: Análisis de Evasión (Churn)

## 1. Resumen ejecutivo
- **Churn global**: 26.5% de clientes cancelan (1,869 de 7,043). 73.5% permanecen (5,174).
- **Contratos**: churn en `Month-to-month` = 42.7%; `One year` = 11.3%; `Two year` = 2.8%.
- **Servicio de Internet**: `Fiber optic` = 41.9%; `DSL` = 19.0%; `No` = 7.4%.
- **Método de pago**: `Electronic check` = 45.3%; `Mailed check` = 19.1%; `Bank transfer (automatic)` = 16.7%; `Credit card (automatic)` = 15.2%.
- **Implicación**: El riesgo se concentra en contratos mes a mes, clientes con fibra óptica y quienes pagan con cheque electrónico.
- **Situación Familiar (Partner y Dependents)**: Los clientes solteros y sin personas a su cargo tienen una propensión a la cancelación mucho mayor. Clientes sin pareja (Partner: No): tasa de churn del 33.0%.

## 2. Objetivo y alcance
- **Objetivo**: Analizar la evasión de clientes de Telecom X, identificar patrones y segmentos de mayor riesgo y proponer acciones de retención.
- **Alcance**: Limpieza y transformación (ETL), análisis exploratorio (EDA) con visualizaciones y recomendaciones tácticas. 

## 3. Datos y definiciones
- **Fuente**: `TelecomX_data.json`. Estructuras anidadas normalizadas con `pandas`.
- **Variable objetivo**: `Churn` (Sí/No).
- **Variables clave analizadas**: `Contract`, `InternetService`, `PaymentMethod`, además de cargos y antigüedad del cliente.

## 4. Proceso ETL (síntesis)
- **Carga y normalización**: Lectura del JSON y normalización de campos anidados con `pd.json_normalize` (ver `Challenge2_X.ipynb`).
- **Tipificación y renombres**: Conversión de `Charges.Total` a numérica; renombre a `Charges_Total`. `Charges.Monthly` renombrada a `Charges_Monthly`.
- **224 registros fueron removidos de nuestra df principal(Approx ~3%), ya que Churn es nuestra variable objetivo y si es un caso que no tenemos la respuesta(si el cliente se fue o no), ese caso no nos sirve para hacer predicciones**
- **Imputación**: Nulos en `Charges_Total` rellenados con 0.
- **Estandarización**: Mapeo de variables binarias a 0/1 (`Yes`→1, `No`/`No internet service`/`No phone service`→0).
- **Validaciones**: Revisión básica de nulos, consistencia y duplicados antes del EDA.

## 5. Análisis exploratorio (EDA)
A continuación se muestran los hallazgos clave respaldados por visualizaciones generadas con `matplotlib` y `seaborn`.

- **Distribución general de churn**: 26.5% canceló, 73.5% permaneció.
  - [Figura 1: Distribución de churn — insertar imagen `churn_distribucion.png`]

- **Churn por tipo de contrato**: Riesgo muy alto en `Month-to-month` (42.7%) y muy bajo en contratos de 1–2 años (11.3% y 2.8%).
  - [Figura 2: Churn por Contract — insertar imagen `churn_por_contract.png`]

- **Churn por servicio de Internet**: `Fiber optic` presenta la mayor tasa (41.9%), seguido por `DSL` (19.0%); clientes sin Internet muestran menor churn (7.4%).
  - [Figura 3: Churn por InternetService — insertar imagen `churn_por_internetservice.png`]

- **Churn por método de pago**: `Electronic check` es el segmento más riesgoso (45.3%); los pagos automáticos muestran menor churn (15–19%).
  - [Figura 4: Churn por PaymentMethod — insertar imagen `churn_por_paymentmethod.png`]

- **Análisis de Variables Demográficas y de Hogar**:
- Edad (SeniorCitizen): Los clientes de la tercera edad (Senior Citizens) muestran una tasa de churn notablemente más alta (41.7%) en comparación con los clientes más jóvenes (23.6%). Este grupo parece ser más sensible o tener necesidades diferentes que no se están cumpliendo.

- Situación Familiar (Partner y Dependents): Los clientes solteros y sin personas a su cargo tienen una propensión a la cancelación mucho mayor. Clientes sin pareja (Partner: No): Tasa de churn del 33.0%.

- Clientes sin dependientes (Dependents: No): Tasa de churn del 31.3%. En contraste, los clientes con pareja o dependientes tienen tasas de churn mucho más bajas (19.7% y 15.5% respectivamente). Esto sugiere que la estabilidad del hogar y la necesidad del servicio para la familia son factores de retención importantes.



## 6. Hallazgos clave
- **[Contratos]**: El esquema `Month-to-month` concentra la mayor probabilidad de abandono.
- **[Tecnología]**: Los clientes con **fibra óptica** exhiben churn elevado; requiere investigación operativa (calidad, incidencias, velocidad percibida).
- **[Pagos]**: **Cheque electrónico** se asocia a mayor churn; los métodos automáticos se vinculan con mayor permanencia.
- **[Panorama]**: El churn global (26.5%) sugiere oportunidades de mejora en onboarding, experiencia y fidelización.
- **[Cargos Totales (Charges_Total)]**: A pesar de pagar más mensualmente, los clientes que cancelan tienen cargos totales acumulados más bajos. Esto es una consecuencia directa de su baja antigüedad: cancelan antes de haber acumulado un valor histórico alto para la empresa.

## 7. Recomendaciones accionables
- **Migración de contratos**: Diseñar campañas e incentivos para pasar clientes `Month-to-month` a contratos de 1–2 años (descuentos por permanencia, bundles, upgrades).
- **Plan de mejora para fibra**: Auditoría de calidad, monitoreo proactivo y soporte priorizado para clientes de `Fiber optic`. Implementar alertas tempranas por incidencias repetidas.
- **Fomentar pago automático**: Incentivos para migrar desde `Electronic check` a débito/TC automáticos (bonos por domiciliación, tramos de descuento temporal).
- **Priorizar segmentos de riesgo**: Enfocar retención en la intersección `Month-to-month` + `Fiber optic` + `Electronic check`.


## 8. Reproducibilidad y referencias
- **Notebook**: `Challenge2_X.ipynb` 
- **Dependencias**: `pandas`, `matplotlib`, `seaborn`.

---
Este informe resume el proceso y los resultados principales para apoyar decisiones tácticas de retención y priorización de segmentos de alto riesgo.
