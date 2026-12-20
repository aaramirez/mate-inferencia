---
titulo: "Propiedades de los estimadores, suficiencia y familia exponencial"
curso: "Inferencia estadística"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
