---
titulo: "Verificación de modelos"
curso: "Lógica simbólica"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Verificación de modelos

*El capítulo 11 dio el idioma para decir cómo debe comportarse un sistema: nunca dos verdes, toda solicitud se atiende. Este capítulo da las máquinas que lo comprueban solas. Un verificador de modelos recorre todos los estados de un sistema, el semáforo del cruce de Centro o un algoritmo de exclusión mutua, y responde con un sí o con la ejecución exacta que rompe la propiedad. El enemigo es el número de estados, y la mitad del capítulo trata de las ideas que lo domaron: diagramas de decisión binaria y verificación acotada con SAT.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El sistema como estructura de Kripke

Una demostración a mano, como las de la lógica de Hoare del capítulo 10, necesita que alguien encuentre el invariante. La **verificación de modelos** (*model checking*) toma otro camino: si el sistema tiene un número finito de estados, se pueden recorrer todos. La idea la propusieron, de forma independiente, Edmund Clarke y Allen Emerson en Estados Unidos (1981) y Jean-Pierre Queille y Joseph Sifakis en Francia (1982). Los tres primeros recibieron por ella el premio Turing de 2007.

> **Imagínalo así.** Para saber si un laberinto tiene salida, se puede razonar sobre su forma o se puede recorrer cada pasillo marcando los que ya se visitaron. Lo segundo es tedioso para una persona, pero una computadora lo hace sin aburrirse, y si encuentra la salida (o la trampa) puede decir exactamente por dónde se llega. Un verificador de modelos es ese recorrido exhaustivo, con la fórmula del capítulo 11 como lista de lo que hay que buscar.

**Definición 12.1** (estructura de Kripke de un sistema). Una **estructura de Kripke** (*Kripke structure*) es $K = (S, S_0, R, L)$, con $S$ un conjunto finito de estados, $S_0 \subseteq S$ los estados iniciales, $R \subseteq S \times S$ una relación de transición **total** (todo estado tiene al menos un sucesor) y $L : S \to \mathcal{P}(\mathrm{Prop})$ la función que dice qué variables valen en cada estado. Un **camino** es una sucesión infinita $s_0 s_1 \cdots$ con $s_i R s_{i+1}$. El problema de verificación de modelos es decidir si $K, s \models \varphi$ para todo $s \in S_0$.

Es el modelo de Kripke del capítulo 11 con los mundos convertidos en estados del sistema. Un estado es una foto de todas las variables; una transición, un paso atómico. El semáforo del cruce de Centro de la práctica del capítulo 11 tiene dos variables, `ns` y `eo`, cada una en rojo, verde o amarillo. De las nueve combinaciones, desde el estado inicial (rojo, rojo) se alcanzan cinco: los dos en rojo, una dirección en verde o en amarillo con la otra en rojo. Una dirección solo pasa a verde si las dos están en rojo.

*Diagrama: **El semáforo del cruce de Centro como estructura de Kripke.** Cada caja es un estado (la luz norte-sur y la este-oeste); la flecha corta marcada «inicio» señala el estado inicial. Desde (rojo, rojo) el controlador puede abrir cualquiera de las dos direcciones; cada una recorre verde, amarillo y rojo y vuelve al centro. Los cinco estados alcanzables cumplen $\lnot(ns_v \land eo_v)$. A la derecha, en gris, el estado (verde, verde), que sí se alcanza si se quita la condición «la otra está en rojo» de una de las transiciones: la flecha punteada.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-1))

Un programa concurrente se modela igual. El **algoritmo de Peterson** (1981) garantiza que dos procesos no entren a la vez a su **sección crítica** (*critical section*) usando tres variables compartidas: una bandera por proceso, que dice «quiero entrar», y un turno, que dice quién cede. El proceso $i$ (con $j$ el otro) hace:

```
bandera[i] := verdadero
turno := j
esperar hasta que (no bandera[j]) o (turno = i)
-- sección crítica --
bandera[i] := falso
```

Cada proceso tiene cinco posiciones en su código (afuera, levantando la bandera, cediendo el turno, esperando y adentro), y el estado global es el par de posiciones más las tres variables. Hay $5 \cdot 5 \cdot 2 \cdot 2 \cdot 2 = 200$ combinaciones, de las que se alcanzan 34. La propiedad de seguridad es $\mathbf{AG}\,\lnot(cs_0 \land cs_1)$: nunca los dos adentro.

