---
titulo: "Resolución y unificación"
curso: "Lógica simbólica"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Resolución y unificación

*La deducción natural tiene una regla por conectivo y pide ingenio para elegir cuál usar. Un programa necesita algo más mecánico. En 1965 John Alan Robinson mostró que basta una sola regla, la resolución, si se trabaja con cláusulas y se sabe unificar términos. Este capítulo la construye, demuestra que no se le escapa ninguna contradicción y la usa para probar, sin ingenio, que Celia es caballero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## La regla de resolución y la refutación

En el capítulo 3, cada paso de una demostración pedía elegir una regla. Para que una máquina demuestre conviene lo contrario: una sola regla, que se aplica siempre igual. Esa regla existe y se llama **resolución** (*resolution*).

> **Imagínalo así.** Un detective tiene dos pistas. La primera dice «fue el jardinero o fue la cocinera». La segunda, «no fue el jardinero o fue el chofer». Sin saber quién fue, puede escribir una tercera: «fue la cocinera o fue el chofer». Si fue el jardinero, la segunda pista obliga al chofer; si no fue, la primera obliga a la cocinera. El jardinero se cancela. Repetir eso es todo lo que hace un demostrador por resolución.

La resolución trabaja sobre la forma normal conjuntiva del capítulo 2. Un **literal** (*literal*) es una variable o su negación: $p$ o $\neg p$. Una **cláusula** (*clause*) es una disyunción de literales, que se escribe como el conjunto de sus literales: $\{p, \neg q, r\}$ es $p \vee \neg q \vee r$. La cláusula sin literales, la **cláusula vacía** (*empty clause*), se escribe $\square$ y es falsa en toda valuación.

**Definición 7.1** (regla de resolución). Si $C_1 = C \cup \{p\}$ y $C_2 = D \cup \{\neg p\}$ son cláusulas, su **resolvente** (*resolvent*) sobre $p$ es

$$
\mathrm{Res}_p(C_1, C_2) = C \cup D.
$$

**Lema 7.2** (la resolvente es consecuencia). Si una valuación $v$ satisface $C_1$ y $C_2$, también satisface $\mathrm{Res}_p(C_1, C_2)$.

**Demostración · [Lema 7.2](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-lema-correccion).** Si $v(p) = V$, entonces $\neg p$ es falso y, como $v$ satisface $D \cup \{\neg p\}$, algún literal de $D$ es verdadero. Si $v(p) = F$, por el mismo argumento algún literal de $C$ es verdadero. En los dos casos $v$ satisface $C \cup D$. $\blacksquare$

∎

La resolución no sirve para deducir cualquier cosa que se siga de las premisas: de $\{p\}$ no se obtiene $\{p, q\}$, aunque sea consecuencia. Sirve para otra tarea, que alcanza: **refutar** (*refute*). Por el capítulo 2, $\Gamma \models \varphi$ si y solo si $\Gamma \cup \{\neg \varphi\}$ es insatisfacible. Para demostrar $\varphi$ se niega, se pasa todo a cláusulas y se busca $\square$.<nada>

Vamos al acertijo de Mirador. Las variables $a$, $b$ y $c$ dicen «Alma es caballero», «Benito es caballero» y «Celia es caballero», y los tres dichos son $a \leftrightarrow (\neg a \vee \neg b \vee \neg c)$, $b \leftrightarrow \neg a$ y $c \leftrightarrow \neg b$. Cada bicondicional se parte en dos implicaciones y cada una se vuelve cláusula. El dicho de Alma da dos piezas interesantes:

- $a \to (\neg a \vee \neg b \vee \neg c)$ es $\neg a \vee \neg a \vee \neg b \vee \neg c$: la cláusula $\{\neg a, \neg b, \neg c\}$.
- $(\neg a \vee \neg b \vee \neg c) \to a$ es $(a \wedge b \wedge c) \vee a$, que distribuida da $\{a\}$, $\{a, b\}$ y $\{a, c\}$. Las dos últimas sobran: cualquier valuación que satisface $\{a\}$ las satisface. Se dice que $\{a\}$ las **subsume** (*subsumes*).

La segunda pieza dice que un bribón no puede decir «al menos uno de nosotros es bribón», porque sería verdad. Con Benito y Celia, el conjunto completo tiene seis cláusulas:

$$
S_M = \big\{\, \{\neg a, \neg b, \neg c\},\ \{a\},\ \{\neg a, \neg b\},\ \{a, b\},\ \{\neg b, \neg c\},\ \{b, c\} \,\big\}.\tag{7.1}
$$

Para demostrar que Celia es caballero, agregamos la negación, $\{\neg c\}$, y resolvemos:

1. $\{a\}$ con $\{\neg a, \neg b\}$ sobre $a$: $\{\neg b\}$.
2. $\{b, c\}$ con $\{\neg c\}$ sobre $c$: $\{b\}$.
3. $\{\neg b\}$ con $\{b\}$ sobre $b$: $\square$.

Tres pasos, sin ninguna decisión creativa.

*Diagrama: **La refutación de «Celia es bribona».** Arriba, en fila, las seis cláusulas del acertijo (azul) y la negación de lo que se quiere demostrar, $\{\neg c\}$ (rosa). Las líneas bajan de cada par de cláusulas a su resolvente, con el literal que se cancela escrito al costado: $\{a\}$ y $\{\neg a, \neg b\}$ dan $\{\neg b\}$; $\{b, c\}$ y $\{\neg c\}$ dan $\{b\}$; y esas dos dan la cláusula vacía $\square$, abajo, en rojo. Las cláusulas grises no se usaron.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#07-diagrama-1))

