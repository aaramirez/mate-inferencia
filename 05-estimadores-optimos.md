---
titulo: "Estimadores insesgados de varianza mínima y la cota de Cramér-Rao"
curso: "Inferencia estadística"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Estimadores insesgados de varianza mínima y la cota de Cramér-Rao

*Hay muchas formas de estimar la proporción de días sin fallas en la línea de la fábrica: contar los días con cero, mirar solo el primero, transformar el promedio. Todas aciertan en promedio, pero unas se equivocan mucho más que otras. Este capítulo responde dos preguntas que parecen imposibles: ¿cuál es el mejor de todos los estimadores insesgados, y cuánto puede bajar su varianza? La primera la contestan **Rao-Blackwell** y **Lehmann-Scheffé**: condicionar a un estadístico suficiente y completo da el óptimo. La segunda, la **cota de Cramér-Rao**, un piso que se demuestra con la desigualdad de Cauchy-Schwarz y que solo la familia exponencial alcanza. Al final, los límites del criterio: un estimador insesgado óptimo que da valores negativos para una probabilidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) dejó dos herramientas: el error cuadrático medio para comparar estimadores y el estadístico suficiente, que guarda todo lo que la muestra dice del parámetro. Comparar por error cuadrático medio tiene un problema: ningún estimador es el mejor para todo $\theta$, porque la constante $\hat\theta=1200$ es imbatible cuando $\theta=1200$ y pésima en cualquier otro valor. La salida clásica es restringir la competencia a los **insesgados** y buscar, entre ellos, el de menor varianza en todo $\theta$ a la vez. Este capítulo muestra que ese campeón existe en las familias que importan, cómo se construye y qué tan bajo puede llegar.

**Definición 5.1** (estimador insesgado de varianza mínima). Sea $\tau(\theta)$ una función del parámetro. Un estimador $T^*$ es un **EIVM** (*uniformly minimum variance unbiased estimator*, UMVUE: estimador insesgado de varianza mínima) de $\tau(\theta)$ si $E_\theta T^*=\tau(\theta)$ para todo $\theta$ y, para todo otro estimador insesgado $T$ con varianza finita,

$$
\operatorname{Var}_\theta T^*\le\operatorname{Var}_\theta T\qquad\text{para todo }\theta\in\Theta.
$$

La palabra clave es «para todo $\theta$»: no basta ganar en un valor del parámetro, hay que ganar en todos.

## El teorema de Rao-Blackwell: condicionar a un suficiente nunca empeora

> **Imagínalo así.** Dos inspectores estiman el rendimiento de una línea. El primero mira un solo día al azar y anota «hubo fallas» o «no hubo». El segundo recibe el total de fallas del mes, sin saber qué día ocurrió cada una, y se pregunta: «si alguien me hubiera dado el reporte de un día al azar, ¿qué habría dicho en promedio, sabiendo este total?». El segundo promedia todos los reportes posibles del primero compatibles con el total. Ese promedio no puede ser más errático que un reporte suelto: es la idea de Rao-Blackwell.

**Teorema 5.2** (Rao-Blackwell). Sea $S$ un estadístico suficiente para $\theta$ y $T$ un estimador insesgado de $\tau(\theta)$ con $\operatorname{Var}_\theta T<\infty$. Sea $T^*=E(T\mid S)$. Entonces:

1. $T^*$ es un estadístico: no depende de $\theta$.
2. $E_\theta T^*=\tau(\theta)$ para todo $\theta$.
3. $\operatorname{Var}_\theta T^*\le\operatorname{Var}_\theta T$ para todo $\theta$, con igualdad si y solo si $T=T^*$ con probabilidad 1, es decir, si $T$ ya es función de $S$.

La idea: condicionar es proyectar. $T^*$ es la mejor aproximación de $T$ con funciones de $S$, y lo que se quita, $T-T^*$, es ruido sin información sobre $\theta$.

**Demostración · [Teorema 5.2](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-rb).** (1) Como $S$ es suficiente, la distribución condicional de la muestra $X$ dado $S=s$ no depende de $\theta$ ([cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html)). $T=T(X)$ es función de $X$, así que $E(T\mid S=s)$ se calcula con esa distribución condicional y tampoco depende de $\theta$: $T^*$ es una función de la muestra que se puede evaluar sin conocer $\theta$.

(2) Por la propiedad de la torre de la esperanza condicional ([Probabilidad, cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html)), $E_\theta T^*=E_\theta\bigl[E(T\mid S)\bigr]=E_\theta T=\tau(\theta)$.

(3) Escribe $T-\tau=(T-T^*)+(T^*-\tau)$ y eleva al cuadrado:

$$
E_\theta(T-\tau)^2=E_\theta(T-T^*)^2+E_\theta(T^*-\tau)^2+2E_\theta\bigl[(T-T^*)(T^*-\tau)\bigr].
$$

El término cruzado es cero: condicionando a $S$, el factor $T^*-\tau$ es función de $S$ y sale de la esperanza condicional,

$$
E_\theta\bigl[(T-T^*)(T^*-\tau)\bigr]=E_\theta\Bigl[(T^*-\tau)\,E\bigl(T-T^*\mid S\bigr)\Bigr]=E_\theta\bigl[(T^*-\tau)\cdot0\bigr]=0,
$$

porque $E(T-T^*\mid S)=T^*-T^*=0$. Como $T$ y $T^*$ tienen media $\tau$, queda

$$
\operatorname{Var}_\theta T=\operatorname{Var}_\theta T^*+E_\theta(T-T^*)^2\ge\operatorname{Var}_\theta T^*,\tag{5.1}
$$

con igualdad si y solo si $E_\theta(T-T^*)^2=0$, es decir, $T=T^*$ con probabilidad 1. $\blacksquare$

∎

La ecuación [(5.1)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-pitagoras) es la varianza total de Probabilidad escrita al revés: $E_\theta(T-T^*)^2=E[\operatorname{Var}(T\mid S)]$. Calyampudi Radhakrishna Rao la publicó en 1945, en el mismo artículo donde aparece la cota de la sección 4; David Blackwell la redescubrió por su cuenta en 1947.

*Diagrama: **Rao-Blackwell como una proyección.** Un triángulo rectángulo. La hipotenusa es el error del estimador original, $T-\tau(\theta)$. El cateto que queda dentro del plano de las funciones de $S$ es $E(T\mid S)-\tau(\theta)$; el otro cateto, $T-E(T\mid S)$, es perpendicular a toda función de $S$. Pitágoras con $E(\cdot^2)$ como longitud da [(5.1)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-pitagoras): la varianza de $T$ es la de su proyección más un término que no puede ser negativo.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-2))

**Observación 5.3** (La fábrica). La línea de Celdas Ejemplo cuenta las fallas por día, que se modelan como Poisson de tasa $\lambda$ (nominal $\lambda=2{,}5$). En 60 días hubo 127 fallas, con 8 días sin ninguna. La gerencia quiere estimar $\tau(\lambda)=P(X=0)=e^{-\lambda}$, la proporción de días limpios.

**Ejemplo 5.4** (la probabilidad de cero fallas). Sea $X_1,\dots,X_n$ una muestra de $\text{Poi}(\lambda)$. El estimador más tosco de $e^{-\lambda}$ es $T=\mathbf 1\{X_1=0\}$: vale 1 si el primer día no hubo fallas. Es insesgado, porque $E T=P(X_1=0)=e^{-\lambda}$, pero solo toma los valores 0 y 1, y su varianza es $e^{-\lambda}(1-e^{-\lambda})$, que no baja con $n$. La suma $S=\sum X_i\sim\text{Poi}(n\lambda)$ es suficiente. Dado $S=s$, la primera observación es binomial ([Ejercicio 5.3](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ejr-3)):

