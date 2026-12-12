---
titulo: "SMT y verificación de programas"
curso: "Lógica simbólica"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/logica-simbolica/10-smt.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# SMT y verificación de programas

*Un solucionador SAT solo sabe de verdadero y falso. Cuando el acertijo de Mirador empieza a contar vecinos, o cuando la pregunta es si un programa puede desbordar un entero, hace falta algo más: un solucionador que entienda números, arreglos y bits. Este capítulo arma ese solucionador, lo usa con Z3 y termina en la lógica de Hoare, que convierte «este programa es correcto» en fórmulas que el solucionador demuestra o refuta con un contraejemplo concreto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/10-smt.html.

El material de Computación está en proceso de curado: puede tener errores.

## Más allá de verdadero y falso: las teorías

En el capítulo 9 el acertijo de Mirador se resolvió con un solucionador SAT: tres variables, `a`, `b` y `c`, una por vecino, y cada dicho escrito como un bicondicional. Alma dice «al menos uno de nosotros tres es bribón», y eso se escribe $a \leftrightarrow (\lnot a \lor \lnot b \lor \lnot c)$. Hasta ahí, todo es booleano.

Ahora llega Darío, un cuarto vecino, y dice: «Alma y yo somos del mismo tipo». Eso es $d \leftrightarrow (a \leftrightarrow d)$, que equivale a $a$: como Alma es caballero, la frase es coherente tanto si Darío es caballero (y dice la verdad) como si es bribón (y miente), así que el acertijo pasa a tener dos soluciones. Para decidir, quien plantea el acertijo agrega una pista: «entre los cuatro hay al menos tres caballeros». Con variables booleanas, «al menos tres de cuatro» se puede escribir, pero hay que enumerar los cuatro tríos posibles, y «al menos 20 de 50» ya es una fórmula enorme. Lo natural es contar: si cada vecino vale 1 cuando es caballero y 0 cuando es bribón, la pista es $a + b + c + d \ge 3$. Esa fórmula mezcla lógica con aritmética, y un solucionador SAT no sabe sumar.

> **Imagínalo así.** Un juez que solo conoce la lógica puede decidir si un conjunto de declaraciones se contradice entre sí, pero no sabe si «el saldo es 300» contradice «el saldo es mayor que 500». Para eso llama a un contador. Si la pregunta es sobre fechas, llama a alguien que sepa de calendarios. El juez organiza el caso y los especialistas responden lo de su área. Un solucionador SMT es ese juez con su equipo de consultores.

La idea se formaliza con la noción de teoría del capítulo 5. Una **teoría** (*theory*) fija el significado de algunos símbolos: en la aritmética de enteros, `+`, `≤` y los numerales significan lo de siempre; en la de arreglos, `select` y `store` leen y escriben posiciones.

**Definición 10.1** (satisfacibilidad módulo una teoría). Sea $T$ una teoría de primer orden sobre una signatura $\Sigma$. Una fórmula $\varphi$ sobre $\Sigma$ es **$T$-satisfacible** si existe un modelo $\mathcal{M}$ de $T$ y una asignación de sus variables libres que la hace verdadera. Es **$T$-válida** si $\lnot\varphi$ no es $T$-satisfacible. El problema de **satisfacibilidad módulo teorías** (*Satisfiability Modulo Theories*, SMT) consiste en decidir si una fórmula, casi siempre sin cuantificadores, es $T$-satisfacible.

La fórmula $x + y > 3 \land x < 1 \land y < 2$ es satisfacible como fórmula de primer orden cualquiera (basta interpretar `+` y `<` de cualquier manera rara), pero no es satisfacible módulo la aritmética de enteros: si $x \le 0$ y $y \le 1$, entonces $x + y \le 1$. «Módulo $T$» quiere decir exactamente eso: solo cuentan los modelos donde los símbolos significan lo que la teoría dice.

*Diagrama: **Del esqueleto booleano a la teoría.** A la izquierda, lo que dice Darío y la pista mezclan conectivos con igualdades y desigualdades. En el centro, cada átomo aritmético se reemplaza por una variable proposicional nueva ($p_1$, $p_2$, …): queda el **esqueleto booleano**, que un solucionador SAT entiende. A la derecha, el especialista en aritmética recibe solo los átomos que el SAT puso en verdadero o en falso y responde si juntos son posibles. Las flechas muestran que la información va y vuelve.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/10-smt.html#10-diagrama-1))

Hay dos maneras de construir un solucionador SMT. La **ansiosa** (*eager*) traduce toda la fórmula a SAT de una vez: un entero de 8 bits se vuelve ocho variables booleanas y la suma se vuelve un circuito sumador. Funciona muy bien con bit-vectores, pero con enteros sin límite no se puede. La **perezosa** (*lazy*) deja que el solucionador SAT maneje la estructura booleana y consulta a un procedimiento especializado solo para conjunciones de átomos. Esa segunda arquitectura es la que usan casi todos los solucionadores modernos, y tiene nombre propio.

## DPLL(T): un solucionador SAT que consulta a especialistas

El esquema **DPLL(T)** fue descrito por Nieuwenhuis, Oliveras y Tinelli en 2006, después de una década de sistemas que ya lo practicaban. Junta dos piezas: un motor CDCL como el del capítulo 9, que trabaja sobre el esqueleto booleano, y un **solucionador de la teoría** (*theory solver*), que solo sabe responder una pregunta: ¿esta conjunción de literales de la teoría es $T$-satisfacible?