> **Laboratorio interactivo: Refutación por resolución: elige pares de cláusulas y busca la cláusula vacía**
>
> Elige una pregunta sobre el acertijo. El laboratorio agrega la negación de lo que se quiere demostrar (en rosa). Toca dos cláusulas que tengan un literal opuesto y pulsa «Resolver»: la resolvente se agrega a la lista con sus padres. Si llegas a $\square$, la afirmación queda demostrada. Prueba la pregunta «¿Celia es bribona?», que es falsa: pulsa «Saturar» y mira cómo se agotan las resolventes sin llegar nunca a $\square$.
>
> Azul: cláusulas del problema. Rosa: la negación de lo que se quiere demostrar. Morado: resolventes nuevas, con sus padres debajo. En el palomar, pij dice «la paloma i está en el nido j».
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#07-lab-1

## Resolución proposicional: corrección y completitud por refutación

Sea $\mathrm{Res}(S)$ el conjunto $S$ más todas las resolventes de pares de cláusulas de $S$, y $\mathrm{Res}^*(S) = \bigcup_{n} \mathrm{Res}^n(S)$, la clausura. Si $S$ es finito, solo hay un número finito de cláusulas posibles con sus variables ($3^k$ con $k$ variables, porque cada variable aparece positiva, negativa o no aparece), así que la clausura se alcanza en un número finito de pasos.

**Teorema 7.3** (corrección de la resolución). Si $\square \in \mathrm{Res}^*(S)$, entonces $S$ es insatisfacible.

**Demostración · [Teorema 7.3](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-correccion).** Por el lema [Lema 7.2](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-lema-correccion) y una inducción en $n$, toda valuación que satisface $S$ satisface cada cláusula de $\mathrm{Res}^n(S)$. Ninguna valuación satisface $\square$; por lo tanto, si $\square$ está en la clausura, ninguna valuación satisface $S$. $\blacksquare$

∎

La dirección difícil es la recíproca: que la resolución **encuentra** toda contradicción. Para la demostración conviene una operación. Si $\ell$ es un literal, $S|_\ell$ es lo que queda de $S$ cuando $\ell$ se hace verdadero: se borran las cláusulas que contienen $\ell$ y se quita $\bar\ell$ (el opuesto de $\ell$) de las demás.

**Teorema 7.4** (completitud por refutación). Si $S$ es un conjunto finito de cláusulas insatisfacible, entonces $\square \in \mathrm{Res}^*(S)$.

**Demostración · [Teorema 7.4](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-completitud).** Por inducción en el número $k$ de variables que aparecen en $S$.

Si $k = 0$, la única cláusula posible es $\square$, y como $S$ es insatisfacible, no es vacío: $\square \in S$.

Si $k > 0$, elegimos una variable $p$ de $S$. Los conjuntos $S|_p$ y $S|_{\neg p}$ tienen menos de $k$ variables y son insatisfacibles: si una valuación $v$ satisficiera $S|_p$, la misma $v$ con $p$ verdadero satisfaría $S$ (las cláusulas borradas contienen $p$ y las demás no dependían de $\neg p$ para ser verdaderas). Igual con $\neg p$. Por hipótesis de inducción, $\square \in \mathrm{Res}^*(S|_p)$ y $\square \in \mathrm{Res}^*(S|_{\neg p})$.

Ahora «devolvemos» el literal. Cada cláusula de $S|_p$ es una cláusula de $S$ a la que, quizás, se le quitó $\neg p$. Si repetimos la derivación de $\square$ desde $S|_p$, pero con las cláusulas originales de $S$, cada paso sigue siendo una resolución válida (sobre una variable distinta de $p$) y el resultado es el mismo con, a lo más, $\neg p$ agregado. Así, $\mathrm{Res}^*(S)$ contiene $\square$ o $\{\neg p\}$. Por el mismo argumento con $S|_{\neg p}$, contiene $\square$ o $\{p\}$. Si contiene $\{p\}$ y $\{\neg p\}$, su resolvente es $\square$. $\blacksquare$

∎

Dos teoremas juntos: un conjunto finito de cláusulas es insatisfacible **si y solo si** la saturación por resolución produce $\square$. Eso da un algoritmo de decisión, y por la compacidad del capítulo 6 la completitud vale también para conjuntos infinitos.

Que sea un algoritmo no quiere decir que sea rápido. Armin Haken demostró en 1985 que refutar el **principio del palomar** (*pigeonhole principle*), «$n+1$ palomas no caben en $n$ nidos una por nido», exige por resolución un número de cláusulas exponencial en $n$, por bien que se elijan los pasos. Por eso los solucionadores del capítulo 9 no saturan: buscan modelos, y usan la resolución solo para aprender de sus errores.

### Práctica (en la terminal): Un demostrador por resolución en 60 líneas de Python

Vas a programar la saturación por resolución y a hacerle cuatro preguntas sobre el acertijo de Mirador. Solo necesitas Python 3. Crea una carpeta `logica` con un entorno virtual; la vas a usar también en los capítulos 8 y 9.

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

1. Guarda este programa como `resolucion.py`:

