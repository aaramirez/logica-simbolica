---
titulo: "Un lenguaje formal: sintaxis y semántica"
curso: "Lógica simbólica"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Un lenguaje formal: sintaxis y semántica

*El español es rico, pero ambiguo: «o» a veces incluye y a veces excluye, y «si» a veces es «si y solo si». Para que una máquina razone hace falta un lenguaje sin ambigüedades, con reglas precisas para escribir y reglas precisas para entender. Este capítulo construye ese lenguaje en dos pisos separados: la sintaxis, que dice qué se puede escribir, y la semántica, que dice qué significa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué formalizar: las ambigüedades del español y el sueño de Leibniz

En la estación Mirador del metro de Ciudad Ejemplo hay tres vecinos esperando el tren: Alma, Benito y Celia. En el barrio Mirador, cuenta la leyenda, cada vecino es **caballero**, que siempre dice la verdad, o **bribón**, que siempre miente. Alma dice: «Al menos uno de nosotros tres es bribón». Benito dice: «Alma es bribona». Celia dice: «Benito miente». ¿Quién es qué?

Es un acertijo de caballeros y bribones (*knights and knaves*), el género que popularizó el lógico Raymond Smullyan en *¿Cómo se llama este libro?* (1978). Lo llamaremos **el acertijo de Mirador** y nos acompañará todo el curso: en este capítulo lo escribimos con proposiciones, más adelante con cuantificadores, y luego lo resuelven la resolución, Prolog, un solucionador SAT, Z3 y, al final, Lean. Pero antes de resolverlo hay que poder escribirlo sin ambigüedades, y el español no ayuda.

> **Imagínalo así.** Piensa en una partitura. Antes de que nadie toque una nota, la partitura ya tiene reglas: cinco líneas, una clave, compases que suman lo mismo. Un pentagrama con siete líneas está **mal escrito**, aunque nadie lo haya tocado. Que la melodía sea bonita es otra cuestión, que solo se responde al tocarla. La lógica separa igual las dos cosas: primero, las reglas para escribir (la sintaxis); después, lo que lo escrito significa (la semántica).

Mira algunas trampas del español:

- **«O» inclusivo y exclusivo.** «Te llamo el lunes o el martes» suele excluir los dos días; «se pide título o experiencia» acepta a quien tenga ambos. La lógica elige uno, el inclusivo, y si hace falta el otro lo escribe aparte.
- **El alcance de la negación.** «Todos los vecinos no mienten» puede querer decir que ninguno miente o que no todos mienten.
- **La agrupación.** «Alma miente y Benito miente o Celia miente» admite dos lecturas: «(Alma miente y Benito miente) o Celia miente», y «Alma miente y (Benito miente o Celia miente)». Si Alma dice la verdad y Celia miente, la primera es verdadera y la segunda, falsa.

La última trampa es la que más importa en este capítulo, porque no depende del vocabulario sino de la **estructura**: la misma sucesión de palabras admite dos árboles distintos, y cada árbol tiene su propio significado.

La idea de un lenguaje sin estas trampas es vieja. Hacia 1685, Gottfried Wilhelm Leibniz soñó con una **característica universal** (*characteristica universalis*), un idioma de símbolos donde cada concepto tuviera su signo, y con un **cálculo del raciocinio** (*calculus ratiocinator*) que operara sobre esos signos como la aritmética opera sobre los números. Si dos personas discutían, escribió, bastaría sentarse y decir: «Calculemos». El sueño completo no se cumplió (el capítulo 6 explica por qué no puede cumplirse), pero su mitad modesta sí: hoy tenemos lenguajes formales donde razonar es calcular, y máquinas que calculan por nosotros.

Un **lenguaje formal** (*formal language*) es un conjunto de cadenas de símbolos definido por reglas precisas, sin depender de la intuición de quien lo lee. Tiene dos pisos, que se definen por separado:

- La **sintaxis** (*syntax*): qué cadenas están bien escritas. Es pura forma; una máquina la comprueba sin saber qué significa nada.
- La **semántica** (*semantics*): qué significa cada cadena bien escrita. En la lógica proposicional, el significado de una fórmula es un valor de verdad, que depende de los valores de sus variables.

*Diagrama: **Los dos pisos de un lenguaje formal.** De izquierda a derecha, el camino de una frase del acertijo. El texto «b <-> ~a» se corta en símbolos (①, el análisis léxico) y los símbolos se agrupan en un árbol según las reglas de formación (②, el análisis sintáctico): hasta aquí, el piso de la sintaxis, en morado, que no sabe nada de verdad ni de mentira. Después, una valuación da un valor a cada variable (③) y la semántica calcula el valor del árbol de las hojas a la raíz (④): el piso de la semántica, en verde. Un error de sintaxis detiene el camino antes de llegar al segundo piso.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#01-diagrama-1))

Así trabaja también un compilador: Python primero comprueba que el programa esté bien escrito (si falta un paréntesis, da un `SyntaxError` sin ejecutar nada) y solo después lo ejecuta.

## De Boole y Frege a Russell, Hilbert y la crisis de los fundamentos

La lógica que estudia este curso nació en el siglo XIX, cuando unos pocos matemáticos decidieron tratar el razonamiento con la misma precisión que el álgebra.

**George Boole** publicó *The Mathematical Analysis of Logic* en 1847 y *An Investigation of the Laws of Thought* en 1854. Su idea fue escribir las proposiciones como variables que valen 0 o 1 y operar con ellas como en el álgebra: $x \cdot y$ para «x y y», $1 - x$ para «no x». Nacía el **álgebra de Boole** (*Boolean algebra*), que un siglo después sería la base de los circuitos digitales.

**Gottlob Frege** dio el paso decisivo en 1879 con su *Begriffsschrift* («escritura conceptual»): un lenguaje formal completo, con cuantificadores, y un sistema de reglas para deducir. Fue la primera vez que una demostración podía comprobarse mecánicamente, sin apelar a la intuición. Frege quería algo más: deducir toda la aritmética de la lógica pura, el **logicismo**, y en 1893 publicó el primer tomo de sus *Leyes fundamentales de la aritmética*.

