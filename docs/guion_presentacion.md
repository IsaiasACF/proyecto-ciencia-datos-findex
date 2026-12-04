# Guion de Exposición y Banco de Preguntas — Presentación HTML (`docs/presentacion.html`)

**Proyecto:** Brechas de Inclusión Financiera en América Latina y el Caribe (Global Findex 2017)  
**Integrantes (Grupo 10):** Isaías Carte y Rodrigo Ramírez  
**Archivo asociado:** `docs/presentacion.html` (8 diapositivas interactivas)

---

## Guía rápida para exponer

- **Duración estimada:** **7 a 8 minutos** en formato completo (aprox. 50–60 s por diapositiva). Si el tiempo límite es **5 minutos**, usar los párrafos marcados como *«Versión corta»* o acortar los detalles descriptivos de las diapositivas 2 y 3.
- **Reparto sugerido (2 expositores):**
  - **Expositor 1 (Diapositivas 1 a 4):** Problema, datos, EDA y metodología (~3,5 min).
  - **Expositor 2 (Diapositivas 5 a 8):** Resultados sin país, impacto del país, interpretabilidad/permutación y conclusiones/equidad (~4 min).
- **Controles de `presentacion.html` durante la charla:**
  - `F`: activar/desactivar pantalla completa.
  - `→` / `←` (o barra espaciadora): avanzar / retroceder diapositivas.
  - **Clic en pestañas** (Diapositivas 5, 6 y 7): alternar entre gráficos sin salir de la lámina.
  - **Clic sobre cualquier gráfico**: abrir vista ampliada (`Esc` para cerrar) si el jurado pide ver un número de cerca.

---

## Guion paso a paso (Diapositivas 1 a 8)

### Diapositiva 1 · Portada y Resumen Ejecutivo *(~45 s — Expositor 1)*

**En pantalla:** Título, 4 KPIs principales (`18.927` adultos, `50,1%` con cuenta, salto `0,711 → 0,755` en ROC-AUC, brecha `11,1×` entre países) y diagrama del flujo reproducible en 5 etapas.

> **Guion:**  
> «Buenos días/tardes. Somos el Grupo 10, Isaías Carte y Rodrigo Ramírez, y hoy presentamos nuestro análisis sobre **brechas de inclusión financiera en América Latina y el Caribe** usando los microdatos de *Global Findex 2017*.
>
> Nuestra pregunta central es doble: **qué tan bien podemos predecir si un adulto tiene una cuenta financiera formal usando solo atributos individuales**, y **qué cambia cuando incorporamos el país donde vive**.
>
> Como resumen anticipado en los indicadores de pantalla: trabajamos con **18.927 adultos de 20 economías** de la región, donde la muestra está prácticamente balanceada (**50,1%** con cuenta; **54,5%** al ponderar por población). Nuestro hallazgo principal es que **incorporar el país hace saltar el ROC-AUC de 0,711 a 0,755**, revelando diferencias ajustadas de hasta **11,1 veces** entre economías. Abajo resumimos el flujo reproducible de cinco etapas que estructura toda la exposición.»

---

### Diapositiva 2 · 01 · Datos y Alcance Geográfico *(~55 s — Expositor 1)*

**En pantalla:** Definición de `account_fin`, alcance de 20 economías, depuración de 121 filas, 6 chips de predictores individuales y gráfico de barras por país (`account_by_country.png`).

> **Guion:**  
> «Partimos de la encuesta global del Banco Mundial con casi 155 mil adultos y acotamos el universo a **20 economías de América Latina y el Caribe** para evitar que diferencias entre continentes distorsionen el análisis. Además de las 17 economías etiquetadas como LAC en `regionwb`, incorporamos por criterio geográfico a **Chile, Uruguay y Trinidad y Tobago**, que el Banco Mundial agrupa aparte por ser economías de ingreso alto.
>
> En limpieza fuimos estrictos: los códigos de *no sabe* y *no responde* en educación y tenencia de móvil se recodificaron como faltantes, y junto a 18 edades ausentes descartamos solo **121 registros, es decir, un 0,64%** de la base.
>
> Nuestra variable objetivo es `account_fin` (1 si tiene cuenta formal, 0 si no) y el modelo base usa **seis predictores individuales**: edad, educación, quintil de ingreso dentro del país, tenencia de teléfono móvil, participación en la fuerza laboral y sexo.
>
> Como anticipa el gráfico de la derecha, ya a nivel descriptivo la heterogeneidad nacional es enorme: la tenencia ponderada va desde **28,1% en Haití** hasta **80,8% en Trinidad y Tobago**, una brecha de **52,8 puntos porcentuales**.»

