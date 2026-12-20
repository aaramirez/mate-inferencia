---
titulo: "Describir un conjunto de medidas"
curso: "Inferencia estadística"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Describir un conjunto de medidas

*Una fábrica de baterías pone 40 celdas en un banco de vida acelerada y anota cuántas horas dura cada una. Antes de preguntar cuánto dura una batería de la producción, hay que mirar esos 40 números: dónde se amontonan, cuánto se separan, si tienen una cola larga, si alguno está fuera de lugar. Este capítulo arma el vocabulario de la estadística (población, unidad, variable, dato), los gráficos que muestran la forma de unos datos (histograma, tallo y hojas, diagrama de caja, función de distribución empírica, gráfico cuantil-cuantil) y las medidas que la resumen. Demuestra qué minimizan la media y la mediana, por qué dos programas dan cuartiles distintos con los mismos datos y por qué un solo dato atípico puede arruinar la media pero no la mediana.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/01-describir-datos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Antes de inferir hay un paso que ningún método se salta: mirar los datos. Un intervalo pensado para datos normales puede fallar con datos de cola larga, y un promedio puede describir mal a un conjunto con un error de registro. Se usan la función de distribución, la esperanza y los momentos de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), y el modelo exponencial de su [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html).

## Población, unidad, variable y dato: el vocabulario de la estadística

> **Imagínalo así.** Un catador no se toma el barril para saber si el vino está bueno: prueba una copa. La copa es la muestra, el barril la población y lo que anota en su libreta, los datos. La estadística pregunta qué tan bien representa la copa al barril.

**Observación 1.1** (La fábrica). El curso sigue a una fábrica ficticia de celdas de ion de litio, Celdas Ejemplo. Prueba sus baterías en un banco de **vida acelerada**, con ciclos más duros que los del uso normal, y anota las horas hasta que dejan de cumplir la especificación; mide la **autonomía** de una carga, inspecciona lotes y cuenta las fallas diarias de la línea. Los datos principales de este capítulo son las horas de vida de 40 baterías del banco:

```
179 1519 515 824 1173 1282 1542 22 1094 761 2027 3338 1647 538 201 659 333 1120 436 1261
3712 569 1058 67 1543 1440 971 2280 479 3131 1190 1120 701 1369 429 2247 3201 193 2837 246
```

**Definición 1.2** (población, unidad, variable y dato). La **población** (*population*) es el conjunto de todos los objetos sobre los que se quiere afirmar algo; cada objeto es una **unidad** (*unit*). Una **variable** (*variable*) es una característica que se mide en cada unidad, y un **dato** (*datum*) es el valor que toma en una unidad concreta. Una **muestra** (*sample*) es el subconjunto de unidades que de verdad se observan.

En la fábrica, la población es toda la producción de celdas de un tipo, la unidad es una celda, la variable es la vida en el banco y los 40 números son los datos de una muestra. Las variables son **cualitativas** (*categorical*), como el proveedor o el tipo de defecto, **ordinales** (*ordinal*) si sus categorías tienen orden, **cuantitativas discretas** (*discrete*), como las fallas de un día, o **continuas** (*continuous*), como las horas de vida, aunque se redondeen a la hora. Con el proveedor tiene sentido contar, no promediar; con las horas, todo lo de este capítulo.

**Definición 1.3** (muestra observada y datos ordenados). Los $n$ datos de una variable cuantitativa se escriben $x=(x_1,\dots,x_n)$ en el orden en que se obtuvieron. Ordenados de menor a mayor se escriben $x_{(1)}\le x_{(2)}\le\dots\le x_{(n)}$; $x_{(k)}$ es el **$k$-ésimo dato ordenado**. Un **estadístico** (*statistic*) es un número que se calcula con los datos, sin usar nada desconocido.

En las 40 baterías, $x_1=179$, $x_{(1)}=22$, $x_{(40)}=3712$ y $x_{(20)}=1094$. Aquí los datos son números fijos; el [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) los convierte en variables aleatorias $X_1,\dots,X_n$. Un número que describe a la población, como la vida media de toda la producción, es un **parámetro** (*parameter*): nadie lo ve, porque habría que destruir todas las celdas. La inferencia es el puente entre parámetros y estadísticos.

*Diagrama: **De la población a los datos, y de vuelta.** La población (toda la producción, con su vida media $\theta$ desconocida) da por muestreo 40 baterías; al medirlas salen 40 números. Con ellos se describe, que es este capítulo, o se infiere: se vuelve a la población con una afirmación sobre $\theta$ y su margen de error, que es el resto del curso.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-1))

## Histogramas, diagramas de tallo y hojas, de caja y la función de distribución empírica

**Definición 1.4** (histograma). Se parte la recta en **clases** (*bins*) $[a_j,a_{j+1})$ de ancho $h$ y se cuenta la **frecuencia** $n_j$ de datos en cada una. El **histograma** (*histogram*) de densidad dibuja sobre la clase $j$ un rectángulo de altura

$$
\hat f_j=\frac{n_j}{n\,h},\tag{1.1}
$$

de modo que el área de cada barra es la proporción $n_j/n$ de datos en la clase y el área total es 1.

Con clases de 500 horas, las 40 baterías dan las frecuencias 10, 8, 10, 4, 3, 1, 3 y 1: muchas duran poco y pocas duran mucho, la forma de la exponencial.

*Diagrama: **El histograma de las 40 baterías.** Clases de 500 horas entre 0 y 4000, con alturas en densidad, y encima la densidad exponencial con media 1231,35. Debajo, las marcas de la media (1231) y de la mediana (1107).* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-2))

El histograma depende del ancho y del origen de las clases: muy angostas dan picos de puro azar; muy anchas borran la forma. La regla de **Sturges** (1926) usa $\lceil1+\log_2n\rceil$ clases (7 aquí, de unas 527 horas); la de **Freedman-Diaconis** (1981), $h=2\,\mathrm{RIC}\,n^{-1/3}=606$ horas, con el rango intercuartílico que se define más abajo; la de **Scott** (1979), $h=3{,}49\,s\,n^{-1/3}=983$. Son puntos de partida, no leyes.

> **Laboratorio interactivo: El histograma que cambia: mueve el ancho de las clases sobre las mismas duraciones de baterías y mira cómo aparecen y desaparecen modas**
>
> Mueve el ancho de las clases entre 50 y 1500 horas y el corrimiento del origen. Las barras que son más altas que sus dos vecinas, las modas locales, se pintan de naranja, y la lectura las cuenta. Los botones ponen los anchos de Sturges, Freedman-Diaconis y Scott. Busca un ancho con cuatro modas y después mueve solo el origen: mira cuántas sobreviven.
>
> Las alturas están en densidad: cada barra mide (cuántas baterías)/(40 × ancho), y el área total es 1. Así el histograma se compara con una densidad aunque cambies el ancho.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-2

El **diagrama de tallo y hojas** (*stem-and-leaf plot*) de John Tukey (*Exploratory Data Analysis*, 1977) es un histograma acostado que conserva los números: cada dato se parte en un tallo (las cifras de adelante) y una hoja (la siguiente), y las hojas se escriben en orden a la derecha de su tallo.