En junio de 1902, mientras el segundo tomo estaba en la imprenta, **Bertrand Russell** le escribió una carta. El sistema de Frege permitía formar el conjunto de todos los conjuntos que no se pertenecen a sí mismos, y ese conjunto se pertenece a sí mismo si y solo si no se pertenece: una contradicción, la **paradoja de Russell**. Frege agregó un apéndice reconociendo que el fundamento de su obra se tambaleaba. Russell y Alfred North Whitehead intentaron reparar el logicismo en los tres tomos de *Principia Mathematica* (1910-1913), con una teoría de tipos que prohibía esas construcciones.

**David Hilbert** propuso en los años veinte otro camino: formalizar la matemática en sistemas de axiomas y demostrar, con métodos finitos e indiscutibles, que esos sistemas eran consistentes y completos. Con Wilhelm Ackermann planteó en 1928 el **problema de la decisión** (*Entscheidungsproblem*): ¿existe un procedimiento mecánico que decida si una fórmula es válida?

Las respuestas llegaron rápido, y no fueron las que Hilbert esperaba. En 1930, Kurt Gödel demostró la completitud de la lógica de primer orden, una buena noticia; en 1931, sus teoremas de incompletitud mostraron que ningún sistema consistente que contenga la aritmética puede demostrar todas sus verdades ni su propia consistencia. En 1936, Alonzo Church y Alan Turing, cada uno por su lado, demostraron que el problema de la decisión no tiene solución. Para responderlo, Turing tuvo que definir qué es un «procedimiento mecánico», y así inventó la máquina que lleva su nombre. La computadora nació, en parte, de una pregunta de lógica.

*Diagrama: **De Leibniz a la computadora, en una línea de tiempo.** Arriba, los hitos de la lógica: la característica universal de Leibniz (hacia 1685), el álgebra de Boole (1847 y 1854), la *Begriffsschrift* de Frege (1879), la carta de Russell (1902), *Principia Mathematica* (1910-1913), el programa de Hilbert y el problema de la decisión (1928), la completitud de Gödel (1930), la incompletitud (1931) y Church y Turing (1936). Abajo, en verde, lo que la tecnología heredó: los circuitos de relés de Shannon (1937), las computadoras de programa almacenado (1945), el problema SAT de Cook (1971), Prolog (1972) y, hoy, los solucionadores SAT y SMT y los asistentes de demostración. En ámbar, los tres golpes a los fundamentos: la paradoja de Russell, la incompletitud y la indecidibilidad. Los capítulos del curso que retoman cada hito van entre corchetes.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#01-diagrama-2))

El capítulo 6 vuelve sobre Gödel, Church y Turing; este se queda con la parte más sencilla de la historia, la **lógica proposicional** (*propositional logic*), donde los átomos son afirmaciones enteras que son verdaderas o falsas.

## Alfabeto, conectivos y fórmulas bien formadas

El lenguaje de la lógica proposicional se construye como se construye un lenguaje de programación: primero el alfabeto, después las reglas de formación.

**Definición 1.1** (alfabeto de la lógica proposicional). El **alfabeto** (*alphabet*) tiene tres clases de símbolos:

1. un conjunto infinito numerable $\mathrm{Var}$ de **variables proposicionales** (*propositional variables*): $p, q, r, a, b, c, p_1, p_2, \dots$;
2. la **constante** $\bot$ (lo falso) y los **conectivos** (*connectives*): $\neg$ (no), $\wedge$ (y), $\vee$ (o), $\to$ (si… entonces) y $\leftrightarrow$ (si y solo si);
3. los **paréntesis** $($ y $)$.

Una variable proposicional representa una afirmación entera que puede ser verdadera o falsa, sin mirar su estructura interna: en el acertijo, $a$ es «Alma es caballero», $b$ es «Benito es caballero» y $c$ es «Celia es caballero». El conectivo $\neg$ es **unario** (toma una fórmula) y los otros cuatro son **binarios** (toman dos).

**Definición 1.2** (fórmulas bien formadas). El conjunto $\mathrm{Form}$ de las **fórmulas bien formadas** (*well-formed formulas*, abreviado fbf) es el menor conjunto de cadenas del alfabeto tal que:

1. cada variable $p \in \mathrm{Var}$ y la constante $\bot$ son fórmulas, llamadas **atómicas** (*atomic*);
2. si $\varphi$ es una fórmula, $\neg\varphi$ es una fórmula;
3. si $\varphi$ y $\psi$ son fórmulas y $\circ$ es uno de $\wedge, \vee, \to, \leftrightarrow$, entonces $(\varphi \circ \psi)$ es una fórmula.

Las letras griegas $\varphi$, $\psi$, $\chi$ no son símbolos del lenguaje: son **metavariables**, nombres que usamos al hablar del lenguaje para referirnos a cualquier fórmula. «El menor conjunto» es la cláusula de cierre: nada es fórmula si no se obtiene aplicando las reglas un número finito de veces. Es una definición recursiva de un conjunto, como las de las cadenas y los árboles de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html), y por eso sus propiedades se demuestran por **inducción estructural** (*structural induction*): se comprueban en las fórmulas atómicas y se muestra que cada regla las conserva. Esa técnica está desarrollada allí; aquí la usamos.

