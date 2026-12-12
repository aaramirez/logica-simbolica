---
titulo: "Lógica modal y lógica temporal"
curso: "Lógica simbólica"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Lógica modal y lógica temporal

*«Es posible que llueva», «Alma sabe que Benito miente», «el semáforo siempre vuelve a ponerse verde»: ninguna de estas frases se deja escribir con los conectivos de siempre, porque su verdad depende de otros escenarios, de lo que alguien sabe o del instante en que se mira. Este capítulo agrega a la lógica los operadores que hablan de eso, les da una semántica con mundos posibles y la convierte en el idioma con que se especifica cómo debe comportarse un sistema que cambia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html.

El material de Computación está en proceso de curado: puede tener errores.

## Necesario y posible: los operadores □ y ◇

La lógica de los capítulos anteriores habla de un solo escenario: una valuación, o una estructura, y en ella cada fórmula es verdadera o falsa. Pero muchas frases comparan escenarios. «Es posible que Benito sea caballero» no dice que lo sea; dice que hay alguna manera de que las cosas sean en la que lo es. «Necesariamente, si Alma es caballero, dice la verdad» dice que eso pasa en todas las maneras posibles. Estas frases se llaman **modales** (*modal*), porque califican el modo en que algo es verdadero.

> **Imagínalo así.** Piensa en el plan de un viaje con varias rutas. «Es posible llegar antes de las ocho» quiere decir que alguna de las rutas que puedes tomar desde aquí llega a tiempo. «Es seguro que llego antes de las ocho» quiere decir que todas llegan a tiempo. La respuesta depende de dónde estás ahora: desde otra esquina, las rutas que puedes tomar son otras. La lógica modal formaliza exactamente eso: desde cada punto, un conjunto de alternativas, y dos maneras de cuantificar sobre ellas.

La **lógica modal** (*modal logic*) agrega a la lógica proposicional dos operadores: $\Box\varphi$, «necesariamente $\varphi$», y $\Diamond\varphi$, «posiblemente $\varphi$». Son duales, igual que $\forall$ y $\exists$:

$$
\Diamond\varphi \;\equiv\; \lnot\Box\lnot\varphi, \qquad \Box\varphi \;\equiv\; \lnot\Diamond\lnot\varphi.\tag{11.1}
$$

La idea es antigua: Aristóteles discutió si «mañana habrá una batalla naval» es hoy verdadera, falsa o solo posible. La versión formal moderna empieza con Clarence Irving Lewis, que entre 1912 y 1918 propuso la implicación estricta, $\Box(p \rightarrow q)$, para corregir lo que veía como paradojas de la implicación material, y que en 1932, con Cooper Langford, publicó los sistemas S1 a S5. Durante tres décadas hubo axiomas sin una semántica clara, hasta que llegaron los mundos posibles.

Lo poderoso del lenguaje es que el mismo par de operadores admite lecturas muy distintas:

- **Alética** (*alethic*): $\Box$ es «necesariamente», $\Diamond$ es «posiblemente».
- **Epistémica** (*epistemic*): $\Box_i\varphi$ es «el agente $i$ sabe que $\varphi$», y se escribe $K_i\varphi$.
- **Deóntica** (*deontic*): $\Box\varphi$ es «es obligatorio que $\varphi$», y $\Diamond\varphi$, «está permitido».
- **Temporal** (*temporal*): $\Box\varphi$ es «siempre, de ahora en adelante», y $\Diamond\varphi$, «alguna vez en el futuro».
- **Dinámica** (*dynamic*): $[\alpha]\varphi$ es «después de toda ejecución del programa $\alpha$, $\varphi$».

**Definición 11.1** (fórmulas modales). Sea $\mathrm{Prop}$ un conjunto de variables proposicionales. Las fórmulas de la lógica modal básica son las generadas por

$$
\varphi ::= p \mid \bot \mid \lnot\varphi \mid \varphi \land \varphi \mid \varphi \lor \varphi \mid \varphi \rightarrow \varphi \mid \Box\varphi \mid \Diamond\varphi, \qquad p \in \mathrm{Prop}.
$$

Como en el capítulo 1, la sintaxis va primero y sola. Lo que $\Box$ significa lo dice la semántica.

## La semántica de Kripke: mundos y accesibilidad

En 1959, con dieciocho años, Saul Kripke publicó un teorema de completitud para la lógica modal, y en 1963 la semántica que lleva su nombre. Ideas parecidas aparecen en esos mismos años en trabajos de Stig Kanger, Jaakko Hintikka y Arthur Prior, pero la formulación que se impuso es la de Kripke.

**Definición 11.2** (marco y modelo de Kripke). Un **marco de Kripke** (*Kripke frame*) es un par $\mathcal{F} = (W, R)$, con $W$ un conjunto no vacío de **mundos** (*worlds*) y $R \subseteq W \times W$ la **relación de accesibilidad** (*accessibility relation*). Un **modelo de Kripke** es $\mathcal{M} = (W, R, V)$, con $V : \mathrm{Prop} \to \mathcal{P}(W)$ una **valuación** que dice en qué mundos es verdadera cada variable. La verdad en un mundo $w$ se define por recursión:

$$
\mathcal{M}, w \models p \iff w \in V(p),
$$

$$
\mathcal{M}, w \models \Box\varphi \iff \text{para todo } v \text{ con } wRv,\ \mathcal{M}, v \models \varphi,
$$