---

### Diapositiva 3 · 02 · Análisis Exploratorio (EDA) *(~50 s — Expositor 1)*

**En pantalla:** Gráficos de tenencia por educación (`account_by_education.png`) y por quintil de ingreso (`account_by_income.png`), más 4 tarjetas KPI (móvil, fuerza laboral, edad no lineal, sexo).

> **Guion:**  
> «Antes de modelar, exploramos las brechas marginales ponderadas por población para las seis variables individuales.
>
> Arriba vemos los dos gradientes más marcados: en **educación**, la tenencia sube **33,7 puntos** desde primaria o menos (**43,8%**) hasta terciaria o más (**77,5%**); y en **ingreso**, crece de forma estrictamente monotónica **34,8 puntos** desde el quintil más pobre (**39,0%**) hasta el más rico (**73,8%**).
>
> Abajo aparecen las otras cuatro variables: tener **teléfono móvil** marca una diferencia de **+26,5 puntos** y estar en la **fuerza laboral** de **+16,1 puntos**. Dos detalles clave para los modelos que vienen: primero, la **edad tiene un comportamiento no lineal** —crece fuerte entre los 15–24 años y los 25–34, y luego se estabiliza—; y segundo, la brecha por **sexo** es mucho menor, de **6,2 puntos** a nivel marginal.»

---

### Diapositiva 4 · 03 · Metodología y Validación *(~55 s — Expositor 1)*

**En pantalla:** Tres columnas (Partición e integridad, Modelos sin país, Extensión con país y rigor) y recuadro inferior de reproducibilidad.

> **Guion:**  
> «Para comparar los algoritmos de forma justa y sin fuga de datos, definimos un protocolo común.
>
> Primero, fijamos una **partición estratificada 80/20** (`random_state=42`): **15.141 personas** para entrenamiento y **3.786** para prueba, guardando los índices exactos en disco. Todo el preprocesamiento —centrar la edad en su media de entrenamiento de **41,88 años** y aplicar codificación One-Hot con categorías de referencia— se ajusta exclusivamente dentro del conjunto de entrenamiento. Evaluamos sin pesos muestrales, con umbral **0,5**, y definimos **“sin cuenta” (clase 0)** como clase positiva para medir la sensibilidad, ya que en política pública interesa detectar a la población excluida.
>
> Segundo, con las 6 variables individuales comparamos un **baseline mayoritario**, una **regresión logística con regularización L2** (`C=1`, solver L-BFGS) y dos versiones de **Random Forest**: una base y una ajustada mediante búsqueda aleatoria con validación cruzada de 5 folds en entrenamiento.
>
> Tercero, extendimos la logística agregando **19 variables indicadoras de país**, usando **Argentina** como referencia por estar cerca del promedio regional, y validamos todo con 5-fold CV, **bootstrap pareado** de 2.000 remuestreos, **importancia por permutación** con 30 repeticiones y una prueba de sensibilidad con `C=100`. Le doy el pase a [nombre del Expositor 2] para los resultados.»

---

### Diapositiva 5 · 04 · Modelos Base (Solo 6 Predictores Individuales) *(~60 s — Expositor 2)*

**En pantalla:** Tabla de desempeño sin país, puntos clave y panel derecho con 2 pestañas: **Curvas ROC** e **Importancia por permutación**.  
**Acción interactiva:** Empezar en *Curvas ROC*; al hablar de las variables y la edad no lineal, **hacer clic en la pestaña «Importancia por permutación»**.

