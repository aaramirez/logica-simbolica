---
titulo: "Corrección, completitud y los límites de la lógica"
curso: "Lógica simbólica"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Corrección, completitud y los límites de la lógica

*Hay dos maneras de saber que algo se sigue: demostrarlo con reglas (⊢) o comprobar que vale en todos los modelos (⊨). Este capítulo demuestra que en primer orden coinciden, con la construcción de Henkin, y saca las consecuencias: compacidad, modelos no estándar, Löwenheim-Skolem. Después muestra lo que queda fuera: la validez no se puede decidir con un algoritmo y la aritmética tiene verdades que ninguna teoría razonable demuestra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html.

El material de Computación está en proceso de curado: puede tener errores.

## Corrección: lo que se demuestra es válido

Los capítulos 3 y 4 construyeron un juego de reglas, la deducción natural, para escribir demostraciones: $\Gamma\vdash\varphi$ dice que hay una derivación de $\varphi$ cuyos supuestos abiertos están en $\Gamma$. El capítulo 5 definió otra cosa, la consecuencia lógica: $\Gamma\models\varphi$ dice que $\varphi$ es verdadera en todo modelo de $\Gamma$. La primera es **sintaxis**, un juego con símbolos que una computadora revisa sin entender nada. La segunda es **semántica**, y habla de todas las estructuras posibles, también las infinitas. Este capítulo trata del puente entre las dos.

> **Imagínalo así.** Una calculadora de bolsillo manipula dígitos con reglas fijas; nunca «ve» cantidades. Confiamos en ella por dos garantías: que cada resultado que muestra es el correcto (no se equivoca) y que puede calcular cualquier suma que le pidamos (no se queda corta). La corrección y la completitud son esas dos garantías para las reglas de la lógica: no demuestran nada falso, y no les falta nada verdadero.

Para fórmulas con variables libres, $\Gamma\models\varphi$ quiere decir que para toda estructura $\mathcal M$ y toda asignación $s$, si $\mathcal M\models\gamma[s]$ para cada $\gamma\in\Gamma$, entonces $\mathcal M\models\varphi[s]$.

**Teorema 6.1** (teorema de corrección). Si $\Gamma\vdash\varphi$, entonces $\Gamma\models\varphi$.

La **corrección** (*soundness*) se demuestra por inducción sobre la derivación: se muestra que cada regla convierte consecuencias lógicas en consecuencias lógicas. Para la parte proposicional, la comprobación es la misma que en el capítulo 3, una fila de la tabla a la vez; lo nuevo son los cuantificadores.

**Demostración · [Teorema 6.1](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-correccion).** Por inducción sobre la altura de la derivación de $\varphi$ desde $\Gamma$, probamos que toda estructura $\mathcal M$ y asignación $s$ que satisfacen los supuestos abiertos satisfacen $\varphi$.

*Supuesto.* Si la derivación es solo $\varphi$, con $\varphi\in\Gamma$, es inmediato.

*Conectivos.* Cada regla proposicional se verifica con la cláusula de Tarski del conectivo. Por ejemplo, en $\to\mathrm{I}$, si toda $(\mathcal M,s)$ que satisface $\Gamma\cup\{\psi\}$ satisface $\chi$, entonces toda $(\mathcal M,s)$ que satisface $\Gamma$ o falla en $\psi$ o satisface $\chi$, es decir, satisface $\psi\to\chi$.

*$\forall\mathrm{E}$.* Si $\Gamma\models\forall x\,\varphi$ y $(\mathcal M,s)$ satisface $\Gamma$, entonces $\mathcal M\models\varphi[s[x\mapsto d]]$ para todo $d$, en particular para $d=t^{\mathcal M}[s]$. Por el lema de sustitución del capítulo 5, eso es $\mathcal M\models\varphi[t/x]\,[s]$.

*$\exists\mathrm{I}$.* Si $\mathcal M\models\varphi[t/x]\,[s]$, por el lema de sustitución $\mathcal M\models\varphi[s[x\mapsto t^{\mathcal M}[s]]]$, y $t^{\mathcal M}[s]$ es el testigo de $\exists x\,\varphi$.

*$\forall\mathrm{I}$.* Por hipótesis inductiva, $\Gamma'\models\varphi[y/x]$, donde $\Gamma'\subseteq\Gamma$ son los supuestos abiertos y $y$ no es libre en $\Gamma'$ ni en $\forall x\,\varphi$. Sea $(\mathcal M,s)$ que satisface $\Gamma'$ y sea $d\in M$. Como $y$ no es libre en $\Gamma'$, por el lema de coincidencia $s[y\mapsto d]$ también satisface $\Gamma'$, así que $\mathcal M\models\varphi[y/x]\,[s[y\mapsto d]]$. Por el lema de sustitución, $\mathcal M\models\varphi\,[s[y\mapsto d][x\mapsto d]]$, y como $y$ no es libre en $\forall x\,\varphi$, por coincidencia, $\mathcal M\models\varphi[s[x\mapsto d]]$. Valiendo para todo $d$, $\mathcal M\models\forall x\,\varphi\,[s]$.

*$\exists\mathrm{E}$.* Tenemos $\Gamma\models\exists x\,\varphi$ y $\Gamma\cup\{\varphi[y/x]\}\models\chi$, con $y$ no libre en $\Gamma$, en $\exists x\,\varphi$ ni en $\chi$. Sea $(\mathcal M,s)$ que satisface $\Gamma$. Hay un testigo $d$ con $\mathcal M\models\varphi[s[x\mapsto d]]$. La asignación $s'=s[y\mapsto d]$ satisface $\Gamma$ (coincidencia) y $\varphi[y/x]$ (sustitución, más coincidencia porque $y$ no es libre en $\exists x\,\varphi$). Por hipótesis, $\mathcal M\models\chi[s']$, y como $y$ no es libre en $\chi$, $\mathcal M\models\chi[s]$. $\square$

∎

