# Documentación del proyecto

Esta carpeta contiene la documentación metodológica y técnica del proyecto **"Sueño y somnolencia diurna: análisis estadístico de una base de datos simulada"**.

## Contenido

* [Planteamiento del problema](#planteamiento-del-problema).
* [Objetivos de investigación](#objetivos-de-investigación).
* [Metodología estadística](#metodología-estadística).
* [Diccionario de variables](#diccionario-de-variables).
* [Informes de análisis](#informes-de-análisis).
* [Conclusiones](#conclusiones).
* [Referencias bibliográficas](#referencias-bibliográficas).

---

## Planteamiento del problema

Dormir pocas horas, tardar en conciliar el sueño y despertarse varias veces durante la noche son problemas frecuentes en la población adulta joven. Sus consecuencias aparecen durante el día, sobre todo como **somnolencia diurna**, que reduce la atención, el rendimiento académico y laboral y puede aumentar el riesgo de accidentes.

Entre los factores que podrían empeorar el sueño se consideran el uso prolongado de pantallas antes de dormir, el consumo de cafeína, el estrés, el sedentarismo y el trabajo en turno nocturno. Para estudiarlos se necesita saber cuántas personas tienen somnolencia diurna excesiva, qué variables se asocian con dormir peor y cuántos participantes harían falta en un estudio real.

Este proyecto responde esas preguntas con una **base de datos simulada de 1500 participantes** de Lima, que registra horas de sueño, latencia del sueño, despertares nocturnos y somnolencia diurna. Se usa una base simulada con fines académicos, para practicar el flujo completo de un análisis estadístico: descripción, cálculo de muestra, pruebas de bondad de ajuste, pruebas de hipótesis y correlación.

**Pregunta de investigación:** ¿qué características se asocian con menos horas de sueño, mayor latencia y mayor somnolencia diurna en adultos?

## Objetivos de investigación

### Objetivo general

Describir el sueño y la somnolencia diurna en una muestra simulada de 1500 adultos y analizar su asociación con el uso de pantallas, el estrés, la actividad física, el consumo de cafeína y otras características de los participantes.

### Objetivos específicos

1. Describir mediante tablas de frecuencias y medidas de tendencia central y dispersión las características de la muestra y las variables del sueño.
2. Estimar la prevalencia de somnolencia diurna excesiva (puntaje de Epworth mayor a 10).
3. Calcular el tamaño de muestra y el poder estadístico necesarios para replicar el estudio con datos reales.
4. Evaluar si las variables numéricas del sueño siguen una distribución normal y si las proporciones observadas coinciden con las esperadas.
5. Comparar las horas de sueño y la latencia entre grupos según el uso de pantallas, el nivel de estrés y la actividad física.
6. Evaluar la asociación entre la somnolencia diurna excesiva y el uso de pantallas y el género.
7. Medir la correlación entre horas de sueño, latencia, despertares nocturnos, somnolencia diurna y edad.

### Hipótesis de trabajo

* El uso de pantallas más de 3 horas antes de dormir se asocia con menos horas de sueño, mayor latencia y mayor frecuencia de somnolencia diurna excesiva.
* Un mayor nivel de estrés se asocia con menos horas de sueño.
* Una mayor actividad física se asocia con menor latencia del sueño.
* Dormir menos horas se correlaciona con más somnolencia diurna.

## Metodología estadística

### Diseño y datos

* **Diseño:** estudio transversal con datos simulados.
* **Muestra:** 1500 participantes adultos (18 a 67 años), de 12 distritos de Lima y Callao.
* **Archivo de datos:** `data_sueno.csv` (CSV con codificación UTF-8, comillas en el texto y una fila por participante).
* **Generación:** la base fue simulada con una semilla fija para que sea reproducible. Se programó que el uso de pantallas, la cafeína, el estrés alto y el turno nocturno empeoren el sueño, y que la actividad física lo mejore. Por eso los hallazgos sirven como ejercicio demostrativo y **no como evidencia epidemiológica real**.

### Definiciones operativas

| Concepto | Definición |
|---|---|
| Somnolencia diurna excesiva | Puntaje de Epworth mayor a 10 |
| Somnolencia normal | Puntaje de Epworth de 0 a 10 |
| Somnolencia leve a moderada | Puntaje de Epworth de 11 a 15 |
| Somnolencia severa | Puntaje de Epworth de 16 o más |
| Uso de pantallas prolongado | Más de 3 horas antes de dormir |

### Herramientas

* **R 4.6** y **RStudio**.
* **Quarto** para los informes (`.qmd`).
* Paquetes: `rio` y `here` (carga de datos) y `epiR` (tamaño de muestra y poder). El resto del análisis usa funciones de R base.

### Plan de análisis

| Objetivo | Técnica | Función en R |
|---|---|---|
| Describir variables categóricas | Frecuencias absolutas y relativas | `table()`, `prop.table()` |
| Describir variables numéricas | Media, mediana, moda, desviación estándar, varianza, rango, rango intercuartílico, coeficiente de variación | `mean()`, `median()`, `sd()`, `var()`, `IQR()`, `quantile()` |
| Tamaño de muestra de una prevalencia | Muestreo aleatorio simple | `epi.sssimpleestb()` |
| Tamaño de muestra y poder en casos y controles | Estudio no pareado | `epi.sscc()` |
| Tamaño de muestra para comparar medias | Dos grupos independientes | `epi.sscomps()` |
| Normalidad | Prueba de Shapiro-Wilk | `shapiro.test()` |
| Proporciones observadas contra esperadas | Chi-cuadrado de bondad de ajuste | `chisq.test(x, p)` |
| Comparar dos medias (normal) | Prueba t de Welch | `t.test()` |
| Comparar tres o más medias (normal) | ANOVA y prueba post hoc de Tukey | `aov()`, `TukeyHSD()` |
| Comparar grupos sin normalidad | Wilcoxon y Kruskal-Wallis | `wilcox.test()`, `kruskal.test()` |
| Asociación entre categóricas | Chi-cuadrado de independencia | `chisq.test(tabla)` |
| Correlación | Spearman (principal) y Pearson | `cor()`, `cor.test()` |

### Criterios de decisión

* Nivel de significancia de 0.05 (se rechaza H₀ si p < 0.05).
* Intervalos de confianza al 95 %.
* Poder estadístico de 80 % para los cálculos de muestra.
* Se usan pruebas paramétricas solo cuando la variable cumple la normalidad (prueba de Shapiro-Wilk con p ≥ 0.05). En caso contrario se usan pruebas no paramétricas.

## Diccionario de variables

La base tiene 14 variables.

| N.º | Variable | Descripción | Tipo | Valores o unidad |
|---|---|---|---|---|
| 1 | `Genero` | Género del participante | Categórica nominal | Femenino, Masculino |
| 2 | `Edad` | Edad en años cumplidos | Numérica continua | 18 a 67 años |
| 3 | `Ocupacion` | Ocupación principal | Categórica nominal | Estudiante, Trabajador, Turno nocturno, Jubilado/Hogar |
| 4 | `Distrito` | Distrito de residencia | Categórica nominal | Villa María del Triunfo, San Juan de Miraflores, Villa El Salvador, Surco, Miraflores, San Borja, La Molina, Lince, Comas, San Martín de Porras, Ate, Callao |
| 5 | `Uso_Pantallas` | Tiempo de uso de pantallas antes de dormir | Categórica ordinal | Menos de 1 h, 1 a 3 h, Más de 3 h |
| 6 | `Consumo_Cafeina` | Consumo diario de cafeína | Categórica ordinal | Ninguna, 1 a 2 tazas, 3 o más tazas |
| 7 | `Actividad_Fisica` | Nivel de actividad física | Categórica ordinal | Sedentario, Moderada, Alta |
| 8 | `Estres` | Nivel de estrés percibido | Categórica ordinal | Bajo, Medio, Alto |
| 9 | `Horas_Sueno` | Horas de sueño por noche | Numérica continua | Horas (3.0 a 9.7) |
| 10 | `Latencia_Sueno_min` | Tiempo que tarda en dormirse | Numérica continua | Minutos (2 a 64) |
| 11 | `Despertares_Nocturnos` | Número de despertares durante la noche | Numérica discreta (conteo) | 0 a 8 |
| 12 | `Puntaje_Epworth` | Puntaje de somnolencia diurna (escala de Epworth) | Numérica discreta | 0 a 24 (observado: 0 a 23) |
| 13 | `Somnolencia_Diurna` | Categoría de somnolencia según el puntaje de Epworth | Categórica ordinal | Normal, Somnolencia leve a moderada, Somnolencia severa |
| 14 | `Resultado` | Presencia de somnolencia diurna excesiva (Epworth mayor a 10) | Categórica binaria | Sin somnolencia excesiva, Somnolencia diurna excesiva |

**Variable desenlace:** `Resultado` (categórica) y `Puntaje_Epworth` (numérica).\
**Variables del sueño:** `Horas_Sueno`, `Latencia_Sueno_min` y `Despertares_Nocturnos`.\
**Variables explicativas:** `Uso_Pantallas`, `Consumo_Cafeina`, `Actividad_Fisica`, `Estres`, `Ocupacion`, `Genero` y `Edad`.\
La variable `Distrito` se incluye en la base, pero no se usó en los análisis.

## Informes de análisis

| Archivo | Contenido |
|---|---|
| `06_muestra_potencia_sueno.qmd` | Cálculo de tamaño de muestra y poder estadístico |
| `07_prueba_ajuste_sueno.qmd` | Pruebas de bondad de ajuste (Shapiro-Wilk y chi-cuadrado) |
| `08_descriptivo_hipotesis_correlacion_sueno.qmd` | Tablas de frecuencias, tendencia central, dispersión, pruebas de hipótesis y correlación |
| `pdf_tablas/` | 21 PDF, uno por cada tabla o resultado |
| `graficos/` | 15 gráficos: barras, histogramas, dispersión, cajas y líneas |

### Resultados principales

**Descripción de la muestra**

* Participan 782 mujeres (52.1 %) y 718 varones (47.9 %); la edad promedio es de 30.6 años.
* Las horas de sueño tienen un promedio de 6.80 horas (desviación estándar de 0.95) y la latencia tiene una mediana de 26 minutos.
* El 31.9 % (478 de 1500) tiene somnolencia diurna excesiva: 28.3 % leve a moderada y 3.6 % severa.

**Tamaño de muestra y poder**

* Para estimar la prevalencia de somnolencia excesiva (31.9 %, error relativo de 20 %) se necesitan 206 participantes.
* Para detectar un OR de 1.58 entre pantallas prolongadas y somnolencia, con 80 % de poder, se necesitan 320 casos y 320 controles.
* Para detectar una diferencia de 0.42 horas de sueño entre dos grupos se necesitan 79 participantes por grupo.
* Con 250 casos y 250 controles el poder sería de aproximadamente 70 %.

**Bondad de ajuste**

* Las horas de sueño siguen una distribución normal (Shapiro-Wilk, p = 0.059).
* La latencia, el puntaje de Epworth y los despertares no son normales (p < 0.001).
* La prevalencia de somnolencia excesiva (31.9 %) no difiere de una referencia ilustrativa del 30 % (chi-cuadrado = 2.49; p = 0.115).

**Pruebas de hipótesis**

| Comparación | Resultado | Valor p |
|---|---|---|
| Horas de sueño según pantallas (prueba t) | 6.95 h con 3 h o menos y 6.53 h con más de 3 h; diferencia de 0.42 h (IC 95 %: 0.32 a 0.52) | < 0.001 |
| Horas de sueño según estrés (ANOVA) | 7.10 h con estrés bajo, 6.90 h con medio y 6.40 h con alto; los tres grupos difieren entre sí (Tukey) | < 0.001 |
| Latencia según pantallas (Wilcoxon) | Mediana de 24 min con 3 h o menos y 30 min con más de 3 h | < 0.001 |
| Latencia según actividad física (Kruskal-Wallis) | Mediana de 29 min en sedentarios, 25 en moderada y 23 en alta | < 0.001 |
| Somnolencia excesiva y pantallas (chi-cuadrado) | 27.3 %, 28.6 % y 38.3 % según el tiempo de uso | 0.0003 |
| Somnolencia excesiva y género (chi-cuadrado) | Sin asociación | 0.851 |

**Correlaciones (Spearman)**

| Par de variables | Coeficiente | Valor p |
|---|---|---|
| Horas de sueño y puntaje de Epworth | -0.75 | < 0.001 |
| Latencia y puntaje de Epworth | 0.59 | < 0.001 |
| Despertares y puntaje de Epworth | 0.44 | < 0.001 |
| Horas de sueño y latencia (Pearson) | -0.61 | < 0.001 |
| Edad y despertares | -0.01 | 0.715 |

## Conclusiones

1. Casi un tercio de la muestra (31.9 %) presenta somnolencia diurna excesiva, y el promedio de sueño (6.8 horas) está por debajo de las 7 horas que se recomiendan para adultos.
2. El uso de pantallas más de 3 horas antes de dormir se asocia con menos horas de sueño (unos 25 minutos menos), mayor latencia y mayor frecuencia de somnolencia excesiva (38.3 % frente a 27 a 29 %).
3. A mayor nivel de estrés, menos horas de sueño: quienes tienen estrés alto duermen 0.70 horas menos que quienes tienen estrés bajo.
4. A mayor actividad física, menor latencia del sueño.
5. La somnolencia diurna se relaciona sobre todo con dormir pocas horas (correlación de -0.75), y también con tardar más en dormirse y despertarse más veces.
6. El género y la edad no mostraron asociación con la somnolencia ni con los despertares.
7. Para replicar el estudio con datos reales se necesitarían 320 casos y 320 controles para detectar la asociación entre pantallas y somnolencia con 80 % de poder.

### Limitaciones

* La base es **simulada** y las relaciones entre variables fueron programadas, por lo que los resultados no se pueden generalizar a una población real.
* El diseño transversal permite describir asociaciones, pero no demostrar causa y efecto.
* Con 1500 observaciones, incluso diferencias pequeñas resultan estadísticamente significativas, por lo que conviene valorar también el tamaño de la diferencia y no solo el valor p.
* La prevalencia de referencia del 30 % usada en el chi-cuadrado es ilustrativa; en un estudio real debe tomarse de un estudio previo en población similar.

## Referencias bibliográficas

1. Johns MW. A new method for measuring daytime sleepiness: the Epworth sleepiness scale. Sleep. 1991;14(5):540-5.
2. Hirshkowitz M, Whiton K, Albert SM, Alessi C, Bruni O, DonCarlos L, et al. National Sleep Foundation's sleep time duration recommendations: methodology and results summary. Sleep Health. 2015;1(1):40-3.
3. Watson NF, Badr MS, Belenky G, Bliwise DL, Buxton OM, Buysse D, et al. Recommended amount of sleep for a healthy adult: a joint consensus statement of the American Academy of Sleep Medicine and Sleep Research Society. Sleep. 2015;38(6):843-4.
4. Hale L, Guan S. Screen time and sleep among school-aged children and adolescents: a systematic literature review. Sleep Med Rev. 2015;21:50-8.
5. Shapiro SS, Wilk MB. An analysis of variance test for normality (complete samples). Biometrika. 1965;52(3-4):591-611.
6. R Core Team. R: A language and environment for statistical computing. Vienna: R Foundation for Statistical Computing; [citado 2026 dic 1]. Disponible en: https://www.R-project.org/
7. Stevenson M, Sergeant E. epiR: Tools for the Analysis of Epidemiological Data. Paquete de R. Disponible en: https://CRAN.R-project.org/package=epiR
8. Quarto. Sistema de publicación científica y técnica de código abierto. Disponible en: https://quarto.org/

> Las referencias están en formato Vancouver. Verifica los datos de cada una y ajústalas al estilo que pida tu curso (Vancouver o APA).
