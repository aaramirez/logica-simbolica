---
titulo: "Estructuras, modelos y verdad"
curso: "Lógica simbólica"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/logica-simbolica/05-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Estructuras, modelos y verdad

*Una fórmula de primer orden no es verdadera ni falsa sola: lo es en un mundo, con un dominio de objetos y un significado para cada símbolo. Este capítulo define esos mundos, las estructuras, y la verdad en ellos según Tarski; con eso precisa qué es una fórmula válida, qué es una consecuencia lógica y cómo un solo contramodelo basta para refutar un razonamiento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/05-modelos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Estructuras: un dominio y una interpretación de cada símbolo

En el capítulo 4, el acertijo de Mirador quedó escrito con la signatura $\sigma_M$: las constantes $\mathsf{alma}$, $\mathsf{benito}$ y $\mathsf{celia}$, la función $\mathrm{der}$ y los predicados $\mathrm{Cab}$, $\mathrm{Est}$ y $\mathrm{Acusa}$. Pero los símbolos solos no dicen nada. $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ es verdadera o falsa según de quiénes hablemos y de quién acuse a quién. Para la lógica proposicional bastaba una valuación, una tabla que dice qué letras son verdaderas. Para el primer orden hace falta un mundo entero.

> **Imagínalo así.** Una obra de teatro escrita es una lista de papeles: «el rey», «la reina», «el mensajero». Cada compañía que la monta elige un elenco, quién hace de rey y quién de mensajero, y un escenario. La frase «el mensajero le habla al rey» es verdadera en una función si en esa función el actor del mensajero le habla al del rey. La signatura es la obra; una estructura es una función con su elenco.

**Definición 5.1** (estructura). Sea $\sigma$ una signatura. Una **$\sigma$-estructura** (*structure*) $\mathcal M$ consta de

- un conjunto no vacío $M$, el **dominio** o universo (*domain*);
- para cada constante $c$, un elemento $c^{\mathcal M}\in M$;
- para cada símbolo de función $f$ de aridad $n$, una función $f^{\mathcal M}:M^n\to M$;
- para cada predicado $P$ de aridad $n$, una relación $P^{\mathcal M}\subseteq M^n$.

$c^{\mathcal M}$, $f^{\mathcal M}$ y $P^{\mathcal M}$ son las **interpretaciones** (*interpretations*) de los símbolos en $\mathcal M$.

La estructura que describe la estación, $\mathcal E$, tiene dominio $E=\{\text{Alma},\text{Benito},\text{Celia}\}$, las tres personas de carne y hueso, y

$$
\begin{aligned}
&\mathsf{alma}^{\mathcal E}=\text{Alma},\quad \mathsf{benito}^{\mathcal E}=\text{Benito},\quad \mathsf{celia}^{\mathcal E}=\text{Celia},\\
&\mathrm{Cab}^{\mathcal E}=\{\text{Alma},\text{Celia}\},\qquad \mathrm{Est}^{\mathcal E}=E,\qquad \mathrm{Acusa}^{\mathcal E}=\{(\text{Benito},\text{Alma}),(\text{Celia},\text{Benito})\},\\
&\mathrm{der}^{\mathcal E}:\ \text{Alma}\mapsto\text{Benito}\mapsto\text{Celia}\mapsto\text{Alma}.
\end{aligned}
$$

Conviene no perder de vista la diferencia entre el símbolo $\mathsf{alma}$, una marca en el papel, y su interpretación, Alma, una vecina. La misma signatura admite muchísimas otras estructuras: una con diez vecinos, otra donde todos son bribones, otra cuyo dominio son los números naturales y donde $\mathrm{Acusa}(x,y)$ significa $x<y$. Nada en la sintaxis prefiere una a otra.

Tres detalles de la definición tienen consecuencias. El dominio no puede ser vacío: si lo fuera, $\exists x\,(x=x)$ sería falsa, y varias reglas de deducción del capítulo 4 dejarían de ser correctas. Las funciones son **totales**: $\mathrm{der}$ tiene que dar un vecino para cada vecino, aunque alguno no tenga a nadie a la derecha; en ese caso se elige un valor cualquiera o se usa un predicado en lugar de una función. Y el dominio puede ser infinito, lo que en el capítulo 6 tendrá consecuencias sorprendentes.

*Diagrama: **Una signatura y una de sus estructuras.** A la izquierda, en una columna, los símbolos de $\sigma_M$: $\mathsf{alma}$, $\mathsf{benito}$, $\mathsf{celia}$, $\mathrm{Cab}$, $\mathrm{Acusa}$. A la derecha, la estructura $\mathcal E$: tres círculos para Alma, Benito y Celia, los caballeros pintados de azul y el bribón de rojo, y dos flechas de acusación, de Benito a Alma y de Celia a Benito. Flechas punteadas llevan cada constante a su persona; $\mathrm{Cab}$ apunta al conjunto azul y $\mathrm{Acusa}$, a las flechas.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-1))

## La definición de verdad de Tarski

¿Cuándo es verdadera $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ en una estructura? La respuesta intuitiva es «cuando para cada vecino hay alguien a quien acusa». Alfred Tarski convirtió esa intuición en una definición matemática en 1933, en un trabajo en polaco sobre el concepto de verdad en los lenguajes formales. El truco está en las variables libres: para decidir si $\exists y\,\mathrm{Acusa}(x,y)$ es verdadera hay que saber quién es $x$, y eso lo dice una asignación.

**Definición 5.2** (asignación y valor de un término). Una **asignación** (*variable assignment*) en $\mathcal M$ es una función $s$ que da a cada variable un elemento de $M$. Si $d\in M$, $s[x\mapsto d]$ es la asignación igual a $s$ salvo en $x$, que va a $d$. El **valor** de un término $t$ en $\mathcal M$ bajo $s$, $t^{\mathcal M}[s]$, se define así: $x^{\mathcal M}[s]=s(x)$, $c^{\mathcal M}[s]=c^{\mathcal M}$ y $f(t_1,\dots,t_n)^{\mathcal M}[s]=f^{\mathcal M}(t_1^{\mathcal M}[s],\dots,t_n^{\mathcal M}[s])$.

