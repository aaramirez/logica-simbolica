---
titulo: "Satisfacibilidad: DPLL y CDCL"
curso: "Lógica simbólica"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/logica-simbolica/09-sat.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Satisfacibilidad: DPLL y CDCL

*¿Hay alguna manera de dar valores a estas variables para que todas las cláusulas se cumplan? La pregunta parece de juguete, y es el problema más estudiado de la computación. No se conoce un algoritmo rápido para él en general, y sin embargo los solucionadores de hoy resuelven fórmulas con millones de cláusulas que salen de chips, de horarios y de dependencias de programas. Este capítulo explica cómo: propagar lo obligado, decidir lo demás y, sobre todo, aprender de cada conflicto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/09-sat.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema SAT y por qué todo cabe en él

En el capítulo 7, la resolución buscaba una contradicción. Ahora la pregunta es la contraria: buscar un modelo. Para el acertijo de Mirador, con $a$, $b$ y $c$ por «Alma, Benito y Celia son caballeros», los tres dichos dan seis cláusulas:

$$
\{\neg a, \neg b, \neg c\},\ \{a\},\ \{\neg a, \neg b\},\ \{a, b\},\ \{\neg b, \neg c\},\ \{b, c\}. \quad \text{(Mirador)}\tag{9.1}
$$

Las dos primeras salen de $a \leftrightarrow (\neg a \vee \neg b \vee \neg c)$, el dicho de Alma; las otras cuatro, de $b \leftrightarrow \neg a$ y $c \leftrightarrow \neg b$.

**Definición 9.1** (el problema SAT). Una fórmula en forma normal conjuntiva (FNC; *CNF*, *conjunctive normal form*) es un conjunto finito de cláusulas. El problema de la **satisfacibilidad** (*satisfiability*, SAT) es: dada una fórmula $F$ en FNC, decidir si existe una valuación $v$ de sus variables que hace verdadera al menos un literal de cada cláusula. Si existe, $v$ es un **modelo** de $F$ y $F$ es satisfacible (SAT); si no, $F$ es insatisfacible (UNSAT).

> **Imagínalo así.** Piensa en el tablero de interruptores de un edificio, cada uno arriba o abajo, y en una lista de condiciones del tipo «la luz del pasillo prende si el interruptor 3 está arriba o el 7 está abajo». SAT pregunta si existe una posición de todos los interruptores que prenda todas las luces. Probar todas las posiciones funciona, pero con 100 interruptores son $2^{100}$, más que los nanosegundos transcurridos desde el Big Bang. Un solucionador SAT es un electricista que no prueba a ciegas: deduce qué interruptores están obligados, prueba los demás y, cuando algo falla, anota por qué para no volver a fallar igual.

Como vimos en el capítulo 2, en 1971 Stephen Cook demostró que SAT es **NP-completo** (*NP-complete*): cualquier problema cuya solución se pueda verificar en tiempo polinomial se traduce, en tiempo polinomial, a una instancia de SAT. Leonid Levin llegó al mismo resultado por su cuenta en la Unión Soviética, y por eso se llama teorema de **Cook-Levin**. En 1972, Richard Karp sumó 21 problemas clásicos, como colorear grafos. La demostración, que codifica la ejecución de una máquina de Turing como una fórmula, está en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html). Lo que importa aquí es la consecuencia práctica: un buen solucionador SAT sirve para todos esos problemas a la vez.

Para llevar cualquier fórmula a cláusulas no se distribuye, porque la fórmula puede crecer exponencialmente: se usa la transformación de Tseitin del capítulo 2, que agrega una variable por conectivo y da una FNC equisatisfacible de tamaño lineal. Además, cada modelo de la fórmula se extiende de una sola manera a un modelo de la FNC, así que Tseitin tampoco cambia el **número** de modelos.

No todo SAT es difícil. Si cada cláusula tiene a lo sumo dos literales, **2-SAT**, se decide en tiempo lineal (Bengt Aspvall, Michael Plass y Robert Tarjan, 1979), y el ejercicio 3 da un algoritmo polinomial. Las cláusulas de Horn del capítulo 8 también se deciden en tiempo lineal. Con tres literales por cláusula, **3-SAT**, ya es NP-completo.

