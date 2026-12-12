---
titulo: "Tablas de verdad, consecuencia lógica y formas normales"
curso: "Lógica simbólica"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tablas de verdad, consecuencia lógica y formas normales

*Con la semántica del capítulo anterior, una fórmula se puede calcular en todas sus valuaciones a la vez: es la tabla de verdad. De ahí salen las ideas que usa todo el curso: tautología, consecuencia, equivalencia y las formas normales que reciben los solucionadores. Y también el gran límite: con n variables, la tabla tiene 2ⁿ filas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Tablas de verdad: satisfacible, tautología y contradicción

En el capítulo 1 resolvimos el acertijo de Mirador probando las ocho valuaciones de $a$, $b$ y $c$. Esa lista ordenada de todas las valuaciones, con el valor de la fórmula en cada una, es la **tabla de verdad** (*truth table*) de la fórmula. Por el lema de coincidencia, el valor solo depende de las variables que aparecen, así que una fórmula con $n$ variables tiene una tabla de $2^n$ filas, y la tabla dice todo lo que la semántica sabe de ella.

> **Imagínalo así.** Piensa en un interruptor de escalera: dos interruptores, uno abajo y otro arriba, y una lámpara. Para saber cuándo se enciende basta probar las cuatro posiciones posibles de los dos interruptores y anotar el resultado. Esa hoja con cuatro renglones es una tabla de verdad. Un electricista que la tiene ya no necesita mirar los cables: sabe todo lo que el circuito hace.

La lámpara de la escalera es, según cómo se cableó, $p \leftrightarrow q$ o su negación: se enciende cuando los dos interruptores están en la misma posición, o cuando están en posiciones distintas. Las tablas de verdad en la forma actual aparecen en 1921, en el *Tractatus* de Ludwig Wittgenstein y, por separado, en un artículo de Emil Post basado en su tesis doctoral.

**Definición 2.1** (satisfacible, tautología, contradicción). Una fórmula $\varphi$ es:

1. **satisfacible** (*satisfiable*) si alguna valuación la satisface: $v \models \varphi$ para alguna $v$;
2. una **tautología** o fórmula **válida** (*tautology*, *valid*) si toda valuación la satisface, y se escribe $\models \varphi$;
3. una **contradicción** o fórmula **insatisfacible** (*contradiction*, *unsatisfiable*) si ninguna valuación la satisface.

Un conjunto de fórmulas $\Gamma$ es satisfacible si alguna valuación satisface a todas sus fórmulas a la vez.

En la tabla, una tautología tiene solo $\mathsf{V}$ en la última columna; una contradicción, solo $\mathsf{F}$, y una fórmula satisfacible, al menos un $\mathsf{V}$. El acertijo de Mirador, $A \wedge B \wedge C$, es satisfacible (tiene un $\mathsf{V}$, en la fila $a = \mathsf{V}$, $b = \mathsf{F}$, $c = \mathsf{V}$), pero no es una tautología. La **ley del tercero excluido** (*law of excluded middle*) $p \vee \neg p$ es una tautología, y $p \wedge \neg p$ es una contradicción.

Las tres clases se relacionan a través de la negación, y esa relación es la que usan todos los solucionadores: **$\varphi$ es una tautología si y solo si $\neg\varphi$ es una contradicción**. Basta mirar la tabla: $\neg\varphi$ invierte cada fila. Así, un programa que sabe decidir si algo es satisfacible también sabe decidir si algo es válido: niega la fórmula y pregunta si la negación tiene algún modelo.

*Diagrama: **Las tres clases de fórmulas.** El rectángulo es el conjunto de todas las fórmulas. A la izquierda, el gran óvalo de las satisfacibles, que contiene al óvalo verde de las tautologías ($p \vee \neg p$, $p \to p$, la ley de Peirce). Fuera del óvalo, en gris, las contradicciones ($p \wedge \neg p$, $\bot$). Entre las dos regiones, las fórmulas «contingentes», que son verdaderas en algunas filas y falsas en otras: el acertijo de Mirador y $p \to q$ están ahí. La flecha ámbar es la negación: lleva cada tautología a una contradicción y cada contradicción a una tautología, y deja a las contingentes en su misma franja.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#02-diagrama-1))

> **Laboratorio interactivo: La tabla de verdad en vivo: escribe una fórmula y mira la tabla, si es tautología y sus formas normales**
>
> Escribe una fórmula (hasta seis variables) o elige un ejemplo. El laboratorio arma la tabla con una columna por cada subfórmula, pone primero la columna de la fórmula entera, marca en verde las filas donde es verdadera y la clasifica: tautología, contradicción o satisfacible. Abajo da sus formas normales canónicas, la disyuntiva y la conjuntiva, sacadas de la tabla. Prueba la ley de Peirce, $((p \to q) \to p) \to p$, y luego cámbiale una flecha.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#02-lab-1

## Consecuencia lógica y equivalencia

Razonar es sacar conclusiones de premisas. La semántica da una definición precisa de cuándo una conclusión **se sigue** de las premisas: cuando no hay ninguna manera de hacer verdaderas las premisas y falsa la conclusión.

**Definición 2.2** (consecuencia lógica). Sea $\Gamma$ un conjunto de fórmulas y $\varphi$ una fórmula. $\varphi$ es **consecuencia lógica** (*logical consequence*) de $\Gamma$, y se escribe $\Gamma \models \varphi$, si toda valuación que satisface todas las fórmulas de $\Gamma$ satisface también $\varphi$.

El símbolo $\models$ se usa en dos sentidos que no se confunden: $v \models \varphi$ (una valuación satisface una fórmula) y $\Gamma \models \varphi$ (una fórmula se sigue de un conjunto). Con $\Gamma$ vacío, $\models \varphi$ dice que $\varphi$ es una tautología. Por ejemplo, $\{p, p \to q\} \models q$: en la única fila donde $p$ y $p \to q$ son verdaderas, $q$ también lo es. Es el ***modus ponens***. En cambio, $\{q, p \to q\} \not\models p$: con $p = \mathsf{F}$ y $q = \mathsf{V}$ las premisas son verdaderas y la conclusión falsa. Esa fila es un **contraejemplo** (*counterexample*), y su existencia es el error lógico llamado **afirmación del consecuente**.

Dos teoremas conectan la consecuencia con las ideas de la sección anterior. El primero es la base de la refutación: para mostrar que algo se sigue, se muestra que su negación junto con las premisas es imposible.

**Teorema 2.3** (consecuencia y satisfacibilidad). $\Gamma \models \varphi$ si y solo si el conjunto $\Gamma \cup \{\neg\varphi\}$ es insatisfacible.

**Demostración · [Teorema 2.3](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-refutacion).** ($\Rightarrow$) Si alguna valuación $v$ satisficiera $\Gamma \cup \{\neg\varphi\}$, satisfaría $\Gamma$ y, como $\Gamma \models \varphi$, también $\varphi$; pero satisface $\neg\varphi$, así que $\bar v(\varphi) = 0$. Contradicción. ($\Leftarrow$) Sea $v$ una valuación que satisface $\Gamma$. Si $\bar v(\varphi) = 0$, entonces $\bar v(\neg\varphi) = 1$ y $v$ satisfaría $\Gamma \cup \{\neg\varphi\}$, que es insatisfacible. Luego $\bar v(\varphi) = 1$. $\blacksquare$

