---
titulo: "Contrastes de hipótesis y el lema de Neyman-Pearson"
curso: "Inferencia estadística"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Contrastes de hipótesis y el lema de Neyman-Pearson

*Un cliente reclama que las baterías ya no duran las 12 horas prometidas. La fábrica mide 20 y obtiene un promedio de 11,6 horas. ¿Es una caída real o la variación de siempre? Decidir tiene dos maneras de fallar: acusar a la línea sin motivo o dejar pasar una caída de verdad. Este capítulo define los dos errores, la **potencia** y el **valor p**, demuestra que el valor p es uniforme cuando la hipótesis nula es cierta y demuestra el **lema de Neyman-Pearson**: entre dos hipótesis simples, la prueba más potente rechaza cuando la razón de verosimilitudes es grande. De ahí salen las pruebas uniformemente más potentes de **Karlin-Rubin** y la **dualidad** que convierte cada prueba en un intervalo de confianza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html) la pregunta era «¿dónde está el parámetro?» y la respuesta, un intervalo. Aquí la pregunta es más estrecha: «¿el parámetro está aquí o allá?», y la respuesta es una decisión. Se usan la verosimilitud del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html), la suficiencia y la familia exponencial del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) y las distribuciones χ² y t de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html). El [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) extiende lo que aquí se construye a hipótesis con varios parámetros.

## Hipótesis nula y alternativa, región crítica y los dos errores

> **Imagínalo así.** Un juicio empieza suponiendo la inocencia del acusado y solo la abandona si la evidencia es abrumadora. Puede equivocarse de dos maneras: condenar a un inocente o absolver a un culpable. La ley no trata igual los dos errores: prefiere absolver a diez culpables antes que condenar a un inocente, y por eso pide «más allá de toda duda razonable». Un contraste de hipótesis copia esa estructura: una hipótesis se presume, la otra tiene que demostrarse, y uno de los dos errores se controla de antemano.

**Observación 7.1** (La fábrica). Celdas Ejemplo promete 12 horas de **autonomía** por carga, con desviación $\sigma=0{,}9$ h por la variación normal del proceso. Tras un reclamo, mide 20 baterías: media $\bar x=11{,}645$ h y $s=0{,}7068$ h. En el banco de vida acelerada, el modelo de la duración es exponencial con **media** $\theta$ (no tasa), y la promesa es $\theta=1200$ h. En la inspección de lotes la proporción nominal de defectuosas es $p=0{,}03$, y un lote de 200 trajo 7.

**Definición 7.2** (hipótesis estadística). Dada una familia $\{f(x;\theta):\theta\in\Theta\}$, una **hipótesis estadística** (*statistical hypothesis*) es un subconjunto de $\Theta$. Un contraste enfrenta la **hipótesis nula** (*null hypothesis*) $H_0:\theta\in\Theta_0$ con la **alternativa** (*alternative hypothesis*) $H_1:\theta\in\Theta_1$, con $\Theta_0\cap\Theta_1=\varnothing$. Una hipótesis es **simple** si contiene un solo valor de $\theta$ y **compuesta** si contiene más.

En la fábrica, $H_0:\mu=12$ es simple; $H_1:\mu<12$ es compuesta. La nula no es «la que se cree»: es la que se mantiene salvo evidencia en contra, y por eso suele ser la del statu quo o la de «no hay efecto».

**Definición 7.3** (prueba y región crítica). Una **prueba** (*test*) es una función $\varphi$ de la muestra con valores en $[0,1]$: con los datos $x$, se rechaza $H_0$ con probabilidad $\varphi(x)$. Si solo toma los valores 0 y 1, la prueba es **no aleatorizada** y queda descrita por su **región crítica** (*critical region*) $C=\{x:\varphi(x)=1\}$, el conjunto de muestras que llevan a rechazar.

Las pruebas con valores intermedios parecen un capricho: decidir con una moneda. Su papel es teórico: en los modelos discretos permiten alcanzar un nivel exacto, y con ellas el lema de Neyman-Pearson tiene un enunciado limpio.

**Definición 7.4** (los dos errores). El **error de tipo I** (*type I error*) es rechazar $H_0$ cuando es cierta; el **error de tipo II** (*type II error*) es no rechazarla cuando es falsa. Con $\theta\in\Theta_0$, la probabilidad del primero es $E_\theta\varphi(X)$; con $\theta\in\Theta_1$, la del segundo es $\beta(\theta)=1-E_\theta\varphi(X)$.

*Diagrama: **La tabla de las cuatro decisiones.** Dos columnas, «$H_0$ cierta» y «$H_0$ falsa», y dos filas, «no rechazar» y «rechazar». Las dos casillas de acierto van en verde: no rechazar una nula cierta (probabilidad $1-\alpha$) y rechazar una nula falsa (la potencia, $1-\beta$). Las dos de error van en rojo: el tipo I, con probabilidad $\alpha$, que se fija de antemano, y el tipo II, con probabilidad $\beta$, que depende de cuán lejos esté la verdad. A la derecha, la versión de la fábrica: acusar a una línea sana, o dejar pasar una caída de autonomía.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-1))

**Ejemplo 7.5** (un umbral para la autonomía). Con $\sigma=0{,}9$ conocida, $\bar X\sim N(\mu,\,0{,}81/20)$ y su desviación es $0{,}9/\sqrt{20}=0{,}2012$ h. Compara $H_0:\mu=12$ con $H_1:\mu=11{,}5$ y rechaza si $\bar x\le c$. Con $c=11{,}669$,

$$
\alpha=P_{12}(\bar X\le11{,}669)=\Phi\Bigl(\tfrac{11{,}669-12}{0{,}2012}\Bigr)=\Phi(-1{,}645)=0{,}05,\qquad
\beta=P_{11{,}5}(\bar X>11{,}669)=1-\Phi(0{,}840)=0{,}2005.
$$

Si se baja el umbral a $11{,}6$, $\alpha$ cae a $0{,}0234$ y $\beta$ sube a $0{,}3096$; si se sube a $11{,}75$, los dos valen $0{,}1071$. Con $n$ fijo, un error solo baja si el otro sube. La media observada, $11{,}645$, queda por debajo de $11{,}669$: la prueba rechaza.

*Diagrama: **Las dos campanas.** Las densidades de $\bar X$ bajo $H_0:\mu=12$ (azul) y bajo $H_1:\mu=11{,}5$ (rojo), las dos con desviación $0{,}2012$. Una recta vertical en el umbral $c=11{,}669$. A su izquierda, la cola de la campana azul sombreada es $\alpha=0{,}05$; a su derecha, la cola de la campana roja sombreada es $\beta=0{,}20$. Una marca en $\bar x=11{,}645$, la media observada, que cae en la región de rechazo.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-2))

> **Laboratorio interactivo: Dos campanas, H₀ y H₁: mueve el umbral de decisión y mira cómo α y β se cambian uno por otro**
>
> Mueve el umbral $c$, la media de la alternativa $\mu_1$ y el número de baterías $n$. La gráfica dibuja la densidad de $\bar X$ bajo cada hipótesis con las dos colas sombreadas, y encima los histogramas de 20 000 medias simuladas bajo cada una, con semilla 2026. La lectura compara $\alpha$ y $\beta$ exactos con las proporciones simuladas y dice si la media observada de la fábrica cae en la región de rechazo.
>
> Se rechaza H₀: μ = 12 si la media de las n baterías queda a la izquierda del umbral. Mueve el umbral: lo que gana una cola lo pierde la otra. Solo subir n separa las campanas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-1

