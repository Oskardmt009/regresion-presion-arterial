# 🫀 Regresión Lineal: Factores que Influyen en la Presión Arterial Media

[![R](https://img.shields.io/badge/R-4.x-276DC3?style=flat&logo=r&logoColor=white)](https://www.r-project.org/)
[![R Markdown](https://img.shields.io/badge/R%20Markdown-HTML-blue?style=flat&logo=rstudio)](https://rmarkdown.rstudio.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Politécnico Grancolombiano](https://img.shields.io/badge/Institución-Politécnico%20Grancolombiano-red)](https://www.poli.edu.co/)

> Actividad Formativa — Inferencia y Regresión [Grupo J01]  
> Maestría en Analítica de Datos — Politécnico Grancolombiano  

---

## 📋 Descripción del Proyecto

Este proyecto aplica técnicas de **regresión lineal múltiple** para modelar la relación entre factores clínicos y de estilo de vida sobre la **presión arterial media (MAP)** en una población adulta con factores de riesgo metabólicos y cardiovasculares.

El análisis fue desarrollado íntegramente en **lenguaje R**, siguiendo las etapas del flujo de trabajo estadístico: exploración, modelado, evaluación de supuestos y validación mediante modelo robusto.

### ❓ Pregunta de Investigación

> **¿Cómo influyen la edad, el índice de masa corporal (IMC), el nivel de estrés y la actividad física en la presión arterial media de los pacientes?**

---

## 📁 Estructura del Repositorio

```
📦 regresion-presion-arterial/
├── 📄 README.md                    ← Este archivo
├── 📊 analisis_cardiabetes.Rmd     ← Análisis completo en R Markdown
├── 📂 data/
│   └── db_cardiabetes.csv          ← Base de datos (15,949 registros × 18 variables)
└── 📂 output/
    └── analisis_cardiabetes.html   ← Reporte renderizado (GitHub Pages)
```

---

## 🗂️ Base de Datos

| Atributo | Detalle |
|---|---|
| **Nombre** | `db_cardiabetes.csv` |
| **Registros** | 15,949 pacientes |
| **Variables** | 18 (12 cuantitativas, 6 cualitativas) |
| **Población** | Adultos con factores de riesgo metabólico y cardiovascular |

### Variables principales

| Variable | Tipo | Rol en el Modelo |
|---|---|---|
| `MAP` *(Presión Arterial Media)* | Cuantitativa continua | **Dependiente (Y)** |
| `Edad` | Cuantitativa continua | Independiente |
| `IMC` | Cuantitativa continua | Independiente |
| `Nivel_Estres` | Categórica (Alto / Moderado / Bajo) | Independiente |
| `Actividad_Fisica` | Categórica (Alta / Moderada / Sedentario) | Independiente |

> La variable `MAP` fue construida a partir de las variables originales PAS y PAD mediante la fórmula clínica estándar:
> **MAP = (PAS + 2 × PAD) / 3**

---

## 🔬 Metodología

El análisis sigue el siguiente flujo de trabajo:

```
1. Carga y exploración de datos (EDA)
        ↓
2. Análisis de relación entre variables
   (correlación de Pearson + boxplots)
        ↓
3. Estimación del modelo MCO
   lm(MAP ~ Edad + IMC + Nivel_Estres + Actividad_Fisica)
        ↓
4. Interpretación de coeficientes e intervalos de confianza
        ↓
5. Evaluación de supuestos
   (normalidad · homocedasticidad · independencia · multicolinealidad)
        ↓
6. Comparación modelo original vs. modelo robusto (HC3)
```

### Librerías utilizadas

| Librería | Uso |
|---|---|
| `readr` | Carga de datos |
| `dplyr` | Manipulación de datos |
| `ggplot2` | Visualización |
| `corrplot` | Matriz de correlación |
| `lmtest` | Tests de supuestos (Breusch-Pagan, Durbin-Watson) |
| `car` | Factor de inflación de la varianza (VIF) |
| `sandwich` | Errores estándar robustos (HC3) |
| `knitr` / `kableExtra` | Tablas formateadas en el reporte |

---

## 📈 Resultados Principales

### Modelo de Regresión

$$MAP_i = 52.69 + 0.53 \cdot Edad_i + 1.01 \cdot IMC_i + \beta_3 \cdot Estrés_i + \beta_4 \cdot Actividad_i + \varepsilon_i$$

### Coeficientes Estimados (MCO)

| Variable | β | Interpretación |
|---|---|---|
| Intercepto | 52.69 | Valor base de la MAP |
| Edad | +0.53 | Por cada año adicional → +0.53 mmHg |
| IMC | +1.01 | Por cada unidad de IMC → +1.01 mmHg |
| Estrés Bajo | −4.68 | vs. estrés alto → −4.68 mmHg |
| Estrés Moderado | −2.29 | vs. estrés alto → −2.29 mmHg |
| Act. Física Moderada | +0.48 | vs. alta actividad → +0.48 mmHg |
| Sedentario | +1.30 | vs. alta actividad → +1.30 mmHg |

### Bondad de Ajuste

| Métrica | Valor |
|---|---|
| R² Ajustado | **0.8342** |
| Error Estándar Residual | ±4.73 mmHg |
| p-valor global (F-statistic) | < 2.2e-16 |

### Evaluación de Supuestos

| Supuesto | Método | Resultado |
|---|---|---|
| Normalidad | Histograma + Q-Q Plot | ✅ Cumple razonablemente |
| Homocedasticidad | Gráfico residuos + Breusch-Pagan | ✅ Cumple razonablemente |
| Independencia | Test de Durbin-Watson (DW = 1.73) | ✅ Cumple razonablemente |
| Multicolinealidad | VIF (valores ≈ 1) | ✅ Sin multicolinealidad |

### Validación con Modelo Robusto

Los errores estándar robustos (HC3) confirman que **todas las variables permanecen significativas (p < 0.001)**, validando la solidez del modelo MCO original ante posibles desviaciones del supuesto de homocedasticidad.

---

## 🚀 Cómo Reproducir el Análisis

### Prerrequisitos

- R ≥ 4.0.0
- RStudio (recomendado)
- Paquetes listados en la sección de librerías

### Instalación de dependencias

```r
install.packages(c(
  "readr", "dplyr", "ggplot2", "corrplot",
  "lmtest", "car", "sandwich",
  "knitr", "kableExtra", "rmarkdown"
))
```

### Ejecución

```r
# Opción 1: Desde RStudio
# Abre analisis_cardiabetes.Rmd → clic en "Knit"

# Opción 2: Desde la consola de R
rmarkdown::render("analisis_cardiabetes.Rmd", output_format = "html_document")
```

> Asegúrate de que el archivo `db_cardiabetes.csv` esté en el mismo directorio que el `.Rmd`.

---

## 👥 Autores

| Nombre | 
|---|
| Oscar David Gamboa Valencia |
| Álvaro Vásquez Quintero |
| Edgar Orjuela Garzón |
| Freddy Ruiz Marín |
| Alfredo Pájaro Pabón |

**Docente:** Frederick Andrés Mendoza Lozano  
**Institución:** Politécnico Grancolombiano  
**Programa:** Maestría en Analítica de Datos — Inferencia y Regresión [Grupo J01]  
**Fecha:** Abril 2026

---

## 📚 Referencias

- Bann, D., Scholes, S., Hardy, R., & O'Neill, D. (2021). Changes in the body mass index and blood pressure association across time. *Preventive Medicine*, 153, 106825.
- Hu, G., et al. (2004). Relationship of physical activity and body mass index to the risk of hypertension. *Hypertension*, 43(1), 25–30.
- Vieira-da-Silva, M. A., et al. (2025). The correlation between age, blood pressure variability and estimated pulse wave velocity. *Scientific Reports*, 15, 6990.

---

*Desarrollado con ❤️ en R — Politécnico Grancolombiano 2026*