*Diagrama: **Tallo y hojas de las 40 duraciones.** Ocho renglones: tallo 0 con hojas 0011223444 y 55567789, tallo 1 con 0011112234 y 5556, tallo 2 con 022 y 8, tallo 3 con 123 y 7. La columna de la derecha cuenta las hojas. La forma es la del histograma, pero se puede leer cada dato truncado a la centena.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-3))

El **diagrama de caja** (*box plot*), también de Tukey, va del primer al tercer cuartil (definidos en la sección siguiente), con una raya en la mediana. Los **bigotes** (*whiskers*) llegan hasta el dato más extremo que no pasa de las **cercas** (*fences*) $Q_1-1{,}5\,\mathrm{RIC}$ y $Q_3+1{,}5\,\mathrm{RIC}$, y los datos que pasan las cercas se dibujan sueltos como posibles **atípicos** (*outliers*).

**Ejemplo 1.5** (la caja de las 40 baterías). Con $Q_1=506$, mediana $1107$ y $Q_3=1542{,}25$, el rango intercuartílico es $1036{,}25$. Las cercas son $506-1554{,}375=-1048{,}375$ y $1542{,}25+1554{,}375=3096{,}625$. El bigote izquierdo llega al mínimo, 22; por arriba pasan la cerca 3131, 3201, 3338 y 3712, que se dibujan sueltos, y el bigote llega a 2837. No son errores: en una exponencial la cerca deja afuera casi el 5 % de los datos ([Ejercicio 1.6](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-ejr-cerca)); la regla de Tukey se pensó para datos casi normales, donde deja afuera el 0,7 %.

*Diagrama: **Anatomía de un diagrama de caja.** La caja de las 40 duraciones con sus cinco números (22, 506, 1107, 1542,25 y 2837 como extremo del bigote), la cerca superior 3096,6 punteada, los cuatro atípicos sueltos y la media como un rombo. Debajo, los 40 datos como puntos apilados, para ver qué resume cada parte de la caja.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-4))

**Definición 1.6** (función de distribución empírica). La **función de distribución empírica** (*empirical distribution function*) de los datos $x_1,\dots,x_n$ es

$$
\hat F_n(t)=\frac{\#\{i:\ x_i\le t\}}{n}=\frac1n\sum_{i=1}^n\mathbf 1\{x_i\le t\},\qquad t\in\mathbb R.\tag{1.2}
$$

**Proposición 1.7** (la empírica es una función de distribución). $\hat F_n$ es no decreciente, continua por la derecha, vale $0$ antes de $x_{(1)}$ y $1$ desde $x_{(n)}$, y en cada valor $v$ que aparece $k$ veces entre los datos salta $k/n$. Es la función de distribución de la **distribución empírica** $P_n$, la que pone masa $1/n$ en cada dato. Su media es $\bar x$ y su varianza es $\frac1n\sum(x_i-\bar x)^2$.

La idea: $\hat F_n$ promedia $n$ escalones $\mathbf 1\{x_i\le t\}$, cada uno la función de distribución de una masa en $x_i$.

**Demostración · [Proposición 1.7](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-fde-prop).** Cada sumando $\mathbf 1\{x_i\le t\}$ vale $0$ si $t<x_i$ y $1$ si $t\ge x_i$: es no decreciente, continuo por la derecha y salta 1 en $x_i$. El promedio conserva esas propiedades, y su salto en $v$ es la suma de los saltos de los sumandos con $x_i=v$ dividida entre $n$: $k/n$. Si $t<x_{(1)}$ todos los sumandos son $0$ y si $t\ge x_{(n)}$ todos son $1$. Una variable $Y$ con $P(Y=v)=k_v/n$ para cada valor $v$ que aparece $k_v$ veces cumple $P(Y\le t)=\sum_{v\le t}k_v/n=\hat F_n(t)$. Su esperanza es $\sum_v v\,k_v/n=\frac1n\sum_ix_i=\bar x$ y su varianza es $E(Y-\bar x)^2=\frac1n\sum_i(x_i-\bar x)^2$. $\blacksquare$

∎

*Diagrama: **La escalera empírica frente a la curva del modelo.** $\hat F_{40}$ de las baterías, con escalones de $1/40$ (doble en 1120, que aparece dos veces), y la función de distribución exponencial de media 1200 punteada. En $t=1000$ la escalera vale $0{,}45$ y la curva $0{,}565$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-5))

Si los datos son una muestra de $F$, el teorema de Glivenko-Cantelli dice que $\sup_t|\hat F_n(t)-F(t)|\to0$ casi seguramente; está demostrado en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/07-leyes-de-los-grandes-numeros.html) y el [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html) lo usa para la prueba de Kolmogorov-Smirnov.

## Medidas de posición: media, mediana, moda y cuantiles

> **Imagínalo así.** Pon las 40 baterías sobre una regla, cada una en la marca de sus horas: el punto donde la regla se equilibra sobre un dedo es la media, y el que deja 20 a cada lado es la mediana. Si una batería se va muy lejos, el equilibrio se corre mucho, por su brazo de palanca; la mitad no se entera.

**Definición 1.8** (media, mediana y moda). La **media** (*mean*) es $\bar x=\frac1n\sum_{i=1}^nx_i$. La **mediana** (*median*) es el dato central de los datos ordenados: $x_{((n+1)/2)}$ si $n$ es impar y $\tfrac12\bigl(x_{(n/2)}+x_{(n/2+1)}\bigr)$ si $n$ es par. La **moda** (*mode*) es el valor más frecuente; en datos continuos, la clase más alta de un histograma.

Para las 40 baterías, la suma es $49\,254$, $\bar x=1231{,}35$ horas y la mediana es $\tfrac12(1094+1120)=1107$: la cola derecha arrastra a la media. La moda tiene sentido con un conteo, como las fallas por día: en 60 días hubo 0 fallas en 8, una en 17, dos en 14, tres en 11, cuatro en 4, cinco en 4, seis en 1 y siete en 1; la moda es 1, la mediana 2 y la media 2,117. La media y la mediana son los mejores centros para dos formas de medir la distancia.

**Proposición 1.9** (qué minimizan la media y la mediana). Para todo número $c$,

1. $\displaystyle\sum_{i=1}^n(x_i-c)^2=\sum_{i=1}^n(x_i-\bar x)^2+n(\bar x-c)^2$, así que $c\mapsto\sum(x_i-c)^2$ tiene su único mínimo en $c=\bar x$;
2. $c\mapsto\sum_{i=1}^n|x_i-c|$ alcanza su mínimo en la mediana (y en todo punto entre $x_{(n/2)}$ y $x_{(n/2+1)}$ si $n$ es par).

La idea: sumar y restar $\bar x$ separa la primera suma en una parte fija y un cuadrado; la pendiente de la segunda es el número de datos a la izquierda menos el de la derecha.

**Demostración · [Proposición 1.9](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-minimos).** **1.** Escribe $x_i-c=(x_i-\bar x)+(\bar x-c)$ y eleva al cuadrado:

$$
\sum(x_i-c)^2=\sum(x_i-\bar x)^2+2(\bar x-c)\sum(x_i-\bar x)+n(\bar x-c)^2.
$$

El término del medio es cero, porque $\sum(x_i-\bar x)=\sum x_i-n\bar x=0$. Lo que queda es una constante más $n(\bar x-c)^2\ge0$, que solo vale cero en $c=\bar x$.

