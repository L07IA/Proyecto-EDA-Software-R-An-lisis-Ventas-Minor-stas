# 📊 Análisis Exploratorio de Datos en Ventas Minoristas

## Descripción

Este proyecto desarrolla un **Análisis Exploratorio de Datos (EDA)** utilizando **R** y **R Markdown** sobre el conjunto de datos **Retail Store Inventory Forecasting**.

El objetivo principal es comprender el comportamiento de las ventas minoristas, identificar relaciones entre variables comerciales, operativas y de demanda, y generar información útil para la toma de decisiones en la gestión de inventarios.

---

## Objetivos

- Realizar un análisis descriptivo de las variables cuantitativas y cualitativas.
- Estudiar la distribución de las ventas.
- Analizar la influencia de variables categóricas sobre las unidades vendidas.
- Evaluar asociaciones mediante pruebas estadísticas.
- Identificar relaciones lineales entre variables.
- Obtener conclusiones que sirvan como base para futuros modelos predictivos.

---

## Dataset

**Retail Store Inventory Forecasting**

El conjunto de datos contiene información relacionada con:

- Categoría del producto
- Región
- Condición climática
- Estacionalidad
- Precio
- Precio del competidor
- Nivel de inventario
- Pronóstico de demanda
- Unidades vendidas
- Descuentos
- Promociones/Feriados

---

## Análisis realizados

El proyecto incluye:

- Carga y exploración del dataset.
- Estadística descriptiva.
- Distribuciones de variables numéricas.
- Análisis de variables categóricas.
- Diagramas de caja (Boxplots).
- Histogramas.
- Matriz de correlación de Pearson.
- Diagramas de dispersión.
- Modelos de regresión lineal.
- Prueba Chi-cuadrado de independencia.
- Coeficiente V de Cramér.
- Creación de la variable ordinal **Nivel de Unidades Vendidas**.

---

## Herramientas utilizadas

- R
- RStudio
- R Markdown

### Principales librerías

- tidyverse
- dplyr
- ggplot2
- corrplot
- vcd
- DescTools
- knitr
- rmarkdown

---

## Estructura del proyecto

```
Proyecto/
│
├── Analisis en Ventas Minoristas.Rmd
├── dataset/
│   └── Retail_Store_Inventory.csv
├── figures/
├── README.md
└── Analisis_en_Ventas_Minoristas.pdf
```

---

## Principales resultados

Durante el análisis se observó que:

- Las ventas presentan una distribución asimétrica con presencia de valores atípicos.
- Las variables categóricas muestran diferencias poco marcadas en los niveles de ventas.
- Existe una fuerte correlación entre el pronóstico de demanda y las unidades vendidas.
- Las pruebas estadísticas permiten evaluar asociaciones entre variables categóricas y el nivel de ventas.
- El análisis proporciona una base sólida para el desarrollo de futuros modelos predictivos.

---

## Cómo ejecutar el proyecto

1. Clonar el repositorio.

```bash
git clone https://github.com/usuario/repositorio.git
```

2. Abrir el archivo `.Rmd` en RStudio.

3. Instalar las librerías necesarias si no están disponibles.

```r
install.packages(c(
  "tidyverse",
  "ggplot2",
  "dplyr",
  "corrplot",
  "vcd",
  "DescTools",
  "knitr",
  "rmarkdown"
))
```

4. Ejecutar (**Knit**) el documento para generar el informe en PDF o HTML.

---

## Autor

**Leandro David Toledo**

Ingeniero en Alimentos

Maestría en Minería de Datos

Universidad Tecnológica Nacional (UTN)

---

## Licencia

Proyecto desarrollado con fines académicos para la asignatura **Introducción al Software R**.