**Definición 10.2** (abstracción booleana). Sea $\varphi$ una fórmula sin cuantificadores con átomos de la teoría $A_1, \dots, A_k$. Su **abstracción booleana** $\varphi^B$ se obtiene reemplazando cada $A_i$ por una variable proposicional nueva $p_i$. Una asignación $\mu$ de $p_1, \dots, p_k$ define la conjunción de literales $\mu^T = \bigwedge_{\mu(p_i) = 1} A_i \land \bigwedge_{\mu(p_i) = 0} \lnot A_i$.

El bucle es así: el SAT busca un modelo $\mu$ de $\varphi^B$; si no hay, la fórmula es insatisfacible. Si hay, el solucionador de la teoría revisa $\mu^T$. Si $\mu^T$ es $T$-satisfacible, la fórmula también lo es y el modelo combinado es la respuesta. Si no, el solucionador de la teoría devuelve un subconjunto contradictorio de esos literales, el **núcleo del conflicto** (*conflict core*), y el SAT aprende la cláusula que lo prohíbe.

*Diagrama: **El bucle de DPLL(T).** El motor SAT propone una asignación del esqueleto ①. El solucionador de la teoría recibe los literales activos ② y responde «posible», con un modelo ③a, o «imposible», con el núcleo del conflicto ③b. En el segundo caso, la negación del núcleo entra como cláusula aprendida ④ y el SAT vuelve a buscar. El bucle termina con un modelo o cuando el SAT ya no encuentra asignaciones.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/10-smt.html#10-diagrama-2))

Un ejemplo con enteros muestra las vueltas. Sea

$$
\varphi = (x + y \ge 4) \land (x \le 1 \lor y \le 1) \land (x \le 2) \land (y \le 2).\tag{10.1}
$$

Con $p_1 = (x + y \ge 4)$, $p_2 = (x \le 1)$, $p_3 = (y \le 1)$, $p_4 = (x \le 2)$ y $p_5 = (y \le 2)$, el esqueleto es $p_1 \land (p_2 \lor p_3) \land p_4 \land p_5$.

1. El SAT propone $p_1, p_2, p_4, p_5$ verdaderos. La teoría ve $x + y \ge 4$, $x \le 1$ y $y \le 2$: sumando las dos últimas, $x + y \le 3$. Conflicto con núcleo $\{p_1, p_2, p_5\}$, y se aprende $\lnot p_1 \lor \lnot p_2 \lor \lnot p_5$.
2. Como $p_1$ y $p_5$ son obligatorios, la cláusula aprendida fuerza $\lnot p_2$, y entonces $p_3$. La teoría ve $x + y \ge 4$, $y \le 1$ y $x \le 2$: otra vez $x + y \le 3$. Se aprende $\lnot p_1 \lor \lnot p_3 \lor \lnot p_4$.
3. Ahora $p_1$, $p_4$ y $p_5$ fuerzan $\lnot p_2$ y $\lnot p_3$, que violan $p_2 \lor p_3$. El SAT responde insatisfacible, y con él toda la fórmula.

**Teorema 10.3** (corrección y terminación de DPLL(T) perezoso). Si el solucionador de la teoría es un procedimiento de decisión para conjunciones de literales de $T$ y cada núcleo de conflicto es $T$-insatisfacible, el bucle de DPLL(T) termina y responde «satisfacible» exactamente cuando $\varphi$ es $T$-satisfacible.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/logica-simbolica/10-smt.html#teo-dpllt).** *Corrección de «satisfacible».* Si el bucle termina con $\mu$ y un modelo $\mathcal{M}$ de $T$ que hace verdadera a $\mu^T$, entonces en $\mathcal{M}$ cada átomo $A_i$ tiene el valor que $\mu$ le da a $p_i$. Como $\mu$ satisface $\varphi^B$ y $\varphi$ se obtiene de $\varphi^B$ reemplazando cada $p_i$ por $A_i$, $\mathcal{M}$ satisface $\varphi$.

*Corrección de «insatisfacible».* Cada cláusula aprendida es $\lnot(\ell_1 \land \dots \land \ell_m)$, con $\{\ell_1, \dots, \ell_m\}$ un núcleo $T$-insatisfacible: es $T$-válida, así que agregarla no cambia el conjunto de modelos de $T$ que satisfacen $\varphi$. Si en algún momento $\varphi^B \land C_1 \land \dots \land C_r$ es insatisfacible como fórmula proposicional, ninguna asignación de los átomos es compatible con $\varphi$ y con la teoría a la vez. Supongamos que hubiera un modelo $\mathcal{M}$ de $T$ que satisface $\varphi$; la asignación $\mu_{\mathcal{M}}(p_i) = [\![A_i]\!]^{\mathcal{M}}$ satisface $\varphi^B$ y cada $C_j$, porque las $C_j$ son verdaderas en todo modelo de $T$. Eso contradice la insatisfacibilidad proposicional.

*Terminación.* Cada núcleo es un subconjunto de los literales de $\mu^T$, así que la cláusula aprendida es falsa bajo $\mu$ y la prohíbe. Hay a lo sumo $2^k$ asignaciones de $p_1, \dots, p_k$ y cada vuelta descarta al menos una nueva, así que hay a lo sumo $2^k$ vueltas.

∎

La cota $2^k$ es la del peor caso; en la práctica los núcleos son pequeños y cada cláusula aprendida descarta de golpe muchas asignaciones, como en el ejemplo, donde dos vueltas bastaron. Los solucionadores reales hacen dos cosas más. Consultan a la teoría **antes** de completar la asignación, para detectar conflictos temprano, y piden **propagación de la teoría** (*theory propagation*): si la teoría ya sabe que $x \le 1$ implica $x \le 2$, se lo dice al SAT, que asigna $p_4$ sin decidirlo. Y cuando una fórmula mezcla varias teorías, por ejemplo enteros y funciones, el método de **Nelson-Oppen** (1979) las combina haciendo que se pasen las igualdades entre variables que cada una descubre.

