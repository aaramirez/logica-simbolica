---
titulo: "Programación lógica con Prolog"
curso: "Lógica simbólica"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/logica-simbolica/08-prolog.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Programación lógica con Prolog

*Si las cláusulas se restringen a una forma muy simple, la resolución deja de ser un demostrador y se vuelve un lenguaje de programación. Así nació Prolog en Marsella, en 1972. Este capítulo muestra que un programa lógico es un conjunto de cláusulas de Horn, que ejecutarlo es buscar una refutación, que el orden de las cláusulas importa aunque la lógica diga que no, y que el acertijo de Mirador cabe en diez líneas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/08-prolog.html.

El material de Computación está en proceso de curado: puede tener errores.

## Cláusulas de Horn: hechos, reglas y consultas

En el capítulo 7, la resolución buscaba una contradicción entre cláusulas cualesquiera, y la búsqueda podía crecer sin control. Robert Kowalski, en Edimburgo, y Alain Colmerauer, en Marsella, notaron a comienzos de la década de 1970 que con una clase restringida de cláusulas la búsqueda se vuelve ordenada y predecible, tanto que se puede leer como la ejecución de un programa. En 1972, Colmerauer y Philippe Roussel escribieron el primer intérprete de **Prolog** (*PROgrammation en LOGique*, programación en lógica).

> **Imagínalo así.** Piensa en el reglamento de una biblioteca: «un socio puede retirar un libro si está al día con sus cuotas y no tiene préstamos vencidos». Para saber si un socio puede retirar un libro, el bibliotecario no razona en general: toma la regla, la aplica a ese socio y verifica las dos condiciones, cada una con otra regla o con un registro. Un programa en Prolog es ese reglamento escrito con precisión, y la consulta es la pregunta del bibliotecario.

Una **cláusula de Horn** (*Horn clause*), por Alfred Horn, que las estudió en 1951, es una cláusula con **a lo sumo un** literal positivo. Hay tres formas:

- **Hecho** (*fact*): un solo literal positivo, $\{A\}$. En Prolog: `siguiente(puerto, centro).`
- **Regla** (*rule*): un positivo y uno o más negativos, $\{A, \neg B_1, \ldots, \neg B_n\}$, que es la implicación $B_1 \wedge \cdots \wedge B_n \to A$. En Prolog se escribe al revés, con la conclusión primero: `A :- B1, ..., Bn.` y se lee «A, si B1 y … y Bn».
- **Consulta** u **objetivo** (*goal*): solo negativos, $\{\neg B_1, \ldots, \neg B_n\}$. En Prolog: `?- B1, ..., Bn.`

Los hechos y las reglas son **cláusulas definidas** (*definite clauses*): tienen exactamente un positivo. Un **programa lógico definido** es un conjunto finito de ellas. Por convención de Prolog, las variables empiezan con mayúscula y las constantes con minúscula.

La línea 1 del metro de Ciudad Ejemplo tiene cinco estaciones: Puerto, Centro, Mirador, San Rafael y Bellavista. Este programa la describe y define cuándo una estación viene después de otra:

```
siguiente(puerto, centro).
siguiente(centro, mirador).
siguiente(mirador, san_rafael).
siguiente(san_rafael, bellavista).

despues(X, Y) :- siguiente(X, Y).
despues(X, Y) :- siguiente(X, Z), despues(Z, Y).
```

Las dos reglas son una definición recursiva: $Y$ viene después de $X$ si es la siguiente, o si es posterior a la siguiente. La consulta `?- despues(centro, Y).` pregunta qué estaciones vienen después de Centro, y Prolog responde `Y = mirador`, luego `Y = san_rafael` y luego `Y = bellavista`.

*Diagrama: **Tres formas de una cláusula de Horn.** Tres columnas: hecho, regla y consulta. En cada una, arriba, la cláusula como conjunto de literales, con el positivo en verde y los negativos en rosa; al medio, la misma cláusula como implicación; abajo, cómo se escribe en Prolog. La consulta no tiene positivo: es la negación de lo que se quiere demostrar, como en la refutación del capítulo 7.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/08-prolog.html#08-diagrama-1))

¿Qué significa un programa así? Como en el capítulo 7, basta mirar las estructuras de Herbrand, y para los programas definidos hay una muy especial.

**Teorema 8.1** (modelo mínimo de Herbrand). Sea $P$ un programa definido. La intersección de cualquier familia no vacía de modelos de Herbrand de $P$ es un modelo de Herbrand de $P$. En particular, la intersección $M_P$ de todos ellos es el **menor modelo de Herbrand** (*least Herbrand model*), y para todo átomo base $A$, $P \models A$ si y solo si $A \in M_P$.

