---
titulo: "Asistentes de demostración: Lean y Coq"
curso: "Lógica simbólica"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Asistentes de demostración: Lean y Coq

*En los capítulos anteriores una máquina buscaba demostraciones: un SAT, un SMT o un verificador de modelos. Aquí la máquina hace algo más modesto y más poderoso: revisa demostraciones, paso por paso, hasta el último detalle. Es el capítulo donde el acertijo de Mirador termina demostrado en Lean, donde una demostración resulta ser un programa y donde se explica por qué, aunque una inteligencia artificial escriba la prueba, la última palabra la tiene un núcleo de unos pocos miles de líneas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html.

El material de Computación está en proceso de curado: puede tener errores.

## De Automath a Lean y Coq (hoy Rocq)

Una demostración matemática en papel deja pasos «evidentes» al lector. Casi siempre lo son, pero no siempre: la historia está llena de pruebas publicadas con huecos que nadie vio durante años. Un **asistente de demostración** (*proof assistant*) es un programa en el que se escribe una demostración con tanto detalle que una computadora puede comprobar cada paso contra las reglas de una lógica.

> **Imagínalo así.** Un contador revisa un balance sumando cada columna; no le importa quién lo hizo ni cuánto tardó. Si una cifra no cuadra, señala la línea exacta. Un asistente de demostración es ese contador para las matemáticas: la persona (o un programa, o una inteligencia artificial) escribe la demostración, y el asistente la revisa renglón por renglón. Lo que lo hace confiable no es que sea listo, sino que es muy simple y muy terco.

La primera fue **Automath**, de Nicolaas de Bruijn en Eindhoven (1967); en 1977 su alumno Bert Jutting tradujo en ella el libro entero de Landau sobre los fundamentos del análisis. En Stanford y Edimburgo, Robin Milner construyó **LCF** (1972): los teoremas son un tipo abstracto que solo un núcleo pequeño puede fabricar, y para programar estrategias de demostración inventó un lenguaje, ML, que después dio origen a OCaml y a buena parte de los lenguajes funcionales. De esa línea salieron HOL, HOL Light e **Isabelle** (Lawrence Paulson, 1986). **Coq** nació en el INRIA de Francia con el cálculo de construcciones de Thierry Coquand y Gérard Huet; su primera versión es de 1989 y en 2025, con la versión 9.0, pasó a llamarse **Rocq**. **Lean** lo empezó Leonardo de Moura (el mismo de Z3, capítulo 10) en Microsoft Research en 2013; **Lean 4**, reescrito desde cero como lenguaje de programación además de asistente, se publicó en 2021.

*Diagrama: **Sesenta años de asistentes de demostración.** Automath (1967) inaugura la idea; LCF (1972) introduce el núcleo pequeño y el lenguaje ML; Mizar (1973) apuesta por pruebas legibles; Isabelle (1986) y Coq (1989) consolidan las dos grandes familias, lógica de orden superior y teoría de tipos; Lean (2013) y Lean 4 (2021) traen la biblioteca Mathlib; Coq pasa a llamarse Rocq (2025). Debajo, los hitos que cada familia hizo posibles: el teorema de los cuatro colores en Coq (2005), Kepler en HOL Light e Isabelle (2014) y el Liquid Tensor Experiment en Lean (2022).* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#13-diagrama-1))

Todos comparten un principio de diseño que de Bruijn formuló primero.

**Definición 13.1** (criterio de de Bruijn). Un asistente cumple el **criterio de de Bruijn** si las demostraciones que produce pueden ser revisadas por un **núcleo** (*kernel*) pequeño, independiente del resto del sistema. Las tácticas, la automatización, las bibliotecas y cualquier generador de pruebas quedan fuera de la base de confianza: si producen algo incorrecto, el núcleo lo rechaza.

