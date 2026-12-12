---
titulo: "Predicados, cuantificadores y formalización"
curso: "Lógica simbólica"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Predicados, cuantificadores y formalización

*Con tres letras proposicionales, el acertijo de Mirador habla de Alma, Benito y Celia, pero no puede decir «todos los vecinos» ni «alguien acusa a alguien». Este capítulo construye el lenguaje de primer orden: términos, predicados, los cuantificadores ∀ y ∃, la sustitución que no captura variables y las reglas de deducción que los manejan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html.

El material de Computación está en proceso de curado: puede tener errores.

## Lo que la lógica proposicional no puede decir

En los capítulos anteriores, el acertijo de Mirador se escribió con tres letras: $a$, $b$ y $c$, que dicen «Alma es caballero», «Benito es caballero» y «Celia es caballero». Los tres dichos quedaron como bicondicionales,

$$
a\leftrightarrow(\neg a\vee\neg b\vee\neg c),\qquad b\leftrightarrow\neg a,\qquad c\leftrightarrow\neg b,
$$

y la tabla de verdad encontró la única solución: Alma y Celia son caballeros y Benito es bribón. Funciona, pero tiene trampa. Las letras $a$, $b$ y $c$ no tienen nada en común para la lógica proposicional: son tres átomos sin estructura. Que las tres hablen de «ser caballero» lo sabemos nosotros, no la fórmula.

La trampa se nota en cuanto el acertijo crece. La junta de vecinos de Mirador tiene muchos más vecinos que los tres de la estación, y una regla del barrio dice: «todo vecino es caballero o bribón, y nadie es las dos cosas». Con letras habría que escribir una fórmula por vecino, y si mañana se muda alguien nuevo, la lista queda incompleta. Hay frases que ni siquiera tienen traducción: «todo vecino que acusa a otro tiene a alguien que lo acusa a él» habla de una cantidad de pares que no conocemos de antemano.

> **Imagínalo así.** Una planilla de asistencia con un casillero por persona sirve mientras la lista no cambie. El reglamento del colegio, en cambio, no nombra a nadie: dice «todo alumno que llegue tarde firma el libro». Vale para los alumnos de hoy y para los del año que viene. La lógica proposicional es la planilla; la lógica de primer orden es el reglamento.

El ejemplo clásico de lo que falta es el silogismo de Aristóteles: «todos los hombres son mortales; Sócrates es hombre; luego Sócrates es mortal». En lógica proposicional sus tres frases son tres átomos distintos, $p$, $q$ y $r$, y $p, q\models r$ es falso: hay una valuación con $p$ y $q$ verdaderas y $r$ falsa. El razonamiento es correcto por algo que ocurre **dentro** de las frases: la misma propiedad, «hombre», aparece en las dos premisas, y el «todos» de la primera se aplica al individuo de la segunda.

La **lógica de primer orden** (*first-order logic*), también llamada lógica de predicados, abre los átomos. Separa los **individuos** (Alma, Benito, Sócrates) de las **propiedades y relaciones** que se dicen de ellos (ser caballero, acusar a), y agrega dos palabras nuevas: «para todo» y «existe». Gottlob Frege la presentó en 1879 en su *Begriffsschrift*, y Charles S. Peirce llegó por su cuenta a una notación equivalente en 1885. Es el lenguaje en que se escriben hoy los axiomas de la matemática, las consultas de una base de datos y las especificaciones que comprueban los solucionadores de los capítulos 7 a 10.

*Diagrama: **Abrir los átomos.** A la izquierda, la lógica proposicional: tres cajas cerradas, $a$, $b$ y $c$, sin relación entre sí. A la derecha, la lógica de primer orden: un predicado, $\mathrm{Cab}$, aplicado a tres constantes, $\mathrm{Cab}(\mathsf{alma})$, $\mathrm{Cab}(\mathsf{benito})$ y $\mathrm{Cab}(\mathsf{celia})$, y debajo una sola fórmula, $\forall x\,(\mathrm{Cab}(x)\vee\mathrm{Bri}(x))$, que vale para todos los vecinos del barrio, también para los que todavía no llegaron.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#04-diagrama-1))

## Términos, predicados, funciones y constantes

Un lenguaje de primer orden se arma en dos pisos. El de abajo nombra objetos: son los **términos**. El de arriba dice cosas de esos objetos: son las **fórmulas**. Los símbolos propios de cada tema van en una lista aparte, la signatura, y lo demás es común a todos los lenguajes.

**Definición 4.1** (signatura). Una **signatura** o **vocabulario** (*signature*) $\sigma$ es un conjunto de símbolos de tres clases, cada uno con su **aridad** (*arity*), el número de argumentos que recibe:

- **constantes** (*constant symbols*), como $\mathsf{alma}$ o $0$;
- **símbolos de función** (*function symbols*) de aridad $n\ge1$, como $\mathrm{der}$ (aridad 1) o $+$ (aridad 2);
- **símbolos de predicado** o de relación (*predicate symbols*) de aridad $n\ge1$, como $\mathrm{Cab}$ (aridad 1) o $\mathrm{Acusa}$ (aridad 2).

Además, todo lenguaje tiene una lista infinita de **variables** $x, y, z, x_1, x_2,\dots$, los conectivos $\neg,\wedge,\vee,\to,\leftrightarrow$, los cuantificadores $\forall$ y $\exists$, los paréntesis y, casi siempre, el símbolo de igualdad $=$.

Para el acertijo usaremos la signatura

$$
\sigma_M=\{\mathsf{alma},\ \mathsf{benito},\ \mathsf{celia},\ \mathrm{der},\ \mathrm{Cab},\ \mathrm{Est},\ \mathrm{Acusa}\},
$$

con tres constantes, una función de aridad 1 ($\mathrm{der}(x)$, «el vecino sentado a la derecha de $x$» en la ronda de la junta) y tres predicados: $\mathrm{Cab}(x)$, «$x$ es caballero»; $\mathrm{Est}(x)$, «$x$ está en la estación Mirador»; y $\mathrm{Acusa}(x,y)$, «$x$ dice que $y$ es bribón».

**Definición 4.2** (términos). Los **términos** (*terms*) de $\sigma$ son las expresiones que se obtienen con estas reglas, y solo ellas:

1. toda variable es un término;
2. toda constante es un término;
3. si $f$ es un símbolo de función de aridad $n$ y $t_1,\dots,t_n$ son términos, $f(t_1,\dots,t_n)$ es un término.

Un término sin variables es un **término cerrado** (*ground term*).

