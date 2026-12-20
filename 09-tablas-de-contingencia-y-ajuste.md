---
titulo: "Modelos multinomiales, tablas de contingencia y bondad de ajuste"
curso: "Inferencia estadística"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/mate-inferencia/09-tablas-de-contingencia-y-ajuste.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