## Nivel de significación, potencia y la función de potencia

Las dos probabilidades de error caben en una sola función de $\theta$.

**Definición 7.6** (función de potencia, tamaño y nivel). La **función de potencia** (*power function*) de una prueba $\varphi$ es $\pi(\theta)=E_\theta\varphi(X)$, que para una prueba no aleatorizada es $P_\theta(X\in C)$. Su **tamaño** (*size*) es $\sup_{\theta\in\Theta_0}\pi(\theta)$, y la prueba tiene **nivel** (*level*) $\alpha$ si su tamaño es a lo sumo $\alpha$. En $\Theta_1$, $\pi(\theta)=1-\beta(\theta)$ es la **potencia** (*power*) contra $\theta$.

La prueba ideal tendría $\pi=0$ en $\Theta_0$ y $\pi=1$ en $\Theta_1$; con datos finitos eso no existe. La convención de Neyman y Pearson es asimétrica: se fija una cota $\alpha$ para el error de tipo I, el que se considera más grave, y entre las pruebas que la respetan se busca la de mayor potencia. El valor $\alpha=0{,}05$ viene de Ronald Fisher, que en 1925 lo propuso como un punto de corte cómodo en *Statistical Methods for Research Workers*; no tiene nada de natural.

**Ejemplo 7.7** (¿bajó la vida media?). En el banco acelerado, $X_i\sim\text{Exp}$ con media $\theta$, y la fábrica teme que la vida haya bajado: $H_0:\theta=1200$ frente a $H_1:\theta<1200$. Rechaza si la suma de las duraciones es chica. Como $2\sum X_i/\theta\sim\chi^2_{2n}$ ([cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)), con $n=40$ y nivel $0{,}05$ se rechaza si $2\sum x_i/1200\le\chi^2_{80;0{,}95}=60{,}39$, es decir, si $\bar x\le905{,}9$ h. La potencia contra $\theta$ es

$$
\pi(\theta)=P_\theta\Bigl(\frac{2\sum X_i}{\theta}\le60{,}39\cdot\frac{1200}{\theta}\Bigr)=F_{\chi^2_{80}}\Bigl(\frac{72\,470}{\theta}\Bigr),\tag{7.1}
$$

que vale $0{,}05$ en $\theta=1200$, $0{,}287$ en $1000$, $0{,}537$ en $900$ y $0{,}804$ en $800$. Con 10 baterías, la potencia contra $900$ es apenas $0{,}194$; con 100, $0{,}886$. Los datos dan $2\sum x_i/1200=82{,}09$: no se rechaza.

*Diagrama: **Curvas de potencia de la prueba de la vida media.** El eje horizontal es la vida media verdadera $\theta$, de 500 a 1500 horas; el vertical, la probabilidad de rechazar. Tres curvas decrecientes, para $n=10$, $40$ y $100$, que pasan todas por $(1200;\,0{,}05)$, marcado con una línea horizontal punteada. A la izquierda de 1200 está $H_1$ y la curva es la potencia; a la derecha, la probabilidad de un error de tipo I, que queda bajo $0{,}05$. La curva de $n=100$ es la más empinada.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-3))

> **Laboratorio interactivo: La curva de potencia de la prueba sobre la vida media: mueve n y α y mira cómo se empina**
>
> Mueve el número de baterías $n$ y el nivel $\alpha$. La gráfica dibuja la potencia exacta [(7.1)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-potencia-vida) en función de la vida media verdadera $\theta$, y encima puntos simulados: para ocho valores de $\theta$, 4000 muestras exponenciales con semilla 2026 y la proporción que la prueba rechaza. La lectura da la potencia contra $\theta=900$ h y el menor $n$ que la lleva a $0{,}8$.
>
> La prueba rechaza si 2ΣXᵢ/1200 queda por debajo del cuantil α de la χ² con 2n grados de libertad. La curva vale α en θ = 1200; a la izquierda es la potencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-2

*Diagrama: **Cómo se diseña un contraste, antes de ver los datos.** Un diagrama de flujo de arriba abajo: escribir $H_0$ y $H_1$ como afirmaciones sobre un parámetro; elegir el estadístico (aquí, el que dicte la verosimilitud); fijar el nivel $\alpha$; decidir la diferencia que importa detectar y la potencia deseada, y de ahí el tamaño $n$; recién entonces recoger los datos, calcular el valor p y decidir; al final, informar la estimación con su intervalo, no solo «se rechaza». Una flecha de vuelta, tachada, desde «ver los datos» hasta «elegir $H_1$»: cambiar la hipótesis después de mirar invalida el nivel.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-10))

## El valor p: qué dice y qué no dice

Fijar $\alpha$ y decir «rechazo» o «no rechazo» desperdicia información: no es lo mismo quedar justo en el borde que lejísimos. El valor p resume dónde cayó la muestra.

**Definición 7.8** (valor p). Sea una familia de pruebas que rechazan cuando un estadístico $T(X)$ es grande. El **valor p** (*p-value*) de la muestra observada $x$ es

$$
p(x)=\sup_{\theta\in\Theta_0}P_\theta\bigl(T(X)\ge T(x)\bigr),
$$

la mayor probabilidad, bajo la nula, de obtener un resultado al menos tan extremo como el observado. Equivale al menor nivel $\alpha$ con el que la prueba rechaza esos datos.

En la autonomía con $\sigma$ conocida, $z=(11{,}645-12)/0{,}2012=-1{,}764$ y el valor p unilateral es $\Phi(-1{,}764)=0{,}0389$. La propiedad que hace útil al valor p es que, si la nula es cierta, no favorece ningún valor.

**Lema 7.9** (transformación integral de probabilidad). Si $T$ tiene función de distribución $F$ continua, entonces $F(T)\sim U(0,1)$.

**Demostración · [Lema 7.9](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-integral-prob).** Sea $u\in(0,1)$ y $q=\sup\{t:F(t)\le u\}$, que es finito porque $F\to1>u$ en $+\infty$ y $F\to0<u$ en $-\infty$. Por continuidad, $F(q)\le u$; si fuera $F(q)<u$, también $F(q+\varepsilon)<u$ para algún $\varepsilon>0$, contra la definición de $q$. Luego $F(q)=u$. Como $F$ es no decreciente, $T\le q$ implica $F(T)\le u$, y $T>q$ implica $F(T)>u$ por la definición de $q$. Así $\{F(T)\le u\}=\{T\le q\}$ y $P(F(T)\le u)=F(q)=u$. $\blacksquare$

∎

**Teorema 7.10** (el valor p es uniforme bajo la nula). Si $H_0$ es simple y $T(X)$ tiene bajo $H_0$ una distribución continua, entonces $p(X)\sim U(0,1)$ bajo $H_0$, y la prueba «rechazar si $p(X)\le\alpha$» tiene tamaño exactamente $\alpha$. Si $H_0$ es compuesta, $P_\theta\bigl(p(X)\le u\bigr)\le u$ para todo $\theta\in\Theta_0$ y todo $u$.

La idea: el valor p es la cola $1-F(T)$, y por el lema $F(T)$ es uniforme.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-p-uniforme).** Sea $F$ la distribución de $T$ bajo $H_0$. Como $F$ es continua, $P(T\ge t)=1-F(t)$, así que $p(X)=1-F(T)$. Si $V=F(T)$, el lema dice que $V\sim U(0,1)$, y $1-V$ también es uniforme: $P(1-V\le u)=P(V\ge1-u)=u$. Entonces $P_{H_0}(p(X)\le\alpha)=\alpha$.