Las condiciones sobre las variables nuevas del capítulo 4 aparecieron en la demostración justo donde se usó el lema de coincidencia: sin ellas, el teorema sería falso. La corrección tiene un uso práctico inmediato: **un contramodelo demuestra que algo no se puede demostrar**. Si hubiera una derivación de $\forall y\,\exists x\,R(x,y)\vdash\exists x\,\forall y\,R(x,y)$, la conclusión sería verdadera en todo modelo de la premisa, y la ronda de la junta muestra que no lo es.

## El teorema de completitud de Gödel con la construcción de Henkin

La dirección inversa es la difícil: si $\varphi$ es verdadera en *todas* las estructuras, ¿existe una derivación? David Hilbert y Wilhelm Ackermann plantearon la pregunta en 1928, y Kurt Gödel la respondió en su tesis doctoral de 1929, publicada en 1930. La demostración que se enseña hoy es la de Leon Henkin, de 1949, y tiene una idea muy bella: si un conjunto de fórmulas no lleva a contradicción, se construye un modelo **con las propias fórmulas como materia prima**.

**Teorema 6.2** (teorema de completitud (Gödel, 1929)). Sea $\sigma$ una signatura numerable. Si $\Gamma\models\varphi$, entonces $\Gamma\vdash\varphi$. Equivalentemente: todo conjunto de enunciados **consistente** (*consistent*), es decir, del que no se deriva $\bot$, tiene un modelo.

Las dos formas son equivalentes: si $\Gamma\not\vdash\varphi$, entonces $\Gamma\cup\{\neg\varphi\}$ es consistente (si derivara $\bot$, por reducción al absurdo $\Gamma\vdash\varphi$); un modelo de ese conjunto es un contramodelo de $\Gamma\models\varphi$. Demostramos la segunda forma en cuatro pasos. Para simplificar, trabajamos con enunciados.

*Diagrama: **La construcción de Henkin.** Un flujo de cuatro etapas, de izquierda a derecha. (1) $\Gamma$ consistente. (2) Testigos: por cada $\exists x\,\varphi$ se agrega una constante nueva $c_\varphi$ y el axioma $\exists x\,\varphi\to\varphi[c_\varphi/x]$. (3) Lindenbaum: se recorren todos los enunciados y se agrega cada uno o su negación, sin perder la consistencia, hasta un conjunto $\Delta$ maximal. (4) El modelo de términos: el dominio son los términos cerrados, y $P(t)$ es verdadera si $P(t)\in\Delta$. Debajo, la promesa que une las etapas: «φ es verdadera en el modelo si y solo si φ está en Δ».* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-1))

**Paso 1: testigos.** El problema de construir un modelo con símbolos es que $\Gamma$ puede afirmar $\exists x\,\neg\mathrm{Cab}(x)$ sin nombrar a nadie. Henkin le da un nombre a cada existencial.

**Lema 6.3** (agregar un testigo conserva la consistencia). Si $\Gamma$ es consistente y $c$ es una constante que no aparece en $\Gamma$ ni en $\varphi$, entonces $\Gamma\cup\{\exists x\,\varphi\to\varphi[c/x]\}$ es consistente.

**Demostración · [Lema 6.3](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-testigo).** Supongamos que $\Gamma\cup\{\exists x\,\varphi\to\varphi[c/x]\}\vdash\bot$. Por reducción al absurdo, $\Gamma\vdash\neg(\exists x\,\varphi\to\varphi[c/x])$, y de ahí, por reglas proposicionales, $\Gamma\vdash\exists x\,\varphi$ y $\Gamma\vdash\neg\varphi[c/x]$. Como $c$ no aparece en $\Gamma$, en la derivación de $\neg\varphi[c/x]$ podemos cambiar $c$ por una variable $y$ que no aparezca en ella, y sigue siendo una derivación correcta desde $\Gamma$: $\Gamma\vdash\neg\varphi[y/x]$. Como $y$ no es libre en $\Gamma$, $\forall\mathrm{I}$ da $\Gamma\vdash\forall y\,\neg\varphi[y/x]$, y por De Morgan para cuantificadores (capítulo 4), $\Gamma\vdash\neg\exists x\,\varphi$. Junto con $\Gamma\vdash\exists x\,\varphi$, $\Gamma\vdash\bot$: contradicción. $\square$

∎

Agregar constantes crea enunciados existenciales nuevos que también necesitan testigo. Se repite: $\sigma_0=\sigma$, y $\sigma_{n+1}$ agrega una constante $c_\varphi$ por cada enunciado $\exists x\,\varphi$ de $\sigma_n$. La unión $\sigma_H$ sigue siendo numerable. Se agregan a $\Gamma$ todos los **axiomas de Henkin** $\exists x\,\varphi\to\varphi[c_\varphi/x]$. El conjunto resultante, $\Gamma_H$, es consistente: una derivación de $\bot$ usaría solo un número finito de axiomas de Henkin, y se pueden agregar de a uno, cada vez con una constante que no aparece en los anteriores (los de menor nivel primero), aplicando el [Lema 6.3](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-testigo).

**Paso 2: Lindenbaum.**

**Lema 6.4** (lema de Lindenbaum). Todo conjunto consistente $\Gamma_H$ de enunciados de una signatura numerable está contenido en un conjunto $\Delta$ consistente y **maximal**: para cada enunciado $\psi$, $\psi\in\Delta$ o $\neg\psi\in\Delta$.

**Demostración · [Lema 6.4](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-lindenbaum).** Como la signatura es numerable, los enunciados se pueden listar: $\psi_0,\psi_1,\psi_2,\dots$ Sea $\Delta_0=\Gamma_H$ y $\Delta_{n+1}=\Delta_n\cup\{\psi_n\}$ si eso es consistente, o $\Delta_n\cup\{\neg\psi_n\}$ si no. Cada $\Delta_n$ es consistente: si $\Delta_n\cup\{\psi_n\}$ y $\Delta_n\cup\{\neg\psi_n\}$ fueran ambos inconsistentes, tendríamos $\Delta_n\vdash\neg\psi_n$ y $\Delta_n\vdash\neg\neg\psi_n$, y $\Delta_n$ sería inconsistente. Sea $\Delta=\bigcup_n\Delta_n$. Es maximal por construcción. Es consistente porque una derivación de $\bot$ usa un número finito de supuestos, todos en algún $\Delta_n$. $\square$

