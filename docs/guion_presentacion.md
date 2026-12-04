# Guion de Exposición y Banco de Preguntas — Presentación HTML (`docs/presentacion.html`)

**Proyecto:** Brechas de Inclusión Financiera en América Latina y el Caribe (Global Findex 2017)  
**Integrantes (Grupo 10):** Isaías Carte y Rodrigo Ramírez  
**Archivo asociado:** `docs/presentacion.html` (8 diapositivas expuestas + 1 de referencias)  
**Pauta:** INF-396, Proyecto final, parte 2. La presentación vale 70 pts, dura como máximo 15 min (10 min bastan), expone todo el grupo y la comunicación de cada integrante se evalúa por separado.

---

## Guía rápida para exponer

- **Reparto (alternado):**

  | Expositor | Láminas | Tiempo aprox. | Qué parte de la pauta cubre |
  |---|---|---|---|
  | **Expositor A · Rodrigo** | **1, 2, 5, 6** | ~5 min 15 s | Motivación, objetivos, datos, resultados (modelos sin país y con país) |
  | **Expositor B · Isaías** | **3, 4, 7, 8** | ~5 min 20 s | Datos (EDA), metodología, resultados (interpretación), conclusiones y limitaciones |

  - Si los nombres van al revés, basta con intercambiarlos en los **tres pases** marcados con 🔁.
- **Duración total:** ~1.550 palabras, unos **10–11 min** a ritmo normal, dentro del máximo de 15. No hace falta recortar. Si van atrasados, se pueden saltar las frases entre corchetes [ ].
- **Pases (🔁):** son tres, al final de las láminas 2, 4 y 6. Quien recibe el pase no repite el saludo: parte directo con su primera frase.
- **La pauta exige explicar cada figura y tabla al mostrarla.** Por eso el guion dice **«este gráfico muestra…»** cada vez que aparece una. No las salten.
- **Antes de empezar:** `presentacion.html` trae las imágenes incrustadas, así que se puede abrir directamente en el navegador (sirve descargar solo ese archivo). El texto en pantalla es breve a propósito: el detalle va en lo que se dice.
- **Controles:**
  - `F`: pantalla completa.
  - **`Av Pág` / `Re Pág`**: avanzar / retroceder. Es lo más seguro y es lo que envía un presentador inalámbrico.
  - ⚠️ **Trampa del foco:** después de hacer clic en una **pestaña** (láminas 5, 6 y 7), `→`/`←` **cambian de pestaña y no de lámina**, y la barra espaciadora no avanza. Usar **`Av Pág`** o hacer clic en una zona vacía antes de usar `→`.
  - Clic en un gráfico: vista ampliada (`Esc` para cerrar).
- **La lámina 9 (Referencias)** no se expone: queda de respaldo y en el PDF que se sube al Aula.
- `docs/presentacion_5_minutos.md` quedó **obsoleto**: la pauta da hasta 15 minutos y ese documento usa otra estructura de láminas.

---

## Guion paso a paso

### Diapositiva 1 · Portada, motivación y objetivos — **Expositor A (Rodrigo)** *(~70 s)*

**En pantalla:** título; motivación y objetivo general; 4 KPIs (`18.927`, `50,1%`, `0,698 → 0,755`, `11,1×`); objetivos específicos OE1–OE3 sobre el flujo de 5 etapas.  
**Cubre de la pauta:** (1) Motivación, contexto e importancia · (2) Objetivos.

> «Buenos días/tardes. Somos el Grupo 10, Isaías Carte y Rodrigo Ramírez.
>
> **¿Por qué importa este problema?** Tener una cuenta en una institución financiera formal permite ahorrar de forma segura, recibir pagos y acceder a crédito. Sin embargo, según el Banco Mundial, en América Latina y el Caribe **casi la mitad de los adultos no tiene una cuenta** (Demirgüç-Kunt et al., 2018).
>
> **Nuestro objetivo general** es predecir y explicar quién tiene cuenta usando atributos individuales, y medir cuánto aporta el país donde vive la persona. Lo dividimos en **tres objetivos específicos**, que ven abajo sobre el flujo del proyecto: **primero**, depurar los datos y describir las brechas; **segundo**, comparar una regresión logística con Random Forest usando seis predictores individuales; y **tercero**, medir qué cambia cuando agregamos el país.
>
> Los cuatro indicadores de arriba adelantan el resultado: trabajamos con **18.927 adultos de 20 economías**, la mitad con cuenta. Al agregar el país, la regresión logística sube su ROC-AUC de **0,698 a 0,755**, y aparecen diferencias de hasta **11 veces** entre países con el mismo perfil individual.»

