---
titulo: "Remuestreo: permutaciones y *bootstrap*"
curso: "Inferencia estadística"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/mate-inferencia/12-remuestreo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