En el caso compuesto, fija $\theta\in\Theta_0$ y sea $S(t)=P_\theta(T\ge t)$, no creciente, sin suponer continuidad. El conjunto $A=\{t:S(t)\le u\}$ es una semirrecta, $[t^*,\infty)$ o $(t^*,\infty)$, porque $S$ no crece. En el primer caso $P_\theta(T\in A)=S(t^*)\le u$; en el segundo, $P_\theta(T\in A)=P_\theta(T>t^*)=\lim_{t\downarrow t^*}S(t)\le u$, porque esos $t$ están en $A$. Así $P_\theta\bigl(S(T)\le u\bigr)\le u$ (cuando $T$ es discreta la desigualdad puede ser estricta). Como $p(x)=\sup_{\theta'\in\Theta_0}P_{\theta'}(T\ge T(x))\ge S(T(x))$, el suceso $\{p(X)\le u\}$ está contenido en $\{S(T)\le u\}$ y $P_\theta(p(X)\le u)\le u$. $\blacksquare$

∎

*Diagrama: **El valor p bajo cada hipótesis.** Dos densidades sobre $[0,1]$ para la prueba z bilateral de la autonomía con 20 baterías. Bajo $H_0:\mu=12$, la densidad del valor p es la recta horizontal en altura 1: todos los valores son igual de probables, y la franja $[0;\,0{,}05]$ tiene área $0{,}05$. Bajo $H_1:\mu=11{,}5$, la densidad se dispara cerca de cero y es casi nula pasado $0{,}3$; el área de la franja $[0;\,0{,}05]$ es la potencia, $0{,}70$. Una línea vertical en $0{,}03$ muestra que allí la densidad bajo $H_1$ es unas cinco veces la de $H_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-4))

Saber qué es el valor p sirve para saber qué no es. En 2016 la Asociación Estadística Estadounidense (*American Statistical Association*, ASA) publicó una declaración con seis principios, motivada por la **crisis de reproducibilidad** (*replication crisis*) en psicología y medicina. Dicen, en resumen: el valor p mide cuán incompatibles son los datos con un modelo; no es la probabilidad de que la hipótesis sea cierta ni la de que los datos se deban «solo al azar»; una decisión no debe basarse solo en si pasa un umbral; hace falta informar todos los análisis hechos; no mide el tamaño ni la importancia de un efecto, y por sí solo no es una buena medida de evidencia.

**Ejemplo 7.11** (lo que no dice un p = 0,03). Prueba z bilateral de la autonomía, $n=20$. Un valor p de $0{,}03$ corresponde a $|z|=2{,}17$. - **No es la probabilidad de $H_0$.** Supón que la mitad de las líneas que se inspeccionan están sanas y la otra mitad tiene $\mu=11{,}5$. La densidad del valor p en $0{,}03$ es 1 bajo $H_0$ y $5{,}01$ bajo $H_1$, así que entre los resultados con $p$ cerca de $0{,}03$ la fracción con la nula cierta es $1/(1+5{,}01)=0{,}166$, no $0{,}03$. Con otra proporción de líneas sanas el número cambia, y eso es una probabilidad *a posteriori*, tema de [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html). - **No es la probabilidad de replicar.** Aun si el efecto verdadero fuera exactamente el observado, una repetición daría $p<0{,}05$ con probabilidad $\Phi(2{,}17-1{,}96)+\Phi(-2{,}17-1{,}96)=0{,}583$. - **No mide el tamaño del efecto.** Con $100\,000$ baterías, $p=0{,}03$ corresponde a una media $0{,}0062$ h por debajo de 12: unos 22 segundos.

> **Laboratorio interactivo: El juego del valor p: lee cinco frases sobre un resultado con p = 0,03, marca cuáles son ciertas y mira cómo una simulación confirma o desmiente cada una**
>
> Marca las frases que te parezcan ciertas y pulsa «Comprobar». Con semilla 2026 se simulan 100 000 inspecciones de 20 baterías, la mitad con $H_0$ cierta, y la gráfica muestra los histogramas de los valores p bajo cada hipótesis con la franja alrededor de $0{,}03$. Para cada frase, la lectura da el número que la confirma o la desmiente. Mueve la proporción de líneas sanas y mira cuál de los números cambia.
>
> Una inspección de 20 baterías, prueba z bilateral de H₀: μ = 12 h con σ = 0,9 h, dio **p = 0,03**. Marca las frases que te parezcan ciertas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-3

### Práctica (en la terminal): El valor p es uniforme bajo H₀

Vas a simular 10 000 veces la prueba z bilateral de la autonomía bajo $H_0:\mu=12$ y otras 10 000 bajo $\mu=11{,}5$, y a mirar el histograma de los valores p. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `valor_p_uniforme.py` dentro de `inferencia`.

```
"""Valores p de una prueba z bajo H0 y bajo H1: autonomía de 20 baterías con sigma = 0,9 h conocida.

Uso: python valor_p_uniforme.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

rng = np.random.default_rng(2026)
n, sigma, mu0, mu1 = 20, 0.9, 12.0, 11.5      # H0: mu = 12 h; una alternativa: mu = 11,5 h
repeticiones = 10_000
ee = sigma / np.sqrt(n)                        # error estándar de la media: 0,2012 h

def valores_p(mu):
    """Simula `repeticiones` muestras de autonomía con media mu y devuelve el valor p bilateral de cada una."""
    medias = rng.normal(mu, sigma, size=(repeticiones, n)).mean(axis=1)
    z = (medias - mu0) / ee
    return 2 * stats.norm.sf(np.abs(z))

p0 = valores_p(mu0)                            # H0 cierta
p1 = valores_p(mu1)                            # H1 cierta

print("Bajo H0 (mu = 12):")
print(f"  proporción con p < 0,05: {np.mean(p0 < 0.05):.4f}   (nivel nominal 0,05)")
print(f"  proporción con p < 0,01: {np.mean(p0 < 0.01):.4f}   (nominal 0,01)")
cuentas, _ = np.histogram(p0, bins=10, range=(0, 1))
print("  valores p por décimo de [0, 1]:", cuentas.tolist())
print(f"  Kolmogorov-Smirnov contra la uniforme: p = {stats.kstest(p0, 'uniform').pvalue:.3f}")
print("Bajo H1 (mu = 11,5):")
print(f"  proporción con p < 0,05 (potencia simulada): {np.mean(p1 < 0.05):.4f}")
delta = (mu0 - mu1) / ee
teorica = stats.norm.sf(1.959964 - delta) + stats.norm.cdf(-1.959964 - delta)
print(f"  potencia teórica: {teorica:.4f}")
print(f"  mediana de los valores p: {np.median(p1):.4f}")

fig, ejes = plt.subplots(1, 2, figsize=(10, 3.8), sharey=True)
ejes[0].hist(p0, bins=20, range=(0, 1), density=True, alpha=0.7)
ejes[0].axhline(1, color="k", lw=1, ls="--", label="densidad uniforme")
ejes[0].set_title("H0 cierta: mu = 12 h")
ejes[1].hist(p1, bins=20, range=(0, 1), density=True, alpha=0.7, color="C3")
ejes[1].set_title("H1 cierta: mu = 11,5 h")
for eje in ejes:
    eje.axvline(0.05, color="k", lw=1)
    eje.set_xlabel("valor p")
ejes[0].legend()
plt.tight_layout()
plt.savefig("valor_p_uniforme.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python valor_p_uniforme.py
```