```
"""Un demostrador por resolución proposicional, probado con el acertijo de Mirador.

Uso: python resolucion.py
"""
import sys
from itertools import combinations

sys.stdout.reconfigure(encoding="utf-8")   # para que la consola de Windows muestre □ y los acentos

# Literales: "a" es «Alma es caballero» y "-a", su negación. Una cláusula es un frozenset de literales.
neg = lambda l: l[1:] if l.startswith("-") else "-" + l
mostrar = lambda c: "{" + ", ".join(sorted(c)) + "}" if c else "□"

MIRADOR = [frozenset(c) for c in (
    {"-a", "-b", "-c"}, {"a"},      # Alma:   a ↔ (¬a ∨ ¬b ∨ ¬c)
    {"-a", "-b"}, {"a", "b"},       # Benito: b ↔ ¬a
    {"-b", "-c"}, {"b", "c"},       # Celia:  c ↔ ¬b
)]

def resolventes(c1, c2):
    """Todas las resolventes de c1 y c2 que no son tautologías."""
    out = []
    for l in c1:
        if neg(l) in c2:
            r = (c1 - {l}) | (c2 - {neg(l)})
            if not any(neg(m) in r for m in r):
                out.append(r)
    return out

def refutar(clausulas):
    """Satura por niveles. Devuelve la derivación de □, o None si se satura sin hallarla."""
    origen = {c: None for c in clausulas}          # cláusula -> (padre1, padre2)
    while True:
        nuevas = []
        for c1, c2 in combinations(list(origen), 2):
            for r in resolventes(c1, c2):
                if r not in origen and r not in [n for n, _ in nuevas]:
                    nuevas.append((r, (c1, c2)))
        if not nuevas:
            return None, len(origen)
        for r, padres in nuevas:
            origen[r] = padres
            if not r:
                return origen, len(origen)

def explicar(origen, c, hechas):
    if origen[c] is None or c in hechas:
        return
    p1, p2 = origen[c]
    explicar(origen, p1, hechas)
    explicar(origen, p2, hechas)
    hechas.add(c)
    print(f"   {mostrar(p1)} + {mostrar(p2)}  ->  {mostrar(c)}")

for pregunta, negada in [("¿Alma es caballero?", "-a"), ("¿Benito es bribón?", "b"),
                         ("¿Celia es caballero?", "-c"), ("¿Celia es bribona?", "c")]:
    origen, total = refutar(MIRADOR + [frozenset({negada})])
    if origen:
        print(f"{pregunta} Sí: agregando {{{negada}}} se llega a □ ({total} cláusulas en total)")
        explicar(origen, frozenset(), set())
    else:
        print(f"{pregunta} No se sigue: se saturó con {total} cláusulas y sin □")
```

2. Córrelo:

```
# Windows
python resolucion.py

# macOS y Linux
python3 resolucion.py
```

**Qué observar:** las tres primeras preguntas terminan en $\square$, y el programa imprime solo los pasos que llevan a ella: uno para Alma, dos para Benito y los tres de la figura para Celia. La cuarta, «¿Celia es bribona?», agrega $\{c\}$, que es compatible con la solución: la saturación se detiene con 10 cláusulas y sin $\square$. Es la completitud al revés: si la saturación no produce $\square$, el conjunto tiene un modelo.

## Forma prenexa y skolemización

En primer orden, el acertijo del capítulo 4 tiene cuantificadores, y una cláusula no los admite. Hay que llevar cada fórmula a **forma clausal** (*clausal form*): un conjunto de cláusulas cuyas variables se entienden cuantificadas universalmente. El camino tiene seis pasos, y los cuatro primeros conservan la equivalencia:

1. Eliminar $\leftrightarrow$ y $\to$.
2. Empujar las negaciones hasta los átomos (forma normal negativa), con De Morgan y $\neg \forall x\, \varphi \equiv \exists x\, \neg \varphi$.
3. Renombrar variables ligadas para que cada cuantificador tenga la suya.
4. Sacar los cuantificadores al frente: la **forma prenexa** (*prenex normal form*).
5. Eliminar los existenciales: la **skolemización** (*skolemization*).
6. Pasar la parte sin cuantificadores a forma normal conjuntiva y borrar los $\forall$.

**Proposición 7.5** (forma prenexa). Toda fórmula de primer orden es equivalente a una de la forma $Q_1 x_1 \cdots Q_n x_n\, \psi$, con cada $Q_i \in \{\forall, \exists\}$ y $\psi$ sin cuantificadores.

**Demostración · [Proposición 7.5](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-prenexa).** Por inducción en la fórmula, ya en forma normal negativa y con las variables ligadas renombradas para que sean distintas entre sí y de las libres. Los átomos y sus negaciones ya son prenexos. Si $\varphi \equiv Q_1 x_1 \cdots \psi_1$ y $\chi \equiv Q'_1 y_1 \cdots \psi_2$, entonces, como ninguna $x_i$ aparece en $\chi$ ni ninguna $y_j$ en $\varphi$, valen $(\forall x\, \alpha) \wedge \beta \equiv \forall x\,(\alpha \wedge \beta)$ y $(\exists x\, \alpha) \wedge \beta \equiv \exists x\,(\alpha \wedge \beta)$ cuando $x$ no está libre en $\beta$, y lo mismo con $\vee$. Aplicándolas una vez por cuantificador, $\varphi \wedge \chi$ y $\varphi \vee \chi$ quedan prenexas. Un cuantificador delante de una prenexa da una prenexa. $\blacksquare$

∎

El paso 5 es el que cambia las reglas. La fórmula $\forall x\, \exists y\, \mathrm{Acusa}(x, y)$ dice que cada vecino acusa a alguien, quizá a uno distinto cada vez. Ese «alguien» es una función de $x$, y Thoralf Skolem propuso en 1920 darle nombre. Se reemplaza $y$ por $g(x)$, con $g$ un símbolo nuevo, y queda $\forall x\, \mathrm{Acusa}(x, g(x))$. Si el $\exists$ no está bajo ningún $\forall$, la función no tiene argumentos y es una **constante de Skolem** (*Skolem constant*).

**Teorema 7.6** (la skolemización preserva la satisfacibilidad). Sea $\varphi = \forall x_1 \cdots \forall x_n\, \exists y\, \psi$ y sea $\varphi' = \forall x_1 \cdots \forall x_n\, \psi[f(x_1, \ldots, x_n)/y]$, con $f$ un símbolo de función que no aparece en $\varphi$. Entonces $\varphi$ es satisfacible si y solo si $\varphi'$ lo es.

**Demostración · [Teorema 7.6](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-skolem).** ($\Leftarrow$) Si $\mathcal{M} \models \varphi'$, para cada $\vec a$ del dominio, $\psi$ se cumple con $y$ igual a $f^{\mathcal{M}}(\vec a)$; ese elemento es testigo del $\exists$, así que $\mathcal{M} \models \varphi$.

($\Rightarrow$) Si $\mathcal{M} \models \varphi$, para cada tupla $\vec a$ el conjunto $W_{\vec a} = \{\, b : \mathcal{M} \models \psi[\vec a, b] \,\}$ no es vacío. Por el axioma de elección hay una función $h$ que elige un $b \in W_{\vec a}$ para cada $\vec a$. La estructura $\mathcal{M}'$, igual a $\mathcal{M}$ pero con $f^{\mathcal{M}'} = h$, satisface $\varphi'$. Como $f$ no aparecía en $\varphi$, darle significado no altera nada más. $\blacksquare$