---

### Diapositiva 2 · Datos y alcance geográfico — **Expositor A (Rodrigo)** *(~70 s)*

**En pantalla:** variable objetivo, cobertura, depuración, 6 chips de predictores, fuente, y gráfico de barras por país.  
**Cubre de la pauta:** (3) Datos · (4) Entradas y salida.

> «Los datos son los microdatos de **Global Findex 2017** del Banco Mundial: una encuesta a unos **155 mil adultos** de 144 economías. Nos quedamos con **20 economías de América Latina y el Caribe**: las 17 que el Banco Mundial etiqueta como LAC, más Chile, Uruguay y Trinidad y Tobago, que figuran aparte por ser de ingreso alto.
>
> Recodificamos las respuestas *no sabe* y *no responde* como faltantes y descartamos solo **121 registros, un 0,64%**.
>
> **La salida** que queremos predecir es `account_fin`: 1 si la persona tiene cuenta formal y 0 si no. **Las entradas** son los seis predictores de los recuadros: **edad, educación, quintil de ingreso dentro del país, tenencia de celular, participación laboral y sexo**.
>
> **Este gráfico** muestra el porcentaje de adultos con cuenta en cada economía, ponderado por población. Cada barra es un país y el eje horizontal es el porcentaje con cuenta. La diferencia es enorme: va desde **28% en Haití** hasta **81% en Trinidad y Tobago**, más de 50 puntos.
>
> 🔁 Antes de modelar, **Isaías** nos muestra qué brechas aparecen en los datos.»

---

### Diapositiva 3 · Análisis exploratorio (EDA) — **Expositor B (Isaías)** *(~60 s)*

**En pantalla:** dos gráficos de barras (educación y quintil de ingreso) y 4 tarjetas (móvil, fuerza laboral, edad, sexo).  
**Cubre de la pauta:** (3) Datos (gráficos) · primer hallazgo descriptivo.

> «Exploramos cómo cambia la tenencia de cuenta según cada variable, ponderando por población.
>
> **El gráfico de la izquierda** muestra el porcentaje con cuenta según nivel educativo: sube de **43,8%** en primaria o menos a **77,5%** en educación terciaria, unos **34 puntos**. **El de la derecha** muestra lo mismo por quintil de ingreso: crece en cada escalón, de **39%** en el quintil más pobre a **74%** en el más rico, unos **35 puntos**. Son las dos brechas más marcadas.
>
> En las tarjetas de abajo, tener **celular** suma **26,5 puntos** y estar en la **fuerza laboral**, **16**. Hay dos detalles importantes para los modelos. La **edad no es lineal**: la tenencia sube de **39%** entre los 15 y 24 años a **62%** entre los 25 y 34, y después **baja a cerca de 55%**, una U invertida. Y la brecha por **sexo** es pequeña, de **6 puntos**.»

---

### Diapositiva 4 · Metodología y validación — **Expositor B (Isaías)** *(~75 s)*

**En pantalla:** tres columnas (partición, modelos sin país, extensión con país), recuadro «Entradas → salida» y nota de métodos citados.  
**Cubre de la pauta:** (4) Metodología: modelos, entradas y salida · citar los métodos.

> «Para comparar los modelos de forma justa usamos el mismo protocolo para todos.
>
> **Primero**, una sola partición **estratificada 80/20**: **15.141 personas** para entrenar y **3.786** para probar. Todo el preprocesamiento se ajusta solo con el conjunto de entrenamiento, para evitar fuga de datos. Tomamos como clase positiva a las personas **sin cuenta**, porque en política pública interesa detectar a quienes están excluidos.
>
> **Segundo**, con los seis predictores comparamos cuatro modelos: un **baseline** que siempre predice «con cuenta», una **regresión logística** con regularización L2 (Hosmer et al., 2013) y dos **Random Forest** (Breiman, 2001). El primero usa los parámetros por defecto y el segundo está ajustado con validación cruzada de 5 folds.
>
> **Tercero**, extendimos la logística agregando **19 indicadoras de país**, con Argentina como referencia, y validamos con validación cruzada, **bootstrap pareado** de 2.000 remuestreos e **importancia por permutación**. Todo está implementado en scikit-learn.
>
> Como resume el recuadro de abajo: **la entrada** son los seis atributos, más el país en la extensión; **la salida** es la probabilidad de tener cuenta, que clasificamos con un umbral de 0,5.
>
> 🔁 **Rodrigo** les presenta los resultados.»