3. Mira la salida y la figura `valor_p_uniforme.png`.

**Qué observar:** bajo $H_0$ la proporción de valores p menores que $0{,}05$ es $0{,}0482$ y la de menores que $0{,}01$, $0{,}0088$; los diez décimos de $[0,1]$ reciben entre 967 y 1063 valores cada uno, y la prueba de Kolmogorov-Smirnov contra la uniforme da $p=0{,}686$: el histograma es plano. Bajo $\mu=11{,}5$ los valores p se amontonan cerca de cero, con mediana $0{,}0131$; la proporción menor que $0{,}05$ es $0{,}7012$, pegada a la potencia teórica $0{,}7001$.

## El lema de Neyman-Pearson, demostrado

Con dos hipótesis simples, $H_0:f=f_0$ contra $H_1:f=f_1$, la pregunta es qué región crítica de nivel $\alpha$ tiene la mayor potencia. Jerzy Neyman y Egon Pearson la respondieron en 1933.

> **Imagínalo así.** Tienes un presupuesto fijo, $\alpha$, para comprar puntos del espacio muestral. Cada punto $x$ cuesta $f_0(x)$, su probabilidad bajo la nula, y rinde $f_1(x)$, su probabilidad bajo la alternativa. Para rendir lo más posible con el presupuesto, compras primero los puntos con mejor rendimiento por peso gastado, el cociente $f_1(x)/f_0(x)$, y sigues bajando hasta agotar el dinero. Si el último punto cuesta más de lo que queda, compras una fracción: esa es la aleatorización.

**Teorema 7.12** (lema de Neyman-Pearson). Sean $f_0$ y $f_1$ dos densidades (o funciones de masa) y $0<\alpha<1$. Para $k\ge0$ y $\gamma\in[0,1]$ sea

$$
\varphi^*(x)=\begin{cases}1&\text{si }f_1(x)>k\,f_0(x),\\ \gamma&\text{si }f_1(x)=k\,f_0(x),\\ 0&\text{si }f_1(x)<k\,f_0(x).\end{cases}\tag{7.2}
$$

1. **Existencia.** Hay $k$ y $\gamma$ con $E_0\varphi^*(X)=\alpha$.
2. **Suficiencia.** Si $E_0\varphi^*=\alpha$, toda prueba $\varphi$ con $E_0\varphi\le\alpha$ cumple $E_1\varphi\le E_1\varphi^*$: $\varphi^*$ es la **más potente** (*most powerful*) de nivel $\alpha$.
3. **Necesidad.** Si $\varphi$ también es más potente de nivel $\alpha$, entonces $\varphi=\varphi^*$ salvo en el conjunto $\{f_1=k f_0\}$ y en un conjunto de probabilidad cero bajo las dos hipótesis.

La idea: el producto $(\varphi^*-\varphi)(f_1-kf_0)$ nunca es negativo, porque donde $f_1$ gana, $\varphi^*$ ya rechaza del todo, y donde pierde, no rechaza nada. Integrarlo compara las potencias.

**Demostración · [Teorema 7.12](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-np).** **Existencia.** Sea $R(x)=f_1(x)/f_0(x)$ donde $f_0(x)>0$; bajo $f_0$, $R$ es una variable aleatoria finita con probabilidad 1. La función $G(c)=P_0(R>c)$ es no creciente y continua por la derecha, con $G(c)\to0$ cuando $c\to\infty$. Sea $k=\inf\{c\ge0:G(c)\le\alpha\}$. Por la continuidad por la derecha, $G(k)\le\alpha$. Si $k>0$, para $c<k$ vale $G(c)>\alpha$, y al hacer $c\uparrow k$ se obtiene $P_0(R\ge k)\ge\alpha$. Si $k=0$, $P_0(R\ge0)=1>\alpha$. En los dos casos, $G(k)\le\alpha\le P_0(R\ge k)=G(k)+P_0(R=k)$. Si $P_0(R=k)>0$, toma $\gamma=\bigl(\alpha-G(k)\bigr)/P_0(R=k)\in[0,1]$; si $P_0(R=k)=0$, las desigualdades dan $G(k)=\alpha$ y cualquier $\gamma$ sirve. Como los puntos con $f_0=0$ no pesan bajo $f_0$, $E_0\varphi^*=G(k)+\gamma P_0(R=k)=\alpha$.

**Suficiencia.** Para todo $x$,

$$
\bigl(\varphi^*(x)-\varphi(x)\bigr)\bigl(f_1(x)-k f_0(x)\bigr)\ge0,\tag{7.3}
$$

porque si $f_1(x)>kf_0(x)$ entonces $\varphi^*(x)=1\ge\varphi(x)$; si $f_1(x)<kf_0(x)$ entonces $\varphi^*(x)=0\le\varphi(x)$, y si hay igualdad el segundo factor es cero. Al integrar (o sumar) [(7.3)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-producto),

$$
E_1\varphi^*-E_1\varphi\ \ge\ k\,\bigl(E_0\varphi^*-E_0\varphi\bigr)=k\,(\alpha-E_0\varphi)\ \ge\ 0,
$$

porque $k\ge0$ y $E_0\varphi\le\alpha$.

**Necesidad.** Si $\varphi$ es más potente, $E_1\varphi=E_1\varphi^*$, y la desigualdad anterior da $0\ge k(\alpha-E_0\varphi)\ge0$. Entonces la integral del producto [(7.3)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-producto), que vale $(E_1\varphi^*-E_1\varphi)-k(E_0\varphi^*-E_0\varphi)$, es cero. Una función que nunca es negativa y tiene integral cero se anula salvo en un conjunto de medida cero; fuera de $\{f_1=kf_0\}$ el segundo factor no se anula, así que $\varphi=\varphi^*$ allí, salvo un conjunto despreciable. $\blacksquare$

∎

*Diagrama: **Por qué el producto nunca es negativo.** Sobre un eje horizontal de muestras $x$, dos curvas: $f_1(x)$ y $k\,f_0(x)$. Donde $f_1$ queda arriba, la franja se pinta en verde con el rótulo «$\varphi^*=1\ge\varphi$: los dos factores $\ge0$»; donde queda abajo, en gris, «$\varphi^*=0\le\varphi$: los dos factores $\le0$». En el cruce, un punto con «$f_1=kf_0$: el factor es cero, aquí se aleatoriza». Debajo, la cuenta: integrar el producto da $\text{potencia}(\varphi^*)-\text{potencia}(\varphi)\ge k(\alpha-E_0\varphi)\ge0$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-6))

La prueba depende de los datos solo a través de $f_1(x)/f_0(x)$, y por la factorización del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) ese cociente es función de cualquier estadístico suficiente: la prueba óptima nunca necesita más que el suficiente.

**Ejemplo 7.13** (la prueba de la autonomía es la más potente). Con $\sigma=0{,}9$ conocida, el cociente de verosimilitudes de $\mu_1=11{,}5$ contra $\mu_0=12$ es

$$
\frac{L(11{,}5;x)}{L(12;x)}=\exp\Bigl(\frac{(\mu_1-\mu_0)}{\sigma^2}\sum x_i-\frac{n(\mu_1^2-\mu_0^2)}{2\sigma^2}\Bigr),
$$

y como $\mu_1-\mu_0<0$, es grande exactamente cuando $\bar x$ es chica. Así, «$f_1>kf_0$» equivale a «$\bar x<c$», y con $\alpha=0{,}05$ el umbral es el $c=11{,}669$ de la primera sección. Ninguna otra prueba de nivel $0{,}05$ con 20 baterías supera su potencia de $0{,}80$ contra $\mu=11{,}5$.

