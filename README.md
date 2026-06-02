# Analisis de Datos y Modelo Predictivo - Metro de Medellin

Analisis de la afluencia de pasajeros del Metro de Medellin durante los primeros nueve meses de 2025 (enero - septiembre), incluyendo analisis exploratorio y un modelo predictivo con Machine Learning.

## Integrantes

- Diego Ramirez
- Liliana Arias
- Andres Botero
- Mateo Bolivar

## Descripcion del Proyecto

El proyecto busca responder si es posible predecir la afluencia de pasajeros por linea y por hora a partir de variables temporales. Se desarrollo en tres fases:

1. **ETL** - Extraccion, transformacion y carga de los datos crudos.
2. **EDA** - Analisis exploratorio para identificar patrones de demanda.
3. **Modelo Predictivo** - Construccion y comparacion de modelos de Machine Learning.

## Dataset

| Caracteristica | Valor |
|---|---|
| Fuente | Metro de Medellin |
| Archivo | `Afluencia_2025.csv` |
| Periodo | Enero 1 - Septiembre 30, 2025 |
| Dias cubiertos | 273 |
| Lineas de servicio | 12 |
| Franjas horarias | 4:00 a 23:00 |
| Total de pasajeros | 252.740.720 |

## Estructura del Repositorio

```
entrega-final/
├── Afluencia_2025.csv              # Dataset principal
├── analisis_metro_medellin.ipynb   # Notebook con todo el analisis (ETL, EDA, ML)
└── README.md
```

Archivos complementarios (fuera del repo):

- `Afluencia_Metro_2025.xlsx` - Dataset original en Excel
- `Afluencia_2025_PowerBI.csv` - Dataset preparado para Power BI
- `preparar_powerbi.py` - Script de preparacion para Power BI
- `informe-metro-2025.pbix` - Dashboard en Power BI
- `informe-metro-2025.pdf` - Exportacion del dashboard
- `generar_pdf.py` - Generador del resumen en PDF
- `generar_informe_formal.py` - Generador del informe formal en PDF
- `informe_formal_metro_medellin.pdf` - Informe formal con analisis y resultados
- `resumen_metro_medellin.pdf` - Resumen ejecutivo en PDF

## Resultados Principales

### Hallazgos del EDA

- La **Linea A** concentra el 64.6% de la demanda total (163.2M de pasajeros).
- La **hora pico** se ubica entre las 17:00 y las 19:00.
- Los **dias laborales** representan aproximadamente el 80% de la demanda semanal.
- Existe alta correlacion entre horas consecutivas del mismo dia.

### Modelo Predictivo

Se compararon tres modelos. El **Gradient Boosting** fue seleccionado como el mejor:

| Modelo | MAE | RMSE | R2 |
|---|---|---|---|
| Regresion Lineal | 3.645 | 10.346 | -0.04 |
| Random Forest | 326 | 1.518 | 0.977 |
| **Gradient Boosting** | **319** | **1.108** | **0.988** |

- Validacion cruzada (5-fold): R2 = 0.9799 +/- 0.0021
- Error relativo en ejemplo practico: 1.4%

### Tecnicas aplicadas

- **Log-transform** del target para manejar la diferencia de escala entre lineas.
- **Features de interaccion** (Linea x Hora, Linea x DiaSemana) para capturar patrones especificos por linea.

## Requisitos

```
pandas
numpy
matplotlib
seaborn
scikit-learn
fpdf2
```

## Uso

Abrir y ejecutar el notebook:

```bash
jupyter notebook analisis_metro_medellin.ipynb
```

Generar el informe formal en PDF:

```bash
python3 generar_informe_formal.py
```