Con $\sigma_M$ son términos $x$, $\mathsf{celia}$, $\mathrm{der}(\mathsf{alma})$ y $\mathrm{der}(\mathrm{der}(y))$. Un término es un **nombre** de un objeto, no una afirmación: $\mathrm{der}(\mathsf{alma})$ no es verdadero ni falso, designa a alguien. Las afirmaciones empiezan en el piso de arriba.

**Definición 4.3** (fórmulas de primer orden). Las **fórmulas atómicas** (*atomic formulas*) son $P(t_1,\dots,t_n)$, con $P$ un predicado de aridad $n$ y $t_i$ términos, y $t_1=t_2$. Las **fórmulas** (*formulas*) se obtienen así:

1. toda fórmula atómica es una fórmula;
2. si $\varphi$ y $\psi$ son fórmulas, también lo son $\neg\varphi$, $(\varphi\wedge\psi)$, $(\varphi\vee\psi)$, $(\varphi\to\psi)$ y $(\varphi\leftrightarrow\psi)$;
3. si $\varphi$ es una fórmula y $x$ una variable, $\forall x\,\varphi$ y $\exists x\,\varphi$ son fórmulas.

Las dos definiciones son inductivas, como las fórmulas proposicionales del capítulo 1, y por eso sobre ellas se razona y se programa por **inducción estructural** (*structural induction*), que está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html). En un programa, un término y una fórmula son árboles: un tipo de datos con un caso por regla. Así los guardan Prolog, Z3 y Lean.

Dos aclaraciones evitan errores frecuentes. Primera: un predicado no es una función que devuelve verdadero o falso **dentro** del lenguaje. $\mathrm{Cab}(\mathrm{der}(\mathsf{alma}))$ está bien formada, pero $\mathrm{der}(\mathrm{Cab}(\mathsf{alma}))$ no: $\mathrm{der}$ espera un objeto y $\mathrm{Cab}(\mathsf{alma})$ es una afirmación. Segunda: «primer orden» quiere decir que las variables recorren objetos, no propiedades. «Toda propiedad que tiene Alma la tiene Celia» cuantifica sobre propiedades y es de **segundo orden** (*second-order*); el capítulo 6 explica por qué esa diferencia importa tanto.

## Los cuantificadores ∀ y ∃ y su alcance

El **cuantificador universal** (*universal quantifier*) $\forall x\,\varphi$ se lee «para todo $x$, $\varphi$». El **cuantificador existencial** (*existential quantifier*) $\exists x\,\varphi$ se lee «existe un $x$ tal que $\varphi$». La semántica precisa, con dominios e interpretaciones, es el tema del capítulo 5; por ahora basta la idea: $\forall x\,\varphi$ es verdadera si $\varphi$ se cumple para cada objeto del dominio, y $\exists x\,\varphi$ si se cumple para al menos uno.

Cuando el dominio es finito, los cuantificadores son conjunciones y disyunciones largas. Si los vecinos de la estación son solo Alma, Benito y Celia,

$$
\forall x\,\mathrm{Cab}(x)\ \text{ equivale a }\ \mathrm{Cab}(\mathsf{alma})\wedge\mathrm{Cab}(\mathsf{benito})\wedge\mathrm{Cab}(\mathsf{celia}),
$$

y $\exists x\,\neg\mathrm{Cab}(x)$, a la disyunción de las tres negaciones: exactamente el lado derecho del dicho de Alma. La ganancia está en que la fórmula cuantificada no depende de cuántos vecinos haya. De ahí salen también las **leyes de De Morgan para cuantificadores**:

$$
\neg\forall x\,\varphi\ \equiv\ \exists x\,\neg\varphi,\qquad \neg\exists x\,\varphi\ \equiv\ \forall x\,\neg\varphi .
$$

«No todos son caballeros» dice lo mismo que «alguno no es caballero». La segunda equivalencia se demuestra al final del capítulo con las reglas de deducción.

**Definición 4.4** (alcance). En una fórmula $\forall x\,\varphi$ o $\exists x\,\varphi$, la subfórmula $\varphi$ es el **alcance** (*scope*) de ese cuantificador.

Los paréntesis deciden el alcance, y cambiarlo cambia el significado. $\forall x\,(\mathrm{Est}(x)\to\mathrm{Cab}(x))$ dice que todo el que está en la estación es caballero. En cambio, $\forall x\,\mathrm{Est}(x)\to\mathrm{Cab}(x)$, por la convención de que el cuantificador abarca lo mínimo, se lee $(\forall x\,\mathrm{Est}(x))\to\mathrm{Cab}(x)$: «si todos están en la estación, entonces $x$ es caballero», donde el último $x$ ya no pertenece al cuantificador. En este curso, el alcance de un cuantificador llega hasta donde cierre el paréntesis que lo sigue; ante la duda, se ponen paréntesis.

Más delicado aún es el **orden** de los cuantificadores. Comparemos

$$
\forall x\,\exists y\,\mathrm{Acusa}(x,y)\qquad\text{y}\qquad \exists y\,\forall x\,\mathrm{Acusa}(x,y).
$$

La primera dice «cada vecino acusa a alguien»: puede ser a uno distinto cada vez. La segunda dice «hay alguien a quien todos acusan»: un mismo acusado para todos. Si Alma, Benito y Celia se sientan en ronda y cada uno acusa al de su derecha, la primera es verdadera y la segunda falsa. Al revés no pasa: si hay un acusado común, cada vecino acusa a alguien. De ahí la regla del capítulo: $\exists y\,\forall x$ implica $\forall x\,\exists y$, pero no a la inversa.

*Diagrama: **∀∃ no es ∃∀.** Dos dibujos con los mismos tres vecinos, en ronda. A la izquierda, cada uno acusa al de su derecha: Alma a Benito, Benito a Celia y Celia a Alma. Cada vecino tiene su flecha saliente, así que $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ es verdadera, pero ninguno recibe tres flechas: $\exists y\,\forall x\,\mathrm{Acusa}(x,y)$ es falsa. A la derecha, los tres acusan a Benito (también Benito a sí mismo): las dos fórmulas son verdaderas. El acusado común, Benito, es el testigo del $\exists$ que va afuera.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#04-diagrama-2))

Esta diferencia es la de la continuidad y la continuidad uniforme en análisis, y la de «todo programa tiene un caso de prueba que lo rompe» frente a «hay un caso de prueba que rompe todos los programas». Que el $\exists$ quede adentro significa que el testigo puede depender de la variable de afuera; esa dependencia es la que la skolemización del capítulo 7 escribirá como una función, $\forall x\,\mathrm{Acusa}(x, f(x))$.

