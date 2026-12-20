# Inferencia estadística

> Cómo se aprende de una muestra lo que no se ve de la población: distribuciones muestrales, máxima verosimilitud, suficiencia, Cramér-Rao, intervalos de confianza, el lema de Neyman-Pearson, la razón de verosimilitudes, pruebas no paramétricas y remuestreo, con las demostraciones completas.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-inferencia/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · De los datos a la muestra

Describir lo que se observó y entender la muestra como un vector aleatorio con su propia distribución.

### 01. Describir un conjunto de medidas

Gráficos y medidas numéricas para resumir datos antes de inferir nada.

- Población, unidad, variable y dato: el vocabulario de la estadística
- Histogramas, diagramas de tallo y hojas, de caja y la función de distribución empírica
- Medidas de posición: media, mediana, moda y cuantiles
- Medidas de dispersión: rango, varianza, desviación típica y rango intercuartílico
- Forma: asimetría, curtosis y el gráfico cuantil-cuantil
- Robustez: qué medida se rompe con un solo dato atípico
- Por qué describir no basta: la pregunta de la inferencia

**Laboratorios**

- Arrastra un punto de la muestra hacia la derecha y mira cómo se mueven la media, la mediana y la desviación típica
- El histograma que cambia: mueve el ancho de las clases sobre las mismas duraciones de baterías y mira cómo aparecen y desaparecen modas
- Predice antes de mirar: ¿la media de estas duraciones queda a la izquierda o a la derecha de la mediana? Elige, revela el diagrama de caja y comprueba tu respuesta con el coeficiente de asimetría
- El gráfico cuantil-cuantil que se dobla: cambia la población de la que salen las 40 duraciones (normal, exponencial, uniforme, t con 3 grados de libertad) y mira cómo los puntos se curvan en las colas
- Calculadora de cuartiles paso a paso: escribe tus datos y mira cómo se ordenan, dónde cae cada posición y por qué dos convenciones distintas dan cuartiles algo distintos

**Prácticas**

- Con `numpy` y `matplotlib`, o con `summary` y `boxplot` en R, describe una muestra simulada de 40 duraciones exponenciales y otra con un dato atípico añadido. Qué observar: que la mediana y el rango intercuartílico casi no cambian y la media y la varianza sí

**La idea clave:** Antes de inferir, mira los datos: la forma de la muestra decide qué método tiene sentido.

### 02. La muestra aleatoria y las distribuciones muestrales

Un estadístico es una variable aleatoria: su distribución dice cuánto se equivoca.

- La muestra aleatoria simple: variables independientes con la misma distribución
- Estadísticos y su distribución muestral
- Momentos poblacionales y momentos muestrales
- Media y varianza muestrales: esperanza y varianza, demostradas
- Muestreo en poblaciones normales: el teorema de Fisher (independencia de la media y la varianza muestrales)
- De ahí salen la χ² con n − 1 grados de libertad y la t de Student
- Muestras grandes: la media muestral se vuelve normal (el teorema central del límite, usado)

**Laboratorios**

- Saca diez mil muestras de tamaño n de una población exponencial y mira cómo el histograma de la media se vuelve normal al subir n
- Muestras normales: grafica cada par (media, varianza) y mira la nube sin correlación; repite con la exponencial y mira cómo aparece
- La t contra la normal: mueve n y mira cómo (X̄ − μ)/(S/√n) de muestras normales tiene colas más pesadas que la z, y cómo las dos curvas se juntan al crecer n
- El teorema de Fisher en R³: una muestra de tres datos es un punto; arrástralo y mira su proyección sobre la diagonal (la media) y el resto perpendicular (la varianza) como dos piezas que no se tocan

**Prácticas**

- Simula en NumPy 20 000 muestras normales de tamaño 8 y compara el histograma de (n − 1)S²/σ² con la densidad `scipy.stats.chi2(7)`. Qué observar: que coinciden, y que con datos exponenciales ya no

**La idea clave:** Todo estadístico tiene una distribución: conocerla es saber cuánto se puede confiar en él.

## Parte 2 · Estimar

Construir estimadores, compararlos y encontrar el mejor posible, con un número o con un intervalo.

### 03. Método de los momentos y máxima verosimilitud

Dos recetas para fabricar estimadores y por qué la verosimilitud se volvió la preferida.

- Estimador y estimación: una función de la muestra y su valor
- El método de los momentos: igualar lo muestral a lo poblacional
- La función de verosimilitud: los datos fijos, el parámetro variable
- El estimador de máxima verosimilitud: ecuación de verosimilitud y casos sin solución cerrada
- Invarianza del EMV ante reparametrizaciones
- Consistencia y normalidad asintótica del EMV, con la información de Fisher
- Cálculo numérico: Newton-Raphson y el método de *scoring*

**Laboratorios**

- La curva de verosimilitud de la vida media de las baterías: agrega datos uno a uno y mira cómo el máximo se afina
- Momentos frente a verosimilitud en una uniforme (0, θ): compara los histogramas de los dos estimadores con 5 000 muestras
- Newton-Raphson sobre la log-verosimilitud de la gamma: mira cada paso como la parábola tangente y su vértice, y elige un punto de partida que lo haga diverger
- Invarianza en vivo: estima la vida media, la tasa o la probabilidad de durar más de mil horas con la misma muestra y mira que los tres máximos describen el mismo modelo ajustado
- Predice el máximo: con cinco duraciones a la vista, marca dónde crees que está el EMV y compruébalo con la curva de verosimilitud

**Prácticas**

- Escribe la log-verosimilitud de una gamma y maximízala con `scipy.optimize.minimize`; compara con `scipy.stats.gamma.fit`. Qué observar: que los dos dan el mismo resultado y que el método de los momentos queda más lejos con muestras pequeñas

**La idea clave:** El estimador de máxima verosimilitud es el valor del parámetro que hace más probable lo que se observó.

### 04. Propiedades de los estimadores, suficiencia y familia exponencial

Sesgo, varianza y error cuadrático medio, y cómo resumir la muestra sin perder información.

- Insesgamiento, varianza y el error cuadrático medio
- Consistencia: el estimador que se acerca al parámetro con más datos
- Estadísticos suficientes: toda la información de la muestra en pocos números
- El teorema de factorización de Fisher-Neyman, demostrado en el caso discreto
- Suficiencia minimal
- La familia exponencial: definición, propiedades y su estadístico suficiente natural
- Completitud y la completitud en la familia exponencial

**Laboratorios**

- Sesgo contra varianza: mueve el divisor de la varianza muestral (n − 1, n, n + 1) y mira el error cuadrático medio de cada uno
- Dos muestras con la misma suma: mira que la verosimilitud de la Poisson es la misma curva para las dos
- Factorización paso a paso: elige normal, Poisson, gamma o uniforme y mira cómo la densidad conjunta se separa en un factor que depende del parámetro y otro que no
- Un contraejemplo de completitud: en la uniforme (θ, θ + 1) busca una función del suficiente con esperanza cero para todo θ y mira por qué la familia no es completa

**Prácticas**

- Con SymPy, factoriza la densidad conjunta de una muestra normal y de una gamma e identifica el estadístico suficiente. Qué observar: que en la familia exponencial el estadístico suficiente se lee directamente del exponente

**La idea clave:** Un estadístico suficiente guarda todo lo que la muestra dice del parámetro; lo demás es ruido.

### 05. Estimadores insesgados de varianza mínima y la cota de Cramér-Rao

Hasta dónde puede bajar la varianza de un estimador y cómo alcanzar ese límite.

- El teorema de Rao-Blackwell: condicionar a un suficiente nunca empeora
- El teorema de Lehmann-Scheffé: suficiente y completo da el insesgado óptimo
- La información de Fisher y sus dos expresiones
- La desigualdad de Cramér-Rao, con su demostración por Cauchy-Schwarz
- Eficiencia y cuándo se alcanza la cota (la familia exponencial)
- Eficiencia asintótica del EMV
- Cuando el insesgado óptimo es absurdo: los límites del criterio

**Laboratorios**

- Rao-Blackwell en acción: empieza con un estimador tosco de la probabilidad de cero fallas, condiciónalo a la suma y compara las dos nubes
- La cota de Cramér-Rao como piso: mueve n y mira la varianza de tres estimadores frente a la curva 1/(n I(θ))
- La demostración de Cramér-Rao paso a paso: la covarianza entre el estimador y el *score*, Cauchy-Schwarz y la cota, con cada igualdad resaltada al avanzar
- La uniforme (0, θ) rompe la cota: mueve n y mira cómo la varianza del estimador basado en el máximo baja como 1/n², por debajo de la supuesta cota, porque el soporte depende de θ
- El insesgado absurdo: con una sola observación Poisson, el único insesgado de e^(−2λ) es (−1)^X; mira sus valores negativos y compáralo con un estimador sesgado de menor error cuadrático

**Prácticas**

- Simula en NumPy muestras Poisson y estima e^(−λ) con el indicador de cero y con su versión Rao-Blackwell ((n − 1)/n)^(ΣX). Qué observar: los dos son insesgados y la varianza del segundo es mucho menor

**La idea clave:** Condicionar a un estadístico suficiente y completo convierte cualquier estimador insesgado en el mejor.

### 06. Estimación por intervalos

Un rango con una garantía de cobertura, construido con cantidades pivotales.

- Qué significa 95 %: una afirmación sobre el método, no sobre el intervalo
- El método de la cantidad pivotal
- El método estadístico: invertir la distribución del estimador
- Media y varianza de una normal, y diferencia de medias y razón de varianzas en dos normales
- Muestras grandes: intervalos basados en el EMV y su error estándar
- Proporciones y Poisson: Wald, Wilson y Clopper-Pearson
- Amplitud, nivel y tamaño de muestra: los factores que se cambian unos por otros

**Laboratorios**

- Cien intervalos de cien muestras: mira cuáles atrapan la duración media real y cambia el nivel de confianza
- Cobertura real de los intervalos de una proporción: mueve p y n y mira dónde el de Wald se queda corto y el de Wilson no
- Una cantidad pivotal a mano: elige la población (normal con σ conocida, normal con σ desconocida, exponencial) y mira cómo se despeja el parámetro de la desigualdad del pivote, paso a paso
- Predice el tamaño de muestra: ¿cuántas baterías más hacen falta para partir el margen de error a la mitad? Apuesta un número y mueve n hasta comprobarlo

**Prácticas**

- Con `scipy.stats` y `statsmodels.stats.proportion.proportion_confint`, calcula la cobertura simulada de los intervalos de Wald, Wilson y Clopper-Pearson para n = 30 y p de 0,01 a 0,5. Qué observar: dónde cae cada curva respecto del 95 % nominal

**La idea clave:** Un intervalo de confianza promete algo del procedimiento: el 95 % de las veces que se construye, contiene el parámetro.

## Parte 3 · Contrastar

Decidir entre dos hipótesis controlando la probabilidad de cada error, y encontrar la prueba más potente.

### 07. Contrastes de hipótesis y el lema de Neyman-Pearson

Errores de tipo I y II, potencia y la prueba más potente entre dos hipótesis simples.

- Hipótesis nula y alternativa, región crítica y los dos errores
- Nivel de significación, potencia y la función de potencia
- El valor p: qué dice y qué no dice
- El lema de Neyman-Pearson, demostrado
- Hipótesis compuestas: pruebas uniformemente más potentes
- Razón de verosimilitud monótona y la familia exponencial (Karlin-Rubin)
- La dualidad entre pruebas e intervalos de confianza

**Laboratorios**

- Dos campanas, H₀ y H₁: mueve el umbral de decisión y mira cómo α y β se cambian uno por otro
- La curva de potencia de la prueba sobre la vida media: mueve n y α y mira cómo se empina
- El juego del valor p: lee cinco frases sobre un resultado con p = 0,03, marca cuáles son ciertas y mira cómo una simulación confirma o desmiente cada una
- La región de Neyman-Pearson construida: ordena los resultados de una binomial por su razón de verosimilitudes y agrégalos a la región crítica uno a uno hasta gastar α
- Dualidad: arrastra el valor hipotético μ₀ por el eje y mira el tramo donde la prueba no rechaza; ese tramo es exactamente el intervalo de confianza

**Prácticas**

- Simula 10 000 veces una prueba z de nivel 5 % bajo H₀ y guarda los valores p. Qué observar: que su histograma es plano (uniforme) y que bajo H₁ se amontona cerca de cero

**La idea clave:** Entre dos hipótesis simples, la prueba más potente rechaza cuando la razón de verosimilitudes es grande.

### 08. La razón de verosimilitudes generalizada y los contrastes clásicos

Una receta general para hipótesis compuestas, y las pruebas sobre medias, varianzas y proporciones que salen de ella.

- La razón de verosimilitudes generalizada
- El teorema de Wilks: −2 log Λ es asintóticamente χ²
- Las pruebas de Wald y del *score*, y por qué coinciden a la larga
- Media y varianza de una normal: las pruebas t y χ²
- Dos poblaciones normales: diferencia de medias (con y sin varianzas iguales) y razón de varianzas con la F
- Proporciones y Poisson: pruebas exactas y aproximadas
- Tres o más medias: el análisis de la varianza de un factor como prueba F (el modelo está en Modelos lineales)

**Laboratorios**

- La distribución de −2 log Λ con 10, 30 y 200 datos frente a la χ²: mira cuándo ya se parecen
- La prueba t de dos muestras: mueve la diferencia de medias, las varianzas y los tamaños y mira el valor p y la potencia
- Wald, *score* y razón de verosimilitudes en un dibujo: sobre la curva de log-verosimilitud mira la distancia horizontal, la pendiente y la altura que usa cada prueba, y cómo se igualan al crecer n
- Un contraejemplo de Wilks: pon el valor nulo en la frontera del espacio de parámetros (una varianza igual a cero) y mira que −2 log Λ ya no sigue la χ² sino una mezcla
- La F de un factor paso a paso: escribe las duraciones de tres proveedores y mira las sumas de cuadrados entre y dentro, los grados de libertad y la F

**Prácticas**

- Compara en SciPy `ttest_ind` con `equal_var=True` y `False` en 5 000 simulaciones con varianzas distintas y tamaños desiguales. Qué observar: que la prueba de varianzas iguales rechaza H₀ verdadera mucho más del 5 % y la de Welch no

**La idea clave:** Comparar el mejor ajuste con y sin la restricción: si la restricción cuesta mucha verosimilitud, se rechaza.

### 09. Modelos multinomiales, tablas de contingencia y bondad de ajuste

La χ² de Pearson para decidir si los datos siguen un modelo o si dos variables son independientes.

- El modelo multinomial y su EMV
- El estadístico χ² de Pearson y su distribución asintótica
- Bondad de ajuste: con parámetros conocidos y con parámetros estimados
- Independencia y homogeneidad en tablas de contingencia
- La tabla 2 × 2: la prueba exacta de Fisher y la corrección de Yates
- Medidas de asociación: φ, V de Cramér y el cociente de ventajas

**Laboratorios**

- Fallas por día: ajusta una Poisson, mueve λ y mira cómo cada celda aporta a la χ²
- Una tabla turno × defecto que tú llenas: mira cuándo la independencia se rechaza y qué celdas lo causan
- Parámetros estimados: simula con semilla fija el ajuste de una Poisson con λ estimado y mira que la χ² tiene k − 1 − m grados de libertad y no k − 1
- Asociación contra significación: multiplica todos los conteos de la tabla por 10 y mira que la χ² crece mientras φ, la V de Cramér y el cociente de ventajas no se mueven
- La prueba exacta de Fisher construida: con márgenes fijos, recorre todas las tablas 2 × 2 posibles, mira su probabilidad hipergeométrica y suma las tan extremas como la observada

**Prácticas**

- Con `scipy.stats.chi2_contingency` y `scipy.stats.fisher_exact`, analiza la misma tabla 2 × 2 con totales de 20 y de 2000. Qué observar: que con pocos datos las dos pruebas difieren y con muchos coinciden

**La idea clave:** La χ² mide la distancia entre lo observado y lo esperado bajo el modelo, celda por celda.

## Parte 4 · Sin suponer la distribución

Inferencia que vale para cualquier población continua: estadísticos de orden, rangos, la función de distribución empírica y el remuestreo.

### 10. Estadísticos de orden y la función de distribución empírica

Ordenar la muestra da inferencia sobre cuantiles y pruebas de ajuste que no dependen del modelo.

- La distribución del k-ésimo estadístico de orden y la conjunta de dos
- Inferencia sobre cuantiles: estimadores puntuales e intervalos sin suponer la distribución
- Comportamiento asintótico de los cuantiles muestrales
- La función de distribución empírica y el teorema de Glivenko-Cantelli (enunciado)
- El proceso empírico y su límite, sin detalles técnicos
- La prueba de Kolmogorov-Smirnov para una y dos muestras
- Parámetros estimados: la corrección de Lilliefors

**Laboratorios**

- La escalera empírica: agrega datos y mira cómo se pega a la función de distribución real y cómo se encoge la banda de Kolmogorov-Smirnov
- El intervalo para la mediana con estadísticos de orden: mueve n y el nivel y mira qué datos quedan como extremos
- La densidad del k-ésimo estadístico de orden: mueve k y n y mira la beta que resulta, con el histograma de una simulación encima para comprobarla
- Predice la D de Kolmogorov-Smirnov: mira la escalera empírica, marca el punto donde crees que se aleja más de la curva teórica y compruébalo

**Prácticas**

- Aplica `scipy.stats.kstest` con media y varianza estimadas de los mismos datos y compara con `statsmodels.stats.diagnostic.lilliefors`. Qué observar: que la prueba de Kolmogorov-Smirnov ingenua casi nunca rechaza y la de Lilliefors sí detecta la falta de normalidad

**La idea clave:** La muestra ordenada es una estimación de toda la distribución, y su error se controla sin suponer el modelo.

### 11. Pruebas de rangos y de rachas

Reemplazar los datos por su posición: pruebas que valen para cualquier distribución continua.

- Por qué los rangos son libres de distribución bajo H₀
- Una muestra: la prueba de los signos y la de rangos con signo de Wilcoxon
- Dos muestras: Wilcoxon-Mann-Whitney para corrimientos y pruebas para cambios en la dispersión
- Estadísticos lineales de rangos y su distribución asintótica
- Varias muestras: Kruskal-Wallis
- Correlación por rangos: Spearman y Kendall, con y sin empates
- Rachas: la prueba de aleatoriedad y la de Wald-Wolfowitz para dos muestras

**Laboratorios**

- Mann-Whitney visual: dos filas de puntos que arrastras; mira cómo cambian los rangos, el estadístico U y el valor p
- La racha sospechosa: escribe una sucesión de baterías buenas y malas y mira si la prueba de rachas cree que es al azar
- Spearman contra Pearson: arrastra un punto atípico en la nube de duración contra temperatura y mira cuál de las dos correlaciones se rompe
- La distribución exacta de Wilcoxon construida: con n pequeño, enumera los 2ⁿ patrones de signos y mira cómo se arma el histograma de la suma de rangos

**Prácticas**

- Compara en simulación la potencia de la prueba t y de Mann-Whitney con datos normales y con datos de cola pesada (t con 2 grados de libertad). Qué observar: que con la normal la t gana por poco y con colas pesadas Mann-Whitney gana por mucho

**La idea clave:** Si solo se usa el orden de los datos, la distribución del estadístico no depende de la población.

### 12. Remuestreo: permutaciones y *bootstrap*

Cuando la fórmula no existe, la computadora fabrica la distribución muestral con la propia muestra.

- Las pruebas de aleatorización de Fisher: permutar las etiquetas
- El *bootstrap* de Efron: muestrear la muestra con reemplazo
- Error estándar y sesgo por *bootstrap*
- Intervalos *bootstrap*: percentil, básico y BCa
- Cuándo falla: el máximo de una uniforme y los datos dependientes
- Elegir entre la fórmula, el modelo asintótico y el remuestreo

**Laboratorios**

- El *bootstrap* paso a paso: remuestrea las 40 baterías, mira cada réplica de la mediana y cómo se arma su histograma
- Prueba de permutación: baraja las etiquetas de dos turnos mil veces y mira dónde cae la diferencia observada
- El *bootstrap* que falla: remuestrea el máximo de una uniforme y mira la réplica atascada en el mismo valor con probabilidad 1 − (1 − 1/n)ⁿ ≈ 63 %
- Percentil, básico y BCa lado a lado sobre las mismas duraciones: mueve la asimetría de la población y mira cómo se separan los tres intervalos

**Prácticas**

- Usa `scipy.stats.bootstrap` para el intervalo de la mediana y `scipy.stats.permutation_test` para la diferencia de medias de dos turnos; repite en R con el paquete *boot*. Qué observar: que los dos entornos dan intervalos parecidos y que el BCa se corre cuando la distribución es asimétrica

**La idea clave:** La muestra es la mejor imagen que se tiene de la población: remuestrearla imita sacar muestras nuevas.

---

# Describir un conjunto de medidas

*Una fábrica de baterías pone 40 celdas en un banco de vida acelerada y anota cuántas horas dura cada una. Antes de preguntar cuánto dura una batería de la producción, hay que mirar esos 40 números: dónde se amontonan, cuánto se separan, si tienen una cola larga, si alguno está fuera de lugar. Este capítulo arma el vocabulario de la estadística (población, unidad, variable, dato), los gráficos que muestran la forma de unos datos (histograma, tallo y hojas, diagrama de caja, función de distribución empírica, gráfico cuantil-cuantil) y las medidas que la resumen. Demuestra qué minimizan la media y la mediana, por qué dos programas dan cuartiles distintos con los mismos datos y por qué un solo dato atípico puede arruinar la media pero no la mediana.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/01-describir-datos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Antes de inferir hay un paso que ningún método se salta: mirar los datos. Un intervalo pensado para datos normales puede fallar con datos de cola larga, y un promedio puede describir mal a un conjunto con un error de registro. Se usan la función de distribución, la esperanza y los momentos de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), y el modelo exponencial de su [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html).

## Población, unidad, variable y dato: el vocabulario de la estadística

> **Imagínalo así.** Un catador no se toma el barril para saber si el vino está bueno: prueba una copa. La copa es la muestra, el barril la población y lo que anota en su libreta, los datos. La estadística pregunta qué tan bien representa la copa al barril.

**Observación 1.1** (La fábrica). El curso sigue a una fábrica ficticia de celdas de ion de litio, Celdas Ejemplo. Prueba sus baterías en un banco de **vida acelerada**, con ciclos más duros que los del uso normal, y anota las horas hasta que dejan de cumplir la especificación; mide la **autonomía** de una carga, inspecciona lotes y cuenta las fallas diarias de la línea. Los datos principales de este capítulo son las horas de vida de 40 baterías del banco:

```
179 1519 515 824 1173 1282 1542 22 1094 761 2027 3338 1647 538 201 659 333 1120 436 1261
3712 569 1058 67 1543 1440 971 2280 479 3131 1190 1120 701 1369 429 2247 3201 193 2837 246
```

**Definición 1.2** (población, unidad, variable y dato). La **población** (*population*) es el conjunto de todos los objetos sobre los que se quiere afirmar algo; cada objeto es una **unidad** (*unit*). Una **variable** (*variable*) es una característica que se mide en cada unidad, y un **dato** (*datum*) es el valor que toma en una unidad concreta. Una **muestra** (*sample*) es el subconjunto de unidades que de verdad se observan.

En la fábrica, la población es toda la producción de celdas de un tipo, la unidad es una celda, la variable es la vida en el banco y los 40 números son los datos de una muestra. Las variables son **cualitativas** (*categorical*), como el proveedor o el tipo de defecto, **ordinales** (*ordinal*) si sus categorías tienen orden, **cuantitativas discretas** (*discrete*), como las fallas de un día, o **continuas** (*continuous*), como las horas de vida, aunque se redondeen a la hora. Con el proveedor tiene sentido contar, no promediar; con las horas, todo lo de este capítulo.

**Definición 1.3** (muestra observada y datos ordenados). Los $n$ datos de una variable cuantitativa se escriben $x=(x_1,\dots,x_n)$ en el orden en que se obtuvieron. Ordenados de menor a mayor se escriben $x_{(1)}\le x_{(2)}\le\dots\le x_{(n)}$; $x_{(k)}$ es el **$k$-ésimo dato ordenado**. Un **estadístico** (*statistic*) es un número que se calcula con los datos, sin usar nada desconocido.

En las 40 baterías, $x_1=179$, $x_{(1)}=22$, $x_{(40)}=3712$ y $x_{(20)}=1094$. Aquí los datos son números fijos; el [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) los convierte en variables aleatorias $X_1,\dots,X_n$. Un número que describe a la población, como la vida media de toda la producción, es un **parámetro** (*parameter*): nadie lo ve, porque habría que destruir todas las celdas. La inferencia es el puente entre parámetros y estadísticos.

*Diagrama: **De la población a los datos, y de vuelta.** La población (toda la producción, con su vida media $\theta$ desconocida) da por muestreo 40 baterías; al medirlas salen 40 números. Con ellos se describe, que es este capítulo, o se infiere: se vuelve a la población con una afirmación sobre $\theta$ y su margen de error, que es el resto del curso.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-1))

## Histogramas, diagramas de tallo y hojas, de caja y la función de distribución empírica

**Definición 1.4** (histograma). Se parte la recta en **clases** (*bins*) $[a_j,a_{j+1})$ de ancho $h$ y se cuenta la **frecuencia** $n_j$ de datos en cada una. El **histograma** (*histogram*) de densidad dibuja sobre la clase $j$ un rectángulo de altura

$$
\hat f_j=\frac{n_j}{n\,h},\tag{1.1}
$$

de modo que el área de cada barra es la proporción $n_j/n$ de datos en la clase y el área total es 1.

Con clases de 500 horas, las 40 baterías dan las frecuencias 10, 8, 10, 4, 3, 1, 3 y 1: muchas duran poco y pocas duran mucho, la forma de la exponencial.

*Diagrama: **El histograma de las 40 baterías.** Clases de 500 horas entre 0 y 4000, con alturas en densidad, y encima la densidad exponencial con media 1231,35. Debajo, las marcas de la media (1231) y de la mediana (1107).* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-2))

El histograma depende del ancho y del origen de las clases: muy angostas dan picos de puro azar; muy anchas borran la forma. La regla de **Sturges** (1926) usa $\lceil1+\log_2n\rceil$ clases (7 aquí, de unas 527 horas); la de **Freedman-Diaconis** (1981), $h=2\,\mathrm{RIC}\,n^{-1/3}=606$ horas, con el rango intercuartílico que se define más abajo; la de **Scott** (1979), $h=3{,}49\,s\,n^{-1/3}=983$. Son puntos de partida, no leyes.

> **Laboratorio interactivo: El histograma que cambia: mueve el ancho de las clases sobre las mismas duraciones de baterías y mira cómo aparecen y desaparecen modas**
>
> Mueve el ancho de las clases entre 50 y 1500 horas y el corrimiento del origen. Las barras que son más altas que sus dos vecinas, las modas locales, se pintan de naranja, y la lectura las cuenta. Los botones ponen los anchos de Sturges, Freedman-Diaconis y Scott. Busca un ancho con cuatro modas y después mueve solo el origen: mira cuántas sobreviven.
>
> Las alturas están en densidad: cada barra mide (cuántas baterías)/(40 × ancho), y el área total es 1. Así el histograma se compara con una densidad aunque cambies el ancho.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-2

El **diagrama de tallo y hojas** (*stem-and-leaf plot*) de John Tukey (*Exploratory Data Analysis*, 1977) es un histograma acostado que conserva los números: cada dato se parte en un tallo (las cifras de adelante) y una hoja (la siguiente), y las hojas se escriben en orden a la derecha de su tallo.

*Diagrama: **Tallo y hojas de las 40 duraciones.** Ocho renglones: tallo 0 con hojas 0011223444 y 55567789, tallo 1 con 0011112234 y 5556, tallo 2 con 022 y 8, tallo 3 con 123 y 7. La columna de la derecha cuenta las hojas. La forma es la del histograma, pero se puede leer cada dato truncado a la centena.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-3))

El **diagrama de caja** (*box plot*), también de Tukey, va del primer al tercer cuartil (definidos en la sección siguiente), con una raya en la mediana. Los **bigotes** (*whiskers*) llegan hasta el dato más extremo que no pasa de las **cercas** (*fences*) $Q_1-1{,}5\,\mathrm{RIC}$ y $Q_3+1{,}5\,\mathrm{RIC}$, y los datos que pasan las cercas se dibujan sueltos como posibles **atípicos** (*outliers*).

**Ejemplo 1.5** (la caja de las 40 baterías). Con $Q_1=506$, mediana $1107$ y $Q_3=1542{,}25$, el rango intercuartílico es $1036{,}25$. Las cercas son $506-1554{,}375=-1048{,}375$ y $1542{,}25+1554{,}375=3096{,}625$. El bigote izquierdo llega al mínimo, 22; por arriba pasan la cerca 3131, 3201, 3338 y 3712, que se dibujan sueltos, y el bigote llega a 2837. No son errores: en una exponencial la cerca deja afuera casi el 5 % de los datos ([Ejercicio 1.6](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-ejr-cerca)); la regla de Tukey se pensó para datos casi normales, donde deja afuera el 0,7 %.

*Diagrama: **Anatomía de un diagrama de caja.** La caja de las 40 duraciones con sus cinco números (22, 506, 1107, 1542,25 y 2837 como extremo del bigote), la cerca superior 3096,6 punteada, los cuatro atípicos sueltos y la media como un rombo. Debajo, los 40 datos como puntos apilados, para ver qué resume cada parte de la caja.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-4))

**Definición 1.6** (función de distribución empírica). La **función de distribución empírica** (*empirical distribution function*) de los datos $x_1,\dots,x_n$ es

$$
\hat F_n(t)=\frac{\#\{i:\ x_i\le t\}}{n}=\frac1n\sum_{i=1}^n\mathbf 1\{x_i\le t\},\qquad t\in\mathbb R.\tag{1.2}
$$

**Proposición 1.7** (la empírica es una función de distribución). $\hat F_n$ es no decreciente, continua por la derecha, vale $0$ antes de $x_{(1)}$ y $1$ desde $x_{(n)}$, y en cada valor $v$ que aparece $k$ veces entre los datos salta $k/n$. Es la función de distribución de la **distribución empírica** $P_n$, la que pone masa $1/n$ en cada dato. Su media es $\bar x$ y su varianza es $\frac1n\sum(x_i-\bar x)^2$.

La idea: $\hat F_n$ promedia $n$ escalones $\mathbf 1\{x_i\le t\}$, cada uno la función de distribución de una masa en $x_i$.

**Demostración · [Proposición 1.7](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-fde-prop).** Cada sumando $\mathbf 1\{x_i\le t\}$ vale $0$ si $t<x_i$ y $1$ si $t\ge x_i$: es no decreciente, continuo por la derecha y salta 1 en $x_i$. El promedio conserva esas propiedades, y su salto en $v$ es la suma de los saltos de los sumandos con $x_i=v$ dividida entre $n$: $k/n$. Si $t<x_{(1)}$ todos los sumandos son $0$ y si $t\ge x_{(n)}$ todos son $1$. Una variable $Y$ con $P(Y=v)=k_v/n$ para cada valor $v$ que aparece $k_v$ veces cumple $P(Y\le t)=\sum_{v\le t}k_v/n=\hat F_n(t)$. Su esperanza es $\sum_v v\,k_v/n=\frac1n\sum_ix_i=\bar x$ y su varianza es $E(Y-\bar x)^2=\frac1n\sum_i(x_i-\bar x)^2$. $\blacksquare$

∎

*Diagrama: **La escalera empírica frente a la curva del modelo.** $\hat F_{40}$ de las baterías, con escalones de $1/40$ (doble en 1120, que aparece dos veces), y la función de distribución exponencial de media 1200 punteada. En $t=1000$ la escalera vale $0{,}45$ y la curva $0{,}565$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-5))

Si los datos son una muestra de $F$, el teorema de Glivenko-Cantelli dice que $\sup_t|\hat F_n(t)-F(t)|\to0$ casi seguramente; está demostrado en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/07-leyes-de-los-grandes-numeros.html) y el [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html) lo usa para la prueba de Kolmogorov-Smirnov.

## Medidas de posición: media, mediana, moda y cuantiles

> **Imagínalo así.** Pon las 40 baterías sobre una regla, cada una en la marca de sus horas: el punto donde la regla se equilibra sobre un dedo es la media, y el que deja 20 a cada lado es la mediana. Si una batería se va muy lejos, el equilibrio se corre mucho, por su brazo de palanca; la mitad no se entera.

**Definición 1.8** (media, mediana y moda). La **media** (*mean*) es $\bar x=\frac1n\sum_{i=1}^nx_i$. La **mediana** (*median*) es el dato central de los datos ordenados: $x_{((n+1)/2)}$ si $n$ es impar y $\tfrac12\bigl(x_{(n/2)}+x_{(n/2+1)}\bigr)$ si $n$ es par. La **moda** (*mode*) es el valor más frecuente; en datos continuos, la clase más alta de un histograma.

Para las 40 baterías, la suma es $49\,254$, $\bar x=1231{,}35$ horas y la mediana es $\tfrac12(1094+1120)=1107$: la cola derecha arrastra a la media. La moda tiene sentido con un conteo, como las fallas por día: en 60 días hubo 0 fallas en 8, una en 17, dos en 14, tres en 11, cuatro en 4, cinco en 4, seis en 1 y siete en 1; la moda es 1, la mediana 2 y la media 2,117. La media y la mediana son los mejores centros para dos formas de medir la distancia.

**Proposición 1.9** (qué minimizan la media y la mediana). Para todo número $c$,

1. $\displaystyle\sum_{i=1}^n(x_i-c)^2=\sum_{i=1}^n(x_i-\bar x)^2+n(\bar x-c)^2$, así que $c\mapsto\sum(x_i-c)^2$ tiene su único mínimo en $c=\bar x$;
2. $c\mapsto\sum_{i=1}^n|x_i-c|$ alcanza su mínimo en la mediana (y en todo punto entre $x_{(n/2)}$ y $x_{(n/2+1)}$ si $n$ es par).

La idea: sumar y restar $\bar x$ separa la primera suma en una parte fija y un cuadrado; la pendiente de la segunda es el número de datos a la izquierda menos el de la derecha.

**Demostración · [Proposición 1.9](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-minimos).** **1.** Escribe $x_i-c=(x_i-\bar x)+(\bar x-c)$ y eleva al cuadrado:

$$
\sum(x_i-c)^2=\sum(x_i-\bar x)^2+2(\bar x-c)\sum(x_i-\bar x)+n(\bar x-c)^2.
$$

El término del medio es cero, porque $\sum(x_i-\bar x)=\sum x_i-n\bar x=0$. Lo que queda es una constante más $n(\bar x-c)^2\ge0$, que solo vale cero en $c=\bar x$.

**2.** $g(c)=\sum|x_i-c|$ es continua y lineal a trozos, con quiebres en los datos. Fuera de ellos, $g'(c)=L(c)-D(c)$, donde $L(c)$ y $D(c)$ cuentan los datos a la izquierda y a la derecha de $c$, porque $|x_i-c|$ tiene derivada $+1$ si $x_i<c$ y $-1$ si $x_i>c$. Para $c<x_{(\lceil n/2\rceil)}$ hay más datos a la derecha que a la izquierda y $g$ baja; para $c>x_{(\lfloor n/2\rfloor+1)}$ hay más a la izquierda y $g$ sube. Si $n$ es impar, los dos índices coinciden con $(n+1)/2$ y el mínimo está en $x_{((n+1)/2)}$. Si $n$ es par, entre $x_{(n/2)}$ y $x_{(n/2+1)}$ hay $n/2$ datos a cada lado, $g'=0$, y $g$ es constante y mínima en todo ese tramo, que contiene la mediana. $\blacksquare$

∎

Un dato lejano pesa en $\sum(x_i-c)^2$ con su distancia al cuadrado y jala a la media; en $\sum|x_i-c|$ pesa solo con su signo. Los **cuantiles** (*quantiles*) generalizan la mediana: el cuantil $p$ deja, más o menos, una fracción $p$ de los datos a su izquierda. Los de $p=0{,}25$, $0{,}5$ y $0{,}75$ son los **cuartiles** (*quartiles*) $Q_1$, $Q_2$ y $Q_3$. El «más o menos» es el problema: con 40 datos, cualquier número entre $x_{(10)}=479$ y $x_{(11)}=515$ deja una cuarta parte a la izquierda, y cada convención elige uno.

**Definición 1.10** (cuantil muestral). El **cuantil empírico** de orden $p\in(0,1)$ es la inversa generalizada de $\hat F_n$,

$$
\hat Q(p)=\inf\{t:\ \hat F_n(t)\ge p\}=x_{(\lceil np\rceil)}.\tag{1.3}
$$

Las convenciones que interpolan eligen una **posición** $h(n,p)$, la cortan en su parte entera $k=\lfloor h\rfloor$ y su parte fraccionaria $f=h-k$, y toman

$$
\hat Q(p)=x_{(k)}+f\,\bigl(x_{(k+1)}-x_{(k)}\bigr).\tag{1.4}
$$

Con la numeración de Hyndman y Fan (1996): tipo 5 (Hazen), $h=np+\tfrac12$; tipo 6 (Weibull), $h=(n+1)p$; tipo 7, $h=(n-1)p+1$. Si $h<1$ o $h>n$ se toma $x_{(1)}$ o $x_{(n)}$.

La igualdad sale de que $\hat F_n(x_{(k)})\ge k/n$ y $\hat F_n(t)<k/n$ si $t<x_{(k)}$: el primer escalón que llega a $p$ es el del dato $\lceil np\rceil$. Es el tipo 1. Las interpoladas lo suavizan: el tipo 6 usa que $E\,F(X_{(k)})=k/(n+1)$, el tipo 5 pone cada dato en el centro de su escalón y el tipo 7 hace que el mínimo y el máximo sean los cuantiles $0$ y $1$.

**Ejemplo 1.11** (cuatro primeros cuartiles para los mismos datos). Con $n=40$ y $p=0{,}25$: el tipo 1 da $x_{(10)}=479$. El tipo 6 tiene $h=41\cdot0{,}25=10{,}25$ y da $479+0{,}25\cdot36=488$. El tipo 5, $h=10{,}5$, da $497$. El tipo 7, $h=39\cdot0{,}25+1=10{,}75$, da $479+0{,}75\cdot36=506$. Para $Q_3$, con $p=0{,}75$: $1542$, $1542{,}75$, $1542{,}5$ y $1542{,}25$. NumPy (`np.percentile`, que por omisión usa `method="linear"`), R (`quantile`, `type = 7`) y la función CUARTIL.INC de las hojas de cálculo usan el tipo 7; CUARTIL.EXC usa el tipo 6. En este curso, salvo que se diga otra cosa, los cuartiles son los del tipo 7: $Q_1=506$, $Q_3=1542{,}25$.

*Diagrama: **Dónde cae el primer cuartil según la convención.** Los datos ordenados $x_{(9)}=436$ a $x_{(12)}=538$ sobre una recta, y debajo cuatro marcas para $p=0{,}25$: tipo 1 en 479, tipo 6 en 488, tipo 5 en 497 y tipo 7 en 506, cada una con su posición $h$. Entre $x_{(10)}$ y $x_{(11)}$ hay 36 horas y cada convención toma una fracción distinta del salto.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-6))

> **Laboratorio interactivo: Calculadora de cuartiles paso a paso: escribe tus datos y mira cómo se ordenan, dónde cae cada posición y por qué dos convenciones distintas dan cuartiles algo distintos**
>
> Escribe tus datos (o usa los botones: diez baterías, las 40 o las 20 autonomías) y mueve $p$. El laboratorio los ordena, calcula la posición $h$ de los tipos 1, 5, 6 y 7, dice entre qué dos datos ordenados cae y con qué fracción interpola, y dibuja las cuatro marcas en un acercamiento a esa zona. Mira qué pasa con la diferencia entre convenciones al pasar de 10 a 40 datos, y busca un $p$ en que las cuatro coinciden.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-5

Con diez datos, el primer cuartil va de 431 a 576,5 según la convención. El [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html) estudia los cuantiles muestrales como estimadores. Una advertencia de notación: $\hat Q(p)$ deja $p$ a la **izquierda**; los cuantiles de la normal, la $t$ y la $\chi^2$ del curso dejan $\alpha$ a la **derecha** ($P(Z>z_\alpha)=\alpha$), convención que fija el [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html).

## Medidas de dispersión: rango, varianza, desviación típica y rango intercuartílico

Dos lotes con la misma vida media pueden ser muy distintos: uno con todas las baterías entre 1100 y 1300 horas y otro con la mitad muriendo antes de 300.

**Definición 1.12** (medidas de dispersión)

- **Rango** (*range*): $x_{(n)}-x_{(1)}$.
- **Varianza muestral** (*sample variance*): $s^2=\dfrac1{n-1}\displaystyle\sum_{i=1}^n(x_i-\bar x)^2$, y **desviación típica** (*standard deviation*) $s=\sqrt{s^2}$.
- **Rango intercuartílico** (*interquartile range*, RIC): $Q_3-Q_1$.
- **Desviación absoluta mediana** (*median absolute deviation*, MAD): la mediana de los $|x_i-\tilde x|$, donde $\tilde x$ es la mediana.
- **Coeficiente de variación** (*coefficient of variation*): $s/\bar x$, si $\bar x>0$.

¿Por qué $n-1$? La suma de cuadrados se mide alrededor de $\bar x$, el punto que la hace mínima ([Proposición 1.9](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-minimos)); alrededor de la media verdadera sería mayor. Dividir entre $n-1$ compensa esa diferencia en promedio: el [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) demuestra que $E(S^2)=\sigma^2$. La versión con $n$, la varianza de la distribución empírica, se escribe $\hat\sigma^2$ y reaparece en el [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html).

**Ejemplo 1.13** (la dispersión de las 40 baterías). El rango es $3712-22=3690$ horas. La varianza es $s^2=928\,160{,}49$ y la desviación típica $s=963{,}41$ horas; con $n$ en el denominador saldría $951{,}29$. El rango intercuartílico es $1036{,}25$, la MAD $554{,}5$ y el coeficiente de variación $963{,}41/1231{,}35=0{,}78$. En la exponencial el coeficiente de variación teórico es $1$; la muestra queda por debajo porque 40 datos rara vez incluyen la cola más lejana. La autonomía de las 20 baterías tiene media $11{,}645$ horas y $s=0{,}7068$: un coeficiente de $0{,}06$.

**Proposición 1.14** (cambio de unidades). Si $y_i=a+bx_i$ con $b\ne0$, entonces $\bar y=a+b\bar x$, $s_y=|b|\,s_x$, el rango, el RIC y la MAD se multiplican por $|b|$ y, si $b>0$, cada cuantil de cualquier tipo cumple $\hat Q_y(p)=a+b\,\hat Q_x(p)$.

**Demostración · [Proposición 1.14](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-lineal).** $\bar y=\frac1n\sum(a+bx_i)=a+b\bar x$, luego $y_i-\bar y=b(x_i-\bar x)$ y $s_y^2=b^2s_x^2$. Si $b>0$ la transformación conserva el orden, así que $y_{(k)}=a+bx_{(k)}$; la fórmula [(1.4)](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#eq:inf01-interp) es afín en los datos ordenados con la misma $h$, y da $\hat Q_y(p)=a+b\hat Q_x(p)$. El RIC y el rango son diferencias de cuantiles: se multiplican por $b$. Si $b<0$ el orden se invierte, $y_{(k)}=a+bx_{(n+1-k)}$, y las diferencias se multiplican por $|b|$. Para la MAD, $|y_i-\tilde y|=|b|\,|x_i-\tilde x|$. $\blacksquare$

∎

La desigualdad de Chebyshev de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) tiene una versión para los datos mismos, sin modelo.

**Proposición 1.15** (Chebyshev para datos). Para $k>0$, la proporción de datos con $|x_i-\bar x|\ge k\,s$ es a lo sumo $\dfrac{n-1}{n\,k^2}<\dfrac1{k^2}$.

**Demostración · [Proposición 1.15](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-chebyshev).** Sea $m$ el número de datos con $|x_i-\bar x|\ge ks$. Cada uno aporta al menos $k^2s^2$ a la suma de cuadrados, y los demás aportan algo no negativo: $(n-1)s^2=\sum(x_i-\bar x)^2\ge m\,k^2s^2$. Si $s>0$, se divide entre $n\,k^2s^2$ y queda $m/n\le(n-1)/(nk^2)$. Si $s=0$, todos los datos son iguales a $\bar x$ y $m=0$. $\blacksquare$

∎

Con las baterías y $k=2$, el intervalo $\bar x\pm2s$ es $(-695{,}5;\ 3158{,}2)$ y quedan afuera 3201, 3338 y 3712: el $7{,}5\,\%$, lejos de la cota $0{,}244$, que vale para cualquier conjunto de datos.

## Forma: asimetría, curtosis y el gráfico cuantil-cuantil

Para saber de qué lado está la cola larga, o si hay más datos lejanos que en una normal, se usan los momentos centrales de la distribución empírica, $m_r=\frac1n\sum(x_i-\bar x)^r$.

**Definición 1.16** (asimetría y curtosis muestrales). El **coeficiente de asimetría** (*skewness*) es $g_1=m_3/m_2^{3/2}$ y la **curtosis en exceso** (*excess kurtosis*) es $g_2=m_4/m_2^2-3$. Sus versiones ajustadas, que dan Excel y `scipy.stats` con `bias=False`, son

$$
G_1=\frac{\sqrt{n(n-1)}}{n-2}\,g_1,\qquad G_2=\frac{n-1}{(n-2)(n-3)}\bigl((n+1)g_2+6\bigr).\tag{1.5}
$$

Las dos son adimensionales. La normal tiene asimetría y curtosis en exceso $0$; la exponencial, $2$ y $6$. Con asimetría positiva la cola larga está a la derecha y, casi siempre, la media queda a la derecha de la mediana; el «casi» es serio, sobre todo con datos discretos.

**Ejemplo 1.17** (la forma de las 40 baterías). $g_1=1{,}0089$ y $G_1=1{,}0089\cdot\sqrt{1560}/38=1{,}0486$; $g_2=0{,}2417$ y $G_2=0{,}4413$. La asimetría es positiva, aunque menor que el $2$ de la exponencial, y la curtosis queda lejos de $6$: en muestras chicas estos coeficientes varían mucho y subestiman las colas largas. Las 20 autonomías tienen $G_1=0{,}034$, casi simétricas. Las 30 celdas del ensayo de ciclos (el porcentaje de capacidad que retienen tras 500 ciclos, en el laboratorio siguiente) tienen media $95{,}09$, mediana $96{,}35$ y $G_1=-2{,}23$: la cola larga está a la izquierda.

> **Laboratorio interactivo: Predice antes de mirar: ¿la media de estas duraciones queda a la izquierda o a la derecha de la mediana? Elige, revela el diagrama de caja y comprueba tu respuesta con el coeficiente de asimetría**
>
> El laboratorio muestra solo los puntos de un conjunto de datos de la fábrica (vida en el banco, autonomía, fallas por día o capacidad retenida tras 500 ciclos) con una frase sobre la variable. Apuesta de qué lado de la mediana queda la media y pulsa «Revelar»: aparecen la caja, la mediana, la media y el coeficiente de asimetría $G_1$, con la explicación. La lectura lleva la cuenta de tus aciertos.
>
> Primero mira los puntos y apuesta. La caja, la media y la mediana solo aparecen al pulsar «Revelar».
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-3

**Definición 1.18** (gráfico cuantil-cuantil). Dada una función de distribución de referencia $G$ continua y estrictamente creciente, el **gráfico cuantil-cuantil** (*Q-Q plot*) de los datos contra $G$ dibuja los $n$ puntos

$$
\Bigl(G^{-1}(p_i),\ x_{(i)}\Bigr),\qquad p_i=\frac{i-\frac12}{n},\quad i=1,\dots,n.\tag{1.6}
$$

**Proposición 1.19** (por qué el gráfico es una recta). Si los datos vienen de $F(x)=G\bigl((x-\mu)/\sigma\bigr)$, con $\sigma>0$, los cuantiles de $F$ son $F^{-1}(p)=\mu+\sigma\,G^{-1}(p)$. Por eso, si $x_{(i)}$ está cerca de $F^{-1}(p_i)$, los puntos quedan cerca de la recta de ordenada $\mu$ en el origen y pendiente $\sigma$.

**Demostración · [Proposición 1.19](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-qq-recta).** $F(\mu+\sigma G^{-1}(p))=G(G^{-1}(p))=p$, y como $F$ es estrictamente creciente ese es el único punto donde vale $p$. Que $x_{(i)}$ esté cerca de $F^{-1}(p_i)$ es lo que dice $\hat F_n\approx F$: en $x_{(i)}$ la empírica vale $i/n$, cerca de $p_i$. $\blacksquare$

∎

No hace falta conocer $\mu$ ni $\sigma$: basta mirar si los puntos forman una recta. Si se doblan, la forma dice cómo difieren las colas: una curva convexa indica asimetría a la derecha; una S con los extremos hacia afuera, colas más pesadas que las del modelo; hacia adentro, más livianas.

**Ejemplo 1.20** (las baterías contra la normal y contra la exponencial). Contra la normal, las 40 baterías dibujan una curva convexa, con correlación $0{,}949$. Contra la exponencial de media 1, con $G^{-1}(p)=-\log(1-p)$, siguen una recta con correlación $0{,}976$, pendiente $971$ y ordenada $269$: la cola de esta muestra es algo más corta que la del modelo.

*Diagrama: **Dos gráficos cuantil-cuantil de los mismos datos.** A la izquierda, las 40 duraciones ordenadas contra los cuantiles de la normal estándar: una curva convexa, $r=0{,}949$. A la derecha, contra los cuantiles de la exponencial de media 1: casi una recta, $r=0{,}976$. Cada panel con su recta de referencia punteada.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-7))

> **Laboratorio interactivo: El gráfico cuantil-cuantil que se dobla: cambia la población de la que salen las 40 duraciones (normal, exponencial, uniforme, t con 3 grados de libertad) y mira cómo los puntos se curvan en las colas**
>
> Elige la población y el tamaño de la muestra; con semilla 2026 se simula la muestra y se dibuja su gráfico cuantil-cuantil normal, con los datos estandarizados y la recta $y=x$. Los puntos de las colas que se apartan de la recta se pintan de naranja. La lectura da la correlación del gráfico, $G_1$ y $G_2$. La última opción usa las 40 baterías reales. Cambia la semilla con $n=20$ y con $n=400$: mira cuánto se mueven los extremos.
>
> Cada punto es (Φ⁻¹((i − ½)/n), z₍ᵢ₎), con z = (x − x̄)/s. Si la población es normal, los puntos siguen la recta. Mira sobre todo los extremos: ahí se ve la forma de las colas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-4

## Robustez: qué medida se rompe con un solo dato atípico

> **Imagínalo así.** En una reunión de diez personas el ingreso promedio es de 3000 dólares al mes. Entra una que gana 3 millones: el promedio pasa de 270 000 dólares y ya no describe a nadie; el mediano casi no se mueve. Una medida es **robusta** (*robust*) cuando un dato raro no puede llevársela a cualquier parte.

Con las 40 baterías más un dato de 15 000 horas (un error de registro o una celda excepcional):

| medida | 40 datos | 41 con el atípico |
|---|---|---|
| media | 1231,35 | 1567,17 |
| mediana | 1107 | 1120 |
| desviación típica | 963,41 | 2351,33 |
| rango intercuartílico | 1036,25 | 1028 |
| MAD | 554,5 | 582 |
| media recortada al 10 % | 1106,59 | 1167,94 |

La media sube 336 horas y la desviación típica se multiplica por 2,4; la mediana se mueve 13 horas. La **media recortada** (*trimmed mean*) al $\alpha$, que quita el $\alpha$ más bajo y el $\alpha$ más alto de los datos y promedia el resto, queda entre las dos.

**Definición 1.21** (punto de ruptura y curva de sensibilidad). El **punto de ruptura** (*breakdown point*) de un estadístico $T$ en los datos $x$ es la menor proporción $m/n$ de datos que, reemplazados por valores arbitrarios, pueden llevar a $T$ tan lejos como se quiera. La **curva de sensibilidad** (*sensitivity curve*, SC) de $T$ en $x_1,\dots,x_{n-1}$ es

$$
\mathrm{SC}(t)=n\bigl(T(x_1,\dots,x_{n-1},t)-T(x_1,\dots,x_{n-1})\bigr),
$$

el efecto de agregar un dato en $t$.

**Proposición 1.22** (la media se rompe con un dato; la mediana, con la mitad). El punto de ruptura de la media es $1/n$ y el de la mediana es $\lfloor (n+1)/2\rfloor/n$, que tiende a $1/2$. La curva de sensibilidad de la media es la recta $\mathrm{SC}(t)=t-\bar x_{n-1}$, no acotada; la de la mediana es acotada.

**Demostración · [Proposición 1.22](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-ruptura-prop).** **Media.** Reemplazar $x_j$ por $t$ cambia la media en $(t-x_j)/n$, sin límite: un dato basta. Y $T(x_1,\dots,x_{n-1},t)=\frac{(n-1)\bar x_{n-1}+t}{n}$, así que $\mathrm{SC}(t)=t-\bar x_{n-1}$.

**Mediana.** Sean $a$ y $b$ el menor y el mayor de los datos originales, y $y_{(1)}\le\dots\le y_{(n)}$ los datos después de reemplazar $m$ de ellos. Los $n-m$ originales que quedan son todos $\le b$, así que hay al menos $n-m$ valores $\le b$ y $y_{(n-m)}\le b$. A lo sumo $m$ valores (los nuevos) pueden ser menores que $a$, así que $y_{(m+1)}\ge a$. Si $n$ es impar, la mediana es $y_{((n+1)/2)}$ y queda en $[a,b]$ cuando $m+1\le\frac{n+1}2\le n-m$, es decir, cuando $m\le\frac{n-1}2$. Si $n$ es par, es el promedio de $y_{(n/2)}$ y $y_{(n/2+1)}$, y queda en $[a,b]$ cuando $m+1\le\frac n2$ y $\frac n2+1\le n-m$, es decir, cuando $m\le\frac n2-1$. En los dos casos la condición es $m<\lfloor(n+1)/2\rfloor$, y entonces la mediana no puede irse lejos. Con $m=\lfloor(n+1)/2\rfloor$ datos reemplazados por un valor $t$ muy grande, esos $m$ ocupan las posiciones $n-m+1,\dots,n$, y $n-m+1$ es $\frac{n+1}2$ si $n$ es impar y $\frac n2+1$ si es par: la mediana es $t$, o al menos la mitad de $t$ más algo acotado, y se va a infinito con $t$. Para la curva de sensibilidad, agregar un dato $t$ a $n-1\ge2$ datos es como tener un dato arbitrario entre $n$, y $1<\lfloor(n+1)/2\rfloor$: la mediana queda entre el menor y el mayor de los $n-1$ datos originales para todo $t$, y $|\mathrm{SC}(t)|\le n\,(x_{(n-1)}-x_{(1)})$. $\blacksquare$

∎

Con $n=40$, la mediana aguanta 19 datos absurdos; la media recortada al $\alpha$ aguanta cerca de una proporción $\alpha$ ([Ejercicio 1.7](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-ejr-ruptura)).

*Diagrama: **Curvas de sensibilidad con las baterías.** A 39 de las duraciones (sin la mayor) se les agrega un dato $t$ entre 0 y 15 000 horas. La media sube en línea recta de 1139 a 1514 sin detenerse; la media recortada al 10 % sube de 1024 a 1107 y se queda quieta; la mediana solo se mueve entre 1076 y 1107.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-8))

> **Laboratorio interactivo: Arrastra un punto de la muestra hacia la derecha y mira cómo se mueven la media, la mediana y la desviación típica**
>
> Las 40 duraciones están sobre un eje, con la franja de la media más o menos una desviación típica, la caja de los cuartiles, la media y la mediana. Arrastra el punto naranja (la batería que más duró, la que menos o una del centro) o usa el deslizador hasta 20 000 horas. La lectura da los cuatro resúmenes con su cambio respecto de los datos originales y comprueba que la media se mueve exactamente un cuarentavo de lo que mueves el punto.
>
> Arrastra el punto naranja con el ratón o con el dedo, o usa el deslizador. El eje se estira solo cuando el punto se va lejos.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-1

### Práctica (en la terminal): Describe 40 duraciones simuladas, con y sin un dato atípico

Vas a crear la carpeta de prácticas del curso, `inferencia`, con su entorno virtual, y a describir 40 duraciones exponenciales simuladas de media 1200 horas, con y sin un dato de 15 000 horas. Necesitas Python 3.10 o más reciente. Todas las prácticas usan esta carpeta; estos comandos la crean e instalan NumPy, SciPy, Matplotlib, SymPy y statsmodels.

```
# Windows
mkdir $HOME\inferencia
cd $HOME\inferencia
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib sympy statsmodels

# macOS y Linux
mkdir -p ~/inferencia
cd ~/inferencia
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib sympy statsmodels
```

1. Guarda este programa como `describir_baterias.py` dentro de `inferencia`.

```
"""Describe 40 duraciones exponenciales simuladas y repite con un dato atípico añadido.

Uso: python describir_baterias.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

rng = np.random.default_rng(2026)
vida = np.round(rng.exponential(scale=1200, size=40))   # media 1200 h: el banco de vida acelerada
con_atipico = np.append(vida, 15000)                    # una batería que duró 15 000 h (o un error de registro)

def describir(nombre, x):
    q1, mediana, q3 = np.percentile(x, [25, 50, 75])    # tipo 7, la convención por omisión de NumPy
    print(f"\n{nombre} (n = {len(x)})")
    print(f"  media {x.mean():9.2f}   mediana {mediana:8.1f}")
    print(f"  desviación típica {x.std(ddof=1):9.2f}   rango intercuartílico {q3 - q1:8.2f}")
    print(f"  mínimo {x.min():.0f}   Q1 {q1:.2f}   Q3 {q3:.2f}   máximo {x.max():.0f}")
    print(f"  asimetría {stats.skew(x, bias=False):6.3f}   curtosis en exceso {stats.kurtosis(x, bias=False):6.3f}")

describir("40 duraciones simuladas", vida)
describir("las mismas con un atípico de 15 000 h", con_atipico)
print("\nOtras convenciones para Q1 y Q3 de las 40:")
for metodo in ["inverted_cdf", "hazen", "weibull", "linear"]:
    print(f"  {metodo:13s}", np.percentile(vida, [25, 75], method=metodo))

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
ejes[0].hist(vida, bins=np.arange(0, 4001, 500), density=True, alpha=0.6, label="40 duraciones")
x = np.linspace(0, 4000, 300)
ejes[0].plot(x, stats.expon(scale=vida.mean()).pdf(x), lw=2, label="exponencial ajustada")
ejes[0].set_xlabel("horas")
ejes[0].legend()
ejes[1].boxplot([vida, con_atipico], orientation="horizontal")
ejes[1].set_yticks([1, 2], ["40 datos", "con atípico"])
ejes[1].set_xlabel("horas")
plt.tight_layout()
plt.savefig("describir_baterias.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python describir_baterias.py
```

3. Si prefieres R, guarda este guion como `describir_baterias.R` y córrelo con R instalado (`Rscript describir_baterias.R`) o pégalo en [webR](https://webr.r-wasm.org/latest/), que corre R en el navegador sin instalar nada. R no reproduce el generador de NumPy, así que el guion escribe los 40 datos.

```
# Describe las 40 duraciones de la fábrica y repite con un dato atípico añadido.
vida <- c(179, 1519, 515, 824, 1173, 1282, 1542, 22, 1094, 761, 2027, 3338, 1647, 538, 201,
          659, 333, 1120, 436, 1261, 3712, 569, 1058, 67, 1543, 1440, 971, 2280, 479, 3131,
          1190, 1120, 701, 1369, 429, 2247, 3201, 193, 2837, 246)
con_atipico <- c(vida, 15000)

summary(vida)                      # mínimo, cuartiles (tipo 7), media y máximo
summary(con_atipico)
c(sd(vida), IQR(vida))             # desviación típica (con n - 1) y rango intercuartílico
c(sd(con_atipico), IQR(con_atipico))
quantile(vida, c(0.25, 0.75), type = 6)   # la convención de Weibull
boxplot(list("40 datos" = vida, "con atípico" = con_atipico), horizontal = TRUE)
```

**Qué observar:** la muestra simulada con semilla 2026 es exactamente la de las 40 baterías de la fábrica: media $1231{,}35$, mediana $1107$, $s=963{,}41$, rango intercuartílico $1036{,}25$, asimetría $1{,}049$. Con el atípico, la media sube a $1567{,}17$ y la desviación típica a $2351{,}33$, mientras la mediana pasa a $1120$ y el rango intercuartílico a $1028$. La asimetría salta a $4{,}89$ y la curtosis en exceso de $0{,}44$ a $27{,}8$: un solo dato decide los momentos altos. Las cuatro convenciones dan $Q_1$ igual a 479, 497, 488 y 506. En R, `summary` redondea los cuartiles a cuatro cifras (506 y 1542), `sd` da 963,4109 y el tipo 6 da 488 y 1542,75.

*Diagrama: **¿Qué resumen usar?** Un diagrama de decisión que empieza por «mira el gráfico». Si la variable es cualitativa: frecuencias y moda. Si es cuantitativa y no hay atípicos ni cola larga: media y desviación típica. Si los hay, ¿es un error de medida? Si lo es, se corrige y se vuelve a empezar; si es real, mediana y rango intercuartílico (o una media recortada), y el atípico se informa aparte. En todos los casos, informar $n$ y mostrar el gráfico.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-9))

## Por qué describir no basta: la pregunta de la inferencia

A la fábrica no le interesan esas 40 baterías, que ya están destruidas: le interesa la producción. Si mañana se prueban otras 40, la media será otra.

*Diagrama: **Otras 40 baterías, otros números.** Seis muestras de 40 duraciones de la misma población exponencial de media 1200: la de la fábrica y cinco simuladas con semilla 2026 a continuación. Sus medias son 1231, 1434, 1633, 1439, 1252 y 1219, y sus medianas también cambian. La línea punteada marca $\theta=1200$, que ninguna muestra ve directamente.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-10))

Esa variación es el objeto del curso:

- **Estimar**: ¿cuánto vale la vida media $\theta$? ¿Es el promedio la mejor función de los datos? (caps. [3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) a [5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html)).
- **Acotar**: ¿entre qué valores está $\theta$, con una garantía? Con el modelo exponencial, la respuesta será un intervalo de 923,8 a 1723,6 horas con 95 % de confianza ([cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)).
- **Decidir**: el proveedor afirma que $\theta=1200$; ¿los datos lo contradicen? ([cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html) y [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html)).
- **Comprobar el modelo**: ¿es razonable la exponencial? ([cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html)). ¿Y sin suponer ningún modelo? ([cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html) y [cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html)).

Para contestar, cada $x_i$ se trata como el valor observado de una variable aleatoria $X_i$, y cada estadístico como una variable aleatoria con su distribución: es el paso del [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html). La forma de los datos sigue mandando: un intervalo con la $t$ de Student, que supone normalidad, daría para las baterías (923,2; 1539,5), y la asimetría que vimos avisa que no merece confianza.

> **En la práctica.** **Resumir antes de modelar, en cada herramienta.** En Python, `scipy.stats.describe` da el tamaño, el mínimo y el máximo, la media, la varianza con $n-1$, la asimetría y la curtosis (con `bias=True` por omisión: $g_1$ y $g_2$); `numpy.percentile` acepta los métodos de Hyndman y Fan con `method`, y `pandas.DataFrame.describe` imprime los cuartiles del tipo 7. En R son `summary`, `quantile(x, type = …)`, `boxplot` y `qqnorm`. Los tableros de producción muestran diagramas de caja por lote y por turno, y el control estadístico de procesos vigila una línea con medias y rangos de subgrupos ([Muestreo y control de calidad](https://aaramirez.github.io/mate-muestreo/temario.html)). En confiabilidad, el gráfico cuantil-cuantil contra la exponencial o la Weibull es el primer paso antes de ajustar un modelo de vida. Matplotlib, Seaborn y ggplot2 dibujan los bigotes con la regla de $1{,}5$ RIC de Tukey.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Con las fallas por día de los 60 días (0: 8 días, 1: 17, 2: 14, 3: 11, 4: 4, 5: 4, 6: 1, 7: 1), calcula la media, la mediana, la moda y los cuartiles del tipo 7. ¿Qué dice el orden de moda, mediana y media sobre la forma?

**Pista.** La suma es $0\cdot8+1\cdot17+2\cdot14+\dots=127$. Para los cuartiles, $h=59p+1$.

**Solución.** Media $127/60=2{,}117$; mediana: $x_{(30)}=x_{(31)}=2$; moda $1$. Para $Q_1$, $h=15{,}75$ y $x_{(15)}=x_{(16)}=1$, así que $Q_1=1$; para $Q_3$, $h=45{,}25$ y $x_{(45)}=x_{(46)}=3$, $Q_3=3$. Moda < mediana < media: asimetría a la derecha (el coeficiente ajustado es $0{,}87$).

**Ejercicio 1.2** ★☆☆. Las 20 autonomías ordenadas empiezan 10,06; 10,71; 11,06; 11,10; 11,19; 11,21… y terminan …11,93; 12,10; 12,10; 12,54; 12,82; 13,09. Calcula $Q_1$ y $Q_3$ con los tipos 6 y 7 y el rango intercuartílico de cada uno.

**Pista.** Con $n=20$: tipo 7, $h=19p+1$; tipo 6, $h=21p$. $x_{(15)}=11{,}93$ y $x_{(16)}=12{,}10$.

**Solución.** Tipo 7: $h=5{,}75$ da $11{,}19+0{,}75\cdot0{,}02=11{,}205$; $h=15{,}25$ da $11{,}93+0{,}25\cdot0{,}17=11{,}9725$; RIC $0{,}7675$. Tipo 6: $h=5{,}25$ da $11{,}195$; $h=15{,}75$ da $11{,}93+0{,}75\cdot0{,}17=12{,}0575$; RIC $0{,}8625$. Con 20 datos el tipo 6 abre más la caja.

**Ejercicio 1.3** ★★☆. Demuestra que el valor mínimo de $c\mapsto\sum(x_i-c)^2$ es $(n-1)s^2$ y deduce la fórmula de cálculo $\sum(x_i-\bar x)^2=\sum x_i^2-n\bar x^2$. Con las 40 baterías, $\sum x_i^2=96\,847\,172$: comprueba $s^2$.

**Pista.** Usa la identidad de [Proposición 1.9](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-minimos) con $c=\bar x$ y con $c=0$.

**Solución.** Con $c=\bar x$ sale el mínimo $(n-1)s^2$; con $c=0$, $\sum x_i^2=\sum(x_i-\bar x)^2+n\bar x^2$. Con los datos, $96\,847\,172-40\cdot1231{,}35^2=96\,847\,172-60\,648\,912{,}9=36\,198\,259{,}1$, y $s^2=36\,198\,259{,}1/39=928\,160{,}49$. La fórmula resta dos números grandes y casi iguales, y en coma flotante pierde precisión: los programas usan algoritmos estables, como el de Welford.

**Ejercicio 1.4** ★★☆. Sea $n$ impar. Demuestra, sin derivadas, que $\sum|x_i-c|\ge\sum|x_i-\tilde x|$ para todo $c$, emparejando el menor dato con el mayor, el segundo menor con el segundo mayor, etcétera.

**Pista.** Para un par $a\le b$, $|a-c|+|b-c|\ge b-a$, con igualdad si y solo si $c\in[a,b]$.

**Solución.** Con los pares $(x_{(i)},x_{(n+1-i)})$, $i\le(n-1)/2$, queda sola $\tilde x=x_{((n+1)/2)}$. Cada par aporta al menos $x_{(n+1-i)}-x_{(i)}$, con igualdad si $c$ está entre los dos, como $\tilde x$; el dato solo aporta $|\tilde x-c|\ge0$. Sumando, $\sum|x_i-c|\ge\sum_i(x_{(n+1-i)}-x_{(i)})=\sum|x_i-\tilde x|$.

**Ejercicio 1.5** ★★☆. Expresa la vida de las 40 baterías en días y como «horas que faltan para 4000», $y_i=4000-x_i$. ¿Qué pasa con la media, la desviación típica, el coeficiente de variación y $G_1$?

**Pista.** Usa [Proposición 1.14](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-lineal) y que $G_1$ depende de los datos a través de $(x_i-\bar x)/s$.

**Solución.** En días: media $51{,}31$, $s=40{,}14$; el coeficiente de variación y $G_1$ no cambian, porque $b>0$ se cancela. Con $y=4000-x$, $b=-1$: $\bar y=2768{,}65$, $s_y=963{,}41$ y $G_1=-1{,}0486$: la cola larga pasa a la izquierda.

**Ejercicio 1.6** ★★☆. Sea $X$ exponencial de media $\theta$. Calcula los cuartiles poblacionales, la cerca superior de Tukey $Q_3+1{,}5(Q_3-Q_1)$ y la probabilidad de pasarla. Compara con la normal, en la que la probabilidad de pasar alguna de las dos cercas es $0{,}0070$. ¿Cuántos atípicos se esperan en 40 baterías?

**Pista.** El cuantil $p$ de la exponencial es $-\theta\log(1-p)$.

**Solución.** $Q_1=\theta\log(4/3)$, $Q_3=\theta\log4$, RIC $=\theta\log3$; la cerca es $\theta(\log4+1{,}5\log3)=3{,}034\,\theta$, 3641 horas con $\theta=1200$, y $P(X>3{,}034\,\theta)=e^{-3{,}034}=0{,}048$, casi siete veces la normal. En 40 baterías se esperan $1{,}9$ «atípicos» que no son errores; la muestra tiene 4 sobre su cerca muestral, 3096,6.

**Ejercicio 1.7** ★★★. Sea $T_\alpha$ la media recortada que quita los $g=\lfloor\alpha n\rfloor$ datos más bajos y los $g$ más altos. Demuestra que su punto de ruptura es $(g+1)/n$. ¿Cuánto vale para $n=40$ y $\alpha=0{,}1$?

**Pista.** Con $m\le g$ datos reemplazados, los que quedan en el promedio están entre el menor y el mayor de los datos originales.

**Solución.** Sean $a$ y $b$ el menor y el mayor de los datos originales y $y_{(1)}\le\dots\le y_{(n)}$ los datos tras reemplazar $m\le g$. A lo sumo $m\le g$ valores son menores que $a$, así que $y_{(g+1)}\ge a$; y hay al menos $n-m\ge n-g$ valores $\le b$, así que $y_{(n-g)}\le b$. Los que se promedian son $y_{(g+1)},\dots,y_{(n-g)}$, todos en $[a,b]$, y $T_\alpha$ queda en $[a,b]$. Con $m=g+1$ datos llevados a $+\infty$, después de quitar los $g$ más altos queda uno de ellos en el promedio, que se va a infinito. Punto de ruptura $(g+1)/n$; para $n=40$, $\alpha=0{,}1$: $g=4$ y $5/40=0{,}125$.

**Ejercicio 1.8** ★★★. Demuestra que $\hat F_n(\hat Q(p))\ge p$ y que $\hat Q(p)\le t\iff p\le\hat F_n(t)$, con $\hat Q$ la inversa generalizada [(1.3)](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#eq:inf01-cuantil). Concluye que si $U$ es uniforme en $(0,1)$, la variable $\hat Q(U)$ tiene función de distribución $\hat F_n$: elegir al azar uno de los datos es lo mismo que aplicar $\hat Q$ a un uniforme.

**Pista.** $\hat F_n$ es continua por la derecha, así que el conjunto $\{t:\hat F_n(t)\ge p\}$ es una semirrecta cerrada $[\hat Q(p),\infty)$.

**Solución.** $A_p=\{t:\hat F_n(t)\ge p\}$ contiene a $x_{(n)}$, no contiene nada menor que $x_{(1)}$ y, por ser $\hat F_n$ no decreciente, es una semirrecta; por la continuidad por la derecha contiene a su ínfimo: $A_p=[\hat Q(p),\infty)$. Eso da las dos afirmaciones, y $P(\hat Q(U)\le t)=P(U\le\hat F_n(t))=\hat F_n(t)$. Es el método de la inversa de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) aplicado a la empírica, base del *bootstrap* del [cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html).

## Con la IA

### Prompt para la IA: ¿Qué resumen usarías?

```
Dame seis conjuntos chicos de datos de una fábrica: simétricos, con cola larga, uno con un error de registro y uno discreto. Para cada uno diré qué gráfico haría y qué medidas informaría. Después calcula los resúmenes y dime dónde mi elección se rompe con un atípico.
```

### Prompt para la IA: Revisa mi demostración sobre la mediana

```
Te paso mi demostración de que la mediana minimiza la suma de las distancias absolutas, o de su punto de ruptura. Revisa que distinga $n$ par e impar, los quiebres de la función y las posiciones de los valores. Señala el primer paso equivocado sin darme la demostración correcta.
```

## La idea clave

Los gráficos muestran la forma de una muestra; la media y la mediana son los centros que minimizan los cuadrados y los valores absolutos; la varianza y el rango intercuartílico miden la separación, y la asimetría y la curtosis, las colas. Los cuantiles dependen de una convención. Las medidas basadas en sumas se rompen con un solo dato; las basadas en el orden aguantan casi la mitad. Las 40 baterías tienen la cola larga de una exponencial, y eso descarta los métodos que suponen normalidad. **Antes de inferir, mira los datos: la forma de la muestra decide qué método tiene sentido.**

## Pruébate

### Pruébate

- **¿Por qué las alturas de un histograma de densidad se dividen entre $n\,h$?**
  Respuesta: Para que el área de cada barra sea la proporción de datos de la clase y el área total sea 1, como la de una densidad.
- **¿Qué minimiza la media y qué minimiza la mediana?**
  Respuesta: La media minimiza $\sum(x_i-c)^2$; la mediana, $\sum|x_i-c|$.
- **¿Por qué NumPy da $Q_1=506$ y CUARTIL.EXC da 488 con las mismas 40 baterías?**
  Respuesta: Porque usan convenciones distintas para la posición: $h=(n-1)p+1$ (tipo 7) y $h=(n+1)p$ (tipo 6).
- **¿Qué forma tiene el gráfico cuantil-cuantil normal de datos exponenciales?**
  Respuesta: Una curva convexa: los dos extremos quedan por encima de la recta.
- **¿Cuál es el punto de ruptura de la media y el de la mediana con $n=40$?**
  Respuesta: $1/40$ y $20/40$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un estimador de densidad por núcleo y cómo se elige su ancho de banda?
   Pista: busca «kernel density estimation bandwidth Silverman rule».
2. ¿De dónde sale el factor $n^{-1/3}$ en las reglas de Scott y de Freedman-Diaconis?
   Pista: busca «histogram bin width integrated mean squared error Scott 1979».
3. ¿Qué muestra el cuarteto de Anscombe sobre los resúmenes numéricos?
   Pista: busca «Anscombe quartet» y «Datasaurus dozen».
4. ¿Qué son los M-estimadores de Huber y cómo combinan la media y la mediana?
   Pista: busca «Huber M-estimator location robust statistics».
5. ¿Cómo se ajustan los bigotes del diagrama de caja para datos asimétricos?
   Pista: busca «adjusted boxplot medcouple Hubert Vandervieren».

## Para saber más

### Para saber más

- [e-Handbook of Statistical Methods: Exploratory Data Analysis](https://www.itl.nist.gov/div898/handbook/eda/eda.htm) · manual público con histogramas, diagramas de caja, gráficos de probabilidad y medidas de forma, en inglés
- [numpy.percentile](https://numpy.org/doc/stable/reference/generated/numpy.percentile.html) · documentación de los métodos de cuantiles de NumPy, con la referencia a Hyndman y Fan, en inglés
- [quantile en R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/quantile.html) · los nueve tipos de cuantiles de R con sus fórmulas, en inglés
- [Q–Q plot](https://en.wikipedia.org/wiki/Q%E2%80%93Q_plot) · el gráfico cuantil-cuantil, sus posiciones de graficación y cómo se lee, en inglés
- [Robust statistics](https://en.wikipedia.org/wiki/Robust_statistics) · punto de ruptura, función de influencia y estimadores robustos, en inglés
- [Box plot](https://en.wikipedia.org/wiki/Box_plot) · historia y variantes del diagrama de caja de Tukey, en inglés
- [webR](https://webr.r-wasm.org/latest/) · R en el navegador, sin instalar nada, para correr el guion de la práctica

---

# La muestra aleatoria y las distribuciones muestrales

*Las 40 baterías del banco de vida acelerada dieron una media de 1231 horas. Otras 40 habrían dado otro número, y otras 40, otro. Antes de usar ese 1231 para decir algo de la producción hay que saber cuánto se mueve de una muestra a otra. Este capítulo convierte la muestra en un vector aleatorio, define el **estadístico** y su **distribución muestral**, demuestra que la media muestral apunta al blanco con una varianza que baja como 1/n y que la varianza muestral con $n-1$ tampoco tiene sesgo, y demuestra el **teorema de Fisher**: en una población normal, la media y la varianza muestrales son independientes, y de ahí salen la χ² con n − 1 grados de libertad y la $t$ de Student. Para poblaciones que no son normales, el teorema central del límite da la aproximación. Aquí se fija también la convención de cuantiles superiores de todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html) las 40 duraciones eran números fijos: se ordenaron, se graficaron y se resumieron. Para inferir hay que cambiar de mirada. Esos 40 números son **un** resultado de un experimento que pudo dar otros, y cada resumen (la media, la mediana, la desviación) es un valor de una variable aleatoria. Este capítulo estudia esas variables. Usa los vectores aleatorios y sus momentos de [Probabilidad cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html), la normal multivariante del [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html) y las distribuciones $\chi^2$ y $t$ del [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html), sin volver a explicarlas.

## La muestra aleatoria simple: variables independientes con la misma distribución

> **Imagínalo así.** Un catador de vino no se bebe la barrica: saca una copa. Si revuelve bien antes de sacarla, la copa se parece a la barrica, y si saca otra copa, se parecerá a la primera sin ser idéntica. La estadística formaliza dos cosas de esa costumbre: que cada copa salga de la misma barrica bien revuelta (la misma distribución) y que sacar una no cambie lo que trae la siguiente (independencia).

**Observación 2.1** (La fábrica). Celdas Ejemplo, la fábrica de baterías de ion de litio que recorre el curso, prueba sus celdas en un banco de **vida acelerada** (horas hasta la falla, modelo exponencial de media $\theta$) y en un ciclo de **autonomía** (horas de una carga, modelo $N(\mu,\sigma^2)$ con nominal $\mu=12$ y $\sigma=0{,}9$). La exponencial se parametriza aquí por su **media** $\theta=1/\lambda$, no por la tasa. En este capítulo se usan las 40 vidas del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html) y las 20 autonomías `12.10 11.92 11.28 10.06 13.09 11.57 11.82 11.21 11.48 11.06 11.93 12.10 11.77 12.54 10.71 12.82 11.10 11.63 11.19 11.52`, con media $11{,}645$ y $s=0{,}7068$.

**Definición 2.2** (muestra aleatoria simple). Sea $F$ una función de distribución. Una **muestra aleatoria simple** (*random sample*) de tamaño $n$ de $F$ es un vector aleatorio $X=(X_1,\dots,X_n)$ cuyas componentes son independientes y tienen todas la distribución $F$. Se dice que $X_1,\dots,X_n$ son **i.i.d.** (*independent and identically distributed*) con distribución $F$. Un valor observado $x=(x_1,\dots,x_n)$ es la **muestra observada**.

Si $F$ tiene densidad (o función de masa) $f$, la independencia hace que la densidad conjunta sea el producto:

$$
f_X(x_1,\dots,x_n)=\prod_{i=1}^n f(x_i).\tag{2.1}
$$

Para las vidas exponenciales de media $\theta$, con $f(x)=\theta^{-1}e^{-x/\theta}$ para $x>0$,

$$
f_X(x)=\theta^{-n}\exp\Bigl(-\frac1\theta\sum_{i=1}^n x_i\Bigr),\qquad x_i>0.
$$

Fíjate en que la conjunta depende de los datos solo por su suma. Ese hecho reaparece en el [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) con nombre propio.

*Diagrama: **De la población al estadístico.** A la izquierda, la población con su distribución $F$ desconocida. De ella salen $n$ flechas a las variables $X_1,\dots,X_n$, todas con distribución $F$ e independientes, que forman el vector $X$. Una función $T$, el estadístico, lo convierte en un número; a la derecha, la distribución de ese número en muchas muestras, la distribución muestral. Debajo, la muestra observada $x$ da un solo valor $t=T(x)$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-1))

La palabra «población» tiene dos sentidos que conviene separar. Uno es concreto: todas las baterías fabricadas este mes. Otro es el modelo: la distribución $F$ de la que se suponen extraídas. Cuando la población concreta es finita y se sortean $n$ unidades **sin reposición**, las extracciones no son independientes (sacar una batería muy durable hace un poco menos probable sacar otra), y la teoría de este curso es una aproximación que funciona bien si $n$ es pequeño frente al tamaño de la población. El muestreo de poblaciones finitas, con su factor de corrección, es tema de [Muestreo y control de calidad](https://aaramirez.github.io/mate-muestreo/temario.html).

**Ejemplo 2.3** (tres maneras de no tener una muestra aleatoria simple). (1) Probar las 40 baterías de un solo lote, que comparten un defecto de soldadura: no son independientes de la producción. (2) Medir la autonomía de una misma batería 20 veces, que se degrada con cada carga: ni independientes ni con la misma distribución. (3) Probar solo las que llegan devueltas por clientes: tienen otra distribución que las de la línea. En los tres casos las fórmulas de este capítulo calculan algo, pero no lo que se quiere.

## Estadísticos y su distribución muestral

**Definición 2.4** (estadístico). Un **estadístico** (*statistic*) es una variable aleatoria $T=T(X_1,\dots,X_n)$ que se obtiene aplicando a la muestra una función medible $T:\mathbb R^n\to\mathbb R^k$ que **no depende de parámetros desconocidos**. Su distribución se llama **distribución muestral** (*sampling distribution*) de $T$.

$\bar X$, $S^2$, $X_{(1)}=\min X_i$, la mediana y $\sum X_i^2$ son estadísticos. $(\bar X-\mu)/\sigma$ no lo es si $\mu$ o $\sigma$ son desconocidos: no se puede calcular con los datos. Esa diferencia importa, porque los objetos que dependen de los datos **y** del parámetro, como $\sqrt n(\bar X-\mu)/S$, tienen otro papel, el de cantidades pivotales del [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html).

La distribución muestral responde a la pregunta del principio: si se repitiera el experimento muchas veces, ¿cómo se repartirían los valores de $T$? Con una sola muestra no se ve, pero se puede **calcular** a partir de $F$ y de $n$, o **simular**.

**Ejemplo 2.5** (la distribución muestral del mínimo). Sea $X_{(1)}$ la menor de $n$ vidas exponenciales de media $\theta$. Por la independencia,

$$
P(X_{(1)}>t)=\prod_{i=1}^nP(X_i>t)=e^{-nt/\theta},
$$

así que $X_{(1)}$ es exponencial de media $\theta/n$. Con $n=40$ y $\theta=1200$, la primera falla del banco llega en promedio a las 30 horas. En las 40 baterías llegó a las 22.

*Diagrama: **Tres muestras, tres medias, y la distribución de todas.** Arriba, tres muestras de 10 vidas simuladas de la exponencial de media 1200, cada una como una fila de puntos, con su media marcada por un triángulo: caen en lugares distintos. Abajo, el histograma de 10 000 medias de muestras de tamaño 10, centrado en 1200, con la densidad exacta de la media (una gamma) encima.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-2))

> **Laboratorio interactivo: Saca diez mil muestras de tamaño n de una población exponencial y mira cómo el histograma de la media se vuelve normal al subir n**
>
> Mueve $n$ de 1 a 100. Con semilla 2026 el laboratorio saca 10 000 muestras de $n$ vidas exponenciales de media 1200 horas y dibuja el histograma de sus medias, con la densidad exacta de $\bar X$ (una gamma) y la normal $N(1200;\,1200^2/n)$ encima. La lectura compara la media, la desviación y la asimetría de las medias simuladas con $\theta$, $\theta/\sqrt n$ y $2/\sqrt n$, y la cola $P(\bar X>\theta+1{,}645\,\theta/\sqrt n)$ simulada con la exacta y con el $0{,}05$ de la normal.
>
> Cada barra cuenta medias de n vidas simuladas. Con n = 1 el histograma es la exponencial; sube n y mira la forma, el centro y el ancho.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-lab-1

## Momentos poblacionales y momentos muestrales

Los resúmenes del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html) tienen una contraparte en la población. Se distinguen con letras: griegas para la población, que son números fijos, y latinas para la muestra, que son variables aleatorias.

**Definición 2.6** (momentos muestrales). Para una muestra $X_1,\dots,X_n$ y $k\ge1$, el **momento muestral de orden $k$** es $m_k'=\frac1n\sum_{i=1}^nX_i^k$ y el **momento muestral central de orden $k$** es $m_k=\frac1n\sum_{i=1}^n(X_i-\bar X)^k$. La **media muestral** es $\bar X=m_1'$; la **varianza muestral** es

$$
S^2=\frac1{n-1}\sum_{i=1}^n(X_i-\bar X)^2,\tag{2.2}
$$

y $\hat\sigma^2=m_2=\frac{n-1}nS^2$ es la varianza con divisor $n$. Sus contrapartes poblacionales son $\mu_k'=E(X^k)$ y $\mu_k=E(X-\mu)^k$, con $\mu=\mu_1'$ y $\sigma^2=\mu_2$.

Por la ley débil de los grandes números ([Probabilidad cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html)), si $E|X|^k<\infty$, entonces $m_k'\xrightarrow{P}\mu_k'$: cada momento muestral se acerca al poblacional. El [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) convierte ese hecho en un método para estimar parámetros.

**Ejemplo 2.7** (los momentos de las 40 baterías). Con las 40 vidas: $m_1'=\bar x=1231{,}35$, $m_2'=2\,421\,179{,}3$, $m_2=m_2'-\bar x^2=904\,956{,}5$ y $s^2=\frac{40}{39}m_2=928\,160{,}5$, es decir $s=963{,}41$. Si el modelo exponencial de media $\theta$ es correcto, $\mu=\sigma=\theta$, así que la media y la desviación deberían parecerse: $1231$ y $963$ no están lejos para 40 datos de una distribución tan dispersa. La asimetría muestral $g_1=m_3/m_2^{3/2}=1{,}01$ (o $1{,}05$ con el ajuste por sesgo del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html)) queda por debajo del $2$ de la exponencial: la asimetría muestral es un estadístico muy variable y con muestras chicas tiende a quedarse corta.

*Diagrama: **Lo poblacional frente a lo muestral.** Una tabla de dos columnas: media $\mu$ frente a $\bar X$, momento $\mu_k'$ frente a $m_k'$, varianza $\sigma^2$ frente a $S^2$ (con $n-1$) y $\hat\sigma^2$ (con $n$), momento central $\mu_k$ frente a $m_k$, asimetría $\gamma_1$ frente a $g_1$. En la última fila, la exponencial de media 1200 frente a las 40 baterías.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-3))

## Media y varianza muestrales: esperanza y varianza, demostradas

La primera pregunta sobre un estadístico es dónde está su centro y cuánto se dispersa. Para $\bar X$ y $S^2$ la respuesta vale para **cualquier** población con los momentos necesarios.

**Teorema 2.8** (esperanza y varianza de la media muestral). Si $X_1,\dots,X_n$ es una muestra aleatoria simple de una distribución con media $\mu$ y varianza $\sigma^2<\infty$, entonces

$$
E(\bar X)=\mu,\qquad \operatorname{Var}(\bar X)=\frac{\sigma^2}{n}.\tag{2.3}
$$

**Demostración · [Teorema 2.8](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-media).** Por la linealidad de la esperanza, $E(\bar X)=\frac1n\sum_{i=1}^nE(X_i)=\frac1n\,n\mu=\mu$. Para la varianza, $\operatorname{Var}\bigl(\sum X_i\bigr)=\sum_i\operatorname{Var}(X_i)+2\sum_{i<j}\operatorname{Cov}(X_i,X_j)$, y cada covarianza vale $0$ porque las variables son independientes con varianza finita. Queda $n\sigma^2$, y como $\operatorname{Var}(aY)=a^2\operatorname{Var}(Y)$, $\operatorname{Var}(\bar X)=n\sigma^2/n^2=\sigma^2/n$. $\blacksquare$

∎

La raíz $\sigma/\sqrt n$ se llama **error estándar** (*standard error*) de la media. Para las 40 baterías, con $s$ en lugar de $\sigma$, vale $963{,}41/\sqrt{40}=152{,}3$ horas. Para dividirlo por dos hacen falta cuatro veces más baterías.

Para $S^2$ conviene una identidad algebraica que se usa en todo el curso.

**Lema 2.9** (descomposición de la suma de cuadrados). Para números $x_1,\dots,x_n$ con media $\bar x$ y cualquier $c\in\mathbb R$,

$$
\sum_{i=1}^n(x_i-c)^2=\sum_{i=1}^n(x_i-\bar x)^2+n(\bar x-c)^2.\tag{2.4}
$$

En particular, $c=\bar x$ minimiza $\sum(x_i-c)^2$.

**Demostración · [Lema 2.9](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-descomp).** Escribe $x_i-c=(x_i-\bar x)+(\bar x-c)$ y eleva al cuadrado: $\sum(x_i-c)^2=\sum(x_i-\bar x)^2+2(\bar x-c)\sum(x_i-\bar x)+n(\bar x-c)^2$. El término del medio vale $0$ porque $\sum(x_i-\bar x)=n\bar x-n\bar x=0$. El último término es $\ge0$ y vale $0$ solo si $c=\bar x$. $\blacksquare$

∎

**Teorema 2.10** (la varianza muestral no tiene sesgo). Con las hipótesis del [Teorema 2.8](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-media), $E(S^2)=\sigma^2$ y $E(\hat\sigma^2)=\frac{n-1}n\sigma^2$.

La idea: con $c=\mu$, la identidad [(2.4)](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#eq:inf02-descomp) separa la suma alrededor de $\mu$, cuya esperanza se conoce, en la suma alrededor de $\bar X$ más un término cuya esperanza es una varianza de $\bar X$.

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-s2-insesgado).** Aplica [(2.4)](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#eq:inf02-descomp) a $X_1,\dots,X_n$ con $c=\mu$ y toma esperanzas:

$$
\sum_{i=1}^nE(X_i-\mu)^2=E\sum_{i=1}^n(X_i-\bar X)^2+n\,E(\bar X-\mu)^2.
$$

El lado izquierdo es $n\sigma^2$. Por el [Teorema 2.8](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-media), $E(\bar X-\mu)^2=\operatorname{Var}(\bar X)=\sigma^2/n$, así que el último término vale $\sigma^2$. Despejando, $E\sum(X_i-\bar X)^2=(n-1)\sigma^2$. Al dividir por $n-1$ sale $E(S^2)=\sigma^2$; al dividir por $n$, $E(\hat\sigma^2)=\frac{n-1}n\sigma^2$. $\blacksquare$

∎

Ese $n-1$ se llama **corrección de Bessel** (*Bessel's correction*). Su razón es geométrica y se ve en la sección siguiente: los $n$ residuos $X_i-\bar X$ suman cero, así que solo $n-1$ de ellos están libres. Que $S^2$ no tenga sesgo no la hace la mejor: el [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) muestra que, en la normal, dividir por $n+1$ da menor error cuadrático medio.

*Diagrama: **La demostración de $E(S^2)=\sigma^2$ en cuatro cajas.** La identidad $\sum(X_i-\mu)^2=\sum(X_i-\bar X)^2+n(\bar X-\mu)^2$; la esperanza de cada lado, $n\sigma^2=E\sum(X_i-\bar X)^2+\sigma^2$; el despeje; la conclusión $E(S^2)=\sigma^2$ y $E(\hat\sigma^2)=\frac{n-1}n\sigma^2$. Al costado, por qué $n-1$: $\bar X$ minimiza la suma de cuadrados y los residuos suman cero.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-4))

**Ejemplo 2.11** (la identidad con cuatro autonomías). Con $x=(11{,}2;\ 12{,}5;\ 11{,}9;\ 12{,}0)$: $\bar x=11{,}9$, $\sum(x_i-\bar x)^2=0{,}86$ y $s^2=0{,}2867$. Con $c=12$: $\sum(x_i-12)^2=0{,}90=0{,}86+4\cdot(11{,}9-12)^2$. Si se midiera la dispersión alrededor del nominal 12 en lugar de la media, la suma sería mayor, y por eso, si se conociera $\mu$, el estimador natural sería $\frac1n\sum(X_i-\mu)^2$, con divisor $n$.

## Muestreo en poblaciones normales: el teorema de Fisher (independencia de la media y la varianza muestrales)

Hasta aquí solo se usaron medias y varianzas. Para conocer la **distribución** de $\bar X$ y de $S^2$ hay que fijar la población, y la normal tiene una propiedad que ninguna otra tiene: la media y la varianza muestrales son independientes. La demostración es geométrica, y conviene ver primero la geometría.

> **Imagínalo así.** Piensa en la muestra como la posición de una mosca en una habitación. La diagonal es un hilo tendido desde el origen en la dirección $(1,1,\dots,1)$. Dónde está la sombra de la mosca sobre el hilo es la media; a qué distancia del hilo vuela es la desviación. Si la nube de moscas posibles es una bola perfectamente redonda, como la de la normal, girar la habitación alrededor del hilo no cambia nada, y saber dónde está la sombra no dice nada de la distancia al hilo.

Sea $\mathbf 1=(1,\dots,1)\in\mathbb R^n$. La proyección ortogonal de $x$ sobre la recta generada por $\mathbf 1$ es

$$
\frac{\langle x,\mathbf 1\rangle}{\langle\mathbf 1,\mathbf 1\rangle}\mathbf 1=\frac{\sum x_i}{n}\mathbf 1=\bar x\,\mathbf 1,
$$

y el residuo $x-\bar x\mathbf 1$ es perpendicular a $\mathbf 1$, porque sus coordenadas suman cero. Por Pitágoras, $\|x\|^2=n\bar x^2+\sum(x_i-\bar x)^2=n\bar x^2+(n-1)s^2$, que es [(2.4)](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#eq:inf02-descomp) con $c=0$. La media vive en una dirección; la varianza muestral, en las $n-1$ perpendiculares.

*Diagrama: **La muestra como vector en $\mathbb R^3$.** La muestra $x=(x_1,x_2,x_3)$ como un punto en perspectiva, la diagonal de los múltiplos de $\mathbf 1$, la proyección $\bar x\mathbf 1$ sobre ella y el residuo $x-\bar x\mathbf 1$ en el plano perpendicular, con un ángulo recto. Al costado, Pitágoras: $\|x\|^2=n\bar x^2+(n-1)s^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-5))

Para convertir esa geometría en una demostración hace falta una base ortonormal de $\mathbb R^n$ cuyo primer vector sea $\mathbf 1/\sqrt n$. Una concreta es la de Helmert.

**Definición 2.12** (matriz de Helmert). La **matriz de Helmert** de orden $n$ es la matriz $H$ de $n\times n$ cuya primera fila es $\frac1{\sqrt n}(1,\dots,1)$ y cuya fila $k$, para $k=2,\dots,n$, es

$$
h_k=\frac{1}{\sqrt{k(k-1)}}\bigl(\underbrace{1,\dots,1}_{k-1},\,-(k-1),\,0,\dots,0\bigr).
$$

Cada fila tiene norma 1: $\frac{(k-1)\cdot1+(k-1)^2}{k(k-1)}=1$. La fila $k\ge2$ es ortogonal a la primera porque sus coordenadas suman $0$, y dos filas $h_j$ y $h_k$ con $2\le j<k$ son ortogonales porque $h_j$ solo tiene coordenadas no nulas en las primeras $j\le k-1$ posiciones, donde $h_k$ es constante, y $h_j$ suma cero. Así $HH^\top=I$: $H$ es **ortogonal**. Para $n=3$,

$$
H=\begin{pmatrix}1/\sqrt3&1/\sqrt3&1/\sqrt3\\ 1/\sqrt2&-1/\sqrt2&0\\ 1/\sqrt6&1/\sqrt6&-2/\sqrt6\end{pmatrix}.
$$

Dos hechos de la normal multivariante, demostrados en [Probabilidad cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html): si $Z\sim N_n(0,I)$ y $A$ es una matriz de $n\times n$, entonces $AZ\sim N_n(0,AA^\top)$; y las componentes de un vector normal con matriz de covarianzas diagonal son independientes.

**Teorema 2.13** (teorema de Fisher). Sea $X_1,\dots,X_n$, con $n\ge2$, una muestra aleatoria simple de $N(\mu,\sigma^2)$. Entonces:

1. $\bar X\sim N(\mu,\sigma^2/n)$;
2. $\bar X$ y $S^2$ son independientes;
3. $\dfrac{(n-1)S^2}{\sigma^2}\sim\chi^2_{n-1}$.

La idea: estandarizar, rotar con Helmert y leer la media en la primera coordenada y la varianza muestral en las otras $n-1$; la rotación conserva la normal estándar, cuyas coordenadas son independientes.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-fisher).** **Paso 1: estandarizar.** Sea $Z_i=(X_i-\mu)/\sigma$. Las $Z_i$ son independientes $N(0,1)$, así que $Z=(Z_1,\dots,Z_n)\sim N_n(0,I)$. Además $\bar Z=(\bar X-\mu)/\sigma$ y $Z_i-\bar Z=(X_i-\bar X)/\sigma$, de modo que

$$
\sum_{i=1}^n(Z_i-\bar Z)^2=\frac{(n-1)S^2}{\sigma^2}.
$$

**Paso 2: rotar.** Sea $Y=HZ$ con $H$ la matriz de Helmert. Por el primer hecho citado, $Y\sim N_n(0,HH^\top)=N_n(0,I)$, y por el segundo, $Y_1,\dots,Y_n$ son independientes con distribución $N(0,1)$.

**Paso 3: la primera coordenada.** $Y_1=\langle h_1,Z\rangle=\frac1{\sqrt n}\sum Z_i=\sqrt n\,\bar Z=\sqrt n(\bar X-\mu)/\sigma$.

**Paso 4: las otras.** Como $H$ es ortogonal, $\sum_{i=1}^nY_i^2=Y^\top Y=Z^\top H^\top HZ=\sum_{i=1}^nZ_i^2$. Por [(2.4)](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#eq:inf02-descomp) con $c=0$, $\sum Z_i^2=\sum(Z_i-\bar Z)^2+n\bar Z^2=\sum(Z_i-\bar Z)^2+Y_1^2$. Restando $Y_1^2$ de los dos lados,

$$
\sum_{i=2}^nY_i^2=\sum_{i=1}^n(Z_i-\bar Z)^2=\frac{(n-1)S^2}{\sigma^2}.\tag{2.5}
$$

**Paso 5: concluir.** (1) $\bar X=\mu+\sigma Y_1/\sqrt n$ con $Y_1\sim N(0,1)$, así que $\bar X\sim N(\mu,\sigma^2/n)$. (2) $\bar X$ es función de $Y_1$ y $S^2$ es función de $(Y_2,\dots,Y_n)$ por [(2.5)](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#eq:inf02-resto); como $Y_1$ es independiente de $(Y_2,\dots,Y_n)$, las funciones medibles de cada uno también lo son. (3) Por [(2.5)](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#eq:inf02-resto), $(n-1)S^2/\sigma^2$ es la suma de los cuadrados de $n-1$ normales estándar independientes, que por definición tiene distribución $\chi^2_{n-1}$ ([Probabilidad cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html)). $\blacksquare$

∎

La misma demostración, escrita con proyecciones en lugar de una base concreta, es un caso del teorema de Cochran: $\sum Z_i^2=Z^\top P Z+Z^\top(I-P)Z$ con $P=\frac1n\mathbf 1\mathbf 1^\top$ la proyección sobre la diagonal, dos formas cuadráticas idempotentes de rangos $1$ y $n-1$ que suman la identidad ([Probabilidad cap. 16](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html)). Helmert solo elige una base en la que eso se ve coordenada por coordenada.

*Diagrama: **La demostración del teorema de Fisher.** Estandarizar: $Z\sim N_n(0,I)$. Rotar con Helmert: $Y=HZ\sim N_n(0,I)$, coordenadas independientes. Separar $Y_1=\sqrt n(\bar X-\mu)/\sigma$ de $Y_2^2+\dots+Y_n^2=(n-1)S^2/\sigma^2$. Tres salidas: independencia de $\bar X$ y $S^2$, la $\chi^2_{n-1}$ y la $t_{n-1}$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-6))

**Corolario 2.14** (varianza de S² en la normal). En una muestra de $N(\mu,\sigma^2)$, $E(S^2)=\sigma^2$ y $\operatorname{Var}(S^2)=\dfrac{2\sigma^4}{n-1}$.

**Demostración · [Corolario 2.14](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-var-s2).** Si $V\sim\chi^2_k$, $E(V)=k$ y $\operatorname{Var}(V)=2k$ (cada $Z_i^2$ tiene media $1$ y varianza $E Z^4-1=3-1=2$). Con $V=(n-1)S^2/\sigma^2$ y $k=n-1$: $E(S^2)=\frac{\sigma^2}{n-1}(n-1)=\sigma^2$ y $\operatorname{Var}(S^2)=\frac{\sigma^4}{(n-1)^2}\,2(n-1)=\frac{2\sigma^4}{n-1}$. $\blacksquare$

∎

Fuera de la normal, la varianza de $S^2$ depende de la curtosis: $\operatorname{Var}(S^2)=\frac1n\bigl(\mu_4-\frac{n-3}{n-1}\sigma^4\bigr)$, y la covarianza entre la media y la varianza muestrales es $\operatorname{Cov}(\bar X,S^2)=\mu_3/n$ (ejercicio). En la exponencial, con $\mu_3=2\theta^3$ y $\mu_4=9\theta^4$, la correlación entre $\bar X$ y $S^2$ vale $2/\sqrt{9-(n-3)/(n-1)}$, que no se anula al crecer $n$: tiende a $2/\sqrt8\approx0{,}707$.

El recíproco también es cierto, y es notable: si en una muestra aleatoria simple con $n\ge2$ la media y la varianza muestrales son independientes, la población es normal. Lo demostraron R. C. Geary (1936) y, con hipótesis mínimas, Eugene Lukacs (1942). La independencia de $\bar X$ y $S^2$ es, entonces, la huella digital de la normal.

> **Laboratorio interactivo: Muestras normales: grafica cada par (media, varianza) y mira la nube sin correlación; repite con la exponencial y mira cómo aparece**
>
> Elige la población (autonomía normal $N(12;\,0{,}81)$ o vida exponencial de media 1200) y el tamaño $n$. Con semilla 2026 el laboratorio saca 2000 muestras y dibuja cada una como el punto $(\bar X,S^2)$, con la recta de mínimos cuadrados. La lectura da la correlación simulada frente a la teórica ($0$ en la normal, $2/\sqrt{9-(n-3)/(n-1)}$ en la exponencial) y el $S^2$ promedio de las muestras con la media más baja y con la más alta.
>
> Cada punto es una muestra de tamaño n: su media va al eje horizontal y su varianza S² al vertical. Las líneas punteadas marcan μ y σ². Con la exponencial, S² está en millones de h².
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-lab-2

## De ahí salen la χ² con n − 1 grados de libertad y la t de Student

El teorema de Fisher da la distribución de $S^2$; falta la pieza que más se usa, el cociente que reemplaza $\sigma$ por $S$.

**Corolario 2.15** (la t de Student). En una muestra aleatoria simple de $N(\mu,\sigma^2)$ con $n\ge2$,

$$
T=\frac{\bar X-\mu}{S/\sqrt n}\sim t_{n-1}.\tag{2.6}
$$

**Demostración · [Corolario 2.15](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-t).** Escribe

$$
T=\frac{\sqrt n(\bar X-\mu)/\sigma}{\sqrt{\dfrac{(n-1)S^2/\sigma^2}{n-1}}}=\frac{Y_1}{\sqrt{V/(n-1)}},
$$

con $Y_1\sim N(0,1)$ y $V\sim\chi^2_{n-1}$ independientes, por el [Teorema 2.13](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-fisher). Ese cociente es, por definición, una $t$ con $n-1$ grados de libertad ([Probabilidad cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html)). Fíjate en que $\sigma$ se canceló: la distribución de $T$ no depende de ningún parámetro desconocido. $\blacksquare$

∎

William Sealy Gosset, químico de la cervecería Guinness en Dublín, publicó en 1908 la distribución de ese cociente bajo el seudónimo «Student», con experimentos de muestras chicas (la cervecería no permitía firmar). Su argumento sobre la independencia de $\bar X$ y $S^2$ era incompleto; Ronald Fisher dio la demostración geométrica en 1915 y en 1925 le puso a la distribución la forma $\sqrt n(\bar X-\mu)/S$ que se usa hoy (Gosset dividía por la desviación con $n$).

Con $\sigma$ conocida, $\sqrt n(\bar X-\mu)/\sigma\sim N(0,1)$. Con $\sigma$ desconocida, cambiarla por $S$ agrega una fuente de azar: a veces $S$ sale chica y el cociente se dispara. Por eso la $t$ tiene colas más pesadas que la normal, y por eso se le acerca cuando $n$ crece y $S$ se acerca a $\sigma$.

*Diagrama: **La $t$ contra la normal.** Las densidades de $t_2$, $t_5$ y $t_{19}$ con la normal estándar encima, de $-5$ a $5$: la $t$ es más baja en el centro y más alta en las colas, y se acerca a la normal con los grados de libertad. Al costado, $P(|T|>1{,}96)$: $0{,}189$ con 2 grados, $0{,}107$ con 5, $0{,}065$ con 19 y $0{,}050$ en la normal.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-7))

> **Laboratorio interactivo: La t contra la normal: mueve n y mira cómo (X̄ − μ)/(S/√n) de muestras normales tiene colas más pesadas que la z, y cómo las dos curvas se juntan al crecer n**
>
> Mueve $n$ de 2 a 40. Con semilla 2026 se sacan 20 000 muestras de autonomías $N(12;\,0{,}81)$ y se calcula $T=\sqrt n(\bar X-12)/S$ en cada una. El histograma sale con la densidad $t_{n-1}$ y la normal estándar encima, y las zonas $|T|>1{,}96$ en verde. La lectura compara $P(|T|>1{,}96)$ simulada con la exacta de la $t$ y con el $0{,}05$ de la normal, y da el cuantil $t_{n-1;0{,}025}$. Activa la escala logarítmica para mirar las colas.
>
> Cada valor usa la S de su propia muestra en lugar de σ = 0,9. Con n chico, S a veces sale muy chica y el cociente se dispara: de ahí las colas gruesas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-lab-3

Para usar estas distribuciones hacen falta sus cuantiles, y aquí el curso fija una convención, la misma en todos los capítulos.

**Definición 2.16** (cuantiles superiores). Para $0<\alpha<1$, el **cuantil superior** (*upper quantile* o *upper critical value*) de orden $\alpha$ de una distribución continua es el valor que deja probabilidad $\alpha$ **a su derecha**. Se escriben

$$
P(Z>z_\alpha)=\alpha,\quad P(T_k>t_{k;\alpha})=\alpha,\quad P(V_k>\chi^2_{k;\alpha})=\alpha,\quad P(W>F_{m,n;\alpha})=\alpha,
$$

con $Z\sim N(0,1)$, $T_k\sim t_k$, $V_k\sim\chi^2_k$ y $W\sim F_{m,n}$.

Así $z_{0{,}025}=1{,}960$, $z_{0{,}05}=1{,}645$, $t_{19;0{,}025}=2{,}093$, $t_{7;0{,}025}=2{,}365$, $\chi^2_{19;0{,}025}=32{,}852$ y $\chi^2_{19;0{,}975}=8{,}907$. Como la normal y la $t$ son simétricas, $z_{1-\alpha}=-z_\alpha$ y $t_{k;1-\alpha}=-t_{k;\alpha}$, y $P(|T_k|\le t_{k;\alpha/2})=1-\alpha$. La $\chi^2$ no es simétrica: los dos extremos que dejan $2{,}5\,\%$ a cada lado son $\chi^2_{k;0{,}975}$ (el chico) y $\chi^2_{k;0{,}025}$ (el grande), y no son simétricos respecto de nada.

**Observación 2.17** (cuidado con el software). La convención del curso **no** es la de las funciones de cuantiles del software. `scipy.stats.norm.ppf(q)` y `qnorm(q)` en R dan el cuantil **inferior**, el que deja $q$ a su izquierda; el superior $z_\alpha$ es `norm.ppf(1 - alpha)`, o directamente `scipy.stats.norm.isf(alpha)` (*inverse survival function*), y en R `qnorm(alpha, lower.tail = FALSE)`. Muchos libros usan $z_{1-\alpha/2}$ para el mismo $1{,}96$ que aquí es $z_{\alpha/2}$: al leer una fórmula ajena, mira de qué lado cuenta el área.

*Diagrama: **La convención de cuantiles superiores.** A la izquierda, la normal estándar con el área $0{,}025$ sombreada a la derecha de $z_{0{,}025}=1{,}96$ y otra igual a la izquierda de $-1{,}96$. A la derecha, la $\chi^2_{19}$ con $2{,}5\,\%$ a la derecha de $\chi^2_{19;0{,}025}=32{,}852$ y $2{,}5\,\%$ a la izquierda de $\chi^2_{19;0{,}975}=8{,}907$, que no son simétricos.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-8))

**Ejemplo 2.18** (la autonomía de las 20 baterías). Si la autonomía es $N(12;\,0{,}81)$ como dice el nominal, el [Corolario 2.15](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-t) dice que $T=\sqrt{20}(\bar X-12)/S$ es $t_{19}$, y cae entre $\pm t_{19;0{,}025}=\pm2{,}093$ con probabilidad $0{,}95$. Con los datos, $T=\sqrt{20}\,(11{,}645-12)/0{,}7068=-2{,}246$: queda fuera. O el lote tuvo mala suerte (pasa una vez de cada veinte) o la media no es 12. Del otro lado, $(n-1)S^2/\sigma^2=19\cdot0{,}4995/0{,}81=11{,}72$, que con la $\chi^2_{19}$ es un valor corriente: $P(\chi^2_{19}\le11{,}72)=0{,}103$, dentro de $(8{,}907;\ 32{,}852)$. La dispersión es compatible con el nominal y la media no tanto. Los capítulos [6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html) y [8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) convierten estas cuentas en intervalos y en pruebas.

Para cerrar la parte normal, vuelve a la geometría que sostiene la $\chi^2$ y la $t$ y mírala en tres dimensiones.

> **Laboratorio interactivo: El teorema de Fisher en R³: una muestra de tres datos es un punto; arrástralo y mira su proyección sobre la diagonal (la media) y el resto perpendicular (la varianza) como dos piezas que no se tocan**
>
> Arrastra el punto $x=(x_1,x_2,x_3)$ o muévelo con los deslizadores, y gira la vista con el dedo o con «Girar la vista». El laboratorio dibuja la diagonal, la proyección $\bar x\mathbf 1$ y el residuo $x-\bar x\mathbf 1$ en el plano perpendicular, y la lectura comprueba que el residuo suma cero y que $\|x\|^2=3\bar x^2+2s^2$. Activa la nube de 400 muestras: con la normal es una bola redonda y la correlación entre $\bar x$ y $s^2$ es casi cero; con la exponencial centrada la nube se estira en los ejes y la correlación ronda $2/3$.
>
> Arrastra el punto negro x para moverlo (también con el dedo); arrastra en otra parte para girar la vista, o usa «Girar la vista». Los ejes x, y, z son las coordenadas x₁, x₂, x₃. Mira la diagonal desde la punta: el residuo gira alrededor de ella y la media no cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-lab-4

### Práctica (en la terminal): La χ² de Fisher con muestras normales y con exponenciales

Vas a simular 20 000 muestras de tamaño 8 de la autonomía normal y otras tantas de la vida exponencial, calcular $(n-1)S^2/\sigma^2$ en cada una y compararlo con la $\chi^2_7$ que promete el teorema de Fisher. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `fisher_chi2.py` dentro de `inferencia`.

```
"""Teorema de Fisher en la práctica: (n − 1)S²/σ² con muestras normales y con exponenciales.

Uso: python fisher_chi2.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

rng = np.random.default_rng(2026)
repeticiones, n = 20_000, 8
chi2 = stats.chi2(n - 1)                      # la distribución que promete el teorema de Fisher

# Autonomía: normal de media 12 h y desviación 0,9 h
normales = rng.normal(12, 0.9, size=(repeticiones, n))
q_normal = (n - 1) * normales.var(axis=1, ddof=1) / 0.9**2

# Vida acelerada: exponencial de media 1200 h (desviación también 1200 h)
expos = rng.exponential(1200, size=(repeticiones, n))
q_expo = (n - 1) * expos.var(axis=1, ddof=1) / 1200**2

corte = chi2.isf(0.05)                        # cuantil superior chi²_{7;0,05}
print(f"chi²_(7;0,05) = {corte:.3f}")
print("población     media   varianza  P(Q > corte)  corr(media, S²)   KS")
for nombre, q, datos in [("normal", q_normal, normales), ("exponencial", q_expo, expos)]:
    r = np.corrcoef(datos.mean(axis=1), datos.var(axis=1, ddof=1))[0, 1]
    ks = stats.kstest(q, chi2.cdf).statistic
    print(f"{nombre:12s} {q.mean():6.3f}  {q.var():8.3f}  {np.mean(q > corte):11.4f}  {r:15.3f}  {ks:.4f}")
print(f"chi²(7):      {chi2.mean():6.3f}  {chi2.var():8.3f}  {0.05:11.4f}")

fig, ejes = plt.subplots(1, 2, figsize=(11, 4), sharey=True)
x = np.linspace(0, 30, 400)
for eje, q, titulo in [(ejes[0], q_normal, "muestras normales"), (ejes[1], q_expo, "muestras exponenciales")]:
    eje.hist(q, bins=90, range=(0, 30), density=True, alpha=0.6, label="(n − 1)S²/σ² simulado")
    eje.plot(x, chi2.pdf(x), lw=2, label="densidad χ²(7)")
    eje.axvline(corte, color="black", ls="--", lw=1)
    eje.set_title(f"{titulo}, n = {n}")
    eje.set_xlabel("(n − 1)S²/σ²")
ejes[0].legend()
plt.tight_layout()
plt.savefig("fisher_chi2.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python fisher_chi2.py
```

3. Mira la tabla y la figura `fisher_chi2.png`. La última columna es el estadístico de Kolmogorov-Smirnov (KS) del [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html): la mayor distancia entre la distribución empírica de los valores simulados y la de la $\chi^2_7$.

**Qué observar:** con las muestras normales, la media de $(n-1)S^2/\sigma^2$ sale $6{,}987$ y la varianza $13{,}833$, frente a los $7$ y $14$ de la $\chi^2_7$; la proporción que pasa el cuantil $\chi^2_{7;0{,}05}=14{,}067$ es $0{,}0491$, la correlación entre media y varianza muestrales $0{,}003$ y la distancia KS $0{,}003$: el histograma se pega a la curva. Con las exponenciales la media sigue cerca de 7 ($7{,}047$, porque $S^2$ no tiene sesgo en ninguna población), pero la varianza es $53{,}4$, casi cuatro veces la de la $\chi^2_7$; la cola pasa el corte el $11{,}3\,\%$ de las veces en lugar del $5\,\%$, la correlación entre media y varianza es $0{,}692$ (la teórica, $0{,}695$) y la distancia KS, $0{,}196$. El teorema de Fisher es exclusivo de la normal.

## Muestras grandes: la media muestral se vuelve normal (el teorema central del límite, usado)

La vida de las baterías no es normal, y para ella el teorema de Fisher no sirve. Pero con $n$ grande, la media muestral de cualquier población con varianza finita se vuelve aproximadamente normal: es el **teorema central del límite** (*central limit theorem*, TCL).

**Teorema 2.19** (teorema central del límite). Si $X_1,X_2,\dots$ son i.i.d. con media $\mu$ y varianza $0<\sigma^2<\infty$, entonces

$$
\frac{\sqrt n(\bar X_n-\mu)}{\sigma}\xrightarrow{d}N(0,1).\tag{2.7}
$$

Aquí se usa sin demostrarlo: su versión elemental está en [Probabilidad cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) y la demostración, con funciones características y la cota de Berry-Esseen, en [Probabilidades avanzadas cap. 8](https://aaramirez.github.io/mate-probabilidades-avanzadas/08-teorema-central-del-limite.html). Para inferir hace falta además cambiar $\sigma$ por $S$. Como $S^2\xrightarrow{P}\sigma^2$ por la ley débil y la continuidad, el lema de Slutsky ([Probabilidades avanzadas cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)) da

$$
\frac{\sqrt n(\bar X_n-\mu)}{S_n}=\frac{\sigma}{S_n}\cdot\frac{\sqrt n(\bar X_n-\mu)}{\sigma}\xrightarrow{d}N(0,1).\tag{2.8}
$$

Es la versión «grande» de la $t$: para $n$ grande, $t_{n-1}$ y $N(0,1)$ se confunden y la población deja de importar en el centro de la distribución.

**Ejemplo 2.20** (la media de 40 vidas). Si las vidas son exponenciales de media $\theta=1200$, ¿qué probabilidad hay de que la media de 40 pase de 1500 horas? La suma de exponenciales independientes de media $\theta$ es gamma ([Probabilidad cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)), así que $\bar X_{40}$ es gamma de forma 40 y escala $\theta/40=30$, y la respuesta exacta es $P(\bar X_{40}>1500)=0{,}0646$. El TCL aproxima $\bar X_{40}$ por $N(1200;\,1200^2/40)$, con desviación $189{,}7$, y da $1-\Phi(1{,}581)=0{,}0569$: un error de 12 % relativo en la cola, porque a la media de 40 exponenciales todavía le queda una asimetría de $2/\sqrt{40}=0{,}32$. Con los datos reales, el estadístico $\sqrt{40}(\bar x-1200)/s=0{,}206$ es un valor corriente de la normal.

*Diagrama: **El TCL con vidas exponenciales.** Tres paneles con la densidad exacta de la media estandarizada $(\bar X-\theta)/(\theta/\sqrt n)$ para $n=1$, $5$ y $40$, con la normal estándar punteada encima. Con $n=1$ es la exponencial; con $5$ la joroba se corre al centro pero la cola derecha sigue larga; con $40$ casi coincide. La asimetría baja como $2/\sqrt n$: $2$, $0{,}89$ y $0{,}32$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-9))

*Diagrama: **¿Qué distribución usar para $\bar X$?** ¿La población es normal? Si sí y $\sigma$ es conocida, la $z$ exacta; si $\sigma$ es desconocida, la $t_{n-1}$ exacta. Si no es normal y $n$ es grande para su asimetría, el TCL con $S$ en lugar de $\sigma$, aproximado. Si no, ni $z$ ni $t$: la distribución exacta del modelo (la gamma para la exponencial) o el remuestreo del [cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html).* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#02-diagrama-10))

El laboratorio 1 de este capítulo muestra lo mismo con simulación: con vidas exponenciales, el centro de la distribución de $\bar X$ ya parece normal con $n=10$, pero la cola derecha pesa más que la de la campana por mucho tiempo: la exacta $P(\bar X>\theta+1{,}645\,\theta/\sqrt n)$ vale $0{,}067$ con $n=5$, $0{,}059$ con $n=30$ y todavía $0{,}055$ con $n=100$. La regla escolar «con $n\ge30$ ya es normal» no viene de ningún teorema; lo que manda es la asimetría.

> **En la práctica.** **Cartas de control y distribuciones muestrales en una línea de producción.** Las cartas de control de Walter Shewhart (1924), que siguen en cualquier planta, son distribuciones muestrales dibujadas en el tiempo: cada hora se toman cinco piezas, se grafica su $\bar X$ y se marcan los límites $\mu\pm3\sigma/\sqrt n$; la carta $S$ usa la distribución de $S$, con la constante $c_4=E(S)/\sigma$ que sale de la $\chi^2$. Los programas de control estadístico de procesos y el paquete `qcc` de R las calculan con exactamente las fórmulas de este capítulo. En las pruebas A/B de productos digitales, herramientas como GrowthBook, de código abierto, comparan medias de miles de usuarios con la aproximación normal del TCL. Y en código, los cuantiles salen de `scipy.stats.t.isf(0.025, 19)` o de `qt(0.025, 19, lower.tail = FALSE)` en R, con la convención de cola superior de este curso. La inspección por muestreo de lotes, que también vive en las fábricas, es tema de [Muestreo y control de calidad](https://aaramirez.github.io/mate-muestreo/temario.html).

## Ejercicios

**Ejercicio 2.1** ★☆☆. Con las cuatro autonomías $x=(11{,}2;\ 12{,}5;\ 11{,}9;\ 12{,}0)$, calcula $\bar x$, $s^2$ y $\hat\sigma^2$, y comprueba la identidad [(2.4)](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#eq:inf02-descomp) con $c=11$.

**Pista.** $\sum(x_i-\bar x)^2=0{,}86$.

**Solución.** $\bar x=11{,}9$, $s^2=0{,}86/3=0{,}2867$, $\hat\sigma^2=0{,}86/4=0{,}215$. Con $c=11$: $\sum(x_i-11)^2=0{,}04+2{,}25+0{,}81+1=4{,}10$, y $0{,}86+4\cdot0{,}9^2=0{,}86+3{,}24=4{,}10$.

**Ejercicio 2.2** ★☆☆. Con `scipy.stats` (método `isf`), calcula $z_{0{,}05}$, $t_{19;0{,}05}$, $\chi^2_{19;0{,}05}$ y $\chi^2_{19;0{,}95}$. ¿Cuál de las cuatro cumple $q_{1-\alpha}=-q_\alpha$?

**Pista**

`stats.chi2.isf(0.95, 19)` da el cuantil que deja $95\,\%$ a la derecha.

**Solución.** $z_{0{,}05}=1{,}645$, $t_{19;0{,}05}=1{,}729$, $\chi^2_{19;0{,}05}=30{,}144$, $\chi^2_{19;0{,}95}=10{,}117$. La simetría $q_{1-\alpha}=-q_\alpha$ vale para la normal y la $t$; la $\chi^2$ solo toma valores positivos.

**Ejercicio 2.3** ★★☆. Demuestra que, en cualquier muestra aleatoria simple con varianza finita, $\operatorname{Cov}(\bar X,X_i-\bar X)=0$ para cada $i$. ¿Por qué eso basta para la independencia de $\bar X$ y $S^2$ en la normal y no en general?

**Pista.** $\operatorname{Cov}(\bar X,X_i)=\sigma^2/n$.

**Solución.** $\operatorname{Cov}(\bar X,X_i)=\frac1n\sum_j\operatorname{Cov}(X_j,X_i)=\sigma^2/n$ y $\operatorname{Cov}(\bar X,\bar X)=\sigma^2/n$; la diferencia es $0$. En la normal, $(\bar X,X_1-\bar X,\dots,X_n-\bar X)$ es un vector normal (transformación lineal de uno normal), y en un vector normal covarianza cero implica independencia ([Probabilidad cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html)); $S^2$ es función de los residuos. En general, covarianza cero no implica independencia, y la exponencial lo muestra: residuos y media no están correlacionados pero $\bar X$ y $S^2$ sí.

**Ejercicio 2.4** ★★☆. La fábrica mide la autonomía de 20 baterías por lote. Si el proceso está en su nominal $\sigma=0{,}9$, calcula la desviación típica de $S^2$ y la probabilidad de que un lote dé $S^2>1{,}2$.

**Pista.** Usa el [Corolario 2.14](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html#inf02-var-s2) y que $19S^2/0{,}81\sim\chi^2_{19}$.

**Solución.** $\operatorname{Var}(S^2)=2\cdot0{,}81^2/19=0{,}0691$, desviación $0{,}263$. $P(S^2>1{,}2)=P(\chi^2_{19}>19\cdot1{,}2/0{,}81)=P(\chi^2_{19}>28{,}15)=0{,}081$. Uno de cada doce lotes buenos daría una varianza muestral así de alta.

**Ejercicio 2.5** ★★☆. Con la vida exponencial de media $1200$ y $n=40$, calcula $P(\bar X>1500)$ exacta (gamma) y con el TCL, y explica de qué lado se equivoca la aproximación.

**Pista**

`stats.gamma.sf(1500, 40, scale=30)`.

**Solución.** Exacta $0{,}0646$; normal $1-\Phi\bigl((1500-1200)/(1200/\sqrt{40})\bigr)=1-\Phi(1{,}581)=0{,}0569$. La normal subestima la cola derecha porque $\bar X$ es asimétrica a la derecha (asimetría $2/\sqrt{40}=0{,}32$).

**Ejercicio 2.6** ★★★. Demuestra que si $E|X|^3<\infty$, $\operatorname{Cov}(\bar X,S^2)=\mu_3/n$, con $\mu_3=E(X-\mu)^3$.

**Pista.** Supón $\mu=0$ sin perder generalidad y escribe $(n-1)S^2=\sum X_i^2-n\bar X^2$. Calcula $E(\bar X\sum X_i^2)$ y $E(\bar X^3)$; solo sobreviven los términos con los tres índices iguales.

**Solución.** Con $\mu=0$ (trasladar no cambia ni la covarianza ni $S^2$), $\operatorname{Cov}(\bar X,S^2)=E(\bar XS^2)$. $E(\bar X\sum_iX_i^2)=\frac1n\sum_{j,i}E(X_jX_i^2)=\frac1n\cdot n\mu_3=\mu_3$, porque si $j\ne i$, $E(X_jX_i^2)=E(X_j)E(X_i^2)=0$. $E(\bar X^3)=\frac1{n^3}\sum_{i,j,k}E(X_iX_jX_k)=\frac{n\mu_3}{n^3}=\frac{\mu_3}{n^2}$. Entonces $(n-1)E(\bar XS^2)=\mu_3-n\cdot\frac{\mu_3}{n^2}=\frac{(n-1)\mu_3}{n}$, y $E(\bar XS^2)=\mu_3/n$.

**Ejercicio 2.7** ★★★. Para $n=3$, escribe $Y=HZ$ con la matriz de Helmert del texto y verifica a mano que $Y_2^2+Y_3^2=\sum_{i=1}^3(Z_i-\bar Z)^2$.

**Pista.** $Y_2=(Z_1-Z_2)/\sqrt2$ y $Y_3=(Z_1+Z_2-2Z_3)/\sqrt6$.

**Solución.** $Y_2^2+Y_3^2=\frac{(Z_1-Z_2)^2}2+\frac{(Z_1+Z_2-2Z_3)^2}6=\frac{4Z_1^2+4Z_2^2+4Z_3^2-4Z_1Z_2-4Z_1Z_3-4Z_2Z_3}{6}=\frac23\bigl(\sum Z_i^2-\sum_{i<j}Z_iZ_j\bigr)$. Por otro lado, $\sum(Z_i-\bar Z)^2=\sum Z_i^2-3\bar Z^2=\sum Z_i^2-\frac13\bigl(\sum Z_i^2+2\sum_{i<j}Z_iZ_j\bigr)=\frac23\sum Z_i^2-\frac23\sum_{i<j}Z_iZ_j$. Coinciden.

**Ejercicio 2.8** ★★★. Demuestra que en la normal $E(S)=c_4\,\sigma$ con $c_4=\sqrt{\frac2{n-1}}\,\frac{\Gamma(n/2)}{\Gamma((n-1)/2)}<1$, y calcula $c_4$ para $n=20$. ¿Es $S$ insesgado para $\sigma$?

**Pista.** $S=\frac{\sigma}{\sqrt{n-1}}\sqrt V$ con $V\sim\chi^2_{n-1}$; calcula $E\sqrt V$ con la densidad de la $\chi^2$. Para ver que $c_4<1$ usa Jensen.

**Solución.** Con $k=n-1$, $E\sqrt V=\int_0^\infty v^{1/2}\frac{v^{k/2-1}e^{-v/2}}{2^{k/2}\Gamma(k/2)}dv=\frac{2^{(k+1)/2}\Gamma((k+1)/2)}{2^{k/2}\Gamma(k/2)}=\sqrt2\,\frac{\Gamma(n/2)}{\Gamma((n-1)/2)}$, así que $E(S)=\sigma\sqrt{\frac{2}{n-1}}\frac{\Gamma(n/2)}{\Gamma((n-1)/2)}$. Por Jensen, $E(S)<\sqrt{E(S^2)}=\sigma$ (la raíz es estrictamente cóncava y $S$ no es constante), así que $c_4<1$ y $S$ subestima $\sigma$ en promedio. Para $n=20$, $c_4=0{,}9869$: con $\sigma=0{,}9$, $E(S)=0{,}888$.

## Con la IA

### Prompt para la IA: ¿Es un estadístico?

```
Dame ocho expresiones construidas con una muestra $X_1,\dots,X_n$ y con parámetros como $\mu$, $\sigma$ o $\theta$ (por ejemplo $\bar X$, $(\bar X-\mu)/S$, $\max X_i/\theta$, $\sum X_i^2$). Para cada una yo diré si es un estadístico, si su distribución depende de parámetros desconocidos y, si la población es normal, qué distribución tiene. Corrígeme con la razón cuando me equivoque.
```

### Prompt para la IA: Revisa mi demostración del teorema de Fisher

```
Te paso mi demostración de que $\bar X$ y $S^2$ son independientes en una muestra normal. Revisa que diga por qué la rotación conserva la distribución $N_n(0,I)$, de dónde sale que la primera coordenada es $\sqrt n\bar Z$, cómo pasa de $\sum Z_i^2$ a $\sum(Z_i-\bar Z)^2$ y en qué paso usa la normalidad. Señala el primer paso flojo sin darme la demostración correcta.
```

## La idea clave

Una muestra aleatoria simple es un vector de variables independientes con la misma distribución, y cada resumen que se calcula con ella, un estadístico, es una variable aleatoria con su distribución muestral. Para cualquier población, $\bar X$ tiene media $\mu$ y varianza $\sigma^2/n$, y $S^2$, con su $n-1$, tiene media $\sigma^2$. En la normal se sabe todo: la media muestral es la proyección sobre la diagonal, la varianza muestral es el resto perpendicular, y como la normal estándar no cambia al rotar, las dos son independientes; de ahí salen la $\chi^2_{n-1}$ y la $t_{n-1}$, con los cuantiles superiores $z_\alpha$, $t_{k;\alpha}$ y $\chi^2_{k;\alpha}$ que el curso usa desde ahora. Fuera de la normal, el teorema central del límite da la aproximación para $n$ grande, más lenta cuanto más asimétrica es la población. **Todo estadístico tiene una distribución: conocerla es saber cuánto se puede confiar en él.**

## Pruébate

### Pruébate

- **¿Qué dos condiciones definen una muestra aleatoria simple?**
  Respuesta: Que las variables sean independientes y que todas tengan la misma distribución $F$.
- **¿Por qué $(\bar X-\mu)/\sigma$ no es un estadístico cuando $\mu$ es desconocida?**
  Respuesta: Porque depende de un parámetro desconocido y no se puede calcular con los datos.
- **¿Cuánto vale $\operatorname{Var}(\bar X)$ y qué hace falta para demostrarlo?**
  Respuesta: $\sigma^2/n$; basta que las variables tengan varianza finita y no estén correlacionadas.
- **¿Por qué $S^2$ divide por $n-1$?**
  Respuesta: Porque $E\sum(X_i-\bar X)^2=(n-1)\sigma^2$: medir alrededor de $\bar X$ achica la suma en una varianza de $\bar X$, y los residuos suman cero.
- **¿Qué afirma el teorema de Fisher?**
  Respuesta: En una muestra normal, $\bar X\sim N(\mu,\sigma^2/n)$, $\bar X$ y $S^2$ son independientes y $(n-1)S^2/\sigma^2\sim\chi^2_{n-1}$.
- **¿Qué significa $t_{19;0{,}025}=2{,}093$ en la convención del curso?**
  Respuesta: Que una $t$ con 19 grados de libertad pasa de $2{,}093$ con probabilidad $0{,}025$.
- **¿Cuánto vale la correlación entre $\bar X$ y $S^2$ en la exponencial cuando $n$ crece?**
  Respuesta: Tiende a $2/\sqrt8\approx0{,}707$: no se anula.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo demostraron Geary y Lukacs que la independencia de $\bar X$ y $S^2$ caracteriza a la normal?
   Pista: busca «Lukacs 1942 characterization normal distribution independence sample mean variance».
2. ¿Qué decía exactamente el artículo de Student de 1908 y qué tablas calculó?
   Pista: busca «Student 1908 The probable error of a mean Biometrika».
3. ¿Qué es la cota de Berry-Esseen y qué constante se conoce hoy?
   Pista: busca «Berry-Esseen theorem best constant Shevtsova».
4. ¿Por qué en una carta de control se usan límites de tres desviaciones y no de dos?
   Pista: busca «Shewhart control chart three sigma limits rationale».
5. ¿Cómo se corrige la varianza muestral cuando se muestrea sin reposición de una población finita?
   Pista: busca «finite population correction factor variance sample mean».

## Para saber más

### Para saber más

- [Sampling distribution](https://en.wikipedia.org/wiki/Sampling_distribution) · qué es una distribución muestral, con ejemplos, en inglés
- [Bessel's correction](https://en.wikipedia.org/wiki/Bessel%27s_correction) · por qué n-1, con varias demostraciones, en inglés
- [Cochran's theorem](https://en.wikipedia.org/wiki/Cochran%27s_theorem) · el teorema de Fisher como caso de las formas cuadráticas, en inglés
- [Student's t-distribution](https://en.wikipedia.org/wiki/Student%27s_t-distribution) · densidad, historia y usos de la t, en inglés
- [Student, The probable error of a mean (1908)](https://www.jstor.org/stable/2331554) · el artículo original de Gosset en Biometrika, en inglés
- [William Sealy Gosset en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Gosset/) · el químico de Guinness detrás del seudónimo, en inglés
- [Ronald Fisher en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Fisher/) · biografía del autor del teorema, en inglés
- [Control charts, e-Handbook of Statistical Methods](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc321.htm) · cartas de control de \bar X y S en el manual del NIST (National Institute of Standards and Technology, el instituto de normas de EE. UU.), en inglés

---

# Método de los momentos y máxima verosimilitud

*Cuarenta baterías murieron en el banco de vida acelerada y la fábrica necesita un número: cuánto dura una batería en promedio. Hay muchas maneras de sacar ese número de los datos, y no todas dan lo mismo. Este capítulo enseña las dos recetas clásicas para fabricar estimadores: el **método de los momentos**, que iguala lo que se observó con lo que el modelo promete, y la **máxima verosimilitud**, que elige el valor del parámetro que hace más probable lo observado. Demuestra que el estimador de máxima verosimilitud es invariante, consistente y asintóticamente normal, define el *score* y la **información de Fisher**, y lo calcula con Newton-Raphson cuando no hay fórmula.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) se vio que un estadístico es una variable aleatoria con su propia distribución. Ahora se le pide algo concreto: que adivine un parámetro desconocido. Este capítulo enseña a construir esos estadísticos. Cómo se comparan, con el sesgo, la varianza y el error cuadrático medio, es tema del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html), y cuál es el mejor posible, del [cap. 5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html). Se usan la ley de los grandes números y el teorema central del límite de [Probabilidad, cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) y el teorema de Slutsky de [Probabilidades avanzadas, cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html).

## Estimador y estimación: una función de la muestra y su valor

> **Imagínalo así.** Una receta de pan no es un pan. La receta dice qué hacer con cualquier harina que llegue; el pan es lo que salió hoy con la harina de hoy. Un estimador es la receta: una regla que dice qué cuenta hacer con cualquier muestra. La estimación es el pan: el número que salió con la muestra que se tiene. Se juzga la receta, no el pan de un día: una buena receta puede dar un mal pan con mala harina.

Se trabaja con una familia de distribuciones $\{f(x;\theta):\theta\in\Theta\}$, donde $f$ es una densidad o una función de masa y $\Theta$, el **espacio de parámetros** (*parameter space*), es el conjunto de valores posibles del parámetro. La muestra $X=(X_1,\dots,X_n)$ tiene variables independientes con densidad común $f(\cdot\,;\theta)$ para algún $\theta$ que no se conoce.

**Definición 3.1** (estimador y estimación). Un **estimador** (*estimator*) de $\theta$ es un estadístico $\hat\theta=T(X_1,\dots,X_n)$ que se usa para aproximar $\theta$: una función de la muestra que **no depende de $\theta$**. Su valor en la muestra observada, $T(x_1,\dots,x_n)$, es una **estimación** (*estimate*).

El estimador es una variable aleatoria y tiene una distribución; la estimación es un número. Que $T$ no dependa de $\theta$ es lo que permite calcularlo: $\bar X-\theta$ no es un estimador, porque para evaluarlo habría que conocer $\theta$.

**Observación 3.2** (La fábrica). Las 40 baterías de Celdas Ejemplo murieron en el banco de vida acelerada tras $179, 1519, \dots, 246$ horas (la lista completa está en el [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html)). El modelo es exponencial parametrizado por la **media** $\theta$ (la vida media), con densidad $f(x;\theta)=\theta^{-1}e^{-x/\theta}$ para $x>0$; la tasa es $\lambda=1/\theta$. Tres estimadores razonables de $\theta$ dan tres números distintos con los mismos datos. La media muestral da $\bar x=1231{,}35$. La mediana de una exponencial es $\theta\log 2$, así que $\text{mediana}/\log2$ da $1107/0{,}6931=1597{,}1$. El mínimo de $n$ exponenciales de media $\theta$ es exponencial de media $\theta/n$, así que $nX_{(1)}$ tiene media $\theta$, y da $40\cdot22=880$. Cuál de las tres recetas es mejor no se decide con este pan, sino con la distribución de cada estimador.

*Diagrama: **El estimador es una regla; la estimación, un número.** Arriba, la población con su $\theta$ desconocido produce una muestra aleatoria $X$; la regla $T$ la convierte en el estimador $T(X)$, una variable aleatoria con su distribución dibujada como una campana alrededor de $\theta$. Abajo, la muestra observada de las 40 baterías entra en la misma regla y sale un solo número, $T(x)=1231{,}35$, un punto de esa distribución.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-1))

## El método de los momentos: igualar lo muestral a lo poblacional

La idea más vieja es de Karl Pearson (1894): si el modelo dice cuánto valen los momentos en función de $\theta$, se busca el $\theta$ que los hace coincidir con los de la muestra.

**Definición 3.3** (estimador de momentos). Sea $\theta=(\theta_1,\dots,\theta_p)$ y sean $\mu_k(\theta)=E_\theta(X^k)$ los **momentos poblacionales** y $m_k=\frac1n\sum_{i=1}^nX_i^k$ los **momentos muestrales**, $k=1,\dots,p$. El **estimador de momentos** (*method of moments estimator*) $\tilde\theta$ es la solución del sistema

$$
\mu_k(\tilde\theta)=m_k,\qquad k=1,\dots,p.\tag{3.1}
$$

Se usan tantas ecuaciones como parámetros. Si la solución es única, $\tilde\theta=h(m_1,\dots,m_p)$ hereda lo que la ley de los grandes números dice de los momentos muestrales.

**Ejemplo 3.4** (momentos en la fábrica). **Vida, exponencial de media $\theta$.** $\mu_1(\theta)=\theta$, luego $\tilde\theta=\bar x=1231{,}35$ horas.

**Autonomía, normal $N(\mu,\sigma^2)$.** $\mu_1=\mu$ y $\mu_2=\sigma^2+\mu^2$. Al despejar, $\tilde\mu=\bar x$ y $\tilde\sigma^2=m_2-m_1^2=\frac1n\sum(x_i-\bar x)^2$. Con las 20 baterías del ciclo de autonomía, $\tilde\mu=11{,}645$ y $\tilde\sigma^2=0{,}4745$: el divisor es $n$, no el $n-1$ de $S^2=0{,}4995$.

**Vida, gamma con forma $\alpha$ y escala $\beta$.** $\mu_1=\alpha\beta$ y $\mu_2-\mu_1^2=\alpha\beta^2$, de donde $\tilde\beta=\tilde\sigma^2/\bar x$ y $\tilde\alpha=\bar x^2/\tilde\sigma^2$. Con las 40 baterías, $\tilde\sigma^2=904\,956$, y salen $\tilde\alpha=1{,}6755$ y $\tilde\beta=734{,}93$ horas.

**Fallas por día, Poisson de media $\lambda$.** La media muestral de los 60 días es $2{,}1167$; pero la varianza de una Poisson también es $\lambda$, y la varianza muestral da $2{,}58$. El método no dice cuál momento usar: dos elecciones razonables dan dos estimadores distintos.

Otro defecto: no mira el soporte. En la uniforme $U(0,\theta)$ la media es $\theta/2$ y el estimador de momentos es $2\bar X$. Con la muestra $0{,}1;\ 0{,}2;\ 0{,}9$ da $0{,}8$, un valor del parámetro incompatible con los datos: si $\theta=0{,}8$, el dato $0{,}9$ era imposible.

**Proposición 3.5** (consistencia del método de los momentos). Si $E_\theta|X|^p<\infty$ y $\tilde\theta=h(m_1,\dots,m_p)$ con $h$ continua en $(\mu_1(\theta),\dots,\mu_p(\theta))$, entonces $\tilde\theta\xrightarrow{P}\theta$.

La idea: cada momento muestral es un promedio, y la ley de los grandes números lo lleva a su media; una función continua respeta ese límite.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-momentos-consistente).** Para cada $k\le p$, las variables $X_i^k$ son i.i.d. con media $\mu_k(\theta)$ finita, porque $E|X|^k\le1+E|X|^p$. La ley débil de Khinchin ([Probabilidades avanzadas, cap. 7](https://aaramirez.github.io/mate-probabilidades-avanzadas/07-leyes-de-los-grandes-numeros.html)) da $m_k\xrightarrow{P}\mu_k(\theta)$, y la convergencia en probabilidad de cada coordenada implica la del vector $(m_1,\dots,m_p)$. Por el teorema de la aplicación continua ([Probabilidades avanzadas, cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)), $h(m_1,\dots,m_p)\xrightarrow{P}h(\mu_1(\theta),\dots,\mu_p(\theta))=\theta$, donde la última igualdad es la definición [(3.1)](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#eq:inf03-momentos) evaluada en los momentos verdaderos. $\blacksquare$

∎

*Diagrama: **La receta del método de los momentos.** Cuatro pasos de arriba abajo: escribir los momentos del modelo en función de $\theta$; calcular los muestrales; igualar y resolver; el estimador es una función continua de los momentos muestrales. A la derecha, dos casos de la fábrica recorren los mismos pasos: la exponencial ($\theta=\mu_1$, de donde $\tilde\theta=1231{,}35$) y la gamma (dos ecuaciones, de donde $\tilde\alpha=1{,}6755$ y $\tilde\beta=734{,}93$).* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-2))

## La función de verosimilitud: los datos fijos, el parámetro variable

> **Imagínalo así.** Un detective encuentra huellas de barro en la alfombra. No pregunta «si el culpable es el jardinero, ¿qué huellas habría?», sino al revés: «con estas huellas, ¿quién es el sospechoso que mejor las explica?». Las huellas están fijas; lo que se mueve es la hipótesis. La verosimilitud es esa pregunta al revés: la misma fórmula de la densidad, leída como función del parámetro con los datos quietos.

**Definición 3.6** (función de verosimilitud). Dada la muestra observada $x=(x_1,\dots,x_n)$, la **función de verosimilitud** (*likelihood function*) es

$$
L(\theta;x)=\prod_{i=1}^n f(x_i;\theta),\qquad\theta\in\Theta,\tag{3.2}
$$

y la **log-verosimilitud** (*log-likelihood*) es $\ell(\theta)=\log L(\theta;x)=\sum_{i=1}^n\log f(x_i;\theta)$.

En el caso discreto, $L(\theta;x)=P_\theta(X=x)$ es la probabilidad de observar exactamente lo observado si el parámetro fuera $\theta$; en el continuo, una densidad conjunta. Pero $L$ **no es una densidad en $\theta$**: no tiene por qué integrar 1 sobre $\Theta$, y solo importan los cocientes $L(\theta_1)/L(\theta_2)$, que dicen cuántas veces mejor explica los datos $\theta_1$ que $\theta_2$. Por eso los factores que no dependen de $\theta$ se pueden tirar. Ronald Fisher le dio el nombre en 1921 para separarla de la probabilidad.

**Ejemplo 3.7** (la verosimilitud de las 40 baterías). Con el modelo exponencial de media $\theta$,

$$
L(\theta)=\prod_{i=1}^{40}\frac1\theta e^{-x_i/\theta}=\theta^{-40}\exp\Bigl(-\frac{49\,254}{\theta}\Bigr),\qquad \ell(\theta)=-40\log\theta-\frac{49\,254}{\theta}.
$$

Los 40 números entran solo a través de su suma. La verosimilitud relativa $L(\theta)/L(1231{,}35)$ vale $0{,}39$ en $\theta=1000$ y $0{,}013$ en $\theta=800$: los datos explican 75 veces peor una vida media de 800 horas que una de 1231.

**Ejemplo 3.8** (la verosimilitud de las defectuosas). En la inspección de un lote salieron 7 defectuosas en 200. Si cada batería es defectuosa con probabilidad $p$, independientemente, $L(p)=\binom{200}{7}p^7(1-p)^{193}$. El coeficiente binomial no depende de $p$ y se puede omitir: la verosimilitud de la secuencia observada, $p^7(1-p)^{193}$, tiene la misma forma. Que lo único que importe sea el 7 es el primer ejemplo de suficiencia, tema del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html).

> **Laboratorio interactivo: La curva de verosimilitud de la vida media de las baterías: agrega datos uno a uno y mira cómo el máximo se afina**
>
> Las 40 baterías entran en el orden en que salieron del banco. Con el deslizador o el botón «Agregar una», sumas baterías a la muestra y la curva de la verosimilitud relativa $L(\theta)/L(\hat\theta)$ se redibuja. La franja sombreada marca los $\theta$ cuya verosimilitud relativa supera 0,15, los que los datos todavía no descartan. La lectura da $n$, la suma, el máximo $\hat\theta=\bar x$, el ancho de la franja y el error estándar asintótico $\hat\theta/\sqrt n$.
>
> Las marcas sobre el eje son las duraciones que ya entraron; la naranja es la última. La curva vale 1 en su máximo, el EMV x̄.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-lab-1

*Diagrama: **El máximo se afina con más datos.** Verosimilitudes relativas de la vida media $\theta$, entre 200 y 3000 horas, con las primeras 5, 10, 20 y 40 baterías. Cada curva vale 1 en su máximo, marcado con un punto: 842; 891,1; 1023,6 y 1231,35 horas. Con 5 datos la curva es ancha y asimétrica; con 40 es angosta y casi simétrica, como una campana.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-3))

## El estimador de máxima verosimilitud: ecuación de verosimilitud y casos sin solución cerrada

**Definición 3.9** (estimador de máxima verosimilitud). Un **estimador de máxima verosimilitud** (EMV, *maximum likelihood estimator*) es un estimador $\hat\theta_{\text{MV}}$ tal que $L(\hat\theta_{\text{MV}}(x);x)=\sup_{\theta\in\Theta}L(\theta;x)$ para cada muestra $x$.

Maximizar $L$ o $\ell$ es lo mismo, y $\ell$, una suma, se deriva más fácil. Cuando $\Theta$ es un intervalo abierto y $\ell$ es derivable, el máximo cumple la **ecuación de verosimilitud** (*likelihood equation*) $\ell'(\theta)=0$. La derivada tiene nombre propio.

**Definición 3.10** (score). El ***score*** (*función puntaje*) de la muestra es $U(\theta)=\ell'(\theta)=\sum_{i=1}^n\frac{\partial}{\partial\theta}\log f(x_i;\theta)$. Evaluado en la muestra aleatoria, $U(\theta;X)$ es una variable aleatoria, suma de los *scores* de cada observación.

**Ejemplo 3.11** (cuatro EMV de la fábrica). **Vida.** $U(\theta)=-\frac{n}{\theta}+\frac{\sum x_i}{\theta^2}$ se anula en $\theta=\bar x$, y $\ell''(\bar x)=-n/\bar x^2<0$. El EMV es $\hat\theta=1231{,}35$, igual al de momentos.

**Defectuosas.** $\ell(p)=7\log p+193\log(1-p)$, $U(p)=\frac7p-\frac{193}{1-p}=0$ da $\hat p=7/200=0{,}035$.

**Fallas.** $\ell(\lambda)=-n\lambda+\bigl(\sum x_i\bigr)\log\lambda+\text{cte}$ da $\hat\lambda=\bar x=127/60=2{,}1167$. La verosimilitud resolvió la duda del método de los momentos: usa la media, no la varianza.

**Autonomía.** Con dos parámetros se igualan a cero las dos derivadas parciales de $\ell(\mu,\sigma^2)=-\frac n2\log(2\pi\sigma^2)-\frac1{2\sigma^2}\sum(x_i-\mu)^2$. La de $\mu$ da $\hat\mu=\bar x=11{,}645$; la de $\sigma^2$, con $\mu=\hat\mu$, da $\hat\sigma^2=\frac1n\sum(x_i-\bar x)^2=0{,}4745$. Es un máximo porque, para cada $\sigma^2$, $\ell$ es máxima en $\mu=\bar x$, y la función de una variable $\ell(\bar x,\sigma^2)$ crece y luego decrece.

Una solución cerrada es la excepción. Hay tres maneras de que falte.

**El soporte depende del parámetro.** En la uniforme $U(0,\theta)$,

$$
L(\theta)=\prod_{i=1}^n\frac1\theta\mathbf 1\{0\le x_i\le\theta\}=\theta^{-n}\,\mathbf 1\{\theta\ge x_{(n)}\}.
$$

Vale cero a la izquierda del máximo de los datos y decrece a la derecha, así que $\hat\theta_{\text{MV}}=X_{(n)}$, un punto donde $L$ salta y no tiene derivada. La ecuación $U(\theta)=-n/\theta=0$ no tiene solución, pero el EMV existe y nunca contradice los datos, a diferencia de $2\bar X$.

*Diagrama: **El máximo de la uniforme está en un salto.** Cinco datos marcados sobre el eje, el mayor en $0{,}88$. La verosimilitud $L(\theta)=\theta^{-5}$ es cero a la izquierda de $0{,}88$ (los $\theta$ que harían imposible algún dato) y salta ahí a su valor más alto, para luego decrecer. Un rótulo señala el máximo, $\hat\theta=x_{(5)}$, donde la curva no tiene tangente horizontal.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-4))

**No hay fórmula cerrada.** En la gamma con forma $\alpha$ y escala $\beta$, $\ell(\alpha,\beta)=(\alpha-1)\sum\log x_i-\sum x_i/\beta-n\alpha\log\beta-n\log\Gamma(\alpha)$. La derivada en $\beta$ da $\beta=\bar x/\alpha$, y al sustituir queda la **log-verosimilitud perfil** (*profile log-likelihood*) de $\alpha$, cuya derivada se anula si

$$
\log\alpha-\psi(\alpha)=\log\bar x-\frac1n\sum_{i=1}^n\log x_i,\tag{3.3}
$$

donde $\psi=\Gamma'/\Gamma$ es la función digamma. Con las 40 baterías el lado derecho vale $0{,}3998$, y la ecuación solo se resuelve numéricamente: $\hat\alpha=1{,}3939$ y $\hat\beta=883{,}37$ horas, lejos de los valores de momentos $1{,}6755$ y $734{,}93$. Cómo se resuelve es la última sección.

**No existe o no es único.** En la densidad de Laplace $\frac12e^{-|x-\theta|}$ con $n$ par, $\ell(\theta)=-\sum|x_i-\theta|$ es constante entre los dos datos centrales, y todo punto de ese tramo es un EMV. En una mezcla de dos normales con varianzas libres, la verosimilitud no está acotada y el EMV no existe.

> **Laboratorio interactivo: Momentos frente a verosimilitud en una uniforme (0, θ): compara los histogramas de los dos estimadores con 5 000 muestras**
>
> Con $\theta=1$ y semilla 2026, el laboratorio saca 5000 muestras de tamaño $n$ de $U(0,1)$ y calcula en cada una $2\bar X$ (momentos) y $X_{(n)}$ (verosimilitud). Los dos histogramas se superponen con la línea de $\theta$. Mueve $n$ y marca la casilla para ver también $\frac{n+1}{n}X_{(n)}$, el EMV corregido. La lectura compara el sesgo, la varianza y el error cuadrático medio simulados con los exactos, y cuenta cuántas veces $2\bar X$ quedó por debajo del dato más grande.
>
> θ = 1. El de momentos se reparte a los dos lados de θ; el EMV nunca pasa de θ, porque es el dato más grande, pero se amontona justo debajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-lab-2

En la uniforme el error cuadrático medio exacto de $2\bar X$ es $\theta^2/(3n)$ y el de $X_{(n)}$ es $2\theta^2/((n+1)(n+2))$ (ejercicio 4). Con $n=10$ valen $0{,}0333\,\theta^2$ y $0{,}0152\,\theta^2$; con $n=40$, $0{,}0083\,\theta^2$ y $0{,}0012\,\theta^2$. El EMV, aunque sesgado, gana, y gana cada vez por más, porque su error baja como $1/n^2$ y no como $1/n$.

> **Laboratorio interactivo: Predice el máximo: con cinco duraciones a la vista, marca dónde crees que está el EMV y compruébalo con la curva de verosimilitud**
>
> Cinco duraciones aparecen como puntos sobre el eje. Elige el modelo, exponencial de media $\theta$ o uniforme en $(0,\theta)$, y arrastra la marca (o mueve el deslizador) adonde creas que está el máximo de la verosimilitud. Pulsa «Comprobar»: aparece la curva, su máximo y la verosimilitud relativa de tu apuesta. «Otras cinco» saca otras cinco baterías de las 40, con semilla; la semilla queda en la lectura.
>
> Toca el gráfico o mueve el deslizador para poner tu apuesta. La curva aparece solo al pulsar «Comprobar».
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-lab-5

## Invarianza del EMV ante reparametrizaciones

> **Imagínalo así.** El día más caluroso del año es el mismo si el termómetro marca en grados Celsius o en Fahrenheit. Cambiar la escala cambia los números, no cuál día ganó. Con la verosimilitud pasa igual: si en lugar de la vida media se pregunta por la tasa de fallas o por la probabilidad de durar más de mil horas, el modelo que mejor explica los datos es el mismo, y cada pregunta se contesta leyendo ese modelo.

Si $\eta=g(\theta)$ y $g$ es biyectiva, la verosimilitud en $\eta$ es $L(g^{-1}(\eta))$ y su máximo está, evidentemente, en $g(\hat\theta)$. Si $g$ no es biyectiva (por ejemplo $\eta=\theta^2$), varios $\theta$ dan el mismo $\eta$ y hace falta decir qué verosimilitud tiene $\eta$.

**Definición 3.12** (verosimilitud inducida). Para $g:\Theta\to\mathcal H$ cualquiera, la **verosimilitud inducida** (*induced likelihood*) de $\eta\in\mathcal H$ es $L^*(\eta;x)=\sup\{L(\theta;x):\theta\in\Theta,\ g(\theta)=\eta\}$.

**Teorema 3.13** (invarianza del EMV). Si $\hat\theta$ es un EMV de $\theta$, entonces $g(\hat\theta)$ maximiza la verosimilitud inducida $L^*$: es un EMV de $\eta=g(\theta)$.

La idea: el mejor $\theta$ de todos también es el mejor dentro del grupo de los que comparten su valor de $g$.

**Demostración · [Teorema 3.13](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-invarianza).** Sea $\hat\eta=g(\hat\theta)$. Por un lado, $\hat\theta$ está en el conjunto $\{\theta:g(\theta)=\hat\eta\}$, luego $L^*(\hat\eta)\ge L(\hat\theta)$. Por otro, todo supremo de $L$ sobre un subconjunto de $\Theta$ es a lo sumo el supremo sobre $\Theta$, que es $L(\hat\theta)$; así $L^*(\eta)\le L(\hat\theta)$ para todo $\eta\in\mathcal H$. Juntando, $L^*(\eta)\le L(\hat\theta)\le L^*(\hat\eta)$ para todo $\eta$, y $\hat\eta$ maximiza $L^*$. $\blacksquare$

∎

Peter Zehna publicó esta forma general en 1966. La consecuencia práctica es enorme: basta estimar una vez.

**Ejemplo 3.14** (tres preguntas, un modelo). Con las 40 baterías, $\hat\theta=1231{,}35$ horas. Sin más cuentas, el EMV de la tasa de fallas es $\hat\lambda=1/\hat\theta=8{,}121\cdot10^{-4}$ por hora, y el de la probabilidad de durar más de 1000 horas, $p=e^{-1000/\theta}$, es $\hat p=e^{-1000/1231{,}35}=0{,}4439$ (la verdadera, con $\theta=1200$, es $0{,}4346$). En la autonomía, el EMV de la desviación típica es $\hat\sigma=\sqrt{0{,}4745}=0{,}6889$ horas.

La invarianza es una propiedad del EMV, no de todo estimador. Si $\hat\theta$ es insesgado, $g(\hat\theta)$ en general no lo es: $\bar X$ es insesgado para la vida media, y $1/\bar X$ sobrestima la tasa en un factor $n/(n-1)$ ([cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html)).

> **Laboratorio interactivo: Invarianza en vivo: estima la vida media, la tasa o la probabilidad de durar más de mil horas con la misma muestra y mira que los tres máximos describen el mismo modelo ajustado**
>
> Elige el parámetro que quieres estimar: la vida media $\theta$, la tasa $\lambda=1/\theta$ o la probabilidad $p=P(X>1000)=e^{-1000/\theta}$. Arriba, la log-verosimilitud relativa dibujada en la escala de ese parámetro, con su máximo; la forma de la curva cambia con la escala. Abajo, la densidad exponencial ajustada con el área a la derecha de 1000 horas sombreada, que no cambia. Mueve $n$ (las primeras $n$ baterías) y mira que los tres máximos siguen describiendo la misma densidad.
>
> Arriba cambia la forma de la curva con la escala; abajo, el modelo ajustado no cambia: es el mismo para los tres parámetros.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-lab-4

*Diagrama: **Tres escalas, un mismo máximo.** Tres paneles con la log-verosimilitud relativa de las 40 baterías: en la vida media $\theta$, con máximo en 1231,35; en la tasa $\lambda=1/\theta$, con máximo en $8{,}121\cdot10^{-4}$, y en $p=e^{-1000/\theta}$, con máximo en 0,4439. Las curvas tienen formas distintas (la de $\theta$ es asimétrica, la de $p$ casi simétrica), pero flechas con $g(\theta)=1/\theta$ y $g(\theta)=e^{-1000/\theta}$ llevan un máximo al otro.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-5))

## Consistencia y normalidad asintótica del EMV, con la información de Fisher

Las demostraciones de esta sección necesitan que el modelo sea suave. Se fijan de una vez estas **condiciones de regularidad** (*regularity conditions*), con $\theta_0$ el valor verdadero.

- (R1) **Identificabilidad**: si $\theta\ne\theta'$, las distribuciones $f(\cdot\,;\theta)$ y $f(\cdot\,;\theta')$ son distintas.
- (R2) El **soporte** $\{x:f(x;\theta)>0\}$ no depende de $\theta$.
- (R3) $\Theta$ es un intervalo abierto que contiene a $\theta_0$.
- (R4) $\log f(x;\theta)$ tiene tres derivadas continuas en $\theta$ para cada $x$ del soporte, y $\int f(x;\theta)\,dx$ se puede derivar dos veces bajo el signo integral.
- (R5) Existe $M(x)$ con $\bigl|\frac{\partial^3}{\partial\theta^3}\log f(x;\theta)\bigr|\le M(x)$ para $\theta$ cerca de $\theta_0$ y $E_{\theta_0}M(X)<\infty$.

La uniforme $U(0,\theta)$ viola (R2), y por eso su EMV se comporta de otra manera.

### El *score* y la información de Fisher

**Definición 3.15** (información de Fisher). Bajo (R4), la **información de Fisher** (*Fisher information*) de una observación es

$$
I(\theta)=E_\theta\Bigl[\Bigl(\frac{\partial}{\partial\theta}\log f(X;\theta)\Bigr)^2\Bigr],\tag{3.4}
$$

y la de una muestra de $n$ observaciones independientes es $I_n(\theta)=nI(\theta)$.

**Lema 3.16** (el score tiene media cero y la información tiene dos expresiones). Bajo (R2) y (R4), si $u(x;\theta)=\frac{\partial}{\partial\theta}\log f(x;\theta)$ es el *score* de una observación,

$$
E_\theta\,u(X;\theta)=0\qquad\text{y}\qquad I(\theta)=\operatorname{Var}_\theta u(X;\theta)=-E_\theta\Bigl[\frac{\partial^2}{\partial\theta^2}\log f(X;\theta)\Bigr].\tag{3.5}
$$

La idea: derivar la identidad $\int f=1$ una vez da la media cero del *score*; derivarla dos veces da la igualdad de las dos expresiones.

**Demostración · [Lema 3.16](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-dos-expresiones).** Para todo $\theta$, $\int f(x;\theta)\,dx=1$ (en el caso discreto, una suma), integrando sobre el soporte, que por (R2) no depende de $\theta$. Por (R4) se deriva bajo la integral:

$$
0=\int\frac{\partial f}{\partial\theta}(x;\theta)\,dx=\int\frac{\partial\log f(x;\theta)}{\partial\theta}\,f(x;\theta)\,dx=E_\theta\,u(X;\theta),
$$

porque $\partial f/\partial\theta=f\cdot\partial\log f/\partial\theta$ donde $f>0$. Como la media es cero, $\operatorname{Var}_\theta u=E_\theta u^2=I(\theta)$. Al derivar otra vez la identidad $\int u\,f\,dx=0$, por la regla del producto,

$$
0=\int\frac{\partial u}{\partial\theta}\,f\,dx+\int u\,\frac{\partial f}{\partial\theta}\,dx=E_\theta\Bigl[\frac{\partial^2\log f}{\partial\theta^2}\Bigr]+\int u^2f\,dx=E_\theta\Bigl[\frac{\partial^2\log f}{\partial\theta^2}\Bigr]+I(\theta),
$$

que es la segunda expresión. $\blacksquare$

∎

Para la muestra, $U(\theta)$ es suma de $n$ *scores* independientes, así que $E_\theta U(\theta)=0$ y $\operatorname{Var}_\theta U(\theta)=nI(\theta)$. La primera expresión mide cuánto se mueve el *score* entre muestras; la segunda, la curvatura media de la log-verosimilitud: muy curvada, máximo bien definido, mucha información. El [cap. 5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html) usa $I_n$ como piso de la varianza de los estimadores insesgados y extiende la definición a reparametrizaciones y a varios parámetros.

**Ejemplo 3.17** (la información de cuatro modelos). **Exponencial de media $\theta$.** $\log f=-\log\theta-x/\theta$, $u=-\frac1\theta+\frac x{\theta^2}$ y $\partial^2\log f/\partial\theta^2=\frac1{\theta^2}-\frac{2x}{\theta^3}$. Con la segunda expresión, $I(\theta)=-\frac1{\theta^2}+\frac{2\theta}{\theta^3}=\frac1{\theta^2}$; con la primera, $\operatorname{Var}(X)/\theta^4=\theta^2/\theta^4$, lo mismo.

**Poisson.** $u=-1+x/\lambda$ e $I(\lambda)=\operatorname{Var}(X)/\lambda^2=1/\lambda$.

**Bernoulli.** $u=\frac xp-\frac{1-x}{1-p}=\frac{x-p}{p(1-p)}$ e $I(p)=\frac{p(1-p)}{p^2(1-p)^2}=\frac1{p(1-p)}$.

**Normal con $\sigma$ conocida.** $u=(x-\mu)/\sigma^2$ e $I(\mu)=1/\sigma^2$: medir con menos ruido da más información.

*Diagrama: **El *score* es una curva aleatoria.** Ocho muestras simuladas de 40 baterías con $\theta_0=1200$ (semilla 2026) dan ocho curvas $U(\theta)/n$, todas decrecientes. Cada una corta el cero en su propio $\bar x$, el EMV de esa muestra. Sobre la línea vertical $\theta_0=1200$ los ocho valores se reparten alrededor de cero: su media es cero y su dispersión es la información, $I(\theta_0)/n$ en varianza.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-8))

### Consistencia

El primer resultado dice que, en promedio, el valor verdadero es el que mejor explica los datos.

**Lema 3.18** (desigualdad de información). Bajo (R1) y (R2), si $E_{\theta_0}|\log f(X;\theta)|<\infty$ para todo $\theta$, entonces $E_{\theta_0}\log f(X;\theta)<E_{\theta_0}\log f(X;\theta_0)$ para todo $\theta\ne\theta_0$.

**Demostración · [Lema 3.18](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-desig-info).** Sea $Y=f(X;\theta)/f(X;\theta_0)$, bien definido porque bajo $\theta_0$ la variable $X$ cae en el soporte común. El logaritmo es estrictamente cóncavo, así que la desigualdad de Jensen da $E\log Y\le\log E\,Y$, con igualdad solo si $Y$ es constante con probabilidad 1. Pero

$$
E_{\theta_0}Y=\int\frac{f(x;\theta)}{f(x;\theta_0)}\,f(x;\theta_0)\,dx=\int f(x;\theta)\,dx=1,
$$

luego $E_{\theta_0}\log Y\le0$. Si fuera igual a $0$, $Y$ sería constante, y como integra 1 contra $f(\cdot\,;\theta_0)$ la constante es 1: $f(\cdot\,;\theta)=f(\cdot\,;\theta_0)$ casi en todas partes, contra (R1). Por tanto $E_{\theta_0}\log Y<0$, que es la desigualdad buscada. $\blacksquare$

∎

**Teorema 3.19** (consistencia del EMV con un número finito de parámetros posibles). Con las hipótesis del [Lema 3.18](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-desig-info), si $\Theta$ es finito, $P_{\theta_0}\bigl(\ell(\theta_0)>\ell(\theta)\text{ para todo }\theta\ne\theta_0\bigr)\to1$. En particular el EMV existe, es único con probabilidad que tiende a 1 y $\hat\theta_{\text{MV}}\xrightarrow{P}\theta_0$.

La idea: $\frac1n\bigl(\ell(\theta)-\ell(\theta_0)\bigr)$ es un promedio, y la ley de los grandes números lo lleva a un número negativo.

**Demostración · [Teorema 3.19](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-wald).** Fija $\theta\ne\theta_0$. Las variables $\log\bigl(f(X_i;\theta)/f(X_i;\theta_0)\bigr)$ son i.i.d. con media $-c_\theta<0$, por el lema. Por la ley débil de los grandes números,

$$
\frac1n\bigl(\ell(\theta)-\ell(\theta_0)\bigr)=\frac1n\sum_{i=1}^n\log\frac{f(X_i;\theta)}{f(X_i;\theta_0)}\xrightarrow{P}-c_\theta,
$$

así que $P\bigl(\ell(\theta)\ge\ell(\theta_0)\bigr)\le P\bigl(\bigl|\frac1n(\ell(\theta)-\ell(\theta_0))+c_\theta\bigr|\ge c_\theta\bigr)\to0$. Como $\Theta$ es finito, la probabilidad de que falle para algún $\theta\ne\theta_0$ es a lo sumo la suma de un número fijo de probabilidades que tienden a cero. Fuera de ese suceso, $\theta_0$ es el único maximizador, es decir, $\hat\theta_{\text{MV}}=\theta_0$; luego $P(\hat\theta_{\text{MV}}=\theta_0)\to1$, que implica la convergencia en probabilidad. $\blacksquare$

∎

Abraham Wald lo extendió en 1949 a espacios compactos, con una condición de continuidad y de dominación. Con un parámetro real, el mismo argumento aplicado a tres puntos da un resultado local que basta casi siempre.

**Teorema 3.20** (existe una raíz consistente de la ecuación de verosimilitud). Bajo (R1) a (R4) y con $E_{\theta_0}|\log f(X;\theta)|<\infty$, con probabilidad que tiende a 1 la ecuación $U(\theta)=0$ tiene una raíz $\hat\theta_n$ tal que $\hat\theta_n\xrightarrow{P}\theta_0$. Si además $\ell$ es estrictamente cóncava para toda muestra, esa raíz es el EMV, y el EMV es consistente.

**Demostración · [Teorema 3.20](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-cramer).** Sea $a>0$ con $[\theta_0-a,\theta_0+a]\subset\Theta$. El [Teorema 3.19](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-wald), aplicado al conjunto finito $\{\theta_0-a,\theta_0,\theta_0+a\}$, da que el suceso $S_n=\{\ell(\theta_0)>\ell(\theta_0-a)\text{ y }\ell(\theta_0)>\ell(\theta_0+a)\}$ tiene $P(S_n)\to1$. En $S_n$, la función continua $\ell$ alcanza su máximo sobre $[\theta_0-a,\theta_0+a]$ en un punto interior, donde $U=0$. Así, con probabilidad que tiende a 1 hay una raíz en $(\theta_0-a,\theta_0+a)$; sea $\hat\theta_n$ la más cercana a $\theta_0$ (las raíces forman un conjunto cerrado, porque $U$ es continua). Entonces $P(|\hat\theta_n-\theta_0|<a)\ge P(S_n)\to1$ para cada $a$ chico, que es la consistencia. Si $\ell$ es estrictamente cóncava, tiene a lo sumo una raíz y esa raíz es su máximo global: es el EMV. $\blacksquare$

∎

Ojo con lo que el teorema no dice: «la raíz más cercana a $\theta_0$» no se puede calcular sin conocer $\theta_0$, así que con varias raíces el teorema no dice cuál elegir. Por eso importa el caso de una sola raíz. Las log-verosimilitudes exponencial, Poisson, binomial y normal son estrictamente cóncavas en el parámetro natural; el [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) explica por qué.

*Diagrama: **La consistencia, en cuatro pasos.** De arriba abajo: Jensen da que $E_{\theta_0}\log f(X;\theta)$ es máxima en $\theta_0$ (la desigualdad de información); la ley de los grandes números lleva $\frac1n\ell(\theta)$ a esa esperanza para cada $\theta$; con finitos $\theta$, la verosimilitud de $\theta_0$ gana a todas con probabilidad que tiende a 1; con tres puntos alrededor de $\theta_0$ se obtiene una raíz de $U$ cerca de $\theta_0$. A la derecha, la hipótesis que usa cada paso: identificabilidad, soporte común, integrabilidad, continuidad de $\ell$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-6))

### Normalidad asintótica

**Teorema 3.21** (normalidad asintótica del EMV). Bajo (R1) a (R5) y con $0<I(\theta_0)<\infty$, toda raíz consistente $\hat\theta_n$ de la ecuación de verosimilitud cumple

$$
\sqrt n\,(\hat\theta_n-\theta_0)\xrightarrow{d}N\Bigl(0,\ \frac{1}{I(\theta_0)}\Bigr).\tag{3.6}
$$

La idea: un desarrollo de Taylor del *score* alrededor de $\theta_0$ escribe $\sqrt n(\hat\theta_n-\theta_0)$ como un cociente; el numerador es una suma de *scores*, normal por el teorema central del límite, y el denominador es un promedio de curvaturas, que converge a $I(\theta_0)$.

**Demostración · [Teorema 3.21](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-normalidad).** **Paso 1: Taylor.** Donde existe la raíz, $U(\hat\theta_n)=0$. Por (R4), con el resto de Lagrange de segundo orden,

$$
0=U(\theta_0)+(\hat\theta_n-\theta_0)\,U'(\theta_0)+\tfrac12(\hat\theta_n-\theta_0)^2\,U''(\theta_n^*)
$$

para algún $\theta_n^*$ entre $\theta_0$ y $\hat\theta_n$. Al despejar,

$$
\sqrt n\,(\hat\theta_n-\theta_0)=\frac{\frac{1}{\sqrt n}U(\theta_0)}{-\frac1nU'(\theta_0)-\frac12(\hat\theta_n-\theta_0)\,\frac1nU''(\theta_n^*)}.
$$

**Paso 2: el numerador.** $U(\theta_0)=\sum_iu(X_i;\theta_0)$ es suma de variables i.i.d. con media $0$ y varianza $I(\theta_0)$, por el [Lema 3.16](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-dos-expresiones). El teorema central del límite ([Probabilidades avanzadas, cap. 8](https://aaramirez.github.io/mate-probabilidades-avanzadas/08-teorema-central-del-limite.html)) da $\frac1{\sqrt n}U(\theta_0)\xrightarrow{d}N(0,I(\theta_0))$.

**Paso 3: el primer término del denominador.** $-\frac1nU'(\theta_0)=-\frac1n\sum_i\frac{\partial^2}{\partial\theta^2}\log f(X_i;\theta_0)$ es un promedio de variables i.i.d. con media $I(\theta_0)$, por la segunda expresión de [(3.5)](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#eq:inf03-dos). La ley de los grandes números da que converge en probabilidad a $I(\theta_0)$.

**Paso 4: el resto.** Si $\hat\theta_n$ está cerca de $\theta_0$, también $\theta_n^*$, y por (R5) $\bigl|\frac1nU''(\theta_n^*)\bigr|\le\frac1n\sum_iM(X_i)$, que converge en probabilidad a $E_{\theta_0}M(X)<\infty$; en particular está acotado en probabilidad. Como $\hat\theta_n-\theta_0\xrightarrow{P}0$, el producto $\frac12(\hat\theta_n-\theta_0)\frac1nU''(\theta_n^*)\xrightarrow{P}0$.

**Paso 5: Slutsky.** El denominador converge en probabilidad a $I(\theta_0)>0$ y el numerador en distribución a $N(0,I(\theta_0))$. Por el teorema de Slutsky ([Probabilidades avanzadas, cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)), el cociente converge en distribución a $N(0,I(\theta_0))/I(\theta_0)$, que es $N\bigl(0,I(\theta_0)/I(\theta_0)^2\bigr)=N\bigl(0,1/I(\theta_0)\bigr)$. $\blacksquare$

∎

El resultado lo enunció Fisher en 1925 y lo demostró con rigor Harald Cramér en su libro de 1946. En la práctica se lee así: para $n$ grande, $\hat\theta$ es aproximadamente normal, centrado en $\theta_0$, con **error estándar** (*standard error*) $1/\sqrt{nI(\hat\theta)}$, donde $\hat\theta$ reemplaza al $\theta_0$ desconocido (otro uso de Slutsky).

**Ejemplo 3.22** (errores estándar en la fábrica). **Vida.** $I(\theta)=1/\theta^2$, así que $\hat\theta\approx N(\theta,\theta^2/n)$ y el error estándar es $\hat\theta/\sqrt{40}=194{,}69$ horas. El intervalo de Wald que sale de ahí, $(849{,}8;\ 1612{,}9)$, y el exacto con la $\chi^2_{80}$ están en el [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html).

**Fallas.** $I(\lambda)=1/\lambda$, error estándar $\sqrt{\hat\lambda/n}=\sqrt{2{,}1167/60}=0{,}188$ fallas por día.

**Defectuosas.** $I(p)=1/(p(1-p))$, error estándar $\sqrt{\hat p(1-\hat p)/200}=0{,}0130$.

*Diagrama: **La normalidad asintótica, en un dibujo.** Arriba, el desarrollo de Taylor del *score* alrededor de $\theta_0$. De ahí salen dos ramas: el numerador $U(\theta_0)/\sqrt n$, suma de *scores* con media 0 y varianza $I$, va al teorema central del límite y da $N(0,I)$; el denominador $-U'(\theta_0)/n$ va a la ley de los grandes números y da $I$, y el resto de Taylor se anula por la consistencia y por (R5). Las dos ramas se juntan en Slutsky: $N(0,I)/I=N(0,1/I)$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-7))

## Cálculo numérico: Newton-Raphson y el método de *scoring*

Cuando la ecuación de verosimilitud no se resuelve a mano, como la [(3.3)](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#eq:inf03-gamma) de la gamma, se resuelve por aproximaciones sucesivas.

> **Imagínalo así.** En la oscuridad, sobre una colina, se palpa la pendiente y la curvatura del suelo bajo los pies, se imagina una cúpula con esa pendiente y esa curvatura, y se camina hasta su cima. Cerca de la cima de verdad, la cúpula se le parece y se llega casi a ella; se vuelve a palpar y se repite. Lejos, la cúpula imaginaria puede mandar al caminante fuera del mapa.

**Newton-Raphson** (*Newton-Raphson method*) reemplaza $\ell$, cerca del punto actual $\theta_k$, por su desarrollo de Taylor de segundo orden, la parábola

$$
q_k(\theta)=\ell(\theta_k)+U(\theta_k)(\theta-\theta_k)+\tfrac12U'(\theta_k)(\theta-\theta_k)^2,
$$

y salta a su vértice. Si $U'(\theta_k)<0$, la parábola abre hacia abajo y su vértice es

$$
\theta_{k+1}=\theta_k-\frac{U(\theta_k)}{U'(\theta_k)}.\tag{3.7}
$$

Es el método de Newton para la ecuación $U(\theta)=0$. Cuando arranca cerca de una raíz $\hat\theta$ con $U'(\hat\theta)\ne0$ y $U$ tiene segunda derivada continua, converge **cuadráticamente**: el error del paso siguiente es del orden del cuadrado del error actual, y el número de cifras correctas se duplica en cada paso. Lejos de la raíz no garantiza nada.

**Ejemplo 3.23** (la forma de la gamma con las 40 baterías). Para la log-verosimilitud perfil de la gamma, $U(\alpha)=n\bigl(\log\alpha-\psi(\alpha)-0{,}3998\bigr)$ y $U'(\alpha)=n\bigl(1/\alpha-\psi'(\alpha)\bigr)$, siempre negativa: el perfil es cóncavo. Desde $\alpha_0=0{,}5$ los pasos son $0{,}797;\ 1{,}123;\ 1{,}338;\ 1{,}391;\ 1{,}3939$. Desde $\alpha_0=2$: $1{,}107;\ 1{,}331;\ 1{,}391;\ 1{,}3939$. Desde $\alpha_0=3$, el primer paso cae en $\alpha_1=-0{,}635$, fuera de $\Theta$, y el método se rompe; pasa lo mismo desde cualquier $\alpha_0>2{,}726$: a la derecha el perfil es casi plano, la parábola es muy abierta y su vértice queda lejísimos. Un arranque razonable es el estimador de momentos, $\tilde\alpha=1{,}6755$, que converge en cuatro pasos.

*Diagrama: **Cada paso de Newton es el vértice de una parábola tangente.** La log-verosimilitud perfil de la forma $\alpha$ de la gamma, con las 40 baterías, entre $0{,}2$ y $4$, con su máximo en $\hat\alpha=1{,}3939$. Desde $\alpha_0=0{,}5$ se dibuja la parábola tangente (misma altura, pendiente y curvatura) y su vértice en $\alpha_1=0{,}797$; los pasos siguientes se marcan con puntos que se acercan al máximo. A la derecha, desde $\alpha_0=3$ una flecha sale del gráfico hacia $-0{,}635$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-9))

> **Laboratorio interactivo: Newton-Raphson sobre la log-verosimilitud de la gamma: mira cada paso como la parábola tangente y su vértice, y elige un punto de partida que lo haga diverger**
>
> La curva es la log-verosimilitud perfil de la forma $\alpha$ de una gamma ajustada a las 40 baterías. Elige el punto de partida $\alpha_0$ con el deslizador y pulsa «Un paso»: aparece la parábola tangente en el punto actual y su vértice, que es el punto siguiente. La lectura lleva la tabla de los pasos con $\alpha_k$ y el *score*. Busca desde qué $\alpha_0$ el primer paso sale del espacio de parámetros.
>
> La parábola tiene la misma altura, pendiente y curvatura que la curva en el punto actual. Su vértice es el paso de Newton: αₖ₊₁ = αₖ − U(αₖ)/U′(αₖ).
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-lab-3

Fisher propuso en 1925 cambiar la curvatura observada $-U'(\theta_k)$, que depende de la muestra y puede ser positiva lejos del máximo, por su valor esperado $nI(\theta_k)$, que siempre es positivo. Es el **método de *scoring*** (*Fisher scoring*):

$$
\theta_{k+1}=\theta_k+\frac{U(\theta_k)}{nI(\theta_k)}.\tag{3.8}
$$

Cerca del máximo los dos pasos casi coinciden, porque $-U'(\theta)/n\to I(\theta)$ por la ley de los grandes números; lejos, el *scoring* suele ser más estable. En la gamma perfil, $-U'(\alpha)/n=\psi'(\alpha)-1/\alpha$ no depende de los datos, y los dos métodos son el mismo. Ese es un rasgo de la familia exponencial, que se ve en el [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html).

*Diagrama: **¿Cómo se encuentra el EMV?** Un diagrama de decisión. ¿El soporte depende de $\theta$? Si sí, se mira $L$ directamente: el máximo suele estar en un estadístico de orden, como $X_{(n)}$ en la uniforme. Si no, se escribe $U$. ¿La ecuación $U=0$ tiene solución cerrada? Si sí, se resuelve y se comprueba que $U'<0$ (exponencial, Poisson, binomial, normal). Si no, se calcula: arrancar en el estimador de momentos; Newton-Raphson si la log-verosimilitud es cóncava; *scoring* si $I(\theta)$ es fácil; y siempre vigilar que el paso no salga de $\Theta$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#03-diagrama-10))

### Práctica (en la terminal): La gamma por máxima verosimilitud, a mano y con SciPy

Vas a escribir la log-verosimilitud de una gamma, maximizarla con `scipy.optimize.minimize`, comparar con `scipy.stats.gamma.fit` y con el método de los momentos, y medir en simulación cuál de los dos estimadores de la forma se equivoca más. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `gamma_verosimilitud.py` dentro de `inferencia`.

```
"""Máxima verosimilitud para una gamma: a mano con scipy.optimize.minimize, con gamma.fit y con el método de los momentos.

Uso: python gamma_verosimilitud.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats, optimize, special

# Las 40 baterías del banco de vida acelerada (horas)
vida = np.array([179, 1519, 515, 824, 1173, 1282, 1542, 22, 1094, 761,
                 2027, 3338, 1647, 538, 201, 659, 333, 1120, 436, 1261,
                 3712, 569, 1058, 67, 1543, 1440, 971, 2280, 479, 3131,
                 1190, 1120, 701, 1369, 429, 2247, 3201, 193, 2837, 246], dtype=float)

def menos_logver(par, x):
    """−ℓ(α, β) de una gamma con forma α y escala β; par = (log α, log β) para que no salgan negativos."""
    a, b = np.exp(par)
    return -np.sum((a - 1) * np.log(x) - x / b - a * np.log(b) - special.gammaln(a))

def emv_a_mano(x):
    m, v = x.mean(), x.var()
    inicio = np.log([m**2 / v, v / m])          # se arranca en el estimador de momentos
    r = optimize.minimize(menos_logver, inicio, args=(x,), method="Nelder-Mead",
                          options={"xatol": 1e-10, "fatol": 1e-10, "maxiter": 5000})
    return np.exp(r.x), -r.fun

def momentos(x):
    m, v = x.mean(), x.var()                    # varianza con divisor n
    return m**2 / v, v / m

(a_mano, b_mano), lmax = emv_a_mano(vida)
a_fit, _, b_fit = stats.gamma.fit(vida, floc=0)
a_mom, b_mom = momentos(vida)
print("Las 40 baterías")
print(f"  EMV con minimize : forma {a_mano:.4f}  escala {b_mano:8.2f}  log-verosimilitud máxima {lmax:.3f}")
print(f"  EMV con gamma.fit: forma {a_fit:.4f}  escala {b_fit:8.2f}")
print(f"  Momentos         : forma {a_mom:.4f}  escala {b_mom:8.2f}")

# Simulación: forma verdadera 2, escala 600 (media 1200), muestras chicas y grandes
rng = np.random.default_rng(2026)
reps = 2000
print("\nError cuadrático medio del estimador de la forma (la verdadera es 2)")
print("   n   momentos   verosimilitud")
guardar = {}
for n in [10, 40, 200]:
    mom, emv = np.empty(reps), np.empty(reps)
    for r in range(reps):
        x = rng.gamma(shape=2.0, scale=600.0, size=n)
        mom[r] = momentos(x)[0]
        emv[r] = stats.gamma.fit(x, floc=0)[0]
    print(f"{n:4d}   {np.mean((mom - 2)**2):8.4f}   {np.mean((emv - 2)**2):13.4f}")
    guardar[n] = (mom, emv)

mom, emv = guardar[10]
bins = np.linspace(0, 8, 61)
plt.hist(mom, bins=bins, alpha=0.5, density=True, label="momentos")
plt.hist(emv, bins=bins, alpha=0.5, density=True, label="máxima verosimilitud")
plt.axvline(2, color="k", ls="--", label="α verdadera = 2")
plt.xlabel("forma estimada con n = 10")
plt.legend()
plt.tight_layout()
plt.savefig("gamma_verosimilitud.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python gamma_verosimilitud.py
```

3. Mira las dos tablas y la figura `gamma_verosimilitud.png`. El optimizador trabaja con $(\log\alpha,\log\beta)$, que pueden ser cualquier número real, para no tener que vigilar que los parámetros sean positivos: por la invarianza, el máximo en esa escala es el mismo modelo.

**Qué observar:** con las 40 baterías, `minimize` y `gamma.fit` dan lo mismo, forma $1{,}3939$ y escala $883{,}37$, con log-verosimilitud máxima $-323{,}404$; el método de los momentos da $1{,}6755$ y $734{,}93$, bastante lejos. En la simulación, el error cuadrático medio de la forma es $4{,}13$ con momentos y $3{,}24$ con verosimilitud para $n=10$; $0{,}387$ y $0{,}249$ para $n=40$; $0{,}061$ y $0{,}037$ para $n=200$. La diferencia absoluta es mayor con muestras pequeñas, donde los dos histogramas tienen una cola larga a la derecha; la razón entre los dos errores se estabiliza cerca de 1,6, el precio de usar momentos en lugar de la verosimilitud.

> **En la práctica.** **Donde vive la verosimilitud hoy.** En SciPy, cada distribución continua tiene un método `fit` que calcula el EMV (con `floc=0` se fija el origen, como en la práctica), y `scipy.optimize.minimize` resuelve los casos a medida. En statsmodels, `GenericLikelihoodModel` maximiza una log-verosimilitud escrita a mano y da los errores estándar con la información observada, y los modelos lineales generalizados (`GLM`) se ajustan con mínimos cuadrados iterativamente reponderados, que son el *scoring* de Fisher; en R, `glm` hace lo mismo. En los ensayos de vida acelerada, la vida se modela con Weibull o lognormal y con datos censurados (baterías vivas al terminar el ensayo), y se ajusta por máxima verosimilitud. En aprendizaje automático, minimizar la entropía cruzada de un clasificador es maximizar una log-verosimilitud.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Con las fallas por día de los 60 días (media $2{,}1167$, varianza muestral $2{,}5794$), calcula los dos estimadores de momentos de $\lambda$ (con la media y con la varianza) y el EMV. ¿Cuál coincide con el EMV?

**Pista.** El EMV de una Poisson es la media muestral. Para el segundo estimador de momentos, iguala $\lambda$ a la varianza con divisor $n$.

**Solución.** Con la media: $\tilde\lambda_1=2{,}1167$. Con la varianza (divisor $n$): $\tilde\lambda_2=2{,}5794\cdot59/60=2{,}5364$; con divisor $n-1$ daría $2{,}5794$. El EMV es $\hat\lambda=\bar x=2{,}1167$, igual al primero.

**Ejercicio 3.2** ★☆☆. Con 7 defectuosas en 200, da el EMV de la razón de ventajas $p/(1-p)$ y el de la probabilidad de que un lote de 50 baterías no tenga ninguna defectuosa.

**Pista.** Invarianza: calcula $\hat p$ y aplica cada función.

**Solución.** $\hat p=0{,}035$. Razón de ventajas: $0{,}035/0{,}965=0{,}0363$. Probabilidad de cero defectuosas en 50: $(1-\hat p)^{50}=0{,}965^{50}=0{,}168$.

**Ejercicio 3.3** ★★☆. Demuestra que en el modelo $N(\mu,\sigma^2)$ con los dos parámetros desconocidos el EMV es $(\bar X,\hat\sigma^2)$ con $\hat\sigma^2=\frac1n\sum(X_i-\bar X)^2$, comprobando que es un máximo global. Calcula $\hat\sigma$ con la autonomía.

**Pista.** Para $\sigma^2$ fijo, $\sum(x_i-\mu)^2=\sum(x_i-\bar x)^2+n(\bar x-\mu)^2$. Después estudia $h(v)=-\frac n2\log v-\frac{A}{2v}$ con $A=\sum(x_i-\bar x)^2$.

**Solución.** Por la identidad de la pista, $\ell(\mu,\sigma^2)\le\ell(\bar x,\sigma^2)$ con igualdad solo en $\mu=\bar x$. Luego $h(v)=\ell(\bar x,v)$ tiene $h'(v)=-\frac n{2v}+\frac A{2v^2}$, positiva para $v<A/n$ y negativa para $v>A/n$: el máximo global está en $v=A/n=\hat\sigma^2$ (si $A>0$). Con la autonomía, $\hat\sigma^2=0{,}4745$ y $\hat\sigma=0{,}6889$ por invarianza.

**Ejercicio 3.4** ★★☆. En $U(0,\theta)$, demuestra que $E(2\bar X)=\theta$ y $\operatorname{Var}(2\bar X)=\theta^2/(3n)$, que $X_{(n)}$ tiene densidad $n x^{n-1}/\theta^n$ en $(0,\theta)$ y que $E(X_{(n)}-\theta)^2=2\theta^2/((n+1)(n+2))$.

**Pista.** $P(X_{(n)}\le x)=(x/\theta)^n$. Calcula $E X_{(n)}$ y $E X_{(n)}^2$.

**Solución.** $E X=\theta/2$ y $\operatorname{Var}X=\theta^2/12$, luego $\operatorname{Var}(2\bar X)=4\theta^2/(12n)=\theta^2/(3n)$. Derivando $(x/\theta)^n$ sale la densidad. $E X_{(n)}=\frac{n}{n+1}\theta$ y $E X_{(n)}^2=\frac n{n+2}\theta^2$, de donde $E(X_{(n)}-\theta)^2=\theta^2\bigl(\frac n{n+2}-\frac{2n}{n+1}+1\bigr)=\frac{2\theta^2}{(n+1)(n+2)}$.

**Ejercicio 3.5** ★★☆. Calcula la información de Fisher de la Bernoulli con las dos expresiones del [Lema 3.16](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-dos-expresiones) y de la geométrica $P(X=k)=p(1-p)^{k-1}$, $k\ge1$.

**Pista.** En la geométrica, $\partial^2\log f/\partial p^2=-\frac1{p^2}-\frac{k-1}{(1-p)^2}$ y $E(X-1)=(1-p)/p$.

**Solución.** Bernoulli: $\partial^2\log f/\partial p^2=-\frac x{p^2}-\frac{1-x}{(1-p)^2}$, con esperanza $-\frac1p-\frac1{1-p}=-\frac1{p(1-p)}$; con la varianza del *score* sale lo mismo (ejemplo del texto). Geométrica: $I(p)=\frac1{p^2}+\frac{(1-p)/p}{(1-p)^2}=\frac1{p^2}+\frac1{p(1-p)}=\frac1{p^2(1-p)}$.

**Ejercicio 3.6** ★★☆. La vida de una batería sigue una Weibull con forma $k$ conocida y escala $\eta$: $f(x;\eta)=\frac k\eta\bigl(\frac x\eta\bigr)^{k-1}e^{-(x/\eta)^k}$. Encuentra el EMV de $\eta$ y di qué pasa con $k=1$.

**Pista.** Deriva $\ell(\eta)=n\log k-nk\log\eta+(k-1)\sum\log x_i-\eta^{-k}\sum x_i^k$.

**Solución.** $U(\eta)=-\frac{nk}\eta+k\eta^{-k-1}\sum x_i^k=0$ da $\hat\eta=\bigl(\frac1n\sum x_i^k\bigr)^{1/k}$, y $U$ pasa de positiva a negativa, así que es el máximo. Con $k=1$ es la exponencial de media $\eta$ y $\hat\eta=\bar x$.

**Ejercicio 3.7** ★★★. En $U(0,\theta)$, demuestra que $X_{(n)}\xrightarrow{P}\theta$ y que $n(\theta-X_{(n)})\xrightarrow{d}\text{Exp}$ de media $\theta$. ¿Por qué esto no contradice el [Teorema 3.21](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html#inf03-normalidad)?

**Pista.** $P(\theta-X_{(n)}>t)=(1-t/\theta)^n$ para $0<t<\theta$, y $(1-x/n)^n\to e^{-x}$.

**Solución.** $P(|X_{(n)}-\theta|>\varepsilon)=(1-\varepsilon/\theta)^n\to0$. Para $t>0$ fijo y $n>t/\theta$, $P(n(\theta-X_{(n)})>t)=(1-\frac{t}{n\theta})^n\to e^{-t/\theta}$, la cola de una exponencial de media $\theta$. La escala es $n$ y no $\sqrt n$, y el límite no es normal. No hay contradicción porque la uniforme viola (R2): el soporte $(0,\theta)$ depende de $\theta$.

**Ejercicio 3.8** ★★★. Para la Cauchy de posición $f(x;\theta)=\frac{1}{\pi(1+(x-\theta)^2)}$, calcula el *score* de una observación y demuestra que $I(\theta)=1/2$. Explica por qué Newton-Raphson puede fallar aunque el EMV sea consistente, y qué ventaja tiene aquí el *scoring*.

**Pista.** $u=\frac{2(x-\theta)}{1+(x-\theta)^2}$. Usa $\int_{-\infty}^\infty\frac{v^2}{(1+v^2)^3}\,dv=\frac\pi8$.

**Solución.** $I(\theta)=E u^2=\frac4\pi\int\frac{v^2}{(1+v^2)^3}dv=\frac4\pi\cdot\frac\pi8=\frac12$. La log-verosimilitud de la Cauchy no es cóncava: tiene varios máximos locales y zonas donde $U'>0$, y allí el paso de Newton va hacia un mínimo o lejos. El *scoring* usa $nI=n/2>0$ siempre, de modo que cada paso sube en la dirección del *score*; arrancado en la mediana muestral, que ya es consistente, un solo paso da un estimador asintóticamente tan bueno como el EMV.

## Con la IA

### Prompt para la IA: Elige el método de estimación

```
Dame cinco modelos de una sola variable (por ejemplo, Pareto con escala conocida, uniforme en $(\theta,2\theta)$, beta con un parámetro, Poisson truncada en cero, Rayleigh) sin decirme nada más. Para cada uno yo escribiré el estimador de momentos y el EMV, o diré por qué el EMV no tiene fórmula cerrada o está en un estadístico de orden. Corrígeme con la cuenta y dime en cuál de los cinco el método de los momentos puede dar un valor imposible.
```

### Prompt para la IA: Revisa mi demostración de la normalidad asintótica

```
Te voy a pasar mi demostración de que el EMV es asintóticamente normal. Revisa que diga dónde usa cada condición de regularidad, que el desarrollo de Taylor tenga el resto bien acotado, que el numerador use el teorema central del límite con media cero y varianza $I(\theta_0)$, que el denominador use la segunda expresión de la información, y que el paso final cite Slutsky. Señala el primer error sin darme la demostración completa.
```

## La idea clave

Un estimador es una regla que convierte cualquier muestra en un número. El método de los momentos iguala los momentos del modelo con los de la muestra: es simple y consistente, pero no siempre único y a veces da valores imposibles. La verosimilitud lee la densidad conjunta como función del parámetro con los datos fijos, y el EMV es su máximo: invariante ante reparametrizaciones, consistente porque, por Jensen y la ley de los grandes números, en promedio el valor verdadero es el que mejor explica los datos, y asintóticamente normal con varianza $1/(nI(\theta))$, donde la información de Fisher es a la vez la varianza del *score* y la curvatura media de la log-verosimilitud. Cuando no hay fórmula, Newton-Raphson y el *scoring* la calculan. **El estimador de máxima verosimilitud es el valor del parámetro que hace más probable lo que se observó.**

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un estimador y una estimación?**
  Respuesta: El estimador es una función de la muestra aleatoria, una variable aleatoria con distribución; la estimación es su valor en la muestra observada, un número.
- **¿Por qué el método de los momentos da dos estimadores distintos para la Poisson?**
  Respuesta: Porque la media y la varianza de la Poisson valen las dos $\lambda$, y se puede igualar cualquiera de las dos: 2,1167 o 2,58 con las fallas.
- **¿Por qué la verosimilitud no es una densidad en $\theta$?**
  Respuesta: Porque es la densidad de los datos leída como función del parámetro: no tiene por qué integrar 1 sobre $\Theta$, y solo importan los cocientes entre valores de $\theta$.
- **¿Cuál es el EMV de $\theta$ en $U(0,\theta)$ y por qué no sale de la ecuación de verosimilitud?**
  Respuesta: $X_{(n)}$: la verosimilitud es cero a su izquierda y decreciente a su derecha, así que el máximo está en un salto donde no hay derivada.
- **¿Qué dice la invarianza del EMV?**
  Respuesta: Que si $\hat\theta$ es el EMV de $\theta$, $g(\hat\theta)$ es el EMV de $g(\theta)$ para cualquier función $g$.
- **¿Cuáles son las dos expresiones de la información de Fisher?**
  Respuesta: La varianza del *score*, $E[(\partial\log f/\partial\theta)^2]$, y menos la esperanza de la segunda derivada, $-E[\partial^2\log f/\partial\theta^2]$.
- **¿Cuál es el error estándar asintótico del EMV de la vida media con las 40 baterías?**
  Respuesta: $\hat\theta/\sqrt{40}=194{,}69$ horas, porque $I(\theta)=1/\theta^2$.
- **¿En qué se diferencian Newton-Raphson y el *scoring*?**
  Respuesta: Newton usa la curvatura observada $-U'(\theta)$; el *scoring* usa la esperada $nI(\theta)$, siempre positiva.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué estima el EMV cuando el modelo está mal especificado, y qué es la varianza «sándwich» de White?
   Pista: busca «misspecified model maximum likelihood White 1982 sandwich estimator».
2. ¿Cómo funciona el algoritmo EM (*expectation-maximization*) y en qué problemas reemplaza a Newton-Raphson?
   Pista: busca «expectation maximization algorithm Dempster Laird Rubin 1977».
3. ¿Cómo se escribe la verosimilitud con datos censurados en un ensayo de vida de baterías?
   Pista: busca «likelihood right censored data Weibull reliability».
4. ¿Por qué la verosimilitud de una mezcla de normales no está acotada y qué se hace en la práctica?
   Pista: busca «Gaussian mixture unbounded likelihood degenerate solutions».
5. ¿Qué es el estimador de Hodges y qué enseña sobre la eficiencia asintótica?
   Pista: busca «Hodges superefficient estimator».

## Para saber más

### Para saber más

- [Maximum likelihood estimation](https://en.wikipedia.org/wiki/Maximum_likelihood_estimation) · definición, propiedades asintóticas e historia del EMV, en inglés
- [Method of moments (statistics)](https://en.wikipedia.org/wiki/Method_of_moments_%28statistics%29) · el método de Pearson con ejemplos y sus ventajas y defectos, en inglés
- [Fisher information](https://en.wikipedia.org/wiki/Fisher_information) · las dos expresiones, el caso vectorial y la relación con Cramér-Rao, en inglés
- [Scoring algorithm](https://en.wikipedia.org/wiki/Scoring_algorithm) · el método de scoring de Fisher y su relación con Newton-Raphson, en inglés
- [scipy.stats.rv_continuous.fit](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.rv_continuous.fit.html) · el EMV de cualquier distribución continua de SciPy, con parámetros fijos, en inglés
- [Ronald Fisher en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Fisher/) · el estadístico que creó la verosimilitud, la información y la suficiencia, en inglés

---

# Propiedades de los estimadores, suficiencia y familia exponencial

*El capítulo anterior fabricó estimadores; este los compara y aprende a resumir la muestra. Un estimador puede acertar en promedio y bailar mucho, o equivocarse siempre un poco hacia el mismo lado: el **error cuadrático medio** suma las dos fallas. Después viene una pregunta más profunda: de los 200 resultados de una inspección, ¿qué hace falta guardar para estimar la proporción de defectuosas? Basta un número, el total. Ese número es un **estadístico suficiente**, y el teorema de factorización de Fisher-Neyman dice cómo encontrarlo. La **familia exponencial** reúne casi todos los modelos del curso y tiene suficientes que se leen del exponente, y la **completitud** prepara el camino al mejor estimador insesgado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) la misma muestra de 40 baterías dio tres estimaciones distintas de la vida media: 1231,35 con la media, 1597,1 con la mediana y 880 con el mínimo. Para elegir entre recetas hace falta un criterio, y la primera mitad de este capítulo lo da: sesgo, varianza, error cuadrático medio y consistencia. La segunda mitad pregunta qué parte de la muestra lleva la información sobre el parámetro. La respuesta, la suficiencia, es la herramienta que el [cap. 5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html) usa para construir los estimadores óptimos. Se usan el teorema de Fisher y la distribución de $(n-1)S^2/\sigma^2$ del [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html).

## Insesgamiento, varianza y el error cuadrático medio

> **Imagínalo así.** Cuatro tiradores disparan a una diana. El primero agrupa todos los tiros en el centro. El segundo los reparte por toda la diana, pero en promedio están en el centro. El tercero los agrupa muy juntos, pero un poco a la izquierda. El cuarto los dispersa y además está corrido. Al segundo le sobra dispersión; al tercero, puntería. El error cuadrático medio cuenta las dos cosas a la vez, y puede pasar que el tercero, sesgado pero muy firme, quede más cerca del centro que el segundo.

**Definición 4.1** (sesgo y error cuadrático medio). Sea $\hat\theta$ un estimador de $\theta$ con $E_\theta\hat\theta^2<\infty$. Su **sesgo** (*bias*) es $\operatorname{sesgo}_\theta(\hat\theta)=E_\theta\hat\theta-\theta$, y $\hat\theta$ es **insesgado** (*unbiased*) si el sesgo vale cero para todo $\theta\in\Theta$. Su **error cuadrático medio** (ECM, *mean squared error*) es $\operatorname{ECM}_\theta(\hat\theta)=E_\theta(\hat\theta-\theta)^2$.

**Proposición 4.2** (descomposición del error cuadrático medio). $\operatorname{ECM}_\theta(\hat\theta)=\operatorname{Var}_\theta(\hat\theta)+\operatorname{sesgo}_\theta(\hat\theta)^2$.

**Demostración · [Proposición 4.2](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-ecm).** Sea $m=E_\theta\hat\theta$. Entonces $\hat\theta-\theta=(\hat\theta-m)+(m-\theta)$ y

$$
E_\theta(\hat\theta-\theta)^2=E_\theta(\hat\theta-m)^2+2(m-\theta)\,E_\theta(\hat\theta-m)+(m-\theta)^2.
$$

El término del medio vale cero porque $E_\theta(\hat\theta-m)=0$; el primero es la varianza y el último, el sesgo al cuadrado. $\blacksquare$

∎

Un estimador insesgado tiene ECM igual a su varianza. Pero el insesgamiento no se conserva al transformar, y a veces es imposible.

**Ejemplo 4.3** (sesgos en la fábrica). **La vida media.** $E\bar X=\theta$: $\bar X$ es insesgado para la vida media, con ECM $\theta^2/n$.

**La tasa.** $\sum X_i$ es gamma con forma $n$ y media $n\theta$, y un cálculo directo con su densidad da $E(1/\sum X_i)=\frac{1}{(n-1)\theta}$ para $n\ge2$. Así $E(1/\bar X)=\frac{n}{n-1}\lambda$: el EMV (estimador de máxima verosimilitud) de la tasa la sobrestima un $2{,}6\,\%$ con $n=40$. El estimador $\frac{n-1}{\sum X_i}$ es insesgado y con las 40 baterías da $39/49\,254=7{,}918\cdot10^{-4}$, frente al EMV $8{,}121\cdot10^{-4}$.

**Una cantidad sin insesgado.** Con $X\sim\text{Bin}(n,p)$, toda esperanza $E_pg(X)=\sum_k g(k)\binom nkp^k(1-p)^{n-k}$ es un polinomio en $p$ de grado a lo sumo $n$. La función $1/p$ no es un polinomio, así que **no existe** ningún estimador insesgado de $1/p$, el número esperado de baterías que hay que revisar hasta la primera defectuosa.

El ejemplo central es la varianza. Con divisor $n-1$, $S^2$ es insesgado ([cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html)); con divisor $n$, el EMV $\hat\sigma^2$ del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) está sesgado hacia abajo. ¿Cuál se equivoca menos?

**Proposición 4.4** (el mejor divisor de la varianza en una normal). Sea $X_1,\dots,X_n$ una muestra de $N(\mu,\sigma^2)$, $n\ge2$, y $\hat\sigma^2_d=\frac1d\sum(X_i-\bar X)^2$ con $d>0$. Entonces

$$
\frac{\operatorname{ECM}(\hat\sigma^2_d)}{\sigma^4}=\frac{2(n-1)}{d^2}+\Bigl(\frac{n-1}{d}-1\Bigr)^2,\tag{4.1}
$$

y entre todos los $d>0$ el mínimo está en $d=n+1$.

La idea: por el teorema de Fisher la suma de cuadrados es $\sigma^2$ por una $\chi^2_{n-1}$, cuya media y varianza se conocen; el resto es minimizar una parábola en $1/d$.

**Demostración · [Proposición 4.4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-divisor).** Por el teorema de Fisher ([cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html)), $Q=\sum(X_i-\bar X)^2=\sigma^2W$ con $W\sim\chi^2_{n-1}$, que tiene media $n-1$ y varianza $2(n-1)$. Luego $E\hat\sigma^2_d=\sigma^2(n-1)/d$ y $\operatorname{Var}\hat\sigma^2_d=2(n-1)\sigma^4/d^2$, y la [Proposición 4.2](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-ecm) da [(4.1)](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#eq:inf04-divisor). Con $u=1/d$, el lado derecho es $\varphi(u)=2(n-1)u^2+((n-1)u-1)^2$, una parábola que abre hacia arriba, con

$$
\varphi'(u)=4(n-1)u+2(n-1)\bigl((n-1)u-1\bigr)=2(n-1)\bigl((n+1)u-1\bigr),
$$

que se anula solo en $u=1/(n+1)$. $\blacksquare$

∎

**Ejemplo 4.5** (La fábrica: la varianza de la autonomía). Celdas Ejemplo mide la autonomía de una carga en 20 baterías; la suma de cuadrados es $Q=9{,}4907$. Los tres estimadores dan $S^2=Q/19=0{,}4995$, $\hat\sigma^2=Q/20=0{,}4745$ y $Q/21=0{,}4519$. Con $\sigma^2=0{,}81$, el valor nominal del proceso, la fórmula [(4.1)](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#eq:inf04-divisor) da ECM $0{,}0691$, $0{,}0640$ y $0{,}0625$. El insesgado es el peor de los tres: achicar un poco el estimador baja más la varianza de lo que sube el sesgo al cuadrado.

> **Laboratorio interactivo: Sesgo contra varianza: mueve el divisor de la varianza muestral (n − 1, n, n + 1) y mira el error cuadrático medio de cada uno**
>
> Elige la población (la autonomía normal $N(12;0{,}81)$ o la vida exponencial de media 1200) y el tamaño $n$. Con semilla 2026 se simulan 20 000 muestras. Arriba, el ECM exacto de $Q/d$ en función del divisor $d$, en unidades de $\sigma^4$, con los tres divisores marcados y su ECM simulado encima. Abajo, el histograma del estimador del divisor que elijas, dividido por $\sigma^2$, con la línea del valor verdadero y la de su media. Con la exponencial, mira dónde queda el mejor divisor.
>
> Arriba: ECM(Q/d)/σ⁴ para cada divisor d, con Q = Σ(Xᵢ − X̄)². Abajo: el estimador elegido en unidades de σ², así que el valor verdadero es 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-lab-1

*Diagrama: **Sesgo y varianza en cuatro dianas.** Una cuadrícula de dos por dos con dianas y veinte tiros en cada una. Arriba a la izquierda, insesgado y con poca varianza: los tiros apretados en el centro. Arriba a la derecha, insesgado con mucha varianza: dispersos alrededor del centro. Abajo a la izquierda, sesgado con poca varianza: apretados pero corridos. Abajo a la derecha, sesgado con mucha varianza. Bajo cada diana, su sesgo al cuadrado, su varianza y su ECM.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-1))

*Diagrama: **El ECM es la suma de dos curvas.** Para la autonomía con $n=20$, en función del divisor $d$ entre 14 y 30, en unidades de $\sigma^4$: la varianza $2(n-1)/d^2$, que baja; el sesgo al cuadrado $((n-1)/d-1)^2$, que vale cero en $d=19$ y sube a los dos lados, y su suma, el ECM, con el mínimo en $d=21$. Tres marcas en $d=19$, 20 y 21 con sus valores: 0,1053; 0,0975 y 0,0952.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-2))

*Diagrama: **Tres estimadores de la varianza, tres densidades.** Con $n=5$ y $\sigma^2=1$, las densidades de $Q/4$, $Q/5$ y $Q/6$, donde $Q\sim\chi^2_4$. La línea vertical $\sigma^2=1$ cae en la media de la primera; las otras dos tienen medias $0{,}8$ y $0{,}667$, más a la izquierda, pero son más angostas. Rótulos con el ECM de cada una: 0,500; 0,360 y 0,333.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-3))

## Consistencia: el estimador que se acerca al parámetro con más datos

El ECM se calcula para un $n$ fijo. La consistencia mira qué pasa cuando $n$ crece: un estimador razonable debería quedar cada vez más cerca del parámetro.

**Definición 4.6** (consistencia). Una sucesión de estimadores $\hat\theta_n$, uno por cada tamaño de muestra, es **consistente** (*consistent*) para $\theta$ si $\hat\theta_n\xrightarrow{P}\theta$ para todo $\theta\in\Theta$, es decir, si $P_\theta(|\hat\theta_n-\theta|>\varepsilon)\to0$ para todo $\varepsilon>0$ y todo $\theta$. Si la convergencia es casi segura, se dice **fuertemente consistente**.

**Proposición 4.7** (ECM que tiende a cero implica consistencia). Si $\operatorname{ECM}_\theta(\hat\theta_n)\to0$ para todo $\theta$, entonces $\hat\theta_n$ es consistente. En particular, basta que el sesgo y la varianza tiendan a cero.

**Demostración · [Proposición 4.7](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-ecm-consistencia).** Por la desigualdad de Markov aplicada a la variable no negativa $(\hat\theta_n-\theta)^2$,

$$
P_\theta(|\hat\theta_n-\theta|>\varepsilon)\le P_\theta\bigl((\hat\theta_n-\theta)^2\ge\varepsilon^2\bigr)\le\frac{E_\theta(\hat\theta_n-\theta)^2}{\varepsilon^2}=\frac{\operatorname{ECM}_\theta(\hat\theta_n)}{\varepsilon^2}\to0.
$$

La segunda afirmación sale de la [Proposición 4.2](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-ecm): si el sesgo y la varianza tienden a cero, también su suma. $\blacksquare$

∎

La condición es suficiente, no necesaria: un estimador puede ser consistente con ECM infinito para todo $n$, si una cola pesada con probabilidad cada vez menor le da segundo momento infinito. Para la consistencia hay otra herramienta: si $\hat\theta_n\xrightarrow{P}\theta$ y $g$ es continua en $\theta$, entonces $g(\hat\theta_n)\xrightarrow{P}g(\theta)$ ([Probabilidades avanzadas, cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)). La consistencia del EMV, que pide un argumento propio, se demostró en el [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html).

**Ejemplo 4.8** (consistentes e inconsistentes en la fábrica). **$\bar X$ y $S^2$.** $\operatorname{ECM}(\bar X)=\theta^2/n\to0$. En la normal, $\operatorname{Var}S^2=2\sigma^4/(n-1)\to0$; también los divisores $n$ y $n+1$ son consistentes, porque su sesgo tiende a cero.

**La tasa.** $1/\bar X$ es consistente para $\lambda$, por la continuidad de $t\mapsto1/t$ en $\theta>0$, aunque sea sesgado para todo $n$.

**El mínimo.** En la exponencial de media $\theta$, $nX_{(1)}$ es exactamente exponencial de media $\theta$ para todo $n$ ([cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html)): es insesgado, pero su ECM es $\theta^2$ sin importar $n$, y $P(|nX_{(1)}-\theta|>\theta/2)$ es siempre $1-e^{-0{,}5}+e^{-1{,}5}=0{,}617$. Usa una sola batería, la que murió primero, y no mejora con más datos. El 880 del capítulo anterior era una mala receta.

*Diagrama: **Un estimador consistente se amontona.** Las densidades exactas de $\bar X$ con baterías exponenciales de media 1200 para $n=5$, 20 y 80 (gammas de forma $n$), cada vez más altas y angostas alrededor de 1200. La franja $1200\pm200$ está sombreada, con la probabilidad de caer dentro: 0,288; 0,546 y 0,866. Una cuarta curva, punteada, es la de $nX_{(1)}$: la exponencial de media 1200, la misma para todo $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-4))

## Estadísticos suficientes: toda la información de la muestra en pocos números

> **Imagínalo así.** Un inspector revisa 200 baterías y anota, una por una, si salió buena o defectuosa. Al jefe de calidad solo le interesa la proporción de defectuosas. ¿Necesita la planilla completa, con el orden en que aparecieron las fallas? Si las baterías son independientes y todas tienen la misma probabilidad de fallar, no: una vez que sabe que hubo 7 defectuosas, saber en qué lugares cayeron no le dice nada más sobre la proporción, porque cualquier ubicación de las 7 era igual de probable. El total resume todo.

**Definición 4.9** (estadístico suficiente). Un estadístico $T=T(X)$ es **suficiente** (*sufficient*) para $\theta$ si la distribución condicional de la muestra $X$ dado $T=t$ no depende de $\theta$, para todo $t$.

La definición dice que, una vez conocido $T$, el resto de la muestra es ruido puro: su distribución es la misma para cualquier $\theta$, y por eso no puede decir nada del parámetro. Con $T$ y un generador de azar se puede fabricar una muestra falsa con exactamente la misma distribución que la verdadera, sin conocer $\theta$. Fisher introdujo la idea en 1920 y le dio nombre en 1922.

**Ejemplo 4.10** (La fábrica: las 7 defectuosas). Sean $X_1,\dots,X_n$ independientes con distribución de Bernoulli de parámetro $p$ y $T=\sum X_i$. Para una secuencia $x$ de ceros y unos con $\sum x_i=t$,

$$
P_p(X=x\mid T=t)=\frac{P_p(X=x)}{P_p(T=t)}=\frac{p^t(1-p)^{n-t}}{\binom ntp^t(1-p)^{n-t}}=\frac1{\binom nt},
$$

que no depende de $p$: dado el total, las $\binom nt$ ubicaciones de las defectuosas son equiprobables. En la inspección, con 7 defectuosas en 200, cada una de las $\binom{200}{7}\approx2{,}28\cdot10^{12}$ ubicaciones tiene la misma probabilidad. La planilla no agrega nada al 7.

*Diagrama: **Dado el total, el orden no dice nada.** Las seis secuencias de cuatro inspecciones con dos defectuosas, dibujadas como filas de cuatro círculos con dos rellenos. A la izquierda, sus probabilidades con $p=0{,}03$ (cada una $0{,}03^2\cdot0{,}97^2=0{,}000847$) y a la derecha con $p=0{,}5$ (cada una $0{,}0625$). Dividiendo por $P(T=2)$ en cada columna, las seis valen $1/6$ en las dos: la distribución condicional es la misma para todo $p$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-5))

**Ejemplo 4.11** (las fallas por día). Sean $X_1,\dots,X_n$ independientes de Poisson con media $\lambda$ y $T=\sum X_i\sim\text{Poisson}(n\lambda)$. Para $\sum x_i=t$,

$$
P_\lambda(X=x\mid T=t)=\frac{\prod_ie^{-\lambda}\lambda^{x_i}/x_i!}{e^{-n\lambda}(n\lambda)^t/t!}=\frac{t!}{x_1!\cdots x_n!}\Bigl(\frac1n\Bigr)^t,
$$

la multinomial que reparte $t$ fallas entre $n$ días con probabilidad $1/n$ cada uno, sin $\lambda$. Las 127 fallas de los 60 días resumen todo lo que los conteos dicen de $\lambda$.

> **Laboratorio interactivo: Dos muestras con la misma suma: mira que la verosimilitud de la Poisson es la misma curva para las dos**
>
> Escribe dos muestras de fallas por día, A y B, con el mismo número de días. Arriba se dibujan sus verosimilitudes $L(\lambda)$, que tienen alturas distintas; abajo, las verosimilitudes relativas $L(\lambda)/L(\hat\lambda)$. El botón «Otra B con la misma suma» reparte el total de A entre los días al azar, con semilla, como manda la distribución condicional. La lectura da las sumas, los EMV y el cociente $L_A(\lambda)/L_B(\lambda)$ en tres valores de $\lambda$: si las sumas coinciden, es el mismo número en los tres.
>
> Arriba, L(λ) de cada muestra dividida por el máximo de la de A. Abajo, cada una dividida por su propio máximo. Si las sumas son iguales, abajo se ve una sola curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-lab-2

## El teorema de factorización de Fisher-Neyman

Comprobar la definición exige calcular una distribución condicional, y antes hay que adivinar $T$. El teorema de factorización hace las dos cosas a la vez: basta mirar la forma de la densidad conjunta.

**Teorema 4.12** (factorización de Fisher-Neyman). Sea $f(x;\theta)$ la función de masa conjunta de la muestra. $T(X)$ es suficiente para $\theta$ si y solo si existen funciones $g(t;\theta)\ge0$ y $h(x)\ge0$ tales que, para todo $x$ y todo $\theta$,

$$
f(x;\theta)=g\bigl(T(x);\theta\bigr)\,h(x).\tag{4.2}
$$

La idea: el parámetro y los datos solo se tocan a través de $T$. Si es así, al condicionar a $T$ el factor con $\theta$ se cancela; y si la condicional no depende de $\theta$, ella misma es el factor $h$.

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-factorizacion).** Se hace en el caso discreto. Para cada valor $t$ de $T$, sea $A_t=\{y:T(y)=t\}$.

**Si $T$ es suficiente, la densidad se factoriza.** Sea $x$ con $T(x)=t$. Como $\{X=x\}\subset\{T=t\}$,

$$
f(x;\theta)=P_\theta(X=x)=P_\theta(T=t)\,P_\theta(X=x\mid T=t)
$$

si $P_\theta(T=t)>0$. Por la suficiencia, el segundo factor no depende de $\theta$; llámalo $h(x)$ (si $P_\theta(T=t)=0$ para todo $\theta$, pon $h(x)=0$). Con $g(t;\theta)=P_\theta(T=t)$ queda $f(x;\theta)=g(T(x);\theta)h(x)$; cuando $P_\theta(T=t)=0$ los dos lados valen cero.

**Si la densidad se factoriza, $T$ es suficiente.** Fija $t$ y $\theta$ con $P_\theta(T=t)>0$. Si $T(x)\ne t$, $P_\theta(X=x\mid T=t)=0$, que no depende de $\theta$. Si $T(x)=t$,

$$
P_\theta(X=x\mid T=t)=\frac{f(x;\theta)}{\sum_{y\in A_t}f(y;\theta)}=\frac{g(t;\theta)\,h(x)}{\sum_{y\in A_t}g(t;\theta)\,h(y)}=\frac{h(x)}{\sum_{y\in A_t}h(y)},
$$

porque todos los $y\in A_t$ tienen $T(y)=t$ y el factor $g(t;\theta)>0$ se cancela. El resultado no depende de $\theta$. $\blacksquare$

∎

En el caso continuo el enunciado es el mismo con densidades; la demostración necesita distribuciones condicionales en sentido general y la dieron Paul Halmos y Leonard Savage en 1949. Fisher usó la factorización en 1922 y Jerzy Neyman la demostró en 1935.

*Diagrama: **La factorización en las dos direcciones.** A la izquierda, de arriba abajo: $T$ suficiente; $f(x;\theta)=P_\theta(T=t)\cdot P(X=x\mid T=t)$; el primer factor es $g$ y el segundo, sin $\theta$, es $h$. A la derecha: $f=g(T;\theta)h$; la condicional es $g\,h(x)/\sum_{A_t}g\,h(y)$; $g$ sale del cociente y queda $h(x)/\sum_{A_t}h(y)$, sin $\theta$. Al centro, la flecha doble «si y solo si».* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-7))

**Ejemplo 4.13** (cuatro factorizaciones). **Poisson.** $f(x;\lambda)=e^{-n\lambda}\lambda^{\sum x_i}\cdot\frac{1}{\prod x_i!}$: $g(t;\lambda)=e^{-n\lambda}\lambda^t$ con $T=\sum X_i$ y $h(x)=1/\prod x_i!$.

**Normal.** Con $\sum(x_i-\mu)^2=\sum x_i^2-2\mu\sum x_i+n\mu^2$,

$$
f(x;\mu,\sigma^2)=\underbrace{\sigma^{-n}\exp\Bigl(-\frac{\sum x_i^2-2\mu\sum x_i+n\mu^2}{2\sigma^2}\Bigr)}_{g(T;\,\mu,\sigma^2)}\cdot\underbrace{(2\pi)^{-n/2}}_{h(x)},
$$

y $T=(\sum X_i,\sum X_i^2)$ es suficiente para $(\mu,\sigma^2)$; también lo es $(\bar X,S^2)$, que es una función biyectiva de $T$.

**Gamma con forma $\alpha$ y escala $\beta$.** $f=\Gamma(\alpha)^{-n}\beta^{-n\alpha}\bigl(\prod x_i\bigr)^{\alpha-1}e^{-\sum x_i/\beta}$, con $T=(\sum X_i,\sum\log X_i)$ y $h=1$. Es lo que usó la ecuación de verosimilitud de la gamma en el [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html): solo aparecían $\bar x$ y el promedio de los logaritmos.

**Uniforme $U(0,\theta)$.** $f=\theta^{-n}\mathbf 1\{x_{(n)}\le\theta\}\cdot\mathbf 1\{x_{(1)}\ge0\}$, con $T=X_{(n)}$. El indicador del soporte es parte de la densidad y no se puede olvidar: es él quien pone a $X_{(n)}$ como suficiente.

Una consecuencia inmediata: si $T$ es suficiente, la verosimilitud es $L(\theta;x)=g(T(x);\theta)h(x)$, y el EMV, que maximiza $g(T(x);\cdot)$, es función de $T$. Dos muestras con el mismo $T$ tienen verosimilitudes proporcionales, como en el laboratorio de la Poisson.

> **Laboratorio interactivo: Factorización paso a paso: elige normal, Poisson, gamma o uniforme y mira cómo la densidad conjunta se separa en un factor que depende del parámetro y otro que no**
>
> Elige la familia y avanza con «Paso siguiente»: el producto de las densidades, los exponentes juntados, el factor $g(T;\theta)$ y el factor $h(x)$ marcados con llaves, y el estadístico suficiente. Debajo, una muestra simulada con semilla 2026 y su log-verosimilitud relativa calculada de dos maneras: con los $n$ datos (puntos) y solo con $T$ a través de $g$ (curva). Pulsa «Otra muestra» y mira que las dos coinciden siempre.
>
> Puntos: Σ log f(xᵢ; θ) con los diez datos. Curva: log g(T(x); θ), que solo usa el suficiente. Las dos se restan su máximo, y así el factor h(x) desaparece.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-lab-3

## Suficiencia minimal

La muestra entera es suficiente (la condicional de $X$ dada $X$ es una masa en un punto, sin $\theta$), y no resume nada. Interesa el suficiente que más comprime.

> **Imagínalo así.** Un estadístico agrupa las muestras posibles en clases: las que dan el mismo valor de $T$. La muestra entera pone cada punto en su propia clase; el total de defectuosas junta todas las secuencias con el mismo número de unos. Agrupar más es resumir más. El suficiente minimal es la agrupación más gruesa que todavía no mezcla muestras que digan cosas distintas del parámetro.

**Definición 4.14** (suficiente minimal). Un estadístico suficiente $T$ es **minimal** (*minimal sufficient*) si es función de cualquier otro estadístico suficiente: para todo suficiente $S$ existe $\varphi$ con $T=\varphi(S)$.

*Diagrama: **Tres maneras de agrupar las ocho muestras de tres inspecciones.** Las ocho secuencias de ceros y unos, de 000 a 111, en una fila. Primera fila de agrupación: cada una en su caja (la muestra entera, suficiente pero no minimal). Segunda: cuatro cajas según el total, 0, 1, 2 o 3 (suficiente minimal). Tercera: dos cajas, total menor que 2 o al menos 2, que mezcla 001 con 000 aunque su verosimilitud tenga otra forma: no es suficiente.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-6))

**Teorema 4.15** (criterio del cociente). Supón que todas las $f(\cdot\,;\theta)$ tienen el mismo soporte $\mathcal X$ y que $T$ cumple, para todos $x,y\in\mathcal X$: el cociente $f(x;\theta)/f(y;\theta)$ no depende de $\theta$ si y solo si $T(x)=T(y)$. Entonces $T$ es suficiente minimal.

La idea: dos muestras con el mismo $T$ tienen verosimilitudes proporcionales, y eso da la factorización; cualquier suficiente que las junte también las hace proporcionales, y por eso ya las había juntado $T$.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-criterio-minimal).** **Suficiencia.** Para cada valor $t$ del rango de $T$ elige una muestra fija $x_t$ con $T(x_t)=t$. Para $x\in\mathcal X$, sea $t=T(x)$; como $T(x)=T(x_t)$, la hipótesis dice que $h(x)=f(x;\theta)/f(x_t;\theta)$ no depende de $\theta$. Entonces $f(x;\theta)=f(x_t;\theta)\,h(x)=g(T(x);\theta)\,h(x)$ con $g(t;\theta)=f(x_t;\theta)$, y por el [Teorema 4.12](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-factorizacion) $T$ es suficiente.

**Minimalidad.** Sea $S$ suficiente. Por la factorización, $f(x;\theta)=\tilde g(S(x);\theta)\tilde h(x)$, con $\tilde h>0$ en $\mathcal X$ porque $f>0$ ahí. Si $S(x)=S(y)$,

$$
\frac{f(x;\theta)}{f(y;\theta)}=\frac{\tilde g(S(x);\theta)\,\tilde h(x)}{\tilde g(S(y);\theta)\,\tilde h(y)}=\frac{\tilde h(x)}{\tilde h(y)},
$$

que no depende de $\theta$; por la hipótesis, $T(x)=T(y)$. Así, $S(x)=S(y)$ implica $T(x)=T(y)$, lo que permite definir $\varphi(s)=T(x)$ para cualquier $x$ con $S(x)=s$, y $T=\varphi(S)$. $\blacksquare$

∎

El criterio es de Erich Lehmann y Henry Scheffé (1950). Con soportes que dependen de $\theta$, se aplica con la convención de que el cociente es «constante en $\theta$» cuando los dos indicadores del soporte coinciden para todo $\theta$.

**Ejemplo 4.16** (suficientes minimales). **Normal.** $\frac{f(x;\mu,\sigma^2)}{f(y;\mu,\sigma^2)}=\exp\Bigl(-\frac{1}{2\sigma^2}\bigl(\textstyle\sum x_i^2-\sum y_i^2\bigr)+\frac{\mu}{\sigma^2}\bigl(\sum x_i-\sum y_i\bigr)\Bigr)$ no depende de $(\mu,\sigma^2)$ si y solo si $\sum x_i=\sum y_i$ y $\sum x_i^2=\sum y_i^2$: $(\sum X_i,\sum X_i^2)$ es minimal.

**Uniforme $U(\theta,\theta+1)$.** La densidad conjunta es $\mathbf 1\{\theta<x_{(1)}\}\mathbf 1\{x_{(n)}<\theta+1\}$, que como función de $\theta$ es el indicador del intervalo $(x_{(n)}-1,\ x_{(1)})$. Dos muestras tienen la misma función de $\theta$ si y solo si tienen el mismo mínimo y el mismo máximo: $(X_{(1)},X_{(n)})$ es minimal. Un parámetro, dos números.

**Cauchy de posición.** El cociente $\prod_i\frac{1+(y_i-\theta)^2}{1+(x_i-\theta)^2}$ es una función racional de $\theta$, y es constante solo si las dos muestras tienen los mismos valores en otro orden. El suficiente minimal son los $n$ estadísticos de orden: no se puede resumir nada.

## La familia exponencial: definición, propiedades y su estadístico suficiente natural

Casi todos los modelos del curso (binomial, Poisson, exponencial, normal, gamma) comparten una forma, y de ella salen a la vez la suficiencia, la concavidad de la log-verosimilitud y los momentos del suficiente.

**Definición 4.17** (familia exponencial). Una familia $\{f(x;\theta):\theta\in\Theta\}$ es una **familia exponencial** (*exponential family*) de $k$ parámetros si

$$
f(x;\theta)=h(x)\exp\Bigl(\sum_{j=1}^k\eta_j(\theta)\,T_j(x)-B(\theta)\Bigr),\tag{4.3}
$$

con $h\ge0$ y $T_j$ que no dependen de $\theta$. En particular, el soporte $\{x:h(x)>0\}$ no depende de $\theta$. Con $\eta=(\eta_1,\dots,\eta_k)$ como parámetro se escribe en **forma natural** (*canonical form*), $f(x;\eta)=h(x)\exp\bigl(\eta\cdot T(x)-A(\eta)\bigr)$; $\eta$ es el **parámetro natural** y $A(\eta)=\log\int h(x)e^{\eta\cdot T(x)}dx$ la **función de log-partición** (*log-partition function*).

*Diagrama: **La familia exponencial de la fábrica.** Una tabla con una fila por modelo y columnas para el parámetro natural $\eta$, el suficiente $T(x)$ y la log-partición $A(\eta)$. Bernoulli: $\log\frac p{1-p}$, $x$, $\log(1+e^\eta)$. Poisson: $\log\lambda$, $x$, $e^\eta$. Exponencial de media $\theta$: $-1/\theta$, $x$, $-\log(-\eta)$. Normal con $\sigma$ conocida: $\mu/\sigma^2$, $x$, $\sigma^2\eta^2/2$. Normal: $(\mu/\sigma^2,\,-1/(2\sigma^2))$, $(x,x^2)$. Gamma: $(\alpha-1,\,-1/\beta)$, $(\log x,\,x)$. Abajo, en gris, los que no son: la uniforme y la Cauchy.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-8))

No son familia exponencial la uniforme $U(0,\theta)$ (su soporte depende de $\theta$), la Cauchy de posición (su suficiente minimal tiene $n$ coordenadas, y en una familia exponencial tiene $k$, sin importar $n$) ni la Weibull con forma desconocida.

**Teorema 4.18** (momentos del suficiente natural). En una familia exponencial de un parámetro en forma natural, con $\eta$ en el interior del espacio natural $\mathcal N=\{\eta:\int he^{\eta T}<\infty\}$,

$$
E_\eta T(X)=A'(\eta),\qquad\operatorname{Var}_\eta T(X)=A''(\eta).\tag{4.4}
$$

En consecuencia, para una muestra de tamaño $n$: $\sum T(X_i)$ es suficiente; la log-verosimilitud $\ell(\eta)=\eta\sum T(x_i)-nA(\eta)+\text{cte}$ es cóncava, estrictamente si $T$ no es constante; la ecuación de verosimilitud es $\frac1n\sum T(x_i)=A'(\eta)$, y la información de Fisher es $I(\eta)=A''(\eta)$, igual a la curvatura observada $-\ell''(\eta)/n$.

La idea: $A$ es el logaritmo de la generatriz de momentos de $T$, corrida al punto $\eta$, y las derivadas de ese logaritmo en cero son la media y la varianza.

**Demostración · [Teorema 4.18](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-propiedades-exp).** Para $s$ chico, $\eta+s\in\mathcal N$ porque $\eta$ es interior, y

$$
E_\eta e^{sT(X)}=\int h(x)e^{(\eta+s)T(x)-A(\eta)}dx=e^{A(\eta+s)-A(\eta)}.
$$

Así, la generatriz de momentos de $T$ existe cerca de $0$ y su logaritmo es $K(s)=A(\eta+s)-A(\eta)$. Las dos primeras derivadas en cero del logaritmo de una generatriz son la media y la varianza ([Probabilidad, cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)), y $K'(0)=A'(\eta)$, $K''(0)=A''(\eta)$: eso es [(4.4)](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#eq:inf04-momentos-T).

La densidad conjunta es $\prod h(x_i)\cdot\exp\bigl(\eta\sum T(x_i)-nA(\eta)\bigr)$, que tiene la forma [(4.2)](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#eq:inf04-factorizacion) con $T=\sum T(X_i)$: es suficiente. Luego $\ell''(\eta)=-nA''(\eta)=-n\operatorname{Var}_\eta T\le0$, con desigualdad estricta si $T$ no es constante: $\ell$ es cóncava. Igualar $\ell'(\eta)=\sum T(x_i)-nA'(\eta)$ a cero da la ecuación de verosimilitud. Por último, $\frac{\partial^2}{\partial\eta^2}\log f=-A''(\eta)$ no depende de $x$, así que la segunda expresión de la información del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) da $I(\eta)=A''(\eta)=-\ell''(\eta)/n$. $\blacksquare$

∎

La ecuación $\bar T=A'(\eta)=E_\eta T$ dice que **el EMV iguala el suficiente natural con su esperanza**: es el método de los momentos aplicado a $T$. Por eso los dos métodos coincidían en la exponencial y en la Poisson, y por eso en la gamma la verosimilitud usa el promedio de los logaritmos, que los momentos ignoran. Que la curvatura observada sea igual a la esperada explica también que Newton-Raphson y el *scoring* sean el mismo método en estos modelos.

**Ejemplo 4.19** (la vida y las fallas en forma natural). **Vida.** $\theta^{-1}e^{-x/\theta}=\exp(\eta x-A(\eta))$ con $\eta=-1/\theta<0$ y $A(\eta)=\log\theta=-\log(-\eta)$. Entonces $A'(\eta)=-1/\eta=\theta$ y $A''(\eta)=1/\eta^2=\theta^2$: la media y la varianza de la exponencial.

**Fallas.** $e^{-\lambda}\lambda^x/x!=\frac1{x!}\exp(x\log\lambda-\lambda)$, con $\eta=\log\lambda$ y $A(\eta)=e^\eta$. Las dos derivadas valen $e^\eta=\lambda$: media y varianza iguales, el rasgo de la Poisson. La ecuación de verosimilitud $\bar x=e^\eta$ da $\hat\eta=\log2{,}1167=0{,}750$.

Un teorema de Pitman, Koopman y Darmois (1935-1936) da el recíproco: si el soporte no depende del parámetro y hay un suficiente de dimensión fija para todo $n$, la familia es exponencial. La suficiencia que comprime de verdad es casi exclusiva de esta familia.

*Diagrama: **¿El modelo es de la familia exponencial?** Un diagrama de decisión. ¿El soporte depende de $\theta$? Si sí, no lo es (uniforme, Pareto con escala desconocida); se busca el suficiente con el criterio del cociente. Si no, ¿se puede escribir $\log f$ como $\sum\eta_j(\theta)T_j(x)-B(\theta)+\log h(x)$? Si no, no lo es (Cauchy, Weibull con forma libre). Si sí, el suficiente es $\sum T(X_i)$; si además los $\eta$ llenan un abierto de $\mathbb R^k$, es minimal y completo, y se puede ir a Lehmann-Scheffé ([cap. 5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-9))

### Práctica (en la terminal): Factorizar con SymPy la normal y la gamma

Vas a escribir la densidad conjunta de una muestra de $n=4$ datos, tomar su logaritmo, separar los términos que tocan algún parámetro de los que no, y leer el estadístico suficiente. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `factorizar_sympy.py` dentro de `inferencia`.

```
"""Factorización de Fisher-Neyman con SymPy: normal y gamma, con una muestra de n = 4.

Uso: python factorizar_sympy.py
"""
import sympy as sp

n = 4
x = sp.symbols("x1:%d" % (n + 1), positive=True)
mu = sp.Symbol("mu", real=True)
sigma, alfa, beta = sp.symbols("sigma alpha beta", positive=True)

def separar(logf, parametros):
    """Parte la log-densidad conjunta en los términos que tocan algún parámetro (log g) y los que no (log h)."""
    con, sin = [], []
    for termino in sp.Add.make_args(sp.expand(logf)):
        (con if termino.free_symbols & set(parametros) else sin).append(termino)
    return sp.Add(*con), sp.Add(*sin)

def mostrar(nombre, logf, parametros, funciones):
    con, sin = separar(logf, parametros)
    print(nombre)
    print("  log h(x), sin parámetros:", sin)
    grupos = sp.collect(con, funciones, evaluate=False)
    for clave, coef in grupos.items():
        print(f"  {str(clave):>14} multiplica a  {sp.factor(coef)}")

# Normal N(mu, sigma^2)
f_normal = sp.Mul(*[sp.exp(-(xi - mu)**2 / (2 * sigma**2)) / (sigma * sp.sqrt(2 * sp.pi)) for xi in x])
log_normal = sp.expand_log(sp.log(f_normal), force=True)
mostrar("NORMAL", log_normal, [mu, sigma], [mu / sigma**2, 1 / sigma**2, sp.log(sigma)])

# Gamma con forma alfa y escala beta
f_gamma = sp.Mul(*[xi**(alfa - 1) * sp.exp(-xi / beta) / (sp.gamma(alfa) * beta**alfa) for xi in x])
log_gamma = sp.expand_log(sp.log(f_gamma), force=True)
print()
mostrar("GAMMA", log_gamma, [alfa, beta], [alfa, 1 / beta, sp.log(beta), sp.log(sp.gamma(alfa))])

print("\nEl score solo ve los datos a través del suficiente:")
print("  d/dmu   log f =", sp.factor(sp.diff(log_normal, mu)))
print("  d/dbeta log f =", sp.factor(sp.diff(log_gamma, beta)))
```

2. Ejecútalo:

```
python factorizar_sympy.py
```

3. Lee cada línea «multiplica a»: a la izquierda está una función del parámetro, a la derecha la expresión en los datos que la acompaña en el exponente.

**Qué observar:** en la normal, $\log h$ es solo la constante $-2\log\pi-2\log2$, y los datos aparecen únicamente como $x_1+x_2+x_3+x_4$ (junto a $\mu/\sigma^2$, con un $-2\mu$ que viene de $n\mu^2$) y como $x_1^2+\dots+x_4^2$ (junto a $1/\sigma^2$); el término $-4\log\sigma$ no toca los datos. El suficiente es $(\sum x_i,\sum x_i^2)$. En la gamma, $\alpha$ multiplica a $\log x_1+\dots+\log x_4$ y $1/\beta$ a $-(x_1+\dots+x_4)$, y $\log h=-\sum\log x_i$: el suficiente es $(\sum\log x_i,\sum x_i)$. En la familia exponencial el suficiente se lee directamente del exponente, y el *score* en $\mu$ o en $\beta$ depende de los datos solo a través de $\sum x_i$.

## Completitud y la completitud en la familia exponencial

Un suficiente minimal todavía puede guardar algo que no habla del parámetro. En $U(\theta,\theta+1)$, el minimal $(X_{(1)},X_{(n)})$ contiene el rango $R=X_{(n)}-X_{(1)}$, cuya distribución es la misma para todo $\theta$, porque correr la muestra no cambia el rango. Una función del suficiente que no depende de $\theta$ es justo lo que la completitud prohíbe.

**Definición 4.20** (estadístico completo). Un estadístico $T$ es **completo** (*complete*) para la familia $\{P_\theta:\theta\in\Theta\}$ si, para toda función $g$ con $E_\theta|g(T)|<\infty$,

$$
E_\theta\,g(T)=0\ \text{ para todo }\theta\in\Theta\quad\Longrightarrow\quad P_\theta\bigl(g(T)=0\bigr)=1\ \text{ para todo }\theta.
$$

Dicho de otro modo: la única función de $T$ que es estimador insesgado de cero es la función cero. La familia de distribuciones de $T$ es tan rica que ninguna función no nula puede promediar cero en todas.

**Proposición 4.21** (la binomial y la uniforme son completas). (a) Si $T\sim\text{Bin}(n,p)$ con $p\in(0,1)$, $T$ es completo. (b) Si $X_1,\dots,X_n$ son $U(0,\theta)$ con $\theta>0$, $T=X_{(n)}$ es completo.

**Demostración · [Proposición 4.21](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-binomial-completa).** (a) Sea $E_pg(T)=\sum_{k=0}^ng(k)\binom nkp^k(1-p)^{n-k}=0$ para todo $p\in(0,1)$. Divide por $(1-p)^n$ y escribe $r=p/(1-p)$, que recorre $(0,\infty)$: $\sum_{k=0}^ng(k)\binom nkr^k=0$ para todo $r>0$. Un polinomio con infinitas raíces es el polinomio nulo, así que $g(k)\binom nk=0$ y $g(k)=0$ para $k=0,\dots,n$.

(b) $T$ tiene densidad $n t^{n-1}/\theta^n$ en $(0,\theta)$. Si $E_\theta g(T)=0$ para todo $\theta>0$, entonces $G(\theta)=\int_0^\theta g(t)\,t^{n-1}dt=0$ para todo $\theta$. Lo mismo vale para las partes positiva y negativa por separado: las medidas $g^+(t)t^{n-1}dt$ y $g^-(t)t^{n-1}dt$ dan la misma masa a todo intervalo $(0,\theta]$, luego a todo intervalo $(a,b]$ y, por el teorema de unicidad de medidas, a todo boreliano de $(0,\infty)$. Entonces $g^+t^{n-1}=g^-t^{n-1}$ casi en todas partes, y $g=0$ salvo un conjunto de medida de Lebesgue cero, que tiene probabilidad cero bajo todo $\theta$. Si $g$ es continua basta derivar: $G'(\theta)=g(\theta)\theta^{n-1}=0$. $\blacksquare$

∎

**Teorema 4.22** (completitud en la familia exponencial). En una familia exponencial de $k$ parámetros en forma natural, si el conjunto de los $\eta$ posibles contiene un abierto de $\mathbb R^k$, el suficiente $\sum_{i=1}^nT(X_i)$ es completo.

Se enuncia con su idea. La distribución de $S=\sum T(X_i)$ también es de la familia exponencial, $dP_\eta(s)=e^{\eta\cdot s-nA(\eta)}d\mu(s)$ para una medida $\mu$ que no depende de $\eta$. La hipótesis $E_\eta g(S)=0$ para todo $\eta$ de un abierto dice que

$$
\int e^{\eta\cdot s}\,g^+(s)\,d\mu(s)=\int e^{\eta\cdot s}\,g^-(s)\,d\mu(s)
$$

en ese abierto: las medidas $g^+d\mu$ y $g^-d\mu$ tienen la misma transformada de Laplace en un abierto. Por la unicidad de la transformada de Laplace (la misma que hace que una generatriz de momentos determine la distribución), son la misma medida, y $g=0$ casi seguramente. La demostración completa está en el libro de Lehmann y Romano citado abajo. Así, el total de defectuosas, la suma de fallas, la suma de las vidas y $(\sum X_i,\sum X_i^2)$ de la normal son completos.

La hipótesis del abierto importa. En la **familia exponencial curva** (*curved exponential family*) $N(\theta,\theta^2)$, el parámetro natural $(1/\theta,\,-1/(2\theta^2))$ recorre una curva del plano, no un abierto, y el suficiente $(\sum X_i,\sum X_i^2)$ no es completo (ejercicio 8).

**Ejemplo 4.23** (la uniforme corrida no es completa). En $U(\theta,\theta+1)$, $X_i=\theta+U_i$ con $U_i\sim U(0,1)$, y el rango $R=U_{(n)}-U_{(1)}$ no depende de $\theta$. Su distribución es beta con parámetros $n-1$ y $2$, de media $(n-1)/(n+1)$. Entonces $g(X_{(1)},X_{(n)})=X_{(n)}-X_{(1)}-\frac{n-1}{n+1}$ tiene esperanza cero para todo $\theta$, y no es la función cero: vale cero con probabilidad cero. El suficiente minimal $(X_{(1)},X_{(n)})$ no es completo. Un estadístico como $R$, con distribución libre de $\theta$, se llama **auxiliar** (*ancillary*).

> **Laboratorio interactivo: Un contraejemplo de completitud: en la uniforme (θ, θ + 1) busca una función del suficiente con esperanza cero para todo θ y mira por qué la familia no es completa**
>
> Elige una función del suficiente $(X_{(1)},X_{(n)})$: el rango centrado $R-\frac{n-1}{n+1}$, el punto medio menos un medio, o el indicador de que el rango supera su mediana, menos un medio. Mueve $\theta$ y $n$. Arriba, el histograma de 20 000 valores de la función simulados con semilla 2026, con su media. Abajo, la esperanza de la función en todo el rango de $\theta$: la curva exacta y puntos simulados. La lectura dice si la esperanza es cero para todo $\theta$ y con qué probabilidad la función vale cero.
>
> Arriba, la distribución de g en el θ elegido. Abajo, la esperanza de g en todo el rango de θ. Una familia completa no admite ninguna g distinta de cero con la curva de abajo pegada a cero.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-lab-4

*Diagrama: **El rango no se entera de $\theta$.** A la izquierda, dos rectas: una muestra de cinco datos en $(0,1)$ y la misma muestra corrida a $(3,4)$, con el rango marcado como una barra del mismo largo en las dos. A la derecha, la densidad del rango con $n=5$, la beta con parámetros 4 y 2, con su media $2/3$ marcada: es la misma para todo $\theta$. Rótulo: $R-2/3$ tiene esperanza cero siempre y no es cero, así que $(X_{(1)},X_{(5)})$ no es completo.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#04-diagrama-10))

Para qué sirve todo esto: si $T$ es suficiente y completo, y $\hat\theta_1=\varphi_1(T)$ y $\hat\theta_2=\varphi_2(T)$ son insesgados para $\theta$, entonces $E_\theta(\varphi_1(T)-\varphi_2(T))=0$ para todo $\theta$, y la completitud da $\varphi_1=\varphi_2$: hay **un solo** estimador insesgado que es función de $T$. El teorema de Lehmann-Scheffé del [cap. 5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html) demuestra que ese estimador es el insesgado de varianza mínima.

> **En la práctica.** **Guardar el suficiente en lugar de los datos.** Un sistema que monitorea la línea en tiempo real no guarda cada medición: para un modelo normal le bastan $n$, $\sum x$ y $\sum x^2$ (o su versión estable, el algoritmo de Welford), y con eso calcula media y varianza en cualquier momento. Los gráficos de control del control estadístico de procesos trabajan igual, con medias y rangos por subgrupo (el tema es de [Muestreo y control de calidad](https://aaramirez.github.io/mate-muestreo/temario.html)). Los modelos lineales generalizados se construyen sobre la familia exponencial: statsmodels trae las familias `Binomial`, `Poisson`, `Gamma` y `Gaussian` en `statsmodels.genmod.families`, y R las mismas en `glm(family=...)`. En aprendizaje automático, la regresión logística y la regresión de Poisson son familias exponenciales con el parámetro natural lineal en las variables, y en el aprendizaje federado los clientes envían estadísticos agregados en lugar de sus datos.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Con la autonomía ($Q=9{,}4907$, $n=20$) calcula los tres estimadores de $\sigma^2$ con divisor 19, 20 y 21, y su sesgo y ECM exactos si $\sigma^2=0{,}81$.

**Pista.** $E(Q/d)=19\sigma^2/d$ y $\operatorname{Var}(Q/d)=38\sigma^4/d^2$, con $\sigma^4=0{,}6561$.

**Solución.** Estimaciones: $0{,}4995$; $0{,}4745$; $0{,}4519$. Sesgos: $0$; $-0{,}0405$; $-0{,}0771$. Varianzas: $0{,}0691$; $0{,}0623$; $0{,}0565$. ECM: $0{,}0691$; $0{,}0640$; $0{,}0625$.

**Ejercicio 4.2** ★☆☆. En la exponencial de media $\theta$, demuestra que $X_{(1)}$ es exponencial de media $\theta/n$, que $nX_{(1)}$ es insesgado y que su ECM es $\theta^2$ para todo $n$. ¿Es consistente?

**Pista.** $P(X_{(1)}>t)=P(X_1>t)^n$.

**Solución.** $P(X_{(1)}>t)=e^{-nt/\theta}$: exponencial de media $\theta/n$. Entonces $nX_{(1)}$ es exponencial de media $\theta$: insesgado con varianza, y ECM, $\theta^2$. No es consistente: su distribución no cambia con $n$, y $P(|nX_{(1)}-\theta|>\varepsilon)$ es una constante positiva.

**Ejercicio 4.3** ★★☆. Demuestra que $E\bigl(1/\sum_{i=1}^nX_i\bigr)=\frac1{(n-1)\theta}$ si las $X_i$ son exponenciales de media $\theta$ y $n\ge2$, y deduce un estimador insesgado de la tasa. Calcúlalo con las 40 baterías.

**Pista.** $\sum X_i$ tiene densidad $\frac{s^{n-1}e^{-s/\theta}}{\Gamma(n)\theta^n}$.

**Solución.** $E(1/S)=\int_0^\infty\frac{s^{n-2}e^{-s/\theta}}{\Gamma(n)\theta^n}ds=\frac{\Gamma(n-1)\theta^{n-1}}{\Gamma(n)\theta^n}=\frac1{(n-1)\theta}$. Luego $(n-1)/\sum X_i$ es insesgado para $\lambda=1/\theta$; con las 40, $39/49\,254=7{,}918\cdot10^{-4}$.

**Ejercicio 4.4** ★★☆. Con el teorema de factorización, encuentra un suficiente para: (a) la geométrica $p(1-p)^{x-1}$; (b) la Pareto $\alpha x_m^\alpha/x^{\alpha+1}$, $x>x_m$, con $x_m$ conocido; (c) la Pareto con $\alpha$ conocido y $x_m$ desconocido.

**Pista.** En (c) el soporte depende del parámetro: escribe el indicador.

**Solución.** (a) $p^n(1-p)^{\sum x_i-n}$: $T=\sum X_i$. (b) $\alpha^nx_m^{n\alpha}(\prod x_i)^{-(\alpha+1)}$: $T=\prod X_i$, o $\sum\log X_i$. (c) $\alpha^nx_m^{n\alpha}\mathbf 1\{x_{(1)}>x_m\}\cdot(\prod x_i)^{-(\alpha+1)}$: $T=X_{(1)}$.

**Ejercicio 4.5** ★★☆. Usa el criterio del cociente para demostrar que $X_{(n)}$ es suficiente minimal en $U(0,\theta)$.

**Pista.** Como función de $\theta$, la densidad conjunta es $\theta^{-n}\mathbf 1\{\theta\ge x_{(n)}\}$ (para muestras positivas).

**Solución.** El cociente $\frac{\theta^{-n}\mathbf 1\{\theta\ge x_{(n)}\}}{\theta^{-n}\mathbf 1\{\theta\ge y_{(n)}\}}=\frac{\mathbf 1\{\theta\ge x_{(n)}\}}{\mathbf 1\{\theta\ge y_{(n)}\}}$ es el mismo para todo $\theta$ (los dos indicadores se encienden en el mismo punto) si y solo si $x_{(n)}=y_{(n)}$; si $x_{(n)}<y_{(n)}$, para $\theta$ entre los dos el numerador vale 1 y el denominador 0.

**Ejercicio 4.6** ★★☆. Muestra que la Weibull con forma $k$ conocida y escala $\eta$ es de la familia exponencial. Da el parámetro natural, el suficiente y $A$, y usa el [Teorema 4.18](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html#inf04-propiedades-exp) para calcular $E X^k$.

**Pista.** $\log f=\log k-k\log\eta+(k-1)\log x-x^k\eta^{-k}$.

**Solución.** Parámetro natural $\nu=-\eta^{-k}<0$, suficiente $T=X^k$, $h(x)=kx^{k-1}$ y $A(\nu)=k\log\eta=-\log(-\nu)$. Entonces $E X^k=A'(\nu)=-1/\nu=\eta^k$, y $\operatorname{Var}X^k=A''(\nu)=\eta^{2k}$: $X^k$ es exponencial de media $\eta^k$.

**Ejercicio 4.7** ★★★. Demuestra que si $X_1,\dots,X_n$ son independientes de Poisson con media $\lambda$, $T=\sum X_i$ es completo, sin usar el teorema general.

**Pista.** $E_\lambda g(T)=e^{-n\lambda}\sum_{t\ge0}g(t)\frac{(n\lambda)^t}{t!}$ es una serie de potencias en $\lambda$.

**Solución.** Si $E_\lambda g(T)=0$ para todo $\lambda>0$, la serie de potencias $\sum_tg(t)n^t\lambda^t/t!$ es idénticamente cero en $(0,\infty)$. Una serie de potencias que converge y se anula en un intervalo tiene todos sus coeficientes nulos (sus coeficientes son las derivadas en el origen divididas por $t!$, y la función es analítica). Luego $g(t)=0$ para todo $t\ge0$.

**Ejercicio 4.8** ★★★. En el modelo $N(\theta,\theta^2)$ con $\theta>0$, demuestra que $T=(\sum X_i,\sum X_i^2)$ es suficiente minimal pero no completo.

**Pista.** Calcula $E(\sum X_i)^2$ y $E\sum X_i^2$ en función de $\theta$ y combina.

**Solución.** El cociente de densidades es $\exp\bigl(-\frac{1}{2\theta^2}(\sum x_i^2-\sum y_i^2)+\frac1\theta(\sum x_i-\sum y_i)\bigr)$, constante en $\theta$ si y solo si las dos sumas coinciden (las funciones $1/\theta$ y $1/\theta^2$ son linealmente independientes): $T$ es minimal. Además $E(\sum X_i)^2=n\theta^2+n^2\theta^2=n(n+1)\theta^2$ y $E\sum X_i^2=2n\theta^2$. Entonces $g(T)=\frac{2}{n+1}(\sum X_i)^2-\sum X_i^2$ tiene esperanza cero para todo $\theta$ y no es cero con probabilidad 1: $T$ no es completo.

**Ejercicio 4.9** ★★☆. Demuestra que $S^2$ es consistente para $\sigma^2$ en cualquier población con varianza finita, sin suponer normalidad.

**Pista.** $S^2=\frac{n}{n-1}\bigl(\frac1n\sum X_i^2-\bar X^2\bigr)$. Usa la ley de los grandes números en cada promedio.

**Solución.** Por la ley débil de Khinchin, $\frac1n\sum X_i^2\xrightarrow{P}E X^2=\sigma^2+\mu^2$ y $\bar X\xrightarrow{P}\mu$. La función $(a,b)\mapsto a-b^2$ es continua, así que $\frac1n\sum X_i^2-\bar X^2\xrightarrow{P}\sigma^2$, y el factor $n/(n-1)\to1$. Luego $S^2\xrightarrow{P}\sigma^2$. No hace falta el cuarto momento: este argumento no pasa por el ECM.

## Con la IA

### Prompt para la IA: ¿Suficiente, minimal, completo?

```
Dame seis familias de distribuciones (algunas de la familia exponencial, alguna curva, alguna con soporte que depende del parámetro, alguna de posición sin suficiente que comprima). Para cada una yo daré un suficiente con el teorema de factorización, diré si es minimal con el criterio del cociente y si es completo. Corrígeme con la cuenta y, cuando diga que no es completo, pídeme la función con esperanza cero.
```

### Prompt para la IA: Revisa mi demostración de la factorización

```
Te voy a pasar mi demostración del teorema de factorización en el caso discreto. Revisa que trate las dos direcciones, que cuide los valores de $t$ con $P_\theta(T=t)=0$, que la suma del denominador sea sobre las muestras con el mismo valor de $T$ y que diga dónde se cancela el factor con el parámetro. Señala el primer error sin escribirme la demostración.
```

## La idea clave

El error cuadrático medio de un estimador es su varianza más su sesgo al cuadrado, y a veces conviene un poco de sesgo: en la normal, dividir la suma de cuadrados por $n+1$ se equivoca menos que el insesgado $S^2$. Un estimador consistente se acerca al parámetro al crecer $n$, y basta que su ECM tienda a cero. Un estadístico suficiente es el que, una vez conocido, deja al resto de la muestra con una distribución sin el parámetro; el teorema de factorización lo encuentra mirando qué parte de la densidad conjunta toca a $\theta$, y el criterio del cociente dice cuál es el minimal. En la familia exponencial el suficiente se lee del exponente, la log-verosimilitud es cóncava y el EMV iguala el suficiente con su esperanza; si el parámetro natural llena un abierto, el suficiente es además completo. **Un estadístico suficiente guarda todo lo que la muestra dice del parámetro; lo demás es ruido.**

## Pruébate

### Pruébate

- **¿Cómo se descompone el error cuadrático medio?**
  Respuesta: En la varianza más el sesgo al cuadrado.
- **¿Qué divisor de la suma de cuadrados da el menor ECM en una normal?**
  Respuesta: $n+1$; el insesgado $S^2$, con $n-1$, es el peor de los tres.
- **¿Por qué $nX_{(1)}$ no es consistente para la vida media aunque sea insesgado?**
  Respuesta: Porque es exactamente exponencial de media $\theta$ para todo $n$: su varianza no baja.
- **¿Qué dice la definición de estadístico suficiente?**
  Respuesta: Que la distribución condicional de la muestra dado el estadístico no depende del parámetro.
- **¿Cuál es el suficiente de una muestra $U(0,\theta)$ y de dónde sale?**
  Respuesta: $X_{(n)}$, del indicador del soporte $\mathbf 1\{x_{(n)}\le\theta\}$ en la densidad conjunta.
- **¿Qué relación hay entre el EMV y el suficiente natural en la familia exponencial?**
  Respuesta: El EMV iguala el promedio del suficiente con su esperanza, $\bar T=A'(\eta)$.
- **¿Por qué $(X_{(1)},X_{(n)})$ no es completo en $U(\theta,\theta+1)$?**
  Respuesta: Porque el rango centrado, $R-\frac{n-1}{n+1}$, tiene esperanza cero para todo $\theta$ y no es la función cero.
- **¿Qué condición pide la completitud en la familia exponencial?**
  Respuesta: Que el conjunto de los parámetros naturales contenga un abierto de $\mathbb R^k$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Basu sobre un suficiente completo y un estadístico auxiliar, y cómo da la independencia de $\bar X$ y $S^2$?
   Pista: busca «Basu's theorem ancillary complete sufficient independence».
2. ¿Cómo se demuestra el teorema de Pitman-Koopman-Darmois y qué pasa si el soporte depende del parámetro?
   Pista: busca «Pitman Koopman Darmois theorem sufficient statistic fixed dimension».
3. ¿Qué es un estadístico completo acotado y por qué basta para algunos teoremas?
   Pista: busca «boundedly complete statistic».
4. ¿Cómo se usan las familias exponenciales y sus suficientes en los modelos lineales generalizados y en las distribuciones a priori conjugadas?
   Pista: busca «exponential family conjugate prior sufficient statistics generalized linear models».
5. ¿Qué es la suficiencia lineal o la suficiencia aproximada en estadística computacional y en la inferencia sin verosimilitud?
   Pista: busca «approximate Bayesian computation summary statistics sufficiency».

## Para saber más

### Para saber más

- [Sufficient statistic](https://en.wikipedia.org/wiki/Sufficient_statistic) · definición, factorización, suficiencia minimal y ejemplos, en inglés
- [Exponential family](https://en.wikipedia.org/wiki/Exponential_family) · la forma natural, la tabla de familias y las propiedades de la log-partición, en inglés
- [Completeness (statistics)](https://en.wikipedia.org/wiki/Completeness_%28statistics%29) · completitud, ejemplos y contraejemplos, en inglés
- [Bias of an estimator](https://en.wikipedia.org/wiki/Bias_of_an_estimator) · sesgo, ECM y el ejemplo de los divisores de la varianza, en inglés
- [Testing Statistical Hypotheses, de Lehmann y Romano](https://link.springer.com/book/10.1007/978-3-030-70578-7) · el libro de referencia sobre suficiencia, completitud y familias exponenciales, en inglés
- [Jerzy Neyman en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Neyman/) · el estadístico que demostró la factorización y fundó la teoría de pruebas, en inglés

---

# Estimadores insesgados de varianza mínima y la cota de Cramér-Rao

*Hay muchas formas de estimar la proporción de días sin fallas en la línea de la fábrica: contar los días con cero, mirar solo el primero, transformar el promedio. Todas aciertan en promedio, pero unas se equivocan mucho más que otras. Este capítulo responde dos preguntas que parecen imposibles: ¿cuál es el mejor de todos los estimadores insesgados, y cuánto puede bajar su varianza? La primera la contestan **Rao-Blackwell** y **Lehmann-Scheffé**: condicionar a un estadístico suficiente y completo da el óptimo. La segunda, la **cota de Cramér-Rao**, un piso que se demuestra con la desigualdad de Cauchy-Schwarz y que solo la familia exponencial alcanza. Al final, los límites del criterio: un estimador insesgado óptimo que da valores negativos para una probabilidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) dejó dos herramientas: el error cuadrático medio para comparar estimadores y el estadístico suficiente, que guarda todo lo que la muestra dice del parámetro. Comparar por error cuadrático medio tiene un problema: ningún estimador es el mejor para todo $\theta$, porque la constante $\hat\theta=1200$ es imbatible cuando $\theta=1200$ y pésima en cualquier otro valor. La salida clásica es restringir la competencia a los **insesgados** y buscar, entre ellos, el de menor varianza en todo $\theta$ a la vez. Este capítulo muestra que ese campeón existe en las familias que importan, cómo se construye y qué tan bajo puede llegar.

**Definición 5.1** (estimador insesgado de varianza mínima). Sea $\tau(\theta)$ una función del parámetro. Un estimador $T^*$ es un **EIVM** (*uniformly minimum variance unbiased estimator*, UMVUE: estimador insesgado de varianza mínima) de $\tau(\theta)$ si $E_\theta T^*=\tau(\theta)$ para todo $\theta$ y, para todo otro estimador insesgado $T$ con varianza finita,

$$
\operatorname{Var}_\theta T^*\le\operatorname{Var}_\theta T\qquad\text{para todo }\theta\in\Theta.
$$

La palabra clave es «para todo $\theta$»: no basta ganar en un valor del parámetro, hay que ganar en todos.

## El teorema de Rao-Blackwell: condicionar a un suficiente nunca empeora

> **Imagínalo así.** Dos inspectores estiman el rendimiento de una línea. El primero mira un solo día al azar y anota «hubo fallas» o «no hubo». El segundo recibe el total de fallas del mes, sin saber qué día ocurrió cada una, y se pregunta: «si alguien me hubiera dado el reporte de un día al azar, ¿qué habría dicho en promedio, sabiendo este total?». El segundo promedia todos los reportes posibles del primero compatibles con el total. Ese promedio no puede ser más errático que un reporte suelto: es la idea de Rao-Blackwell.

**Teorema 5.2** (Rao-Blackwell). Sea $S$ un estadístico suficiente para $\theta$ y $T$ un estimador insesgado de $\tau(\theta)$ con $\operatorname{Var}_\theta T<\infty$. Sea $T^*=E(T\mid S)$. Entonces:

1. $T^*$ es un estadístico: no depende de $\theta$.
2. $E_\theta T^*=\tau(\theta)$ para todo $\theta$.
3. $\operatorname{Var}_\theta T^*\le\operatorname{Var}_\theta T$ para todo $\theta$, con igualdad si y solo si $T=T^*$ con probabilidad 1, es decir, si $T$ ya es función de $S$.

La idea: condicionar es proyectar. $T^*$ es la mejor aproximación de $T$ con funciones de $S$, y lo que se quita, $T-T^*$, es ruido sin información sobre $\theta$.

**Demostración · [Teorema 5.2](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-rb).** (1) Como $S$ es suficiente, la distribución condicional de la muestra $X$ dado $S=s$ no depende de $\theta$ ([cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html)). $T=T(X)$ es función de $X$, así que $E(T\mid S=s)$ se calcula con esa distribución condicional y tampoco depende de $\theta$: $T^*$ es una función de la muestra que se puede evaluar sin conocer $\theta$.

(2) Por la propiedad de la torre de la esperanza condicional ([Probabilidad, cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html)), $E_\theta T^*=E_\theta\bigl[E(T\mid S)\bigr]=E_\theta T=\tau(\theta)$.

(3) Escribe $T-\tau=(T-T^*)+(T^*-\tau)$ y eleva al cuadrado:

$$
E_\theta(T-\tau)^2=E_\theta(T-T^*)^2+E_\theta(T^*-\tau)^2+2E_\theta\bigl[(T-T^*)(T^*-\tau)\bigr].
$$

El término cruzado es cero: condicionando a $S$, el factor $T^*-\tau$ es función de $S$ y sale de la esperanza condicional,

$$
E_\theta\bigl[(T-T^*)(T^*-\tau)\bigr]=E_\theta\Bigl[(T^*-\tau)\,E\bigl(T-T^*\mid S\bigr)\Bigr]=E_\theta\bigl[(T^*-\tau)\cdot0\bigr]=0,
$$

porque $E(T-T^*\mid S)=T^*-T^*=0$. Como $T$ y $T^*$ tienen media $\tau$, queda

$$
\operatorname{Var}_\theta T=\operatorname{Var}_\theta T^*+E_\theta(T-T^*)^2\ge\operatorname{Var}_\theta T^*,\tag{5.1}
$$

con igualdad si y solo si $E_\theta(T-T^*)^2=0$, es decir, $T=T^*$ con probabilidad 1. $\blacksquare$

∎

La ecuación [(5.1)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-pitagoras) es la varianza total de Probabilidad escrita al revés: $E_\theta(T-T^*)^2=E[\operatorname{Var}(T\mid S)]$. Calyampudi Radhakrishna Rao la publicó en 1945, en el mismo artículo donde aparece la cota de la sección 4; David Blackwell la redescubrió por su cuenta en 1947.

*Diagrama: **Rao-Blackwell como una proyección.** Un triángulo rectángulo. La hipotenusa es el error del estimador original, $T-\tau(\theta)$. El cateto que queda dentro del plano de las funciones de $S$ es $E(T\mid S)-\tau(\theta)$; el otro cateto, $T-E(T\mid S)$, es perpendicular a toda función de $S$. Pitágoras con $E(\cdot^2)$ como longitud da [(5.1)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-pitagoras): la varianza de $T$ es la de su proyección más un término que no puede ser negativo.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-2))

**Observación 5.3** (La fábrica). La línea de Celdas Ejemplo cuenta las fallas por día, que se modelan como Poisson de tasa $\lambda$ (nominal $\lambda=2{,}5$). En 60 días hubo 127 fallas, con 8 días sin ninguna. La gerencia quiere estimar $\tau(\lambda)=P(X=0)=e^{-\lambda}$, la proporción de días limpios.

**Ejemplo 5.4** (la probabilidad de cero fallas). Sea $X_1,\dots,X_n$ una muestra de $\text{Poi}(\lambda)$. El estimador más tosco de $e^{-\lambda}$ es $T=\mathbf 1\{X_1=0\}$: vale 1 si el primer día no hubo fallas. Es insesgado, porque $E T=P(X_1=0)=e^{-\lambda}$, pero solo toma los valores 0 y 1, y su varianza es $e^{-\lambda}(1-e^{-\lambda})$, que no baja con $n$. La suma $S=\sum X_i\sim\text{Poi}(n\lambda)$ es suficiente. Dado $S=s$, la primera observación es binomial ([Ejercicio 5.3](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ejr-3)):

$$
X_1\mid S=s\ \sim\ \text{Bin}\Bigl(s,\tfrac1n\Bigr),\qquad\text{luego}\qquad T^*=E(T\mid S)=P(X_1=0\mid S)=\Bigl(1-\frac1n\Bigr)^{S}.
$$

Con los datos de la fábrica, $(59/60)^{127}=0{,}1183$, frente al **EMV** (*maximum likelihood estimator*, estimador de máxima verosimilitud del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html)) por invarianza $e^{-\bar x}=e^{-2{,}1167}=0{,}1204$ y a la fracción de días sin fallas, $8/60=0{,}1333$. La varianza de $T^*$ se calcula con la generatriz de la Poisson: $E\bigl(q^{S}\bigr)=e^{n\lambda(q-1)}$, de donde

$$
\operatorname{Var}T^*=e^{-2\lambda}\bigl(e^{\lambda/n}-1\bigr).
$$

Con $\lambda=2{,}5$ y $n=60$ vale $2{,}867\cdot10^{-4}$, contra $0{,}0753$ del indicador: Rao-Blackwell dividió la varianza por 263.

> **Laboratorio interactivo: Rao-Blackwell en acción: empieza con un estimador tosco de la probabilidad de cero fallas, condiciónalo a la suma y compara las dos nubes**
>
> Mueve la tasa $\lambda$ y el número de días $n$. Con semilla 2026 se simulan 2000 muestras; arriba se dibuja el indicador $\mathbf 1\{X_1=0\}$ de cada una, que solo vale 0 o 1, y abajo su versión condicionada $((n-1)/n)^{\sum X_i}$. La lectura compara las medias (las dos cerca de $e^{-\lambda}$) y las varianzas simuladas con las exactas, y da la cota de Cramér-Rao de la sección 4. El botón de la fábrica marca el valor observado, 0,1183.
>
> Cada punto es una muestra simulada de n días con fallas Poisson(λ). Arriba, el indicador de que el día 1 no tuvo fallas; abajo, el mismo estimador condicionado a la suma de fallas: ((n − 1)/n)^ΣX. Los triángulos marcan la media de cada nube.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-1

*Diagrama: **Las dos nubes del laboratorio, con 20 000 muestras.** A la izquierda, el indicador del primer día: una barra de altura 0,92 en 0 y otra de 0,08 en 1; su varianza es 0,074. A la derecha, el histograma del estimador condicionado, una campana angosta entre 0,04 y 0,14 centrada en $e^{-2{,}5}=0{,}0821$, con varianza $2{,}85\cdot10^{-4}$. Los dos tienen la misma media.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-3))

Lo mismo funciona con la vida de las baterías. Si $X_i\sim\text{Exp}$ con media $\theta$ y se quiere $P(X>t)=e^{-t/\theta}$, el indicador $\mathbf 1\{X_1>t\}$ condicionado a $S=\sum X_i$ da, para $S>t$,

$$
E\bigl(\mathbf 1\{X_1>t\}\mid S\bigr)=\Bigl(1-\frac tS\Bigr)^{n-1},
$$

porque $X_1/S$ sigue una $\text{beta}(1,n-1)$ independiente de $S$ ([Probabilidad, cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)). Con las 40 baterías y $t=1000$: $(1-1000/49\,254)^{39}=0{,}4493$, al lado del EMV $0{,}4439$ del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html). E. L. Pugh lo publicó en 1963 como la mejor estimación de la confiabilidad en el caso exponencial.

### Práctica (en la terminal): Rao-Blackwell con las fallas por día

Vas a simular 20 000 muestras de 60 días de fallas Poisson con $\lambda=2{,}5$ y comparar tres estimadores de $e^{-\lambda}$: el indicador del primer día, su versión de Rao-Blackwell y el EMV. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `rao_blackwell_fallas.py` dentro de `inferencia`.

```
"""Rao-Blackwell con las fallas por día: dos estimadores insesgados de P(cero fallas) = e^(-λ).

Uso: python rao_blackwell_fallas.py
"""
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(2026)
lam, n, repeticiones = 2.5, 60, 20_000          # tasa nominal, días por muestra, muestras simuladas
objetivo = np.exp(-lam)                          # P(X = 0) = e^(-2,5) = 0,0821

muestras = rng.poisson(lam, size=(repeticiones, n))
tosco = (muestras[:, 0] == 0).astype(float)      # indicador de que el día 1 no tuvo fallas
suma = muestras.sum(axis=1)                      # estadístico suficiente y completo
rao_blackwell = ((n - 1) / n) ** suma            # E(tosco | suma)
emv = np.exp(-muestras.mean(axis=1))             # EMV por invarianza (sesgado)

cota = lam * np.exp(-2 * lam) / n                # Cramér-Rao para e^(-λ): τ'(λ)² / (n I(λ))
exacta = np.exp(-2 * lam) * (np.exp(lam / n) - 1) # varianza exacta del estimador de Rao-Blackwell

print(f"Valor verdadero e^(-lambda) = {objetivo:.5f}")
print("estimador          media      varianza    ECM")
for nombre, t in [("indicador X1 = 0", tosco), ("Rao-Blackwell", rao_blackwell), ("EMV e^(-media)", emv)]:
    ecm = np.mean((t - objetivo) ** 2)
    print(f"{nombre:16s}  {t.mean():.5f}   {t.var():.3e}   {ecm:.3e}")
print(f"Varianza exacta de Rao-Blackwell: {exacta:.3e}   cota de Cramér-Rao: {cota:.3e}")
print(f"La varianza bajó {tosco.var() / rao_blackwell.var():.0f} veces al condicionar a la suma")

fig, ejes = plt.subplots(1, 2, figsize=(11, 3.8))
ejes[0].hist(tosco, bins=[-0.25, 0.25, 0.75, 1.25], rwidth=0.6)
ejes[0].set_title("Indicador del día 1: solo vale 0 o 1")
ejes[1].hist(rao_blackwell, bins=60, density=True, alpha=0.7)
ejes[1].axvline(objetivo, color="k", ls="--", label="e^(-2,5)")
ejes[1].set_title("Rao-Blackwell: ((n − 1)/n)^suma")
ejes[1].legend()
plt.tight_layout()
plt.savefig("rao_blackwell_fallas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python rao_blackwell_fallas.py
```

3. Mira la tabla y la figura `rao_blackwell_fallas.png`.

**Qué observar:** las medias del indicador ($0{,}0805$) y de Rao-Blackwell ($0{,}0822$) quedan cerca de $e^{-2{,}5}=0{,}0821$: los dos son insesgados. La varianza baja de $7{,}40\cdot10^{-2}$ a $2{,}85\cdot10^{-4}$, unas 259 veces, y la de Rao-Blackwell casi toca la cota de Cramér-Rao, $2{,}81\cdot10^{-4}$, sin bajar de ella. El EMV, sesgado ($0{,}0839$), tiene un error cuadrático medio algo mayor, $2{,}96\cdot10^{-4}$.

## El teorema de Lehmann-Scheffé: suficiente y completo da el insesgado óptimo

Rao-Blackwell mejora cualquier estimador, pero dos estimadores insesgados distintos podrían dar, al condicionarlos, dos funciones de $S$ distintas, y no sabríamos cuál es mejor. La completitud del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) cierra esa puerta: si $S$ es completo, hay una sola función de $S$ insesgada.

**Teorema 5.5** (Lehmann-Scheffé). Sea $S$ un estadístico suficiente y completo para $\theta$ y $g(S)$ un estimador insesgado de $\tau(\theta)$ con varianza finita. Entonces $g(S)$ es el único EIVM de $\tau(\theta)$, salvo igualdad con probabilidad 1.

La idea: cualquier insesgado, condicionado a $S$, se vuelve una función insesgada de $S$; por la completitud esa función es $g(S)$; y condicionar no aumenta la varianza.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ls).** Sea $T$ un estimador insesgado cualquiera de $\tau(\theta)$ con varianza finita y $h(S)=E(T\mid S)$. Por [Teorema 5.2](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-rb), $h(S)$ es insesgado y $\operatorname{Var}_\theta h(S)\le\operatorname{Var}_\theta T$. Entonces

$$
E_\theta\bigl[h(S)-g(S)\bigr]=\tau(\theta)-\tau(\theta)=0\qquad\text{para todo }\theta.
$$

Como $S$ es completo, una función de $S$ con esperanza cero para todo $\theta$ es cero con probabilidad 1: $h(S)=g(S)$ casi seguramente. Luego $\operatorname{Var}_\theta g(S)=\operatorname{Var}_\theta h(S)\le\operatorname{Var}_\theta T$ para todo $\theta$, y $g(S)$ es un EIVM.

Unicidad: si $T$ es otro EIVM, $\operatorname{Var}_\theta T\le\operatorname{Var}_\theta g(S)=\operatorname{Var}_\theta E(T\mid S)$, y por la parte (3) de Rao-Blackwell la igualdad obliga a $T=E(T\mid S)=g(S)$ con probabilidad 1. $\blacksquare$

∎

Erich Lehmann y Henry Scheffé lo publicaron en 1950, en el artículo donde definieron la completitud. Da dos recetas: condicionar un insesgado simple a $S$ (lo que hicimos con el indicador) o adivinar directamente una función de $S$ con la esperanza correcta.

*Diagrama: **De la factorización al estimador óptimo, qué implica qué.** Cuatro cajas encadenadas: la factorización del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) da un suficiente $S$; Rao-Blackwell cambia cualquier insesgado $T$ por $E(T\mid S)$; la completitud deja una sola función insesgada de $S$; Lehmann-Scheffé concluye que esa función es el EIVM. Debajo de cada caja, lo que el paso necesita, y abajo el atajo: una función insesgada de un suficiente completo ya es óptima.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-1))

**Ejemplo 5.6** (tres EIVM de la fábrica). **La vida media.** Con $X_i\sim\text{Exp}$ de media $\theta$, $S=\sum X_i$ es suficiente y completo (familia exponencial de rango completo, [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html)). $\bar X=S/n$ es insesgado, luego es el EIVM de $\theta$: $1231{,}35$ horas.

**La tasa.** El EMV de $\lambda=1/\theta$ es $n/S$, pero no es insesgado. Como $S\sim\text{Gamma}(n,\lambda)$ con tasa $\lambda$,

$$
E\Bigl(\frac1S\Bigr)=\int_0^\infty\frac1s\,\frac{\lambda^ns^{n-1}e^{-\lambda s}}{\Gamma(n)}\,ds=\frac{\lambda\,\Gamma(n-1)}{\Gamma(n)}=\frac{\lambda}{n-1},
$$

así que $E(n/S)=\frac{n}{n-1}\lambda$ y el EIVM es $(n-1)/S$: con las 40 baterías, $39/49\,254=7{,}918\cdot10^{-4}$ por hora, frente al EMV $8{,}121\cdot10^{-4}$.

**La autonomía.** Con una muestra normal, $(\bar X,S^2)$ es suficiente y completo, y $\bar X$ y $S^2$ son insesgados ([cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html)): son los EIVM de $\mu$ y $\sigma^2$. Para las 20 baterías, 11,645 h y $0{,}7068^2=0{,}4995$ h².

*Diagrama: **Cómo encontrar el EIVM.** Un diagrama de decisión. ¿Hay un suficiente completo $S$? Si lo hay y se ve una $g(S)$ insesgada, esa es; si no se ve, se condiciona un insesgado simple a $S$. Si no hay suficiente completo, se mira si algún insesgado alcanza la cota de Cramér-Rao; si ninguno la alcanza, puede no existir EIVM, y se compara por error cuadrático medio o con $n\to\infty$. Al pie, la pregunta que siempre queda: ¿el EIVM es razonable?* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-7))

## La información de Fisher y sus dos expresiones

El [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) definió el *score* $U(\theta)=\frac{\partial}{\partial\theta}\log f(X;\theta)$ y la **información de Fisher** (*Fisher information*) de una observación, y demostró sus dos expresiones bajo las condiciones de regularidad:

$$
I(\theta)=E_\theta\Bigl[\Bigl(\frac{\partial}{\partial\theta}\log f(X;\theta)\Bigr)^2\Bigr]=-E_\theta\Bigl[\frac{\partial^2}{\partial\theta^2}\log f(X;\theta)\Bigr].\tag{5.2}
$$

La primera es la varianza del *score*; la segunda, la curvatura media de la log-verosimilitud en el valor verdadero. Aquí hacen falta tres extensiones.

**Proposición 5.7** (información de la muestra, reparametrización y caso vectorial). 1. Para una muestra aleatoria simple de tamaño $n$, la información es $I_n(\theta)=nI(\theta)$.
2. Si $\theta=h(\eta)$ con $h$ derivable, la información respecto de $\eta$ es $I^*(\eta)=I\bigl(h(\eta)\bigr)\,h'(\eta)^2$.
3. Si $\theta=(\theta_1,\dots,\theta_k)$, la **matriz de información** tiene entradas $I_{jk}(\theta)=E_\theta\bigl[\partial_j\log f\cdot\partial_k\log f\bigr]=-E_\theta\bigl[\partial_j\partial_k\log f\bigr]$.

**Demostración · [Proposición 5.7](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-info-n).** (1) El *score* de la muestra es $U_n(\theta)=\sum_{i=1}^n\frac{\partial}{\partial\theta}\log f(X_i;\theta)$, una suma de $n$ variables independientes con media cero y varianza $I(\theta)$ cada una; la varianza de la suma es $nI(\theta)$.

(2) Por la regla de la cadena, $\frac{\partial}{\partial\eta}\log f(x;h(\eta))=U\bigl(h(\eta)\bigr)\,h'(\eta)$; al elevar al cuadrado y tomar esperanza sale $I(h(\eta))\,h'(\eta)^2$.

(3) Se repite la demostración de [(5.2)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-info) del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) con derivadas parciales: derivar $\int\partial_jf\,dx=0$ respecto de $\theta_k$ da $E[\partial_j\partial_k\log f]+E[\partial_j\log f\,\partial_k\log f]=0$. $\blacksquare$

∎

Para la vida exponencial con media $\theta$, $\log f=-\log\theta-x/\theta$, $\partial^2_\theta\log f=1/\theta^2-2x/\theta^3$ e $I(\theta)=1/\theta^2$. Con la tasa, $\theta=1/\lambda$, $h'(\lambda)=-1/\lambda^2$ e $I^*(\lambda)=\lambda^2\cdot\lambda^{-4}=1/\lambda^2$. Para la Poisson, $I(\lambda)=1/\lambda$; para la normal con $(\mu,\sigma^2)$, la matriz es diagonal con $1/\sigma^2$ y $1/(2\sigma^4)$. Con 40 baterías, $I_{40}(\hat\theta)=40/1231{,}35^2=2{,}64\cdot10^{-5}$.

*Diagrama: **La información es curvatura.** La log-verosimilitud relativa $\ell(\theta)-\ell(\hat\theta)$ de la vida media con las primeras 10 baterías ($\hat\theta=891{,}1$) y con las 40 ($\hat\theta=1231{,}35$). La de 40 datos es más cerrada: su curvatura en el máximo, $n/\hat\theta^2$, es el doble. La línea en $-1{,}92$ corta cada curva en un intervalo de verosimilitud, que el [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) justifica con el teorema de Wilks.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-5))

## La desigualdad de Cramér-Rao, con su demostración por Cauchy-Schwarz

> **Imagínalo así.** Una balanza de cocina tiene una resolución: por más que se pese con cuidado, no distingue un gramo de otro. La muestra tiene la suya respecto del parámetro, y es la información de Fisher. Si la log-verosimilitud es muy curva, dos valores cercanos de $\theta$ dan datos que se ven distintos y se pueden separar; si es plana, ningún método los separa. La cota de Cramér-Rao convierte esa resolución en un piso para la varianza.

**Teorema 5.8** (desigualdad de Cramér-Rao). Sea $X_1,\dots,X_n$ una muestra de $f(x;\theta)$, $\theta$ en un intervalo abierto $\Theta$, que cumple:

- (R1) el soporte $\{x:f(x;\theta)>0\}$ no depende de $\theta$;
- (R2) $f$ es derivable en $\theta$ y se puede derivar bajo el signo integral en $\int L(\theta;x)\,dx=1$ y en $\int T(x)L(\theta;x)\,dx$;
- (R3) $0<I(\theta)<\infty$.

Si $T$ es un estimador de varianza finita con $E_\theta T=\tau(\theta)$ derivable, entonces

$$
\operatorname{Var}_\theta T\ \ge\ \frac{\tau'(\theta)^2}{nI(\theta)}\qquad\text{para todo }\theta.\tag{5.3}
$$

Si $\tau(\theta)=\theta$, la cota es $1/(nI(\theta))$.

La idea: el *score* tiene media cero, y su covarianza con cualquier insesgado es exactamente $\tau'(\theta)$; Cauchy-Schwarz dice que una covarianza no puede ser mayor que el producto de las desviaciones.

**Demostración · [Teorema 5.8](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-cr).** Sea $L(\theta;x)=\prod f(x_i;\theta)$ y $U=\frac{\partial}{\partial\theta}\log L(\theta;X)$, de modo que $\frac{\partial L}{\partial\theta}=U\,L$ donde $L>0$.

**Paso 1: el *score* tiene media cero.** Por (R2), derivando $\int L\,dx=1$,

$$
E_\theta U=\int\frac{\partial L}{\partial\theta}\,dx=\frac{d}{d\theta}\int L\,dx=0.
$$

**Paso 2: la covarianza con $T$.** Por (R2), derivando $\int T\,L\,dx=\tau(\theta)$,

$$
\tau'(\theta)=\int T(x)\frac{\partial L}{\partial\theta}\,dx=E_\theta(T\,U)=\operatorname{Cov}_\theta(T,U),
$$

donde la última igualdad usa $E_\theta U=0$.

**Paso 3: Cauchy-Schwarz.** Para dos variables con varianza finita, $\operatorname{Cov}(T,U)^2\le\operatorname{Var}T\cdot\operatorname{Var}U$ ([Probabilidad, cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html)). Luego $\tau'(\theta)^2\le\operatorname{Var}_\theta T\cdot\operatorname{Var}_\theta U$.

**Paso 4: la varianza del *score*.** $\operatorname{Var}_\theta U=E_\theta U^2=nI(\theta)$ por [Proposición 5.7](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-info-n), que es positiva y finita por (R3). Al dividir sale [(5.3)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-cota). $\blacksquare$

∎

Harald Cramér la publicó en su libro de 1946 y Rao en 1945; Maurice Fréchet (1943) y Georges Darmois (1945) habían llegado antes a versiones de ella. Si $T$ tiene sesgo $b(\theta)$, la misma cuenta con $\tau(\theta)=\theta+b(\theta)$ da $\operatorname{Var}_\theta T\ge(1+b'(\theta))^2/(nI(\theta))$ ([Ejercicio 5.4](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ejr-4)).

*Diagrama: **La demostración de Cramér-Rao en seis cajas.** El *score*; derivar $\int L=1$ da media cero; derivar $E T=\tau(\theta)$ da $\operatorname{Cov}(T,U)=\tau'(\theta)$; Cauchy-Schwarz acota su cuadrado; la varianza del *score* es $nI(\theta)$; despejar da la cota. Al costado, las condiciones de regularidad que usa cada paso, y abajo la condición de igualdad, que lleva a la familia exponencial.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-4))

> **Laboratorio interactivo: La cota de Cramér-Rao como piso: mueve n y mira la varianza de tres estimadores frente a la curva 1/(n I(θ))**
>
> Elige la población: la vida exponencial (media, mediana corregida $\operatorname{med}/c_n$, donde $c_n=E(\operatorname{med})/\theta$ tiende a $\ln2$, y $n$ veces el mínimo) o las fallas Poisson (media, varianza muestral $S^2$ y la media de la primera mitad de los días). Para 17 tamaños entre 2 y 100 se simulan 2000 muestras con semilla 2026, y se dibuja la varianza de cada estimador en escala logarítmica junto a la cota, que es una recta de pendiente $-1$. Mueve el tamaño marcado: la lectura da la eficiencia, cota sobre varianza, de cada uno.
>
> Para cada n se simulan 2000 muestras con la semilla de la lectura y se calcula la varianza de cada estimador. El eje vertical está dividido por θ² (o por λ): la cota 1/(n I(θ)) es entonces 1/n. Nada insesgado y regular baja de la línea.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-2

> **Laboratorio interactivo: La demostración de Cramér-Rao paso a paso: la covarianza entre el estimador y el score, Cauchy-Schwarz y la cota, con cada igualdad resaltada al avanzar**
>
> Elige un estimador insesgado de la vida media (la media, la mediana corregida $\operatorname{med}/c_n$ o $n$ veces el mínimo) y el tamaño $n$. Con semilla 2026 se simulan 600 muestras de baterías de media 1200 y cada una es un punto: su *score* $U$ en el eje horizontal y el estimador $T$ en el vertical. Avanza los cinco pasos: la lectura muestra la media del *score*, la covarianza (que vale 1), la correlación, la varianza del *score* y la cota, simuladas y exactas. Con la media, la nube es una recta.
>
> Cada punto es una muestra simulada de n baterías con θ = 1200: el score U = n(X̄ − θ)/θ² en el eje horizontal (multiplicado por 1000) y el estimador T en el vertical. Avanza los pasos y mira qué cantidad de la nube usa cada uno.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-3

**Ejemplo 5.9** (la cota con las baterías). Para la vida media, $1/(nI(\theta))=\theta^2/n$, y $\operatorname{Var}\bar X=\theta^2/n$: la media alcanza la cota. Con $\theta=1200$ y $n=40$, la desviación mínima posible de un insesgado es $1200/\sqrt{40}=189{,}7$ horas. Para $\tau(\theta)=P(X>1000)=e^{-1000/\theta}$, $\tau'(\theta)=\frac{1000}{\theta^2}e^{-1000/\theta}$ y la cota es $\bigl(\tfrac{1000}{\theta}\bigr)^2e^{-2000/\theta}/n$, que con $\theta=1200$ da $0{,}00328$: ningún insesgado estima esa probabilidad con desviación menor que $0{,}057$.

## Eficiencia y cuándo se alcanza la cota (la familia exponencial)

**Definición 5.10** (eficiencia). La **eficiencia** (*efficiency*) de un insesgado $T$ de $\tau(\theta)$ es $e_\theta(T)=\dfrac{\tau'(\theta)^2/(nI(\theta))}{\operatorname{Var}_\theta T}\le1$. $T$ es **eficiente** si $e_\theta(T)=1$ para todo $\theta$.

Un estimador eficiente es un EIVM, pero un EIVM no tiene por qué ser eficiente: la cota puede ser inalcanzable. ¿Cuándo se alcanza?

**Teorema 5.11** (igualdad en Cramér-Rao). Bajo las hipótesis de [Teorema 5.8](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-cr), un insesgado $T$ de $\tau(\theta)$, con $\tau'\ne0$, alcanza la cota para todo $\theta$ si y solo si existe una función $a(\theta)$ con

$$
\frac{\partial}{\partial\theta}\log L(\theta;x)=a(\theta)\bigl(T(x)-\tau(\theta)\bigr)\tag{5.4}
$$

para casi todo $x$, y eso ocurre si y solo si la densidad conjunta es de la familia exponencial de un parámetro con estadístico $T$: $L(\theta;x)=\exp\{c(\theta)T(x)+d(\theta)+h(x)\}$.

La idea: Cauchy-Schwarz es igualdad exactamente cuando una variable es función lineal de la otra; integrar esa relación lineal en $\theta$ produce el exponente de la familia exponencial.

**Demostración · [Teorema 5.11](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-igualdad).** La única desigualdad de la demostración de [Teorema 5.8](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-cr) es Cauchy-Schwarz, que es igualdad si y solo si $U-E U$ y $T-E T$ son linealmente dependientes con probabilidad 1: $U=a(\theta)(T-\tau(\theta))$, donde $a(\theta)$ puede depender de $\theta$ pero no de $x$ (y $a\ne0$, porque $\operatorname{Var}U=nI>0$). Eso es [(5.4)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-lineal).

Si vale [(5.4)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-lineal) para todo $\theta$, integramos en $\theta$ desde un $\theta_0$ fijo: con $c(\theta)=\int_{\theta_0}^\theta a$ y $d(\theta)=-\int_{\theta_0}^\theta a\tau$,

$$
\log L(\theta;x)=c(\theta)T(x)+d(\theta)+\log L(\theta_0;x),
$$

que es la familia exponencial con $h(x)=\log L(\theta_0;x)$.

Recíprocamente, si $\log L=c(\theta)T(x)+d(\theta)+h(x)$ con $c'\ne0$, entonces $U=c'(\theta)T(x)+d'(\theta)=c'(\theta)\bigl(T(x)-\tau(\theta)\bigr)$ con $\tau=-d'/c'$; como $E_\theta U=0$, $E_\theta T=\tau(\theta)$, y $U$ es lineal en $T$: hay igualdad. $\blacksquare$

∎

El teorema dice más de lo que parece: en una familia exponencial solo **una** función del parámetro, $\tau(\theta)=-d'(\theta)/c'(\theta)$ (y sus transformaciones afines), tiene un estimador eficiente, la media del estadístico natural. Para la exponencial es $\theta$, con $\bar X$; para la Poisson, $\lambda$, con $\bar X$. Para $e^{-\lambda}$ no hay eficiente: el EIVM $((n-1)/n)^S$ tiene eficiencia $\lambda e^{-2\lambda}/n$ entre $e^{-2\lambda}(e^{\lambda/n}-1)$, que con $\lambda=2{,}5$ y $n=60$ vale $0{,}979$, cerca de 1 pero no 1. Para la varianza de una normal, $S^2$ es EIVM con varianza $2\sigma^4/(n-1)$ y la cota es $2\sigma^4/n$: eficiencia $(n-1)/n$.

> **Laboratorio interactivo: La uniforme (0, θ) rompe la cota: mueve n y mira cómo la varianza del estimador basado en el máximo baja como 1/n², por debajo de la supuesta cota, porque el soporte depende de θ**
>
> Mueve $n$ de 1 a 100. La gráfica, en escala logarítmica, muestra la «cota» $\theta^2/n$ que daría Cramér-Rao aplicada a ciegas, la varianza exacta de $\frac{n+1}{n}X_{(n)}$, que es $\theta^2/(n(n+2))$, y la de $2\bar X$, que es $\theta^2/(3n)$; en el $n$ elegido, dos puntos simulados con 4000 muestras y semilla 2026. La lectura dice cuántas veces queda el estimador del máximo bajo la «cota» y por qué el *score* no tiene media cero aquí.
>
> Población U(0, θ) con θ = 1. En el n elegido se simulan 4000 muestras y se calculan los dos estimadores insesgados: (n + 1)/n · X₍ₙ₎ y 2X̄. La recta punteada es lo que daría Cramér-Rao si se aplicara a ciegas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-4

*Diagrama: **Por qué la uniforme escapa de la cota.** Las densidades de $U(0,\theta)$ y de $U(0,\theta+h)$ superpuestas. En la franja entre $\theta$ y $\theta+h$ la primera vale cero y la segunda no: el soporte se mueve con el parámetro, (R1) falla y derivar bajo la integral da un resultado falso. Al pie, la cuenta: $\int_0^\theta\partial_\theta(1/\theta)\,dx=-1/\theta$, pero $\frac{d}{d\theta}\int_0^\theta(1/\theta)\,dx=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-8))

## Eficiencia asintótica del EMV

Con muestras finitas la cota casi nunca se alcanza fuera de la familia exponencial. Con muestras grandes, en cambio, el EMV la alcanza casi siempre. El [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) demostró, bajo condiciones de regularidad, que

$$
\sqrt n\,\bigl(\hat\theta-\theta\bigr)\xrightarrow{d}N\Bigl(0,\frac1{I(\theta)}\Bigr).
$$

**Definición 5.12** (eficiencia asintótica). Un estimador $T_n$ con $\sqrt n(T_n-\tau(\theta))\xrightarrow{d}N(0,v(\theta))$ es **asintóticamente eficiente** si $v(\theta)=\tau'(\theta)^2/I(\theta)$ para todo $\theta$. La **eficiencia relativa asintótica** de $T_n$ frente a $T'_n$ es $v'(\theta)/v(\theta)$: el cociente de tamaños de muestra que dan la misma precisión.

**Proposición 5.13** (el EMV es asintóticamente eficiente). Bajo las condiciones del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html), $\hat\theta$ es asintóticamente eficiente para $\theta$, y si $g$ es derivable con $g'(\theta)\ne0$, $g(\hat\theta)$ es asintóticamente eficiente para $g(\theta)$.

**Demostración · [Proposición 5.13](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-emv-ef).** La primera parte es la normalidad asintótica, con $v=1/I(\theta)$, que es la cota con $\tau'=1$. Para la segunda, por el método delta (Taylor de primer orden de $g$ en $\theta$ y el lema de Slutsky, [Probabilidades avanzadas, cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)), $\sqrt n\bigl(g(\hat\theta)-g(\theta)\bigr)\xrightarrow{d}N\bigl(0,g'(\theta)^2/I(\theta)\bigr)$, y $g'(\theta)^2/I(\theta)$ es la cota para $\tau=g$. $\blacksquare$

∎

El EMV de la tasa, $n/S$, es sesgado con cualquier $n$, pero su varianza, $n^2\lambda^2/((n-1)^2(n-2))$, dividida por la cota $\lambda^2/n$, tiende a 1. Con las 40 baterías, $\hat\lambda=8{,}121\cdot10^{-4}$ con error estándar aproximado $\hat\lambda/\sqrt{40}=1{,}284\cdot10^{-4}$. Las eficiencias relativas asintóticas comparan estimadores razonables: la mediana de una normal frente a la media tiene $2/\pi=0{,}637$, y la mediana dividida por $\ln2$ frente a $\bar X$ en la exponencial tiene $(\ln2)^2=0{,}480$, porque la varianza asintótica de la mediana muestral es $1/(4f(m)^2)$ ([cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html)) y aquí vale $\theta^2$.

*Diagrama: **Eficiencias relativas asintóticas.** Barras horizontales entre 0 y 1: la mediana para la media de una normal, $0{,}637$; la mediana dividida por $\ln2$ para la vida media exponencial, $0{,}480$; $S^2$ para la tasa de una Poisson con $\lambda=2{,}5$, $1/(1+2\lambda)=0{,}167$; $S^2$ para la varianza de una normal, 1; $n$ veces el mínimo para la vida media, 0, porque su varianza no baja con $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-6))

¿Puede un estimador ganarle a la cota de forma asintótica? Joseph Hodges mostró en 1951 que sí, en un punto: para la media de una normal, el estimador que vale $\bar X$ si $|\bar X|\ge n^{-1/4}$ y 0 si no tiene varianza asintótica 0 en $\theta=0$ y $1$ en los demás puntos. El precio son las cercanías de 0, donde el error se dispara. Lucien Le Cam demostró en 1953 que los puntos de supereficiencia forman siempre un conjunto de medida cero: la cota es un piso para casi todo $\theta$.

*Diagrama: **La supereficiencia de Hodges cuesta caro cerca de cero.** El riesgo normalizado $n\cdot\text{ECM}$ en función de $\theta$ entre $-1$ y 1, para una normal de varianza 1. La media tiene riesgo 1, la cota, en todo punto. El de Hodges vale casi 0 en $\theta=0$, pero tiene dos jorobas a los costados que llegan a $5{,}6$ con $n=100$ y a $18{,}8$ con $n=1000$: cuanto más datos, más alto y más angosto el castigo.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-9))

## Cuando el insesgado óptimo es absurdo: los límites del criterio

El EIVM es óptimo dentro de los insesgados, pero la restricción puede ser mala idea.

**Ejemplo 5.14** (un insesgado que da −1). Con una sola observación $X\sim\text{Poi}(\lambda)$ se quiere estimar $e^{-2\lambda}$, la probabilidad de dos días seguidos sin fallas. Un estimador $g(X)$ es insesgado si

$$
\sum_{x=0}^\infty g(x)\frac{e^{-\lambda}\lambda^x}{x!}=e^{-2\lambda}\iff\sum_{x=0}^\infty g(x)\frac{\lambda^x}{x!}=e^{-\lambda}=\sum_{x=0}^\infty(-1)^x\frac{\lambda^x}{x!}\quad\text{para todo }\lambda>0.
$$

Dos series de potencias iguales en un intervalo tienen los mismos coeficientes: $g(x)=(-1)^x$ es el **único** insesgado y, por eso, el EIVM. Estima una probabilidad con $+1$ o $-1$, y su error cuadrático medio es $1-e^{-4\lambda}$, casi el máximo. El EMV sesgado $e^{-2X}$, siempre entre 0 y 1, tiene menos error para todo $\lambda$. Con $n\ge3$ días el EIVM es $(1-2/n)^S$, ya razonable: lo absurdo viene de pedir insesgamiento con casi nada de datos.

> **Laboratorio interactivo: El insesgado absurdo: con una sola observación Poisson, el único insesgado de e^(−2λ) es (−1)^X; mira sus valores negativos y compáralo con un estimador sesgado de menor error cuadrático**
>
> Mueve $\lambda$. Arriba, para cada $x$ de 0 a 10, el valor de $(-1)^x$, el de $\mathbf 1\{x\text{ par}\}$ y el de $e^{-2x}$, con puntos de tamaño proporcional a $P(X=x)$, y la línea del valor verdadero $e^{-2\lambda}$. Abajo, el error cuadrático medio exacto de los tres en función de $\lambda$. La lectura da, con 10 000 observaciones simuladas y semilla 2026, la media de cada uno (la del primero coincide con $e^{-2\lambda}$) y el porcentaje de veces que el insesgado da $-1$.
>
> Se estima e^(−2λ), la probabilidad de que dos días seguidos no haya fallas, con una sola observación X ~ Poisson(λ). (−1)^X es el único estimador insesgado; 1{X par} = max(0, (−1)^X) lo trunca en cero; e^(−2X) es el EMV por invarianza.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-5

Hay otros tres límites. **Puede no haber insesgados**: con $X\sim\text{Bin}(n,p)$, $E g(X)$ es un polinomio en $p$ de grado a lo sumo $n$ y nunca iguala a $1/p$ ([Ejercicio 5.7](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ejr-7)). **Un sesgado puede ganar**: con la autonomía normal, $n=20$ y $\sigma^2=0{,}81$, el error cuadrático medio de $S^2$ es $2\sigma^4/19=0{,}0691$, y el del divisor $n+1$, que el [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) mostró óptimo, $2\sigma^4/21=0{,}0625$. **El insesgamiento no es invariante**: $S^2$ es insesgado para $\sigma^2$ y $S$ es sesgado para $\sigma$, mientras que el EMV se transforma bien. Y en varias dimensiones, el estimador de James y Stein (1961) mejora en error cuadrático a la media de tres o más normales a la vez encogiéndola hacia un punto; esa idea de encoger es central en [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html).

*Diagrama: **Dónde vive cada estimador.** Tres rectángulos anidados: los insesgados contienen a los EIVM, que contienen a los eficientes. Eficientes: $\bar X$ para la vida media y para la tasa Poisson. EIVM no eficientes: $S^2$ para $\sigma^2$, $((n-1)/n)^{\sum X_i}$ para $e^{-\lambda}$ y $(n-1)/\sum X_i$ para la tasa exponencial. Insesgados no óptimos: $n X_{(1)}$ y la media de la mitad. Afuera, los sesgados útiles: el EMV $n/\sum X_i$, asintóticamente eficiente, y $S^2$ con divisor $n+1$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-10))

> **En la práctica.** **Dónde se usan estas cotas hoy.** Las bibliotecas no calculan EIVM, pero sí la información de Fisher: `statsmodels` ajusta los modelos lineales generalizados (`GLM`) con el *scoring* de Fisher, y los errores estándar que informa (`.bse`, `.cov_params()`) salen de invertir la matriz de información; `scipy.stats` devuelve EMV con `.fit`. En ingeniería de señales y en navegación, la cota de Cramér-Rao (*CRLB*) es la referencia con la que se juzga un algoritmo que estima una frecuencia, un retardo o una posición por GPS (*Global Positioning System*, sistema de posicionamiento global): si el algoritmo está cerca de la cota, no vale la pena buscar otro. En diseño de experimentos, elegir dónde medir para maximizar el determinante de la matriz de información es el criterio D-óptimo. En confiabilidad, el estimador $(1-t/S)^{n-1}$ de la probabilidad de sobrevivir a $t$ horas es el de Pugh para ensayos de vida exponenciales.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Con las 40 baterías, calcula el EIVM de la tasa $\lambda=1/\theta$ y su varianza, que es $\lambda^2/(n-2)$. Compárala con la cota de Cramér-Rao y da la eficiencia.

**Pista.** La cota para la tasa es $1/(nI^*(\lambda))=\lambda^2/n$.

**Solución.** EIVM: $39/49\,254=7{,}918\cdot10^{-4}$. Eficiencia $\frac{\lambda^2/n}{\lambda^2/(n-2)}=\frac{n-2}n=\frac{38}{40}=0{,}95$: no es eficiente, pero le falta poco. Con $\lambda$ estimado por $7{,}918\cdot10^{-4}$, su desviación es $7{,}918\cdot10^{-4}/\sqrt{38}=1{,}284\cdot10^{-4}$.

**Ejercicio 5.2** ★☆☆. Calcula la información de Fisher de una observación Bernoulli($p$) y la cota para estimar $p$ con $n$ observaciones. ¿La alcanza $\hat p$? Evalúa la desviación mínima en el lote de 200 celdas con $p=0{,}03$.

**Pista.** $\log f=x\log p+(1-x)\log(1-p)$. Deriva dos veces.

**Solución.** $-\partial_p^2\log f=x/p^2+(1-x)/(1-p)^2$, con esperanza $1/p+1/(1-p)=1/(p(1-p))$. Cota $p(1-p)/n$, igual a $\operatorname{Var}\hat p$: $\hat p$ es eficiente (familia exponencial con estadístico $\sum X_i$). Con $n=200$ y $p=0{,}03$: $\sqrt{0{,}03\cdot0{,}97/200}=0{,}0121$.

**Ejercicio 5.3** ★★☆. Demuestra que si $X_1,\dots,X_n$ son i.i.d. $\text{Poi}(\lambda)$ y $S=\sum X_i$, entonces $X_1\mid S=s\sim\text{Bin}(s,1/n)$.

**Pista.** $\sum_{i\ge2}X_i\sim\text{Poi}((n-1)\lambda)$ es independiente de $X_1$.

**Solución.** Para $0\le k\le s$, $P(X_1=k\mid S=s)=\dfrac{\frac{e^{-\lambda}\lambda^k}{k!}\cdot\frac{e^{-(n-1)\lambda}((n-1)\lambda)^{s-k}}{(s-k)!}}{\frac{e^{-n\lambda}(n\lambda)^s}{s!}}=\binom sk\Bigl(\frac1n\Bigr)^k\Bigl(\frac{n-1}n\Bigr)^{s-k}$, que no depende de $\lambda$ y es la masa binomial.

**Ejercicio 5.4** ★★☆. Demuestra que si $E_\theta T=\theta+b(\theta)$ con $b$ derivable, entonces $\operatorname{Var}_\theta T\ge(1+b'(\theta))^2/(nI(\theta))$, y que eso implica $\operatorname{ECM}(T)\ge b(\theta)^2+(1+b'(\theta))^2/(nI(\theta))$.

**Pista.** Aplica [Teorema 5.8](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-cr) con $\tau(\theta)=\theta+b(\theta)$ y recuerda que $\operatorname{ECM}=\operatorname{Var}+\operatorname{sesgo}^2$.

**Solución.** $T$ es insesgado para $\tau(\theta)=\theta+b(\theta)$, con $\tau'=1+b'$; la cota da la primera desigualdad. Como $\operatorname{ECM}(T)=\operatorname{Var}T+b(\theta)^2$, sale la segunda. Un sesgo con $b'<0$ puede bajar la varianza por debajo de $1/(nI)$, que es lo que hace el divisor $n+1$.

**Ejercicio 5.5** ★★☆. Con una muestra $N(\mu,\sigma^2)$ y $\sigma^2$ conocida, encuentra el EIVM de $\mu^2$ y muestra que puede ser negativo.

**Pista.** $E\bar X^2=\mu^2+\sigma^2/n$, y $\bar X$ es suficiente y completo.

**Solución.** $\bar X^2-\sigma^2/n$ es función de $\bar X$, suficiente y completo, e insesgado: es el EIVM por [Teorema 5.5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ls). Si $|\bar X|<\sigma/\sqrt n$, es negativo, y $\mu^2\ge0$. Truncarlo en cero, $\max(\bar X^2-\sigma^2/n,0)$, da menos error cuadrático y deja de ser insesgado.

**Ejercicio 5.6** ★★☆. Para la vida exponencial, calcula la información respecto de $\eta=\log\theta$. ¿Qué tiene de especial y qué sugiere para construir un intervalo para $\theta$?

**Pista.** Usa la parte (2) de [Proposición 5.7](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-info-n) con $\theta=e^\eta$.

**Solución.** $I^*(\eta)=I(e^\eta)\,e^{2\eta}=\theta^{-2}\theta^2=1$: no depende del parámetro. En la escala logarítmica la precisión es la misma para todo $\theta$, y $\log\bar X\pm1{,}96/\sqrt n$ es un intervalo razonable que se lleva de vuelta con la exponencial; el [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html) lo compara con el exacto.

**Ejercicio 5.7** ★★★. Demuestra que si $X\sim\text{Bin}(n,p)$ con $0<p<1$, no existe ningún estimador insesgado de $1/p$.

**Pista.** $E_p g(X)$ es un polinomio en $p$. ¿Qué le pasa a $1/p$ cuando $p\to0$?

**Solución.** $E_pg(X)=\sum_{x=0}^ng(x)\binom nxp^x(1-p)^{n-x}$ es un polinomio en $p$, acotado en $(0,1)$ y con límite $g(0)$ cuando $p\to0^+$. Pero $1/p\to\infty$. Ningún polinomio coincide con $1/p$ en todo $(0,1)$.

**Ejercicio 5.8** ★★★. En $U(0,\theta)$, el máximo $X_{(n)}$ es suficiente y completo ([cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html)). Demuestra que $\frac{n+1}nX_{(n)}$ es el EIVM de $\theta$ y que su varianza es $\theta^2/(n(n+2))$.

**Pista.** La densidad de $X_{(n)}$ es $nx^{n-1}/\theta^n$ en $(0,\theta)$.

**Solución.** $E X_{(n)}=\int_0^\theta x\,nx^{n-1}\theta^{-n}dx=\frac{n}{n+1}\theta$ y $E X_{(n)}^2=\frac n{n+2}\theta^2$. El estimador es insesgado y función del suficiente completo: es el EIVM. $\operatorname{Var}X_{(n)}=\theta^2\bigl(\frac n{n+2}-\frac{n^2}{(n+1)^2}\bigr)=\frac{n\theta^2}{(n+1)^2(n+2)}$, y al multiplicar por $(n+1)^2/n^2$ queda $\theta^2/(n(n+2))$, menor que $\theta^2/n$: no contradice a Cramér-Rao porque falla (R1).

**Ejercicio 5.9** ★★★. Con la autonomía normal, $n=20$ y $\sigma^2=0{,}81$, calcula el error cuadrático medio de $\frac1c\sum(X_i-\bar X)^2$ para $c=n-1$, $n$ y $n+1$, y la eficiencia de $S^2$.

**Pista.** $\sum(X_i-\bar X)^2/\sigma^2\sim\chi^2_{n-1}$, con media $n-1$ y varianza $2(n-1)$.

**Solución.** $\operatorname{ECM}=\sigma^4\bigl[2(n-1)/c^2+((n-1)/c-1)^2\bigr]$, con $\sigma^4=0{,}6561$: $c=19$: $0{,}0691$; $c=20$: $0{,}0640$; $c=21$: $0{,}0625$. La eficiencia de $S^2$ es $(n-1)/n=0{,}95$.

## Con la IA

### Prompt para la IA: ¿Rao-Blackwell o Lehmann-Scheffé?

```
Dame cinco familias (Poisson, exponencial, normal con media conocida, geométrica, uniforme en (0, θ)) y una función del parámetro para cada una. Para cada caso yo diré cuál es el suficiente completo, qué insesgado simple condicionaría y cuál es el EIVM. Corrígeme con la cuenta de la esperanza condicional cuando me equivoque.
```

### Prompt para la IA: Revisa mi demostración de Cramér-Rao

```
Te voy a pasar mi demostración de la desigualdad de Cramér-Rao. Revisa que diga dónde usa que el soporte no depende de θ, dónde deriva bajo la integral, por qué la esperanza del score es cero y por qué la covarianza con el estimador es τ′(θ). Señala el primer paso sin justificar, sin darme la demostración correcta.
```

## La idea clave

Entre los estimadores insesgados se busca el de menor varianza para todo $\theta$ a la vez. Rao-Blackwell construye mejoras: condicionar a un suficiente conserva la media y baja la varianza, por Pitágoras. Lehmann-Scheffé dice cuándo se llega al final: si el suficiente es completo, hay una sola función insesgada de él, y es el EIVM. La cota de Cramér-Rao, demostrada con Cauchy-Schwarz entre el estimador y el *score*, dice cuánto puede bajar la varianza cuando el soporte no depende del parámetro; solo la familia exponencial la alcanza, y el EMV la alcanza a la larga. Y el criterio tiene límites: el único insesgado puede ser absurdo y un sesgado puede equivocarse menos. **Condicionar a un estadístico suficiente y completo convierte cualquier estimador insesgado en el mejor.**

## Pruébate

### Pruébate

- **¿Qué tres propiedades tiene $E(T\mid S)$ según Rao-Blackwell?**
  Respuesta: Es un estadístico (no depende de $\theta$, porque $S$ es suficiente), es insesgado si $T$ lo es y su varianza no supera la de $T$.
- **¿Para qué hace falta la completitud en Lehmann-Scheffé?**
  Respuesta: Para que haya una sola función de $S$ insesgada; así cualquier insesgado condicionado a $S$ termina en el mismo estimador.
- **¿Cuál es el EIVM de $e^{-\lambda}$ con $n$ días de fallas Poisson, y cuánto da con la fábrica?**
  Respuesta: $((n-1)/n)^{\sum X_i}$; con 127 fallas en 60 días, $(59/60)^{127}=0{,}1183$.
- **¿Qué desigualdad da la cota de Cramér-Rao y entre qué variables?**
  Respuesta: Cauchy-Schwarz entre el estimador $T$ y el *score* $U$, cuya covarianza es $\tau'(\theta)$ y cuya varianza es $nI(\theta)$.
- **¿Cuándo se alcanza la cota?**
  Respuesta: Cuando el *score* es lineal en $T$, es decir, en una familia exponencial de un parámetro y solo para la media de su estadístico natural.
- **¿Por qué la uniforme $(0,\theta)$ tiene estimadores con varianza menor que $\theta^2/n$?**
  Respuesta: Porque su soporte depende de $\theta$: no se puede derivar bajo la integral y la cota no se aplica.
- **¿El EMV de la tasa exponencial es eficiente?**
  Respuesta: No con $n$ fijo (es sesgado), pero sí asintóticamente: su varianza dividida por la cota tiende a 1.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Basu y cómo demuestra la independencia de $\bar X$ y $S^2$ en la normal sin calcular ninguna distribución?
   Pista: busca «Basu's theorem ancillary complete sufficient».
2. ¿Qué es la cota de Bhattacharyya y cómo mejora la de Cramér-Rao cuando ningún insesgado la alcanza?
   Pista: busca «Bhattacharyya bound higher order derivatives».
3. ¿Qué cota inferior de la varianza vale para la uniforme $(0,\theta)$, sin derivar bajo la integral?
   Pista: busca «Chapman-Robbins bound» o «Hammersley-Chapman-Robbins».
4. ¿Qué es un estimador admisible y por qué el de James-Stein muestra que la media no lo es en dimensión 3 o más?
   Pista: busca «Stein's paradox admissibility shrinkage».
5. ¿Qué es la cota de Cramér-Rao bayesiana o de van Trees, y para qué se usa en procesamiento de señales?
   Pista: busca «van Trees inequality Bayesian Cramér-Rao».
6. ¿Qué es un diseño D-óptimo y cómo se calcula con la matriz de información?
   Pista: busca «D-optimal design Fisher information determinant».

## Para saber más

### Para saber más

- [Rao–Blackwell theorem](https://en.wikipedia.org/wiki/Rao%E2%80%93Blackwell_theorem) · enunciado, demostración y ejemplos, en inglés
- [Lehmann–Scheffé theorem](https://en.wikipedia.org/wiki/Lehmann%E2%80%93Scheff%C3%A9_theorem) · el teorema y su relación con la completitud, en inglés
- [Cramér–Rao bound](https://en.wikipedia.org/wiki/Cram%C3%A9r%E2%80%93Rao_bound) · la cota, sus condiciones, el caso vectorial y la historia, en inglés
- [Fisher information](https://en.wikipedia.org/wiki/Fisher_information) · definiciones, reparametrización y la matriz de información, en inglés
- [Hodges' estimator](https://en.wikipedia.org/wiki/Hodges%27_estimator) · el ejemplo de supereficiencia y por qué no contradice la teoría, en inglés
- [C. R. Rao en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Rao/) · biografía del autor de la cota y del teorema de Rao-Blackwell, en inglés
- [Generalized Linear Models en statsmodels](https://www.statsmodels.org/stable/glm.html) · el ajuste por scoring de Fisher y los errores estándar que salen de la información, en inglés

---

# Estimación por intervalos

*Decir que las baterías duran 1231 horas en promedio es decir demasiado: con otras 40 baterías saldría otro número. Lo honesto es dar un rango, de 924 a 1724 horas, y una garantía sobre el método que lo produjo. Este capítulo construye esos rangos con **cantidades pivotales**, con la inversión de la distribución de un estimador y con la normalidad asintótica del EMV; arma los intervalos clásicos para medias, varianzas y proporciones, y muestra que el intervalo de Wald para una proporción, el de los libros de bachillerato, puede cubrir el 26 % de las veces cuando promete el 95 %. Al final, la cuenta que pide toda jefatura: cuántas baterías más hacen falta para partir el error a la mitad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html) encontró el mejor estimador puntual de la vida media de las baterías, $\bar X=1231{,}35$ horas. Pero un número solo no dice cuánto confiar en él: con otra muestra de 40 baterías el promedio sería otro. Este capítulo convierte la distribución muestral del estimador, que los capítulos [2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) y [3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) calcularon, en un rango de valores plausibles con una probabilidad de acierto controlada.

## Qué significa 95 %: una afirmación sobre el método, no sobre el intervalo

> **Imagínalo así.** En una feria, un juego consiste en lanzar aros a una estaca clavada en el suelo. La estaca no se mueve; los aros caen cada vez en un lugar distinto. Un buen jugador embona 95 de cada 100. Después de un lanzamiento, el aro rodea la estaca o no la rodea: no tiene sentido decir que ese aro la rodea «con probabilidad 0,95». El 95 % describe al jugador. En un intervalo de confianza, la estaca es el parámetro, fijo y desconocido; el aro es el intervalo, que cambia con cada muestra.

**Definición 6.1** (intervalo de confianza). Sean $L(X)\le U(X)$ dos estadísticos. El intervalo aleatorio $[L(X),U(X)]$ es un **intervalo de confianza** (*confidence interval*) de nivel $1-\alpha$ para $\tau(\theta)$ si

$$
P_\theta\bigl(L(X)\le\tau(\theta)\le U(X)\bigr)\ \ge\ 1-\alpha\qquad\text{para todo }\theta\in\Theta.\tag{6.1}
$$

La probabilidad de la izquierda es la **cobertura** (*coverage*) en $\theta$; su ínfimo sobre $\Theta$ es el **coeficiente de confianza**. Con los datos observados, $[L(x),U(x)]$ es la estimación por intervalo. Si $L=-\infty$ o $U=+\infty$, es una **cota de confianza** superior o inferior.

En [(6.1)](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#eq:inf06-cobertura) lo aleatorio son $L(X)$ y $U(X)$; $\theta$ está fijo. Una vez calculado el intervalo (923,8; 1723,6) de la sección siguiente, la frase «$\theta$ está entre 923,8 y 1723,6 con probabilidad 0,95» es falsa o, mejor dicho, no tiene sentido en este marco: $\theta$ está o no está. Lo que vale 0,95 es la proporción de muestras, en una repetición imaginaria del muestreo, cuyo intervalo atrapa a $\theta$. Un intervalo con probabilidad sobre el parámetro es otra cosa, el intervalo de credibilidad de [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html), que pide una distribución a priori.

**Observación 6.2** (La fábrica). Celdas Ejemplo probó 40 baterías en el banco de vida acelerada; su vida se modela como exponencial con media $\theta$, y la suma de las vidas fue $\sum x_i=49\,254$ horas. En el ciclo de autonomía midió 20 baterías, modeladas como $N(\mu,\sigma^2)$, con $\bar x=11{,}645$ h y $s=0{,}7068$ h. En la inspección de un lote, 7 de 200 celdas salieron defectuosas. Y la línea registró 127 fallas en 60 días. Las cuatro preguntas de este capítulo son las mismas: ¿entre qué valores está el parámetro?

> **Laboratorio interactivo: Cien intervalos de cien muestras: mira cuáles atrapan la duración media real y cambia el nivel de confianza**
>
> Elige el método (exacto con el pivote $\chi^2$ o asintótico de Wald), el nivel y el número de baterías por muestra. Con semilla 2026 se simulan cien muestras de baterías con vida media 1200 h y se apilan sus intervalos; los que no contienen 1200 salen en naranja. La lectura cuenta los aciertos, por qué lado falla cada intervalo y el ancho medio. «Repetir 100 000 veces» calcula la cobertura a la larga, por tandas, y la compara con el nivel nominal.
>
> Cada renglón es una muestra distinta de n baterías de vida media θ = 1200 h y su intervalo. La línea vertical es el θ verdadero, que en la vida real nadie conoce. El nivel habla del método: de cada cien renglones, cuántos atrapan la línea.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-lab-1

*Diagrama: **Cincuenta intervalos de cincuenta muestras.** Cada renglón es una muestra simulada de 40 baterías de vida media 1200 h, con su intervalo exacto del 95 %. La línea vertical es $\theta=1200$. Tres intervalos, en naranja, no la contienen: lo esperado es dos o tres de cada cincuenta. Los intervalos cambian de centro y de ancho de una muestra a otra; la línea no se mueve.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-1))

## El método de la cantidad pivotal

**Definición 6.3** (cantidad pivotal). Una **cantidad pivotal** (*pivotal quantity*) es una función $Q(X,\theta)$ de la muestra y del parámetro cuya distribución no depende de $\theta$.

$Q$ no es un estadístico, porque depende de $\theta$; pero sus probabilidades se pueden calcular sin conocer $\theta$. Ejemplos: con $X_i\sim N(\mu,\sigma^2)$ y $\sigma$ conocida, $(\bar X-\mu)/(\sigma/\sqrt n)\sim N(0,1)$; con $X_i\sim U(0,\theta)$, $X_{(n)}/\theta$ tiene densidad $nu^{n-1}$ en $(0,1)$. Un contraejemplo: $\bar X-\mu$ en la normal con $\sigma$ desconocida tiene distribución $N(0,\sigma^2/n)$, que depende del parámetro $\sigma$.

**Teorema 6.4** (método de la cantidad pivotal). Sea $Q(X,\theta)$ una cantidad pivotal y $q_1<q_2$ con $P(q_1\le Q\le q_2)=1-\alpha$. Entonces el conjunto

$$
C(X)=\{\theta\in\Theta:\ q_1\le Q(X,\theta)\le q_2\}
$$

cumple $P_\theta(\theta\in C(X))=1-\alpha$ para todo $\theta$. Si $Q(x,\theta)$ es continua y estrictamente monótona en $\theta$ para cada $x$, $C(X)$ es un intervalo cuyos extremos son las soluciones de $Q(X,\theta)=q_1$ y $Q(X,\theta)=q_2$.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-metodo-pivote).** Para cada $\theta$ fijo, los sucesos $\{\theta\in C(X)\}$ y $\{q_1\le Q(X,\theta)\le q_2\}$ son el mismo, por la definición de $C$. Como la distribución de $Q(X,\theta)$ bajo $P_\theta$ no depende de $\theta$, la probabilidad es $1-\alpha$ para todo $\theta$. Si $Q$ es, por ejemplo, decreciente en $\theta$, la desigualdad $q_1\le Q(X,\theta)\le q_2$ equivale a $\theta_2(X)\le\theta\le\theta_1(X)$, con $Q(X,\theta_j(X))=q_j$, que existen y son únicos por la continuidad y la monotonía. $\blacksquare$

∎

**Proposición 6.5** (el pivote de la vida exponencial). Si $X_1,\dots,X_n$ son i.i.d. exponenciales con media $\theta$, entonces $Q=2\sum X_i/\theta\sim\chi^2_{2n}$.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-pivote-exp).** $X_i/\theta$ es exponencial de media 1, y $2X_i/\theta$ es exponencial de media 2, que es la $\text{Gamma}(1,\tfrac12)$ con tasa $\tfrac12$, es decir, la $\chi^2_2$ ([Probabilidad, cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html)). Las $n$ variables $2X_i/\theta$ son independientes, y la suma de gammas independientes con la misma tasa es gamma con la suma de las formas ([Probabilidad, cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)): $\text{Gamma}(n,\tfrac12)=\chi^2_{2n}$. $\blacksquare$

∎

Con la convención de cuantiles superiores del [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html), $P(\chi^2_{2n}>\chi^2_{2n;a})=a$, el método da

$$
\Bigl[\frac{2\sum X_i}{\chi^2_{2n;\alpha/2}},\ \frac{2\sum X_i}{\chi^2_{2n;1-\alpha/2}}\Bigr].\tag{6.2}
$$

Con las 40 baterías, $\chi^2_{80;0{,}975}=57{,}15$ y $\chi^2_{80;0{,}025}=106{,}63$, y el intervalo del 95 % para la vida media es $98\,508/106{,}63=923{,}8$ hasta $98\,508/57{,}15=1723{,}6$ horas. No es simétrico alrededor de $1231{,}35$: se estira hacia arriba, como la distribución de $\bar X$.

*Diagrama: **El pivote $\chi^2_{80}$ y su inversión.** Arriba, la densidad de $\chi^2_{80}$ con el área central de 0,95 sombreada entre 57,15 y 106,63. Abajo, el eje de $\theta$. Como $\theta=98\,508/Q$ decrece, las flechas se cruzan: el cuantil grande da el extremo de abajo, 923,8, y el chico, el de arriba, 1723,6. El punto negro es $\bar x=1231{,}35$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-2))

> **Laboratorio interactivo: Una cantidad pivotal a mano: elige la población (normal con σ conocida, normal con σ desconocida, exponencial) y mira cómo se despeja el parámetro de la desigualdad del pivote, paso a paso**
>
> Elige la población, con los datos de la fábrica, y el nivel. Avanza los cinco pasos: el pivote y su distribución, los cuantiles que encierran $1-\alpha$, la desigualdad con el pivote escrito, el parámetro despejado y el intervalo con los datos. Arriba se ve la densidad del pivote con la región central sombreada; abajo, el eje del parámetro, donde el intervalo aparece al final. Con la exponencial, mira cómo se dan vuelta los cuantiles al despejar.
>
> Arriba, la distribución de la cantidad pivotal, que no depende del parámetro. Abajo, el eje del parámetro: el intervalo aparece cuando se despeja.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-lab-3

Con la uniforme, $X_{(n)}/\theta\in[\alpha^{1/n},1]$ con probabilidad $1-\alpha$ da el intervalo $[X_{(n)},\,X_{(n)}\alpha^{-1/n}]$, que es el más corto posible con ese pivote ([Ejercicio 6.4](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-ejr-4)).

## El método estadístico: invertir la distribución del estimador

No siempre hay un pivote a la vista, sobre todo con datos discretos. Jerzy Neyman propuso en 1937 un método general: para cada $\theta$, encontrar dónde cae el estadístico $T$ con probabilidad alta, y quedarse con los $\theta$ compatibles con el $T$ observado.

> **Imagínalo así.** Un sastre tiene, para cada talla de cliente, el rango de largos de manga que le quedan bien. Si llega una camisa con manga de 62 cm, el sastre no adivina al dueño: mira en qué tallas 62 cm está dentro del rango, y esas son las tallas posibles. La «banda de confianza» es la tabla del sastre.

**Lema 6.6** (la función de distribución evaluada en la variable). Sea $T$ una variable cualquiera con función de distribución $F$. Para todo $u\in[0,1]$, $P\bigl(F(T)\le u\bigr)\le u$, con igualdad si $F$ es continua. Lo mismo vale para $G(t)=P(T\ge t)$: $P\bigl(G(T)\le u\bigr)\le u$.

**Demostración · [Lema 6.6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-lema-f).** Sea $t^*=\sup\{t:F(t)\le u\}$ (si el conjunto es vacío la probabilidad es 0). Como $F$ es creciente, $\{F(T)\le u\}$ es $\{T\le t^*\}$ si $F(t^*)\le u$, y $\{T<t^*\}$ si no. En el primer caso la probabilidad es $F(t^*)\le u$; en el segundo es $F(t^{*-})=\lim_{t\uparrow t^*}F(t)\le u$, porque $F(t)\le u$ para todo $t<t^*$. Si $F$ es continua, $F(T)$ es uniforme ([Probabilidad, cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html)) y hay igualdad. Para $G$ se aplica lo mismo a $-T$. $\blacksquare$

∎

**Teorema 6.7** (método estadístico). Sea $T$ un estadístico cuya distribución es **estocásticamente creciente** en $\theta$: $F(t;\theta)=P_\theta(T\le t)$ y $G(t;\theta)=P_\theta(T\ge t)$ son, para cada $t$, continuas, $F$ decreciente y $G$ creciente en $\theta$. Para el $t$ observado, sean $\theta_U(t)$ con $F(t;\theta_U)=\alpha/2$ y $\theta_L(t)$ con $G(t;\theta_L)=\alpha/2$. Entonces $[\theta_L(T),\theta_U(T)]$ es un intervalo de confianza de nivel al menos $1-\alpha$, con nivel exacto $1-\alpha$ si $T$ es continua.

La idea: el intervalo falla por arriba solo si $T$ cayó en la cola izquierda de su propia distribución, lo que pasa con probabilidad $\alpha/2$ a lo sumo, y lo mismo por abajo.

**Demostración · [Teorema 6.7](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-neyman).** Fija el $\theta$ verdadero. Como $F(t;\cdot)$ es decreciente, $\theta>\theta_U(T)$ implica $F(T;\theta)\le F(T;\theta_U(T))=\alpha/2$; por el [Lema 6.6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-lema-f), $P_\theta(\theta>\theta_U(T))\le P_\theta(F(T;\theta)\le\alpha/2)\le\alpha/2$. Igual, como $G(t;\cdot)$ es creciente, $\theta<\theta_L(T)$ implica $G(T;\theta)\le\alpha/2$, con probabilidad a lo sumo $\alpha/2$. La probabilidad de fallar es a lo sumo $\alpha$. Si $T$ es continua, las desigualdades del lema son igualdades. $\blacksquare$

∎

Con la exponencial y $T=\bar X$, el método reproduce [(6.2)](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#eq:inf06-exp). Su valor está en los datos discretos.

**Corolario 6.8** (Clopper-Pearson). Si $X\sim\text{Bin}(n,p)$ y se observa $x$, el intervalo $[p_L,p_U]$ con

$$
P_{p_L}(X\ge x)=\frac\alpha2,\qquad P_{p_U}(X\le x)=\frac\alpha2
$$

(con $p_L=0$ si $x=0$ y $p_U=1$ si $x=n$) tiene cobertura al menos $1-\alpha$ para todo $p$. Sus extremos son cuantiles beta: $p_L=B_{\alpha/2}(x,\,n-x+1)$ y $p_U=B_{1-\alpha/2}(x+1,\,n-x)$, donde $B_q(a,b)$ es el cuantil $q$ de la $\text{beta}(a,b)$.

**Demostración · [Corolario 6.8](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-cp).** La binomial es estocásticamente creciente en $p$ y sus colas son continuas en $p$; el [Teorema 6.7](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-neyman) da la cobertura. Para los cuantiles: si $U_1,\dots,U_n$ son uniformes independientes, $X=\#\{i:U_i\le p\}\sim\text{Bin}(n,p)$ y $\{X\ge x\}=\{U_{(x)}\le p\}$, donde $U_{(x)}\sim\text{beta}(x,n-x+1)$ ([cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html)). Así $P_p(X\ge x)$ es la función de distribución de esa beta en $p$, e igualarla a $\alpha/2$ da el cuantil. El otro extremo es igual con $P_p(X\le x)=1-P_p(X\ge x+1)$. $\blacksquare$

∎

C. J. Clopper y Egon Pearson lo publicaron en 1934. Con 7 defectuosas en 200, da (0,0142; 0,0708). Para un conteo de Poisson $Y\sim\text{Poi}(\mu)$ la relación es con la gamma, $P_\mu(Y\ge y)=P(\chi^2_{2y}\le2\mu)$, y el intervalo exacto de Garwood (1936) es $\bigl[\tfrac12\chi^2_{2y;1-\alpha/2},\ \tfrac12\chi^2_{2y+2;\alpha/2}\bigr]$. Con las 127 fallas de 60 días, para la tasa diaria $\lambda=\mu/60$: (1,765; 2,518). Contiene la tasa nominal 2,5, aunque por poco.

*Diagrama: **La banda de confianza de Neyman.** En el eje horizontal la vida media $\theta$; en el vertical, $\bar x$. Para cada $\theta$, el tramo vertical entre las rectas $\bar x=\theta\cdot57{,}15/80$ y $\bar x=\theta\cdot106{,}63/80$ tiene probabilidad 0,95. La recta horizontal del $\bar x$ observado, 1231,35, corta la banda entre $\theta=923{,}8$ y $\theta=1723{,}6$: es el intervalo. Leer la banda en vertical da la prueba; leerla en horizontal, el intervalo, la dualidad que formaliza el [cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html).* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-3))

*Diagrama: **Clopper-Pearson como inversión.** Dos curvas en función de $p$, entre 0 y 0,1: $P(X\ge7;p)$, que crece, y $P(X\le7;p)$, que decrece, con $X\sim\text{Bin}(200,p)$. La recta horizontal en 0,025 las corta en $p=0{,}0142$ y $p=0{,}0708$. Entre esos valores, observar 7 no es demasiado grande ni demasiado chico. La proporción nominal, 0,03, queda adentro.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-4))

## Media y varianza de una normal, y diferencia de medias y razón de varianzas en dos normales

El teorema de Fisher del [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) da todos los pivotes de la normal: $\bar X$ y $S^2$ son independientes, $(n-1)S^2/\sigma^2\sim\chi^2_{n-1}$ y $(\bar X-\mu)/(S/\sqrt n)\sim t_{n-1}$.

**Proposición 6.9** (intervalos para una normal). Si $X_1,\dots,X_n$ son i.i.d. $N(\mu,\sigma^2)$, son intervalos de nivel exacto $1-\alpha$:

$$
\begin{gathered}\bar X\pm z_{\alpha/2}\frac{\sigma}{\sqrt n}\ \ (\sigma\text{ conocida}),\qquad \bar X\pm t_{n-1;\alpha/2}\frac{S}{\sqrt n},\\ \Bigl[\frac{(n-1)S^2}{\chi^2_{n-1;\alpha/2}},\ \frac{(n-1)S^2}{\chi^2_{n-1;1-\alpha/2}}\Bigr]\ \text{para }\sigma^2.\end{gathered}
$$

**Demostración · [Proposición 6.9](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-normal).** Cada uno es [Teorema 6.4](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-metodo-pivote) con el pivote $N(0,1)$, $t_{n-1}$ o $\chi^2_{n-1}$, simétrico en los dos primeros casos. En el tercero, $(n-1)S^2/\sigma^2$ es decreciente en $\sigma^2$ y los cuantiles se dan vuelta, como en la exponencial. $\blacksquare$

∎

Con la autonomía, $n=20$: con $\sigma=0{,}9$ conocida, (11,251; 12,039); con la $t_{19}$ ($t_{19;0{,}025}=2{,}093$), (11,314; 11,976); para $\sigma^2$, con $\chi^2_{19;0{,}975}=8{,}907$ y $\chi^2_{19;0{,}025}=32{,}85$, (0,2889; 1,0656), y para $\sigma$, sacando raíz, (0,537; 1,032). El intervalo $t$ deja afuera la autonomía nominal de 12 horas; el de la varianza contiene la nominal 0,81. Con $\sigma$ desconocida el intervalo es más angosto aquí solo porque $s=0{,}707$ salió menor que 0,9: en promedio el intervalo $t$ es más ancho que el $z$.

**Proposición 6.10** (dos poblaciones normales). Sean $X_1,\dots,X_n\sim N(\mu_1,\sigma_1^2)$ y $Y_1,\dots,Y_m\sim N(\mu_2,\sigma_2^2)$, todas independientes.

1. Si $\sigma_1=\sigma_2$, con $S_p^2=\frac{(n-1)S_1^2+(m-1)S_2^2}{n+m-2}$, el intervalo $\bar X-\bar Y\pm t_{n+m-2;\alpha/2}\,S_p\sqrt{1/n+1/m}$ tiene nivel exacto $1-\alpha$.
2. Para $\sigma_1^2/\sigma_2^2$, $\Bigl[\dfrac{S_1^2/S_2^2}{F_{n-1,m-1;\alpha/2}},\ \dfrac{S_1^2/S_2^2}{F_{n-1,m-1;1-\alpha/2}}\Bigr]$ tiene nivel exacto $1-\alpha$.

**Demostración · [Proposición 6.10](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-dos).** (1) $\bar X-\bar Y\sim N\bigl(\mu_1-\mu_2,\sigma^2(1/n+1/m)\bigr)$. Por Fisher, $(n-1)S_1^2/\sigma^2\sim\chi^2_{n-1}$ y $(m-1)S_2^2/\sigma^2\sim\chi^2_{m-1}$, independientes entre sí y de las medias; su suma, $(n+m-2)S_p^2/\sigma^2$, es $\chi^2_{n+m-2}$. El cociente de la normal estandarizada entre la raíz de esa $\chi^2$ dividida por sus grados es $t_{n+m-2}$ ([Probabilidad, cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html)), y $\sigma$ se cancela: es un pivote. (2) $\dfrac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2}$ es un cociente de $\chi^2$ independientes divididas por sus grados: $F_{n-1,m-1}$, que no depende de los parámetros. $\blacksquare$

∎

Si las varianzas no se suponen iguales, no hay pivote exacto (el problema de Behrens-Fisher). La solución práctica es la de Welch (1947): $\bar X-\bar Y\pm t_{\nu;\alpha/2}\sqrt{S_1^2/n+S_2^2/m}$, con los grados de Satterthwaite $\nu=\frac{(S_1^2/n+S_2^2/m)^2}{(S_1^2/n)^2/(n-1)+(S_2^2/m)^2/(m-1)}$. Con la autonomía de los proveedores A y B (8 celdas cada uno), $\bar x_A-\bar x_B=-0{,}475$ h: el intervalo combinado es (−1,898; 0,948) y el de Welch, con 13,8 grados, (−1,900; 0,950). Los dos contienen el cero. La razón de varianzas $1{,}97/1{,}56=1{,}263$ da (0,253; 6,310): con ocho datos por grupo, una varianza puede ser seis veces la otra sin que los datos lo noten.

*Diagrama: **Qué intervalo usar con poblaciones normales.** Un diagrama de decisión. ¿Una muestra o dos? Con una: si el parámetro es la media, $z$ con $\sigma$ conocida o $t_{n-1}$ si no; si es la varianza, $\chi^2_{n-1}$. Con dos: si son pareadas (la misma batería medida dos veces), diferencias y la $t$ de una muestra; si son independientes y se comparan medias, la $t$ combinada si $\sigma_1=\sigma_2$ es creíble y Welch si no; si se comparan varianzas, la $F$. Cada hoja trae el resultado con los datos de la fábrica.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-9))

## Muestras grandes: intervalos basados en el EMV y su error estándar

Cuando no hay pivote exacto, la normalidad asintótica del **EMV** (*maximum likelihood estimator*, estimador de máxima verosimilitud) del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) da uno aproximado.

**Proposición 6.11** (intervalo de Wald). Bajo las condiciones de regularidad del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html), si $I$ es continua,

$$
\frac{\hat\theta-\theta}{1/\sqrt{nI(\hat\theta)}}\xrightarrow{d}N(0,1),
$$

y $\hat\theta\pm z_{\alpha/2}/\sqrt{nI(\hat\theta)}$ tiene cobertura que tiende a $1-\alpha$. La cantidad $1/\sqrt{nI(\hat\theta)}$ es el **error estándar** (*standard error*) estimado.

**Demostración · [Proposición 6.11](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-wald).** $\sqrt n(\hat\theta-\theta)\xrightarrow{d}N(0,1/I(\theta))$, y $I(\hat\theta)\xrightarrow{P}I(\theta)$ por la consistencia del EMV y la continuidad de $I$. Por el lema de Slutsky ([Probabilidades avanzadas, cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)), $\sqrt{nI(\hat\theta)}\,(\hat\theta-\theta)=\sqrt{I(\hat\theta)/I(\theta)}\cdot\sqrt{nI(\theta)}(\hat\theta-\theta)\xrightarrow{d}N(0,1)$, y la probabilidad de $|\cdot|\le z_{\alpha/2}$ tiende a $1-\alpha$. $\blacksquare$

∎

Hay variantes con el mismo límite y distinto comportamiento con $n$ chico. El intervalo **score** invierte $|U(\theta)|\le z_{\alpha/2}\sqrt{nI(\theta)}$ sin estimar la información; el de **escala transformada** aplica Wald a $g(\theta)$ y vuelve con $g^{-1}$, usando el método delta. Para la vida exponencial, $\hat\theta=\bar X$ e $I(\theta)=1/\theta^2$:

- Wald: $\bar x\pm1{,}96\,\bar x/\sqrt{40}$ = (849,8; 1612,9).
- *Score*: $|\bar x-\theta|\le1{,}96\,\theta/\sqrt{40}$ da $\bigl[\bar x/(1+1{,}96/\sqrt{40}),\ \bar x/(1-1{,}96/\sqrt{40})\bigr]$ = (940,0; 1784,3).
- Escala logarítmica: la información de $\log\theta$ es 1 (cap. 5, [ejercicio 5.6](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html)), así que $\bar x\,e^{\pm1{,}96/\sqrt{40}}$ = (903,2; 1678,7).

Frente al exacto (923,8; 1723,6), Wald es el peor: simétrico, para una distribución que no lo es. En 100 000 muestras simuladas con semilla 2026 y $n=40$, la cobertura de Wald fue 0,936, la logarítmica 0,946 y la exacta 0,949. Por la invarianza, el intervalo para $P(X>1000)=e^{-1000/\theta}$ se obtiene aplicando la función, creciente, a los extremos del exacto: (0,339; 0,560).

*Diagrama: **Cinco intervalos del 95 % con las mismas 40 baterías.** Sobre un eje de 800 a 1900 horas: exacto con $\chi^2_{80}$, (923,8; 1723,6); *score*, (940,0; 1784,3); Wald en escala logarítmica, (903,2; 1678,7); Wald, (849,8; 1612,9); y la $t$ de Student, (923,2; 1539,5), que supone una normalidad que los datos no tienen y corta demasiado la cola de arriba. Un punto en 1231,35 y una línea punteada en 1200.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-6))

El intervalo de razón de verosimilitudes, los $\theta$ con $\ell(\hat\theta)-\ell(\theta)\le1{,}92$, es la cuarta variante; su justificación, el teorema de Wilks, está en el [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html).

## Proporciones y Poisson: Wald, Wilson y Clopper-Pearson

Con $X\sim\text{Bin}(n,p)$ y $\hat p=X/n$, la información es $n/(p(1-p))$ y el intervalo de Wald es $\hat p\pm z_{\alpha/2}\sqrt{\hat p(1-\hat p)/n}$. Edwin Wilson propuso en 1927 no estimar la varianza, sino invertir la desigualdad con $p$ adentro: es el intervalo *score* de la proporción.

**Proposición 6.12** (intervalo de Wilson). El conjunto $\bigl\{p:\ |\hat p-p|\le z\sqrt{p(1-p)/n}\bigr\}$, con $z=z_{\alpha/2}$, es el intervalo

$$
\frac{\hat p+\dfrac{z^2}{2n}}{1+\dfrac{z^2}{n}}\ \pm\ \frac{z}{1+\dfrac{z^2}{n}}\sqrt{\frac{\hat p(1-\hat p)}{n}+\frac{z^2}{4n^2}}.
$$

**Demostración · [Proposición 6.12](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-wilson).** Al elevar al cuadrado, $(\hat p-p)^2\le\frac{z^2}{n}p(1-p)$ equivale a $\bigl(1+\frac{z^2}n\bigr)p^2-\bigl(2\hat p+\frac{z^2}n\bigr)p+\hat p^2\le0$. El coeficiente de $p^2$ es positivo, así que el conjunto es el intervalo entre las dos raíces. Su centro es $\frac{2\hat p+z^2/n}{2(1+z^2/n)}$, y el discriminante dividido por $4$ es $\bigl(\hat p+\frac{z^2}{2n}\bigr)^2-\bigl(1+\frac{z^2}n\bigr)\hat p^2=\frac{z^2}{n}\bigl(\hat p(1-\hat p)+\frac{z^2}{4n}\bigr)$; dividir su raíz por $1+z^2/n$ da el radio del enunciado. $\blacksquare$

∎

El centro de Wilson es un promedio de $\hat p$ y $1/2$: corre el intervalo hacia el medio, que es justo lo que hace falta cuando $\hat p$ está cerca de 0. Con 7 en 200: $1+z^2/n=1{,}0192$, centro $0{,}0438$, radio $0{,}0267$, intervalo (0,0171; 0,0705). Wald da (0,0095; 0,0605) y Clopper-Pearson (0,0142; 0,0708). Alan Agresti y Brent Coull propusieron en 1998 una versión de bolsillo: sumar $z^2/2\approx2$ éxitos y 2 fracasos y aplicar Wald, que aquí da (0,0157; 0,0718).

*Diagrama: **Cuatro intervalos para la proporción de defectuosas, 7 en 200.** Wald, (0,0095; 0,0605), simétrico alrededor de $\hat p=0{,}035$; Wilson, (0,0171; 0,0705); Agresti-Coull, (0,0157; 0,0718); Clopper-Pearson, (0,0142; 0,0708). Los tres últimos se corren a la derecha, porque cerca de 0 la binomial es asimétrica. La línea punteada es la proporción nominal 0,03, dentro de todos.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-7))

¿Cuál cubre lo que promete? Como $X$ toma $n+1$ valores, la cobertura en cada $p$ se calcula exactamente: es la suma de $P_p(X=x)$ sobre los $x$ cuyo intervalo contiene a $p$. Con $n=30$, Wald, Wilson y Clopper-Pearson cubren 0,260, 0,964 y 0,997 en $p=0{,}01$; 0,597, 0,940 y 0,988 en $p=0{,}03$; 0,782, 0,939 y 0,984 en $p=0{,}05$; 0,809, 0,974 y 0,992 en $p=0{,}1$; 0,946, 0,964 y 0,980 en $p=0{,}2$, y 0,957 las tres en $p=0{,}5$. Con el lote de la fábrica, $n=200$ y $p=0{,}03$: 0,933, 0,944 y 0,965. Wald falla tanto cerca de 0 porque con $np$ chico es probable observar $x=0$, y entonces su intervalo es el punto $\{0\}$. Lawrence Brown, Tony Cai y Anirban DasGupta mostraron en 2001 que la cobertura de Wald oscila de forma caótica incluso con $n$ en los cientos, y recomendaron Wilson para $n$ chico.

*Diagrama: **La cobertura exacta con $n=30$.** Las tres coberturas en función de $p$, entre 0 y 1, con la línea del 95 % nominal. Las tres tienen dientes de sierra, porque al mover $p$ un valor de $x$ entra o sale de la región que cubre. Wald se hunde a 0,260 en $p=0{,}01$ y queda bajo el nominal casi siempre; Wilson oscila alrededor de 0,95; Clopper-Pearson nunca baja de 0,95, a costa de ser más ancho.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-5))

> **Laboratorio interactivo: Cobertura real de los intervalos de una proporción: mueve p y n y mira dónde el de Wald se queda corto y el de Wilson no**
>
> Mueve la proporción verdadera $p$ y el tamaño del lote $n$. La gráfica da la cobertura exacta de Wald, Wilson y Clopper-Pearson para 199 valores de $p$, con el 95 % nominal; el punto marca tu $p$. La lectura da las tres coberturas, la peor de cada una y $np$. Los botones fijan $n=30$ y el lote de la fábrica, $n=200$ con $p=0{,}03$; «Simular» comprueba el punto con 10 000 lotes y semilla 2026.
>
> La cobertura exacta se calcula sumando las probabilidades binomiales de los x cuyos intervalos contienen a p: no hay simulación en las curvas. El botón simula lotes con la semilla 2026 para comprobar el punto marcado.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-lab-2

### Práctica (en la terminal): Cobertura simulada de tres intervalos para una proporción

Vas a simular 20 000 lotes de 30 celdas para cada $p$ entre 0,01 y 0,50, calcular los intervalos de Wald, Wilson y Clopper-Pearson con `statsmodels` y medir qué fracción contiene a $p$. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `cobertura_proporciones.py` dentro de `inferencia`.

```
"""Cobertura simulada de los intervalos de Wald, Wilson y Clopper-Pearson para una proporción, n = 30.

Uso: python cobertura_proporciones.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
from statsmodels.stats.proportion import proportion_confint

rng = np.random.default_rng(2026)
n, repeticiones = 30, 20_000
metodos = {"Wald": "normal", "Wilson": "wilson", "Clopper-Pearson": "beta"}
ps = np.round(np.arange(0.01, 0.501, 0.01), 2)

simulada = {m: [] for m in metodos}
exacta = {m: [] for m in metodos}
k = np.arange(n + 1)
for p in ps:
    x = rng.binomial(n, p, size=repeticiones)          # defectuosas en cada lote simulado
    for nombre, metodo in metodos.items():
        bajo, alto = proportion_confint(x, n, alpha=0.05, method=metodo)
        simulada[nombre].append(np.mean((bajo <= p) & (p <= alto)))
        bajo_k, alto_k = proportion_confint(k, n, alpha=0.05, method=metodo)
        dentro = (bajo_k <= p) & (p <= alto_k)
        exacta[nombre].append(stats.binom.pmf(k, n, p)[dentro].sum())

print("   p    Wald   Wilson   Clopper-Pearson   (simulada, 20 000 lotes de 30)")
for i, p in enumerate(ps):
    if p in (0.01, 0.03, 0.05, 0.1, 0.2, 0.5):
        print(f"{p:5.2f}  {simulada['Wald'][i]:.3f}   {simulada['Wilson'][i]:.3f}    {simulada['Clopper-Pearson'][i]:.3f}")
for nombre in metodos:
    print(f"{nombre:16s} cobertura mínima exacta {min(exacta[nombre]):.3f} en p = {ps[int(np.argmin(exacta[nombre]))]:.2f}")

for nombre in metodos:
    plt.plot(ps, simulada[nombre], marker=".", label=nombre)
plt.axhline(0.95, color="k", ls="--", lw=1, label="95 % nominal")
plt.xlabel("proporción verdadera p")
plt.ylabel("cobertura")
plt.ylim(0.2, 1.01)
plt.legend()
plt.title("Cobertura de tres intervalos para una proporción, n = 30")
plt.savefig("cobertura_proporciones.png", dpi=120)
plt.show()
```

2. Ejecútalo (tarda unos segundos):

```
python cobertura_proporciones.py
```

3. Mira la tabla y la figura `cobertura_proporciones.png`.

**Qué observar:** las coberturas simuladas quedan a menos de un punto de las exactas de esta sección: Wald da 0,259 en $p=0{,}01$, 0,596 en $0{,}03$ y 0,775 en $0{,}05$, muy lejos del 95 %; Wilson da 0,964, 0,940 y 0,939, cerca del nominal por arriba y por abajo; Clopper-Pearson da 0,997, 0,988 y 0,984, siempre por encima. En la rejilla de $p$ de 0,01 a 0,50, la peor cobertura exacta es 0,260 para Wald, 0,930 para Wilson (en $p=0{,}30$) y 0,954 para Clopper-Pearson, que nunca baja de 0,95.

*Diagrama: **Qué intervalo de proporción usar.** Un diagrama de decisión. ¿Hay que garantizar al menos el nivel para todo $p$, como en una auditoría o un contrato? Clopper-Pearson. Si no, ¿$n\hat p$ y $n(1-\hat p)$ son al menos 10? Si no (el lote de la fábrica tiene $n\hat p=7$), Wilson o Agresti-Coull; si sí, Wilson y Wald casi coinciden. Abajo, tres avisos: nunca Wald con $\hat p=0$; con cero defectuosas, la regla del 3; con conteos de Poisson, Garwood o el *score*.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-8))

Para la tasa de Poisson valen los mismos tres. Con las fallas, $\hat\lambda=127/60=2{,}117$, Wald da $\hat\lambda\pm1{,}96\sqrt{\hat\lambda/60}$ = (1,749; 2,485), que **excluye** la tasa nominal 2,5, mientras el exacto de Garwood, (1,765; 2,518), la incluye: dos métodos aproximadamente equivalentes llegan a conclusiones opuestas cuando el valor de interés está en el borde.

## Amplitud, nivel y tamaño de muestra: los factores que se cambian unos por otros

En el intervalo $z$, el **margen de error** (*margin of error*) es $E=z_{\alpha/2}\sigma/\sqrt n$. Tres cantidades se cambian una por otra: el nivel (sube $z$), la amplitud ($2E$) y el tamaño $n$. Fijados dos, el tercero queda determinado:

$$
n=\Bigl(\frac{z_{\alpha/2}\,\sigma}{E}\Bigr)^2,\qquad\text{y para una proporción}\qquad n=\frac{z_{\alpha/2}^2\,p(1-p)}{E^2}\le\frac{z_{\alpha/2}^2}{4E^2}.\tag{6.3}
$$

Con la autonomía, $\sigma=0{,}9$ y 20 baterías, el margen del 95 % es $\pm0{,}394$ h; para $\pm0{,}2$ h hacen falta $(1{,}96\cdot0{,}9/0{,}2)^2=77{,}8$, es decir, 78 baterías. Para la proporción de defectuosas con $p\approx0{,}03$ y margen de un punto, 1118 celdas; con medio punto, 4472; sin saber nada de $p$ (el peor caso $p=1/2$), un punto pide 9604. Como $E$ es proporcional a $1/\sqrt n$, partir el margen a la mitad cuesta cuadruplicar la muestra; pasar del 95 % al 99 % con el mismo margen la multiplica por $(2{,}576/1{,}96)^2=1{,}73$. Si $\sigma$ es desconocida, el $t_{n-1;\alpha/2}$ depende de $n$ y la cuenta se itera, o se usa un $\sigma$ de un estudio piloto.

*Diagrama: **El margen baja como $1/\sqrt n$.** El margen $z\sigma/\sqrt n$ de la autonomía, con $\sigma=0{,}9$ h, en función de $n$ entre 5 y 200, para los niveles 90 %, 95 % y 99 %. Las tres curvas tienen la misma forma y la del 99 % va arriba. La línea en 0,2 h corta la del 95 % en $n=78$; el punto de las 20 baterías está en 0,394 h.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-diagrama-10))

> **Laboratorio interactivo: Predice el tamaño de muestra: ¿cuántas baterías más hacen falta para partir el margen de error a la mitad? Apuesta un número y mueve n hasta comprobarlo**
>
> Con 40 baterías, el margen del intervalo de Wald para la vida media es 381,6 h. Elige cuántas baterías en total crees que hacen falta para que sea la mitad y pulsa «Apostar»: recién entonces se libera el deslizador de $n$ y aparece la curva del margen. Muévelo hasta cruzar la línea de la mitad y pulsa «Comprobar». La lectura da la respuesta, lo que pide el intervalo exacto $\chi^2$ y cuánto haría falta para un margen tres veces menor.
>
> Hoy hay 40 baterías y el margen de error del intervalo de Wald es 1,96·X̄/√40 = 381,6 h, con X̄ = 1231,35. ¿Cuántas baterías en total hacen falta para que el margen sea la mitad, 190,8 h, suponiendo que X̄ no cambia? Apuesta antes de mover n.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#06-lab-4

Con la vida de las baterías la regla es la misma: el margen relativo de Wald es $1{,}96/\sqrt n$, así que pasar de 40 a 160 baterías lo parte a la mitad. La exigencia de precisión, más que el nivel, es lo que encarece un ensayo.

> **En la práctica.** **Dónde viven estos intervalos.** En Python, `scipy.stats.t.interval` y `scipy.stats.chi2.ppf` dan los intervalos de la normal; `scipy.stats.binomtest(7, 200).proportion_ci(method="exact")` da Clopper-Pearson y `method="wilson"` el de Wilson; `statsmodels.stats.proportion.proportion_confint` tiene además Agresti-Coull, Jeffreys y Wald. En R, `t.test` informa el intervalo $t$ (Welch por omisión), `binom.test` el de Clopper-Pearson y `prop.test` el de Wilson con corrección por continuidad. En confiabilidad, la cota inferior de la vida media de un ensayo exponencial con el pivote $\chi^2$ es la que acompaña al tiempo medio entre fallas en las hojas de datos. Las plataformas de pruebas A/B, como GrowthBook (de código abierto), informan intervalos para la diferencia de proporciones de conversión; las encuestas publican el margen de error de [(6.3)](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#eq:inf06-n) con $p=1/2$. Los intervalos por remuestreo, que no piden ninguna fórmula, son del [cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html), y los de cuantiles sin suponer la distribución, del [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html).

## Ejercicios

**Ejercicio 6.1** ★☆☆. Calcula los intervalos $t$ del 90 % y del 99 % para la autonomía media con las 20 baterías ($\bar x=11{,}645$, $s=0{,}7068$). ¿Cuál contiene 12 horas?

**Pista.** $t_{19;0{,}05}=1{,}729$ y $t_{19;0{,}005}=2{,}861$; $s/\sqrt{20}=0{,}1580$.

**Solución.** 90 %: (11,372; 11,918); 99 %: (11,193; 12,097). Solo el del 99 % contiene 12. El del 95 %, (11,314; 11,976), no: un nivel más alto da un intervalo más ancho.

**Ejercicio 6.2** ★☆☆. Calcula a mano el intervalo de Wilson del 95 % para 7 defectuosas en 200, con la fórmula de [Proposición 6.12](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#inf06-wilson).

**Pista.** $z^2/n=3{,}8415/200=0{,}0192$ y $z^2/(4n^2)=2{,}40\cdot10^{-5}$.

**Solución.** Centro $(0{,}035+0{,}0096)/1{,}0192=0{,}0438$; radio $1{,}96\sqrt{0{,}035\cdot0{,}965/200+2{,}40\cdot10^{-5}}/1{,}0192=0{,}0267$. Intervalo (0,0171; 0,0705).

**Ejercicio 6.3** ★★☆. Con las 127 fallas en 60 días, calcula el intervalo de Wald y el de Garwood para la tasa diaria $\lambda$. ¿Cuál contiene la tasa nominal 2,5?

**Pista.** Garwood para $\mu=60\lambda$: $\tfrac12\chi^2_{254;0{,}975}$ y $\tfrac12\chi^2_{256;0{,}025}$; divide por 60.

**Solución.** Wald: $2{,}117\pm1{,}96\sqrt{2{,}117/60}=$ (1,749; 2,485), no contiene 2,5. Garwood: (1,765; 2,518), sí. La asimetría de la Poisson empuja el extremo exacto de arriba.

**Ejercicio 6.4** ★★☆. Con $X_1,\dots,X_n$ de $U(0,\theta)$, demuestra que $X_{(n)}/\theta$ es pivote y que, entre los intervalos $[X_{(n)}/b,X_{(n)}/a]$ de nivel $1-\alpha$, el más corto es $[X_{(n)},\,X_{(n)}\alpha^{-1/n}]$.

**Pista.** $P(X_{(n)}/\theta\le u)=u^n$. La longitud es $X_{(n)}(1/a-1/b)$ con $b^n-a^n=1-\alpha$.

**Solución.** $P_\theta(X_{(n)}\le\theta u)=u^n$, que no depende de $\theta$. Con $b\le1$ y $a^n=b^n-(1-\alpha)$, se tiene $\frac{da}{db}=\frac{b^{n-1}}{a^{n-1}}$ y la derivada de la longitud relativa $1/a-1/b$ es $-\frac{b^{n-1}}{a^{n+1}}+\frac1{b^2}=\frac{a^{n+1}-b^{n+1}}{a^{n+1}b^2}<0$, porque $a<b$. La longitud decrece en $b$, así que el óptimo es $b=1$ y $a=\alpha^{1/n}$.

**Ejercicio 6.5** ★★☆. ¿Cuántas celdas hay que inspeccionar para estimar la proporción de defectuosas con margen 0,005 y 95 %, si $p\approx0{,}03$? ¿Y si no se sabe nada de $p$?

**Pista.** Usa [(6.3)](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html#eq:inf06-n).

**Solución.** $1{,}96^2\cdot0{,}03\cdot0{,}97/0{,}005^2=4471{,}5$, es decir, 4472. Sin información, $1{,}96^2/(4\cdot0{,}005^2)=38\,415$: saber que $p$ está cerca de 0,03 ahorra casi nueve de cada diez celdas.

**Ejercicio 6.6** ★★☆. Calcula la cota inferior de confianza del 95 % para la vida media de las 40 baterías, con el pivote $\chi^2_{80}$.

**Pista.** Una sola cola: $P(Q\le\chi^2_{80;0{,}05})=0{,}95$, con $\chi^2_{80;0{,}05}=101{,}88$.

**Solución.** $\theta\ge98\,508/101{,}88=966{,}9$ horas. Es mayor que el extremo de abajo del bilateral, 923,8, porque gasta todo el 5 % en una cola.

**Ejercicio 6.7** ★★★. Demuestra que si en $n$ celdas no hay ninguna defectuosa, la cota superior de Clopper-Pearson del 95 % unilateral es $1-0{,}05^{1/n}$, y que es aproximadamente $3/n$ (la «regla del 3»). Evalúala con $n=200$.

**Pista.** $P_p(X\le0)=(1-p)^n$. Usa $\log0{,}05\approx-3$ y $\log(1-p)\approx-p$.

**Solución.** $p_U$ resuelve $(1-p)^n=0{,}05$: $p_U=1-0{,}05^{1/n}$. Como $n\log(1-p_U)=\log0{,}05=-2{,}996$ y $\log(1-p)\approx-p$ para $p$ chico, $p_U\approx3/n$. Con $n=200$: $0{,}01487$, frente a $3/200=0{,}015$.

**Ejercicio 6.8** ★★★. Demuestra que con $X\sim\text{Bin}(n,p)$ la cobertura del intervalo de Wald tiende a 0 cuando $p\to0$ con $n$ fijo.

**Pista.** ¿Qué intervalo da Wald con $x=0$? ¿Qué pasa con $P(X=0)$?

**Solución.** Con $x=0$, $\hat p=0$ y el intervalo es $[0,0]$, que no contiene a ningún $p>0$. Luego la cobertura es a lo sumo $P_p(X\ge1)=1-(1-p)^n$, que tiende a 0 cuando $p\to0$ con $n$ fijo. Con $n=30$ y $p=0{,}01$ esa cota vale $0{,}260$, y la cobertura exacta de Wald, $0{,}260$, prácticamente la alcanza.

## Con la IA

### Prompt para la IA: ¿Qué dice este intervalo?

```
Dame seis frases sobre un intervalo de confianza del 95 % ya calculado (por ejemplo, «hay un 95 % de probabilidad de que la media esté en (11,3; 12,0)») sin decirme cuáles son correctas. Yo diré cuáles lo son y por qué. Corrígeme usando la idea de repetir el muestreo muchas veces.
```

### Prompt para la IA: Revisa mi intervalo exacto

```
Te voy a pasar la deducción de un intervalo de confianza con una cantidad pivotal. Revisa que la distribución del pivote no dependa del parámetro, que los cuantiles dejen α/2 en cada cola con la convención que uso y que al despejar haya dado vuelta las desigualdades cuando la función es decreciente. Señala el primer error sin darme el intervalo correcto.
```

## La idea clave

Un intervalo de confianza es un procedimiento: con cada muestra da un rango distinto, y el nivel es la fracción de muestras en que el rango atrapa al parámetro. Se construye con una cantidad pivotal, cuya distribución no depende del parámetro, despejando el parámetro de la desigualdad entre sus cuantiles; o invirtiendo la distribución de un estimador, que con datos discretos da intervalos conservadores como el de Clopper-Pearson; o con la normalidad asintótica del EMV, que es aproximada y puede fallar mucho, como Wald con proporciones chicas. El ancho baja como $1/\sqrt n$, y la precisión se paga al cuadrado. **Un intervalo de confianza promete algo del procedimiento: el 95 % de las veces que se construye, contiene el parámetro.**

## Pruébate

### Pruébate

- **¿Qué es aleatorio en un intervalo de confianza y qué está fijo?**
  Respuesta: Los extremos $L(X)$ y $U(X)$ son aleatorios; el parámetro está fijo. El nivel es una probabilidad sobre los extremos.
- **¿Qué es una cantidad pivotal?**
  Respuesta: Una función de la muestra y del parámetro cuya distribución no depende del parámetro, como $2\sum X_i/\theta\sim\chi^2_{2n}$.
- **¿Cuál es el intervalo exacto del 95 % para la vida media de las 40 baterías?**
  Respuesta: (923,8; 1723,6) horas, con $2\sum x_i/\theta\sim\chi^2_{80}$.
- **¿Por qué el intervalo de Clopper-Pearson es conservador?**
  Respuesta: Porque $X$ es discreta: $P(F(T)\le u)\le u$ sin igualdad, y la cobertura queda por encima de $1-\alpha$.
- **¿Cuánto cubre el intervalo de Wald con $n=30$ y $p=0{,}03$?**
  Respuesta: 0,597, frente al 95 % prometido.
- **¿Qué tiene de distinto el centro del intervalo de Wilson?**
  Respuesta: Es un promedio de $\hat p$ y $1/2$, así que corre el intervalo hacia el medio.
- **¿Cuántas baterías hacen falta para partir a la mitad el margen que dan 40?**
  Respuesta: 160: el margen baja como $1/\sqrt n$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un intervalo de tolerancia y por qué es mucho más ancho que el intervalo de confianza para la media?
   Pista: busca «tolerance interval vs confidence interval vs prediction interval».
2. ¿Cómo se ajustan los niveles cuando se calculan muchos intervalos a la vez, por ejemplo con Bonferroni?
   Pista: busca «simultaneous confidence intervals Bonferroni».
3. ¿Por qué el problema de Behrens-Fisher no tiene una cantidad pivotal exacta?
   Pista: busca «Behrens-Fisher problem no exact pivot».
4. ¿Qué intervalos exactos para una proporción son más cortos que Clopper-Pearson sin perder la cobertura mínima?
   Pista: busca «Blaker interval Sterne interval binomial».
5. ¿Cómo se construye el intervalo de Fieller para un cociente de dos medias?
   Pista: busca «Fieller's theorem ratio confidence interval».

## Para saber más

### Para saber más

- [Confidence interval](https://en.wikipedia.org/wiki/Confidence_interval) · definición, interpretación y malentendidos frecuentes, en inglés
- [Binomial proportion confidence interval](https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval) · Wald, Wilson, Agresti-Coull, Clopper-Pearson y otros, con sus fórmulas, en inglés
- [Interval Estimation for a Binomial Proportion](https://projecteuclid.org/journals/statistical-science/volume-16/issue-2/Interval-Estimation-for-a-Binomial-Proportion/10.1214/ss/1009213286.full) · el artículo de Brown, Cai y DasGupta (2001) sobre la cobertura de Wald, en inglés
- [Pivotal quantity](https://en.wikipedia.org/wiki/Pivotal_quantity) · ejemplos de pivotes y su uso en intervalos, en inglés
- [proportion_confint en statsmodels](https://www.statsmodels.org/stable/generated/statsmodels.stats.proportion.proportion_confint.html) · los métodos de intervalo para proporciones que usa la práctica, en inglés
- [binomtest en SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.binomtest.html) · la prueba binomial exacta y su método proportion_ci, en inglés

---

# Contrastes de hipótesis y el lema de Neyman-Pearson

*Un cliente reclama que las baterías ya no duran las 12 horas prometidas. La fábrica mide 20 y obtiene un promedio de 11,6 horas. ¿Es una caída real o la variación de siempre? Decidir tiene dos maneras de fallar: acusar a la línea sin motivo o dejar pasar una caída de verdad. Este capítulo define los dos errores, la **potencia** y el **valor p**, demuestra que el valor p es uniforme cuando la hipótesis nula es cierta y demuestra el **lema de Neyman-Pearson**: entre dos hipótesis simples, la prueba más potente rechaza cuando la razón de verosimilitudes es grande. De ahí salen las pruebas uniformemente más potentes de **Karlin-Rubin** y la **dualidad** que convierte cada prueba en un intervalo de confianza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html) la pregunta era «¿dónde está el parámetro?» y la respuesta, un intervalo. Aquí la pregunta es más estrecha: «¿el parámetro está aquí o allá?», y la respuesta es una decisión. Se usan la verosimilitud del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html), la suficiencia y la familia exponencial del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) y las distribuciones χ² y t de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html). El [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) extiende lo que aquí se construye a hipótesis con varios parámetros.

## Hipótesis nula y alternativa, región crítica y los dos errores

> **Imagínalo así.** Un juicio empieza suponiendo la inocencia del acusado y solo la abandona si la evidencia es abrumadora. Puede equivocarse de dos maneras: condenar a un inocente o absolver a un culpable. La ley no trata igual los dos errores: prefiere absolver a diez culpables antes que condenar a un inocente, y por eso pide «más allá de toda duda razonable». Un contraste de hipótesis copia esa estructura: una hipótesis se presume, la otra tiene que demostrarse, y uno de los dos errores se controla de antemano.

**Observación 7.1** (La fábrica). Celdas Ejemplo promete 12 horas de **autonomía** por carga, con desviación $\sigma=0{,}9$ h por la variación normal del proceso. Tras un reclamo, mide 20 baterías: media $\bar x=11{,}645$ h y $s=0{,}7068$ h. En el banco de vida acelerada, el modelo de la duración es exponencial con **media** $\theta$ (no tasa), y la promesa es $\theta=1200$ h. En la inspección de lotes la proporción nominal de defectuosas es $p=0{,}03$, y un lote de 200 trajo 7.

**Definición 7.2** (hipótesis estadística). Dada una familia $\{f(x;\theta):\theta\in\Theta\}$, una **hipótesis estadística** (*statistical hypothesis*) es un subconjunto de $\Theta$. Un contraste enfrenta la **hipótesis nula** (*null hypothesis*) $H_0:\theta\in\Theta_0$ con la **alternativa** (*alternative hypothesis*) $H_1:\theta\in\Theta_1$, con $\Theta_0\cap\Theta_1=\varnothing$. Una hipótesis es **simple** si contiene un solo valor de $\theta$ y **compuesta** si contiene más.

En la fábrica, $H_0:\mu=12$ es simple; $H_1:\mu<12$ es compuesta. La nula no es «la que se cree»: es la que se mantiene salvo evidencia en contra, y por eso suele ser la del statu quo o la de «no hay efecto».

**Definición 7.3** (prueba y región crítica). Una **prueba** (*test*) es una función $\varphi$ de la muestra con valores en $[0,1]$: con los datos $x$, se rechaza $H_0$ con probabilidad $\varphi(x)$. Si solo toma los valores 0 y 1, la prueba es **no aleatorizada** y queda descrita por su **región crítica** (*critical region*) $C=\{x:\varphi(x)=1\}$, el conjunto de muestras que llevan a rechazar.

Las pruebas con valores intermedios parecen un capricho: decidir con una moneda. Su papel es teórico: en los modelos discretos permiten alcanzar un nivel exacto, y con ellas el lema de Neyman-Pearson tiene un enunciado limpio.

**Definición 7.4** (los dos errores). El **error de tipo I** (*type I error*) es rechazar $H_0$ cuando es cierta; el **error de tipo II** (*type II error*) es no rechazarla cuando es falsa. Con $\theta\in\Theta_0$, la probabilidad del primero es $E_\theta\varphi(X)$; con $\theta\in\Theta_1$, la del segundo es $\beta(\theta)=1-E_\theta\varphi(X)$.

*Diagrama: **La tabla de las cuatro decisiones.** Dos columnas, «$H_0$ cierta» y «$H_0$ falsa», y dos filas, «no rechazar» y «rechazar». Las dos casillas de acierto van en verde: no rechazar una nula cierta (probabilidad $1-\alpha$) y rechazar una nula falsa (la potencia, $1-\beta$). Las dos de error van en rojo: el tipo I, con probabilidad $\alpha$, que se fija de antemano, y el tipo II, con probabilidad $\beta$, que depende de cuán lejos esté la verdad. A la derecha, la versión de la fábrica: acusar a una línea sana, o dejar pasar una caída de autonomía.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-1))

**Ejemplo 7.5** (un umbral para la autonomía). Con $\sigma=0{,}9$ conocida, $\bar X\sim N(\mu,\,0{,}81/20)$ y su desviación es $0{,}9/\sqrt{20}=0{,}2012$ h. Compara $H_0:\mu=12$ con $H_1:\mu=11{,}5$ y rechaza si $\bar x\le c$. Con $c=11{,}669$,

$$
\alpha=P_{12}(\bar X\le11{,}669)=\Phi\Bigl(\tfrac{11{,}669-12}{0{,}2012}\Bigr)=\Phi(-1{,}645)=0{,}05,\qquad
\beta=P_{11{,}5}(\bar X>11{,}669)=1-\Phi(0{,}840)=0{,}2005.
$$

Si se baja el umbral a $11{,}6$, $\alpha$ cae a $0{,}0234$ y $\beta$ sube a $0{,}3096$; si se sube a $11{,}75$, los dos valen $0{,}1071$. Con $n$ fijo, un error solo baja si el otro sube. La media observada, $11{,}645$, queda por debajo de $11{,}669$: la prueba rechaza.

*Diagrama: **Las dos campanas.** Las densidades de $\bar X$ bajo $H_0:\mu=12$ (azul) y bajo $H_1:\mu=11{,}5$ (rojo), las dos con desviación $0{,}2012$. Una recta vertical en el umbral $c=11{,}669$. A su izquierda, la cola de la campana azul sombreada es $\alpha=0{,}05$; a su derecha, la cola de la campana roja sombreada es $\beta=0{,}20$. Una marca en $\bar x=11{,}645$, la media observada, que cae en la región de rechazo.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-2))

> **Laboratorio interactivo: Dos campanas, H₀ y H₁: mueve el umbral de decisión y mira cómo α y β se cambian uno por otro**
>
> Mueve el umbral $c$, la media de la alternativa $\mu_1$ y el número de baterías $n$. La gráfica dibuja la densidad de $\bar X$ bajo cada hipótesis con las dos colas sombreadas, y encima los histogramas de 20 000 medias simuladas bajo cada una, con semilla 2026. La lectura compara $\alpha$ y $\beta$ exactos con las proporciones simuladas y dice si la media observada de la fábrica cae en la región de rechazo.
>
> Se rechaza H₀: μ = 12 si la media de las n baterías queda a la izquierda del umbral. Mueve el umbral: lo que gana una cola lo pierde la otra. Solo subir n separa las campanas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-1

## Nivel de significación, potencia y la función de potencia

Las dos probabilidades de error caben en una sola función de $\theta$.

**Definición 7.6** (función de potencia, tamaño y nivel). La **función de potencia** (*power function*) de una prueba $\varphi$ es $\pi(\theta)=E_\theta\varphi(X)$, que para una prueba no aleatorizada es $P_\theta(X\in C)$. Su **tamaño** (*size*) es $\sup_{\theta\in\Theta_0}\pi(\theta)$, y la prueba tiene **nivel** (*level*) $\alpha$ si su tamaño es a lo sumo $\alpha$. En $\Theta_1$, $\pi(\theta)=1-\beta(\theta)$ es la **potencia** (*power*) contra $\theta$.

La prueba ideal tendría $\pi=0$ en $\Theta_0$ y $\pi=1$ en $\Theta_1$; con datos finitos eso no existe. La convención de Neyman y Pearson es asimétrica: se fija una cota $\alpha$ para el error de tipo I, el que se considera más grave, y entre las pruebas que la respetan se busca la de mayor potencia. El valor $\alpha=0{,}05$ viene de Ronald Fisher, que en 1925 lo propuso como un punto de corte cómodo en *Statistical Methods for Research Workers*; no tiene nada de natural.

**Ejemplo 7.7** (¿bajó la vida media?). En el banco acelerado, $X_i\sim\text{Exp}$ con media $\theta$, y la fábrica teme que la vida haya bajado: $H_0:\theta=1200$ frente a $H_1:\theta<1200$. Rechaza si la suma de las duraciones es chica. Como $2\sum X_i/\theta\sim\chi^2_{2n}$ ([cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)), con $n=40$ y nivel $0{,}05$ se rechaza si $2\sum x_i/1200\le\chi^2_{80;0{,}95}=60{,}39$, es decir, si $\bar x\le905{,}9$ h. La potencia contra $\theta$ es

$$
\pi(\theta)=P_\theta\Bigl(\frac{2\sum X_i}{\theta}\le60{,}39\cdot\frac{1200}{\theta}\Bigr)=F_{\chi^2_{80}}\Bigl(\frac{72\,470}{\theta}\Bigr),\tag{7.1}
$$

que vale $0{,}05$ en $\theta=1200$, $0{,}287$ en $1000$, $0{,}537$ en $900$ y $0{,}804$ en $800$. Con 10 baterías, la potencia contra $900$ es apenas $0{,}194$; con 100, $0{,}886$. Los datos dan $2\sum x_i/1200=82{,}09$: no se rechaza.

*Diagrama: **Curvas de potencia de la prueba de la vida media.** El eje horizontal es la vida media verdadera $\theta$, de 500 a 1500 horas; el vertical, la probabilidad de rechazar. Tres curvas decrecientes, para $n=10$, $40$ y $100$, que pasan todas por $(1200;\,0{,}05)$, marcado con una línea horizontal punteada. A la izquierda de 1200 está $H_1$ y la curva es la potencia; a la derecha, la probabilidad de un error de tipo I, que queda bajo $0{,}05$. La curva de $n=100$ es la más empinada.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-3))

> **Laboratorio interactivo: La curva de potencia de la prueba sobre la vida media: mueve n y α y mira cómo se empina**
>
> Mueve el número de baterías $n$ y el nivel $\alpha$. La gráfica dibuja la potencia exacta [(7.1)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-potencia-vida) en función de la vida media verdadera $\theta$, y encima puntos simulados: para ocho valores de $\theta$, 4000 muestras exponenciales con semilla 2026 y la proporción que la prueba rechaza. La lectura da la potencia contra $\theta=900$ h y el menor $n$ que la lleva a $0{,}8$.
>
> La prueba rechaza si 2ΣXᵢ/1200 queda por debajo del cuantil α de la χ² con 2n grados de libertad. La curva vale α en θ = 1200; a la izquierda es la potencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-2

*Diagrama: **Cómo se diseña un contraste, antes de ver los datos.** Un diagrama de flujo de arriba abajo: escribir $H_0$ y $H_1$ como afirmaciones sobre un parámetro; elegir el estadístico (aquí, el que dicte la verosimilitud); fijar el nivel $\alpha$; decidir la diferencia que importa detectar y la potencia deseada, y de ahí el tamaño $n$; recién entonces recoger los datos, calcular el valor p y decidir; al final, informar la estimación con su intervalo, no solo «se rechaza». Una flecha de vuelta, tachada, desde «ver los datos» hasta «elegir $H_1$»: cambiar la hipótesis después de mirar invalida el nivel.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-10))

## El valor p: qué dice y qué no dice

Fijar $\alpha$ y decir «rechazo» o «no rechazo» desperdicia información: no es lo mismo quedar justo en el borde que lejísimos. El valor p resume dónde cayó la muestra.

**Definición 7.8** (valor p). Sea una familia de pruebas que rechazan cuando un estadístico $T(X)$ es grande. El **valor p** (*p-value*) de la muestra observada $x$ es

$$
p(x)=\sup_{\theta\in\Theta_0}P_\theta\bigl(T(X)\ge T(x)\bigr),
$$

la mayor probabilidad, bajo la nula, de obtener un resultado al menos tan extremo como el observado. Equivale al menor nivel $\alpha$ con el que la prueba rechaza esos datos.

En la autonomía con $\sigma$ conocida, $z=(11{,}645-12)/0{,}2012=-1{,}764$ y el valor p unilateral es $\Phi(-1{,}764)=0{,}0389$. La propiedad que hace útil al valor p es que, si la nula es cierta, no favorece ningún valor.

**Lema 7.9** (transformación integral de probabilidad). Si $T$ tiene función de distribución $F$ continua, entonces $F(T)\sim U(0,1)$.

**Demostración · [Lema 7.9](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-integral-prob).** Sea $u\in(0,1)$ y $q=\sup\{t:F(t)\le u\}$, que es finito porque $F\to1>u$ en $+\infty$ y $F\to0<u$ en $-\infty$. Por continuidad, $F(q)\le u$; si fuera $F(q)<u$, también $F(q+\varepsilon)<u$ para algún $\varepsilon>0$, contra la definición de $q$. Luego $F(q)=u$. Como $F$ es no decreciente, $T\le q$ implica $F(T)\le u$, y $T>q$ implica $F(T)>u$ por la definición de $q$. Así $\{F(T)\le u\}=\{T\le q\}$ y $P(F(T)\le u)=F(q)=u$. $\blacksquare$

∎

**Teorema 7.10** (el valor p es uniforme bajo la nula). Si $H_0$ es simple y $T(X)$ tiene bajo $H_0$ una distribución continua, entonces $p(X)\sim U(0,1)$ bajo $H_0$, y la prueba «rechazar si $p(X)\le\alpha$» tiene tamaño exactamente $\alpha$. Si $H_0$ es compuesta, $P_\theta\bigl(p(X)\le u\bigr)\le u$ para todo $\theta\in\Theta_0$ y todo $u$.

La idea: el valor p es la cola $1-F(T)$, y por el lema $F(T)$ es uniforme.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-p-uniforme).** Sea $F$ la distribución de $T$ bajo $H_0$. Como $F$ es continua, $P(T\ge t)=1-F(t)$, así que $p(X)=1-F(T)$. Si $V=F(T)$, el lema dice que $V\sim U(0,1)$, y $1-V$ también es uniforme: $P(1-V\le u)=P(V\ge1-u)=u$. Entonces $P_{H_0}(p(X)\le\alpha)=\alpha$.

En el caso compuesto, fija $\theta\in\Theta_0$ y sea $S(t)=P_\theta(T\ge t)$, no creciente, sin suponer continuidad. El conjunto $A=\{t:S(t)\le u\}$ es una semirrecta, $[t^*,\infty)$ o $(t^*,\infty)$, porque $S$ no crece. En el primer caso $P_\theta(T\in A)=S(t^*)\le u$; en el segundo, $P_\theta(T\in A)=P_\theta(T>t^*)=\lim_{t\downarrow t^*}S(t)\le u$, porque esos $t$ están en $A$. Así $P_\theta\bigl(S(T)\le u\bigr)\le u$ (cuando $T$ es discreta la desigualdad puede ser estricta). Como $p(x)=\sup_{\theta'\in\Theta_0}P_{\theta'}(T\ge T(x))\ge S(T(x))$, el suceso $\{p(X)\le u\}$ está contenido en $\{S(T)\le u\}$ y $P_\theta(p(X)\le u)\le u$. $\blacksquare$

∎

*Diagrama: **El valor p bajo cada hipótesis.** Dos densidades sobre $[0,1]$ para la prueba z bilateral de la autonomía con 20 baterías. Bajo $H_0:\mu=12$, la densidad del valor p es la recta horizontal en altura 1: todos los valores son igual de probables, y la franja $[0;\,0{,}05]$ tiene área $0{,}05$. Bajo $H_1:\mu=11{,}5$, la densidad se dispara cerca de cero y es casi nula pasado $0{,}3$; el área de la franja $[0;\,0{,}05]$ es la potencia, $0{,}70$. Una línea vertical en $0{,}03$ muestra que allí la densidad bajo $H_1$ es unas cinco veces la de $H_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-4))

Saber qué es el valor p sirve para saber qué no es. En 2016 la Asociación Estadística Estadounidense (*American Statistical Association*, ASA) publicó una declaración con seis principios, motivada por la **crisis de reproducibilidad** (*replication crisis*) en psicología y medicina. Dicen, en resumen: el valor p mide cuán incompatibles son los datos con un modelo; no es la probabilidad de que la hipótesis sea cierta ni la de que los datos se deban «solo al azar»; una decisión no debe basarse solo en si pasa un umbral; hace falta informar todos los análisis hechos; no mide el tamaño ni la importancia de un efecto, y por sí solo no es una buena medida de evidencia.

**Ejemplo 7.11** (lo que no dice un p = 0,03). Prueba z bilateral de la autonomía, $n=20$. Un valor p de $0{,}03$ corresponde a $|z|=2{,}17$. - **No es la probabilidad de $H_0$.** Supón que la mitad de las líneas que se inspeccionan están sanas y la otra mitad tiene $\mu=11{,}5$. La densidad del valor p en $0{,}03$ es 1 bajo $H_0$ y $5{,}01$ bajo $H_1$, así que entre los resultados con $p$ cerca de $0{,}03$ la fracción con la nula cierta es $1/(1+5{,}01)=0{,}166$, no $0{,}03$. Con otra proporción de líneas sanas el número cambia, y eso es una probabilidad *a posteriori*, tema de [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html). - **No es la probabilidad de replicar.** Aun si el efecto verdadero fuera exactamente el observado, una repetición daría $p<0{,}05$ con probabilidad $\Phi(2{,}17-1{,}96)+\Phi(-2{,}17-1{,}96)=0{,}583$. - **No mide el tamaño del efecto.** Con $100\,000$ baterías, $p=0{,}03$ corresponde a una media $0{,}0062$ h por debajo de 12: unos 22 segundos.

> **Laboratorio interactivo: El juego del valor p: lee cinco frases sobre un resultado con p = 0,03, marca cuáles son ciertas y mira cómo una simulación confirma o desmiente cada una**
>
> Marca las frases que te parezcan ciertas y pulsa «Comprobar». Con semilla 2026 se simulan 100 000 inspecciones de 20 baterías, la mitad con $H_0$ cierta, y la gráfica muestra los histogramas de los valores p bajo cada hipótesis con la franja alrededor de $0{,}03$. Para cada frase, la lectura da el número que la confirma o la desmiente. Mueve la proporción de líneas sanas y mira cuál de los números cambia.
>
> Una inspección de 20 baterías, prueba z bilateral de H₀: μ = 12 h con σ = 0,9 h, dio **p = 0,03**. Marca las frases que te parezcan ciertas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-3

### Práctica (en la terminal): El valor p es uniforme bajo H₀

Vas a simular 10 000 veces la prueba z bilateral de la autonomía bajo $H_0:\mu=12$ y otras 10 000 bajo $\mu=11{,}5$, y a mirar el histograma de los valores p. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `valor_p_uniforme.py` dentro de `inferencia`.

```
"""Valores p de una prueba z bajo H0 y bajo H1: autonomía de 20 baterías con sigma = 0,9 h conocida.

Uso: python valor_p_uniforme.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

rng = np.random.default_rng(2026)
n, sigma, mu0, mu1 = 20, 0.9, 12.0, 11.5      # H0: mu = 12 h; una alternativa: mu = 11,5 h
repeticiones = 10_000
ee = sigma / np.sqrt(n)                        # error estándar de la media: 0,2012 h

def valores_p(mu):
    """Simula `repeticiones` muestras de autonomía con media mu y devuelve el valor p bilateral de cada una."""
    medias = rng.normal(mu, sigma, size=(repeticiones, n)).mean(axis=1)
    z = (medias - mu0) / ee
    return 2 * stats.norm.sf(np.abs(z))

p0 = valores_p(mu0)                            # H0 cierta
p1 = valores_p(mu1)                            # H1 cierta

print("Bajo H0 (mu = 12):")
print(f"  proporción con p < 0,05: {np.mean(p0 < 0.05):.4f}   (nivel nominal 0,05)")
print(f"  proporción con p < 0,01: {np.mean(p0 < 0.01):.4f}   (nominal 0,01)")
cuentas, _ = np.histogram(p0, bins=10, range=(0, 1))
print("  valores p por décimo de [0, 1]:", cuentas.tolist())
print(f"  Kolmogorov-Smirnov contra la uniforme: p = {stats.kstest(p0, 'uniform').pvalue:.3f}")
print("Bajo H1 (mu = 11,5):")
print(f"  proporción con p < 0,05 (potencia simulada): {np.mean(p1 < 0.05):.4f}")
delta = (mu0 - mu1) / ee
teorica = stats.norm.sf(1.959964 - delta) + stats.norm.cdf(-1.959964 - delta)
print(f"  potencia teórica: {teorica:.4f}")
print(f"  mediana de los valores p: {np.median(p1):.4f}")

fig, ejes = plt.subplots(1, 2, figsize=(10, 3.8), sharey=True)
ejes[0].hist(p0, bins=20, range=(0, 1), density=True, alpha=0.7)
ejes[0].axhline(1, color="k", lw=1, ls="--", label="densidad uniforme")
ejes[0].set_title("H0 cierta: mu = 12 h")
ejes[1].hist(p1, bins=20, range=(0, 1), density=True, alpha=0.7, color="C3")
ejes[1].set_title("H1 cierta: mu = 11,5 h")
for eje in ejes:
    eje.axvline(0.05, color="k", lw=1)
    eje.set_xlabel("valor p")
ejes[0].legend()
plt.tight_layout()
plt.savefig("valor_p_uniforme.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python valor_p_uniforme.py
```

3. Mira la salida y la figura `valor_p_uniforme.png`.

**Qué observar:** bajo $H_0$ la proporción de valores p menores que $0{,}05$ es $0{,}0482$ y la de menores que $0{,}01$, $0{,}0088$; los diez décimos de $[0,1]$ reciben entre 967 y 1063 valores cada uno, y la prueba de Kolmogorov-Smirnov contra la uniforme da $p=0{,}686$: el histograma es plano. Bajo $\mu=11{,}5$ los valores p se amontonan cerca de cero, con mediana $0{,}0131$; la proporción menor que $0{,}05$ es $0{,}7012$, pegada a la potencia teórica $0{,}7001$.

## El lema de Neyman-Pearson, demostrado

Con dos hipótesis simples, $H_0:f=f_0$ contra $H_1:f=f_1$, la pregunta es qué región crítica de nivel $\alpha$ tiene la mayor potencia. Jerzy Neyman y Egon Pearson la respondieron en 1933.

> **Imagínalo así.** Tienes un presupuesto fijo, $\alpha$, para comprar puntos del espacio muestral. Cada punto $x$ cuesta $f_0(x)$, su probabilidad bajo la nula, y rinde $f_1(x)$, su probabilidad bajo la alternativa. Para rendir lo más posible con el presupuesto, compras primero los puntos con mejor rendimiento por peso gastado, el cociente $f_1(x)/f_0(x)$, y sigues bajando hasta agotar el dinero. Si el último punto cuesta más de lo que queda, compras una fracción: esa es la aleatorización.

**Teorema 7.12** (lema de Neyman-Pearson). Sean $f_0$ y $f_1$ dos densidades (o funciones de masa) y $0<\alpha<1$. Para $k\ge0$ y $\gamma\in[0,1]$ sea

$$
\varphi^*(x)=\begin{cases}1&\text{si }f_1(x)>k\,f_0(x),\\ \gamma&\text{si }f_1(x)=k\,f_0(x),\\ 0&\text{si }f_1(x)<k\,f_0(x).\end{cases}\tag{7.2}
$$

1. **Existencia.** Hay $k$ y $\gamma$ con $E_0\varphi^*(X)=\alpha$.
2. **Suficiencia.** Si $E_0\varphi^*=\alpha$, toda prueba $\varphi$ con $E_0\varphi\le\alpha$ cumple $E_1\varphi\le E_1\varphi^*$: $\varphi^*$ es la **más potente** (*most powerful*) de nivel $\alpha$.
3. **Necesidad.** Si $\varphi$ también es más potente de nivel $\alpha$, entonces $\varphi=\varphi^*$ salvo en el conjunto $\{f_1=k f_0\}$ y en un conjunto de probabilidad cero bajo las dos hipótesis.

La idea: el producto $(\varphi^*-\varphi)(f_1-kf_0)$ nunca es negativo, porque donde $f_1$ gana, $\varphi^*$ ya rechaza del todo, y donde pierde, no rechaza nada. Integrarlo compara las potencias.

**Demostración · [Teorema 7.12](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-np).** **Existencia.** Sea $R(x)=f_1(x)/f_0(x)$ donde $f_0(x)>0$; bajo $f_0$, $R$ es una variable aleatoria finita con probabilidad 1. La función $G(c)=P_0(R>c)$ es no creciente y continua por la derecha, con $G(c)\to0$ cuando $c\to\infty$. Sea $k=\inf\{c\ge0:G(c)\le\alpha\}$. Por la continuidad por la derecha, $G(k)\le\alpha$. Si $k>0$, para $c<k$ vale $G(c)>\alpha$, y al hacer $c\uparrow k$ se obtiene $P_0(R\ge k)\ge\alpha$. Si $k=0$, $P_0(R\ge0)=1>\alpha$. En los dos casos, $G(k)\le\alpha\le P_0(R\ge k)=G(k)+P_0(R=k)$. Si $P_0(R=k)>0$, toma $\gamma=\bigl(\alpha-G(k)\bigr)/P_0(R=k)\in[0,1]$; si $P_0(R=k)=0$, las desigualdades dan $G(k)=\alpha$ y cualquier $\gamma$ sirve. Como los puntos con $f_0=0$ no pesan bajo $f_0$, $E_0\varphi^*=G(k)+\gamma P_0(R=k)=\alpha$.

**Suficiencia.** Para todo $x$,

$$
\bigl(\varphi^*(x)-\varphi(x)\bigr)\bigl(f_1(x)-k f_0(x)\bigr)\ge0,\tag{7.3}
$$

porque si $f_1(x)>kf_0(x)$ entonces $\varphi^*(x)=1\ge\varphi(x)$; si $f_1(x)<kf_0(x)$ entonces $\varphi^*(x)=0\le\varphi(x)$, y si hay igualdad el segundo factor es cero. Al integrar (o sumar) [(7.3)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-producto),

$$
E_1\varphi^*-E_1\varphi\ \ge\ k\,\bigl(E_0\varphi^*-E_0\varphi\bigr)=k\,(\alpha-E_0\varphi)\ \ge\ 0,
$$

porque $k\ge0$ y $E_0\varphi\le\alpha$.

**Necesidad.** Si $\varphi$ es más potente, $E_1\varphi=E_1\varphi^*$, y la desigualdad anterior da $0\ge k(\alpha-E_0\varphi)\ge0$. Entonces la integral del producto [(7.3)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-producto), que vale $(E_1\varphi^*-E_1\varphi)-k(E_0\varphi^*-E_0\varphi)$, es cero. Una función que nunca es negativa y tiene integral cero se anula salvo en un conjunto de medida cero; fuera de $\{f_1=kf_0\}$ el segundo factor no se anula, así que $\varphi=\varphi^*$ allí, salvo un conjunto despreciable. $\blacksquare$

∎

*Diagrama: **Por qué el producto nunca es negativo.** Sobre un eje horizontal de muestras $x$, dos curvas: $f_1(x)$ y $k\,f_0(x)$. Donde $f_1$ queda arriba, la franja se pinta en verde con el rótulo «$\varphi^*=1\ge\varphi$: los dos factores $\ge0$»; donde queda abajo, en gris, «$\varphi^*=0\le\varphi$: los dos factores $\le0$». En el cruce, un punto con «$f_1=kf_0$: el factor es cero, aquí se aleatoriza». Debajo, la cuenta: integrar el producto da $\text{potencia}(\varphi^*)-\text{potencia}(\varphi)\ge k(\alpha-E_0\varphi)\ge0$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-6))

La prueba depende de los datos solo a través de $f_1(x)/f_0(x)$, y por la factorización del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) ese cociente es función de cualquier estadístico suficiente: la prueba óptima nunca necesita más que el suficiente.

**Ejemplo 7.13** (la prueba de la autonomía es la más potente). Con $\sigma=0{,}9$ conocida, el cociente de verosimilitudes de $\mu_1=11{,}5$ contra $\mu_0=12$ es

$$
\frac{L(11{,}5;x)}{L(12;x)}=\exp\Bigl(\frac{(\mu_1-\mu_0)}{\sigma^2}\sum x_i-\frac{n(\mu_1^2-\mu_0^2)}{2\sigma^2}\Bigr),
$$

y como $\mu_1-\mu_0<0$, es grande exactamente cuando $\bar x$ es chica. Así, «$f_1>kf_0$» equivale a «$\bar x<c$», y con $\alpha=0{,}05$ el umbral es el $c=11{,}669$ de la primera sección. Ninguna otra prueba de nivel $0{,}05$ con 20 baterías supera su potencia de $0{,}80$ contra $\mu=11{,}5$.

**Ejemplo 7.14** (una región discreta y la aleatorización). Un lote chico de 50 celdas; $H_0:p=0{,}03$ contra $H_1:p=0{,}10$. El cociente $\binom{50}{x}0{,}1^x0{,}9^{50-x}\big/\binom{50}{x}0{,}03^x0{,}97^{50-x}=(0{,}9/0{,}97)^{50}\bigl(\tfrac{0{,}1\cdot0{,}97}{0{,}03\cdot0{,}9}\bigr)^x$ crece con $x$, así que se agregan a la región los valores de $x$ de mayor a menor. Bajo $H_0$, $P(X\ge5)=0{,}0168$ y $P(X\ge4)=0{,}0628$: ninguna región no aleatorizada tiene tamaño $0{,}05$. La prueba de Neyman-Pearson rechaza si $X\ge5$ y, si $X=4$, rechaza con probabilidad $\gamma=(0{,}05-0{,}0168)/0{,}0460=0{,}722$. Su potencia es $0{,}5688+0{,}722\cdot0{,}1809=0{,}700$, contra $0{,}569$ de la región $\{X\ge5\}$ sola.

*Diagrama: **La región de Neyman-Pearson en una binomial.** Barras de la masa de $\text{Bin}(50;0{,}03)$ de 0 a 10, ordenadas en el eje por $x$, que aquí es también el orden del cociente $f_1/f_0$. Las barras de 5 en adelante, llenas en rojo: región crítica, tamaño $0{,}0168$. La barra de 4, rayada en rojo hasta el 72 %: la parte aleatorizada que completa $\alpha=0{,}05$. Encima, en una franja aparte, el cociente $f_1/f_0$ en escala logarítmica, creciente con $x$, con la línea horizontal $k$ que corta en $x=4$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-5))

> **Laboratorio interactivo: La región de Neyman-Pearson construida: ordena los resultados de una binomial por su razón de verosimilitudes y agrégalos a la región crítica uno a uno hasta gastar α**
>
> Elige $n$, $p_0$, $p_1$ y $\alpha$. La tabla ordena los resultados $x=0,\dots,n$ por su cociente $f_1(x)/f_0(x)$, de mayor a menor. Cada clic en «Agregar el siguiente» suma un resultado a la región crítica, y las barras muestran cuánto gasta de $\alpha$ (su masa bajo $p_0$) y cuánto rinde de potencia (su masa bajo $p_1$). Cuando el siguiente no cabe, el laboratorio calcula la fracción $\gamma$ que completa $\alpha$. Prueba con $p_1<p_0$: el orden se invierte.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-4

## Hipótesis compuestas: pruebas uniformemente más potentes

El lema responde a una pregunta que la fábrica casi nunca hace: no le interesa solo $\mu=11{,}5$, sino cualquier caída.

**Definición 7.15** (prueba uniformemente más potente). Una prueba $\varphi$ de nivel $\alpha$ para $H_0:\theta\in\Theta_0$ es **uniformemente más potente** (*uniformly most powerful*, UMP) contra $H_1:\theta\in\Theta_1$ si, para toda prueba $\varphi'$ de nivel $\alpha$ y todo $\theta\in\Theta_1$, $E_\theta\varphi'\le E_\theta\varphi$.

En la autonomía, la prueba «$\bar x\le12-1{,}645\cdot0{,}2012$» es la más potente contra $\mu_1=11{,}5$, y el umbral no depende de $\mu_1$: el mismo argumento, con cualquier $\mu_1<12$, da la misma región. Por eso es UMP contra $H_1:\mu<12$. Lo que no existe es una prueba UMP contra la alternativa bilateral.

**Proposición 7.16** (no hay prueba UMP bilateral para la media normal). Con $X_1,\dots,X_n\sim N(\mu,\sigma^2)$, $\sigma$ conocida, y $0<\alpha<1$, no existe prueba UMP de nivel $\alpha$ para $H_0:\mu=\mu_0$ contra $H_1:\mu\ne\mu_0$.

**Demostración · [Proposición 7.16](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-no-ump).** Si $\varphi$ fuera UMP, sería en particular la más potente para $\mu_0$ contra $\mu_1<\mu_0$, y por la parte de necesidad del [Teorema 7.12](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-np) coincidiría, salvo un conjunto de probabilidad cero, con la prueba que rechaza si $\bar x<\mu_0-z_\alpha\sigma/\sqrt n$ (aquí $\{f_1=kf_0\}$ tiene probabilidad cero porque $\bar X$ es continua). Por la misma razón, contra $\mu_2>\mu_0$ coincidiría con la que rechaza si $\bar x>\mu_0+z_\alpha\sigma/\sqrt n$. Esas dos regiones son disjuntas y tienen probabilidad positiva, así que no pueden ser iguales salvo un conjunto despreciable: contradicción. $\blacksquare$

∎

*Diagrama: **Tres pruebas de nivel 0,05 y ninguna gana en todas partes.** Las funciones de potencia de tres pruebas sobre la autonomía media, con $n=20$: la unilateral izquierda (rechaza si $\bar x$ es chica), la unilateral derecha y la bilateral. El eje horizontal va de 11,3 a 12,7 horas. A la izquierda de 12 gana la unilateral izquierda ($0{,}80$ en 11,5 contra $0{,}70$ de la bilateral) y la derecha casi no rechaza; a la derecha de 12 pasa al revés. La bilateral nunca es la mejor, pero tampoco es nunca la peor por mucho.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-7))

La práctica usa entonces la prueba bilateral simétrica, que es UMP dentro de una clase más chica, la de las pruebas **insesgadas**; el [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) la obtiene por otro camino, la razón de verosimilitudes generalizada.

## Razón de verosimilitud monótona y la familia exponencial (Karlin-Rubin)

La autonomía tuvo suerte: el cociente de verosimilitudes era función monótona de $\bar x$. Esa propiedad tiene nombre.

**Definición 7.17** (razón de verosimilitud monótona). Una familia $\{f(x;\theta):\theta\in\Theta\subset\mathbb R\}$ tiene **razón de verosimilitud monótona** (*monotone likelihood ratio*) en el estadístico $T(x)$ si, para todos $\theta_1<\theta_2$, el cociente $f(x;\theta_2)/f(x;\theta_1)$ es una función no decreciente de $T(x)$ en el conjunto donde alguna de las dos densidades es positiva.

**Proposición 7.18** (la familia exponencial tiene razón monótona). Si $f(x;\theta)=h(x)\,c(\theta)\exp\bigl(w(\theta)\,T(x)\bigr)$ con $w$ no decreciente, la familia tiene razón de verosimilitud monótona en $T$.

**Demostración · [Proposición 7.18](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-exp-rvm).** Para $\theta_1<\theta_2$ y $h(x)>0$, $f(x;\theta_2)/f(x;\theta_1)=\frac{c(\theta_2)}{c(\theta_1)}\exp\bigl((w(\theta_2)-w(\theta_1))T(x)\bigr)$, y $w(\theta_2)-w(\theta_1)\ge0$, así que es no decreciente en $T(x)$. Para una muestra de $n$ observaciones vale lo mismo con $T(x)=\sum T(x_i)$. $\blacksquare$

∎

La normal con $\sigma$ conocida, la exponencial, la binomial y la Poisson entran todas. Fuera de la familia exponencial hay ejemplos (la uniforme $(0,\theta)$, con $T=X_{(n)}$) y también contraejemplos: la Cauchy con parámetro de posición no tiene razón monótona.

**Teorema 7.19** (Karlin-Rubin). Sea una familia con razón de verosimilitud monótona en $T$, y $H_0:\theta\le\theta_0$ contra $H_1:\theta>\theta_0$. La prueba

$$
\varphi(x)=\begin{cases}1&T(x)>t_0\\ \gamma&T(x)=t_0\\ 0&T(x)<t_0\end{cases}\qquad\text{con }E_{\theta_0}\varphi=\alpha\tag{7.4}
$$

es UMP de nivel $\alpha$, y su función de potencia es no decreciente en $\theta$.

Samuel Karlin y Herman Rubin lo publicaron en 1956. La idea: contra cada $\theta_1>\theta_0$, la prueba ya tiene la forma de Neyman-Pearson, y la monotonía de la potencia hace que el peor caso de $H_0$ sea el borde $\theta_0$.

**Demostración · [Teorema 7.19](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-karlin-rubin).** Escribe $f(x;\theta'')/f(x;\theta')=g_{\theta',\theta''}(T(x))$ con $g$ no decreciente, para $\theta'<\theta''$.

**Paso 1: forma de Neyman-Pearson.** Fija $\theta'<\theta''$ y sea $k=g_{\theta',\theta''}(t_0)$. Si $f(x;\theta'')>k f(x;\theta')$, entonces $g(T(x))>g(t_0)$, lo que obliga a $T(x)>t_0$ (si fuera $T(x)\le t_0$, la monotonía daría $g(T(x))\le g(t_0)$), y $\varphi(x)=1$. Si $f(x;\theta'')<kf(x;\theta')$, el mismo argumento da $T(x)<t_0$ y $\varphi(x)=0$. Luego $\varphi$ es una prueba de la forma [(7.2)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-np) para $f_0=f(\cdot;\theta')$ y $f_1=f(\cdot;\theta'')$, de tamaño $\alpha'=E_{\theta'}\varphi$.

**Paso 2: la potencia crece.** Por la suficiencia del [Teorema 7.12](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-np), $\varphi$ es más potente que cualquier prueba de nivel $\alpha'$ para $\theta'$ contra $\theta''$, en particular que la prueba constante $\varphi'\equiv\alpha'$. Entonces $E_{\theta''}\varphi\ge\alpha'=E_{\theta'}\varphi$.

**Paso 3: nivel.** Por el paso 2, $\sup_{\theta\le\theta_0}E_\theta\varphi=E_{\theta_0}\varphi=\alpha$: la prueba tiene nivel $\alpha$ para la nula compuesta.

**Paso 4: uniformemente más potente.** Sea $\varphi'$ de nivel $\alpha$ para $H_0:\theta\le\theta_0$; en particular $E_{\theta_0}\varphi'\le\alpha$. Para cada $\theta_1>\theta_0$, el paso 1 con $\theta'=\theta_0$ y $\theta''=\theta_1$ dice que $\varphi$ es de Neyman-Pearson con tamaño $\alpha$, y la suficiencia da $E_{\theta_1}\varphi'\le E_{\theta_1}\varphi$. $\blacksquare$

∎

Para $H_0:\theta\ge\theta_0$ contra $H_1:\theta<\theta_0$ se rechaza cuando $T$ es chico; la demostración es la misma con las desigualdades al revés.

**Ejemplo 7.20** (las tres pruebas UMP de la fábrica). **Vida.** La exponencial con media $\theta$ tiene $f(x;\theta)=\theta^{-n}\exp(-\sum x_i/\theta)$: $w(\theta)=-1/\theta$ es creciente y $T=\sum x_i$. Contra $H_1:\theta<1200$, la prueba UMP rechaza si $\sum x_i$ es chica: es la de la segunda sección. Con los datos, $2\sum x_i/1200=82{,}09>60{,}39$ y el valor p es $P(\chi^2_{80}\le82{,}09)=0{,}586$.

**Defectuosas.** La binomial tiene $w(p)=\log\frac{p}{1-p}$, creciente, y $T=X$. Para $H_0:p\le0{,}03$ contra $H_1:p>0{,}03$ con 200 celdas, la región no aleatorizada $\{X\ge11\}$ tiene tamaño $0{,}0401$; el lote con 7 defectuosas no se rechaza, con valor p $P(X\ge7)=0{,}394$.

**Fallas.** En 60 días con fallas Poisson de media $\lambda$ por día, el total $Y=\sum X_i\sim\text{Poi}(60\lambda)$ y la prueba UMP de $H_0:\lambda\le2{,}5$ contra $\lambda>2{,}5$ rechaza si $Y\ge171$ (tamaño $0{,}0494$). Se observaron 127 fallas: valor p $P(Y\ge127)=0{,}975$, sin señal de aumento.

*Diagrama: **De Neyman-Pearson a la dualidad.** Tres cajas encadenadas de izquierda a derecha. La primera, el lema de Neyman-Pearson: dos hipótesis simples, rechazar si $f_1/f_0>k$. Una flecha rotulada «razón monótona en $T$: la región no depende de $\theta_1$» lleva a Karlin-Rubin: nula y alternativa unilaterales, rechazar si $T>t_0$, potencia creciente. Otra flecha rotulada «invertir: los $\theta_0$ no rechazados» lleva a la dualidad: cotas de confianza unilaterales, las más precisas. Debajo de cada caja, la hipótesis que usa: densidades fijas; familia con razón monótona; una prueba de nivel $\alpha$ para cada $\theta_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-8))

## La dualidad entre pruebas e intervalos de confianza

Un intervalo de confianza y una familia de pruebas son la misma información ordenada de dos maneras.

**Teorema 7.21** (dualidad entre pruebas y regiones de confianza). 1. Si para cada $\theta_0\in\Theta$ hay una prueba no aleatorizada de nivel $\alpha$ de $H_0:\theta=\theta_0$ con región de aceptación $A(\theta_0)$, entonces $C(x)=\{\theta_0:x\in A(\theta_0)\}$ es una región de confianza de nivel $1-\alpha$.
2. Recíprocamente, si $C(X)$ es una región de confianza de nivel $1-\alpha$, entonces $A(\theta_0)=\{x:\theta_0\in C(x)\}$ es la región de aceptación de una prueba de nivel $\alpha$ de $H_0:\theta=\theta_0$.

**Demostración · [Teorema 7.21](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-dualidad).** Las dos partes descansan en la equivalencia $\theta\in C(x)\iff x\in A(\theta)$, que vale por construcción en cada caso. En la primera, para todo $\theta$, $P_\theta\bigl(\theta\in C(X)\bigr)=P_\theta\bigl(X\in A(\theta)\bigr)\ge1-\alpha$, porque la prueba de $H_0:\theta$ tiene nivel $\alpha$. En la segunda, $P_{\theta_0}\bigl(X\notin A(\theta_0)\bigr)=P_{\theta_0}\bigl(\theta_0\notin C(X)\bigr)\le\alpha$. $\blacksquare$

∎

**Ejemplo 7.22** (intervalos de la fábrica como pruebas). El intervalo $t$ del 95 % para la autonomía media es $(11{,}314;\,11{,}976)$ ([cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)). No contiene a 12, y por la dualidad la prueba $t$ bilateral de nivel $0{,}05$ rechaza $\mu=12$: su valor p es $0{,}0368$. El intervalo exacto para la vida media, $(923{,}8;\,1723{,}6)$, contiene a 1200, y la prueba bilateral con la $\chi^2_{80}$ no rechaza, con valor p $0{,}8286$.

Invertir la prueba UMP de Karlin-Rubin da una **cota** de confianza. La prueba de $H_0:\theta=\theta_0$ contra $\theta<\theta_0$ acepta si $2\sum x_i/\theta_0\ge60{,}39$, es decir, si $\theta_0\le98\,508/60{,}39=1631{,}2$: con 95 % de confianza, la vida media no pasa de 1631 horas. Esa cota es la **uniformemente más precisa** (*uniformly most accurate*): la que menos probabilidad tiene de cubrir valores falsos menores que el verdadero, porque viene de una prueba UMP.

*Diagrama: **El cinturón de confianza.** El eje horizontal es el valor observado $\bar x$ y el vertical, el valor hipotético $\mu_0$. Para cada $\mu_0$, un segmento horizontal marca la región de aceptación de la prueba $t$, $\mu_0\pm2{,}093\cdot s/\sqrt{20}$; juntos forman una franja diagonal. Una recta vertical en $\bar x=11{,}645$ corta la franja entre $\mu_0=11{,}314$ y $11{,}976$: ese tramo vertical es el intervalo de confianza. La recta horizontal $\mu_0=12$ cae fuera del tramo: se rechaza.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-9))

> **Laboratorio interactivo: Dualidad: arrastra el valor hipotético μ₀ por el eje y mira el tramo donde la prueba no rechaza; ese tramo es exactamente el intervalo de confianza**
>
> Arrastra $\mu_0$ sobre el eje (o usa el deslizador) y elige el nivel. La gráfica de arriba dibuja el valor p de la prueba $t$ de $H_0:\mu=\mu_0$ con las 20 autonomías de la fábrica, como función de $\mu_0$, con la línea horizontal $\alpha$; el tramo donde la curva queda por encima está pintado. La de abajo muestra las 20 baterías, la media y el intervalo $t$. La lectura dice si se rechaza $\mu_0$ y confirma que los bordes del tramo coinciden con los del intervalo. Pulsa «Simular cobertura»: con semilla 2026 se repiten 2000 muestras normales y se cuenta la proporción en que la prueba no rechaza el $\mu$ verdadero.
>
> Arrastra sobre la gráfica de arriba para mover μ₀. Se rechaza H₀: μ = μ₀ cuando el valor p queda por debajo de α.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-5

> **En la práctica.** **Pruebas A/B y ensayos clínicos.** Una prueba A/B compara dos versiones de una página o de un producto, y las plataformas que la automatizan, como GrowthBook (de código abierto), calculan un valor p o una probabilidad bayesiana, el tamaño de muestra necesario para una potencia dada y la curva de potencia. Los ensayos clínicos de fase III fijan antes de empezar el nivel ($0{,}05$ bilateral, por lo común), la diferencia clínicamente relevante y una potencia de 80 % o 90 %, y de ahí el número de pacientes; cambiar la hipótesis después de mirar los datos está prohibido por el protocolo registrado. Las dos industrias chocaron con el mismo problema: mirar los datos cada día y detenerse en cuanto $p<0{,}05$ infla el error de tipo I. En Python, `scipy.stats.binomtest`, `scipy.stats.ttest_1samp` y `statsmodels.stats.power` hacen las cuentas de este capítulo; en R, `binom.test`, `t.test` y `power.t.test`.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Con la autonomía ($\sigma=0{,}9$, $n=20$), $H_0:\mu=12$ contra $H_1:\mu=11{,}5$, calcula $\alpha$ y $\beta$ si se rechaza cuando $\bar x\le11{,}7$.

**Pista.** La desviación de $\bar X$ es $0{,}2012$. Estandariza con cada media.

**Solución.** $\alpha=\Phi\bigl((11{,}7-12)/0{,}2012\bigr)=\Phi(-1{,}491)=0{,}068$ y $\beta=1-\Phi\bigl((11{,}7-11{,}5)/0{,}2012\bigr)=1-\Phi(0{,}994)=0{,}160$.

**Ejercicio 7.2** ★☆☆. Un lote de 200 celdas trae 11 defectuosas. Con $H_0:p\le0{,}03$ contra $H_1:p>0{,}03$, calcula el valor p exacto y decide al 5 %.

**Pista.** El valor p es $P(X\ge11)$ con $X\sim\text{Bin}(200;0{,}03)$; por Karlin-Rubin, el peor caso de la nula es $p=0{,}03$.

**Solución.** $P(X\ge11)=0{,}0401<0{,}05$: se rechaza. Con 10 defectuosas el valor p sería $0{,}0808$ y no se rechazaría.

**Ejercicio 7.3** ★★☆. ¿Cuántas baterías hacen falta para que la prueba unilateral de nivel $0{,}05$ sobre la autonomía tenga potencia $0{,}9$ contra $\mu=11{,}5$?

**Pista.** Pide $12-z_{0{,}05}\sigma/\sqrt n=11{,}5+z_{0{,}10}\sigma/\sqrt n$, con $z_{0{,}05}=1{,}645$ y $z_{0{,}10}=1{,}2816$.

**Solución.** $\sqrt n=(1{,}645+1{,}2816)\cdot0{,}9/0{,}5=5{,}268$, así que $n\ge27{,}75$: hacen falta 28 baterías.

**Ejercicio 7.4** ★★☆. Con una sola observación $X$, compara $H_0:X\sim U(0,1)$ con $H_1:X$ de densidad $2x$ en $(0,1)$. Encuentra la prueba más potente de nivel $\alpha$ y su potencia. ¿Cuánto vale con $\alpha=0{,}05$?

**Pista.** El cociente $f_1/f_0=2x$ es creciente.

**Solución.** Por el lema, se rechaza si $2x>k$, es decir, si $x>c$, con $P_0(X>c)=1-c=\alpha$: $c=1-\alpha$. La potencia es $\int_{1-\alpha}^12x\,dx=1-(1-\alpha)^2=2\alpha-\alpha^2$, que con $\alpha=0{,}05$ vale $0{,}0975$: una sola observación casi no distingue las dos densidades.

**Ejercicio 7.5** ★★☆. Demuestra que la familia Poisson tiene razón de verosimilitud monótona en $\sum X_i$ y escribe la prueba UMP de nivel $0{,}05$ de $H_0:\lambda\le2{,}5$ contra $\lambda>2{,}5$ con 60 días. ¿Cuál es su potencia si $\lambda=3$?

**Pista.** Escribe la masa conjunta como $h(x)c(\lambda)\exp(\log\lambda\cdot\sum x_i)$. Bajo $\lambda=3$, el total es $\text{Poi}(180)$.

**Solución.** $w(\lambda)=\log\lambda$ es creciente, así que la [Proposición 7.18](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-exp-rvm) da la razón monótona. La región es $\{Y\ge171\}$ con $Y\sim\text{Poi}(150)$, tamaño $0{,}0494$ (con $\{Y\ge170\}$ sería $0{,}0579$). Contra $\lambda=3$, la potencia es $P(\text{Poi}(180)\ge171)=0{,}759$.

**Ejercicio 7.6** ★★☆. En la binomial con $n=50$, $p_0=0{,}03$ y $p_1=0{,}10$, encuentra la región no aleatorizada más potente entre las de tamaño a lo sumo $0{,}05$ (no tiene por qué ser una cola) y compara su potencia con la de la prueba aleatorizada.

**Pista.** Bajo $H_0$, $P(X=3)=0{,}1264$, $P(X=4)=0{,}0460$, $P(X=5)=0{,}0131$ y $P(X\ge6)=0{,}0037$. Ninguna región de nivel $0{,}05$ contiene un $x\le3$, ni el 4 y el 5 a la vez.

**Solución.** Si la región no contiene el 4, está dentro de $\{X\ge5\}$ y su potencia es a lo sumo $P_1(X\ge5)=0{,}569$. Si contiene el 4, no contiene el 5, y su potencia es a lo sumo $P_1(X=4)+P_1(X\ge6)=0{,}181+0{,}384=0{,}565$. La mejor es $\{X\ge5\}$, de tamaño $0{,}0168$ y potencia $0{,}569$; la aleatorizada, de tamaño exacto $0{,}05$, llega a $0{,}700$. Fuera de las colas también se pierde: la región $\{4,6,7,\dots\}$ gasta más ($0{,}0497$) y rinde menos.

**Ejercicio 7.7** ★★★. Demuestra que la prueba de Karlin-Rubin [(7.4)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-kr) minimiza $E_\theta\varphi$ para todo $\theta<\theta_0$ entre las pruebas con $E_{\theta_0}\varphi=\alpha$: también es la que menos rechaza cuando la nula es cierta.

**Pista.** Para $\theta<\theta_0$, aplica el lema a $f_0=f(\cdot;\theta_0)$ y $f_1=f(\cdot;\theta)$ con la prueba $1-\varphi$.

**Solución.** Para $\theta<\theta_0$, el cociente $f(x;\theta)/f(x;\theta_0)$ es no creciente en $T$, así que $1-\varphi$ (que rechaza cuando $T<t_0$) tiene la forma de Neyman-Pearson para $\theta_0$ contra $\theta$, con tamaño $1-\alpha$. Toda $\varphi'$ con $E_{\theta_0}\varphi'=\alpha$ da una $1-\varphi'$ de tamaño $1-\alpha$, y la suficiencia del lema da $E_\theta(1-\varphi')\le E_\theta(1-\varphi)$, es decir, $E_\theta\varphi'\ge E_\theta\varphi$.

**Ejercicio 7.8** ★★★. Con las 40 duraciones, invierte la prueba UMP de $H_0:\theta=\theta_0$ contra $H_1:\theta>\theta_0$ y obtén una cota inferior de confianza del 95 % para la vida media.

**Pista.** La prueba rechaza si $2\sum x_i/\theta_0\ge\chi^2_{80;0{,}05}=101{,}88$.

**Solución.** Se acepta $\theta_0$ si $98\,508/\theta_0<101{,}88$, es decir, si $\theta_0>98\,508/101{,}88=966{,}9$. Con 95 % de confianza, la vida media es mayor que unas 967 horas. Junto con la cota superior de 1631 horas, cada una de nivel 95 %, se obtiene un intervalo de nivel 90 %.

## Con la IA

### Prompt para la IA: ¿Qué dice este valor p?

```
Dame cinco titulares de prensa o informes de empresa que citen un valor p. Para cada uno, yo diré qué afirmación es legítima, cuál confunde el valor p con la probabilidad de la hipótesis y qué dato falta (tamaño del efecto, potencia, número de pruebas hechas). Corrígeme con un cálculo concreto cuando me equivoque.
```

### Prompt para la IA: Revisa mi demostración de Karlin-Rubin

```
Te voy a pasar mi demostración del teorema de Karlin-Rubin. Revisa que diga dónde usa la razón de verosimilitud monótona, que la prueba tenga la forma de Neyman-Pearson para cada par de parámetros, que la monotonía de la potencia esté demostrada y no supuesta, y que el nivel se verifique en toda la nula compuesta. Señala el primer paso equivocado sin darme la demostración correcta.
```

## La idea clave

Una prueba se equivoca de dos maneras, y con una muestra fija bajar un error sube el otro; la convención es fijar el de tipo I en $\alpha$ y buscar la mayor potencia. El valor p es la cola del estadístico observado, uniforme bajo una nula continua, y no es la probabilidad de la hipótesis ni el tamaño del efecto. Entre dos hipótesis simples, el lema de Neyman-Pearson da la prueba óptima; cuando la familia tiene razón de verosimilitud monótona, como la exponencial, Karlin-Rubin la extiende a alternativas unilaterales, y la dualidad convierte cada familia de pruebas en un intervalo. **Entre dos hipótesis simples, la prueba más potente rechaza cuando la razón de verosimilitudes es grande.**

## Pruébate

### Pruébate

- **¿Qué error controla el nivel $\alpha$?**
  Respuesta: El de tipo I: rechazar la hipótesis nula cuando es cierta.
- **¿Por qué con $n$ fijo no se pueden bajar a la vez $\alpha$ y $\beta$?**
  Respuesta: Porque mover el umbral para que la región crítica sea más chica bajo $H_0$ también la achica bajo $H_1$; solo más datos separan las dos distribuciones.
- **¿Cómo se distribuye el valor p cuando la nula simple es cierta y el estadístico es continuo?**
  Respuesta: Uniforme en $(0,1)$.
- **¿Para qué sirve aleatorizar una prueba?**
  Respuesta: Para alcanzar un tamaño exacto $\alpha$ en distribuciones discretas, completando con una fracción del último resultado.
- **¿Por qué no hay prueba UMP bilateral para la media normal?**
  Respuesta: Porque la más potente contra alternativas menores rechaza en la cola izquierda y la más potente contra alternativas mayores en la derecha, y el lema dice que son únicas.
- **¿Qué relación hay entre el intervalo $t$ y la prueba $t$?**
  Respuesta: El intervalo es el conjunto de valores $\mu_0$ que la prueba de nivel $\alpha$ no rechaza.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una prueba insesgada uniformemente más potente (*uniformly most powerful unbiased*, UMPU) y por qué la prueba $t$ bilateral lo es?
   Pista: busca «uniformly most powerful unbiased test two-sided normal mean».
2. ¿Qué es la prueba secuencial de razón de probabilidades de Wald y por qué necesita menos datos en promedio?
   Pista: busca «sequential probability ratio test Wald 1945».
3. ¿Qué propusieron Benjamin y otros en 2018 al pedir un umbral de 0,005 en lugar de 0,05?
   Pista: busca «Redefine statistical significance Benjamin 2018».
4. ¿Cómo pueden las pruebas A/B mirar los datos cada día sin inflar el error de tipo I?
   Pista: busca «always valid p-values sequential testing A/B».
5. ¿Qué es el *p-hacking* y por qué el «jardín de los senderos que se bifurcan» lo produce sin mala intención?
   Pista: busca «garden of forking paths Gelman Loken».

## Para saber más

### Para saber más

- [Neyman–Pearson lemma](https://en.wikipedia.org/wiki/Neyman%E2%80%93Pearson_lemma) · el enunciado, la demostración y ejemplos, en inglés
- [Uniformly most powerful test](https://en.wikipedia.org/wiki/Uniformly_most_powerful_test) · la razón de verosimilitud monótona y el teorema de Karlin-Rubin, en inglés
- [The ASA Statement on p-Values](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf) · la declaración de 2016 con sus seis principios, en inglés
- [Jerzy Neyman en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Neyman/) · la vida del autor del lema y de los intervalos de confianza, en inglés
- [scipy.stats.binomtest](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.binomtest.html) · la prueba binomial exacta con su intervalo, en inglés

---

# La razón de verosimilitudes generalizada y los contrastes clásicos

*El lema de Neyman-Pearson da la prueba óptima entre dos hipótesis simples, pero las preguntas de una fábrica casi nunca son simples: ¿la autonomía media es 12 horas, sin saber la varianza? ¿Duran lo mismo las baterías del turno de la mañana y las de la noche? ¿Los tres proveedores de celdas dan la misma autonomía? Una sola receta responde a todas: comparar el mejor ajuste con la restricción y sin ella. Este capítulo define la **razón de verosimilitudes generalizada**, demuestra el **teorema de Wilks** para un parámetro (−2 log Λ se vuelve χ²), compara las pruebas de **Wald** y del **score**, y obtiene de la misma receta las pruebas t, χ² y F, las de proporciones y de Poisson, y el **análisis de la varianza** de un factor.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html) encontró la prueba óptima cuando la nula y la alternativa son simples, o unilaterales en una familia con razón monótona. Fuera de esos casos no suele existir una prueba uniformemente más potente (*uniformly most powerful*, UMP), y hace falta una receta que siempre dé una prueba razonable. La de este capítulo usa la verosimilitud y el **estimador de máxima verosimilitud** (*maximum likelihood estimator*, EMV) del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html), con su normalidad asintótica y la información de Fisher, el teorema de Fisher del [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) y las distribuciones χ², t y F de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html).

## La razón de verosimilitudes generalizada

> **Imagínalo así.** Un sastre te prueba un traje de talla estándar y otro hecho a tu medida. El de medida siempre queda igual o mejor: se ajustó a ti. La pregunta es si la talla estándar queda *casi* igual de bien. Si la diferencia es mínima, la talla estándar te describe; si el traje estándar aprieta en todas partes, no es tu talla. La razón de verosimilitudes compara el mejor ajuste con la restricción (la talla estándar, $H_0$) con el mejor ajuste libre (a medida).

**Observación 8.1** (La fábrica). Este capítulo usa cinco conjuntos de datos de Celdas Ejemplo: las 40 duraciones del banco de vida acelerada (exponencial con **media** $\theta$, nominal 1200 h); la autonomía de 20 baterías (normal, nominal $\mu=12$ h y $\sigma=0{,}9$ h); los dos turnos del banco acelerado, 12 baterías de la mañana con media 1533,17 h y 10 de la noche con media 450,5 h; la autonomía de 8 baterías de cada uno de tres proveedores de celdas, y las defectuosas (7 en 200, nominal $0{,}03$) y las fallas por día (127 en 60 días, nominal $\lambda=2{,}5$).

**Definición 8.2** (razón de verosimilitudes generalizada). Para $H_0:\theta\in\Theta_0$ contra $H_1:\theta\in\Theta\setminus\Theta_0$, la **razón de verosimilitudes generalizada** (*generalized likelihood ratio*) es

$$
\Lambda(x)=\frac{\sup_{\theta\in\Theta_0}L(\theta;x)}{\sup_{\theta\in\Theta}L(\theta;x)}.\tag{8.1}
$$

Cumple $0\le\Lambda\le1$, porque el supremo de abajo se toma en un conjunto más grande. La **prueba de razón de verosimilitudes** (*likelihood ratio test*) rechaza $H_0$ si $\Lambda(x)\le c$, o, lo que es lo mismo, si $-2\log\Lambda(x)\ge c'$.

El denominador es la verosimilitud en el EMV $\hat\theta$; el numerador, en el EMV restringido $\hat\theta_0$. Cuando las dos hipótesis son simples, $\Lambda$ es una función monótona del cociente de Neyman-Pearson (salvo que el denominador toma el mayor de los dos), así que la receta generaliza al lema. Se pone el máximo de $\Theta$ completo abajo, y no solo el de $\Theta_1$, porque así $\Lambda\le1$ y el cálculo es más simple; las dos versiones dan la misma prueba cuando $\Lambda<1$.

*Diagrama: **Dos máximos de la misma curva.** La log-verosimilitud $\ell(\theta)$ de la vida media con las 40 baterías, una curva cóncava con su máximo en $\hat\theta=1231{,}35$. El conjunto $\Theta_0$ es aquí un punto, $\theta_0=1200$, marcado con una recta vertical. Dos rectas horizontales: la altura del máximo libre, $\ell(\hat\theta)$, y la del máximo restringido, $\ell(\theta_0)$. La distancia vertical entre ellas es $-\log\Lambda$, y el doble, $-2\log\Lambda=0{,}0268$, es tan chico que la restricción casi no cuesta verosimilitud.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-1))

**Ejemplo 8.3** (la vida media con la razón generalizada). Con $X_i$ exponenciales de media $\theta$, $\ell(\theta)=-n\log\theta-n\bar x/\theta$ y $\hat\theta=\bar x$. Para $H_0:\theta=\theta_0$, con $r=\bar x/\theta_0$,

$$
-2\log\Lambda=2\bigl(\ell(\bar x)-\ell(\theta_0)\bigr)=2n\,\bigl(r-1-\log r\bigr).\tag{8.2}
$$

La función $r-1-\log r$ vale 0 en $r=1$ y crece hacia los dos lados: la prueba rechaza si $\bar x$ es mucho menor o mucho mayor que $\theta_0$. Con $\bar x=1231{,}35$, $\theta_0=1200$ y $n=40$, $r=1{,}0261$ y $-2\log\Lambda=0{,}0268$.

La prueba de razón de verosimilitudes de la media normal con varianza desconocida es la prueba $t$, y eso se ve haciendo la cuenta.

**Proposición 8.4** (la razón generalizada de la media normal es la t). Si $X_1,\dots,X_n\sim N(\mu,\sigma^2)$ con los dos parámetros desconocidos, la razón generalizada para $H_0:\mu=\mu_0$ es

$$
\Lambda=\Bigl(1+\frac{t^2}{n-1}\Bigr)^{-n/2},\qquad t=\frac{\bar x-\mu_0}{s/\sqrt n},\tag{8.3}
$$

una función decreciente de $|t|$: la prueba de razón de verosimilitudes es la prueba $t$ bilateral.

**Demostración · [Proposición 8.4](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#inf08-rv-t).** Sin restricción, los EMV son $\hat\mu=\bar x$ y $\hat\sigma^2=\frac1n\sum(x_i-\bar x)^2$ ([cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html)); con $\mu=\mu_0$ fijo, el EMV de la varianza es $\hat\sigma_0^2=\frac1n\sum(x_i-\mu_0)^2$. En los dos casos, al sustituir el EMV de la varianza, $L=(2\pi\hat\sigma^2)^{-n/2}e^{-n/2}$, así que $\Lambda=(\hat\sigma^2/\hat\sigma_0^2)^{n/2}$. Como $\sum(x_i-\mu_0)^2=\sum(x_i-\bar x)^2+n(\bar x-\mu_0)^2$ (el término cruzado $2(\bar x-\mu_0)\sum(x_i-\bar x)$ vale cero),

$$
\frac{\hat\sigma_0^2}{\hat\sigma^2}=1+\frac{n(\bar x-\mu_0)^2}{\sum(x_i-\bar x)^2}=1+\frac{n(\bar x-\mu_0)^2}{(n-1)s^2}=1+\frac{t^2}{n-1}. \qquad\blacksquare
$$

∎

Con la autonomía, $t=-2{,}246$, $\Lambda=(1+2{,}246^2/19)^{-10}=0{,}0949$ y $-2\log\Lambda=4{,}71$. La distribución exacta de $t$ bajo $H_0$ es $t_{19}$ por el teorema de Fisher, y da el valor p $0{,}0368$; la aproximación $\chi^2_1$ de la sección siguiente da $0{,}0300$.

## El teorema de Wilks: −2 log Λ es asintóticamente χ²

Con la $t$ hubo suerte: $\Lambda$ era función de un estadístico con distribución conocida. En general no lo es, y hace falta una aproximación. Samuel Wilks la encontró en 1938.

Se usan las condiciones de regularidad del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) para la normalidad asintótica del EMV: $\Theta$ es un intervalo abierto y $\theta_0$ está en su interior; el soporte de $f(x;\theta)$ no depende de $\theta$; $\log f(x;\theta)$ tiene tres derivadas en $\theta$ y $|\partial^3_\theta\log f(x;\theta)|\le M(x)$ cerca de $\theta_0$, con $E_{\theta_0}M(X)<\infty$; la información $I(\theta)=-E_{\theta}\partial^2_\theta\log f(X;\theta)$ es continua y, en $\theta_0$, finita y positiva, y el EMV es consistente con $\sqrt{n\,I(\theta_0)}\,(\hat\theta-\theta_0)\xrightarrow{d}N(0,1)$.

**Teorema 8.5** (Wilks, un parámetro). Con esas condiciones, si $H_0:\theta=\theta_0$ es cierta,

$$
-2\log\Lambda_n=2\bigl(\ell(\hat\theta)-\ell(\theta_0)\bigr)\xrightarrow{d}\chi^2_1.
$$

La idea: cerca del máximo la log-verosimilitud es una parábola, así que la caída de altura entre $\hat\theta$ y $\theta_0$ es la curvatura por la distancia al cuadrado, y esa distancia, medida en errores estándar, es asintóticamente normal.

**Demostración · [Teorema 8.5](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#inf08-wilks).** Como el EMV es consistente y $\theta_0$ es interior, con probabilidad que tiende a 1 el EMV está en el interior y cumple $\ell'(\hat\theta)=0$; basta trabajar en ese suceso. Por Taylor con resto de Lagrange alrededor de $\hat\theta$,

$$
\ell(\theta_0)=\ell(\hat\theta)+\ell'(\hat\theta)(\theta_0-\hat\theta)+\tfrac12\ell''(\tilde\theta_n)(\theta_0-\hat\theta)^2,
$$

con $\tilde\theta_n$ entre $\theta_0$ y $\hat\theta$. El término lineal es cero, así que

$$
-2\log\Lambda_n=-\ell''(\tilde\theta_n)(\hat\theta-\theta_0)^2=\underbrace{\frac{-\ell''(\tilde\theta_n)}{n\,I(\theta_0)}}_{A_n}\cdot\underbrace{\Bigl(\sqrt{n\,I(\theta_0)}\,(\hat\theta-\theta_0)\Bigr)^2}_{B_n}.\tag{8.4}
$$

**El factor $B_n$.** Por la normalidad asintótica, $\sqrt{nI(\theta_0)}(\hat\theta-\theta_0)\xrightarrow{d}Z\sim N(0,1)$, y como $g(u)=u^2$ es continua, $B_n\xrightarrow{d}Z^2\sim\chi^2_1$ ([Probabilidades avanzadas, cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)).

**El factor $A_n$.** Escribe $-\ell''(\tilde\theta_n)/n=-\ell''(\theta_0)/n+\bigl(\ell''(\theta_0)-\ell''(\tilde\theta_n)\bigr)/n$. El primer sumando es el promedio de las variables i.i.d. $-\partial^2_\theta\log f(X_i;\theta_0)$, de media $I(\theta_0)$, y por la ley de los grandes números tiende en probabilidad a $I(\theta_0)$. El segundo, por el teorema del valor medio y la cota de la tercera derivada, cumple

$$
\frac{|\ell''(\theta_0)-\ell''(\tilde\theta_n)|}{n}\le|\tilde\theta_n-\theta_0|\cdot\frac1n\sum_{i=1}^nM(X_i),
$$

en el suceso, de probabilidad que tiende a 1, en que $\tilde\theta_n$ está en el entorno donde vale la cota. El primer factor tiende a 0 en probabilidad, porque $|\tilde\theta_n-\theta_0|\le|\hat\theta-\theta_0|$, y el segundo a $E\,M(X)<\infty$; su producto tiende a 0. Luego $A_n\xrightarrow{P}1$.

**Slutsky.** El producto de $A_n\xrightarrow{P}1$ y $B_n\xrightarrow{d}\chi^2_1$ converge en distribución a $\chi^2_1$ ([Probabilidades avanzadas, cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)). $\blacksquare$

∎

*Diagrama: **La demostración de Wilks en cuatro pasos.** Un flujo de arriba abajo. Taylor de $\ell(\theta_0)$ alrededor de $\hat\theta$; el *score* en el EMV es cero y desaparece el término lineal; queda $-2\log\Lambda=A_n\cdot B_n$, curvatura relativa por distancia estandarizada al cuadrado; dos ramas: $B_n\to\chi^2_1$ por la normalidad asintótica del EMV y la continuidad de $u^2$, y $A_n\to1$ por la ley de los grandes números y la cota de la tercera derivada; Slutsky las junta. Al costado, qué hipótesis usa cada paso: $\theta_0$ interior, soporte fijo, tercera derivada acotada, información positiva.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-2))

El caso de varios parámetros se demuestra igual, con la matriz de información y una forma cuadrática en lugar del cuadrado; se enuncia.

**Teorema 8.6** (Wilks, varios parámetros). Si $\Theta\subset\mathbb R^k$ es abierto, la nula fija $r$ de los parámetros (o, más en general, $\Theta_0$ es una superficie suave de dimensión $k-r$ dentro de $\Theta$), el verdadero $\theta$ está en el interior y valen las condiciones de regularidad multivariadas, entonces bajo $H_0$, $-2\log\Lambda_n\xrightarrow{d}\chi^2_r$. Los grados de libertad son el número de restricciones: la dimensión de $\Theta$ menos la de $\Theta_0$.

Así sale la regla práctica: se rechaza al nivel $\alpha$ si $-2\log\Lambda>\chi^2_{r;\alpha}$, que para $r=1$ y $\alpha=0{,}05$ es $3{,}841$. La aproximación puede ser buena con muy pocos datos o mala con bastantes, según el modelo. Con los modelos de la fábrica, la probabilidad exacta bajo $H_0$ de que $-2\log\Lambda>3{,}841$ es:

| $n$ | vida, exponencial con $\theta=1200$ | fallas, Poisson con $\lambda=2{,}5$ | defectuosas, Bernoulli con $p=0{,}03$ |
|---|---|---|---|
| 10 | 0,0519 | 0,0448 | 0,0345 |
| 30 | 0,0506 | 0,0494 | 0,0119 |
| 200 | 0,0501 | 0,0491 | 0,0347 |

La exponencial y la Poisson están cerca del $0{,}05$ nominal ya con 10 datos. La Bernoulli con $p=0{,}03$, no: con 30 celdas el número esperado de defectuosas es $0{,}9$ y el estadístico toma muy pocos valores.

> **Laboratorio interactivo: La distribución de −2 log Λ con 10, 30 y 200 datos frente a la χ²: mira cuándo ya se parecen**
>
> Elige el modelo (vida exponencial, fallas Poisson o defectuosas Bernoulli) y el tamaño $n$ (10, 30 o 200). Con semilla 2026 se simulan 20 000 muestras bajo $H_0$, por tandas, y se dibuja el histograma de $-2\log\Lambda$ con la densidad $\chi^2_1$ encima. La lectura compara la proporción simulada de $-2\log\Lambda>3{,}841$ con el $0{,}05$ nominal y con el valor exacto de la tabla.
>
> Si Wilks ya funciona con este n, el histograma se pega a la curva y la proporción a la derecha de 3,841 es cercana a 0,05. Con la Bernoulli y p chico, mira cómo el estadístico toma muy pocos valores.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-lab-1

El teorema pide que $\theta_0$ esté en el **interior** de $\Theta$. Cuando la nula está en la frontera, el límite cambia. Supón que la autonomía tiene, además del ruido de medición de varianza conocida (1, en las unidades elegidas), una variabilidad extra entre celdas de varianza $\tau^2\ge0$: $X_i\sim N(0,1+\tau^2)$. La pregunta «¿hay variabilidad extra?» es $H_0:\tau^2=0$, justo en el borde. Con $v=\frac1n\sum x_i^2$, el EMV es $\hat\tau^2=\max(v-1,0)$, y $-2\log\Lambda=n(v-1-\log v)$ si $v>1$ y $0$ si $v\le1$. La mitad de las veces, $v\le1$ y el estadístico es exactamente cero. Herman Chernoff demostró en 1954 que el límite es la mezcla $\tfrac12\chi^2_0+\tfrac12\chi^2_1$, con un átomo de masa $\tfrac12$ en el cero. Con la χ² de siempre, la prueba rechaza la mitad de lo que debería: el valor crítico correcto al 5 % es $\chi^2_{1;0{,}10}=2{,}706$, no $3{,}841$.

*Diagrama: **En la frontera, la mitad de la masa cae en cero.** A la izquierda, una barra en $0$ de altura $\tfrac12$ (el átomo); a su derecha, la mitad de la densidad $\chi^2_1$. Superpuesta, punteada, la densidad $\chi^2_1$ completa. Dos líneas verticales: $2{,}706$, que deja $0{,}05$ a su derecha bajo la mezcla, y $3{,}841$, que bajo la mezcla deja solo $0{,}025$. Rótulo: «usar 3,841 en la frontera da una prueba de nivel 2,5 %».* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-10))

> **Laboratorio interactivo: Un contraejemplo de Wilks: pon el valor nulo en la frontera del espacio de parámetros (una varianza igual a cero) y mira que −2 log Λ ya no sigue la χ² sino una mezcla**
>
> Elige dónde está el valor nulo: en la frontera ($H_0:\tau^2=0$ con $\tau^2\ge0$) o en el interior ($H_0:\tau^2=0{,}5$, donde puede subir o bajar). Con semilla 2026 se simulan 20 000 muestras de tamaño $n$ bajo $H_0$ y se dibuja el histograma de $-2\log\Lambda$, con la barra del cero aparte, la $\chi^2_1$ y la mezcla $\tfrac12\chi^2_0+\tfrac12\chi^2_1$. La lectura da la proporción de ceros, el nivel real con el valor crítico $3{,}841$ y con $2{,}706$.
>
> Modelo: Xᵢ ~ N(0, 1 + τ²), donde τ² es la variabilidad extra entre celdas. La barra de la izquierda, aparte, cuenta la fracción de muestras con −2 log Λ exactamente igual a 0 (su altura es esa fracción).
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-lab-4

*Diagrama: **¿Se puede usar Wilks?** Un diagrama de decisión. ¿Las hipótesis están anidadas, con $\Theta_0\subset\Theta$? Si no (por ejemplo, exponencial contra lognormal), Wilks no se aplica. ¿El valor nulo está en el interior de $\Theta$? Si está en la frontera (una varianza cero, una proporción de mezcla cero), el límite es una mezcla de χ². ¿El soporte depende del parámetro, como en la uniforme $(0,\theta)$? Entonces tampoco. ¿Hay suficientes datos para que el EMV sea casi normal (por ejemplo, conteos esperados no muy chicos)? Si sí, χ² con $r$ grados de libertad, $r$ = número de restricciones. Si hay dudas en cualquier paso, simular la distribución bajo $H_0$ o remuestrear ([cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-5))

## Las pruebas de Wald y del *score*, y por qué coinciden a la larga

La razón de verosimilitudes mira la **altura** de la curva $\ell$ en dos puntos. Hay otras dos maneras de medir cuán lejos está $\theta_0$ del máximo, usando solo un punto.

**Definición 8.7** (estadísticos de Wald y del score). Con $I_n(\theta)=nI(\theta)$ la información de la muestra,

$$
W=(\hat\theta-\theta_0)^2\,I_n(\hat\theta),\qquad S=\frac{U(\theta_0)^2}{I_n(\theta_0)},
$$

donde $U(\theta)=\ell'(\theta)$ es el *score*. La **prueba de Wald** (*Wald test*) mide la distancia **horizontal** entre $\hat\theta$ y $\theta_0$ en errores estándar estimados en $\hat\theta$; la **prueba del score** (*score test*), también llamada de los multiplicadores de Lagrange, mide la **pendiente** de $\ell$ en $\theta_0$, estandarizada.

Abraham Wald propuso la suya en 1943 y C. R. Rao la del *score* en 1948. Cada una tiene su ventaja: la de Wald solo necesita el ajuste libre, que es el que da cualquier programa; la del *score* solo necesita el ajuste bajo $H_0$, que suele ser más fácil (es la que usan muchas pruebas de diagnóstico de los modelos lineales generalizados en statsmodels); la de razón de verosimilitudes necesita los dos, pero no cambia si se reparametriza el modelo, y la de Wald sí.

**Proposición 8.8** (las tres coinciden asintóticamente). Con las condiciones del [Teorema 8.5](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#inf08-wilks), bajo $H_0$, $W-(-2\log\Lambda_n)\xrightarrow{P}0$ y $S-(-2\log\Lambda_n)\xrightarrow{P}0$; en particular, $W$ y $S$ también convergen en distribución a $\chi^2_1$.

**Demostración · [Proposición 8.8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#inf08-equivalencia).** Por [(8.4)](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#eq:inf08-wilks), $-2\log\Lambda_n=A_nB_n$ con $A_n\xrightarrow{P}1$. Por otro lado, $W=\frac{I(\hat\theta)}{I(\theta_0)}B_n$, y como $I$ es continua y $\hat\theta\xrightarrow{P}\theta_0$, el cociente tiende a 1 en probabilidad. Para el *score*, Taylor de $\ell'$ alrededor de $\hat\theta$ da $U(\theta_0)=\ell''(\bar\theta_n)(\theta_0-\hat\theta)$ con $\bar\theta_n$ intermedio, así que $S=\frac{\ell''(\bar\theta_n)^2}{n^2I(\theta_0)^2}B_n=A_n'^{\,2}B_n$, donde $A_n'=-\ell''(\bar\theta_n)/(nI(\theta_0))\xrightarrow{P}1$ por el mismo argumento que $A_n$. En los tres casos el estadístico es $B_n$ por un factor que tiende a 1. Como $B_n$ converge en distribución, está acotado en probabilidad, y la diferencia entre dos de ellos, $B_n$ por la diferencia de los factores, tiende a 0 en probabilidad. $\blacksquare$

∎

**Ejemplo 8.9** (las tres pruebas sobre la vida media). Con la exponencial de media $\theta$, $I(\theta)=1/\theta^2$ y $U(\theta)=n(\bar x-\theta)/\theta^2$. Para $\theta_0=1200$:

$$
W=\frac{n(\bar x-\theta_0)^2}{\bar x^2}=0{,}0259,\qquad S=\frac{n(\bar x-\theta_0)^2}{\theta_0^2}=0{,}0273,\qquad -2\log\Lambda=0{,}0268,
$$

con valores p $0{,}872$, $0{,}869$ y $0{,}870$ en la $\chi^2_1$. Las tres casi coinciden porque $\bar x$ está cerca de $\theta_0$. La prueba exacta con la $\chi^2_{80}$, duplicando la cola menor, da $0{,}829$: la diferencia no es de aproximación, sino de cómo se reparte $\alpha$ entre las dos colas.

*Diagrama: **Lo que mide cada prueba sobre la misma curva.** La log-verosimilitud $\ell(\theta)$, cóncava, con el máximo en $\hat\theta$ y una recta vertical en $\theta_0$. Tres marcas de colores: en azul, la distancia horizontal $\hat\theta-\theta_0$ sobre el eje (Wald); en verde, la recta tangente en $\theta_0$ con su pendiente $U(\theta_0)$ (*score*); en rojo, el salto vertical $\ell(\hat\theta)-\ell(\theta_0)$ (razón de verosimilitudes). Si la curva fuera una parábola exacta, los tres darían el mismo número; la diferencia entre ellos mide cuánto se aleja $\ell$ de la parábola.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-3))

> **Laboratorio interactivo: Wald, score y razón de verosimilitudes en un dibujo: sobre la curva de log-verosimilitud mira la distancia horizontal, la pendiente y la altura que usa cada prueba, y cómo se igualan al crecer n**
>
> Mueve $n$ y la distancia entre $\theta_0$ y el EMV, medida en errores estándar. La gráfica dibuja $\ell(\theta)-\ell(\hat\theta)$ de una muestra exponencial con media $1231{,}35$ y $n$ datos, la parábola de la aproximación cuadrática y las tres marcas: la distancia horizontal, la tangente en $\theta_0$ y la caída de altura. La lectura da $W$, $S$ y $-2\log\Lambda$ con sus valores p. Con la distancia fija en dos errores estándar, sube $n$ y mira cómo los tres se juntan en 4.
>
> El eje vertical es ℓ(θ) menos su máximo, que se alcanza en el EMV. Con la distancia fija en errores estándar, subir n hace que la curva se parezca cada vez más a su parábola, y las tres pruebas se juntan.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-lab-3

## Media y varianza de una normal: las pruebas t y χ²

La [Proposición 8.4](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#inf08-rv-t) dice que para la media con varianza desconocida la prueba de razón de verosimilitudes es la $t$, y el teorema de Fisher del [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) da su distribución exacta: $T=(\bar X-\mu_0)/(S/\sqrt n)\sim t_{n-1}$ bajo $H_0$. No hace falta Wilks. La prueba unilateral es además UMP entre las insesgadas, y la bilateral es dual del intervalo $t$ ([cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html)).

**Ejemplo 8.10** (la prueba t de la autonomía). Con $\bar x=11{,}645$, $s=0{,}7068$ y $n=20$, $t=(11{,}645-12)/(0{,}7068/\sqrt{20})=-2{,}246$ con 19 grados de libertad. El valor crítico bilateral al 5 % es $t_{19;0{,}025}=2{,}093$: se rechaza, con valor p $0{,}0368$. Si la fábrica sospechara de antemano una caída, la prueba unilateral daría la mitad, $0{,}0184$; decidir la dirección después de mirar los datos no vale.

Para la varianza, la razón generalizada de $H_0:\sigma^2=\sigma_0^2$ con $\mu$ desconocida es, con $V=(n-1)S^2/\sigma_0^2$,

$$
\Lambda=\Bigl(\frac{V}{n}\Bigr)^{n/2}\exp\Bigl(\frac{n-V}{2}\Bigr),
$$

que crece hasta $V=n$ y después decrece: la prueba rechaza si $V$ es chico o grande. Por el teorema de Fisher, $V\sim\chi^2_{n-1}$ bajo $H_0$, y en la práctica se toman colas iguales.

**Ejemplo 8.11** (¿bajó la dispersión?). Con $s=0{,}7068$ y $\sigma_0=0{,}9$, $V=19\cdot0{,}4996/0{,}81=11{,}72$. Las colas del 2,5 % de la $\chi^2_{19}$ son $8{,}907$ y $32{,}852$: no se rechaza, con valor p bilateral $0{,}205$. La desviación observada parece menor que la nominal, pero con 20 baterías no alcanza para afirmarlo.

La prueba $t$ es **robusta** (*robust*): por el **teorema central del límite** (*central limit theorem*, TCL), su nivel se mantiene cerca del nominal con datos no normales si $n$ no es muy chico. La de la varianza no: su nivel depende de la curtosis de la población y puede estar muy lejos del nominal aun con muchos datos.

## Dos poblaciones normales: diferencia de medias (con y sin varianzas iguales) y razón de varianzas con la F

Con dos muestras independientes, $X_{1j}\sim N(\mu_1,\sigma_1^2)$ para $j\le n_1$ y $X_{2j}\sim N(\mu_2,\sigma_2^2)$ para $j\le n_2$, la pregunta es $H_0:\mu_1=\mu_2$.

**Varianzas iguales.** Si $\sigma_1=\sigma_2=\sigma$, la razón generalizada es, con la misma cuenta que en la [Proposición 8.4](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#inf08-rv-t), una función decreciente de $|T|$ con

$$
T=\frac{\bar X_1-\bar X_2}{S_p\sqrt{1/n_1+1/n_2}},\qquad S_p^2=\frac{(n_1-1)S_1^2+(n_2-1)S_2^2}{n_1+n_2-2},
$$

y bajo $H_0$, $T\sim t_{n_1+n_2-2}$ exactamente: el numerador es normal, $(n_1+n_2-2)S_p^2/\sigma^2$ es una suma de dos χ² independientes y los dos son independientes por el teorema de Fisher aplicado a cada muestra. Es la prueba de Student.

**Varianzas distintas.** Si $\sigma_1\ne\sigma_2$, el problema de comparar las medias, llamado de **Behrens-Fisher**, no tiene una prueba exacta sencilla. La solución práctica es la de Bernard Welch (1947): usar

$$
T_W=\frac{\bar X_1-\bar X_2}{\sqrt{S_1^2/n_1+S_2^2/n_2}},\qquad \nu=\frac{\bigl(S_1^2/n_1+S_2^2/n_2\bigr)^2}{\dfrac{(S_1^2/n_1)^2}{n_1-1}+\dfrac{(S_2^2/n_2)^2}{n_2-1}},
$$

y compararlo con la $t_\nu$. Los grados de libertad $\nu$, de Welch y de Satterthwaite (1946), salen de pedir que $\nu\cdot(S_1^2/n_1+S_2^2/n_2)/(\sigma_1^2/n_1+\sigma_2^2/n_2)$ tenga la misma media y varianza que una $\chi^2_\nu$. La prueba de Welch es la que R usa por omisión en `t.test`.

**Razón de varianzas.** Para $H_0:\sigma_1^2=\sigma_2^2$, la razón generalizada lleva a $F=S_1^2/S_2^2$, que bajo $H_0$ tiene distribución $F_{n_1-1,\,n_2-1}$ por ser un cociente de χ² independientes divididas por sus grados de libertad ([Probabilidad cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html)). Igual que la de una varianza, es muy sensible a la falta de normalidad.

**Ejemplo 8.12** (mañana contra noche). Las 12 baterías de la mañana tienen media $1533{,}17$ h y $s_1=1682{,}6$; las 10 de la noche, media $450{,}5$ y $s_2=456{,}7$. La diferencia es $1082{,}67$ h. La razón de varianzas es $F=13{,}57$ con $(11,9)$ grados de libertad, valor p $0{,}0005$: las varianzas son muy distintas. La prueba de Welch da $T_W=2{,}137$ con $\nu=12{,}9$ y valor p $0{,}0524$; la de Student, $T=1{,}968$ con 20 grados de libertad y $0{,}0631$. Ninguna rechaza al 5 %, aunque Welch queda en el borde. Hay que leerlas con cuidado: estas duraciones son de vida acelerada, cercanas a la exponencial y no a la normal, y el [cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html) (Mann-Whitney, $p=0{,}0806$) y el [cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html) (permutaciones, $p=0{,}0472$) las analizan sin suponer normalidad.

*Diagrama: **Los dos turnos en una recta.** Dos filas de puntos sobre un eje de horas de 0 a 5500: arriba, las 12 baterías de la mañana, muy dispersas, de 153 a 5405; abajo, las 10 de la noche, apretadas entre 7 y 1191. Un triángulo marca cada media, 1533 y 450,5, y una barra horizontal, la media más y menos un error estándar. A la derecha, los dos resultados: Student $p=0{,}063$ y Welch $p=0{,}052$, con la razón de varianzas $F=13{,}6$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-6))

Para datos **pareados** (la misma batería medida antes y después de un cambio de firmware), las dos muestras no son independientes y se usa la prueba $t$ de una muestra sobre las diferencias.

*Diagrama: **¿Qué prueba para comparar medias?** Un árbol de decisión. ¿Una muestra contra un valor nominal? Prueba $t$ de una muestra. ¿Dos muestras? ¿Son pareadas (la misma unidad dos veces)? Prueba $t$ sobre las diferencias. ¿Independientes? ¿Los datos son aproximadamente normales, o $n$ es grande? Si no, Mann-Whitney ([cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html)) o permutaciones ([cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html)). Si sí: ¿hay razón de diseño para suponer varianzas iguales? Student; si no, Welch, que pierde poco cuando son iguales. ¿Tres grupos o más? El análisis de la varianza de un factor o, sin normalidad, Kruskal-Wallis.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-4))

> **Laboratorio interactivo: La prueba t de dos muestras: mueve la diferencia de medias, las varianzas y los tamaños y mira el valor p y la potencia**
>
> Mueve la diferencia verdadera de las medias de autonomía, las dos desviaciones y los dos tamaños. Con semilla 2026 se simulan 4000 experimentos y se dibuja el histograma de $T_W$ con la densidad $t$ bajo $H_0$ y los valores críticos. La lectura da el valor p del primer experimento, la potencia simulada de Welch y de Student y la aproximación normal de la potencia. Con diferencia cero, mira cuál de las dos respeta el 5 % cuando el grupo chico tiene la varianza grande.
>
> Cada experimento simula la autonomía de n₁ baterías de un proveedor y n₂ de otro. La parte del histograma fuera de las líneas verticales es la potencia (o, con diferencia 0, el error de tipo I).
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-lab-2

### Práctica (en la terminal): Student contra Welch con varianzas distintas

Vas a simular 5000 comparaciones de autonomía entre un proveedor nuevo (8 baterías, $\sigma=1{,}8$) y el de siempre (32 baterías, $\sigma=0{,}9$), con la misma media, y a contar cuántas veces cada prueba rechaza una $H_0$ verdadera. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `welch_contra_student.py` dentro de `inferencia`.

```
"""Student contra Welch con varianzas distintas y tamaños desiguales: tasa de rechazo de H0 verdadera.

Uso: python welch_contra_student.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

rng = np.random.default_rng(2026)
repeticiones = 5_000
# Autonomía (horas) de dos proveedores con la MISMA media: H0 es cierta.
n_nuevo, sigma_nuevo = 8, 1.8                  # proveedor nuevo: pocas baterías y mucha dispersión
n_viejo, sigma_viejo = 32, 0.9                 # proveedor de siempre: muchas baterías, sigma nominal

p_student = np.empty(repeticiones)
p_welch = np.empty(repeticiones)
for r in range(repeticiones):
    nuevo = rng.normal(12, sigma_nuevo, n_nuevo)
    viejo = rng.normal(12, sigma_viejo, n_viejo)
    p_student[r] = stats.ttest_ind(nuevo, viejo, equal_var=True).pvalue
    p_welch[r] = stats.ttest_ind(nuevo, viejo, equal_var=False).pvalue

print("Rechazos de H0 verdadera (nivel nominal 0,05):")
print(f"  Student (equal_var=True):  {np.mean(p_student < 0.05):.4f}")
print(f"  Welch   (equal_var=False): {np.mean(p_welch < 0.05):.4f}")
print("Con nivel nominal 0,01:")
print(f"  Student: {np.mean(p_student < 0.01):.4f}   Welch: {np.mean(p_welch < 0.01):.4f}")

fig, ejes = plt.subplots(1, 2, figsize=(10, 3.8), sharey=True)
for eje, p, nombre in zip(ejes, [p_student, p_welch], ["Student", "Welch"]):
    eje.hist(p, bins=20, range=(0, 1), density=True, alpha=0.7)
    eje.axhline(1, color="k", lw=1, ls="--")
    eje.set_title(f"{nombre}: rechaza {np.mean(p < 0.05):.1%} con nivel 5 %")
    eje.set_xlabel("valor p bajo H0")
plt.tight_layout()
plt.savefig("welch_contra_student.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python welch_contra_student.py
```

3. Mira la salida y la figura `welch_contra_student.png`. Prueba después a darle la varianza grande al grupo grande (`sigma_nuevo = 0.9`, `sigma_viejo = 1.8`).

**Qué observar:** con nivel nominal $0{,}05$, la prueba de Student rechaza la $H_0$ verdadera en el $19{,}2\,\%$ de las simulaciones ($0{,}1922$) y la de Welch en el $5{,}8\,\%$ ($0{,}0578$); con nivel $0{,}01$, $0{,}0886$ contra $0{,}0132$. El histograma de los valores p de Welch es casi plano, como debe ser bajo $H_0$; el de Student se amontona cerca de cero. La varianza combinada $S_p^2$ está dominada por el grupo grande, de varianza chica, y subestima el error de la media del grupo chico. Al invertir las varianzas, Student se vuelve conservadora.

## Proporciones y Poisson: pruebas exactas y aproximadas

Con $X\sim\text{Bin}(n,p)$ y $H_0:p=p_0$, la prueba exacta usa la binomial misma: es la UMP unilateral de Karlin-Rubin del [cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html). Las tres aproximaciones de este capítulo dan pruebas sencillas, con $\hat p=X/n$:

$$
z_S=\frac{\hat p-p_0}{\sqrt{p_0(1-p_0)/n}},\qquad z_W=\frac{\hat p-p_0}{\sqrt{\hat p(1-\hat p)/n}},\qquad -2\log\Lambda=2\Bigl(X\log\frac{\hat p}{p_0}+(n-X)\log\frac{1-\hat p}{1-p_0}\Bigr).
$$

$z_S^2$ es el estadístico del *score* y $z_W^2$ el de Wald. Por la dualidad del [cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html), invertir la prueba del *score* da el intervalo de Wilson y la de Wald, el intervalo de Wald ([cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)): la mala cobertura del intervalo de Wald con $p$ chico es el mal nivel de la prueba de Wald.

**Ejemplo 8.13** (las defectuosas, de cuatro maneras). Con 7 defectuosas en 200 y $H_0:p=0{,}03$ contra $p>0{,}03$: la prueba binomial exacta da valor p $P(X\ge7)=0{,}394$; la del *score*, $z_S=0{,}415$ y $0{,}339$; con la corrección por continuidad, $z=(6{,}5-6)/\sqrt{5{,}82}=0{,}207$ y $0{,}418$; la de Wald, $z_W=0{,}385$ y $0{,}350$, y la de razón de verosimilitudes, $-2\log\Lambda=0{,}163$, cuya raíz con signo da $0{,}343$. Todas coinciden en que el lote no es peor que lo nominal. Con conteos esperados chicos, la exacta es la que vale.

*Diagrama: **La prueba exacta y la normal para las defectuosas.** Barras de la masa de $\text{Bin}(200;0{,}03)$ de 0 a 16, con las de 7 en adelante sombreadas: su suma, $0{,}394$, es el valor p exacto. Encima, la densidad normal de media 6 y varianza $5{,}82$, con la cola desde $6{,}5$ sombreada ($0{,}418$, con corrección) y la cola desde 7 ($0{,}339$, sin corrección). La binomial es asimétrica a la derecha y la campana le queda corrida.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-7))

Para comparar dos proporciones, $H_0:p_1=p_2$, el *score* usa la proporción combinada $\hat p$: $z=(\hat p_1-\hat p_2)/\sqrt{\hat p(1-\hat p)(1/n_1+1/n_2)}$, y $z^2$ coincide con la χ² de Pearson de la tabla $2\times2$ sin corrección del [cap. 9](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html). Con 3 defectuosas en 20 celdas del proveedor nuevo y 1 en 20 del viejo, $z=1{,}054$ y $p=0{,}292$; pero los conteos esperados son de 2, y la prueba exacta de Fisher del [cap. 9](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html) da $0{,}605$.

Con conteos de Poisson pasa lo mismo. El total de 60 días es $Y\sim\text{Poi}(60\lambda)$, y para $H_0:\lambda=2{,}5$ se espera $\mu_0=150$.

**Ejemplo 8.14** (¿cambió la tasa de fallas?). Se observaron $Y=127$ fallas. La prueba exacta bilateral, duplicando la cola menor, da $2P(Y\le127)=0{,}0612$; la del *score*, $z=(127-150)/\sqrt{150}=-1{,}878$ y $p=0{,}0604$; la de razón de verosimilitudes, $-2\log\Lambda=2\bigl(127\log\frac{127}{150}-(127-150)\bigr)=3{,}722$ y $p=0{,}0537$. Las tres quedan cerca del 5 % sin cruzarlo. El [cap. 9](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html) mira la otra pregunta, si los conteos diarios siguen una Poisson.

## Tres o más medias: el análisis de la varianza de un factor como prueba F

Con $k$ grupos, $X_{ij}\sim N(\mu_i,\sigma^2)$ independientes para $i=1,\dots,k$ y $j=1,\dots,n_i$, con $N=\sum n_i$, la pregunta es $H_0:\mu_1=\dots=\mu_k$. Aquí se trata como una prueba de hipótesis; el modelo, con sus contrastes, comparaciones múltiples y diagnóstico, es de [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html). Con las medias de grupo $\bar X_i$ y la media general $\bar X$, se definen

$$
SC_E=\sum_{i=1}^kn_i(\bar X_i-\bar X)^2,\qquad SC_D=\sum_{i=1}^k\sum_{j=1}^{n_i}(X_{ij}-\bar X_i)^2,\qquad SC_T=\sum_{i,j}(X_{ij}-\bar X)^2,
$$

las sumas de cuadrados **entre** grupos, **dentro** de los grupos y **total**.

**Proposición 8.15** (la razón generalizada del análisis de la varianza). $SC_T=SC_E+SC_D$, y la razón generalizada de $H_0:\mu_1=\dots=\mu_k$ es

$$
\Lambda=\Bigl(\frac{SC_D}{SC_T}\Bigr)^{N/2}=\Bigl(1+\frac{k-1}{N-k}F\Bigr)^{-N/2},\qquad F=\frac{SC_E/(k-1)}{SC_D/(N-k)}.\tag{8.5}
$$

Si $H_0$ es cierta, $F\sim F_{k-1,\,N-k}$.

La idea: la descomposición es Pitágoras; los EMV de la varianza con y sin la restricción son $SC_T/N$ y $SC_D/N$, y la distribución sale del teorema de Fisher aplicado a cada grupo y de una proyección.

**Demostración · [Proposición 8.15](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#inf08-anova).** **Descomposición.** $X_{ij}-\bar X=(X_{ij}-\bar X_i)+(\bar X_i-\bar X)$. Al elevar al cuadrado y sumar, el término cruzado es $2\sum_i(\bar X_i-\bar X)\sum_j(X_{ij}-\bar X_i)=0$, porque cada suma interior vale cero.

**La razón.** Sin restricción, los EMV son $\hat\mu_i=\bar x_i$ y $\hat\sigma^2=SC_D/N$; bajo $H_0$, $\hat\mu=\bar x$ y $\hat\sigma_0^2=SC_T/N$. Como en la [Proposición 8.4](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#inf08-rv-t), $\Lambda=(\hat\sigma^2/\hat\sigma_0^2)^{N/2}=(SC_D/SC_T)^{N/2}$, y $SC_T/SC_D=1+SC_E/SC_D=1+\frac{k-1}{N-k}F$. La prueba rechaza si $F$ es grande.

**Distribución.** Por el teorema de Fisher en cada grupo, $SC_{D,i}/\sigma^2=(n_i-1)S_i^2/\sigma^2\sim\chi^2_{n_i-1}$ es independiente de $\bar X_i$; como los grupos son independientes, $SC_D/\sigma^2\sim\chi^2_{N-k}$ y es independiente del vector $(\bar X_1,\dots,\bar X_k)$, del que depende $SC_E$. Bajo $H_0$ con media común $\mu$, sea $Z_i=\sqrt{n_i}(\bar X_i-\mu)/\sigma$; los $Z_i$ son $N(0,1)$ independientes. Con el vector unitario $u=(\sqrt{n_1},\dots,\sqrt{n_k})/\sqrt N$ se tiene $\sqrt{n_i}(\bar X-\mu)/\sigma=\sqrt{n_i}\,(u^\top Z)/\sqrt N=u_i\,(u^\top Z)$, así que

$$
\frac{SC_E}{\sigma^2}=\sum_i\bigl(Z_i-u_i\,u^\top Z\bigr)^2=\bigl\|(I-uu^\top)Z\bigr\|^2 .
$$

La matriz $I-uu^\top$ es la proyección ortogonal sobre el complemento de $u$, simétrica, idempotente y de rango $k-1$, y la forma cuadrática de un vector normal estándar con una proyección de rango $k-1$ es $\chi^2_{k-1}$ ([Probabilidad cap. 16](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html)). El cociente de dos χ² independientes divididas por sus grados de libertad es $F_{k-1,N-k}$. $\blacksquare$

∎

**Ejemplo 8.16** (tres proveedores de celdas). Las medias de autonomía de los proveedores A, B y C, con 8 baterías cada uno, son $12{,}29$, $12{,}76$ y $11{,}69$ h; la general, $12{,}25$. Las sumas de cuadrados son $SC_E=4{,}643$ con 2 grados de libertad y $SC_D=31{,}656$ con 21, y $SC_T=36{,}300$. Entonces $F=(4{,}643/2)/(31{,}656/21)=2{,}322/1{,}507=1{,}540$; el valor crítico al 5 % es $F_{2,21;0{,}05}=3{,}467$ y el valor p, $0{,}238$. Las diferencias entre proveedores son del tamaño de las que produce el azar entre baterías del mismo proveedor. La prueba de Kruskal-Wallis del [cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html), sin suponer normalidad, da $0{,}367$.

*Diagrama: **Entre y dentro.** Tres columnas de puntos, una por proveedor (A, B y C), con las 8 autonomías de cada uno sobre un eje vertical de 9,5 a 15 horas. Un trazo horizontal corto en cada columna marca la media del grupo, y una línea horizontal larga y punteada, la media general $12{,}25$. Flechitas verticales de cada punto a la media de su grupo (lo que suma $SC_D=31{,}66$) y de cada media de grupo a la general (lo que suma $SC_E=4{,}64$, pesado por 8). Las flechitas dentro son mucho más largas que las de entre.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-8))

*Diagrama: **El valor p de los proveedores.** La densidad $F_{2,21}$ entre 0 y 6, decreciente desde el cero. Una línea vertical en el valor observado $F=1{,}540$ y su cola derecha sombreada, de área $0{,}238$. Otra línea en el valor crítico $3{,}467$, con su cola de área $0{,}05$ rayada. El valor observado queda lejos de la región de rechazo.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-diagrama-9))

> **Laboratorio interactivo: La F de un factor paso a paso: escribe las duraciones de tres proveedores y mira las sumas de cuadrados entre y dentro, los grados de libertad y la F**
>
> Los tres campos traen las autonomías de los proveedores de la fábrica; cámbialas, borra o agrega valores (separados por espacios). La gráfica muestra los puntos de cada grupo con su media y la media general, y la densidad $F$ con el valor observado. La tabla del análisis de la varianza se arma paso a paso: medias, sumas de cuadrados, grados de libertad, cuadrados medios, $F$ y valor p. Prueba sumar 1 hora a todo el proveedor B y mira cuánto tiene que separarse para que se rechace.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#08-lab-5

| Prueba | Estadístico | Bajo $H_0$ | De dónde sale |
|---|---|---|---|
| Media, $\sigma$ desconocida | $T=(\bar X-\mu_0)\sqrt n/S$ | $t_{n-1}$ exacta | razón generalizada y Fisher |
| Varianza | $(n-1)S^2/\sigma_0^2$ | $\chi^2_{n-1}$ exacta | razón generalizada y Fisher |
| Dos medias, varianzas iguales | $T$ con $S_p$ | $t_{n_1+n_2-2}$ exacta | razón generalizada |
| Dos medias, varianzas distintas | $T_W$ | $t_\nu$ aproximada | Welch y Satterthwaite |
| Dos varianzas | $S_1^2/S_2^2$ | $F_{n_1-1,n_2-1}$ exacta | razón generalizada |
| Proporción | $X$ o $z_S$ | binomial exacta o $N(0,1)$ | Karlin-Rubin o *score* |
| Tasa de Poisson | $Y$ o $z$ | Poisson exacta o $N(0,1)$ | Karlin-Rubin o *score* |
| $k$ medias | $F$ de [(8.5)](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#eq:inf08-f) | $F_{k-1,N-k}$ exacta | razón generalizada y proyección |
| Cualquiera, $n$ grande | $-2\log\Lambda$ | $\chi^2_r$ aproximada | Wilks |

> **En la práctica.** **Las pruebas clásicas en el software.** En SciPy, `ttest_1samp`, `ttest_ind` (con `equal_var=False` para Welch), `ttest_rel` para pareadas, `f_oneway` para el análisis de la varianza, `binomtest` y `poisson_means_test`; en statsmodels, `proportions_ztest`, `anova_lm` y los modelos lineales generalizados, que informan pruebas de Wald para cada coeficiente y permiten comparar modelos anidados con la razón de verosimilitudes. En R, `t.test` (Welch por omisión), `var.test`, `prop.test`, `binom.test`, `poisson.test`, `aov` y `oneway.test`, y `anova(m0, m1, test = "LRT")`. Las plataformas de pruebas A/B, en su modo frecuentista, comparan proporciones con la prueba z del *score* y medias de métricas con pruebas z o t con varianzas distintas. En los ensayos de vida acelerada, la razón de verosimilitudes compara modelos de confiabilidad anidados, como la exponencial contra la Weibull, con datos censurados.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Con las fallas de la línea (127 en 60 días), calcula $-2\log\Lambda$ para $H_0:\lambda=2{,}5$ y su valor p aproximado.

**Pista.** El EMV de la media total es $Y=127$ y bajo $H_0$ es $\mu_0=150$. La log-verosimilitud de la Poisson es $Y\log\mu-\mu$ más una constante.

**Solución.** $-2\log\Lambda=2\bigl(127\log(127/150)-(127-150)\bigr)=2(-21{,}139+23)=3{,}722$, y $P(\chi^2_1>3{,}722)=0{,}0537$: no se rechaza al 5 %.

**Ejercicio 8.2** ★☆☆. Con los resúmenes de los dos turnos ($n_1=12$, $s_1=1682{,}6$; $n_2=10$, $s_2=456{,}7$), calcula los grados de libertad de Welch.

**Pista.** $s_1^2/n_1=235\,921$ y $s_2^2/n_2=20\,861$.

**Solución.** $\nu=(235\,921+20\,861)^2\big/\bigl(235\,921^2/11+20\,861^2/9\bigr)=6{,}594\cdot10^{10}/(5{,}060\cdot10^{9}+4{,}84\cdot10^{7})=12{,}9$.

**Ejercicio 8.3** ★★☆. Con $X_i\sim N(\mu,\sigma^2)$ y $\sigma$ **conocida**, demuestra que $-2\log\Lambda$ para $H_0:\mu=\mu_0$ es exactamente $z^2=n(\bar x-\mu_0)^2/\sigma^2$, de modo que Wilks vale sin aproximación.

**Pista.** $\sum(x_i-\mu_0)^2-\sum(x_i-\bar x)^2=n(\bar x-\mu_0)^2$.

**Solución.** $\ell(\mu)=-\frac1{2\sigma^2}\sum(x_i-\mu)^2+c$, $\hat\mu=\bar x$, y $2(\ell(\bar x)-\ell(\mu_0))=\frac1{\sigma^2}\bigl(\sum(x_i-\mu_0)^2-\sum(x_i-\bar x)^2\bigr)=n(\bar x-\mu_0)^2/\sigma^2=z^2$. Como $z\sim N(0,1)$ bajo $H_0$, $z^2\sim\chi^2_1$ exactamente.

**Ejercicio 8.4** ★★☆. Reparametriza la vida por la tasa $\lambda=1/\theta$ y calcula el estadístico de Wald para $H_0:\lambda=1/1200$ con las 40 baterías. Compara con el de Wald en la media y con $-2\log\Lambda$, y explica cuál no cambia y por qué.

**Pista.** $\hat\lambda=1/\bar x$ y la información de la tasa es $1/\lambda^2$ por observación.

**Solución.** $W_\lambda=n(\hat\lambda-\lambda_0)^2/\hat\lambda^2=n(1-\bar x/1200)^2=40\cdot0{,}026125^2=0{,}0273$, distinto de $W_\theta=0{,}0259$ (y, por casualidad, igual al *score* en la media). $-2\log\Lambda=0{,}0268$ no cambia: las verosimilitudes máximas, libre y restringida, son las mismas en cualquier parametrización, por la invarianza del EMV.

**Ejercicio 8.5** ★★☆. Demuestra directamente el teorema de Wilks para la exponencial a partir de [(8.2)](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html#eq:inf08-exp), sin usar el teorema general.

**Pista.** Con $r=\bar X/\theta_0$, $\sqrt n(r-1)\xrightarrow{d}N(0,1)$ por el teorema central del límite, y $r-1-\log r=\tfrac12(r-1)^2+O\bigl(|r-1|^3\bigr)$.

**Solución.** $2n(r-1-\log r)=n(r-1)^2\bigl(1+R(r)\bigr)$ con $|R(r)|\le C|r-1|$ cerca de $r=1$. Como $n(r-1)^2\xrightarrow{d}\chi^2_1$ (TCL y continuidad de $u^2$) y $r\xrightarrow{P}1$ (ley de los grandes números), $R(r)\xrightarrow{P}0$ y, por Slutsky, $-2\log\Lambda\xrightarrow{d}\chi^2_1$.

**Ejercicio 8.6** ★★☆. Con los datos de los proveedores, verifica la descomposición $SC_T=SC_E+SC_D$ y calcula la fracción de la variación total que explican los proveedores.

**Pista.** La fracción es $SC_E/SC_T$, que en Modelos lineales se llama $R^2$ o $\eta^2$.

**Solución.** $4{,}643+31{,}656=36{,}300$. La fracción es $4{,}643/36{,}300=0{,}128$: los proveedores explican el 12,8 % de la variación de la autonomía, y con 24 baterías eso no alcanza para descartar el azar.

**Ejercicio 8.7** ★★★. Demuestra que invertir la prueba del *score* bilateral de nivel $\alpha$ para una proporción da el intervalo de Wilson, y comprueba con 7 defectuosas en 200 que da $(0{,}0171;\,0{,}0705)$.

**Pista.** El conjunto de $p_0$ no rechazados es $\{p_0:(\hat p-p_0)^2\le z^2p_0(1-p_0)/n\}$, con $z=z_{\alpha/2}$: una desigualdad cuadrática en $p_0$.

**Solución.** La desigualdad es $(1+z^2/n)p_0^2-(2\hat p+z^2/n)p_0+\hat p^2\le0$, cuyo conjunto solución es el intervalo entre las raíces $\dfrac{\hat p+\frac{z^2}{2n}\pm z\sqrt{\frac{\hat p(1-\hat p)}n+\frac{z^2}{4n^2}}}{1+z^2/n}$, que es el de Wilson. Con $\hat p=0{,}035$, $n=200$ y $z=1{,}96$ sale $(0{,}0171;\,0{,}0705)$.

**Ejercicio 8.8** ★★★. En el modelo de la frontera, $X_i\sim N(0,1+\tau^2)$ con $\tau^2\ge0$, demuestra que $P(-2\log\Lambda_n=0)\to\tfrac12$ bajo $H_0:\tau^2=0$.

**Pista.** $-2\log\Lambda_n=0$ exactamente cuando $v=\frac1n\sum X_i^2\le1$. Aplica el teorema central del límite a $X_i^2$, que bajo $H_0$ tiene media 1 y varianza 2.

**Solución.** $P(-2\log\Lambda_n=0)=P(v\le1)=P\bigl(\sqrt n(v-1)/\sqrt2\le0\bigr)\to\Phi(0)=\tfrac12$. En la otra mitad, $v>1$ y el estadístico se comporta como el de una nula interior, $\approx n(v-1)^2/2\to\chi^2_1$: el límite es $\tfrac12\chi^2_0+\tfrac12\chi^2_1$.

## Con la IA

### Prompt para la IA: ¿Cuántos grados de libertad?

```
Dame seis comparaciones de modelos anidados (una media, dos medias con varianza común, una tabla de contingencia, una regresión con y sin un término, una mezcla de dos componentes contra una, una varianza de efecto aleatorio igual a cero). Para cada una yo diré la dimensión de $\Theta$ y de $\Theta_0$, los grados de libertad de Wilks y si el teorema se aplica. Corrígeme cuando la nula esté en la frontera o el modelo no sea regular.
```

### Prompt para la IA: Revisa mi demostración del teorema de Wilks

```
Te voy a pasar mi demostración del teorema de Wilks para un parámetro. Revisa dónde uso que el *score* se anula en el EMV, que el resto de Taylor esté controlado con una cota de la tercera derivada, que la convergencia de la curvatura sea en probabilidad y que Slutsky se aplique a un producto con un factor que converge a una constante. Señala el primer paso equivocado sin darme la demostración correcta.
```

## La idea clave

La razón de verosimilitudes generalizada compara el mejor ajuste bajo la hipótesis nula con el mejor ajuste sin restricciones. Para la normal, la cuenta da exactamente las pruebas $t$, χ², F y el análisis de la varianza, con distribuciones exactas gracias al teorema de Fisher. En general, el teorema de Wilks dice que $-2\log\Lambda$ es aproximadamente $\chi^2$ con tantos grados de libertad como restricciones, siempre que la nula esté en el interior y el modelo sea regular; las pruebas de Wald y del *score* miden lo mismo con un solo ajuste y coinciden con ella a la larga. **Comparar el mejor ajuste con y sin la restricción: si la restricción cuesta mucha verosimilitud, se rechaza.**

## Pruébate

### Pruébate

- **¿Por qué $0\le\Lambda\le1$?**
  Respuesta: Porque el numerador es un supremo sobre $\Theta_0$, un subconjunto del conjunto sobre el que se toma el del denominador.
- **¿Cuántos grados de libertad tiene la χ² de Wilks?**
  Respuesta: Los mismos que restricciones impone la nula: la dimensión de $\Theta$ menos la de $\Theta_0$.
- **¿Qué pasa con Wilks si el valor nulo está en la frontera de $\Theta$?**
  Respuesta: El límite deja de ser $\chi^2_r$; con una varianza igual a cero es la mezcla $\tfrac12\chi^2_0+\tfrac12\chi^2_1$.
- **¿Qué ajuste necesita cada prueba: Wald, *score* y razón de verosimilitudes?**
  Respuesta: Wald, solo el libre; *score*, solo el restringido; razón de verosimilitudes, los dos.
- **¿Cuándo conviene Welch en lugar de Student?**
  Respuesta: Casi siempre; sobre todo cuando las varianzas y los tamaños son distintos, porque Student puede rechazar una nula verdadera mucho más que el nivel nominal.
- **¿Qué compara la F del análisis de la varianza?**
  Respuesta: La variación entre las medias de los grupos con la variación dentro de los grupos, cada una dividida por sus grados de libertad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la corrección de Bartlett y cómo mejora la aproximación χ² de $-2\log\Lambda$ con muestras chicas?
   Pista: busca «Bartlett correction likelihood ratio statistic».
2. ¿Por qué la prueba de Levene se prefiere a la F para comparar varianzas con datos no normales?
   Pista: busca «Levene test robustness Brown-Forsythe».
3. ¿Qué son las comparaciones múltiples de Tukey y por qué hacen falta después de rechazar en el análisis de la varianza?
   Pista: busca «Tukey honest significant difference family-wise error».
4. ¿Qué es la prueba de Vuong para comparar modelos no anidados?
   Pista: busca «Vuong test non-nested models».
5. ¿Por qué la prueba de Wald falla en la regresión logística cuando hay separación perfecta (el efecto Hauck-Donner)?
   Pista: busca «Hauck Donner effect Wald test logistic».

## Para saber más

### Para saber más

- [Likelihood-ratio test](https://en.wikipedia.org/wiki/Likelihood-ratio_test) · la razón generalizada y sus propiedades, en inglés
- [Wilks' theorem](https://en.wikipedia.org/wiki/Wilks%27_theorem) · el enunciado, sus condiciones y ejemplos, en inglés
- [Score test](https://en.wikipedia.org/wiki/Score_test) · la prueba de Rao y su relación con Wald y la razón de verosimilitudes, en inglés
- [Welch's t-test](https://en.wikipedia.org/wiki/Welch%27s_t-test) · la prueba de Welch y los grados de libertad de Satterthwaite, en inglés
- [scipy.stats.ttest_ind](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html) · la prueba t de dos muestras, con la opción de Welch, en inglés
- [One-way analysis of variance](https://en.wikipedia.org/wiki/One-way_analysis_of_variance) · el análisis de la varianza de un factor y la prueba F, en inglés

---

# Modelos multinomiales, tablas de contingencia y bondad de ajuste

*Cuando los datos son conteos por categoría (fallas por día agrupadas en clases, baterías clasificadas por turno y tipo de defecto, defectuosas de dos proveedores), el modelo es la multinomial y la pregunta es si lo observado se aleja de lo esperado más de lo que explica el azar. La respuesta clásica es la χ² de Pearson, de 1900: una suma, celda por celda, de diferencias al cuadrado divididas por lo esperado. Este capítulo demuestra por qué esa suma es asintóticamente chi-cuadrado (el teorema central del límite multivariante y una proyección), cuenta los grados de libertad cuando se estiman parámetros, la aplica a la bondad de ajuste, a la independencia y a la homogeneidad, resuelve la tabla 2 × 2 pequeña con la prueba exacta de Fisher y separa la significación de la fuerza de la asociación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) construyó pruebas para parámetros de modelos con nombre: medias, varianzas, proporciones. Aquí los datos son conteos por categoría y el modelo es la **multinomial**, cuya distribución está en [Probabilidad cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html). Se usan el estimador de máxima verosimilitud (EMV, *maximum likelihood estimator*) del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html), el teorema central del límite (TCL, *central limit theorem*) multivariante ([Probabilidades avanzadas cap. 8](https://aaramirez.github.io/mate-probabilidades-avanzadas/08-teorema-central-del-limite.html)), el teorema de la función continua ([cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)) y el resultado de [Probabilidad cap. 16](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html) que dice que una forma cuadrática en una normal estándar es chi-cuadrado cuando su matriz es idempotente.

**Observación 9.1** (La fábrica). Tres conjuntos de datos de la fábrica recorren el capítulo. Las **fallas por día** de la línea en 60 días, con los días agrupados por número de fallas: 8 días sin fallas, 17 con una, 14 con dos, 11 con tres, 4 con cuatro y 6 con cinco o más; la pregunta es si siguen una Poisson. La tabla **turno × tipo de defecto** con 90 baterías defectuosas: ¿depende el tipo de defecto del turno? Y la tabla **2 × 2** de 40 baterías, 20 de un proveedor nuevo con 3 defectuosas y 20 del viejo con 1: ¿es peor el proveedor nuevo?

## El modelo multinomial y su EMV

> **Imagínalo así.** Un clasificador de monedas tiene $k$ ranuras. Cada moneda que entra cae en una sola ranura, con probabilidades fijas que suman uno, sin importar dónde cayeron las demás. Al final del día se cuentan las monedas de cada ranura. Ese vector de conteos es multinomial, y la pregunta de este capítulo es si las ranuras se llenaron como dice el modelo o si hay una ranura que recibió demasiadas.

**Definición 9.2** (modelo multinomial). Se hacen $n$ ensayos independientes; cada uno cae en una de $k$ **celdas** (*cells*) con probabilidades $p=(p_1,\dots,p_k)$, $p_j>0$, $\sum p_j=1$. El vector de conteos $N=(N_1,\dots,N_k)$, con $\sum N_j=n$, sigue la **multinomial** (*multinomial distribution*) $\text{Mult}(n;p)$:

$$
P(N=x)=\frac{n!}{x_1!\cdots x_k!}\,p_1^{x_1}\cdots p_k^{x_k},\qquad x_j\ge0,\ \sum x_j=n.
$$

Con $k=2$ es la binomial. Ejemplo: los 60 días de la fábrica, agrupados en las seis clases $0,1,2,3,4,\ge5$ fallas, dan $N=(8,17,14,11,4,6)\sim\text{Mult}(60;p)$. Contraejemplo: las fallas de 60 horas consecutivas de un mismo turno no forman una multinomial si una avería deja la línea mala varias horas seguidas, porque los ensayos dejan de ser independientes; los conteos siguen sumando 60, pero las celdas vecinas se arrastran.

*Diagrama: **De 60 días a un vector multinomial.** A la izquierda, una cuadrícula de 60 casillas, una por día, con el número de fallas de ese día. En el medio, las seis clases (0, 1, 2, 3, 4 y 5 o más) como ranuras que reciben los días. A la derecha, el vector de conteos $(8,17,14,11,4,6)$, que suma 60, y su modelo $\text{Mult}(60;p)$ con $p_j$ la probabilidad Poisson de cada clase.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-1))

Cada ensayo es un vector indicador $Y_i\in\{e_1,\dots,e_k\}$, con un uno en la celda donde cayó, y $N=Y_1+\cdots+Y_n$, una suma de vectores **independientes e idénticamente distribuidos** (IID, *independent and identically distributed*). De ahí salen los momentos: $E(Y_i)=p$ y, como el producto de dos coordenadas distintas de $Y_i$ es cero, $\operatorname{Cov}(Y_i)=\operatorname{diag}(p)-pp^\top$. Por la independencia,

$$
E(N)=np,\qquad \operatorname{Cov}(N)=n\big(\operatorname{diag}(p)-pp^\top\big)=n\Sigma .\tag{9.1}
$$

La matriz $\Sigma$ es singular: $\Sigma\mathbf 1=p-p(p^\top\mathbf 1)=0$, porque los conteos suman $n$ y no pueden moverse en todas las direcciones.

**Teorema 9.3** (EMV de la multinomial). El estimador de máxima verosimilitud de $p$ es la proporción observada de cada celda: $\hat p_j=N_j/n$.

La idea: en lugar de multiplicadores de Lagrange, la desigualdad $\log u\le u-1$ compara la verosimilitud de cualquier $q$ con la de $\hat p$.

**Demostración · [Teorema 9.3](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-emv).** La log-verosimilitud es $\ell(q)=\sum_jx_j\log q_j$ más una constante. Sea $q$ otro vector de probabilidades con $q_j>0$. Sumando solo sobre las celdas con $x_j>0$, donde $\hat p_j=x_j/n>0$,

$$
\ell(q)-\ell(\hat p)=n\sum_{j:\,x_j>0}\hat p_j\log\frac{q_j}{\hat p_j}\le n\sum_{j:\,x_j>0}\hat p_j\Big(\frac{q_j}{\hat p_j}-1\Big)=n\Big(\sum_{j:\,x_j>0}q_j-1\Big)\le0 .
$$

La igualdad pide $q_j=\hat p_j$ en esas celdas y $\sum_{x_j>0}q_j=1$, es decir, $q=\hat p$. Si alguna $x_j$ es cero, el máximo está en el borde, con $\hat p_j=0$, y el argumento es el mismo. $\blacksquare$

∎

Si el modelo dice que las probabilidades dependen de un parámetro, $p=p(\theta)$, la verosimilitud de los conteos agrupados es $\sum_jN_j\log p_j(\theta)$, y su máximo ya no es $N_j/n$ sino un punto de la curva o superficie $\{p(\theta)\}$. Con las fallas y $p_j(\lambda)$ las probabilidades Poisson de cada clase, ese máximo, calculado numéricamente, es $\lambda=2{,}1124$, muy cerca de la media de los 60 días sin agrupar, $\bar x=2{,}1167$.

## El estadístico χ² de Pearson y su distribución asintótica

Para decidir si $N$ es compatible con unas probabilidades $p^0$ dadas, Karl Pearson propuso en 1900 comparar cada conteo con su valor esperado $E_j=np_j^0$.

**Definición 9.4** (χ² de Pearson). El **estadístico χ² de Pearson** (*Pearson's chi-squared statistic*) para $H_0:p=p^0$ es

$$
X^2=\sum_{j=1}^k\frac{(N_j-np^0_j)^2}{np^0_j}=\sum_{j=1}^k\frac{(O_j-E_j)^2}{E_j},\tag{9.2}
$$

con $O_j$ el conteo observado y $E_j$ el esperado. Cada sumando es el **aporte** (*contribution*) de su celda.

Dividir por $E_j$ no es un capricho: una diferencia de 5 en una celda que espera 6 es grave, y en una que espera 600 es ruido. Bajo $H_0$, $\operatorname{Var}(N_j)=np_j(1-p_j)$, de modo que cada sumando es casi el cuadrado de un conteo estandarizado; el casi, el factor $1-p_j$, es lo que se lleva un grado de libertad.

**Teorema 9.5** (Pearson). Si $N\sim\text{Mult}(n;p^0)$ con todas las $p^0_j>0$, entonces $X^2\xrightarrow{d}\chi^2_{k-1}$ cuando $n\to\infty$.

La idea: el vector de conteos estandarizados es asintóticamente normal con una covarianza que es la proyección sobre un hiperplano de dimensión $k-1$, y la longitud al cuadrado de una normal estándar proyectada es chi-cuadrado con esa dimensión.

**Demostración · [Teorema 9.5](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-pearson-asint).** Por [(9.1)](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#eq:inf09-cov), $N$ es la suma de los $n$ vectores IID $Y_i$, con media $p^0$ y covarianza $\Sigma=\operatorname{diag}(p^0)-p^0p^{0\top}$. El TCL multivariante ([Probabilidades avanzadas cap. 8](https://aaramirez.github.io/mate-probabilidades-avanzadas/08-teorema-central-del-limite.html)) da

$$
Z_n=\frac{N-np^0}{\sqrt n}\xrightarrow{d}Z\sim N_k(0,\Sigma).
$$

Sea $D=\operatorname{diag}\big((p_1^0)^{-1/2},\dots,(p_k^0)^{-1/2}\big)$. Entonces $X^2=\|DZ_n\|^2$, y como $z\mapsto\|Dz\|^2$ es continua, el teorema de la función continua da $X^2\xrightarrow{d}\|DZ\|^2$. El vector $DZ$ es normal con media cero y covarianza

$$
D\Sigma D=I-uu^\top,\qquad u=\big(\sqrt{p^0_1},\dots,\sqrt{p^0_k}\big)^\top .
$$

Como $\|u\|^2=\sum p^0_j=1$, la matriz $A=I-uu^\top$ es simétrica e idempotente: $A^2=I-2uu^\top+u(u^\top u)u^\top=A$. Su rango es su traza, $k-1$. Si $W\sim N_k(0,I)$, el vector $AW$ es normal con media cero y covarianza $AA^\top=A$, la misma que $DZ$; así $\|DZ\|^2$ tiene la ley de $\|AW\|^2=W^\top A^\top AW=W^\top AW$. Por el teorema de las formas cuadráticas idempotentes de [Probabilidad cap. 16](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html), $W^\top AW\sim\chi^2_{k-1}$. $\blacksquare$

∎

*Diagrama: **La demostración de Pearson en cuatro pasos.** Una cadena de cajas: los conteos como suma de $n$ indicadores IID; el TCL multivariante, que da $Z_n\to N_k(0,\Sigma)$ con $\Sigma$ singular; el cambio de escala $D$, que convierte la covarianza en $I-uu^\top$, una proyección de rango $k-1$; y la forma cuadrática idempotente de Probabilidad cap. 16, que da $\chi^2_{k-1}$. Debajo de cada flecha, el teorema que la justifica.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-3))

*Diagrama: **Por qué se pierde un grado.** Los ejes de $\mathbb R^3$ para $k=3$, el vector unitario $u=(\sqrt{p_1},\sqrt{p_2},\sqrt{p_3})$ y el plano perpendicular a $u$. Como $u^\top DZ_n=\sum_j(N_j-np_j)/\sqrt n=0$, el vector estandarizado vive siempre en ese plano: tiene dos direcciones libres y su longitud al cuadrado es $\chi^2_2$, no $\chi^2_3$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-4))

La demostración explica también la regla práctica de William Cochran (1952): la aproximación es buena cuando ningún $E_j$ es menor que 1 y a lo sumo un 20 % es menor que 5. Con esperados pequeños, el TCL todavía no hizo su trabajo en esa celda. Por eso las fallas se agrupan en «5 o más»: las clases 5, 6 y 7 por separado esperan menos de 3 días cada una.

**Observación 9.6** (la razón de verosimilitudes de la multinomial). La razón de verosimilitudes del [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) para $H_0:p=p^0$ compara $\ell(p^0)$ con $\ell(\hat p)$ y da $G^2=-2\log\Lambda=2\sum_jO_j\log(O_j/E_j)$. Un desarrollo de Taylor de $\log(1+x)$ con $x=(O_j-E_j)/E_j$, que bajo $H_0$ es de orden $1/\sqrt n$, muestra que $G^2-X^2\xrightarrow{P}0$: las dos pruebas son la misma a la larga, y el teorema de Wilks da el mismo límite $\chi^2_{k-1}$. Con las fallas, $G^2=2{,}424$ frente a $X^2=2{,}508$.

## Bondad de ajuste: con parámetros conocidos y con parámetros estimados

Una **prueba de bondad de ajuste** (*goodness-of-fit test*) pregunta si los datos vienen de un modelo. Con parámetros conocidos, $H_0:p=p^0$ y se rechaza con nivel $\alpha$ si $X^2>\chi^2_{k-1;\alpha}$, con la convención de cuantiles superiores del [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html).

**Ejemplo 9.7** (las fallas contra la Poisson nominal). La línea se diseñó para $\lambda=2{,}5$ fallas por día. Con $p^0_j$ las probabilidades $\text{Poi}(2{,}5)$ de las clases $0,\dots,4,\ge5$, los esperados en 60 días son $4{,}93$, $12{,}31$, $15{,}39$, $12{,}83$, $8{,}02$ y $6{,}53$. Los aportes son $1{,}92$, $1{,}78$, $0{,}13$, $0{,}26$, $2{,}01$ y $0{,}04$, y $X^2=6{,}145$ con 5 grados: valor p $0{,}292$. Los datos no contradicen la Poisson nominal, aunque las celdas 0 y 1 tienen más días de los esperados y la celda 4, menos: la línea parece fallar algo menos de lo nominal.

Casi nunca se conoce $\lambda$: se estima. Ronald Fisher mostró en 1922 y 1924 que cada parámetro estimado resta un grado de libertad, corrigiendo a Pearson, que usaba $k-1$ en todos los casos.

**Teorema 9.8** (grados de libertad con parámetros estimados). Sea $p=p(\theta)$ con $\theta\in\mathbb R^m$, $m<k-1$, una familia regular (las $p_j$ positivas, con derivadas continuas y la matriz $k\times m$ de derivadas $\partial p_j/\partial\theta_l$ de rango $m$). Si $\hat\theta$ es el EMV con los conteos agrupados, entonces bajo $H_0$

$$
X^2=\sum_j\frac{\big(N_j-np_j(\hat\theta)\big)^2}{np_j(\hat\theta)}\xrightarrow{d}\chi^2_{k-1-m}.
$$

Se enuncia con su idea. Al estimar $\theta$ con los mismos conteos, el vector de esperados se acerca a los datos todo lo que el modelo permite: en la escala de la demostración anterior, el vector estandarizado se proyecta además sobre el plano tangente de dimensión $m$ a la superficie $\{p(\theta)\}$, y lo que queda vive en un subespacio de dimensión $k-1-m$. La prueba completa usa el desarrollo de Taylor de la ecuación de verosimilitud del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) y está en el libro de Cramér (1946).

Hay una trampa fina. Si $\hat\theta$ se calcula con los datos **sin agrupar** (la media de los 60 días, por ejemplo), el límite ya no es exactamente $\chi^2_{k-1-m}$: Herman Chernoff y Erich Lehmann probaron en 1954 que queda entre $\chi^2_{k-1-m}$ y $\chi^2_{k-1}$. Con la Poisson la diferencia es pequeña, y el laboratorio 3 la mide.

**Ejemplo 9.9** (las fallas contra una Poisson ajustada). Con $\hat\lambda=\bar x=2{,}1167$, los esperados son $7{,}23$, $15{,}29$, $16{,}19$, $11{,}42$, $6{,}04$ y $3{,}83$, los aportes $0{,}08$, $0{,}19$, $0{,}30$, $0{,}02$, $0{,}69$ y $1{,}23$, y $X^2=2{,}508$. Hay $6-1-1=4$ grados: valor p $0{,}643$. Usar $k-1=5$ grados daría $0{,}775$, una prueba conservadora que rechaza menos de lo que debe. Con el EMV de los conteos agrupados, $\hat\lambda=2{,}1124$, sale $X^2=2{,}518$ y $p=0{,}641$: aquí la sutileza de Chernoff-Lehmann no cambia nada. Una sola celda espera menos de 5 (la última, 3,83), dentro de la regla de Cochran.

*Diagrama: **Lo observado contra lo esperado, celda por celda.** Barras pareadas para las seis clases de fallas por día: los días observados (8, 17, 14, 11, 4, 6) y los esperados con la Poisson ajustada (7,23; 15,29; 16,19; 11,42; 6,04; 3,83). Debajo, una franja de seis casillas coloreadas por el aporte de cada celda a la χ²: la de cuatro fallas (0,69) y la de cinco o más (1,23) son las más oscuras. Total $2{,}508$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-2))

> **Laboratorio interactivo: Fallas por día: ajusta una Poisson, mueve λ y mira cómo cada celda aporta a la χ²**
>
> Mueve $\lambda$ y mira las barras de los esperados $60\,p_j(\lambda)$ junto a los 60 días observados; la franja de abajo colorea el aporte $(O_j-E_j)^2/E_j$ de cada celda. La lectura da $X^2$, sus grados y el valor p. El botón «EMV» pone $\hat\lambda=2{,}1167$ y descuenta un grado; el botón «Nominal» pone $\lambda=2{,}5$, que se fija antes de ver los datos, con 5 grados. El mínimo de $X^2$ cae muy cerca del EMV: es el **estimador de mínima χ²** (*minimum chi-square estimator*).
>
> Los esperados son 60·P(clase) con la Poisson de parámetro λ. La franja de abajo es el aporte (O − E)²/E de cada celda: más oscura, más aporta.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-lab-1

*Diagrama: **Cuatro o cinco grados de libertad.** Las densidades de $\chi^2_4$ y $\chi^2_5$ con la línea vertical en $X^2=2{,}508$. El área a la derecha es el valor p: $0{,}643$ con los 4 grados correctos y $0{,}775$ con los 5 de Pearson. Los cuantiles del 5 % superior, $9{,}49$ y $11{,}07$, marcados en el eje: con los grados de más, la región crítica se aleja y la prueba rechaza menos de lo que dice su nivel.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-5))

> **Laboratorio interactivo: Parámetros estimados: simula con semilla fija el ajuste de una Poisson con λ estimado y mira que la χ² tiene k − 1 − m grados de libertad y no k − 1**
>
> Cada repetición simula $n$ días $\text{Poi}(2{,}5)$, los agrupa en las seis clases y calcula $X^2$ de tres maneras: con $\lambda=2{,}5$ conocido, con $\hat\lambda$ igual a la media de los días sin agrupar, y con el EMV de los conteos agrupados. El histograma de la que elijas se dibuja con las densidades $\chi^2_5$ y $\chi^2_4$ encima. La lectura compara la media simulada de $X^2$ con 5 y 4, y el nivel real con el nominal del 5 % si se usan 5 o 4 grados.
>
> Cada repetición simula los días con λ = 2,5, los agrupa en 0, 1, 2, 3, 4 y 5 o más fallas, y calcula X² con el λ del selector. Son 10 000 repeticiones por tandas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-lab-3

## Independencia y homogeneidad en tablas de contingencia

Una **tabla de contingencia** (*contingency table*) cuenta las unidades según dos variables categóricas: $N_{ij}$ es el número con la fila $i$ de la primera ($i=1,\dots,r$) y la columna $j$ de la segunda ($j=1,\dots,c$). Los totales de fila y de columna son $N_{i\cdot}$ y $N_{\cdot j}$.

Hay dos maneras de obtener la tabla, con dos hipótesis distintas y la misma prueba:

- **Independencia** (*independence*): se toman $n$ unidades al azar y se clasifican en las dos variables. La tabla es una sola multinomial con $rc$ celdas y $H_0:p_{ij}=a_ib_j$, el producto de las marginales.
- **Homogeneidad** (*homogeneity*): se fijan de antemano los totales de fila (por ejemplo, 30 defectuosas de cada turno) y en cada fila se clasifica la columna. La tabla es un producto de $r$ multinomiales independientes y $H_0$ dice que las $r$ filas tienen la misma distribución de columnas.

**Proposición 9.10** (esperados y grados de una tabla). Bajo independencia, el EMV es $\hat a_i=N_{i\cdot}/n$, $\hat b_j=N_{\cdot j}/n$, los esperados son $E_{ij}=N_{i\cdot}N_{\cdot j}/n$ y

$$
X^2=\sum_{i,j}\frac{(N_{ij}-E_{ij})^2}{E_{ij}}\xrightarrow{d}\chi^2_{(r-1)(c-1)} .
$$

Lo mismo vale bajo homogeneidad.

La idea: la verosimilitud se parte en un factor de filas y uno de columnas, cada uno multinomial; los grados son los parámetros libres sin $H_0$ menos los libres con ella.

**Demostración · [Proposición 9.10](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-indep).** Con $p_{ij}=a_ib_j$, la log-verosimilitud es $\sum_{ij}N_{ij}\log(a_ib_j)=\sum_iN_{i\cdot}\log a_i+\sum_jN_{\cdot j}\log b_j$. Cada suma es la log-verosimilitud de una multinomial y se maximiza por separado: el [Teorema 9.3](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-emv) da $\hat a_i=N_{i\cdot}/n$ y $\hat b_j=N_{\cdot j}/n$, y $E_{ij}=n\hat a_i\hat b_j=N_{i\cdot}N_{\cdot j}/n$. La familia de $H_0$ tiene $m=(r-1)+(c-1)$ parámetros libres y la tabla, $k=rc$ celdas; el [Teorema 9.8](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-fisher-gl) da $rc-1-(r-1)-(c-1)=(r-1)(c-1)$ grados. Bajo homogeneidad, cada fila $i$ es $\text{Mult}(N_{i\cdot};q)$ con la misma $q$; la verosimilitud es $\sum_jN_{\cdot j}\log q_j$, con máximo en $\hat q_j=N_{\cdot j}/n$, y los esperados vuelven a ser $N_{i\cdot}\hat q_j$. Sin $H_0$ hay $r(c-1)$ parámetros libres y con ella $c-1$; la diferencia es otra vez $(r-1)(c-1)$, y el límite se obtiene aplicando el argumento de Pearson a cada fila. $\blacksquare$

∎

*Diagrama: **Contar grados de libertad.** Una tabla de $3\times3$ dibujada dos veces. A la izquierda, sin restricciones: ocho celdas libres (la novena la fija el total), sombreadas. A la derecha, con independencia: dos proporciones de fila y dos de columna libres. La diferencia, $8-4=4=(3-1)(3-1)$, son los grados de la χ². Debajo, la regla mnemotécnica: llenas una tabla de $(r-1)\times(c-1)$ y los márgenes fijan el resto.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-7))

**Ejemplo 9.11** (turno y tipo de defecto). Las 90 baterías defectuosas, 30 de cada turno, clasificadas por defecto:

|  | soldadura | sellado | electrolito | total |
|---|---|---|---|---|
| mañana | 18 | 7 | 5 | 30 |
| tarde | 14 | 9 | 7 | 30 |
| noche | 8 | 12 | 10 | 30 |
| total | 40 | 28 | 22 | 90 |

Como se tomaron 30 por turno, la hipótesis natural es de homogeneidad. Los esperados son iguales en cada fila: $13{,}33$, $9{,}33$ y $7{,}33$. $X^2=6{,}884$ con $(3-1)(3-1)=4$ grados, valor p $0{,}142$: con 90 baterías no hay pruebas de que el tipo de defecto dependa del turno. La mitad de la χ² la ponen dos celdas, la soldadura de la mañana (aporte $1{,}63$, más de lo esperado) y la de la noche ($2{,}13$, menos).

Para señalar celdas se usan los **residuos de Pearson** (*Pearson residuals*) $(O_{ij}-E_{ij})/\sqrt{E_{ij}}$ y los **residuos ajustados** (*adjusted residuals*), que los dividen además por $\sqrt{(1-N_{i\cdot}/n)(1-N_{\cdot j}/n)}$ para que sean aproximadamente $N(0,1)$ bajo $H_0$. Aquí los ajustados de la soldadura son $2{,}10$ (mañana) y $-2{,}40$ (noche). Pasan de $1{,}96$, pero son 9 celdas miradas después de ver los datos: son una pista para la siguiente inspección, no una conclusión.

*Diagrama: **La tabla coloreada por sus residuos.** La tabla turno × defecto con cada celda pintada según su residuo de Pearson: azul donde hay más baterías de las esperadas y naranja donde hay menos, con la intensidad proporcional al aporte. En cada celda, el observado grande y, debajo, el esperado y el aporte. La columna de soldadura concentra el color: alta en la mañana y baja en la noche.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-6))

> **Laboratorio interactivo: Una tabla turno × defecto que tú llenas: mira cuándo la independencia se rechaza y qué celdas lo causan**
>
> Cambia los conteos de la tabla de $3\times3$ con los botones $+$ y $-$ de cada celda. Las celdas se colorean por su residuo de Pearson y la lectura da los esperados, $X^2$, los 4 grados, el valor p, la V de Cramér y la celda que más aporta. Prueba a pasar una batería de soldadura de la noche a la mañana y una de sellado de la mañana a la noche: con un solo intercambio la tabla cruza el 5 %.
>
> Cada celda muestra el observado y, debajo, el esperado E = (total de fila)(total de columna)/n. El color es el residuo de Pearson (O − E)/√E: azul si sobran baterías, naranja si faltan.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-lab-2

## La tabla 2 × 2: la prueba exacta de Fisher y la corrección de Yates

La tabla del proveedor:

|  | defectuosa | buena | total |
|---|---|---|---|
| proveedor nuevo | 3 | 17 | 20 |
| proveedor viejo | 1 | 19 | 20 |
| total | 4 | 36 | 40 |

Los esperados de las defectuosas son 2 en cada fila. La χ² da $1{,}111$ con un grado y $p=0{,}292$, pero con esperados de 2 el TCL no ha llegado. Fisher resolvió la tabla pequeña sin aproximaciones, condicionando a los totales.

**Teorema 9.12** (la tabla condicionada a sus márgenes). Sean $X\sim\text{Bin}(n_1,p_1)$ y $Y\sim\text{Bin}(n_2,p_2)$ independientes. Si $p_1=p_2$, la distribución de $X$ condicionada a $X+Y=t$ es la hipergeométrica

$$
P(X=x\mid X+Y=t)=\frac{\binom{n_1}{x}\binom{n_2}{t-x}}{\binom{n_1+n_2}{t}},\qquad \max(0,t-n_2)\le x\le\min(n_1,t),
$$

que no depende del valor común $p$.

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-hiper).** Con $p_1=p_2=p$, $X+Y\sim\text{Bin}(n_1+n_2,p)$, y

$$
P(X=x\mid X+Y=t)=\frac{\binom{n_1}{x}p^x(1-p)^{n_1-x}\binom{n_2}{t-x}p^{t-x}(1-p)^{n_2-t+x}}{\binom{n_1+n_2}{t}p^t(1-p)^{n_1+n_2-t}} .
$$

Las potencias de $p$ y de $1-p$ suman los mismos exponentes arriba y abajo y se cancelan. $\blacksquare$

∎

La suma $X+Y$ es suficiente para el parámetro común ([cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html)), y condicionar a ella elimina el **parámetro de estorbo** (*nuisance parameter*) $p$. La **prueba exacta de Fisher** (*Fisher's exact test*) recorre todas las tablas con los mismos márgenes, calcula su probabilidad hipergeométrica y suma las que son tan improbables como la observada o más. Si $p_1\ne p_2$, la misma cuenta da una hipergeométrica no central con pesos proporcionales a $\psi^x$, donde $\psi$ es el cociente de ventajas de la última sección; por eso la prueba sirve igual con $H_0:\psi=1$.

**Ejemplo 9.13** (los dos proveedores). Con márgenes 20, 20 y 4 defectuosas en total, la celda de defectuosas del proveedor nuevo puede valer 0, 1, 2, 3 o 4, con probabilidades $0{,}0530$, $0{,}2495$, $0{,}3950$, $0{,}2495$ y $0{,}0530$. La observada es 3. El valor p bilateral suma las tablas con probabilidad menor o igual que $0{,}2495$: $0{,}0530+0{,}2495+0{,}2495+0{,}0530=0{,}605$. El unilateral, contra «el nuevo es peor», suma las de 3 y 4: $0{,}302$. Una defectuosa de 20 contra tres de 20 no distingue a los proveedores.

*Diagrama: **Las cinco tablas posibles.** Barras de la hipergeométrica para la celda (nuevo, defectuosa) de 0 a 4, con su probabilidad encima y una tablita de $2\times2$ debajo de cada barra. La barra observada (3) tiene borde grueso; las cuatro que no son más probables que ella (0, 1, 3 y 4) están en naranja y suman el valor p bilateral, $0{,}605$. La del centro, con 2 y 2, es la única en gris.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-8))

> **Laboratorio interactivo: La prueba exacta de Fisher construida: con márgenes fijos, recorre todas las tablas 2 × 2 posibles, mira su probabilidad hipergeométrica y suma las tan extremas como la observada**
>
> Mueve los dos totales de fila, el total de defectuosas y la celda observada. La gráfica muestra todas las tablas compatibles con esos márgenes como barras de la hipergeométrica; las que entran en el valor p se pintan. La lectura da la tabla observada, el valor p bilateral y el unilateral, y lo compara con la χ² con y sin la corrección de Yates.
>
> Con los márgenes fijos, cada valor de la celda (nuevo, defectuosa) es una tabla distinta. El valor p bilateral suma las tablas que no son más probables que la observada.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-lab-5

Frank Yates propuso en 1934 acercar la χ² a la prueba exacta restando $\tfrac12$ a cada diferencia antes de elevarla al cuadrado: $X^2_Y=\sum(|O-E|-\tfrac12)^2/E$. Es la **corrección por continuidad de Yates** (*Yates's continuity correction*), la misma idea de la corrección por continuidad de la binomial en [Probabilidad cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html). Con los proveedores, $X^2_Y=0{,}278$ y $p=0{,}598$, muy cerca del $0{,}605$ de Fisher, mientras que sin corrección el $0{,}292$ exagera la evidencia. Las dos pruebas condicionales son **conservadoras** (*conservative*): por la discreción, su nivel real queda por debajo del nominal. Hoy, con computadoras, la prueba exacta es la opción por omisión en tablas pequeñas.

### Práctica (en la terminal): La misma tabla con pocos y con muchos datos

Vas a analizar la tabla del proveedor con `scipy.stats.chi2_contingency` y `scipy.stats.fisher_exact`, primero con filas de 20 baterías y después con los conteos multiplicados por 10 y por 100 (filas de 200 y de 2000). Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `tabla_proveedores.py` y ejecútalo con `python tabla_proveedores.py`.

```
"""La tabla 2 x 2 de los proveedores: Fisher exacta contra la chi-cuadrado, con pocos y con muchos datos.

Uso: python tabla_proveedores.py
"""
import numpy as np
from scipy import stats

tabla = np.array([[3, 17],    # proveedor nuevo: defectuosas, buenas
                  [1, 19]])   # proveedor viejo
print(f"{'filas':>6} {'Fisher':>10} {'chi2 Yates':>11} {'chi2 sin':>10} {'phi':>6} {'ventajas':>9} {'esperado min':>13}")
for m in (1, 10, 100):
    t = tabla * m
    fisher = stats.fisher_exact(t)
    yates = stats.chi2_contingency(t, correction=True)
    sin = stats.chi2_contingency(t, correction=False)
    phi = np.sqrt(sin.statistic / t.sum())
    print(f"{t[0].sum():6d} {fisher.pvalue:10.3g} {yates.pvalue:11.3g} {sin.pvalue:10.3g} "
          f"{phi:6.3f} {fisher.statistic:9.3f} {sin.expected_freq.min():13.0f}")

# La tabla turno x defecto, para comparar con el capítulo
turnos = np.array([[18, 7, 5], [14, 9, 7], [8, 12, 10]])
r = stats.chi2_contingency(turnos)
v = np.sqrt(r.statistic / (turnos.sum() * 2))
print(f"turno x defecto: chi2 = {r.statistic:.3f}, gl = {r.dof}, p = {r.pvalue:.3f}, V de Cramer = {v:.4f}")
```

2. Mira la salida. En esta máquina fue:

```
 filas     Fisher  chi2 Yates   chi2 sin    phi  ventajas  esperado min
    20      0.605       0.598      0.292  0.167     3.353             2
   200    0.00128     0.00154   0.000858  0.167     3.353            20
  2000      1e-26    9.79e-26   5.59e-26  0.167     3.353           200
turno x defecto: chi2 = 6.884, gl = 4, p = 0.142, V de Cramer = 0.1956
```

**Qué observar:** con filas de 20 y esperados de 2, la χ² sin corrección da un valor p de $0{,}292$, la mitad del de Fisher, y la de Yates se acerca a la exacta ($0{,}598$ frente a $0{,}605$). Con filas de 200 los tres valores p ya dicen lo mismo, alrededor de $0{,}001$, y con 2000 los tres son del orden de $10^{-26}$. La φ y el cociente de ventajas no cambian en ninguna fila: la tabla describe la misma asociación, y lo único que crece es la evidencia.

## Medidas de asociación: φ, V de Cramér y el cociente de ventajas

El valor p dice si hay evidencia de asociación; no dice si la asociación es fuerte. Como $X^2$ crece con $n$, hacen falta medidas que no dependan del tamaño.

**Definición 9.14** (medidas de asociación). En una tabla $2\times2$ con celdas $\begin{pmatrix}a&b\\c&d\end{pmatrix}$, el **coeficiente φ** (*phi coefficient*) es

$$
\phi=\frac{ad-bc}{\sqrt{(a+b)(c+d)(a+c)(b+d)}},
$$

y el **cociente de ventajas** (*odds ratio*) es $\widehat\psi=\dfrac{ad}{bc}$, el cociente entre las ventajas $a/b$ de la primera fila y $c/d$ de la segunda. En una tabla de $r\times c$, la **V de Cramér** (*Cramér's V*) es $V=\sqrt{X^2/\big(n(\min(r,c)-1)\big)}$.

**Proposición 9.15** (significación contra asociación). (a) En una tabla $2\times2$, $\phi^2=X^2/n$, y $V=|\phi|$. (b) Si todos los conteos se multiplican por $m$, $X^2$ se multiplica por $m$ y $\phi$, $V$ y $\widehat\psi$ no cambian. (c) $\widehat\psi$ tampoco cambia si se multiplica una sola fila o una sola columna por una constante.

**Demostración · [Proposición 9.15](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-escala).** (a) Con $n=a+b+c+d$, $E_a=(a+b)(a+c)/n$ y $a-E_a=(ad-bc)/n$; lo mismo vale, con signos alternados, en las otras tres celdas. Entonces $X^2=\frac{(ad-bc)^2}{n^2}\sum\frac1{E}$, y $\sum\frac1E=\frac{n\,\big[(c+d)(b+d)+(c+d)(a+c)+(a+b)(b+d)+(a+b)(a+c)\big]}{(a+b)(c+d)(a+c)(b+d)}=\frac{n^3}{(a+b)(c+d)(a+c)(b+d)}$, porque el corchete es $(a+b+c+d)^2$. Así $X^2=n\phi^2$. (b) Los esperados escalan como los observados: $\frac{(mO-mE)^2}{mE}=m\frac{(O-E)^2}E$, y $X^2/n$ no cambia. En $\phi$ y $\widehat\psi$, el factor $m^2$ se cancela. (c) Multiplicar la fila 1 por $k$ cambia $ad/bc$ en $ka\,d/(kb\,c)$. $\blacksquare$

∎

La parte (c) es la razón del prestigio del cociente de ventajas en medicina: en un estudio de **casos y controles** (*case-control study*) los investigadores eligen cuántos enfermos y cuántos sanos incluir, y aun así el cociente de ventajas estima el de la población. Con los proveedores, $\phi=0{,}167$, $\widehat\psi=57/17=3{,}353$: las ventajas de salir defectuosa son más de tres veces mayores con el proveedor nuevo. Pero el intervalo asintótico de Woolf, $\log\widehat\psi\pm1{,}96\sqrt{1/a+1/b+1/c+1/d}$, que sale del método del [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html), va de $0{,}32$ a $35{,}4$: con 4 defectuosas no se sabe ni el sentido del efecto. En la tabla de turnos, $V=0{,}196$, una asociación débil.

*Diagrama: **La misma tabla con 40, 400 y 4000 baterías.** Tres columnas, una por cada multiplicador de la tabla del proveedor. Arriba, la $X^2$ como barra que crece de $1{,}11$ a $11{,}1$ y a $111$, con la línea del valor crítico $3{,}84$. En el medio, el valor p, que cae de $0{,}29$ a $0{,}0009$ y a $10^{-26}$. Abajo, φ y el cociente de ventajas, iguales en las tres: $0{,}167$ y $3{,}35$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-10))

> **Laboratorio interactivo: Asociación contra significación: multiplica todos los conteos de la tabla por 10 y mira que la χ² crece mientras φ, la V de Cramér y el cociente de ventajas no se mueven**
>
> Elige la tabla (la $2\times2$ del proveedor o la de turnos) y mueve el multiplicador de los conteos de 1 a 20. La gráfica dibuja, contra el multiplicador, el valor p de la χ² y la medida de asociación (φ o V) en la misma escala de 0 a 1, con la línea del 5 %. La lectura da $X^2$, que crece en proporción, y las medidas que no se mueven.
>
> Multiplicar todos los conteos por m no cambia las proporciones de la tabla: describe la misma asociación con m veces más baterías.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-lab-4

*Diagrama: **¿Qué prueba usar con datos de conteo?** Un diagrama de flujo. ¿Una variable contra un modelo? Bondad de ajuste con $k-1-m$ grados, agrupando celdas hasta que los esperados sean de 5 o más; si la variable es continua y sin agrupar, Kolmogorov-Smirnov ([cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html)). ¿Dos variables? ¿Es una tabla $2\times2$ con algún esperado menor que 5? Fisher exacta. Si no, χ² de independencia u homogeneidad con $(r-1)(c-1)$ grados. Al final, siempre: informa la medida de asociación (φ, V o el cociente de ventajas) junto al valor p.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#09-diagrama-9))

> **En la práctica.** **Del laboratorio de Mendel a las pruebas A/B.** `scipy.stats.chisquare` hace la bondad de ajuste (con el argumento `ddof` para descontar los parámetros estimados), `scipy.stats.chi2_contingency` la prueba de independencia, con la corrección de Yates por omisión en tablas $2\times2$, y `scipy.stats.fisher_exact` la exacta; `scipy.stats.power_divergence` calcula $X^2$, $G^2$ y otras de la misma familia. En R son `chisq.test`, que con `simulate.p.value = TRUE` calcula el valor p por Monte Carlo, y `fisher.test`; `statsmodels.stats.contingency_tables` agrega los residuos ajustados y el cociente de ventajas con su intervalo. En los productos digitales, las plataformas de pruebas A/B como GrowthBook, de código abierto, revisan antes de todo análisis que el reparto de usuarios entre variantes sea el planeado: esa verificación, llamada *sample ratio mismatch*, es una bondad de ajuste χ² a una multinomial con probabilidades conocidas. Los auditores comparan las frecuencias del primer dígito de las facturas con la ley de Benford con la misma prueba, y los estudios de asociación del genoma completo hacen millones de tablas $2\times3$ o $2\times2$, una por variante genética, y por eso necesitan las correcciones por comparaciones múltiples.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Con los 60 días de fallas, calcula los esperados y la $X^2$ contra la Poisson nominal $\lambda=2{,}5$ con las clases $0,\dots,4,\ge5$, sus grados y el valor p.

**Pista.** $P(X=0)=e^{-2{,}5}=0{,}0821$ y cada probabilidad siguiente es la anterior por $2{,}5/j$. El parámetro no se estima.

**Solución.** Las probabilidades son $0{,}0821$, $0{,}2052$, $0{,}2565$, $0{,}2138$, $0{,}1336$ y $0{,}1088$, y los esperados $4{,}93$, $12{,}31$, $15{,}39$, $12{,}83$, $8{,}02$ y $6{,}53$. $X^2=1{,}92+1{,}78+0{,}13+0{,}26+2{,}01+0{,}04=6{,}145$ con $6-1=5$ grados, porque $\lambda$ se fijó de antemano: $p=0{,}292$.

**Ejercicio 9.2** ★☆☆. Demuestra que $X^2=\sum_jO_j^2/E_j-n$ cuando $\sum O_j=\sum E_j=n$.

**Pista.** Desarrolla el cuadrado.

**Solución.** $\sum\frac{(O_j-E_j)^2}{E_j}=\sum\frac{O_j^2}{E_j}-2\sum O_j+\sum E_j=\sum\frac{O_j^2}{E_j}-2n+n$.

**Ejercicio 9.3** ★★☆. Con $k=2$, demuestra que $X^2=Z^2$, donde $Z=(N_1-np_1)/\sqrt{np_1(1-p_1)}$, y deduce el [Teorema 9.5](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-pearson-asint) para $k=2$ de De Moivre-Laplace.

**Pista.** $N_2-np_2=-(N_1-np_1)$ y $\frac1{p_1}+\frac1{p_2}=\frac1{p_1p_2}$.

**Solución.** $X^2=(N_1-np_1)^2\big(\frac1{np_1}+\frac1{np_2}\big)=\frac{(N_1-np_1)^2}{np_1(1-p_1)}=Z^2$. Por De Moivre-Laplace, $Z\xrightarrow{d}N(0,1)$, y por la función continua $Z^2\xrightarrow{d}\chi^2_1$.

**Ejercicio 9.4** ★★☆. Demuestra que bajo $H_0$ la media exacta de $X^2$ es $k-1$ para todo $n$, no solo en el límite.

**Pista.** $E(N_j-np_j)^2=\operatorname{Var}(N_j)$.

**Solución.** $E(X^2)=\sum_j\frac{np_j(1-p_j)}{np_j}=\sum_j(1-p_j)=k-1$. La varianza exacta, en cambio, depende de $n$ y de los $1/p_j$: las celdas con $p_j$ pequeña la inflan, y por eso fallan las aproximaciones con esperados pequeños.

**Ejercicio 9.5** ★★☆. Una tabla $2\times4$ tiene totales de fila 50 y 70 y totales de columna 30, 40, 20 y 30. Calcula los esperados bajo independencia y los grados de libertad. ¿Cuántas celdas puedes llenar libremente si los márgenes están fijos?

**Pista.** $E_{ij}=N_{i\cdot}N_{\cdot j}/n$ con $n=120$.

**Solución.** Primera fila: $12{,}5$, $16{,}67$, $8{,}33$, $12{,}5$; segunda: $17{,}5$, $23{,}33$, $11{,}67$, $17{,}5$. Grados $(2-1)(4-1)=3$: con los márgenes fijos se llenan tres celdas de la primera fila y las otras cinco quedan determinadas.

**Ejercicio 9.6** ★★☆. En la tabla del proveedor, cambia los datos a 4 defectuosas del nuevo y 0 del viejo (filas de 20). Calcula el valor p unilateral y el bilateral de Fisher.

**Pista.** Los márgenes no cambian: la hipergeométrica es la misma del [Ejemplo 9.13](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-ej-fisher).

**Solución.** La tabla observada es la de $x=4$, con probabilidad $0{,}0530$. Unilateral: $0{,}053$. Bilateral: las tablas con probabilidad no mayor, $x=0$ y $x=4$, suman $0{,}106$. Ni siquiera 4 contra 0 da significación al 5 % con 20 baterías por proveedor.

**Ejercicio 9.7** ★★★. Demuestra la parte (a) de la [Proposición 9.15](https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html#inf09-escala) directamente para la tabla del proveedor: calcula $X^2$ celda por celda y comprueba que es $40\phi^2$.

**Pista.** Los esperados son 2, 18, 2 y 18, y las cuatro diferencias valen $\pm1$.

**Solución.** $X^2=\frac12+\frac1{18}+\frac12+\frac1{18}=\frac{10}9=1{,}111$. Y $\phi=\frac{3\cdot19-17\cdot1}{\sqrt{20\cdot20\cdot4\cdot36}}=\frac{40}{240}=\frac16$, con $40\phi^2=\frac{40}{36}=\frac{10}9$.

**Ejercicio 9.8** ★★★. Sea $N\sim\text{Mult}(n;p^0)$ y $G^2=2\sum_jN_j\log\big(N_j/(np^0_j)\big)$. Demuestra que $G^2-X^2\xrightarrow{P}0$ bajo $H_0$.

**Pista.** Escribe $N_j=E_j(1+\delta_j)$ con $\delta_j=(N_j-E_j)/E_j=O_P(n^{-1/2})$ y usa $(1+\delta)\log(1+\delta)=\delta+\frac{\delta^2}2+R(\delta)$, con $|R(\delta)|\le C|\delta|^3$ para $|\delta|\le\frac12$.

**Solución.** $G^2=2\sum E_j(1+\delta_j)\log(1+\delta_j)=2\sum E_j\delta_j+\sum E_j\delta_j^2+2\sum E_jR(\delta_j)$. El primer término es $2\sum(N_j-E_j)=0$, el segundo es $\sum(N_j-E_j)^2/E_j=X^2$, y el tercero está acotado por $2C\sum E_j|\delta_j|^3=2C\sum|N_j-E_j|^3/E_j^2$, que es $O_P(n^{3/2}/n^2)=O_P(n^{-1/2})\to0$ en probabilidad, porque $|N_j-E_j|=O_P(\sqrt n)$ por el TCL y $E_j=np^0_j$. Con probabilidad que tiende a uno, todos los $|\delta_j|\le\frac12$ y la cota aplica.

**Ejercicio 9.9** ★★★. En la tabla turno × defecto, ¿cuántas baterías de soldadura habría que pasar de la noche a la mañana, cambiando a la vez una de sellado de la mañana a la noche para que las filas sigan sumando 30, hasta que la prueba de homogeneidad rechace al 5 %?

**Pista.** Cada paso cambia mañana a $(18+t,\,7-t,\,5)$ y noche a $(8-t,\,12+t,\,10)$; los totales de columna no cambian, ni los esperados. El valor crítico es $9{,}49$.

**Solución.** Los esperados siguen siendo $13{,}33$, $9{,}33$ y $7{,}33$. Con $t=1$ la mañana queda $(19,6,5)$ y la noche $(7,13,10)$. Los aportes de la mañana son $2{,}41$, $1{,}19$ y $0{,}74$; los de la tarde no cambian ($0{,}06$ entre los tres); los de la noche, $3{,}01$, $1{,}44$ y $0{,}97$. En total $X^2=9{,}82>9{,}49$, con $p=0{,}044$: basta un intercambio. La tabla estaba cerca del borde, y por eso un valor p de $0{,}142$ no prueba que los turnos sean iguales.

## Con la IA

### Prompt para la IA: Revisa mi tabla

```
Te voy a dar una tabla de contingencia con su contexto (cómo se obtuvieron los datos). Dime si la hipótesis natural es de independencia o de homogeneidad, calcula los esperados, revisa la regla de Cochran, elige entre χ² y Fisher, y dime qué medida de asociación informar. No me des solo el valor p: explícame qué celdas lo causan.
```

### Prompt para la IA: Grados de libertad paso a paso

```
Explícame con un ejemplo de bondad de ajuste a una normal con media y varianza estimadas (datos agrupados en 8 clases) por qué la χ² tiene 5 grados de libertad. Después pregúntame qué cambia si estimo los parámetros con los datos sin agrupar, y corrígeme con el resultado de Chernoff y Lehmann.
```

## La idea clave

Los conteos por categoría forman una multinomial, cuyo EMV es la proporción observada de cada celda. La χ² de Pearson suma, celda por celda, la diferencia al cuadrado entre lo observado y lo esperado dividida por lo esperado; bajo el modelo, el TCL multivariante vuelve normal al vector estandarizado, su covarianza es una proyección de rango $k-1$ y la forma cuadrática es chi-cuadrado con $k-1$ grados. Cada parámetro estimado con los conteos resta un grado, y en una tabla de $r\times c$ quedan $(r-1)(c-1)$, tanto para independencia como para homogeneidad. Con esperados pequeños, en la tabla $2\times2$ se condiciona a los márgenes y la prueba exacta de Fisher usa la hipergeométrica. Y la significación no es la fuerza: $X^2$ crece con $n$, mientras φ, la V de Cramér y el cociente de ventajas miden la asociación sin importar el tamaño. **La χ² mide la distancia entre lo observado y lo esperado bajo el modelo, celda por celda.**

## Pruébate

### Pruébate

- **¿Por qué la χ² de Pearson con $k$ celdas tiene $k-1$ grados y no $k$?**
  Respuesta: Porque los conteos suman $n$: el vector estandarizado vive en un hiperplano de dimensión $k-1$ y su covarianza límite es una proyección de ese rango.
- **¿Cuántos grados tiene la bondad de ajuste de las fallas a una Poisson con $\lambda$ estimado y 6 clases?**
  Respuesta: $6-1-1=4$.
- **¿Qué esperados tiene una tabla de independencia?**
  Respuesta: $E_{ij}=N_{i\cdot}N_{\cdot j}/n$, el total de su fila por el de su columna entre el total.
- **¿Por qué la prueba de Fisher no depende de la probabilidad común de defecto?**
  Respuesta: Porque condiciona a la suma, que es suficiente para ella, y la condicional es hipergeométrica sin $p$.
- **Si multiplicas todos los conteos por 10, ¿qué pasa con $X^2$ y con la V de Cramér?**
  Respuesta: $X^2$ se multiplica por 10; la V no cambia.
- **¿Qué ventaja tiene el cociente de ventajas en un estudio de casos y controles?**
  Respuesta: No cambia si se multiplica una fila o una columna por una constante, así que no depende de cuántos casos y controles se eligieron.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la prueba de McNemar y por qué una tabla $2\times2$ de datos pareados (la misma batería antes y después) no se analiza con la χ² de independencia?
   Pista: busca «McNemar test paired nominal data».
2. ¿Qué es la paradoja de Simpson en tablas de contingencia y cómo la trata la prueba de Cochran-Mantel-Haenszel con varias tablas $2\times2$?
   Pista: busca «Cochran-Mantel-Haenszel stratified 2x2 tables».
3. ¿Qué son los modelos log-lineales y cómo generalizan la independencia a tablas de tres o más variables?
   Pista: busca «log-linear models contingency tables Bishop Fienberg Holland».
4. ¿Qué es la prueba de Barnard y por qué se discute si es más potente que la de Fisher en tablas $2\times2$?
   Pista: busca «Barnard exact test unconditional» y `scipy.stats.barnard_exact`.
5. ¿Por qué Fisher concluyó en 1936 que los datos de los experimentos de Mendel se ajustaban «demasiado bien» a sus leyes?
   Pista: busca «Fisher 1936 Has Mendel's work been rediscovered chi-square».
6. ¿Qué es la familia de divergencias de Cressie y Read y qué miembros tiene además de $X^2$ y $G^2$?
   Pista: busca «Cressie Read power divergence statistic».

## Para saber más

### Para saber más

- [Pearson's chi-squared test](https://en.wikipedia.org/wiki/Pearson%27s_chi-squared_test) · el estadístico, su historia y sus usos en bondad de ajuste e independencia, en inglés
- [Fisher's exact test](https://en.wikipedia.org/wiki/Fisher%27s_exact_test) · la prueba exacta, el experimento de la dama que prueba el té y la hipergeométrica, en inglés
- [Cramér's V](https://en.wikipedia.org/wiki/Cram%C3%A9r%27s_V) · la medida de asociación para tablas de cualquier tamaño y su corrección de sesgo, en inglés
- [Odds ratio](https://en.wikipedia.org/wiki/Odds_ratio) · el cociente de ventajas, su intervalo y su invarianza en estudios de casos y controles, en inglés
- [scipy.stats.chi2_contingency](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.chi2_contingency.html) · la prueba de independencia en SciPy, con la corrección de Yates y los esperados, en inglés
- [Chi-square goodness-of-fit test](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35f.htm) · la bondad de ajuste en el manual de ingeniería estadística del NIST (National Institute of Standards and Technology, el instituto de normas de Estados Unidos), en inglés
- [chisq.test en R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/chisq.test.html) · la documentación oficial, con el valor p por simulación, en inglés

---

# Estadísticos de orden y la función de distribución empírica

*Ordenar las 40 duraciones de menor a mayor parece no hacer nada, y sin embargo de esa fila ordenada sale inferencia que no necesita saber de qué distribución vienen los datos. El k-ésimo dato ordenado tiene una distribución que se escribe con la binomial; con ella se construye un intervalo para la mediana o para cualquier cuantil que vale para toda población continua. La escalera de la función de distribución empírica se pega a la verdadera (Glivenko-Cantelli), su error tiene un límite universal (el puente browniano) y la mayor distancia entre las dos es la prueba de Kolmogorov-Smirnov, cuya distribución no depende del modelo. Este capítulo lo demuestra y muestra la trampa en que cae casi todo el mundo: usar Kolmogorov-Smirnov con parámetros estimados, que Lilliefors corrigió en 1967.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí cada método supuso un modelo: exponencial, normal, binomial, Poisson. Esta última parte del curso pregunta qué se puede decir sin él. La herramienta es ordenar. Se usan la binomial ([Probabilidad cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html)), la transformada integral $F(X)\sim U(0,1)$ para $F$ continua ([Probabilidad cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html)), la ley fuerte y el teorema de Glivenko-Cantelli de [Probabilidades avanzadas cap. 7](https://aaramirez.github.io/mate-probabilidades-avanzadas/07-leyes-de-los-grandes-numeros.html) y el teorema central del límite (TCL, *central limit theorem*) con la desigualdad de Berry-Esseen del [cap. 8](https://aaramirez.github.io/mate-probabilidades-avanzadas/08-teorema-central-del-limite.html) de ese curso. Los cuantiles muestrales y sus convenciones se definieron en el [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html).

**Observación 10.1** (La fábrica). Las 40 baterías del banco de vida acelerada, ordenadas, van de $X_{(1)}=22$ a $X_{(40)}=3712$ horas; la mediana muestral es $1107$, el promedio de $X_{(20)}=1094$ y $X_{(21)}=1120$. El modelo de trabajo es la exponencial de media $\theta$, con tasa $1/\theta$; la verdadera, que solo usan las simulaciones, es $\theta=1200$, cuya mediana es $1200\log2=831{,}8$ horas. Este capítulo pregunta cuánto vale la mediana sin suponer la exponencial, y si la exponencial, o la normal, describe bien a las 40.

## La distribución del k-ésimo estadístico de orden y la conjunta de dos

> **Imagínalo así.** Cuarenta corredores salen a la vez y se anota el orden de llegada. El tiempo del primero dice algo del más rápido, el del vigésimo dice algo del corredor típico y el del último, del más lento. Para que el vigésimo llegue antes del minuto 50 hace falta que al menos veinte corredores lo hagan: la pregunta sobre un tiempo ordenado se vuelve una pregunta de conteo, y los conteos son binomiales.

**Definición 10.2** (estadísticos de orden). Sea $X_1,\dots,X_n$ una muestra aleatoria, es decir, variables **independientes e idénticamente distribuidas** (IID, *independent and identically distributed*), con función de distribución $F$. Los **estadísticos de orden** (*order statistics*) $X_{(1)}\le X_{(2)}\le\dots\le X_{(n)}$ son los mismos datos ordenados de menor a mayor. $X_{(1)}$ es el mínimo, $X_{(n)}$ el máximo y $X_{(k)}$ el **$k$-ésimo estadístico de orden**.

Ejemplo: en la fábrica, $X_{(1)}=22$, $X_{(14)}=659$, $X_{(27)}=1369$ y $X_{(40)}=3712$. Contraejemplo de algo que parece un estadístico de orden y no lo es: «la duración de la batería número 14 del banco» es $X_{14}=538$, un dato con la distribución $F$, mientras que $X_{(14)}$ es el decimocuarto más chico, que depende de los 40.

*Diagrama: **Las 40 baterías en fila.** Una recta de 0 a 4000 horas con las 40 duraciones como puntos. Marcados con su rango: el mínimo $X_{(1)}=22$, $X_{(14)}=659$, la mediana muestral $1107$ entre $X_{(20)}$ y $X_{(21)}$, $X_{(27)}=1369$ y el máximo $X_{(40)}=3712$. Una llave une $X_{(14)}$ con $X_{(27)}$: el intervalo para la mediana de la segunda sección. La mediana verdadera de la exponencial, $831{,}8$, en otro color, cae adentro.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-1))

**Teorema 10.3** (densidades de los estadísticos de orden). Si $F$ tiene densidad $f$, el vector $(X_{(1)},\dots,X_{(n)})$ tiene densidad

$$
g(y_1,\dots,y_n)=n!\,f(y_1)\cdots f(y_n)\qquad\text{si }y_1<y_2<\dots<y_n,\tag{10.1}
$$

y cero fuera. En consecuencia, $X_{(k)}$ tiene densidad

$$
f_{(k)}(x)=\frac{n!}{(k-1)!\,(n-k)!}\,F(x)^{k-1}\,\big(1-F(x)\big)^{n-k}f(x),\tag{10.2}
$$

y, para $i<j$, el par $(X_{(i)},X_{(j)})$ tiene densidad, en $x<y$,

$$
f_{(i,j)}(x,y)=\frac{n!}{(i-1)!\,(j-i-1)!\,(n-j)!}\,F(x)^{i-1}\big(F(y)-F(x)\big)^{j-i-1}\big(1-F(y)\big)^{n-j}f(x)f(y).\tag{10.3}
$$

La idea: ordenar es aplicar una de las $n!$ permutaciones, todas igual de probables por la simetría de la muestra; después, integrar las coordenadas que sobran cuenta cuántos datos caen en cada tramo.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#inf10-densidades).** Con densidad, la probabilidad de que dos datos coincidan es cero, así que casi seguro los $X_i$ son distintos. Sea $A$ un boreliano contenido en $\{y_1<\dots<y_n\}$. El vector ordenado cae en $A$ si y solo si, para una (única) permutación $\pi$, $(X_{\pi(1)},\dots,X_{\pi(n)})\in A$. Esos $n!$ sucesos son disjuntos y, como los $X_i$ son IID, todos tienen la probabilidad $\int_Af(y_1)\cdots f(y_n)\,dy$. Sumando, $P\big((X_{(1)},\dots,X_{(n)})\in A\big)=\int_An!\prod f(y_i)\,dy$, que es [(10.1)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-conjunta).

Para [(10.2)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-k), se integran las otras coordenadas con $y_k=x$ fijo. Las $k-1$ de la izquierda recorren $y_1<\dots<y_{k-1}<x$; por simetría, esa integral de $\prod f(y_i)$ es la de todo el cubo $(-\infty,x)^{k-1}$ dividida entre los $(k-1)!$ órdenes posibles: $F(x)^{k-1}/(k-1)!$. Las $n-k$ de la derecha dan, igual, $(1-F(x))^{n-k}/(n-k)!$. Multiplicando por $n!f(x)$ sale [(10.2)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-k). Para [(10.3)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-par) se fija $y_i=x$, $y_j=y$ y se integran tres grupos: los $i-1$ de la izquierda de $x$, los $j-i-1$ entre $x$ e $y$, que dan $(F(y)-F(x))^{j-i-1}/(j-i-1)!$, y los $n-j$ de la derecha de $y$. $\blacksquare$

∎

*Diagrama: **La densidad de $X_{(k)}$ como un conteo de casillas.** Una recta con un tramo pequeño $[x,x+dx]$ resaltado. A la izquierda, $k-1$ puntos, cada uno con probabilidad $F(x)$; en el tramo, un punto, con probabilidad $f(x)\,dx$; a la derecha, $n-k$ puntos, cada uno con probabilidad $1-F(x)$. Encima, el coeficiente multinomial $\frac{n!}{(k-1)!\,1!\,(n-k)!}$ que cuenta de cuántas maneras se reparten los $n$ datos en las tres casillas.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-2))

Dos casos se leen enseguida. El mínimo tiene $P(X_{(1)}>x)=(1-F(x))^n$ y el máximo $P(X_{(n)}\le x)=F(x)^n$. Con la exponencial de media $\theta$, $(1-F(x))^n=e^{-nx/\theta}$: el mínimo de 40 baterías es exponencial de media $\theta/40=30$ horas, y el observado, 22, está en la mitad baja ($P(X_{(1)}\le22)=0{,}520$). Y si $U_1,\dots,U_n$ son uniformes en $(0,1)$, [(10.2)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-k) con $F(u)=u$ dice que $U_{(k)}\sim\text{Beta}(k,n-k+1)$, con media $k/(n+1)$: los $n$ datos ordenados parten $(0,1)$ en $n+1$ tramos de longitud media $1/(n+1)$. Como $F(X_{(k)})=U_{(k)}$ cuando $F$ es continua, toda pregunta sobre $X_{(k)}$ se vuelve una pregunta sobre una beta.

*Diagrama: **Las densidades de $U_{(k)}$ con $n=10$.** Cinco curvas beta en $(0,1)$: $k=1$ (decreciente desde 10 en el origen), $k=3$, $k=5$, $k=8$ y $k=10$ (creciente hasta 10 en el uno). Una marca en cada media $k/11$: $0{,}09$, $0{,}27$, $0{,}45$, $0{,}73$ y $0{,}91$. Los extremos son los más concentrados, contra sus bordes; los centrales, los más anchos.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-3))

> **Laboratorio interactivo: La densidad del k-ésimo estadístico de orden: mueve k y n y mira la beta que resulta, con el histograma de una simulación encima para comprobarla**
>
> Elige la población (uniforme, la exponencial de media 1200 o la normal de la autonomía, $N(12;\,0{,}81)$) y mueve $n$ y $k$. La gráfica muestra el histograma de 20 000 valores simulados de $X_{(k)}$ y, encima, la densidad [(10.2)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-k). La lectura compara la media simulada con la exacta y, para la uniforme, dice qué $\text{Beta}(k,n-k+1)$ es.
>
> Cada repetición saca n datos, los ordena y guarda el k-ésimo. La curva es n!/((k − 1)!(n − k)!) F(x)^(k−1) (1 − F(x))^(n−k) f(x).
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-lab-3

## Inferencia sobre cuantiles: estimadores puntuales e intervalos sin suponer la distribución

El **cuantil** (*quantile*) $p$ de $F$ es $\xi_p=F^{-1}(p)=\inf\{x:F(x)\ge p\}$, y el estimador natural es el cuantil muestral, $X_{(\lceil np\rceil)}$ o una interpolación entre dos datos vecinos según la convención del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html); las convenciones difieren en $O(1/n)$ y no cambian nada de lo que sigue. La mediana es $\xi_{1/2}$. Para un intervalo, la clave es que el número de datos por debajo de $\xi_p$ no depende de $F$.

**Teorema 10.4** (intervalo libre de distribución para un cuantil). Sea $F$ continua y $\xi_p$ un cuantil con $F(\xi_p)=p$. Para $1\le r<s\le n$,

$$
P\big(X_{(r)}\le\xi_p<X_{(s)}\big)=\sum_{j=r}^{s-1}\binom nj p^j(1-p)^{n-j}.\tag{10.4}
$$

Así, $(X_{(r)},X_{(s)})$ es un intervalo de confianza para $\xi_p$ cuyo nivel exacto es la probabilidad binomial de la derecha, cualquiera que sea $F$.

La idea: $X_{(r)}\le\xi_p$ dice que al menos $r$ datos quedaron por debajo de $\xi_p$, y cuántos quedan por debajo es una binomial.

**Demostración · [Teorema 10.4](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#inf10-ic-cuantil).** Sea $B=\#\{i:X_i\le\xi_p\}$. Los sucesos $\{X_i\le\xi_p\}$ son independientes con probabilidad $F(\xi_p)=p$, así que $B\sim\text{Bin}(n,p)$. El $r$-ésimo menor es $\le\xi_p$ si y solo si al menos $r$ datos lo son: $\{X_{(r)}\le\xi_p\}=\{B\ge r\}$. Del mismo modo, $\{X_{(s)}>\xi_p\}=\{B\le s-1\}$. Entonces $\{X_{(r)}\le\xi_p<X_{(s)}\}=\{r\le B\le s-1\}$, cuya probabilidad es la suma de [(10.4)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-cobertura). $\blacksquare$

∎

Si $F$ tiene saltos, la misma cuenta da una cobertura **al menos** igual a la suma (ejercicio 10.4), así que el intervalo sigue siendo válido, aunque conservador. Por la simetría de la binomial con $p=\frac12$, para la mediana se toma $s=n+1-r$. La cobertura no se puede fijar en 95 % exacto: la binomial es discreta y se elige el $r$ más grande con cobertura de al menos el nivel.

**Ejemplo 10.5** (la mediana de las baterías). Con $n=40$ y $p=\frac12$, $P(B\le13)=0{,}0192$ y $P(B\le14)=0{,}0403$. Con $r=14$, $s=27$, la cobertura es $P(14\le B\le26)=0{,}9615$; con $r=15$, $s=26$, baja a $0{,}9193$. El intervalo del 95 % es $(X_{(14)},X_{(27)})=(659;\ 1369)$ horas, con nivel exacto $96{,}15\,\%$; el de $r=13$ es $(569;\ 1440)$, con $98{,}34\,\%$. La mediana de la exponencial verdadera, $831{,}8$, está adentro. Ninguna de estas cuentas usó que los datos son exponenciales.

*Diagrama: **De la binomial a los datos ordenados.** Arriba, las barras de $\text{Bin}(40;\,\tfrac12)$, el número de baterías por debajo de la mediana verdadera, con las barras de 14 a 26 en azul (suman $0{,}9615$) y las colas en gris ($0{,}0192$ a cada lado). Abajo, las 40 duraciones ordenadas como puntos, con $X_{(14)}=659$ y $X_{(27)}=1369$ unidos por una barra: el intervalo. Líneas punteadas unen el 14 y el 27 de la binomial con sus datos.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-4))

> **Laboratorio interactivo: El intervalo para la mediana con estadísticos de orden: mueve n y el nivel y mira qué datos quedan como extremos**
>
> Mueve $n$ (los primeros $n$ datos: las 40 baterías y después duraciones simuladas de la exponencial de media 1200), el nivel y el cuantil $p$. Arriba, los datos ordenados con los dos extremos $X_{(r)}$ y $X_{(s)}$ resaltados y el cuantil verdadero de la exponencial; abajo, la binomial $\text{Bin}(n,p)$ con el tramo de $r$ a $s-1$ pintado. La lectura da $r$, $s$, el intervalo y su cobertura exacta. Con $n=5$, ningún intervalo para la mediana llega al 95 %.
>
> Los datos 1 a 40 son las baterías; del 41 al 100, duraciones simuladas de la exponencial de media 1200 (semilla 2026). Se eligen r y s para dejar a lo sumo α/2 de la binomial en cada cola.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-lab-2

Lo mismo sirve para cualquier cuantil. El primer cuartil de las 40, con $p=\frac14$, tiene el intervalo $(X_{(5)},X_{(16)})=(201;\ 761)$, de cobertura $0{,}9577$. Y en confiabilidad se usa mucho una cota inferior: la **vida B10** (*B10 life*), el cuantil $0{,}10$, es la duración que alcanza el 90 % de la producción. Como $P(X_{(1)}\le\xi_{0{,}1})=P(B\ge1)=1-0{,}9^{40}=0{,}985$, el mínimo, 22 horas, es una cota inferior del 98,5 % para la vida B10; con $X_{(2)}=67$ la confianza baja a $0{,}9195$. Con 40 datos, la cota no paramétrica es muy pesimista: la B10 de la exponencial verdadera es $1200\log(10/9)=126$ horas. Ese es el precio de no suponer el modelo.

*Diagrama: **¿Cómo se hace inferencia sobre un cuantil?** Un diagrama de flujo. ¿Confías en un modelo paramétrico? Entonces, cuantil del modelo ajustado con su intervalo por el método delta o la verosimilitud ([cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)). Si no: ¿quieres un intervalo de dos lados? Elige $r$ y $s$ con la binomial $\text{Bin}(n,p)$ para que $P(r\le B\le s-1)$ alcance el nivel; con $n$ grande, $r\approx np-z_{\alpha/2}\sqrt{np(1-p)}$. ¿Una cota inferior, como la vida B10? El mayor $r$ con $P(B\ge r)\ge1-\alpha$. ¿Ningún $r$ alcanza el nivel? Hacen falta más datos: con $n$ datos el nivel máximo para la mediana es $1-2^{1-n}$. ¿Te interesa el error estándar del cuantil? *Bootstrap* ([cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-5))

## Comportamiento asintótico de los cuantiles muestrales

**Teorema 10.6** (normalidad asintótica del cuantil muestral). Sea $0<p<1$ y supón que $F$ es derivable en $\xi_p$ con $f(\xi_p)>0$. Si $k_n/n=p+o(n^{-1/2})$, entonces

$$
\sqrt n\,\big(X_{(k_n)}-\xi_p\big)\xrightarrow{d}N\Big(0,\ \frac{p(1-p)}{f(\xi_p)^2}\Big).\tag{10.5}
$$

La idea: $\sqrt n(X_{(k)}-\xi_p)\le t$ es otra vez un conteo binomial, ahora con una probabilidad de éxito que se acerca a $p$ a velocidad $1/\sqrt n$; el TCL para esa binomial, uniforme en $p$, hace el resto.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#inf10-asint).** Fija $t$ y sea $p_n=F(\xi_p+t/\sqrt n)$. Por la derivabilidad, $p_n=p+f(\xi_p)\,t/\sqrt n+o(n^{-1/2})$. Como en el [Teorema 10.4](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#inf10-ic-cuantil), con $B_n=\#\{i:X_i\le\xi_p+t/\sqrt n\}\sim\text{Bin}(n,p_n)$,

$$
P\big(\sqrt n(X_{(k_n)}-\xi_p)\le t\big)=P(B_n\ge k_n)=P\Big(\frac{B_n-np_n}{\sqrt{np_n(1-p_n)}}\ge c_n\Big),\qquad c_n=\frac{k_n-np_n}{\sqrt{np_n(1-p_n)}} .
$$

El numerador de $c_n$ es $n(k_n/n-p)-n(p_n-p)=o(\sqrt n)-\sqrt n\,f(\xi_p)t+o(\sqrt n)$ y el denominador es $\sqrt{np(1-p)}\,(1+o(1))$, así que $c_n\to-f(\xi_p)t/\sqrt{p(1-p)}=:c$. La desigualdad de Berry-Esseen da $\sup_x|P(Z_n\le x)-\Phi(x)|\le C\rho_n/\sqrt n$ para la binomial estandarizada $Z_n$, con $\rho_n$ acotado porque $p_n$ está lejos de 0 y de 1; la convergencia a $\Phi$ es uniforme y por eso se puede evaluar en el punto móvil $c_n$: $P(Z_n\ge c_n)\to1-\Phi(c)=\Phi\big(f(\xi_p)t/\sqrt{p(1-p)}\big)$. Esa es la función de distribución de una normal de media cero y varianza $p(1-p)/f(\xi_p)^2$ evaluada en $t$. $\blacksquare$

∎

La varianza tiene una lectura clara: el numerador $p(1-p)$ es la varianza del conteo, y $f(\xi_p)^2$ convierte errores de probabilidad en errores de horas. Donde la densidad es baja (en las colas) hay pocos datos cerca del cuantil y la estimación es mala. Para la mediana de la exponencial, $f(\xi_{1/2})=\frac1{2\theta}$ y la varianza asintótica es $\frac{1/4}{1/(4\theta^2)}\cdot\frac1n=\frac{\theta^2}n$, la misma que la de la media muestral: con $\theta=1200$ y $n=40$, $189{,}7$ horas de error estándar para las dos. En la normal, la mediana es peor: su varianza es $\frac\pi2\cdot\frac{\sigma^2}n$, y la eficiencia relativa frente a la media es $2/\pi=0{,}64$.

Para usar [(10.5)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-asint) en un intervalo hace falta estimar $f(\xi_p)$, una densidad, que es difícil con 40 datos. Por eso el intervalo exacto del [Teorema 10.4](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#inf10-ic-cuantil) es el preferido para cuantiles, y el *bootstrap* del [cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html) es la otra salida: con las 40 baterías da un error estándar de $162{,}79$ horas para la mediana. El intervalo de órdenes también tiene versión asintótica: con $n$ grande, $r\approx np-z_{\alpha/2}\sqrt{np(1-p)}$; con $n=40$ y $p=\frac12$, $20-1{,}96\cdot3{,}16=13{,}8$, que redondea al $r=14$ exacto.

## La función de distribución empírica y el teorema de Glivenko-Cantelli (enunciado)

**Definición 10.7** (función de distribución empírica). La **función de distribución empírica** (*empirical distribution function*) de la muestra es

$$
\hat F_n(x)=\frac1n\#\{i:X_i\le x\}=\frac1n\sum_{i=1}^n\mathbf 1_{\{X_i\le x\}} .
$$

Es una escalera que sube $\frac1n$ en cada dato (o $\frac mn$ si $m$ datos coinciden).

Para cada $x$ fijo, $n\hat F_n(x)\sim\text{Bin}(n,F(x))$: $\hat F_n(x)$ es insesgado para $F(x)$, con varianza $F(x)(1-F(x))/n$, y por la ley fuerte converge casi seguro. Contraejemplo de una buena estimación: si los datos no son independientes, por ejemplo 40 mediciones de la misma batería, la escalera puede quedarse lejos de la $F$ de la producción por más datos que se tomen.

**Teorema 10.8** (Glivenko-Cantelli). Si $X_1,X_2,\dots$ son IID con función de distribución $F$, entonces $D_n=\sup_x|\hat F_n(x)-F(x)|\to0$ casi seguro.

Se enuncia: la demostración, con una rejilla finita de cuantiles y la monotonía de las dos funciones, está en [Probabilidades avanzadas cap. 7](https://aaramirez.github.io/mate-probabilidades-avanzadas/07-leyes-de-los-grandes-numeros.html). Para la inferencia importa la versión cuantitativa: la **desigualdad de Dvoretzky-Kiefer-Wolfowitz** (*DKW inequality*), con la constante de Massart (1990), dice que $P(D_n>\varepsilon)\le2e^{-2n\varepsilon^2}$ para todo $n$ y toda $F$. Igualando a $\alpha$ sale una **banda de confianza** (*confidence band*) para toda la función $F$ a la vez: $\hat F_n(x)\pm\varepsilon_n$ con $\varepsilon_n=\sqrt{\log(2/\alpha)/(2n)}$. Con $n=40$ y $\alpha=0{,}05$, $\varepsilon=0{,}215$.

*Diagrama: **La escalera de las 40 baterías.** La función de distribución empírica de las 40 duraciones, en escalera azul, entre 0 y 4000 horas, con la banda de Kolmogorov-Smirnov del 95 %, $\hat F_n\pm0{,}210$, sombreada. Encima, la función de distribución de la exponencial de media 1200, en naranja: queda dentro de la banda en todo el eje. Una flecha vertical en $x=1058$ marca la mayor distancia, $D=0{,}136$, entre la curva ($0{,}586$) y el escalón de la izquierda ($0{,}45$).* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-6))

> **Laboratorio interactivo: La escalera empírica: agrega datos y mira cómo se pega a la función de distribución real y cómo se encoge la banda de Kolmogorov-Smirnov**
>
> Mueve $n$ o agrega datos con los botones. Los primeros 40 son las baterías de la fábrica, en el orden del banco; los siguientes, duraciones simuladas de la exponencial de media 1200 con la semilla de la lectura. La gráfica dibuja la escalera $\hat F_n$, su banda del 95 % y la función de distribución verdadera. La lectura da $D_n$, dónde se alcanza, el ancho de la banda frente al de DKW y $\sqrt n\,D_n$, que no se va ni a cero ni a infinito.
>
> Los datos 1 a 40 son las baterías del banco, en su orden; del 41 en adelante, duraciones simuladas de la exponencial de media 1200. La banda es F̂ₙ ± cₙ, con cₙ el valor crítico del 5 % de Kolmogorov-Smirnov.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-lab-1

## El proceso empírico y su límite, sin detalles técnicos

Glivenko-Cantelli dice que $D_n\to0$; la escala del error es $1/\sqrt n$, como en el TCL. El objeto que se estudia es el **proceso empírico** (*empirical process*) $\sqrt n\,(\hat F_n(x)-F(x))$, una función aleatoria de $x$. Para cada $x$, el TCL dice que es asintóticamente $N(0,F(x)(1-F(x)))$, y para dos puntos $s\le t$ la covarianza es exacta para todo $n$:

$$
\operatorname{Cov}\big(\sqrt n\hat F_n(s),\sqrt n\hat F_n(t)\big)=E\big(\mathbf 1_{\{X\le s\}}\mathbf 1_{\{X\le t\}}\big)-F(s)F(t)=F(s)\big(1-F(t)\big),
$$

porque el producto de los indicadores es $\mathbf 1_{\{X\le s\}}$ y los términos con $i\ne j$ no aportan. Con $u=F(x)$, la covarianza es $\min(u,v)-uv$, la de un **puente browniano** (*Brownian bridge*) $\mathbb B(u)$, $0\le u\le1$: una trayectoria continua y aleatoria que empieza y termina en cero.

**Teorema 10.9** (Donsker). Si $F$ es continua, el proceso $\sqrt n(\hat F_n(x)-F(x))$ converge en distribución, como función aleatoria, a $\mathbb B(F(x))$. En particular,

$$
\sqrt n\,D_n\xrightarrow{d}\sup_{0\le u\le1}|\mathbb B(u)|,\qquad P\Big(\sup_u|\mathbb B(u)|\le x\Big)=1-2\sum_{k=1}^\infty(-1)^{k-1}e^{-2k^2x^2}.\tag{10.6}
$$

Se enuncia con su idea y su historia. Andréi Kolmogorov encontró en 1933 la ley límite de $\sqrt nD_n$, la **distribución de Kolmogorov** (*Kolmogorov distribution*), a mano, con ecuaciones en diferencias. Joseph Doob sugirió en 1949 que salía de un límite de procesos y Monroe Donsker lo demostró en 1952: la convergencia de las distribuciones finito-dimensionales es el TCL multivariante, y lo difícil es la **tensión** (*tightness*), que impide que las trayectorias oscilen sin control entre los puntos. El cuantil del 95 % de la distribución de Kolmogorov es $1{,}358$; de ahí sale la regla $D_n>1{,}358/\sqrt n$ para muestras grandes.

*Diagrama: **Cinco puentes.** Cinco trayectorias del proceso $\sqrt n(\hat G_n(u)-u)$ con $n=2000$ uniformes, simuladas con la semilla 2026, entre $u=0$ y $u=1$: todas salen de cero y vuelven a cero, y su dispersión es mayor en el centro, donde la varianza $u(1-u)$ vale $\frac14$. Dos líneas horizontales en $\pm1{,}358$, el cuantil del 95 % de la distribución de Kolmogorov: una trayectoria las cruza en uno de cada veinte casos.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-7))

## La prueba de Kolmogorov-Smirnov para una y dos muestras

Para $H_0:F=F_0$ con $F_0$ continua y totalmente especificada, la **prueba de Kolmogorov-Smirnov** (KS, *Kolmogorov-Smirnov test*) usa $D_n=\sup_x|\hat F_n(x)-F_0(x)|$ y rechaza si es grande. Lo notable es que su distribución bajo $H_0$ es la misma para toda $F_0$ continua.

**Teorema 10.10** (la KS es libre de distribución). Si $F_0$ es continua y $X_1,\dots,X_n$ son IID con distribución $F_0$, entonces $D_n$ tiene la misma distribución que $\sup_{0<u<1}|\hat G_n(u)-u|$, donde $\hat G_n$ es la función de distribución empírica de $n$ uniformes en $(0,1)$ independientes.

La idea: $U_i=F_0(X_i)$ son uniformes, y $F_0$ lleva la escalera de los $X$ a la de los $U$ sin cambiar las distancias verticales.

**Demostración · [Teorema 10.10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#inf10-libre).** Por la transformada integral, $U_i=F_0(X_i)$ son IID $U(0,1)$. Si $X_i\le x$, entonces $U_i\le F_0(x)$ porque $F_0$ es creciente. El recíproco falla solo si $X_i>x$ y $F_0(X_i)=F_0(x)$, es decir, si $X_i$ cae en un intervalo donde $F_0$ es constante; esos intervalos son a lo sumo numerables y cada uno tiene probabilidad cero, así que casi seguro ningún dato cae en ellos. Entonces, casi seguro, $\{X_i\le x\}=\{U_i\le F_0(x)\}$ para todo $x$ e $i$, y $\hat F_n(x)=\hat G_n(F_0(x))$. Así

$$
D_n=\sup_x\big|\hat G_n(F_0(x))-F_0(x)\big|=\sup_{0<u<1}|\hat G_n(u)-u| ,
$$

porque $F_0$ es continua, con límites 0 y 1, y por el teorema del valor intermedio toma todos los valores de $(0,1)$. $\blacksquare$

∎

*Diagrama: **Por qué la KS no depende del modelo, y por qué Lilliefors sí.** Una cadena: los datos $X_i$ con $F_0$ continua; $U_i=F_0(X_i)$ uniformes; $\hat F_n(x)=\hat G_n(F_0(x))$; el supremo en $x$ es el supremo en $u$: la distribución de $D_n$ es la de $n$ uniformes, una tabla para todos los modelos. Abajo, una rama cortada: si $F_0$ se ajusta con los mismos datos, $U_i=\hat F(X_i)$ ya no son uniformes independientes, y la tabla deja de valer.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-8))

En la práctica, $D_n$ se calcula con los datos ordenados: si $u_{(i)}=F_0(X_{(i)})$, entonces $D_n=\max_i\max\big(\frac in-u_{(i)},\,u_{(i)}-\frac{i-1}n\big)$, porque entre dos datos la escalera es constante y $F_0$ crece, así que la mayor distancia ocurre justo antes o justo en un salto (ejercicio 10.5).

**Ejemplo 10.11** (las baterías contra la exponencial de media 1200). Con $F_0(x)=1-e^{-x/1200}$, la mayor distancia ocurre en $X_{(19)}=1058$: $F_0(1058)=0{,}586$ y la escalera, justo antes del salto, vale $18/40=0{,}45$. Así $D_{40}=0{,}136$. El valor crítico exacto del 5 % es $0{,}210$ (la aproximación $1{,}358/\sqrt{40}$ da $0{,}215$) y el valor p exacto, $0{,}414$: no hay evidencia contra la exponencial de media 1200.

> **Laboratorio interactivo: Predice la D de Kolmogorov-Smirnov: mira la escalera empírica, marca el punto donde crees que se aleja más de la curva teórica y compruébalo**
>
> Elige de dónde salen los 12 datos (de la misma exponencial de media 1200 que se prueba, de una normal o de una exponencial de media 2000), mira la escalera contra la curva de $H_0$ y apuesta: toca la gráfica o mueve el deslizador para marcar el $x$ donde crees que está la mayor distancia vertical. Después pulsa «Revelar»: aparece el segmento de $D_n$, su valor, el valor p y cuánto se alejó tu apuesta. «Otra muestra» cambia la semilla.
>
> Toca la gráfica o mueve el deslizador para apostar dónde la escalera se aleja más, en vertical, de la curva. Ojo: la mayor distancia ocurre siempre justo en un escalón, arriba o abajo de él.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-lab-4

La versión de dos muestras compara dos escaleras: $D_{m,n}=\sup_x|\hat F_m(x)-\hat G_n(x)|$, con $H_0$: las dos muestras vienen de la misma $F$ continua. Bajo $H_0$, los datos juntos son IID, y cualquier orden de las etiquetas es igual de probable; la distribución de $D_{m,n}$ depende solo de $m$ y $n$, y se calcula exacta por conteo o con la distribución de Kolmogorov y el tamaño efectivo $mn/(m+n)$.

**Ejemplo 10.12** (los dos turnos). Las 12 baterías del turno de mañana y las 10 del de noche dan $D=0{,}417$, alcanzado en $x=1191$: ahí la escalera de la noche ya llegó a 1 y la de la mañana está en $7/12=0{,}583$. El valor p exacto es $0{,}234$. La prueba $t$ de Welch del [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) daba $0{,}052$ y Mann-Whitney ([cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html)) $0{,}081$: la KS mira toda la distribución a la vez y gasta su potencia en diferencias de forma, así que contra un corrimiento puro es menos potente que las pruebas pensadas para él.

*Diagrama: **Dos escaleras.** Las funciones de distribución empíricas de los turnos de mañana (12 baterías, azul) y de noche (10 baterías, naranja), entre 0 y 6000 horas. La de la noche sube mucho antes: sus diez baterías duraron menos de 1200 horas. Una flecha vertical en $x=1191$ marca la mayor distancia, $D=0{,}417$, entre $0{,}583$ y $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-9))

## Parámetros estimados: la corrección de Lilliefors

La KS supone $F_0$ totalmente especificada. Casi siempre se quiere probar una familia: «¿son normales?», sin decir con qué media. La tentación es estimar $\bar x$ y $s$ y aplicar la KS a $N(\bar x,s^2)$. Es un error: la normal ajustada se acercó a los datos usando los mismos datos, así que $D_n$ sale más chica que si $F_0$ estuviera fija, y la tabla de Kolmogorov da valores p demasiado grandes.

**Proposición 10.13** (la distribución con parámetros estimados no depende de los parámetros). Sea $X_i=\mu+\sigma Z_i$ con $Z_i$ IID $N(0,1)$, y $\tilde D_n=\sup_x\big|\hat F_n(x)-\Phi\big((x-\bar X)/S\big)\big|$. Entonces $\tilde D_n$ es la misma función de $(Z_1,\dots,Z_n)$ para todo $\mu$ y $\sigma>0$: su distribución depende de $n$ y de que la familia sea normal, pero no de $\mu$ ni de $\sigma$.

**Demostración · [Proposición 10.13](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#inf10-lilliefors).** Con $x=\mu+\sigma z$, $\hat F^X_n(\mu+\sigma z)=\hat F^Z_n(z)$, $\bar X=\mu+\sigma\bar Z$ y $S_X=\sigma S_Z$, de modo que $(x-\bar X)/S_X=(z-\bar Z)/S_Z$. Como $z\mapsto\mu+\sigma z$ recorre toda la recta, el supremo en $x$ es el supremo en $z$ de $|\hat F^Z_n(z)-\Phi((z-\bar Z)/S_Z)|$, que solo depende de los $Z_i$. $\blacksquare$

∎

Hubert Lilliefors calculó en 1967, por simulación, la tabla de $\tilde D_n$ para la normal, y en 1969 la de la exponencial con la media estimada; el mismo argumento vale para toda familia de posición y escala. La **prueba de Lilliefors** (*Lilliefors test*) usa el mismo estadístico con esa tabla. Para $n=40$, el valor crítico del 5 % para la normal es $0{,}139$ (con 20 000 simulaciones, semilla 2026), frente al $0{,}210$ de la KS ingenua.

**Ejemplo 10.14** (¿son normales las 40 baterías?). Las duraciones son asimétricas (coeficiente $1{,}05$): no deberían parecer normales. Contra $N(1231{,}35;\ 963{,}41^2)$, $\tilde D=0{,}148$. La KS ingenua da $p=0{,}312$ y no ve nada. Con la tabla de Lilliefors, $p=0{,}026$: se rechaza la normalidad al 5 %. Contra la exponencial con la media estimada, $\tilde D=0{,}127$ y el Lilliefors exponencial da $p=0{,}285$: la exponencial sigue en pie.

*Diagrama: **Dos tablas para el mismo estadístico.** Las densidades simuladas de $D_{40}$ bajo $H_0$: la de Kolmogorov, con $F_0$ fija (curva gris, centrada cerca de $0{,}13$), y la de Lilliefors, con la media y la desviación estimadas (curva azul, corrida a la izquierda, cerca de $0{,}10$). Los cuantiles del 95 %, $0{,}210$ y $0{,}139$, marcados. Una línea vertical en el valor de las baterías, $0{,}148$: por debajo del crítico de Kolmogorov, por encima del de Lilliefors.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#10-diagrama-10))

### Práctica (en la terminal): Kolmogorov-Smirnov ingenua contra Lilliefors

Vas a probar la normalidad de las 40 baterías con `scipy.stats.kstest` usando la media y la desviación estimadas, y con `statsmodels.stats.diagnostic.lilliefors`; después repetirás las dos pruebas en 2000 muestras simuladas para ver con qué frecuencia rechaza cada una. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `lilliefors_baterias.py` y ejecútalo con `python lilliefors_baterias.py`. La simulación tarda unos segundos.

```
"""Kolmogorov-Smirnov con parámetros estimados (ingenua) contra Lilliefors, con las 40 baterías y en simulación.

Uso: python lilliefors_baterias.py
"""
import numpy as np
from scipy import stats
from statsmodels.stats.diagnostic import lilliefors

x = np.array([179, 1519, 515, 824, 1173, 1282, 1542, 22, 1094, 761, 2027, 3338, 1647, 538, 201, 659, 333, 1120, 436, 1261,
              3712, 569, 1058, 67, 1543, 1440, 971, 2280, 479, 3131, 1190, 1120, 701, 1369, 429, 2247, 3201, 193, 2837, 246])

m, s = x.mean(), x.std(ddof=1)
ks = stats.kstest(x, stats.norm(m, s).cdf)          # ingenua: la normal se ajustó con los mismos datos
d, p_lil = lilliefors(x, dist="norm")
print(f"Las 40 baterias contra la normal: D = {ks.statistic:.4f}, p KS ingenua = {ks.pvalue:.3f}, p Lilliefors = {p_lil:.3f}")
d_e, p_e = lilliefors(x, dist="exp")
print(f"Contra la exponencial con la media estimada: D = {d_e:.4f}, p Lilliefors = {p_e:.3f}")

rng = np.random.default_rng(2026)
for nombre, generar in [("normales (H0 cierta)", lambda: rng.normal(1200, 300, 40)),
                        ("exponenciales (H0 falsa)", lambda: rng.exponential(1200, 40))]:
    rech_ks = rech_lil = 0
    for _ in range(2000):
        y = generar()
        rech_ks += stats.kstest(y, stats.norm(y.mean(), y.std(ddof=1)).cdf).pvalue < 0.05
        rech_lil += lilliefors(y, dist="norm")[1] < 0.05
    print(f"2000 muestras {nombre:25s}: rechaza la KS ingenua {rech_ks / 2000:.3f}, Lilliefors {rech_lil / 2000:.3f}")
```

2. Mira la salida. En esta máquina fue:

```
Las 40 baterias contra la normal: D = 0.1482, p KS ingenua = 0.312, p Lilliefors = 0.026
Contra la exponencial con la media estimada: D = 0.1265, p Lilliefors = 0.285
2000 muestras normales (H0 cierta)     : rechaza la KS ingenua 0.001, Lilliefors 0.047
2000 muestras exponenciales (H0 falsa) : rechaza la KS ingenua 0.237, Lilliefors 0.900
```

**Qué observar:** con las mismas $D=0{,}148$, la KS ingenua da $p=0{,}312$ y Lilliefors $0{,}026$: solo la segunda detecta que las baterías no son normales. En la simulación, con datos normales la KS ingenua rechaza en el $0{,}1\,\%$ de las muestras, no en el 5 % que promete, y Lilliefors en el $4{,}7\,\%$; con datos exponenciales, que no son normales, la ingenua rechaza solo el $23{,}7\,\%$ de las veces y Lilliefors el $90\,\%$. Estimar los parámetros no es un detalle: cambia la tabla.

> **En la práctica.** **Escaleras en los datos de producción.** `scipy.stats.ecdf` da la función de distribución empírica con su banda de confianza, `scipy.stats.kstest` y `scipy.stats.ks_2samp` las pruebas de una y dos muestras, con valores p exactos para muestras chicas, y `statsmodels.stats.diagnostic.lilliefors` la corrección para la normal y la exponencial; en R son `ecdf`, `ks.test` y el paquete *nortest*. Para probar normalidad, la prueba de Shapiro-Wilk (`scipy.stats.shapiro`) suele ser más potente que Lilliefors: con las 40 baterías da $p=0{,}0015$. En confiabilidad, la vida B10 de los rodamientos, que la norma 281 de la ISO (*International Organization for Standardization*, la organización internacional de normalización) llama $L_{10}$, y la vida en ciclos de las baterías se informan como cuantiles bajos, con cotas como la de la segunda sección cuando no se quiere suponer un modelo de Weibull. En aprendizaje automático, las herramientas de monitoreo de modelos en producción, como la biblioteca de código abierto Evidently, usan la KS de dos muestras para detectar la **deriva de los datos** (*data drift*): comparan la distribución de cada variable de entrada en producción con la del entrenamiento.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Con $X_i$ exponenciales de media $\theta$, demuestra que $X_{(1)}$ es exponencial de media $\theta/n$. Calcula $P(X_{(1)}\le22)$ con $n=40$ y $\theta=1200$.

**Pista.** $P(X_{(1)}>x)=P(\text{todos}>x)$.

**Solución.** $P(X_{(1)}>x)=(e^{-x/\theta})^n=e^{-nx/\theta}$: exponencial de media $\theta/n$. Con los datos, $1-e^{-22\cdot40/1200}=1-e^{-0{,}733}=0{,}520$.

**Ejercicio 10.2** ★☆☆. Calcula la cobertura exacta del intervalo $(X_{(13)},X_{(28)})$ para la mediana con $n=40$ y di cuál es con las baterías.

**Pista.** Es $P(13\le B\le27)$ con $B\sim\text{Bin}(40;\frac12)$.

**Solución.** $P(13\le B\le27)=1-2P(B\le12)=0{,}9834$. Con las baterías, $(X_{(13)},X_{(28)})=(569;\ 1440)$.

**Ejercicio 10.3** ★★☆. Demuestra que si $U_1,\dots,U_n$ son uniformes en $(0,1)$, entonces $E(U_{(k)})=k/(n+1)$, y deduce que $E\big(F(X_{(k)})\big)=k/(n+1)$ para toda $F$ continua.

**Pista.** $U_{(k)}\sim\text{Beta}(k,n-k+1)$ y la media de una $\text{Beta}(a,b)$ es $a/(a+b)$.

**Solución.** Por [(10.2)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-k) con $F(u)=u$ y $f=1$, la densidad es $\frac{n!}{(k-1)!(n-k)!}u^{k-1}(1-u)^{n-k}$, la de $\text{Beta}(k,n-k+1)$, con media $\frac k{n+1}$. Como $F$ es continua y creciente, $F(X_{(k)})$ es el $k$-ésimo menor de los $F(X_i)$, que son uniformes: $F(X_{(k)})=U_{(k)}$. Es la base de las posiciones de graficación $k/(n+1)$ de los gráficos de probabilidad.

**Ejercicio 10.4** ★★☆. Demuestra que si $F$ no es continua, $P(X_{(r)}\le\xi_p\le X_{(s)})\ge\sum_{j=r}^{s-1}\binom nj p^j(1-p)^{n-j}$ para el cuantil $\xi_p=F^{-1}(p)$.

**Pista.** Compara $B=\#\{X_i\le\xi_p\}$, con probabilidad de éxito $F(\xi_p)\ge p$, y $B'=\#\{X_i<\xi_p\}$, con $F(\xi_p^-)\le p$.

**Solución.** $\{X_{(r)}\le\xi_p\}=\{B\ge r\}$ y $\{X_{(s)}\ge\xi_p\}=\{B'\le s-1\}$. Como $B$ es binomial con $p_1=F(\xi_p)\ge p$, $P(B\ge r)$ es al menos la de una $\text{Bin}(n,p)$; como $B'$ es binomial con $p_2\le p$, $P(B'\le s-1)$ también lo es. Además $B'\le B$. Acoplando las dos con una sola uniforme por dato ($X_i=F^{-1}(V_i)$), $B'\le W\le B$ con $W=\#\{V_i\le p\}\sim\text{Bin}(n,p)$, y $\{r\le W\le s-1\}\subseteq\{B\ge r,\,B'\le s-1\}$. La probabilidad de la izquierda es la suma.

**Ejercicio 10.5** ★★☆. Demuestra que $D_n=\max_{1\le i\le n}\max\big(\frac in-F_0(X_{(i)}),\,F_0(X_{(i)})-\frac{i-1}n\big)$ cuando $F_0$ es continua.

**Pista.** En $[X_{(i)},X_{(i+1)})$ la escalera vale $i/n$ y $F_0$ crece.

**Solución.** En $[X_{(i)},X_{(i+1)})$, $\hat F_n=i/n$ y $F_0$ crece de $F_0(X_{(i)})$ a $F_0(X_{(i+1)}^-)=F_0(X_{(i+1)})$. El mayor valor de $\hat F_n-F_0$ ahí es $i/n-F_0(X_{(i)})$, y el de $F_0-\hat F_n$ se acerca a $F_0(X_{(i+1)})-i/n$, que es el segundo término con el índice $i+1$. En $(-\infty,X_{(1)})$, $\hat F_n=0$ y $F_0<F_0(X_{(1)})$; en $[X_{(n)},\infty)$, $\hat F_n=1\ge F_0$. Juntando, el supremo es el máximo de la fórmula.

**Ejercicio 10.6** ★★☆. Para la vida B10 de la fábrica, ¿qué estadístico de orden da una cota inferior del 95 % con $n=100$ baterías?

**Pista.** El mayor $r$ con $P(B\ge r)\ge0{,}95$, $B\sim\text{Bin}(100;\,0{,}1)$.

**Solución.** $P(B\ge5)=0{,}976$ y $P(B\ge6)=0{,}942$: la cota es $X_{(5)}$. Con 40 baterías solo servía el mínimo; con 100 se puede dejar fuera a las cuatro peores.

**Ejercicio 10.7** ★★★. Calcula la varianza asintótica de la mediana muestral para la normal $N(\mu,\sigma^2)$ y para la exponencial de media $\theta$, y compárala con la de la media muestral.

**Pista.** Usa [(10.5)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-asint) con $p=\frac12$: en la normal $f(\mu)=1/(\sigma\sqrt{2\pi})$; en la exponencial, $f(\theta\log2)=1/(2\theta)$.

**Solución.** Normal: $\frac{1/4}{1/(2\pi\sigma^2)}=\frac{\pi\sigma^2}2$, contra $\sigma^2$ de la media: eficiencia relativa $2/\pi=0{,}637$. Exponencial: $\frac{1/4}{1/(4\theta^2)}=\theta^2$, igual que la media: eficiencia relativa 1. En la exponencial, la asimetría perjudica a la media tanto como la escasez de datos cerca del centro perjudica a la mediana.

**Ejercicio 10.8** ★★★. Con $n$ uniformes en $(0,1)$, demuestra que el rango $R=U_{(n)}-U_{(1)}$ sigue una $\text{Beta}(n-1,2)$.

**Pista.** Usa [(10.3)](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html#eq:inf10-par) con $i=1$, $j=n$ y cambia a $(U_{(1)},R)$.

**Solución.** La densidad conjunta de $(U_{(1)},U_{(n)})$ es $n(n-1)(y-x)^{n-2}$ en $0<x<y<1$. Con $r=y-x$ (jacobiano 1), es $n(n-1)r^{n-2}$ en $0<x<1-r$. Integrando $x$ de 0 a $1-r$: $n(n-1)r^{n-2}(1-r)$, la densidad de $\text{Beta}(n-1,2)$.

**Ejercicio 10.9** ★★★. El máximo de las 40 baterías es 3712 horas. Con $\theta=1200$, calcula $P(X_{(40)}\le3712)$ y la media de $X_{(40)}$. ¿Es raro el máximo observado?

**Pista.** $P(X_{(n)}\le x)=F(x)^n$. Para la media, el máximo de $n$ exponenciales se escribe como suma de exponenciales independientes de medias $\theta/n,\theta/(n-1),\dots,\theta$ (los espaciamientos).

**Solución.** $(1-e^{-3712/1200})^{40}=0{,}156$. La media es $\theta\sum_{k=1}^{40}\frac1k=1200\cdot4{,}2785=5134$ horas. El máximo observado está en la cola baja de su distribución, pero con probabilidad $0{,}156$ no es raro.

## Con la IA

### Prompt para la IA: Elige el intervalo de un cuantil

```
Te voy a dar un tamaño de muestra, un cuantil (por ejemplo, el 10 % o el 90 %) y un nivel. Calcula conmigo, paso a paso con la binomial, los índices $r$ y $s$ del intervalo libre de distribución y su cobertura exacta, y dime si conviene un intervalo de dos lados o una cota de un lado. Después compáralo con el intervalo que da un modelo de Weibull ajustado.
```

### Prompt para la IA: ¿KS o Lilliefors?

```
Te voy a describir una prueba de normalidad que hice (cómo estimé los parámetros y qué función usé). Dime si usé la tabla correcta, explícame por qué la KS con parámetros estimados es conservadora y propón una simulación de 10 líneas en Python que lo muestre.
```

## La idea clave

Ordenar la muestra convierte preguntas sobre datos en preguntas de conteo: el $k$-ésimo dato ordenado queda por debajo de $x$ cuando al menos $k$ datos lo hacen, y ese número es binomial. De ahí salen la densidad de $X_{(k)}$, que con uniformes es una beta, y un intervalo para cualquier cuantil, $(X_{(r)},X_{(s)})$, cuyo nivel es una suma binomial que no depende de la población. El cuantil muestral es asintóticamente normal con varianza $p(1-p)/(nf(\xi_p)^2)$. La función de distribución empírica converge uniformemente a la verdadera (Glivenko-Cantelli), su error a escala $\sqrt n$ es un puente browniano (Donsker) y la mayor distancia, la de Kolmogorov-Smirnov, tiene la misma distribución para toda $F_0$ continua, porque $F_0(X)$ es uniforme. Si los parámetros se estiman con los mismos datos, esa tabla ya no vale y se usa la de Lilliefors. **La muestra ordenada es una estimación de toda la distribución, y su error se controla sin suponer el modelo.**

## Pruébate

### Pruébate

- **¿Qué distribución tiene $U_{(k)}$ con $n$ uniformes?**
  Respuesta: $\text{Beta}(k,n-k+1)$, con media $k/(n+1)$.
- **¿Por qué el intervalo $(X_{(r)},X_{(s)})$ para la mediana no depende de la población?**
  Respuesta: Porque el número de datos por debajo de la mediana es $\text{Bin}(n,\frac12)$ para toda $F$ continua.
- **¿Cuál es el intervalo del 95 % para la mediana de las 40 baterías y su cobertura exacta?**
  Respuesta: $(X_{(14)},X_{(27)})=(659;\ 1369)$, con $0{,}9615$.
- **¿Qué controla la varianza asintótica de un cuantil muestral?**
  Respuesta: $p(1-p)$ dividido por la densidad al cuadrado en el cuantil: donde hay pocos datos, el cuantil se estima mal.
- **¿Por qué la distribución de la KS no depende de $F_0$?**
  Respuesta: Porque $F_0(X_i)$ son uniformes y $\hat F_n(x)=\hat G_n(F_0(x))$: $D_n$ es la misma función de $n$ uniformes.
- **¿Qué pasa si se usa la tabla de Kolmogorov con la media y la varianza estimadas?**
  Respuesta: Los valores p salen demasiado grandes y la prueba casi nunca rechaza; hay que usar la tabla de Lilliefors.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la prueba de Anderson-Darling y por qué pesa más las colas que la de Kolmogorov-Smirnov?
   Pista: busca «Anderson-Darling test tail weighting» y `scipy.stats.anderson`.
2. ¿Qué es un intervalo de tolerancia no paramétrico y en qué se diferencia de un intervalo de confianza para un cuantil?
   Pista: busca «nonparametric tolerance interval Wilks 1941».
3. ¿Qué son las posiciones de graficación de Hazen, Weibull y Blom en los gráficos de probabilidad, y cuál conviene a cada distribución?
   Pista: busca «plotting positions Blom Hazen Weibull probability plot».
4. ¿Qué es la prueba de Cramér-von Mises y cómo se escribe como una integral del proceso empírico al cuadrado?
   Pista: busca «Cramér-von Mises criterion empirical process».
5. ¿Qué dice la teoría de valores extremos (Fisher-Tippett-Gnedenko) sobre la distribución del máximo de muchos datos?
   Pista: busca «Fisher–Tippett–Gnedenko theorem generalized extreme value».

## Para saber más

### Para saber más

- [Order statistic](https://en.wikipedia.org/wiki/Order_statistic) · las densidades, la relación con la beta y los intervalos para cuantiles, en inglés
- [Empirical distribution function](https://en.wikipedia.org/wiki/Empirical_distribution_function) · propiedades, Glivenko-Cantelli, DKW y Donsker, en inglés
- [Kolmogorov–Smirnov test](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test) · la prueba de una y dos muestras y la distribución de Kolmogorov, en inglés
- [Lilliefors test](https://en.wikipedia.org/wiki/Lilliefors_test) · la corrección para parámetros estimados, en inglés
- [scipy.stats.ecdf](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ecdf.html) · la función de distribución empírica con su banda de confianza en SciPy, en inglés
- [statsmodels lilliefors](https://www.statsmodels.org/stable/generated/statsmodels.stats.diagnostic.lilliefors.html) · la prueba de Lilliefors para la normal y la exponencial, en inglés
- [Kolmogorov-Smirnov goodness-of-fit test](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35g.htm) · la prueba en el manual de ingeniería estadística del NIST (National Institute of Standards and Technology, el instituto de normas de Estados Unidos), en inglés

---

# Pruebas de rangos y de rachas

*Si se cambia cada duración por su puesto en la fila, del más corto al más largo, se pierde algo de información y se gana una libertad enorme: bajo la hipótesis nula, todos los órdenes posibles tienen la misma probabilidad, sea cual sea la distribución de la vida de las baterías. Este capítulo demuestra ese hecho y construye con él la prueba de los signos, la de rangos con signo de Wilcoxon, la de Wilcoxon-Mann-Whitney, la de Kruskal-Wallis, las correlaciones de Spearman y de Kendall y la prueba de rachas, con sus medias, sus varianzas y su distribución exacta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html.

El material de Matemática está en proceso de curado: puede tener errores.

La prueba $t$ del [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) supone normalidad, y las duraciones de las baterías son exponenciales: muy asimétricas y con colas largas. El [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html) mostró que los estadísticos de orden dan intervalos para los cuantiles sin suponer ninguna distribución. Este capítulo sigue esa línea: las pruebas usan solo el **orden** de los datos, y por eso su nivel es exacto para cualquier distribución continua. Se usan la binomial y las combinaciones de [Probabilidad cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) y el teorema central del límite de [Probabilidades avanzadas cap. 8](https://aaramirez.github.io/mate-probabilidades-avanzadas/08-teorema-central-del-limite.html).

## Por qué los rangos son libres de distribución bajo H₀

> **Imagínalo así.** En una carrera de 22 corredores, el cronómetro de la meta se rompe y solo se anota el orden de llegada. Si todos los corredores fueran igual de buenos, cualquier orden sería igual de probable, rápida o lenta que haya sido la carrera. Si los doce de un club llegan casi todos adelante, el orden solo ya es evidencia contra la igualdad. Las pruebas de rangos razonan así: ignoran los tiempos y miran los puestos.

**Definición 11.1** (rango). Sean $x_1,\dots,x_N$ números distintos. El **rango** (*rank*) de $x_i$ es su puesto en la muestra ordenada,

$$
r_i=\sum_{j=1}^N\mathbf 1\{x_j\le x_i\}.
$$

El vector de rangos $r=(r_1,\dots,r_N)$ es una permutación de $\{1,\dots,N\}$. Si hay valores repetidos (**empates**, *ties*), cada uno recibe el promedio de los puestos que ocupan: el **rango medio** (*midrank*).

Por ejemplo, para $(1173,\,22,\,1542)$ los rangos son $(2,1,3)$. Un contraejemplo de la definición sin empates: en las 40 baterías el valor 1120 aparece dos veces, en los puestos 21 y 22, y cada copia recibe el rango medio $21{,}5$.

**Lema 11.2** (sin empates casi seguramente). Si $X_1,\dots,X_N$ son independientes con funciones de distribución continuas, $P(X_i=X_j)=0$ para $i\ne j$.

**Demostración · [Lema 11.2](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-sin-empates).** Por la independencia y el teorema de Fubini, $P(X_i=X_j)=\int P(X_j=x)\,dF_i(x)$. Como $F_j$ es continua, $P(X_j=x)=F_j(x)-F_j(x^-)=0$ para todo $x$, y la integral vale $0$. $\blacksquare$

∎

**Teorema 11.3** (los rangos son uniformes sobre las permutaciones). Si $X_1,\dots,X_N$ son i.i.d. con función de distribución continua $F$, el vector de rangos $R$ es uniforme sobre las $N!$ permutaciones: $P(R=r)=1/N!$ para cada permutación $r$, cualquiera que sea $F$.

La idea: permutar las variables no cambia su distribución conjunta, y permutarlas permuta los rangos; luego todas las permutaciones tienen la misma probabilidad.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-uniforme).** Sea $\pi$ una permutación de $\{1,\dots,N\}$ y $Y_i=X_{\pi(i)}$. Como las $X_i$ son i.i.d., la distribución conjunta de $(Y_1,\dots,Y_N)$ es el producto $F\otimes\dots\otimes F$, la misma que la de $X$. El rango de $Y_i$ es

$$
\sum_j\mathbf 1\{Y_j\le Y_i\}=\sum_j\mathbf 1\{X_{\pi(j)}\le X_{\pi(i)}\}=R_{\pi(i)},
$$

porque $j\mapsto\pi(j)$ recorre todos los índices. Así el vector de rangos de $Y$ es $R\circ\pi$, y como $Y$ y $X$ tienen la misma distribución, $R\circ\pi$ y $R$ también. Para una permutación fija $r$,

$$
P(R=r)=P(R\circ\pi=r)=P(R=r\circ\pi^{-1}).
$$

Cuando $\pi$ recorre todas las permutaciones, $r\circ\pi^{-1}$ también: todas las $N!$ permutaciones tienen la misma probabilidad. Por el [Lema 11.2](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-sin-empates), $R$ es una permutación con probabilidad 1, así que esas $N!$ probabilidades suman 1 y cada una vale $1/N!$. $\blacksquare$

∎

La demostración solo usó que la distribución conjunta no cambia al permutar las variables, la **intercambiabilidad** (*exchangeability*). Ninguna cuenta depende de $F$: por eso se dice que un estadístico que depende de los datos solo por $R$ es **libre de distribución** (*distribution-free*) bajo $H_0$.

*Diagrama: **Tres datos, seis órdenes igual de probables.** Arriba, tres muestras de tres duraciones sacadas de poblaciones muy distintas (exponencial, normal, uniforme). Abajo, las seis permutaciones de $(1,2,3)$, cada una en una caja con probabilidad $1/6$. Flechas de cada muestra a su vector de rangos. La distribución de la población cambia los valores, no la probabilidad de cada orden.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-1))

**Corolario 11.4** (momentos de los puntajes de rango). Sean $a(1),\dots,a(N)$ números fijos (**puntajes**, *scores*), $\bar a=\frac1N\sum_k a(k)$ y $\sigma_a^2=\frac1N\sum_k(a(k)-\bar a)^2$. Bajo las hipótesis del [Teorema 11.3](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-uniforme), para $i\ne j$,

$$
E\,a(R_i)=\bar a,\qquad\operatorname{Var}a(R_i)=\sigma_a^2,\qquad\operatorname{Cov}\bigl(a(R_i),a(R_j)\bigr)=-\frac{\sigma_a^2}{N-1}.\tag{11.1}
$$

Con $a(k)=k$: $E R_i=\frac{N+1}2$, $\operatorname{Var}R_i=\frac{N^2-1}{12}$ y $\operatorname{Cov}(R_i,R_j)=-\frac{N+1}{12}$.

**Demostración · [Corolario 11.4](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-momentos).** Hay $(N-1)!$ permutaciones con $r_i=k$, así que $P(R_i=k)=1/N$: $R_i$ es uniforme en $\{1,\dots,N\}$, y $a(R_i)$ toma cada valor $a(k)$ con probabilidad $1/N$, lo que da la media y la varianza. Para la covarianza, $\sum_i a(R_i)=\sum_k a(k)$ es constante, luego tiene varianza cero:

$$
0=\operatorname{Var}\sum_i a(R_i)=N\sigma_a^2+N(N-1)\operatorname{Cov}\bigl(a(R_1),a(R_2)\bigr),
$$

porque por simetría todas las covarianzas son iguales. Despejando sale la fórmula. Con $a(k)=k$, $\bar a=\frac{N+1}2$ y $\sigma_a^2=\frac{(N+1)(2N+1)}6-\frac{(N+1)^2}4=\frac{N^2-1}{12}$. $\blacksquare$

∎

**Observación 11.5** (La fábrica). Las baterías de dos turnos se probaron en el banco de vida acelerada: 12 del turno de mañana y 10 del de noche, $N=22$. Si el turno no importa ($H_0$), las 22 duraciones son i.i.d. y los rangos de las 12 de la mañana forman un subconjunto de $\{1,\dots,22\}$ elegido al azar: cada uno de los $\binom{22}{12}=646\,646$ subconjuntos tiene la misma probabilidad. Esa es toda la distribución nula que necesitan las pruebas de este capítulo.

## Una muestra: la prueba de los signos y la de rangos con signo de Wilcoxon

La pregunta más simple sobre la vida de las baterías es si su mediana es un valor dado $m_0$. Si la media es 1200 h y la vida es exponencial, la mediana es $1200\log2=831{,}8$ h.

**Proposición 11.6** (prueba de los signos). Sean $X_1,\dots,X_n$ i.i.d. con distribución continua de mediana $m$, y $S=\#\{i:X_i>m_0\}$. Si $H_0:m=m_0$ es cierta, $S\sim\text{Bin}(n,\tfrac12)$, cualquiera que sea la distribución.

**Demostración · [Proposición 11.6](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-signos).** Los indicadores $\mathbf 1\{X_i>m_0\}$ son independientes, y cada uno vale 1 con probabilidad $1-F(m_0)=\tfrac12$, por ser $m_0$ la mediana de una $F$ continua. Su suma es binomial. $\blacksquare$

∎

La **prueba de los signos** (*sign test*) rechaza $H_0$ cuando $S$ está lejos de $n/2$. Es la prueba más antigua que se conoce: John Arbuthnot la usó en 1710 con los bautizos de Londres, donde nacieron más varones que mujeres en 82 años seguidos.

**Ejemplo 11.7** (la mediana de las 40 baterías). De las 40 baterías, 23 duraron más de $831{,}8$ h. Con $S\sim\text{Bin}(40;\tfrac12)$, el valor p bilateral es $0{,}430$: los datos no contradicen la mediana $831{,}8$.

La prueba de los signos y el intervalo libre de distribución para la mediana del [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html) son la misma cosa vista de dos lados.

**Proposición 11.8** (los signos y el intervalo de cuantiles). La prueba bilateral de los signos que rechaza cuando $S\le k-1$ o $S\ge n-k+1$ no rechaza $m_0$ si y solo si $X_{(k)}\le m_0<X_{(n-k+1)}$. Su nivel es $2P(\text{Bin}(n,\tfrac12)\le k-1)$, y el conjunto de valores no rechazados es el intervalo $[X_{(k)},X_{(n-k+1)})$, con cobertura $1-2P(\text{Bin}(n,\tfrac12)\le k-1)$.

**Demostración · [Proposición 11.8](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-dualidad-signos).** $S\ge k$ si y solo si al menos $k$ observaciones superan a $m_0$, es decir, si la $k$-ésima más grande, $X_{(n-k+1)}$, supera a $m_0$. Del mismo modo, $S\le n-k$ si y solo si al menos $k$ observaciones son $\le m_0$, es decir, $X_{(k)}\le m_0$. No rechazar es $k\le S\le n-k$, que equivale a las dos condiciones. El nivel es la probabilidad binomial de las dos colas, iguales por simetría, y la cobertura sale de la dualidad del [cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html). $\blacksquare$

∎

Con $n=40$ y $k=14$, la prueba rechaza si $S\le13$ o $S\ge27$, con nivel $2\cdot0{,}0192=0{,}0385$, y el intervalo es $[659;\,1369)$, con cobertura $0{,}9615$: el del cap. 10.

*Diagrama: **La prueba de los signos y el intervalo de la mediana.** Las 40 duraciones ordenadas como puntos sobre una recta de 0 a 3800 h. Una ventana sombreada va de $X_{(14)}=659$ a $X_{(27)}=1369$. Tres candidatos a mediana: $m_0=831{,}8$, dentro de la ventana, con $S=23$ puntos a su derecha (no se rechaza); $m_0=600$, con $S=27$ (se rechaza), y $m_0=1500$, con $S=12$ (se rechaza). Debajo, la masa $\text{Bin}(40;\tfrac12)$ con las colas $S\le13$ y $S\ge27$ en otro color.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-2))

La prueba de los signos tira mucha información: solo mira de qué lado cae cada dato. Si además la distribución es **simétrica** alrededor de $m_0$, también se puede usar qué tan lejos cae.

**Definición 11.9** (estadístico de rangos con signo). Sean $D_i=X_i-m_0$ y $R_i^+$ el rango de $|D_i|$ entre $|D_1|,\dots,|D_n|$. El **estadístico de rangos con signo de Wilcoxon** (*Wilcoxon signed-rank statistic*) es $W^+=\sum_i R_i^+\,\mathbf 1\{D_i>0\}$, la suma de los rangos de las diferencias positivas.

**Teorema 11.10** (distribución nula de los rangos con signo). Si $X_1,\dots,X_n$ son i.i.d. con distribución continua y simétrica alrededor de $m_0$, entonces $W^+$ tiene la misma distribución que $\sum_{k=1}^n k\,B_k$, con $B_1,\dots,B_n$ i.i.d. Bernoulli$(\tfrac12)$. En consecuencia,

$$
E\,W^+=\frac{n(n+1)}4,\qquad\operatorname{Var}W^+=\frac{n(n+1)(2n+1)}{24},\qquad P(W^+=w)=\frac{c_n(w)}{2^n},\tag{11.2}
$$

donde $c_n(w)$ es el número de subconjuntos de $\{1,\dots,n\}$ que suman $w$, el coeficiente de $t^w$ en $\prod_{k=1}^n(1+t^k)$.

La idea: por la simetría, el signo de cada diferencia es una moneda equilibrada independiente de su tamaño; el rango $k$ entra en la suma si su moneda sale cara.

**Demostración · [Teorema 11.10](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-wilcoxon-signo-dist).** Sea $\varepsilon_i=\mathbf 1\{D_i>0\}$. Por la simetría y la continuidad, para $t>0$, $P(D_i>0,\,|D_i|\le t)=P(0<D_i\le t)=\tfrac12P(|D_i|\le t)$, así que $\varepsilon_i$ es Bernoulli$(\tfrac12)$ e independiente de $|D_i|$. Como los pares $(\varepsilon_i,|D_i|)$ son independientes entre sí, el vector $(\varepsilon_1,\dots,\varepsilon_n)$ es independiente de $(|D_1|,\dots,|D_n|)$. Sea $i_k$ el índice de la diferencia con rango $k$, una función de los $|D_i|$, y $B_k=\varepsilon_{i_k}$. Condicionando a los $|D_i|$, $(B_1,\dots,B_n)$ es una reordenación fija de $n$ variables Bernoulli$(\tfrac12)$ i.i.d., luego es i.i.d. Bernoulli$(\tfrac12)$, y esa distribución no depende de la condición. Como $W^+=\sum_k k\,B_k$, salen la media $\sum_k k/2$ y la varianza $\sum_k k^2/4$, con $\sum k=\frac{n(n+1)}2$ y $\sum k^2=\frac{n(n+1)(2n+1)}6$. Cada patrón $(B_1,\dots,B_n)$ tiene probabilidad $2^{-n}$, y $W^+=w$ cuando el conjunto $\{k:B_k=1\}$ suma $w$. $\blacksquare$

∎

Frank Wilcoxon, un químico industrial que estudiaba insecticidas y fungicidas, publicó esta prueba y la de dos muestras en una nota de cuatro páginas en 1945.

> **Laboratorio interactivo: La distribución exacta de Wilcoxon construida: con n pequeño, enumera los 2ⁿ patrones de signos y mira cómo se arma el histograma de la suma de rangos**
>
> Elige $n$ entre 3 y 16. Pulsa «Agregar patrones» para recorrer los $2^n$ patrones de signos en orden: cada uno muestra qué rangos llevan signo positivo y suma su $W^+$ al histograma, que al final es la distribución exacta $c_n(w)/2^n$. La normal con media $n(n+1)/4$ y varianza $n(n+1)(2n+1)/24$ va encima. Mueve el valor observado $w$: la lectura da $P(W^+\le w)$ exacta y la aproximación normal con corrección por continuidad.
>
> Cada patrón dice qué rangos llevan signo positivo (en verde). Bajo H₀ los 2ⁿ patrones son igual de probables, así que el histograma completo es la distribución exacta de W⁺.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-lab-4

**Ejemplo 11.11** (la autonomía de una carga). Las 20 baterías del ciclo de autonomía tienen media $11{,}645$ h y la nominal es $12$. Las diferencias $x_i-12$ tienen solo 5 positivas, con rangos $3{,}5$, $18$, $3{,}5$, $11$ y $15$ (hay un empate en $|0{,}10|$), así que $W^+=51$. Con $E\,W^+=105$ y $\operatorname{Var}W^+=717{,}5$, $z=(51-105)/26{,}79=-2{,}02$ y el valor p bilateral es $0{,}044$. La prueba de los signos ($S=5$ de 20) da $0{,}041$ y la $t$ del [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html), $0{,}037$: con datos normales, las tres coinciden.

*Diagrama: **Los rangos con signo de la autonomía.** Las 20 diferencias $x_i-12$ como puntos sobre una recta de $-2$ a $1{,}2$, con el cero marcado. Encima de cada punto, el rango de su valor absoluto: los 5 puntos a la derecha del cero, en verde, llevan los rangos $3{,}5$, $3{,}5$, $11$, $15$ y $18$; los 15 de la izquierda, en rojo, el resto. Al costado, $W^+=51$ frente a la media nula 105.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-3))

## Dos muestras: Wilcoxon-Mann-Whitney para corrimientos y pruebas para cambios en la dispersión

Sean $X_1,\dots,X_m$ i.i.d. con distribución $F$ e $Y_1,\dots,Y_n$ i.i.d. con $G$, independientes, y $N=m+n$. La hipótesis nula es $F=G$; la alternativa típica es un **corrimiento** (*shift*), $G(x)=F(x-\Delta)$ con $\Delta\ne0$.

**Definición 11.12** (Wilcoxon-Mann-Whitney). El **estadístico de suma de rangos de Wilcoxon** (*rank-sum*) es $W=\sum_{i=1}^mR_i$, la suma de los rangos de las $X$ en la muestra conjunta. El **estadístico de Mann-Whitney** es $U=\#\{(i,j):X_i>Y_j\}$, el número de pares en que la $X$ le gana a la $Y$.

**Proposición 11.13** (W y U son la misma prueba). Sin empates, $W=U+\frac{m(m+1)}2$.

**Demostración · [Proposición 11.13](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-w-u).** La $i$-ésima $X$ más chica, $X_{(i)}$, tiene en la muestra conjunta el rango $i+\#\{j:Y_j<X_{(i)}\}$: la superan en orden $i-1$ equis y las $Y$ más chicas que ella. Sumando sobre $i$, $W=\sum_{i=1}^mi+\sum_i\#\{j:Y_j<X_{(i)}\}=\frac{m(m+1)}2+U$. $\blacksquare$

∎

Henry Mann y Donald Whitney propusieron $U$ en 1947 y calcularon su distribución; Wilcoxon había propuesto $W$ en 1945. Por eso el nombre doble, Wilcoxon-Mann-Whitney, que se abrevia **WMW** (*Wilcoxon-Mann-Whitney test*).

**Teorema 11.14** (media y varianza de Wilcoxon y de Mann-Whitney). Si $F=G$ es continua, cada uno de los $\binom Nm$ conjuntos de rangos de las $X$ tiene probabilidad $1/\binom Nm$, y

$$
E\,W=\frac{m(N+1)}2,\qquad\operatorname{Var}W=\frac{mn(N+1)}{12},\qquad E\,U=\frac{mn}2,\qquad\operatorname{Var}U=\frac{mn(N+1)}{12}.\tag{11.3}
$$

**Demostración · [Teorema 11.14](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-wmw-momentos).** Bajo $H_0$ las $N$ variables son i.i.d. continuas, y por el [Teorema 11.3](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-uniforme) el vector de rangos es uniforme sobre las permutaciones; el conjunto $\{R_1,\dots,R_m\}$ es un subconjunto de tamaño $m$, y cada uno sale en el mismo número $m!\,n!$ de permutaciones. Por [(11.1)](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#eq:inf11-momentos) con $a(k)=k$,

$$
E\,W=m\,\frac{N+1}2,\qquad\operatorname{Var}W=m\,\frac{N^2-1}{12}-m(m-1)\frac{N+1}{12}=\frac{m(N+1)}{12}\bigl(N-1-(m-1)\bigr)=\frac{mn(N+1)}{12}.
$$

Como $U=W-\frac{m(m+1)}2$ difiere en una constante, $\operatorname{Var}U=\operatorname{Var}W$ y $E\,U=\frac{m(N+1)}2-\frac{m(m+1)}2=\frac{mn}2$. $\blacksquare$

∎

*Diagrama: **Dos turnos en una recta.** Las 22 duraciones en una escala logarítmica de 5 a 6000 h: arriba las 12 de la mañana (azules), abajo las 10 de la noche (naranjas), cada punto con su rango en la muestra conjunta. Los rangos de la mañana suman $W=165$; para un punto de la mañana, líneas finas hacia los puntos de la noche que quedan a su izquierda, los pares que cuenta $U=87$ de 120.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-4))

**Ejemplo 11.15** (mañana contra noche). Los rangos de la mañana suman $W=165$, luego $U=165-78=87$ de $mn=120$ pares. Bajo $H_0$, $E\,U=60$ y $\operatorname{Var}U=12\cdot10\cdot23/12=230$. Con la corrección por continuidad, $z=(87-60-0{,}5)/15{,}17=1{,}75$ y el valor p bilateral es $0{,}081$; el exacto, enumerando los $646\,646$ subconjuntos, es $0{,}080$. La prueba de Welch del [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) daba $0{,}052$. El cociente $U/(mn)=0{,}725$ estima $P(X>Y)$, la probabilidad de que una batería de la mañana dure más que una de la noche, y la mediana de las 120 diferencias $x_i-y_j$, el **estimador de Hodges-Lehmann** del corrimiento, vale $316{,}5$ h.

> **Laboratorio interactivo: Mann-Whitney visual: dos filas de puntos que arrastras; mira cómo cambian los rangos, el estadístico U y el valor p**
>
> Empiezan las dos filas de los turnos de la fábrica (12 de mañana arriba, 10 de noche abajo), en escala logarítmica. Arrastra cualquier punto a la izquierda o a la derecha, o mueve el deslizador que corre toda la fila de la noche. Los rangos se recalculan en vivo, las líneas cuentan los pares que gana la mañana, y la lectura da $W$, $U$, su media y su desviación nulas y el valor p bilateral normal con corrección por continuidad.
>
> Arrastra un punto a la izquierda o a la derecha (con el ratón o el dedo). El deslizador multiplica todas las duraciones de la noche: un corrimiento en escala logarítmica.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-lab-1

¿Cuánta potencia se pierde por usar solo los rangos? Menos de lo que se cree. La **eficiencia relativa asintótica** (*asymptotic relative efficiency*, ARE) de WMW frente a la $t$ es el cociente de los tamaños de muestra que necesitan las dos para la misma potencia: vale $3/\pi\approx0{,}955$ con datos normales, nunca baja de $0{,}864$ para corrimientos de una densidad simétrica (Hodges y Lehmann, 1956) y puede ser infinita con colas pesadas.

### Práctica (en la terminal): La potencia de la prueba t y la de Mann-Whitney

Vas a simular 4000 pares de muestras de 20 para cada corrimiento del segundo grupo, con datos normales y con datos $t$ de 2 grados de libertad, y a contar cuántas veces rechaza cada prueba al $5\,\%$. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `potencia_rangos.py` dentro de `inferencia`.

```
"""Potencia de la prueba t y de Mann-Whitney con datos normales y con colas pesadas (t con 2 gl).

Uso: python potencia_rangos.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

rng = np.random.default_rng(2026)
n, repeticiones, alfa = 20, 4000, 0.05             # 20 baterías por grupo
corrimientos = np.linspace(0, 1.5, 7)              # cuánto se corre el segundo grupo

def potencia(generar, delta):
    x = generar((repeticiones, n))
    y = generar((repeticiones, n)) + delta
    p_t = stats.ttest_ind(x, y, axis=1).pvalue
    p_mw = stats.mannwhitneyu(x, y, axis=1, alternative="two-sided").pvalue
    return np.mean(p_t < alfa), np.mean(p_mw < alfa)

poblaciones = {
    "normal": lambda forma: rng.standard_normal(forma),
    "t con 2 gl": lambda forma: rng.standard_t(2, forma),
}
fig, ejes = plt.subplots(1, 2, figsize=(11, 4), sharey=True)
for eje, (nombre, generar) in zip(ejes, poblaciones.items()):
    print(f"\nPoblación {nombre}: n = {n} por grupo, {repeticiones} repeticiones")
    print(" corrimiento   potencia t   potencia Mann-Whitney")
    pt, pmw = [], []
    for d in corrimientos:
        a, b = potencia(generar, d)
        pt.append(a); pmw.append(b)
        print(f"   {d:5.2f}       {a:7.3f}        {b:7.3f}")
    eje.plot(corrimientos, pt, "o-", label="prueba t")
    eje.plot(corrimientos, pmw, "s-", label="Mann-Whitney")
    eje.axhline(alfa, ls=":", color="gray")
    eje.set_title(nombre)
    eje.set_xlabel("corrimiento del segundo grupo")
ejes[0].set_ylabel("potencia (proporción de rechazos)")
ejes[0].legend()
plt.tight_layout()
plt.savefig("potencia_rangos.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python potencia_rangos.py
```

3. Mira las dos tablas y la figura `potencia_rangos.png`.

**Qué observar:** con datos normales la $t$ gana por poco en cada corrimiento (con $\Delta=0{,}75$, $0{,}641$ contra $0{,}618$), como predice la eficiencia $3/\pi$. Con la $t$ de 2 grados de libertad, que tiene varianza infinita, Mann-Whitney gana por mucho: con $\Delta=1$ rechaza el $56{,}3\,\%$ de las veces y la $t$ solo el $32{,}7\,\%$. En $\Delta=0$ las dos quedan cerca del $5\,\%$, pero la $t$ se vuelve conservadora con colas pesadas ($0{,}039$).

Si las dos poblaciones tienen la misma mediana y difieren en la **dispersión**, WMW no ve nada: los rangos de la muestra más dispersa caen en los dos extremos y su suma queda en el medio. Las pruebas de escala cambian los puntajes para premiar los extremos. La de **Siegel-Tukey** (1960) asigna el puntaje 1 al menor, 2 y 3 a los dos mayores, 4 y 5 a los dos menores siguientes, y así alternando hacia el centro, y aplica la suma de rangos de Wilcoxon a esos puntajes. La de **Ansari-Bradley** (1960) usa $a(k)=\min(k,\,N+1-k)$, la distancia al extremo más cercano. Las dos suponen medianas iguales o conocidas: si las medianas difieren, confunden posición con escala.

*Diagrama: **Puntajes para la dispersión.** Diez posiciones ordenadas de izquierda a derecha y, debajo, tres filas de puntajes: los rangos de Wilcoxon $1,2,\dots,10$; los de Siegel-Tukey $1,4,5,8,9,10,7,6,3,2$, que crecen hacia el centro, y los de Ansari-Bradley $1,2,3,4,5,5,4,3,2,1$. Barras de altura proporcional al puntaje muestran la forma: una rampa, una tienda y otra tienda.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-5))

**Ejemplo 11.16** (la dispersión de dos proveedores). Los proveedores A y C de celdas tienen medianas de autonomía casi iguales, $11{,}7$ y $11{,}9$ h. La prueba de Ansari-Bradley (`scipy.stats.ansari`) da el estadístico 35 y un valor p de $0{,}846$: nada indica que uno sea más irregular que el otro. Con los dos turnos no tendría sentido usarla, porque sus medianas son muy distintas.

## Estadísticos lineales de rangos y su distribución asintótica

Casi todas las pruebas de dos muestras del capítulo tienen la misma forma: una suma de puntajes de los rangos de una muestra.

**Definición 11.17** (estadístico lineal de rangos). Dados coeficientes $c_1,\dots,c_N$ y puntajes $a(1),\dots,a(N)$, el **estadístico lineal de rangos** (*linear rank statistic*) es $T=\sum_{i=1}^Nc_i\,a(R_i)$.

Con $c_i=1$ para las $X$ y $c_i=0$ para las $Y$ y $a(k)=k$, $T$ es la $W$ de Wilcoxon; con $a(k)=\min(k,N+1-k)$, la de Ansari-Bradley. Un contraejemplo: el estadístico de rachas de la última sección no es lineal, porque depende de qué rangos son vecinos.

**Teorema 11.18** (media y varianza de un estadístico lineal de rangos). Si el vector de rangos es uniforme sobre las permutaciones, con $\bar c=\frac1N\sum c_i$,

$$
E\,T=N\,\bar c\,\bar a,\qquad\operatorname{Var}T=\frac1{N-1}\sum_{i=1}^N(c_i-\bar c)^2\sum_{k=1}^N\bigl(a(k)-\bar a\bigr)^2.\tag{11.4}
$$

**Demostración · [Teorema 11.18](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-lineal-momentos).** La media sale de $E\,a(R_i)=\bar a$. Para la varianza, con [(11.1)](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#eq:inf11-momentos),

$$
\operatorname{Var}T=\sigma_a^2\sum_ic_i^2-\frac{\sigma_a^2}{N-1}\sum_{i\ne j}c_ic_j=\sigma_a^2\Bigl(\sum_ic_i^2-\frac{(\sum_ic_i)^2-\sum_ic_i^2}{N-1}\Bigr)=\frac{N\sigma_a^2}{N-1}\Bigl(\sum_ic_i^2-N\bar c^2\Bigr).
$$

Como $\sum_ic_i^2-N\bar c^2=\sum_i(c_i-\bar c)^2$ y $N\sigma_a^2=\sum_k(a(k)-\bar a)^2$, queda [(11.4)](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#eq:inf11-lineal). $\blacksquare$

∎

*Diagrama: **Un solo teorema detrás de todas las pruebas de rangos.** Arriba, la caja «rangos uniformes sobre las permutaciones bajo $H_0$». De ella baja «momentos de los puntajes: media $\bar a$, varianza $\sigma_a^2$, covarianza $-\sigma_a^2/(N-1)$», y de ahí «media y varianza de $T=\sum c_ia(R_i)$». Abajo, cuatro hojas con sus $c$ y sus $a$: Wilcoxon-Mann-Whitney (indicador de muestra, $k$), Ansari-Bradley (indicador, distancia al extremo), Spearman ($c_i=i$, $k$) y Kruskal-Wallis (un indicador por grupo, $k$). Al costado, Hájek: con la condición de Noether, $T$ estandarizado es asintóticamente normal.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-6))

La distribución exacta de $T$ se obtiene enumerando permutaciones, o con recurrencias como la de Mann y Whitney. Para muestras grandes se usa la normal.

**Teorema 11.19** (normalidad asintótica de los estadísticos lineales de rangos). Si los puntajes son $a_N(k)=\varphi\bigl(k/(N+1)\bigr)$ con $\varphi$ no constante y de cuadrado integrable en $(0,1)$, y los coeficientes cumplen la **condición de Noether** $\max_i(c_i-\bar c)^2\big/\sum_i(c_i-\bar c)^2\to0$, entonces bajo $H_0$

$$
\frac{T-E\,T}{\sqrt{\operatorname{Var}T}}\xrightarrow{d}N(0,1).
$$

Es el teorema de Jaroslav Hájek (1961), que culminó trabajos de Wald y Wolfowitz (1944) y de Noether (1949); está en el libro de Hájek y Šidák (1967). No se demuestra aquí: la demostración aproxima $T$ por una suma de variables independientes, $\sum c_i\varphi(U_i)$ con $U_i=F(X_i)$, y aplica el teorema central del límite (TCL, *central limit theorem*) de Lindeberg de [Probabilidades avanzadas cap. 8](https://aaramirez.github.io/mate-probabilidades-avanzadas/08-teorema-central-del-limite.html). Para WMW, la condición de Noether vale si $m/N$ se mantiene lejos de 0 y de 1.

¿Qué puntajes elegir? Para un corrimiento de una densidad $f$, la prueba de rangos localmente más potente usa $\varphi(u)=-f'(F^{-1}(u))/f(F^{-1}(u))$: con la logística sale Wilcoxon; con la normal, los puntajes de **van der Waerden** $\Phi^{-1}\bigl(k/(N+1)\bigr)$. Para un cambio de escala en la exponencial, el caso de la vida de las baterías, salen los puntajes de **Savage**, $a(k)=\sum_{j=N-k+1}^N1/j$, que son las esperanzas de los estadísticos de orden de una $\text{Exp}(1)$. Con los dos turnos, la prueba de Savage da $z=1{,}85$ y $p=0{,}065$ (normal), algo mejor que WMW: usa la forma de la familia sin dejar de ser exacta bajo $H_0$. En análisis de supervivencia, esa misma prueba con censura es la **prueba del logaritmo del rango** (*log-rank test*).

Con empates se usan rangos medios; la media no cambia, pero la varianza baja. Para WMW se multiplica por $1-\sum_g(t_g^3-t_g)/(N^3-N)$, donde $t_g$ es el tamaño de cada grupo de empatados.

## Varias muestras: Kruskal-Wallis

Con $k$ grupos de tamaños $n_1,\dots,n_k$ y $N=\sum n_j$, sea $\bar R_j$ el rango medio del grupo $j$ en la muestra conjunta. Si todos vienen de la misma distribución continua, cada $\bar R_j$ debería quedar cerca de $(N+1)/2$.

**Definición 11.20** (Kruskal-Wallis). El **estadístico de Kruskal-Wallis** es

$$
H=\frac{12}{N(N+1)}\sum_{j=1}^kn_j\Bigl(\bar R_j-\frac{N+1}2\Bigr)^2.\tag{11.5}
$$

Es el análisis de varianza (ANOVA, *analysis of variance*) del [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) hecho con los rangos en lugar de los datos: la suma de cuadrados entre grupos dividida por la varianza total de los rangos, $N(N+1)/12$. William Kruskal y W. Allen Wallis lo publicaron en 1952.

**Proposición 11.21** (la media de Kruskal-Wallis). Bajo $H_0$, $E\,H=k-1$, exactamente, para cualquier tamaño de los grupos.

**Demostración · [Proposición 11.21](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-kw-media).** $n_j\bar R_j$ es la suma de rangos del grupo $j$, un estadístico de Wilcoxon con $m=n_j$. Por el [Teorema 11.14](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-wmw-momentos), $E\bar R_j=\frac{N+1}2$ y $\operatorname{Var}\bar R_j=\frac{n_j(N-n_j)(N+1)}{12\,n_j^2}=\frac{(N-n_j)(N+1)}{12\,n_j}$. Luego

$$
E\,H=\frac{12}{N(N+1)}\sum_jn_j\frac{(N-n_j)(N+1)}{12\,n_j}=\frac1N\sum_j(N-n_j)=\frac{kN-N}N=k-1.\ \blacksquare
$$

∎

La media es la de una $\chi^2_{k-1}$, y eso no es casualidad: el vector de los $\sqrt{n_j}(\bar R_j-\frac{N+1}2)$, estandarizado, es asintóticamente normal con matriz de covarianza de proyección de rango $k-1$, y $H$ es su norma al cuadrado. Por la forma cuadrática de [Probabilidad cap. 16](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html), $H\xrightarrow{d}\chi^2_{k-1}$ cuando todos los $n_j\to\infty$ en proporción fija. Con $k=2$, $H$ es el cuadrado del $z$ de WMW sin corrección.

**Ejemplo 11.22** (tres proveedores de celdas). Con 8 celdas por proveedor y $N=24$, los rangos medios son $12{,}375$ (A), $15{,}0625$ (B) y $10{,}0625$ (C), frente a $12{,}5$ esperado. La fórmula da $H=0{,}16\,(0{,}0156+6{,}566+5{,}941)=2{,}004$; con la corrección por los tres empates dobles, $2{,}006$, y con la $\chi^2_2$ el valor p es $0{,}367$. El ANOVA daba $F=1{,}540$ y $p=0{,}238$. Ninguna de las dos ve diferencias entre los proveedores.

*Diagrama: **Kruskal-Wallis con tres proveedores.** Tres franjas horizontales, A, B y C, con las 24 autonomías como puntos sobre una escala común de 9,5 a 15 h; cada punto lleva su rango en la muestra conjunta. Una marca vertical en cada franja señala el rango medio (12,4; 15,1; 10,1) y una línea punteada común, el 12,5 esperado. Las distancias de las marcas a la línea son lo que suma $H$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-7))

## Correlación por rangos: Spearman y Kendall, con y sin empates

Con pares $(X_i,Y_i)$, $i=1,\dots,n$, la pregunta es si las dos variables están asociadas. La correlación de Pearson mide asociación lineal y la mueve un solo punto. Las de rangos miden asociación **monótona**.

**Definición 11.23** (correlación de Spearman). Sean $R_i$ el rango de $X_i$ entre las $X$ y $S_i$ el de $Y_i$ entre las $Y$. El **coeficiente de Spearman** $r_s$ es la correlación de Pearson de los pares $(R_i,S_i)$.

**Proposición 11.24** (la fórmula con las diferencias de rangos). Sin empates, con $d_i=R_i-S_i$, $\displaystyle r_s=1-\frac{6\sum_id_i^2}{n(n^2-1)}$.

**Demostración · [Proposición 11.24](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-spearman-d).** Los dos vectores de rangos son permutaciones de $\{1,\dots,n\}$, así que tienen la misma media $\frac{n+1}2$ y la misma suma de cuadrados centrada $Q=\sum_k(k-\frac{n+1}2)^2=\frac{n(n^2-1)}{12}$. Con $\tilde R_i=R_i-\frac{n+1}2$ y $\tilde S_i$ igual, $\sum d_i^2=\sum(\tilde R_i-\tilde S_i)^2=2Q-2\sum\tilde R_i\tilde S_i$, y entonces $r_s=\frac{\sum\tilde R_i\tilde S_i}{Q}=1-\frac{\sum d_i^2}{2Q}=1-\frac{6\sum d_i^2}{n(n^2-1)}$. $\blacksquare$

∎

**Proposición 11.25** (Spearman bajo independencia). Si las $X$ son independientes de las $Y$ y las dos son continuas, $E\,r_s=0$ y $\operatorname{Var}r_s=\frac1{n-1}$.

**Demostración · [Proposición 11.25](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-spearman-nula).** Reordena los pares por las $X$, de modo que $R_i=i$. Por la independencia, los rangos $S_i$ de las $Y$ en ese orden siguen siendo uniformes sobre las permutaciones. Entonces $Q\,r_s=\sum_i\tilde i\,\tilde S_i$ es un estadístico lineal de rangos con $c_i=i-\frac{n+1}2$ y $a(k)=k-\frac{n+1}2$, con $\bar c=\bar a=0$. Por el [Teorema 11.18](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-lineal-momentos), su media es 0 y su varianza $\frac1{n-1}Q\cdot Q$, así que $\operatorname{Var}r_s=\frac{Q^2}{(n-1)Q^2}=\frac1{n-1}$. $\blacksquare$

∎

**Definición 11.26** (tau de Kendall). Un par de observaciones $i<j$ es **concordante** si $(X_i-X_j)(Y_i-Y_j)>0$ y **discordante** si es $<0$. Con $C$ concordantes y $D$ discordantes, $\tau=\frac{C-D}{\binom n2}$.

Bajo independencia, $E\tau=0$ y $\operatorname{Var}\tau=\frac{2(2n+5)}{9n(n-1)}$ (Kendall, 1938); la cuenta usa que $D$ es el número de inversiones de una permutación al azar. Con empates se usan rangos medios en Spearman y, en Kendall, la versión $\tau_b$, que divide $C-D$ por $\sqrt{(\binom n2-T_x)(\binom n2-T_y)}$, con $T_x$ y $T_y$ los pares empatados en cada variable; es la que da `scipy.stats.kendalltau` por omisión.

**Ejemplo 11.27** (temperatura del banco y vida). En los 15 pares de temperatura y vida, Pearson da $r=-0{,}395$ ($p=0{,}145$), Spearman $r_s=-0{,}229$ ($p=0{,}412$) y Kendall, con 43 pares concordantes, 61 discordantes y uno empatado en la temperatura, $\tau_b=-0{,}172$ ($p=0{,}372$). La aproximación normal de Spearman, $z=r_s\sqrt{n-1}=-0{,}86$, da $p=0{,}39$. Casi todo el Pearson viene de un punto: la batería probada a $21{,}2\,^\circ$C, la más fría, duró 2518 h, la que más. Sin ella, Pearson baja a $-0{,}001$; Spearman, a $-0{,}051$.

*Diagrama: **La misma nube, en valores y en rangos.** Dos paneles lado a lado. A la izquierda, la vida contra la temperatura de los 15 pares, con el punto (21,2; 2518) marcado aparte y la recta de mínimos cuadrados que ese punto inclina: $r=-0{,}395$. A la derecha, los rangos $(R_i,S_i)$ en una cuadrícula de 15 por 15, donde el mismo punto es solo la esquina (1; 15) y la nube no tiene dirección: $r_s=-0{,}229$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-8))

> **Laboratorio interactivo: Spearman contra Pearson: arrastra un punto atípico en la nube de duración contra temperatura y mira cuál de las dos correlaciones se rompe**
>
> Empiezan los 15 pares de la fábrica. Arrastra el punto marcado (o cualquier otro) hacia arriba, abajo o a los lados. La gráfica de la izquierda muestra los valores con la recta de mínimos cuadrados y la de la derecha, los rangos. La lectura da $r$ de Pearson, $r_s$ de Spearman y $\tau$ de Kendall con sus valores p y cuánto cambió cada una desde el inicio.
>
> Izquierda: los valores, con la recta de mínimos cuadrados. Derecha: los rangos. Arrastra el punto naranja hacia arriba hasta 6000 h: en valores se vuelve gigante; en rangos nunca pasa de 15.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-lab-3

## Rachas: la prueba de aleatoriedad y la de Wald-Wolfowitz para dos muestras

En la línea de producción se anota cada batería que sale como buena (B) o mala (M). Si las malas aparecen al azar, deberían estar desparramadas; si una falla de la máquina produce varias seguidas, se amontonan. La **racha** (*run*) es un bloque máximo de símbolos iguales: `BBBBBBBMMMMBBBBBBBMM` tiene 4.

**Teorema 11.28** (distribución exacta del número de rachas). Sea una sucesión de $n_1$ símbolos A y $n_2$ símbolos B, $N=n_1+n_2$, con los $\binom N{n_1}$ órdenes igual de probables, y $R$ su número de rachas. Para $k\ge1$,

$$
P(R=2k)=\frac{2\binom{n_1-1}{k-1}\binom{n_2-1}{k-1}}{\binom N{n_1}},\qquad P(R=2k+1)=\frac{\binom{n_1-1}{k}\binom{n_2-1}{k-1}+\binom{n_1-1}{k-1}\binom{n_2-1}{k}}{\binom N{n_1}}.\tag{11.6}
$$

Además, $E\,R=1+\dfrac{2n_1n_2}N$ y $\operatorname{Var}R=\dfrac{2n_1n_2(2n_1n_2-N)}{N^2(N-1)}$.

La idea: un orden con $r_1$ rachas de A y $r_2$ de B queda determinado por el símbolo con que empieza y por cómo se reparten los A en $r_1$ bloques no vacíos y los B en $r_2$.

**Demostración · [Teorema 11.28](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-rachas).** Repartir $n$ objetos iguales en $r$ bloques ordenados no vacíos es elegir $r-1$ de los $n-1$ huecos entre ellos: hay $\binom{n-1}{r-1}$ maneras. Las rachas alternan, así que $|r_1-r_2|\le1$. Si $R=2k$, hay $k$ rachas de cada símbolo, y la sucesión puede empezar con A o con B: $2\binom{n_1-1}{k-1}\binom{n_2-1}{k-1}$ órdenes. Si $R=2k+1$, o hay $k+1$ rachas de A y $k$ de B (empieza y termina en A) o al revés, lo que da el numerador de la segunda fórmula. Cada orden corresponde a una sola de esas elecciones, y todos tienen probabilidad $1/\binom N{n_1}$.

Para la media, $R=1+\sum_{i=1}^{N-1}I_i$, donde $I_i=1$ si los lugares $i$ e $i+1$ tienen símbolos distintos. Por la simetría, $P(I_i=1)=2\frac{n_1}N\frac{n_2}{N-1}$, y sumando los $N-1$ términos, $E\,R=1+\frac{2n_1n_2}N$. La varianza sale con los mismos indicadores ([Ejercicio 11.7](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-ejr-rachas-var)). $\blacksquare$

∎

Abraham Wald y Jacob Wolfowitz usaron las rachas en 1940 para comparar dos muestras, y probaron que $R$ estandarizado es asintóticamente normal cuando $n_1/N$ tiene un límite en $(0,1)$.

**Ejemplo 11.29** (las malas vienen juntas). La sucesión `BBBBBBBMMMMBBBBBBBMM` tiene $n_1=14$ buenas, $n_2=6$ malas y $R=4$ rachas, cuando se esperan $E\,R=1+168/20=9{,}4$. Con [(11.6)](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#eq:inf11-rachas), $P(R\le4)=0{,}0039$: muy pocas rachas para ser azar, las malas se amontonan. En cambio, las 40 baterías del banco, marcadas en el orden de prueba con $+$ o $-$ según superen o no su mediana, tienen 23 rachas frente a 21 esperadas y desviación $3{,}12$: nada sospechoso en el orden.

> **Laboratorio interactivo: La racha sospechosa: escribe una sucesión de baterías buenas y malas y mira si la prueba de rachas cree que es al azar**
>
> Toca cada casilla para cambiarla de buena a mala, escribe la sucesión en el campo de texto o usa los botones de ejemplo (amontonada, alternada, al azar con semilla 2026). Las rachas se pintan como bloques, y la gráfica muestra la distribución exacta del número de rachas para tus $n_1$ y $n_2$, con tu $R$ marcado. La lectura da $E\,R$, $\operatorname{Var}R$ y los valores p exactos de pocas y de demasiadas rachas: también una sucesión demasiado alternada es sospechosa.
>
> Cada racha empieza donde cambia el símbolo (se ve con un espacio entre casillas). Pocas rachas: las malas se amontonan. Demasiadas: se alternan con una regularidad que el azar tampoco da.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-lab-2

La **prueba de Wald-Wolfowitz** para dos muestras junta las dos, las ordena y marca cada dato con su muestra; pocas rachas indican que las distribuciones difieren. Con los turnos, la sucesión ordenada es `NNNMMNNMMNNMMMNNNMMMMM` (N noche, M mañana): $R=8$ frente a $E\,R=11{,}9$, con $P(R\le8)=0{,}067$. Detecta cualquier diferencia entre $F$ y $G$, pero tiene poca potencia para un corrimiento: WMW es mejor para eso.

*Diagrama: **Las rachas de los dos turnos.** Arriba, las 22 duraciones ordenadas como casillas, azules las de la mañana y naranjas las de la noche, con las 8 rachas encerradas en marcos. Abajo, la distribución exacta de $R$ con $n_1=12$ y $n_2=10$, en barras de 2 a 21, con las barras $R\le8$ sombreadas (suman $0{,}067$) y la media $11{,}9$ marcada.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-9))

*Diagrama: **¿Qué prueba usar para comparar posiciones?** Un diagrama de decisión. ¿Una muestra, dos o más? Con una (o pares, sobre las diferencias): si es normal, $t$; si es simétrica, Wilcoxon de rangos con signo; si no, signos. Con dos independientes: si son normales y de varianzas iguales, Student; normales con varianzas distintas, Welch; si no, Wilcoxon-Mann-Whitney (o Savage para escalas exponenciales). Con tres o más: ANOVA si son normales con la misma varianza; si no, Kruskal-Wallis. A un costado, ¿la pregunta es la dispersión? Ansari-Bradley o Siegel-Tukey, con medianas iguales. ¿Es el orden en el tiempo? Rachas.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#11-diagrama-10))

> **En la práctica.** **Rangos en el software y en las pruebas A/B.** En Python, `scipy.stats` tiene `binomtest` (signos), `wilcoxon`, `mannwhitneyu` (exacta para muestras chicas sin empates), `ansari`, `kruskal`, `spearmanr`, `kendalltau` y `false_discovery_control` para muchas pruebas a la vez; en R, `wilcox.test`, `kruskal.test`, `ansari.test` y `cor.test(method = "spearman")`. En las pruebas A/B de productos digitales, métricas como el ingreso por usuario tienen colas largas y muchos ceros, y Mann-Whitney es una alternativa común a la $t$; plataformas de código abierto como GrowthBook dejan elegir el método. En ensayos clínicos, la prueba del logaritmo del rango compara supervivencias, y en el control de procesos, las rachas alrededor de la línea central de un gráfico de control son una de las reglas para detectar que el proceso se salió de control ([Muestreo y control de calidad](https://aaramirez.github.io/mate-muestreo/temario.html)).

## Ejercicios

**Ejercicio 11.1** ★☆☆. Con las 40 baterías, haz la prueba de los signos de $H_0$: mediana $=1200$ h. ¿Cuántas superan 1200 y qué dice el intervalo $[659;\,1369)$?

**Pista.** Cuenta en la lista ordenada del [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html): 1190 es la vigésima cuarta.

**Solución.** Superan 1200 las 16 últimas, $S=16$. Como $14\le16\le26$, no se rechaza al nivel $0{,}0385$; equivalentemente, $1200\in[659;\,1369)$. El valor p bilateral exacto es $2P(S\le16)=0{,}268$.

**Ejercicio 11.2** ★☆☆. Con $n=4$, escribe la distribución exacta de $W^+$ y calcula $P(W^+\le1)$.

**Pista.** Desarrolla $(1+t)(1+t^2)(1+t^3)(1+t^4)$.

**Solución.** El producto es $1+t+t^2+2t^3+2t^4+2t^5+2t^6+2t^7+t^8+t^9+t^{10}$: $W^+$ toma los valores $0$ a $10$ con masas $(1,1,1,2,2,2,2,2,1,1,1)/16$. $P(W^+\le1)=2/16=0{,}125$: con $n=4$ ninguna prueba bilateral al $5\,\%$ puede rechazar.

**Ejercicio 11.3** ★☆☆. Con los turnos de la fábrica, calcula $U$ para la noche (pares en que la noche le gana a la mañana) y comprueba que $U_{\text{mañana}}+U_{\text{noche}}=mn$.

**Pista.** La suma de rangos de la noche es $253-165$.

**Solución.** $W_{\text{noche}}=88$ y $U_{\text{noche}}=88-55=33$. $87+33=120=12\cdot10$: cada par lo gana uno de los dos, porque no hay empates.

**Ejercicio 11.4** ★★☆. Arbuthnot vio 82 años seguidos con más bautizos de varones. Si cada año fuera una moneda equilibrada, ¿cuál es el valor p unilateral de la prueba de los signos?

**Pista.** $S=82$ de $n=82$.

**Solución.** $P(S=82)=2^{-82}\approx2{,}07\cdot10^{-25}$. Arbuthnot concluyó que no era azar; hoy se sabe que nacen unos 105 varones por cada 100 mujeres.

**Ejercicio 11.5** ★★☆. Demuestra que con $k=2$ grupos, $H=\dfrac{(W-E\,W)^2}{\operatorname{Var}W}$, donde $W$ es la suma de rangos del primer grupo.

**Pista.** Usa $n_1(\bar R_1-\frac{N+1}2)+n_2(\bar R_2-\frac{N+1}2)=0$.

**Solución.** Sea $D=n_1(\bar R_1-\frac{N+1}2)=W-E\,W$; entonces $n_2(\bar R_2-\frac{N+1}2)=-D$ y $\sum_jn_j(\bar R_j-\frac{N+1}2)^2=D^2(\frac1{n_1}+\frac1{n_2})=D^2\frac N{n_1n_2}$. Así $H=\frac{12}{N(N+1)}\cdot\frac{N D^2}{n_1n_2}=\frac{D^2}{n_1n_2(N+1)/12}=\frac{(W-E\,W)^2}{\operatorname{Var}W}$.

**Ejercicio 11.6** ★★☆. Demuestra que $E\,U=mn\,P(X>Y)$ aunque $F\ne G$, y que bajo $H_0$ continua $P(X>Y)=\tfrac12$.

**Pista.** $U$ es una suma de $mn$ indicadores con la misma distribución.

**Solución.** $U=\sum_{i,j}\mathbf 1\{X_i>Y_j\}$ y cada indicador tiene esperanza $P(X>Y)$. Si $F=G$ continua, $P(X>Y)=P(Y>X)$ por simetría y $P(X=Y)=0$ por el [Lema 11.2](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-sin-empates), así que cada una vale $\tfrac12$. Por eso $U/(mn)$ estima $P(X>Y)$, y la prueba WMW es, en el fondo, una prueba de $P(X>Y)=\tfrac12$.

**Ejercicio 11.7** ★★★. Demuestra la fórmula de $\operatorname{Var}R$ del [Teorema 11.28](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html#inf11-rachas) con los indicadores $I_i$.

**Pista.** Calcula $P(I_i=I_{i+1}=1)$ (los lugares $i,i+1,i+2$ alternan) y, para $|i-j|\ge2$, $P(I_i=I_j=1)$ (dos pares disjuntos, cada uno mixto).

**Solución.** Sea $p=\frac{2n_1n_2}{N(N-1)}$. Para vecinos, $P(I_iI_{i+1}=1)=\frac{n_1n_2(n_1-1)+n_2n_1(n_2-1)}{N(N-1)(N-2)}=\frac{n_1n_2}{N(N-1)}$; hay $N-2$ pares vecinos. Para $|i-j|\ge2$, $P(I_iI_j=1)=\frac{4n_1n_2(n_1-1)(n_2-1)}{N(N-1)(N-2)(N-3)}$; hay $(N-2)(N-3)$ pares ordenados así. Entonces $\operatorname{Var}R=(N-1)p(1-p)+2(N-2)\bigl(\frac{n_1n_2}{N(N-1)}-p^2\bigr)+(N-2)(N-3)\bigl(\frac{4n_1n_2(n_1-1)(n_2-1)}{N(N-1)(N-2)(N-3)}-p^2\bigr)$, y al simplificar queda $\frac{2n_1n_2(2n_1n_2-N)}{N^2(N-1)}$. Con $n_1=n_2=20$ da $9{,}74$.

**Ejercicio 11.8** ★★★. Demuestra que los puntajes de Savage $a(k)=\sum_{j=N-k+1}^N1/j$ suman $N$ y que $a(k)=E\,E_{(k)}$ para $E_1,\dots,E_N$ i.i.d. $\text{Exp}(1)$.

**Pista.** Para la esperanza, usa los espaciamientos de la exponencial del [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html): $E_{(k)}-E_{(k-1)}\sim\text{Exp}$ de tasa $N-k+1$.

**Solución.** Por la falta de memoria, $E_{(k)}=\sum_{i=1}^k\frac{Z_i}{N-i+1}$ con $Z_i$ i.i.d. $\text{Exp}(1)$, así que $E\,E_{(k)}=\sum_{i=1}^k\frac1{N-i+1}=\sum_{j=N-k+1}^N\frac1j=a(k)$. Luego $\sum_ka(k)=E\sum_kE_{(k)}=E\sum_iE_i=N$, y $\bar a=1$.

## Con la IA

### Prompt para la IA: ¿Qué prueba de rangos va aquí?

```
Dame seis situaciones de una fábrica (una muestra, pares antes y después, dos lotes, tres proveedores, dos variables medidas en las mismas piezas, una sucesión en el tiempo) sin decirme la prueba. Para cada una diré qué prueba de rangos usaría, qué supuesto necesita (continuidad, simetría, medianas iguales) y cuál sería su alternativa paramétrica. Corrígeme con un ejemplo numérico cuando me equivoque.
```

### Prompt para la IA: Revisa mi demostración

```
Te paso mi demostración de que la varianza de la suma de rangos de Wilcoxon es $mn(N+1)/12$. Revisa que use la uniformidad de los rangos bajo $H_0$, que la covarianza entre dos rangos sea negativa y esté bien calculada y que no suponga independencia entre los rangos. Señala el primer paso equivocado sin darme la demostración completa.
```

## La idea clave

Bajo la hipótesis nula de que todas las observaciones vienen de la misma distribución continua, el vector de rangos es uniforme sobre las permutaciones, y eso basta para calcular la distribución exacta de cualquier estadístico que dependa solo de los rangos: signos, rangos con signo, Wilcoxon-Mann-Whitney, Kruskal-Wallis, Spearman, Kendall y rachas. Sus medias y varianzas salen de un solo resultado sobre estadísticos lineales de rangos, y para muestras grandes la normal o la $\chi^2$ dan los valores p. Se pierde poca potencia frente a la $t$ con datos normales y se gana mucha con colas pesadas. **Si solo se usa el orden de los datos, la distribución del estadístico no depende de la población.**

## Pruébate

### Pruébate

- **¿Qué distribución tiene el vector de rangos bajo $H_0$ y qué se necesita para eso?**
  Respuesta: Uniforme sobre las $N!$ permutaciones; basta que las variables sean intercambiables (por ejemplo, i.i.d.) y continuas, para que no haya empates.
- **¿Cómo se relacionan la prueba de los signos y el intervalo $(X_{(k)},X_{(n-k+1)})$ del cap. 10?**
  Respuesta: Son duales: el intervalo es el conjunto de medianas $m_0$ que la prueba de los signos no rechaza.
- **¿Qué supuesto agrega Wilcoxon de rangos con signo a la prueba de los signos?**
  Respuesta: La simetría de la distribución alrededor de $m_0$.
- **¿Cuánto vale la varianza de $U$ con 12 y 10 datos?**
  Respuesta: $12\cdot10\cdot23/12=230$.
- **¿Qué estima $U/(mn)$?**
  Respuesta: La probabilidad de que una observación de la primera muestra supere a una de la segunda, $P(X>Y)$.
- **¿Por qué Pearson y Spearman difieren tanto en la temperatura y la vida?**
  Respuesta: Porque un solo punto (la batería más fría, que duró 2518 h) arrastra a Pearson; en rangos ese punto pesa como cualquier otro.
- **¿Qué indican muy pocas rachas en una sucesión de buenas y malas?**
  Respuesta: Que los símbolos se amontonan, como cuando una falla produce varias malas seguidas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las pruebas de Mood y de Fligner-Killeen para la escala, y en qué se diferencian de Ansari-Bradley?
   Pista: busca «Fligner-Killeen test of homogeneity of variances».
2. ¿Cómo se calcula de forma eficiente la distribución exacta de Mann-Whitney para muestras medianas?
   Pista: busca «Mann-Whitney exact distribution recursion» o el algoritmo de Streitberg y Röhmel.
3. ¿Qué es la prueba de Friedman y cuándo reemplaza a Kruskal-Wallis?
   Pista: busca «Friedman test randomized block design ranks».
4. ¿Qué es el estimador de Hodges-Lehmann y cómo se construye su intervalo de confianza a partir de la prueba de Wilcoxon?
   Pista: busca «Hodges-Lehmann estimator confidence interval Walsh averages».
5. ¿Qué son la prueba de Jonckheere-Terpstra y la de Page para alternativas ordenadas?
   Pista: busca «Jonckheere-Terpstra test ordered alternatives».

## Para saber más

### Para saber más

- [Mann–Whitney U test](https://en.wikipedia.org/wiki/Mann%E2%80%93Whitney_U_test) · definición, relación con P(X>Y), distribución y eficiencia, en inglés
- [Wilcoxon signed-rank test](https://en.wikipedia.org/wiki/Wilcoxon_signed-rank_test) · la prueba de una muestra, con empates y ceros, en inglés
- [Wald–Wolfowitz runs test](https://en.wikipedia.org/wiki/Wald%E2%80%93Wolfowitz_runs_test) · la distribución de las rachas y sus usos, en inglés
- [scipy.stats.mannwhitneyu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.mannwhitneyu.html) · documentación de SciPy, con los métodos exacto y asintótico, en inglés
- [Kruskal–Wallis test](https://en.wikipedia.org/wiki/Kruskal%E2%80%93Wallis_test) · el estadístico, la corrección por empates y la aproximación χ², en inglés

---

# Remuestreo: permutaciones y *bootstrap*

*¿Cuál es el error estándar de la mediana de 40 duraciones exponenciales? ¿Y el intervalo de confianza de un cociente de medianas? Para muchas preguntas no hay fórmula, o la que hay supone un modelo en el que no se confía. El remuestreo responde con la computadora: barajar las etiquetas de dos grupos fabrica la distribución nula de cualquier estadístico, y muestrear la muestra con reemplazo fabrica su distribución muestral. Este capítulo demuestra que la prueba de permutación tiene nivel exacto, construye el *bootstrap* de Efron con sus errores estándar y sus intervalos percentil, básico y BCa, muestra dos casos en que falla y cierra el curso con una guía para elegir entre la fórmula, el modelo asintótico y el remuestreo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/12-remuestreo.html.

El material de Matemática está en proceso de curado: puede tener errores.

Todo el curso ha buscado la distribución muestral de un estadístico: la de $\bar X$ en el [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html), la del estimador de máxima verosimilitud (EMV, *maximum likelihood estimator*) en el [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html), la de un pivote en el [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html), la de los rangos en el [cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html). Siempre con lápiz: una cuenta exacta en un modelo o un límite cuando $n\to\infty$. Este capítulo la obtiene de otra manera, **simulando con los datos mismos**. Se usan la distribución empírica $\hat F_n$ del [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html), la dualidad entre pruebas e intervalos del [cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html) y la multinomial de [Probabilidad cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html).

## Las pruebas de aleatorización de Fisher: permutar las etiquetas

> **Imagínalo así.** Tienes 22 cartas con un número cada una, 12 con el dorso azul y 10 con el dorso rojo, y las azules suman más. ¿Es el color o es suerte? Si el color no importa, los números se repartieron entre los dorsos como al barajar. Entonces baraja: reparte los mismos 22 números al azar en 12 azules y 10 rojas, muchas veces, y mira qué tan seguido las azules superan a las rojas por tanto como en el reparto original. Si casi nunca, el color importa.

Ronald Fisher describió el razonamiento en *The Design of Experiments* (1935) con una señora que decía distinguir si en su taza se había servido primero la leche o el té, y Edwin Pitman lo desarrolló en 1937 para comparar medias sin suponer normalidad. Es una **prueba de permutación** (*permutation test*) o **de aleatorización** (*randomization test*).

**Definición 12.1** (prueba de permutación). Sean $z=(z_1,\dots,z_N)$ los datos, $G$ un grupo finito de transformaciones de los datos, con $|G|=M$, y $T$ un estadístico en el que los valores grandes son evidencia contra $H_0$. El **valor p de permutación** es

$$
p(z)=\frac1M\,\#\{g\in G:\ T(gz)\ge T(z)\}.\tag{12.1}
$$

Para dos muestras, $z$ junta las $m$ observaciones de un grupo y las $n$ del otro, $G$ son las permutaciones de las $N=m+n$ posiciones y $T$, por ejemplo, la diferencia de medias entre las primeras $m$ posiciones y las últimas $n$. Como $T$ solo depende de qué valores caen en el primer grupo, basta recorrer los $\binom Nm$ repartos. Un contraejemplo de la condición de $G$: si el diseño apareó las baterías de dos en dos, barajar entre pares rompe el diseño, y el grupo correcto solo intercambia dentro de cada par (son los $2^n$ cambios de signo del [cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html)).

**Teorema 12.2** (validez exacta de la prueba de permutación). Si bajo $H_0$ la distribución de los datos $Z$ es invariante bajo $G$, es decir, $gZ$ tiene la misma distribución que $Z$ para cada $g\in G$, entonces $P_{H_0}\bigl(p(Z)\le\alpha\bigr)\le\alpha$ para todo $\alpha\in[0,1]$.

La idea: dentro de cada órbita $\{gz:g\in G\}$ a lo sumo una fracción $\alpha$ de los puntos tiene valor p menor o igual que $\alpha$, y bajo $H_0$ los datos caen en cualquier punto de su órbita con la misma probabilidad.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#inf12-validez).** **Paso 1: el valor p no cambia de referencia dentro de la órbita.** Para $g\in G$, como $G$ es un grupo, $\{hg:h\in G\}=G$, luego $p(gz)=\frac1M\#\{h:T(hz)\ge T(gz)\}$: todos los puntos de la órbita se comparan con la misma lista de valores $T(hz)$.

**Paso 2: conteo en la órbita.** Sea $A=\{g:p(gz)\le\alpha\}$. Si $g\in A$ y $T(g'z)\ge T(gz)$, entonces $p(g'z)\le p(gz)\le\alpha$ y $g'\in A$. Así, si $A$ no es vacío, $A=\{g:T(gz)\ge T(g^*z)\}$, donde $g^*$ es un elemento de $A$ con el menor valor de $T$, y por el paso 1, $p(g^*z)=|A|/M$. Como $p(g^*z)\le\alpha$, resulta $|A|\le\alpha M$.

**Paso 3: promedio.** Bajo $H_0$, $gZ$ y $Z$ tienen la misma distribución, luego

$$
P\bigl(p(Z)\le\alpha\bigr)=\frac1M\sum_{g\in G}P\bigl(p(gZ)\le\alpha\bigr)=E\Bigl[\frac1M\#\{g:p(gZ)\le\alpha\}\Bigr]\le\alpha,
$$

por el paso 2 aplicado a $z=Z$. $\blacksquare$

∎

No se usó ninguna distribución: solo la invariancia. Para dos muestras i.i.d. con $F=G$, los $N$ datos son i.i.d. y su distribución conjunta es invariante bajo las permutaciones, como en el [cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html). Las pruebas de rangos son pruebas de permutación con $T$ función de los rangos; la diferencia es que con los datos mismos la distribución de permutación cambia con cada muestra y hay que recalcularla.

*Diagrama: **La prueba de permutación, en cuatro pasos.** De arriba abajo: los datos con sus etiquetas (12 de mañana, 10 de noche) y el estadístico observado $D=1082{,}67$; barajar las etiquetas manteniendo los 22 valores; recalcular $D^*$ con cada reparto, $B$ veces o los $646\,646$ posibles; el valor p, la proporción de repartos con $D^*$ al menos tan extremo como $D$. Al costado, la condición: bajo $H_0$ las etiquetas son intercambiables.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-1))

Con $N=22$ todavía se pueden recorrer todos los repartos; con $N=100$ y dos grupos de 50 hay $10^{29}$. Entonces se sortean $B$ permutaciones al azar.

**Proposición 12.3** (la versión de Monte Carlo también es exacta). Sean $\pi_1,\dots,\pi_B$ i.i.d. uniformes en $G$, independientes de $Z$, y

$$
\hat p=\frac{1+\#\{b:\ T(\pi_bZ)\ge T(Z)\}}{B+1}.
$$

Bajo la hipótesis del [Teorema 12.2](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#inf12-validez), $P_{H_0}(\hat p\le\alpha)\le\alpha$.

**Demostración · [Proposición 12.3](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#inf12-montecarlo).** Sea $\pi_0$ uniforme en $G$, independiente de todo, y $Z'$ con la distribución de $Z$, independiente de los $\pi$. Por la invariancia, $Z$ tiene la misma distribución que $\pi_0Z'$, luego el vector $\bigl(T(Z),T(\pi_1Z),\dots,T(\pi_BZ)\bigr)$ tiene la de $\bigl(T(\pi_0Z'),T(\pi_1\pi_0Z'),\dots,T(\pi_B\pi_0Z')\bigr)$. Los elementos $\pi_0,\pi_1\pi_0,\dots,\pi_B\pi_0$ son i.i.d. uniformes en $G$: dado $\pi_0$, cada $\pi_b\pi_0$ es uniforme y son independientes entre sí. Así los $B+1$ valores son intercambiables, y el puesto de $T(Z)$ entre ellos, contado desde arriba con los empates a favor de $H_0$, cumple $P(\text{puesto}\le k)\le k/(B+1)$. Como $\hat p\le\alpha$ equivale a que $T(Z)$ quede entre los $\lfloor\alpha(B+1)\rfloor$ primeros, $P(\hat p\le\alpha)\le\alpha$. $\blacksquare$

∎

El $+1$ en el numerador y en el denominador no es cosmético: cuenta los datos observados como una de las permutaciones y garantiza que $\hat p$ nunca sea 0. Por eso conviene $B=9999$: los valores posibles de $\hat p$ son múltiplos de $1/10\,000$.

**Observación 12.4** (La fábrica). Los dos turnos de la fábrica: 12 baterías de la mañana, con media $1533{,}17$ h, y 10 de la noche, con $450{,}5$ h; diferencia $D=1082{,}67$. Recorriendo los $646\,646$ repartos, $P(D^*\ge D)=0{,}0259$. Para el valor p bilateral hay dos convenciones: duplicar la cola menor, $0{,}0517$, o contar $|D^*|\ge|D|$, $0{,}0573$; difieren porque con grupos de distinto tamaño la distribución de permutación de $D$ no es simétrica. SciPy duplica: `permutation_test` con 9999 permutaciones y semilla 2026 da $0{,}0472$, a dos errores de Monte Carlo ($\sqrt{0{,}05\cdot0{,}95/9999}=0{,}0022$) del exacto. La prueba de Welch daba $0{,}0524$ y Mann-Whitney, $0{,}0806$.

*Diagrama: **La distribución de permutación de la diferencia de medias.** Histograma de las 9999 diferencias $D^*$ con las etiquetas barajadas (semilla 2026), de $-1800$ a $1600$ h, centrado cerca de 0 y con la cola izquierda un poco más pesada que la derecha. Una línea vertical en $D=1082{,}67$ con la cola derecha sombreada ($0{,}024$ de las réplicas) y otra, punteada, en $-1082{,}67$ con la cola izquierda en otro tono ($0{,}033$). Rótulos con los valores exactos: cola derecha $0{,}026$; bilateral, duplicando, $0{,}052$; con $|D^*|$, $0{,}057$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-2))

> **Laboratorio interactivo: Prueba de permutación: baraja las etiquetas de dos turnos mil veces y mira dónde cae la diferencia observada**
>
> Pulsa «Barajar una vez» para ver un reparto: los 22 valores quedan fijos y cambian sus colores, y la diferencia $D^*$ se suma al histograma. «Barajar 1000» agrega mil repartos con semilla 2026. Elige el estadístico (diferencia de medias, de medianas o la $U$ de Mann-Whitney) y la convención bilateral. La lectura da cuántos repartos superaron al observado, el valor p con el $+1$ y su error de Monte Carlo.
>
> Los 22 valores nunca cambian: solo cambia qué 12 se llaman «mañana». Si el turno no importa, el reparto original es uno más entre los 646 646 posibles.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-lab-2

*Diagrama: **Por qué la prueba de permutación es exacta.** Tres cajas encadenadas. Primera: bajo $H_0$, $gZ$ tiene la distribución de $Z$ para todo $g$ del grupo. Segunda: en cada órbita, el conjunto de puntos con $p\le\alpha$ es una cola superior de $T$ con a lo sumo $\alpha M$ puntos. Tercera: promediar sobre el grupo da $P(p(Z)\le\alpha)\le\alpha$. Una rama lateral: con $B$ permutaciones al azar, los $B+1$ valores son intercambiables y $\hat p=(1+\#)/(B+1)$ también es exacto.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-3))

Una advertencia: la prueba es exacta para $H_0:F=G$. Si las dos poblaciones pueden tener varianzas distintas y solo se quiere probar que las medias son iguales, las etiquetas ya no son intercambiables y el nivel deja de ser exacto; con grupos de distinto tamaño puede alejarse bastante del nominal. Es el problema de Behrens-Fisher del [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) otra vez, y lo mitiga permutar un estadístico studentizado como el de Welch.

## El *bootstrap* de Efron: muestrear la muestra con reemplazo

Para una prueba, $H_0$ da una simetría que se puede explotar. Para un error estándar o un intervalo no hay simetría que usar: hace falta la distribución de $\hat\theta$ bajo la $F$ verdadera, que no se conoce.

> **Imagínalo así.** Un cocinero quiere saber cuánto varía el sabor de su sopa de una olla a otra, pero solo tiene una olla. Toma cucharadas al azar de esa olla, devolviendo cada vez lo que saca, arma tazas del mismo tamaño y las prueba. La olla hace de población y las tazas, de muestras nuevas. No mejora la sopa, pero dice cuánto cambiaría el sabor si se repitiera la receta.

Bradley Efron publicó el método en 1979 y lo llamó ***bootstrap***, por la expresión inglesa *to pull oneself up by one's bootstraps*, levantarse tirando de los cordones de las propias botas. La idea es el **principio de sustitución** (*plug-in principle*): si $\theta=t(F)$ y se estima con $\hat\theta=t(\hat F_n)$, la distribución de cualquier cantidad $R(X,F)$, como $\hat\theta-\theta$, se aproxima por la de $R(X^*,\hat F_n)$, donde $X^*$ es una muestra de tamaño $n$ de $\hat F_n$.

**Definición 12.5** (muestra y réplica bootstrap). Una **muestra bootstrap** $x^*=(x_1^*,\dots,x_n^*)$ es una muestra i.i.d. de $\hat F_n$: $n$ extracciones con reemplazo de $\{x_1,\dots,x_n\}$, cada una con probabilidad $1/n$. La **réplica** es $\hat\theta^*=t(x^*)$. Las probabilidades y esperanzas en ese mundo, con $x$ fijo, se escriben $P^*$ y $E^*$. La **distribución bootstrap ideal** es la distribución exacta de $\hat\theta^*$ bajo $P^*$; en la práctica se aproxima con $B$ réplicas $\hat\theta^*_1,\dots,\hat\theta^*_B$.

Hay $n^n$ sucesiones de extracciones, y $\binom{2n-1}{n}$ muestras distintas si no importa el orden: con $n=40$, unas $5{,}4\cdot10^{22}$. Nadie las recorre; $B$ entre 2000 y 10 000 basta para errores estándar e intervalos.

**Proposición 12.6** (cuántos datos entran en una muestra bootstrap). Los conteos $(N_1,\dots,N_n)$ de veces que aparece cada dato en una muestra bootstrap son multinomiales $(n;\frac1n,\dots,\frac1n)$. La probabilidad de que un dato fijo no aparezca es $(1-\frac1n)^n\to e^{-1}\approx0{,}368$.

**Demostración · [Proposición 12.6](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#inf12-presencia).** Cada una de las $n$ extracciones independientes cae en el dato $i$ con probabilidad $\frac1n$: es la multinomial. $N_i=0$ si las $n$ extracciones lo evitan, con probabilidad $(1-\frac1n)^n$, y $n\log(1-\frac1n)=-1+O(\frac1n)\to-1$. $\blacksquare$

∎

Con $n=40$, cada batería falta en una muestra bootstrap con probabilidad $0{,}3632$ y está con probabilidad $0{,}6368$; en promedio, una muestra bootstrap tiene $25{,}5$ baterías distintas.

*Diagrama: **El mundo real y el mundo bootstrap.** Dos columnas paralelas. A la izquierda, el mundo real: la población $F$ desconocida, una muestra $x$ de 40 baterías, el estimador $\hat\theta=t(x)$ y la pregunta «¿cómo varía $\hat\theta$?», sin respuesta porque hay una sola muestra. A la derecha, el mundo bootstrap: la población $\hat F_n$, conocida, que pone masa $1/40$ en cada batería; un árbol que se abre en $B$ muestras $x^*_1,\dots,x^*_B$, cada una con su réplica $\hat\theta^*_b$, y abajo el histograma de las réplicas. Una flecha horizontal con la leyenda «$\hat F_n$ hace de $F$».* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-4))

> **Laboratorio interactivo: El *bootstrap* paso a paso: remuestrea las 40 baterías, mira cada réplica de la mediana y cómo se arma su histograma**
>
> Pulsa «Una réplica»: 40 extracciones con reemplazo de las 40 baterías (semilla 2026) iluminan los datos elegidos, con un número en los repetidos, y marcan su mediana. «100 réplicas» y «Hasta 9999» agregan réplicas por tandas. El histograma de las medianas crece debajo, con la mediana observada 1107 y el intervalo percentil del 95 %. La lectura da cuántas baterías distintas tuvo la última réplica, el error estándar bootstrap y el sesgo, y cuántos valores distintos tomó la mediana.
>
> Cada réplica son 40 extracciones con reemplazo: algunas baterías salen dos o tres veces y otras ninguna. Las medianas de las réplicas solo pueden caer en un dato o en el punto medio de dos, por eso el histograma parece un peine.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-lab-1

¿Por qué habría de funcionar? Porque $\hat F_n\to F$ uniformemente (Glivenko-Cantelli, [Probabilidades avanzadas cap. 7](https://aaramirez.github.io/mate-probabilidades-avanzadas/07-leyes-de-los-grandes-numeros.html)), y si la distribución de $R(X,F)$ depende con continuidad de $F$, el sustituto se acerca a la verdadera.

**Teorema 12.7** (consistencia del bootstrap de la media). Si $X_1,X_2,\dots$ son i.i.d. con varianza finita $\sigma^2>0$, entonces, para casi toda sucesión de datos,

$$
\sup_x\Bigl|P^*\bigl(\sqrt n(\bar X^*-\bar X)\le x\bigr)-P\bigl(\sqrt n(\bar X-\mu)\le x\bigr)\Bigr|\longrightarrow0.
$$

Lo demostraron Peter Bickel y David Freedman (1981) y, por separado, Kesar Singh (1981), con la ley fuerte y el teorema central del límite (TCL, *central limit theorem*) aplicados a arreglos triangulares; Singh probó además que, para la media studentizada, el bootstrap acierta en un orden más que la normal. Vale también para funciones suaves de medias y, con otras herramientas, para la mediana. No se demuestra aquí.

## Error estándar y sesgo por *bootstrap*

**Definición 12.8** (error estándar y sesgo bootstrap). Con $B$ réplicas y $\bar\theta^*=\frac1B\sum_b\hat\theta^*_b$,

$$
\widehat{\operatorname{se}}_{\text{boot}}=\Bigl(\frac1{B-1}\sum_{b=1}^B(\hat\theta^*_b-\bar\theta^*)^2\Bigr)^{1/2},\qquad\widehat{\operatorname{sesgo}}_{\text{boot}}=\bar\theta^*-\hat\theta.\tag{12.2}
$$

Para la media se puede calcular la versión ideal, sin simular.

**Proposición 12.9** (el bootstrap ideal de la media). $E^*\bar X^*=\bar x$ y $\operatorname{Var}^*\bar X^*=\hat\sigma^2/n$, con $\hat\sigma^2=\frac1n\sum(x_i-\bar x)^2$. El error estándar bootstrap ideal de la media es $\hat\sigma/\sqrt n=\sqrt{(n-1)/n}\;S/\sqrt n$.

**Demostración · [Proposición 12.9](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#inf12-media-ideal).** Cada $X_i^*$ toma los valores $x_1,\dots,x_n$ con probabilidad $\frac1n$, así que $E^*X_i^*=\bar x$ y $\operatorname{Var}^*X_i^*=\frac1n\sum(x_j-\bar x)^2=\hat\sigma^2$. Como las $X_i^*$ son independientes bajo $P^*$, $\operatorname{Var}^*\bar X^*=\hat\sigma^2/n$, como en el [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) con $\hat F_n$ en lugar de $F$. $\blacksquare$

∎

Con las 40 baterías, $\hat\sigma/\sqrt{40}=150{,}41$ h, la fórmula $s/\sqrt n$ da $152{,}33$, y 9999 réplicas con semilla 2026 dan $152{,}61$. El bootstrap reproduce la fórmula conocida, con el $\hat\sigma$ del EMV en lugar de $S$ y un error de Monte Carlo pequeño.

Para la **mediana** la fórmula asintótica del [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html), $1/(2f(m)\sqrt n)$, pide la densidad en la mediana, que no se conoce. Si se supone la exponencial, $f(m)=1/(2\theta)$ y el error estándar es $\theta/\sqrt n$, que con $\hat\theta=1231{,}35$ da $194{,}7$ h. El bootstrap no supone nada: 9999 réplicas dan $\widehat{\operatorname{se}}_{\text{boot}}=162{,}79$ h y un sesgo de $-45{,}5$ h. Las réplicas de la mediana solo toman 114 valores distintos, porque con $n$ par cada una es el promedio de dos datos; la más frecuente, 1120, sale 1321 veces.

*Diagrama: **Las 9999 medianas bootstrap.** Un histograma de barras finas entre 500 y 1700 h que parece un peine: las réplicas se apilan en unos pocos valores (1120 con 1321 réplicas, 1107 con 689, 1146,5 con 596). La mediana observada 1107 marcada con una línea, el intervalo percentil $(680;\,1325{,}5)$ como una barra horizontal debajo y, al costado, el error estándar $162{,}79$ y el sesgo $-45{,}5$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-5))

¿Conviene corregir el sesgo, usando $\hat\theta-\widehat{\operatorname{sesgo}}=2\hat\theta-\bar\theta^*$? Casi nunca: la estimación del sesgo es ruidosa y la corrección puede aumentar el error cuadrático. Efron y Tibshirani sugieren ignorarlo si es menor que un cuarto del error estándar; aquí es $0{,}28$ veces, en el límite. Más útil es mirarlo como diagnóstico: un sesgo grande avisa que la distribución de $\hat\theta$ no está centrada y que los intervalos simétricos fallarán.

El antecesor del bootstrap es la **navaja** (*jackknife*) de Maurice Quenouille (1949) y John Tukey (1958), que recalcula el estimador dejando fuera un dato cada vez. Falla con la mediana: al quitar uno de los 20 datos de abajo la mediana de las 39 restantes es 1120, al quitar uno de arriba es 1094, y con solo dos valores no hay forma de estimar bien la variabilidad.

## Intervalos *bootstrap*: percentil, básico y BCa

Con las $B$ réplicas ordenadas, sea $\hat q_u$ su cuantil $u$. Hay varias maneras de convertirlas en un intervalo de nivel $1-\alpha$.

**Definición 12.10** (intervalos percentil y básico). El **intervalo percentil** (*percentile*) es $(\hat q_{\alpha/2},\ \hat q_{1-\alpha/2})$. El **intervalo básico** (*basic*) es $(2\hat\theta-\hat q_{1-\alpha/2},\ 2\hat\theta-\hat q_{\alpha/2})$.

El básico es el método del pivote del [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html): se supone que $\hat\theta-\theta$ se distribuye como $\hat\theta^*-\hat\theta$, cuyos cuantiles son $\hat q_u-\hat\theta$; despejar $\theta$ de $\hat q_{\alpha/2}-\hat\theta\le\hat\theta-\theta\le\hat q_{1-\alpha/2}-\hat\theta$ da el intervalo. El percentil parece más ingenuo, pero tiene una virtud.

**Proposición 12.11** (el intervalo percentil respeta las transformaciones). Supón que existe $g$ creciente tal que, con $\phi=g(\theta)$ y $\hat\phi=g(\hat\theta)$, la diferencia $\hat\phi-\phi$ tiene una distribución $H$ simétrica alrededor de 0 que no depende de $\theta$, y que $\hat\phi^*-\hat\phi$ también tiene distribución $H$ bajo $P^*$. Entonces el intervalo percentil ideal es exacto, y se obtiene sin conocer $g$.

**Demostración · [Proposición 12.11](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#inf12-percentil).** Sea $h_u$ el cuantil $u$ de $H$; por la simetría, $h_{\alpha/2}=-h_{1-\alpha/2}$. El intervalo exacto para $\phi$ es $(\hat\phi-h_{1-\alpha/2},\ \hat\phi-h_{\alpha/2})=(\hat\phi+h_{\alpha/2},\ \hat\phi+h_{1-\alpha/2})$. Bajo $P^*$, $\hat\phi^*=\hat\phi+(\hat\phi^*-\hat\phi)$ tiene cuantiles $\hat\phi+h_u$, y como $g$ es creciente, los cuantiles de $\hat\theta^*=g^{-1}(\hat\phi^*)$ son $g^{-1}(\hat\phi+h_u)$. Luego el intervalo percentil es $\bigl(g^{-1}(\hat\phi+h_{\alpha/2}),\ g^{-1}(\hat\phi+h_{1-\alpha/2})\bigr)$, la imagen por $g^{-1}$ del intervalo exacto para $\phi$, que cubre a $\theta$ con probabilidad $1-\alpha$. $\blacksquare$

∎

La hipótesis de simetría es la que falla en la práctica: si $\hat\theta$ tiene sesgo o su varianza cambia con $\theta$, el percentil queda corrido. El **BCa** (*bias-corrected and accelerated*), propuesto por Efron en 1987, corrige las dos cosas. Supone que existe una $g$ creciente con

$$
\frac{g(\hat\theta)-g(\theta)}{1+a\,g(\theta)}\sim N(-z_0,\,1),
$$

donde $z_0$ mide el sesgo en la escala transformada y $a$, la **aceleración**, cuánto cambia la desviación con el parámetro. Bajo ese modelo, el intervalo exacto se obtiene tomando las réplicas en los niveles

$$
\alpha_1=\Phi\Bigl(\hat z_0+\frac{\hat z_0+\Phi^{-1}(\alpha/2)}{1-\hat a\bigl(\hat z_0+\Phi^{-1}(\alpha/2)\bigr)}\Bigr),\qquad\alpha_2=\Phi\Bigl(\hat z_0+\frac{\hat z_0+\Phi^{-1}(1-\alpha/2)}{1-\hat a\bigl(\hat z_0+\Phi^{-1}(1-\alpha/2)\bigr)}\Bigr),\tag{12.3}
$$

y el intervalo es $(\hat q_{\alpha_1},\ \hat q_{\alpha_2})$. El sesgo se estima con la fracción de réplicas por debajo de $\hat\theta$, $\hat z_0=\Phi^{-1}\bigl(\#\{\hat\theta^*_b<\hat\theta\}/B\bigr)$, y la aceleración con la navaja: si $\hat\theta_{(i)}$ es el estimador sin el dato $i$ y $\hat\theta_{(\cdot)}$ su promedio,

$$
\hat a=\frac{\sum_i(\hat\theta_{(\cdot)}-\hat\theta_{(i)})^3}{6\bigl[\sum_i(\hat\theta_{(\cdot)}-\hat\theta_{(i)})^2\bigr]^{3/2}}.
$$

Con $\hat z_0=\hat a=0$ el BCa es el percentil. Peter Hall (1988) probó que los extremos del BCa tienen error $O(n^{-1})$ en la probabilidad de cobertura de cada cola, frente a $O(n^{-1/2})$ del percentil y del básico: es **exacto de segundo orden**. Ese resultado se enuncia sin demostración.

*Diagrama: **Cómo corre el BCa los percentiles.** El histograma de 9999 medias bootstrap de las 40 baterías, levemente asimétrico a la derecha, con la media observada $1231{,}35$. Debajo, dos reglas: la de los niveles nominales $0{,}025$ y $0{,}975$, y la de los niveles del BCa con $\hat z_0=0{,}045$ y $\hat a=0{,}027$, corridos a la derecha. Flechas de cada nivel a su cuantil en el histograma: el percentil termina en $(941{,}9;\,1544{,}1)$ y el BCa en $(968{,}8;\,1574{,}6)$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-7))

**Ejemplo 12.12** (los tres intervalos de la mediana). Con 9999 réplicas y semilla 2026 (`scipy.stats.bootstrap`), los intervalos del 95 % para la mediana de las 40 baterías son: percentil $(680;\,1325{,}5)$, básico $(888{,}5;\,1534)$ y BCa $(701;\,1369)$. El básico se corre a la derecha porque refleja la distribución de las réplicas, que tiene su cola larga a la izquierda (sesgo $-45{,}5$). En el BCa, $\hat z_0=\Phi^{-1}(0{,}486)=-0{,}034$ y $\hat a=0$: las 40 medianas de la navaja toman solo los valores 1094 y 1120, veinte veces cada uno, y su asimetría es nula. El intervalo libre de distribución del [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html), $[659;\,1369)$, tiene cobertura garantizada $0{,}9615$; los bootstrap solo la tienen aproximada.

**Ejemplo 12.13** (los tres intervalos de la media contra el exacto). Para la media, con la misma semilla: percentil $(941{,}9;\,1544{,}1)$, básico $(918{,}6;\,1520{,}8)$, BCa $(968{,}8;\,1574{,}6)$, con $\hat z_0=0{,}045$ y $\hat a=0{,}027$. El intervalo exacto con el pivote $2\sum X_i/\theta\sim\chi^2_{80}$ del [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html) es $(923{,}8;\,1723{,}6)$, largo hacia la derecha porque la exponencial es asimétrica. El BCa es el único bootstrap que se corre en esa dirección, pero se queda corto: con $n=40$ todos los intervalos bootstrap son algo más angostos que lo debido, porque $\hat F_n$ no tiene la cola de la exponencial.

*Diagrama: **Siete intervalos sobre la misma recta.** Arriba, para la mediana: el de estadísticos de orden $[659;\,1369)$, percentil, básico y BCa, como barras horizontales sobre una escala de 600 a 1800 h, con la mediana observada 1107 y la verdadera $831{,}8$ marcadas. Abajo, para la media: exacto con la $\chi^2_{80}$ $(923{,}8;\,1723{,}6)$, Wald $(849{,}8;\,1612{,}9)$, percentil, básico y BCa, con $\bar x=1231{,}35$ y la verdadera 1200 marcadas. Los bootstrap de la media cortan antes que el exacto por la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-6))

> **Laboratorio interactivo: Percentil, básico y BCa lado a lado sobre las mismas duraciones: mueve la asimetría de la población y mira cómo se separan los tres intervalos**
>
> Mueve la asimetría de la población: las 40 duraciones salen de una lognormal con media 1200 h y parámetro $\sigma$ entre $0{,}1$ (casi simétrica) y $1{,}5$ (muy asimétrica), con semilla 2026. Con 2000 réplicas de la media, la gráfica muestra su histograma y los tres intervalos como barras, con la media verdadera. La lectura da $\hat z_0$, $\hat a$ y los extremos. «Medir la cobertura» repite el experimento con 300 muestras y cuenta cuántas veces cada intervalo contiene a 1200: mira cuál se acerca al 95 % cuando la asimetría crece.
>
> Con σ chico la población es casi simétrica y los tres intervalos coinciden. Al subir σ la distribución de las réplicas se tuerce: el básico se va hacia la izquierda y el BCa hacia la derecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-lab-4

### Práctica (en la terminal): Intervalos bootstrap y prueba de permutación en Python y en R

Vas a calcular con `scipy.stats.bootstrap` los tres intervalos de la mediana y de la media de las 40 baterías, con `scipy.stats.permutation_test` el valor p de los dos turnos, y a repetir lo mismo en R con el paquete *boot*. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `remuestreo_baterias.py` dentro de `inferencia`.

```
"""Remuestreo con la fábrica: bootstrap de la mediana de las 40 baterías y prueba de permutación de los dos turnos.

Uso: python remuestreo_baterias.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

vida = np.array([179, 1519, 515, 824, 1173, 1282, 1542, 22, 1094, 761, 2027, 3338, 1647, 538, 201, 659, 333,
                 1120, 436, 1261, 3712, 569, 1058, 67, 1543, 1440, 971, 2280, 479, 3131, 1190, 1120, 701,
                 1369, 429, 2247, 3201, 193, 2837, 246])
manana = np.array([3540, 153, 1281, 996, 5405, 292, 268, 527, 2418, 2909, 211, 398])
noche = np.array([362, 7, 8, 337, 1034, 1191, 1030, 244, 70, 222])

# 1. Bootstrap: 9999 réplicas, la misma semilla para cada método
print("Intervalos bootstrap del 95 % (9999 réplicas, semilla 2026)")
for estadistico, nombre in [(np.median, "mediana"), (np.mean, "media")]:
    for metodo in ["percentile", "basic", "BCa"]:
        r = stats.bootstrap((vida,), estadistico, n_resamples=9999, method=metodo,
                            random_state=np.random.default_rng(2026))
        lo, hi = r.confidence_interval
        print(f"  {nombre:8s} {metodo:10s} ({lo:7.1f}; {hi:7.1f})   error estándar {r.standard_error:6.2f}")
medianas = stats.bootstrap((vida,), np.median, n_resamples=9999, method="percentile",
                           random_state=np.random.default_rng(2026)).bootstrap_distribution
print(f"Sesgo bootstrap de la mediana: {medianas.mean() - np.median(vida):.1f} h;"
      f" valores distintos entre las réplicas: {len(np.unique(medianas))}")
print("Intervalo exacto de la media con la chi-cuadrado de 80 gl:",
      np.round(2 * vida.sum() / stats.chi2.ppf([0.975, 0.025], 80), 1))

# 2. Permutación: diferencia de medias entre turnos
dif = lambda a, b, axis: a.mean(axis=axis) - b.mean(axis=axis)
p = stats.permutation_test((manana, noche), dif, n_resamples=9999, vectorized=True,
                           random_state=np.random.default_rng(2026))
print(f"\nDiferencia observada {p.statistic:.2f} h; valor p de permutación {p.pvalue:.4f}")
print(f"Welch: {stats.ttest_ind(manana, noche, equal_var=False).pvalue:.4f}")

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
ejes[0].hist(medianas, bins=60, color="tab:blue", alpha=0.7)
ejes[0].axvline(np.median(vida), color="k", ls="--", label="mediana observada 1107")
ejes[0].set_title("9999 medianas bootstrap"); ejes[0].legend()
ejes[1].hist(p.null_distribution, bins=60, color="tab:green", alpha=0.7)
ejes[1].axvline(p.statistic, color="k", ls="--", label="diferencia observada")
ejes[1].set_title("Diferencias con las etiquetas barajadas"); ejes[1].legend()
plt.tight_layout()
plt.savefig("remuestreo_baterias.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python remuestreo_baterias.py
```

3. Ahora en R. Si tienes R instalado, guarda este guion como `remuestreo_baterias.R` y córrelo con `Rscript remuestreo_baterias.R`; si no, pégalo en la consola de [webR](https://webr.r-wasm.org/latest/), que corre R en el navegador sin instalar nada (si avisa que falta *boot*, ejecuta antes `install.packages("boot")`).

```
# Remuestreo con la fábrica en R: paquete boot y permutación a mano
library(boot)
vida <- c(179, 1519, 515, 824, 1173, 1282, 1542, 22, 1094, 761, 2027, 3338, 1647, 538, 201, 659, 333,
          1120, 436, 1261, 3712, 569, 1058, 67, 1543, 1440, 971, 2280, 479, 3131, 1190, 1120, 701,
          1369, 429, 2247, 3201, 193, 2837, 246)
manana <- c(3540, 153, 1281, 996, 5405, 292, 268, 527, 2418, 2909, 211, 398)
noche <- c(362, 7, 8, 337, 1034, 1191, 1030, 244, 70, 222)

set.seed(2026)
b <- boot(vida, statistic = function(x, i) median(x[i]), R = 9999)
print(b)
print(boot.ci(b, type = c("perc", "basic", "bca")))

set.seed(2026)
bm <- boot(vida, statistic = function(x, i) mean(x[i]), R = 9999)
print(boot.ci(bm, type = c("perc", "basic", "bca")))

# Prueba de permutación de la diferencia de medias
set.seed(2026)
todos <- c(manana, noche)
obs <- mean(manana) - mean(noche)
dif <- replicate(9999, {
  i <- sample(length(todos), length(manana))
  mean(todos[i]) - mean(todos[-i])
})
p_mayor <- (sum(dif >= obs) + 1) / (9999 + 1)
p_menor <- (sum(dif <= obs) + 1) / (9999 + 1)
cat("Diferencia observada:", round(obs, 2), "\n")
cat("Valor p bilateral (el doble de la cola menor):", round(min(1, 2 * min(p_mayor, p_menor)), 4), "\n")
```

**Qué observar:** Python da para la mediana percentil $(680;\,1325{,}5)$, básico $(888{,}5;\,1534)$ y BCa $(701;\,1369)$, y para la media $(941{,}9;\,1544{,}1)$, $(918{,}6;\,1520{,}8)$ y $(968{,}8;\,1574{,}6)$; el valor p de permutación es $0{,}0472$. R, con otro generador de azar, da para la media $(949;\,1539)$, $(924;\,1514)$ y $(970;\,1566)$: intervalos parecidos, con el BCa corrido a la derecha en los dos entornos porque la distribución es asimétrica; su valor p de permutación es $0{,}0516$, cerca del exacto $0{,}0517$. Para la mediana, el percentil y el básico coinciden casi en las dos herramientas, pero el BCa de R sale $(659;\,1282)$: SciPy estima la aceleración con la navaja, que con la mediana da $\hat a=0$, y *boot* la estima por regresión sobre las réplicas. Con un estadístico tan escalonado, el BCa no es estable.

## Cuándo falla: el máximo de una uniforme y los datos dependientes

El bootstrap no es magia: funciona cuando la distribución del estadístico depende con suavidad de $F$, y $\hat F_n$ es una buena copia de $F$ en lo que importa para ese estadístico. El ejemplo clásico de fracaso aparece ya en el trabajo de Bickel y Freedman de 1981.

**Proposición 12.14** (el bootstrap del máximo no es consistente). Sean $X_1,\dots,X_n$ i.i.d. uniformes en $(0,\theta)$ y $\hat\theta=X_{(n)}$, el EMV. Entonces $n(\theta-X_{(n)})/\theta\xrightarrow{d}\text{Exp}(1)$, una distribución continua, mientras que

$$
P^*\bigl(X^*_{(n)}=X_{(n)}\bigr)=1-\Bigl(1-\frac1n\Bigr)^n\longrightarrow1-e^{-1}\approx0{,}632,
$$

de modo que la distribución bootstrap de $n(X_{(n)}-X^*_{(n)})/X_{(n)}$ tiene un átomo de masa cercana a $0{,}632$ en 0 y no converge a la verdadera.

**Demostración · [Proposición 12.14](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#inf12-maximo).** Para $t\in(0,n)$, $P\bigl(n(\theta-X_{(n)})/\theta>t\bigr)=P\bigl(X_{(n)}<\theta(1-t/n)\bigr)=(1-t/n)^n\to e^{-t}$. En el mundo bootstrap, $X^*_{(n)}=X_{(n)}$ salvo que las $n$ extracciones eviten el dato máximo, lo que pasa con probabilidad $(1-\frac1n)^n$ por la [Proposición 12.6](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#inf12-presencia). Una distribución límite con un átomo de masa $1-e^{-1}$ en 0 no puede ser la $\text{Exp}(1)$, que es continua. $\blacksquare$

∎

Con $n=40$, la réplica queda atascada en el mismo máximo con probabilidad $0{,}6368$. El problema es que el máximo depende del borde de $F$, y $\hat F_n$ no tiene nada más allá del dato mayor. Lo arreglan el **bootstrap paramétrico**, que muestrea de $U(0,\hat\theta)$ en vez de $\hat F_n$, o remuestrear $m\ll n$ datos (*m-out-of-n bootstrap*).

*Diagrama: **El máximo: la distribución verdadera y la bootstrap.** Dos paneles con $n=40$. Arriba, la densidad verdadera de $n(\theta-X_{(n)})/\theta$, casi una $\text{Exp}(1)$ que baja suave desde 1. Abajo, la distribución bootstrap de $n(X_{(n)}-X^*_{(n)})/X_{(n)}$: una barra alta en 0 con masa $0{,}637$ y barras cada vez más bajas en los saltos al segundo, tercer y cuarto dato mayor, con masas $0{,}235$, $0{,}084$ y $0{,}029$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-8))

> **Laboratorio interactivo: El *bootstrap* que falla: remuestrea el máximo de una uniforme y mira la réplica atascada en el mismo valor con probabilidad 1 − (1 − 1/n)ⁿ ≈ 63 %**
>
> Mueve $n$ entre 5 y 200. El laboratorio saca una muestra uniforme en $(0,1)$ con semilla 2026 y 4000 réplicas bootstrap de su máximo, y dibuja el histograma de $n(X_{(n)}-X^*_{(n)})/X_{(n)}$ junto a la densidad $\text{Exp}(1)$ que debería imitar. La lectura compara la fracción de réplicas iguales al máximo con $1-(1-1/n)^n$ y con $1-e^{-1}$. Elige «Paramétrico», que muestrea de la uniforme en $(0,X_{(n)})$, y mira cómo desaparece el átomo.
>
> La cantidad verdadera n(θ − X₍ₙ₎)/θ tiende a una Exp(1), continua. Mira la primera barra: con el bootstrap no paramétrico la réplica repite el máximo observado muy seguido.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-lab-3

El segundo fracaso es más común. El bootstrap de Efron supone datos **i.i.d.**: al sortear cada dato por separado destruye cualquier dependencia. Si las fallas de días seguidos están correlacionadas, como en un proceso autorregresivo $X_t=\phi X_{t-1}+\varepsilon_t$, la varianza de la media es aproximadamente $\frac{\sigma_X^2}n\frac{1+\phi}{1-\phi}$, y el bootstrap i.i.d. estima solo $\sigma_X^2/n$. Con $\phi=0{,}6$ el cociente es $1/4$: el error estándar bootstrap sale a la mitad del verdadero y los intervalos, la mitad de anchos. El remedio es el **bootstrap por bloques** (*block bootstrap*) de Hans Künsch (1989): remuestrear bloques de observaciones consecutivas, que conservan la dependencia de corto alcance. Es tema de [Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html).

*Diagrama: **Remuestrear datos que dependen unos de otros.** Arriba, una serie de 24 días de fallas con rachas de días malos seguidos. En el medio, el bootstrap i.i.d.: 24 días sorteados uno por uno, y las rachas desaparecen. Abajo, el bootstrap por bloques: la serie cortada en bloques de 4 días consecutivos, seis bloques sorteados con reemplazo y pegados, que conservan las rachas dentro de cada bloque.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-9))

Otros casos donde hay que desconfiar: medias de poblaciones con varianza infinita (Athreya, 1987), parámetros en el borde del espacio, cuantiles extremos y muestras muy chicas, donde $\hat F_n$ tiene muy pocos puntos.

## Elegir entre la fórmula, el modelo asintótico y el remuestreo

Para las 40 baterías hay ahora muchos intervalos del 95 % para la media: exacto con la $\chi^2_{80}$ $(923{,}8;\,1723{,}6)$, Wald $(849{,}8;\,1612{,}9)$, $t$ $(923{,}2;\,1539{,}5)$ y los tres bootstrap. ¿Cuál usar? Depende de cuánto se confía en el modelo y de cuánto se sabe del estimador.

- **Si hay un modelo creíble y un pivote exacto**, se usa: es el mejor intervalo posible. El de la $\chi^2_{80}$ aprovecha que la vida es exponencial, y si la exponencial es cierta, nada lo mejora.
- **Si hay un modelo y $n$ es grande**, los intervalos asintóticos de Wald, de la razón de verosimilitudes o del *score* de los caps. [6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html) y [8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) son buenos y baratos. Con $n=40$ y datos asimétricos, Wald todavía corta mal las colas.
- **Si no hay fórmula** (la mediana, un cociente de medianas, un cuantil del 90 %, una métrica de un modelo de aprendizaje automático) **o el modelo es dudoso**, el bootstrap, con preferencia por el BCa o por el bootstrap studentizado.
- **Para probar que dos o más grupos vienen de la misma distribución**, la permutación da nivel exacto con cualquier estadístico; si basta el orden, los rangos del [cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html) son permutaciones ya tabuladas.
- **Para cuantiles**, el intervalo de estadísticos de orden del [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html) tiene cobertura garantizada sin simular nada.

*Diagrama: **¿Fórmula, asintótico o remuestreo?** Un diagrama de decisión. ¿Es una prueba de que los grupos son iguales? Sí: ¿las etiquetas son intercambiables bajo $H_0$? Entonces permutación (o rangos). No: ¿hay un modelo en el que se confía? Sí: ¿existe un pivote exacto? Entonces la fórmula exacta; si no, ¿$n$ grande y estimador regular? Entonces Wald, razón de verosimilitudes o *score*. Sin modelo: ¿los datos son i.i.d.? Si no, bootstrap por bloques. Si sí: ¿el estadístico depende del borde de la distribución (máximo, mínimo)? Entonces bootstrap paramétrico o $m$ de $n$; si no, bootstrap BCa. Al pie, para cuantiles: estadísticos de orden.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#12-diagrama-10))

> **En la práctica.** **Remuestreo en el software y en el aprendizaje automático.** SciPy incluye `scipy.stats.bootstrap` desde la versión 1.7 (2021), con los métodos `percentile`, `basic` y `BCa`, y `scipy.stats.permutation_test` desde la 1.8; en R, el paquete *boot* de Angelo Canty y Brian Ripley acompaña el libro de Davison y Hinkley (1997), y en webR corre en el navegador. En aprendizaje automático, el *bagging* de Leo Breiman (1996) promedia modelos entrenados en muestras bootstrap, y los bosques aleatorios evalúan cada árbol con el $36{,}8\,\%$ de los datos que su muestra no incluyó, el error fuera de la bolsa (*out-of-bag*). Las métricas de un clasificador, como la exactitud o el área bajo la curva ROC (*receiver operating characteristic*, característica operativa del receptor), se informan con intervalos bootstrap sobre el conjunto de prueba, y la validación cruzada de [Aprendizaje estadístico](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html) es la otra gran técnica de remuestreo. En las pruebas A/B, las permutaciones sirven para métricas sin fórmula sencilla, y en los ensayos clínicos aleatorizados, la prueba de aleatorización es la que justifica el diseño.

Con esto termina el curso. Empezó describiendo 40 duraciones y preguntándose qué dicen sobre millones de baterías; construyó la muestra aleatoria, los estimadores y su precisión, los intervalos y las pruebas con sus garantías demostradas, las pruebas que no suponen una distribución y, por último, el remuestreo, que reemplaza la cuenta por la simulación. Lo que sigue abre en varias direcciones:

- [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html): la regresión y el modelo del análisis de varianza (ANOVA, *analysis of variance*), donde la vida de una batería depende de la temperatura y del proveedor.
- [Muestreo y control de calidad](https://aaramirez.github.io/mate-muestreo/temario.html): los planes de inspección por atributos y las poblaciones finitas, donde la muestra se saca sin reemplazo de un lote.
- [Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html): las fallas día a día como datos dependientes, con el bootstrap por bloques.
- [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html): el parámetro como variable aleatoria, la distribución a priori y los intervalos de credibilidad.
- [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html): cómo se generan las variables aleatorias y cómo se controla el error de Monte Carlo que este capítulo usó.

## Ejercicios

**Ejercicio 12.1** ★☆☆. En una muestra bootstrap de las 40 baterías, ¿cuál es la probabilidad de que no aparezca la de 3712 h? ¿Cuántas baterías distintas tiene, en promedio, una muestra bootstrap?

**Pista.** Usa la [Proposición 12.6](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html#inf12-presencia) y la linealidad de la esperanza con un indicador por batería.

**Solución.** $(1-\frac1{40})^{40}=0{,}3632$. El número de distintas es $\sum_i\mathbf 1\{N_i>0\}$, con esperanza $40\cdot0{,}6368=25{,}5$.

**Ejercicio 12.2** ★☆☆. Con la mediana observada 1107 y los cuantiles $\hat q_{0{,}025}=680$ y $\hat q_{0{,}975}=1325{,}5$ de las réplicas, calcula el intervalo básico.

**Pista.** $(2\hat\theta-\hat q_{0{,}975},\ 2\hat\theta-\hat q_{0{,}025})$.

**Solución.** $(2214-1325{,}5;\ 2214-680)=(888{,}5;\ 1534)$, el que da SciPy.

**Ejercicio 12.3** ★☆☆. La señora de Fisher recibe 8 tazas, 4 con la leche primero y 4 con el té primero, y debe elegir las 4 de leche primero. Si acierta las 4, ¿cuál es el valor p de la prueba de permutación? ¿Y si acierta 3?

**Pista.** Bajo $H_0$ elige 4 tazas al azar entre $\binom84$ repartos.

**Solución.** $\binom84=70$, y un solo reparto acierta las 4: $p=1/70=0{,}0143$. Acertar 3 o más: $1+\binom43\binom41=17$ repartos, $p=17/70=0{,}243$, que no es evidencia.

**Ejercicio 12.4** ★★☆. Demuestra que hay $\binom{2n-1}n$ muestras bootstrap distintas sin importar el orden, y calcúlalo para $n=3$.

**Pista.** Una muestra sin orden es un vector $(N_1,\dots,N_n)$ de enteros $\ge0$ que suman $n$: estrellas y barras.

**Solución.** Los vectores $(N_1,\dots,N_n)$ con suma $n$ corresponden a colocar $n$ estrellas y $n-1$ barras en una fila de $2n-1$ lugares: $\binom{2n-1}n$. Con $n=3$, $\binom53=10$.

**Ejercicio 12.5** ★★☆. Sea $\hat\sigma^2=\frac1n\sum(x_i-\bar x)^2$. Demuestra que $E^*(\hat\sigma^{2*})=\frac{n-1}n\hat\sigma^2$, de modo que el sesgo bootstrap ideal es $-\hat\sigma^2/n$. Compáralo con el sesgo verdadero $-\sigma^2/n$.

**Pista.** En el mundo bootstrap, $\hat\sigma^{2*}$ es el estimador con $n$ de una muestra i.i.d. de una población con varianza $\hat\sigma^2$; aplica el cálculo de $E\,S^2$ del [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html).

**Solución.** Como en el cap. 2, $E\bigl(\frac1n\sum(X_i-\bar X)^2\bigr)=\frac{n-1}n\sigma^2$ para cualquier población con varianza $\sigma^2$; con la población $\hat F_n$, de varianza $\hat\sigma^2$, sale $E^*(\hat\sigma^{2*})=\frac{n-1}n\hat\sigma^2$. El sesgo bootstrap es $-\hat\sigma^2/n$, la estimación por sustitución del sesgo verdadero $-\sigma^2/n$, y corregirlo da $\frac{n+1}n\hat\sigma^2$, cerca pero no igual a $S^2$.

**Ejercicio 12.6** ★★☆. Demuestra que si los dos grupos tienen el mismo tamaño, $m=n$, la distribución de permutación de la diferencia de medias es simétrica alrededor de 0, y que entonces las dos convenciones del valor p bilateral coinciden.

**Pista.** Intercambiar los dos grupos es una biyección entre repartos.

**Solución.** Con $m=n$, a cada reparto le corresponde el que intercambia los grupos, y ese cambia $D^*$ por $-D^*$; es una biyección, así que $D^*$ y $-D^*$ tienen la misma distribución. Entonces $P(D^*\ge d)=P(D^*\le-d)$, y $P(|D^*|\ge d)=2P(D^*\ge d)$ para $d>0$. Con 12 y 10 baterías no hay tal biyección, y por eso $0{,}0517\ne0{,}0573$.

**Ejercicio 12.7** ★★★. Supón que los valores $T(Z),T(\pi_1Z),\dots,T(\pi_BZ)$ son distintos con probabilidad 1. Demuestra que bajo $H_0$, $P(\hat p\le\alpha)=\lfloor\alpha(B+1)\rfloor/(B+1)$, y deduce por qué conviene $B=9999$ y no $B=10\,000$.

**Pista.** Sin empates, el puesto de $T(Z)$ entre los $B+1$ valores intercambiables es uniforme en $\{1,\dots,B+1\}$.

**Solución.** $\hat p=k/(B+1)$ si $T(Z)$ ocupa el puesto $k$ desde arriba, y el puesto es uniforme, luego $P(\hat p\le\alpha)=P(k\le\alpha(B+1))=\lfloor\alpha(B+1)\rfloor/(B+1)$. Con $B=9999$ y $\alpha=0{,}05$ da exactamente $500/10\,000=0{,}05$; con $B=10\,000$, $500/10\,001$, un poco menos: la prueba es levemente conservadora.

**Ejercicio 12.8** ★★★. En el bootstrap del máximo, demuestra que $P^*\bigl(X^*_{(n)}=X_{(n-j)}\bigr)=\bigl(\frac{n-j}n\bigr)^n-\bigl(\frac{n-j-1}n\bigr)^n$ para $j=0,\dots,n-1$ (sin empates en los datos) y que tiende a $e^{-j}(1-e^{-1})$.

**Pista.** $X^*_{(n)}\le X_{(k)}$ si las $n$ extracciones caen entre los $k$ datos más chicos.

**Solución.** $P^*(X^*_{(n)}\le X_{(k)})=(k/n)^n$. Restando los casos $k=n-j$ y $k=n-j-1$ sale la fórmula, y $(1-\frac jn)^n\to e^{-j}$, luego el límite es $e^{-j}-e^{-(j+1)}=e^{-j}(1-e^{-1})$: con $n=40$, $0{,}637$, $0{,}235$ y $0{,}084$ para $j=0,1,2$ (los límites son $0{,}632$, $0{,}233$ y $0{,}086$). Es una geométrica sobre los saltos entre los datos mayores, no la exponencial continua.

## Con la IA

### Prompt para la IA: ¿Bootstrap, permutación o fórmula?

```
Dame seis problemas de inferencia (un error estándar de una mediana, comparar dos grupos chicos, un intervalo para el máximo, una serie de ventas diarias, la exactitud de un clasificador, una proporción con $n=1000$) sin decirme el método. Para cada uno diré si usaría una fórmula exacta, una aproximación asintótica, una permutación o un bootstrap, y qué variante. Corrígeme y explícame qué fallaría con mi elección.
```

### Prompt para la IA: Revisa mi demostración

```
Te paso mi demostración de que la prueba de permutación tiene nivel exacto. Revisa que use la invariancia de la distribución bajo el grupo y no la independencia, que el conteo dentro de la órbita esté bien hecho con empates y que el promedio final sea correcto. Señala el primer paso que falla sin darme la demostración completa.
```

## La idea clave

Cuando la distribución de un estadístico no tiene fórmula, la computadora la fabrica con los datos. Si bajo $H_0$ las etiquetas son intercambiables, barajarlas genera la distribución nula exacta de cualquier estadístico, y el valor p de permutación, también el de Monte Carlo con el $+1$, tiene nivel exacto. Si se quiere un error estándar o un intervalo, el bootstrap pone la distribución empírica en lugar de la población y remuestrea con reemplazo: reproduce el error estándar de la media, da uno para la mediana sin suponer un modelo, y sus intervalos percentil, básico y BCa son aproximados, con el BCa más preciso cuando hay asimetría. Falla cuando el estadístico depende del borde de la distribución o cuando los datos son dependientes. **La muestra es la mejor imagen que se tiene de la población: remuestrearla imita sacar muestras nuevas.**

## Pruébate

### Pruébate

- **¿Qué condición garantiza que una prueba de permutación tenga nivel exacto?**
  Respuesta: Que bajo $H_0$ la distribución de los datos sea invariante bajo el grupo de permutaciones que se usa (intercambiabilidad).
- **¿Por qué se suma 1 en el numerador y en el denominador del valor p de Monte Carlo?**
  Respuesta: Porque los datos observados cuentan como una permutación más; así el valor p nunca es 0 y la prueba es exacta.
- **¿Qué probabilidad tiene un dato fijo de quedar fuera de una muestra bootstrap de tamaño $n$ grande?**
  Respuesta: $(1-1/n)^n\to e^{-1}\approx0{,}368$.
- **¿Cuál es el error estándar bootstrap ideal de la media?**
  Respuesta: $\hat\sigma/\sqrt n$, con $\hat\sigma$ la desviación con divisor $n$.
- **¿En qué se diferencian el intervalo percentil y el básico?**
  Respuesta: El percentil toma los cuantiles de las réplicas; el básico los refleja alrededor de $\hat\theta$, $(2\hat\theta-\hat q_{1-\alpha/2},\ 2\hat\theta-\hat q_{\alpha/2})$.
- **¿Qué corrigen $z_0$ y $a$ en el BCa?**
  Respuesta: El sesgo de la distribución de las réplicas y el cambio de la desviación con el parámetro.
- **¿Por qué falla el bootstrap del máximo de una uniforme?**
  Respuesta: Porque la réplica repite el máximo observado con probabilidad cercana a $0{,}632$, y la distribución verdadera es continua.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el bootstrap studentizado (bootstrap-$t$) y por qué también es exacto de segundo orden?
   Pista: busca «bootstrap-t interval second order accuracy Hall».
2. ¿Qué es el bootstrap bayesiano de Rubin y en qué se diferencia del de Efron?
   Pista: busca «Bayesian bootstrap Rubin 1981 Dirichlet weights».
3. ¿Cómo se elige el largo de los bloques en el bootstrap por bloques?
   Pista: busca «optimal block length moving block bootstrap Politis White».
4. ¿Qué es el *wild bootstrap* y para qué sirve en la regresión con varianzas desiguales?
   Pista: busca «wild bootstrap heteroskedasticity regression».
5. ¿Cómo se controla la tasa de falsos descubrimientos con muchas pruebas de permutación a la vez?
   Pista: busca «Westfall Young permutation multiple testing».

## Para saber más

### Para saber más

- [Bootstrapping (statistics)](https://en.wikipedia.org/wiki/Bootstrapping_%28statistics%29) · historia, variantes y casos de fracaso del bootstrap, en inglés
- [Permutation test](https://en.wikipedia.org/wiki/Permutation_test) · las pruebas de permutación y de aleatorización, en inglés
- [scipy.stats.bootstrap](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.bootstrap.html) · documentación de SciPy con los métodos percentil, básico y BCa, en inglés
- [scipy.stats.permutation_test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html) · documentación de SciPy de la prueba de permutación, en inglés
- [El paquete boot](https://cran.r-project.org/package=boot) · funciones de Davison y Hinkley para R, en el archivo de paquetes de R, en inglés
- [webR](https://webr.r-wasm.org/latest/) · R en el navegador, sin instalar nada