**Ejemplo 7.14** (una región discreta y la aleatorización). Un lote chico de 50 celdas; $H_0:p=0{,}03$ contra $H_1:p=0{,}10$. El cociente $\binom{50}{x}0{,}1^x0{,}9^{50-x}\big/\binom{50}{x}0{,}03^x0{,}97^{50-x}=(0{,}9/0{,}97)^{50}\bigl(\tfrac{0{,}1\cdot0{,}97}{0{,}03\cdot0{,}9}\bigr)^x$ crece con $x$, así que se agregan a la región los valores de $x$ de mayor a menor. Bajo $H_0$, $P(X\ge5)=0{,}0168$ y $P(X\ge4)=0{,}0628$: ninguna región no aleatorizada tiene tamaño $0{,}05$. La prueba de Neyman-Pearson rechaza si $X\ge5$ y, si $X=4$, rechaza con probabilidad $\gamma=(0{,}05-0{,}0168)/0{,}0460=0{,}722$. Su potencia es $0{,}5688+0{,}722\cdot0{,}1809=0{,}700$, contra $0{,}569$ de la región $\{X\ge5\}$ sola.

*Diagrama: **La región de Neyman-Pearson en una binomial.** Barras de la masa de $\text{Bin}(50;0{,}03)$ de 0 a 10, ordenadas en el eje por $x$, que aquí es también el orden del cociente $f_1/f_0$. Las barras de 5 en adelante, llenas en rojo: región crítica, tamaño $0{,}0168$. La barra de 4, rayada en rojo hasta el 72 %: la parte aleatorizada que completa $\alpha=0{,}05$. Encima, en una franja aparte, el cociente $f_1/f_0$ en escala logarítmica, creciente con $x$, con la línea horizontal $k$ que corta en $x=4$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-5))

> **Laboratorio interactivo: La región de Neyman-Pearson construida: ordena los resultados de una binomial por su razón de verosimilitudes y agrégalos a la región crítica uno a uno hasta gastar α**
>
> Elige $n$, $p_0$, $p_1$ y $\alpha$. La tabla ordena los resultados $x=0,\dots,n$ por su cociente $f_1(x)/f_0(x)$, de mayor a menor. Cada clic en «Agregar el siguiente» suma un resultado a la región crítica, y las barras muestran cuánto gasta de $\alpha$ (su masa bajo $p_0$) y cuánto rinde de potencia (su masa bajo $p_1$). Cuando el siguiente no cabe, el laboratorio calcula la fracción $\gamma$ que completa $\alpha$. Prueba con $p_1<p_0$: el orden se invierte.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-4

## Hipótesis compuestas: pruebas uniformemente más potentes

El lema responde a una pregunta que la fábrica casi nunca hace: no le interesa solo $\mu=11{,}5$, sino cualquier caída.

**Definición 7.15** (prueba uniformemente más potente). Una prueba $\varphi$ de nivel $\alpha$ para $H_0:\theta\in\Theta_0$ es **uniformemente más potente** (*uniformly most powerful*, UMP) contra $H_1:\theta\in\Theta_1$ si, para toda prueba $\varphi'$ de nivel $\alpha$ y todo $\theta\in\Theta_1$, $E_\theta\varphi'\le E_\theta\varphi$.

En la autonomía, la prueba «$\bar x\le12-1{,}645\cdot0{,}2012$» es la más potente contra $\mu_1=11{,}5$, y el umbral no depende de $\mu_1$: el mismo argumento, con cualquier $\mu_1<12$, da la misma región. Por eso es UMP contra $H_1:\mu<12$. Lo que no existe es una prueba UMP contra la alternativa bilateral.

**Proposición 7.16** (no hay prueba UMP bilateral para la media normal). Con $X_1,\dots,X_n\sim N(\mu,\sigma^2)$, $\sigma$ conocida, y $0<\alpha<1$, no existe prueba UMP de nivel $\alpha$ para $H_0:\mu=\mu_0$ contra $H_1:\mu\ne\mu_0$.

**Demostración · [Proposición 7.16](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-no-ump).** Si $\varphi$ fuera UMP, sería en particular la más potente para $\mu_0$ contra $\mu_1<\mu_0$, y por la parte de necesidad del [Teorema 7.12](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-np) coincidiría, salvo un conjunto de probabilidad cero, con la prueba que rechaza si $\bar x<\mu_0-z_\alpha\sigma/\sqrt n$ (aquí $\{f_1=kf_0\}$ tiene probabilidad cero porque $\bar X$ es continua). Por la misma razón, contra $\mu_2>\mu_0$ coincidiría con la que rechaza si $\bar x>\mu_0+z_\alpha\sigma/\sqrt n$. Esas dos regiones son disjuntas y tienen probabilidad positiva, así que no pueden ser iguales salvo un conjunto despreciable: contradicción. $\blacksquare$

∎

*Diagrama: **Tres pruebas de nivel 0,05 y ninguna gana en todas partes.** Las funciones de potencia de tres pruebas sobre la autonomía media, con $n=20$: la unilateral izquierda (rechaza si $\bar x$ es chica), la unilateral derecha y la bilateral. El eje horizontal va de 11,3 a 12,7 horas. A la izquierda de 12 gana la unilateral izquierda ($0{,}80$ en 11,5 contra $0{,}70$ de la bilateral) y la derecha casi no rechaza; a la derecha de 12 pasa al revés. La bilateral nunca es la mejor, pero tampoco es nunca la peor por mucho.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-7))

La práctica usa entonces la prueba bilateral simétrica, que es UMP dentro de una clase más chica, la de las pruebas **insesgadas**; el [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) la obtiene por otro camino, la razón de verosimilitudes generalizada.

## Razón de verosimilitud monótona y la familia exponencial (Karlin-Rubin)

La autonomía tuvo suerte: el cociente de verosimilitudes era función monótona de $\bar x$. Esa propiedad tiene nombre.

**Definición 7.17** (razón de verosimilitud monótona). Una familia $\{f(x;\theta):\theta\in\Theta\subset\mathbb R\}$ tiene **razón de verosimilitud monótona** (*monotone likelihood ratio*) en el estadístico $T(x)$ si, para todos $\theta_1<\theta_2$, el cociente $f(x;\theta_2)/f(x;\theta_1)$ es una función no decreciente de $T(x)$ en el conjunto donde alguna de las dos densidades es positiva.

**Proposición 7.18** (la familia exponencial tiene razón monótona). Si $f(x;\theta)=h(x)\,c(\theta)\exp\bigl(w(\theta)\,T(x)\bigr)$ con $w$ no decreciente, la familia tiene razón de verosimilitud monótona en $T$.

**Demostración · [Proposición 7.18](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-exp-rvm).** Para $\theta_1<\theta_2$ y $h(x)>0$, $f(x;\theta_2)/f(x;\theta_1)=\frac{c(\theta_2)}{c(\theta_1)}\exp\bigl((w(\theta_2)-w(\theta_1))T(x)\bigr)$, y $w(\theta_2)-w(\theta_1)\ge0$, así que es no decreciente en $T(x)$. Para una muestra de $n$ observaciones vale lo mismo con $T(x)=\sum T(x_i)$. $\blacksquare$

∎