## Variables libres, ligadas y la sustitución sin captura

En $\forall x\,\mathrm{Acusa}(x,y)$ las dos variables no tienen el mismo papel. La $x$ está gobernada por el cuantificador: cambiarle el nombre por $z$ da una fórmula que dice lo mismo, $\forall z\,\mathrm{Acusa}(z,y)$. La $y$ no: la fórmula habla de un $y$ que viene de afuera, como el parámetro de una función.

**Definición 4.5** (variables libres). El conjunto $\mathrm{VL}(\varphi)$ de **variables libres** (*free variables*) de una fórmula se define por inducción:

- $\mathrm{VL}(P(t_1,\dots,t_n))$ es el conjunto de variables que aparecen en los $t_i$;
- $\mathrm{VL}(\neg\varphi)=\mathrm{VL}(\varphi)$ y $\mathrm{VL}(\varphi\ast\psi)=\mathrm{VL}(\varphi)\cup\mathrm{VL}(\psi)$ para cada conectivo binario $\ast$;
- $\mathrm{VL}(\forall x\,\varphi)=\mathrm{VL}(\exists x\,\varphi)=\mathrm{VL}(\varphi)\setminus\{x\}$.

Una aparición de una variable que no es libre es **ligada** (*bound*). Una fórmula sin variables libres es un **enunciado** u **oración** (*sentence*).

Una misma variable puede aparecer libre y ligada en la misma fórmula: en $\mathrm{Cab}(x)\wedge\exists x\,\mathrm{Acusa}(x,\mathsf{alma})$, la primera $x$ es libre y la segunda, ligada. Es legal, pero confunde, como una variable local que tapa a otra global con el mismo nombre. Solo los enunciados son verdaderos o falsos por sí mismos; una fórmula con variables libres, como $\mathrm{Cab}(x)$, es verdadera o falsa según a quién se refiera $x$.

*Diagrama: **El árbol de una fórmula y sus ligaduras.** El árbol sintáctico de $\forall x\,(\mathrm{Est}(x)\to\exists y\,(\mathrm{Acusa}(y,x)\wedge\neg\mathrm{Cab}(y)))$: arriba el nodo $\forall x$, debajo la flecha $\to$, a la izquierda la hoja $\mathrm{Est}(x)$ y a la derecha el nodo $\exists y$ con su conjunción. Flechas curvas suben de cada aparición de $x$ hasta $\forall x$ y de cada $y$ hasta $\exists y$: cada aparición ligada apunta al cuantificador más cercano que la liga. El recuadro sombreado marca el alcance de $\exists y$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#04-diagrama-3))

La operación más usada sobre fórmulas es **sustituir** una variable libre por un término: de «$x$ es caballero» se pasa a «Alma es caballero» poniendo $\mathsf{alma}$ en lugar de $x$. Se escribe $\varphi[t/x]$. La definición ingenua, «cambiar cada $x$ libre por $t$», tiene una falla. Tomemos

$$
\varphi=\exists y\,\mathrm{Acusa}(y,x),
$$

«alguien acusa a $x$», y sustituyamos $x$ por $y$. La sustitución ingenua da $\exists y\,\mathrm{Acusa}(y,y)$, «alguien se acusa a sí mismo»: otra afirmación. La $y$ que entró libre quedó **capturada** (*variable capture*) por el $\exists y$ que ya estaba. La solución es renombrar primero la variable ligada, que se puede hacer sin cambiar el significado: $\exists z\,\mathrm{Acusa}(z,x)$, y recién entonces sustituir, $\exists z\,\mathrm{Acusa}(z,y)$, «alguien acusa a $y$».

**Definición 4.6** (sustitución sin captura). Sea $t$ un término y $x$ una variable. La **sustitución** (*substitution*) $\varphi[t/x]$ se define por inducción:

- en términos y fórmulas atómicas, se reemplaza cada aparición de $x$ por $t$;
- conmuta con los conectivos: $(\neg\varphi)[t/x]=\neg(\varphi[t/x])$, y así con los demás;
- $(\mathsf Q x\,\varphi)[t/x]=\mathsf Q x\,\varphi$, para $\mathsf Q\in\{\forall,\exists\}$: la $x$ ya no está libre adentro;
- si $y\neq x$ e $y\notin\mathrm{VL}(t)$, $(\mathsf Q y\,\varphi)[t/x]=\mathsf Q y\,(\varphi[t/x])$;
- si $y\neq x$ e $y\in\mathrm{VL}(t)$, se elige una variable $z$ nueva (que no aparezca en $\varphi$ ni en $t$) y $(\mathsf Q y\,\varphi)[t/x]=\mathsf Q z\,(\varphi[z/y][t/x])$.

Se dice que $t$ está **libre para** $x$ en $\varphi$ si el último caso nunca hace falta.

El renombramiento del último caso es seguro porque las fórmulas que solo difieren en los nombres de sus variables ligadas, las **$\alpha$-equivalentes** (*alpha-equivalent*), dicen lo mismo; el capítulo 5 lo demuestra con el lema de sustitución. Los implementadores lo saben bien: la captura de variables es un error clásico en las macros de los lenguajes de programación y en los compiladores de lenguajes funcionales, y por eso los asistentes de demostración como Lean representan internamente las variables ligadas con **índices de De Bruijn** (*De Bruijn indices*), números que dicen «el cuantificador que está $k$ niveles más arriba», y así no tienen nombres que se puedan capturar.

*Diagrama: **Sustituir sin capturar.** El flujo de $(\exists y\,\mathrm{Acusa}(y,x))[y/x]$. Arriba, la fórmula y la sustitución. Una pregunta: «¿la variable ligada $y$ aparece en el término $y$?». Por el camino del sí, en rojo, la sustitución ingenua da $\exists y\,\mathrm{Acusa}(y,y)$, con la $y$ nueva capturada: el significado cambió. Por el camino correcto, primero se renombra $y$ por una variable nueva $z$, $\exists z\,\mathrm{Acusa}(z,x)$, y después se sustituye: $\exists z\,\mathrm{Acusa}(z,y)$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#04-diagrama-4))

> **Laboratorio interactivo: Sustitución sin captura**
>
> Elige una fórmula y una sustitución $[t/x]$. El laboratorio marca las variables libres y las ligadas, recorre la fórmula paso a paso y muestra dos resultados: el de la sustitución ingenua y el de la sustitución correcta. Cuando hay captura, señala el cuantificador culpable y la variable nueva que se usó para renombrar. Prueba con $t=y$, con $t=\mathrm{der}(y)$ y con un término cerrado, como $\mathsf{alma}$, que nunca se captura.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#04-lab-2

