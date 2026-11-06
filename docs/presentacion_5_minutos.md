# Guión de Presentación (5 Minutos): Inclusión Financiera en LAC

> **Reglas de la Presentación:**
> - Tiempo límite estricto: **5 minutos** (1 minuto por diapositiva).
> - Estilo: **Directo al grano, sin rodeos de contexto ni introducciones largas**.
> - Enfoque: **Poco texto, centrado en lo que muestran los datos (gráficos y tablas)**.

---

## Slide 1: Problema, Objetivo y Entradas (40 segundos)

### 📌 Contenido Visual en la Diapositiva:
* **Título:** Predicción de Inclusión Financiera en América Latina y el Caribe
* **Objetivo de Clasificación:** Predecir si un adulto tiene cuenta en una institución bancaria/financiera formal (`account_fin` $\in \{0, 1\}$).
* **Población de Estudio:** $18.927$ personas adultas de **20 economías de América Latina y el Caribe** (Global Findex 2017).
* **Distribución de Clases:** $50,1\%$ con cuenta ($n=9.490$) vs. $49,9\%$ sin cuenta ($n=9.437$).
* **Entradas del Algoritmo (6 características individuales):**
  1. `age`: Edad (continua, 15 a 99 años, centrada en media).
  2. `female`: Sexo (Hombre [ref] vs. Mujer).
  3. `educ`: Nivel educativo (Primaria [ref], Secundaria, Terciaria; *datos dk/rf eliminados*).
  4. `inc_q`: Quintil de ingreso nacional (1 [ref] al 5).
  5. `emp_in`: Participación laboral (Inactivo [ref] vs. En fuerza laboral).
  6. `mobileowner`: Tenencia de teléfono móvil (No tiene [ref] vs. Tiene celular).

### 🎙️ Guión de Exposición (Persona 1):
> *"Buenos días. Nuestro objetivo es predecir si una persona adulta en América Latina y el Caribe posee una cuenta en una institución financiera formal. Para evitar distorsiones globales, acotamos la base de Global Findex a 20 economías de la región, alcanzando 18.927 registros balanceados al 50% entre bancarizados y no bancarizados. Las entradas de nuestros modelos son 6 variables sociodemográficas y tecnológicas: edad, sexo, educación—donde tratamos y eliminamos los valores no sabe/no responde—, quintil de ingreso, participación laboral y tenencia de teléfono móvil."*

---

## Slide 2: Esquema de Evaluación y Limpieza (30 segundos)