**Definición 5.3** (satisfacción (Tarski)). La relación $\mathcal M\models\varphi[s]$, «$\mathcal M$ satisface $\varphi$ bajo $s$», se define por inducción sobre $\varphi$:

$$
\begin{aligned}
\mathcal M\models P(t_1,\dots,t_n)[s] &\iff (t_1^{\mathcal M}[s],\dots,t_n^{\mathcal M}[s])\in P^{\mathcal M}\\
\mathcal M\models (t_1=t_2)[s] &\iff t_1^{\mathcal M}[s]=t_2^{\mathcal M}[s]\\
\mathcal M\models \neg\varphi[s] &\iff \mathcal M\not\models\varphi[s]\\
\mathcal M\models (\varphi\wedge\psi)[s] &\iff \mathcal M\models\varphi[s]\ \text{y}\ \mathcal M\models\psi[s]\\
\mathcal M\models \forall x\,\varphi[s] &\iff \mathcal M\models\varphi[s[x\mapsto d]]\ \text{para todo}\ d\in M\\
\mathcal M\models \exists x\,\varphi[s] &\iff \mathcal M\models\varphi[s[x\mapsto d]]\ \text{para algún}\ d\in M
\end{aligned}
$$

y los demás conectivos, como en la lógica proposicional.

La definición parece decir lo obvio: «$\forall$ significa para todo». La ganancia es que es **recursiva sobre la sintaxis**: la verdad de una fórmula se reduce a la de sus partes, hasta llegar a las atómicas, que se consultan en la estructura. Una frase del lenguaje objeto, $\forall x$, se explica con una frase del **metalenguaje** (*metalanguage*), «para todo $d\in M$», el castellano matemático en que razonamos. Tarski insistió en esa separación porque sin ella aparece la paradoja del mentiroso: un lenguaje suficientemente rico no puede definir su propia verdad. Es el **teorema de indefinibilidad de Tarski** (*undefinability theorem*), primo hermano de la incompletitud de Gödel del capítulo 6.

Evaluemos $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ en $\mathcal E$. Hay que revisar $\exists y\,\mathrm{Acusa}(x,y)$ con $x$ en cada uno de los tres vecinos. Con $x\mapsto\text{Benito}$, basta $y\mapsto\text{Alma}$. Con $x\mapsto\text{Celia}$, basta $y\mapsto\text{Benito}$. Con $x\mapsto\text{Alma}$ no hay ningún $y$: Alma no acusa a nadie. La fórmula es falsa en $\mathcal E$, y Alma es el **contraejemplo** del $\forall$. Para el $\exists$ se busca un **testigo** (*witness*); para el $\forall$, un contraejemplo refuta.

*Diagrama: **El árbol de evaluación.** La evaluación de $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ en $\mathcal E$ como un árbol. La raíz, $\forall x$, se abre en tres ramas, $x\mapsto$ Alma, Benito y Celia. Cada una se abre en tres ramas para $y$. Las hojas son las consultas atómicas a la estructura, con ✓ o ✗. Benito encuentra testigo en Alma y Celia en Benito (ramas verdes); en la rama de Alma las tres hojas son ✗ (rojas), y esa rama sola hace falso el $\forall$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-2))

El árbol muestra el costo: con un dominio de $n$ elementos y $k$ cuantificadores anidados, la evaluación directa revisa hasta $n^k$ casos. Es polinomial para una fórmula fija, y así evalúan sus consultas las bases de datos, pero exponencial en el número de cuantificadores. Para dominios infinitos, como los naturales, la definición sigue siendo correcta, pero ya no es un algoritmo: no se puede revisar cada $d\in\mathbb N$.

Dos lemas sostienen todo lo que sigue. El primero dice que la asignación solo importa en las variables libres.

**Lema 5.4** (lema de coincidencia). Si $s$ y $s'$ coinciden en las variables libres de $\varphi$, entonces $\mathcal M\models\varphi[s]$ si y solo si $\mathcal M\models\varphi[s']$. En particular, si $\varphi$ es un enunciado, su verdad no depende de la asignación, y se escribe $\mathcal M\models\varphi$.