**2.** $g(c)=\sum|x_i-c|$ es continua y lineal a trozos, con quiebres en los datos. Fuera de ellos, $g'(c)=L(c)-D(c)$, donde $L(c)$ y $D(c)$ cuentan los datos a la izquierda y a la derecha de $c$, porque $|x_i-c|$ tiene derivada $+1$ si $x_i<c$ y $-1$ si $x_i>c$. Para $c<x_{(\lceil n/2\rceil)}$ hay más datos a la derecha que a la izquierda y $g$ baja; para $c>x_{(\lfloor n/2\rfloor+1)}$ hay más a la izquierda y $g$ sube. Si $n$ es impar, los dos índices coinciden con $(n+1)/2$ y el mínimo está en $x_{((n+1)/2)}$. Si $n$ es par, entre $x_{(n/2)}$ y $x_{(n/2+1)}$ hay $n/2$ datos a cada lado, $g'=0$, y $g$ es constante y mínima en todo ese tramo, que contiene la mediana. $\blacksquare$

∎

Un dato lejano pesa en $\sum(x_i-c)^2$ con su distancia al cuadrado y jala a la media; en $\sum|x_i-c|$ pesa solo con su signo. Los **cuantiles** (*quantiles*) generalizan la mediana: el cuantil $p$ deja, más o menos, una fracción $p$ de los datos a su izquierda. Los de $p=0{,}25$, $0{,}5$ y $0{,}75$ son los **cuartiles** (*quartiles*) $Q_1$, $Q_2$ y $Q_3$. El «más o menos» es el problema: con 40 datos, cualquier número entre $x_{(10)}=479$ y $x_{(11)}=515$ deja una cuarta parte a la izquierda, y cada convención elige uno.

**Definición 1.10** (cuantil muestral). El **cuantil empírico** de orden $p\in(0,1)$ es la inversa generalizada de $\hat F_n$,

$$
\hat Q(p)=\inf\{t:\ \hat F_n(t)\ge p\}=x_{(\lceil np\rceil)}.\tag{1.3}
$$

Las convenciones que interpolan eligen una **posición** $h(n,p)$, la cortan en su parte entera $k=\lfloor h\rfloor$ y su parte fraccionaria $f=h-k$, y toman

$$
\hat Q(p)=x_{(k)}+f\,\bigl(x_{(k+1)}-x_{(k)}\bigr).\tag{1.4}
$$

Con la numeración de Hyndman y Fan (1996): tipo 5 (Hazen), $h=np+\tfrac12$; tipo 6 (Weibull), $h=(n+1)p$; tipo 7, $h=(n-1)p+1$. Si $h<1$ o $h>n$ se toma $x_{(1)}$ o $x_{(n)}$.

La igualdad sale de que $\hat F_n(x_{(k)})\ge k/n$ y $\hat F_n(t)<k/n$ si $t<x_{(k)}$: el primer escalón que llega a $p$ es el del dato $\lceil np\rceil$. Es el tipo 1. Las interpoladas lo suavizan: el tipo 6 usa que $E\,F(X_{(k)})=k/(n+1)$, el tipo 5 pone cada dato en el centro de su escalón y el tipo 7 hace que el mínimo y el máximo sean los cuantiles $0$ y $1$.

**Ejemplo 1.11** (cuatro primeros cuartiles para los mismos datos). Con $n=40$ y $p=0{,}25$: el tipo 1 da $x_{(10)}=479$. El tipo 6 tiene $h=41\cdot0{,}25=10{,}25$ y da $479+0{,}25\cdot36=488$. El tipo 5, $h=10{,}5$, da $497$. El tipo 7, $h=39\cdot0{,}25+1=10{,}75$, da $479+0{,}75\cdot36=506$. Para $Q_3$, con $p=0{,}75$: $1542$, $1542{,}75$, $1542{,}5$ y $1542{,}25$. NumPy (`np.percentile`, que por omisión usa `method="linear"`), R (`quantile`, `type = 7`) y la función CUARTIL.INC de las hojas de cálculo usan el tipo 7; CUARTIL.EXC usa el tipo 6. En este curso, salvo que se diga otra cosa, los cuartiles son los del tipo 7: $Q_1=506$, $Q_3=1542{,}25$.

*Diagrama: **Dónde cae el primer cuartil según la convención.** Los datos ordenados $x_{(9)}=436$ a $x_{(12)}=538$ sobre una recta, y debajo cuatro marcas para $p=0{,}25$: tipo 1 en 479, tipo 6 en 488, tipo 5 en 497 y tipo 7 en 506, cada una con su posición $h$. Entre $x_{(10)}$ y $x_{(11)}$ hay 36 horas y cada convención toma una fracción distinta del salto.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-6))

> **Laboratorio interactivo: Calculadora de cuartiles paso a paso: escribe tus datos y mira cómo se ordenan, dónde cae cada posición y por qué dos convenciones distintas dan cuartiles algo distintos**
>
> Escribe tus datos (o usa los botones: diez baterías, las 40 o las 20 autonomías) y mueve $p$. El laboratorio los ordena, calcula la posición $h$ de los tipos 1, 5, 6 y 7, dice entre qué dos datos ordenados cae y con qué fracción interpola, y dibuja las cuatro marcas en un acercamiento a esa zona. Mira qué pasa con la diferencia entre convenciones al pasar de 10 a 40 datos, y busca un $p$ en que las cuatro coinciden.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-5

Con diez datos, el primer cuartil va de 431 a 576,5 según la convención. El [cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html) estudia los cuantiles muestrales como estimadores. Una advertencia de notación: $\hat Q(p)$ deja $p$ a la **izquierda**; los cuantiles de la normal, la $t$ y la $\chi^2$ del curso dejan $\alpha$ a la **derecha** ($P(Z>z_\alpha)=\alpha$), convención que fija el [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html).

## Medidas de dispersión: rango, varianza, desviación típica y rango intercuartílico

Dos lotes con la misma vida media pueden ser muy distintos: uno con todas las baterías entre 1100 y 1300 horas y otro con la mitad muriendo antes de 300.

**Definición 1.12** (medidas de dispersión)

- **Rango** (*range*): $x_{(n)}-x_{(1)}$.
- **Varianza muestral** (*sample variance*): $s^2=\dfrac1{n-1}\displaystyle\sum_{i=1}^n(x_i-\bar x)^2$, y **desviación típica** (*standard deviation*) $s=\sqrt{s^2}$.
- **Rango intercuartílico** (*interquartile range*, RIC): $Q_3-Q_1$.
- **Desviación absoluta mediana** (*median absolute deviation*, MAD): la mediana de los $|x_i-\tilde x|$, donde $\tilde x$ es la mediana.
- **Coeficiente de variación** (*coefficient of variation*): $s/\bar x$, si $\bar x>0$.

¿Por qué $n-1$? La suma de cuadrados se mide alrededor de $\bar x$, el punto que la hace mínima ([Proposición 1.9](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-minimos)); alrededor de la media verdadera sería mayor. Dividir entre $n-1$ compensa esa diferencia en promedio: el [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html) demuestra que $E(S^2)=\sigma^2$. La versión con $n$, la varianza de la distribución empírica, se escribe $\hat\sigma^2$ y reaparece en el [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html).