## Formalizar el español: «todo», «algún», «solo» y «ningún»

Traducir una frase a primer orden es la parte que ninguna máquina hace por nosotros, y la que más errores produce. Cuatro patrones cubren la mayoría de los casos. En todos, el dominio es el de todos los vecinos del barrio, y las restricciones («de la estación», «caballero») se escriben como predicados.

| Frase | Fórmula | Error típico |
|---|---|---|
| Todo vecino de la estación es caballero | $\forall x\,(\mathrm{Est}(x)\to\mathrm{Cab}(x))$ | $\forall x\,(\mathrm{Est}(x)\wedge\mathrm{Cab}(x))$ |
| Algún vecino de la estación es bribón | $\exists x\,(\mathrm{Est}(x)\wedge\neg\mathrm{Cab}(x))$ | $\exists x\,(\mathrm{Est}(x)\to\neg\mathrm{Cab}(x))$ |
| Solo los caballeros acusan | $\forall x\,\forall y\,(\mathrm{Acusa}(x,y)\to\mathrm{Cab}(x))$ | $\forall x\,(\mathrm{Cab}(x)\to\exists y\,\mathrm{Acusa}(x,y))$ |
| Ningún caballero acusa a un caballero | $\neg\exists x\,\exists y\,(\mathrm{Cab}(x)\wedge\mathrm{Cab}(y)\wedge\mathrm{Acusa}(x,y))$ | $\exists x\,\exists y\,(\mathrm{Cab}(x)\wedge\mathrm{Cab}(y)\wedge\neg\mathrm{Acusa}(x,y))$ |

La regla que más se olvida es la primera: **el universal va con implicación y el existencial con conjunción**. $\forall x\,(\mathrm{Est}(x)\wedge\mathrm{Cab}(x))$ afirma que todos los vecinos del barrio están en la estación, lo que es mucho más que lo pedido. En la otra dirección, $\exists x\,(\mathrm{Est}(x)\to\neg\mathrm{Cab}(x))$ es verdadera en cuanto exista un solo vecino fuera de la estación, porque para él la implicación es verdadera por tener el antecedente falso: no dice nada sobre la estación.

«Solo» invierte la dirección. «Solo los caballeros acusan» no dice que los caballeros acusen; dice que el que acusa es caballero: ser caballero es condición **necesaria** para acusar. «Ningún» es la negación de un existencial y, por De Morgan, también un universal: $\forall x\,\forall y\,(\mathrm{Cab}(x)\wedge\mathrm{Cab}(y)\to\neg\mathrm{Acusa}(x,y))$. Otras palabras piden su propio patrón:

- «Exactamente uno es bribón» necesita la igualdad: $\exists x\,(\neg\mathrm{Cab}(x)\wedge\forall y\,(\neg\mathrm{Cab}(y)\to y=x))$.
- «Al menos dos» también: $\exists x\,\exists y\,(x\neq y\wedge\neg\mathrm{Cab}(x)\wedge\neg\mathrm{Cab}(y))$.
- «Cada uno acusa a alguien» es $\forall x\,\exists y$, y «alguien es acusado por todos», $\exists y\,\forall x$: el orden de la frase no siempre es el de los cuantificadores, y la ambigüedad del español («todos acusan a alguien») hay que resolverla antes de escribir.

Para saber si una traducción es correcta no basta con leerla: hay que buscar una situación donde la frase y la fórmula digan cosas distintas. Esa situación es un **contraejemplo de la traducción**, y su versión formal, el contramodelo, es el tema del capítulo 5.

> **Laboratorio interactivo: Traductor guiado**
>
> Elige una frase sobre los vecinos de Mirador y una de las fórmulas candidatas. Si la fórmula es correcta, el laboratorio lo confirma. Si no, busca entre todas las situaciones posibles con tres vecinos (quién es caballero, quién está en la estación y quién acusa a quién) una en la que la frase y la fórmula no coinciden, la dibuja y explica qué dice cada una en ella.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#04-lab-1

## El acertijo con cuantificadores: vecinos, dichos y relaciones

Con la signatura $\sigma_M$ el acertijo de Mirador se escribe de una manera que ya no depende de nombres sueltos. Dos reglas valen para todo el barrio. Si $\mathrm{Bri}(x)$ abrevia $\neg\mathrm{Cab}(x)$, la regla «todo vecino es caballero o bribón, y no las dos cosas» queda incluida en el uso de un solo predicado. La segunda regla dice qué significa acusar: si $x$ acusa a $y$, lo que dice $x$ es «$y$ es bribón», y eso es verdad exactamente cuando $x$ es caballero.

$$
\forall x\,\forall y\,\big(\mathrm{Acusa}(x,y)\to(\mathrm{Cab}(x)\leftrightarrow\neg\mathrm{Cab}(y))\big). \tag{A}
$$

Los hechos de la estación son:

$$
\begin{aligned}
&\forall x\,\big(\mathrm{Est}(x)\leftrightarrow x=\mathsf{alma}\vee x=\mathsf{benito}\vee x=\mathsf{celia}\big) &&\text{(en la estación están los tres)}\\
&\mathrm{Cab}(\mathsf{alma})\leftrightarrow\exists x\,(\mathrm{Est}(x)\wedge\neg\mathrm{Cab}(x)) &&\text{(dicho de Alma)}\\
&\mathrm{Acusa}(\mathsf{benito},\mathsf{alma})\wedge\mathrm{Acusa}(\mathsf{celia},\mathsf{benito}) &&\text{(dichos de Benito y Celia)}
\end{aligned}
$$

El dicho de Alma, «al menos uno de nosotros tres es bribón», ahora es un existencial restringido a la estación. El de Celia, «Benito miente», se escribe como una acusación, porque un vecino que miente es un bribón. Si en el dominio solo están los tres vecinos, distintos entre sí, desplegar el $\exists$ y la regla (A) devuelve exactamente los tres bicondicionales del capítulo 1:

$$
\mathrm{Cab}(\mathsf{alma})\leftrightarrow(\neg\mathrm{Cab}(\mathsf{alma})\vee\neg\mathrm{Cab}(\mathsf{benito})\vee\neg\mathrm{Cab}(\mathsf{celia})),\quad \mathrm{Cab}(\mathsf{benito})\leftrightarrow\neg\mathrm{Cab}(\mathsf{alma}),\quad \mathrm{Cab}(\mathsf{celia})\leftrightarrow\neg\mathrm{Cab}(\mathsf{benito}).
$$