∎

Un conjunto maximal consistente se comporta como una lista completa de verdades. Se comprueba sin dificultad que es cerrado por derivación ($\Delta\vdash\psi$ implica $\psi\in\Delta$) y que $\neg\psi\in\Delta$ si y solo si $\psi\notin\Delta$, $\psi\wedge\chi\in\Delta$ si y solo si ambos están, y así con los demás conectivos. Lo que aportan los testigos es la cláusula del existencial: $\exists x\,\varphi\in\Delta$ si y solo si $\varphi[t/x]\in\Delta$ para algún término cerrado $t$. De izquierda a derecha, por el axioma de Henkin, $t=c_\varphi$ sirve. De derecha a izquierda, por $\exists\mathrm{I}$.

**Paso 3: el modelo de términos.** El dominio se fabrica con los términos cerrados de $\sigma_H$. Como $\Delta$ puede decir $\mathsf{alma}=\mathrm{der}(\mathsf{celia})$, se identifican los términos que $\Delta$ declara iguales: $t\sim u$ si $(t=u)\in\Delta$. Las reglas de la igualdad hacen de $\sim$ una equivalencia compatible con funciones y predicados, y el modelo $\mathcal M_\Delta$ es:

$$
M_\Delta=\{[t]: t\ \text{término cerrado}\},\qquad c^{\mathcal M_\Delta}=[c],\qquad f^{\mathcal M_\Delta}([t_1],\dots,[t_n])=[f(t_1,\dots,t_n)],
$$

$$
([t_1],\dots,[t_n])\in P^{\mathcal M_\Delta}\iff P(t_1,\dots,t_n)\in\Delta .
$$

Por inducción sobre términos, el valor de cada término cerrado $t$ en $\mathcal M_\Delta$ es su propia clase, $[t]$.

**Paso 4: el lema de verdad.**

**Lema 6.5** (lema de verdad). Para todo enunciado $\psi$ de $\sigma_H$: $\mathcal M_\Delta\models\psi$ si y solo si $\psi\in\Delta$.

**Demostración · [Lema 6.5](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-verdad).** Por inducción sobre el número de conectivos y cuantificadores de $\psi$. Para atómicas es la definición de $P^{\mathcal M_\Delta}$ (y de $\sim$, para la igualdad). Para los conectivos, se usan las propiedades de $\Delta$: por ejemplo, $\mathcal M_\Delta\models\neg\psi$ si y solo si $\mathcal M_\Delta\not\models\psi$, si y solo si (hipótesis inductiva) $\psi\notin\Delta$, si y solo si $\neg\psi\in\Delta$. Para el existencial:

$$
\begin{aligned}
\mathcal M_\Delta\models\exists x\,\varphi
&\iff \mathcal M_\Delta\models\varphi\,[x\mapsto[t]]\ \text{para algún término cerrado}\ t &&\text{(todo elemento es un } [t])\\
&\iff \mathcal M_\Delta\models\varphi[t/x]\ \text{para algún}\ t &&\text{(lema de sustitución)}\\
&\iff \varphi[t/x]\in\Delta\ \text{para algún}\ t &&\text{(hipótesis inductiva)}\\
&\iff \exists x\,\varphi\in\Delta &&\text{(testigos de Henkin).}
\end{aligned}
$$

El universal se reduce al existencial con $\forall x\,\varphi\leftrightarrow\neg\exists x\,\neg\varphi$. $\square$

∎

Como $\Gamma\subseteq\Delta$, el lema de verdad da $\mathcal M_\Delta\models\Gamma$, y olvidando las constantes nuevas queda una $\sigma$-estructura que es modelo de $\Gamma$. Eso termina la demostración del teorema de completitud. $\square$

*Diagrama: **El puente entre ⊢ y ⊨.** Dos orillas. A la izquierda, la sintaxis: $\Gamma\vdash\varphi$, con un árbol de derivación pequeño, finito, que una computadora revisa. A la derecha, la semántica: $\Gamma\models\varphi$, con una nube de estructuras, finitas e infinitas, todas con ✓. De izquierda a derecha, la flecha de la corrección («lo demostrado es válido»); de derecha a izquierda, la de la completitud («lo válido se demuestra», Gödel 1929, Henkin 1949). Debajo de cada flecha, su herramienta: inducción sobre derivaciones; el modelo de términos.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-2))

> **Laboratorio interactivo: El puente entre ⊢ y ⊨**
>
> Elige una fórmula de la lista. Si es válida, el laboratorio construye su demostración en deducción natural línea a línea, con el botón «Siguiente paso», y dice qué regla se usó y qué condición se revisó. Si no es válida, dibuja el contramodelo y evalúa la fórmula en él. En todos los casos, la lectura recuerda qué teorema garantiza que no existe la otra cosa: un contramodelo de una fórmula demostrada (corrección) o una demostración de una fórmula con contramodelo (completitud, leída al revés).
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-lab-1

## Compacidad y sus consecuencias: modelos no estándar

Una derivación es un objeto finito: usa un número finito de premisas. Esa trivialidad, combinada con la completitud, da uno de los resultados más usados de la lógica.

**Teorema 6.6** (teorema de compacidad). Un conjunto de enunciados $\Gamma$ tiene un modelo si y solo si cada subconjunto finito de $\Gamma$ tiene un modelo.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-compacidad).** Si $\Gamma$ tiene un modelo, ese modelo lo es de cada subconjunto. Recíprocamente, si $\Gamma$ no tiene modelo, $\Gamma\models\bot$; por completitud, $\Gamma\vdash\bot$; la derivación usa un subconjunto finito $\Gamma_0\subseteq\Gamma$, así que $\Gamma_0\vdash\bot$; por corrección, $\Gamma_0\models\bot$, y $\Gamma_0$ no tiene modelo. $\square$