$$
X_1\mid S=s\ \sim\ \text{Bin}\Bigl(s,\tfrac1n\Bigr),\qquad\text{luego}\qquad T^*=E(T\mid S)=P(X_1=0\mid S)=\Bigl(1-\frac1n\Bigr)^{S}.
$$

Con los datos de la fábrica, $(59/60)^{127}=0{,}1183$, frente al **EMV** (*maximum likelihood estimator*, estimador de máxima verosimilitud del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html)) por invarianza $e^{-\bar x}=e^{-2{,}1167}=0{,}1204$ y a la fracción de días sin fallas, $8/60=0{,}1333$. La varianza de $T^*$ se calcula con la generatriz de la Poisson: $E\bigl(q^{S}\bigr)=e^{n\lambda(q-1)}$, de donde

$$
\operatorname{Var}T^*=e^{-2\lambda}\bigl(e^{\lambda/n}-1\bigr).
$$

Con $\lambda=2{,}5$ y $n=60$ vale $2{,}867\cdot10^{-4}$, contra $0{,}0753$ del indicador: Rao-Blackwell dividió la varianza por 263.

> **Laboratorio interactivo: Rao-Blackwell en acción: empieza con un estimador tosco de la probabilidad de cero fallas, condiciónalo a la suma y compara las dos nubes**
>
> Mueve la tasa $\lambda$ y el número de días $n$. Con semilla 2026 se simulan 2000 muestras; arriba se dibuja el indicador $\mathbf 1\{X_1=0\}$ de cada una, que solo vale 0 o 1, y abajo su versión condicionada $((n-1)/n)^{\sum X_i}$. La lectura compara las medias (las dos cerca de $e^{-\lambda}$) y las varianzas simuladas con las exactas, y da la cota de Cramér-Rao de la sección 4. El botón de la fábrica marca el valor observado, 0,1183.
>
> Cada punto es una muestra simulada de n días con fallas Poisson(λ). Arriba, el indicador de que el día 1 no tuvo fallas; abajo, el mismo estimador condicionado a la suma de fallas: ((n − 1)/n)^ΣX. Los triángulos marcan la media de cada nube.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-1

*Diagrama: **Las dos nubes del laboratorio, con 20 000 muestras.** A la izquierda, el indicador del primer día: una barra de altura 0,92 en 0 y otra de 0,08 en 1; su varianza es 0,074. A la derecha, el histograma del estimador condicionado, una campana angosta entre 0,04 y 0,14 centrada en $e^{-2{,}5}=0{,}0821$, con varianza $2{,}85\cdot10^{-4}$. Los dos tienen la misma media.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-3))

Lo mismo funciona con la vida de las baterías. Si $X_i\sim\text{Exp}$ con media $\theta$ y se quiere $P(X>t)=e^{-t/\theta}$, el indicador $\mathbf 1\{X_1>t\}$ condicionado a $S=\sum X_i$ da, para $S>t$,

$$
E\bigl(\mathbf 1\{X_1>t\}\mid S\bigr)=\Bigl(1-\frac tS\Bigr)^{n-1},
$$

porque $X_1/S$ sigue una $\text{beta}(1,n-1)$ independiente de $S$ ([Probabilidad, cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)). Con las 40 baterías y $t=1000$: $(1-1000/49\,254)^{39}=0{,}4493$, al lado del EMV $0{,}4439$ del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html). E. L. Pugh lo publicó en 1963 como la mejor estimación de la confiabilidad en el caso exponencial.

### Práctica (en la terminal): Rao-Blackwell con las fallas por día

Vas a simular 20 000 muestras de 60 días de fallas Poisson con $\lambda=2{,}5$ y comparar tres estimadores de $e^{-\lambda}$: el indicador del primer día, su versión de Rao-Blackwell y el EMV. Trabaja en la carpeta `inferencia` del [cap. 1](https://aaramirez.github.io/mate-inferencia/01-describir-datos.html), con el entorno activado:

```
# Windows
cd $HOME\inferencia
.venv\Scripts\activate

# macOS y Linux
cd ~/inferencia
source .venv/bin/activate
```

1. Guarda este programa como `rao_blackwell_fallas.py` dentro de `inferencia`.

```
"""Rao-Blackwell con las fallas por día: dos estimadores insesgados de P(cero fallas) = e^(-λ).

Uso: python rao_blackwell_fallas.py
"""
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(2026)
lam, n, repeticiones = 2.5, 60, 20_000          # tasa nominal, días por muestra, muestras simuladas
objetivo = np.exp(-lam)                          # P(X = 0) = e^(-2,5) = 0,0821

muestras = rng.poisson(lam, size=(repeticiones, n))
tosco = (muestras[:, 0] == 0).astype(float)      # indicador de que el día 1 no tuvo fallas
suma = muestras.sum(axis=1)                      # estadístico suficiente y completo
rao_blackwell = ((n - 1) / n) ** suma            # E(tosco | suma)
emv = np.exp(-muestras.mean(axis=1))             # EMV por invarianza (sesgado)

cota = lam * np.exp(-2 * lam) / n                # Cramér-Rao para e^(-λ): τ'(λ)² / (n I(λ))
exacta = np.exp(-2 * lam) * (np.exp(lam / n) - 1) # varianza exacta del estimador de Rao-Blackwell

print(f"Valor verdadero e^(-lambda) = {objetivo:.5f}")
print("estimador          media      varianza    ECM")
for nombre, t in [("indicador X1 = 0", tosco), ("Rao-Blackwell", rao_blackwell), ("EMV e^(-media)", emv)]:
    ecm = np.mean((t - objetivo) ** 2)
    print(f"{nombre:16s}  {t.mean():.5f}   {t.var():.3e}   {ecm:.3e}")
print(f"Varianza exacta de Rao-Blackwell: {exacta:.3e}   cota de Cramér-Rao: {cota:.3e}")
print(f"La varianza bajó {tosco.var() / rao_blackwell.var():.0f} veces al condicionar a la suma")

fig, ejes = plt.subplots(1, 2, figsize=(11, 3.8))
ejes[0].hist(tosco, bins=[-0.25, 0.25, 0.75, 1.25], rwidth=0.6)
ejes[0].set_title("Indicador del día 1: solo vale 0 o 1")
ejes[1].hist(rao_blackwell, bins=60, density=True, alpha=0.7)
ejes[1].axvline(objetivo, color="k", ls="--", label="e^(-2,5)")
ejes[1].set_title("Rao-Blackwell: ((n − 1)/n)^suma")
ejes[1].legend()
plt.tight_layout()
plt.savefig("rao_blackwell_fallas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python rao_blackwell_fallas.py
```

3. Mira la tabla y la figura `rao_blackwell_fallas.png`.

**Qué observar:** las medias del indicador ($0{,}0805$) y de Rao-Blackwell ($0{,}0822$) quedan cerca de $e^{-2{,}5}=0{,}0821$: los dos son insesgados. La varianza baja de $7{,}40\cdot10^{-2}$ a $2{,}85\cdot10^{-4}$, unas 259 veces, y la de Rao-Blackwell casi toca la cota de Cramér-Rao, $2{,}81\cdot10^{-4}$, sin bajar de ella. El EMV, sesgado ($0{,}0839$), tiene un error cuadrático medio algo mayor, $2{,}96\cdot10^{-4}$.

## El teorema de Lehmann-Scheffé: suficiente y completo da el insesgado óptimo

Rao-Blackwell mejora cualquier estimador, pero dos estimadores insesgados distintos podrían dar, al condicionarlos, dos funciones de $S$ distintas, y no sabríamos cuál es mejor. La completitud del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) cierra esa puerta: si $S$ es completo, hay una sola función de $S$ insesgada.