---

### Diapositiva 5 · Modelos sin país — **Expositor A (Rodrigo)** *(~85 s)*

**En pantalla:** tabla de métricas (accuracy, AUC, sensibilidad) de los 4 modelos y panel con 2 pestañas: *Curvas ROC* e *Importancia por permutación*.  
**Acción:** empezar en *Curvas ROC* → **clic en «Importancia por permutación»** donde lo indica el guion.  
**Cubre de la pauta:** (5) Resultados: métricas de todos los modelos y capacidad predictiva.

> «**Esta tabla** muestra el desempeño de los cuatro modelos en el conjunto de prueba, con accuracy, ROC-AUC y sensibilidad para detectar a las personas sin cuenta.
>
> El **baseline** acierta el **50%** pero no detecta a nadie sin cuenta, así que sirve solo como piso. El **Random Forest base** sobreajusta: árboles sin límite de profundidad memorizan el entrenamiento y quedan con un AUC de **0,645**, por debajo de la **logística**, que llega a **0,698**. Al limitar la profundidad, el **Random Forest ajustado** sube a **0,711** y es el mejor sin país.
>
> **El gráfico de las curvas ROC** muestra cuánto separa cada modelo a quienes tienen cuenta de quienes no; mientras más arriba a la izquierda, mejor. La logística y el Random Forest ajustado van casi juntos: la ventaja del bosque es real, porque el bootstrap la confirma, pero pequeña: **1,2 puntos**.
>
> En términos de capacidad, un AUC cercano a **0,70** es una **discriminación moderada**: con solo seis atributos individuales, ningún modelo predice muy bien.
>
> *(Clic en «Importancia por permutación»)*  
> **Este gráfico** muestra cuánto cae el AUC si desordenamos cada variable. Explica la pequeña ventaja del bosque: en ambos modelos pesan sobre todo **educación**, **edad** y **celular**, pero la **edad** pesa más en el Random Forest (**0,049 frente a 0,033**), porque el bosque sí captura la U invertida que vimos en el EDA.»

---

### Diapositiva 6 · Logística con país — **Expositor A (Rodrigo)** *(~85 s)*

**En pantalla:** tabla comparativa con especificidad y panel con 2 pestañas: *Curva ROC comparada* y *Matrices de confusión*.  
**Acción:** empezar en *Curva ROC comparada* → **clic en «Matrices de confusión»** donde lo indica el guion.  
**Cubre de la pauta:** (5) Resultados: **hallazgo 1** y métricas del modelo con país.

> «Aquí está nuestro **primer hallazgo principal**. ¿Qué pasa si, en vez de cambiar a un algoritmo más complejo, le damos a la misma logística el **país** donde vive la persona?
>
> **La tabla** compara la logística sin país, el mejor Random Forest y la logística con país. El ROC-AUC sube de **0,698 a 0,755**: **5,7 puntos**, unas **4,5 veces** lo que ganamos al pasar a Random Forest. También supera al Random Forest por **4,4 puntos**, y el bootstrap confirma ambas diferencias. La validación cruzada da **0,752**, casi lo mismo que en prueba, así que agregar 19 variables no produjo sobreajuste.
>
> **En la curva ROC** se ve: la curva verde, la logística con país, queda por encima de las otras en todo el rango.
>
> *(Clic en «Matrices de confusión»)*  
> **Estas matrices** cruzan la clase real, en las filas, con la predicha, en las columnas, para la logística sin y con país. Lo importante es la celda de arriba a la derecha: las personas sin cuenta que el modelo no detecta bajan de **712 a 601**, es decir, **111 personas excluidas más** detectadas. La sensibilidad sube de **62% a 68%** sin empeorar la especificidad, que sube de 66% a 69%.
>
> 🔁 **Isaías** explica por qué el país cambia tanto el modelo y cierra con las conclusiones.»