**Demostración · [Lema 5.4](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-coincidencia).** Primero, por inducción sobre términos: si $s$ y $s'$ coinciden en las variables de $t$, entonces $t^{\mathcal M}[s]=t^{\mathcal M}[s']$; es inmediato en variables y constantes, y en $f(t_1,\dots,t_n)$ sale de la hipótesis inductiva. Luego, por inducción sobre $\varphi$. En las atómicas, las variables libres son las de sus términos, que tienen el mismo valor bajo $s$ y $s'$. Los conectivos pasan directamente de la hipótesis inductiva. Para $\forall x\,\varphi$: las variables libres de $\varphi$ están en $\mathrm{VL}(\forall x\,\varphi)\cup\{x\}$. Para cada $d\in M$, las asignaciones $s[x\mapsto d]$ y $s'[x\mapsto d]$ coinciden en ese conjunto: en $x$ valen $d$ y en el resto coinciden por hipótesis. Por la hipótesis inductiva, $\mathcal M\models\varphi[s[x\mapsto d]]$ si y solo si $\mathcal M\models\varphi[s'[x\mapsto d]]$, y eso vale para todo $d$. El caso de $\exists$ es igual. $\square$

∎

El segundo justifica la sustitución sin captura del capítulo 4: sustituir en la sintaxis es lo mismo que cambiar la asignación en la semántica.

**Lema 5.5** (lema de sustitución). Si $t$ está libre para $x$ en $\varphi$, entonces $\mathcal M\models\varphi[t/x]\,[s]$ si y solo si $\mathcal M\models\varphi\,[s[x\mapsto t^{\mathcal M}[s]]]$.

**Demostración · [Lema 5.5](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-sustitucion).** Sea $d=t^{\mathcal M}[s]$. Para términos, $u[t/x]^{\mathcal M}[s]=u^{\mathcal M}[s[x\mapsto d]]$, por inducción sobre $u$: si $u=x$ ambos lados valen $d$, y si $u$ es otra variable o una constante, la sustitución no lo toca. Para fórmulas, por inducción; el único caso con contenido es $\forall y\,\psi$ con $y\neq x$. Como $t$ está libre para $x$, o bien $x$ no está libre en $\psi$ (y la sustitución no cambia nada; se concluye por el [Lema 5.4](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-coincidencia)), o bien $y$ no aparece en $t$. En el segundo caso, para cada $e\in M$, el valor de $t$ bajo $s[y\mapsto e]$ sigue siendo $d$, por el [Lema 5.4](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-coincidencia) aplicado a términos, y la hipótesis inductiva da que $\mathcal M\models\psi[t/x]\,[s[y\mapsto e]]$ equivale a $\mathcal M\models\psi\,[s[y\mapsto e][x\mapsto d]]$. Como $x\neq y$, esa asignación es $s[x\mapsto d][y\mapsto e]$, y cuantificando sobre $e$ queda el resultado. $\square$

∎

La condición «libre para» es exactamente la que impide la captura. Si se omite, el lema falla: en $\mathcal E$, con $\varphi=\exists y\,\mathrm{Acusa}(y,x)$ y $t=y$, el lado derecho con $s(y)=\text{Alma}$ dice «alguien acusa a Alma», verdadero, y el izquierdo, $\exists y\,\mathrm{Acusa}(y,y)$, «alguien se acusa a sí mismo», falso.

> **Laboratorio interactivo: El mundo de bloques**
>
> Un tablero con seis casillas en fila. En cada una puedes poner un bloque y elegir su forma (cubo, tetraedro o dodecaedro) y su tamaño (chico o grande), o dejarla vacía. Los bloques son el dominio, y los predicados $\mathrm{Cubo}(x)$, $\mathrm{Grande}(x)$ e $\mathrm{Izq}(x,y)$ («$x$ está a la izquierda de $y$») se interpretan mirando el tablero. Debajo, una lista de enunciados se evalúa en vivo con la definición de Tarski: al elegir uno, el laboratorio marca el testigo de cada $\exists$ o el contraejemplo de cada $\forall$ que decide su valor.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-lab-1

## Satisfacible, válida y consecuencia lógica en primer orden

Con la verdad en una estructura se definen los conceptos que en la lógica proposicional se definían con las filas de la tabla. Cada fila se convierte en una estructura, y la diferencia es que las estructuras ya no se pueden listar: hay de todos los tamaños, también infinitos.

**Definición 5.6** (satisfacible, válida y consecuencia). Sea $\varphi$ un enunciado y $\Gamma$ un conjunto de enunciados.

- $\mathcal M$ es un **modelo** (*model*) de $\Gamma$ si $\mathcal M\models\gamma$ para cada $\gamma\in\Gamma$; se escribe $\mathcal M\models\Gamma$.
- $\Gamma$ es **satisfacible** (*satisfiable*) si tiene al menos un modelo.
- $\varphi$ es **válida** o lógicamente verdadera (*valid*) si $\mathcal M\models\varphi$ en toda estructura $\mathcal M$; se escribe $\models\varphi$.
- $\varphi$ es **consecuencia lógica** (*logical consequence*) de $\Gamma$ si todo modelo de $\Gamma$ es modelo de $\varphi$; se escribe $\Gamma\models\varphi$.

Son válidas, por ejemplo, $\forall x\,\mathrm{Cab}(x)\to\mathrm{Cab}(\mathsf{alma})$, $\exists y\,\forall x\,R(x,y)\to\forall x\,\exists y\,R(x,y)$ y toda instancia de una tautología proposicional, como $\exists x\,P(x)\vee\neg\exists x\,P(x)$. Son satisfacibles pero no válidas $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ y $\exists x\,\neg\mathrm{Cab}(x)$. Y el conjunto de fórmulas del acertijo de Mirador, junto con «Benito es caballero», es insatisfacible: no tiene ningún modelo.

**Proposición 5.7** (todo se reduce a satisfacibilidad). Para todo conjunto de enunciados $\Gamma$ y todo enunciado $\varphi$:

1. $\models\varphi$ si y solo si $\{\neg\varphi\}$ es insatisfacible;
2. $\Gamma\models\varphi$ si y solo si $\Gamma\cup\{\neg\varphi\}$ es insatisfacible;
3. si $\Gamma=\{\gamma_1,\dots,\gamma_n\}$ es finito, $\Gamma\models\varphi$ si y solo si $\models(\gamma_1\wedge\dots\wedge\gamma_n)\to\varphi$.

**Demostración · [Proposición 5.7](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-reduccion).** (2) Si $\Gamma\models\varphi$ y $\mathcal M\models\Gamma$, entonces $\mathcal M\models\varphi$, así que $\mathcal M\not\models\neg\varphi$: ningún modelo de $\Gamma$ satisface $\neg\varphi$. Recíprocamente, si $\Gamma\cup\{\neg\varphi\}$ no tiene modelos, todo modelo de $\Gamma$ falla en $\neg\varphi$, es decir, satisface $\varphi$. (1) es el caso $\Gamma=\varnothing$. (3) Por la definición de Tarski, $\mathcal M\models(\gamma_1\wedge\dots\wedge\gamma_n)\to\varphi$ si y solo si $\mathcal M$ no satisface todas las $\gamma_i$ o satisface $\varphi$; que eso ocurra en toda $\mathcal M$ es $\Gamma\models\varphi$. $\square$

∎

Esta reducción es el plan de trabajo de toda la tercera parte del curso. Para demostrar que algo se sigue, se niega la conclusión y se muestra que no hay modelo: eso hace la resolución del capítulo 7, y eso hacen los solucionadores SAT y SMT de los capítulos 9 y 10 cuando responden `unsat`. Cuando responden `sat`, entregan un modelo, que es un contramodelo del razonamiento original.

*Diagrama: **El mapa de los enunciados.** Un rectángulo con todos los enunciados de una signatura, partido en tres franjas: a la izquierda, los insatisfacibles (falsos en toda estructura); a la derecha, los válidos (verdaderos en toda estructura); en el medio, ancha, la franja de los satisfacibles pero no válidos. Ejemplos en cada una: $P(\mathsf{alma})\wedge\neg P(\mathsf{alma})$; $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$; $\forall x\,P(x)\to P(\mathsf{alma})$. Una flecha doble marcada «$\neg$» lleva cada válido a un insatisfacible y deja el medio en el medio.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-3))