*Diagrama: **De un acertijo a un modelo.** Cinco cajas de izquierda a derecha. Los tres dichos de Mirador en castellano; las tres equivalencias; las seis cláusulas de la ecuación [(9.1)](https://aaramirez.github.io/logica-simbolica/09-sat.html#eq:c9-mirador); el archivo en formato DIMACS, con la línea `p cnf 3 6` y una cláusula por línea, terminada en 0; y la respuesta del solucionador, `SAT` con el modelo `1 -2 3`, que se lee «Alma caballero, Benito bribón, Celia caballero», con caballero en azul y bribón en rojo.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/09-sat.html#09-diagrama-1))

## DPLL: propagación unitaria y literales puros

En 1960, Martin Davis y Hilary Putnam propusieron eliminar variables por resolución, lo que gastaba demasiada memoria. En 1962, Davis, George Logemann y Donald Loveland lo cambiaron por una búsqueda con retroceso, que se conoce por las cuatro iniciales: **DPLL**. Trabaja con una valuación parcial y tres reglas:

- **Propagación unitaria** (*unit propagation*). Si en una cláusula todos los literales son falsos menos uno, sin valor, ese literal tiene que ser verdadero. Es la regla que más trabaja.
- **Literal puro** (*pure literal*). Si una variable aparece solo positiva (o solo negada) en las cláusulas que faltan por cumplir, se le da el valor que hace verdaderas esas apariciones: no puede estorbar a ninguna.
- **Decisión** (*decision*). Si no hay nada obligado, se elige una variable sin valor y se prueba un valor; si eso lleva a una cláusula con todos sus literales falsos, un **conflicto** (*conflict*), se retrocede y se prueba el otro.

Con Mirador, DPLL no decide nada. La cláusula $\{a\}$ ya es unitaria: $a = 1$. Entonces $\{\neg a, \neg b\}$ queda con un solo literal libre: $b = 0$. Entonces $\{b, c\}$ obliga $c = 1$. Las seis cláusulas quedan satisfechas, con cero decisiones: es la misma cadena de razonamiento de los capítulos anteriores, hecha por una máquina. Si se quita el dicho de Alma quedan cuatro cláusulas sin ninguna unitaria; DPLL decide $a = 1$, propaga $b = 0$ y $c = 1$, y encuentra el modelo. Al pedirle otro, aparece $a = 0$, $b = 1$, $c = 0$: sin Alma, el acertijo tiene dos soluciones.

**Teorema 9.2** (corrección y terminación de DPLL). Para toda fórmula $F$ en FNC con $n$ variables, DPLL termina, y responde SAT con un modelo si y solo si $F$ es satisfacible.

**Demostración · [Teorema 9.2](https://aaramirez.github.io/logica-simbolica/09-sat.html#c9-dpll).** Escribimos $F|_\ell$ para la fórmula que queda al hacer verdadero el literal $\ell$: se borran las cláusulas que contienen $\ell$ y se quita $\bar\ell$ de las demás. Basta ver que cada regla conserva la satisfacibilidad. **Propagación**: si $\{\ell\}$ está en $F$, todo modelo de $F$ hace verdadero $\ell$, así que $F$ es satisfacible si y solo si $F|_\ell$ lo es. **Literal puro**: si $\bar\ell$ no aparece en $F$ y $v \models F$, la valuación $v'$ que coincide con $v$ salvo que hace verdadero $\ell$ también es modelo: las cláusulas con $\ell$ se cumplen y ninguna cláusula pierde un literal verdadero, porque ninguna contiene $\bar\ell$. **Decisión**: $F$ es satisfacible si y solo si $F|_x$ o $F|_{\neg x}$ lo es, porque todo modelo da a $x$ algún valor. **Terminación**: cada regla le da valor a una variable más, así que cada rama tiene a lo sumo $n$ pasos, y el árbol, a lo sumo $2^n$ hojas. Por inducción en el número de variables sin valor, DPLL responde SAT exactamente cuando llega a una fórmula sin cláusulas (todas cumplidas), y la valuación de esa rama es un modelo; responde UNSAT solo si las dos ramas de cada decisión terminaron en conflicto, es decir, si ni $F|_x$ ni $F|_{\neg x}$ son satisfacibles. $\blacksquare$

∎

*Diagrama: **DPLL sobre la ronda de la junta con tres vecinos.** Las seis cláusulas de $a \leftrightarrow \neg b$, $b \leftrightarrow \neg c$ y $c \leftrightarrow \neg a$ arriba. Debajo, el árbol: una sola decisión, $a$. En la rama $a = 1$, la propagación da $b = 0$ y luego $c = 1$, y la cláusula $\{\neg c, \neg a\}$ queda con todos sus literales falsos: conflicto. En la rama $a = 0$, la propagación da $b = 1$ y $c = 0$, y falla $\{c, a\}$. Las dos ramas fallan: la ronda con un número impar de vecinos no tiene solución, como en el capítulo 4.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/09-sat.html#09-diagrama-2))

> **Laboratorio interactivo: DPLL animado: mira decisiones, propagaciones y retrocesos sobre una fórmula pequeña**
>
> Elige una fórmula y pulsa «Paso». Arriba ves la valuación parcial en orden: decisiones en rosa, propagaciones en ámbar, con el número de la cláusula que las obligó, y literales puros en verde. Abajo, las cláusulas cambian de color al cumplirse, al quedar unitarias o al entrar en conflicto. Resuelve Mirador con cero decisiones; después quita la propagación unitaria y cuenta cuántas decisiones necesita. Con Mirador sin Alma, usa «Buscar otro modelo» para encontrar las dos soluciones.
>
> Arriba, la asignación en orden: rosa, decisión (punteada si es una decisión invertida al retroceder); ámbar, propagación unitaria con la cláusula que la obligó; verde, literal puro. Abajo, las cláusulas: verdes las satisfechas, ámbar las unitarias, roja la del conflicto.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/09-sat.html#09-lab-1

Un árbol de DPLL que termina en UNSAT es, leído de abajo arriba, una refutación por resolución en forma de árbol: cada conflicto es una cláusula del árbol y cada decisión con sus dos ramas fallidas es una resolución sobre la variable decidida. Por eso las cotas inferiores de la resolución valen para DPLL: el palomar de Armin Haken, del capítulo 7, le cuesta un número exponencial de pasos.

## CDCL: aprender cláusulas de los conflictos y saltar hacia atrás

DPLL tiene una debilidad: al retroceder olvida por qué falló. Si un conflicto se debía a dos decisiones antiguas, DPLL vuelve a la última decisión, que no tenía nada que ver, y repite el mismo conflicto en cada rama. João Marques-Silva y Karem Sakallah, en el solucionador GRASP de 1996, y Roberto Bayardo y Robert Schrag, al año siguiente, propusieron analizar cada conflicto, guardar la causa como una cláusula nueva y saltar directo al nivel culpable. Es el **aprendizaje de cláusulas guiado por conflictos** (*conflict-driven clause learning*, CDCL).

Cada asignación tiene un **nivel de decisión** (*decision level*): la cantidad de decisiones tomadas cuando se hizo. El **grafo de implicaciones** (*implication graph*) tiene un nodo por asignación y flechas desde las asignaciones que obligaron cada propagación. Tomemos estas seis cláusulas:

$$
c_1 = \{\neg x_1, x_2\},\ c_2 = \{\neg x_1, x_3, x_7\},\ c_3 = \{\neg x_2, \neg x_3, x_4\},
$$

$$
c_4 = \{\neg x_4, x_5, x_8\},\ c_5 = \{\neg x_4, x_6, x_9\},\ c_6 = \{\neg x_5, \neg x_6\}.
$$

El solucionador decide $x_9 = 0$ en el nivel 1, $x_8 = 0$ en el 2, $x_7 = 0$ en el 3 y $x_1 = 1$ en el 4. En el nivel 4 se propagan $x_2$ por $c_1$, $x_3$ por $c_2$, $x_4$ por $c_3$, $x_5$ por $c_4$ y $x_6$ por $c_5$, y $c_6$ queda en conflicto.

El análisis empieza en la cláusula del conflicto y **resuelve hacia atrás** con la razón de cada propagación del nivel actual, siempre la más reciente, hasta que quede un solo literal de ese nivel:

$$
\{\neg x_5, \neg x_6\} \xrightarrow{\;c_5\;} \{\neg x_5, \neg x_4, x_9\} \xrightarrow{\;c_4\;} \{\neg x_4, x_8, x_9\}.\tag{9.2}
$$

El único literal del nivel 4 que queda es $\neg x_4$: $x_4$ es el **primer punto de implicación única** (*first unique implication point*, 1UIP), un nodo por el que pasan todos los caminos de la decisión del nivel 4 al conflicto. La cláusula aprendida, $\{\neg x_4, x_8, x_9\}$, dice «si $x_8$ y $x_9$ son falsas, $x_4$ también»: es la causa real, y no menciona $x_7$ ni $x_1$.

Ahora viene el **salto hacia atrás** (*backjumping*): se vuelve al nivel más alto entre los otros literales de la cláusula aprendida, el 2, deshaciendo también el nivel 3, que no tenía nada que ver. En el nivel 2 la cláusula aprendida es unitaria y obliga $x_4 = 0$, sin decidir nada.

**Lema 9.3** (lo aprendido es consecuencia). Toda cláusula que CDCL aprende es consecuencia lógica de la fórmula original: si $F$ es la fórmula y $C$ la cláusula aprendida, $F \models C$.

**Demostración · [Lema 9.3](https://aaramirez.github.io/logica-simbolica/09-sat.html#c9-aprendida).** Por inducción en el número de cláusulas aprendidas. La cláusula del conflicto y las razones de las propagaciones son cláusulas de $F$ o cláusulas aprendidas antes, que por hipótesis inductiva son consecuencia de $F$. El análisis produce $C$ con una sucesión de resoluciones entre esas cláusulas, como en [(9.2)](https://aaramirez.github.io/logica-simbolica/09-sat.html#eq:c9-analisis), y la resolución es correcta (capítulo 7): cada resolvente es consecuencia de sus dos premisas. Por transitividad, $F \models C$. $\blacksquare$

∎

Agregar $C$, entonces, no cambia los modelos de $F$. Y CDCL ya no se puede perder dando vueltas.

**Teorema 9.4** (terminación de CDCL). Si la propagación unitaria se corre hasta el final en cada nivel y las cláusulas aprendidas no se borran, CDCL termina, y responde UNSAT solo si $F$ es insatisfacible.

**Demostración · [Teorema 9.4](https://aaramirez.github.io/logica-simbolica/09-sat.html#c9-cdcl-termina).** Veamos que cada cláusula aprendida $C$ es nueva. Sea $k$ el nivel del conflicto, $u$ el literal 1UIP de $C$ y $j < k$ el nivel más alto entre los demás literales de $C$. Al terminar la propagación del nivel $j$, todos los literales de $C$ salvo $u$ ya eran falsos, y $u$ no tenía valor, porque recibió uno recién en el nivel $k$. Si $C$ hubiera estado en la base de cláusulas, habría sido unitaria en ese momento y la propagación habría dado valor a $u$ en el nivel $j$: contradicción. Así que $C$ no estaba. Con $n$ variables hay a lo sumo $3^n$ cláusulas distintas, así que hay un número finito de conflictos, y entre dos conflictos hay a lo sumo $n$ decisiones. Por lo tanto CDCL termina. Responde UNSAT cuando aparece un conflicto en el nivel 0, sin decisiones; entonces la cláusula vacía se obtiene por resolución de cláusulas que, por el lema [Lema 9.3](https://aaramirez.github.io/logica-simbolica/09-sat.html#c9-aprendida), son consecuencia de $F$, y $F$ es insatisfacible. $\blacksquare$

∎

*Diagrama: **El grafo de implicaciones del ejemplo.** Cada nodo es una asignación con su nivel. Las decisiones, en rosa, son $x_1 = 1$ en el nivel 4, a la izquierda, y $x_7$, $x_8$ y $x_9$ en los niveles 3, 2 y 1, arriba y abajo, junto a lo que obligan. En ámbar, lo que propaga el nivel 4: $x_2$, $x_3$, $x_5$ y $x_6$; en morado, $x_4$, el 1UIP; en rojo, el conflicto $\kappa$. Cada flecha lleva la cláusula que obligó la propagación. Un borde punteado morado encierra el lado del conflicto: $x_5$, $x_6$ y $\kappa$. Las flechas que entran a él salen de $x_4$, $x_8$ y $x_9$, y esos tres nodos dan la cláusula aprendida $\{\neg x_4, x_8, x_9\}$. Abajo, el salto del nivel 4 al nivel 2.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/09-sat.html#09-diagrama-3))

> **Laboratorio interactivo: El grafo de implicaciones de CDCL: provoca un conflicto y mira la cláusula que se aprende**
>
> Pulsa «Decisión sugerida» cuatro veces para reproducir el ejemplo del texto, o toma tus propias decisiones con la lista de variables. Después de cada decisión corre la propagación y el grafo crece una fila. Al llegar al conflicto, el laboratorio muestra el análisis paso a paso, el 1UIP y la cláusula aprendida; pulsa «Aprender y saltar atrás» y mira a qué nivel vuelve y qué propaga la cláusula nueva. Sigue con «Decisión sugerida» hasta el segundo conflicto y compara las dos cláusulas aprendidas.
>
> Cada nodo es una asignación, con su nivel (x9=0@1 es «x9 vale 0, decidido en el nivel 1»). Rosa: decisiones. Ámbar: implicadas por propagación; las flechas salen de las asignaciones que las obligaron y llevan el número de la cláusula. Rojo: el conflicto κ. Morado: el primer punto de implicación única (1UIP) y los nodos que entran a la cláusula aprendida. La decisión sugerida reproduce el ejemplo del capítulo: x9 = 0, x8 = 0, x7 = 0 y x1 = 1.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/09-sat.html#09-lab-2

Para que esto sea rápido con millones de cláusulas hace falta un truco de implementación. El solucionador Chaff de Matthew Moskewicz, Conor Madigan, Ying Zhao, Lintao Zhang y Sharad Malik (Princeton, 2001) introdujo los **dos literales vigilados** (*two watched literals*): cada cláusula vigila dos de sus literales no falsos, y solo se revisa cuando uno de los dos se vuelve falso. Una cláusula de cien literales no se mira cada vez que cambia uno de sus otros 98, y al retroceder no hay que actualizar nada. El mismo grupo mostró ese año que el esquema 1UIP aprende mejores cláusulas que las alternativas.

## Heurísticas: VSIDS y reinicios

CDCL deja dos preguntas abiertas: qué variable decidir y con qué valor. Chaff también propuso **VSIDS** (*Variable State Independent Decaying Sum*): cada variable tiene una actividad que sube cada vez que aparece en una cláusula aprendida o en su análisis, y todas las actividades se multiplican por un factor menor que 1 cada cierto número de conflictos. Se decide la variable más activa. El efecto es que el solucionador se concentra en la parte del problema donde están los conflictos recientes, como quien revisa primero los cables que fallaron hace poco. MiniSat, de Niklas Eén y Niklas Sörensson (2003), lo dejó en unas 600 líneas de C++, base de casi todos los solucionadores posteriores.

Para el valor, el **guardado de fase** (*phase saving*), de Knot Pipatsrisawat y Adnan Darwiche (2007), repite el último valor que tuvo la variable. Así, un salto hacia atrás no destruye las partes de la valuación que ya funcionaban.

Los **reinicios** (*restarts*) parecen contradecir todo lo anterior: cada tanto, el solucionador borra todas las decisiones y vuelve al nivel 0, pero conserva las cláusulas aprendidas, las actividades y las fases. Carla Gomes, Bart Selman y Henry Kautz mostraron en 1998 que unas pocas malas decisiones al principio pueden costar órdenes de magnitud: los tiempos tienen **colas pesadas** (*heavy tails*). Reiniciar corta esas corridas malas. Un calendario común es la sucesión de Michael Luby, Alistair Sinclair y David Zuckerman (1993): 1, 1, 2, 1, 1, 2, 4, 1, 1, 2, 1, 1, 2, 4, 8, … multiplicada por unos cien conflictos.

Por último, las cláusulas aprendidas crecen sin límite y hay que borrar algunas. Glucose, de Gilles Audemard y Laurent Simon (2009), conserva las de **LBD** (*literal block distance*) bajo: las que tocan pocos niveles de decisión distintos. Borrar rompe la hipótesis del teorema [Teorema 9.4](https://aaramirez.github.io/logica-simbolica/09-sat.html#c9-cdcl-termina), y los solucionadores la recuperan conservando cada vez más cláusulas.

## Codificar problemas: sudoku, horarios y el acertijo de la cebra

Un solucionador SAT es tan útil como la codificación que se le da. El **sudoku** de 9 × 9 se codifica con 729 variables $x_{f,c,v}$, «en la fila $f$, columna $c$, va el dígito $v$», y tres tipos de cláusulas:

- **Cada casilla tiene algún dígito**: $\{x_{f,c,1}, \ldots, x_{f,c,9}\}$ para cada casilla; 81 cláusulas.
- **Ningún grupo repite dígito**: para cada fila, columna y caja de 3 × 3, cada dígito y cada par de casillas del grupo, $\{\neg x_{f,c,v}, \neg x_{f',c',v}\}$. Son 27 grupos, 9 dígitos y 36 pares: 8.748 cláusulas.
- **Las pistas**: una cláusula unitaria por cada número dado.

Esa es la **codificación mínima**. La **extendida** agrega cláusulas redundantes: «ninguna casilla tiene dos dígitos» (2.916) y «cada dígito aparece en cada grupo» (243). No cambian las soluciones, porque se deducen de las otras (es el ejercicio 2), pero le dan a la propagación más por dónde empezar. En el laboratorio, un sudoku difícil de 21 pistas necesita 1.021 decisiones con la codificación mínima y 27 con la extendida; uno fácil se resuelve sin ninguna decisión, solo propagando.

*Diagrama: **El sudoku como SAT.** A la izquierda, una casilla del tablero abierta en sus nueve variables, una por dígito, con la cláusula «al menos uno». Al centro, una fila del tablero, con dos casillas unidas por la cláusula «no las dos con el 5». A la derecha, la cuenta: 729 variables; 81 cláusulas de casilla, 8.748 de grupo y las de las pistas en la codificación mínima, y las 3.159 redundantes que agrega la extendida.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/09-sat.html#09-diagrama-4))

> **Laboratorio interactivo: El sudoku como SAT: genera las cláusulas, resuelve y compara cuántas decisiones necesita**
>
> Elige un sudoku y pulsa «Resolver». El laboratorio genera las cláusulas, cuenta cuántas hay de cada tipo, las resuelve con DPLL y dibuja la solución: las pistas en negro y lo deducido en azul. Prueba el sudoku difícil con la codificación mínima y con la extendida, y después quita la propagación unitaria. La tabla guarda las corridas para comparar decisiones y conflictos.
>
> Cada casilla y cada dígito es una variable: x(f, c, v) dice «en la fila f, columna c, va el dígito v». En negro, las pistas; en azul, lo que dedujo el resolvedor. Sin propagación, el resolvedor solo decide y retrocede; se corta en 100.000 decisiones.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/09-sat.html#09-lab-3

La cláusula «no las dos» para todos los pares se llama codificación **por pares** (*pairwise*) de **a lo sumo uno** (*at-most-one*), y con $n$ variables usa $n(n-1)/2$ cláusulas. Para $n$ grande conviene el **contador secuencial** (*sequential counter*) de Carsten Sinz (2005), que agrega $n - 1$ variables auxiliares $s_i$, «alguna de las $i$ primeras es verdadera», y usa $3n - 4$ cláusulas: $\{\neg x_i, s_i\}$, $\{\neg s_{i-1}, s_i\}$ y $\{\neg s_{i-1}, \neg x_i\}$.

Los **horarios** se codifican igual. Con $x_{m,h}$ por «la materia $m$ va en la franja $h$», se pide que cada materia tenga una franja (una cláusula larga), que dos materias con el mismo profesor o con estudiantes en común no compartan franja ($\{\neg x_{m,h}, \neg x_{m',h}\}$) y que cada sala tenga a lo sumo una materia por franja (a lo sumo uno). Las preferencias, como «mejor no a las 7», se tratan con MaxSAT.

El **acertijo de la cebra**, que la revista *Life International* publicó en 1962, es el clásico de esta familia: cinco casas en fila, cinco atributos con cinco valores cada uno y catorce pistas. Con una variable por valor y casa salen 125 variables. Las condiciones «cada valor está en una casa exactamente» y «cada casa tiene un valor de cada atributo», más las pistas, dan 612 cláusulas. Un solucionador la resuelve en alrededor de un milisegundo, y al bloquear esa solución y volver a preguntar responde UNSAT: es única.

## El formato DIMACS y las competencias de solucionadores

Para que cualquier solucionador lea cualquier fórmula, se usa el formato de un desafío de DIMACS, el centro de matemática discreta de la Universidad Rutgers, de 1993. Las variables son los números 1, 2, 3, …; un literal negado lleva un signo menos; cada cláusula va en una línea y termina en 0; las líneas que empiezan con `c` son comentarios, y la línea `p cnf` dice cuántas variables y cláusulas hay. Mirador queda así:

```
c El acertijo de Mirador: 1 = Alma es caballero, 2 = Benito, 3 = Celia
p cnf 3 6
-1 -2 -3 0
1 0
-1 -2 0
1 2 0
-2 -3 0
2 3 0
```

Desde 2002 hay una **competencia SAT** (*SAT Competition*) anual, con miles de fórmulas de hardware, criptografía y combinatoria. Los solucionadores de Armin Biere, de la Universidad de Friburgo, como CaDiCaL y Kissat, han ganado varias categorías en los últimos años. Desde mediados de la década de 2010, la competencia exige que, cuando un solucionador responde UNSAT, entregue una **demostración verificable**, en un formato como **DRAT** (Nathan Wetzler, Marijn Heule y Warren Hunt, 2014): la lista de cláusulas aprendidas, que un programa independiente y pequeño verifica una por una. Así, un UNSAT tampoco hay que creerlo a ciegas.

### Práctica (en la terminal): El acertijo de Mirador y el de la cebra con PySAT

Vas a escribir Mirador en formato DIMACS, resolverlo con MiniSat y CaDiCaL desde Python y medir el tiempo con un problema más grande, la cebra. Usa la carpeta `logica` y el entorno virtual del capítulo 7.

```
# Windows
cd $HOME\logica
.venv\Scripts\activate
pip install python-sat

# macOS y Linux
cd ~/logica
source .venv/bin/activate
pip install python-sat
```

1. Guarda el archivo DIMACS de esta sección como `mirador.cnf`.
2. Guarda este programa como `sat_acertijos.py`:

```
"""El acertijo de Mirador y el de la cebra resueltos con PySAT.

Uso: python sat_acertijos.py
"""
import sys
import time
from itertools import combinations
from pysat.formula import CNF
from pysat.solvers import Solver

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

NOMBRES = {1: "Alma", 2: "Benito", 3: "Celia"}

def todos_los_modelos(clausulas, solucionador="minisat22"):
    """Pide un modelo, lo prohíbe con una cláusula nueva y repite hasta que no haya más."""
    modelos = []
    with Solver(name=solucionador, bootstrap_with=clausulas) as s:
        while s.solve():
            m = s.get_model()
            modelos.append(m)
            s.add_clause([-l for l in m])
    return modelos

# 1. Mirador, leído del archivo DIMACS
mirador = CNF(from_file="mirador.cnf")
print(f"Mirador: {mirador.nv} variables, {len(mirador.clauses)} cláusulas")
for m in todos_los_modelos(mirador.clauses):
    print("  ", ", ".join(f"{NOMBRES[abs(l)]} {'caballero' if l > 0 else 'bribón'}" for l in m))

# 2. La cebra: 5 casas y 5 atributos de 5 valores; x(v, h) = «el valor v está en la casa h»
ATRIB = {
    "color": ["roja", "verde", "blanca", "amarilla", "azul"],
    "nacion": ["inglés", "español", "ucraniano", "noruego", "japonés"],
    "bebida": ["café", "té", "leche", "jugo", "agua"],
    "fuma": ["Old Gold", "Kools", "Chesterfield", "Lucky Strike", "Parliament"],
    "animal": ["perro", "caracol", "zorro", "caballo", "cebra"],
}
VAL = {v: a for a, vs in ATRIB.items() for v in vs}
idx = {}
for a, vs in ATRIB.items():
    for v in vs:
        for h in range(5):
            idx[v, h] = len(idx) + 1
x = lambda v, h: idx[v, h]
F = []
for a, vs in ATRIB.items():
    for v in vs:                                  # cada valor está en una casa exactamente
        F.append([x(v, h) for h in range(5)])
        F += [[-x(v, h), -x(v, k)] for h, k in combinations(range(5), 2)]
    for h in range(5):                            # cada casa tiene un valor de cada atributo
        F.append([x(v, h) for v in vs])
        F += [[-x(v, h), -x(w, h)] for v, w in combinations(vs, 2)]
misma = lambda v, w: [[-x(v, h), x(w, h)] for h in range(5)]          # v y w en la misma casa
def junto(v, w, solo_derecha=False):                                  # w al lado de v (o justo a su derecha)
    out = []
    for h in range(5):
        vecinas = [h + 1] if solo_derecha else [h - 1, h + 1]
        out.append([-x(v, h)] + [x(w, k) for k in vecinas if 0 <= k < 5])
    return out
for v, w in [("inglés", "roja"), ("español", "perro"), ("café", "verde"), ("ucraniano", "té"),
             ("Old Gold", "caracol"), ("Kools", "amarilla"), ("Lucky Strike", "jugo"),
             ("japonés", "Parliament")]:
    F += misma(v, w)
F += junto("blanca", "verde", solo_derecha=True)     # la verde está justo a la derecha de la blanca
F += [[x("leche", 2)], [x("noruego", 0)]]            # leche en la del medio; noruego en la primera
for v, w in [("Chesterfield", "zorro"), ("Kools", "caballo"), ("noruego", "azul")]:
    F += junto(v, w)

for nombre in ("minisat22", "cadical195"):
    t = time.perf_counter()
    modelos = todos_los_modelos(F, nombre)
    ms = (time.perf_counter() - t) * 1000
    print(f"Cebra con {nombre}: {len(idx)} variables, {len(F)} cláusulas, {len(modelos)} solución(es), {ms:.1f} ms")
m = set(modelos[0])
for h in range(5):
    print(f"  casa {h + 1}:", ", ".join(v for v in VAL if x(v, h) in m))
```

3. Corre `python sat_acertijos.py`.
4. Borra las dos primeras cláusulas de `mirador.cnf` (el dicho de Alma), cambia la línea `p cnf 3 6` por `p cnf 3 4` y vuelve a correrlo.

**Qué observar:** Mirador tiene 3 variables y 6 cláusulas y una sola solución: Alma caballero, Benito bribón, Celia caballero. La cebra tiene 125 variables y 612 cláusulas, una sola solución (el noruego bebe agua en la casa amarilla y el japonés tiene la cebra en la verde), y cada solucionador tarda del orden de un milisegundo, contando la segunda llamada que demuestra que no hay otra. En nuestras pruebas dio entre medio milisegundo y unos diez, según el solucionador y la corrida. El tiempo depende de la máquina, pero 40 veces más variables casi no cambian nada: estas fórmulas se resuelven casi solo propagando. Sin el dicho de Alma, aparecen dos soluciones, la de siempre y Alma bribona, Benito caballero, Celia bribona.

> **Un caso real.** En los años ochenta, Ronald Graham ofreció 100 dólares por resolver esta pregunta: ¿se pueden pintar los números 1, 2, 3, … de rojo y azul sin que ninguna terna pitagórica, como $3^2 + 4^2 = 5^2$, quede de un solo color? En 2016, Marijn Heule, Oliver Kullmann y Victor Marek la respondieron con un solucionador SAT: hasta 7.824 se puede, y con 7.825 ya no. Codificaron cada número como una variable (rojo o azul) y cada terna como dos cláusulas que prohíben que sea toda roja o toda azul. Lo partieron en un millón de subproblemas, que resolvieron en unos dos días con 800 núcleos de una supercomputadora. La respuesta UNSAT vino con una demostración DRAT de unos 200 terabytes, verificada por un programa independiente. Nadie la ha leído: lo que se confía es el verificador, que es pequeño.

> **En la práctica.** **SAT donde no se ve.** Elegir versiones de todas las dependencias de un programa sin conflictos es un problema SAT. La biblioteca libsolv, de openSUSE, que usan los gestores `zypper` y `dnf`, resuelve dependencias con un algoritmo de tipo CDCL, y el instalador de complementos de Eclipse usa el solucionador SAT4J. La verificación de chips usa SAT desde hace más de veinte años: la **verificación acotada de modelos** (*bounded model checking*) desenrolla el circuito $k$ ciclos y le pregunta a un solucionador si algún estado malo es alcanzable; la verás en el capítulo 12.

## MaxSAT y el conteo de modelos, en pocas palabras

Muchas veces la fórmula es insatisfacible y lo que interesa es cumplir lo más posible. En **MaxSAT** (*maximum satisfiability*) las cláusulas son **duras** (*hard*), que deben cumplirse, o **blandas** (*soft*), cada una con un peso, y se busca una valuación que cumpla las duras y maximice el peso de las blandas cumplidas. Las preferencias de un horario («mejor no a las 7») son cláusulas blandas. Los solucionadores MaxSAT llaman muchas veces a un solucionador SAT y, en cada UNSAT, relajan un **núcleo insatisfacible** (*unsatisfiable core*): un grupo de blandas que no pueden cumplirse juntas.

En **#SAT** (*model counting*) se quiere el número de modelos. Mirador tiene uno; sin el dicho de Alma, dos; la ronda de la junta con $n$ vecinos, dos si $n$ es par y ninguno si es impar. Leslie Valiant mostró en 1979 que contar es #P-completo, una clase que se cree mucho más difícil que NP: incluso para 2-SAT, donde decidir es lineal, contar es #P-completo. Contar sirve para la inferencia probabilística (la probabilidad de un evento es una suma de pesos de modelos).

Por último, la dificultad de SAT no es uniforme. En fórmulas 3-SAT al azar con $n$ variables y $m$ cláusulas, si la razón $m/n$ es pequeña casi todas son satisfacibles y fáciles; si es grande, casi todas son insatisfacibles y también fáciles. Cerca de $m/n \approx 4{,}27$ hay una **transición de fase** (*phase transition*), y ahí están las difíciles (David Mitchell, Bart Selman y Hector Levesque, 1992).

*Diagrama: **La transición de fase de 3-SAT.** Eje horizontal: la razón entre cláusulas y variables, de 2 a 7. Dos curvas medidas con MiniSat sobre 100 fórmulas al azar de 100 variables en cada punto. La curva verde, el porcentaje de fórmulas satisfacibles, está en 100 % hasta 3,6, baja a 93 % en 4,0, a 20 % en 4,4 y llega a 0 desde 5,2. La curva morada, la mediana de conflictos, sube de 0 a un pico de 431 en 4,4 y vuelve a bajar a 104 en 6,8. Una franja vertical marca la zona de la transición, cerca de 4,27.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/09-sat.html#09-diagrama-5))

## Ejercicios

**Ejercicio 9.1** ★☆☆. Escribe las cláusulas de la ronda de la junta con cuatro vecinos, $a \leftrightarrow \neg b$, $b \leftrightarrow \neg c$, $c \leftrightarrow \neg d$ y $d \leftrightarrow \neg a$, y aplica DPLL con la decisión $a = 1$. ¿Cuántos modelos tiene la fórmula?

**Pista.** Cada equivalencia da dos cláusulas de dos literales. Después de la decisión, la propagación hace todo lo demás.

**Solución.** Ocho cláusulas: $\{\neg a, \neg b\}$, $\{a, b\}$, $\{\neg b, \neg c\}$, $\{b, c\}$, $\{\neg c, \neg d\}$, $\{c, d\}$, $\{\neg d, \neg a\}$, $\{d, a\}$. Con $a = 1$, la primera obliga $b = 0$; la cuarta, $c = 1$; la quinta, $d = 0$. Todas se cumplen: modelo $a, \neg b, c, \neg d$. Con $a = 0$ sale, igual, $\neg a, b, \neg c, d$. Hay dos modelos, como dice el capítulo 4 para $n$ par.

**Ejercicio 9.2** ★★☆. Demuestra que en la codificación mínima del sudoku de 9 × 9 todo modelo pone exactamente un dígito en cada casilla, aunque no haya cláusulas que prohíban dos dígitos en la misma casilla.

**Pista.** Cuenta las variables verdaderas de una fila de dos maneras: por casillas y por dígitos.

**Solución.** Fijemos una fila y un modelo. Por las cláusulas de grupo, cada dígito está a lo sumo en una casilla de la fila, así que la fila tiene a lo sumo 9 variables verdaderas, una por dígito. Por las cláusulas de casilla, cada una de las 9 casillas tiene al menos una variable verdadera, así que hay al menos 9. Entonces hay exactamente 9, y como cada casilla aporta al menos una, cada casilla aporta exactamente una. Como vale para cada fila, vale para todas las casillas.

**Ejercicio 9.3** ★★★. Sea $F$ una fórmula 2-SAT. Considera este algoritmo: elige una variable $x$ sin valor; propaga $x = 1$; si no hay conflicto, fija lo propagado y sigue con la fórmula que queda; si hay conflicto, deshace y propaga $x = 0$; si también hay conflicto, responde UNSAT. Demuestra que es correcto y que corre en tiempo polinomial.

**Pista.** En una cláusula de dos literales, si uno se vuelve falso el otro queda unitario. ¿Qué cláusulas pueden quedar a medio tocar después de una propagación sin conflicto?

**Solución.** Si la propagación de $x = 1$ termina sin conflicto, toda cláusula que perdió un literal tenía solo otro, que quedó unitario y se propagó como verdadero. Entonces cada cláusula de $F$ está cumplida o intacta, sin valores en sus variables. Sea $F'$ el conjunto de las intactas: $F' \subseteq F$. Si $F$ es satisfacible, $F'$ también; y un modelo de $F'$ junto con lo propagado es modelo de $F$, porque las variables de $F'$ no tienen valor todavía. Así que fijar lo propagado no pierde soluciones. Si $x = 1$ y $x = 0$ dan conflicto, como la propagación es correcta (cada paso es una consecuencia), $F \models \neg x$ y $F \models x$: $F$ es insatisfacible. Cada variable se intenta a lo sumo dos veces, y cada propagación recorre las $m$ cláusulas un número de veces acotado por $n$: el tiempo es $O(n^2 m)$, polinomial.

## La idea clave

SAT pregunta si un conjunto de cláusulas tiene un modelo. Es NP-completo, así que todo problema de búsqueda verificable cabe en él, y la transformación de Tseitin lleva cualquier fórmula a cláusulas sin que explote. DPLL busca con retroceso, pero antes de decidir propaga lo obligado, y con Mirador no necesita decidir nada. CDCL va más lejos: cada conflicto se analiza por resolución hasta el primer punto de implicación única, la causa se guarda como cláusula nueva y el solucionador salta directo al nivel culpable; VSIDS, el guardado de fase y los reinicios deciden por dónde seguir. Con buenas codificaciones, el sudoku, los horarios, la cebra y las dependencias de un programa se vuelven fórmulas que se resuelven en milisegundos, y cada UNSAT viene con una demostración que se puede verificar. Aprender del conflicto: cada fallo se guarda como una cláusula para no repetirlo.

## Pruébate

### Pruébate

- **¿Qué hace la propagación unitaria y por qué es correcta?**
  Respuesta: Si una cláusula tiene todos sus literales falsos menos uno, sin valor, ese literal tiene que ser verdadero en cualquier modelo que extienda la valuación actual. Hacerlo verdadero no pierde ningún modelo.
- **¿Por qué DPLL resuelve Mirador sin decidir nada?**
  Respuesta: Porque $\{a\}$ es unitaria y obliga $a = 1$; eso deja unitaria $\{\neg a, \neg b\}$, que obliga $b = 0$; eso deja unitaria $\{b, c\}$, que obliga $c = 1$. Con eso se cumplen las seis cláusulas.
- **¿Qué es el 1UIP de un conflicto?**
  Respuesta: El nodo del nivel de decisión actual más cercano al conflicto por el que pasan todos los caminos desde la decisión de ese nivel hasta el conflicto. Al analizar por resolución hacia atrás, es el único literal de ese nivel que queda en la cláusula aprendida.
- **¿A qué nivel salta CDCL después de aprender una cláusula?**
  Respuesta: Al nivel más alto entre los demás literales de la cláusula aprendida, sin contar el 1UIP. Ahí la cláusula es unitaria y obliga el valor contrario del 1UIP. Puede saltarse varios niveles que no tenían que ver con el conflicto.
- **¿Por qué un reinicio no hace perder el trabajo hecho?**
  Respuesta: Porque borra las decisiones, pero conserva las cláusulas aprendidas, las actividades de VSIDS y las fases guardadas. La búsqueda vuelve a empezar con todo lo aprendido.
- **¿Qué diferencia hay entre una cláusula dura y una blanda en MaxSAT?**
  Respuesta: La dura tiene que cumplirse. La blanda tiene un peso, y se busca una valuación que cumpla todas las duras y maximice la suma de los pesos de las blandas cumplidas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la búsqueda local para SAT y en qué fórmulas le gana WalkSAT a CDCL?
   Pista: busca «WalkSAT Selman Kautz local search satisfiability».
2. ¿Qué es el preprocesamiento por eliminación de variables acotada y por qué lo hacen casi todos los solucionadores modernos?
   Pista: busca «bounded variable elimination SatELite Eén Biere».
3. ¿Qué son las fórmulas booleanas cuantificadas (QBF) y por qué su problema es PSPACE-completo?
   Pista: busca «quantified Boolean formula QBF solver PSPACE-complete».
4. ¿Cómo se usó SAT para resolver el problema del número de Schur 5, y cuánto mide su demostración?
   Pista: busca «Schur number five Heule SAT proof».
5. ¿Qué es un compilador de conocimiento, como d-DNNF, y cómo permite contar modelos de una fórmula muchas veces?
   Pista: busca «knowledge compilation d-DNNF model counting Darwiche».

## Para saber más

### Para saber más

- [PySAT](https://pysathq.github.io/) · la documentación del paquete de Python de la práctica, con MiniSat, CaDiCaL, Glucose y codificaciones de cardinalidad, en inglés
- [SAT Competition](https://satcompetition.github.io/) · las competencias anuales de solucionadores, con las fórmulas y los resultados de cada año, en inglés
- [Kissat](https://github.com/arminbiere/kissat) · el código de uno de los solucionadores ganadores de los últimos años, de Armin Biere, en inglés
- [CDCL en Wikipedia](https://en.wikipedia.org/wiki/Conflict-driven_clause_learning) · el algoritmo con un ejemplo de grafo de implicaciones, en inglés
- [Problema de satisfacibilidad booleana](https://es.wikipedia.org/wiki/Problema_de_satisfacibilidad_booleana) · el artículo en castellano, con la historia y las variantes 2-SAT, Horn-SAT y 3-SAT