## Aritmética lineal, arreglos, bit-vectores y funciones no interpretadas

Cada teoría trae su propio procedimiento de decisión. Estas son las cuatro que más se usan para verificar software, con los nombres de la norma SMT-LIB entre paréntesis.

**Aritmética lineal** (*linear arithmetic*, LRA para reales y LIA para enteros). Los átomos son desigualdades $a_1 x_1 + \dots + a_n x_n \le b$ con coeficientes constantes. Sobre los reales, decidir una conjunción es programación lineal, y los solucionadores usan una variante del método símplex pensada para agregar y quitar restricciones muy rápido (Dutertre y de Moura, 2006). Sobre los enteros, el problema es NP-completo y se resuelve con ramificación y acotamiento y con planos de corte. La aritmética lineal de enteros con cuantificadores, la **aritmética de Presburger**, es decidible (Presburger, 1929). Si se permite multiplicar variables entre sí, deja de serlo: por el teorema de Matiyasevich (1970), no hay un algoritmo que decida si una ecuación polinómica tiene solución entera. La demostración está en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

**Funciones no interpretadas** (*uninterpreted functions*, UF). Un símbolo $f$ del que no se sabe nada, salvo que es una función:

$$
x = y \;\rightarrow\; f(x) = f(y).\tag{10.2}
$$

Sirve para abstraer lo que no importa. Si dos programas calculan $h(g(x))$ y uno de ellos guarda $g(x)$ en una variable antes, para ver que hacen lo mismo no hace falta saber qué son $g$ y $h$. El procedimiento de decisión es la **clausura de congruencia** (*congruence closure*): se agrupan los términos iguales con una estructura de unión y búsqueda (*union-find*) y se unen $f(s)$ y $f(t)$ cada vez que $s$ y $t$ caen en el mismo grupo. Corre en tiempo $O(n \log n)$.

**Arreglos** (*arrays*, la teoría de McCarthy). Dos funciones, $\mathrm{select}(A, i)$, que lee la posición $i$, y $\mathrm{store}(A, i, v)$, que devuelve el arreglo con $v$ en la posición $i$. Las gobiernan los axiomas de lectura sobre escritura:

$$
\mathrm{select}(\mathrm{store}(A, i, v), i) = v, \qquad i \ne j \;\rightarrow\; \mathrm{select}(\mathrm{store}(A, i, v), j) = \mathrm{select}(A, j).\tag{10.3}
$$

Con ellos se modela la memoria de un programa: un puntero es un índice, y la memoria entera es un arreglo.

**Bit-vectores** (*bit-vectors*, BV). Enteros de ancho fijo, como los de un procesador, con aritmética módulo $2^w$, desplazamientos y operaciones bit a bit. Se deciden casi siempre de forma ansiosa, con **explosión en bits** (*bit-blasting*): cada operación se traduce al circuito que la calcula y el resultado se le pasa a un SAT. Aquí está la teoría que encuentra errores de verdad: en 8 bits con signo, $127 + 1 = -128$, así que la fórmula $x + 1 > x$, válida en los enteros, es falsa en los bit-vectores.

*Diagrama: **Cuatro teorías y lo que cuesta decidirlas.** Cada fila es una teoría: sus símbolos, un átomo de ejemplo, el procedimiento que la decide y su complejidad para conjunciones de literales. La columna de la derecha dice para qué sirve al verificar software. La fila de bit-vectores está resaltada: es la única donde $x + 1 > x$ puede ser falso.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/10-smt.html#10-diagrama-3))

## Z3 en la práctica: declarar, afirmar y pedir un modelo

**Z3** es el solucionador SMT de Leonardo de Moura y Nikolaj Bjørner, presentado en 2008 en Microsoft Research y hoy de código abierto con licencia MIT. No es el único: cvc5, Yices y Bitwuzla compiten con él cada año en la competencia SMT-COMP. Todos entienden el mismo idioma, **SMT-LIB**, un formato de texto con paréntesis estilo Lisp mantenido por la iniciativa del mismo nombre desde 2003 y estable en su versión 2 desde 2010. Un guion SMT-LIB tiene siempre la misma forma: se declaran las constantes, se afirman las restricciones, se pregunta si son satisfacibles y, si lo son, se pide el modelo.

Este es el acertijo de Mirador agrandado, con enteros de 0 a 1, Darío y la pista:

```
(set-logic QF_LIA)
(declare-const a Int) (declare-const b Int)
(declare-const c Int) (declare-const d Int)
(assert (and (<= 0 a 1) (<= 0 b 1) (<= 0 c 1) (<= 0 d 1)))
(assert (= (= a 1) (<= (+ a b c) 2)))      ; Alma: al menos uno de los tres es bribón
(assert (= (= b 1) (= a 0)))               ; Benito: Alma es bribona
(assert (= (= c 1) (= b 0)))               ; Celia: Benito miente
(assert (= (= d 1) (= a d)))               ; Darío: Alma y yo somos del mismo tipo
(assert (>= (+ a b c d) 3))                ; la pista: al menos tres caballeros
(check-sat)
(get-model)
```

`QF_LIA` es el nombre de la lógica: sin cuantificadores (*quantifier-free*), aritmética lineal de enteros. La respuesta es `sat` con el modelo $a = 1$, $b = 0$, $c = 1$, $d = 1$: el acertijo base no cambia y Darío resulta caballero, porque con Alma y Celia hay solo dos y la pista pide tres.