## Contramodelos: mostrar que algo no se sigue

Para afirmar $\Gamma\models\varphi$ hay que hablar de **todas** las estructuras, y eso exige una demostración. Para negarlo basta **una**: un modelo de $\Gamma$ en el que $\varphi$ sea falsa. Ese modelo es un **contramodelo** (*countermodel*). Esta asimetría es el patrón del capítulo.

**Ejemplo 5.8** (∀∃ no implica ∃∀). $\forall x\,\exists y\,R(x,y)\not\models\exists y\,\forall x\,R(x,y)$. Contramodelo: dominio $\{0,1\}$ y $R=\{(0,1),(1,0)\}$. Cada elemento tiene un $R$-sucesor, pero ninguno es sucesor de los dos: $0$ no es sucesor de $0$ y $1$ no lo es de $1$. Es la ronda de la junta del capítulo 4, con dos vecinos.

**Ejemplo 5.9** (dos existenciales no hacen uno). $\exists x\,P(x),\ \exists x\,Q(x)\not\models\exists x\,(P(x)\wedge Q(x))$. Contramodelo: dominio $\{0,1\}$, $P=\{1\}$ y $Q=\{0\}$. Hay un caballero y hay alguien en la estación, pero el caballero no está en la estación. Este error, unir dos testigos que pueden ser distintos, es el que la condición de $\exists\mathrm{E}$ del capítulo 4 impide.

*Diagrama: **Dos contramodelos mínimos.** A la izquierda, el de $\forall x\,\exists y\,R(x,y)\not\models\exists y\,\forall x\,R(x,y)$: dos puntos, 0 y 1, con una flecha de ida y otra de vuelta; debajo, «premisa ✓, conclusión ✗». A la derecha, el de $\exists x\,P(x),\exists x\,Q(x)\not\models\exists x\,(P(x)\wedge Q(x))$: dos puntos, uno dentro del óvalo $P$ y el otro dentro del óvalo $Q$, sin intersección. Cada contramodelo es un dibujo que se revisa a ojo.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-4))

¿Cómo se encuentra un contramodelo? Para signaturas pequeñas y dominios chicos, por fuerza bruta: con un predicado binario sobre un dominio de $n$ elementos hay $2^{n^2}$ interpretaciones, 16 con $n=2$ y 512 con $n=3$. Los **buscadores de modelos finitos** (*finite model finders*), como Mace4, de William McCune, o el analizador de Alloy, del grupo de Daniel Jackson en el MIT, traducen la búsqueda a un problema SAT de los del capítulo 9 y prueban dominios cada vez más grandes. Alloy se usa para encontrar errores en el diseño de protocolos y de modelos de datos: el contramodelo es un escenario concreto que viola la especificación.

La búsqueda tiene dos límites, y los dos vienen del capítulo 6. Si no encuentra contramodelo hasta tamaño $n$, puede que exista uno más grande: la ausencia de contramodelos chicos no prueba nada. Y hay razonamientos inválidos cuyos únicos contramodelos son infinitos, como el de la última sección de este capítulo; para esos, ninguna búsqueda finita termina.

> **Laboratorio interactivo: Busca el contramodelo**
>
> Elige un razonamiento de la lista: unas premisas y una conclusión con un predicado binario $R$ y uno unario $P$. Arma una estructura: el tamaño del dominio (de 1 a 4), la matriz de $R$ y los elementos que cumplen $P$. Cada premisa y la conclusión se evalúan en vivo; ganas cuando todas las premisas son verdaderas y la conclusión, falsa. Si te rindes, el botón «Buscar» revisa todas las estructuras hasta el tamaño elegido y te muestra la primera que sirve, o te dice que no hay ninguna.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-lab-2

## Teorías y axiomas: órdenes, grupos y la aritmética de Peano

Hasta aquí, la estructura venía primero y la fórmula después. La matemática suele hacerlo al revés: se escriben axiomas y se estudia todo lo que los cumple.

**Definición 5.10** (teoría). Una **teoría** (*theory*) es un conjunto de enunciados $T$. Sus **modelos** son las estructuras $\mathcal M$ con $\mathcal M\models T$. La **teoría de una estructura** $\mathcal M$ es $\mathrm{Th}(\mathcal M)=\{\varphi:\mathcal M\models\varphi\}$, el conjunto de todos los enunciados verdaderos en ella. Una teoría es **completa** (*complete*) si para cada enunciado $\varphi$ contiene $\varphi$ o es consecuencia de ella $\neg\varphi$.

Tres teorías aparecen en todas partes.

**Órdenes.** Con un predicado binario $<$, la teoría de los **órdenes estrictos lineales** tiene tres axiomas:

$$
\forall x\,\neg(x<x),\qquad \forall x\,\forall y\,\forall z\,(x<y\wedge y<z\to x<z),\qquad \forall x\,\forall y\,(x<y\vee x=y\vee y<x).
$$