> **Guion:**  
> «Partimos evaluando qué logran los modelos usando solo los seis atributos individuales en el conjunto de prueba.
>
> Todos superan ampliamente al baseline mayoritario, que acierta el **50,1%** y detecta **0%** de las personas sin cuenta. Sin embargo, llama la atención que el **Random Forest base rinde peor que la regresión logística** (AUC de **0,645** frente a **0,698**): al crecer árboles sin límite de profundidad sobre seis variables discretas, sobreajusta al entrenamiento.
>
> Al regularizarlo —limitando profundidad a 8 y exigiendo al menos 15 casos por hoja— el **Random Forest ajustado** recupera **6,6 puntos** de AUC y lidera los modelos sin país con **0,711** de AUC y **65,3%** de accuracy. Aun así, como ven en las curvas ROC, su ventaja sobre la logística es real pero pequeña: **+1,2 puntos** de AUC.
>
> *(Clic en pestaña «Importancia por permutación»)*  
> ¿Por qué gana levemente el Random Forest? Al ver la importancia por permutación, ambos modelos coinciden en que **educación** lidera y **sexo** casi no aporta, pero la **edad pesa más en Random Forest (0,049 vs 0,033)** porque el bosque sí logra capturar esa curva no lineal de la edad que vimos en el EDA.»

---

### Diapositiva 6 · 05 · Regresión Logística con País *(~60 s — Expositor 2)*

**En pantalla:** Tabla comparativa (Logística sin país, RF ajustado sin país, Logística con país), resultados de bootstrap/CV y panel derecho con 2 pestañas: **Curva ROC comparada** y **Matrices de confusión**.  
**Acción interactiva:** Empezar en *Curva ROC comparada*; al mencionar los 111 excluidos adicionales detectados, **hacer clic en la pestaña «Matrices de confusión»**.

> **Guion:**  
> «Ahora bien, ¿qué ocurre cuando en vez de cambiar a un algoritmo más complejo, mantenemos la regresión logística pero le entregamos el **país de residencia**?
>
> El salto es categórico: el ROC-AUC sube **5,67 puntos** frente a la logística sin país —de **0,698** a **0,755**—, lo que representa **4,5 veces más ganancia** que haber pasado de logística a Random Forest ajustado. De hecho, la logística con país supera al Random Forest sin país por **4,4 puntos** de AUC y **3,3 puntos** de accuracy, con intervalos de confianza bootstrap estrictamente positivos.
>
> Además, la validación cruzada de 5 folds entrega **0,752 ± 0,005**, confirmando que sumar 19 variables indicadoras de país no produce sobreajuste.
>
> *(Clic en pestaña «Matrices de confusión»)*  
> En términos concretos, si miramos las matrices de confusión, las personas **sin cuenta que el modelo omitía** —los falsos negativos— caen de **712 a 601**. Detectamos **111 personas excluidas adicionales**, llevando la sensibilidad de **62,3% a 68,2%**, y al mismo tiempo mejorando la especificidad de **66,0% a 69,0%**.»

---

### Diapositiva 7 · 06 · Interpretabilidad y Sesgos Composicionales *(~70 s — Expositor 2)*

**En pantalla:** Izquierda: cambio en Odds Ratios individuales (`logistic_country_coefficients_shift.png`). Derecha (2 pestañas): **Odds Ratios por país** y **Permutación con país**.  
**Acción interactiva:** Explicar izquierda → explicar *Odds Ratios por país* → **hacer clic en «Permutación con país»**.

> **Guion:**  
> «La ventaja de la regresión logística es que podemos abrir el modelo y entender **qué ocurre al controlar por país**.
>
> En el gráfico izquierdo comparamos los Odds Ratios de los atributos individuales antes y después de incluir el país. Primero, ningún predictor cambia de signo —y verificamos que son estables con `C=100`—. Segundo, aparecen dos desplazamientos muy reveladores: el **quintil 5 de ingreso sube un 16%** (su OR pasa de **2,33 a 2,70**, superando al teléfono móvil) y la **participación laboral sube casi 8%**. Esto pasa porque los quintiles se miden *dentro de cada país*: antes, mezclar economías distintas atenuaba su efecto real. En contraste, **teléfono móvil (−9,9%)** y **edad (−27,4% en el coeficiente $\beta$)** se atenúan, porque sin la variable país estaban actuando parcialmente como *proxies* del nivel de desarrollo y estructura demográfica de cada economía.
>
> En el gráfico derecho vemos el efecto país puro, manteniendo idéntico el perfil individual frente a Argentina (`OR = 1`): una persona en **Trinidad y Tobago** tiene un OR de **3,88** y en **Nicaragua** de **0,35** —una brecha de **11,1 veces** atribuible al contexto nacional.
>
> *(Clic en pestaña «Permutación con país»)*  
> Finalmente, en la importancia por permutación, **País** pasa a dominar ampliamente con una caída de **0,103 en ROC-AUC**, casi triplicando a **Educación (0,037)** y **Quintil de ingreso (0,032)**, mientras teléfono y edad ceden protagonismo.»

