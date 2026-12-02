# Análisis de churn de clientes — Telecomunicaciones

Análisis de abandono de clientes de una empresa de telecomunicaciones sobre un dataset público de 7.043 clientes: limpieza y análisis exploratorio en Python, consultas SQL en MySQL y dashboard en Power BI.

**En una línea:** el tipo de contrato es lo que más pesa. Los clientes mes a mes se van al 42,7%, contra 11,3% en contratos anuales y 2,8% en contratos de dos años.

![Dashboard de Análisis de Churn](Churn_analysis.png)

## Qué encontré

- **El contrato es el factor de mayor impacto:** 42,7% de churn mes a mes, 11,3% anual y 2,8% a dos años.
- **La fibra óptica es un foco de bajas:** 41,9% de churn, más del doble que DSL (19%). Puede indicar un problema de satisfacción con ese servicio.
- **Los clientes nuevos son los más vulnerables:** el churn es máximo en el primer año y se estabiliza a partir del segundo.
- **Los mayores de 65 tienen otro perfil de riesgo:** 41,7% de churn contra 23,6% del resto.
- **El cheque electrónico concentra la mayor cantidad de bajas** en términos absolutos, en línea con que es el método más usado entre los clientes mes a mes.

## Qué hice

- **Limpieza y transformación** del dataset con Python y Pandas.
- **Análisis exploratorio** con 8 visualizaciones en Matplotlib y Seaborn: churn por contrato, antigüedad, servicio de internet, método de pago y perfil demográfico.
- **6 consultas SQL en MySQL** que responden preguntas de negocio sobre el CSV limpio.
- **Dashboard en Power BI** con segmentación por género, contrato, servicio y grupo etario.

## Dataset

[Telco Customer Churn — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn): 7.043 clientes y 21 variables (datos demográficos, servicios contratados, contrato, método de pago y si el cliente se fue).

## Stack y contenido

`Python` · `Pandas` · `Matplotlib` · `Seaborn` · `MySQL` · `Power BI`

- `Churn_analysis.ipynb`: limpieza y análisis exploratorio
- `Queries.sql`: consultas analíticas
- `Churn_analysis.pbix`: dashboard
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` y `telco_clean.csv`: dataset original y limpio