**Demostración · [Teorema 8.1](https://aaramirez.github.io/logica-simbolica/08-prolog.html#c8-modelo-minimo).** Identificamos cada estructura de Herbrand con el conjunto de átomos base que hace verdaderos. Sea $\{M_i\}$ una familia de modelos y $M = \bigcap_i M_i$. Tomemos una instancia base $A \leftarrow B_1, \ldots, B_n$ de una cláusula de $P$. Si todos los $B_j$ están en $M$, están en cada $M_i$, y como cada $M_i$ satisface la cláusula, $A \in M_i$ para todo $i$: $A \in M$. Así $M$ satisface todas las instancias base y, por el argumento de Herbrand del capítulo 7, todas las cláusulas. (Para un hecho, $n = 0$ y $A$ está en todos los $M_i$.) Para la segunda parte: si $P \models A$, $A$ es verdadero en todo modelo, en particular en todo modelo de Herbrand, y $A \in M_P$. Si $P \not\models A$, el conjunto de cláusulas $P \cup \{\neg A\}$ es satisfacible y, por el teorema de Herbrand, tiene un modelo de Herbrand, que es un modelo de $P$ sin $A$; entonces $A \notin M_P$. $\blacksquare$

∎

$M_P$ es «lo que el programa dice», y nada más. Para el metro, contiene los cuatro hechos de `siguiente` y los diez pares de `despues`. Maarten van Emden y Kowalski mostraron en 1976 que $M_P$ también se obtiene desde abajo: se parte de los hechos y se aplican las reglas una y otra vez hasta que no aparece nada nuevo. Esa idea vuelve al final del capítulo con Datalog.

Las cláusulas de Horn tienen otra ventaja: su satisfacibilidad proposicional se decide en tiempo lineal (William Dowling y Jean Gallier, 1984), mientras que para cláusulas cualesquiera es el problema SAT del capítulo 9. Basta propagar los hechos: si un conjunto de cláusulas de Horn es satisfacible, el conjunto de átomos que se deducen así es su menor modelo.

## La resolución SLD y el árbol de búsqueda

Ejecutar `?- despues(centro, Y).` es refutar la cláusula $\{\neg\, \mathrm{despues}(\mathsf{centro}, Y)\}$ junto con el programa. Con cláusulas de Horn, la refutación tiene una forma fija: cada paso toma la consulta del momento, elige un literal, lo resuelve con una cláusula del programa y produce una consulta nueva. Esa estrategia lineal se llama **resolución SLD** (*SLD resolution*, resolución lineal con función de selección para cláusulas definidas): la variante de la resolución lineal de Kowalski y Donald Kuehner (1971) para cláusulas definidas. El nombre se lo pusieron Krzysztof Apt y van Emden en 1982.

**Definición 8.2** (paso SLD). Sea $G = \leftarrow A_1, \ldots, A_m$ una consulta y $A_i$ el literal elegido por la **regla de selección** (*selection rule*). Si $C = B \leftarrow B_1, \ldots, B_k$ es una cláusula del programa con variables renombradas, y $\theta$ es el mgu de $A_i$ y $B$, la consulta siguiente es

$$
G' = \leftarrow (A_1, \ldots, A_{i-1}, B_1, \ldots, B_k, A_{i+1}, \ldots, A_m)\,\theta.
$$

Una **refutación SLD** es una sucesión de pasos que termina en la consulta vacía, $\square$. La composición de los unificadores, restringida a las variables de la consulta original, es la **respuesta calculada** (*computed answer*).

Prolog usa la regla de selección más simple: siempre el literal de la izquierda. Con eso, cada paso reemplaza la primera meta por el cuerpo de una cláusula, como una llamada a un procedimiento reemplaza la llamada por las instrucciones del procedimiento. Esa es la **lectura procedural** (*procedural interpretation*) de Kowalski (1974): una regla `A :- B1, B2.` se lee «para resolver A, resuelve B1 y después B2».

**Teorema 8.3** (corrección de la resolución SLD). Si $P \cup \{G\}$, con $G = \leftarrow A_1, \ldots, A_m$, tiene una refutación SLD con respuesta calculada $\theta$, entonces $P \models \forall\,(A_1 \wedge \cdots \wedge A_m)\theta$.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/logica-simbolica/08-prolog.html#c8-sld-correcta).** Por inducción en la longitud $n$ de la refutación. Si $n = 1$, $G$ tiene un solo literal $A_1$, que se resuelve con un hecho $B$ con mgu $\theta$; como $B$ se lee universal, $P \models \forall\, B\theta$, y $A_1\theta = B\theta$. Si $n > 1$, el primer paso usa la cláusula $B \leftarrow B_1, \ldots, B_k$ con mgu $\theta_1$ y produce $G'$, que tiene una refutación de largo $n - 1$ con respuesta $\theta'$. Por hipótesis, $P$ implica la clausura universal de cada literal de $G'\theta'$, es decir, de $A_j\theta_1\theta'$ para $j \neq i$ y de $B_l\theta_1\theta'$ para cada $l$. Como la cláusula es parte de $P$, de los $B_l\theta_1\theta'$ se sigue $B\theta_1\theta' = A_i\theta_1\theta'$. Con $\theta = \theta_1\theta'$, todos los $A_j\theta$ son consecuencia de $P$. $\blacksquare$

∎

La recíproca también vale: Keith Clark demostró en 1979 que, si $P \models \forall\, G\sigma$, hay una refutación SLD cuya respuesta calculada es al menos tan general como $\sigma$, con cualquier regla de selección. La demostración levanta una refutación base, como el lema de levantamiento del capítulo 7.

Todas las maneras de resolver una consulta forman el **árbol SLD** (*SLD tree*). La raíz es la consulta; cada nodo tiene un hijo por cada cláusula cuya cabeza unifica con la meta de la izquierda; las hojas son éxitos, $\square$, o fracasos, cuando ninguna cláusula unifica. Prolog recorre ese árbol **en profundidad** (*depth-first*), probando las cláusulas en el orden en que están escritas.

*Diagrama: **El árbol SLD de `despues(centro, Y)`.** El árbol, dibujado como un índice con sangría: cada nodo cuelga de su padre y queda una columna más a la derecha. Las filas están en el orden en que Prolog visita los nodos (la columna de la izquierda) y la segunda columna dice qué cláusula del programa se usó para llegar a cada una: c5 es la regla de la siguiente estación, c6 la recursiva y c1 a c4 los hechos. Las tres hojas verdes, $\square$, son éxitos, con su respuesta. Las dos hojas rojas del final son fracasos: Bellavista no tiene siguiente, así que ninguna cláusula unifica.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/08-prolog.html#08-diagrama-2))

> **Laboratorio interactivo: El árbol SLD animado: lanza una consulta y mira la búsqueda, los retrocesos y las respuestas**
>
> Elige un programa y una consulta, y pulsa «Paso». Cada paso agrega un nodo al árbol: el nodo actual se marca en azul, los éxitos en verde y los fracasos en rojo. Cuando una rama falla, el laboratorio vuelve al último nodo con alternativas pendientes: es el retroceso. «Siguiente respuesta» corre hasta el próximo éxito. Prueba el acertijo de Mirador y cuenta cuántas ramas recorre Prolog antes de encontrar la única solución.
>
> Cada fila es un nodo del árbol, en el orden en que Prolog lo visita; la sangría es la profundidad y el número morado, la cláusula usada. Azul: el nodo actual. Verde: éxito (□). Rojo: fracaso. Punteado: alternativas que un corte descartó.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/08-prolog.html#08-lab-1

### Práctica (en el navegador): La línea 1 del metro en SWISH, con la traza

Vas a cargar el programa del metro en SWISH, el Prolog de SWI-Prolog que corre en el navegador sin instalar nada ni registrarse, y a seguir la búsqueda con el depurador.

1. Abre [swish.swi-prolog.org](https://swish.swi-prolog.org/) y elige «Program» para crear un programa nuevo.
2. Pega el programa del metro de esta sección y agrega esta regla, que dice que $Y$ está dos estaciones después de $X$:

```
a_dos(X, Y) :- siguiente(X, Z), siguiente(Z, Y).
```

3. En el cuadro de consultas, abajo a la derecha, escribe `despues(centro, Y).` y pulsa «Run!». Pide más respuestas con «Next» hasta que no haya más.
4. Ahora escribe `trace, a_dos(X, Y).` y avanza con el botón de «paso hacia adentro» (la flecha que entra) del depurador gráfico.

**Qué observar:** el depurador muestra cada **puerto** (*port*) de la traza: `call` cuando Prolog intenta una meta, `exit` cuando la resuelve, `redo` cuando vuelve a ella para buscar otra respuesta y `fail` cuando se agotan las alternativas. En `a_dos(X, Y)` verás que primero liga `X = puerto` y `Z = centro`, resuelve el segundo `siguiente` con `Y = mirador`, y al pedir otra respuesta hace `redo` sobre el segundo `siguiente`, falla y vuelve al primero, que prueba la cláusula siguiente. Es el recorrido en profundidad del árbol SLD, con las cláusulas en el orden en que las escribiste.

## Retroceso, el corte y el orden de las cláusulas

Cuando una rama falla, Prolog deshace las ligaduras hechas desde la última decisión y prueba la cláusula siguiente en ese nodo. Ese mecanismo es el **retroceso** (*backtracking*), y cada nodo con alternativas pendientes es un **punto de elección** (*choice point*). Para deshacer rápido, Prolog anota en una pila llamada **rastro** (*trail*) qué variables ligó, y al retroceder las desliga hasta la marca del punto de elección. David H. D. Warren organizó todo esto en 1983 en una máquina abstracta, la **WAM** (*Warren Abstract Machine*), que todavía es la base de casi todas las implementaciones.

Recorrer el árbol en profundidad tiene un costo lógico. La resolución SLD es completa, pero un árbol puede tener ramas infinitas, y el recorrido en profundidad se mete en la primera que encuentre y nunca sale, aunque haya un éxito en otra rama. Por eso, en Prolog, **el orden importa**. Compara cuatro versiones de `despues`:

| Versión | Primera regla | Segunda regla | Con `despues(puerto, Y)` |
|---|---|---|---|
| A | caso base | `siguiente(X, Z), despues(Z, Y)` | las 4 respuestas, en orden, y termina |
| B | `siguiente(X, Z), despues(Z, Y)` | caso base | las 4, de la más lejana a la más cercana, y termina |
| C | caso base | `despues(X, Z), siguiente(Z, Y)` | las 4, pero al pedir una quinta no termina |
| D | `despues(X, Z), siguiente(Z, Y)` | caso base | no termina y no da ninguna |

Lógicamente, las cuatro son el mismo conjunto de cláusulas y tienen el mismo modelo mínimo. Lo que cambia es el árbol. En C y D, la regla empieza con `despues(X, Z)`: para resolverla, Prolog vuelve a llamar a `despues` con los mismos argumentos, sin haber avanzado ni una estación. Es la **recursión por la izquierda** (*left recursion*), el mismo problema que tienen los analizadores sintácticos descendentes con una gramática recursiva por la izquierda.

> **Laboratorio interactivo: Reordena las cláusulas y mira cómo la misma consulta termina, tarda o no termina**
>
> Elige el programa del metro e intercambia el orden de las dos reglas o el orden de las metas en la regla recursiva. Pulsa «Ejecutar» y mira las respuestas, el número de pasos y la gráfica de profundidad: si la profundidad sube sin parar, la búsqueda se metió en una rama infinita y el laboratorio la corta en 2.000 pasos. Después elige el acertijo de Mirador y compara generar las tres identidades antes de probar los dichos con probar cada dicho apenas se puede.
>
> La gráfica muestra la profundidad del nodo en que está Prolog en cada paso. Una búsqueda que termina sube y baja; una que se metió en una rama infinita sube en línea recta hasta el tope.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/08-prolog.html#08-lab-2

A veces el programador sabe que, una vez encontrada una respuesta, las demás alternativas no sirven. El **corte** (*cut*), que se escribe `!`, lo dice: cuando se ejecuta, descarta los puntos de elección pendientes desde que se eligió la cláusula que lo contiene. Por ejemplo:

```
primera_parada(X) :- siguiente(X, _), !.
```

Sin el corte, `primera_parada(X)` daría cuatro respuestas, una por cada estación que tiene siguiente. Con el corte, da solo `X = puerto` y no vuelve a buscar. Se distinguen dos usos. Un **corte verde** (*green cut*) solo poda ramas que no tenían más respuestas: ahorra trabajo sin cambiar lo que el programa calcula. Un **corte rojo** (*red cut*) poda respuestas que sí existían: el programa deja de significar lo que dicen sus cláusulas leídas como lógica. El corte de `primera_parada` es rojo.

*Diagrama: **El corte poda el árbol.** El árbol de `primera_parada(X)`. A la izquierda, sin corte: cuatro ramas, una por cada hecho de `siguiente`, y cuatro éxitos. A la derecha, con corte: la primera rama llega al `!`, que descarta las otras tres; aparecen punteadas y grises, con una tijera sobre la arista que las une al punto de elección. La flecha punteada muestra hasta dónde llega el corte: el nodo donde se eligió la cláusula de `primera_parada`.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/08-prolog.html#08-diagrama-3))

## Listas y recursión en Prolog

Prolog no tiene bucles. Lo que en otros lenguajes es un `for` aquí es una definición recursiva sobre una estructura de datos, casi siempre una lista. Una lista es el átomo `[]` (la lista vacía) o un par `[Cabeza|Cola]`, donde la cola es otra lista. `[puerto, centro, mirador]` abrevia `[puerto|[centro|[mirador|[]]]]`.

Las definiciones siguen la forma de la inducción estructural de Matemáticas discretas: un caso para `[]` y un caso para `[H|T]` que usa el resultado para `T`.

```
member(X, [X|_]).
member(X, [_|T]) :- member(X, T).

append([], L, L).
append([H|T], L, [H|R]) :- append(T, L, R).

ruta(X, X, [X]).
ruta(X, Y, [X|R]) :- siguiente(X, Z), ruta(Z, Y, R).
```

`member(X, L)` dice que $X$ es un elemento de $L$: o es la cabeza, o está en la cola. `append(A, B, C)` dice que $C$ es $A$ seguida de $B$. `ruta(X, Y, R)` dice que $R$ es la lista de estaciones del viaje de $X$ a $Y$.

Lo notable es que estas definiciones son **relaciones**, no funciones: no tienen entradas y salidas fijas. `append([puerto], [centro], C)` calcula `C = [puerto, centro]`. Pero `append(A, B, [puerto, centro, mirador])` pregunta de qué maneras se parte la lista en dos, y Prolog da las cuatro: `A = []` con `B = [puerto, centro, mirador]`, después `A = [puerto]`, y así. `ruta(puerto, Y, R)` enumera todos los viajes que salen de Puerto con su lista de estaciones, y `ruta(X, bellavista, [_, _, _])` pregunta desde dónde se llega a Bellavista pasando por exactamente tres estaciones: `X = mirador`.

*Diagrama: **Listas y relaciones.** Arriba, la lista `[puerto, centro, mirador]` como una cadena de pares: cada caja tiene la cabeza a la izquierda y una flecha a la cola a la derecha; la última apunta a `[]`. Abajo, la relación `append(A, B, [puerto, centro, mirador])` usada «al revés»: las cuatro maneras de cortar la cadena en dos, cada una con un corte rosa entre dos cajas.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/08-prolog.html#08-diagrama-4))

Las listas de Prolog se procesan con **recursión de cola** (*tail recursion*) cuando la llamada recursiva es la última meta, y la WAM la ejecuta sin acumular marcos en la pila, como un bucle. Por eso se usan **acumuladores** (*accumulators*): `invertir(L, R)` con un tercer argumento donde se va armando el resultado recorre la lista una sola vez, mientras que la definición ingenua con `append` tarda un tiempo cuadrático.

## La negación como falla y la hipótesis del mundo cerrado

Las cláusulas definidas no pueden tener conclusiones negativas: su modelo mínimo dice qué es verdadero y nada más. Pero un programa a menudo necesita preguntar «¿no es cierto que…?». Prolog ofrece `\+ G`, que se lee «no se puede demostrar G». Si la búsqueda de `G` falla después de recorrer todo su árbol, `\+ G` tiene éxito; si `G` tiene alguna demostración, `\+ G` falla. Keith Clark la llamó en 1978 **negación como falla** (*negation as failure*).

> **Imagínalo así.** Llamas a la estación y preguntas si hay un tren directo de Puerto a Bellavista. El encargado revisa el horario, no encuentra ninguno y te dice «no hay». No te dice «quizá hay uno que no está en el horario»: da por hecho que el horario está completo. Ese «no está anotado, así que es falso» es la negación como falla.

La negación como falla supone la **hipótesis del mundo cerrado** (*closed world assumption*), que Raymond Reiter formuló en 1978 para las bases de datos: lo que no se puede deducir es falso. Es la misma convención de una base de datos relacional: si un vuelo no está en la tabla, no existe. La lógica clásica, en cambio, supone un mundo abierto: si algo no se deduce, es desconocido, y quizá verdadero en algún modelo.

*Diagrama: **Mundo abierto y mundo cerrado.** La misma base de hechos, los cuatro tramos de la línea 1, y la misma pregunta: «¿hay un tramo directo de Puerto a Bellavista?». A la izquierda, la lógica clásica (mundo abierto): el hecho no se deduce, pero tampoco su negación; la respuesta es «no se sabe», porque hay modelos con el tramo y modelos sin él. A la derecha, Prolog (mundo cerrado): `\+ siguiente(puerto, bellavista)` tiene éxito y la respuesta es «no». Abajo, lo que cambia al agregar un hecho nuevo: en el mundo cerrado, una respuesta «no» puede volverse «sí».* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/08-prolog.html#08-diagrama-5))

Hay tres cosas que conviene saber de `\+`:

- **No es monótona** (*non-monotonic*). En la lógica clásica, agregar premisas nunca quita conclusiones. Con negación como falla, sí: si mañana se agrega el hecho `siguiente(puerto, bellavista)`, la conclusión `\+ siguiente(puerto, bellavista)` deja de valer.
- **Solo es segura con metas sin variables libres.** `\+ siguiente(X, centro)` no pregunta «¿hay un $X$ que no llega a Centro?», sino «¿es falso que alguna estación llegue a Centro?», y falla, porque Puerto llega. Llamar a `\+` con variables sin ligar se llama **floundering** (*tambaleo*). La regla práctica es generar primero los valores y negar después: `estacion(X), \+ siguiente(X, centro)`.
- **Tiene una lectura lógica.** Clark mostró que la negación como falla es correcta respecto de la **completación** (*completion*) del programa: leer cada predicado como un «si y solo si», de modo que las cláusulas de `siguiente` pasen a decir «$\mathrm{siguiente}(x, y)$ si y solo si $(x, y)$ es uno de los cuatro pares». Con esa lectura, lo que no está, es falso.

## El acertijo de Mirador en Prolog

Los acertijos de lógica son el terreno natural de Prolog: se escribe qué es una solución y la búsqueda con retroceso la encuentra. Cada vecino de Mirador es `caballero` o `bribon`, y lo que dice un caballero es verdad y lo que dice un bribón es mentira:

```
tipo(caballero).
tipo(bribon).

% coincide(T, V): un caballero dice lo verdadero y un bribón, lo falso.
coincide(caballero, verdad).
coincide(bribon, mentira).

% es_bribon(T, V): V es el valor de verdad de «alguien de tipo T es bribón».
es_bribon(bribon, verdad).
es_bribon(caballero, mentira).

% alguno_bribon(Ts, V): V es el valor de «al menos uno de la lista Ts es bribón».
alguno_bribon(Ts, verdad) :- member(bribon, Ts).
alguno_bribon(Ts, mentira) :- \+ member(bribon, Ts).

mirador(A, B, C) :-
    tipo(A), tipo(B), tipo(C),
    alguno_bribon([A, B, C], VA), coincide(A, VA),   % Alma: «al menos uno es bribón»
    es_bribon(A, VB), coincide(B, VB),               % Benito: «Alma es bribona»
    es_bribon(B, VC), coincide(C, VC).               % Celia: «Benito miente»
```

La consulta `?- mirador(A, B, C).` responde `A = caballero, B = bribon, C = caballero`, y al pedir otra, `false`: la solución es única. El programa es un **generar y probar** (*generate and test*): las tres primeras metas generan las 8 combinaciones de tipos y las siguientes descartan las que no cumplen los dichos. Fíjate en `alguno_bribon`: la segunda cláusula usa negación como falla sobre una lista ya generada, sin variables libres, así que es segura.

Lo bueno de tenerlo como programa es que el acertijo se agranda sin rehacer nada. Darío, un cuarto vecino, dice «Alma y yo somos del mismo tipo». Basta una relación para «del mismo tipo» y una regla más:

```
% igual(X, Y, V): V es el valor de «X e Y son del mismo tipo».
igual(T, T, verdad).
igual(X, Y, mentira) :- X \= Y.

con_dario(A, B, C, D) :-
    mirador(A, B, C),
    tipo(D), igual(A, D, VD), coincide(D, VD).   % Darío: «Alma y yo somos del mismo tipo»
```

Ahora `?- con_dario(A, B, C, D).` da **dos** respuestas: Darío puede ser caballero o bribón. La razón es lógica, no de Prolog: el dicho de Darío es $d \leftrightarrow (a \leftrightarrow d)$, que equivale a $a$, y no dice nada sobre $d$. Un caballero que lo dice dice la verdad; un bribón que lo dice miente, porque él y Alma son de tipos distintos. Ninguno de los dos se delata.

El acertijo de la cebra, con cinco casas y catorce pistas, se programa del mismo modo, con `member` sobre una lista de casas; en el capítulo 9 lo resolvemos como fórmula proposicional.

### Práctica (en el navegador): Mirador en SWISH: todas las soluciones, y un vecino que lo contradice

Vas a resolver el acertijo de Mirador en SWISH, pedir todas las soluciones y ver qué pasa al agregar un vecino cuyo dicho no puede cumplirse.

1. Abre [swish.swi-prolog.org](https://swish.swi-prolog.org/), crea un programa nuevo y pega el programa de Mirador de esta sección. En SWISH, `member/2` ya viene incluido.
2. Consulta `mirador(A, B, C).` y pide otra respuesta con «Next». Después consulta `findall(A-B-C, mirador(A, B, C), L).`, que junta todas las soluciones en una lista.
3. Agrega `igual/3` y `con_dario/4`, y consulta `findall(D, con_dario(_, _, _, D), L).`
4. Ahora agrega un vecino más que dice «Alma y yo somos de distinto tipo»:

```
niega(verdad, mentira).
niega(mentira, verdad).

con_otro(A, B, C, E) :-
    mirador(A, B, C),
    tipo(E), igual(A, E, V), niega(V, VE), coincide(E, VE).
```

5. Consulta `con_otro(A, B, C, E).`

**Qué observar:** `mirador` tiene una sola respuesta: «Next» contesta `false` y `findall` devuelve `L = [caballero-bribon-caballero]`. Con Darío, `findall` devuelve `[caballero, bribon]`: dos soluciones, porque su dicho no lo compromete. Con el vecino nuevo la respuesta es `false`: si es caballero, su dicho («Alma y yo somos distintos») es falso; si es bribón, su dicho es verdadero. Ninguno de los dos tipos puede pronunciarlo, así que el acertijo ampliado no tiene solución. Es la versión de Prolog de lo que en el capítulo 7 fue una refutación: el árbol SLD es finito y todas sus hojas son fracasos.

## Datalog y la herencia de Prolog en bases de datos y en sistemas de tipos

Si a Prolog se le quitan los símbolos de función y se exige que toda variable de la cabeza aparezca también en el cuerpo, queda **Datalog** (*Datalog*), un lenguaje de consultas que se estudió a fondo en los años ochenta. Sin funciones, el universo de Herbrand es finito: son las constantes del programa. El modelo mínimo es finito y se calcula siempre, en tiempo polinomial en el tamaño de los datos.

Datalog no se ejecuta como Prolog, de arriba abajo, sino **de abajo arriba** (*bottom-up*), con el operador de consecuencia inmediata de van Emden y Kowalski: $T_P(I)$ es el conjunto de cabezas de las instancias base de reglas cuyo cuerpo está en $I$, más los hechos. Se aplica desde el conjunto vacío hasta que no cambia:

$$
\emptyset \subseteq T_P(\emptyset) \subseteq T_P^2(\emptyset) \subseteq \cdots \subseteq T_P^n(\emptyset) = T_P^{n+1}(\emptyset) = M_P.
$$

Como el conjunto de átomos base es finito y la sucesión crece, se estabiliza. Con el metro, la primera vuelta agrega los cuatro hechos de `siguiente`; la segunda, los cuatro pares de `despues` que salen de la regla base; la tercera, los tres pares a dos estaciones; la cuarta, los dos a tres; la quinta, el único a cuatro, de Puerto a Bellavista; la sexta no agrega nada. Una versión más eficiente, la **evaluación seminaive** (*semi-naive evaluation*), en cada vuelta solo combina los hechos nuevos de la vuelta anterior.

*Diagrama: **Datalog de abajo arriba.** Seis columnas, una por vuelta de $T_P$, con los pares de `despues` del metro que se conocen en cada una. Los nuevos de cada vuelta van en azul y los anteriores en gris. La primera vuelta solo tiene los hechos de `siguiente`; la quinta agrega `despues(puerto, bellavista)`; la sexta no agrega nada: es el punto fijo, el modelo mínimo, con diez pares. A diferencia del árbol SLD, aquí no hay orden de cláusulas que pueda hacer que la búsqueda no termine.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/08-prolog.html#08-diagrama-6))

La herencia de Prolog y Datalog está en lugares que no llevan su nombre:

- **Bases de datos.** SQL agregó en 1999 las consultas recursivas, `WITH RECURSIVE`, que calculan exactamente el punto fijo de una regla como `despues`. Los cierres transitivos de una red de calles, de un organigrama o de un grafo de dependencias se escriben así. Las bases de datos relacionales están en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).
- **Análisis de programas.** CodeQL, el motor con el que GitHub busca vulnerabilidades en el código, usa un lenguaje de consultas que se evalúa como Datalog sobre una base de datos que representa el programa. Soufflé, un motor de Datalog de código abierto, ejecuta análisis de punteros para Java con miles de reglas.
- **Sistemas de tipos.** La inferencia de tipos de Hindley y Milner, que usan Haskell y OCaml, resuelve ecuaciones entre tipos con unificación, la misma del capítulo 7. La resolución de clases de tipos en Haskell y de *traits* en Rust busca instancias como Prolog busca cláusulas: Chalk, un prototipo del solucionador de *traits* de Rust, se basa en reglas lógicas al estilo de Prolog. Los sistemas de tipos se estudian en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/temario.html).

> **Un caso real.** En 2011, Watson, el sistema de IBM que respondía preguntas en lenguaje natural, ganó el concurso de televisión *Jeopardy!* frente a dos campeones humanos. Una parte de su análisis de las preguntas estaba escrita en Prolog. El sistema convertía cada pregunta en un árbol sintáctico y aplicaba un conjunto grande de reglas para reconocer patrones: qué tipo de respuesta se pedía, qué relaciones había entre las palabras, cuál era el foco de la pregunta. Los ingenieros de IBM explicaron en un artículo de ese año que eligieron Prolog porque esas reglas de patrones sobre árboles se escriben en él de forma directa, y que la unificación y el retroceso hacían el trabajo que en otro lenguaje habría que programar a mano.

> **En la práctica.** **Dónde se usa Prolog hoy.** SWI-Prolog, que mantiene Jan Wielemaker desde 1987, es la implementación libre más usada; Scryer Prolog, escrita en Rust, se ciñe al estándar ISO de 1995; y Ciao y SICStus se usan en investigación y en sistemas comerciales. Prolog aparece en la configuración de productos complejos, en la planificación, en el procesamiento de lenguaje con gramáticas de cláusulas definidas y en sistemas expertos. Su principal heredero, sin embargo, es Datalog, que está detrás de herramientas de análisis de código, de políticas de autorización y de sistemas de bases de datos que nunca dicen la palabra «lógica».

## Ejercicios

**Ejercicio 8.1** ★☆☆. Escribe una regla `entre(X, Y, Z)` que diga que la estación $Y$ está entre $X$ y $Z$ en la línea 1, usando solo `despues`. ¿Qué responde `entre(puerto, Y, mirador)`?

**Pista.** $Y$ viene después de $X$, y $Z$ viene después de $Y$.

**Solución**

`entre(X, Y, Z) :- despues(X, Y), despues(Y, Z).` La consulta responde `Y = centro` y, al pedir otra, `false`: entre Puerto y Mirador solo está Centro.

**Ejercicio 8.2** ★★☆. Dibuja el árbol SLD de `append(A, B, [puerto, centro])` con el programa de la sección de listas. ¿Cuántas hojas de éxito tiene y cuáles son las respuestas?

**Pista.** En cada nodo hay dos cláusulas posibles: la de la lista vacía y la de la cabeza.

**Solución.** La raíz tiene dos hijos. Con la primera cláusula, `A = []` y `B = [puerto, centro]`: éxito. Con la segunda, `A = [puerto|T]` y la meta pasa a `append(T, B, [centro])`, que se abre igual: éxito con `T = []`, `B = [centro]`, y otra rama que llega a `append(T', B, [])`, con éxito en `T' = []`, `B = []`. Ahí la segunda cláusula no unifica con `[]`, así que ese nodo tiene un solo hijo. Tres éxitos: `([], [puerto, centro])`, `([puerto], [centro])` y `([puerto, centro], [])`.

**Ejercicio 8.3** ★★★. Demuestra que si $P$ es un programa definido y $G$ una consulta sin variables, la respuesta de Prolog a `\+ G` es correcta respecto del modelo mínimo: si el árbol SLD de $G$ es finito y todas sus hojas son fracasos, entonces $G \notin M_P$.

**Pista.** Usa la completitud de la resolución SLD de Clark: si $G$ estuviera en $M_P$, ¿qué tendría que existir?

**Solución.** Si $G \in M_P$, por el teorema [Teorema 8.1](https://aaramirez.github.io/logica-simbolica/08-prolog.html#c8-modelo-minimo), $P \models G$. Por la completitud de Clark, con la regla de selección de Prolog hay una refutación SLD de $P \cup \{\leftarrow G\}$, que es una rama del árbol SLD de $G$ que termina en $\square$. Pero todas las hojas del árbol, que es finito, son fracasos, así que esa rama no existe. Entonces $G \notin M_P$.

## La idea clave

Un programa en Prolog es un conjunto de cláusulas de Horn: hechos, reglas y una consulta. Su significado es el menor modelo de Herbrand, el conjunto de átomos que el programa obliga a ser verdaderos. Ejecutarlo es buscar una refutación SLD de la consulta, siempre por la meta de la izquierda y con las cláusulas en el orden en que se escribieron, recorriendo el árbol en profundidad y retrocediendo al fallar. La búsqueda es correcta, pero puede perderse en una rama infinita, así que el orden de las cláusulas y de las metas importa aunque la lógica no lo vea. El corte poda el árbol y la negación como falla supone un mundo cerrado. Datalog, sin funciones y evaluado de abajo arriba, siempre termina y vive en bases de datos, analizadores de código y sistemas de tipos. Un programa lógico dice qué es verdad, y la búsqueda de una demostración es la ejecución.

## Pruébate

### Pruébate

- **¿Qué es una cláusula de Horn y cuáles son sus tres formas en Prolog?**
  Respuesta: Una cláusula con a lo sumo un literal positivo. Con un positivo y nada más es un hecho; con un positivo y negativos, una regla `A :- B1, ..., Bn`; sin positivo, una consulta.
- **¿Qué regla de selección usa Prolog y en qué orden prueba las cláusulas?**
  Respuesta: Siempre elige la meta de más a la izquierda, y prueba las cláusulas de arriba abajo, en el orden en que están en el programa, recorriendo el árbol SLD en profundidad.
- **¿Por qué `despues(X, Y) :- despues(X, Z), siguiente(Z, Y).` como primera regla hace que la consulta no termine?**
  Respuesta: Porque para resolver `despues(X, Y)` la primera meta vuelve a ser `despues` con los mismos argumentos, sin haber consumido ninguna estación: el árbol SLD tiene una rama infinita a la izquierda y el recorrido en profundidad no sale de ella.
- **¿Qué diferencia hay entre un corte verde y uno rojo?**
  Respuesta: El verde solo poda ramas sin más respuestas y no cambia lo que el programa calcula; el rojo poda respuestas que existían, así que el programa deja de significar lo que dicen sus cláusulas leídas como lógica.
- **¿Por qué `\+ siguiente(X, centro)` falla aunque haya estaciones que no llegan a Centro?**
  Respuesta: Porque con `X` sin ligar, `siguiente(X, centro)` tiene una demostración (`X = puerto`), y `\+` falla en cuanto la meta tiene alguna. La negación como falla solo es segura con metas sin variables libres.
- **¿Por qué un programa Datalog siempre termina?**
  Respuesta: Porque no tiene símbolos de función: el universo de Herbrand son las constantes del programa y el conjunto de átomos base es finito. La evaluación de abajo arriba agrega átomos y nunca quita, así que llega a un punto fijo en un número finito de vueltas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las gramáticas de cláusulas definidas (DCG) y cómo se usan en Prolog para analizar oraciones?
   Pista: busca «Definite Clause Grammars Prolog phrase/2».
2. ¿Qué es la tabulación (*tabling*) en Prolog y cómo evita que la recursión por la izquierda no termine?
   Pista: busca «SWI-Prolog tabling left recursion SLG resolution».
3. ¿Qué es la programación lógica con restricciones y qué hace la biblioteca CLP(FD)?
   Pista: busca «CLP(FD) Prolog constraint logic programming».
4. ¿Qué es la semántica de modelos estables y cómo se relaciona con la programación con conjuntos de respuestas (*answer set programming*)?
   Pista: busca «stable model semantics Gelfond Lifschitz answer set programming».
5. ¿Qué fue el proyecto japonés de computadoras de quinta generación y por qué eligió la programación lógica?
   Pista: busca «Fifth Generation Computer Systems project logic programming 1982».

## Para saber más

### Para saber más

- [SWISH](https://swish.swi-prolog.org/) · el Prolog de SWI-Prolog en el navegador, sin instalar nada, el de las prácticas
- [Learn Prolog Now!](https://lpn.swi-prolog.org/) · el curso abierto de Blackburn, Bos y Striegnitz, con ejercicios que corren en la página, en inglés
- [The Power of Prolog](https://www.metalevel.at/prolog) · el libro en línea de Markus Triska sobre Prolog moderno, con capítulos sobre el corte, la negación y la pureza, en inglés
- [Soufflé](https://souffle-lang.github.io/) · el motor de Datalog de código abierto, con tutoriales de análisis de programas, en inglés
- [SWI-Prolog](https://www.swi-prolog.org/) · el sitio de la implementación, con el manual y las descargas para Windows, macOS y Linux, en inglés
