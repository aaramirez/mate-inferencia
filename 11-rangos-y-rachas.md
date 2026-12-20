---
titulo: "Pruebas de rangos y de rachas"
curso: "Inferencia estadística"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