> **Laboratorio interactivo: Exclusión mutua: verifica el algoritmo de Peterson y versiones con errores, y mira el contraejemplo animado**
>
> Elige una versión del algoritmo. El laboratorio explora todos los estados alcanzables a lo ancho, como un verificador de modelos, y dice cuántos son, si alguno viola la exclusión mutua y si alguno queda bloqueado. Si hay un error, la traza más corta aparece paso a paso: avanza con «Paso» y mira qué proceso se mueve y cómo cambian las variables. Prueba invertir el orden de las dos primeras líneas: ¿por qué importa?
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-lab-1

## El algoritmo de etiquetado para CTL

Para CTL, el algoritmo de Clarke, Emerson y Sistla (1986) calcula, para cada subfórmula, el conjunto de estados donde vale, desde las más chicas hacia afuera. Por la definición del capítulo 11 bastan tres operadores temporales, $\mathbf{EX}$, $\mathbf{EU}$ y $\mathbf{EG}$, porque los demás se escriben con ellos. Sea $\mathrm{Sat}(\varphi) = \{s \in S : K, s \models \varphi\}$ y sea $\mathrm{Pre}(T) = \{s : \text{existe } t \in T \text{ con } sRt\}$ el conjunto de predecesores.

$$
\mathrm{Sat}(\mathbf{EX}\varphi) = \mathrm{Pre}(\mathrm{Sat}(\varphi)).\tag{12.1}
$$

$$
\mathrm{Sat}(\mathbf{E}[\varphi\,\mathbf{U}\,\psi]) = \text{el menor } Z \text{ con } Z = \mathrm{Sat}(\psi) \cup (\mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z)).\tag{12.2}
$$

$$
\mathrm{Sat}(\mathbf{EG}\varphi) = \text{el mayor } Z \text{ con } Z = \mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z).\tag{12.3}
$$

Los dos últimos son **puntos fijos** (*fixpoints*). El menor se calcula desde abajo: se empieza con los estados donde vale $\psi$ y se agregan, una y otra vez, los estados con $\varphi$ que tienen un sucesor ya marcado. El mayor se calcula desde arriba: se empieza con todos los estados con $\varphi$ y se quitan los que no tienen sucesor dentro del conjunto, hasta que nada cambia.

**Teorema 12.2** (corrección del etiquetado). Las ecuaciones [(12.2)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:eu) y [(12.3)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:eg) son correctas, y el algoritmo de etiquetado decide $K, s \models \varphi$ en tiempo $O(|\varphi| \cdot (|S| + |R|))$.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#teo-etiquetado).** *EU.* Sea $Z_0 = \emptyset$ y $Z_{k+1} = \mathrm{Sat}(\psi) \cup (\mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z_k))$. Por inducción en $k$, $Z_k$ es el conjunto de estados desde los que algún camino cumple $\varphi\,\mathbf{U}\,\psi$ con $\psi$ alcanzada en menos de $k$ pasos: en $Z_1$ están los que cumplen $\psi$ ya; un estado entra en $Z_{k+1}$ si cumple $\psi$ o si cumple $\varphi$ y tiene un sucesor desde el que se llega en menos de $k$ pasos. La sucesión crece y está acotada por $S$, que es finito, así que se estabiliza en a lo sumo $|S|$ pasos; el límite es la unión de todos los $Z_k$, que es exactamente $\mathrm{Sat}(\mathbf{E}[\varphi\,\mathbf{U}\,\psi])$, y es el menor punto fijo porque cualquier punto fijo contiene a cada $Z_k$ (otra vez por inducción).

*EG.* Si $s \models \mathbf{EG}\varphi$, hay un camino $s = s_0 s_1 \cdots$ con $\varphi$ en todos sus estados; el conjunto $Z$ de los estados de ese camino cumple $Z \subseteq \mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z)$, y por eso está contenido en el mayor punto fijo. Recíprocamente, si $Z = \mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z)$ y $s \in Z$, entonces $s$ cumple $\varphi$ y tiene un sucesor $s_1 \in Z$, que cumple $\varphi$ y tiene un sucesor $s_2 \in Z$, y así para siempre: el camino $s s_1 s_2 \cdots$ atestigua $\mathbf{EG}\varphi$.

*Costo.* $\mathbf{EU}$ se calcula con una búsqueda hacia atrás desde $\mathrm{Sat}(\psi)$ que visita cada estado y cada arista una vez. $\mathbf{EG}$ se calcula restringiendo el grafo a $\mathrm{Sat}(\varphi)$, hallando sus componentes fuertemente conexas no triviales con el algoritmo de Tarjan y buscando hacia atrás desde ellas: lineal también. Cada una de las $|\varphi|$ subfórmulas cuesta $O(|S| + |R|)$.