∎

Gödel la obtuvo en 1930 para lenguajes numerables, y Anatoli Maltsev la extendió en 1936 a lenguajes de cualquier tamaño. Sus consecuencias muestran lo que el primer orden **no puede** decir.

**Corolario 6.7** (la finitud no es expresable). Si una teoría $T$ tiene modelos finitos de tamaño arbitrariamente grande, tiene un modelo infinito. En consecuencia, ningún conjunto de enunciados tiene como modelos exactamente las estructuras finitas.

**Demostración · [Corolario 6.7](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-finitud).** Sea $\Gamma=T\cup\{\lambda_n:n\ge2\}$, donde $\lambda_n$ dice «hay al menos $n$ elementos» (capítulo 5). Un subconjunto finito de $\Gamma$ contiene solo finitos $\lambda_n$, con $n\le N$; un modelo finito de $T$ con al menos $N$ elementos lo satisface. Por compacidad, $\Gamma$ tiene un modelo, y ese modelo satisface todos los $\lambda_n$: es infinito. Si un conjunto $\Phi$ tuviera como modelos exactamente las estructuras finitas, tendría modelos finitos de todo tamaño y, por lo anterior, uno infinito. $\square$

∎

La consecuencia más famosa es sobre los naturales. Sea $\mathrm{Th}(\mathbb N)$ el conjunto de **todos** los enunciados verdaderos en $\mathbb N$ con $0$, $S$, $+$, $\cdot$ y $<$. Agreguemos una constante nueva $c$ y los infinitos axiomas

$$
c>\overline{0},\quad c>\overline{1},\quad c>\overline{2},\quad\dots,\qquad\text{donde}\ \overline{n}=\underbrace{S(S(\cdots S}_{n}(0)\cdots)).
$$

Cada subconjunto finito tiene modelo: el propio $\mathbb N$, interpretando $c$ como un número mayor que todos los $\overline n$ que aparecen. Por compacidad, hay un modelo $\mathcal N$ de todo el conjunto. En $\mathcal N$ valen todos los enunciados verdaderos de la aritmética y, sin embargo, hay un elemento $c^{\mathcal N}$ mayor que todo natural. Es un **modelo no estándar** (*nonstandard model*) de la aritmética: Thoralf Skolem construyó el primero en 1934.

*Diagrama: **Un modelo no estándar de la aritmética.** Una recta. A la izquierda, los naturales estándar $0,1,2,3,\dots$ como puntos que se alejan hacia la derecha. Después de ellos, sin tocarse, varios segmentos, cada uno una copia de los enteros $\dots,c-1,c,c+1,\dots$, sin primero ni último elemento. Entre dos copias cualesquiera hay otra (las copias están ordenadas como los racionales). Un rótulo: «todo enunciado verdadero en ℕ es verdadero aquí»; otro, señalando $c$: «mayor que todo natural».* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-3))

Como $\mathcal N$ cumple los mismos enunciados que $\mathbb N$, en él todo elemento tiene sucesor y todo elemento distinto de cero tiene antecesor; por eso alrededor de $c$ hay una copia entera de $\mathbb Z$. Un modelo no estándar numerable tiene siempre el orden de $\mathbb N$ seguido de copias de $\mathbb Z$ ordenadas como $\mathbb Q$. Nada de esto contradice a Dedekind, que demostró que los axiomas de Peano en **segundo orden** caracterizan $\mathbb N$ salvo isomorfismo: lo que falla es el primer orden, cuyo esquema de inducción solo habla de conjuntos definibles. La misma idea, aplicada a los reales, le dio a Abraham Robinson en los años 60 el **análisis no estándar** (*nonstandard analysis*), con infinitesimales rigurosos.

> **Laboratorio interactivo: Compacidad en acción**
>
> Agrega los axiomas $c>\overline{0}$, $c>\overline{1}$, $c>\overline{2}$… uno a uno con el botón, o mueve el deslizador para tener los $n$ primeros. La recta muestra un modelo dentro de $\mathbb N$ que sobrevive: $c$ se mueve un paso a la derecha para cumplir el axioma nuevo, y la lectura dice qué valor tiene. Al marcar «todos los axiomas», ningún natural sirve, y el dibujo cambia al modelo no estándar: después de los naturales aparece la copia de $\mathbb Z$ donde vive $c$.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-lab-2

## El teorema de Löwenheim-Skolem

La demostración de Henkin dice algo más que «hay un modelo»: el modelo de términos está hecho con los términos cerrados de una signatura numerable, así que es **numerable** (finito o del tamaño de $\mathbb N$). Eso es, casi sin trabajo extra, la primera mitad del teorema.

**Teorema 6.8** (teorema de Löwenheim-Skolem). Sea $\Gamma$ un conjunto de enunciados de una signatura numerable.

1. (Hacia abajo.) Si $\Gamma$ tiene un modelo, tiene un modelo numerable.
2. (Hacia arriba.) Si $\Gamma$ tiene un modelo infinito, tiene modelos de todo cardinal infinito $\kappa$.

**Demostración · [Teorema 6.8](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-ls).** (1) Si $\Gamma$ tiene modelo, por corrección es consistente, y el modelo de términos de la demostración de completitud es numerable.

(2) Agreguemos $\kappa$ constantes nuevas $c_i$ y los enunciados $c_i\neq c_j$ para $i\neq j$. Un subconjunto finito menciona finitas constantes, y el modelo infinito de $\Gamma$ lo satisface interpretándolas como elementos distintos. Por compacidad, todo el conjunto tiene un modelo, con al menos $\kappa$ elementos. La versión general de la parte (1), para signaturas de tamaño $\kappa$ (la demostración de Henkin con $\kappa$ constantes), da uno de tamaño exactamente $\kappa$. $\square$

∎