**Ejemplo 1.13** (la dispersión de las 40 baterías). El rango es $3712-22=3690$ horas. La varianza es $s^2=928\,160{,}49$ y la desviación típica $s=963{,}41$ horas; con $n$ en el denominador saldría $951{,}29$. El rango intercuartílico es $1036{,}25$, la MAD $554{,}5$ y el coeficiente de variación $963{,}41/1231{,}35=0{,}78$. En la exponencial el coeficiente de variación teórico es $1$; la muestra queda por debajo porque 40 datos rara vez incluyen la cola más lejana. La autonomía de las 20 baterías tiene media $11{,}645$ horas y $s=0{,}7068$: un coeficiente de $0{,}06$.

**Proposición 1.14** (cambio de unidades). Si $y_i=a+bx_i$ con $b\ne0$, entonces $\bar y=a+b\bar x$, $s_y=|b|\,s_x$, el rango, el RIC y la MAD se multiplican por $|b|$ y, si $b>0$, cada cuantil de cualquier tipo cumple $\hat Q_y(p)=a+b\,\hat Q_x(p)$.

**Demostración · [Proposición 1.14](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-lineal).** $\bar y=\frac1n\sum(a+bx_i)=a+b\bar x$, luego $y_i-\bar y=b(x_i-\bar x)$ y $s_y^2=b^2s_x^2$. Si $b>0$ la transformación conserva el orden, así que $y_{(k)}=a+bx_{(k)}$; la fórmula [(1.4)](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#eq:inf01-interp) es afín en los datos ordenados con la misma $h$, y da $\hat Q_y(p)=a+b\hat Q_x(p)$. El RIC y el rango son diferencias de cuantiles: se multiplican por $b$. Si $b<0$ el orden se invierte, $y_{(k)}=a+bx_{(n+1-k)}$, y las diferencias se multiplican por $|b|$. Para la MAD, $|y_i-\tilde y|=|b|\,|x_i-\tilde x|$. $\blacksquare$

∎

La desigualdad de Chebyshev de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) tiene una versión para los datos mismos, sin modelo.

**Proposición 1.15** (Chebyshev para datos). Para $k>0$, la proporción de datos con $|x_i-\bar x|\ge k\,s$ es a lo sumo $\dfrac{n-1}{n\,k^2}<\dfrac1{k^2}$.

**Demostración · [Proposición 1.15](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-chebyshev).** Sea $m$ el número de datos con $|x_i-\bar x|\ge ks$. Cada uno aporta al menos $k^2s^2$ a la suma de cuadrados, y los demás aportan algo no negativo: $(n-1)s^2=\sum(x_i-\bar x)^2\ge m\,k^2s^2$. Si $s>0$, se divide entre $n\,k^2s^2$ y queda $m/n\le(n-1)/(nk^2)$. Si $s=0$, todos los datos son iguales a $\bar x$ y $m=0$. $\blacksquare$

∎

Con las baterías y $k=2$, el intervalo $\bar x\pm2s$ es $(-695{,}5;\ 3158{,}2)$ y quedan afuera 3201, 3338 y 3712: el $7{,}5\,\%$, lejos de la cota $0{,}244$, que vale para cualquier conjunto de datos.

## Forma: asimetría, curtosis y el gráfico cuantil-cuantil

Para saber de qué lado está la cola larga, o si hay más datos lejanos que en una normal, se usan los momentos centrales de la distribución empírica, $m_r=\frac1n\sum(x_i-\bar x)^r$.

**Definición 1.16** (asimetría y curtosis muestrales). El **coeficiente de asimetría** (*skewness*) es $g_1=m_3/m_2^{3/2}$ y la **curtosis en exceso** (*excess kurtosis*) es $g_2=m_4/m_2^2-3$. Sus versiones ajustadas, que dan Excel y `scipy.stats` con `bias=False`, son

$$
G_1=\frac{\sqrt{n(n-1)}}{n-2}\,g_1,\qquad G_2=\frac{n-1}{(n-2)(n-3)}\bigl((n+1)g_2+6\bigr).\tag{1.5}
$$

Las dos son adimensionales. La normal tiene asimetría y curtosis en exceso $0$; la exponencial, $2$ y $6$. Con asimetría positiva la cola larga está a la derecha y, casi siempre, la media queda a la derecha de la mediana; el «casi» es serio, sobre todo con datos discretos.

**Ejemplo 1.17** (la forma de las 40 baterías). $g_1=1{,}0089$ y $G_1=1{,}0089\cdot\sqrt{1560}/38=1{,}0486$; $g_2=0{,}2417$ y $G_2=0{,}4413$. La asimetría es positiva, aunque menor que el $2$ de la exponencial, y la curtosis queda lejos de $6$: en muestras chicas estos coeficientes varían mucho y subestiman las colas largas. Las 20 autonomías tienen $G_1=0{,}034$, casi simétricas. Las 30 celdas del ensayo de ciclos (el porcentaje de capacidad que retienen tras 500 ciclos, en el laboratorio siguiente) tienen media $95{,}09$, mediana $96{,}35$ y $G_1=-2{,}23$: la cola larga está a la izquierda.

> **Laboratorio interactivo: Predice antes de mirar: ¿la media de estas duraciones queda a la izquierda o a la derecha de la mediana? Elige, revela el diagrama de caja y comprueba tu respuesta con el coeficiente de asimetría**
>
> El laboratorio muestra solo los puntos de un conjunto de datos de la fábrica (vida en el banco, autonomía, fallas por día o capacidad retenida tras 500 ciclos) con una frase sobre la variable. Apuesta de qué lado de la mediana queda la media y pulsa «Revelar»: aparecen la caja, la mediana, la media y el coeficiente de asimetría $G_1$, con la explicación. La lectura lleva la cuenta de tus aciertos.
>
> Primero mira los puntos y apuesta. La caja, la media y la mediana solo aparecen al pulsar «Revelar».
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-3

**Definición 1.18** (gráfico cuantil-cuantil). Dada una función de distribución de referencia $G$ continua y estrictamente creciente, el **gráfico cuantil-cuantil** (*Q-Q plot*) de los datos contra $G$ dibuja los $n$ puntos

$$
\Bigl(G^{-1}(p_i),\ x_{(i)}\Bigr),\qquad p_i=\frac{i-\frac12}{n},\quad i=1,\dots,n.\tag{1.6}
$$

**Proposición 1.19** (por qué el gráfico es una recta). Si los datos vienen de $F(x)=G\bigl((x-\mu)/\sigma\bigr)$, con $\sigma>0$, los cuantiles de $F$ son $F^{-1}(p)=\mu+\sigma\,G^{-1}(p)$. Por eso, si $x_{(i)}$ está cerca de $F^{-1}(p_i)$, los puntos quedan cerca de la recta de ordenada $\mu$ en el origen y pendiente $\sigma$.

**Demostración · [Proposición 1.19](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-qq-recta).** $F(\mu+\sigma G^{-1}(p))=G(G^{-1}(p))=p$, y como $F$ es estrictamente creciente ese es el único punto donde vale $p$. Que $x_{(i)}$ esté cerca de $F^{-1}(p_i)$ es lo que dice $\hat F_n\approx F$: en $x_{(i)}$ la empírica vale $i/n$, cerca de $p_i$. $\blacksquare$