∎

El algoritmo no solo dice «no»: con las marcas, un camino desde el estado inicial a un estado que rompe la propiedad se reconstruye siguiendo predecesores. Ese **contraejemplo** (*counterexample*) es lo que hace útil al método en la práctica: quien diseña no recibe un veredicto, recibe la ejecución que lo explica.

*Diagrama: **Etiquetado de E[φ U ψ] y de EG φ.** Arriba, el menor punto fijo: se marcan primero los estados con $\psi$ ①, luego, ronda por ronda, los estados con $\varphi$ que tienen un sucesor marcado ②③, hasta que nada cambia ④. Abajo, el mayor punto fijo: se parte de todos los estados con $\varphi$ ① y se quitan los que no tienen sucesor dentro ②③; lo que queda son los ciclos con $\varphi$ y lo que llega a ellos ④.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-2))

## LTL con autómatas de Büchi

Para LTL el recorrido es otro, porque una fórmula habla de caminos enteros. Moshe Vardi y Pierre Wolper (1986) lo resolvieron con autómatas. Un autómata finito acepta palabras finitas; para palabras infinitas, como las trazas, se usa el **autómata de Büchi** (*Büchi automaton*), propuesto por Julius Richard Büchi en 1962: es un autómata no determinista que acepta una palabra infinita si alguna de sus corridas pasa **infinitas veces** por un estado de aceptación. Los autómatas finitos y su teoría están en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

**Teorema 12.3** (Vardi y Wolper, 1986). Para toda fórmula LTL $\varphi$ existe un autómata de Büchi $A_\varphi$ con a lo sumo $2^{O(|\varphi|)}$ estados que acepta exactamente las trazas que cumplen $\varphi$. En consecuencia, $K \models \varphi$ si y solo si el producto $K \times A_{\lnot\varphi}$ no acepta ninguna palabra.

La segunda parte es la que se usa y se demuestra en una línea: $K \models \varphi$ quiere decir que toda traza de $K$ cumple $\varphi$, es decir, que ninguna traza de $K$ cumple $\lnot\varphi$, es decir, que el lenguaje de $K$ y el de $A_{\lnot\varphi}$ no se intersecan. El producto de dos autómatas reconoce la intersección, como en el caso finito.

Que el producto no acepte nada se decide buscando un **lazo de aceptación**: un estado de aceptación alcanzable desde el inicio y que esté en un ciclo. Esa forma de lazo es la del capítulo 11: un prefijo y un ciclo que se repite, y por eso los contraejemplos de vivacidad siempre son lazos. La búsqueda se hace con la **búsqueda en profundidad anidada** (*nested depth-first search*, Courcoubetis, Vardi, Wolper y Yannakakis, 1992): una primera búsqueda recorre el producto y, cada vez que termina con un estado de aceptación, lanza una segunda búsqueda que intenta volver a él. Todo en tiempo lineal en el tamaño del producto.

*Diagrama: **Verificar LTL con autómatas.** La propiedad $\varphi$ se niega ① y se traduce a un autómata de Büchi $A_{\lnot\varphi}$ ②, que acepta las trazas malas. El producto con el sistema $K$ ③ tiene como estados pares (estado del sistema, estado del autómata). La búsqueda en profundidad anidada ④ busca un lazo que pase por un estado de aceptación: si no hay, $K \models \varphi$; si hay, ese lazo es el contraejemplo, un prefijo seguido de un ciclo.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-3))

El costo es lineal en $|K|$ y exponencial en $|\varphi|$. Como las fórmulas que se escriben en la práctica son cortas y los sistemas son enormes, lo que importa es lo primero. Y $|K|$ es justamente el problema.

## La explosión de estados

Un sistema con $n$ componentes, cada uno con $k$ estados locales, puede tener hasta $k^n$ estados globales. Diez procesos de diez estados son $10^{10}$; un registro de 64 bits tiene $2^{64} \approx 1{,}8 \cdot 10^{19}$ valores. Este crecimiento, la **explosión de estados** (*state explosion*), no es un detalle de implementación: el problema de alcanzabilidad en sistemas descritos de forma compacta (por ejemplo, con variables booleanas y una relación de transición dada como fórmula) es PSPACE-completo.

*Diagrama: **Cuántos estados.** Barras en escala logarítmica: el semáforo del cruce de Centro (5 estados), Peterson con dos procesos (34), diez procesos de diez estados ($10^{10}$), un registro de 64 bits ($1{,}8 \cdot 10^{19}$) y el rango que la verificación simbólica alcanzó desde 1990, más de $10^{20}$ estados. La línea vertical marca lo que cabe en la memoria de una computadora si cada estado ocupa unos bytes: alrededor de $10^{10}$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-4))

