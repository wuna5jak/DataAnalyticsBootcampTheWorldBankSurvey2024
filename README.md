# Data Analytics Bootcamp The World BankSurvey 2024
# Formación de los trabajadores y productividad de las empresas
**Proyecto integrador ETL · SQL · EDA — World Bank Enterprise Survey 2024 (España e Italia)**

[Español](#español) · [English](#english)

---

## Español

### Pregunta
¿Está asociada la formación formal de los trabajadores con una mayor productividad de las empresas? Además, analizamos si la relación cambia según el **género de la dirección** y el **tamaño de la empresa**. El proyecto está planteado como una consultoría para bancos de desarrollo y cámaras de comercio que diseñan programas de apoyo a empresas.

### Datos
Encuesta de Empresas del Banco Mundial (WBES) 2024: **España** (1.431 empresas, 339 variables) e **Italia** (1.216 empresas). Archivos `.dta` de Stata.

### Qué hicimos y por qué
**Fase 1. Exploración**
- Seleccionamos **26 de las 339 variables**: formación, ventas, plantilla, tamaño, sector, propiedad y dirección. Así nos quedamos solo con lo que responde a la pregunta.
- Cargamos los datos con `convert_categoricals=False` para que todas las variables sean numéricas.
- Detectamos los **códigos especiales** (-9 «no sabe», -7 «no aplica»…). Parecen números, pero no son valores reales.

**Fase 2. Limpieza y preparación**
- Convertimos los códigos especiales en nulos.
- Distinguimos **tres tipos de faltantes**:
  - Preguntas que no se hicieron a esa empresa: se dejan vacías.
  - Respuestas dadas en otra columna o formato: se combinan.
  - Valores realmente desconocidos: se eliminan o se imputan.
- Eliminamos solo las empresas sin un dato imprescindible (ventas, empleados, formación o dirección): **25 en España (1,7%)** y **8 en Italia**. Quedan 1.406 y 1.208 empresas.
- Imputamos con la mediana dos controles con muy pocos nulos (año de inicio y % de capital extranjero).
- Comprobamos que no hay duplicados.
- Creamos las variables de análisis: `forma`, `dir_mujer`, `tamano`, `manufactura`, `pct_formados` y `productividad` (ventas / empleados).
- **Outliers:** el método IQR detecta 134 y el z-score detecta 9. **No se eliminan** porque son empresas reales. Se marcan y se usa `log_productividad` para reducir la asimetría.
- **SQL:** cargamos los datos limpios en SQLite, en 4 tablas (`empresas`, `formacion`, `desempeno` y `sectores`, más sus versiones `_it` para Italia), y los consultamos con SQL.

**Fase 3. Análisis estadístico**
- Calculamos estadísticos descriptivos.
- Ajustamos una regresión OLS `log_productividad ~ forma + tamaño + sector`, modelos logísticos de formación según la participación femenina e interacciones formación × género y formación × tamaño, con errores robustos (HC3).

**Fase 4. Visualización**
- Seis gráficos: distribuciones, boxplot y violín de productividad, y formación por género y por tamaño.

### Resultados principales
- Forman el **81,2%** de las empresas españolas de la muestra y el **46,4%** de las italianas.
- La formación aumenta con el tamaño: en España forma el 71% de las pequeñas y el 87–88% del resto. Aun así, **3 de cada 4 empresas que forman son pymes**.
- Las empresas dirigidas por mujeres forman algo menos (77,1% frente a 81,7%).
- La formación tiene una asociación **positiva pero no estadísticamente significativa** con la productividad. Tampoco son significativos los efectos por género o tamaño. La diferencia descriptiva más clara aparece en las empresas **medianas**.

### Limitaciones
- No se usan los pesos muestrales: los resultados describen la muestra, no el país.
- Los datos son transversales y declarados por las propias empresas: muestran **asociación, no causalidad**.
- Algunos grupos son pequeños; por ejemplo, las empresas dirigidas por mujeres que no forman.
- La gran diferencia entre España e Italia probablemente se debe a cómo se interpreta la pregunta, porque las estadísticas oficiales de ambos países muestran niveles parecidos.

### Cómo ejecutarlo
1. Abre el notebook en Google Colab.
2. Sube `Spain-2024-full-data.dta` e `Italy-2024-full-data.dta` a `/content/`.
3. Ejecuta las celdas en orden.

Librerías: `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels` y `sqlite3`.

---

## English

### Question
Is formal employee training associated with higher firm productivity? We also test whether the relationship changes with the **gender of the top manager** and **firm size**. The project is framed as a consultancy for development banks and chambers of commerce that design business-support programmes.

### Data
World Bank Enterprise Survey (WBES) 2024: **Spain** (1,431 firms, 339 variables) and **Italy** (1,216 firms). Stata `.dta` files.

### What we did and why
**Phase 1. Exploration**
- Selected **26 of the 339 variables**: training, sales, workforce, size, sector, ownership and management. This keeps only what answers the question.
- Loaded the data with `convert_categoricals=False` so every variable is numeric.
- Identified **special codes** (-9 "don't know", -7 "does not apply"…). They look like numbers but are not real values.

**Phase 2. Cleaning and preparation**
- Converted special codes to missing values.
- Separated **three kinds of missing data**:
  - Questions not asked to that firm: left empty.
  - Answers given in another column or format: combined.
  - Truly unknown values: dropped or imputed.
- Dropped only firms missing an essential variable (sales, employees, training or management): **25 in Spain (1.7%)** and **8 in Italy**. This leaves 1,406 and 1,208 firms.
- Imputed two controls with very few gaps (start year and % foreign ownership) with the median.
- Checked that there are no duplicates.
- Built the analysis variables: `forma`, `dir_mujer`, `tamano`, `manufactura`, `pct_formados` and `productividad` (sales / employees).
- **Outliers:** the IQR method finds 134 and the z-score finds 9. They are **kept** because they are real firms. They are flagged, and `log_productividad` is used to reduce skewness.
- **SQL:** loaded the clean data into SQLite as 4 tables (`empresas`, `formacion`, `desempeno` and `sectores`, plus `_it` versions for Italy) and queried them with SQL.

**Phase 3. Statistical analysis**
- Computed descriptive statistics.
- Fitted an OLS regression `log_productividad ~ forma + size + sector`, logit models of training by female participation, and training × gender and training × size interactions, with robust (HC3) standard errors.

**Phase 4. Visualisation**
- Six charts: distributions, productivity boxplot and violin plot, and training by gender and by size.

### Key results
- **81.2%** of Spanish firms in the sample offer formal training, compared with **46.4%** of Italian firms.
- Training rises with size: in Spain, 71% of small firms train against 87–88% of the rest. Still, **3 in 4 training firms are SMEs**.
- Women-led firms train slightly less (77.1% vs 81.7%).
- Training shows a **positive but not statistically significant** association with productivity. The gender and size effects are not significant either. The clearest descriptive gap appears in **medium-sized** firms.

### Limitations
- Survey weights are not used, so results describe the sample, not the country.
- The data are cross-sectional and self-reported: they show **association, not causation**.
- Some groups are small, for example women-led firms that do not train.
- The large Spain–Italy gap is probably due to how the question is interpreted, since official statistics show similar levels in both countries.

### How to run it
1. Open the notebook in Google Colab.
2. Upload `Spain-2024-full-data.dta` and `Italy-2024-full-data.dta` to `/content/`.
3. Run the cells in order.

Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels` and `sqlite3`.