∎

No hace falta conocer $\mu$ ni $\sigma$: basta mirar si los puntos forman una recta. Si se doblan, la forma dice cómo difieren las colas: una curva convexa indica asimetría a la derecha; una S con los extremos hacia afuera, colas más pesadas que las del modelo; hacia adentro, más livianas.

**Ejemplo 1.20** (las baterías contra la normal y contra la exponencial). Contra la normal, las 40 baterías dibujan una curva convexa, con correlación $0{,}949$. Contra la exponencial de media 1, con $G^{-1}(p)=-\log(1-p)$, siguen una recta con correlación $0{,}976$, pendiente $971$ y ordenada $269$: la cola de esta muestra es algo más corta que la del modelo.

*Diagrama: **Dos gráficos cuantil-cuantil de los mismos datos.** A la izquierda, las 40 duraciones ordenadas contra los cuantiles de la normal estándar: una curva convexa, $r=0{,}949$. A la derecha, contra los cuantiles de la exponencial de media 1: casi una recta, $r=0{,}976$. Cada panel con su recta de referencia punteada.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-7))

> **Laboratorio interactivo: El gráfico cuantil-cuantil que se dobla: cambia la población de la que salen las 40 duraciones (normal, exponencial, uniforme, t con 3 grados de libertad) y mira cómo los puntos se curvan en las colas**
>
> Elige la población y el tamaño de la muestra; con semilla 2026 se simula la muestra y se dibuja su gráfico cuantil-cuantil normal, con los datos estandarizados y la recta $y=x$. Los puntos de las colas que se apartan de la recta se pintan de naranja. La lectura da la correlación del gráfico, $G_1$ y $G_2$. La última opción usa las 40 baterías reales. Cambia la semilla con $n=20$ y con $n=400$: mira cuánto se mueven los extremos.
>
> Cada punto es (Φ⁻¹((i − ½)/n), z₍ᵢ₎), con z = (x − x̄)/s. Si la población es normal, los puntos siguen la recta. Mira sobre todo los extremos: ahí se ve la forma de las colas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-4

## Robustez: qué medida se rompe con un solo dato atípico

> **Imagínalo así.** En una reunión de diez personas el ingreso promedio es de 3000 dólares al mes. Entra una que gana 3 millones: el promedio pasa de 270 000 dólares y ya no describe a nadie; el mediano casi no se mueve. Una medida es **robusta** (*robust*) cuando un dato raro no puede llevársela a cualquier parte.

Con las 40 baterías más un dato de 15 000 horas (un error de registro o una celda excepcional):

| medida | 40 datos | 41 con el atípico |
|---|---|---|
| media | 1231,35 | 1567,17 |
| mediana | 1107 | 1120 |
| desviación típica | 963,41 | 2351,33 |
| rango intercuartílico | 1036,25 | 1028 |
| MAD | 554,5 | 582 |
| media recortada al 10 % | 1106,59 | 1167,94 |

La media sube 336 horas y la desviación típica se multiplica por 2,4; la mediana se mueve 13 horas. La **media recortada** (*trimmed mean*) al $\alpha$, que quita el $\alpha$ más bajo y el $\alpha$ más alto de los datos y promedia el resto, queda entre las dos.

**Definición 1.21** (punto de ruptura y curva de sensibilidad). El **punto de ruptura** (*breakdown point*) de un estadístico $T$ en los datos $x$ es la menor proporción $m/n$ de datos que, reemplazados por valores arbitrarios, pueden llevar a $T$ tan lejos como se quiera. La **curva de sensibilidad** (*sensitivity curve*, SC) de $T$ en $x_1,\dots,x_{n-1}$ es

$$
\mathrm{SC}(t)=n\bigl(T(x_1,\dots,x_{n-1},t)-T(x_1,\dots,x_{n-1})\bigr),
$$

el efecto de agregar un dato en $t$.

**Proposición 1.22** (la media se rompe con un dato; la mediana, con la mitad). El punto de ruptura de la media es $1/n$ y el de la mediana es $\lfloor (n+1)/2\rfloor/n$, que tiende a $1/2$. La curva de sensibilidad de la media es la recta $\mathrm{SC}(t)=t-\bar x_{n-1}$, no acotada; la de la mediana es acotada.

**Demostración · [Proposición 1.22](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-ruptura-prop).** **Media.** Reemplazar $x_j$ por $t$ cambia la media en $(t-x_j)/n$, sin límite: un dato basta. Y $T(x_1,\dots,x_{n-1},t)=\frac{(n-1)\bar x_{n-1}+t}{n}$, así que $\mathrm{SC}(t)=t-\bar x_{n-1}$.

**Mediana.** Sean $a$ y $b$ el menor y el mayor de los datos originales, y $y_{(1)}\le\dots\le y_{(n)}$ los datos después de reemplazar $m$ de ellos. Los $n-m$ originales que quedan son todos $\le b$, así que hay al menos $n-m$ valores $\le b$ y $y_{(n-m)}\le b$. A lo sumo $m$ valores (los nuevos) pueden ser menores que $a$, así que $y_{(m+1)}\ge a$. Si $n$ es impar, la mediana es $y_{((n+1)/2)}$ y queda en $[a,b]$ cuando $m+1\le\frac{n+1}2\le n-m$, es decir, cuando $m\le\frac{n-1}2$. Si $n$ es par, es el promedio de $y_{(n/2)}$ y $y_{(n/2+1)}$, y queda en $[a,b]$ cuando $m+1\le\frac n2$ y $\frac n2+1\le n-m$, es decir, cuando $m\le\frac n2-1$. En los dos casos la condición es $m<\lfloor(n+1)/2\rfloor$, y entonces la mediana no puede irse lejos. Con $m=\lfloor(n+1)/2\rfloor$ datos reemplazados por un valor $t$ muy grande, esos $m$ ocupan las posiciones $n-m+1,\dots,n$, y $n-m+1$ es $\frac{n+1}2$ si $n$ es impar y $\frac n2+1$ si es par: la mediana es $t$, o al menos la mitad de $t$ más algo acotado, y se va a infinito con $t$. Para la curva de sensibilidad, agregar un dato $t$ a $n-1\ge2$ datos es como tener un dato arbitrario entre $n$, y $1<\lfloor(n+1)/2\rfloor$: la mediana queda entre el menor y el mayor de los $n-1$ datos originales para todo $t$, y $|\mathrm{SC}(t)|\le n\,(x_{(n-1)}-x_{(1)})$. $\blacksquare$

∎

Con $n=40$, la mediana aguanta 19 datos absurdos; la media recortada al $\alpha$ aguanta cerca de una proporción $\alpha$ ([Ejercicio 1.7](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-ejr-ruptura)).

*Diagrama: **Curvas de sensibilidad con las baterías.** A 39 de las duraciones (sin la mayor) se les agrega un dato $t$ entre 0 y 15 000 horas. La media sube en línea recta de 1139 a 1514 sin detenerse; la media recortada al 10 % sube de 1024 a 1107 y se queda quieta; la mediana solo se mueve entre 1076 y 1107.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-8))