Leopold Löwenheim probó la primera parte en 1915, y Skolem la simplificó y generalizó en 1920 y 1922; la versión hacia arriba se debe a Alfred Tarski. El resultado tiene una consecuencia que en su momento pareció un escándalo, la **paradoja de Skolem** (*Skolem's paradox*). La teoría de conjuntos de Zermelo-Fraenkel se escribe en primer orden con una signatura numerable, un solo predicado $\in$, y demuestra que existen conjuntos no numerables, como $\mathbb R$. Si es consistente, por Löwenheim-Skolem tiene un modelo numerable. ¿Cómo puede un modelo numerable contener un conjunto no numerable?

No hay contradicción. «No numerable» significa «no existe una biyección con $\mathbb N$», y dentro del modelo esa biyección no existe; desde afuera, vemos que el «$\mathbb R$ del modelo» tiene solo una cantidad numerable de elementos, y la biyección que lo demuestra no es un elemento del modelo. La numerabilidad es relativa al modelo. La lección es la del capítulo 5, ahora en grande: ninguna teoría de primer orden con un modelo infinito determina su modelo salvo isomorfismo. Los axiomas del orden denso sin extremos, por ejemplo, tienen como modelos a $\mathbb Q$, numerable, y a $\mathbb R$, no numerable, y ningún enunciado de primer orden en el lenguaje de $<$ los distingue.

¿Por qué no usar entonces la lógica de segundo orden, que sí caracteriza $\mathbb N$ y $\mathbb R$? Porque se pierde todo lo anterior: en segundo orden no hay compacidad ni Löwenheim-Skolem, y tampoco hay un sistema de demostración correcto y completo. Per Lindström demostró en 1969 que, en un sentido preciso, la lógica de primer orden es la más fuerte que tiene a la vez compacidad y Löwenheim-Skolem hacia abajo. Sus limitaciones de expresión son el precio de sus buenas propiedades.

## Church y Turing: la validez en primer orden es indecidible (la demostración está en Teoría de la computación)

La completitud dice que toda fórmula válida tiene una demostración. Eso sugiere un algoritmo: dada $\varphi$, buscar una demostración. Las derivaciones se pueden enumerar, de la más corta a la más larga, como se enumeran las cadenas de un alfabeto; revisar que una cadena es una derivación correcta es mecánico. Si $\varphi$ es válida, la búsqueda la encuentra tarde o temprano.

¿Y si no es válida? La búsqueda no termina nunca. Para decidir, haría falta también buscar un contramodelo, pero los contramodelos pueden ser infinitos, como en la última sección del capítulo 5, y esos no se pueden enumerar. Hilbert y Ackermann llamaron a esta pregunta, en 1928, el **problema de la decisión** (*Entscheidungsproblem*): ¿hay un algoritmo que decida si una fórmula de primer orden es válida? La respuesta llegó en 1936, por dos caminos independientes.

**Teorema 6.9** (teorema de Church y Turing (1936)). No existe un algoritmo que, dada una fórmula de primer orden, decida si es válida. Sí existe uno que se detiene y dice «válida» exactamente cuando lo es: la validez es **semidecidible** (*semi-decidable*), o recursivamente enumerable.

Alonzo Church lo demostró con el cálculo lambda y Alan Turing con sus máquinas. La idea de Turing es escribir, para cada máquina $T$ y cada entrada $w$, una fórmula $\varphi_{T,w}$ que es válida si y solo si $T$ se detiene con $w$; si la validez fuera decidible, el problema de la parada también lo sería. La demostración completa, con la reducción y la indecidibilidad de la parada, está en el capítulo de reducciones de [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html); aquí solo importa la frase del patrón: **completo no quiere decir decidible**. Hay un procedimiento que encuentra todas las demostraciones, pero no uno que diga cuándo no hay ninguna. Boris Trakhtenbrot agregó en 1950 un giro: si solo se consideran las estructuras finitas, la validez ni siquiera es semidecidible, y además no hay un sistema de demostración correcto y completo para ella.

*Diagrama: **Qué se puede decidir.** Tres franjas concéntricas de enunciados de primer orden. En el centro, los fragmentos decidibles: la lógica proposicional (tablas de verdad), la lógica monádica (solo predicados de un argumento, Löwenheim 1915), la clase $\exists^*\forall^*$ de Bernays y Schönfinkel y la aritmética de Presburger, sin multiplicación (1929). En la franja siguiente, la validez de primer orden en general: semidecidible, porque las demostraciones se enumeran (completitud). Afuera, lo que no es ni siquiera semidecidible: la validez en estructuras finitas (Trakhtenbrot, 1950) y la verdad en $\mathbb N$ (Gödel, 1931).* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-4))

Los demostradores automáticos viven con esto todos los días. Vampire o E, ante una conjetura, responden «demostrado», «hay contramodelo» o, después del tiempo límite, «no sé». Los solucionadores SMT de la tercera parte usan fragmentos decidibles siempre que pueden: Z3 decide la aritmética lineal, que es parte de la aritmética de Presburger, y la herramienta Ivy restringe a propósito las especificaciones de protocolos distribuidos a la clase de Bernays y Schönfinkel, para que la verificación siempre termine.

## Los teoremas de incompletitud de Gödel, explicados

En 1931, dos años después de la completitud, Gödel publicó un resultado con un nombre casi opuesto. Conviene separar los dos sentidos de «completo». El teorema de 1929 habla de un **sistema de deducción**: demuestra todas las fórmulas válidas, las verdaderas en todos los modelos. El de 1931 habla de una **teoría**: ¿decide cada enunciado, demostrándolo o refutándolo? Una teoría con modelos que no se parecen entre sí, como la de grupos, no es completa, y eso no sorprende a nadie. Lo sorprendente es que la aritmética no se puede completar.

**Teorema 6.10** (primer teorema de incompletitud (Gödel, 1931; Rosser, 1936)). Sea $T$ una teoría consistente, cuyos axiomas se pueden reconocer con un algoritmo y que demuestra los hechos básicos de la aritmética (por ejemplo, la aritmética de Peano del capítulo 5). Entonces hay un enunciado $G_T$ tal que $T\not\vdash G_T$ y $T\not\vdash\neg G_T$.