**Teorema 5.5** (Lehmann-Scheffé). Sea $S$ un estadístico suficiente y completo para $\theta$ y $g(S)$ un estimador insesgado de $\tau(\theta)$ con varianza finita. Entonces $g(S)$ es el único EIVM de $\tau(\theta)$, salvo igualdad con probabilidad 1.

La idea: cualquier insesgado, condicionado a $S$, se vuelve una función insesgada de $S$; por la completitud esa función es $g(S)$; y condicionar no aumenta la varianza.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ls).** Sea $T$ un estimador insesgado cualquiera de $\tau(\theta)$ con varianza finita y $h(S)=E(T\mid S)$. Por [Teorema 5.2](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-rb), $h(S)$ es insesgado y $\operatorname{Var}_\theta h(S)\le\operatorname{Var}_\theta T$. Entonces

$$
E_\theta\bigl[h(S)-g(S)\bigr]=\tau(\theta)-\tau(\theta)=0\qquad\text{para todo }\theta.
$$

Como $S$ es completo, una función de $S$ con esperanza cero para todo $\theta$ es cero con probabilidad 1: $h(S)=g(S)$ casi seguramente. Luego $\operatorname{Var}_\theta g(S)=\operatorname{Var}_\theta h(S)\le\operatorname{Var}_\theta T$ para todo $\theta$, y $g(S)$ es un EIVM.

Unicidad: si $T$ es otro EIVM, $\operatorname{Var}_\theta T\le\operatorname{Var}_\theta g(S)=\operatorname{Var}_\theta E(T\mid S)$, y por la parte (3) de Rao-Blackwell la igualdad obliga a $T=E(T\mid S)=g(S)$ con probabilidad 1. $\blacksquare$

∎

Erich Lehmann y Henry Scheffé lo publicaron en 1950, en el artículo donde definieron la completitud. Da dos recetas: condicionar un insesgado simple a $S$ (lo que hicimos con el indicador) o adivinar directamente una función de $S$ con la esperanza correcta.

*Diagrama: **De la factorización al estimador óptimo, qué implica qué.** Cuatro cajas encadenadas: la factorización del [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) da un suficiente $S$; Rao-Blackwell cambia cualquier insesgado $T$ por $E(T\mid S)$; la completitud deja una sola función insesgada de $S$; Lehmann-Scheffé concluye que esa función es el EIVM. Debajo de cada caja, lo que el paso necesita, y abajo el atajo: una función insesgada de un suficiente completo ya es óptima.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-1))

**Ejemplo 5.6** (tres EIVM de la fábrica). **La vida media.** Con $X_i\sim\text{Exp}$ de media $\theta$, $S=\sum X_i$ es suficiente y completo (familia exponencial de rango completo, [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html)). $\bar X=S/n$ es insesgado, luego es el EIVM de $\theta$: $1231{,}35$ horas.

**La tasa.** El EMV de $\lambda=1/\theta$ es $n/S$, pero no es insesgado. Como $S\sim\text{Gamma}(n,\lambda)$ con tasa $\lambda$,

$$
E\Bigl(\frac1S\Bigr)=\int_0^\infty\frac1s\,\frac{\lambda^ns^{n-1}e^{-\lambda s}}{\Gamma(n)}\,ds=\frac{\lambda\,\Gamma(n-1)}{\Gamma(n)}=\frac{\lambda}{n-1},
$$

así que $E(n/S)=\frac{n}{n-1}\lambda$ y el EIVM es $(n-1)/S$: con las 40 baterías, $39/49\,254=7{,}918\cdot10^{-4}$ por hora, frente al EMV $8{,}121\cdot10^{-4}$.

**La autonomía.** Con una muestra normal, $(\bar X,S^2)$ es suficiente y completo, y $\bar X$ y $S^2$ son insesgados ([cap. 2](https://aaramirez.github.io/mate-inferencia/02-muestra-y-distribuciones-muestrales.html)): son los EIVM de $\mu$ y $\sigma^2$. Para las 20 baterías, 11,645 h y $0{,}7068^2=0{,}4995$ h².

*Diagrama: **Cómo encontrar el EIVM.** Un diagrama de decisión. ¿Hay un suficiente completo $S$? Si lo hay y se ve una $g(S)$ insesgada, esa es; si no se ve, se condiciona un insesgado simple a $S$. Si no hay suficiente completo, se mira si algún insesgado alcanza la cota de Cramér-Rao; si ninguno la alcanza, puede no existir EIVM, y se compara por error cuadrático medio o con $n\to\infty$. Al pie, la pregunta que siempre queda: ¿el EIVM es razonable?* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-7))

## La información de Fisher y sus dos expresiones

El [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) definió el *score* $U(\theta)=\frac{\partial}{\partial\theta}\log f(X;\theta)$ y la **información de Fisher** (*Fisher information*) de una observación, y demostró sus dos expresiones bajo las condiciones de regularidad:

$$
I(\theta)=E_\theta\Bigl[\Bigl(\frac{\partial}{\partial\theta}\log f(X;\theta)\Bigr)^2\Bigr]=-E_\theta\Bigl[\frac{\partial^2}{\partial\theta^2}\log f(X;\theta)\Bigr].\tag{5.2}
$$

La primera es la varianza del *score*; la segunda, la curvatura media de la log-verosimilitud en el valor verdadero. Aquí hacen falta tres extensiones.

**Proposición 5.7** (información de la muestra, reparametrización y caso vectorial). 1. Para una muestra aleatoria simple de tamaño $n$, la información es $I_n(\theta)=nI(\theta)$.
2. Si $\theta=h(\eta)$ con $h$ derivable, la información respecto de $\eta$ es $I^*(\eta)=I\bigl(h(\eta)\bigr)\,h'(\eta)^2$.
3. Si $\theta=(\theta_1,\dots,\theta_k)$, la **matriz de información** tiene entradas $I_{jk}(\theta)=E_\theta\bigl[\partial_j\log f\cdot\partial_k\log f\bigr]=-E_\theta\bigl[\partial_j\partial_k\log f\bigr]$.

**Demostración · [Proposición 5.7](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-info-n).** (1) El *score* de la muestra es $U_n(\theta)=\sum_{i=1}^n\frac{\partial}{\partial\theta}\log f(X_i;\theta)$, una suma de $n$ variables independientes con media cero y varianza $I(\theta)$ cada una; la varianza de la suma es $nI(\theta)$.

(2) Por la regla de la cadena, $\frac{\partial}{\partial\eta}\log f(x;h(\eta))=U\bigl(h(\eta)\bigr)\,h'(\eta)$; al elevar al cuadrado y tomar esperanza sale $I(h(\eta))\,h'(\eta)^2$.

(3) Se repite la demostración de [(5.2)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-info) del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) con derivadas parciales: derivar $\int\partial_jf\,dx=0$ respecto de $\theta_k$ da $E[\partial_j\partial_k\log f]+E[\partial_j\log f\,\partial_k\log f]=0$. $\blacksquare$