---

### Diapositiva 7 · Interpretabilidad y efecto país — **Expositor B (Isaías)** *(~85 s)*

**En pantalla:** izquierda, el cambio en Odds Ratios individuales; derecha, 2 pestañas: *Odds Ratios por país* y *Permutación con país*.  
**Acción:** explicar la izquierda → *Odds Ratios por país* → **clic en «Permutación con país»**.  
**Cubre de la pauta:** (5) Resultados: **hallazgo 2**, la capacidad de la logística para inferir.

> «La ventaja de la regresión logística es que podemos abrir el modelo y ver **qué cambia al controlar por país**. Este es nuestro **segundo hallazgo**.
>
> **El gráfico de la izquierda** muestra los Odds Ratios de cada atributo: el círculo azul es sin país y el rombo verde, con país; a la derecha de la línea roja, la variable aumenta la probabilidad de tener cuenta. Ningún efecto cambia de dirección. Pero el **quintil más rico se fortalece un 16%**, de **2,33 a 2,70**, porque los quintiles se miden *dentro* de cada país y, al mezclar países, ese efecto se diluía. En cambio, el **celular** baja un **10%** y el coeficiente de la **edad**, un **27%**: sin el país en el modelo, estas variables estaban reemplazando en parte al país.
>
> **El gráfico de la derecha** muestra el efecto del país a igualdad de perfil individual, comparado con Argentina, que vale 1. Una persona en **Trinidad y Tobago** tiene un OR de **3,88** y en **Nicaragua** de **0,35**: **11 veces** de diferencia solo por el país donde vive.
>
> *(Clic en «Permutación con país»)*  
> Y **en la importancia por permutación**, el **país** pasa a ser por lejos la variable más importante: desordenarlo hace caer el AUC en **0,103**, casi el triple que educación y más del triple que ingreso.»

---

### Diapositiva 8 · Conclusiones, limitaciones y equidad — **Expositor B (Isaías)** *(~100 s)*

**En pantalla:** tres recuadros (elección de modelo, limitaciones, riesgo de equidad) y gráfico del cambio en accuracy por economía.  
**Cubre de la pauta:** (6) Conclusiones y limitaciones · **hallazgo 3**.

> «Para cerrar, tres conclusiones.
>
> **Uno, qué modelo usar.** Si solo tenemos atributos individuales, el **Random Forest ajustado** predice un poco mejor (0,711), aunque la logística casi lo iguala y además se puede interpretar. Si conocemos el país, la **logística con país** es la mejor (0,755) y sigue siendo transparente.
>
> **Dos, limitaciones.** Incluso con país, el modelo **no detecta a un 32% de las personas sin cuenta**. Nuestras variables describen a la persona, pero no las barreras de la oferta: comisiones, distancia a una sucursal, informalidad o requisitos de documentos. Además, los datos son de **2017**, anteriores al auge de las billeteras digitales; los modelos se entrenaron sin pesos muestrales; los resultados **no son causales**, y el modelo no se puede aplicar a países que no estaban en el entrenamiento.
>
> **Tres, nuestro tercer hallazgo, sobre equidad: a quién podría perjudicar.** **Este gráfico** muestra cuánto cambia la accuracy en cada economía al agregar el país: mejora en **15 de 20**, hasta **14 puntos** en Trinidad y Tobago. Pero esa mejora esconde un problema. Con un umbral único de 0,5, en los países muy bancarizados el modelo predice «con cuenta» casi siempre, y solo detecta al **9,5%** de los excluidos en Trinidad y Tobago y al **10%** en Brasil. Justamente las personas que una política de inclusión quiere encontrar quedarían invisibles.
>
> Por eso, este modelo sirve para **diagnosticar brechas a nivel de población**, no para tomar decisiones automáticas sobre personas, y para usarlo habría que **ajustar el umbral en cada país**.
>
> Muchas gracias, quedamos atentos a sus preguntas.»

---

### Tarjeta de cifras por expositor (para estudiar)