La demostración completa es larga y técnica; sus ideas caben en tres pasos.

**Aritmetización.** Cada símbolo recibe un número, y cada fórmula, una sucesión de símbolos, recibe un número único, su **número de Gödel** (*Gödel number*) $\ulcorner\varphi\urcorner$. Gödel usó potencias de primos: el $k$-ésimo símbolo es el exponente del $k$-ésimo primo, y la factorización única permite recuperar la fórmula. Una derivación es una sucesión de fórmulas, y también recibe un número. «$d$ es el número de una derivación en $T$ de la fórmula de número $n$» es una relación entre números, calculable con un algoritmo, y Gödel mostró que se puede escribir con una fórmula aritmética $\mathrm{Der}_T(d,n)$. Con ella se define $\mathrm{Prov}_T(n)=\exists d\,\mathrm{Der}_T(d,n)$: «la fórmula de número $n$ es demostrable en $T$».

**Lema diagonal.** Para cada fórmula $\psi(x)$ con una variable libre hay un enunciado $\delta$ tal que $T\vdash\delta\leftrightarrow\psi(\overline{\ulcorner\delta\urcorner})$. Es un enunciado que dice de sí mismo «tengo la propiedad $\psi$». No hay trampa: es el mismo truco con que un programa imprime su propio código, como en la práctica de esta sección, y su versión para programas es el teorema de recursión de Kleene.

**El enunciado de Gödel.** Se aplica el lema diagonal a $\neg\mathrm{Prov}_T(x)$: queda un $G_T$ con

$$
T\vdash G_T\leftrightarrow\neg\mathrm{Prov}_T(\overline{\ulcorner G_T\urcorner}),
$$

un enunciado que dice «yo no soy demostrable en $T$». Si $T$ demostrara $G_T$, habría una derivación con algún número $d$; como $\mathrm{Der}_T$ representa fielmente la relación, $T\vdash\mathrm{Der}_T(\overline d,\overline{\ulcorner G_T\urcorner})$, de ahí $T\vdash\mathrm{Prov}_T(\overline{\ulcorner G_T\urcorner})$, y por la equivalencia, $T\vdash\neg G_T$: $T$ sería inconsistente. Así que $T\not\vdash G_T$. Que tampoco demuestre $\neg G_T$ necesitaba en 1931 una hipótesis algo más fuerte que la consistencia, la $\omega$-consistencia; John Barkley Rosser la eliminó en 1936 con un enunciado un poco más astuto: «si hay una demostración de mí, hay una más corta de mi negación».

*Diagrama: **La construcción del enunciado de Gödel.** Tres cajas en fila. (1) Aritmetización: una fórmula, $0=0$, se convierte en el número $2^1\cdot3^5\cdot5^1=2430$, y una derivación en otro número. (2) $\mathrm{Prov}_T(x)$: una fórmula de la aritmética que dice «$x$ es el número de algo demostrable». (3) Lema diagonal: una flecha que sale de $G$ y vuelve a $G$, con el rótulo «$G\leftrightarrow\neg\mathrm{Prov}_T(\ulcorner G\urcorner)$». Debajo, las dos ramas: si $T\vdash G$, $T$ es inconsistente; si $T$ es consistente, $G$ no se demuestra, y entonces lo que dice $G$ es verdad.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-5))

Lo que dice $G_T$ es verdad en $\mathbb N$: efectivamente no es demostrable. Así que hay enunciados **verdaderos en $\mathbb N$ y no demostrables en $T$**. Agregar $G_T$ como axioma no arregla nada: la teoría nueva cumple las mismas hipótesis y tiene su propio enunciado de Gödel. Y ¿cómo encaja con la completitud? Si $T\not\vdash G_T$, por completitud hay un modelo de $T$ donde $G_T$ es falso. Ese modelo no puede ser $\mathbb N$: es uno no estándar, en el que hay un elemento que «es» el número de una derivación de $G_T$, aunque no corresponde a ninguna derivación real, porque es un número infinito.

**Teorema 6.11** (segundo teorema de incompletitud). Si $T$ cumple las hipótesis del primer teorema, y $\mathrm{Con}_T$ es el enunciado aritmético «$\neg\mathrm{Prov}_T(\overline{\ulcorner 0=1\urcorner})$», entonces $T\not\vdash\mathrm{Con}_T$: una teoría así no demuestra su propia consistencia.

La idea es que el argumento anterior, «si $T$ es consistente, $G_T$ no es demostrable», se puede formalizar dentro de $T$, y da $T\vdash\mathrm{Con}_T\to G_T$. Si $T$ demostrara $\mathrm{Con}_T$, demostraría $G_T$. El programa de Hilbert, que buscaba demostrar la consistencia de la matemática con métodos finitarios, quedó herido de muerte. Gerhard Gentzen demostró en 1936 la consistencia de la aritmética de Peano, pero con un principio que la propia aritmética no demuestra: la inducción transfinita hasta el ordinal $\varepsilon_0$.

Durante décadas, el enunciado de Gödel pareció una curiosidad artificial. Hoy se conocen enunciados naturales que la aritmética de Peano no decide: el teorema de Goodstein, sobre unas sucesiones que crecen muchísimo antes de bajar a cero, demostrado en 1944 con ordinales y probado independiente de PA por Laurence Kirby y Jeff Paris en 1982; y una variante del teorema de Ramsey, de Paris y Leo Harrington, de 1977. La relación de la incompletitud con la indecidibilidad del problema de la parada se desarrolla en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html): si la verdad aritmética se pudiera enumerar con un algoritmo, se podría decidir si una máquina se detiene.

### Práctica (en la terminal): Fórmulas que son números y un programa que se nombra a sí mismo

Vas a programar la numeración de Gödel con potencias de primos, codificar y decodificar fórmulas de la aritmética, y correr un programa que imprime su propio código: la autorreferencia del lema diagonal, sin trampa. Entra a la carpeta `logica` del curso y activa el entorno, como en el capítulo 1 (`cd` y `activate`).