Sus modelos son $\mathbb N$, $\mathbb Z$, $\mathbb Q$, $\mathbb R$ con su orden usual, la Línea 1 del metro de Ciudad Ejemplo con «va antes que» y cualquier lista ordenada. Agregando $\forall x\,\forall y\,(x<y\to\exists z\,(x<z\wedge z<y))$, la **densidad** (*density*), quedan fuera $\mathbb N$, $\mathbb Z$ y los órdenes finitos de más de un elemento, y siguen $\mathbb Q$ y $\mathbb R$. Ningún enunciado de primer orden en el lenguaje de $<$ distingue $\mathbb Q$ de $\mathbb R$, aunque uno sea numerable y el otro no; el capítulo 6 explica por qué.

**Grupos.** Con una constante $e$, una función binaria $\cdot$ y una unaria ${}^{-1}$:

$$
\forall x\,\forall y\,\forall z\,((x\cdot y)\cdot z=x\cdot(y\cdot z)),\qquad \forall x\,(x\cdot e=x\wedge e\cdot x=x),\qquad \forall x\,(x\cdot x^{-1}=e\wedge x^{-1}\cdot x=e).
$$

Sus modelos son los grupos: los enteros con la suma, los giros de un cuadrado, las permutaciones de un mazo, los restos módulo 8 de la lanzadera de la Línea 1. La teoría de grupos no es completa: $\forall x\,\forall y\,(x\cdot y=y\cdot x)$ es verdadero en unos grupos y falso en otros, así que ni ella ni su negación son consecuencia de los axiomas.

**Aritmética de Peano.** Giuseppe Peano publicó en 1889 sus axiomas de los naturales, siguiendo ideas de Richard Dedekind de 1888. En primer orden, con $0$, el sucesor $S$, $+$ y $\cdot$, la **aritmética de Peano** (*Peano arithmetic*, PA) tiene seis axiomas y un esquema:

$$
\begin{aligned}
&\forall x\,\neg(S(x)=0) && \forall x\,\forall y\,(S(x)=S(y)\to x=y)\\
&\forall x\,(x+0=x) && \forall x\,\forall y\,(x+S(y)=S(x+y))\\
&\forall x\,(x\cdot 0=0) && \forall x\,\forall y\,(x\cdot S(y)=x\cdot y+x)\\
&\big(\varphi(0)\wedge\forall x\,(\varphi(x)\to\varphi(S(x)))\big)\to\forall x\,\varphi(x) && \text{para cada fórmula }\varphi .
\end{aligned}
$$

El último renglón no es un axioma sino infinitos, uno por cada fórmula: es el **esquema de inducción** (*induction schema*). El principio de inducción de Peano habla de *todo subconjunto* de los naturales, y eso es segundo orden; en primer orden solo se puede hablar de los subconjuntos que alguna fórmula define. Esa diferencia, que parece técnica, deja entrar en el capítulo 6 modelos de PA con números «infinitos» más grandes que todo natural.

*Diagrama: **Una teoría, muchos modelos.** Una tabla con cuatro estructuras en columnas, $\{1,2,3\}$, $\mathbb N$, $\mathbb Z$ y $\mathbb Q$, todas con su orden, dibujadas como puntos sobre una recta. En filas, cinco axiomas: irreflexiva, transitiva, lineal, sin máximo y densa. Cada casilla lleva ✓ o ✗. Las tres primeras filas son ✓ en todas; «sin máximo» elimina $\{1,2,3\}$; «densa» elimina además $\mathbb N$ y $\mathbb Z$. Cada axioma agregado achica el conjunto de modelos.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-5))

## La igualdad y los modelos finitos

En este curso la igualdad es un símbolo lógico: $t_1=t_2$ siempre se interpreta como la identidad, «son el mismo objeto». No se elige, a diferencia de los demás predicados. Con ella el primer orden puede contar.

$$
\lambda_n=\exists x_1\cdots\exists x_n\bigwedge_{1\le i<j\le n}x_i\neq x_j
$$

dice «hay al menos $n$ elementos», y $\neg\lambda_{n+1}$, «hay a lo más $n$». Su conjunción fija el tamaño exacto. En el acertijo, $\mathsf{alma}\neq\mathsf{benito}\wedge\mathsf{alma}\neq\mathsf{celia}\wedge\mathsf{benito}\neq\mathsf{celia}$ es la hipótesis, escondida en el capítulo 4, de que los tres nombres son de tres personas distintas. Sin ella hay estructuras raras: una con un solo vecino que se llama a la vez Alma, Benito y Celia. En ese mundo, ¿se cumplen los dichos? Benito acusaría a Alma, es decir, a sí mismo, y la regla (A) exigiría $\mathrm{Cab}\leftrightarrow\neg\mathrm{Cab}$ para ese único vecino: imposible. Las bases de datos y Prolog evitan esta clase de sorpresas suponiendo que nombres distintos son objetos distintos, la **hipótesis de nombres únicos** (*unique names assumption*), que el capítulo 8 vuelve a encontrar.

Si se prefiere tratar $=$ como un predicado cualquiera, hay que agregar axiomas: reflexividad, simetría, transitividad y que sea una **congruencia** (*congruence*), es decir, que se pueda reemplazar iguales por iguales dentro de funciones y predicados, como $\forall x\,\forall y\,(x=y\to(\mathrm{Cab}(x)\to\mathrm{Cab}(y)))$. Así lo hacen algunos demostradores automáticos; otros tienen reglas especiales, como la **paramodulación** (*paramodulation*), porque los axiomas de igualdad multiplican las búsquedas.

Con la igualdad aparece la pregunta de qué tamaños de modelo admite una teoría. Algunas tienen solo modelos finitos de ciertos tamaños: los axiomas de grupo junto con $\forall x\,(x\cdot x=e)$ y $\lambda_2\wedge\neg\lambda_5$ tienen modelos con 2 y 4 elementos, pero no con 3. Otras no tienen ningún modelo finito.

**Proposición 5.11** (un orden sin máximo). La teoría $T_\infty$ con los axiomas

$$
\forall x\,\neg R(x,x),\qquad \forall x\,\forall y\,\forall z\,(R(x,y)\wedge R(y,z)\to R(x,z)),\qquad \forall x\,\exists y\,R(x,y)
$$