La normal con $\sigma$ conocida, la exponencial, la binomial y la Poisson entran todas. Fuera de la familia exponencial hay ejemplos (la uniforme $(0,\theta)$, con $T=X_{(n)}$) y también contraejemplos: la Cauchy con parámetro de posición no tiene razón monótona.

**Teorema 7.19** (Karlin-Rubin). Sea una familia con razón de verosimilitud monótona en $T$, y $H_0:\theta\le\theta_0$ contra $H_1:\theta>\theta_0$. La prueba

$$
\varphi(x)=\begin{cases}1&T(x)>t_0\\ \gamma&T(x)=t_0\\ 0&T(x)<t_0\end{cases}\qquad\text{con }E_{\theta_0}\varphi=\alpha\tag{7.4}
$$

es UMP de nivel $\alpha$, y su función de potencia es no decreciente en $\theta$.

Samuel Karlin y Herman Rubin lo publicaron en 1956. La idea: contra cada $\theta_1>\theta_0$, la prueba ya tiene la forma de Neyman-Pearson, y la monotonía de la potencia hace que el peor caso de $H_0$ sea el borde $\theta_0$.

**Demostración · [Teorema 7.19](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-karlin-rubin).** Escribe $f(x;\theta'')/f(x;\theta')=g_{\theta',\theta''}(T(x))$ con $g$ no decreciente, para $\theta'<\theta''$.

**Paso 1: forma de Neyman-Pearson.** Fija $\theta'<\theta''$ y sea $k=g_{\theta',\theta''}(t_0)$. Si $f(x;\theta'')>k f(x;\theta')$, entonces $g(T(x))>g(t_0)$, lo que obliga a $T(x)>t_0$ (si fuera $T(x)\le t_0$, la monotonía daría $g(T(x))\le g(t_0)$), y $\varphi(x)=1$. Si $f(x;\theta'')<kf(x;\theta')$, el mismo argumento da $T(x)<t_0$ y $\varphi(x)=0$. Luego $\varphi$ es una prueba de la forma [(7.2)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-np) para $f_0=f(\cdot;\theta')$ y $f_1=f(\cdot;\theta'')$, de tamaño $\alpha'=E_{\theta'}\varphi$.

**Paso 2: la potencia crece.** Por la suficiencia del [Teorema 7.12](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-np), $\varphi$ es más potente que cualquier prueba de nivel $\alpha'$ para $\theta'$ contra $\theta''$, en particular que la prueba constante $\varphi'\equiv\alpha'$. Entonces $E_{\theta''}\varphi\ge\alpha'=E_{\theta'}\varphi$.

**Paso 3: nivel.** Por el paso 2, $\sup_{\theta\le\theta_0}E_\theta\varphi=E_{\theta_0}\varphi=\alpha$: la prueba tiene nivel $\alpha$ para la nula compuesta.

**Paso 4: uniformemente más potente.** Sea $\varphi'$ de nivel $\alpha$ para $H_0:\theta\le\theta_0$; en particular $E_{\theta_0}\varphi'\le\alpha$. Para cada $\theta_1>\theta_0$, el paso 1 con $\theta'=\theta_0$ y $\theta''=\theta_1$ dice que $\varphi$ es de Neyman-Pearson con tamaño $\alpha$, y la suficiencia da $E_{\theta_1}\varphi'\le E_{\theta_1}\varphi$. $\blacksquare$

∎

Para $H_0:\theta\ge\theta_0$ contra $H_1:\theta<\theta_0$ se rechaza cuando $T$ es chico; la demostración es la misma con las desigualdades al revés.

**Ejemplo 7.20** (las tres pruebas UMP de la fábrica). **Vida.** La exponencial con media $\theta$ tiene $f(x;\theta)=\theta^{-n}\exp(-\sum x_i/\theta)$: $w(\theta)=-1/\theta$ es creciente y $T=\sum x_i$. Contra $H_1:\theta<1200$, la prueba UMP rechaza si $\sum x_i$ es chica: es la de la segunda sección. Con los datos, $2\sum x_i/1200=82{,}09>60{,}39$ y el valor p es $P(\chi^2_{80}\le82{,}09)=0{,}586$.

**Defectuosas.** La binomial tiene $w(p)=\log\frac{p}{1-p}$, creciente, y $T=X$. Para $H_0:p\le0{,}03$ contra $H_1:p>0{,}03$ con 200 celdas, la región no aleatorizada $\{X\ge11\}$ tiene tamaño $0{,}0401$; el lote con 7 defectuosas no se rechaza, con valor p $P(X\ge7)=0{,}394$.

**Fallas.** En 60 días con fallas Poisson de media $\lambda$ por día, el total $Y=\sum X_i\sim\text{Poi}(60\lambda)$ y la prueba UMP de $H_0:\lambda\le2{,}5$ contra $\lambda>2{,}5$ rechaza si $Y\ge171$ (tamaño $0{,}0494$). Se observaron 127 fallas: valor p $P(Y\ge127)=0{,}975$, sin señal de aumento.

*Diagrama: **De Neyman-Pearson a la dualidad.** Tres cajas encadenadas de izquierda a derecha. La primera, el lema de Neyman-Pearson: dos hipótesis simples, rechazar si $f_1/f_0>k$. Una flecha rotulada «razón monótona en $T$: la región no depende de $\theta_1$» lleva a Karlin-Rubin: nula y alternativa unilaterales, rechazar si $T>t_0$, potencia creciente. Otra flecha rotulada «invertir: los $\theta_0$ no rechazados» lleva a la dualidad: cotas de confianza unilaterales, las más precisas. Debajo de cada caja, la hipótesis que usa: densidades fijas; familia con razón monótona; una prueba de nivel $\alpha$ para cada $\theta_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-8))

## La dualidad entre pruebas e intervalos de confianza

Un intervalo de confianza y una familia de pruebas son la misma información ordenada de dos maneras.

**Teorema 7.21** (dualidad entre pruebas y regiones de confianza). 1. Si para cada $\theta_0\in\Theta$ hay una prueba no aleatorizada de nivel $\alpha$ de $H_0:\theta=\theta_0$ con región de aceptación $A(\theta_0)$, entonces $C(x)=\{\theta_0:x\in A(\theta_0)\}$ es una región de confianza de nivel $1-\alpha$.
2. Recíprocamente, si $C(X)$ es una región de confianza de nivel $1-\alpha$, entonces $A(\theta_0)=\{x:\theta_0\in C(x)\}$ es la región de aceptación de una prueba de nivel $\alpha$ de $H_0:\theta=\theta_0$.

**Demostración · [Teorema 7.21](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-dualidad).** Las dos partes descansan en la equivalencia $\theta\in C(x)\iff x\in A(\theta)$, que vale por construcción en cada caso. En la primera, para todo $\theta$, $P_\theta\bigl(\theta\in C(X)\bigr)=P_\theta\bigl(X\in A(\theta)\bigr)\ge1-\alpha$, porque la prueba de $H_0:\theta$ tiene nivel $\alpha$. En la segunda, $P_{\theta_0}\bigl(X\notin A(\theta_0)\bigr)=P_{\theta_0}\bigl(\theta_0\notin C(X)\bigr)\le\alpha$. $\blacksquare$

∎

**Ejemplo 7.22** (intervalos de la fábrica como pruebas). El intervalo $t$ del 95 % para la autonomía media es $(11{,}314;\,11{,}976)$ ([cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)). No contiene a 12, y por la dualidad la prueba $t$ bilateral de nivel $0{,}05$ rechaza $\mu=12$: su valor p es $0{,}0368$. El intervalo exacto para la vida media, $(923{,}8;\,1723{,}6)$, contiene a 1200, y la prueba bilateral con la $\chi^2_{80}$ no rechaza, con valor p $0{,}8286$.

