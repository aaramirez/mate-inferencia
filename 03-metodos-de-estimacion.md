---
titulo: "Método de los momentos y máxima verosimilitud"
curso: "Inferencia estadística"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