1. Guarda este programa como `godel.py`:

```
"""Numeración de Gödel: cada fórmula es un número, y un programa puede hablar de sí mismo.

Sin bibliotecas. Uso: python godel.py
"""
SIMBOLOS = "0S+*=()~&|>Ax yz"          # ~ no, & y, | o, > implica, A para todo; x, y, z variables
CODIGO = {c: i + 1 for i, c in enumerate(SIMBOLOS)}

def primos():
    n = 2
    while True:
        if all(n % p for p in range(2, int(n ** 0.5) + 1)):
            yield n
        n += 1

def numero(formula):
    """⌜φ⌝ = 2^c1 · 3^c2 · 5^c3 · ...: el k-ésimo primo elevado al código del k-ésimo símbolo."""
    g = 1
    for p, c in zip(primos(), formula):
        g *= p ** CODIGO[c]
    return g

def formula(g):
    """Decodifica: la factorización en primos es única, así que el número guarda la fórmula entera."""
    letras = []
    for p in primos():
        if g == 1:
            return "".join(letras)
        e = 0
        while g % p == 0:
            g //= p
            e += 1
        letras.append(SIMBOLOS[e - 1])

for f in ["0=0", "S0=S0", "Ax(x+0=x)"]:
    g = numero(f)
    print(f"{f:10} -> {len(str(g)):3} cifras, empieza con {str(g)[:20]}... -> {formula(g)}")

# Autorreferencia sin trampa: un programa que imprime su propio código (el lema diagonal en miniatura)
s = 's = %r\nprint(s %% s)'
print("--- programa autorreferente ---")
print(s % s)
```

2. Córrelo:

```
# Windows
python godel.py

# macOS y Linux
python3 godel.py
```

3. Copia las dos líneas que aparecen después de «programa autorreferente» en un archivo `yo.py` y córrelo con `python yo.py`. Después agrega a `SIMBOLOS` el símbolo `E` (existe) y codifica `Ex(x=S0)`.

**Qué observar:** `0=0` tiene el número $2^1\cdot3^5\cdot5^1=2430$, y `Ax(x+0=x)`, de nueve símbolos, ya tiene 62 cifras: los números de Gödel crecen muy rápido, pero nadie necesita escribirlos, solo saber que existen y que se calculan. Cada número vuelve a su fórmula, porque la factorización en primos es única. `yo.py` imprime exactamente su propio código: no lee su archivo, lo reconstruye a partir de una plantilla que se aplica a sí misma, `s % s`. El lema diagonal hace lo mismo con fórmulas, y $\mathrm{Prov}_T$ es la plantilla.

> **Un caso real.** **Una auditoría de un protocolo que se detuvo en «no sé».** Un equipo que verifica un protocolo de consenso para una base de datos distribuida escribe sus invariantes en primer orden con cuantificadores sobre nodos y mensajes, y los entrega a un solucionador SMT. Para la mayoría de las propiedades responde en segundos: demostrada, o un contraejemplo con tres nodos. Para una, se queda en «desconocido» después de horas. No es una falla de la herramienta: con cuantificadores alternados, la validez es indecidible, y el solucionador no tiene garantía de terminar. La salida habitual, la que siguen herramientas como Ivy, es reescribir la especificación dentro de un fragmento decidible, por ejemplo sin alternancias $\forall\exists$ que generen términos sin fin, o aportar a mano el invariante inductivo. Saber dónde está la frontera entre lo decidible y lo semidecidible ahorra días de espera.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Usa la corrección para demostrar que $\exists x\,P(x)\wedge\exists x\,Q(x)\not\vdash\exists x\,(P(x)\wedge Q(x))$.

**Pista.** Basta un contramodelo; el capítulo 5 tiene uno.

**Solución.** Si hubiera una derivación, por corrección la conclusión sería verdadera en todo modelo de la premisa. En el dominio $\{0,1\}$ con $P=\{1\}$ y $Q=\{0\}$ la premisa es verdadera y la conclusión falsa. Luego no hay derivación.

**Ejercicio 6.2** ★★☆. Usa la compacidad para mostrar que no hay un conjunto de enunciados, en la signatura de los grafos (un predicado binario $E$ simétrico e irreflexivo), cuyos modelos sean exactamente los grafos conexos.

**Pista.** Agrega dos constantes $a$ y $b$ y los enunciados «no hay camino de largo $n$ entre $a$ y $b$», uno por cada $n$.

**Solución.** Supongamos que $\Phi$ define la conexidad. Sea $\Gamma=\Phi\cup\{\neg\pi_n(a,b):n\ge1\}$, donde $\pi_n(a,b)$ dice «hay un camino de largo $n$ de $a$ a $b$» (con $n-1$ existenciales intermedios). Un subconjunto finito, con $n\le N$, tiene como modelo un camino de largo $N+1$ con $a$ y $b$ en los extremos: es conexo y no hay camino de largo $\le N$ entre ellos. Por compacidad, $\Gamma$ tiene un modelo; es conexo (satisface $\Phi$), pero entre $a$ y $b$ no hay camino de ningún largo: contradicción.

**Ejercicio 6.3** ★★☆. Explica por qué la demostración de completitud no da un algoritmo para decidir la validez, aunque cada paso parece mecánico.

**Pista.** Mira el lema de Lindenbaum: ¿qué hay que saber en cada paso?

**Solución.** En cada paso, Lindenbaum pregunta si $\Delta_n\cup\{\psi_n\}$ es consistente, es decir, si no se deriva $\bot$. Eso es decidir la no derivabilidad, que es tan indecidible como la validez. La construcción es matemáticamente correcta (cada pregunta tiene respuesta), pero no es un algoritmo.

**Ejercicio 6.4** ★★★. Demuestra que si $T$ tiene un modelo infinito, hay un modelo de $T$ con un elemento que no es el valor de ningún término cerrado de la signatura.