Invertir la prueba UMP de Karlin-Rubin da una **cota** de confianza. La prueba de $H_0:\theta=\theta_0$ contra $\theta<\theta_0$ acepta si $2\sum x_i/\theta_0\ge60{,}39$, es decir, si $\theta_0\le98\,508/60{,}39=1631{,}2$: con 95 % de confianza, la vida media no pasa de 1631 horas. Esa cota es la **uniformemente más precisa** (*uniformly most accurate*): la que menos probabilidad tiene de cubrir valores falsos menores que el verdadero, porque viene de una prueba UMP.

*Diagrama: **El cinturón de confianza.** El eje horizontal es el valor observado $\bar x$ y el vertical, el valor hipotético $\mu_0$. Para cada $\mu_0$, un segmento horizontal marca la región de aceptación de la prueba $t$, $\mu_0\pm2{,}093\cdot s/\sqrt{20}$; juntos forman una franja diagonal. Una recta vertical en $\bar x=11{,}645$ corta la franja entre $\mu_0=11{,}314$ y $11{,}976$: ese tramo vertical es el intervalo de confianza. La recta horizontal $\mu_0=12$ cae fuera del tramo: se rechaza.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-diagrama-9))

> **Laboratorio interactivo: Dualidad: arrastra el valor hipotético μ₀ por el eje y mira el tramo donde la prueba no rechaza; ese tramo es exactamente el intervalo de confianza**
>
> Arrastra $\mu_0$ sobre el eje (o usa el deslizador) y elige el nivel. La gráfica de arriba dibuja el valor p de la prueba $t$ de $H_0:\mu=\mu_0$ con las 20 autonomías de la fábrica, como función de $\mu_0$, con la línea horizontal $\alpha$; el tramo donde la curva queda por encima está pintado. La de abajo muestra las 20 baterías, la media y el intervalo $t$. La lectura dice si se rechaza $\mu_0$ y confirma que los bordes del tramo coinciden con los del intervalo. Pulsa «Simular cobertura»: con semilla 2026 se repiten 2000 muestras normales y se cuenta la proporción en que la prueba no rechaza el $\mu$ verdadero.
>
> Arrastra sobre la gráfica de arriba para mover μ₀. Se rechaza H₀: μ = μ₀ cuando el valor p queda por debajo de α.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#07-lab-5

> **En la práctica.** **Pruebas A/B y ensayos clínicos.** Una prueba A/B compara dos versiones de una página o de un producto, y las plataformas que la automatizan, como GrowthBook (de código abierto), calculan un valor p o una probabilidad bayesiana, el tamaño de muestra necesario para una potencia dada y la curva de potencia. Los ensayos clínicos de fase III fijan antes de empezar el nivel ($0{,}05$ bilateral, por lo común), la diferencia clínicamente relevante y una potencia de 80 % o 90 %, y de ahí el número de pacientes; cambiar la hipótesis después de mirar los datos está prohibido por el protocolo registrado. Las dos industrias chocaron con el mismo problema: mirar los datos cada día y detenerse en cuanto $p<0{,}05$ infla el error de tipo I. En Python, `scipy.stats.binomtest`, `scipy.stats.ttest_1samp` y `statsmodels.stats.power` hacen las cuentas de este capítulo; en R, `binom.test`, `t.test` y `power.t.test`.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Con la autonomía ($\sigma=0{,}9$, $n=20$), $H_0:\mu=12$ contra $H_1:\mu=11{,}5$, calcula $\alpha$ y $\beta$ si se rechaza cuando $\bar x\le11{,}7$.

**Pista.** La desviación de $\bar X$ es $0{,}2012$. Estandariza con cada media.

**Solución.** $\alpha=\Phi\bigl((11{,}7-12)/0{,}2012\bigr)=\Phi(-1{,}491)=0{,}068$ y $\beta=1-\Phi\bigl((11{,}7-11{,}5)/0{,}2012\bigr)=1-\Phi(0{,}994)=0{,}160$.

**Ejercicio 7.2** ★☆☆. Un lote de 200 celdas trae 11 defectuosas. Con $H_0:p\le0{,}03$ contra $H_1:p>0{,}03$, calcula el valor p exacto y decide al 5 %.

**Pista.** El valor p es $P(X\ge11)$ con $X\sim\text{Bin}(200;0{,}03)$; por Karlin-Rubin, el peor caso de la nula es $p=0{,}03$.

**Solución.** $P(X\ge11)=0{,}0401<0{,}05$: se rechaza. Con 10 defectuosas el valor p sería $0{,}0808$ y no se rechazaría.

**Ejercicio 7.3** ★★☆. ¿Cuántas baterías hacen falta para que la prueba unilateral de nivel $0{,}05$ sobre la autonomía tenga potencia $0{,}9$ contra $\mu=11{,}5$?

**Pista.** Pide $12-z_{0{,}05}\sigma/\sqrt n=11{,}5+z_{0{,}10}\sigma/\sqrt n$, con $z_{0{,}05}=1{,}645$ y $z_{0{,}10}=1{,}2816$.

**Solución.** $\sqrt n=(1{,}645+1{,}2816)\cdot0{,}9/0{,}5=5{,}268$, así que $n\ge27{,}75$: hacen falta 28 baterías.

**Ejercicio 7.4** ★★☆. Con una sola observación $X$, compara $H_0:X\sim U(0,1)$ con $H_1:X$ de densidad $2x$ en $(0,1)$. Encuentra la prueba más potente de nivel $\alpha$ y su potencia. ¿Cuánto vale con $\alpha=0{,}05$?

**Pista.** El cociente $f_1/f_0=2x$ es creciente.

**Solución.** Por el lema, se rechaza si $2x>k$, es decir, si $x>c$, con $P_0(X>c)=1-c=\alpha$: $c=1-\alpha$. La potencia es $\int_{1-\alpha}^12x\,dx=1-(1-\alpha)^2=2\alpha-\alpha^2$, que con $\alpha=0{,}05$ vale $0{,}0975$: una sola observación casi no distingue las dos densidades.

**Ejercicio 7.5** ★★☆. Demuestra que la familia Poisson tiene razón de verosimilitud monótona en $\sum X_i$ y escribe la prueba UMP de nivel $0{,}05$ de $H_0:\lambda\le2{,}5$ contra $\lambda>2{,}5$ con 60 días. ¿Cuál es su potencia si $\lambda=3$?

**Pista.** Escribe la masa conjunta como $h(x)c(\lambda)\exp(\log\lambda\cdot\sum x_i)$. Bajo $\lambda=3$, el total es $\text{Poi}(180)$.