La respuesta ha sido un repertorio de técnicas que se combinan. La **reducción de orden parcial** (*partial order reduction*) explora una sola de las intercalaciones de acciones independientes, porque llegan al mismo estado. La **simetría** trata como uno solo a los estados que solo difieren en el nombre de procesos idénticos. La **abstracción** reemplaza el sistema por uno más chico que lo sobreaproxima, y la refina cuando aparece un contraejemplo falso (*CEGAR*, Clarke y otros, 2000). Pero los dos saltos más grandes vinieron de cambiar la representación: dejar de guardar los estados uno por uno.

## Diagramas de decisión binaria (BDD) y verificación simbólica

Un conjunto de estados descritos con $n$ variables booleanas es una función booleana $f : \{0, 1\}^n \to \{0, 1\}$, la que vale 1 en los estados del conjunto. En 1986 Randal Bryant propuso representar esas funciones con **diagramas de decisión binaria ordenados y reducidos** (*reduced ordered binary decision diagrams*, ROBDD, o simplemente BDD).

La base es la **expansión de Shannon**: para cualquier variable $x$,

$$
f = (\lnot x \land f|_{x=0}) \lor (x \land f|_{x=1}).\tag{12.4}
$$

Aplicada a todas las variables en un orden fijo, da un árbol de decisión con $2^n$ hojas. El BDD es ese árbol comprimido con dos reglas: se **comparten** los subárboles iguales y se **eliminan** los nodos cuyas dos ramas llevan al mismo lugar.

**Definición 12.4** (BDD reducido y ordenado). Fijado un orden $x_1 < x_2 < \cdots < x_n$, un BDD es un grafo dirigido acíclico con dos terminales, 0 y 1, y nodos internos etiquetados con una variable, cada uno con una arista «bajo» (la variable vale 0) y una «alto» (vale 1), de modo que las variables aparecen en orden creciente en todo camino. Es **reducido** si ningún nodo tiene sus dos aristas hacia el mismo hijo y no hay dos nodos distintos con la misma variable y los mismos hijos.

**Teorema 12.5** (Bryant, 1986: canonicidad). Para cada orden de variables, toda función booleana tiene exactamente un BDD reducido y ordenado.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#teo-canonico).** Por inducción en el número de variables de las que $f$ depende de verdad. Si no depende de ninguna, es constante y su BDD es el terminal 0 o el 1. Si no, sea $x_i$ la primera variable del orden de la que depende. La raíz de cualquier BDD reducido de $f$ tiene que estar etiquetada con $x_i$: si fuera una variable anterior, la función no dependería de ella y sus dos hijos representarían la misma función, que por hipótesis inductiva tiene un solo BDD, así que los hijos serían el mismo nodo, lo que la reducción prohíbe; si fuera una posterior, $f$ no dependería de $x_i$. Los hijos de la raíz representan $f|_{x_i=0}$ y $f|_{x_i=1}$, que dependen de menos variables y, por hipótesis inductiva, tienen un único BDD reducido cada una. Como la reducción comparte los nodos iguales, esos dos BDD son subgrafos determinados, y la raíz es única. La existencia sale de aplicar las dos reglas al árbol de decisión hasta que no se puedan aplicar.

∎

La canonicidad tiene una consecuencia práctica enorme: dos funciones son iguales si y solo si sus BDD son el mismo grafo, y con la tabla de nodos compartida de las implementaciones eso se comprueba comparando dos punteros. Las operaciones booleanas ($\land$, $\lor$, $\lnot$ y la cuantificación $\exists x$) se calculan recursivamente con la expansión de Shannon en tiempo proporcional al producto de los tamaños.

El tamaño depende mucho del orden. Con $f = x_1 y_1 \lor x_2 y_2 \lor x_3 y_3$, el orden intercalado $x_1 < y_1 < x_2 < y_2 < x_3 < y_3$ da un BDD de 6 nodos internos, y el orden separado $x_1 < x_2 < x_3 < y_1 < y_2 < y_3$ da 14. Con $n$ pares, el primero crece como $2n$ y el segundo como $2^{n+1} - 2$: el diagrama separado tiene que recordar cuáles $x$ valieron 1 antes de ver cualquier $y$. Encontrar el mejor orden es NP-difícil, y hay funciones, como la multiplicación de enteros, cuyos BDD son exponenciales con cualquier orden (Bryant, 1991).