> **Laboratorio interactivo: Arrastra un punto de la muestra hacia la derecha y mira cómo se mueven la media, la mediana y la desviación típica**
>
> Las 40 duraciones están sobre un eje, con la franja de la media más o menos una desviación típica, la caja de los cuartiles, la media y la mediana. Arrastra el punto naranja (la batería que más duró, la que menos o una del centro) o usa el deslizador hasta 20 000 horas. La lectura da los cuatro resúmenes con su cambio respecto de los datos originales y comprueba que la media se mueve exactamente un cuarentavo de lo que mueves el punto.
>
> Arrastra el punto naranja con el ratón o con el dedo, o usa el deslizador. El eje se estira solo cuando el punto se va lejos.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-lab-1

### Práctica (en la terminal): Describe 40 duraciones simuladas, con y sin un dato atípico

Vas a crear la carpeta de prácticas del curso, `inferencia`, con su entorno virtual, y a describir 40 duraciones exponenciales simuladas de media 1200 horas, con y sin un dato de 15 000 horas. Necesitas Python 3.10 o más reciente. Todas las prácticas usan esta carpeta; estos comandos la crean e instalan NumPy, SciPy, Matplotlib, SymPy y statsmodels.

```
# Windows
mkdir $HOME\inferencia
cd $HOME\inferencia
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib sympy statsmodels

# macOS y Linux
mkdir -p ~/inferencia
cd ~/inferencia
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib sympy statsmodels
```

1. Guarda este programa como `describir_baterias.py` dentro de `inferencia`.

```
"""Describe 40 duraciones exponenciales simuladas y repite con un dato atípico añadido.

Uso: python describir_baterias.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

rng = np.random.default_rng(2026)
vida = np.round(rng.exponential(scale=1200, size=40))   # media 1200 h: el banco de vida acelerada
con_atipico = np.append(vida, 15000)                    # una batería que duró 15 000 h (o un error de registro)

def describir(nombre, x):
    q1, mediana, q3 = np.percentile(x, [25, 50, 75])    # tipo 7, la convención por omisión de NumPy
    print(f"\n{nombre} (n = {len(x)})")
    print(f"  media {x.mean():9.2f}   mediana {mediana:8.1f}")
    print(f"  desviación típica {x.std(ddof=1):9.2f}   rango intercuartílico {q3 - q1:8.2f}")
    print(f"  mínimo {x.min():.0f}   Q1 {q1:.2f}   Q3 {q3:.2f}   máximo {x.max():.0f}")
    print(f"  asimetría {stats.skew(x, bias=False):6.3f}   curtosis en exceso {stats.kurtosis(x, bias=False):6.3f}")

describir("40 duraciones simuladas", vida)
describir("las mismas con un atípico de 15 000 h", con_atipico)
print("\nOtras convenciones para Q1 y Q3 de las 40:")
for metodo in ["inverted_cdf", "hazen", "weibull", "linear"]:
    print(f"  {metodo:13s}", np.percentile(vida, [25, 75], method=metodo))

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
ejes[0].hist(vida, bins=np.arange(0, 4001, 500), density=True, alpha=0.6, label="40 duraciones")
x = np.linspace(0, 4000, 300)
ejes[0].plot(x, stats.expon(scale=vida.mean()).pdf(x), lw=2, label="exponencial ajustada")
ejes[0].set_xlabel("horas")
ejes[0].legend()
ejes[1].boxplot([vida, con_atipico], orientation="horizontal")
ejes[1].set_yticks([1, 2], ["40 datos", "con atípico"])
ejes[1].set_xlabel("horas")
plt.tight_layout()
plt.savefig("describir_baterias.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python describir_baterias.py
```

3. Si prefieres R, guarda este guion como `describir_baterias.R` y córrelo con R instalado (`Rscript describir_baterias.R`) o pégalo en [webR](https://webr.r-wasm.org/latest/), que corre R en el navegador sin instalar nada. R no reproduce el generador de NumPy, así que el guion escribe los 40 datos.

```
# Describe las 40 duraciones de la fábrica y repite con un dato atípico añadido.
vida <- c(179, 1519, 515, 824, 1173, 1282, 1542, 22, 1094, 761, 2027, 3338, 1647, 538, 201,
          659, 333, 1120, 436, 1261, 3712, 569, 1058, 67, 1543, 1440, 971, 2280, 479, 3131,
          1190, 1120, 701, 1369, 429, 2247, 3201, 193, 2837, 246)
con_atipico <- c(vida, 15000)

summary(vida)                      # mínimo, cuartiles (tipo 7), media y máximo
summary(con_atipico)
c(sd(vida), IQR(vida))             # desviación típica (con n - 1) y rango intercuartílico
c(sd(con_atipico), IQR(con_atipico))
quantile(vida, c(0.25, 0.75), type = 6)   # la convención de Weibull
boxplot(list("40 datos" = vida, "con atípico" = con_atipico), horizontal = TRUE)
```

**Qué observar:** la muestra simulada con semilla 2026 es exactamente la de las 40 baterías de la fábrica: media $1231{,}35$, mediana $1107$, $s=963{,}41$, rango intercuartílico $1036{,}25$, asimetría $1{,}049$. Con el atípico, la media sube a $1567{,}17$ y la desviación típica a $2351{,}33$, mientras la mediana pasa a $1120$ y el rango intercuartílico a $1028$. La asimetría salta a $4{,}89$ y la curtosis en exceso de $0{,}44$ a $27{,}8$: un solo dato decide los momentos altos. Las cuatro convenciones dan $Q_1$ igual a 479, 497, 488 y 506. En R, `summary` redondea los cuartiles a cuatro cifras (506 y 1542), `sd` da 963,4109 y el tipo 6 da 488 y 1542,75.

*Diagrama: **¿Qué resumen usar?** Un diagrama de decisión que empieza por «mira el gráfico». Si la variable es cualitativa: frecuencias y moda. Si es cuantitativa y no hay atípicos ni cola larga: media y desviación típica. Si los hay, ¿es un error de medida? Si lo es, se corrige y se vuelve a empezar; si es real, mediana y rango intercuartílico (o una media recortada), y el atípico se informa aparte. En todos los casos, informar $n$ y mostrar el gráfico.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-9))

## Por qué describir no basta: la pregunta de la inferencia

A la fábrica no le interesan esas 40 baterías, que ya están destruidas: le interesa la producción. Si mañana se prueban otras 40, la media será otra.

*Diagrama: **Otras 40 baterías, otros números.** Seis muestras de 40 duraciones de la misma población exponencial de media 1200: la de la fábrica y cinco simuladas con semilla 2026 a continuación. Sus medias son 1231, 1434, 1633, 1439, 1252 y 1219, y sus medianas también cambian. La línea punteada marca $\theta=1200$, que ninguna muestra ve directamente.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#01-diagrama-10))

Esa variación es el objeto del curso:

- **Estimar**: ¿cuánto vale la vida media $\theta$? ¿Es el promedio la mejor función de los datos? (caps. [3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) a [5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html)).
- **Acotar**: ¿entre qué valores está $\theta$, con una garantía? Con el modelo exponencial, la respuesta será un intervalo de 923,8 a 1723,6 horas con 95 % de confianza ([cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)).
- **Decidir**: el proveedor afirma que $\theta=1200$; ¿los datos lo contradicen? ([cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html) y [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html)).
- **Comprobar el modelo**: ¿es razonable la exponencial? ([cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html)). ¿Y sin suponer ningún modelo? ([cap. 11](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html) y [cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html)).