∎

**Teorema 2.4** (deducción semántica). $\Gamma \cup \{\varphi\} \models \psi$ si y solo si $\Gamma \models \varphi \to \psi$.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-deduccion-semantica).** ($\Rightarrow$) Sea $v$ una valuación que satisface $\Gamma$. Si $\bar v(\varphi) = 0$, entonces $\bar v(\varphi \to \psi) = 1$. Si $\bar v(\varphi) = 1$, $v$ satisface $\Gamma \cup \{\varphi\}$, así que $\bar v(\psi) = 1$ y otra vez $\bar v(\varphi \to \psi) = 1$. ($\Leftarrow$) Sea $v$ una valuación que satisface $\Gamma \cup \{\varphi\}$. Por hipótesis, $\bar v(\varphi \to \psi) = 1$, y como $\bar v(\varphi) = 1$, la tabla de la implicación obliga a $\bar v(\psi) = 1$. $\blacksquare$

∎

Con premisas finitas $\Gamma = \{\gamma_1, \dots, \gamma_k\}$, aplicar el teorema $k$ veces da: $\Gamma \models \varphi$ si y solo si $\gamma_1 \to (\gamma_2 \to \cdots \to (\gamma_k \to \varphi))$ es una tautología, o, de forma equivalente, si $\gamma_1 \wedge \dots \wedge \gamma_k \to \varphi$ lo es. Toda pregunta de consecuencia con premisas finitas se reduce a una pregunta de validez, y por el teorema anterior, a una de satisfacibilidad.

En el acertijo, $\{A, B, C\} \models a \wedge \neg b \wedge c$: la única valuación que satisface los tres dichos satisface la conclusión. Equivalentemente, $\{A, B, C, \neg(a \wedge \neg b \wedge c)\}$ es insatisfacible. Esa es exactamente la pregunta que el capítulo 9 le hace a un solucionador SAT para saber si la solución es **única**: agrega la negación de la solución encontrada y pide otro modelo.

**Definición 2.5** (equivalencia lógica). Dos fórmulas $\varphi$ y $\psi$ son **lógicamente equivalentes** (*logically equivalent*), y se escribe $\varphi \equiv \psi$, si $\bar v(\varphi) = \bar v(\psi)$ para toda valuación $v$; es decir, si $\varphi \leftrightarrow \psi$ es una tautología, o si $\varphi \models \psi$ y $\psi \models \varphi$.

Fíjate en la diferencia de niveles: $\leftrightarrow$ es un símbolo **del** lenguaje, que forma fórmulas; $\equiv$ es una relación **entre** fórmulas, que usamos al hablar del lenguaje. La equivalencia permite reemplazar una parte de una fórmula por otra equivalente sin cambiar nada, como se reemplaza $2 + 2$ por $4$ dentro de una expresión.

**Teorema 2.6** (reemplazo de equivalentes). Si $\varphi \equiv \varphi'$ y $\chi'$ se obtiene de $\chi$ reemplazando una aparición de la subfórmula $\varphi$ por $\varphi'$, entonces $\chi \equiv \chi'$.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-reemplazo).** Por inducción estructural sobre $\chi$. Si la aparición reemplazada es $\chi$ entera, $\chi = \varphi$ y $\chi' = \varphi'$, y no hay nada que demostrar. Si no, $\chi$ no es atómica (una fórmula atómica no tiene subfórmulas propias) y la aparición está dentro de un hijo. Si $\chi = \neg\alpha$, entonces $\chi' = \neg\alpha'$ con $\alpha'$ obtenida de $\alpha$ por el reemplazo; por la hipótesis inductiva $\alpha \equiv \alpha'$, así que para toda $v$, $\bar v(\chi) = 1 - \bar v(\alpha) = 1 - \bar v(\alpha') = \bar v(\chi')$. Si $\chi = (\alpha \circ \beta)$ y el reemplazo ocurre en $\alpha$ (el caso de $\beta$ es igual), entonces $\chi' = (\alpha' \circ \beta)$ con $\alpha \equiv \alpha'$, y $\bar v(\chi)$ y $\bar v(\chi')$ se calculan con la misma tabla de $\circ$ a partir de los mismos valores. $\blacksquare$

∎

## Las leyes de De Morgan, la distributiva y la doble negación

Las equivalencias que más se usan tienen nombre propio. Todas se demuestran con una tabla de verdad de a lo sumo ocho filas, y con el teorema de reemplazo se aplican dentro de cualquier fórmula, como las identidades del álgebra.

| Ley | Equivalencia |
|---|---|
| Doble negación | $\neg\neg\varphi \equiv \varphi$ |
| De Morgan | $\neg(\varphi \wedge \psi) \equiv \neg\varphi \vee \neg\psi$, $\quad\neg(\varphi \vee \psi) \equiv \neg\varphi \wedge \neg\psi$ |
| Distributivas | $\varphi \wedge (\psi \vee \chi) \equiv (\varphi \wedge \psi) \vee (\varphi \wedge \chi)$, $\quad\varphi \vee (\psi \wedge \chi) \equiv (\varphi \vee \psi) \wedge (\varphi \vee \chi)$ |
| Conmutativas y asociativas | de $\wedge$, de $\vee$ y de $\leftrightarrow$ |
| Idempotencia y absorción | $\varphi \wedge \varphi \equiv \varphi$, $\quad\varphi \vee (\varphi \wedge \psi) \equiv \varphi$ |
| Implicación | $\varphi \to \psi \equiv \neg\varphi \vee \psi$ |
| Contrarrecíproca | $\varphi \to \psi \equiv \neg\psi \to \neg\varphi$ |
| Bicondicional | $\varphi \leftrightarrow \psi \equiv (\varphi \to \psi) \wedge (\psi \to \varphi) \equiv (\neg\varphi \vee \psi) \wedge (\varphi \vee \neg\psi)$ |
| Exportación | $\varphi \wedge \psi \to \chi \equiv \varphi \to (\psi \to \chi)$ |