∎

Para la vida exponencial con media $\theta$, $\log f=-\log\theta-x/\theta$, $\partial^2_\theta\log f=1/\theta^2-2x/\theta^3$ e $I(\theta)=1/\theta^2$. Con la tasa, $\theta=1/\lambda$, $h'(\lambda)=-1/\lambda^2$ e $I^*(\lambda)=\lambda^2\cdot\lambda^{-4}=1/\lambda^2$. Para la Poisson, $I(\lambda)=1/\lambda$; para la normal con $(\mu,\sigma^2)$, la matriz es diagonal con $1/\sigma^2$ y $1/(2\sigma^4)$. Con 40 baterías, $I_{40}(\hat\theta)=40/1231{,}35^2=2{,}64\cdot10^{-5}$.

*Diagrama: **La información es curvatura.** La log-verosimilitud relativa $\ell(\theta)-\ell(\hat\theta)$ de la vida media con las primeras 10 baterías ($\hat\theta=891{,}1$) y con las 40 ($\hat\theta=1231{,}35$). La de 40 datos es más cerrada: su curvatura en el máximo, $n/\hat\theta^2$, es el doble. La línea en $-1{,}92$ corta cada curva en un intervalo de verosimilitud, que el [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html) justifica con el teorema de Wilks.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-5))

## La desigualdad de Cramér-Rao, con su demostración por Cauchy-Schwarz

> **Imagínalo así.** Una balanza de cocina tiene una resolución: por más que se pese con cuidado, no distingue un gramo de otro. La muestra tiene la suya respecto del parámetro, y es la información de Fisher. Si la log-verosimilitud es muy curva, dos valores cercanos de $\theta$ dan datos que se ven distintos y se pueden separar; si es plana, ningún método los separa. La cota de Cramér-Rao convierte esa resolución en un piso para la varianza.

**Teorema 5.8** (desigualdad de Cramér-Rao). Sea $X_1,\dots,X_n$ una muestra de $f(x;\theta)$, $\theta$ en un intervalo abierto $\Theta$, que cumple:

- (R1) el soporte $\{x:f(x;\theta)>0\}$ no depende de $\theta$;
- (R2) $f$ es derivable en $\theta$ y se puede derivar bajo el signo integral en $\int L(\theta;x)\,dx=1$ y en $\int T(x)L(\theta;x)\,dx$;
- (R3) $0<I(\theta)<\infty$.

Si $T$ es un estimador de varianza finita con $E_\theta T=\tau(\theta)$ derivable, entonces