El núcleo de Lean tiene unas pocas miles de líneas de C++, y existen comprobadores independientes, escritos por otros equipos y en otros lenguajes, que vuelven a revisar las mismas pruebas exportadas. Confiar en una demostración de un millón de líneas se reduce a confiar en un programa corto que se puede leer.

*Diagrama: **Qué hay que creer.** En el anillo exterior, todo lo que propone pasos: la persona, las tácticas, la automatización (`simp`, `decide`, `ring`) y los modelos de lenguaje. Producen un término de prueba. En el centro, el núcleo comprueba el tipo de ese término. Solo el núcleo, los axiomas declarados y el enunciado escrito por una persona forman la base de confianza; un error en los anillos exteriores produce una prueba rechazada, nunca una falsa aceptada.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#13-diagrama-5))

## Curry-Howard: proposiciones como tipos, demostraciones como programas

En el capítulo 3, cada conectivo se definía por cómo se introduce y cómo se elimina. Hay una lectura de esas reglas que parece un juego de palabras y resultó ser una de las ideas más fértiles de la lógica del siglo XX: una demostración de $p \to q$ es una **función** que transforma demostraciones de $p$ en demostraciones de $q$. Haskell Curry lo observó para los combinadores en 1934 y William Howard lo formuló para la deducción natural en 1969. Es la **correspondencia de Curry-Howard** (*Curry-Howard correspondence*), y su versión con tipos dependientes es la base de Lean y de Rocq. Los sistemas de tipos de los lenguajes reales se estudian a fondo en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/temario.html).

| Lógica | Programación (Lean) |
|---|---|
| proposición $p$ | tipo `p` |
| demostración de $p$ | término `t : p` |
| $p \to q$, introducción | función `fun h => …` |
| $p \to q$, eliminación (*modus ponens*) | aplicación `f h` |
| $p \land q$, introducción y eliminación | par `⟨hp, hq⟩` y proyecciones `h.1`, `h.2` |
| $p \lor q$, introducción y eliminación | `Or.inl hp`, `Or.inr hq` y análisis de casos `Or.elim` |
| $\bot$ y $\lnot p := p \to \bot$ | tipo vacío `False` y funciones hacia él |
| $\forall x, P(x)$ | función dependiente `(x : α) → P x` |
| simplificar una demostración | ejecutar el programa |

*Diagrama: **Dos lecturas de la misma demostración.** A la izquierda, la derivación de $p \land q \to q \land p$ en deducción natural: un supuesto, dos eliminaciones de $\land$, una introducción de $\land$ y la introducción de $\to$ que descarga el supuesto. A la derecha, el término de Lean `fun h => ⟨h.2, h.1⟩`. Cada regla de la izquierda es un constructor de la derecha, con el mismo color: la descarga del supuesto es `fun h`, las eliminaciones son `.2` y `.1`, la introducción es el par.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#13-diagrama-2))

**Teorema 13.2** (correspondencia de Curry-Howard, fragmento implicacional). Hay una biyección entre las derivaciones de $\Gamma \vdash \varphi$ en la deducción natural intuicionista con $\to$ y los términos $t$ del cálculo lambda con tipos simples tales que $\Gamma \vdash t : \varphi$. Además, eliminar un desvío de la derivación (una introducción seguida de la eliminación del mismo conectivo) corresponde a un paso de reducción beta, $(\lambda x.\, t)\, u \to t[x := u]$.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#teo-ch).** Por inducción sobre la derivación. Se nombra cada supuesto de $\Gamma$ con una variable, $x : \psi$. *Supuesto*: la derivación de $\psi$ a partir de $x : \psi$ corresponde a la variable $x$. *Introducción de $\to$*: si de $\Gamma, x : \psi$ se deriva $\chi$ con término $t$, la derivación de $\psi \to \chi$ que descarga el supuesto corresponde a $\lambda x.\, t$, de tipo $\psi \to \chi$. *Eliminación de $\to$*: si $f : \psi \to \chi$ e $u : \psi$, la conclusión $\chi$ corresponde a la aplicación $f\, u$. Cada regla tiene un solo constructor de términos y cada constructor bien tipado viene de una sola regla, así que la traducción es biyectiva. Para la segunda parte: un desvío deriva $\chi$ con una introducción de $\to$, cuyo cuerpo es $t$, seguida de una eliminación con la prueba $u$ de $\psi$; eliminar el desvío es pegar la derivación de $\psi$ en cada lugar donde se usaba el supuesto, y eso es exactamente la sustitución $t[x := u]$.