Para contestar, cada $x_i$ se trata como el valor observado de una variable aleatoria $X_i$, y cada estadístico como una variable aleatoria con su distribución: es el paso del [cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html). La forma de los datos sigue mandando: un intervalo con la $t$ de Student, que supone normalidad, daría para las baterías (923,2; 1539,5), y la asimetría que vimos avisa que no merece confianza.

> **En la práctica.** **Resumir antes de modelar, en cada herramienta.** En Python, `scipy.stats.describe` da el tamaño, el mínimo y el máximo, la media, la varianza con $n-1$, la asimetría y la curtosis (con `bias=True` por omisión: $g_1$ y $g_2$); `numpy.percentile` acepta los métodos de Hyndman y Fan con `method`, y `pandas.DataFrame.describe` imprime los cuartiles del tipo 7. En R son `summary`, `quantile(x, type = …)`, `boxplot` y `qqnorm`. Los tableros de producción muestran diagramas de caja por lote y por turno, y el control estadístico de procesos vigila una línea con medias y rangos de subgrupos ([Muestreo y control de calidad](https://aaramirez.github.io/mate-muestreo/temario.html)). En confiabilidad, el gráfico cuantil-cuantil contra la exponencial o la Weibull es el primer paso antes de ajustar un modelo de vida. Matplotlib, Seaborn y ggplot2 dibujan los bigotes con la regla de $1{,}5$ RIC de Tukey.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Con las fallas por día de los 60 días (0: 8 días, 1: 17, 2: 14, 3: 11, 4: 4, 5: 4, 6: 1, 7: 1), calcula la media, la mediana, la moda y los cuartiles del tipo 7. ¿Qué dice el orden de moda, mediana y media sobre la forma?

**Pista.** La suma es $0\cdot8+1\cdot17+2\cdot14+\dots=127$. Para los cuartiles, $h=59p+1$.

**Solución.** Media $127/60=2{,}117$; mediana: $x_{(30)}=x_{(31)}=2$; moda $1$. Para $Q_1$, $h=15{,}75$ y $x_{(15)}=x_{(16)}=1$, así que $Q_1=1$; para $Q_3$, $h=45{,}25$ y $x_{(45)}=x_{(46)}=3$, $Q_3=3$. Moda < mediana < media: asimetría a la derecha (el coeficiente ajustado es $0{,}87$).

**Ejercicio 1.2** ★☆☆. Las 20 autonomías ordenadas empiezan 10,06; 10,71; 11,06; 11,10; 11,19; 11,21… y terminan …11,93; 12,10; 12,10; 12,54; 12,82; 13,09. Calcula $Q_1$ y $Q_3$ con los tipos 6 y 7 y el rango intercuartílico de cada uno.

**Pista.** Con $n=20$: tipo 7, $h=19p+1$; tipo 6, $h=21p$. $x_{(15)}=11{,}93$ y $x_{(16)}=12{,}10$.

**Solución.** Tipo 7: $h=5{,}75$ da $11{,}19+0{,}75\cdot0{,}02=11{,}205$; $h=15{,}25$ da $11{,}93+0{,}25\cdot0{,}17=11{,}9725$; RIC $0{,}7675$. Tipo 6: $h=5{,}25$ da $11{,}195$; $h=15{,}75$ da $11{,}93+0{,}75\cdot0{,}17=12{,}0575$; RIC $0{,}8625$. Con 20 datos el tipo 6 abre más la caja.

**Ejercicio 1.3** ★★☆. Demuestra que el valor mínimo de $c\mapsto\sum(x_i-c)^2$ es $(n-1)s^2$ y deduce la fórmula de cálculo $\sum(x_i-\bar x)^2=\sum x_i^2-n\bar x^2$. Con las 40 baterías, $\sum x_i^2=96\,847\,172$: comprueba $s^2$.

**Pista.** Usa la identidad de [Proposición 1.9](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-minimos) con $c=\bar x$ y con $c=0$.

**Solución.** Con $c=\bar x$ sale el mínimo $(n-1)s^2$; con $c=0$, $\sum x_i^2=\sum(x_i-\bar x)^2+n\bar x^2$. Con los datos, $96\,847\,172-40\cdot1231{,}35^2=96\,847\,172-60\,648\,912{,}9=36\,198\,259{,}1$, y $s^2=36\,198\,259{,}1/39=928\,160{,}49$. La fórmula resta dos números grandes y casi iguales, y en coma flotante pierde precisión: los programas usan algoritmos estables, como el de Welford.

**Ejercicio 1.4** ★★☆. Sea $n$ impar. Demuestra, sin derivadas, que $\sum|x_i-c|\ge\sum|x_i-\tilde x|$ para todo $c$, emparejando el menor dato con el mayor, el segundo menor con el segundo mayor, etcétera.

**Pista.** Para un par $a\le b$, $|a-c|+|b-c|\ge b-a$, con igualdad si y solo si $c\in[a,b]$.

**Solución.** Con los pares $(x_{(i)},x_{(n+1-i)})$, $i\le(n-1)/2$, queda sola $\tilde x=x_{((n+1)/2)}$. Cada par aporta al menos $x_{(n+1-i)}-x_{(i)}$, con igualdad si $c$ está entre los dos, como $\tilde x$; el dato solo aporta $|\tilde x-c|\ge0$. Sumando, $\sum|x_i-c|\ge\sum_i(x_{(n+1-i)}-x_{(i)})=\sum|x_i-\tilde x|$.

**Ejercicio 1.5** ★★☆. Expresa la vida de las 40 baterías en días y como «horas que faltan para 4000», $y_i=4000-x_i$. ¿Qué pasa con la media, la desviación típica, el coeficiente de variación y $G_1$?

**Pista.** Usa [Proposición 1.14](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#inf01-lineal) y que $G_1$ depende de los datos a través de $(x_i-\bar x)/s$.

**Solución.** En días: media $51{,}31$, $s=40{,}14$; el coeficiente de variación y $G_1$ no cambian, porque $b>0$ se cancela. Con $y=4000-x$, $b=-1$: $\bar y=2768{,}65$, $s_y=963{,}41$ y $G_1=-1{,}0486$: la cola larga pasa a la izquierda.

**Ejercicio 1.6** ★★☆. Sea $X$ exponencial de media $\theta$. Calcula los cuartiles poblacionales, la cerca superior de Tukey $Q_3+1{,}5(Q_3-Q_1)$ y la probabilidad de pasarla. Compara con la normal, en la que la probabilidad de pasar alguna de las dos cercas es $0{,}0070$. ¿Cuántos atípicos se esperan en 40 baterías?

**Pista.** El cuantil $p$ de la exponencial es $-\theta\log(1-p)$.

**Solución.** $Q_1=\theta\log(4/3)$, $Q_3=\theta\log4$, RIC $=\theta\log3$; la cerca es $\theta(\log4+1{,}5\log3)=3{,}034\,\theta$, 3641 horas con $\theta=1200$, y $P(X>3{,}034\,\theta)=e^{-3{,}034}=0{,}048$, casi siete veces la normal. En 40 baterías se esperan $1{,}9$ «atípicos» que no son errores; la muestra tiene 4 sobre su cerca muestral, 3096,6.

**Ejercicio 1.7** ★★★. Sea $T_\alpha$ la media recortada que quita los $g=\lfloor\alpha n\rfloor$ datos más bajos y los $g$ más altos. Demuestra que su punto de ruptura es $(g+1)/n$. ¿Cuánto vale para $n=40$ y $\alpha=0{,}1$?

**Pista.** Con $m\le g$ datos reemplazados, los que quedan en el promedio están entre el menor y el mayor de los datos originales.

**Solución.** Sean $a$ y $b$ el menor y el mayor de los datos originales y $y_{(1)}\le\dots\le y_{(n)}$ los datos tras reemplazar $m\le g$. A lo sumo $m\le g$ valores son menores que $a$, así que $y_{(g+1)}\ge a$; y hay al menos $n-m\ge n-g$ valores $\le b$, así que $y_{(n-g)}\le b$. Los que se promedian son $y_{(g+1)},\dots,y_{(n-g)}$, todos en $[a,b]$, y $T_\alpha$ queda en $[a,b]$. Con $m=g+1$ datos llevados a $+\infty$, después de quitar los $g$ más altos queda uno de ellos en el promedio, que se va a infinito. Punto de ruptura $(g+1)/n$; para $n=40$, $\alpha=0{,}1$: $g=4$ y $5/40=0{,}125$.

**Ejercicio 1.8** ★★★. Demuestra que $\hat F_n(\hat Q(p))\ge p$ y que $\hat Q(p)\le t\iff p\le\hat F_n(t)$, con $\hat Q$ la inversa generalizada [(1.3)](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html#eq:inf01-cuantil). Concluye que si $U$ es uniforme en $(0,1)$, la variable $\hat Q(U)$ tiene función de distribución $\hat F_n$: elegir al azar uno de los datos es lo mismo que aplicar $\hat Q$ a un uniforme.

**Pista.** $\hat F_n$ es continua por la derecha, así que el conjunto $\{t:\hat F_n(t)\ge p\}$ es una semirrecta cerrada $[\hat Q(p),\infty)$.

**Solución.** $A_p=\{t:\hat F_n(t)\ge p\}$ contiene a $x_{(n)}$, no contiene nada menor que $x_{(1)}$ y, por ser $\hat F_n$ no decreciente, es una semirrecta; por la continuidad por la derecha contiene a su ínfimo: $A_p=[\hat Q(p),\infty)$. Eso da las dos afirmaciones, y $P(\hat Q(U)\le t)=P(U\le\hat F_n(t))=\hat F_n(t)$. Es el método de la inversa de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) aplicado a la empírica, base del *bootstrap* del [cap. 12](https://aaramirez.github.io/mate-inferencia/12-remuestreo.html).

## Con la IA

### Prompt para la IA: ¿Qué resumen usarías?

```
Dame seis conjuntos chicos de datos de una fábrica: simétricos, con cola larga, uno con un error de registro y uno discreto. Para cada uno diré qué gráfico haría y qué medidas informaría. Después calcula los resúmenes y dime dónde mi elección se rompe con un atípico.
```

### Prompt para la IA: Revisa mi demostración sobre la mediana

```
Te paso mi demostración de que la mediana minimiza la suma de las distancias absolutas, o de su punto de ruptura. Revisa que distinga $n$ par e impar, los quiebres de la función y las posiciones de los valores. Señala el primer paso equivocado sin darme la demostración correcta.
```

## La idea clave

Los gráficos muestran la forma de una muestra; la media y la mediana son los centros que minimizan los cuadrados y los valores absolutos; la varianza y el rango intercuartílico miden la separación, y la asimetría y la curtosis, las colas. Los cuantiles dependen de una convención. Las medidas basadas en sumas se rompen con un solo dato; las basadas en el orden aguantan casi la mitad. Las 40 baterías tienen la cola larga de una exponencial, y eso descarta los métodos que suponen normalidad. **Antes de inferir, mira los datos: la forma de la muestra decide qué método tiene sentido.**

## Pruébate

### Pruébate

- **¿Por qué las alturas de un histograma de densidad se dividen entre $n\,h$?**
  Respuesta: Para que el área de cada barra sea la proporción de datos de la clase y el área total sea 1, como la de una densidad.
- **¿Qué minimiza la media y qué minimiza la mediana?**
  Respuesta: La media minimiza $\sum(x_i-c)^2$; la mediana, $\sum|x_i-c|$.
- **¿Por qué NumPy da $Q_1=506$ y CUARTIL.EXC da 488 con las mismas 40 baterías?**
  Respuesta: Porque usan convenciones distintas para la posición: $h=(n-1)p+1$ (tipo 7) y $h=(n+1)p$ (tipo 6).
- **¿Qué forma tiene el gráfico cuantil-cuantil normal de datos exponenciales?**
  Respuesta: Una curva convexa: los dos extremos quedan por encima de la recta.
- **¿Cuál es el punto de ruptura de la media y el de la mediana con $n=40$?**
  Respuesta: $1/40$ y $20/40$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un estimador de densidad por núcleo y cómo se elige su ancho de banda?
   Pista: busca «kernel density estimation bandwidth Silverman rule».
2. ¿De dónde sale el factor $n^{-1/3}$ en las reglas de Scott y de Freedman-Diaconis?
   Pista: busca «histogram bin width integrated mean squared error Scott 1979».
3. ¿Qué muestra el cuarteto de Anscombe sobre los resúmenes numéricos?
   Pista: busca «Anscombe quartet» y «Datasaurus dozen».
4. ¿Qué son los M-estimadores de Huber y cómo combinan la media y la mediana?
   Pista: busca «Huber M-estimator location robust statistics».
5. ¿Cómo se ajustan los bigotes del diagrama de caja para datos asimétricos?
   Pista: busca «adjusted boxplot medcouple Hubert Vandervieren».

## Para saber más

### Para saber más

- [e-Handbook of Statistical Methods: Exploratory Data Analysis](https://www.itl.nist.gov/div898/handbook/eda/eda.htm) · manual público con histogramas, diagramas de caja, gráficos de probabilidad y medidas de forma, en inglés
- [numpy.percentile](https://numpy.org/doc/stable/reference/generated/numpy.percentile.html) · documentación de los métodos de cuantiles de NumPy, con la referencia a Hyndman y Fan, en inglés
- [quantile en R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/quantile.html) · los nueve tipos de cuantiles de R con sus fórmulas, en inglés
- [Q–Q plot](https://en.wikipedia.org/wiki/Q%E2%80%93Q_plot) · el gráfico cuantil-cuantil, sus posiciones de graficación y cómo se lee, en inglés
- [Robust statistics](https://en.wikipedia.org/wiki/Robust_statistics) · punto de ruptura, función de influencia y estimadores robustos, en inglés
- [Box plot](https://en.wikipedia.org/wiki/Box_plot) · historia y variantes del diagrama de caja de Tukey, en inglés
- [webR](https://webr.r-wasm.org/latest/) · R en el navegador, sin instalar nada, para correr el guion de la práctica