| Expositor A · Rodrigo (1, 2, 5, 6) | Expositor B · Isaías (3, 4, 7, 8) |
|---|---|
| 18.927 adultos · 20 economías · 50,1 % con cuenta | Educación 43,8 → 77,5 % (+34) · Ingreso 39 → 74 % (+35) |
| ~155 mil encuestados · 17 LAC + CHL, URY, TTO | Celular +26,5 · Trabajo +16 · Sexo 6 · Edad: U invertida (39 → 62 → ~55 %) |
| 121 filas = 0,64 % descartado | 80/20 → 15.141 / 3.786 · clase positiva = sin cuenta |
| Haití 28 % → TTO 81 % | Baseline, logística L2, RF base, RF ajustado · 19 dummies (ref. ARG) |
| Baseline 0,50 · RF base 0,645 · Logística 0,698 · RF ajustado 0,711 | Bootstrap 2.000 · permutación 30 · CV de 5 folds |
| RF vs logística: +1,2 pp · edad en permutación 0,049 vs 0,033 | Quintil 5: OR 2,33 → 2,70 (+16 %) · celular −10 % · edad β −27 % |
| Con país: 0,698 → 0,755 (+5,7 pp, 4,5×) · vs RF +4,4 pp · CV 0,752 | TTO 3,88 · NIC 0,35 → 11× · país 0,103 en permutación |
| FN 712 → 601 (111 más) · sens. 62 → 68 % · espec. 66 → 69 % | Omite al 31,8 % · accuracy mejora en 15/20 (TTO +14,3) · sens. TTO 9,5 %, BRA 10,3 % |

### ⚠️ Frases que NO decir
- ❌ «Agregar el país sube el AUC **de 0,711 a 0,755**». 0,711 es el Random Forest; para la misma logística, el salto es **0,698 → 0,755**.
- ❌ «La edad **se estabiliza**». Baja después de los 45: es una U invertida.
- ❌ «Educación lidera» a secas en el RF: está empatada con edad (0,0495 vs 0,0489).
- ❌ En la lámina 7, ojo con la **edad**: en el gráfico su OR **por año** casi no cambia (1,02 → 1,01). El −27 % es del **coeficiente β**. Si preguntan, aclárenlo así.
- ❌ «Los OR **de país** tampoco cambian con `C=100`»: eso solo se probó para los individuales.

---

## Banco de Posibles Preguntas y Respuestas de Defensa

> **Quién responde:** cada pregunta la responde quien expuso ese tema.
> - **Rodrigo (A):** preguntas 5, 6, 7, 12.
> - **Isaías (B):** preguntas 1, 2, 3, 4, 8, 9, 10, 11.
> - Si el jurado pregunta a alguien en particular, responde esa persona: la comunicación se evalúa por separado.
>
> **Ojo con la figura ROC de la lámina 5:** su subtítulo dice «Clase positiva: con cuenta». El AUC es el mismo con cualquiera de las dos clases como positiva; la clase «sin cuenta» solo se usa para la sensibilidad.

### A. Preguntas sobre la Regresión Logística

#### 1. ¿Cómo realizaron exactamente la regresión logística?
**Respuesta estructurada (clara y técnica):**
- **Estructura sin fuga de datos:** Construimos una `Pipeline` de `scikit-learn` con un `ColumnTransformer` que se ajusta **solo sobre el 80% de entrenamiento** ($n=15.141$):
  1. **Variable continua (`age`):** aplicamos `StandardScaler(with_std=False)`, es decir, **centramos la edad en la media de entrenamiento (41,88 años) sin dividir por la desviación estándar**. ¿Por qué? Para que el intercepto represente a una persona de edad promedio y el coeficiente $\beta$ siga significando el cambio en log-odds por **+1 año adicional** de edad ($e^\beta = \text{OR}$ por año).
  2. **Variables categóricas (`female`, `educ`, `inc_q`, `emp_in`, `mobileowner`):** aplicamos `OneHotEncoder` con **`drop=reference_values`** (categorías base explícitas: Hombre, Primaria o menos, Quintil 1, Fuera de fuerza laboral y Sin teléfono). Eliminar una referencia por variable evita colinealidad perfecta y permite interpretar cada $e^\beta$ como un **Odds Ratio (OR)** respecto de esa categoría base.
  3. **Estimador:** `LogisticRegression(C=1.0, penalty="l2", solver="lbfgs", max_iter=2000, tol=1e-8, class_weight=None, random_state=42)`. Verificamos convergencia sin `ConvergenceWarning` (convergió bien por debajo de `max_iter`).