∎

Con $\land$, $\lor$ y $\bot$ la correspondencia se extiende con pares, uniones y el tipo vacío, y con los cuantificadores aparecen los **tipos dependientes**, en los que el tipo de un resultado depende del valor de un argumento. Una consecuencia se ve enseguida: la ley del tercero excluido, $p \lor \lnot p$, no tiene programa, porque ninguna función puede decidir de antemano qué lado vale para una proposición cualquiera. Lean la acepta como **axioma**, separado del núcleo lógico, y avisa cuando una prueba la usa. La lógica de Lean sin ese axioma es intuicionista, la del capítulo 3.

> **Laboratorio interactivo: Curry-Howard lado a lado: una demostración en deducción natural y el programa que le corresponde**
>
> Elige una demostración y avanza con «Siguiente paso». Cada línea de la izquierda es una fórmula con la regla que la justifica; a la derecha, el término de Lean que demuestra esa misma fórmula, que es un programa con ese tipo. Mira cómo cada supuesto descargado se vuelve un `fun`, cada *modus ponens* una aplicación y cada análisis de casos un `Or.elim`. La última línea es el programa completo.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#13-lab-2

## Demostrar con tácticas: `intro`, `apply`, `cases`, `induction`

Escribir términos a mano es posible para pruebas cortas, pero las largas se construyen hacia atrás, desde la meta, con **tácticas** (*tactics*): instrucciones que transforman el **estado de la demostración** (*proof state*). Un estado es una lista de metas; cada meta tiene hipótesis arriba y lo que falta demostrar abajo, después de `⊢`. Las tácticas principales son pocas:

- `intro h`: si la meta es $p \to q$, agrega la hipótesis `h : p` y deja la meta $q$ (la introducción de $\to$).
- `exact t`: cierra la meta con un término de exactamente ese tipo.
- `apply f`: si `f : p → q` y la meta es $q$, la cambia por $p$ (razonar hacia atrás con *modus ponens*).
- `constructor`: parte una meta $p \land q$ en dos metas, $p$ y $q$.
- `cases h` u `obtain ⟨hp, hq⟩ := h`: usa una hipótesis compuesta; un $\land$ da dos hipótesis, un $\lor$ da dos metas, una por caso.
- `left` y `right`: eligen qué lado de un $\lor$ se demuestra.
- `induction n`: parte la meta en el caso base y el paso inductivo (la sección siguiente).

La demostración de la conmutatividad de $\land$ con tácticas es:

```
theorem conm (p q : Prop) : p ∧ q → q ∧ p := by
  intro h
  obtain ⟨hp, hq⟩ := h
  constructor
  · exact hq
  · exact hp
```

Por dentro, las tácticas construyen el mismo término de la sección anterior, `fun h => ⟨h.2, h.1⟩`, y es ese término el que el núcleo revisa. Una táctica que se equivoca no compromete nada: produce un término mal tipado, y el núcleo lo rechaza.

*Diagrama: **El estado de la demostración, táctica por táctica.** Cinco cajas de izquierda a derecha, unidas por la táctica que se aplica. Empieza con la meta $\vdash p \land q \to q \land p$; `intro h` agrega `h : p ∧ q`; `obtain` la parte en `hp : p` y `hq : q`; `constructor` deja dos metas, $q$ y $p$; cada `exact` cierra una. Abajo, el término que se va armando: `fun h => ?`, luego `⟨?, ?⟩` con los huecos que se llenan con `hq` y `hp`.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#13-diagrama-3))