---

### Diapositiva 8 · 07 · Conclusiones, Limitaciones y Equidad *(~60 s — Expositor 2)*

**En pantalla:** Tres recuadros (Elección de modelo, Limitaciones clave, Riesgo de equidad) y gráfico de cambio en Accuracy por economía (`logistic_country_slice_accuracy.png`).

> **Guion:**  
> «Para cerrar, tres conclusiones prácticas y una advertencia fundamental de equidad.
>
> **Primero, elección de modelo:** si solo contamos con atributos individuales, **Random Forest ajustado** predice ligeramente mejor (AUC 0,711), aunque la logística casi lo iguala explicando sus coeficientes. Dentro de las 20 economías estudiadas, la **regresión logística con país** domina con claridad (AUC 0,755) y mantiene total transparencia.
>
> **Segundo, limitaciones:** incluso con país, el modelo todavía omite al **31,8% de las personas sin cuenta**. Esto refleja un techo de información: nuestros datos miden características de *demanda*, pero no capturan barreras de *oferta* como comisiones, distancia a sucursales, burocracia o informalidad. Además, son datos observacionales de **2017** (previos al auge reciente de billeteras digitales), sin pesos muestrales, no implican causalidad y las dummies de país no permiten generalizar a economías no entrenadas.
>
> **Tercero, alerta de equidad:** con errores sobre el 31%, este modelo sirve para diagnóstico poblacional, **nunca para decisiones individuales automatizadas**. Como ilustra el gráfico de la derecha, incluir el país mejora la *accuracy* en **15 de 20 economías** —hasta +14,3 puntos en Trinidad y Tobago—; sin embargo, al mantener un umbral fijo de **0,5**, en países muy bancarizados el modelo casi siempre predice “con cuenta” y la sensibilidad para detectar excluidos se desploma a **9,5% en Trinidad y Tobago** y **10,3% en Brasil**. Para usar este modelo en focalización real sería obligatorio **calibrar umbrales por país**. Muchas gracias, quedamos atentos a sus preguntas.»

---

## Banco de Posibles Preguntas y Respuestas de Defensa

### A. Preguntas sobre la Regresión Logística

#### 1. ¿Cómo realizaron exactamente la regresión logística?
**Respuesta estructurada (clara y técnica):**
- **Estructura sin fuga de datos:** Construimos una `Pipeline` de `scikit-learn` con un `ColumnTransformer` que se ajusta **solo sobre el 80% de entrenamiento** ($n=15.141$):
  1. **Variable continua (`age`):** aplicamos `StandardScaler(with_std=False)`, es decir, **centramos la edad en la media de entrenamiento (41,88 años) sin dividir por la desviación estándar**. ¿Por qué? Para que el intercepto represente a una persona de edad promedio y el coeficiente $\beta$ siga significando el cambio en log-odds por **+1 año adicional** de edad ($e^\beta = \text{OR}$ por año).
  2. **Variables categóricas (`female`, `educ`, `inc_q`, `emp_in`, `mobileowner`):** aplicamos `OneHotEncoder` con **`drop=reference_values`** (categorías base explícitas: Hombre, Primaria o menos, Quintil 1, Fuera de fuerza laboral y Sin teléfono). Eliminar una referencia por variable evita colinealidad perfecta y permite interpretar cada $e^\beta$ como un **Odds Ratio (OR)** respecto de esa categoría base.
  3. **Estimador:** `LogisticRegression(C=1.0, penalty="l2", solver="lbfgs", max_iter=2000, tol=1e-8, class_weight=None, random_state=42)`. Verificamos convergencia sin `ConvergenceWarning` (convergió bien por debajo de `max_iter`).
