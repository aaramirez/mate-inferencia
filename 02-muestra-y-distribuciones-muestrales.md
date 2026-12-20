---
titulo: "La muestra aleatoria y las distribuciones muestrales"
curso: "Inferencia estadística"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
