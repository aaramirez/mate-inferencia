---
titulo: "La razón de verosimilitudes generalizada y los contrastes clásicos"
curso: "Inferencia estadística"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