es satisfacible, pero no tiene ningún modelo finito.

**Demostración · [Proposición 5.11](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-solo-infinitos).** $\mathbb N$ con $R$ interpretada como $<$ es un modelo: $<$ es irreflexiva y transitiva, y cada $n$ cumple $n<n+1$. Supongamos ahora un modelo $\mathcal M$ con dominio finito de $k$ elementos. Partiendo de cualquier $d_0$, el tercer axioma da $d_1$ con $R(d_0,d_1)$, luego $d_2$ con $R(d_1,d_2)$, y así hasta $d_k$. Son $k+1$ elementos en un dominio de $k$, así que por el principio del palomar hay $i<j$ con $d_i=d_j$. Por transitividad, aplicada a la cadena $d_i,d_{i+1},\dots,d_j$, vale $R(d_i,d_j)$, es decir, $R(d_i,d_i)$, contra el primer axioma. $\square$

∎

Por eso un buscador de modelos finitos no termina con $T_\infty$: se queda probando tamaños para siempre. Y por eso «no tiene modelos finitos» es una propiedad que hay que demostrar, no comprobar.

Para terminar, una pregunta natural: ¿cuándo dos estructuras son «la misma»? Si una biyección entre los dominios respeta cada constante, función y predicado, las estructuras son **isomorfas** (*isomorphic*), y por inducción sobre las fórmulas se demuestra que satisfacen exactamente los mismos enunciados. Al revés no vale: estructuras que satisfacen los mismos enunciados, las **elementalmente equivalentes** (*elementarily equivalent*), pueden no ser isomorfas, como $\mathbb Q$ y $\mathbb R$ con su orden. Lo que el primer orden ve de una estructura infinita es menos que la estructura.

### Práctica (en la terminal): La definición de Tarski en cincuenta líneas

Vas a programar la definición de verdad como una función recursiva, evaluar el acertijo en la estructura de la estación, buscar por fuerza bruta los contramodelos de este capítulo y comprobar que el orden sin máximo no tiene modelos chicos. Entra a la carpeta `logica` del curso y activa el entorno, como en el capítulo 1 (`cd` y `activate`).

1. Guarda este programa como `modelos.py`:

```
"""Estructuras finitas y la definición de verdad de Tarski: evaluar fórmulas y buscar contramodelos.

Una fórmula es una tupla: ("R", "x", "y"), ("no", f), ("y", f, g), ("o", f, g), ("si", f, g),
("todo", "x", f), ("existe", "x", f). Sin bibliotecas. Uso: python modelos.py
"""
from itertools import product

def verdad(M, f, s):
    """¿M ⊨ f[s]? M = (dominio, interpretación); s asigna objetos a variables."""
    D, I = M
    op = f[0]
    if op == "no":
        return not verdad(M, f[1], s)
    if op == "y":
        return verdad(M, f[1], s) and verdad(M, f[2], s)
    if op == "o":
        return verdad(M, f[1], s) or verdad(M, f[2], s)
    if op == "si":
        return (not verdad(M, f[1], s)) or verdad(M, f[2], s)
    if op == "todo":
        return all(verdad(M, f[2], {**s, f[1]: d}) for d in D)
    if op == "existe":
        return any(verdad(M, f[2], {**s, f[1]: d}) for d in D)
    if op == "=":
        return s.get(f[1], f[1]) == s.get(f[2], f[2])
    args = tuple(s.get(t, I.get(t, t)) for t in f[1:])   # variable, constante u objeto
    return args in I[op]

def estructuras(n, binarios=("R",), unarios=()):
    """Todas las estructuras con dominio {0, ..., n-1} para los predicados dados."""
    D = range(n)
    pares = [(a, b) for a in D for b in D]
    for bits_b in product([0, 1], repeat=len(pares) * len(binarios)):
        I = {}
        for k, R in enumerate(binarios):
            I[R] = {p for p, b in zip(pares, bits_b[k * len(pares):]) if b}
        for bits_u in product([0, 1], repeat=n * len(unarios)):
            J = dict(I)
            for k, P in enumerate(unarios):
                J[P] = {(d,) for d, b in zip(D, bits_u[k * n:]) if b}
            yield (list(D), J)

def contramodelo(premisas, conclusion, hasta=3, **firma):
    for n in range(1, hasta + 1):
        for M in estructuras(n, **firma):
            if all(verdad(M, p, {}) for p in premisas) and not verdad(M, conclusion, {}):
                return M
    return None

# 1. La estructura del acertijo de Mirador
MIRADOR = (["Alma", "Benito", "Celia"],
           {"Cab": {("Alma",), ("Celia",)}, "Est": {("Alma",), ("Benito",), ("Celia",)},
            "Acusa": {("Benito", "Alma"), ("Celia", "Benito")},
            "alma": "Alma", "benito": "Benito", "celia": "Celia"})
dicho_alma = ("existe", "x", ("y", ("Est", "x"), ("no", ("Cab", "x"))))
regla_A = ("todo", "x", ("todo", "y", ("si", ("Acusa", "x", "y"),
           ("y", ("si", ("Cab", "x"), ("no", ("Cab", "y"))), ("si", ("no", ("Cab", "y")), ("Cab", "x"))))))
print("Mirador cumple el dicho de Alma:", verdad(MIRADOR, dicho_alma, {}))
print("Mirador cumple la regla A:", verdad(MIRADOR, regla_A, {}))

# 2. ∀x∃y R(x,y) no implica ∃y∀x R(x,y): el contramodelo más chico
TE = ("todo", "x", ("existe", "y", ("R", "x", "y")))
ET = ("existe", "y", ("todo", "x", ("R", "x", "y")))
M = contramodelo([TE], ET, binarios=("R",))
print("Contramodelo de TE |= ET:", M[0], sorted(M[1]["R"]))
print("Contramodelo de ET |= TE:", contramodelo([ET], TE, binarios=("R",)))

# 3. ∃x P(x), ∃x Q(x) no implican ∃x (P(x) ∧ Q(x))
M = contramodelo([("existe", "x", ("P", "x")), ("existe", "x", ("Q", "x"))],
                 ("existe", "x", ("y", ("P", "x"), ("Q", "x"))), binarios=(), unarios=("P", "Q"))
print("Contramodelo de P y Q por separado:", M[0], sorted(M[1]["P"]), sorted(M[1]["Q"]))

# 4. Un orden estricto sin máximo: ¿tiene modelos finitos?
irreflexiva = ("todo", "x", ("no", ("R", "x", "x")))
transitiva = ("todo", "x", ("todo", "y", ("todo", "z", ("si", ("y", ("R", "x", "y"), ("R", "y", "z")), ("R", "x", "z")))))
for n in range(1, 5):
    hay = any(all(verdad(N, f, {}) for f in (irreflexiva, transitiva, TE)) for N in estructuras(n))
    print(f"Orden estricto sin máximo con {n} elementos:", "sí" if hay else "no")
```