*Diagrama: **Una sesión de Z3.** Se declaran las constantes y sus tipos ①, se afirman las restricciones ②, que Z3 guarda en una pila, y se pregunta `check-sat` ③. Hay tres respuestas: `sat`, y entonces `get-model` da valores ④a; `unsat`, y entonces `get-unsat-core` da las afirmaciones que chocan ④b; o `unknown`, cuando la teoría es indecidible o se acabó el tiempo ④c. Con `push` y `pop` se agregan y quitan restricciones sin empezar de nuevo.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/10-smt.html#10-diagrama-4))

Un modelo prueba que hay una solución, no que sea la única. Para saberlo se usa una técnica que vale para cualquier solucionador.

**Proposición 10.4** (unicidad con la cláusula de bloqueo). Sea $\mathcal{M}$ un modelo de $\varphi$ con valores $v_1, \dots, v_n$ para las variables $x_1, \dots, x_n$. Entonces $\mathcal{M}$ es el único modelo de $\varphi$ (en esas variables) si y solo si $\varphi \land \bigvee_{i=1}^{n} x_i \ne v_i$ es insatisfacible.

**Demostración · [Proposición 10.4](https://aaramirez.github.io/logica-simbolica/10-smt.html#prop-bloqueo).** Un modelo de $\varphi \land \bigvee_i x_i \ne v_i$ es un modelo de $\varphi$ que difiere de $\mathcal{M}$ en al menos una variable, es decir, otro modelo. Hay otro modelo exactamente cuando esa conjunción es satisfacible.

∎

Repetir el paso, bloqueando cada modelo nuevo, enumera todos los modelos. Así se cuentan las soluciones de un acertijo, aunque para contar muchas existen métodos mejores (el capítulo 9 nombra el conteo de modelos).

> **Laboratorio interactivo: El acertijo en SMT-LIB: cambia lo que dice cada vecino y mira el guion y el modelo**
>
> Cada vecino dice una frase, y el laboratorio escribe el guion SMT-LIB que la representa con enteros 0 y 1. Empieza con el acertijo base: hay un modelo y la cláusula de bloqueo da `unsat`, así que es único. Agrega a Darío: con su frase hay dos soluciones, una con él caballero y otra con él bribón. Cambia su frase por «exactamente dos de nosotros cuatro somos caballeros»: ¿qué responde el solucionador y por qué?
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/10-smt.html#10-lab-1

### Práctica (en la terminal): El acertijo de Mirador con Z3 en Python

Vas a resolver el acertijo con la interfaz de Python de Z3, probar que la solución es única y agrandarlo con enteros. Crea la carpeta `logica` con un entorno virtual e instala Z3 (si ya la tienes de un capítulo anterior, solo entra y activa el entorno):

```
# Windows
mkdir $HOME\logica
cd $HOME\logica
python -m venv .venv
.venv\Scripts\activate
pip install z3-solver

# macOS y Linux
mkdir -p ~/logica
cd ~/logica
python3 -m venv .venv
source .venv/bin/activate
pip install z3-solver
```

1. Guarda este programa como `mirador.py`:

```
"""El acertijo de Mirador con Z3: el modelo y la prueba de que es unico."""
from z3 import Bools, Solver, Not, Or, sat

a, b, c = Bools("a b c")  # a: Alma es caballero; b: Benito; c: Celia
s = Solver()
s.add(a == Or(Not(a), Not(b), Not(c)))  # Alma: al menos uno es bribon
s.add(b == Not(a))                      # Benito: Alma es bribona
s.add(c == Not(b))                      # Celia: Benito miente

print("Hay solucion?", s.check())
m = s.model()
print("Modelo:", m)
for nombre, v in (("Alma", a), ("Benito", b), ("Celia", c)):
    print(f"  {nombre}: {'caballero' if m[v] else 'bribon'}")

print(s.sexpr())                          # el mismo problema en SMT-LIB
s.add(Or(a != m[a], b != m[b], c != m[c]))  # la clausula de bloqueo
print("Hay otra solucion?", s.check())
```

2. Guarda este segundo programa como `mirador_enteros.py`, con Darío y la pista:

```
"""El acertijo agrandado con enteros: Dario y una pista que cuenta."""
from z3 import Ints, Solver, Or, sat

a, b, c, d = Ints("a b c d")  # 1 = caballero, 0 = bribon; d es Dario
pistas = (
    ("sin pista", None),
    ("al menos tres caballeros", lambda t: t >= 3),
    ("exactamente dos caballeros", lambda t: t == 2),
    ("los cuatro son caballeros", lambda t: t == 4),
)
for nombre, pista in pistas:
    s = Solver()
    for v in (a, b, c, d):
        s.add(Or(v == 0, v == 1))
    s.add((a == 1) == (a + b + c <= 2))  # Alma: al menos uno de nosotros tres es bribon
    s.add((b == 1) == (a == 0))          # Benito: Alma es bribona
    s.add((c == 1) == (b == 0))          # Celia: Benito miente
    s.add((d == 1) == (a == d))          # Dario: Alma y yo somos del mismo tipo
    if pista is not None:
        s.add(pista(a + b + c + d))      # la pista de quien plantea el acertijo
    soluciones = []
    while s.check() == sat:
        m = s.model()
        soluciones.append({str(v): m[v].as_long() for v in (a, b, c, d)})
        s.add(Or([v != m[v] for v in (a, b, c, d)]))
    print(f"{nombre}: {soluciones}")
```

3. Córrelos:

```
# Windows
python mirador.py
python mirador_enteros.py

# macOS y Linux
python3 mirador.py
python3 mirador_enteros.py
```

**Qué observar:** el modelo es `[b = False, c = True, a = True]`, y con la cláusula de bloqueo la respuesta es `unsat`: la solución es única, como dice [Proposición 10.4](https://aaramirez.github.io/logica-simbolica/10-smt.html#prop-bloqueo). `s.sexpr()` imprime el guion SMT-LIB que Z3 construyó con `declare-fun` y `assert`. Con Darío y sin pista hay dos soluciones, que solo difieren en `d`. La pista «al menos tres» deja una, con Darío caballero; «exactamente dos» deja la otra, con Darío bribón; y «los cuatro» deja la lista vacía, porque Benito es bribón en toda solución.

La interfaz de Python construye las mismas fórmulas que el guion SMT-LIB: `a == Or(...)` es el `(= a (or ...))` de arriba. Hay interfaces equivalentes para C, C++, Java, .NET, JavaScript y Rust, y la guía en línea de Z3 deja correr guiones SMT-LIB en el navegador sin instalar nada.

### Práctica (en la terminal): Bit-vectores: una identidad que vale y un desbordamiento

Vas a pedirle a Z3 que demuestre una identidad algebraica en enteros de 8 bits y que busque un contraejemplo para $x + 1 > x$. Usa la carpeta `logica` con el entorno activado.

1. Guarda este programa como `bitvectores.py`:

```
"""Propiedades de enteros de 8 bits que Z3 demuestra o refuta."""
from z3 import BitVec, prove, Solver, Not

x, y = BitVec("x", 8), BitVec("y", 8)

print("1) (x + y)^2 == x^2 + 2xy + y^2 en 8 bits:")
prove((x + y) * (x + y) == x * x + 2 * x * y + y * y)

print("2) x + 1 > x con signo en 8 bits:")
prove(x + 1 > x)

s = Solver()
s.add(Not(x + 1 > x))
s.check()
m = s.model()
print("   contraejemplo: x =", m[x].as_signed_long(), " y x + 1 =", m.eval(x + 1).as_signed_long())
```

2. Córrelo:

```
# Windows
python bitvectores.py

# macOS y Linux
python3 bitvectores.py
```

**Qué observar:** la primera propiedad sale `proved`: la identidad vale también módulo 256, porque la aritmética modular respeta la suma y el producto. La segunda sale `counterexample` con `x = 127`, y la última línea muestra que `x + 1` vale −128. `prove` funciona negando la propiedad y pidiendo un modelo: si no lo hay, la propiedad es válida; si lo hay, ese modelo es el contraejemplo. Es la misma refutación del capítulo 7, con una teoría detrás.

## La lógica de Hoare: precondiciones, poscondiciones e invariantes

En 1969, Tony Hoare publicó «An Axiomatic Basis for Computer Programming», un artículo de seis páginas que propone demostrar que un programa es correcto con un sistema deductivo, igual que se demuestran teoremas. Se apoyó en el trabajo de Robert Floyd (1967), que anotaba diagramas de flujo con aserciones.

**Definición 10.5** (terna de Hoare). Una **terna de Hoare** (*Hoare triple*) $\{P\}\; C\; \{Q\}$ consta de una **precondición** (*precondition*) $P$, un programa $C$ y una **poscondición** (*postcondition*) $Q$, donde $P$ y $Q$ son fórmulas sobre las variables del programa. La terna es **válida en corrección parcial** (*partial correctness*) si toda ejecución de $C$ que empieza en un estado que cumple $P$ y **termina**, termina en un estado que cumple $Q$. Es válida en **corrección total** (*total correctness*) si además toda ejecución que empieza en $P$ termina.

El lenguaje de los ejemplos es mínimo: asignación `x := e`, secuencia `C₁; C₂`, condicional `if b then C₁ else C₂` y bucle `while b do C`. Las reglas son una por construcción, como las de la deducción natural del capítulo 3 eran una por conectivo:

$$
\frac{}{\{Q[e/x]\}\; x := e\; \{Q\}}\,(\text{asig}) \qquad \frac{\{P\}\, C_1\, \{R\} \quad \{R\}\, C_2\, \{Q\}}{\{P\}\; C_1; C_2\; \{Q\}}\,(\text{sec})\tag{10.4}
$$

$$
\frac{\{P \land b\}\, C_1\, \{Q\} \quad \{P \land \lnot b\}\, C_2\, \{Q\}}{\{P\}\; \mathtt{if}\ b\ \mathtt{then}\ C_1\ \mathtt{else}\ C_2\; \{Q\}}\,(\text{if}) \qquad \frac{\{I \land b\}\; C\; \{I\}}{\{I\}\; \mathtt{while}\ b\ \mathtt{do}\ C\; \{I \land \lnot b\}}\,(\text{while})\tag{10.5}
$$

$$
\frac{P \rightarrow P' \quad \{P'\}\, C\, \{Q'\} \quad Q' \rightarrow Q}{\{P\}\; C\; \{Q\}}\,(\text{cons})\tag{10.6}
$$

La regla de asignación sorprende la primera vez porque va hacia atrás: para que después de `x := x + 1` valga $x > 5$, antes tiene que valer $(x > 5)[x + 1 / x]$, es decir $x + 1 > 5$. Y la del bucle tiene la pieza central de todo el método: un **invariante** (*loop invariant*) $I$, una fórmula que el cuerpo conserva. Si vale al entrar, vale después de cualquier número de vueltas, y al salir vale además $\lnot b$.

**Teorema 10.6** (corrección de la regla del bucle). Si $\{I \land b\}\; C\; \{I\}$ es válida en corrección parcial, también lo es $\{I\}\; \mathtt{while}\ b\ \mathtt{do}\ C\; \{I \land \lnot b\}$.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/logica-simbolica/10-smt.html#teo-while).** Sea $\sigma_0$ un estado que cumple $I$ y supongamos que la ejecución del bucle desde $\sigma_0$ termina. Termina después de un número finito $n$ de vueltas, con estados $\sigma_0, \sigma_1, \dots, \sigma_n$, donde $\sigma_{k+1}$ es el resultado de ejecutar $C$ en $\sigma_k$, $b$ es verdadera en $\sigma_0, \dots, \sigma_{n-1}$ y falsa en $\sigma_n$. Demostramos por inducción en $k$ que $\sigma_k$ cumple $I$. Para $k = 0$ es la hipótesis. Si $\sigma_k$ cumple $I$ y $k < n$, entonces $\sigma_k$ cumple $I \land b$, la ejecución de $C$ desde $\sigma_k$ termina en $\sigma_{k+1}$ y, por la validez de $\{I \land b\}\, C\, \{I\}$, $\sigma_{k+1}$ cumple $I$. En particular, $\sigma_n$ cumple $I$, y como el bucle se detuvo, cumple $\lnot b$.

∎

Las demás reglas se demuestran correctas de la misma manera, cada una por la forma del programa, y con ellas todo el sistema: es la **corrección** del cálculo de Hoare, análoga a la del capítulo 6. La completitud es más delicada. Stephen Cook demostró en 1978 que el sistema es **relativamente completo**: toda terna válida se puede derivar si se permite usar como axioma cualquier implicación verdadera entre aserciones. La restricción es inevitable, porque esas implicaciones hablan de aritmética, y la aritmética no tiene un sistema completo (el teorema de incompletitud del capítulo 6).

Un ejemplo que vuelve en el capítulo 13. Este programa suma los $n$ primeros impares:

```
i := 0; s := 0;
while i < n do
    s := s + 2*i + 1;
    i := i + 1
```

Se quiere demostrar $\{n \ge 0\}\ \text{programa}\ \{s = n^2\}$. El invariante que funciona es $I \equiv s = i^2 \land i \le n$. La primera mitad dice lo que el bucle va calculando; la segunda, que $i$ no se pasa de $n$, hace falta para que al salir, con $\lnot(i < n)$, se pueda concluir $i = n$ y, por lo tanto, $s = n^2$. Sin ella, el invariante es verdadero pero no alcanza: es el error más frecuente al anotar bucles.

*Diagrama: **Un bucle anotado y sus tres obligaciones.** A la izquierda, el programa de la suma de impares con la precondición arriba, el invariante en el bucle y la poscondición abajo. A la derecha, las tres condiciones de verificación que salen de él: el invariante vale al entrar ①, el cuerpo lo conserva ②, y al salir implica la poscondición ③. Cada una es una fórmula de aritmética sin programa adentro, lista para un solucionador SMT.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/10-smt.html#10-diagrama-5))

## Condiciones de verificación: del programa a una fórmula para SMT

Las reglas de Hoare dicen qué es una demostración, pero no cómo encontrarla. Edsger Dijkstra (1975) dio el algoritmo: calcular, desde la poscondición hacia atrás, la **precondición más débil** (*weakest precondition*), la condición menos exigente sobre el estado inicial que garantiza la poscondición.

**Definición 10.7** (precondición más débil). Para programas sin bucles, $\mathrm{wp}(C, Q)$ se define por la forma de $C$:

$$
\mathrm{wp}(x := e,\, Q) = Q[e/x], \qquad \mathrm{wp}(C_1; C_2,\, Q) = \mathrm{wp}(C_1,\, \mathrm{wp}(C_2, Q)),
$$

$$
\mathrm{wp}(\mathtt{if}\ b\ \mathtt{then}\ C_1\ \mathtt{else}\ C_2,\, Q) = (b \rightarrow \mathrm{wp}(C_1, Q)) \land (\lnot b \rightarrow \mathrm{wp}(C_2, Q)).
$$

**Proposición 10.8** (la precondición más débil basta). Para todo programa $C$ sin bucles, $\{P\}\, C\, \{Q\}$ es derivable si y solo si $P \rightarrow \mathrm{wp}(C, Q)$ es válida.

**Demostración · [Proposición 10.8](https://aaramirez.github.io/logica-simbolica/10-smt.html#prop-wp).** Por inducción en la estructura de $C$ se prueba que $\{\mathrm{wp}(C, Q)\}\, C\, \{Q\}$ es derivable: para la asignación es el axioma; para la secuencia, por hipótesis inductiva $\{\mathrm{wp}(C_2, Q)\}\, C_2\, \{Q\}$ y $\{\mathrm{wp}(C_1, \mathrm{wp}(C_2, Q))\}\, C_1\, \{\mathrm{wp}(C_2, Q)\}$ son derivables y la regla (sec) las une; para el condicional, $\mathrm{wp}(\mathtt{if}\dots) \land b$ implica $\mathrm{wp}(C_1, Q)$ y $\mathrm{wp}(\mathtt{if}\dots) \land \lnot b$ implica $\mathrm{wp}(C_2, Q)$, y (cons) con (if) cierran. Entonces, si $P \rightarrow \mathrm{wp}(C, Q)$ es válida, la regla (cons) da $\{P\}\, C\, \{Q\}$. Para el recíproco, la misma inducción muestra que si $\{P\}\, C\, \{Q\}$ es derivable, todo estado que cumple $P$ cumple $\mathrm{wp}(C, Q)$: en un programa sin bucles, $\mathrm{wp}(C, Q)$ es exactamente el conjunto de estados desde los que $C$ llega a $Q$, y la corrección de las reglas dice que los estados de $P$ llegan a $Q$.

∎

Con los bucles no hay fórmula cerrada: la precondición más débil de un bucle es un punto fijo que en general no se puede calcular. Por eso las herramientas piden que el programador escriba el invariante, y con él generan tres **condiciones de verificación** (*verification conditions*, VC) para cada bucle `while b do C` con invariante $I$, precondición $P$ del bucle y poscondición $Q$:

$$
\text{VC}_1:\; P \rightarrow I, \qquad \text{VC}_2:\; I \land b \rightarrow \mathrm{wp}(C, I), \qquad \text{VC}_3:\; I \land \lnot b \rightarrow Q.\tag{10.7}
$$

Para la suma de impares, después de las asignaciones iniciales, las tres son:

$$
n \ge 0 \rightarrow 0 = 0^2 \land 0 \le n, \qquad s = i^2 \land i \le n \land i < n \rightarrow s + 2i + 1 = (i+1)^2 \land i + 1 \le n,
$$

$$
s = i^2 \land i \le n \land \lnot(i < n) \rightarrow s = n^2.
$$

Ninguna habla ya del programa: son fórmulas de aritmética de enteros que Z3 demuestra en milisegundos. La segunda tiene un producto de variables ($i^2$), que la saca de la aritmética lineal, pero Z3 la resuelve igual con sus procedimientos para aritmética no lineal, que son incompletos pero sirven en casos como este. Con Python, cada una es una línea: `prove(Implies(And(inv, i < n), And(s + 2*i + 1 == (i + 1)*(i + 1), i + 1 <= n)))`.

> **Laboratorio interactivo: Hoare paso a paso: elige el invariante y mira qué condiciones se cumplen**
>
> Elige un programa y un invariante candidato. El laboratorio genera las tres condiciones de verificación y busca un contraejemplo de cada una entre miles de estados pequeños; la que falla queda en rojo con el estado que la rompe. Prueba primero $s = i^2$ solo y mira cuál condición cae. ¿Qué le falta? Después prueba invariantes verdaderos pero débiles, como $s \ge 0$.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/10-smt.html#10-lab-2

Para la **corrección total** falta demostrar que el bucle termina. Se usa una **función de variante** (*variant*, también *ranking function*), una expresión entera que el cuerpo hace bajar estrictamente y que el invariante mantiene no negativa. En el ejemplo, $n - i$ sirve: empieza en $n \ge 0$, baja en 1 por vuelta y el bucle sigue solo mientras es positiva. Como no hay sucesiones infinitas decrecientes de naturales, el bucle termina. Este es el principio del buen orden del capítulo 1 de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/temario.html), aplicado a programas.

Esta cadena, programa anotado → condiciones de verificación → solucionador SMT, es la arquitectura de los **verificadores deductivos** (*deductive verifiers*). Dafny, un lenguaje de Microsoft Research diseñado por Rustan Leino, la lleva dentro del compilador: el programador escribe `requires`, `ensures` e `invariant` en el código, y cada vez que guarda el archivo Dafny genera las condiciones y se las pasa a Z3. Si una falla, el editor subraya la línea. Why3, Frama-C para C, Verus para Rust y SPARK para Ada hacen lo mismo con otros lenguajes.

## Dónde se usa: verificación de *drivers*, políticas de nube y ejecución simbólica

Los solucionadores SMT salieron del laboratorio hace veinte años y hoy corren en la infraestructura de muchas empresas, casi siempre sin que el usuario lo sepa.

**Controladores de dispositivos.** A comienzos de los 2000, la mayoría de las pantallas azules de Windows venían de controladores escritos por terceros. Microsoft Research construyó SLAM, que abstrae el código C de un controlador a un programa booleano y verifica que respete las reglas de uso de la interfaz del núcleo (por ejemplo, no soltar un candado que no se tomó). De ahí salió **Static Driver Verifier**, que forma parte del kit de desarrollo de controladores de Windows. Sus consultas lógicas las responde Z3.

**Ejecución simbólica** (*symbolic execution*). En lugar de correr un programa con valores concretos, se corre con símbolos: la entrada es $x$, y cada `if` divide el camino en dos con una restricción sobre $x$. Para cada camino, un solucionador SMT busca una entrada concreta que lo recorra. KLEE (Cadar, Dunbar y Engler, 2008) hizo esto sobre las utilidades GNU Coreutils y encontró errores en programas usados durante décadas, con una cobertura de código mayor que la de las pruebas escritas a mano. SAGE, de Microsoft, aplicó la misma idea al *fuzzing* de formatos de archivo.

**Políticas de nube.** Una política de acceso de nube es una fórmula: un conjunto de reglas que permiten o niegan acciones según el usuario, el recurso y condiciones sobre direcciones o fechas. Preguntar «¿esta política deja que alguien de afuera lea este depósito?» es preguntar si una fórmula es satisfacible.

> **Un caso real.** Amazon Web Services publicó en 2018 cómo verifica las políticas de acceso de su nube con SMT. Su herramienta, Zelkova, traduce una política escrita en JSON a una fórmula sobre cadenas, expresiones regulares y enteros, y le pregunta a solucionadores como Z3 y cvc5 si existe una solicitud que la política acepte y que no debería aceptar. La respuesta llega como un modelo: una solicitud concreta, con su usuario y su recurso. Sobre Zelkova se construyeron funciones públicas del servicio, como el análisis que avisa cuando un depósito de almacenamiento queda abierto al público. Es la idea del capítulo a escala industrial: la propiedad se escribe como fórmula y el contraejemplo es una solicitud real.

> **En la práctica.** **Dónde aparece SMT en el trabajo diario.** Quien programa en Rust puede probar Kani o Verus, que verifican funciones con un solucionador detrás. En C y C++, CBMC verifica código acotado y se usa en sistemas embebidos y en la nube. Los compiladores también lo usan por dentro: Alive2 verifica con Z3 que las optimizaciones de LLVM no cambian el significado del código, y encontró errores en optimizaciones que llevaban años en uso. Y en seguridad, herramientas de análisis de binarios como angr usan Z3 para encontrar la entrada que lleva un programa a una instrucción dada.

## La idea clave

Un solucionador SMT es un SAT que consulta a especialistas: el motor booleano maneja la estructura de la fórmula y cada teoría (aritmética, funciones, arreglos, bit-vectores) decide si los átomos que le tocan son compatibles; cada conflicto vuelve como una cláusula aprendida. Con Z3 se declara, se afirma y se pide un modelo, y con la cláusula de bloqueo se prueba que una solución es única, como la del acertijo de Mirador. La lógica de Hoare lleva eso a los programas: con precondiciones, poscondiciones e invariantes, la corrección de un programa se reduce a condiciones de verificación sin programa adentro, que un solucionador demuestra o refuta. Una propiedad de un programa se convierte en una fórmula, y su contraejemplo es un error real.

## Pruébate

### Pruébate

- **¿Por qué $x + y > 3 \land x < 1 \land y < 2$ es satisfacible en lógica de primer orden pura pero no módulo la aritmética de enteros?**
  Respuesta: Porque en primer orden pura `+`, `<` y los numerales se pueden interpretar de cualquier manera, y alguna interpretación la hace verdadera. Módulo la aritmética de enteros significan lo de siempre: $x \le 0$ y $y \le 1$ dan $x + y \le 1$.
- **En DPLL(T), ¿qué recibe el solucionador de la teoría y qué devuelve cuando hay conflicto?**
  Respuesta: Recibe la conjunción de los átomos que el SAT asignó, con su signo. Si es contradictoria, devuelve un subconjunto contradictorio (el núcleo) y el SAT aprende la cláusula que lo niega.
- **¿Qué precondición más débil corresponde a `x := 2*x; y := y + x` con poscondición $y > 10$?**
  Respuesta: Hacia atrás: $\mathrm{wp}(y := y + x, y > 10) = y + x > 10$, y luego $\mathrm{wp}(x := 2x, y + x > 10) = y + 2x > 10$.
- **¿Por qué $s = i^2$ solo no sirve como invariante para demostrar $s = n^2$ al salir de la suma de impares?**
  Respuesta: Porque al salir solo se sabe $\lnot(i < n)$, es decir $i \ge n$, y sin $i \le n$ no se puede concluir $i = n$. El invariante es verdadero pero no alcanza para la tercera condición.
- **¿Cómo demuestra Z3 que una propiedad es válida?**
  Respuesta: Niega la propiedad y busca un modelo de la negación. Si no lo hay (`unsat`), la propiedad es válida; si lo hay, el modelo es un contraejemplo.
- **¿Qué diferencia la corrección parcial de la total y qué hace falta para la total?**
  Respuesta: La parcial solo promete la poscondición si el programa termina; la total promete además que termina. Para la total hace falta una función de variante que baje en cada vuelta y no pueda bajar para siempre.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método de Fourier-Motzkin y por qué los solucionadores prefieren el símplex para la aritmética lineal real?
   Pista: busca «Fourier-Motzkin elimination complexity» y «simplex for DPLL(T) Dutertre de Moura».
2. ¿Qué son los cuantificadores en SMT y cómo los maneja Z3 con «patrones» de instanciación (*E-matching*)?
   Pista: busca «E-matching Z3 triggers».
3. ¿Qué es la separación de lógica (*separation logic*) y qué problema de la lógica de Hoare resuelve con los punteros?
   Pista: busca «separation logic Reynolds O'Hearn frame rule».
4. ¿Qué es la lógica de cadenas en SMT y por qué es difícil decidir restricciones con concatenación y longitud?
   Pista: busca «SMT string theory decidability word equations length».
5. ¿Cómo se buscan invariantes de bucles de forma automática, por ejemplo con interpretación abstracta o con IC3?
   Pista: busca «abstract interpretation Cousot 1977» e «IC3 PDR invariant».

## Para saber más

### Para saber más

- [Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html) · la guía de Bjørner, de Moura y colegas para usar Z3 desde Python, en inglés
- [Online Z3 Guide](https://microsoft.github.io/z3guide/) · tutorial con guiones SMT-LIB que corren en el navegador, en inglés
- [Z3: An Efficient SMT Solver](https://link.springer.com/chapter/10.1007/978-3-540-78800-3_24) · el artículo de presentación de Z3 (TACAS 2008), en inglés
- [SMT-LIB](https://smt-lib.org/) · la norma del formato, las lógicas y las bibliotecas de problemas, en inglés
- [An Axiomatic Basis for Computer Programming](https://www.cs.cmu.edu/~crary/819-f09/Hoare69.pdf) · el artículo de Hoare de 1969, en inglés
- [Semantic-based Automated Reasoning for AWS Access Policies using SMT](https://www.amazon.science/publications/semantic-based-automated-reasoning-for-aws-access-policies-using-smt) · el artículo de Zelkova (FMCAD 2018), en inglés
- [Dafny](https://dafny.org/) · el lenguaje con verificación integrada, con tutorial y editor, en inglés