Además están las tácticas automáticas: `simp` reescribe con cientos de lemas de simplificación, `ring` demuestra identidades de anillos conmutativos, `omega` decide la aritmética lineal de enteros y naturales (como la teoría del capítulo 10) y `decide` evalúa una proposición decidible. Todas producen términos que el núcleo comprueba igual que los escritos a mano.

> **Laboratorio interactivo: El estado de la demostración: aplica tácticas y mira cambiar las metas y las hipótesis**
>
> Elige un ejercicio. El panel muestra las metas como Lean: hipótesis arriba y la meta después de ⊢. Aplica tácticas con los botones; las que usan una hipótesis toman la que elijas en la lista. Si una táctica no aplica, el laboratorio explica por qué. A la derecha se va escribiendo el guion de Lean. Prueba los cinco ejercicios: el último es el paso central del acertijo de Mirador.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#13-lab-1

## La inducción estructural, ahora verificada

En la primera parte del curso se demostraron propiedades de todas las fórmulas por **inducción estructural**: se prueba para los átomos y, suponiendo que vale para las partes, para cada conectivo. En Lean esa regla no se agrega a mano: sale de la definición. Los naturales se definen como un tipo inductivo con dos constructores, `Nat.zero` y `Nat.succ n`, y Lean genera el principio de inducción correspondiente, que es un término más:

$$
\mathtt{Nat.rec} : P(0) \to (\forall n,\, P(n) \to P(n+1)) \to \forall n,\, P(n).\tag{13.1}
$$