**Solución.** $w(\lambda)=\log\lambda$ es creciente, así que la [Proposición 7.18](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#inf07-exp-rvm) da la razón monótona. La región es $\{Y\ge171\}$ con $Y\sim\text{Poi}(150)$, tamaño $0{,}0494$ (con $\{Y\ge170\}$ sería $0{,}0579$). Contra $\lambda=3$, la potencia es $P(\text{Poi}(180)\ge171)=0{,}759$.

**Ejercicio 7.6** ★★☆. En la binomial con $n=50$, $p_0=0{,}03$ y $p_1=0{,}10$, encuentra la región no aleatorizada más potente entre las de tamaño a lo sumo $0{,}05$ (no tiene por qué ser una cola) y compara su potencia con la de la prueba aleatorizada.

**Pista.** Bajo $H_0$, $P(X=3)=0{,}1264$, $P(X=4)=0{,}0460$, $P(X=5)=0{,}0131$ y $P(X\ge6)=0{,}0037$. Ninguna región de nivel $0{,}05$ contiene un $x\le3$, ni el 4 y el 5 a la vez.

**Solución.** Si la región no contiene el 4, está dentro de $\{X\ge5\}$ y su potencia es a lo sumo $P_1(X\ge5)=0{,}569$. Si contiene el 4, no contiene el 5, y su potencia es a lo sumo $P_1(X=4)+P_1(X\ge6)=0{,}181+0{,}384=0{,}565$. La mejor es $\{X\ge5\}$, de tamaño $0{,}0168$ y potencia $0{,}569$; la aleatorizada, de tamaño exacto $0{,}05$, llega a $0{,}700$. Fuera de las colas también se pierde: la región $\{4,6,7,\dots\}$ gasta más ($0{,}0497$) y rinde menos.

**Ejercicio 7.7** ★★★. Demuestra que la prueba de Karlin-Rubin [(7.4)](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html#eq:inf07-kr) minimiza $E_\theta\varphi$ para todo $\theta<\theta_0$ entre las pruebas con $E_{\theta_0}\varphi=\alpha$: también es la que menos rechaza cuando la nula es cierta.

**Pista.** Para $\theta<\theta_0$, aplica el lema a $f_0=f(\cdot;\theta_0)$ y $f_1=f(\cdot;\theta)$ con la prueba $1-\varphi$.

**Solución.** Para $\theta<\theta_0$, el cociente $f(x;\theta)/f(x;\theta_0)$ es no creciente en $T$, así que $1-\varphi$ (que rechaza cuando $T<t_0$) tiene la forma de Neyman-Pearson para $\theta_0$ contra $\theta$, con tamaño $1-\alpha$. Toda $\varphi'$ con $E_{\theta_0}\varphi'=\alpha$ da una $1-\varphi'$ de tamaño $1-\alpha$, y la suficiencia del lema da $E_\theta(1-\varphi')\le E_\theta(1-\varphi)$, es decir, $E_\theta\varphi'\ge E_\theta\varphi$.

**Ejercicio 7.8** ★★★. Con las 40 duraciones, invierte la prueba UMP de $H_0:\theta=\theta_0$ contra $H_1:\theta>\theta_0$ y obtén una cota inferior de confianza del 95 % para la vida media.

**Pista.** La prueba rechaza si $2\sum x_i/\theta_0\ge\chi^2_{80;0{,}05}=101{,}88$.

**Solución.** Se acepta $\theta_0$ si $98\,508/\theta_0<101{,}88$, es decir, si $\theta_0>98\,508/101{,}88=966{,}9$. Con 95 % de confianza, la vida media es mayor que unas 967 horas. Junto con la cota superior de 1631 horas, cada una de nivel 95 %, se obtiene un intervalo de nivel 90 %.

## Con la IA

### Prompt para la IA: ¿Qué dice este valor p?

```
Dame cinco titulares de prensa o informes de empresa que citen un valor p. Para cada uno, yo diré qué afirmación es legítima, cuál confunde el valor p con la probabilidad de la hipótesis y qué dato falta (tamaño del efecto, potencia, número de pruebas hechas). Corrígeme con un cálculo concreto cuando me equivoque.
```

### Prompt para la IA: Revisa mi demostración de Karlin-Rubin

```
Te voy a pasar mi demostración del teorema de Karlin-Rubin. Revisa que diga dónde usa la razón de verosimilitud monótona, que la prueba tenga la forma de Neyman-Pearson para cada par de parámetros, que la monotonía de la potencia esté demostrada y no supuesta, y que el nivel se verifique en toda la nula compuesta. Señala el primer paso equivocado sin darme la demostración correcta.
```

## La idea clave

Una prueba se equivoca de dos maneras, y con una muestra fija bajar un error sube el otro; la convención es fijar el de tipo I en $\alpha$ y buscar la mayor potencia. El valor p es la cola del estadístico observado, uniforme bajo una nula continua, y no es la probabilidad de la hipótesis ni el tamaño del efecto. Entre dos hipótesis simples, el lema de Neyman-Pearson da la prueba óptima; cuando la familia tiene razón de verosimilitud monótona, como la exponencial, Karlin-Rubin la extiende a alternativas unilaterales, y la dualidad convierte cada familia de pruebas en un intervalo. **Entre dos hipótesis simples, la prueba más potente rechaza cuando la razón de verosimilitudes es grande.**

## Pruébate

### Pruébate

- **¿Qué error controla el nivel $\alpha$?**
  Respuesta: El de tipo I: rechazar la hipótesis nula cuando es cierta.
- **¿Por qué con $n$ fijo no se pueden bajar a la vez $\alpha$ y $\beta$?**
  Respuesta: Porque mover el umbral para que la región crítica sea más chica bajo $H_0$ también la achica bajo $H_1$; solo más datos separan las dos distribuciones.
- **¿Cómo se distribuye el valor p cuando la nula simple es cierta y el estadístico es continuo?**
  Respuesta: Uniforme en $(0,1)$.
- **¿Para qué sirve aleatorizar una prueba?**
  Respuesta: Para alcanzar un tamaño exacto $\alpha$ en distribuciones discretas, completando con una fracción del último resultado.
- **¿Por qué no hay prueba UMP bilateral para la media normal?**
  Respuesta: Porque la más potente contra alternativas menores rechaza en la cola izquierda y la más potente contra alternativas mayores en la derecha, y el lema dice que son únicas.
- **¿Qué relación hay entre el intervalo $t$ y la prueba $t$?**
  Respuesta: El intervalo es el conjunto de valores $\mu_0$ que la prueba de nivel $\alpha$ no rechaza.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una prueba insesgada uniformemente más potente (*uniformly most powerful unbiased*, UMPU) y por qué la prueba $t$ bilateral lo es?
   Pista: busca «uniformly most powerful unbiased test two-sided normal mean».
2. ¿Qué es la prueba secuencial de razón de probabilidades de Wald y por qué necesita menos datos en promedio?
   Pista: busca «sequential probability ratio test Wald 1945».
3. ¿Qué propusieron Benjamin y otros en 2018 al pedir un umbral de 0,005 en lugar de 0,05?
   Pista: busca «Redefine statistical significance Benjamin 2018».
4. ¿Cómo pueden las pruebas A/B mirar los datos cada día sin inflar el error de tipo I?
   Pista: busca «always valid p-values sequential testing A/B».
5. ¿Qué es el *p-hacking* y por qué el «jardín de los senderos que se bifurcan» lo produce sin mala intención?
   Pista: busca «garden of forking paths Gelman Loken».

## Para saber más

### Para saber más

- [Neyman–Pearson lemma](https://en.wikipedia.org/wiki/Neyman%E2%80%93Pearson_lemma) · el enunciado, la demostración y ejemplos, en inglés
- [Uniformly most powerful test](https://en.wikipedia.org/wiki/Uniformly_most_powerful_test) · la razón de verosimilitud monótona y el teorema de Karlin-Rubin, en inglés
- [The ASA Statement on p-Values](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf) · la declaración de 2016 con sus seis principios, en inglés
- [Jerzy Neyman en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Neyman/) · la vida del autor del lema y de los intervalos de confianza, en inglés
- [scipy.stats.binomtest](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.binomtest.html) · la prueba binomial exacta con su intervalo, en inglés
