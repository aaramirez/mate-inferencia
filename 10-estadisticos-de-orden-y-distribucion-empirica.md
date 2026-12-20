---
titulo: "Estadísticos de orden y la función de distribución empírica"
curso: "Inferencia estadística"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
