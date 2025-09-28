# Dataset Sintético: Abandono Escolar

Este conjunto de datos simula información de estudiantes para analizar el abandono escolar.
Incluye variables demográficas, académicas y financieras, junto con la variable objetivo.

## Cantidad de registros
Se generaron aproximadamente 600 registros.

## Variables

| Variable             | Tipo        | Rango esperado             | Descripción |
|----------------------|-------------|----------------------------|-------------|
| edad                 | Entero      | 15 – 25 (con nulos)        | Edad del estudiante |
| sexo                 | Categórica  | M, F, Otro                 | Género |
| nivel_socioecon      | Categórica  | bajo, medio, alto          | Nivel socioeconómico |
| promedio_notas       | Numérico    | 0–5 (outliers -1,6,10)     | Promedio académico |
| asistencia_pct       | Numérico    | 50–100 (outliers 5,120,150)| Porcentaje de asistencia |
| materias_reprobadas  | Entero      | 0–5 (outliers 10,20,50)    | Materias reprobadas |
| ingreso_familiar     | Numérico    | ~20k–100k (outliers altos) | Ingreso mensual |
| deuda_personal       | Numérico    | 0–200k (outliers extremos) | Deuda personal |
| ayuda_financiera     | Binaria     | 0,1                        | Apoyo económico |
| abandono             | Binaria     | 0,1                        | Variable objetivo |

## Valores nulos
Se introdujo entre 1% y 3% de valores nulos por columna (excepto 'abandono'), seleccionados aleatoriamente.

## Valores atípicos (outliers)
Se agregaron manualmente en aprox. 2% de los registros:
- promedio_notas: -1, 6, 10
- asistencia_pct: 5, 120, 150
- materias_reprobadas: 10, 20, 50
- ingreso_familiar: 100, 5e6, 1e7
- deuda_personal: 0.1, 1e6, 5e6

## Carga del dataset en Python
```python
import pandas as pd
df = pd.read_csv('abandono_escolar.csv')
print(df.head())
```