∎

La skolemización **no** da una fórmula equivalente: $\varphi'$ implica $\varphi$, pero no al revés, porque $\varphi'$ dice además que el testigo es justo $f(\vec x)$. Para refutar basta la equisatisfacibilidad, la misma idea de la transformación de Tseitin del capítulo 2.

*Diagrama: **De una fórmula a cláusulas.** Los seis pasos de arriba abajo, aplicados al dicho de Alma. A la izquierda, el nombre del paso; al centro, la fórmula después de aplicarlo; a la derecha, si conserva la equivalencia (verde) o solo la satisfacibilidad (ámbar). El único paso ámbar es la skolemización, que reemplaza el $\exists x$ por la constante nueva $k$. Abajo, las tres cláusulas que resultan.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#07-diagrama-2))

Hagamos el dicho de Alma del capítulo 4, $\mathrm{Cab}(\mathsf{alma}) \leftrightarrow \exists x\,(\mathrm{Est}(x) \wedge \neg \mathrm{Cab}(x))$. Las dos direcciones se tratan por separado:

- Ida: $\neg \mathrm{Cab}(\mathsf{alma}) \vee \exists x\,(\mathrm{Est}(x) \wedge \neg \mathrm{Cab}(x))$. El $\exists$ no está bajo ningún $\forall$: $x$ pasa a ser una constante nueva, $k$, «el bribón del que habla Alma». Quedan $\{\neg \mathrm{Cab}(\mathsf{alma}), \mathrm{Est}(k)\}$ y $\{\neg \mathrm{Cab}(\mathsf{alma}), \neg \mathrm{Cab}(k)\}$.
- Vuelta: $\neg \exists x\,(\mathrm{Est}(x) \wedge \neg \mathrm{Cab}(x)) \vee \mathrm{Cab}(\mathsf{alma})$, que con la negación adentro es $\forall x\,(\neg \mathrm{Est}(x) \vee \mathrm{Cab}(x) \vee \mathrm{Cab}(\mathsf{alma}))$. No hay nada que skolemizar: la cláusula es $\{\neg \mathrm{Est}(x), \mathrm{Cab}(x), \mathrm{Cab}(\mathsf{alma})\}$.

La regla (A), $\forall x\, \forall y\,(\mathrm{Acusa}(x,y) \to (\mathrm{Cab}(x) \leftrightarrow \neg \mathrm{Cab}(y)))$, da dos cláusulas, y los hechos, cinco unitarias. En forma clausal:

$$
\begin{aligned}
A_1 &= \{\neg \mathrm{Cab}(\mathsf{alma}), \mathrm{Est}(k)\} \qquad A_2 = \{\neg \mathrm{Cab}(\mathsf{alma}), \neg \mathrm{Cab}(k)\}\\
A_3 &= \{\neg \mathrm{Est}(x), \mathrm{Cab}(x), \mathrm{Cab}(\mathsf{alma})\}\\
R_1 &= \{\neg \mathrm{Acusa}(x,y), \neg \mathrm{Cab}(x), \neg \mathrm{Cab}(y)\}\\
R_2 &= \{\neg \mathrm{Acusa}(x,y), \mathrm{Cab}(x), \mathrm{Cab}(y)\}\\
&\mathrm{Est}(\mathsf{alma}),\ \mathrm{Est}(\mathsf{benito}),\ \mathrm{Est}(\mathsf{celia}),\ \mathrm{Acusa}(\mathsf{benito}, \mathsf{alma}),\ \mathrm{Acusa}(\mathsf{celia}, \mathsf{benito})
\end{aligned}\tag{7.2}
$$

$R_1$ dice «si $x$ acusa a $y$, no son los dos caballeros» y $R_2$, «si $x$ acusa a $y$, no son los dos bribones». Los hechos $\mathrm{Est}$ salen del axioma de la estación del capítulo 4, sin su parte con igualdad.

## El teorema de Herbrand

Las cláusulas de primer orden tienen variables, y la resolución proposicional no sabe qué hacer con ellas. La primera idea, de Jacques Herbrand en su tesis de 1930, es reemplazarlas por todos los términos posibles y caer de nuevo en el caso proposicional.

**Definición 7.7** (universo y base de Herbrand). Sea $S$ un conjunto de cláusulas. El **universo de Herbrand** (*Herbrand universe*) $H_S$ es el conjunto de todos los términos sin variables que se arman con las constantes y funciones de $S$ (si $S$ no tiene constantes, se agrega una). Una **instancia base** (*ground instance*) de una cláusula es el resultado de sustituir todas sus variables por términos de $H_S$. Una **estructura de Herbrand** (*Herbrand structure*) tiene a $H_S$ como dominio y cada término se interpreta como sí mismo; solo falta decir qué átomos base son verdaderos.

Para el acertijo, $H_S = \{\mathsf{alma}, \mathsf{benito}, \mathsf{celia}, k\}$: cuatro términos, porque no hay símbolos de función. Si agregamos la ronda de la junta del capítulo 4, con la función $\mathrm{der}$, el universo se vuelve infinito: $\mathsf{alma}$, $\mathrm{der}(\mathsf{alma})$, $\mathrm{der}(\mathrm{der}(\mathsf{alma}))$, y así sin fin.

*Diagrama: **El universo de Herbrand.** A la izquierda, el del acertijo: cuatro términos, las tres constantes y la constante de Skolem $k$. A la derecha, el de la ronda de la junta: un árbol que empieza en $\mathsf{alma}$ y crece aplicando $\mathrm{der}$ una y otra vez, sin terminar. Abajo, una cláusula con variables, $R_2$, y tres de sus instancias base: la que usa la refutación aparece en azul.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#07-diagrama-3))