*Diagrama: **Del árbol de decisión al BDD.** A la izquierda, el árbol completo de $f = (a \land b) \lor c$ con el orden $a < b < c$: siete nodos de decisión y ocho hojas. En el centro, después de compartir las hojas y los subárboles iguales. A la derecha, el BDD reducido: tres nodos internos y dos terminales. Las aristas punteadas son «la variable vale 0» y las llenas, «vale 1».* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-5))

> **Laboratorio interactivo: El BDD que se reduce: cambia el orden de las variables y mira crecer o encogerse el diagrama**
>
> Elige una función y un orden de variables; el laboratorio construye el BDD reducido y lo dibuja. Mueve las variables con los botones para cambiar el orden y mira el número de nodos. Con «Pares», compara el orden intercalado con el separado. Con «Mirador», el acertijo base: ¿cuántos caminos llevan al 1?
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-lab-2

Con BDD se hace **verificación simbólica** (*symbolic model checking*): los conjuntos de estados y la relación de transición, $T(\vec{s}, \vec{s}{}')$, son BDD, y el predecesor de un conjunto $Z$ se calcula como una fórmula,

$$
\mathrm{Pre}(Z) = \exists \vec{s}{}'.\; T(\vec{s}, \vec{s}{}') \land Z(\vec{s}{}'),\tag{12.5}
$$

sin enumerar ningún estado. Los puntos fijos de [(12.2)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:eu) y [(12.3)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:eg) se iteran con BDD hasta que dos iteraciones dan el mismo grafo, lo que la canonicidad hace instantáneo. Kenneth McMillan construyó así el verificador SMV en su tesis (1992), y el artículo de Burch, Clarke, McMillan, Dill y Hwang de 1990 se tituló, con razón, «Symbolic Model Checking: $10^{20}$ States and Beyond».

## Verificación acotada con SAT

Los BDD a veces explotan. A fines de los noventa, con los solucionadores CDCL del capítulo 9 cada vez más rápidos, Armin Biere, Alessandro Cimatti, Edmund Clarke y Yunshan Zhu (1999) propusieron otra salida: no buscar en todos los estados, sino preguntar si hay un contraejemplo de **a lo sumo $k$ pasos**, y hacerle esa pregunta a un solucionador SAT. Es la **verificación acotada** (*bounded model checking*, BMC).

Para una propiedad de seguridad $\mathbf{G}P$, con estado inicial $I$ y transición $T$, la fórmula es

$$
\mathrm{BMC}_k \;=\; I(s_0) \;\land\; \bigwedge_{i=0}^{k-1} T(s_i, s_{i+1}) \;\land\; \bigvee_{i=0}^{k} \lnot P(s_i).\tag{12.6}
$$

Cada $s_i$ es una copia de las variables de estado. Si $\mathrm{BMC}_k$ es satisfacible, el modelo es una ejecución concreta de $k$ pasos que rompe la propiedad; si es insatisfacible, no hay contraejemplos de ese largo, y se prueba con $k + 1$.

**Proposición 12.6** (corrección y completitud acotada). $\mathrm{BMC}_k$ es satisfacible si y solo si existe una ejecución desde un estado inicial que alcanza un estado sin $P$ en a lo sumo $k$ pasos. Si $d$ es el diámetro del grafo de estados (la mayor distancia de un estado inicial a un estado alcanzable), entonces $K \models \mathbf{G}P$ si y solo si $\mathrm{BMC}_d$ es insatisfacible.

**Demostración · [Proposición 12.6](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#prop-bmc).** Una asignación que satisface $\mathrm{BMC}_k$ da estados $s_0, \dots, s_k$ con $s_0$ inicial, cada par consecutivo unido por $T$ y algún $s_i$ sin $P$: es la ejecución buscada. Recíprocamente, una ejecución así, alargada hasta $k$ pasos con cualquier sucesor (la relación es total), satisface la fórmula. Para la segunda parte, todo estado alcanzable lo es por un camino de a lo sumo $d$ pasos, así que si hay un estado malo alcanzable, $\mathrm{BMC}_d$ lo encuentra.

∎

El diámetro suele ser enorme o desconocido, así que en la práctica BMC se usa para **encontrar errores**, y muy bien: los contraejemplos cortos son los más comunes y los más fáciles de entender. Para **demostrar** la propiedad se le agregan técnicas como la **inducción $k$** (*k-induction*) o IC3 (Aaron Bradley, 2011), que construye un invariante inductivo con muchas consultas SAT pequeñas. Hoy los verificadores de hardware combinan BDD, BMC e IC3 y lanzan los tres en paralelo.

*Diagrama: **El sistema desenrollado $k$ veces.** Cada columna es una copia de las variables de estado ($s_0, s_1, \dots, s_k$); las cajas entre columnas son copias de la relación de transición $T$. A la izquierda, la restricción inicial $I(s_0)$; abajo, la disyunción «$P$ falla en alguna columna». Toda la figura es una sola fórmula, y un modelo de ella se lee de izquierda a derecha como una ejecución.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-6))