2. Córrelo:

```
# Windows
python modelos.py

# macOS y Linux
python3 modelos.py
```

3. Agrega al dominio de `MIRADOR` un cuarto vecino, `"Vecino 4"`, que no está en la estación ni acusa a nadie, y comprueba que las dos fórmulas siguen siendo verdaderas.

**Qué observar:** la estructura de la estación cumple el dicho de Alma y la regla (A). El contramodelo de $\forall\exists\models\exists\forall$ que encuentra la búsqueda es el del [Ejemplo 5.8](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-ej-ae), `[(0, 1), (1, 0)]`, y para la dirección válida la búsqueda devuelve `None`. Para el orden sin máximo, la respuesta es «no» con 1, 2, 3 y 4 elementos, como dice la [Proposición 5.11](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-solo-infinitos); la búsqueda con 4 elementos ya revisa $2^{16}=65.536$ estructuras. En `verdad`, el caso `"todo"` es literalmente la línea del $\forall$ de la definición de Tarski: `{**s, f[1]: d}` es $s[x\mapsto d]$.

> **En la práctica.** **Una base de datos es una estructura finita.** Las tablas de una base de datos relacional son las interpretaciones de los predicados, y sus filas, los elementos del dominio. Una consulta SQL es una fórmula, y ejecutarla es aplicar la definición de Tarski: el motor recorre los dominios como el árbol de evaluación de este capítulo, aunque con índices y planes de ejecución para no revisar los $n^k$ casos. Las restricciones de integridad (`CHECK`, claves foráneas) son axiomas de una teoría, y una base de datos válida es un modelo de esa teoría. Del lado del diseño, Alloy y TLA+ (capítulo 12) buscan contramodelos de especificaciones, y Nitpick, en el asistente Isabelle, busca contramodelos de conjeturas antes de que alguien pierda una tarde tratando de demostrar algo falso.

## Ejercicios

**Ejercicio 5.1** ★☆☆. En la estructura $\mathcal E$ de la estación, evalúa: (a) $\exists x\,\exists y\,(\mathrm{Acusa}(x,y)\wedge\mathrm{Cab}(y))$; (b) $\forall x\,(\mathrm{Cab}(x)\to\neg\exists y\,\mathrm{Acusa}(y,x))$; (c) $\mathrm{Cab}(\mathrm{der}(\mathsf{alma}))$.

**Pista.** Para (b), busca un caballero al que alguien acuse.

**Solución.** (a) Verdadera: testigos $x=$ Benito, $y=$ Alma. (b) Falsa: Alma es caballero y Benito la acusa. (c) $\mathrm{der}^{\mathcal E}(\text{Alma})=\text{Benito}$, que no es caballero: falsa.

**Ejercicio 5.2** ★☆☆. Da un contramodelo de $\forall x\,(P(x)\vee Q(x))\models\forall x\,P(x)\vee\forall x\,Q(x)$.

**Pista.** Dos elementos bastan, uno en cada predicado.

**Solución.** Dominio $\{0,1\}$, $P=\{0\}$, $Q=\{1\}$. Cada elemento está en $P$ o en $Q$, pero ni todos están en $P$ ni todos en $Q$.

**Ejercicio 5.3** ★★☆. Demuestra que $\exists x\,(P(x)\to\forall y\,P(y))$ es válida, la llamada «paradoja del bebedor»: en todo bar no vacío hay alguien tal que, si él bebe, todos beben.

**Pista.** Separa dos casos en una estructura cualquiera: todos cumplen $P$, o alguno no.

**Solución.** Sea $\mathcal M$ una estructura. Si $P^{\mathcal M}=M$, cualquier $d$ (el dominio no es vacío) sirve de testigo, porque el consecuente $\forall y\,P(y)$ es verdadero. Si algún $d$ no está en $P^{\mathcal M}$, ese $d$ es testigo, porque el antecedente $P(d)$ es falso. En ambos casos $\mathcal M\models\exists x\,(P(x)\to\forall y\,P(y))$. Observa que la demostración usa que el dominio no es vacío y el tercero excluido.

**Ejercicio 5.4** ★★☆. Escribe un enunciado con solo la igualdad que sea verdadero exactamente en las estructuras con un número par de elementos, o explica por qué no lo intentarías con lo que sabes hasta ahora.

**Pista.** Con $\lambda_n$ se puede decir «al menos $n$» y «exactamente $n$». ¿Alcanza una fórmula finita para todos los pares?

**Solución.** No existe. Para dominios de tamaño acotado se puede escribir la disyunción de «exactamente 2», «exactamente 4», etc., pero un solo enunciado no distingue todos los pares de todos los impares: un enunciado con solo la igualdad tiene el mismo valor en todos los dominios de tamaño mayor que su número de cuantificadores. La demostración usa juegos de Ehrenfeucht-Fraïssé, que no están en este curso; el capítulo 6 muestra una consecuencia parecida con la compacidad: ningún enunciado dice «el dominio es finito».