**Teorema 7.8** (Herbrand). Un conjunto $S$ de cláusulas es insatisfacible si y solo si algún conjunto finito de instancias base de cláusulas de $S$ es insatisfacible como conjunto de cláusulas proposicionales (cada átomo base, una variable).

**Demostración · [Teorema 7.8](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-herbrand).** ($\Leftarrow$) Cada instancia base es consecuencia de su cláusula, porque las variables de una cláusula se leen universales. Si un modelo satisficiera $S$, satisfaría todas las instancias, y estas no tendrían un subconjunto insatisfacible.

($\Rightarrow$) Supongamos que todo conjunto finito de instancias base es satisfacible. Por la compacidad proposicional (capítulo 6), el conjunto $G$ de **todas** las instancias base es satisfacible: hay una valuación $v$ de los átomos base que las hace verdaderas. Definimos la estructura de Herbrand $\mathcal{H}$ en la que un átomo base es verdadero si y solo si $v$ lo hace verdadero. Sea $C$ una cláusula de $S$ con variables $\vec x$. En $\mathcal{H}$, el dominio es $H_S$ y cada término se interpreta como sí mismo, así que asignar a $\vec x$ los términos $\vec t$ hace que $C$ valga lo mismo que su instancia $C[\vec t/\vec x]$, que $v$ satisface. Entonces $\mathcal{H} \models \forall \vec x\, C$ para cada $C \in S$, y $S$ es satisfacible. $\blacksquare$

∎

El teorema da un procedimiento: generar instancias base cada vez más grandes y probar cada lote con un método proposicional. Paul Gilmore lo programó en 1960. Para el acertijo bastan cinco instancias:

$$
A_3[\mathsf{alma}/x], \quad R_2[\mathsf{celia}/x, \mathsf{benito}/y], \quad R_1[\mathsf{benito}/x, \mathsf{alma}/y],
$$

más los hechos $\mathrm{Est}(\mathsf{alma})$, $\mathrm{Acusa}(\mathsf{celia}, \mathsf{benito})$ y $\mathrm{Acusa}(\mathsf{benito}, \mathsf{alma})$, y la negación de lo que se quiere probar, $\neg \mathrm{Cab}(\mathsf{celia})$. El problema es encontrarlas: con un símbolo de función el universo es infinito, y generar a ciegas se vuelve inútil muy pronto. Hace falta elegir las instancias **mientras** se resuelve, y para eso está la unificación.

## Unificación y el unificador más general de Robinson (1965)

Para resolver $\neg \mathrm{Cab}(\mathsf{celia})$ con $R_2 = \{\neg \mathrm{Acusa}(x, y), \mathrm{Cab}(x), \mathrm{Cab}(y)\}$ no hay que probar instancias al azar: basta preguntar qué valor de $x$ hace iguales $\mathrm{Cab}(x)$ y $\mathrm{Cab}(\mathsf{celia})$. La respuesta, $x := \mathsf{celia}$, es un **unificador** (*unifier*).

> **Imagínalo así.** Dos formularios con casilleros en blanco: uno dice «Acusa( \_\_ , alma)» y el otro «Acusa(benito, \_\_ )». Unificarlos es llenar los casilleros en blanco de los dos con lo mínimo necesario para que queden idénticos: «benito» en el primero y «alma» en el segundo. Llenar de más también los iguala, pero quita generalidad.

Una **sustitución** (*substitution*) $\sigma = \{x_1 \mapsto t_1, \ldots, x_n \mapsto t_n\}$ reemplaza a la vez cada variable $x_i$ por el término $t_i$; $t\sigma$ es el resultado de aplicarla a $t$. La **composición** $\sigma\theta$ aplica primero $\sigma$ y después $\theta$.

**Definición 7.9** (unificador más general). Un **unificador** de las ecuaciones $s_1 \doteq t_1, \ldots, s_n \doteq t_n$ es una sustitución $\sigma$ con $s_i\sigma = t_i\sigma$ para todo $i$. Un unificador $\sigma$ es **más general** (*most general unifier*, mgu) si todo unificador $\theta$ se escribe como $\theta = \sigma\lambda$ para alguna sustitución $\lambda$.

Para $\mathrm{Acusa}(x, \mathsf{alma}) \doteq \mathrm{Acusa}(\mathsf{benito}, y)$, el mgu es $\{x \mapsto \mathsf{benito}, y \mapsto \mathsf{alma}\}$. Para $\mathrm{Cab}(x) \doteq \mathrm{Cab}(y)$, $\{x \mapsto \mathsf{alma}, y \mapsto \mathsf{alma}\}$ es un unificador, pero no el más general: $\{x \mapsto y\}$ lo es, y el primero se obtiene de él componiendo con $\{y \mapsto \mathsf{alma}\}$.

John Alan Robinson publicó en 1965 el primer algoritmo de unificación, junto con la regla de resolución. Esta es la versión de Alberto Martelli y Ugo Montanari (1982), que aplica a un conjunto de ecuaciones la primera regla que corresponda hasta que ninguna se aplique:

1. **Borrar** (*delete*): $t \doteq t$ se quita.
2. **Descomponer** (*decompose*): $f(s_1, \ldots, s_n) \doteq f(t_1, \ldots, t_n)$ se reemplaza por $s_1 \doteq t_1, \ldots, s_n \doteq t_n$.
3. **Choque** (*conflict*): $f(\ldots) \doteq g(\ldots)$ con $f \neq g$, o con distinta aridad: **falla**.
4. **Orientar** (*swap*): $t \doteq x$, con $t$ que no es variable, pasa a $x \doteq t$.
5. **Eliminar** (*eliminate*): $x \doteq t$, con $x$ que no aparece en $t$ y sí en otras ecuaciones: se aplica $\{x \mapsto t\}$ a todas las demás.
6. **Prueba de ocurrencia** (*occurs check*): $x \doteq t$ con $x$ dentro de $t$ y $t \neq x$: **falla**.