Las **leyes de De Morgan** (*De Morgan's laws*), que Augustus De Morgan formuló en el siglo XIX, son las que mueven una negación hacia adentro: la negación de una conjunción es la disyunción de las negaciones, y al revés. «No es cierto que Alma y Benito sean caballeros» equivale a «Alma es bribona o Benito es bribón». La versión con más términos, $\neg(\varphi_1 \wedge \dots \wedge \varphi_n) \equiv \neg\varphi_1 \vee \dots \vee \neg\varphi_n$, se demuestra por inducción sobre $n$, y dice algo del acertijo: la frase de Alma, «al menos uno es bribón», $\neg a \vee \neg b \vee \neg c$, es la negación de «los tres son caballeros», $a \wedge b \wedge c$.

*Diagrama: **Las leyes de De Morgan, en conjuntos y en circuitos.** Arriba, dos diagramas de Venn: los círculos son las valuaciones donde $p$ y $q$ son verdaderas. A la izquierda, sombreado todo lo que queda fuera de la intersección, $\neg(p \wedge q)$; a la derecha, la unión de lo que queda fuera de cada círculo, $\neg p \vee \neg q$: la misma región. Abajo, los dos circuitos equivalentes: una compuerta AND seguida de un inversor, y dos inversores que entran a una compuerta OR. Son el mismo circuito para la lámpara, y un diseñador elige el que use menos transistores.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#02-diagrama-2))

Hay una simetría detrás de esta tabla. Si en una equivalencia que solo usa $\neg$, $\wedge$ y $\vee$ se cambian todos los $\wedge$ por $\vee$ y viceversa (y $\bot$ por $\neg\bot$), se obtiene otra equivalencia verdadera: es el **principio de dualidad** (*duality*). Por eso las leyes vienen en pares: las dos de De Morgan, las dos distributivas, las dos de absorción.

### Práctica (en el navegador): Comprueba equivalencias con un generador de tablas de verdad

Abre el [generador de tablas de verdad del curso CS103 de Stanford](https://web.stanford.edu/class/cs103/tools/truth-table-tool/), una herramienta pública y gratuita que corre en el navegador y no pide registro. Acepta `~` para la negación, `/\` para la conjunción, `\/` para la disyunción, `->` para la implicación y `<->` para el bicondicional (también los símbolos ¬, ∧, ∨, → y ↔).

1. Escribe `~(p /\ q) <-> (~p \/ ~q)` y genera la tabla.
2. Escribe `~(p /\ q) <-> (~p /\ ~q)`, el error más común al aplicar De Morgan, y genera la tabla.
3. Escribe `(p -> q) <-> (~q -> ~p)` y luego `(p -> q) <-> (q -> p)`.

**Qué observar:** la columna principal de la primera y de la tercera fórmula tiene solo T (verdadero): son tautologías, así que los dos lados de cada bicondicional son equivalentes. En la segunda y en la cuarta aparecen F: las filas con F son contraejemplos, valuaciones donde los dos lados difieren. La implicación es equivalente a su contrarrecíproca, pero no a su recíproca.

## Completitud funcional: NAND basta para todo

Una fórmula con $n$ variables define una **función booleana** (*Boolean function*) $f : \{0,1\}^n \to \{0,1\}$: la que lleva cada fila de la tabla a su valor. ¿Toda función booleana se puede escribir con los conectivos que tenemos? La pregunta tiene sentido porque hay muchas: una función con $n$ entradas se elige dando un valor a cada una de las $2^n$ filas, así que hay $2^{2^n}$ funciones de $n$ variables. Con $n = 2$ son 16, y nuestros conectivos binarios son solo cuatro.

**Definición 2.7** (conjunto funcionalmente completo). Un conjunto de conectivos $K$ es **funcionalmente completo** (*functionally complete*) si para toda función booleana $f$ de $n \ge 1$ variables existe una fórmula con variables $p_1, \dots, p_n$, que solo usa conectivos de $K$, cuya tabla de verdad es $f$.

**Teorema 2.8** (¬, ∧ y ∨ bastan). El conjunto $\{\neg, \wedge, \vee\}$ es funcionalmente completo.

La idea de la demostración: se escribe una conjunción que describe cada fila donde la función vale 1, y se juntan esas filas con una disyunción.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-completitud-funcional).** Sea $f : \{0,1\}^n \to \{0,1\}$. Para cada fila $\mathbf{e} = (e_1, \dots, e_n) \in \{0,1\}^n$, sea $\ell_i^{\mathbf e} = p_i$ si $e_i = 1$ y $\ell_i^{\mathbf e} = \neg p_i$ si $e_i = 0$, y sea

$$
\mu_{\mathbf e} = \ell_1^{\mathbf e} \wedge \ell_2^{\mathbf e} \wedge \dots \wedge \ell_n^{\mathbf e}.
$$

Una valuación $v$ satisface $\mu_{\mathbf e}$ si y solo si $v(p_i) = e_i$ para todo $i$: la conjunción describe exactamente la fila $\mathbf e$. Si $f$ vale 0 en todas las filas, tomamos $\varphi = p_1 \wedge \neg p_1$. Si no, sea $\varphi$ la disyunción de los $\mu_{\mathbf e}$ con $f(\mathbf e) = 1$. Para una valuación $v$ con fila $\mathbf e_v = (v(p_1), \dots, v(p_n))$: $\bar v(\varphi) = 1$ si y solo si $v$ satisface algún disyunto $\mu_{\mathbf e}$, si y solo si $\mathbf e = \mathbf e_v$ para algún $\mathbf e$ con $f(\mathbf e) = 1$, si y solo si $f(\mathbf e_v) = 1$. Así que la tabla de $\varphi$ es $f$. $\blacksquare$

∎

De $\{\neg, \wedge, \vee\}$ se puede quitar uno: por De Morgan, $\varphi \vee \psi \equiv \neg(\neg\varphi \wedge \neg\psi)$, así que $\{\neg, \wedge\}$ también es completo, y por la misma razón $\{\neg, \vee\}$. Y se puede bajar a **un solo conectivo**. La **barra de Sheffer** o **NAND**, $\varphi \uparrow \psi$, es «no ambos»: su valor es $\bar v(\neg(\varphi \wedge \psi))$.

**Corolario 2.9** (NAND basta). El conjunto $\{\uparrow\}$ es funcionalmente completo.

**Demostración · [Corolario 2.9](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-nand).** Basta expresar $\neg$ y $\wedge$, porque $\{\neg, \wedge\}$ es completo y el reemplazo de equivalentes [Teorema 2.6](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-reemplazo) permite sustituirlos en cualquier fórmula. Comprobando las tablas: $\varphi \uparrow \varphi \equiv \neg(\varphi \wedge \varphi) \equiv \neg\varphi$; y $(\varphi \uparrow \psi) \uparrow (\varphi \uparrow \psi) \equiv \neg(\varphi \uparrow \psi) \equiv \neg\neg(\varphi \wedge \psi) \equiv \varphi \wedge \psi$. $\blacksquare$

∎

Henry M. Sheffer publicó este resultado en 1913; Charles S. Peirce lo había anotado hacia 1880 en un manuscrito que se publicó recién en 1933. El dual, **NOR** ($\varphi \downarrow \psi$, «ni uno ni otro»), también basta solo. No todo conjunto es completo, y demostrar que uno **no** lo es requiere encontrar una propiedad que todos sus fórmulas conservan.

**Proposición 2.10** (sin negación no alcanza). El conjunto $\{\wedge, \vee, \to, \leftrightarrow\}$ no es funcionalmente completo: ninguna fórmula que solo use esos conectivos (y variables) tiene la tabla de $\neg p$.

**Demostración · [Proposición 2.10](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-no-completo).** Sea $\mathbf 1$ la valuación que da 1 a todas las variables. Por inducción estructural, toda fórmula $\varphi$ construida con variables y $\wedge, \vee, \to, \leftrightarrow$ cumple $\bar{\mathbf 1}(\varphi) = 1$: es cierto para las variables, y las tablas de los cuatro conectivos dan 1 cuando sus dos argumentos valen 1. Como $\neg p$ vale 0 en $\mathbf 1$, ninguna de esas fórmulas tiene su tabla. $\blacksquare$

∎

*Diagrama: **Todo con NAND.** Tres circuitos hechos solo de compuertas NAND (el símbolo en forma de D con un círculo a la salida). Arriba, la negación: una NAND con sus dos entradas unidas a $p$. En el medio, la conjunción: una NAND seguida de otra que hace de inversor (2 compuertas). Abajo, la disyunción, por De Morgan: se niegan $p$ y $q$ con dos NAND y se juntan con una tercera, $(p \uparrow p) \uparrow (q \uparrow q)$ (3 compuertas). A la derecha de cada circuito, su tabla de verdad, igual a la del conectivo que imita.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#02-diagrama-3))

La completitud funcional de NAND no es una curiosidad: en la tecnología CMOS de los chips actuales, una compuerta NAND de dos entradas se construye con cuatro transistores y una AND necesita seis (una NAND más un inversor). Por eso las bibliotecas de celdas con que se diseñan los circuitos integrados están hechas, en buena parte, de NAND y NOR, y las herramientas de síntesis traducen cada fórmula a esas compuertas. La memoria *flash* de los discos de estado sólido se llama NAND por la forma en que conecta sus celdas, en serie, como los transistores de una compuerta NAND.

> **Laboratorio interactivo: Construye cualquier conectivo solo con NAND y compara las tablas**
>
> Elige el conectivo que quieres imitar (¬, ∧, ∨, →, ↔ o el o exclusivo) y escribe una expresión con las variables $p$ y $q$, paréntesis y solo la barra `|`, que aquí significa NAND (o el botón ↑). El laboratorio dibuja el circuito, cuenta las compuertas y pone lado a lado la tabla de tu expresión y la del conectivo, con las filas que difieren resaltadas. Si te atascas, pulsa «Ver una solución». ¿Puedes hacer el o exclusivo con cuatro compuertas?
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#02-lab-2

## Forma normal conjuntiva y forma normal disyuntiva

La demostración de completitud funcional produjo algo más que un teorema: una **forma** fija en la que se puede escribir cualquier fórmula. Las formas normales son el formato de entrada de casi todos los algoritmos del curso.

**Definición 2.11** (literales, cláusulas y formas normales). Un **literal** (*literal*) es una variable $p$ o su negación $\neg p$. Una **cláusula** (*clause*) es una disyunción de literales, $\ell_1 \vee \dots \vee \ell_k$; la cláusula sin literales ($k = 0$) es la **cláusula vacía**, que se escribe $\square$ y es falsa en toda valuación. Una fórmula está en:

1. **forma normal conjuntiva** (FNC; *conjunctive normal form*, CNF) si es una conjunción de cláusulas;
2. **forma normal disyuntiva** (FND; *disjunctive normal form*, DNF) si es una disyunción de conjunciones de literales.

Como $\vee$ y $\wedge$ son asociativas, conmutativas e idempotentes, una cláusula se puede ver como un **conjunto** de literales y una FNC como un conjunto de cláusulas: $\{\{a\}, \{\neg a, \neg b\}, \{a, b\}\}$ es $a \wedge (\neg a \vee \neg b) \wedge (a \vee b)$. Es la representación que usan los solucionadores SAT y el formato DIMACS del capítulo 9, donde cada cláusula es una línea de números enteros.

**Teorema 2.12** (existencia de las formas normales). Toda fórmula es equivalente a una fórmula en FND y a una fórmula en FNC.

**Demostración · [Teorema 2.12](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-fn).** **FND.** La fórmula construida en la demostración de [Teorema 2.8](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-completitud-funcional) para la función de $\varphi$ es una disyunción de conjunciones de literales con la misma tabla que $\varphi$. Se llama **FND canónica**: un disyunto por cada fila verdadera.

**FNC.** Aplicamos lo anterior a $\neg\varphi$: $\neg\varphi \equiv \mu_1 \vee \dots \vee \mu_m$, con cada $\mu_j$ una conjunción de literales. Negando los dos lados y aplicando De Morgan dos veces, $\varphi \equiv \neg\mu_1 \wedge \dots \wedge \neg\mu_m$, y cada $\neg\mu_j = \neg(\ell_1 \wedge \dots \wedge \ell_n) \equiv \bar\ell_1 \vee \dots \vee \bar\ell_n$, donde $\bar\ell$ es el literal opuesto (con $\neg\neg p$ reemplazado por $p$). Es la **FNC canónica**: una cláusula por cada fila falsa, que «prohíbe» esa fila. $\blacksquare$

∎

Las formas canónicas salen de la tabla, así que tienen hasta $2^n$ términos. En la práctica se obtiene una forma normal reescribiendo la fórmula con las leyes de la sección anterior, en tres pasos:

1. **Eliminar $\leftrightarrow$ y $\to$**: $\varphi \leftrightarrow \psi$ pasa a $(\neg\varphi \vee \psi) \wedge (\varphi \vee \neg\psi)$, y $\varphi \to \psi$ pasa a $\neg\varphi \vee \psi$.
2. **Llevar las negaciones a las variables** con De Morgan y la doble negación. El resultado, donde $\neg$ solo aparece delante de variables, está en **forma normal negativa** (FNN; *negation normal form*, NNF).
3. **Distribuir** $\vee$ sobre $\wedge$ hasta que no quede ningún $\wedge$ dentro de un $\vee$: $\varphi \vee (\psi \wedge \chi) \to (\varphi \vee \psi) \wedge (\varphi \vee \chi)$. Al final se pueden borrar las cláusulas que contienen un literal y su opuesto, porque son tautologías.

*Diagrama: **De una fórmula a su FNC, en tres pasos.** Cada caja es un paso del algoritmo, con el dicho de Alma como ejemplo debajo. ① Eliminar el bicondicional: $a \leftrightarrow (\neg a \vee \neg b \vee \neg c)$ pasa a $(\neg a \vee \neg a \vee \neg b \vee \neg c) \wedge (a \vee \neg(\neg a \vee \neg b \vee \neg c))$. ② Llevar la negación adentro con De Morgan: el segundo conjunto queda $a \vee (a \wedge b \wedge c)$. ③ Distribuir: $(a \vee a) \wedge (a \vee b) \wedge (a \vee c)$. Al final, simplificar las repeticiones: la FNC del dicho de Alma tiene 4 cláusulas, $\{\neg a, \neg b, \neg c\}$, $\{a\}$, $\{a, b\}$ y $\{a, c\}$, y las dos últimas sobran porque las absorbe $\{a\}$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#02-diagrama-4))

Hagamos el acertijo completo. El dicho de Alma da, como en la figura, $(\neg a \vee \neg b \vee \neg c) \wedge a$ después de la absorción. El de Benito, $b \leftrightarrow \neg a$, da $(\neg b \vee \neg a) \wedge (b \vee a)$, y el de Celia, $(\neg c \vee \neg b) \wedge (c \vee b)$. El acertijo de Mirador en FNC es el conjunto de seis cláusulas

$$
\{a\},\ \{\neg a, \neg b, \neg c\},\ \{\neg a, \neg b\},\ \{a, b\},\ \{\neg b, \neg c\},\ \{b, c\}.
$$

Hay una forma rápida de leer la solución. La cláusula $\{a\}$, de un solo literal, obliga $a = \mathsf{V}$. Entonces $\{\neg a, \neg b\}$ queda reducida a $\{\neg b\}$ y obliga $b = \mathsf{F}$; con eso, $\{b, c\}$ obliga $c = \mathsf{V}$, y las seis cláusulas quedan satisfechas. Ese mecanismo, la **propagación unitaria** (*unit propagation*), es el corazón del algoritmo DPLL del capítulo 9.

### Práctica (en la terminal): Tablas, modelos y formas normales del acertijo con SymPy

Vas a agregar SymPy al entorno de la carpeta `logica` y a pedirle la tabla, los modelos y las formas normales del acertijo de Mirador. Entra a la carpeta `logica` y activa el entorno, como en el capítulo 1 (`cd` y `activate`).

```
pip install sympy
```

1. Guarda este programa como `tablas.py`:

```
"""Tablas de verdad y formas normales del acertijo de Mirador con SymPy.

Uso: python tablas.py
"""
from sympy import symbols
from sympy.logic.boolalg import Equivalent, Implies, Or, And, Not, truth_table, to_cnf, to_dnf
from sympy.logic.inference import satisfiable

a, b, c = symbols("a b c")
A = Equivalent(a, Or(Not(a), Not(b), Not(c)))  # Alma
B = Equivalent(b, Not(a))                       # Benito
C = Equivalent(c, Not(b))                       # Celia
acertijo = And(A, B, C)

print("Tabla de A ∧ B ∧ C:")
for fila, valor in truth_table(acertijo, [a, b, c]):
    print("  ", fila, "->", valor)

print("Modelos:", list(satisfiable(acertijo, all_models=True)))
print("FNC de A:", to_cnf(A, simplify=False))
print("FNC del acertijo, simplificada:", to_cnf(acertijo, simplify=True))
print("FND del acertijo, simplificada:", to_dnf(acertijo, simplify=True))

# Tautología: su negación no tiene modelos. Contradicción: ella misma no los tiene.
p, q = symbols("p q")
for nombre, f in [("p ∨ ¬p", Or(p, Not(p))),
                  ("((p → q) → p) → p", Implies(Implies(Implies(p, q), p), p)),
                  ("p ∧ ¬p", And(p, Not(p))),
                  ("p → q", Implies(p, q))]:
    if not satisfiable(Not(f)):
        tipo = "tautología"
    elif not satisfiable(f):
        tipo = "contradicción"
    else:
        tipo = "satisfacible, pero no tautología"
    print(f"{nombre:20} {tipo}")
```

2. Córrelo:

```
# Windows
python tablas.py

# macOS y Linux
python3 tablas.py
```

**Qué observar:** la tabla tiene una sola fila verdadera, `[1, 0, 1]`, y `satisfiable` con `all_models=True` devuelve un único modelo, `{a: True, c: True, b: False}` (el orden de las claves puede variar). La FNC del dicho de Alma sale como `a & (a | b) & (a | c) & (~a | ~b | ~c)`: las cuatro cláusulas de la figura, sin la absorción. Con `simplify=True`, SymPy reduce el acertijo entero a `a & c & ~b`, que es a la vez una FNC y una FND. La clasificación de las cuatro fórmulas usa el teorema de la sección 2: una fórmula es tautología si su negación no es satisfacible.

## La transformación de Tseitin: FNC sin explosión

La distribución tiene un problema serio: puede hacer crecer la fórmula de manera exponencial. Considera

$$
\varphi_n = (x_1 \wedge y_1) \vee (x_2 \wedge y_2) \vee \dots \vee (x_n \wedge y_n),
$$

una fórmula de tamaño lineal en $n$. Distribuyendo, cada cláusula de la FNC elige uno de $x_i$, $y_i$ de cada paréntesis: salen $2^n$ cláusulas de $n$ literales. Con $n = 30$, más de mil millones. Y no es culpa del método: ninguna FNC equivalente es más chica.

**Proposición 2.13** (la FNC de φₙ necesita 2ⁿ cláusulas). Toda FNC equivalente a $\varphi_n$ tiene al menos $2^n$ cláusulas.

**Demostración · [Proposición 2.13](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-explosion).** Sea $\psi$ una FNC equivalente a $\varphi_n$. Cada cláusula $C$ de $\psi$ cumple $\varphi_n \models C$, porque $\varphi_n \equiv \psi$ y $\psi$ es la conjunción de sus cláusulas. Para cada elección $s = (s_1, \dots, s_n)$ con $s_i \in \{x_i, y_i\}$, sea $\tau_s$ la valuación que hace falsa a $s_i$ y verdadera a la otra variable del par $i$, para cada $i$. Cada par $x_i \wedge y_i$ tiene una variable falsa, así que $\tau_s$ hace falsa a $\varphi_n$ y, por lo tanto, a alguna cláusula $C_s$ de $\psi$.

Afirmamos que si $s \ne s'$, entonces $C_s \ne C_{s'}$. Supongamos que $C_s = C_{s'} = C$ y que $s_i \ne s'_i$, digamos $s_i = x_i$ y $s'_i = y_i$. Una cláusula es falsa en una valuación solo si todos sus literales lo son. $\tau_s$ hace $x_i$ falsa e $y_i$ verdadera; $\tau_{s'}$, al revés. Si $C$ contuviera $x_i$, $\neg x_i$, $y_i$ o $\neg y_i$, ese literal sería verdadero en $\tau_s$ o en $\tau_{s'}$, y $C$ no sería falsa en las dos. Así que $C$ no menciona $x_i$ ni $y_i$. Sea $\tau$ la valuación igual a $\tau_s$ salvo que hace verdaderas a $x_i$ y a $y_i$. Entonces $\tau$ satisface el par $i$, y con él $\varphi_n$; pero coincide con $\tau_s$ en las variables de $C$, así que $C$ es falsa en $\tau$ (lema de coincidencia). Eso contradice $\varphi_n \models C$. Hay $2^n$ elecciones $s$ y cada una tiene su propia cláusula: $\psi$ tiene al menos $2^n$ cláusulas. $\blacksquare$

∎

La salida la encontró Grigori Tseitin, en un trabajo presentado en 1966 en Leningrado y publicado en 1968: no exigir una FNC **equivalente**, sino una **equisatisfacible** (*equisatisfiable*), que tenga modelo si y solo si la original lo tiene. Para un solucionador eso basta, porque solo pregunta si hay modelo.

La **transformación de Tseitin** (*Tseitin transformation*) le da un nombre a cada subfórmula. Por cada subfórmula no atómica $\psi$ se introduce una variable nueva $t_\psi$ y se escriben las cláusulas que dicen $t_\psi \leftrightarrow (\text{conectivo aplicado a los hijos})$, donde un hijo atómico se usa tal cual y uno no atómico, por su variable. Las cláusulas de cada conectivo son fijas:

| Subfórmula | Cláusulas de $t \leftrightarrow \dots$ |
|---|---|
| $\neg h$ | $\{\neg t, \neg h\}$, $\{t, h\}$ |
| $h_1 \wedge h_2$ | $\{\neg t, h_1\}$, $\{\neg t, h_2\}$, $\{t, \neg h_1, \neg h_2\}$ |
| $h_1 \vee h_2$ | $\{t, \neg h_1\}$, $\{t, \neg h_2\}$, $\{\neg t, h_1, h_2\}$ |
| $h_1 \to h_2$ | $\{\neg t, \neg h_1, h_2\}$, $\{t, h_1\}$, $\{t, \neg h_2\}$ |
| $h_1 \leftrightarrow h_2$ | $\{\neg t, \neg h_1, h_2\}$, $\{\neg t, h_1, \neg h_2\}$, $\{t, h_1, h_2\}$, $\{t, \neg h_1, \neg h_2\}$ |

Al final se agrega la cláusula unitaria $\{t_\varphi\}$, que exige que la fórmula entera sea verdadera. Llamamos $T(\varphi)$ al conjunto de todas esas cláusulas.

*Diagrama: **Tseitin sobre $\varphi_2 = (x_1 \wedge y_1) \vee (x_2 \wedge y_2)$.** A la izquierda, la fórmula como circuito: dos compuertas AND y una OR. Cada compuerta recibe un nombre nuevo: $t_1$ y $t_2$ para las AND, $t_3$ para la OR, en morado. A la derecha, las cláusulas de cada compuerta, en tres grupos de tres, más la cláusula unitaria $\{t_3\}$ que exige que la salida sea verdadera: 10 cláusulas y 7 variables. Abajo, la cuenta general: $\varphi_n$ da $4n + 2$ cláusulas con Tseitin (si el $\vee$ de $n$ entradas se trata como una sola compuerta) frente a $2^n$ con la distribución.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#02-diagrama-5))

**Teorema 2.14** (Tseitin). Sea $\varphi$ una fórmula sin $\bot$ con $m$ conectivos (si tiene $\bot$, se reemplaza antes por $p \wedge \neg p$). Entonces $T(\varphi)$ es una FNC con a lo sumo $4m + 1$ cláusulas de a lo sumo tres literales, y:

1. toda valuación que satisface $\varphi$ se extiende a una valuación que satisface $T(\varphi)$;
2. toda valuación que satisface $T(\varphi)$ satisface $\varphi$.

En particular, $\varphi$ es satisfacible si y solo si $T(\varphi)$ lo es.

**Demostración · [Teorema 2.14](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#c2-tseitin).** **Tamaño.** Cada conectivo aporta a lo sumo 4 cláusulas de a lo sumo 3 literales (la tabla), y se agrega una cláusula unitaria.

Para una subfórmula $\psi$ escribimos $\hat\psi$ para el literal que la representa en las cláusulas: la propia variable si $\psi$ es atómica, $t_\psi$ si no. Las cláusulas de la tabla para $\psi = \alpha \circ \beta$ son, por construcción, la FNC canónica de $t_\psi \leftrightarrow (\hat\alpha \circ \hat\beta)$; así que una valuación las satisface si y solo si da a $t_\psi$ el valor de $\hat\alpha \circ \hat\beta$. Lo mismo para $\neg$.

**(1)** Sea $v \models \varphi$. Extendemos $v$ a las variables nuevas con $v(t_\psi) = \bar v(\psi)$. Para $\psi = \alpha \circ \beta$, por la inducción obvia $\bar v(\hat\alpha) = \bar v(\alpha)$ y $\bar v(\hat\beta) = \bar v(\beta)$, así que $v(t_\psi) = \bar v(\alpha \circ \beta) = \bar v(\hat\alpha \circ \hat\beta)$, y las cláusulas de $\psi$ se cumplen. La cláusula $\{t_\varphi\}$ se cumple porque $v(t_\varphi) = \bar v(\varphi) = 1$.

**(2)** Sea $w \models T(\varphi)$. Demostramos por inducción estructural sobre las subfórmulas $\psi$ de $\varphi$ que $\bar w(\hat\psi) = \bar w(\psi)$. Para las atómicas es trivial. Para $\psi = \alpha \circ \beta$, las cláusulas de $\psi$ dan $w(t_\psi) = \bar w(\hat\alpha \circ \hat\beta)$, y por la hipótesis inductiva esto es $\bar w(\alpha \circ \beta) = \bar w(\psi)$. Igual para $\neg$. Con $\psi = \varphi$ y la cláusula $\{t_\varphi\}$, $\bar w(\varphi) = w(t_\varphi) = 1$. $\blacksquare$

∎

El precio es agregar variables: una por conectivo. Para un solucionador moderno eso no es problema, y la propagación unitaria recorre esas variables casi gratis. David Plaisted y Steven Greenbaum observaron en 1986 que basta escribir una de las dos direcciones del bicondicional de cada compuerta, según la **polaridad** con que aparece la subfórmula, y así sale casi la mitad de las cláusulas. Todos los codificadores que traducen circuitos, programas o restricciones a SAT usan alguna variante de estas dos ideas; Z3, por ejemplo, tiene una táctica llamada `tseitin-cnf`.

> **Laboratorio interactivo: Tseitin frente a la distribución: mira crecer el número de cláusulas con cada método**
>
> Elige una familia de fórmulas y mueve $n$ de 1 a 12. El laboratorio convierte cada fórmula a FNC con los dos métodos (la distribución, quitando repetidas y tautologías, y Tseitin) y dibuja el número de cláusulas en escala logarítmica. La lectura da las cláusulas, las variables y el tamaño total de cada FNC, y para $n \le 2$ lista las cláusulas. Compara la familia $\varphi_n$ con la cadena de bicondicionales $x_1 \leftrightarrow x_2 \leftrightarrow \dots \leftrightarrow x_n$, y mira qué pasa con una fórmula que ya está en FNC.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#02-lab-3

### Práctica (en la terminal): Programa Tseitin y compáralo con la distribución de SymPy

Vas a programar la transformación de Tseitin sobre los árboles de SymPy y a contar cláusulas frente a `to_cnf`, que distribuye. Entra a la carpeta `logica` y activa el entorno.

1. Guarda este programa como `tseitin.py`:

```
"""Tseitin frente a la distribución: cuántas cláusulas produce cada método.

Uso: python tseitin.py
"""
import time
from sympy import symbols, And, Or, Not
from sympy.logic.boolalg import to_cnf
from sympy.logic.inference import satisfiable

def familia(n):
    """(x1 ∧ y1) ∨ (x2 ∧ y2) ∨ ... ∨ (xn ∧ yn)"""
    xs, ys = symbols(f"x1:{n + 1}"), symbols(f"y1:{n + 1}")
    return Or(*[And(x, y) for x, y in zip(xs, ys)])

def tseitin(f):
    """Devuelve (cláusulas, variable de la raíz). Una variable nueva por cada ∧, ∨ o ¬."""
    clausulas, contador = [], [0]

    def nueva():
        contador[0] += 1
        return symbols(f"t{contador[0]}")

    def recorrer(g):
        if g.is_Symbol:
            return g
        hijos = [recorrer(h) for h in g.args]
        t = nueva()
        if isinstance(g, Not):        # t ↔ ¬h
            h = hijos[0]
            clausulas.extend([Or(Not(t), Not(h)), Or(t, h)])
        elif isinstance(g, And):      # t ↔ h1 ∧ ... ∧ hk
            clausulas.extend([Or(Not(t), h) for h in hijos])
            clausulas.append(Or(t, *[Not(h) for h in hijos]))
        elif isinstance(g, Or):       # t ↔ h1 ∨ ... ∨ hk
            clausulas.extend([Or(t, Not(h)) for h in hijos])
            clausulas.append(Or(Not(t), *hijos))
        return t

    raiz = recorrer(f)
    clausulas.append(raiz)            # la fórmula debe ser verdadera
    return clausulas, raiz

print(" n | distribución | Tseitin | variables Tseitin | ms distribución")
for n in range(1, 11):
    f = familia(n)
    t0 = time.perf_counter()
    fnc = to_cnf(f, simplify=False)
    ms = (time.perf_counter() - t0) * 1000
    dist = len(fnc.args) if isinstance(fnc, And) else 1
    cl, _ = tseitin(f)
    nvars = 2 * n + len({s for c in cl for s in c.free_symbols if s.name.startswith("t")})
    print(f"{n:>2} | {dist:>12} | {len(cl):>7} | {nvars:>17} | {ms:>10.1f}")

# Equisatisfacibles: la FNC de Tseitin tiene modelo si y solo si la fórmula lo tiene
f = familia(3)
cl, _ = tseitin(f)
print("¿f satisfacible?", bool(satisfiable(f)), " ¿Tseitin satisfacible?", bool(satisfiable(And(*cl))))
g = And(f, Not(f))
cl, _ = tseitin(g)
print("¿f ∧ ¬f satisfacible?", bool(satisfiable(g)), " ¿Tseitin satisfacible?", bool(satisfiable(And(*cl))))
```

2. Córrelo (tarda unos segundos):

```
# Windows
python tseitin.py

# macOS y Linux
python3 tseitin.py
```

**Qué observar:** la columna de la distribución se duplica en cada fila, $2^n$, hasta 1024 cláusulas con $n = 10$, y el tiempo de `to_cnf` crece al mismo ritmo. La de Tseitin crece de a 4, $4n + 2$, porque SymPy trata el $\vee$ de $n$ términos como una sola compuerta; el precio son las variables nuevas, $3n + 1$ en total. Las dos últimas líneas comprueban la equisatisfacibilidad: Tseitin dice «satisfacible» para $\varphi_3$ e «insatisfacible» para $\varphi_3 \wedge \neg\varphi_3$, igual que la fórmula original. Las dos FNC no son equivalentes (una tiene variables que la otra no), pero para un solucionador dan la misma respuesta.

## El límite: 2ⁿ filas

Las tablas de verdad son un **procedimiento de decisión** (*decision procedure*) para la lógica proposicional: un algoritmo que siempre termina y responde correctamente si una fórmula es satisfacible, válida o consecuencia de otras. Pero el número de filas se duplica con cada variable.

*Diagrama: **Lo que cuesta una tabla de verdad.** Barras en escala logarítmica con el número de filas, $2^n$, para $n$ = 3, 10, 20, 30, 40, 64 y 100 variables, y a la derecha el tiempo de recorrerlas a mil millones de filas por segundo. El acertijo de Mirador (3 variables, 8 filas) es instantáneo; con 30 variables tarda un segundo; con 40, unos 18 minutos; con 64, unos 585 años; con 100, unas 3.000 veces la edad del universo. Como la escala es logarítmica, el largo de cada barra es proporcional a $n$. Las barras verdes se recorren en un segundo o menos; la ámbar, en minutos; las rosadas, nunca. La franja verde de abajo recuerda el tamaño de las fórmulas que los solucionadores SAT resuelven a diario en la industria, con cientos de miles de variables: ninguna tabla llega ahí.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html#02-diagrama-6))

¿Hay un método fundamentalmente mejor? Nadie lo sabe. En 1971, Stephen Cook demostró que el problema de decidir si una fórmula proposicional es satisfacible, **SAT**, es **NP-completo** (*NP-complete*): cualquier problema cuya solución se pueda comprobar rápido se puede traducir a SAT en tiempo polinomial. Leonid Levin llegó al mismo resultado en la Unión Soviética, publicado en 1973. Si SAT tuviera un algoritmo polinomial, lo tendrían también miles de problemas de horarios, rutas, criptografía y diseño. Decidir si una fórmula es una tautología es el problema complementario, coNP-completo. La pregunta de si P es igual a NP sigue abierta, y es uno de los siete problemas del milenio del Instituto Clay. Las definiciones de P, NP y la demostración del teorema de Cook-Levin están en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

La buena noticia es que el peor caso es raro en la práctica. Los solucionadores SAT del capítulo 9 no recorren filas: deciden un valor, propagan sus consecuencias con las cláusulas unitarias y, cuando chocan con una contradicción, aprenden una cláusula nueva para no repetir el error. Con eso resuelven fórmulas industriales de cientos de miles de variables, casi siempre en FNC obtenida con Tseitin. Y el capítulo 3 explora el otro camino: no calcular la tabla, sino **demostrar**.

> **Un caso real.** La computadora de guía de las misiones Apolo (*Apollo Guidance Computer*), diseñada en el Laboratorio de Instrumentación del MIT en los años sesenta, fue una de las primeras computadoras hechas con circuitos integrados. En su versión final (*Block II*), la usada en los vuelos tripulados, la lógica se construyó con un único tipo de compuerta: tenía unos 2.800 circuitos integrados, casi todos con dos compuertas NOR de tres entradas (el resto eran amplificadores y expansores). Usar una sola compuerta simplificaba la fabricación y las pruebas de calidad, algo crucial cuando los circuitos integrados eran nuevos y caros. Funcionaba porque NOR, como NAND, es funcionalmente completa: la sumadora, los registros y la unidad de control eran, en el fondo, fórmulas proposicionales reescritas solo con NOR.

> **En la práctica.** **Formas normales en las herramientas.** Las bibliotecas de lógica convierten a FNC antes de resolver: SymPy lo hace con `to_cnf`; los solucionadores SAT como MiniSat, Glucose, CaDiCaL o Kissat reciben directamente cláusulas en el formato DIMACS, y las herramientas que les preparan la entrada (los compiladores de restricciones, los verificadores de circuitos, Z3) usan la transformación de Tseitin o la de Plaisted y Greenbaum. En el diseño de chips, la síntesis lógica minimiza fórmulas en FND con algoritmos como Espresso, desarrollado en IBM y en la Universidad de California en Berkeley a principios de los años ochenta, y luego las traduce a compuertas NAND y NOR de la biblioteca de celdas del fabricante.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Decide con una tabla si $(p \to q) \wedge (q \to r) \models p \to r$ y si $(p \to q) \models (q \to p)$. Para la que falle, da el contraejemplo.

**Pista.** Busca una fila donde las premisas sean verdaderas y la conclusión falsa.

**Solución.** La primera vale (la transitividad): si $p \to r$ es falsa, $p = 1$ y $r = 0$, y entonces una de las premisas falla según el valor de $q$. La segunda falla en $p = 0$, $q = 1$.

**Ejercicio 2.2** ★☆☆. Escribe la FND canónica y la FNC canónica del o exclusivo $p \oplus q$, que vale 1 cuando exactamente una de las dos es verdadera.

**Pista.** Tiene dos filas verdaderas y dos falsas.

**Solución.** FND: $(p \wedge \neg q) \vee (\neg p \wedge q)$. FNC: $(p \vee q) \wedge (\neg p \vee \neg q)$.

**Ejercicio 2.3** ★★☆. Demuestra que $\{\to, \bot\}$ es funcionalmente completo y que $\{\to\}$ solo no lo es.

**Pista.** $\neg\varphi \equiv \varphi \to \bot$ y $\varphi \vee \psi \equiv \neg\varphi \to \psi$. Para la segunda parte, usa la valuación que da 1 a todas las variables.

**Solución.** Con $\neg$ y $\vee$ expresados (y $\{\neg, \vee\}$ completo), $\{\to, \bot\}$ es completo. Toda fórmula hecha solo con variables y $\to$ vale 1 en la valuación $\mathbf 1$ (inducción), así que no puede expresar $\neg p$.

**Ejercicio 2.4** ★★☆. Escribe las cláusulas de Tseitin del dicho de Benito, $b \leftrightarrow \neg a$, con una variable $t_1$ para $\neg a$ y otra $t_2$ para el bicondicional. ¿Cuántas cláusulas y variables tiene? ¿Cuántas tiene la FNC por distribución?

**Pista.** Usa las filas de $\neg$ y de $\leftrightarrow$ de la tabla, y no olvides la cláusula $\{t_2\}$.

**Solución.** $\{\neg t_1, \neg a\}$, $\{t_1, a\}$, $\{\neg t_2, \neg b, t_1\}$, $\{\neg t_2, b, \neg t_1\}$, $\{t_2, b, t_1\}$, $\{t_2, \neg b, \neg t_1\}$, $\{t_2\}$: 7 cláusulas y 4 variables. La distribución da 2 cláusulas, $\{\neg b, \neg a\}$ y $\{b, a\}$: para fórmulas pequeñas, Tseitin no conviene.

**Ejercicio 2.5** ★★★. Demuestra que toda FND equivalente a $\psi_n = (x_1 \vee y_1) \wedge \dots \wedge (x_n \vee y_n)$ tiene al menos $2^n$ términos.

**Pista.** Es el dual de la proposición de la explosión: $\neg\psi_n$ es, por De Morgan, una fórmula del tipo de $\varphi_n$ con literales negativos.

**Solución.** Si $\psi_n \equiv \mu_1 \vee \dots \vee \mu_m$, entonces $\neg\psi_n \equiv \neg\mu_1 \wedge \dots \wedge \neg\mu_m$, una FNC con $m$ cláusulas. Pero $\neg\psi_n \equiv (\neg x_1 \wedge \neg y_1) \vee \dots \vee (\neg x_n \wedge \neg y_n)$, y la demostración de la proposición (cambiando los papeles de verdadero y falso) muestra que toda FNC equivalente necesita $2^n$ cláusulas. Luego $m \ge 2^n$.

## La idea clave

La tabla de verdad calcula una fórmula en todas sus valuaciones y la clasifica: tautología, contradicción o satisfacible. La consecuencia lógica, la validez y la equivalencia se reducen unas a otras y, por el teorema de refutación, a la satisfacibilidad: $\Gamma \models \varphi$ si y solo si $\Gamma \cup \{\neg\varphi\}$ no tiene modelo. Toda función booleana se escribe con $\neg$, $\wedge$ y $\vee$, y hasta con un solo conectivo, NAND. Toda fórmula tiene una FND y una FNC, pero la distribución puede necesitar $2^n$ cláusulas, y no por torpeza del método. Tseitin lo resuelve renunciando a la equivalencia: da una FNC equisatisfacible de tamaño lineal, con una variable nueva por conectivo. El límite de fondo son las $2^n$ filas, y decidir SAT es NP-completo. Toda fórmula proposicional tiene una forma normal conjuntiva, y Tseitin la obtiene en tamaño lineal.

## Pruébate

### Pruébate

- **¿Cómo se usa un programa que decide satisfacibilidad para decidir si una fórmula es tautología?**
  Respuesta: Se le pregunta si la negación es satisfacible: $\varphi$ es tautología si y solo si $\neg\varphi$ no tiene modelos.
- **¿Qué diferencia hay entre $\varphi \leftrightarrow \psi$ y $\varphi \equiv \psi$?**
  Respuesta: La primera es una fórmula del lenguaje, que puede ser verdadera o falsa en cada valuación; la segunda es una afirmación sobre dos fórmulas: que tienen el mismo valor en todas las valuaciones (que la primera es tautología).
- **¿Por qué NAND es funcionalmente completo?**
  Respuesta: Porque $p \uparrow p$ equivale a $\neg p$, y $(p \uparrow q) \uparrow (p \uparrow q)$ a $p \wedge q$, y $\{\neg, \wedge\}$ es completo.
- **¿Por qué ninguna fórmula hecha solo con $\wedge$, $\vee$, $\to$ y $\leftrightarrow$ equivale a $\neg p$?**
  Respuesta: Porque todas valen verdadero cuando todas las variables son verdaderas, y $\neg p$ no.
- **¿Qué significa que la FNC de Tseitin sea equisatisfacible y no equivalente?**
  Respuesta: Que tiene modelo si y solo si la fórmula original lo tiene, aunque usa variables nuevas y sus tablas no coinciden.
- **¿Cuántas cláusulas tiene la FNC más chica de $(x_1 \wedge y_1) \vee \dots \vee (x_n \wedge y_n)$?**
  Respuesta: $2^n$: cada valuación que hace falsa una variable de cada par necesita su propia cláusula falsa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué caracterizó Emil Post en 1941 y cuáles son las cinco clases de funciones booleanas que un conjunto completo no puede caber entero?
   Pista: busca «teorema de completitud funcional de Post» o «Post's lattice».
2. ¿Qué son los mapas de Karnaugh y cómo se usan para simplificar circuitos con pocas variables?
   Pista: busca «mapa de Karnaugh simplificación».
3. ¿Qué es el algoritmo de Quine-McCluskey y por qué su peor caso es exponencial?
   Pista: busca «Quine-McCluskey implicantes primos».
4. ¿Por qué el problema 2-SAT se resuelve en tiempo lineal y 3-SAT es NP-completo?
   Pista: busca «2-SAT grafo de implicaciones componentes fuertemente conexas».
5. ¿Qué es la memoria flash NAND y por qué se organiza en páginas y bloques?
   Pista: busca «NAND flash Masuoka Toshiba 1987».

## Para saber más

### Para saber más

- [Truth Table Generator de CS103](https://web.stanford.edu/class/cs103/tools/truth-table-tool/) · la herramienta de la práctica en el navegador, del curso de Stanford, en inglés
- [SymPy: lógica](https://docs.sympy.org/latest/modules/logic.html) · la documentación de to_cnf, to_dnf, satisfiable y truth_table, en inglés
- [forall x: Calgary](https://forallx.openlogicproject.org/) · tablas de verdad, consecuencia y equivalencia en un libro abierto, en inglés
- [La transformación de Tseitin, en Wikipedia](https://en.wikipedia.org/wiki/Tseytin_transformation) · las cláusulas de cada compuerta y un ejemplo completo, en inglés
- [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html) · P, NP y el teorema de Cook-Levin