- **Extensión con país (Notebook 05):** Mantenemos exactamente la misma partición (`model_split_indices.csv`), el mismo preprocesamiento individual y los mismos hiperparámetros (`C=1.0`, `lbfgs`), y añadimos en el `ColumnTransformer` un bloque `OneHotEncoder` para `economycode` dejando **Argentina (`ARG`)** como referencia, lo que suma **19 variables indicadoras** (total: $1 + 9 + 19 = 29$ características transformadas).
- **Verificación de regularización:** Como la logística en `scikit-learn` usa regularización L2 por defecto (`C=1.0`), repetimos el ajuste con **`C=100`** (casi sin penalización) y comprobamos que los **Odds Ratios de las variables individuales** prácticamente no cambian (por ejemplo, Quintil 5 pasa de 2,702 a 2,720 y Teléfono de 2,166 a 2,167), confirmando que la penalización no distorsiona su interpretación.
  - *(Corrección: el notebook 05 solo compara los OR **individuales** con `C=100` (columna `or_con_pais_C100`). Los OR **de país** con `C=100` no se calcularon, así que no afirmar que «los de país tampoco cambian».)*

#### 2. ¿Por qué eligieron Argentina como país de referencia? ¿Cambia el modelo si eligen otro país?
- **Por qué Argentina:** Su tasa muestral de tenencia de cuenta (**52,7%**) está muy cerca del promedio regional (**50,1%**). Además tiene una muestra amplia ($n_{train}=817$) y es la primera en orden alfabético de los códigos ISO. Eso hace que los Odds Ratios sean intuitivos: economías con $\text{OR} > 1$ están sobre ese nivel de referencia y con $\text{OR} < 1$, por debajo.
  - *(Corrección: no decir que es «la más cercana». Ocupa el puesto 8 de 20 y su cercanía al promedio es uno de varios motivos.)*
- **¿Cambia el modelo?:** En una regresión sin penalización, cambiar la referencia no altera en nada las predicciones, las probabilidades, el AUC ni las razones entre dos países cualesquiera (por ejemplo, Trinidad y Tobago frente a Nicaragua sigue siendo $3{,}88 / 0{,}35 = 11{,}1\times$); solo cambia el intercepto y los coeficientes pasan a medirse contra otro país. Con L2 (`C=1`) la penalización depende levemente de qué categoría se omite, así que podría haber diferencias mínimas. **No probamos otra referencia**, pero el chequeo con `C=100` (casi sin penalización) muestra que la regularización apenas afecta los coeficientes.

#### 3. ¿Por qué no agregaron términos no lineales (como `age²`) o interacciones en la regresión logística si vieron que la edad no es lineal?
- Queríamos establecer una **línea base interpretable y parsimoniosa** con exactamente las mismas seis entradas crudas que el Random Forest, precisamente para poder medir cuánto se ganaba al pasar a un modelo no lineal (RF) versus cuánto se ganaba al incorporar información estructural faltante (país).
- Como extensión futura natural, incluir `age²` o tramos etarios (splines/bins) **podría reducir** la brecha de 1,2 pp frente al Random Forest, conservando la interpretabilidad. Es una hipótesis: **no lo probamos**, así que no afirmar que la cerraría por completo.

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
- Sin embargo, **sí ejecutamos un análisis de sensibilidad exploratorio** (registrado en `outputs/metrics/sensitivity_country_model_comparison.csv`) entrenando **Random Forest + país** sobre la misma partición: obtuvo **ROC-AUC = 0,747** y **Accuracy = 68,0%**, quedando **por debajo de la Regresión Logística + país** (**ROC-AUC = 0,755**, **Accuracy = 68,6%**).
- ⚠️ *(Dos riesgos si el jurado pregunta por esto:)*
  - **Ningún notebook del repositorio genera ese CSV.** Si piden ver el código, no hay de dónde mostrarlo. Lo ideal es agregar una celda al notebook 04 o 05 que lo reproduzca; si no alcanza, presentarlo honestamente como «corrida exploratoria fuera de los notebooks».
  - **En ese CSV, la logística con país tiene accuracy 0,6862 y especificidad 0,6907, mientras que el notebook 05 (y la presentación) dicen 0,6859 y 0,6902.** Son dos ejecuciones distintas. Citar siempre las del notebook 05 (**0,686**) y no dar el rango «68,59%–68,62%», que delata la inconsistencia.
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
- En **modelamiento y evaluación** decidimos no ponderar por población para comparar todos los algoritmos bajo un protocolo estándar donde cada encuestado contribuye en igualdad de condiciones al ajuste y al cálculo de métricas. La mayoría de los países aporta ~1.000 encuestados; Trinidad y Tobago es la excepción, con ~500. De haber ponderado por población adulta, **Brasil (35%) y México (20%)** habrían concentrado **más del 55%** del peso total, degradando el aprendizaje en economías pequeñas. Lo declaramos explícitamente como decisión metodológica y limitación.