Si no falla, termina en un conjunto **resuelto** $\{x_1 \doteq t_1, \ldots, x_n \doteq t_n\}$, con variables $x_i$ distintas que no aparecen en ningún $t_j$, y ese conjunto, leído como sustitución, es el mgu.

*Diagrama: **El algoritmo de unificación, paso a paso.** A la izquierda, el bucle: tomar una ecuación, preguntar de qué forma es y aplicar la regla que corresponde; las dos salidas rojas son las fallas (choque de símbolos y prueba de ocurrencia) y la verde es el conjunto resuelto. A la derecha, dos corridas: $\mathrm{Acusa}(x, \mathsf{alma}) \doteq \mathrm{Acusa}(\mathsf{benito}, y)$ termina en $\{x \mapsto \mathsf{benito}, y \mapsto \mathsf{alma}\}$ después de descomponer; $f(x, g(x)) \doteq f(g(y), y)$ falla en la prueba de ocurrencia, porque pediría $y = g(g(y))$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#07-diagrama-4))

**Teorema 7.10** (corrección del algoritmo de unificación). Para todo conjunto finito de ecuaciones $E$, el algoritmo termina. Si $E$ tiene unificador, termina en un conjunto resuelto que es un mgu de $E$; si no lo tiene, falla.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-unificacion).** **Invariante.** Cada regla que no falla conserva el conjunto de unificadores. Para borrar, descomponer y orientar es inmediato: $f(\vec s)\theta = f(\vec t)\theta$ si y solo si $s_i\theta = t_i\theta$ para cada $i$. Para eliminar: si $\theta$ unifica $x \doteq t$, entonces $x\theta = t\theta$, y aplicar primero $\{x \mapsto t\}$ no cambia lo que $\theta$ hace con las demás ecuaciones; la recíproca es igual.

**Las fallas son legítimas.** Ninguna sustitución hace iguales dos términos que empiezan con símbolos distintos. Si $x$ aparece estrictamente dentro de $t$, el término $t\theta$ es más largo que $x\theta$ para toda $\theta$, y no pueden ser iguales.

**Terminación.** A cada conjunto le asignamos la terna $(n_1, n_2, n_3)$: $n_1$ es el número de variables que no están **resueltas** (una variable está resuelta si aparece una sola vez, como lado izquierdo de una ecuación $x \doteq t$ con $x$ fuera de $t$); $n_2$, el total de símbolos de los lados izquierdos y derechos; $n_3$, el número de ecuaciones de la forma $t \doteq x$ con $t$ que no es variable. Eliminar resuelve una variable y no crea variables nuevas: baja $n_1$. Borrar y descomponer no aumentan $n_1$ y bajan $n_2$. Orientar no cambia $n_1$ ni $n_2$ y baja $n_3$. En el orden lexicográfico la terna siempre baja, y ese orden no tiene cadenas descendentes infinitas.

**Resultado.** Si ninguna regla se aplica y no hubo falla, el conjunto está resuelto, y su sustitución $\sigma$ lo unifica. Si $\theta$ es otro unificador, como $x_i\theta = t_i\theta$ para cada ecuación, se cumple $\theta = \sigma\theta$, así que $\sigma$ es más general. Por el invariante, eso vale para el $E$ original. $\blacksquare$

∎

La prueba de ocurrencia cuesta: hay que recorrer $t$ cada vez. Prolog, por velocidad, **no la hace** por omisión: en SWI-Prolog, `X = f(X)` tiene éxito y crea un término cíclico; el estándar ISO ofrece `unify_with_occurs_check/2`. Mike Paterson y Mark Wegman publicaron en 1978 un algoritmo de tiempo lineal.

> **Laboratorio interactivo: El unificador paso a paso: escribe dos términos y mira las sustituciones, o la falla por la prueba de ocurrencia**
>
> Escribe dos términos o elige un ejemplo. Las variables empiezan con mayúscula, como en Prolog: `X`, `Y`, `Z`; las constantes y funciones, con minúscula. Pulsa «Paso» y mira qué regla se aplica y cómo cambia el conjunto de ecuaciones. Prueba `f(X, g(X))` con `f(g(Y), Y)` y apaga la prueba de ocurrencia: el laboratorio muestra la ligadura cíclica que dejaría Prolog.
>
> Las variables empiezan con mayúscula, como en Prolog (X, Y, Z, W); las constantes y funciones, con minúscula. Cada paso aplica la primera regla que corresponda a la primera ecuación pendiente.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#07-lab-2

## Resolución de primer orden y sus estrategias

Con la unificación, la regla se levanta a primer orden. Antes de resolver, se renombran las variables para que las dos cláusulas no compartan ninguna.

**Definición 7.11** (resolución binaria y factorización). Sean $C_1 = C \cup \{L_1\}$ y $C_2 = D \cup \{\neg L_2\}$ cláusulas sin variables en común, con $L_1$ y $L_2$ átomos unificables y mgu $\sigma$. Su **resolvente** es $(C \cup D)\sigma$. Si dos literales $L, L'$ de una misma cláusula $C$ tienen mgu $\sigma$, la cláusula $C\sigma$ es un **factor** (*factor*) de $C$.

La factorización hace falta. Con $\{P(x), P(y)\}$ y $\{\neg P(u), \neg P(v)\}$, que juntas son insatisfacibles, toda resolvente binaria tiene dos literales, y nunca se llega a $\square$ sin antes fundir los dos literales de una cláusula en uno.

**Lema 7.12** (levantamiento). Si $C'_1$ y $C'_2$ son instancias base de $C_1$ y $C_2$, y $R'$ es una resolvente proposicional de $C'_1$ y $C'_2$, entonces hay una resolvente $R$ de factores de $C_1$ y $C_2$ tal que $R'$ es una instancia de $R$.