### 📌 Contenido Visual en la Diapositiva:
* **Gráfico a la izquierda:** [`outputs/figures/account_by_education.png`](file:///outputs/figures/account_by_education.png) *(Educación limpia: Primaria 43,8%, Secundaria 56,9%, Terciaria 77,5%)*.
* **Esquema a la derecha (Texto mínimo):**
  * **Partición de Datos:** 80% Entrenamiento ($n = 15.141$) y 20% Prueba Holdout ($n = 3.786$), estratificado por variable objetivo.
  * **Sintonización:** Validación Cruzada estratificada de 5 folds exclusivamente sobre entrenamiento.
  * **Métricas Clave:** Accuracy frente a Baseline Mayoritario (50,13%), ROC-AUC, F1-macro y Sensibilidad de personas sin cuenta (detección del segmento no bancarizado).

### 🎙️ Guión de Exposición (Persona 1):
> *"En la limpieza depuramos las no respuestas educativas, confirmando una gradiente marcada: la tenencia de cuenta salta de 43,8% en primaria a 77,5% en educación terciaria. Evaluamos todos los algoritmos bajo una partición estratificada 80/20, con un conjunto de prueba holdout de 3.786 casos y validación cruzada de 5 folds en entrenamiento. Medimos Accuracy respecto al baseline mayoritario del 50,1%, ROC-AUC, F1-macro y la sensibilidad para detectar a personas no bancarizadas."*

---

## Slide 3: Resultados Regresión Logística — ¿Qué características predicen? (90 segundos)

### 📌 Contenido Visual en la Diapositiva:
* **Gráfico Central:** [`outputs/figures/logistic_odds_ratios.png`](file:///outputs/figures/logistic_odds_ratios.png) *(Gráfico de dispersión logarítmica de Odds Ratios con línea vertical en 1.0)*.
* **Tabla Compacta de Coeficientes y Odds Ratios:**

| Característica | Categoría de Referencia | Coeficiente ($\beta$) | Odds Ratio ($e^\beta$) | Interpretación |
| :--- | :--- | :---: | :---: | :--- |
| **Educación: Terciaria o más** | Primaria o menos | $+1,444$ | **4,238** | Multiplica por 4,2 las odds de tener cuenta. |
| **Tiene teléfono móvil** | No tiene teléfono | $+0,877$ | **2,403** | Factor tecnológico más determinante. |
| **Ingreso: Quintil 5 (más rico)** | Quintil 1 (más pobre) | $+0,846$ | **2,330** | Marcada brecha socioeconómica. |
| **Educación: Secundaria** | Primaria o menos | $+0,590$ | **1,803** | Aumento progresivo en inclusión. |
| **En fuerza laboral** | Fuera de fuerza laboral | $+0,443$ | **1,557** | Mayor probabilidad en activos laborales. |
| **Edad (+1 año adicional)** | Media de edad (41,9 años) | $+0,019$ | **1,019** | $+1,9\%$ en odds por cada año de edad. |
| **Mujer** | Hombre | $-0,059$ | **0,942** | Brecha leve; escasa magnitud predictiva. |

### 🎙️ Guión de Exposición (Persona 1):
> *"Para responder qué características permiten predecir la bancarización, analizamos los coeficientes y Odds Ratios de la regresión logística. Los factores con mayor poder son la Educación Terciaria, que cuadruplica las odds de inclusión con un Odds Ratio de 4,24; la tenencia de teléfono móvil, que las multiplica por 2,40; y pertenecer al quintil 5 de ingresos, con un OR de 2,33. La participación laboral y la edad muestran asociaciones positivas moderadas, mientras que la brecha por sexo es pequeña (OR de 0,94)."*

---

## Slide 4: Comparación de Modelos e Impacto del País (90 segundos)

### 📌 Contenido Visual en la Diapositiva:
* **Tabla Comparativa Maestra (Holdout Test, $n = 3.786$):**

| Modelo | Entradas / Especificación | Accuracy | ROC-AUC | F1-Macro | Detección No Bancarizados (Sensibilidad) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Baseline Mayoritario** | Ninguna (predice siempre 1) | 50,13% | 0,5000 | 0,3339 | 0,00% |
| **Regresión Logística Base** | 6 variables individuales | 64,16% | 0,6981 | 0,6414 | 62,29% |
| **Random Forest Ajustado** | 6 variables (300 árboles, prof. 8) | **65,32%** | **0,7105** | **0,6532** | **65,10%** |
| **Regresión Logística + País** | **6 individuales + 19 dummies de país** | **68,62%** | **0,7548** | **0,6862** | **68,17%** |
| **Random Forest + País** | 6 individuales + 19 dummies de país | 67,99% | 0,7469 | 0,6799 | 67,37% |

* **Gráfico a la derecha:** [`outputs/figures/roc_curves_with_country.png`](file:///outputs/figures/roc_curves_with_country.png) *(Curvas ROC superpuestas mostrando el salto del área bajo la curva de 0,71 a 0,75)*.

### 🎙️ Guión de Exposición (Persona 2):
> *"Al comparar modelos sobre los predictores individuales, Random Forest ajustado supera a la regresión logística base por 1,16 puntos en accuracy y alcanza un ROC-AUC de 0,711 frente a 0,698. Sin embargo, atendiendo la observación de la profesora sobre el peso del contexto nacional, realizamos un análisis de sensibilidad incorporando el país. El resultado es categórico: el ROC-AUC salta a 0,755 y la detección de personas no bancarizadas sube al 68,2%. Con país incluido, la regresión logística supera al Random Forest, demostrando que el efecto nacional opera como un desplazamiento aditivo fijo entre economías."*

---

## Slide 5: Interpretabilidad Comparada y Conclusiones (40 segundos)

### 📌 Contenido Visual en la Diapositiva:
* **Gráfico:** [`outputs/figures/interpretability_comparison.png`](file:///outputs/figures/interpretability_comparison.png) *(Odds Ratios a la izquierda vs. Importancia de Variables en Random Forest a la derecha)*.
* **Puntos de Conclusión Clave:**
  1. **Determinantes Principales:** Educación formal, adopción tecnológica móvil e ingresos explican el 92% de las decisiones en árboles y las mayores magnitudes de odds.
  2. **Trade-off:** Aunque Random Forest ajustado captura relaciones no lineales, la Regresión Logística es la herramienta óptima para política pública por su transparencia directa.
  3. **Sensibilidad Nacional:** El país de residencia introduce brechas estructurales de bancarización tan o más fuertes que el ingreso individual.
  4. **Limitación:** ~32% de personas sin cuenta no son detectadas por variables de demanda, lo que evidencia barreras de oferta no medidas (costos bancarios, distancia física, burocracia).

### 🎙️ Guión de Exposición (Persona 2):
> *"Como muestra la comparación de interpretabilidad, Random Forest y Regresión Logística coinciden plenamente: educación, celular, ingresos y edad concentran más del 92% de la importancia predictiva, con el género en último lugar. Concluimos que si bien los algoritmos de ensamble ofrecen una ligera ventaja algorítmica, la regresión logística proporciona la explicabilidad requerida para focalizar políticas públicas. La inclusión financiera en América Latina requiere no solo elevar ingresos, sino democratizar la educación y la conectividad móvil, reconociendo que las brechas institucionales entre países fijan el piso estructural de acceso."*