- **Extensión con país (Notebook 05):** Mantenemos exactamente la misma partición (`model_split_indices.csv`), el mismo preprocesamiento individual y los mismos hiperparámetros (`C=1.0`, `lbfgs`), y añadimos en el `ColumnTransformer` un bloque `OneHotEncoder` para `economycode` dejando **Argentina (`ARG`)** como referencia, lo que suma **19 variables indicadoras** (total: $1 + 9 + 19 = 29$ características transformadas).
- **Verificación de regularización:** Como la logística en `scikit-learn` usa regularización L2 por defecto (`C=1.0`), repetimos el ajuste con **`C=100`** (casi sin penalización) y comprobamos que los Odds Ratios individuales y de país prácticamente no cambian (por ejemplo, Quintil 5 pasa de 2,702 a 2,720 y Teléfono de 2,166 a 2,167), confirmando que la penalización no distorsiona la interpretación.

#### 2. ¿Por qué eligieron Argentina como país de referencia? ¿Cambia el modelo si eligen otro país?
- **Por qué Argentina:** Su tasa muestral de tenencia de cuenta (**52,7%**) es la más cercana al promedio regional (**50,1%**). Eso hace que los Odds Ratios sean muy intuitivos: economías con $\text{OR} > 1$ están sobre el centro regional y con $\text{OR} < 1$ por debajo.
- **¿Cambia el modelo?:** En una regresión sin penalización, cambiar la referencia no altera en nada las predicciones, las probabilidades, el AUC ni las razones entre dos países cualesquiera (por ejemplo, Trinidad y Tobago frente a Nicaragua sigue siendo $3{,}88 / 0{,}35 = 11{,}1\times$); solo mueve el intercepto y reescala los coeficientes relativos. Con regularización L2 suave (`C=1`), el efecto del cambio de referencia es mínimo, y por eso mismo validamos la estabilidad con `C=100`.

#### 3. ¿Por qué no agregaron términos no lineales (como `age²`) o interacciones en la regresión logística si vieron que la edad no es lineal?
- Queríamos establecer una **línea base interpretable y parsimoniosa** con exactamente las mismas seis entradas crudas que el Random Forest, precisamente para poder medir cuánto se ganaba al pasar a un modelo no lineal (RF) versus cuánto se ganaba al incorporar información estructural faltante (país).
- Como extensión futura natural, incluir `age²` o tramos etarios (splines/bins) permitiría cerrar casi por completo la brecha de 1,2 pp frente al Random Forest conservando interpretabilidad.

---

### B. Preguntas sobre Permutación e Impacto del País

#### 4. ¿Por qué cambia la importancia por permutación cuando se agrega el país?
*(Pregunta clave — responder en 3 ideas claras)*

1. **Cómo se calcula en nuestro proyecto:** Aplicamos `permutation_importance(..., scoring="roc_auc", n_repeats=30)` sobre el **`Pipeline` completo en el conjunto de prueba** (`X_test`). Eso significa que se mezcla aleatoriamente una **columna original a la vez** antes del One-Hot Encoding: cuando permutamos `economycode`, destruimos simultáneamente la información de las 19 dummies de país.
2. **Por qué bajan Teléfono móvil (0,034 → 0,018), Edad (0,033 → 0,013) y Educación (0,054 → 0,037):**
   - **Efecto proxy / sesgo composicional:** Cuando el país *no* estaba en el modelo, algunas variables individuales cuya distribución cambia fuertemente entre países —como tener celular, el perfil etario o el nivel educativo promedio— estaban actuando parcialmente como **sustitutos (proxies) del país**. Por ejemplo, los países más bancarizados suelen tener también mayor penetración de celulares y poblaciones más envejecidas.
   - Al incorporar `economycode` explícitamente, el modelo ya no necesita usar edad ni celular para adivinar el país: sus coeficientes se atenúan (edad cae −27,4% en $\beta$, celular −9,9% en OR) y, por ende, desordenarlas en prueba hace caer menos el ROC-AUC.
3. **Por qué el Quintil de ingreso (`inc_q`) NO baja (se mantiene en 0,0318 → 0,0321) y su OR sube +16%:**
   - Porque `inc_q` está construido **dentro de cada país** (cada economía tiene ~20% de su población en cada quintil). Es decir, `inc_q` casi no está correlacionado con el país y **nunca funcionó como proxy nacional**.
   - Al contrario: sin país, la enorme varianza entre economías actuaba como ruido que atenuaba el efecto del quintil. Al controlar por el piso nacional, el contraste entre ricos y pobres *dentro* del mismo país emerge con mucha más claridad (OR del quintil 5 sube de 2,33 a 2,70).