$$
\operatorname{Var}_\theta T\ \ge\ \frac{\tau'(\theta)^2}{nI(\theta)}\qquad\text{para todo }\theta.\tag{5.3}
$$

Si $\tau(\theta)=\theta$, la cota es $1/(nI(\theta))$.

La idea: el *score* tiene media cero, y su covarianza con cualquier insesgado es exactamente $\tau'(\theta)$; Cauchy-Schwarz dice que una covarianza no puede ser mayor que el producto de las desviaciones.

**Demostración · [Teorema 5.8](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-cr).** Sea $L(\theta;x)=\prod f(x_i;\theta)$ y $U=\frac{\partial}{\partial\theta}\log L(\theta;X)$, de modo que $\frac{\partial L}{\partial\theta}=U\,L$ donde $L>0$.

**Paso 1: el *score* tiene media cero.** Por (R2), derivando $\int L\,dx=1$,

$$
E_\theta U=\int\frac{\partial L}{\partial\theta}\,dx=\frac{d}{d\theta}\int L\,dx=0.
$$

**Paso 2: la covarianza con $T$.** Por (R2), derivando $\int T\,L\,dx=\tau(\theta)$,

$$
\tau'(\theta)=\int T(x)\frac{\partial L}{\partial\theta}\,dx=E_\theta(T\,U)=\operatorname{Cov}_\theta(T,U),
$$

donde la última igualdad usa $E_\theta U=0$.

**Paso 3: Cauchy-Schwarz.** Para dos variables con varianza finita, $\operatorname{Cov}(T,U)^2\le\operatorname{Var}T\cdot\operatorname{Var}U$ ([Probabilidad, cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html)). Luego $\tau'(\theta)^2\le\operatorname{Var}_\theta T\cdot\operatorname{Var}_\theta U$.

**Paso 4: la varianza del *score*.** $\operatorname{Var}_\theta U=E_\theta U^2=nI(\theta)$ por [Proposición 5.7](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-info-n), que es positiva y finita por (R3). Al dividir sale [(5.3)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-cota). $\blacksquare$

∎

Harald Cramér la publicó en su libro de 1946 y Rao en 1945; Maurice Fréchet (1943) y Georges Darmois (1945) habían llegado antes a versiones de ella. Si $T$ tiene sesgo $b(\theta)$, la misma cuenta con $\tau(\theta)=\theta+b(\theta)$ da $\operatorname{Var}_\theta T\ge(1+b'(\theta))^2/(nI(\theta))$ ([Ejercicio 5.4](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ejr-4)).

*Diagrama: **La demostración de Cramér-Rao en seis cajas.** El *score*; derivar $\int L=1$ da media cero; derivar $E T=\tau(\theta)$ da $\operatorname{Cov}(T,U)=\tau'(\theta)$; Cauchy-Schwarz acota su cuadrado; la varianza del *score* es $nI(\theta)$; despejar da la cota. Al costado, las condiciones de regularidad que usa cada paso, y abajo la condición de igualdad, que lleva a la familia exponencial.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-4))

> **Laboratorio interactivo: La cota de Cramér-Rao como piso: mueve n y mira la varianza de tres estimadores frente a la curva 1/(n I(θ))**
>
> Elige la población: la vida exponencial (media, mediana corregida $\operatorname{med}/c_n$, donde $c_n=E(\operatorname{med})/\theta$ tiende a $\ln2$, y $n$ veces el mínimo) o las fallas Poisson (media, varianza muestral $S^2$ y la media de la primera mitad de los días). Para 17 tamaños entre 2 y 100 se simulan 2000 muestras con semilla 2026, y se dibuja la varianza de cada estimador en escala logarítmica junto a la cota, que es una recta de pendiente $-1$. Mueve el tamaño marcado: la lectura da la eficiencia, cota sobre varianza, de cada uno.
>
> Para cada n se simulan 2000 muestras con la semilla de la lectura y se calcula la varianza de cada estimador. El eje vertical está dividido por θ² (o por λ): la cota 1/(n I(θ)) es entonces 1/n. Nada insesgado y regular baja de la línea.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-2

> **Laboratorio interactivo: La demostración de Cramér-Rao paso a paso: la covarianza entre el estimador y el score, Cauchy-Schwarz y la cota, con cada igualdad resaltada al avanzar**
>
> Elige un estimador insesgado de la vida media (la media, la mediana corregida $\operatorname{med}/c_n$ o $n$ veces el mínimo) y el tamaño $n$. Con semilla 2026 se simulan 600 muestras de baterías de media 1200 y cada una es un punto: su *score* $U$ en el eje horizontal y el estimador $T$ en el vertical. Avanza los cinco pasos: la lectura muestra la media del *score*, la covarianza (que vale 1), la correlación, la varianza del *score* y la cota, simuladas y exactas. Con la media, la nube es una recta.
>
> Cada punto es una muestra simulada de n baterías con θ = 1200: el score U = n(X̄ − θ)/θ² en el eje horizontal (multiplicado por 1000) y el estimador T en el vertical. Avanza los pasos y mira qué cantidad de la nube usa cada uno.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-3

**Ejemplo 5.9** (la cota con las baterías). Para la vida media, $1/(nI(\theta))=\theta^2/n$, y $\operatorname{Var}\bar X=\theta^2/n$: la media alcanza la cota. Con $\theta=1200$ y $n=40$, la desviación mínima posible de un insesgado es $1200/\sqrt{40}=189{,}7$ horas. Para $\tau(\theta)=P(X>1000)=e^{-1000/\theta}$, $\tau'(\theta)=\frac{1000}{\theta^2}e^{-1000/\theta}$ y la cota es $\bigl(\tfrac{1000}{\theta}\bigr)^2e^{-2000/\theta}/n$, que con $\theta=1200$ da $0{,}00328$: ningún insesgado estima esa probabilidad con desviación menor que $0{,}057$.

## Eficiencia y cuándo se alcanza la cota (la familia exponencial)

**Definición 5.10** (eficiencia). La **eficiencia** (*efficiency*) de un insesgado $T$ de $\tau(\theta)$ es $e_\theta(T)=\dfrac{\tau'(\theta)^2/(nI(\theta))}{\operatorname{Var}_\theta T}\le1$. $T$ es **eficiente** si $e_\theta(T)=1$ para todo $\theta$.

Un estimador eficiente es un EIVM, pero un EIVM no tiene por qué ser eficiente: la cota puede ser inalcanzable. ¿Cuándo se alcanza?

**Teorema 5.11** (igualdad en Cramér-Rao). Bajo las hipótesis de [Teorema 5.8](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-cr), un insesgado $T$ de $\tau(\theta)$, con $\tau'\ne0$, alcanza la cota para todo $\theta$ si y solo si existe una función $a(\theta)$ con

$$
\frac{\partial}{\partial\theta}\log L(\theta;x)=a(\theta)\bigl(T(x)-\tau(\theta)\bigr)\tag{5.4}
$$

para casi todo $x$, y eso ocurre si y solo si la densidad conjunta es de la familia exponencial de un parámetro con estadístico $T$: $L(\theta;x)=\exp\{c(\theta)T(x)+d(\theta)+h(x)\}$.

La idea: Cauchy-Schwarz es igualdad exactamente cuando una variable es función lineal de la otra; integrar esa relación lineal en $\theta$ produce el exponente de la familia exponencial.

**Demostración · [Teorema 5.11](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-igualdad).** La única desigualdad de la demostración de [Teorema 5.8](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-cr) es Cauchy-Schwarz, que es igualdad si y solo si $U-E U$ y $T-E T$ son linealmente dependientes con probabilidad 1: $U=a(\theta)(T-\tau(\theta))$, donde $a(\theta)$ puede depender de $\theta$ pero no de $x$ (y $a\ne0$, porque $\operatorname{Var}U=nI>0$). Eso es [(5.4)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-lineal).

Si vale [(5.4)](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#eq:inf05-lineal) para todo $\theta$, integramos en $\theta$ desde un $\theta_0$ fijo: con $c(\theta)=\int_{\theta_0}^\theta a$ y $d(\theta)=-\int_{\theta_0}^\theta a\tau$,

$$
\log L(\theta;x)=c(\theta)T(x)+d(\theta)+\log L(\theta_0;x),
$$

que es la familia exponencial con $h(x)=\log L(\theta_0;x)$.

Recíprocamente, si $\log L=c(\theta)T(x)+d(\theta)+h(x)$ con $c'\ne0$, entonces $U=c'(\theta)T(x)+d'(\theta)=c'(\theta)\bigl(T(x)-\tau(\theta)\bigr)$ con $\tau=-d'/c'$; como $E_\theta U=0$, $E_\theta T=\tau(\theta)$, y $U$ es lineal en $T$: hay igualdad. $\blacksquare$

∎

El teorema dice más de lo que parece: en una familia exponencial solo **una** función del parámetro, $\tau(\theta)=-d'(\theta)/c'(\theta)$ (y sus transformaciones afines), tiene un estimador eficiente, la media del estadístico natural. Para la exponencial es $\theta$, con $\bar X$; para la Poisson, $\lambda$, con $\bar X$. Para $e^{-\lambda}$ no hay eficiente: el EIVM $((n-1)/n)^S$ tiene eficiencia $\lambda e^{-2\lambda}/n$ entre $e^{-2\lambda}(e^{\lambda/n}-1)$, que con $\lambda=2{,}5$ y $n=60$ vale $0{,}979$, cerca de 1 pero no 1. Para la varianza de una normal, $S^2$ es EIVM con varianza $2\sigma^4/(n-1)$ y la cota es $2\sigma^4/n$: eficiencia $(n-1)/n$.

> **Laboratorio interactivo: La uniforme (0, θ) rompe la cota: mueve n y mira cómo la varianza del estimador basado en el máximo baja como 1/n², por debajo de la supuesta cota, porque el soporte depende de θ**
>
> Mueve $n$ de 1 a 100. La gráfica, en escala logarítmica, muestra la «cota» $\theta^2/n$ que daría Cramér-Rao aplicada a ciegas, la varianza exacta de $\frac{n+1}{n}X_{(n)}$, que es $\theta^2/(n(n+2))$, y la de $2\bar X$, que es $\theta^2/(3n)$; en el $n$ elegido, dos puntos simulados con 4000 muestras y semilla 2026. La lectura dice cuántas veces queda el estimador del máximo bajo la «cota» y por qué el *score* no tiene media cero aquí.
>
> Población U(0, θ) con θ = 1. En el n elegido se simulan 4000 muestras y se calculan los dos estimadores insesgados: (n + 1)/n · X₍ₙ₎ y 2X̄. La recta punteada es lo que daría Cramér-Rao si se aplicara a ciegas.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-4

*Diagrama: **Por qué la uniforme escapa de la cota.** Las densidades de $U(0,\theta)$ y de $U(0,\theta+h)$ superpuestas. En la franja entre $\theta$ y $\theta+h$ la primera vale cero y la segunda no: el soporte se mueve con el parámetro, (R1) falla y derivar bajo la integral da un resultado falso. Al pie, la cuenta: $\int_0^\theta\partial_\theta(1/\theta)\,dx=-1/\theta$, pero $\frac{d}{d\theta}\int_0^\theta(1/\theta)\,dx=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-8))

## Eficiencia asintótica del EMV

Con muestras finitas la cota casi nunca se alcanza fuera de la familia exponencial. Con muestras grandes, en cambio, el EMV la alcanza casi siempre. El [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) demostró, bajo condiciones de regularidad, que

$$
\sqrt n\,\bigl(\hat\theta-\theta\bigr)\xrightarrow{d}N\Bigl(0,\frac1{I(\theta)}\Bigr).
$$

**Definición 5.12** (eficiencia asintótica). Un estimador $T_n$ con $\sqrt n(T_n-\tau(\theta))\xrightarrow{d}N(0,v(\theta))$ es **asintóticamente eficiente** si $v(\theta)=\tau'(\theta)^2/I(\theta)$ para todo $\theta$. La **eficiencia relativa asintótica** de $T_n$ frente a $T'_n$ es $v'(\theta)/v(\theta)$: el cociente de tamaños de muestra que dan la misma precisión.

**Proposición 5.13** (el EMV es asintóticamente eficiente). Bajo las condiciones del [cap. 3](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html), $\hat\theta$ es asintóticamente eficiente para $\theta$, y si $g$ es derivable con $g'(\theta)\ne0$, $g(\hat\theta)$ es asintóticamente eficiente para $g(\theta)$.

**Demostración · [Proposición 5.13](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-emv-ef).** La primera parte es la normalidad asintótica, con $v=1/I(\theta)$, que es la cota con $\tau'=1$. Para la segunda, por el método delta (Taylor de primer orden de $g$ en $\theta$ y el lema de Slutsky, [Probabilidades avanzadas, cap. 5](https://aaramirez.github.io/mate-probabilidades-avanzadas/05-modos-de-convergencia.html)), $\sqrt n\bigl(g(\hat\theta)-g(\theta)\bigr)\xrightarrow{d}N\bigl(0,g'(\theta)^2/I(\theta)\bigr)$, y $g'(\theta)^2/I(\theta)$ es la cota para $\tau=g$. $\blacksquare$

∎

El EMV de la tasa, $n/S$, es sesgado con cualquier $n$, pero su varianza, $n^2\lambda^2/((n-1)^2(n-2))$, dividida por la cota $\lambda^2/n$, tiende a 1. Con las 40 baterías, $\hat\lambda=8{,}121\cdot10^{-4}$ con error estándar aproximado $\hat\lambda/\sqrt{40}=1{,}284\cdot10^{-4}$. Las eficiencias relativas asintóticas comparan estimadores razonables: la mediana de una normal frente a la media tiene $2/\pi=0{,}637$, y la mediana dividida por $\ln2$ frente a $\bar X$ en la exponencial tiene $(\ln2)^2=0{,}480$, porque la varianza asintótica de la mediana muestral es $1/(4f(m)^2)$ ([cap. 10](https://aaramirez.github.io/mate-inferencia/10-estadisticos-de-orden-y-distribucion-empirica.html)) y aquí vale $\theta^2$.

*Diagrama: **Eficiencias relativas asintóticas.** Barras horizontales entre 0 y 1: la mediana para la media de una normal, $0{,}637$; la mediana dividida por $\ln2$ para la vida media exponencial, $0{,}480$; $S^2$ para la tasa de una Poisson con $\lambda=2{,}5$, $1/(1+2\lambda)=0{,}167$; $S^2$ para la varianza de una normal, 1; $n$ veces el mínimo para la vida media, 0, porque su varianza no baja con $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-6))

¿Puede un estimador ganarle a la cota de forma asintótica? Joseph Hodges mostró en 1951 que sí, en un punto: para la media de una normal, el estimador que vale $\bar X$ si $|\bar X|\ge n^{-1/4}$ y 0 si no tiene varianza asintótica 0 en $\theta=0$ y $1$ en los demás puntos. El precio son las cercanías de 0, donde el error se dispara. Lucien Le Cam demostró en 1953 que los puntos de supereficiencia forman siempre un conjunto de medida cero: la cota es un piso para casi todo $\theta$.

*Diagrama: **La supereficiencia de Hodges cuesta caro cerca de cero.** El riesgo normalizado $n\cdot\text{ECM}$ en función de $\theta$ entre $-1$ y 1, para una normal de varianza 1. La media tiene riesgo 1, la cota, en todo punto. El de Hodges vale casi 0 en $\theta=0$, pero tiene dos jorobas a los costados que llegan a $5{,}6$ con $n=100$ y a $18{,}8$ con $n=1000$: cuanto más datos, más alto y más angosto el castigo.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-9))