**Ejercicio 5.5** ★★★. Sea $\pi:M\to N$ un isomorfismo entre $\mathcal M$ y $\mathcal N$. Demuestra por inducción que, para toda fórmula $\varphi$ y toda asignación $s$, $\mathcal M\models\varphi[s]$ si y solo si $\mathcal N\models\varphi[\pi\circ s]$.

**Pista.** Primero prueba $\pi(t^{\mathcal M}[s])=t^{\mathcal N}[\pi\circ s]$ para términos. En el caso de $\forall$, usa que $\pi$ es sobreyectiva.

**Solución.** Para términos, por inducción, usando $\pi(c^{\mathcal M})=c^{\mathcal N}$ y $\pi(f^{\mathcal M}(\bar a))=f^{\mathcal N}(\pi\bar a)$. Para atómicas, $(\bar a)\in P^{\mathcal M}$ si y solo si $(\pi\bar a)\in P^{\mathcal N}$, y la igualdad se conserva porque $\pi$ es inyectiva. Los conectivos son directos. Para $\forall x\,\varphi$: $\mathcal M\models\forall x\,\varphi[s]$ si y solo si para todo $d\in M$, $\mathcal M\models\varphi[s[x\mapsto d]]$, si y solo si (hipótesis inductiva) para todo $d$, $\mathcal N\models\varphi[\pi\circ s[x\mapsto\pi(d)]]$. Como $\pi$ es sobreyectiva, $\pi(d)$ recorre todo $N$, y eso es $\mathcal N\models\forall x\,\varphi[\pi\circ s]$.

## Con la IA

### Prompt para la IA: Pedir contramodelos

```
Te doy un razonamiento en primer orden con premisas y conclusión. Si no es válido, dame el contramodelo más chico que encuentres, con el dominio y la interpretación de cada símbolo, y muéstrame cómo se evalúan las premisas y la conclusión con la definición de Tarski. Si crees que es válido, dímelo y no inventes un contramodelo.
```

### Prompt para la IA: Revisar un modelo

```
Te paso una estructura finita y una fórmula con tres cuantificadores anidados. Evalúala paso a paso, diciendo en cada cuantificador qué elemento es el testigo o el contraejemplo. Después yo cambio un par de la interpretación y tú me dices qué rama del árbol de evaluación cambió.
```

## La idea clave

Una estructura da un dominio no vacío y un significado a cada símbolo, y la definición de Tarski dice, por recursión sobre la fórmula, cuándo un enunciado es verdadero en ella. Con eso se definen los modelos de una teoría, la validez (verdad en todas las estructuras) y la consecuencia lógica (verdad en todos los modelos de las premisas), y todo se reduce a la satisfacibilidad. La asimetría es el corazón del capítulo: para afirmar que algo es válido hay que hablar de todos los modelos, finitos e infinitos, pero para refutarlo basta uno.

## Pruébate

### Pruébate

- **¿Qué tiene una estructura que no tiene una valuación proposicional?**
  Respuesta: Un dominio de objetos y una interpretación para cada constante, función y predicado; la valuación solo da verdadero o falso a cada letra.
- **¿Por qué hace falta una asignación para evaluar $\exists y\,\mathrm{Acusa}(x,y)$?**
  Respuesta: Porque $x$ es libre: su valor depende de a quién se refiera $x$. Para enunciados, por el lema de coincidencia, la asignación no importa.
- **¿Qué diferencia hay entre un testigo y un contraejemplo?**
  Respuesta: Un testigo es un elemento que hace verdadero un $\exists$; un contraejemplo es uno que hace falso un $\forall$.
- **¿Cómo se reduce $\Gamma\models\varphi$ a la satisfacibilidad?**
  Respuesta: $\Gamma\models\varphi$ si y solo si $\Gamma\cup\{\neg\varphi\}$ no tiene modelos.
- **¿Por qué el esquema de inducción de Peano tiene infinitos axiomas?**
  Respuesta: Porque en primer orden no se puede cuantificar sobre subconjuntos; se escribe un axioma por cada fórmula $\varphi$.
- **¿Por qué un buscador de modelos finitos no termina con un orden estricto sin máximo?**
  Respuesta: Porque esa teoría es satisfacible pero solo tiene modelos infinitos: ningún tamaño finito funciona.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la paradoja del mentiroso y cómo la usa Tarski para mostrar que un lenguaje no puede definir su propia verdad?
   Pista: busca «Tarski undefinability theorem liar paradox».
2. ¿Qué son los juegos de Ehrenfeucht-Fraïssé y para qué sirven en teoría de bases de datos?
   Pista: busca «Ehrenfeucht-Fraïssé games finite model theory».
3. ¿Qué es el espectro de un enunciado y qué dice el problema del espectro de Scholz?
   Pista: busca «spectrum problem Scholz 1952 NE».
4. ¿Qué es la «semántica de juegos» de Hintikka, en la que un verificador y un refutador eligen testigos?
   Pista: busca «game-theoretical semantics Hintikka».
5. ¿Por qué Alloy busca contramodelos en «ámbitos pequeños» y qué es la hipótesis del ámbito pequeño?
   Pista: busca «small scope hypothesis Alloy Jackson».

## Para saber más

### Para saber más

- [Tarski's Truth Definitions](https://plato.stanford.edu/entries/tarski-truth/) · la entrada de la Enciclopedia de Filosofía de Stanford sobre la definición de verdad, en inglés
- [Model Theory](https://plato.stanford.edu/entries/model-theory/) · la entrada de la misma enciclopedia sobre la teoría de modelos, en inglés
- [Alloy](https://alloytools.org/) · el lenguaje y analizador de Daniel Jackson para buscar contramodelos de especificaciones, en inglés
- [Sets, Logic, Computation](https://builds.openlogicproject.org/) · libro abierto del Open Logic Project con estructuras, satisfacción y teorías, en inglés
