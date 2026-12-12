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