## Cuando el insesgado óptimo es absurdo: los límites del criterio

El EIVM es óptimo dentro de los insesgados, pero la restricción puede ser mala idea.

**Ejemplo 5.14** (un insesgado que da −1). Con una sola observación $X\sim\text{Poi}(\lambda)$ se quiere estimar $e^{-2\lambda}$, la probabilidad de dos días seguidos sin fallas. Un estimador $g(X)$ es insesgado si

$$
\sum_{x=0}^\infty g(x)\frac{e^{-\lambda}\lambda^x}{x!}=e^{-2\lambda}\iff\sum_{x=0}^\infty g(x)\frac{\lambda^x}{x!}=e^{-\lambda}=\sum_{x=0}^\infty(-1)^x\frac{\lambda^x}{x!}\quad\text{para todo }\lambda>0.
$$

Dos series de potencias iguales en un intervalo tienen los mismos coeficientes: $g(x)=(-1)^x$ es el **único** insesgado y, por eso, el EIVM. Estima una probabilidad con $+1$ o $-1$, y su error cuadrático medio es $1-e^{-4\lambda}$, casi el máximo. El EMV sesgado $e^{-2X}$, siempre entre 0 y 1, tiene menos error para todo $\lambda$. Con $n\ge3$ días el EIVM es $(1-2/n)^S$, ya razonable: lo absurdo viene de pedir insesgamiento con casi nada de datos.

> **Laboratorio interactivo: El insesgado absurdo: con una sola observación Poisson, el único insesgado de e^(−2λ) es (−1)^X; mira sus valores negativos y compáralo con un estimador sesgado de menor error cuadrático**
>
> Mueve $\lambda$. Arriba, para cada $x$ de 0 a 10, el valor de $(-1)^x$, el de $\mathbf 1\{x\text{ par}\}$ y el de $e^{-2x}$, con puntos de tamaño proporcional a $P(X=x)$, y la línea del valor verdadero $e^{-2\lambda}$. Abajo, el error cuadrático medio exacto de los tres en función de $\lambda$. La lectura da, con 10 000 observaciones simuladas y semilla 2026, la media de cada uno (la del primero coincide con $e^{-2\lambda}$) y el porcentaje de veces que el insesgado da $-1$.
>
> Se estima e^(−2λ), la probabilidad de que dos días seguidos no haya fallas, con una sola observación X ~ Poisson(λ). (−1)^X es el único estimador insesgado; 1{X par} = max(0, (−1)^X) lo trunca en cero; e^(−2X) es el EMV por invarianza.
>
> Se usa en la página: https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-lab-5

Hay otros tres límites. **Puede no haber insesgados**: con $X\sim\text{Bin}(n,p)$, $E g(X)$ es un polinomio en $p$ de grado a lo sumo $n$ y nunca iguala a $1/p$ ([Ejercicio 5.7](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ejr-7)). **Un sesgado puede ganar**: con la autonomía normal, $n=20$ y $\sigma^2=0{,}81$, el error cuadrático medio de $S^2$ es $2\sigma^4/19=0{,}0691$, y el del divisor $n+1$, que el [cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html) mostró óptimo, $2\sigma^4/21=0{,}0625$. **El insesgamiento no es invariante**: $S^2$ es insesgado para $\sigma^2$ y $S$ es sesgado para $\sigma$, mientras que el EMV se transforma bien. Y en varias dimensiones, el estimador de James y Stein (1961) mejora en error cuadrático a la media de tres o más normales a la vez encogiéndola hacia un punto; esa idea de encoger es central en [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html).