$$
\mathcal{M}, w \models \Diamond\varphi \iff \text{existe } v \text{ con } wRv \text{ y } \mathcal{M}, v \models \varphi,
$$

y los conectivos se evalúan en el mismo mundo, como en el capítulo 1.

$\Box$ es un $\forall$ sobre los mundos accesibles y $\Diamond$ es un $\exists$; de ahí sale la dualidad [(11.1)](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#eq:dualidad). Una consecuencia que sorprende al principio: en un mundo **sin** sucesores, $\Box\varphi$ es verdadera para cualquier $\varphi$ (no hay nada que la refute) y $\Diamond\varphi$ es falsa. Es el mismo fenómeno de «todos los elementos del conjunto vacío son rojos».

*Diagrama: **Un modelo de Kripke con tres mundos.** Cada círculo es un mundo, con las variables verdaderas adentro; cada flecha es un par de la relación de accesibilidad. Debajo de cada mundo se ve el valor de $\Box p$ y de $\Diamond p$ en ese mundo: para $\Box p$ se miran todas las flechas que salen y para $\Diamond p$ basta una. El mundo $w_3$ no tiene flechas salientes, así que en él $\Box p$ es verdadera y $\Diamond p$ es falsa.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#11-diagrama-1))

Una fórmula puede ser verdadera en un mundo, en un modelo (en todos sus mundos) o en un marco (en todos los modelos que se arman sobre él, con cualquier valuación). La última noción es la que interesa para los axiomas.

**Definición 11.3** (validez en un marco). $\varphi$ es **válida en el marco** $\mathcal{F} = (W, R)$, y se escribe $\mathcal{F} \models \varphi$, si $(W, R, V), w \models \varphi$ para toda valuación $V$ y todo mundo $w \in W$. Es válida en una clase de marcos si lo es en cada uno.

> **Laboratorio interactivo: El editor de Kripke: dibuja mundos y flechas y evalúa □ y ◇ en cada mundo**
>
> Toca un mundo para elegirlo y toca otro para agregar o quitar la flecha hacia él; con los botones de abajo cambias qué variables son verdaderas en el mundo elegido. Elige una fórmula y mira su valor en cada mundo. El panel de la derecha dice qué propiedades tiene la relación (reflexiva, transitiva, simétrica) y qué axiomas valen en el marco. Prueba quitar un lazo de un mundo y mira qué pasa con $\Box p \rightarrow p$.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#11-lab-1

## Los sistemas K, T, S4 y S5 y las propiedades de la accesibilidad

Hay una fórmula que vale en todos los marcos, sin importar la relación, y es la base de todos los sistemas modales normales.

**Proposición 11.4** (el axioma K). Para todo marco $\mathcal{F}$, $\mathcal{F} \models \Box(p \rightarrow q) \rightarrow (\Box p \rightarrow \Box q)$. Además, si $\mathcal{F} \models \varphi$, entonces $\mathcal{F} \models \Box\varphi$.

**Demostración · [Proposición 11.4](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#prop-k).** Sea $w$ un mundo de un modelo sobre $\mathcal{F}$ donde valen $\Box(p \rightarrow q)$ y $\Box p$. Para cada $v$ con $wRv$ valen $p \rightarrow q$ y $p$, y por *modus ponens* vale $q$. Como $v$ es cualquiera, vale $\Box q$ en $w$. Para la segunda parte, si $\varphi$ vale en todos los mundos de todos los modelos sobre $\mathcal{F}$, vale en particular en todos los $v$ accesibles desde cualquier $w$, así que $\Box\varphi$ vale en todo $w$.

∎

El **sistema K** (por Kripke) es la lógica proposicional más el axioma K, *modus ponens* y la **regla de necesitación** (*necessitation*): de $\vdash \varphi$ se infiere $\vdash \Box\varphi$. La proposición dice que K es correcto respecto de todos los marcos, y también es completo: una fórmula es un teorema de K si y solo si es válida en todos los marcos de Kripke. Otros axiomas, en cambio, valen solo en algunos marcos, y la sorpresa de la semántica de Kripke es que cada uno corresponde a una propiedad elemental de la relación.

**Teorema 11.5** (correspondencia). Para todo marco $\mathcal{F} = (W, R)$:

1. $\mathcal{F} \models \Box p \rightarrow p$ (axioma **T**) si y solo si $R$ es reflexiva.
2. $\mathcal{F} \models \Box p \rightarrow \Box\Box p$ (axioma **4**) si y solo si $R$ es transitiva.
3. $\mathcal{F} \models p \rightarrow \Box\Diamond p$ (axioma **B**) si y solo si $R$ es simétrica.

**Demostración · [Teorema 11.5](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#teo-correspondencia).** *1, hacia la izquierda.* Si $R$ es reflexiva y $\Box p$ vale en $w$, como $wRw$, vale $p$ en $w$.

*1, hacia la derecha.* Supongamos que $R$ no es reflexiva: hay $w$ con $\lnot wRw$. Tomemos la valuación $V(p) = \{v : wRv\}$. Entonces $\Box p$ vale en $w$ (todo sucesor de $w$ está en $V(p)$) y $p$ no vale en $w$ (porque $w \notin V(p)$). La fórmula falla en $w$, así que no es válida en el marco.

*2, hacia la izquierda.* Si $R$ es transitiva y $\Box p$ vale en $w$, sean $wRv$ y $vRu$. Por transitividad $wRu$, así que $p$ vale en $u$. Luego $\Box p$ vale en cada $v$ accesible, y $\Box\Box p$ vale en $w$.

*2, hacia la derecha.* Si hay $wRv$, $vRu$ y $\lnot wRu$, la valuación $V(p) = \{x : wRx\}$ hace verdadera $\Box p$ en $w$ y falsa $p$ en $u$, así que $\Box p$ es falsa en $v$ y $\Box\Box p$ es falsa en $w$.

*3, hacia la izquierda.* Si $R$ es simétrica, $p$ vale en $w$ y $wRv$, entonces $vRw$, y $w$ es un sucesor de $v$ donde vale $p$: $\Diamond p$ vale en $v$. Luego $\Box\Diamond p$ vale en $w$.

*3, hacia la derecha.* Si hay $wRv$ con $\lnot vRw$, la valuación $V(p) = \{w\}$ hace verdadera $p$ en $w$; en $v$, ningún sucesor es $w$, así que $\Diamond p$ es falsa en $v$ y $\Box\Diamond p$ es falsa en $w$.

∎

La técnica de las demostraciones hacia la derecha merece atención: cuando la propiedad falla, se elige la valuación «mínima» que hace verdadera la hipótesis, y la conclusión cae sola. Con el mismo método se prueba que el axioma **D**, $\Box p \rightarrow \Diamond p$, corresponde a la **serialidad** (todo mundo tiene al menos un sucesor) y el axioma **5**, $\Diamond p \rightarrow \Box\Diamond p$, a la propiedad **euclidiana** ($wRv$ y $wRu$ implican $vRu$).

Con esos axiomas se arman los sistemas clásicos, cada uno correcto y completo respecto de su clase de marcos:

| Sistema | Axiomas | Marcos | Lectura típica |
|---|---|---|---|
| K | K | todos | la base común |
| D | K + D | seriales | obligación: lo obligatorio es posible |
| T | K + T | reflexivos | necesidad: lo necesario es verdad |
| S4 | K + T + 4 | reflexivos y transitivos | demostrabilidad, tiempo «desde ahora» |
| S5 | K + T + 5 | de equivalencia | conocimiento ideal |

En S5 la relación es reflexiva y euclidiana, y eso equivale a ser una relación de equivalencia: los mundos se parten en clases, y dentro de cada clase todos ven a todos. Es el modelo natural del conocimiento: un agente no distingue entre los mundos de su clase.

*Diagrama: **Cinco axiomas, cinco propiedades.** Cada fila une un axioma con la propiedad de la relación que lo hace válido y con un marco mínimo donde **falla** si se quita la propiedad. Abajo, la escalera de sistemas: K ⊂ T ⊂ S4 ⊂ S5, donde cada paso agrega un axioma y restringe la clase de marcos.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#11-diagrama-2))

### Práctica (en la terminal): Z3 busca el marco que refuta un axioma

Vas a codificar los modelos de Kripke de tres mundos como fórmulas de Z3 (una variable booleana por cada flecha posible y por cada mundo donde vale $p$) y a pedirle un modelo donde un axioma falle en el mundo 0, con y sin una propiedad de la relación. Usa la carpeta `logica` del capítulo 10 con el entorno activado.

1. Guarda este programa como `kripke.py`:

```
"""Busca con Z3 un modelo de Kripke de N mundos donde un axioma modal falla en el mundo 0."""
from z3 import Bool, Solver, And, Or, Not, Implies, is_true, sat

N = 3
R = [[Bool(f"R_{u}_{v}") for v in range(N)] for u in range(N)]  # accesibilidad
P = [Bool(f"p_{w}") for w in range(N)]                            # p es verdadera en w

def caja(f, w):      # [] f en w: f vale en todo mundo accesible
    return And([Implies(R[w][v], f(v)) for v in range(N)])

def diamante(f, w):  # <> f en w: f vale en algún mundo accesible
    return Or([And(R[w][v], f(v)) for v in range(N)])

p = lambda w: P[w]
AXIOMAS = {
    "T: []p -> p": lambda w: Implies(caja(p, w), p(w)),
    "4: []p -> [][]p": lambda w: Implies(caja(p, w), caja(lambda v: caja(p, v), w)),
    "B: p -> []<>p": lambda w: Implies(p(w), caja(lambda v: diamante(p, v), w)),
}
PROPIEDADES = {
    "ninguna": [],
    "reflexiva": [R[w][w] for w in range(N)],
    "transitiva": [Implies(And(R[u][v], R[v][x]), R[u][x]) for u in range(N) for v in range(N) for x in range(N)],
    "simetrica": [Implies(R[u][v], R[v][u]) for u in range(N) for v in range(N)],
}

for nombre, ax in AXIOMAS.items():
    for prop, restr in PROPIEDADES.items():
        s = Solver()
        s.add(restr)
        s.add(Not(ax(0)))
        if s.check() == sat:
            m = s.model()
            flechas = [f"{u}->{v}" for u in range(N) for v in range(N) if is_true(m.eval(R[u][v], model_completion=True))]
            verdad = [w for w in range(N) if is_true(m.eval(P[w], model_completion=True))]
            print(f"{nombre:14} accesibilidad {prop:10}: falla. Flechas {flechas}, p en {verdad}")
        else:
            print(f"{nombre:14} accesibilidad {prop:10}: vale en todos los modelos de {N} mundos")
```

2. Córrelo:

```
# Windows
python kripke.py

# macOS y Linux
python3 kripke.py
```

**Qué observar:** la tabla tiene una diagonal. T solo vale cuando se exige que la relación sea reflexiva, 4 cuando es transitiva y B cuando es simétrica, como dice [Teorema 11.5](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#teo-correspondencia); en las demás filas Z3 entrega un contramodelo concreto, con sus flechas y los mundos donde vale $p$. Mira el de T sin propiedades: ninguna flecha y $p$ falsa en todas partes. En el mundo 0, sin sucesores, $\Box p$ es verdadera y $p$ es falsa. Ojo: «vale en todos los modelos de 3 mundos» no es una demostración para marcos de cualquier tamaño; esa la da el teorema.

## Lógica epistémica: el acertijo de los niños con la cara sucia

En la **lógica epistémica** (*epistemic logic*), propuesta por Jaakko Hintikka en *Knowledge and Belief* (1962), hay un operador $K_i$ por cada agente $i$, con su propia relación $R_i$: $w R_i v$ quiere decir que, en el mundo $w$, el agente $i$ no puede descartar que el mundo real sea $v$. Entonces $K_i\varphi$, «$i$ sabe que $\varphi$», es verdadera cuando $\varphi$ vale en todos los mundos que $i$ considera posibles. Con relaciones de equivalencia, el sistema es S5 para cada agente: lo que se sabe es verdad (T), si se sabe algo se sabe que se sabe (4) y si no se sabe algo se sabe que no se sabe (5).

Con varios agentes aparecen nociones nuevas. «Todos saben $\varphi$» es $E\varphi = \bigwedge_i K_i\varphi$. El **conocimiento común** (*common knowledge*), $C\varphi$, es mucho más fuerte: todos saben $\varphi$, todos saben que todos saben, y así para siempre:

$$
C\varphi \;=\; E\varphi \land EE\varphi \land EEE\varphi \land \cdots\tag{11.2}
$$

En el modelo de Kripke, $C\varphi$ vale en $w$ si $\varphi$ vale en todo mundo alcanzable desde $w$ por una cadena de flechas de cualquier agente. La diferencia entre «todos saben» y «es conocimiento común» parece filosófica, pero el acertijo clásico de los **niños con la cara sucia** (*muddy children*), popularizado por Jon Barwise en 1981, muestra que cambia lo que la gente puede deducir.

Tres niños del barrio Mirador vuelven del parque. Cada uno ve la cara de los otros, pero no la propia. Dos tienen barro en la frente. Un adulto dice: «Al menos uno de ustedes tiene la cara sucia». Luego pregunta, una y otra vez: «¿Alguno sabe si tiene la cara sucia?», y todos responden a la vez. En la primera ronda todos dicen que no. En la segunda, los dos niños sucios dicen que sí.

El razonamiento del niño sucio 1: «Veo a un solo niño sucio, el 2. Si yo estuviera limpio, el 2 no vería a nadie sucio y, por el anuncio, habría sabido en la primera ronda que el sucio era él. Como dijo que no, yo también estoy sucio». Lo curioso es que antes del anuncio todos ya sabían que al menos uno estaba sucio: cada uno veía al menos a otro. Lo que el anuncio agrega no es la información, sino que la vuelve **conocimiento común**.

**Teorema 11.6** (los niños con la cara sucia). Hay $n$ niños, $k \ge 1$ de ellos sucios, y el anuncio «al menos uno está sucio» es público. Si en cada ronda todos responden a la vez y con la verdad, en las rondas $1, \dots, k-1$ todos dicen que no, en la ronda $k$ los $k$ niños sucios dicen que sí, y en la ronda $k+1$ los limpios también saben que están limpios.

**Demostración · [Teorema 11.6](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#teo-sucios).** Los mundos son las cadenas $w \in \{0, 1\}^n$, donde $w_i = 1$ si el niño $i$ está sucio. El niño $i$ no distingue $w$ de $w^{(i)}$, el mundo que difiere de $w$ solo en la posición $i$. Sea $|w|$ el número de unos y sea $S_r$ el conjunto de mundos que siguen posibles para todos después del anuncio y de $r$ rondas en las que todos dijeron que no. El niño $i$ sabe su estado en $w$ exactamente cuando $w^{(i)} \notin S_r$.

*Lema: $S_r = \{w : |w| \ge r + 1\}$ mientras todos digan que no.* Por inducción en $r$. Para $r = 0$, el anuncio elimina solo el mundo $0\cdots0$. Supongamos el lema para $r$. Si $|w| = r + 1$, cada niño sucio $i$ tiene $|w^{(i)}| = r$, así que $w^{(i)} \notin S_r$ y sabe que está sucio: en $w$, alguien dice que sí en la ronda $r + 1$. Si $|w| \ge r + 2$, cada $w^{(i)}$ tiene al menos $r + 1$ unos, sigue en $S_r$, y nadie sabe nada: todos dicen que no. Así, «todos dijeron que no en la ronda $r + 1$» es verdadero exactamente en los mundos con $|w| \ge r + 2$, y ese anuncio público deja $S_{r+1} = \{w : |w| \ge r + 2\}$.

*Conclusión.* En el mundo real, con $|w| = k$, el lema da que en las rondas $1, \dots, k-1$ (es decir, con $r = 0, \dots, k-2$, cuando $k \ge r + 2$) todos dicen que no, y que en la ronda $k$ los sucios saben. Un niño limpio $i$ tiene $|w^{(i)}| = k + 1$, que sigue en $S_{k-1}$: en la ronda $k$ todavía no sabe. Pero cuando los sucios responden que sí, todos aprenden que el mundo real tiene exactamente $k$ sucios, $w^{(i)}$ queda eliminado y en la ronda $k + 1$ el limpio sabe que está limpio.

∎

Sin el anuncio, el mundo $0\cdots0$ nunca se elimina. Con $k \ge 2$, nadie sabe nada en la primera ronda, la respuesta «todos dicen que no» es verdadera en todos los mundos posibles, no elimina ninguno y la situación se repite para siempre.

*Diagrama: **Tres niños, dos sucios, ronda por ronda.** Arriba, los ocho mundos posibles en un cubo, con una arista de color por cada niño que no distingue sus dos extremos. El anuncio tacha el mundo 000 ①; el «no» de la primera ronda tacha los tres mundos con un solo sucio ②; en la segunda ronda, desde el mundo real 110, los niños 1 y 2 ya no tienen aristas hacia mundos vivos: saben que están sucios ③. Su respuesta tacha 111, y en la tercera ronda el niño 3 sabe que está limpio ④.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#11-diagrama-3))

> **Laboratorio interactivo: Los niños con la cara sucia: anuncia ronda por ronda y mira cómo cambia lo que cada uno sabe**
>
> Elige cuántos niños hay y toca a los que tienen la cara sucia. Con «Siguiente ronda» avanzas: los mundos tachados son los que ya nadie considera posibles, y cada niño muestra si sabe o no su estado. Prueba la versión sin el anuncio con dos o más niños sucios: ¿llega alguien a saber algo?
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#11-lab-2

La lógica epistémica no es solo un juego. En sistemas distribuidos, Joseph Halpern y Yoram Moses mostraron en 1990 que, si los mensajes se pueden perder, dos procesos nunca alcanzan conocimiento común de un hecho, por muchos acuses de recibo que se manden: es el problema del **ataque coordinado** (*coordinated attack*), y explica por qué ningún protocolo de red puede garantizar que dos partes actúen de forma simultánea y segura sobre un canal no confiable. Los detalles están en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html).

## Lógica temporal lineal (LTL): siempre, eventualmente, hasta

Para hablar de sistemas que cambian, los mundos se vuelven instantes y la accesibilidad, el paso del tiempo. En 1977, Amir Pnueli propuso usar esa lógica para especificar programas que no terminan, como un sistema operativo o un controlador, en «The Temporal Logic of Programs»; el trabajo le valió el premio Turing de 1996. Su lógica es la **lógica temporal lineal** (*Linear Temporal Logic*, LTL): el tiempo es una sucesión infinita de estados, sin ramas.

El ejemplo de esta sección es el semáforo del cruce de Centro, en Ciudad Ejemplo, que tiene dos fases: la dirección norte-sur (de Puerto a El Prado) y la este-oeste (de Mirador a La Vega). Cada dirección tiene su luz, y las variables proposicionales son $ns_v$, $ns_a$, $ns_r$ («la luz norte-sur está en verde, amarillo o rojo») y las tres análogas $eo_v$, $eo_a$, $eo_r$.

**Definición 11.7** (sintaxis y semántica de LTL). Las fórmulas de LTL son $\varphi ::= p \mid \lnot\varphi \mid \varphi \land \varphi \mid \mathbf{X}\varphi \mid \varphi\, \mathbf{U}\, \varphi$. Una **traza** (*trace*) es una sucesión infinita $\pi = s_0 s_1 s_2 \cdots$ de conjuntos de variables, y $\pi^i$ es el sufijo que empieza en $s_i$:

$$
\pi \models p \iff p \in s_0, \qquad \pi \models \mathbf{X}\varphi \iff \pi^1 \models \varphi,
$$

$$
\pi \models \varphi\,\mathbf{U}\,\psi \iff \text{existe } j \ge 0 \text{ con } \pi^j \models \psi \text{ y } \pi^i \models \varphi \text{ para todo } i < j.
$$

Se definen $\mathbf{F}\varphi = \top\,\mathbf{U}\,\varphi$ («eventualmente», *finally*) y $\mathbf{G}\varphi = \lnot\mathbf{F}\lnot\varphi$ («siempre», *globally*).

Los cuatro operadores se leen así: $\mathbf{X}\varphi$, «en el siguiente instante»; $\mathbf{F}\varphi$, «en algún momento desde ahora»; $\mathbf{G}\varphi$, «desde ahora y para siempre»; $\varphi\,\mathbf{U}\,\psi$, «$\varphi$ hasta que $\psi$», con la obligación de que $\psi$ llegue. Combinados dicen cosas precisas sobre el semáforo:

- $\mathbf{G}\,\lnot(ns_v \land eo_v)$: nunca hay verde en las dos direcciones a la vez.
- $\mathbf{G}(ns_a \rightarrow \mathbf{X}\, ns_r)$: después del amarillo viene el rojo.
- $\mathbf{G}\mathbf{F}\, ns_v$: la dirección norte-sur se pone verde infinitas veces; nadie espera para siempre.
- $\mathbf{F}\mathbf{G}\, eo_r$: desde algún momento, la este-oeste queda en rojo para siempre (lo que no se quiere).
- $ns_r\,\mathbf{U}\,ns_v$: la norte-sur está en rojo hasta que se pone verde, y se pone verde.

*Diagrama: **Los cuatro operadores sobre una traza.** Cada fila es una traza dibujada como una fila de instantes; el instante 0 está a la izquierda y los puntos llenos marcan dónde vale la variable. $\mathbf{X}p$ mira solo el instante 1; $\mathbf{F}p$ necesita un punto lleno en algún lugar; $\mathbf{G}p$ los necesita todos; $p\,\mathbf{U}\,q$ necesita una racha de $p$ que termina en un $q$. Debajo, $\mathbf{G}\mathbf{F}p$ y $\mathbf{F}\mathbf{G}p$, que solo se distinguen mirando la traza completa.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#11-diagrama-4))

Las trazas son infinitas, pero un sistema finito genera trazas que terminan repitiéndose: un prefijo y un ciclo que se recorre para siempre, la forma de **lazo** (*lasso*). Sobre un lazo, cada operador se evalúa en tiempo finito: $\mathbf{G}\varphi$ en la posición $i$ mira las posiciones desde $i$ hasta el final y las del ciclo; $\mathbf{F}\varphi$ busca en esas mismas. El laboratorio hace exactamente eso.

> **Laboratorio interactivo: Traza y fórmula: dibuja una ejecución del semáforo y evalúa fórmulas LTL sobre ella**
>
> La traza es una fila de instantes con las dos luces del cruce de Centro; el último instante vuelve al que marques como inicio del ciclo. Toca una luz para cambiar su color. Elige una fórmula y mira, debajo de cada instante, si es verdadera desde ahí. Empieza con el ciclo correcto, luego carga «Los dos en verde» y «Norte-sur atascada» y busca cuál fórmula falla en cada caso y desde qué instante.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#11-lab-3

LTL está en el corazón de muchas herramientas. El verificador SPIN acepta propiedades en LTL; en hardware, las aserciones de SystemVerilog (SVA) y el lenguaje PSL (norma IEEE 1850) son lógicas temporales lineales con azúcar sintáctica para ciclos de reloj, y los ingenieros de verificación las escriben a diario. Leslie Lamport construyó sobre ellas la **lógica temporal de las acciones** (*Temporal Logic of Actions*, TLA, 1994), base del lenguaje TLA+ del capítulo 12.

## Lógica temporal ramificada (CTL) y la diferencia con LTL

LTL habla de una ejecución. Pero un sistema con elecciones (un botón que el peatón puede apretar o no, un mensaje que puede llegar o perderse) tiene muchas, y desde cada estado el futuro se ramifica. En 1981, Edmund Clarke y Allen Emerson propusieron la **lógica de árbol de cómputo** (*Computation Tree Logic*, CTL), que cuantifica sobre esos caminos.

**Definición 11.8** (CTL). En CTL, cada operador temporal va precedido de un cuantificador de caminos: $\mathbf{A}$ («en todos los caminos») o $\mathbf{E}$ («en algún camino»). Las fórmulas son

$$
\varphi ::= p \mid \lnot\varphi \mid \varphi \land \varphi \mid \mathbf{EX}\varphi \mid \mathbf{E}[\varphi\,\mathbf{U}\,\varphi] \mid \mathbf{EG}\varphi,
$$

y se evalúan en un estado $s$ de una estructura de Kripke donde todo estado tiene sucesor: $s \models \mathbf{EX}\varphi$ si algún sucesor cumple $\varphi$; $s \models \mathbf{E}[\varphi\,\mathbf{U}\,\psi]$ si algún camino desde $s$ cumple $\varphi\,\mathbf{U}\,\psi$; $s \models \mathbf{EG}\varphi$ si algún camino desde $s$ cumple $\varphi$ en todos sus estados. Los demás se definen: $\mathbf{EF}\varphi = \mathbf{E}[\top\,\mathbf{U}\,\varphi]$, $\mathbf{AX}\varphi = \lnot\mathbf{EX}\lnot\varphi$, $\mathbf{AG}\varphi = \lnot\mathbf{EF}\lnot\varphi$ y $\mathbf{AF}\varphi = \lnot\mathbf{EG}\lnot\varphi$.

$\mathbf{AG}\,\lnot(ns_v \land eo_v)$ dice que en todo estado alcanzable no hay dos verdes. $\mathbf{EF}\, ns_v$ dice que es posible llegar a un verde norte-sur, y $\mathbf{AG}\,\mathbf{EF}\, inicio$, que desde cualquier estado se puede volver al estado inicial (una propiedad de **reinicio**, *reset*).

*Diagrama: **El árbol de cómputo y una fórmula que CTL no expresa.** A la izquierda, una estructura de Kripke se desenrolla en un árbol infinito; los estados donde vale $p$ están llenos. En el mismo árbol se marcan los caminos que deciden $\mathbf{EF}p$, $\mathbf{AF}p$, $\mathbf{EG}p$ y $\mathbf{AG}p$. A la derecha, la estructura de tres estados donde $\mathbf{FG}p$ vale en todos los caminos pero $\mathbf{AF}\,\mathbf{AG}p$ es falsa: el camino que se queda en $s_0$ nunca llega a un estado desde el que todos los futuros tengan $p$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#11-diagrama-5))

Ninguna de las dos lógicas contiene a la otra. La fórmula de LTL $\mathbf{FG}p$ («en todo camino, $p$ termina valiendo para siempre») no tiene equivalente en CTL: el candidato natural, $\mathbf{AF}\,\mathbf{AG}p$, falla en la estructura de la derecha de la figura, donde $\mathbf{FG}p$ vale. En sentido contrario, $\mathbf{AG}\,\mathbf{EF}p$ habla de posibilidades que LTL, que mira un camino a la vez, no puede expresar. Las dos caben en **CTL\***, que permite mezclar libremente cuantificadores de camino y operadores temporales (Emerson y Halpern, 1986). La elección práctica tiene que ver con el costo: verificar CTL en un modelo es lineal en el tamaño del modelo y de la fórmula, y verificar LTL es lineal en el modelo pero exponencial en la fórmula. El capítulo 12 da los dos algoritmos.

## Seguridad y vivacidad: nada malo pasa, algo bueno pasará

Leslie Lamport propuso en 1977 una clasificación informal que se volvió el vocabulario de toda la verificación. Una propiedad de **seguridad** (*safety*) dice que algo malo nunca pasa: nunca dos verdes, nunca dos procesos en la sección crítica. Una propiedad de **vivacidad** (*liveness*) dice que algo bueno termina pasando: el verde llega, la solicitud se atiende. Bowen Alpern y Fred Schneider la formalizaron en 1985.

**Definición 11.9** (seguridad y vivacidad). Sea $\Sigma$ el conjunto de estados y $P \subseteq \Sigma^\omega$ una propiedad (un conjunto de trazas infinitas). $P$ es de **seguridad** si toda traza que no está en $P$ tiene un prefijo finito $u$ tal que ninguna traza que empieza con $u$ está en $P$: la falla se ve en un prefijo, y ya no tiene arreglo. $P$ es de **vivacidad** si todo prefijo finito se puede extender a una traza de $P$: ningún prefijo finito la condena.

$\mathbf{G}\,\lnot(ns_v \land eo_v)$ es de seguridad: si se viola, se viola en un instante concreto, y el prefijo hasta ese instante ya es una prueba. $\mathbf{GF}\, ns_v$ es de vivacidad: después de cualquier historia finita, todavía puede llegar el verde. Por eso los contraejemplos son distintos: el de una propiedad de seguridad es un camino finito; el de una de vivacidad es un lazo, un ciclo que se repite sin que llegue lo bueno.

**Teorema 11.10** (Alpern y Schneider, 1985). Toda propiedad es la intersección de una propiedad de seguridad y una de vivacidad.

**Demostración · [Teorema 11.10](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#teo-alpern).** Para $P \subseteq \Sigma^\omega$ sea $\overline{P}$ el conjunto de las trazas $\sigma$ tales que todo prefijo finito de $\sigma$ se puede extender a alguna traza de $P$. Se tiene $P \subseteq \overline{P}$.

*$\overline{P}$ es de seguridad.* Si $\sigma \notin \overline{P}$, algún prefijo $u$ de $\sigma$ no se extiende a ninguna traza de $P$. Entonces ninguna traza $\tau$ que empieza con $u$ está en $\overline{P}$, porque $u$ es un prefijo de $\tau$ sin extensión en $P$.

*$L = P \cup (\Sigma^\omega \setminus \overline{P})$ es de vivacidad.* Sea $u$ un prefijo finito. Si $u$ se extiende a una traza de $P$, esa traza está en $L$. Si no, ninguna extensión de $u$ está en $\overline{P}$ (todas tienen a $u$ como prefijo sin extensión en $P$), así que cualquier extensión de $u$ está en $\Sigma^\omega \setminus \overline{P} \subseteq L$.

*La intersección es $P$.* $\overline{P} \cap L = (\overline{P} \cap P) \cup (\overline{P} \setminus \overline{P}) = P$, porque $P \subseteq \overline{P}$.

∎

En términos topológicos, las propiedades de seguridad son los conjuntos cerrados del espacio de trazas, las de vivacidad son los densos, y el teorema dice que todo conjunto es la intersección de un cerrado y un denso. La consecuencia práctica es que verificar cualquier propiedad se reduce a verificar una de cada tipo, con técnicas distintas: la seguridad se comprueba buscando un estado malo alcanzable; la vivacidad, buscando un ciclo malo.

*Diagrama: **Seguridad frente a vivacidad.** A la izquierda, una propiedad de seguridad: la traza se rompe en un instante (la cruz roja) y todo lo que siga ya es una violación; el contraejemplo es el prefijo finito. A la derecha, una de vivacidad: cualquier prefijo todavía puede terminar bien, y el contraejemplo es un lazo que gira para siempre sin que llegue el verde. Abajo, la descomposición de Alpern y Schneider.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html#11-diagrama-6))

La vivacidad suele necesitar una hipótesis de **equidad** (*fairness*): si el semáforo tiene un controlador que puede elegir qué dirección atender, $\mathbf{GF}\, ns_v$ falla en la ejecución donde siempre elige la otra. La equidad descarta esas ejecuciones injustas («si una acción está habilitada infinitas veces, se ejecuta infinitas veces»), y las herramientas la piden como una opción explícita.

> **En la práctica.** **Cómo se escriben estas propiedades en un proyecto real.** En la verificación de un chip, cada bloque llega con una lista de aserciones en SystemVerilog del tipo «si llega una solicitud, en a lo sumo cuatro ciclos llega su respuesta», que es una propiedad de seguridad acotada, o «toda solicitud tiene respuesta», que es de vivacidad. Las mismas aserciones se usan en simulación, donde se revisan sobre las trazas que produce cada prueba, y en verificación formal, donde una herramienta intenta demostrarlas para todas las trazas. En software, la **verificación en tiempo de ejecución** (*runtime verification*) compila una fórmula LTL a un autómata que vigila los registros de un servicio y avisa en cuanto un prefijo viola una propiedad de seguridad.

## La idea clave

La lógica modal agrega $\Box$ y $\Diamond$, que cuantifican sobre los mundos accesibles de un modelo de Kripke. Cada axioma corresponde a una propiedad de la accesibilidad (T a la reflexividad, 4 a la transitividad, B a la simetría), y con ellos se arman K, T, S4 y S5. Con un operador por agente se habla de conocimiento, y el acertijo de los niños con la cara sucia muestra que el conocimiento común cambia lo que se puede deducir. Con instantes en lugar de mundos, LTL describe una ejecución (siempre, eventualmente, hasta) y CTL el árbol de todas las ejecuciones; ninguna contiene a la otra. Toda propiedad se parte en una de seguridad, que falla en un prefijo, y una de vivacidad, que falla en un ciclo. La verdad depende del mundo, o del instante, desde donde se mira.

## Pruébate

### Pruébate

- **En un mundo sin sucesores, ¿cuánto valen $\Box\bot$ y $\Diamond\top$?**
  Respuesta: $\Box\bot$ es verdadera, porque no hay ningún mundo accesible que la refute; $\Diamond\top$ es falsa, porque no hay ningún mundo accesible.
- **¿Por qué el axioma T es razonable para el conocimiento y no para la creencia?**
  Respuesta: T dice que lo que se sabe es verdad: $K\varphi \rightarrow \varphi$. Una creencia puede ser falsa, así que para la creencia se usa D, $\Box\varphi \rightarrow \Diamond\varphi$: lo que se cree es al menos consistente.
- **Con cuatro niños y tres sucios, ¿en qué ronda saben los sucios y en cuál los limpios?**
  Respuesta: Los sucios saben en la ronda 3; el limpio, en la ronda 4.
- **¿Qué dice $\mathbf{G}(ns_a \rightarrow \mathbf{X}\, ns_r)$ y es de seguridad o de vivacidad?**
  Respuesta: Que todo amarillo norte-sur va seguido de un rojo norte-sur. Es de seguridad: si falla, falla en un par de instantes concretos.
- **¿Por qué $\mathbf{F}p$ es de vivacidad y no de seguridad?**
  Respuesta: Porque ningún prefijo finito la refuta: aunque $p$ no haya aparecido todavía, puede aparecer después. Un contraejemplo tiene que ser una traza infinita sin $p$.
- **¿Qué expresa $\mathbf{AG}\,\mathbf{EF}\, inicio$ que ninguna fórmula LTL puede decir?**
  Respuesta: Que desde todo estado alcanzable existe un camino de vuelta al inicio. Habla de la existencia de un camino, y LTL solo puede decir cosas de todos los caminos a la vez.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la bisimulación y por qué dos modelos bisimilares satisfacen las mismas fórmulas modales?
   Pista: busca «bisimulation modal logic invariance van Benthem».
2. ¿Qué es la lógica dinámica proposicional (PDL) y cómo se relaciona con la lógica de Hoare del capítulo 10?
   Pista: busca «propositional dynamic logic Fischer Ladner 1979».
3. ¿Qué es la lógica de anuncios públicos y cómo formaliza la eliminación de mundos de los niños con la cara sucia?
   Pista: busca «public announcement logic Plaza 1989».
4. ¿Por qué las lógicas modales básicas son decidibles aunque la lógica de primer orden no lo sea?
   Pista: busca «modal logic finite model property filtration».
5. ¿Qué es la lógica temporal métrica (MTL) y para qué sirve en sistemas de tiempo real?
   Pista: busca «metric temporal logic Koymans real-time».

## Para saber más

### Para saber más

- [Modal Logic](https://plato.stanford.edu/entries/logic-modal/) · la entrada de la Stanford Encyclopedia of Philosophy, en inglés
- [Temporal Logic](https://plato.stanford.edu/entries/logic-temporal/) · la historia y las variantes de la lógica temporal, en inglés
- [Epistemic Logic](https://plato.stanford.edu/entries/logic-epistemic/) · el conocimiento, el conocimiento común y los niños con la cara sucia, en inglés
- [Linear temporal logic](https://en.wikipedia.org/wiki/Linear_temporal_logic) · LTL con sus operadores, equivalencias y usos, en inglés
- [Common Knowledge](https://plato.stanford.edu/entries/common-knowledge/) · el conocimiento común, con el ataque coordinado, en inglés
- [Open Logic Project](https://builds.openlogicproject.org/) · textos libres de lógica, con un volumen de lógica modal (Boxes and Diamonds), en inglés