Por ejemplo, $((p \wedge q) \to \neg r)$ es una fórmula: $p$, $q$ y $r$ lo son por la regla 1; $(p \wedge q)$ y $\neg r$, por las reglas 3 y 2; y la cadena completa, por la regla 3. En cambio, $p \wedge \wedge q$, $(p \neg q)$ y $(p \wedge q$ no lo son: ninguna sucesión de reglas las produce.

En notación **BNF** (*Backus-Naur form*, la forma de Backus y Naur con que se escriben las gramáticas de los lenguajes de programación desde ALGOL 60), la definición entera cabe en una línea:

$$
\varphi \;::=\; p \;\mid\; \bot \;\mid\; \neg\varphi \;\mid\; (\varphi \wedge \varphi) \;\mid\; (\varphi \vee \varphi) \;\mid\; (\varphi \to \varphi) \;\mid\; (\varphi \leftrightarrow \varphi)
$$

La pregunta delicada es si cada fórmula se puede leer **de una sola manera**. Si una misma cadena pudiera construirse de dos formas distintas, como la frase «Alma miente y Benito miente o Celia miente», no sabríamos qué significa. Los paréntesis de la regla 3 están ahí para evitarlo, y hay que demostrar que bastan. Para eso contamos paréntesis: el **peso** de una cadena es su número de paréntesis que abren menos su número de paréntesis que cierran.

**Lema 1.3** (peso de las fórmulas y de sus prefijos). (a) Toda fórmula tiene peso 0. (b) Todo prefijo propio y no vacío de una fórmula tiene peso positivo, o está formado solo por símbolos $\neg$.

**Demostración · [Lema 1.3](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#c1-peso).** Por inducción estructural.

(a) Una fórmula atómica no tiene paréntesis. Si $\varphi$ tiene peso 0, $\neg\varphi$ también. Si $\varphi$ y $\psi$ tienen peso 0, $(\varphi \circ \psi)$ tiene peso $1 + 0 + 0 + 0 - 1 = 0$.

(b) Una fórmula atómica tiene un solo símbolo, así que no tiene prefijos propios no vacíos. Los prefijos propios no vacíos de $\neg\varphi$ son $\neg$, que está formado solo por $\neg$, y $\neg\pi$ con $\pi$ un prefijo propio no vacío de $\varphi$; por la hipótesis inductiva, $\pi$ tiene peso positivo o solo tiene $\neg$, y lo mismo vale para $\neg\pi$. Los prefijos propios de $(\varphi \circ \psi)$ son de cuatro tipos: $($, de peso 1; $(\pi$ con $\pi$ prefijo no vacío de $\varphi$ (propio o el propio $\varphi$), de peso $1 + w(\pi) \ge 1$, porque por la hipótesis o por (a) $w(\pi) \ge 0$; $(\varphi\circ$, de peso 1; y $(\varphi \circ \pi$ con $\pi$ prefijo no vacío de $\psi$, de peso $1 + 0 + w(\pi) \ge 1$. El único prefijo que vuelve a peso 0 es la fórmula entera, que no es propio. $\blacksquare$

∎

**Corolario 1.4** (ningún prefijo propio es fórmula). Si $\varphi$ es una fórmula, ningún prefijo propio y no vacío de $\varphi$ es una fórmula.

**Demostración · [Corolario 1.4](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#c1-prefijo).** Si un prefijo propio $\pi$ de $\varphi$ fuera fórmula, por el lema tendría peso 0 (por la parte a) y, a la vez, peso positivo o solo símbolos $\neg$ (por la parte b). Lo primero descarta el peso positivo, así que $\pi$ estaría formada solo por $\neg$. Pero toda fórmula contiene al menos un símbolo atómico (es inmediato por inducción estructural), así que $\pi$ no es fórmula. $\blacksquare$

∎

**Teorema 1.5** (lectura única). Toda fórmula $\varphi$ cumple exactamente uno de estos casos: es atómica; es $\neg\psi$ para una única fórmula $\psi$; o es $(\psi \circ \chi)$ para un único conectivo binario $\circ$ y únicas fórmulas $\psi$ y $\chi$.

La idea de la demostración: el primer símbolo dice en qué caso estamos, y si una fórmula se pudiera partir de dos maneras, una de las dos partes izquierdas sería un prefijo propio de la otra, lo que el corolario prohíbe.

**Demostración · [Teorema 1.5](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#c1-lectura-unica).** Por la definición, toda fórmula está en alguno de los tres casos. Son excluyentes porque empiezan con símbolos distintos: un símbolo atómico, $\neg$ o $($. En el caso $\neg\psi$, la fórmula $\psi$ es la cadena que sigue al primer símbolo, así que es única. En el tercer caso, supongamos que $(\psi \circ \chi) = (\psi' \circ' \chi')$. Quitando el primer paréntesis, las cadenas $\psi \circ \chi)$ y $\psi' \circ' \chi')$ son iguales, así que $\psi$ y $\psi'$ son prefijos de la misma cadena y uno es prefijo del otro. Si fueran distintas, una sería prefijo propio y no vacío de la otra, y las dos son fórmulas: contradice el corolario [Corolario 1.4](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#c1-prefijo). Luego $\psi = \psi'$; el símbolo siguiente da $\circ = \circ'$, y lo que queda antes del último paréntesis da $\chi = \chi'$. $\blacksquare$

∎

El teorema de lectura única (*unique readability*) es lo que permite definir funciones sobre las fórmulas por recursión: el número de conectivos, la profundidad, el conjunto de variables y, sobre todo, el valor de verdad. Si una fórmula pudiera leerse de dos maneras, una definición recursiva podría darle dos valores. Todos los analizadores de lenguajes de programación dependen de una propiedad análoga de su gramática.

## Árboles sintácticos y precedencia de los conectivos

Por el teorema de lectura única, cada fórmula tiene una descomposición única, y esa descomposición se dibuja como un **árbol sintáctico** (*syntax tree*, o *parse tree*): la raíz es el **conectivo principal** (*main connective*), el último que se aplicó; sus hijos son los árboles de las subfórmulas; las hojas son las fórmulas atómicas. Las **subfórmulas** (*subformulas*) de $\varphi$ son las fórmulas que aparecen como nodos de su árbol, incluida la propia $\varphi$.

Con todos los paréntesis, las fórmulas se vuelven ilegibles: el dicho de Alma, escrito con la regla 3 al pie de la letra, es $(a \leftrightarrow ((\neg a \vee \neg b) \vee \neg c))$. Por eso se adoptan **convenciones de precedencia** (*precedence*), como en la aritmética, donde $2 + 3 \cdot 4$ es $2 + (3 \cdot 4)$:

1. Se omiten los paréntesis externos.
2. Los conectivos ligan con esta fuerza, de mayor a menor: $\neg$, $\wedge$, $\vee$, $\to$, $\leftrightarrow$.
3. $\wedge$ y $\vee$ asocian a la izquierda: $p \vee q \vee r$ es $((p \vee q) \vee r)$.
4. $\to$ asocia a la derecha: $p \to q \to r$ es $(p \to (q \to r))$.

Con estas reglas, el dicho de Alma se escribe $a \leftrightarrow \neg a \vee \neg b \vee \neg c$, aunque aquí preferimos dejar un par de paréntesis para que se lea sin esfuerzo: $a \leftrightarrow (\neg a \vee \neg b \vee \neg c)$. Las convenciones son abreviaturas: la fórmula «oficial» sigue siendo la de todos los paréntesis, y no todos los libros usan el mismo orden (algunos ponen $\wedge$ y $\vee$ al mismo nivel y exigen paréntesis entre ellos). Cuando hay duda, se ponen paréntesis.

*Diagrama: **El árbol sintáctico del dicho de Alma.** La fórmula $a \leftrightarrow (\neg a \vee \neg b \vee \neg c)$ tiene como conectivo principal el $\leftrightarrow$ de la raíz. Su hijo izquierdo es la hoja $a$; el derecho es un $\vee$ cuyo primer hijo es otro $\vee$, porque $\vee$ asocia a la izquierda. Debajo de cada $\neg$ cuelga una variable. Los números junto a cada nodo indican la profundidad: el árbol tiene 10 nodos, 4 hojas y profundidad 4. Tiene 9 subfórmulas distintas, porque la hoja $a$ aparece dos veces.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#01-diagrama-3))

*Diagrama: **Una cadena, dos árboles.** Sin paréntesis ni precedencia, «p ∧ q ∨ r» admite dos árboles. A la izquierda, el que dicta la convención (el $\wedge$ liga más): $(p \wedge q) \vee r$. A la derecha, el otro: $p \wedge (q \vee r)$. Abajo, la valuación $p = \mathsf{F}$, $r = \mathsf{V}$ (con $q$ cualquiera) los separa: el árbol de la izquierda vale $\mathsf{V}$ y el de la derecha, $\mathsf{F}$. Por eso la lectura única es necesaria antes de hablar de significado.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#01-diagrama-4))

Las mismas reglas rigen en los lenguajes de programación, y no siempre coinciden con las de la lógica. En Python, `not` liga más que `and`, que liga más que `or`, igual que $\neg$, $\wedge$ y $\vee$. En C y en JavaScript, `&&` liga más que `||`. Pero en C el `&` de bits liga **menos** que la comparación `==`, así que `x & 1 == 0` se lee como `x & (1 == 0)`, un error clásico que los compiladores modernos señalan con una advertencia.

Un programa que convierte una cadena de símbolos en su árbol sintáctico se llama **analizador sintáctico** (*parser*). El más sencillo de escribir a mano es el **descendente recursivo** (*recursive descent*): una función por regla de la gramática, que se llaman entre sí. Así funcionan los analizadores de GCC y de Clang para C y C++, y Python usa desde la versión 3.9 un analizador de gramáticas PEG (*parsing expression grammar*). Los compiladores e intérpretes se estudian a fondo en [Compiladores](https://aaramirez.github.io/compiladores/temario.html); aquí basta un analizador de veinte líneas.

> **Laboratorio interactivo: El analizador de fórmulas: escribe una fórmula y mira su árbol sintáctico, o el error si no está bien formada**
>
> Escribe una fórmula con los botones de los conectivos o con su versión de teclado (`~` para ¬, `&` para ∧, `|` para ∨, `->` para →, `<->` para ↔). El laboratorio la analiza con las reglas de precedencia del capítulo y dibuja su árbol; la lectura da la fórmula con todos los paréntesis, el conectivo principal, el número de subfórmulas y la profundidad. Si la cadena no está bien formada, marca el símbolo donde falla. Prueba los ejemplos de la lista, y luego escribe «p ∧ q ∨ r» y «p ∧ (q ∨ r)» y compara los árboles.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#01-lab-1

### Práctica (en la terminal): Crea la carpeta del curso y escribe un analizador descendente recursivo

Vas a crear la carpeta `logica`, con un entorno virtual de Python, que usan las prácticas de todo el curso. Esta práctica no necesita bibliotecas externas; la del capítulo 2 agrega SymPy. Necesitas Python 3.10 o más reciente.

```
# Windows
mkdir $HOME\logica
cd $HOME\logica
python -m venv .venv
.venv\Scripts\activate

# macOS y Linux
mkdir -p ~/logica
cd ~/logica
python3 -m venv .venv
source .venv/bin/activate
```

1. Guarda este programa como `formulas.py` dentro de `logica`. La función `binaria` implementa la precedencia: solo acepta conectivos de un nivel igual o mayor que el que recibe.

```
"""Un analizador de fórmulas proposicionales: del texto al árbol sintáctico.

Uso: python formulas.py
"""
import re

# Precedencia: ¬ liga más que ∧, que liga más que ∨, luego → y al final ↔
BINARIOS = {"↔": 1, "→": 2, "∨": 3, "∧": 4}
ASCII = {"<->": "↔", "->": "→", "|": "∨", "&": "∧", "~": "¬"}
TOKEN = re.compile(r"\s*(<->|->|[|&~()¬∧∨→↔⊥]|[a-z][0-9]*)")

def tokens(texto):
    pos, salida = 0, []
    texto = texto.rstrip()
    while pos < len(texto):
        m = TOKEN.match(texto, pos)
        if not m:
            raise SyntaxError(f"símbolo desconocido en la posición {pos}: {texto[pos:]!r}")
        salida.append(ASCII.get(m.group(1), m.group(1)))
        pos = m.end()
    return salida

def analizar(texto):
    """Devuelve el árbol como tuplas: ('p',), ('¬', A) o ('∧', A, B)."""
    t = tokens(texto)
    i = 0

    def ver():
        return t[i] if i < len(t) else None

    def binaria(nivel_min):
        nonlocal i
        izq = unaria()
        while ver() in BINARIOS and BINARIOS[ver()] >= nivel_min:
            op = t[i]
            i += 1
            # → es asociativa a la derecha; ∧, ∨ y ↔, a la izquierda
            der = binaria(BINARIOS[op] if op == "→" else BINARIOS[op] + 1)
            izq = (op, izq, der)
        return izq

    def unaria():
        nonlocal i
        s = ver()
        if s == "¬":
            i += 1
            return ("¬", unaria())
        if s == "(":
            i += 1
            dentro = binaria(1)
            if ver() != ")":
                raise SyntaxError(f"falta ')' en el símbolo {i + 1}")
            i += 1
            return dentro
        if s is not None and (s == "⊥" or s[0].isalpha()):
            i += 1
            return (s,)
        raise SyntaxError(f"se esperaba una variable, '¬' o '(' en el símbolo {i + 1}, y llegó {s!r}")

    arbol = binaria(1)
    if i != len(t):
        raise SyntaxError(f"sobra {t[i]!r} en el símbolo {i + 1}")
    return arbol

def con_parentesis(a):
    if len(a) == 1:
        return a[0]
    if a[0] == "¬":
        return "¬" + con_parentesis(a[1])
    return f"({con_parentesis(a[1])} {a[0]} {con_parentesis(a[2])})"

def dibujar(a, sangria=""):
    print(sangria + a[0])
    for hijo in a[1:]:
        dibujar(hijo, sangria + "   ")

if __name__ == "__main__":   # al importarlo desde otro programa, no corre los ejemplos
    for f in ["p & q | r", "p -> q -> r", "a <-> ~a | ~b | ~c", "~(p | q", "p q"]:
        try:
            arbol = analizar(f)
            print(f"{f}  =>  {con_parentesis(arbol)}")
            dibujar(arbol, "   ")
        except SyntaxError as e:
            print(f"{f}  =>  error: {e}")
```

2. Córrelo:

```
# Windows
python formulas.py

# macOS y Linux
python3 formulas.py
```

**Qué observar:** `p & q | r` sale como `((p ∧ q) ∨ r)`, porque ∧ liga más; `p -> q -> r` agrupa a la derecha, `(p → (q → r))`, y el dicho de Alma agrupa los ∨ a la izquierda, como en la figura del árbol. Los dos últimos casos no llegan a tener árbol: falta un paréntesis y sobra una variable, y el error dice en qué símbolo. Cada función del programa corresponde a una regla de la gramática, y la recursión de `unaria` y `binaria` sigue la recursión de la definición de fórmula. El capítulo 3 reusa este analizador para un demostrador automático. Si la consola de Windows muestra mal los símbolos, ejecuta antes `chcp 65001`.

## Valuaciones y la semántica de cada conectivo

Hasta aquí, las fórmulas son dibujos sin significado. La semántica empieza con una decisión: cada variable vale **verdadero** o **falso**, y nada más. Es el principio de **bivalencia** (*bivalence*). Escribimos los valores de verdad como $1$ (verdadero, $\mathsf{V}$) y $0$ (falso, $\mathsf{F}$), como Boole.

**Definición 1.6** (valuación). Una **valuación** (*valuation*, también *truth assignment*) es una función $v : \mathrm{Var} \to \{0, 1\}$. Su **extensión** a todas las fórmulas, $\bar v : \mathrm{Form} \to \{0, 1\}$, se define por recursión:

$$
\begin{aligned}
\bar v(p) &= v(p), & \bar v(\bot) &= 0, & \bar v(\neg\varphi) &= 1 - \bar v(\varphi),\\
\bar v(\varphi \wedge \psi) &= \min\big(\bar v(\varphi), \bar v(\psi)\big), & \bar v(\varphi \vee \psi) &= \max\big(\bar v(\varphi), \bar v(\psi)\big), \\
\bar v(\varphi \to \psi) &= \max\big(1 - \bar v(\varphi), \bar v(\psi)\big), & \bar v(\varphi \leftrightarrow \psi) &= 1 \text{ si y solo si } \bar v(\varphi) = \bar v(\psi).
\end{aligned}
$$

Si $\bar v(\varphi) = 1$ decimos que $v$ **satisface** $\varphi$, o que es un **modelo** de $\varphi$, y escribimos $v \models \varphi$.

**Teorema 1.7** (la extensión existe y es única). Para cada valuación $v$ existe una y solo una función $\bar v : \mathrm{Form} \to \{0,1\}$ que cumple las igualdades de la definición.

**Demostración · [Teorema 1.7](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#c1-extension).** **Unicidad.** Si $\bar v$ y $\bar v'$ cumplen las igualdades, se demuestra $\bar v(\varphi) = \bar v'(\varphi)$ por inducción estructural: en las atómicas las dos valen $v(p)$ o $0$, y en $\neg\varphi$ o en $\varphi \circ \psi$ las dos se calculan con la misma operación a partir de valores que, por la hipótesis inductiva, coinciden.

**Existencia.** Se define $\bar v(\varphi)$ por recursión sobre el número de conectivos de $\varphi$. Si $\varphi$ es atómica, el valor está dado. Si no, por el teorema de lectura única [Teorema 1.5](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#c1-lectura-unica) $\varphi$ es $\neg\psi$ o $(\psi \circ \chi)$ de una sola manera, con $\psi$ y $\chi$ de menos conectivos, cuyos valores ya están definidos; se aplica la igualdad correspondiente. Como la descomposición es única, a cada fórmula le toca exactamente una igualdad y el valor queda bien definido. $\blacksquare$

∎

Fíjate dónde se usó la lectura única: sin ella, la cadena «p ∧ q ∨ r» tendría dos descomposiciones y dos valores posibles, como en la figura de los dos árboles. La segunda propiedad básica dice que el valor de una fórmula solo depende de sus propias variables, lo que justifica las tablas de verdad del capítulo siguiente.

**Lema 1.8** (coincidencia). Si dos valuaciones $v$ y $w$ coinciden en las variables que aparecen en $\varphi$, entonces $\bar v(\varphi) = \bar w(\varphi)$.

**Demostración · [Lema 1.8](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#c1-coincidencia).** Por inducción estructural. Si $\varphi$ es una variable $p$, por hipótesis $v(p) = w(p)$; si es $\bot$, las dos valen 0. Si $\varphi = \neg\psi$, las variables de $\psi$ son las de $\varphi$, así que $\bar v(\psi) = \bar w(\psi)$ por la hipótesis inductiva y $\bar v(\varphi) = 1 - \bar v(\psi) = 1 - \bar w(\psi) = \bar w(\varphi)$. Si $\varphi = (\psi \circ \chi)$, las variables de $\psi$ y de $\chi$ están entre las de $\varphi$; por la hipótesis inductiva sus valores coinciden, y el de $\varphi$ se calcula con la misma operación. $\blacksquare$

∎

Las igualdades de la definición son las **tablas de verdad** de los conectivos, que conviene ver de una vez.

*Diagrama: **La semántica de cada conectivo.** Una tabla con las cuatro combinaciones de valores de $\varphi$ y $\psi$ en las filas y, en las columnas, $\neg\varphi$, $\varphi \wedge \psi$, $\varphi \vee \psi$, $\varphi \to \psi$ y $\varphi \leftrightarrow \psi$. Las celdas verdes son $\mathsf{V}$ y las de fondo neutro, $\mathsf{F}$. Debajo de cada columna, la frase que la resume: la conjunción es verdadera solo si las dos lo son; la disyunción, si al menos una lo es; la implicación es falsa en un único caso, antecedente verdadero y consecuente falso, recuadrado en ámbar; el bicondicional, cuando los dos valores coinciden.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#01-diagrama-5))

La **conjunción** (*conjunction*) y la **disyunción** (*disjunction*) inclusiva no sorprenden. La que sí sorprende es la **implicación material** (*material implication*): $\varphi \to \psi$ solo es falsa cuando $\varphi$ es verdadera y $\psi$ falsa. Así, «si $2 + 2 = 5$, entonces la Luna es de queso» es verdadera, porque su antecedente es falso. El español usa «si… entonces» para relaciones de causa, de tiempo o de razón; la lógica se queda solo con la parte que interesa para razonar: **una implicación verdadera nunca lleva de una verdad a una falsedad**. Es lo que se necesita para que una cadena de implicaciones verdaderas, aplicada a premisas verdaderas, dé conclusiones verdaderas. En $\varphi \to \psi$, $\varphi$ es el **antecedente** y $\psi$ el **consecuente**.

El **bicondicional** (*biconditional*) $\varphi \leftrightarrow \psi$ dice que las dos fórmulas tienen el mismo valor. Es el conectivo que necesita el acertijo, y $\bot$ es una fórmula que vale 0 en toda valuación; con ella, $\neg\varphi$ tiene el mismo valor que $\varphi \to \bot$, un hecho que el capítulo 3 aprovecha.

El cálculo de $\bar v$ sigue el árbol: se conocen los valores de las hojas y cada nodo calcula el suyo a partir de los de sus hijos, de abajo arriba. Es un recorrido en **postorden** (*postorder*), el mismo que usa un intérprete para evaluar una expresión.

> **Laboratorio interactivo: Evalúa el árbol: cambia los valores de las variables y mira la verdad subir de las hojas a la raíz**
>
> Elige una fórmula de la lista (los tres dichos del acertijo de Mirador están entre ellas) o escribe la tuya. Cada variable tiene un botón que alterna entre V y F. Pulsa «Paso» para evaluar un nodo a la vez, de las hojas a la raíz, o «Evaluar todo» para verlo de una vez: cada nodo se pinta de verde si vale V y de gris si vale F. La lectura dice qué regla se aplicó en cada paso y el valor final. Busca una valuación que haga verdaderos los tres dichos a la vez.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#01-lab-2

## El acertijo de Mirador escrito con proposiciones

El acertijo más famoso de este género es el **acertijo de la cebra** (*zebra puzzle*), publicado en la revista *Life International* en 1962: cinco casas, cinco dueños de cinco nacionalidades, quince pistas y la pregunta de quién tiene la cebra. Es demasiado grande para el primer capítulo, aunque un solucionador lo resuelve en milisegundos, como verás en el capítulo 9. El curso usa una versión más chica con la misma idea, el acertijo de Mirador, que se puede resolver a mano, se puede agrandar y tiene una solución única.

Formalizar es elegir las variables y traducir. Las variables son tres: $a$ es «Alma es caballero», $b$ es «Benito es caballero» y $c$ es «Celia es caballero». Entonces $\neg a$ dice que Alma es bribona, y así con los otros. La clave está en cómo se traduce «X dice φ»: si X es caballero, φ es verdadera; si X es bribón, φ es falsa. Es decir, X es caballero **si y solo si** lo que dice es verdad. Cada dicho se vuelve un bicondicional:

$$
\begin{aligned}
A &:= a \leftrightarrow (\neg a \vee \neg b \vee \neg c) && \text{Alma: «al menos uno de nosotros es bribón»},\\
B &:= b \leftrightarrow \neg a && \text{Benito: «Alma es bribona»},\\
C &:= c \leftrightarrow \neg b && \text{Celia: «Benito miente»}.
\end{aligned}
$$

«Benito miente» es «Benito es bribón», $\neg b$. «Al menos uno de los tres es bribón» es la disyunción de las tres negaciones. Resolver el acertijo es encontrar las valuaciones que satisfacen $A \wedge B \wedge C$.

*Diagrama: **El acertijo de Mirador, de la escena a las fórmulas.** Arriba, los tres vecinos en el andén de la estación Mirador, cada uno con su globo de diálogo. En el medio, la regla de traducción: «X dice φ» se escribe $x \leftrightarrow \varphi$. Abajo, el razonamiento por casos: si Alma fuera bribona ($a = \mathsf{F}$), su frase sería verdadera, porque ella misma sería la bribona del grupo, y un bribón no puede decir una verdad (rama tachada); luego Alma es caballero. Con $a = \mathsf{V}$, el dicho de Benito lo hace bribón, y el de Celia la hace caballero. La última caja comprueba la frase de Alma: Benito es el bribón que ella anunció.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#01-diagrama-6))

**Proposición 1.9** (la solución del acertijo de Mirador). La fórmula $A \wedge B \wedge C$ tiene un único modelo: $a = 1$, $b = 0$, $c = 1$. Alma y Celia son caballeros y Benito es bribón.

**Demostración · [Proposición 1.9](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html#c1-mirador).** Sea $v$ una valuación que satisface $A$, $B$ y $C$. Supongamos $v(a) = 0$. Entonces $\bar v(\neg a) = 1$, así que $\bar v(\neg a \vee \neg b \vee \neg c) = 1$; como $v$ satisface $A$, los dos lados del bicondicional tienen el mismo valor y $v(a) = 1$, una contradicción. Luego $v(a) = 1$. Como $v$ satisface $B$, $v(b) = \bar v(\neg a) = 0$. Como satisface $C$, $v(c) = \bar v(\neg b) = 1$. Así que la única valuación posible en $a, b, c$ es $(1, 0, 1)$. Falta ver que lo es: con esos valores, $\bar v(\neg a \vee \neg b \vee \neg c) = 1$ porque $\neg b$ vale 1, igual que $a$, así que $A$ se cumple; $B$ y $C$ se cumplen por construcción. Por el lema de coincidencia, el resto de las variables no importa. $\blacksquare$

∎

La demostración es un razonamiento por casos y por el absurdo, escrito en español con apoyo en la semántica. El capítulo 3 hace lo mismo dentro de un sistema formal, la deducción natural, donde cada paso es una regla que una máquina puede comprobar. La otra manera de resolverlo es la fuerza bruta: probar las $2^3 = 8$ valuaciones de $a$, $b$ y $c$.

### Práctica (en la terminal): Resuelve el acertijo de Mirador por fuerza bruta

Vas a recorrer las 8 valuaciones de $a$, $b$ y $c$ con `itertools.product` y a evaluar los tres dichos. Entra a la carpeta `logica` y activa el entorno, como en la práctica anterior (`cd` y `activate`).

1. Guarda este programa como `acertijo.py`:

```
"""El acertijo de Mirador: probar las 8 valuaciones de a, b y c.

Uso: python acertijo.py
"""
from itertools import product

def sii(x, y):
    """El bicondicional: verdadero cuando x e y tienen el mismo valor."""
    return x == y

def dichos(a, b, c):
    alma = sii(a, (not a) or (not b) or (not c))  # «al menos uno es bribón»
    benito = sii(b, not a)                          # «Alma es bribona»
    celia = sii(c, not b)                           # «Benito miente»
    return alma, benito, celia

VF = {True: "V", False: "F"}
papel = {True: "caballero", False: "bribón"}
print("a b c | Alma Benito Celia | los tres")
soluciones = []
for a, b, c in product([True, False], repeat=3):
    d = dichos(a, b, c)
    fila = " ".join(VF[x] for x in (a, b, c))
    print(f"{fila} |  {VF[d[0]]}     {VF[d[1]]}     {VF[d[2]]}   |    {VF[all(d)]}")
    if all(d):
        soluciones.append((a, b, c))

print("Soluciones:", len(soluciones))
for a, b, c in soluciones:
    print(f"Alma: {papel[a]}. Benito: {papel[b]}. Celia: {papel[c]}.")
```

2. Córrelo:

```
# Windows
python acertijo.py

# macOS y Linux
python3 acertijo.py
```

**Qué observar:** de las 8 filas, solo `V F V` hace verdaderos los tres dichos: hay una única solución, la de la demostración. Fíjate en las cuatro filas que empiezan con `F`: en todas, el dicho de Alma es falso, que es el argumento de la demostración en forma de tabla. Cambia el dicho de Celia por «Benito dice la verdad» (`sii(c, b)`) y vuelve a correrlo: el acertijo se queda sin solución. En Python, `==` entre dos booleanos es exactamente el bicondicional.

Con tres vecinos, la fuerza bruta revisa 8 filas. Con 30 vecinos serían más de mil millones, y con 300, más filas que átomos en el universo observable. El capítulo 2 mide ese límite y presenta las formas normales con las que trabajan los solucionadores, que en el capítulo 9 resuelven acertijos con miles de variables sin recorrer las filas una por una.

> **Un caso real.** En 1937, Claude Shannon, con 21 años, presentó en el MIT su tesis de maestría, *A Symbolic Analysis of Relay and Switching Circuits*, publicada en 1938. Mostró que un circuito de relés en serie se comporta como una conjunción y uno en paralelo, como una disyunción, así que diseñar un circuito de conmutación es escribir una fórmula proposicional, y simplificar el circuito es simplificar la fórmula. Hasta entonces, los ingenieros de las centrales telefónicas diseñaban esos circuitos a ojo. La idea pasó de los relés a las válvulas y de las válvulas a los transistores: cada compuerta de un procesador actual es un conectivo, y los programas de diseño electrónico (*EDA*, *electronic design automation*) manipulan fórmulas con millones de variables.

> **En la práctica.** **Fórmulas proposicionales en el software de todos los días.** Una regla de un *firewall* («permitir si el puerto es 443 y el origen no está en la lista negra»), una consulta SQL (`WHERE activo AND NOT moroso OR vip`), la condición de una bandera de funcionalidad (*feature flag*) o un filtro de correo son fórmulas proposicionales con su propia sintaxis y sus propias reglas de precedencia. En SQL, como en la lógica, `AND` liga más que `OR`, y la consulta de ejemplo deja pasar a cualquier `vip`, aunque sea moroso y esté inactivo: un error frecuente que se evita poniendo paréntesis.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Escribe con todos los paréntesis y dibuja el árbol de $\neg p \wedge q \to r \vee \neg s \leftrightarrow p$, según las convenciones del capítulo. ¿Cuál es el conectivo principal?

**Pista.** Agrupa primero los $\neg$, después los $\wedge$, los $\vee$, el $\to$ y, al final, el $\leftrightarrow$.

**Solución.** $(((\neg p \wedge q) \to (r \vee \neg s)) \leftrightarrow p)$. El conectivo principal es $\leftrightarrow$.

**Ejercicio 1.2** ★☆☆. Formaliza, con variables que digan qué representan, «Benito sale de Mirador solo si llueve, y si no llueve, Celia toma el metro».

**Pista.** «$\varphi$ solo si $\psi$» es $\varphi \to \psi$.

**Solución.** Con $s$: «Benito sale de Mirador», $\ell$: «llueve», $m$: «Celia toma el metro», la fórmula es $(s \to \ell) \wedge (\neg \ell \to m)$.

**Ejercicio 1.3** ★★☆. Demuestra por inducción estructural que en toda fórmula sin $\neg$ el número de símbolos atómicos (contados con repetición) es exactamente uno más que el número de conectivos binarios.

**Pista.** Es el mismo argumento que el de las hojas y los vértices internos de un árbol binario lleno, en Matemáticas discretas.

**Solución.** Atómica: 1 símbolo atómico y 0 conectivos. Si $\varphi$ y $\psi$ cumplen $\mathrm{at} = \mathrm{con} + 1$, entonces $(\varphi \circ \psi)$ tiene $\mathrm{at}(\varphi) + \mathrm{at}(\psi) = \mathrm{con}(\varphi) + \mathrm{con}(\psi) + 2 = \mathrm{con}((\varphi \circ \psi)) + 1$.

**Ejercicio 1.4** ★★☆. Un cuarto vecino, Darío, llega a la estación y dice: «Alma y yo somos del mismo tipo». Escribe su dicho como fórmula y averigua si el acertijo agrandado sigue teniendo solución única.

**Pista.** «Del mismo tipo» es $a \leftrightarrow d$. Las tres primeras fórmulas ya fijan $a$, $b$ y $c$, pero el dicho de Alma ahora habla de cuatro vecinos.

**Solución.** Darío dice $D := d \leftrightarrow (a \leftrightarrow d)$, que es equivalente a $a$ (compruébalo con las cuatro valuaciones de $a$ y $d$). Los dichos de Alma, Benito y Celia no cambian (Alma habló de los tres que estaban), así que siguen fijando $a = 1$, $b = 0$, $c = 1$, y $D$ se cumple tanto con $d = 1$ como con $d = 0$: hay dos soluciones. Con Alma caballero, la frase de Darío es verdad si él es caballero y mentira si es bribón, así que no informa nada sobre él.

**Ejercicio 1.5** ★★★. Sea $\mathrm{Form}_{\neg,\wedge}$ el conjunto de fórmulas que solo usan $\neg$ y $\wedge$. Demuestra que si $\varphi \in \mathrm{Form}_{\neg,\wedge}$ y $v$, $w$ son valuaciones con $v(p) = 1 - w(p)$ para toda variable, no tiene por qué cumplirse $\bar v(\varphi) = 1 - \bar w(\varphi)$. Da un contraejemplo y explica qué propiedad sí se conserva si se cambia $\wedge$ por $\leftrightarrow$.

**Pista.** Prueba con $p \wedge \neg p$. Para $\leftrightarrow$, mira qué pasa con $p \leftrightarrow q$ si se invierten las dos variables.

**Solución.** $\varphi = p \wedge \neg p$ vale 0 en toda valuación, así que $\bar v(\varphi) = \bar w(\varphi) = 0$. Con solo $\leftrightarrow$ y variables, invertir todas las variables no cambia el valor de una fórmula con un número par de apariciones de variables y lo invierte con un número impar (inducción estructural: $\bar v(\varphi \leftrightarrow \psi) = 1 \oplus \bar v(\varphi) \oplus \bar v(\psi)$, donde $\oplus$ es la suma módulo 2).

## La idea clave

Un lenguaje formal tiene dos pisos que se construyen por separado. La sintaxis define, por recursión, qué cadenas son fórmulas, y el teorema de lectura única garantiza que cada una se descompone en un solo árbol; las convenciones de precedencia solo abrevian paréntesis. La semántica da a cada variable un valor de verdad y extiende ese valor a todas las fórmulas por recursión sobre el árbol, conectivo por conectivo: lo puede hacer porque el árbol es único, y el resultado solo depende de las variables que aparecen. Con eso, el acertijo de Mirador se vuelve tres bicondicionales con un único modelo: Alma y Celia son caballeros y Benito es bribón. La sintaxis dice qué se puede escribir y la semántica dice qué significa: se definen por separado.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre la sintaxis y la semántica de un lenguaje formal?**
  Respuesta: La sintaxis define qué cadenas están bien escritas, sin mirar su significado; la semántica asigna un significado (en la lógica proposicional, un valor de verdad) a cada cadena bien escrita.
- **¿Por qué hace falta el teorema de lectura única antes de definir el valor de una fórmula?**
  Respuesta: Porque el valor se define por recursión sobre la descomposición de la fórmula; si una cadena pudiera descomponerse de dos maneras, podría recibir dos valores distintos.
- **¿Cómo se lee $p \to q \to r$ con las convenciones del capítulo?**
  Respuesta: Como $p \to (q \to r)$: la implicación asocia a la derecha.
- **¿En qué único caso es falsa $\varphi \to \psi$?**
  Respuesta: Cuando $\varphi$ es verdadera y $\psi$ es falsa.
- **¿Por qué el dicho «X dice φ» se traduce como $x \leftrightarrow \varphi$?**
  Respuesta: Porque un caballero dice solo verdades y un bribón solo mentiras: X es caballero exactamente cuando φ es verdadera.
- **¿Por qué Alma no puede ser bribona en el acertijo de Mirador?**
  Respuesta: Porque si lo fuera, su frase «al menos uno de nosotros es bribón» sería verdadera, y un bribón no puede decir una verdad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la notación polaca de Łukasiewicz y por qué no necesita paréntesis?
   Pista: busca «notación polaca Łukasiewicz paréntesis» y «notación polaca inversa calculadoras HP».
2. ¿Qué es una gramática ambigua y por qué el problema de decidir si una gramática libre de contexto es ambigua no tiene algoritmo?
   Pista: busca «ambigüedad gramáticas libres de contexto indecidible».
3. ¿Qué lógicas usan tres o más valores de verdad, y para qué se usa el valor «desconocido» en SQL?
   Pista: busca «lógica trivalente Kleene» y «SQL NULL three-valued logic».
4. ¿Qué es la paradoja de la implicación material y qué propusieron C. I. Lewis y la lógica relevante para evitarla?
   Pista: busca «paradojas de la implicación material lógica relevante».

## Para saber más

### Para saber más

- [forall x: Calgary](https://forallx.openlogicproject.org/) · un libro de texto abierto de introducción a la lógica formal, con la sintaxis y las tablas de verdad, en inglés
- [Open Logic Project](https://builds.openlogicproject.org/) · textos abiertos de lógica para cursos universitarios, con la lectura única y la inducción sobre fórmulas, en inglés
- [Gottlob Frege, en la Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/frege/) · la Begriffsschrift y el proyecto logicista, en inglés
- [La paradoja de Russell, en la Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/russell-paradox/) · la carta de 1902 y sus consecuencias, en inglés
- [El programa de Hilbert, en la Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/hilbert-program/) · la crisis de los fundamentos y la respuesta de Hilbert, en inglés
- [Inducción y recursión, en Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html) · la inducción estructural que este capítulo usa para las fórmulas
