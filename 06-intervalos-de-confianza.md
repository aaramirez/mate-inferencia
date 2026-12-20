---
titulo: "Estimación por intervalos"
curso: "Inferencia estadística"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