### Práctica (en la terminal): Verificación acotada del semáforo con Z3

Vas a escribir la ecuación [(12.6)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:bmc) para el semáforo del cruce de Centro y a buscar, para $k = 0, 1, \dots, 10$, una ejecución que llegue a dos verdes, en la versión correcta y en una con un error. Usa la carpeta `logica` del capítulo 10 con el entorno activado.

1. Guarda este programa como `bmc.py`:

```
"""Verificacion acotada (BMC) del semaforo del cruce de Centro con Z3."""
from z3 import Int, Solver, And, Or, sat

ROJO, VERDE, AMARILLO = 0, 1, 2
NOMBRE = {ROJO: "rojo", VERDE: "verde", AMARILLO: "amarillo"}

def paso(ns, eo, ns2, eo2, con_error):
    """La relacion de transicion T(s, s'): una luz cambia y la otra se queda."""
    guarda_ns = (ns == ROJO) if con_error else And(ns == ROJO, eo == ROJO)
    return Or(
        And(guarda_ns, ns2 == VERDE, eo2 == eo),
        And(ns == VERDE, ns2 == AMARILLO, eo2 == eo),
        And(ns == AMARILLO, ns2 == ROJO, eo2 == eo),
        And(eo == ROJO, ns == ROJO, eo2 == VERDE, ns2 == ns),
        And(eo == VERDE, eo2 == AMARILLO, ns2 == ns),
        And(eo == AMARILLO, eo2 == ROJO, ns2 == ns),
    )

def bmc(k_max, con_error):
    for k in range(k_max + 1):
        ns = [Int(f"ns_{i}") for i in range(k + 1)]
        eo = [Int(f"eo_{i}") for i in range(k + 1)]
        s = Solver()
        s.add(ns[0] == ROJO, eo[0] == ROJO)                                   # I(s0)
        s.add([paso(ns[i], eo[i], ns[i + 1], eo[i + 1], con_error) for i in range(k)])  # T
        s.add(And(ns[k] == VERDE, eo[k] == VERDE))                            # el estado malo en el paso k
        if s.check() == sat:
            m = s.model()
            traza = [(NOMBRE[m[ns[i]].as_long()], NOMBRE[m[eo[i]].as_long()]) for i in range(k + 1)]
            return k, traza
    return None, None

for con_error in (False, True):
    k, traza = bmc(10, con_error)
    titulo = "con el error" if con_error else "correcto"
    if traza is None:
        print(f"Semaforo {titulo}: ningun contraejemplo de hasta 10 pasos")
    else:
        print(f"Semaforo {titulo}: dos verdes en el paso {k}")
        for i, (a, b) in enumerate(traza):
            print(f"  paso {i}: norte-sur {a:8} este-oeste {b}")
```

2. Córrelo:

```
# Windows
python bmc.py

# macOS y Linux
python3 bmc.py
```