#### 10. ¿Por qué en Trinidad y Tobago o Brasil la Accuracy sube, pero la sensibilidad para detectar personas sin cuenta cae a ~10%?
- Es una consecuencia directa de usar un **umbral único de 0,5** cuando los países tienen tasas base muy distintas:
  - En Trinidad y Tobago (~81% tiene cuenta) o Brasil (~71%), el coeficiente positivo del país empuja la probabilidad predicha $P(\text{cuenta}=1)$ por encima de 0,5 para la inmensa mayoría de los habitantes.
  - Al predecir «con cuenta» casi siempre, el modelo acierta a la gran mayoría que efectivamente tiene cuenta —haciendo subir la **accuracy** (+14,3 pp en Trinidad y Tobago)—, pero **falla en detectar a la minoría sin cuenta** (sensibilidad cae a **9,5%** en TTO y **10,3%** en Brasil).
- **Solución:** El ordenamiento probabilístico del modelo (AUC) sí mejora; lo que falla es el punto de corte fijo `0,5`. En un despliegue real habría que **calibrar umbrales específicos por país** (por ejemplo, maximizando índice de Youden o fijando una sensibilidad mínima objetivo para excluidos).

#### 11. ¿Por qué el modelo con país todavía falla en el 31,8% de las personas sin cuenta? ¿Qué faltaría para mejorarlo?
- Porque nuestros 6 predictores solo capturan factores de **demanda individual** (edad, educación, ingreso relativo, empleo, celular, sexo) más un efecto promedio por país.
- La exclusión financiera también responde a **barreras de oferta y contexto local** no presentes en estas variables: costos y comisiones bancarias, distancia física a sucursales (zona rural vs urbana), informalidad laboral, falta de documentación, desconfianza en el sistema financiero o uso compartido de la cuenta de otro miembro del hogar.
- Además, si quisiéramos **generalizar a países nuevos** que no estuvieron en los 20 entrenados, habría que reemplazar las 19 dummies de país por **indicadores macroeconómicos e institucionales continuos** (PIB per cápita, densidad de sucursales/cajeros, penetración de internet, regulación de cuentas simplificadas o billeteras digitales) y actualizar la base a ediciones más recientes de Global Findex (2021/2024).

#### 12. ¿Por qué incluyeron Chile, Uruguay y Trinidad y Tobago si el filtro `regionwb` no los traía, y qué pasó con el 0,64% descartado?
- En *Global Findex 2017*, `regionwb` separa las economías de ingreso alto en la categoría `"High income"` en vez de `"Latin America & Caribbean (excluding high income)"`. Para tener cobertura **geográfica** completa de LAC disponible en la encuesta, auditamos los códigos ISO-3 e incluimos `CHL`, `URY` y `TTO`, sumando 20 economías (19.048 registros).
- Descartamos **121 filas (0,64%)** por valores faltantes o no respuestas documentadas (*no sabe / no responde*: códigos 4–5 en educación, 3–4 en teléfono móvil, más 18 edades ausentes). Un porcentaje tan bajo (<1%) hace preferible trabajar con casos completos verificados en vez de imputar; aunque señalamos con transparencia que la mayor proporción de descartes se concentró en República Dominicana (4,7%).