Leído con Curry-Howard, [(13.1)](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#eq:natrec) es una función recursiva: dada una prueba para 0 y una forma de pasar de $n$ a $n + 1$, fabrica una prueba para cualquier $n$ aplicando el paso $n$ veces. Las listas, los árboles y las fórmulas mismas son tipos inductivos con sus propios principios de inducción.

*Diagrama: **De la definición inductiva al principio de inducción.** A la izquierda, los dos constructores de `Nat`. En el centro, el principio que Lean genera: el caso base y el paso inductivo, con la hipótesis inductiva `ih`. A la derecha, la cadena que fabrica la prueba para 3: la prueba de $P(0)$ pasa por el paso tres veces, $P(0) \to P(1) \to P(2) \to P(3)$. Abajo, el mismo esquema para las fórmulas: un caso por átomo y uno por conectivo.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#13-diagrama-4))

Un ejemplo clásico es la suma de los primeros impares. Se define por recursión, $\mathrm{impares}(0) = 0$ y $\mathrm{impares}(n+1) = \mathrm{impares}(n) + (2n + 1)$.

**Proposición 13.3** (la suma de los n primeros impares). Para todo natural $n$, $\mathrm{impares}(n) = n^2$.

**Demostración · [Proposición 13.3](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#prop-impares).** Por inducción en $n$. *Base*: $\mathrm{impares}(0) = 0 = 0^2$. *Paso*: suponiendo $\mathrm{impares}(k) = k^2$, se tiene $\mathrm{impares}(k+1) = \mathrm{impares}(k) + (2k + 1) = k^2 + 2k + 1 = (k+1)^2$, por la definición, la hipótesis inductiva y el álgebra.

∎

En Lean, cada palabra de esa demostración es una táctica:

```
def impares : Nat → Nat
  | 0 => 0
  | n + 1 => impares n + (2 * n + 1)

theorem impares_cuadrado (n : Nat) : impares n = n * n := by
  induction n with
  | zero => rfl
  | succ k ih =>
    rw [impares, ih]
    ring
```

`induction` crea las dos metas; `rfl` cierra la base porque los dos lados se calculan al mismo valor; `rw [impares, ih]` reescribe con la definición y con la hipótesis inductiva `ih`, y deja $k \cdot k + (2k + 1) = (k+1)(k+1)$, que `ring` demuestra. El paso «por el álgebra» del papel es aquí una táctica que también produce un término revisable.

### Práctica (en el navegador): Tus primeras demostraciones en Lean

Vas a demostrar en el editor público de Lean dos de los resultados de este capítulo y a mirar cómo cambian las metas con cada táctica. No hace falta instalar nada ni registrarse.

1. Abre [live.lean-lang.org](https://live.lean-lang.org/). Arriba a la derecha debe decir una versión con Mathlib (*Latest Mathlib*). La primera compilación tarda unos segundos.
2. Borra el contenido del editor y pega:

```
import Mathlib

theorem conm (p q : Prop) : p ∧ q → q ∧ p := by
  intro h
  obtain ⟨hp, hq⟩ := h
  constructor
  · exact hq
  · exact hp

theorem conm' (p q : Prop) : p ∧ q → q ∧ p := fun h => ⟨h.2, h.1⟩

def impares : Nat → Nat
  | 0 => 0
  | n + 1 => impares n + (2 * n + 1)

theorem impares_cuadrado (n : Nat) : impares n = n * n := by
  induction n with
  | zero => rfl
  | succ k ih =>
    rw [impares, ih]
    ring
```

3. Pon el cursor al final de cada línea de `conm`, una por una, y mira el panel de la derecha (*Lean Infoview*).
4. Cambia `exact hq` por `exact hp` y mira el mensaje de error. Vuelve a dejarlo como estaba.
5. En `impares_cuadrado`, pon el cursor después de `rw [impares, ih]`.

**Qué observar:** el panel de metas cambia con cada táctica: después de `intro h` aparece la hipótesis `h : p ∧ q`, después de `obtain` aparecen `hp` y `hq`, y `constructor` deja dos metas. Con `exact hp` en el lugar equivocado, Lean dice que el tipo `p` no coincide con la meta `q`: es el núcleo negándose a aceptar un término mal tipado. Después del `rw` la meta es `k * k + (2 * k + 1) = (k + 1) * (k + 1)`, la identidad que cierra `ring`. `conm'` no usa tácticas: es directamente el programa.

## La solución del acertijo, demostrada única en Lean

El acertijo de Mirador se resolvió por tablas de verdad, por resolución, con SAT y con Z3. Todos esos métodos son programas, y un programa puede tener errores. Lean permite cerrar el círculo: escribir el enunciado completo y que el núcleo verifique la demostración.

**Teorema 13.4** (el acertijo de Mirador tiene solución única). Si $a \leftrightarrow (\lnot a \lor \lnot b \lor \lnot c)$, $b \leftrightarrow \lnot a$ y $c \leftrightarrow \lnot b$, entonces $a \land \lnot b \land c$: Alma y Celia son caballeros y Benito es bribón. Además, esa asignación cumple las tres condiciones.

**Demostración · [Teorema 13.4](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html#teo-mirador).** Primero, $\lnot\lnot a$: si $\lnot a$, entonces vale $\lnot a \lor \lnot b \lor \lnot c$, y por la primera condición, $a$, lo que contradice $\lnot a$. Segundo, $\lnot b$: si $b$, por la segunda condición $\lnot a$, lo que contradice $\lnot\lnot a$. Tercero, $a$: como $\lnot b$, vale $\lnot a \lor \lnot b \lor \lnot c$, y la primera condición da $a$. Cuarto, $c$, por la tercera condición y $\lnot b$. Para la existencia basta evaluar: con $a$ y $c$ verdaderas y $b$ falsa, las tres equivalencias son $V \leftrightarrow V$.

∎

La demostración no usa el tercero excluido: nunca dice «$a$ o $\lnot a$», solo deriva contradicciones de supuestos. Por eso pasa tal cual a Lean sin axiomas clásicos:

```
theorem mirador (a b c : Prop)
    (ha : a ↔ (¬a ∨ ¬b ∨ ¬c)) (hb : b ↔ ¬a) (hc : c ↔ ¬b) :
    a ∧ ¬b ∧ c := by
  have nna : ¬¬a := fun hna => hna (ha.mpr (Or.inl hna))
  have nb : ¬b := fun hb' => nna (hb.mp hb')
  have h1 : a := ha.mpr (Or.inr (Or.inl nb))
  exact ⟨h1, nb, hc.mpr nb⟩

theorem mirador_existe :
    let a := True; let b := False; let c := True
    (a ↔ (¬a ∨ ¬b ∨ ¬c)) ∧ (b ↔ ¬a) ∧ (c ↔ ¬b) := by
  simp

theorem mirador_bool : ∀ a b c : Bool,
    (a = (!a || !b || !c)) → (b = !a) → (c = !b) →
    a = true ∧ b = false ∧ c = true := by
  decide

#print axioms mirador
```

Cada `have` es un renglón de la prueba en papel, y cada uno es un programa: `nna` es una función que recibe una prueba de $\lnot a$ y produce una contradicción. `ha.mpr` es la dirección «de derecha a izquierda» del bicondicional. `mirador_bool` es otra versión: con valores booleanos el enunciado es decidible, y `decide` lo comprueba recorriendo las ocho asignaciones, como una tabla de verdad que el núcleo revisa.

`#print axioms mirador` responde que la prueba no depende de ningún axioma. Si se escribe la prueba de otra forma, empezando con `by_contra` («supongamos que no $a$» y deduciendo $a$ de la contradicción), Lean la acepta igual, pero `#print axioms` lista `Classical.choice`: esa táctica usa la eliminación de la doble negación, que es clásica. Que el asistente distinga las dos pruebas es la diferencia entre lógica clásica e intuicionista del capítulo 3, ahora medida por una máquina.

## Mathlib y la formalización de la matemática: el teorema de los cuatro colores y Kepler

El **teorema de los cuatro colores** dice que todo mapa plano se puede colorear con cuatro colores sin que dos países vecinos compartan color. Kenneth Appel y Wolfgang Haken lo demostraron en 1976 reduciendo el problema a casi dos mil configuraciones que revisó una computadora, y durante años muchos matemáticos desconfiaron de una prueba que nadie podía leer entera. En 2005 Georges Gonthier y Benjamin Werner la formalizaron completa en Coq, incluida la parte de cómputo, y Gonthier la publicó en 2008. El mismo equipo formalizó en 2012 el teorema de Feit-Thompson sobre grupos de orden impar, una prueba de 255 páginas.

La **conjetura de Kepler** dice que ningún empaquetamiento de esferas iguales es más denso que la pila de naranjas de una frutería. Thomas Hales la demostró en 1998 con un enorme cálculo por computadora; los revisores de la revista dijeron estar «99 % seguros». Hales respondió con el proyecto **Flyspeck**, que la formalizó en HOL Light e Isabelle y terminó en 2014.

En Lean, la comunidad mantiene **Mathlib**, una biblioteca única y coherente con cientos de miles de definiciones y teoremas: álgebra, análisis, topología, teoría de números, probabilidad. Cada aporte pasa por revisión de personas y por el núcleo. Proyectos grandes, como la formalización del último teorema de Fermat que dirige Kevin Buzzard desde 2024, se planifican con un «plano» (*blueprint*) que divide el trabajo en lemas que contribuyentes de todo el mundo demuestran en paralelo. El núcleo hace posible esa colaboración: nadie necesita confiar en quien escribió el lema que usa.

> **Un caso real.** En diciembre de 2020, Peter Scholze, medalla Fields, propuso un desafío público: formalizar en Lean un teorema central de su teoría de la matemática condensada, porque él mismo no estaba del todo seguro de la prueba. Un grupo coordinado por Johan Commelin terminó la parte central en seis meses y la formalización completa en julio de 2022. En el camino encontraron una forma más simple de un argumento clave, y Scholze escribió que la parte de la prueba que más le preocupaba estaba ahora verificada. Es el caso que convenció a muchos matemáticos de que la formalización sirve en la investigación actual, no solo en teoremas antiguos.

> **En la práctica.** **Fuera de las matemáticas.** CompCert, de Xavier Leroy, es un compilador de C demostrado correcto en Coq: el código que produce hace lo mismo que el programa fuente. seL4 es un micronúcleo de sistema operativo cuya implementación en C está demostrada correcta en Isabelle desde 2009, y se usa en aviónica y defensa. Los equipos que diseñan protocolos criptográficos, compiladores de contratos inteligentes y lenguajes de políticas de acceso en la nube usan Lean, Rocq o Isabelle para demostrar las propiedades que un error no puede romper. En un proyecto común, el costo de formalizar todo es alto; lo habitual es formalizar el núcleo crítico y verificar el resto con las herramientas automáticas de los capítulos 9 a 12.

## IA y demostración automática: lo que ya hacen los modelos y por qué el verificador sigue mandando

Los asistentes de demostración son un terreno ideal para la inteligencia artificial: hay muchos datos (Mathlib), cada intento se puede comprobar automáticamente y la respuesta del núcleo es una señal de aprendizaje sin ambigüedad. En julio de 2024, AlphaProof, de Google DeepMind, resolvió cuatro de los seis problemas de la Olimpiada Internacional de Matemáticas junto con su sistema hermano AlphaGeometry 2, con 28 de 42 puntos, el nivel de una medalla de plata; sus demostraciones estaban escritas en Lean, aunque los enunciados los tradujeron personas y algunos problemas le tomaron días. En la olimpiada de 2025 varios sistemas alcanzaron puntajes de nivel oro, la mayoría escribiendo en lenguaje natural; al menos uno, Aristotle, de la empresa Harmonic, anunció ese nivel con demostraciones formales en Lean. Al mismo tiempo, los modelos de lenguaje se volvieron asistentes cotidianos dentro del editor: sugieren la siguiente táctica, buscan el lema de Mathlib que hace falta y traducen enunciados del papel a Lean, la **autoformalización** (*autoformalization*).

Nada de eso cambia quién decide. Un modelo de lenguaje puede escribir una demostración convincente y falsa; en Lean, esa demostración no compila. El criterio de de Bruijn convierte al generador, sea una persona o una red neuronal, en un proveedor no confiable cuyo trabajo revisa siempre el mismo núcleo. Quedan, eso sí, tres lugares donde hay que mirar con cuidado, y ninguno es la prueba:

- **El enunciado.** El núcleo garantiza que se demostró lo que está escrito, no lo que se quería decir. Un enunciado mal formalizado, con una hipótesis de más o un cuantificador cambiado de lugar (capítulo 4), se demuestra correctamente y no sirve. Por eso el enunciado lo revisa una persona.
- **Los axiomas.** `sorry` deja un hueco que Lean marca con una advertencia, y declarar un `axiom` nuevo puede volver demostrable cualquier cosa. `#print axioms` muestra de qué depende cada teorema.
- **Los atajos de cómputo.** Algunas tácticas, como `native_decide`, confían en el compilador además del núcleo, y también aparecen en `#print axioms`.

El editor en línea de Lean tiene un botón para este control, «Can I Trust This Proof?», que compara la prueba con un enunciado de referencia usando una herramienta independiente.

## La idea clave

Un asistente de demostración revisa cada paso de una prueba con un núcleo pequeño, y solo hay que confiar en ese núcleo, en los axiomas y en el enunciado. Por Curry-Howard, una proposición es un tipo y una demostración es un programa de ese tipo: $\to$ es una función, $\land$ un par, $\lor$ un análisis de casos y la inducción una recursión. Las tácticas construyen esos programas hacia atrás desde la meta, y la automatización y la IA proponen pasos que el núcleo acepta o rechaza. Así quedó demostrada en Lean la solución única del acertijo de Mirador, sin axiomas clásicos, y así se verifican los cuatro colores, Kepler y la matemática de hoy. Una demostración es un programa, y comprobarla es verificar su tipo.

## Pruébate

### Pruébate

- **¿Qué dice el criterio de de Bruijn y por qué importa cuando una IA escribe la prueba?**
  Respuesta: Que las pruebas las revisa un núcleo pequeño e independiente del resto del sistema. Lo que proponga la IA, igual que las tácticas, queda fuera de la base de confianza: si es incorrecto, el núcleo lo rechaza.
- **¿Qué programa corresponde a una demostración de $(p \to q) \to (q \to r) \to (p \to r)$?**
  Respuesta: La composición de funciones: `fun f g a => g (f a)`.
- **¿Qué hace la táctica `constructor` con la meta `q ∧ p`?**
  Respuesta: La parte en dos metas, `q` y `p`, que se demuestran por separado.
- **¿Por qué `p ∨ ¬p` no tiene un programa en la lectura de Curry-Howard?**
  Respuesta: Porque habría que decidir, para cualquier proposición, cuál de los dos lados vale y dar su prueba; no hay una función general que lo haga. Lean lo agrega como axioma clásico.
- **¿Por qué `#print axioms mirador` no lista `Classical.choice`, y cuándo lo haría?**
  Respuesta: Porque la prueba solo deriva contradicciones de supuestos, que es intuicionista. Lo listaría si se usara `by_contra` para concluir $a$ a partir de que $\lnot a$ lleva a una contradicción.
- **Si un modelo de lenguaje entrega una prueba en Lean que compila, ¿qué falta revisar?**
  Respuesta: Que el enunciado formal diga lo que se quería decir y que la prueba no dependa de `sorry`, axiomas nuevos o atajos como `native_decide`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el cálculo de construcciones inductivas y en qué se diferencia la teoría de tipos de Lean de la de Rocq?
   Pista: busca «calculus of inductive constructions Lean 4 type theory definitional proof irrelevance».
2. ¿Cómo convierte la táctica `omega` un problema de aritmética de naturales en una prueba que el núcleo revisa?
   Pista: busca «Lean 4 omega tactic proof term».
3. ¿Qué es la univalencia y por qué la teoría homotópica de tipos propone otra noción de igualdad?
   Pista: busca «homotopy type theory univalence axiom Voevodsky».
4. ¿Cómo se estructura el proyecto de formalización del último teorema de Fermat y qué es un *blueprint*?
   Pista: busca «Buzzard FLT Lean blueprint».
5. ¿Qué técnicas usan los sistemas como AlphaProof para generar entrenamiento a partir del verificador?
   Pista: busca «AlphaProof reinforcement learning Lean autoformalization».

## Para saber más

### Para saber más

- [Lean 4 en el navegador](https://live.lean-lang.org/) · el editor público con Mathlib, sin instalar nada
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) · un juego para aprender tácticas construyendo la aritmética desde cero, en inglés
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) · el libro oficial sobre Curry-Howard, tácticas e inducción en Lean, en inglés
- [Mathlib y la comunidad de Lean](https://leanprover-community.github.io/) · la biblioteca, su documentación y cómo contribuir, en inglés
- [Completion of the Liquid Tensor Experiment](https://leanprover-community.github.io/blog/posts/lte-final/) · el anuncio del final del desafío de Scholze, en inglés
- [The Rocq Prover](https://rocq-prover.org/) · el asistente antes llamado Coq, con tutoriales, en inglés
- [Software Foundations](https://softwarefoundations.cis.upenn.edu/) · la serie de libros de lógica, programación y verificación en Rocq, en inglés