**Qué observar:** la versión correcta no tiene contraejemplos de hasta 10 pasos; como el grafo tiene diámetro 2, eso ya la demuestra, por [Proposición 12.6](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#prop-bmc). En la versión con el error (la norte-sur pasa a verde sin mirar la otra luz), Z3 encuentra en el paso 2 la ejecución rojo-rojo, rojo-verde, verde-verde: primero abre la este-oeste y después la norte-sur, sin esperar. Fíjate en que el programa busca el estado malo justo en el paso $k$; como $k$ crece de uno en uno, el primero que encuentra es el más corto.

## Herramientas: SPIN, NuSMV y TLA+; casos en procesadores y protocolos

**SPIN**, de Gerard Holzmann en los Bell Labs, verifica protocolos descritos en el lenguaje Promela contra propiedades LTL, con la búsqueda anidada y reducción de orden parcial; recibió el premio ACM al sistema de software en 2001. **NuSMV** y su sucesor **nuXmv**, de la Fundación Bruno Kessler en Italia, heredan el SMV de McMillan y combinan BDD, BMC e IC3 para CTL y LTL. **UPPAAL** agrega relojes para sistemas de tiempo real. Y **TLA+**, el lenguaje de especificación de Leslie Lamport, describe un sistema como un estado inicial y una relación de pasos en lógica temporal de acciones; su verificador TLC recorre los estados de forma explícita y Apalache los traduce a SMT.

**Procesadores.** En 1994 se descubrió que la división en coma flotante del Pentium de Intel daba resultados incorrectos en casos raros, por unas entradas que faltaban en una tabla. El reemplazo de los chips le costó a la empresa unos 475 millones de dólares, y desde entonces Intel, AMD, ARM y los demás fabricantes verifican formalmente unidades aritméticas, protocolos de coherencia de caché y controladores con verificadores de modelos y demostradores.

**Protocolos y servicios en la nube.** El protocolo de coherencia de caché, el control de un ascensor o el consenso entre réplicas tienen pocos estados por componente y muchas intercalaciones: el terreno ideal del método.

> **Un caso real.** En 2015, ingenieros de Amazon Web Services publicaron en *Communications of the ACM* cómo usaban TLA+ desde 2011. Equipos de servicios como S3 y DynamoDB escribieron especificaciones de sus algoritmos de replicación y recuperación, de unas cientos de líneas cada una, y las verificaron con TLC. En DynamoDB, el verificador encontró un error que requería una traza de 35 pasos, que ninguna prueba ni revisión de diseño había detectado. El artículo cuenta que los ingenieros, que al principio dudaban, terminaron usando las especificaciones también como documentación precisa del diseño y para hacer optimizaciones con confianza.

### Práctica (en el navegador): Un semáforo en TLA+ con Spectacle

Vas a especificar el semáforo del cruce de Centro en TLA+ y a comprobar en el navegador que nunca hay verde en las dos direcciones. Spectacle es un intérprete de TLA+ escrito en JavaScript que corre en la página, gratuito y sin registro.

1. Abre [Spectacle](https://will62794.github.io/spectacle/#!/home), ve a la pestaña **Spec**, borra el contenido y pega esta especificación:

```
---- MODULE Semaforo ----
VARIABLES ns, eo

Init == ns = "rojo" /\ eo = "rojo"

NsVerde    == ns = "rojo" /\ eo = "rojo" /\ ns' = "verde" /\ UNCHANGED eo
NsAmarillo == ns = "verde" /\ ns' = "amarillo" /\ UNCHANGED eo
NsRojo     == ns = "amarillo" /\ ns' = "rojo" /\ UNCHANGED eo
EoVerde    == eo = "rojo" /\ ns = "rojo" /\ eo' = "verde" /\ UNCHANGED ns
EoAmarillo == eo = "verde" /\ eo' = "amarillo" /\ UNCHANGED ns
EoRojo     == eo = "amarillo" /\ eo' = "rojo" /\ UNCHANGED ns

Next == NsVerde \/ NsAmarillo \/ NsRojo \/ EoVerde \/ EoAmarillo \/ EoRojo

NuncaDosVerdes == ~(ns = "verde" /\ eo = "verde")
====
```

2. En la pestaña **Actions** de la izquierda, haz clic en las acciones disponibles para recorrer a mano algunos estados.
3. En la pestaña **Check** de la derecha, escribe `NuncaDosVerdes` y pulsa **Check Invariant**.
4. Vuelve a **Spec**, borra `eo = "rojo" /\ ` de la línea de `NsVerde` y repite el paso 3. Pulsa **View Trace**.

**Qué observar:** con la especificación correcta, Spectacle responde que el invariante se cumple y que exploró 5 estados, los mismos de la figura del semáforo. Sin la condición, lo viola después de explorar 3 estados, y la traza tiene tres pasos: rojo-rojo, rojo-verde y verde-verde, la misma que encontró `bmc.py`. Si prefieres una instalación local, la extensión de TLA+ para VS Code (necesita Java) corre el verificador TLC sobre el mismo archivo.

> **En la práctica.** **Dónde entra la verificación de modelos en un proyecto.** Casi nunca se verifica el código completo: se verifica el diseño del algoritmo concurrente o distribuido, que es donde se esconden los errores que las pruebas no reproducen. Una especificación de TLA+ o de Promela de unos cientos de líneas, con dos o tres procesos y mensajes que se pierden o se duplican, encuentra la mayoría de esos errores en minutos. En hardware el flujo está industrializado: cada bloque se entrega con aserciones temporales (capítulo 11) y un verificador formal las demuestra o devuelve una traza de ondas que el ingeniero abre en el mismo visor que usa para la simulación.

## La idea clave

Un sistema finito es una estructura de Kripke, y comprobar una fórmula temporal es recorrerla. Para CTL, el algoritmo de etiquetado calcula puntos fijos en tiempo lineal; para LTL, la propiedad negada se vuelve un autómata de Büchi y se busca un lazo de aceptación en el producto. El obstáculo es la explosión de estados, y las dos grandes respuestas cambian la representación: los BDD guardan conjuntos enormes como grafos canónicos cuyo tamaño depende del orden de las variables, y la verificación acotada le pregunta a un SAT por contraejemplos de $k$ pasos. SPIN, NuSMV y TLA+ llevan estas ideas a procesadores, protocolos y servicios en la nube. Si la propiedad falla, el verificador no solo lo dice: entrega la ejecución que la rompe.

## Pruébate

### Pruébate

- **¿Por qué se pide que la relación de transición de una estructura de Kripke sea total?**
  Respuesta: Porque las fórmulas temporales se evalúan sobre caminos infinitos; un estado sin sucesor cortaría los caminos. Un sistema que se detiene se modela con un lazo en su estado final.
- **¿Qué diferencia el cálculo de E[φ U ψ] del de EG φ?**
  Respuesta: E[φ U ψ] es un menor punto fijo: se empieza con los estados con ψ y se agregan predecesores con φ. EG φ es un mayor punto fijo: se empieza con todos los estados con φ y se quitan los que no tienen un sucesor dentro del conjunto.
- **¿Por qué el contraejemplo de una propiedad LTL de vivacidad es un lazo?**
  Respuesta: Porque el producto con el autómata de Büchi acepta una traza mala solo si pasa infinitas veces por un estado de aceptación; en un grafo finito eso exige un ciclo alcanzable que contenga ese estado.
- **¿Cuántos nodos internos tiene el BDD de $x_1 y_1 \lor x_2 y_2 \lor x_3 y_3$ con el orden intercalado y con el separado?**
  Respuesta: 6 con el intercalado y 14 con el separado.
- **Si $\mathrm{BMC}_{20}$ es insatisfacible, ¿está demostrada la propiedad?**
  Respuesta: Solo si el diámetro del sistema es a lo sumo 20. Si no, puede haber un contraejemplo más largo; para demostrarla hace falta inducción k o IC3.
- **¿Por qué la canonicidad de los BDD acelera el cálculo de puntos fijos?**
  Respuesta: Porque dos conjuntos son iguales si y solo si sus BDD son el mismo grafo, y con nodos compartidos eso se compara en tiempo constante: detectar que la iteración se estabilizó es inmediato.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la reducción de orden parcial y qué condiciones garantizan que no se pierdan errores al explorar menos intercalaciones?
   Pista: busca «partial order reduction ample sets stubborn sets».
2. ¿Cómo funciona IC3 (también llamado PDR) y por qué no necesita desenrollar el sistema como BMC?
   Pista: busca «IC3 Bradley 2011 property directed reachability».
3. ¿Qué es la abstracción por predicados y cómo la refina CEGAR a partir de un contraejemplo falso?
   Pista: busca «CEGAR counterexample-guided abstraction refinement Clarke 2000».
4. ¿Qué es la equidad en un verificador de modelos y cómo se expresa en SPIN o en TLA+ (*weak fairness*, *strong fairness*)?
   Pista: busca «TLA+ weak fairness WF_vars».
5. ¿Qué son los autómatas temporizados y cómo decide UPPAAL la alcanzabilidad con relojes de valores reales?
   Pista: busca «timed automata region graph Alur Dill 1994».

## Para saber más

### Para saber más

- [Spectacle](https://will62794.github.io/spectacle/#!/home) · intérprete de TLA+ en el navegador, con ejemplos de protocolos, en inglés
- [The TLA+ Home Page](https://lamport.azurewebsites.net/tla/tla.html) · la página de Leslie Lamport con el lenguaje, el libro y los cursos en video, en inglés
- [Spin](https://spinroot.com/) · el verificador SPIN, con tutoriales y ejemplos de Promela, en inglés
- [NuSMV](https://nusmv.fbk.eu/) · el verificador simbólico, con su manual y ejemplos, en inglés
- [How Amazon Web Services Uses Formal Methods](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) · el artículo de 2015 sobre TLA+ en Amazon, en inglés
- [Bounded Model Checking](https://www.cs.cmu.edu/~emc/papers/Books%20and%20Edited%20Volumes/Bounded%20Model%20Checking.pdf) · el capítulo de Biere, Cimatti, Clarke, Strichman y Zhu sobre BMC, en inglés