**Pista.** Agrega una constante $c$ y los enunciados $c\neq t$ para cada término cerrado $t$.

**Solución.** Sea $\Gamma=T\cup\{c\neq t: t\ \text{término cerrado de}\ \sigma\}$. Un subconjunto finito menciona finitos términos $t_1,\dots,t_k$; en el modelo infinito de $T$, sus valores son a lo más $k$ elementos, y se interpreta $c$ como otro elemento. Por compacidad, $\Gamma$ tiene un modelo, y en él $c$ es distinto del valor de cada término cerrado de $\sigma$.

**Ejercicio 6.5** ★★★. Sea $T$ la aritmética de Peano, supuesta consistente. Explica por qué $T\cup\{\neg G_T\}$ es consistente y por qué sus modelos no pueden ser $\mathbb N$.

**Pista.** Si $T\cup\{\neg G_T\}$ fuera inconsistente, ¿qué demostraría $T$?

**Solución.** Si $T\cup\{\neg G_T\}\vdash\bot$, por reducción al absurdo $T\vdash G_T$, lo que contradice el primer teorema. Así que es consistente y, por completitud, tiene un modelo $\mathcal M$. En $\mathcal M$ vale $\neg G_T$, que equivale a $\mathrm{Prov}_T(\overline{\ulcorner G_T\urcorner})$: hay un elemento que satisface $\mathrm{Der}_T(d,\overline{\ulcorner G_T\urcorner})$. Si $\mathcal M$ fuera $\mathbb N$, ese $d$ sería el número de una derivación real de $G_T$, imposible. Luego $\mathcal M$ es no estándar y $d$ es un número infinito.

## Con la IA

### Prompt para la IA: Las dos completitudes

```
Explícame con un ejemplo concreto la diferencia entre el teorema de completitud de 1929 y el de incompletitud de 1931. Usa la teoría de grupos para el primero y la aritmética de Peano para el segundo, y termina con una pregunta para comprobar que entendí la diferencia; no me des la respuesta hasta que conteste.
```

### Prompt para la IA: Revisar una aplicación de la compacidad

```
Te paso un argumento por compacidad para mostrar que una propiedad no es expresable en primer orden. Revisa que cada subconjunto finito tenga modelo de verdad, que el modelo final contradiga la propiedad y que no haya confundido «finitamente satisfacible» con «satisfacible».
```

## La idea clave

En primer orden, lo demostrable y lo válido coinciden: la corrección dice que las reglas no demuestran nada falso, y la completitud de Gödel, con el modelo de términos de Henkin, que no les falta nada. De ahí salen la compacidad y Löwenheim-Skolem, que muestran lo que el primer orden no puede fijar: la finitud, los naturales salvo isomorfismo, el tamaño de los modelos. Pero completo no quiere decir decidible: todo lo válido se demuestra, pero no hay un algoritmo que siempre responda (Church y Turing), y ninguna teoría razonable de la aritmética demuestra todas sus verdades (Gödel, 1931).

## Pruébate

### Pruébate

- **¿Qué dice la corrección y para qué sirve un contramodelo con ella?**
  Respuesta: Que todo lo demostrable es válido; por eso un contramodelo prueba que algo no se puede demostrar.
- **¿Para qué agrega Henkin constantes nuevas?**
  Respuesta: Para que cada enunciado existencial tenga un testigo con nombre; así el modelo hecho de términos cerrados satisface los existenciales.
- **¿Por qué la compacidad es consecuencia de la completitud?**
  Respuesta: Porque una derivación de $\bot$ usa solo finitas premisas: si $\Gamma$ no tiene modelo, algún subconjunto finito ya es inconsistente, y por corrección no tiene modelo.
- **¿Qué es un modelo no estándar de la aritmética?**
  Respuesta: Un modelo de todos los enunciados verdaderos en $\mathbb N$ que tiene elementos mayores que todo natural; existe por compacidad.
- **¿Qué diferencia hay entre semidecidible y decidible para la validez?**
  Respuesta: Semidecidible: hay un algoritmo que dice «válida» cuando lo es, pero puede no terminar cuando no lo es. Decidible: siempre termina con la respuesta correcta.
- **¿Qué dice el enunciado de Gödel $G_T$ y por qué es verdadero?**
  Respuesta: Dice «no soy demostrable en $T$»; si $T$ es consistente, efectivamente no lo es, así que lo que dice es cierto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Lindström y por qué se lo considera una caracterización de la lógica de primer orden?
   Pista: busca «Lindström theorem 1969 compactness Löwenheim-Skolem».
2. ¿Qué es la $\omega$-consistencia y qué truco usó Rosser para no necesitarla?
   Pista: busca «Rosser trick omega-consistency».
3. ¿Qué son las sucesiones de Goodstein y por qué su terminación necesita ordinales?
   Pista: busca «Goodstein sequence hereditary base notation epsilon zero».
4. ¿Qué es la hipótesis del continuo y qué tiene que ver con la independencia que demostraron Gödel (1938) y Cohen (1963)?
   Pista: busca «continuum hypothesis independence forcing Cohen».
5. ¿Qué es la aritmética de Presburger, quién la decidió en 1929 y cuánto cuesta decidirla?
   Pista: busca «Presburger arithmetic decision procedure doubly exponential Fischer Rabin».

## Para saber más

### Para saber más

- [Gödel's Incompleteness Theorems](https://plato.stanford.edu/entries/goedel-incompleteness/) · la entrada de la Enciclopedia de Filosofía de Stanford, con las ideas de la demostración y sus malentendidos, en inglés
- [Kurt Gödel](https://plato.stanford.edu/entries/goedel/) · la vida y la obra de Gödel, incluida la completitud de 1929, en inglés
- [Sets, Logic, Computation](https://builds.openlogicproject.org/) · libro abierto del Open Logic Project con la demostración de Henkin, compacidad y Löwenheim-Skolem completas, en inglés
- [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html) · el curso de esta biblioteca donde se demuestran la indecidibilidad de la parada y la de la validez