**Demostración · [Lema 7.12](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-levantamiento).** Sean $C'_i = C_i\theta_i$ y sea $L$ el átomo base sobre el que se resuelve. Como $C_1$ y $C_2$ no comparten variables, $\theta = \theta_1 \cup \theta_2$ es una sola sustitución. Los literales de $C_1$ que $\theta$ manda a $L$ tienen a $\theta$ como unificador, así que tienen un mgu, y factorizar con él los funde en uno, $L_1$; lo mismo con los de $C_2$ que van a $\neg L$, fundidos en $\neg L_2$. Ahora $L_1\theta = L_2\theta = L$: $\theta$ unifica $L_1$ y $L_2$, que tienen un mgu $\sigma$ con $\theta = \sigma\lambda$. La resolvente $R$ sobre $L_1$ y $L_2$ cumple $R\lambda = R'$, porque $\theta$ quita exactamente los literales que se resuelven y deja los demás como en $R'$. $\blacksquare$

∎

**Teorema 7.13** (Robinson, 1965). Un conjunto $S$ de cláusulas de primer orden es insatisfacible si y solo si $\square$ se deriva de $S$ con resolución binaria y factorización.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-robinson).** La corrección es la del caso proposicional: cada resolvente y cada factor son consecuencia de sus padres. Para la completitud, si $S$ es insatisfacible, por Herbrand ([Teorema 7.8](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-herbrand)) hay un conjunto finito de instancias base insatisfacible, y por [Teorema 7.4](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-completitud) hay una refutación proposicional desde ellas. Con el lema de levantamiento, paso a paso desde las hojas, cada cláusula de esa refutación es instancia de una cláusula derivable desde $S$. La última es $\square$, y la única cláusula que tiene a $\square$ como instancia es $\square$. $\blacksquare$

∎

Ahora sí, la refutación de primer orden de «Celia es caballero». Agregamos $\neg \mathrm{Cab}(\mathsf{celia})$ a las cláusulas de la ecuación [(7.2)](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#eq:c7-clausal):

1. $\neg \mathrm{Cab}(\mathsf{celia})$ con $R_2$, mgu $\{x \mapsto \mathsf{celia}\}$: $\{\neg \mathrm{Acusa}(\mathsf{celia}, y), \mathrm{Cab}(y)\}$.
2. Con $\mathrm{Acusa}(\mathsf{celia}, \mathsf{benito})$, mgu $\{y \mapsto \mathsf{benito}\}$: $\{\mathrm{Cab}(\mathsf{benito})\}$.
3. Con $R_1$ (renombrada), mgu $\{x \mapsto \mathsf{benito}\}$: $\{\neg \mathrm{Acusa}(\mathsf{benito}, y), \neg \mathrm{Cab}(y)\}$.
4. Con $\mathrm{Acusa}(\mathsf{benito}, \mathsf{alma})$: $\{\neg \mathrm{Cab}(\mathsf{alma})\}$.
5. Aparte, $A_3$ con $\mathrm{Est}(\mathsf{alma})$, mgu $\{x \mapsto \mathsf{alma}\}$: $\{\mathrm{Cab}(\mathsf{alma}), \mathrm{Cab}(\mathsf{alma})\}$, que como conjunto ya es $\{\mathrm{Cab}(\mathsf{alma})\}$: la factorización trivial.
6. Los pasos 4 y 5 dan $\square$.

$A_1$ y $A_2$, con la constante $k$, no se usaron: no hace falta saber quién es el bribón del que habla Alma.

*Diagrama: **La refutación de primer orden.** El árbol de la refutación de $\neg \mathrm{Cab}(\mathsf{celia})$, de arriba abajo. Cada resolvente lleva al costado, en morado, el unificador que la hizo posible. La rama de la izquierda sigue las acusaciones, de Celia a Benito y de Benito a Alma; la de la derecha deduce, desde el dicho de Alma, que ella es caballero. Las dos se encuentran en $\square$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#07-diagrama-5))

La resolución de primer orden es completa, pero no decide: si $S$ es satisfacible, la saturación puede no terminar nunca, porque el universo de Herbrand es infinito. Por el teorema de Church y Turing del capítulo 6, ningún método puede decidir la validez en primer orden; la demostración está en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html). Lo que queda es buscar bien, y las **estrategias** (*strategies*) recortan la búsqueda sin perder completitud:

- **Conjunto de soporte** (*set of support*), de Larry Wos, George Robinson y Daniel Carson (1965): toda resolución usa al menos una cláusula que viene de la negación de lo que se quiere probar. Si los axiomas son consistentes, sigue siendo completa.
- **Preferencia unitaria** (*unit preference*): primero las cláusulas unitarias.
- **Resolución lineal** (*linear resolution*): cada paso usa la resolvente anterior. Su versión para cláusulas de Horn, la resolución SLD, es el motor de Prolog del capítulo 8.
- **Resolución ordenada** (*ordered resolution*): solo sobre el literal mayor de cada cláusula, según un orden fijo.
- **Subsunción** (*subsumption*): se borra toda cláusula que otra más general ya implica.

Demostradores como Vampire, E y Prover9 combinan estas estrategias con la **superposición** (*superposition*), una regla para la igualdad, y compiten cada año en la CASC sobre la biblioteca de problemas TPTP.

> **Un caso real.** En la década de 1930, Herbert Robbins propuso tres ecuaciones y preguntó si alcanzaban para definir el álgebra de Boole. Durante sesenta años nadie lo resolvió. En 1996, William McCune, del Laboratorio Nacional Argonne, dejó corriendo EQP, un demostrador de la familia de la resolución para ecuaciones, y tras unos ocho días encontró la demostración: toda álgebra de Robbins es booleana. Los matemáticos la revisaron a mano y la confirmaron: fue uno de los primeros problemas abiertos resueltos por un demostrador automático.

> **En la práctica.** **Martillos para asistentes de demostración.** Quien formaliza matemática en Isabelle, un asistente de demostración como los del capítulo 13, puede escribir `sledgehammer` en cualquier meta pendiente. La herramienta traduce la meta y cientos de lemas a primer orden, los manda a demostradores como Vampire y E, y, si alguno encuentra una refutación, la reconstruye dentro de Isabelle para que el núcleo la verifique. La resolución busca y el asistente pone la garantía: es lo que hoy se llama un **martillo** (*hammer*).