4. **Dominio estructural del país ($\Delta\text{AUC} = 0{,}1026$):** Como existen brechas de hasta 11,1× entre economías a igualdad de perfil individual, permutar el país destruye la señal más fuerte para ordenar probabilidades, explicando casi el triple de caída de AUC que educación o ingreso.

#### 5. ¿Qué pasó si también le agregan el país al Random Forest? ¿Por qué no está en la tabla principal de la presentación?
- La presentación y el informe se centraron en la extensión de la **regresión logística con país** porque permite descomponer con transparencia el desplazamiento de coeficientes ($\beta$ y OR) y los efectos fijos por economía.
- Sin embargo, **sí ejecutamos un análisis de sensibilidad comparativo** (registrado en `outputs/metrics/sensitivity_country_model_comparison.csv`) entrenando **Random Forest + país** sobre la misma partición: obtuvo **ROC-AUC = 0,7469** y **Accuracy = 67,99%**, quedando **por debajo de la Regresión Logística + país** (**ROC-AUC = 0,7547**, **Accuracy = 68,59%–68,62%**).
- **¿Por qué gana la logística cuando entra el país?** Porque el efecto nacional opera principalmente como un **desplazamiento aditivo del piso base** (en log-odds) más que como interacciones complejas de orden superior; además, en un Random Forest de profundidad limitada (`max_depth=8`), 19 dummies dispersas fragmentan los cortes de los árboles y pierden eficiencia frente a un modelo lineal en log-odds.

---

### C. Preguntas sobre Random Forest, Validación y Métricas

#### 6. ¿Por qué el Random Forest base rindió PEOR que la Regresión Logística (AUC 0,645 vs 0,698)?
- Por **sobreajuste clásico**. Los parámetros por defecto de `RandomForestClassifier` permiten que los árboles crezcan sin límite de profundidad (`max_depth=None`) hasta hojas de 1 observación (`min_samples_leaf=1`).
- Con solo 6 variables (cinco de ellas categóricas con pocos niveles), los árboles memorizaron combinaciones específicas de entrenamiento (ruido muestral) en lugar de generalizar.
- Al regularizar mediante búsqueda aleatoria de 16 configuraciones con 5-fold CV en entrenamiento (`max_depth=8`, `min_samples_leaf=15`, `n_estimators=300`, `max_features=0.5`), el AUC saltó **+6,6 puntos** hasta **0,711**, superando a la logística sin país.

#### 7. ¿Cómo validaron que las diferencias entre modelos no son puro azar de la partición de prueba?
- Aplicamos **bootstrap pareado con 2.000 remuestreos** sobre el conjunto de prueba ($n=3.786$). «Pareado» significa que en cada una de las 2.000 muestras con reemplazo evaluamos ambos modelos exactamente sobre los mismos individuos y calculamos la diferencia de métrica ($\Delta\text{AUC}$, $\Delta\text{Accuracy}$).
- Si el intervalo de confianza del 95% no contiene al cero, la diferencia es estadísticamente consistente en esa muestra:
  - RF ajustado vs Logística (sin país): $+1{,}2$ pp en AUC, IC 95% `[0,5; 2,0]` pp.
  - Logística con país vs Logística sin país: $+5{,}67$ pp en AUC, IC 95% `[4,57; 6,76]` pp.
  - Logística con país vs RF ajustado (sin país): $+4{,}42$ pp en AUC, IC 95% `[3,09; 5,76]` pp.

#### 8. ¿Por qué definieron «sin cuenta (clase 0)» como clase positiva para la sensibilidad?
- En `account_fin`, `1` significa «tiene cuenta» y `0` «no tiene cuenta». Desde el foco de política pública e inclusión financiera, el grupo prioritario de identificar son las **personas financieramente excluidas (clase 0)**.
- Así, la **sensibilidad** mide qué porcentaje de las personas sin cuenta logra detectar el modelo (y los **falsos negativos** son las personas excluidas que el modelo deja invisibles al clasificarlas erróneamente como bancarizadas). Al incorporar el país, esos falsos negativos bajan de **712 a 601** (sensibilidad sube de 62,3% a 68,2%).