**Proposición 4.7** (la solución no cambia). Si el dominio es $\{\text{Alma},\text{Benito},\text{Celia}\}$, con los tres distintos, el conjunto de fórmulas anterior se cumple si y solo si Alma y Celia son caballeros y Benito es bribón.

**Demostración · [Proposición 4.7](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#pc-mirador).** Supongamos que Alma es bribona. Entonces su dicho es falso: ningún vecino de la estación es bribón, y en particular ella no lo es, contradicción. Así, Alma es caballero, y su dicho es verdadero: hay al menos un bribón en la estación. Benito acusa a Alma, que es caballero, así que por (A) $\mathrm{Cab}(\mathsf{benito})\leftrightarrow\neg\mathrm{Cab}(\mathsf{alma})$ da que Benito es bribón. Celia acusa a Benito, que es bribón, y por (A) Celia es caballero. Recíprocamente, con Alma y Celia caballeros y Benito bribón, el dicho de Alma es verdadero (Benito es el bribón), la acusación de Benito es falsa y la de Celia, verdadera, de modo que (A) se cumple para los dos pares de $\mathrm{Acusa}$. $\square$

∎

La versión cuantificada permite agrandar el acertijo sin escribir fórmulas nuevas. En la reunión de la junta de vecinos, $n$ vecinos se sientan en ronda y cada uno dice «el que está a mi derecha es bribón». Con la función $\mathrm{der}$ basta una línea:

$$
\forall x\,\mathrm{Acusa}(x,\mathrm{der}(x)),\quad\text{y por (A)},\quad \forall x\,\big(\mathrm{Cab}(x)\leftrightarrow\neg\mathrm{Cab}(\mathrm{der}(x))\big).
$$

**Proposición 4.8** (la ronda de la junta). En una ronda de $n\ge2$ vecinos en la que cada uno acusa al de su derecha, el acertijo tiene exactamente 2 soluciones si $n$ es par y ninguna si $n$ es impar.

**Demostración · [Proposición 4.8](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#pc-ronda).** Numeremos los vecinos $0,1,\dots,n-1$ en el sentido de la ronda, de modo que $\mathrm{der}(i)=i+1$ módulo $n$. La fórmula dice que vecinos consecutivos tienen tipos opuestos, así que el tipo del vecino $0$ determina todos los demás: el vecino $i$ tiene el tipo del $0$ si $i$ es par y el opuesto si $i$ es impar. Falta cerrar la ronda: el vecino $n-1$ acusa al $0$, y debe tener el tipo opuesto al del $0$, es decir, $n-1$ debe ser impar. Si $n$ es par, se cumple, y hay dos soluciones (el vecino $0$ caballero o bribón). Si $n$ es impar, $n-1$ es par, el vecino $n-1$ tiene el mismo tipo que el $0$, y la acusación de cierre es imposible: no hay solución. $\square$

∎

*Diagrama: **La ronda de la junta.** Dos mesas redondas. A la izquierda, cuatro vecinos alternan caballero (C, azul) y bribón (B, rojo), y cada flecha «acusa al de la derecha» une colores distintos: hay solución. A la derecha, cinco vecinos: al recorrer la ronda alternando colores, el quinto queda con el mismo color que el primero, y la última flecha (punteada, con una cruz) une dos del mismo tipo. Con un número impar de vecinos no hay solución.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#04-diagrama-5))

Una sola fórmula cubre infinitas versiones del acertijo, y la demostración razona sobre todas a la vez. Esa es la ganancia del primer orden. El costo llega en el capítulo 6: para la lógica proposicional, la tabla de verdad decide siempre si algo se sigue; para la de primer orden no hay ningún algoritmo que lo decida.

### Práctica (en la terminal): Cuantificadores en Python: ∀ es `all` y ∃ es `any`

Vas a escribir el acertijo con cuantificadores, resolverlo probando todas las interpretaciones de $\mathrm{Cab}$ sobre los tres vecinos, comparar $\forall\exists$ con $\exists\forall$ y contar las soluciones de la ronda. Solo usa la biblioteca estándar. Trabaja en la carpeta `logica` del curso, con su entorno virtual (la creaste en el capítulo 1; si no la tienes, estos comandos la crean y la activan):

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

1. Guarda este programa como `cuantificadores.py`:

```
"""El acertijo de Mirador con cuantificadores, evaluado por fuerza bruta sobre un dominio finito.

∀ es all() y ∃ es any(). Sin bibliotecas. Uso: python cuantificadores.py
"""
from itertools import product

VECINOS = ["Alma", "Benito", "Celia"]                 # el dominio: quienes están en la estación Mirador
ACUSA = {("Benito", "Alma"), ("Celia", "Benito")}      # x acusa a y: «y es bribón»

def para_todo(dominio, p):
    return all(p(x) for x in dominio)

def existe(dominio, p):
    return any(p(x) for x in dominio)

def cumple(cab):
    """cab es la interpretación de Cab: el conjunto de los caballeros."""
    C = lambda x: x in cab
    # Alma: C(alma) ↔ ∃x ¬C(x)
    alma = C("Alma") == existe(VECINOS, lambda x: not C(x))
    # Toda acusación: ∀x ∀y (Acusa(x, y) → (C(x) ↔ ¬C(y)))
    acusaciones = para_todo(VECINOS, lambda x: para_todo(VECINOS, lambda y:
                            (x, y) not in ACUSA or C(x) == (not C(y))))
    return alma and acusaciones

soluciones = []
for bits in product([False, True], repeat=len(VECINOS)):
    cab = {v for v, b in zip(VECINOS, bits) if b}
    if cumple(cab):
        soluciones.append(sorted(cab))
print("Interpretaciones de Cab que cumplen todo:", soluciones)

# ∀x ∃y Acusa(x, y) frente a ∃y ∀x Acusa(x, y), en una ronda donde cada uno acusa al de su derecha
ronda = {(VECINOS[i], VECINOS[(i + 1) % 3]) for i in range(3)}
A = lambda x, y: (x, y) in ronda
print("Para todo x existe y, Acusa(x, y):", para_todo(VECINOS, lambda x: existe(VECINOS, lambda y: A(x, y))))
print("Existe y para todo x, Acusa(x, y):", existe(VECINOS, lambda y: para_todo(VECINOS, lambda x: A(x, y))))

# La ronda de n vecinos: ∀x (C(x) ↔ ¬C(der(x))), con der(x) = x + 1 módulo n
for n in range(2, 9):
    der = lambda x: (x + 1) % n
    total = sum(all(c[x] == (not c[der(x)]) for x in range(n)) for c in product([False, True], repeat=n))
    print(f"Ronda de {n} vecinos: {total} soluciones")
```

2. Córrelo:

```
# Windows
python cuantificadores.py

# macOS y Linux
python3 cuantificadores.py
```

3. Agrega a `ACUSA` el par `("Alma", "Benito")` y vuelve a correrlo. Después cámbialo por `("Alma", "Celia")`.

**Qué observar:** la única interpretación que cumple todo es `['Alma', 'Celia']`, la solución de siempre, ahora obtenida desde las fórmulas cuantificadas. En la ronda de tres, $\forall x\,\exists y$ da `True` y $\exists y\,\forall x$ da `False`. Las rondas pares tienen 2 soluciones y las impares, 0, como dice la [Proposición 4.8](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#pc-ronda). Si Alma acusa a Benito, la solución no cambia: Alma es caballero y dice la verdad. Si acusa a Celia, la lista queda vacía: una caballero no puede acusar a otra caballero. Fíjate en que `all` y `any` solo funcionan porque el dominio es finito y lo podemos recorrer.

## Deducción natural para los cuantificadores

El capítulo 3 dio, para cada conectivo, una regla para introducirlo y otra para eliminarlo. Los cuantificadores siguen el mismo plan, con una novedad: las reglas tienen **condiciones de uso** (*side conditions*) sobre las variables, y casi todos los errores al demostrar con cuantificadores vienen de saltarse una.

> **Imagínalo así.** Para demostrar que «todo triángulo tiene ángulos que suman 180°», el profesor dibuja *un* triángulo en el pizarrón, pero cuida de no usar nada propio de ese dibujo: ni que es isósceles ni que mide 10 cm. Como el triángulo era cualquiera, la conclusión vale para todos. Al revés, si sabemos que «alguien dejó la puerta abierta», podemos llamarlo «el culpable» y razonar sobre él, siempre que no supongamos que es alguien en particular.

Las cuatro reglas, con $\varphi[t/x]$ la sustitución sin captura de la sección anterior, son:

$$
\dfrac{\varphi[y/x]}{\forall x\,\varphi}\ \forall\mathrm{I}^{\,*}
\qquad
\dfrac{\forall x\,\varphi}{\varphi[t/x]}\ \forall\mathrm{E}
\qquad
\dfrac{\varphi[t/x]}{\exists x\,\varphi}\ \exists\mathrm{I}
\qquad
\dfrac{\exists x\,\varphi\qquad \begin{array}{c}\lbrack\varphi[y/x]\rbrack\\ \vdots\\ \chi\end{array}}{\chi}\ \exists\mathrm{E}^{\,**}
$$

- $\forall\mathrm{E}$ (**eliminación del universal**, *universal elimination*): de «todos» se pasa a cualquier caso particular $t$.
- $\exists\mathrm{I}$ (**introducción del existencial**): si $t$ cumple $\varphi$, alguien la cumple.
- $\forall\mathrm{I}^{*}$ (**introducción del universal**): si se demostró $\varphi$ para una variable $y$ **arbitraria**, vale para todos. Condición: $y$ no aparece libre en ningún supuesto abierto del que dependa la demostración de $\varphi[y/x]$, ni en $\forall x\,\varphi$.
- $\exists\mathrm{E}^{**}$ (**eliminación del existencial**): si alguien cumple $\varphi$, se le pone un nombre nuevo $y$, se supone $\varphi[y/x]$ y se razona hasta $\chi$; al cerrar, se descarta el supuesto. Condición: $y$ no aparece libre en $\exists x\,\varphi$, ni en $\chi$, ni en ningún otro supuesto abierto.

*Diagrama: **Las condiciones sobre la variable.** Dos cajas al estilo de Fitch. A la izquierda, $\forall\mathrm{I}$: se abre una caja con una variable $y$ nueva, sin supuestos sobre ella; al cerrarla con $\varphi[y/x]$ se escribe $\forall x\,\varphi$ afuera. A la derecha, $\exists\mathrm{E}$: se parte de $\exists x\,\varphi$, se abre una caja con el supuesto $\varphi[y/x]$ para un testigo $y$ nuevo, se llega a $\chi$ sin $y$ y se saca $\chi$ de la caja. En rojo, lo prohibido: que $y$ escape de su caja.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#04-diagrama-6))

Un ejemplo muestra para qué sirven las condiciones. Sin la condición de $\forall\mathrm{I}$, de la premisa $\mathrm{Cab}(y)$ se «demostraría» $\forall x\,\mathrm{Cab}(x)$: de que un vecino sea caballero, que todos lo son. Sin la condición de $\exists\mathrm{E}$, de $\exists x\,\mathrm{Cab}(x)$ y $\exists x\,\neg\mathrm{Cab}(x)$ se nombraría $y$ al testigo de las dos y se llegaría a $\mathrm{Cab}(y)\wedge\neg\mathrm{Cab}(y)$, una contradicción a partir de premisas que pueden ser verdaderas a la vez.

**Teorema 4.9** (∃∀ implica ∀∃). $\exists x\,\forall y\,R(x,y)\ \vdash\ \forall y\,\exists x\,R(x,y)$.

**Demostración · [Teorema 4.9](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#pc-ea-ae).** En estilo de Fitch, numerando las líneas:

1. $\exists x\,\forall y\,R(x,y)$ — premisa.
2. $\quad\forall y\,R(u,y)$ — supuesto para $\exists\mathrm{E}$, con $u$ nueva.
3. $\quad R(u,v)$ — $\forall\mathrm{E}$ en 2, con $v$ nueva.
4. $\quad\exists x\,R(x,v)$ — $\exists\mathrm{I}$ en 3, con $t=u$.
5. $\quad\forall y\,\exists x\,R(x,y)$ — $\forall\mathrm{I}$ en 4. La variable $v$ no aparece en el supuesto abierto 2 ni en la premisa 1.
6. $\forall y\,\exists x\,R(x,y)$ — $\exists\mathrm{E}$ en 1 y 2–5. La variable $u$ no aparece en 1 ni en la conclusión. $\square$

∎

El recíproco no se puede demostrar, y el intento muestra dónde falla. Partiendo de $\forall y\,\exists x\,R(x,y)$, para un $v$ arbitrario, $\forall\mathrm{E}$ da $\exists x\,R(x,v)$, y $\exists\mathrm{E}$ nos da un testigo $u$ con $R(u,v)$. Para llegar a $\forall y\,R(u,y)$ habría que aplicar $\forall\mathrm{I}$ sobre $v$, pero $v$ aparece en el supuesto abierto $R(u,v)$: la condición lo prohíbe. El testigo $u$ depende de $v$. Que el recíproco no se pueda demostrar de ninguna otra forma lo garantiza la corrección (capítulo 6) junto con un contramodelo (capítulo 5): la ronda de tres vecinos.

**Teorema 4.10** (De Morgan para cuantificadores). $\neg\exists x\,\varphi\ \vdash\ \forall x\,\neg\varphi$ y $\forall x\,\neg\varphi\ \vdash\ \neg\exists x\,\varphi$. Además, en la lógica clásica, $\neg\forall x\,\varphi\ \vdash\ \exists x\,\neg\varphi$.

**Demostración · [Teorema 4.10](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html#pc-demorgan).** *Primera.* Supongamos $\neg\exists x\,\varphi$ y tomemos $y$ nueva. Supongamos $\varphi[y/x]$; por $\exists\mathrm{I}$, $\exists x\,\varphi$, que contradice la premisa. Descartando el supuesto, $\neg\varphi[y/x]$ por $\neg\mathrm{I}$. Como $y$ no aparece en la premisa, $\forall\mathrm{I}$ da $\forall x\,\neg\varphi$.

*Segunda.* Supongamos $\forall x\,\neg\varphi$ y, para $\neg\mathrm{I}$, $\exists x\,\varphi$. Por $\exists\mathrm{E}$, con un testigo $y$ nuevo, suponemos $\varphi[y/x]$; por $\forall\mathrm{E}$, $\neg\varphi[y/x]$; de las dos, $\bot$, que no contiene $y$ y sale de la caja. Así, $\exists x\,\varphi$ lleva a $\bot$ y se concluye $\neg\exists x\,\varphi$.

*Tercera.* Supongamos $\neg\forall x\,\varphi$ y, por reducción al absurdo, $\neg\exists x\,\neg\varphi$. Por la primera parte aplicada a $\neg\varphi$, $\forall x\,\neg\neg\varphi$. Para $y$ nueva, $\forall\mathrm{E}$ da $\neg\neg\varphi[y/x]$ y la doble negación, $\varphi[y/x]$; por $\forall\mathrm{I}$, $\forall x\,\varphi$, que contradice la premisa. La reducción al absurdo concluye $\exists x\,\neg\varphi$. $\square$

∎

La tercera usa la doble negación, y por eso no vale en la **lógica intuicionista** del capítulo 3: allí, para afirmar $\exists x\,\neg\varphi$ hay que mostrar el testigo, y saber que «no todos cumplen $\varphi$» no dice cuál falla. Esa exigencia es la que hace que, en Lean y en Coq, una demostración de un existencial sea literalmente un programa que construye el testigo (capítulo 13).

> **En la práctica.** **Los cuantificadores en las bases de datos y en los demostradores.** Una consulta SQL es una fórmula de primer orden sobre las tablas, como mostró Edgar F. Codd en 1972: `EXISTS` es $\exists$, y SQL no tiene $\forall$, así que «los vecinos que acusan a todos los de la estación» se escribe con dos `NOT EXISTS` anidados, la ley de De Morgan de este capítulo. Los demostradores automáticos de primer orden, como Vampire y E, compiten cada año en la competencia CASC sobre problemas de la biblioteca pública TPTP, escritos en una sintaxis donde `![X]:` es $\forall x$ y `?[X]:` es $\exists x$. Y los solucionadores SMT, como Z3, aceptan cuantificadores en sus entradas, aunque con ellos pierden la garantía de responder siempre: es el precio del capítulo 6.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Escribe con $\sigma_M$: (a) «Celia acusa a alguien que no está en la estación»; (b) «todo bribón es acusado por algún caballero»; (c) «nadie se acusa a sí mismo».

**Pista.** En (b), el $\forall$ va con implicación y el $\exists$ con conjunción.

**Solución.** (a) $\exists x\,(\mathrm{Acusa}(\mathsf{celia},x)\wedge\neg\mathrm{Est}(x))$. (b) $\forall x\,(\neg\mathrm{Cab}(x)\to\exists y\,(\mathrm{Cab}(y)\wedge\mathrm{Acusa}(y,x)))$. (c) $\forall x\,\neg\mathrm{Acusa}(x,x)$.

**Ejercicio 4.2** ★☆☆. Calcula $\mathrm{VL}$ de $\varphi=\forall x\,(\mathrm{Acusa}(x,y)\to\exists y\,\mathrm{Acusa}(y,z))\wedge\mathrm{Cab}(x)$ y di qué apariciones de $x$ y de $y$ son libres.

**Pista.** Recorre el árbol y resta la variable de cada cuantificador al subir por él.

**Solución.** $\mathrm{VL}(\varphi)=\{x,y,z\}$. La $x$ de $\mathrm{Cab}(x)$ es libre y la de $\mathrm{Acusa}(x,y)$ está ligada por $\forall x$. La $y$ de $\mathrm{Acusa}(x,y)$ es libre y la de $\mathrm{Acusa}(y,z)$ está ligada por $\exists y$.

**Ejercicio 4.3** ★★☆. Calcula $(\forall y\,(\mathrm{Acusa}(x,y)\vee\exists x\,\mathrm{Acusa}(x,y)))[\mathrm{der}(y)/x]$ con la definición de sustitución sin captura.

**Pista.** El $\forall y$ captura la $y$ de $\mathrm{der}(y)$; el $\exists x$ interior no tiene $x$ libre que sustituir.

**Solución.** Como $y\in\mathrm{VL}(\mathrm{der}(y))$, se renombra $y$ por una variable nueva $z$: $\forall z\,(\mathrm{Acusa}(x,z)\vee\exists x\,\mathrm{Acusa}(x,z))$. Ahora se sustituye: la $x$ libre de $\mathrm{Acusa}(x,z)$ cambia y la de $\exists x$ queda igual. Resultado: $\forall z\,(\mathrm{Acusa}(\mathrm{der}(y),z)\vee\exists x\,\mathrm{Acusa}(x,z))$.

**Ejercicio 4.4** ★★☆. Demuestra en deducción natural $\forall x\,(\varphi\to\psi),\ \exists x\,\varphi\ \vdash\ \exists x\,\psi$, y señala dónde se usa la condición de $\exists\mathrm{E}$.

**Pista.** Abre la caja de $\exists\mathrm{E}$ con un testigo $u$ y usa $\forall\mathrm{E}$ con ese mismo $u$.

**Solución.** Supongamos $\varphi[u/x]$ con $u$ nueva. Por $\forall\mathrm{E}$, $\varphi[u/x]\to\psi[u/x]$; por $\to\mathrm{E}$, $\psi[u/x]$; por $\exists\mathrm{I}$, $\exists x\,\psi$. Como $u$ no aparece en $\exists x\,\varphi$, ni en $\exists x\,\psi$, ni en la premisa $\forall x\,(\varphi\to\psi)$, $\exists\mathrm{E}$ permite sacar $\exists x\,\psi$ de la caja.

**Ejercicio 4.5** ★★★. En una ronda de $n$ vecinos, cada uno dice «el que está a mi derecha y el que está a mi izquierda son del mismo tipo». Escribe la fórmula con $\mathrm{der}$ y una función $\mathrm{izq}$, y cuenta las soluciones según $n$.

**Pista.** Si $c_i$ es el tipo del vecino $i$, la condición es $c_i\leftrightarrow(c_{i-1}\leftrightarrow c_{i+1})$. Prueba con la práctica para $n$ de 3 a 9 antes de demostrar.

**Solución.** $\forall x\,(\mathrm{Cab}(x)\leftrightarrow(\mathrm{Cab}(\mathrm{izq}(x))\leftrightarrow\mathrm{Cab}(\mathrm{der}(x))))$. Con $1$ para caballero y $0$ para bribón, en aritmética módulo 2 es $c_{i+1}=c_{i-1}+c_i+1$. La sucesión queda determinada por $(c_0,c_1)$ y tiene período 3: $c_0,\ c_1,\ c_0+c_1+1,\ c_0,\ c_1,\dots$ Si $3\mid n$, las 4 elecciones de $(c_0,c_1)$ cierran la ronda: 4 soluciones. Si no, cerrar la ronda exige que los tres valores del período coincidan, $c_0=c_1=c_0+c_1+1$, y eso solo ocurre con $c_0=c_1=1$: una única solución, todos caballeros.

## Con la IA

### Prompt para la IA: Formalizar con contraejemplos

```
Te voy a dar frases sobre los vecinos de un barrio con los predicados Cab(x), Est(x) y Acusa(x, y). Para cada una, dame dos formalizaciones plausibles en primer orden, solo una correcta, y una situación con tres vecinos donde se distinguen. No me digas cuál es la correcta hasta que yo elija.
```

### Prompt para la IA: Revisar una deducción con cuantificadores

```
Te paso una demostración en deducción natural con ∀I y ∃E. Para cada uso de esas reglas, dime qué variable es la nueva, en qué supuestos abiertos aparece y si se cumple la condición de la regla. Si alguna falla, muéstrame qué conclusión falsa permitiría.
```

## La idea clave

La lógica de primer orden abre los átomos de la lógica proposicional: separa los individuos, nombrados por términos, de lo que se dice de ellos, escrito con predicados, y agrega $\forall$ y $\exists$. Con eso, una sola fórmula habla de todos los vecinos del barrio, y el acertijo de Mirador crece sin escribir fórmulas nuevas. El precio es la atención a las variables: el alcance decide qué liga cada cuantificador, la sustitución debe renombrar para no capturar, y las reglas $\forall\mathrm{I}$ y $\exists\mathrm{E}$ exigen variables nuevas. Y, sobre todo, el orden de los cuantificadores cambia el significado: ∀∃ no es ∃∀.

## Pruébate

### Pruébate

- **¿Por qué el silogismo de Sócrates no es válido en lógica proposicional?**
  Respuesta: Porque sus tres frases son átomos distintos; la validez depende de la estructura interna (el mismo predicado y el «todos»), que solo la lógica de primer orden ve.
- **¿Qué diferencia hay entre un término y una fórmula?**
  Respuesta: Un término nombra un objeto ($\mathrm{der}(\mathsf{alma})$); una fórmula afirma algo y puede ser verdadera o falsa ($\mathrm{Cab}(\mathrm{der}(\mathsf{alma}))$).
- **¿Por qué «todo vecino de la estación es caballero» no se escribe $\forall x\,(\mathrm{Est}(x)\wedge\mathrm{Cab}(x))$?**
  Respuesta: Porque esa fórmula dice además que todos los vecinos están en la estación; el universal restringido va con implicación.
- **¿Qué es la captura de variables?**
  Respuesta: Que al sustituir, una variable libre del término quede ligada por un cuantificador de la fórmula, y cambie el significado. Se evita renombrando la variable ligada.
- **¿Cuántas soluciones tiene la ronda de la junta con 6 vecinos? ¿Y con 7?**
  Respuesta: Con 6, dos (alternando caballero y bribón, empezando por uno u otro). Con 7, ninguna.
- **¿Por qué $\forall y\,\exists x\,R(x,y)\vdash\exists x\,\forall y\,R(x,y)$ no se puede demostrar?**
  Respuesta: Porque el testigo de $\exists x$ depende de $y$; para generalizar sobre $y$ habría que usar $\forall\mathrm{I}$ con $y$ presente en un supuesto abierto, lo que la regla prohíbe.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los cuantificadores generalizados, como «la mayoría» o «infinitos», y por qué «la mayoría de los vecinos son caballeros» no se puede escribir en primer orden?
   Pista: busca «generalized quantifiers most not first-order definable».
2. ¿Qué es la notación de Peano y Russell con puntos en lugar de paréntesis, la de los *Principia Mathematica*?
   Pista: busca «Principia Mathematica dot notation scope».
3. ¿Cómo funcionan los índices de De Bruijn y qué problema resuelven en los compiladores de lenguajes funcionales?
   Pista: busca «De Bruijn indices capture-avoiding substitution».
4. ¿Qué es la lógica de primer orden con varios tipos (*many-sorted*) y por qué la usa el estándar SMT-LIB?
   Pista: busca «many-sorted first-order logic SMT-LIB sorts».
5. ¿Por qué los lingüistas dicen que «todos los vecinos acusan a alguien» es ambigua, y cómo la desambiguan las gramáticas formales?
   Pista: busca «quantifier scope ambiguity Montague».

## Para saber más

### Para saber más

- [forall x: Calgary](https://forallx.openlogicproject.org/) · libro abierto de introducción a la lógica, con un capítulo largo de formalización en primer orden, en inglés
- [Classical Logic](https://plato.stanford.edu/entries/logic-classical/) · la entrada de la Enciclopedia de Filosofía de Stanford, con la sintaxis y la deducción de primer orden, en inglés
- [The TPTP Problem Library](https://www.tptp.org/) · los problemas de primer orden con que se prueban los demostradores automáticos, en inglés
- [Frege's Logic](https://plato.stanford.edu/entries/frege-logic/) · cómo Frege introdujo los cuantificadores en el Begriffsschrift de 1879, en inglés