## Ejercicios

**Ejercicio 7.1** ★☆☆. Escribe el conjunto de cláusulas de la variante del acertijo en la que Celia dice «Alma miente» en lugar de «Benito miente», y decide por resolución si Celia es caballero.

**Pista.** El dicho de Celia ahora es $c \leftrightarrow \neg a$. Usa $\{a\}$, que no cambia.

**Solución.** Celia aporta $\{\neg c, \neg a\}$ y $\{a, c\}$. Con $\{a\}$ y $\{\neg c, \neg a\}$ sale $\{\neg c\}$: Celia es bribona. Para confirmar que no es caballero, agrega $\{c\}$ y resuelve con $\{\neg c\}$: $\square$.

**Ejercicio 7.2** ★★☆. Calcula, con las reglas de Martelli y Montanari, el mgu de $g(x, f(y), y) \doteq g(f(z), f(f(w)), z)$, o explica por qué falla.

**Pista.** Descompón primero; después elimina $x$ y orienta lo que haga falta.

**Solución.** Descomponer da $x \doteq f(z)$, $f(y) \doteq f(f(w))$ e $y \doteq z$. La segunda se descompone en $y \doteq f(w)$. Eliminar $y$ con $y \doteq f(w)$ cambia la tercera a $f(w) \doteq z$, que se orienta como $z \doteq f(w)$; eliminar $z$ cambia la primera a $x \doteq f(f(w))$. El mgu es $\{x \mapsto f(f(w)), y \mapsto f(w), z \mapsto f(w)\}$.

**Ejercicio 7.3** ★★★. Demuestra que la resolución proposicional sin tautologías sigue siendo completa por refutación: si $S$ es insatisfacible, hay una refutación en la que ninguna cláusula contiene a la vez $p$ y $\neg p$.

**Pista.** Revisa la demostración de [Teorema 7.4](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html#c7-completitud): ¿alguna vez necesita una resolvente tautológica?

**Solución.** Por inducción, como en el teorema. Si una refutación de $S|_p$ usa solo cláusulas no tautológicas, al devolver $\neg p$ a las cláusulas que lo perdieron, ninguna se vuelve tautología: una cláusula de $S|_p$ no contiene $p$ (las que lo contenían se borraron), así que agregarle $\neg p$ no crea un par opuesto. Lo mismo para $S|_{\neg p}$, y el último paso resuelve $\{p\}$ con $\{\neg p\}$.

## La idea clave

La resolución tiene una sola regla: de $C \cup \{p\}$ y $D \cup \{\neg p\}$ se deduce $C \cup D$. Sirve para refutar: un conjunto finito de cláusulas es insatisfacible si y solo si la saturación produce la cláusula vacía. En primer orden, la skolemización lleva las fórmulas a cláusulas conservando la satisfacibilidad, Herbrand reduce todo a un conjunto finito de instancias base y la unificación las elige sobre la marcha, con el unificador más general. Así se demostró, sin ingenio, que Celia es caballero. Para demostrar algo, se niega y se busca la contradicción con una sola regla.

## Pruébate

### Pruébate

- **¿Cuál es la resolvente de $\{a, \neg b, c\}$ y $\{b, \neg c\}$?**
  Respuesta: Hay dos posibles: sobre $b$ da $\{a, c, \neg c\}$ y sobre $c$ da $\{a, \neg b, b\}$. Las dos son tautologías. Resolver sobre $b$ y $c$ a la vez no vale: daría $\{a\}$, que no es consecuencia.
- **¿Por qué el dicho de Alma produce la cláusula $\{a\}$?**
  Respuesta: Porque la dirección $(\neg a \vee \neg b \vee \neg c) \to a$ equivale a $(a \wedge b \wedge c) \vee a$, cuya forma normal conjuntiva es $\{a\}, \{a, b\}, \{a, c\}$, y las dos últimas están subsumidas por $\{a\}$. Un bribón no puede decir una verdad.
- **¿Qué conserva la skolemización y qué no?**
  Respuesta: Conserva la satisfacibilidad, no la equivalencia: la skolemizada implica la original, pero no al revés.
- **¿Por qué falla la unificación de $x$ con $f(x)$?**
  Respuesta: Por la prueba de ocurrencia: $f(x)\theta$ siempre es más largo que $x\theta$.
- **¿La resolución de primer orden decide si una fórmula es válida?**
  Respuesta: No. Es completa por refutación (si hay contradicción, la encuentra), pero si el conjunto es satisfacible puede no terminar. Por Church y Turing, ningún método decide la validez en primer orden.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la paramodulación y por qué la igualdad necesita una regla propia en los demostradores?
   Pista: busca «paramodulation Robinson Wos 1969 equality».
2. ¿Qué es la eliminación de variables de Davis y Putnam de 1960 y por qué consumía tanta memoria?
   Pista: busca «Davis-Putnam procedure variable elimination memory».
3. ¿Qué es el método de tableaux y en qué se diferencia de la resolución?
   Pista: busca «analytic tableaux Smullyan».
4. ¿Qué es la unificación de orden superior y por qué es indecidible?
   Pista: busca «higher-order unification undecidable Huet Goldfarb».

## Para saber más

### Para saber más

- [Resolution (logic)](https://en.wikipedia.org/wiki/Resolution_(logic)) · la regla y la forma clausal, en inglés
- [Unification (computer science)](https://en.wikipedia.org/wiki/Unification_(computer_science)) · el algoritmo de Martelli y Montanari, en inglés
- [The TPTP Problem Library](https://www.tptp.org/) · los problemas y la competencia CASC, en inglés
- [Vampire](https://vprover.github.io/) · uno de los demostradores que más veces ha ganado la CASC, en inglés
- [Logic and Proof](https://leanprover-community.github.io/logic_and_proof/) · el libro abierto de Avigad, Lewis y van Doorn, en inglés