*Diagrama: **Dónde vive cada estimador.** Tres rectángulos anidados: los insesgados contienen a los EIVM, que contienen a los eficientes. Eficientes: $\bar X$ para la vida media y para la tasa Poisson. EIVM no eficientes: $S^2$ para $\sigma^2$, $((n-1)/n)^{\sum X_i}$ para $e^{-\lambda}$ y $(n-1)/\sum X_i$ para la tasa exponencial. Insesgados no óptimos: $n X_{(1)}$ y la media de la mitad. Afuera, los sesgados útiles: el EMV $n/\sum X_i$, asintóticamente eficiente, y $S^2$ con divisor $n+1$.* ([ver el diagrama](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#05-diagrama-10))

> **En la práctica.** **Dónde se usan estas cotas hoy.** Las bibliotecas no calculan EIVM, pero sí la información de Fisher: `statsmodels` ajusta los modelos lineales generalizados (`GLM`) con el *scoring* de Fisher, y los errores estándar que informa (`.bse`, `.cov_params()`) salen de invertir la matriz de información; `scipy.stats` devuelve EMV con `.fit`. En ingeniería de señales y en navegación, la cota de Cramér-Rao (*CRLB*) es la referencia con la que se juzga un algoritmo que estima una frecuencia, un retardo o una posición por GPS (*Global Positioning System*, sistema de posicionamiento global): si el algoritmo está cerca de la cota, no vale la pena buscar otro. En diseño de experimentos, elegir dónde medir para maximizar el determinante de la matriz de información es el criterio D-óptimo. En confiabilidad, el estimador $(1-t/S)^{n-1}$ de la probabilidad de sobrevivir a $t$ horas es el de Pugh para ensayos de vida exponenciales.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Con las 40 baterías, calcula el EIVM de la tasa $\lambda=1/\theta$ y su varianza, que es $\lambda^2/(n-2)$. Compárala con la cota de Cramér-Rao y da la eficiencia.

**Pista.** La cota para la tasa es $1/(nI^*(\lambda))=\lambda^2/n$.

**Solución.** EIVM: $39/49\,254=7{,}918\cdot10^{-4}$. Eficiencia $\frac{\lambda^2/n}{\lambda^2/(n-2)}=\frac{n-2}n=\frac{38}{40}=0{,}95$: no es eficiente, pero le falta poco. Con $\lambda$ estimado por $7{,}918\cdot10^{-4}$, su desviación es $7{,}918\cdot10^{-4}/\sqrt{38}=1{,}284\cdot10^{-4}$.

**Ejercicio 5.2** ★☆☆. Calcula la información de Fisher de una observación Bernoulli($p$) y la cota para estimar $p$ con $n$ observaciones. ¿La alcanza $\hat p$? Evalúa la desviación mínima en el lote de 200 celdas con $p=0{,}03$.

**Pista.** $\log f=x\log p+(1-x)\log(1-p)$. Deriva dos veces.

**Solución.** $-\partial_p^2\log f=x/p^2+(1-x)/(1-p)^2$, con esperanza $1/p+1/(1-p)=1/(p(1-p))$. Cota $p(1-p)/n$, igual a $\operatorname{Var}\hat p$: $\hat p$ es eficiente (familia exponencial con estadístico $\sum X_i$). Con $n=200$ y $p=0{,}03$: $\sqrt{0{,}03\cdot0{,}97/200}=0{,}0121$.

**Ejercicio 5.3** ★★☆. Demuestra que si $X_1,\dots,X_n$ son i.i.d. $\text{Poi}(\lambda)$ y $S=\sum X_i$, entonces $X_1\mid S=s\sim\text{Bin}(s,1/n)$.

**Pista.** $\sum_{i\ge2}X_i\sim\text{Poi}((n-1)\lambda)$ es independiente de $X_1$.

**Solución.** Para $0\le k\le s$, $P(X_1=k\mid S=s)=\dfrac{\frac{e^{-\lambda}\lambda^k}{k!}\cdot\frac{e^{-(n-1)\lambda}((n-1)\lambda)^{s-k}}{(s-k)!}}{\frac{e^{-n\lambda}(n\lambda)^s}{s!}}=\binom sk\Bigl(\frac1n\Bigr)^k\Bigl(\frac{n-1}n\Bigr)^{s-k}$, que no depende de $\lambda$ y es la masa binomial.

**Ejercicio 5.4** ★★☆. Demuestra que si $E_\theta T=\theta+b(\theta)$ con $b$ derivable, entonces $\operatorname{Var}_\theta T\ge(1+b'(\theta))^2/(nI(\theta))$, y que eso implica $\operatorname{ECM}(T)\ge b(\theta)^2+(1+b'(\theta))^2/(nI(\theta))$.

**Pista.** Aplica [Teorema 5.8](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-cr) con $\tau(\theta)=\theta+b(\theta)$ y recuerda que $\operatorname{ECM}=\operatorname{Var}+\operatorname{sesgo}^2$.

**Solución.** $T$ es insesgado para $\tau(\theta)=\theta+b(\theta)$, con $\tau'=1+b'$; la cota da la primera desigualdad. Como $\operatorname{ECM}(T)=\operatorname{Var}T+b(\theta)^2$, sale la segunda. Un sesgo con $b'<0$ puede bajar la varianza por debajo de $1/(nI)$, que es lo que hace el divisor $n+1$.

**Ejercicio 5.5** ★★☆. Con una muestra $N(\mu,\sigma^2)$ y $\sigma^2$ conocida, encuentra el EIVM de $\mu^2$ y muestra que puede ser negativo.

**Pista.** $E\bar X^2=\mu^2+\sigma^2/n$, y $\bar X$ es suficiente y completo.

**Solución.** $\bar X^2-\sigma^2/n$ es función de $\bar X$, suficiente y completo, e insesgado: es el EIVM por [Teorema 5.5](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-ls). Si $|\bar X|<\sigma/\sqrt n$, es negativo, y $\mu^2\ge0$. Truncarlo en cero, $\max(\bar X^2-\sigma^2/n,0)$, da menos error cuadrático y deja de ser insesgado.

**Ejercicio 5.6** ★★☆. Para la vida exponencial, calcula la información respecto de $\eta=\log\theta$. ¿Qué tiene de especial y qué sugiere para construir un intervalo para $\theta$?

**Pista.** Usa la parte (2) de [Proposición 5.7](https://aaramirez.github.io/mate-inferencia/05-estimadores-optimos.html#inf05-info-n) con $\theta=e^\eta$.

**Solución.** $I^*(\eta)=I(e^\eta)\,e^{2\eta}=\theta^{-2}\theta^2=1$: no depende del parámetro. En la escala logarítmica la precisión es la misma para todo $\theta$, y $\log\bar X\pm1{,}96/\sqrt n$ es un intervalo razonable que se lleva de vuelta con la exponencial; el [cap. 6](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html) lo compara con el exacto.

**Ejercicio 5.7** ★★★. Demuestra que si $X\sim\text{Bin}(n,p)$ con $0<p<1$, no existe ningún estimador insesgado de $1/p$.

**Pista.** $E_p g(X)$ es un polinomio en $p$. ¿Qué le pasa a $1/p$ cuando $p\to0$?

**Solución.** $E_pg(X)=\sum_{x=0}^ng(x)\binom nxp^x(1-p)^{n-x}$ es un polinomio en $p$, acotado en $(0,1)$ y con límite $g(0)$ cuando $p\to0^+$. Pero $1/p\to\infty$. Ningún polinomio coincide con $1/p$ en todo $(0,1)$.

**Ejercicio 5.8** ★★★. En $U(0,\theta)$, el máximo $X_{(n)}$ es suficiente y completo ([cap. 4](https://aaramirez.github.io/mate-inferencia/04-suficiencia-y-familia-exponencial.html)). Demuestra que $\frac{n+1}nX_{(n)}$ es el EIVM de $\theta$ y que su varianza es $\theta^2/(n(n+2))$.

**Pista.** La densidad de $X_{(n)}$ es $nx^{n-1}/\theta^n$ en $(0,\theta)$.

**Solución.** $E X_{(n)}=\int_0^\theta x\,nx^{n-1}\theta^{-n}dx=\frac{n}{n+1}\theta$ y $E X_{(n)}^2=\frac n{n+2}\theta^2$. El estimador es insesgado y función del suficiente completo: es el EIVM. $\operatorname{Var}X_{(n)}=\theta^2\bigl(\frac n{n+2}-\frac{n^2}{(n+1)^2}\bigr)=\frac{n\theta^2}{(n+1)^2(n+2)}$, y al multiplicar por $(n+1)^2/n^2$ queda $\theta^2/(n(n+2))$, menor que $\theta^2/n$: no contradice a Cramér-Rao porque falla (R1).

**Ejercicio 5.9** ★★★. Con la autonomía normal, $n=20$ y $\sigma^2=0{,}81$, calcula el error cuadrático medio de $\frac1c\sum(X_i-\bar X)^2$ para $c=n-1$, $n$ y $n+1$, y la eficiencia de $S^2$.

**Pista.** $\sum(X_i-\bar X)^2/\sigma^2\sim\chi^2_{n-1}$, con media $n-1$ y varianza $2(n-1)$.

**Solución.** $\operatorname{ECM}=\sigma^4\bigl[2(n-1)/c^2+((n-1)/c-1)^2\bigr]$, con $\sigma^4=0{,}6561$: $c=19$: $0{,}0691$; $c=20$: $0{,}0640$; $c=21$: $0{,}0625$. La eficiencia de $S^2$ es $(n-1)/n=0{,}95$.

## Con la IA

### Prompt para la IA: ¿Rao-Blackwell o Lehmann-Scheffé?

```
Dame cinco familias (Poisson, exponencial, normal con media conocida, geométrica, uniforme en (0, θ)) y una función del parámetro para cada una. Para cada caso yo diré cuál es el suficiente completo, qué insesgado simple condicionaría y cuál es el EIVM. Corrígeme con la cuenta de la esperanza condicional cuando me equivoque.
```

### Prompt para la IA: Revisa mi demostración de Cramér-Rao

```
Te voy a pasar mi demostración de la desigualdad de Cramér-Rao. Revisa que diga dónde usa que el soporte no depende de θ, dónde deriva bajo la integral, por qué la esperanza del score es cero y por qué la covarianza con el estimador es τ′(θ). Señala el primer paso sin justificar, sin darme la demostración correcta.
```

## La idea clave

Entre los estimadores insesgados se busca el de menor varianza para todo $\theta$ a la vez. Rao-Blackwell construye mejoras: condicionar a un suficiente conserva la media y baja la varianza, por Pitágoras. Lehmann-Scheffé dice cuándo se llega al final: si el suficiente es completo, hay una sola función insesgada de él, y es el EIVM. La cota de Cramér-Rao, demostrada con Cauchy-Schwarz entre el estimador y el *score*, dice cuánto puede bajar la varianza cuando el soporte no depende del parámetro; solo la familia exponencial la alcanza, y el EMV la alcanza a la larga. Y el criterio tiene límites: el único insesgado puede ser absurdo y un sesgado puede equivocarse menos. **Condicionar a un estadístico suficiente y completo convierte cualquier estimador insesgado en el mejor.**

## Pruébate

### Pruébate

- **¿Qué tres propiedades tiene $E(T\mid S)$ según Rao-Blackwell?**
  Respuesta: Es un estadístico (no depende de $\theta$, porque $S$ es suficiente), es insesgado si $T$ lo es y su varianza no supera la de $T$.
- **¿Para qué hace falta la completitud en Lehmann-Scheffé?**
  Respuesta: Para que haya una sola función de $S$ insesgada; así cualquier insesgado condicionado a $S$ termina en el mismo estimador.
- **¿Cuál es el EIVM de $e^{-\lambda}$ con $n$ días de fallas Poisson, y cuánto da con la fábrica?**
  Respuesta: $((n-1)/n)^{\sum X_i}$; con 127 fallas en 60 días, $(59/60)^{127}=0{,}1183$.
- **¿Qué desigualdad da la cota de Cramér-Rao y entre qué variables?**
  Respuesta: Cauchy-Schwarz entre el estimador $T$ y el *score* $U$, cuya covarianza es $\tau'(\theta)$ y cuya varianza es $nI(\theta)$.
- **¿Cuándo se alcanza la cota?**
  Respuesta: Cuando el *score* es lineal en $T$, es decir, en una familia exponencial de un parámetro y solo para la media de su estadístico natural.
- **¿Por qué la uniforme $(0,\theta)$ tiene estimadores con varianza menor que $\theta^2/n$?**
  Respuesta: Porque su soporte depende de $\theta$: no se puede derivar bajo la integral y la cota no se aplica.
- **¿El EMV de la tasa exponencial es eficiente?**
  Respuesta: No con $n$ fijo (es sesgado), pero sí asintóticamente: su varianza dividida por la cota tiende a 1.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Basu y cómo demuestra la independencia de $\bar X$ y $S^2$ en la normal sin calcular ninguna distribución?
   Pista: busca «Basu's theorem ancillary complete sufficient».
2. ¿Qué es la cota de Bhattacharyya y cómo mejora la de Cramér-Rao cuando ningún insesgado la alcanza?
   Pista: busca «Bhattacharyya bound higher order derivatives».
3. ¿Qué cota inferior de la varianza vale para la uniforme $(0,\theta)$, sin derivar bajo la integral?
   Pista: busca «Chapman-Robbins bound» o «Hammersley-Chapman-Robbins».
4. ¿Qué es un estimador admisible y por qué el de James-Stein muestra que la media no lo es en dimensión 3 o más?
   Pista: busca «Stein's paradox admissibility shrinkage».
5. ¿Qué es la cota de Cramér-Rao bayesiana o de van Trees, y para qué se usa en procesamiento de señales?
   Pista: busca «van Trees inequality Bayesian Cramér-Rao».
6. ¿Qué es un diseño D-óptimo y cómo se calcula con la matriz de información?
   Pista: busca «D-optimal design Fisher information determinant».

## Para saber más

### Para saber más

- [Rao–Blackwell theorem](https://en.wikipedia.org/wiki/Rao%E2%80%93Blackwell_theorem) · enunciado, demostración y ejemplos, en inglés
- [Lehmann–Scheffé theorem](https://en.wikipedia.org/wiki/Lehmann%E2%80%93Scheff%C3%A9_theorem) · el teorema y su relación con la completitud, en inglés
- [Cramér–Rao bound](https://en.wikipedia.org/wiki/Cram%C3%A9r%E2%80%93Rao_bound) · la cota, sus condiciones, el caso vectorial y la historia, en inglés
- [Fisher information](https://en.wikipedia.org/wiki/Fisher_information) · definiciones, reparametrización y la matriz de información, en inglés
- [Hodges' estimator](https://en.wikipedia.org/wiki/Hodges%27_estimator) · el ejemplo de supereficiencia y por qué no contradice la teoría, en inglés
- [C. R. Rao en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Rao/) · biografía del autor de la cota y del teorema de Rao-Blackwell, en inglés
- [Generalized Linear Models en statsmodels](https://www.statsmodels.org/stable/glm.html) · el ajuste por scoring de Fisher y los errores estándar que salen de la información, en inglés