---

### D. Preguntas sobre Datos, Pesos Muestrales, Equidad y Limitaciones

#### 9. ¿Por qué usaron pesos muestrales (`wgt`) en el EDA, pero NO al entrenar ni evaluar los modelos?
- En el **EDA** buscamos describir tasas **representativas de la población adulta regional**, por lo que combinamos el peso intrapaís `wgt` con la población adulta (15+, WDI) para que países más poblados (como Brasil o México) reflejen su peso demográfico real (por eso la tasa ponderada es 54,5% vs 50,1% muestral).
- En **modelamiento y evaluación** decidimos no ponderar por población para comparar todos los algoritmos bajo un protocolo estándar donde cada encuestado —y aproximadamente cada país (~1.000 encuestados)— contribuye en igualdad de condiciones al ajuste y al cálculo de métricas. De haber ponderado por población total en entrenamiento, Brasil y México habrían dominado más del 50% de la función de pérdida, degradando el aprendizaje en economías pequeñas. Lo declaramos explícitamente como decisión metodológica y limitación.

#### 10. ¿Por qué en Trinidad y Tobago o Brasil la Accuracy sube, pero la sensibilidad para detectar personas sin cuenta cae a ~10%?
- Es una consecuencia directa de usar un **umbral único de 0,5** cuando los países tienen tasas base muy distintas:
  - En Trinidad y Tobago (~81% tiene cuenta) o Brasil (~72%), el coeficiente positivo del país empuja la probabilidad predicha $P(\text{cuenta}=1)$ por encima de 0,5 para la inmensa mayoría de los habitantes.
  - Al predecir «con cuenta» casi siempre, el modelo acierta a la gran mayoría que efectivamente tiene cuenta —haciendo subir la **accuracy** (+14,3 pp en Trinidad y Tobago)—, pero **falla en detectar a la minoría sin cuenta** (sensibilidad cae a **9,5%** en TTO y **10,3%** en Brasil).
- **Solución:** El ordenamiento probabilístico del modelo (AUC) sí mejora; lo que falla es el punto de corte fijo `0,5`. En un despliegue real habría que **calibrar umbrales específicos por país** (por ejemplo, maximizando índice de Youden o fijando una sensibilidad mínima objetivo para excluidos).

#### 11. ¿Por qué el modelo con país todavía falla en el 31,8% de las personas sin cuenta? ¿Qué faltaría para mejorarlo?
- Porque nuestros 6 predictores solo capturan factores de **demanda individual** (edad, educación, ingreso relativo, empleo, celular, sexo) más un efecto promedio por país.
- La exclusión financiera también responde a **barreras de oferta y contexto local** no presentes en estas variables: costos y comisiones bancarias, distancia física a sucursales (zona rural vs urbana), informalidad laboral, falta de documentación, desconfianza en el sistema financiero o uso compartido de la cuenta de otro miembro del hogar.
- Además, si quisiéramos **generalizar a países nuevos** que no estuvieron en los 20 entrenados, habría que reemplazar las 19 dummies de país por **indicadores macroeconómicos e institucionales continuos** (PIB per cápita, densidad de sucursales/cajeros, penetración de internet, regulación de cuentas simplificadas o billeteras digitales) y actualizar la base a ediciones más recientes de Global Findex (2021/2024).

#### 12. ¿Por qué incluyeron Chile, Uruguay y Trinidad y Tobago si el filtro `regionwb` no los traía, y qué pasó con el 0,64% descartado?
- En *Global Findex 2017*, `regionwb` separa las economías de ingreso alto en la categoría `"High income"` en vez de `"Latin America & Caribbean (excluding high income)"`. Para tener cobertura **geográfica** completa de LAC disponible en la encuesta, auditamos los códigos ISO-3 e incluimos `CHL`, `URY` y `TTO`, sumando 20 economías (19.048 registros).
- Descartamos **121 filas (0,64%)** por valores faltantes o no respuestas documentadas (*no sabe / no responde*: códigos 4–5 en educación, 3–4 en teléfono móvil, más 18 edades ausentes). Un porcentaje tan bajo (<1%) hace preferible trabajar con casos completos verificados en vez de imputar; aunque señalamos con transparencia que la mayor proporción de descartes se concentró en República Dominicana (4,7%).
