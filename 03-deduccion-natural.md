---
titulo: "Deducción natural y cálculo de secuentes"
curso: "Lógica simbólica"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Deducción natural y cálculo de secuentes

*Una tabla de verdad calcula; una demostración razona. Con veinte variables la tabla ya tiene un millón de filas, y en la lógica de predicados ni siquiera existe. Este capítulo arma sistemas para demostrar con reglas que una máquina puede comprobar paso a paso: la deducción natural de Gentzen, con su versión en cajas de Fitch, el cálculo de secuentes y los sistemas de Hilbert.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html.

El material de Computación está en proceso de curado: puede tener errores.

## Demostrar en lugar de calcular

En el capítulo 2, para saber que $\{A, B, C\} \models a \wedge \neg b \wedge c$ revisamos las ocho filas de la tabla del acertijo de Mirador. En el capítulo 1 hicimos otra cosa: razonamos. «Si Alma fuera bribona, su frase sería verdadera; un bribón no dice verdades; luego Alma es caballero». Ese razonamiento no recorre filas: encadena pasos, cada uno justificado por una regla. Con tres variables las dos maneras cuestan lo mismo. Con cien, la tabla es imposible y el razonamiento puede seguir teniendo diez líneas.

> **Imagínalo así.** Piensa en un notario que revisa un contrato. No comprueba si cada cláusula «es verdad en todos los mundos posibles»: comprueba que cada paso esté permitido por la ley y cite el artículo que lo autoriza. Un sistema de demostración es eso: una lista corta de pasos permitidos, y una demostración es una cadena de pasos donde cada uno cita su regla. Revisarla es mecánico, aunque encontrarla requiera ingenio.

Un **sistema de demostración** (*proof system*) es un conjunto de reglas que dicen qué fórmulas se pueden escribir a partir de otras. Escribimos $\Gamma \vdash \varphi$ («de $\Gamma$ se **deriva** $\varphi$») cuando existe una **demostración** o **derivación** (*proof*, *derivation*) de $\varphi$ que solo usa las premisas de $\Gamma$. El símbolo $\vdash$ (el **torniquete**, *turnstile*, que viene de Frege) es sintáctico: habla de reglas aplicadas a cadenas. El $\models$ del capítulo 2 es semántico: habla de valuaciones. Las dos preguntas que unen los dos mundos son:

- **Corrección** (*soundness*): si $\Gamma \vdash \varphi$, entonces $\Gamma \models \varphi$. Las reglas no permiten demostrar falsedades.
- **Completitud** (*completeness*): si $\Gamma \models \varphi$, entonces $\Gamma \vdash \varphi$. Las reglas alcanzan para demostrar toda consecuencia.

Para la lógica proposicional, los tres sistemas de este capítulo son correctos y completos; la sección del cálculo de secuentes lo demuestra para uno de ellos, y el capítulo 6 lo hace para la lógica de primer orden, donde la completitud es un teorema profundo de Gödel. ¿Para qué, si las tablas ya deciden todo? Porque las demostraciones pueden ser mucho más cortas, porque en la lógica de predicados no hay tablas, y porque los asistentes de demostración del capítulo 13, como Lean, usan estas reglas.

La **deducción natural** (*natural deduction*) nació en 1934, por partida doble: Gerhard Gentzen la presentó en su tesis *Investigaciones sobre la deducción lógica* (publicada en 1934 y 1935) y Stanisław Jaśkowski publicó ese mismo año un sistema equivalente. Los dos querían lo mismo: un sistema que se pareciera al modo en que razonan los matemáticos, con supuestos que se hacen y se descargan, en vez de los axiomas rígidos de Frege y Hilbert. Dag Prawitz lo estudió a fondo en 1965, y Frederic Fitch popularizó en 1952 la notación en cajas que usan casi todos los libros de introducción.

*Diagrama: **Calcular frente a demostrar.** A la izquierda, el camino semántico: la tabla de verdad del acertijo de Mirador, con sus 8 filas, y la flecha que la recorre entera para concluir $\models$. A la derecha, el camino sintáctico: una columna de 16 líneas numeradas, cada una con su regla a la derecha, que termina en $a \wedge \neg b \wedge c$ y concluye $\vdash$. Abajo, el puente entre los dos: la corrección ($\vdash$ implica $\models$) y la completitud ($\models$ implica $\vdash$). Con 100 variables, la tabla tendría $2^{100}$ filas; la demostración podría seguir teniendo una página.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#03-diagrama-1))

## Reglas de introducción y eliminación para cada conectivo

La idea de Gentzen es que cada conectivo tiene dos reglas, o dos grupos: una de **introducción** (*introduction*), que dice cómo se llega a una fórmula con ese conectivo, y una de **eliminación** (*elimination*), que dice qué se puede sacar de ella. Las reglas se escriben como fracciones: arriba las premisas, abajo la conclusión, y a la derecha el nombre. Por ejemplo, la introducción de la conjunción dice que de $\varphi$ y de $\psi$ se obtiene $\varphi \wedge \psi$:

$$
\dfrac{\varphi \qquad \psi}{\varphi \wedge \psi}\;{\wedge}\mathrm{I} \qquad\qquad \dfrac{\varphi \wedge \psi}{\varphi}\;{\wedge}\mathrm{E}_1 \qquad\qquad \dfrac{\varphi \wedge \psi}{\psi}\;{\wedge}\mathrm{E}_2
$$

Las de la disyunción son asimétricas. Introducir $\varphi \vee \psi$ es fácil: basta tener una de las dos. Eliminarla requiere un **razonamiento por casos**: si de $\varphi$ se llega a $\chi$ y de $\psi$ también, entonces de $\varphi \vee \psi$ se llega a $\chi$. Los corchetes $[\varphi]^u$ marcan un **supuesto** (*assumption*) que la regla **descarga** (*discharges*): se usó para llegar a $\chi$, pero la conclusión ya no depende de él. La etiqueta $u$ dice qué aplicación de la regla lo descargó.

$$
\dfrac{\varphi}{\varphi \vee \psi}\;{\vee}\mathrm{I}_1 \qquad \dfrac{\psi}{\varphi \vee \psi}\;{\vee}\mathrm{I}_2 \qquad \dfrac{\varphi \vee \psi \qquad \begin{matrix}[\varphi]^u\\ \vdots\\ \chi\end{matrix} \qquad \begin{matrix}[\psi]^w\\ \vdots\\ \chi\end{matrix}}{\chi}\;{\vee}\mathrm{E}^{u,w}
$$

La implicación se introduce suponiendo el antecedente, y se elimina con el *modus ponens*:

$$
\dfrac{\begin{matrix}[\varphi]^u\\ \vdots\\ \psi\end{matrix}}{\varphi \to \psi}\;{\to}\mathrm{I}^u \qquad\qquad \dfrac{\varphi \qquad \varphi \to \psi}{\psi}\;{\to}\mathrm{E}
$$

La negación se trata con la constante $\bot$, lo absurdo. Negar $\varphi$ es mostrar que suponerla lleva al absurdo; tener a la vez $\varphi$ y $\neg\varphi$ es el absurdo; y del absurdo se sigue cualquier cosa (*ex falso quodlibet*):

$$
\dfrac{\begin{matrix}[\varphi]^u\\ \vdots\\ \bot\end{matrix}}{\neg\varphi}\;{\neg}\mathrm{I}^u \qquad \dfrac{\varphi \qquad \neg\varphi}{\bot}\;{\neg}\mathrm{E} \qquad \dfrac{\bot}{\varphi}\;{\bot}\mathrm{E} \qquad \dfrac{\begin{matrix}[\neg\varphi]^u\\ \vdots\\ \bot\end{matrix}}{\varphi}\;\mathrm{RAA}^u
$$

La última, la **reducción al absurdo** (*reductio ad absurdum*, RAA), es distinta de ${\neg}\mathrm{I}$: supone $\neg\varphi$, llega al absurdo y concluye $\varphi$, sin negación. Volveremos a ella en la sección sobre la lógica intuicionista, porque es la regla que la separa de la clásica. Por último, el bicondicional se maneja como dos implicaciones:

$$
\dfrac{\begin{matrix}[\varphi]^u\\ \vdots\\ \psi\end{matrix} \qquad \begin{matrix}[\psi]^w\\ \vdots\\ \varphi\end{matrix}}{\varphi \leftrightarrow \psi}\;{\leftrightarrow}\mathrm{I}^{u,w} \qquad \dfrac{\varphi \leftrightarrow \psi \qquad \varphi}{\psi}\;{\leftrightarrow}\mathrm{E}_1 \qquad \dfrac{\varphi \leftrightarrow \psi \qquad \psi}{\varphi}\;{\leftrightarrow}\mathrm{E}_2
$$

**Definición 3.1** (derivación en deducción natural). Una **derivación** en deducción natural es un árbol finito cuyas hojas son supuestos, cada nodo interno se obtiene de sus hijos por una de las reglas, y cada supuesto está **abierto** o **descargado** por alguna regla que está debajo de él en su rama. Escribimos $\Gamma \vdash \varphi$ si hay una derivación con raíz $\varphi$ cuyos supuestos abiertos están todos en $\Gamma$. El sistema con todas las reglas se llama **NK** (clásico); sin la regla RAA, **NJ** (intuicionista).

*Diagrama: **Las reglas de la deducción natural, en una tabla.** Una fila por conectivo ($\wedge$, $\vee$, $\to$, $\neg$, $\leftrightarrow$ y $\bot$) y dos columnas: a la izquierda, en morado, cómo se introduce; a la derecha, en verde, cómo se elimina. Las reglas que descargan supuestos (${\vee}\mathrm{E}$, ${\to}\mathrm{I}$, ${\neg}\mathrm{I}$, ${\leftrightarrow}\mathrm{I}$ y RAA) llevan un recuadro punteado sobre la premisa, que representa la subdemostración. En la última fila, en ámbar, RAA, la única regla que no está en la lógica intuicionista.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#03-diagrama-2))

Las dos reglas de cada conectivo están en armonía: la eliminación no saca más de lo que la introducción puso. Prawitz demostró en 1965 que toda derivación se puede **normalizar**, quitando los desvíos de introducir y eliminar enseguida, el análogo de la eliminación del corte que veremos con los secuentes.

## Supuestos que se descargan: la implicación y la reducción al absurdo

La regla ${\to}\mathrm{I}$ es el corazón de la deducción natural, y es lo que hace todo matemático al demostrar «si P, entonces Q»: supone P, razona hasta Q y concluye la implicación, que ya no depende del supuesto. Veamos tres derivaciones.

**Ejemplo 3.2** (⊢ p → (q → p)). Suponemos $p$ (etiqueta 1) y $q$ (etiqueta 2). Como ya tenemos $p$, ${\to}\mathrm{I}$ descarga $q$ y da $q \to p$; otra ${\to}\mathrm{I}$ descarga $p$:

$$
\dfrac{\dfrac{[p]^1}{q \to p}\;{\to}\mathrm{I}^2}{p \to (q \to p)}\;{\to}\mathrm{I}^1
$$

El supuesto $q$ se descargó sin haberse usado: está permitido, y dice que una verdad se sigue de cualquier cosa. La lógica relevante, que no lo permite, queda como pregunta para investigar al final del capítulo.

**Ejemplo 3.3** (⊢ (p → q) → (¬q → ¬p)). Suponemos $p \to q$ (1), $\neg q$ (2) y $p$ (3). De $p$ y $p \to q$ sale $q$; con $\neg q$, el absurdo. Descargamos en orden inverso:

$$
\dfrac{\dfrac{\dfrac{\dfrac{\dfrac{[p]^3 \qquad [p \to q]^1}{q}\;{\to}\mathrm{E} \qquad [\neg q]^2}{\bot}\;{\neg}\mathrm{E}}{\neg p}\;{\neg}\mathrm{I}^3}{\neg q \to \neg p}\;{\to}\mathrm{I}^2}{(p \to q) \to (\neg q \to \neg p)}\;{\to}\mathrm{I}^1
$$

Es la contrarrecíproca, que en el capítulo 2 vimos como equivalencia semántica.

**Ejemplo 3.4** (¬¬p ⊢ p). Suponemos $\neg p$ (1). Con la premisa $\neg\neg p$, ${\neg}\mathrm{E}$ da el absurdo, y RAA descarga $\neg p$ y concluye $p$:

$$
\dfrac{\dfrac{[\neg p]^1 \qquad \neg\neg p}{\bot}\;{\neg}\mathrm{E}}{p}\;\mathrm{RAA}^1
$$

Esta derivación **necesita** RAA: con ${\neg}\mathrm{I}$ solo obtendríamos $\neg\neg p$ otra vez.

Ahora podemos ver por qué las reglas son correctas. Una regla es **correcta** si, cuando sus premisas son consecuencia de sus supuestos abiertos, la conclusión es consecuencia de los suyos.

**Teorema 3.5** (corrección de la deducción natural). Si $\Gamma \vdash \varphi$ en NK, entonces $\Gamma \models \varphi$.

**Demostración · [Teorema 3.5](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#c3-correccion).** Por inducción sobre la altura de la derivación demostramos: si $\mathcal D$ deriva $\varphi$ con supuestos abiertos en $\Delta$, entonces $\Delta \models \varphi$. **Hoja**: $\mathcal D$ es el supuesto $\varphi$, y $\{\varphi\} \models \varphi$. **Regla**: miramos la última. ${\wedge}\mathrm{I}$: si $\Delta_1 \models \varphi$ y $\Delta_2 \models \psi$, toda valuación que satisface $\Delta_1 \cup \Delta_2$ satisface las dos, y por la tabla, $\varphi \wedge \psi$. ${\to}\mathrm{I}$: la subderivación da $\Delta \cup \{\varphi\} \models \psi$, y por el teorema de deducción semántica del capítulo 2, $\Delta \models \varphi \to \psi$. ${\to}\mathrm{E}$: si $v$ satisface $\Delta$, satisface $\varphi$ y $\varphi \to \psi$, y la tabla obliga $\psi$. ${\vee}\mathrm{E}$: si $v$ satisface $\Delta$ y $\varphi \vee \psi$, satisface $\varphi$ o $\psi$; en el primer caso satisface $\Delta \cup \{\varphi\}$ y por la hipótesis inductiva, $\chi$; el segundo es igual. ${\neg}\mathrm{I}$: si $\Delta \cup \{\varphi\} \models \bot$, ninguna valuación satisface $\Delta$ y $\varphi$ a la vez, así que las que satisfacen $\Delta$ dan $\varphi = 0$ y $\neg\varphi = 1$. ${\neg}\mathrm{E}$: una valuación que satisficiera $\Delta$ satisfaría $\varphi$ y $\neg\varphi$, lo que es imposible; así que nada satisface $\Delta$ y $\Delta \models \bot$ se cumple. ${\bot}\mathrm{E}$: si $\Delta \models \bot$, ninguna valuación satisface $\Delta$ y $\Delta \models \varphi$ vale sin condiciones. RAA: si $\Delta \cup \{\neg\varphi\} \models \bot$, toda $v$ que satisface $\Delta$ da $\neg\varphi = 0$, es decir, $\varphi = 1$. Las reglas ${\vee}\mathrm{I}$, ${\wedge}\mathrm{E}$ y las del bicondicional se comprueban igual con sus tablas. $\blacksquare$

∎

*Diagrama: **Cómo se abre y se cierra un supuesto.** De arriba abajo, la demostración de la contrarrecíproca en el estilo de cajas. Cada supuesto abre una caja (①, ②, ③), anidada dentro de la anterior; dentro de una caja se puede usar todo lo que está arriba en ella y en las cajas que la contienen. Al llegar a $\bot$ en la caja más interna, ${\neg}\mathrm{I}$ la cierra y deja $\neg p$ afuera (④); luego ${\to}\mathrm{I}$ cierra la caja de $\neg q$ (⑤) y la de $p \to q$ (⑥). La flecha punteada muestra las líneas que cita la regla ${\to}\mathrm{E}$ de la línea 4. Lo que queda fuera de todas las cajas no depende de ningún supuesto: es un teorema.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#03-diagrama-3))

## Demostraciones en árbol y al estilo de Fitch

Los árboles de Gentzen son elegantes, pero crecen hacia los costados y repiten subderivaciones. La notación de **Fitch** (*Fitch-style*) escribe la misma demostración como una lista numerada de líneas, cada una con su justificación, y marca los supuestos con barras verticales que se abren y se cierran: una barra por caja. Dentro de una caja se puede citar cualquier línea anterior que esté en ella o en una caja que la contenga, pero nunca una línea de una caja ya cerrada.

La conmutatividad de la conjunción, $\vdash p \wedge q \to q \wedge p$, en los dos estilos:

$$
\dfrac{\dfrac{\dfrac{[p \wedge q]^1}{q}\;{\wedge}\mathrm{E}_2 \qquad \dfrac{[p \wedge q]^1}{p}\;{\wedge}\mathrm{E}_1}{q \wedge p}\;{\wedge}\mathrm{I}}{p \wedge q \to q \wedge p}\;{\to}\mathrm{I}^1
$$

| Línea | Fórmula | Justificación |
|---|---|---|
| 1 | │ $p \wedge q$ | supuesto |
| 2 | │ $q$ | ${\wedge}\mathrm{E}_2$ 1 |
| 3 | │ $p$ | ${\wedge}\mathrm{E}_1$ 1 |
| 4 | │ $q \wedge p$ | ${\wedge}\mathrm{I}$ 2, 3 |
| 5 | $p \wedge q \to q \wedge p$ | ${\to}\mathrm{I}$ 1–4 |

*Diagrama: **La misma demostración, en árbol y en Fitch.** A la izquierda, el árbol de Gentzen de $p \wedge q \to q \wedge p$: el supuesto $p \wedge q$ aparece dos veces, en dos hojas, con la etiqueta 1 que lo une a la regla ${\to}\mathrm{I}$ que lo descarga, abajo. A la derecha, la versión de Fitch: cinco líneas numeradas, con la caja del supuesto (líneas 1 a 4) marcada por una barra vertical morada y la línea 5 fuera de ella. El árbol muestra la estructura; la lista es más fácil de escribir y de revisar.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#03-diagrama-4))

Con estas reglas podemos rehacer, dentro del sistema, la solución del acertijo de Mirador que el capítulo 1 justificó con la semántica. Las premisas son los tres dichos, $A$, $B$ y $C$, y la conclusión, $a \wedge \neg b \wedge c$:

| Línea | Fórmula | Justificación |
|---|---|---|
| 1 | $a \leftrightarrow (\neg a \vee \neg b \vee \neg c)$ | premisa ($A$) |
| 2 | $b \leftrightarrow \neg a$ | premisa ($B$) |
| 3 | $c \leftrightarrow \neg b$ | premisa ($C$) |
| 4 | │ $\neg a$ | supuesto |
| 5 | │ $\neg a \vee \neg b$ | ${\vee}\mathrm{I}_1$ 4 |
| 6 | │ $\neg a \vee \neg b \vee \neg c$ | ${\vee}\mathrm{I}_1$ 5 |
| 7 | │ $a$ | ${\leftrightarrow}\mathrm{E}_2$ 1, 6 |
| 8 | │ $\bot$ | ${\neg}\mathrm{E}$ 7, 4 |
| 9 | $a$ | RAA 4–8 |
| 10 | │ $b$ | supuesto |
| 11 | │ $\neg a$ | ${\leftrightarrow}\mathrm{E}_1$ 2, 10 |
| 12 | │ $\bot$ | ${\neg}\mathrm{E}$ 9, 11 |
| 13 | $\neg b$ | ${\neg}\mathrm{I}$ 10–12 |
| 14 | $c$ | ${\leftrightarrow}\mathrm{E}_2$ 3, 13 |
| 15 | $a \wedge \neg b$ | ${\wedge}\mathrm{I}$ 9, 13 |
| 16 | $a \wedge \neg b \wedge c$ | ${\wedge}\mathrm{I}$ 15, 14 |

Las líneas 4 a 9 son el argumento «si Alma fuera bribona, diría una verdad»: la caja supone $\neg a$, llega al absurdo y RAA concluye $a$. Las líneas 10 a 13 son «si Benito fuera caballero, Alma sería bribona», y la línea 14 lee el dicho de Celia. Como $\{A, B, C\} \vdash a \wedge \neg b \wedge c$, por la corrección también $\{A, B, C\} \models a \wedge \neg b \wedge c$: ninguna valuación que cumpla los tres dichos da otro reparto de papeles. La demostración tiene 16 líneas y no dependería del número de vecinos que no aparecen en ella; la tabla, en cambio, se duplica con cada vecino nuevo.

> **Laboratorio interactivo: El asistente de deducción natural: elige la regla en cada paso y construye la demostración en árbol**
>
> Elige un objetivo de la lista. El asistente trabaja hacia atrás, como un asistente de demostración: muestra la meta abierta con sus supuestos, y tú eliges la regla que la produce (una introducción) o un supuesto que quieres usar (una eliminación). Cada regla puede abrir metas nuevas. El árbol de abajo crece con cada paso; las metas abiertas están en ámbar y las cerradas, en verde. Cuando no queda ninguna, la demostración está completa. «Deshacer» vuelve un paso atrás. Prueba el acertijo de Mirador: empieza con ${\wedge}\mathrm{I}$.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#03-lab-1

### Práctica (en el navegador): Revisa una demostración de Fitch con un verificador en línea

Abre el [editor y verificador de deducción natural](https://proofs.openlogicproject.org/) de Kevin Klement, del Open Logic Project, que usa el sistema del libro abierto *forall x: Calgary*. Es público, gratuito y no pide registro. En ese sistema las variables son letras mayúsculas, RAA se llama IP (*indirect proof*), y las justificaciones se escriben como dice la página, por ejemplo `&I 1,2`.

1. Deja marcada la opción TFL. En «Premises» escribe `A <-> ((~A v ~B) v ~C), B <-> ~A, C <-> ~B` y en «Conclusion», `(A & ~B) & C`. Pulsa el botón para crear el problema.
2. Copia las líneas 4 a 16 de la demostración del acertijo de esta sección: usa los botones para abrir una subdemostración (un supuesto) y para salir de ella, y escribe cada justificación con los números de línea.
3. Pulsa el botón para revisar la demostración. Luego cambia la justificación de la línea 12 para que cite la línea 7 en vez de la 9.

**Qué observar:** con las 16 líneas, el verificador acepta la demostración. Cuando la línea 12 cita la 7, la rechaza: la línea 7 está dentro de una caja que ya se cerró en la línea 9, y su $a$ dependía del supuesto $\neg a$. Esa es la regla de las cajas de Fitch, comprobada por un programa. Fíjate también en cómo nombra el sistema las reglas del bicondicional y de la negación; los nombres cambian de un libro a otro, pero las reglas son las mismas.

## Lógica clásica e intuicionista: el tercero excluido

La regla RAA y la ley del tercero excluido, $\varphi \vee \neg\varphi$, son dos caras de la misma moneda. En NK, el tercero excluido se demuestra, y la demostración es curiosa: no muestra cuál de los dos lados vale.

**Proposición 3.6** (el tercero excluido en NK). $\vdash_{NK} p \vee \neg p$.

**Demostración · [Proposición 3.6](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#c3-tnd)**

| Línea | Fórmula | Justificación |
|---|---|---|
| 1 | │ $\neg(p \vee \neg p)$ | supuesto |
| 2 | │ │ $p$ | supuesto |
| 3 | │ │ $p \vee \neg p$ | ${\vee}\mathrm{I}_1$ 2 |
| 4 | │ │ $\bot$ | ${\neg}\mathrm{E}$ 3, 1 |
| 5 | │ $\neg p$ | ${\neg}\mathrm{I}$ 2–4 |
| 6 | │ $p \vee \neg p$ | ${\vee}\mathrm{I}_2$ 5 |
| 7 | │ $\bot$ | ${\neg}\mathrm{E}$ 6, 1 |
| 8 | $p \vee \neg p$ | RAA 1–7 |

Solo la última línea usa RAA. Las líneas 1 a 7 son intuicionistas y demuestran, con ${\neg}\mathrm{I}$ en lugar de RAA, que $\vdash_{NJ} \neg\neg(p \vee \neg p)$. $\blacksquare$

∎

A comienzos del siglo XX, el matemático holandés L. E. J. Brouwer sostuvo que una demostración de «existe un $x$ con tal propiedad» debe **construir** ese $x$, y que demostrar $\varphi \vee \psi$ es demostrar $\varphi$ o demostrar $\psi$, sabiendo cuál. Con esa lectura, $\varphi \vee \neg\varphi$ no es evidente: para un problema abierto, como la conjetura de Goldbach, no tenemos ni una demostración ni una refutación. Arend Heyting formalizó en 1930 la **lógica intuicionista** (*intuitionistic logic*), que en deducción natural es NJ: todas las reglas salvo RAA (con ${\bot}\mathrm{E}$, que sí se conserva). La lectura de Brouwer, Heyting y Kolmogórov, llamada **interpretación BHK**, dice qué cuenta como demostración de cada conectivo: de $\varphi \wedge \psi$, un par de demostraciones; de $\varphi \vee \psi$, una de las dos con una etiqueta que diga cuál; de $\varphi \to \psi$, un **método** que convierte demostraciones de $\varphi$ en demostraciones de $\psi$; de $\neg\varphi$, un método que convierte demostraciones de $\varphi$ en demostraciones de $\bot$.

Un ejemplo clásico muestra la diferencia. **Existen irracionales $x$ e $y$ tales que $x^y$ es racional.** Demostración clásica: o $\sqrt2^{\sqrt2}$ es racional o no lo es (tercero excluido). Si lo es, tomamos $x = y = \sqrt2$. Si no, tomamos $x = \sqrt2^{\sqrt2}$ e $y = \sqrt2$, porque $x^y = \sqrt2^{2} = 2$. La demostración es correcta, pero no dice cuál de los dos pares sirve. (Por el teorema de Gelfond-Schneider, $\sqrt2^{\sqrt2}$ es irracional, pero eso es otra demostración, mucho más difícil.)

**Proposición 3.7** (tres formas del razonamiento clásico). En NJ, cada uno de estos principios permite derivar los otros dos: el tercero excluido $\varphi \vee \neg\varphi$; la eliminación de la doble negación $\neg\neg\varphi \to \varphi$; y la regla RAA. Agregar cualquiera de ellos a NJ da NK.

**Demostración · [Proposición 3.7](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#c3-equiv-clasicas).** **RAA da la doble negación**: es el ejemplo [Ejemplo 3.4](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#c3-ej-dne) seguido de ${\to}\mathrm{I}$. **La doble negación da el tercero excluido**: por [Proposición 3.6](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#c3-tnd), NJ deriva $\neg\neg(\varphi \vee \neg\varphi)$, y la doble negación da $\varphi \vee \neg\varphi$. **El tercero excluido da RAA**: supongamos una derivación de $\bot$ desde $\neg\varphi$. Hacemos ${\vee}\mathrm{E}$ sobre $\varphi \vee \neg\varphi$: en el caso $\varphi$ ya terminamos; en el caso $\neg\varphi$, la derivación da $\bot$ y ${\bot}\mathrm{E}$ da $\varphi$. En los dos casos se obtiene $\varphi$, con el supuesto $\neg\varphi$ descargado, que es lo que hace RAA. $\blacksquare$

∎

La lógica intuicionista no es más débil por capricho: lo que pierde en teoremas lo gana en información. Una demostración intuicionista de $\exists x\, P(x)$ contiene un algoritmo para calcular $x$, y una de $\varphi \vee \psi$ dice cuál lado vale. Esa es la base de la correspondencia de Curry-Howard del capítulo 13, que lee las demostraciones de NJ como programas: la regla ${\to}\mathrm{I}$ es definir una función y ${\to}\mathrm{E}$ es aplicarla. Rocq (antes Coq) y Agda son intuicionistas por omisión; Lean también construye su lógica de forma constructiva y agrega el tercero excluido como un teorema de su biblioteca `Classical`, que se usa cuando hace falta. Valery Glivenko demostró en 1929 que, en la lógica proposicional, $\varphi$ es una tautología clásica si y solo si $\neg\neg\varphi$ es demostrable en NJ, así que nada se pierde «del todo». La semántica que corresponde a NJ, con mundos y accesibilidad, es la de Kripke, que el capítulo 10 presenta para la lógica modal.

*Diagrama: **Lo clásico y lo intuicionista.** En el centro, el núcleo común NJ: las reglas de introducción y eliminación y ${\bot}\mathrm{E}$. Alrededor, tres principios en ámbar: RAA, la doble negación $\neg\neg\varphi \to \varphi$ y el tercero excluido $\varphi \vee \neg\varphi$, unidos por flechas que dicen que cada uno deriva los otros dos en NJ. Cualquiera de los tres convierte NJ en NK. Abajo, a la izquierda, lo que NJ sí demuestra: $\neg\neg(p \vee \neg p)$ y $p \to \neg\neg p$; a la derecha, lo que solo demuestra NK: $p \vee \neg p$, $\neg\neg p \to p$ y la ley de Peirce, $((p \to q) \to p) \to p$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#03-diagrama-5))

## El cálculo de secuentes de Gentzen y la eliminación del corte

En la misma tesis de 1934, Gentzen presentó un segundo sistema, pensado no para escribir demostraciones sino para **estudiarlas**: el **cálculo de secuentes** (*sequent calculus*). Su objeto es el **secuente** (*sequent*) $\Gamma \Rightarrow \Delta$, con $\Gamma$ y $\Delta$ listas finitas de fórmulas, que se lee: «si todas las de $\Gamma$ son verdaderas, alguna de las de $\Delta$ lo es». Formalmente, el secuente es **válido** si toda valuación que satisface todas las fórmulas de $\Gamma$ satisface alguna de $\Delta$; es decir, si $\bigwedge\Gamma \to \bigvee\Delta$ es una tautología (con la conjunción vacía verdadera y la disyunción vacía falsa). El secuente $\Rightarrow \varphi$ dice que $\varphi$ es válida; el secuente vacío $\Rightarrow$ dice algo imposible.

En lugar de reglas de introducción y eliminación, cada conectivo tiene una regla para cuando aparece a la **izquierda** (L) y otra para cuando aparece a la **derecha** (R) de la flecha. Usamos la versión llamada **G3cp**, sin reglas estructurales, donde $\Gamma$ y $\Delta$ son contextos que se copian:

$$
\dfrac{}{p, \Gamma \Rightarrow \Delta, p}\;\mathrm{Ax} \qquad \dfrac{}{\bot, \Gamma \Rightarrow \Delta}\;{\mathrm L}\bot \qquad \dfrac{\varphi, \psi, \Gamma \Rightarrow \Delta}{\varphi \wedge \psi, \Gamma \Rightarrow \Delta}\;{\mathrm L}\wedge \qquad \dfrac{\Gamma \Rightarrow \Delta, \varphi \qquad \Gamma \Rightarrow \Delta, \psi}{\Gamma \Rightarrow \Delta, \varphi \wedge \psi}\;{\mathrm R}\wedge
$$

$$
\dfrac{\varphi, \Gamma \Rightarrow \Delta \qquad \psi, \Gamma \Rightarrow \Delta}{\varphi \vee \psi, \Gamma \Rightarrow \Delta}\;{\mathrm L}\vee \qquad \dfrac{\Gamma \Rightarrow \Delta, \varphi, \psi}{\Gamma \Rightarrow \Delta, \varphi \vee \psi}\;{\mathrm R}\vee \qquad \dfrac{\Gamma \Rightarrow \Delta, \varphi}{\neg\varphi, \Gamma \Rightarrow \Delta}\;{\mathrm L}\neg \qquad \dfrac{\varphi, \Gamma \Rightarrow \Delta}{\Gamma \Rightarrow \Delta, \neg\varphi}\;{\mathrm R}\neg
$$

$$
\dfrac{\Gamma \Rightarrow \Delta, \varphi \qquad \psi, \Gamma \Rightarrow \Delta}{\varphi \to \psi, \Gamma \Rightarrow \Delta}\;{\mathrm L}{\to} \qquad \dfrac{\varphi, \Gamma \Rightarrow \Delta, \psi}{\Gamma \Rightarrow \Delta, \varphi \to \psi}\;{\mathrm R}{\to}
$$

En el axioma, $p$ es una variable. El bicondicional se trata como la conjunción de dos implicaciones, y sus reglas se deducen de las de $\wedge$ y $\to$. Fíjate en que todas las reglas tienen una propiedad notable: cada fórmula que aparece arriba es **subfórmula** de alguna fórmula de abajo. Leídas de abajo arriba, las reglas solo desarman fórmulas, nunca inventan nuevas.

El sistema original de Gentzen, **LK**, tiene además reglas estructurales y una regla especial, el **corte** (*cut*):

$$
\dfrac{\Gamma \Rightarrow \Delta, \chi \qquad \chi, \Gamma' \Rightarrow \Delta'}{\Gamma, \Gamma' \Rightarrow \Delta, \Delta'}\;\mathrm{Corte}
$$

El corte es el lema de la matemática: se demuestra $\chi$ y se usa. Es la única regla que hace desaparecer una fórmula, $\chi$, que puede no tener nada que ver con la conclusión. El **teorema de eliminación del corte** (*Hauptsatz*, «teorema principal»), que Gentzen demostró en 1934, dice que toda demostración en LK se puede transformar en otra sin cortes. La demostración es una inducción doble, sobre la complejidad de la fórmula cortada y sobre la altura del corte, y escapa a este capítulo; su consecuencia, en cambio, es inmediata. Sin corte, toda fórmula de una demostración es subfórmula de la conclusión (la **propiedad de la subfórmula**, *subformula property*), y el secuente vacío $\Rightarrow$, que no tiene subfórmulas, no tiene demostración: el sistema es **consistente**. Gentzen usó esa idea, con mucho más trabajo, para demostrar en 1936 la consistencia de la aritmética de Peano. El precio de quitar el corte es el tamaño: hay familias de fórmulas cuyas demostraciones sin corte son exponencialmente más largas que con corte.

En G3cp no hace falta el corte, y la búsqueda de demostraciones se vuelve un algoritmo: dado un secuente, se aplica hacia atrás la regla de cualquier fórmula compuesta, y se repite hasta que solo queden variables. El teorema que sigue dice que ese algoritmo decide la validez, y con eso que G3cp es correcto y completo.

**Teorema 3.8** (la búsqueda hacia atrás en G3cp decide la validez). Para todo secuente $\Gamma \Rightarrow \Delta$: (1) la búsqueda hacia atrás termina, sin importar el orden en que se elijan las fórmulas; (2) $\Gamma \Rightarrow \Delta$ es válido si y solo si todas las hojas del árbol de búsqueda son axiomas o tienen $\bot$ a la izquierda; (3) si alguna hoja no lo es, la valuación que hace verdaderas las variables de su izquierda y falsas todas las demás es un contramodelo del secuente original. En particular, G3cp es correcto y completo: $\Rightarrow \varphi$ es derivable si y solo si $\varphi$ es una tautología.

La idea de la demostración: cada regla **conserva la validez en las dos direcciones** (la conclusión es válida si y solo si todas las premisas lo son), así que la validez viaja de la raíz a las hojas y de vuelta, y en las hojas, que solo tienen variables, se decide a simple vista.

**Demostración · [Teorema 3.8](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#c3-g3).** **(1) Terminación.** Sea $c(\Gamma \Rightarrow \Delta)$ el número total de conectivos de las fórmulas del secuente. Cada premisa de cada regla tiene exactamente un conectivo menos que la conclusión (la regla desarma uno y copia el resto). Como $c$ es un natural que baja en cada paso, cada rama tiene a lo sumo $c$ pasos y, como cada regla tiene a lo sumo dos premisas, el árbol tiene a lo sumo $2^c$ hojas.

**Inversión.** Para cada regla, una valuación $v$ **falsifica** la conclusión (satisface todo $\Gamma$ y nada de $\Delta$) si y solo si falsifica alguna premisa. Lo comprobamos para tres reglas; las demás son iguales. ${\mathrm R}{\to}$: $v$ falsifica $\Gamma \Rightarrow \Delta, \varphi \to \psi$ si y solo si satisface $\Gamma$, ninguna de $\Delta$ y $\varphi \to \psi$ es falsa, es decir, $\varphi = 1$ y $\psi = 0$; eso es falsificar $\varphi, \Gamma \Rightarrow \Delta, \psi$. ${\mathrm L}{\to}$: $v$ falsifica $\varphi \to \psi, \Gamma \Rightarrow \Delta$ si y solo si falsifica $\Gamma \Rightarrow \Delta$ en lo demás y $\varphi \to \psi = 1$, es decir, $\varphi = 0$ (falsifica la premisa izquierda $\Gamma \Rightarrow \Delta, \varphi$) o $\psi = 1$ (falsifica la derecha $\psi, \Gamma \Rightarrow \Delta$). ${\mathrm R}\wedge$: $\varphi \wedge \psi = 0$ si y solo si $\varphi = 0$ o $\psi = 0$, una por premisa. Como «válido» es «nadie lo falsifica», la conclusión es válida si y solo si todas las premisas lo son.

**(2) y (3).** Por inversión, aplicada a lo largo de cada rama, una valuación falsifica la raíz si y solo si falsifica alguna hoja. Una hoja tiene solo variables (y quizás $\bot$). Si es un axioma (una variable a los dos lados) o tiene $\bot$ a la izquierda, nadie la falsifica. Si no, la valuación $v$ que da 1 a las variables de su izquierda y 0 a las demás la falsifica: satisface todo lo de la izquierda, y ninguna variable de la derecha está a la izquierda, así que todas valen 0. Por lo tanto, la raíz es válida si y solo si todas las hojas son axiomas, y si alguna no lo es, su $v$ falsifica la raíz. Por último, si todas las hojas son axiomas, el árbol de búsqueda **es** una derivación en G3cp, y toda derivación es correcta porque cada regla conserva la validez. $\blacksquare$

∎

*Diagrama: **La búsqueda hacia atrás de la ley de Peirce.** La raíz, abajo, es $\Rightarrow ((p \to q) \to p) \to p$. Cada línea horizontal es una regla aplicada hacia arriba, con su nombre a la derecha. ${\mathrm R}{\to}$ pasa $(p \to q) \to p$ a la izquierda; ${\mathrm L}{\to}$ parte el árbol en dos ramas: a la izquierda, $\Rightarrow p, p \to q$, que ${\mathrm R}{\to}$ convierte en $p \Rightarrow p, q$; a la derecha, $p \Rightarrow p$. Las dos hojas tienen la misma variable a los dos lados: son axiomas, en verde. Al lado, separada por una línea punteada, la búsqueda de la recíproca, $(p \to q) \to (q \to p)$, que termina en dos hojas en ámbar, $q \Rightarrow p, p$ y $q, q \Rightarrow p$: ninguna es axioma, y la valuación $q = \mathsf V$, $p = \mathsf F$ de la primera es el contramodelo.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#03-diagrama-6))

> **Laboratorio interactivo: Un secuente que se demuestra solo: el laboratorio aplica las reglas hacia atrás y muestra el árbol**
>
> Escribe un secuente, con las premisas separadas por comas a la izquierda de `=>` y la conclusión a la derecha, o elige un ejemplo. «Paso» aplica una regla a la primera fórmula compuesta de la primera hoja abierta; «Todo» termina la búsqueda. El árbol crece hacia arriba, con la raíz abajo, como en los libros; las hojas que son axiomas se pintan de verde y las que no, de ámbar. Si alguna hoja falla, la lectura da el contramodelo. Compara la ley de Peirce con su variante sin la última flecha, y prueba el acertijo de Mirador.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#03-lab-2

### Práctica (en la terminal): Un demostrador de secuentes en Python

Vas a programar la búsqueda hacia atrás de G3cp sobre el analizador del capítulo 1. Entra a la carpeta `logica`, activa el entorno y comprueba que `formulas.py` termina con el bloque `if __name__ == "__main__":`, como en la versión del capítulo 1; si no, agrégalo, para que al importarlo no imprima sus ejemplos.

1. Guarda este programa como `secuentes.py`, en la misma carpeta que `formulas.py`:

```
"""Un demostrador de secuentes: aplica las reglas de Gentzen hacia atrás.

Uso: python secuentes.py
"""
from formulas import analizar, con_parentesis

def ambas(rama1, rama2):
    """Una regla con dos premisas: el secuente se demuestra si se demuestran las dos."""
    r = rama1()
    return r if r is not None else rama2()

MOSTRAR = True  # imprimir el árbol de la búsqueda

def demostrar(izq, der, nivel=0):
    """Devuelve None si el secuente izq ⇒ der se demuestra, o un contramodelo."""
    sangria = "  " * nivel
    mostrar = print if MOSTRAR else (lambda *a: None)
    mostrar(sangria + ", ".join(map(con_parentesis, izq)) + "  ⇒  " + ", ".join(map(con_parentesis, der)))
    atomos_izq = {f[0] for f in izq if len(f) == 1}
    atomos_der = {f[0] for f in der if len(f) == 1}
    if atomos_izq & atomos_der or "⊥" in atomos_izq:
        mostrar(sangria + "  axioma")
        return None
    # Regla para la primera fórmula compuesta de la izquierda
    for i, f in enumerate(izq):
        if len(f) > 1:
            resto = izq[:i] + izq[i + 1:]
            op = f[0]
            if op == "¬":
                return demostrar(resto, der + [f[1]], nivel + 1)
            if op == "∧":
                return demostrar(resto + [f[1], f[2]], der, nivel + 1)
            if op == "∨":
                return ambas(lambda: demostrar(resto + [f[1]], der, nivel + 1),
                             lambda: demostrar(resto + [f[2]], der, nivel + 1))
            if op == "→":
                return ambas(lambda: demostrar(resto, der + [f[1]], nivel + 1),
                             lambda: demostrar(resto + [f[2]], der, nivel + 1))
            if op == "↔":
                return ambas(lambda: demostrar(resto + [f[1], f[2]], der, nivel + 1),
                             lambda: demostrar(resto, der + [f[1], f[2]], nivel + 1))
    # Regla para la primera fórmula compuesta de la derecha
    for i, f in enumerate(der):
        if len(f) > 1:
            resto = der[:i] + der[i + 1:]
            op = f[0]
            if op == "¬":
                return demostrar(izq + [f[1]], resto, nivel + 1)
            if op == "∧":
                return ambas(lambda: demostrar(izq, resto + [f[1]], nivel + 1),
                             lambda: demostrar(izq, resto + [f[2]], nivel + 1))
            if op == "∨":
                return demostrar(izq, resto + [f[1], f[2]], nivel + 1)
            if op == "→":
                return demostrar(izq + [f[1]], resto + [f[2]], nivel + 1)
            if op == "↔":
                return ambas(lambda: demostrar(izq + [f[1]], resto + [f[2]], nivel + 1),
                             lambda: demostrar(izq + [f[2]], resto + [f[1]], nivel + 1))
    # Solo átomos y sin átomo común: hay contramodelo
    modelo = {p: True for p in atomos_izq if p != "⊥"} | {p: False for p in atomos_der if p != "⊥"}
    mostrar(sangria + "  sin axioma: contramodelo " + str(modelo))
    return modelo

casos = [
    ([], "((p -> q) -> p) -> p"),                       # ley de Peirce
    ([], "p | ~p"),                                     # tercero excluido
    (["p -> q", "q -> r"], "p -> r"),                   # transitividad
    ([], "(p -> q) -> (q -> p)"),                       # la recíproca: falla
    (["a <-> ~a | ~b | ~c", "b <-> ~a", "c <-> ~b"], "a & ~b & c"),  # Mirador
]
for premisas, conclusion in casos:
    MOSTRAR = len(premisas) < 3   # el del acertijo es largo: solo el resultado
    print("=" * 60)
    if not MOSTRAR:
        print(", ".join(premisas), " ⇒ ", conclusion)
    r = demostrar([analizar(p) for p in premisas], [analizar(conclusion)])
    print("RESULTADO:", "demostrado" if r is None else f"no se sigue; contramodelo {r}")
```

2. Córrelo:

```
# Windows
python secuentes.py

# macOS y Linux
python3 secuentes.py
```

**Qué observar:** la ley de Peirce y el tercero excluido terminan en axiomas: son tautologías, demostradas sin tabla. La transitividad abre cuatro ramas, todas axiomas. La recíproca $(p \to q) \to (q \to p)$ deja la hoja `q ⇒ p, p`, sin variable común, y el programa devuelve el contramodelo `{'q': True, 'p': False}`, el mismo que da la tabla. El acertijo de Mirador se demuestra también, pero su árbol es largo (por eso el programa solo imprime el resultado): un demostrador tan ingenuo duplica trabajo en cada bicondicional, y por eso los solucionadores del capítulo 9 usan otras técnicas. La función `ambas` es la regla de dos premisas: si la primera rama falla, ya hay contramodelo y no hace falta mirar la segunda.

## Sistemas a la Hilbert: pocos axiomas y *modus ponens*

El tercer estilo es el más antiguo, el de Frege (1879) y de Hilbert y Ackermann (1928): muchos axiomas y casi ninguna regla. Un **sistema a la Hilbert** (*Hilbert-style system*) tiene **esquemas de axiomas**, fórmulas en las que $\varphi$, $\psi$ y $\chi$ se reemplazan por cualquier fórmula, y una sola regla de inferencia, el *modus ponens*. Usamos los conectivos $\neg$ y $\to$ (que forman un conjunto completo) y los tres axiomas de Jan Łukasiewicz:

$$
\begin{aligned}
&\text{A1:}\quad \varphi \to (\psi \to \varphi)\\
&\text{A2:}\quad (\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi))\\
&\text{A3:}\quad (\neg\varphi \to \neg\psi) \to (\psi \to \varphi)
\end{aligned}
\qquad\qquad \dfrac{\varphi \qquad \varphi \to \psi}{\psi}\;\mathrm{MP}
$$

Una demostración de $\varphi$ desde $\Gamma$ es una **lista** de fórmulas que termina en $\varphi$, donde cada una es un axioma, una premisa de $\Gamma$ o sale de dos anteriores por MP. Escribimos $\Gamma \vdash_H \varphi$. No hay supuestos que se descarguen, y por eso las demostraciones más simples se vuelven acertijos. Esta es la de $\varphi \to \varphi$:

| Línea | Fórmula | Justificación |
|---|---|---|
| 1 | $(\varphi \to ((\varphi \to \varphi) \to \varphi)) \to ((\varphi \to (\varphi \to \varphi)) \to (\varphi \to \varphi))$ | A2 |
| 2 | $\varphi \to ((\varphi \to \varphi) \to \varphi)$ | A1 |
| 3 | $(\varphi \to (\varphi \to \varphi)) \to (\varphi \to \varphi)$ | MP 2, 1 |
| 4 | $\varphi \to (\varphi \to \varphi)$ | A1 |
| 5 | $\varphi \to \varphi$ | MP 4, 3 |

La herramienta que hace usables los sistemas de Hilbert es un metateorema que recupera, desde afuera, la regla ${\to}\mathrm{I}$ de la deducción natural. Lo demostró Jacques Herbrand en 1930.

**Teorema 3.9** (teorema de la deducción). Si $\Gamma \cup \{\varphi\} \vdash_H \psi$, entonces $\Gamma \vdash_H \varphi \to \psi$.

**Demostración · [Teorema 3.9](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#c3-deduccion).** Sea $\psi_1, \dots, \psi_n = \psi$ una demostración desde $\Gamma \cup \{\varphi\}$. Demostramos por inducción fuerte sobre $i$ que $\Gamma \vdash_H \varphi \to \psi_i$ para todo $i$.

**$\psi_i$ es un axioma o está en $\Gamma$.** Entonces $\Gamma \vdash_H \psi_i$; con el axioma A1, $\psi_i \to (\varphi \to \psi_i)$, y MP, se obtiene $\varphi \to \psi_i$.

**$\psi_i = \varphi$.** Hay que demostrar $\varphi \to \varphi$, que es la demostración de cinco líneas de arriba.

**$\psi_i$ sale por MP** de $\psi_j$ y $\psi_k = \psi_j \to \psi_i$, con $j, k < i$. Por la hipótesis inductiva, $\Gamma \vdash_H \varphi \to \psi_j$ y $\Gamma \vdash_H \varphi \to (\psi_j \to \psi_i)$. El axioma A2 da $(\varphi \to (\psi_j \to \psi_i)) \to ((\varphi \to \psi_j) \to (\varphi \to \psi_i))$; MP con la segunda da $(\varphi \to \psi_j) \to (\varphi \to \psi_i)$, y MP con la primera, $\varphi \to \psi_i$.

Con $i = n$ se obtiene $\Gamma \vdash_H \varphi \to \psi$. $\blacksquare$

∎

La demostración es instructiva: el axioma A1 está ahí para el primer caso, y A2 para el tercero; los axiomas se eligieron para que el teorema de la deducción funcione. A3 es la parte clásica, la que hace falta para demostrar $\neg\neg\varphi \to \varphi$. Con el teorema de la deducción, se puede mostrar que $\vdash_H$, NK y G3cp demuestran exactamente las mismas fórmulas, las tautologías. Las demostraciones son de distinto tamaño, pero los teoremas son los mismos.

Los sistemas a la Hilbert son incómodos para demostrar a mano y cómodos para razonar **sobre** las demostraciones: con una sola regla, las inducciones sobre la longitud de una demostración tienen un solo caso interesante, como acabamos de ver. Por eso los usan los textos de metalógica, y por eso el capítulo 6 los retoma para la completitud y los teoremas de Gödel. También tienen un lugar en la tecnología: el proyecto **Metamath**, una base pública de decenas de miles de teoremas verificados por computadora, construye toda la lógica proposicional sobre estos mismos tres axiomas (se llaman `ax-1`, `ax-2` y `ax-3`) y el *modus ponens*, y su verificador cabe en unos pocos cientos de líneas.

> **Un caso real.** En 1956, Allen Newell, Herbert Simon y Cliff Shaw presentaron el **Logic Theorist**, considerado uno de los primeros programas de inteligencia artificial. Su tarea era demostrar los teoremas del capítulo 2 de *Principia Mathematica*, un sistema a la Hilbert con *modus ponens* y sustitución. Lo logró con 38 de los primeros 52, buscando hacia atrás desde la conclusión con reglas heurísticas, y para uno de ellos encontró una demostración más corta que la de Whitehead y Russell. Hoy, Lean, Rocq e Isabelle guardan cada demostración como un término que su núcleo verifica regla por regla, con las reglas de este capítulo.

> **En la práctica.** **Reglas de inferencia en el software.** Los sistemas de tipos de los lenguajes de programación se presentan con la misma notación de fracciones que este capítulo: arriba lo que se sabe de las partes, abajo el tipo de la expresión. El chequeo de tipos de TypeScript, Rust o Haskell es, en el fondo, una búsqueda de derivaciones en un sistema de reglas, y la regla de las funciones es ${\to}\mathrm{I}$. Los asistentes de demostración muestran al usuario el estado de la búsqueda como un secuente: hipótesis arriba, meta abajo, igual que el laboratorio del asistente de deducción natural. Los tipos se estudian en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/temario.html).

## Ejercicios

**Ejercicio 3.1** ★☆☆. Demuestra en deducción natural, en estilo de Fitch: $p \to q, q \to r \vdash p \to r$.

**Pista.** Supón $p$ y aplica ${\to}\mathrm{E}$ dos veces.

**Solución.** 1 $p \to q$ (premisa); 2 $q \to r$ (premisa); 3 │ $p$ (supuesto); 4 │ $q$ (${\to}\mathrm{E}$ 3, 1); 5 │ $r$ (${\to}\mathrm{E}$ 4, 2); 6 $p \to r$ (${\to}\mathrm{I}$ 3–5).

**Ejercicio 3.2** ★☆☆. Demuestra en NJ (sin RAA): $p \to \neg\neg p$ y $\neg(p \vee q) \vdash \neg p \wedge \neg q$.

**Pista.** Para la primera, supón $p$ y $\neg p$. Para la segunda, supón $p$, introduce la disyunción y choca con la premisa.

**Solución.** Primera: con $p$ (1) y $\neg p$ (2), ${\neg}\mathrm{E}$ da $\bot$; ${\neg}\mathrm{I}^2$ da $\neg\neg p$ y ${\to}\mathrm{I}^1$, la implicación. Segunda: suponiendo $p$, ${\vee}\mathrm{I}_1$ da $p \vee q$ y con la premisa, $\bot$; ${\neg}\mathrm{I}$ da $\neg p$. Igual con $q$, y ${\wedge}\mathrm{I}$.

**Ejercicio 3.3** ★★☆. Haz a mano la búsqueda hacia atrás en G3cp de $\Rightarrow (p \to q) \vee (q \to p)$. ¿Es válido? ¿Es demostrable en NJ?

**Pista.** Empieza con ${\mathrm R}\vee$ y luego dos ${\mathrm R}{\to}$.

**Solución.** ${\mathrm R}\vee$ da $\Rightarrow p \to q, q \to p$; dos ${\mathrm R}{\to}$ dan $p, q \Rightarrow q, p$, un axioma: es válido. En NJ no es demostrable: según la interpretación BHK habría que saber cuál de las dos implicaciones vale, y la semántica de Kripke del capítulo 10 da un contramodelo con dos mundos.

**Ejercicio 3.4** ★★★. Agranda el acertijo como en el capítulo 1: un cuarto vecino, Darío, dice «Alma y yo somos del mismo tipo», $D := d \leftrightarrow (a \leftrightarrow d)$. Demuestra que $\{A, B, C, D\} \nvdash d$ y que $\{A, B, C, D\} \nvdash \neg d$. ¿Qué teorema del capítulo usas, y por qué no sirve buscar demostraciones?

**Pista.** Que algo no se derive no se muestra probando reglas: usa la corrección y busca dos valuaciones.

**Solución.** Las valuaciones $(a,b,c,d) = (1,0,1,1)$ y $(1,0,1,0)$ satisfacen las cuatro premisas, porque $D$ es equivalente a $a$. Si $\{A,B,C,D\} \vdash d$, por la corrección [Teorema 3.5](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html#c3-correccion) la segunda valuación satisfaría $d$, y no lo hace. Igual para $\neg d$ con la primera. Buscar demostraciones no sirve porque fallar en encontrar una no prueba que no exista; la corrección convierte un contramodelo en una prueba de que no existe.

## La idea clave

Un sistema de demostración reemplaza el cálculo de la tabla por una cadena de pasos que una máquina puede revisar. La deducción natural de Gentzen da a cada conectivo una regla de introducción y una de eliminación, y maneja los supuestos con reglas que los descargan, como ${\to}\mathrm{I}$, ${\neg}\mathrm{I}$ y RAA; en el estilo de Fitch, cada supuesto abre una caja. Con ella, la solución del acertijo de Mirador es una demostración de 16 líneas. Sin RAA queda la lógica intuicionista, donde demostrar $\varphi \vee \psi$ exige saber cuál vale. El cálculo de secuentes pone cada conectivo a la izquierda o a la derecha de la flecha; sin el corte, la búsqueda hacia atrás decide la validez y, cuando falla, entrega un contramodelo. Los sistemas a la Hilbert tienen pocos axiomas, *modus ponens* y el teorema de la deducción. Cada conectivo se define por cómo se introduce y cómo se elimina.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre $\Gamma \vdash \varphi$ y $\Gamma \models \varphi$?**
  Respuesta: La primera dice que hay una derivación con reglas (es sintáctica); la segunda, que toda valuación que satisface $\Gamma$ satisface $\varphi$ (es semántica). La corrección y la completitud dicen que coinciden.
- **¿Qué significa descargar un supuesto?**
  Respuesta: Que la conclusión de la regla ya no depende de él: se usó dentro de una subdemostración, pero la fórmula que sale, como $\varphi \to \psi$, no lo necesita.
- **¿En qué se diferencian ${\neg}\mathrm{I}$ y RAA?**
  Respuesta: ${\neg}\mathrm{I}$ supone $\varphi$, llega a $\bot$ y concluye $\neg\varphi$; RAA supone $\neg\varphi$, llega a $\bot$ y concluye $\varphi$. Solo RAA es clásica.
- **¿Por qué la línea 12 de la demostración del acertijo cita la línea 9 y no la 7?**
  Respuesta: Porque la 7 está dentro de la caja del supuesto $\neg a$, que se cerró en la línea 9; la 9 ya no depende de ningún supuesto.
- **¿Qué consecuencia tiene la eliminación del corte?**
  Respuesta: La propiedad de la subfórmula: toda fórmula de una demostración sin corte es subfórmula de la conclusión. De ahí sale, por ejemplo, que el secuente vacío no se demuestra.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la lógica relevante y qué regla de la deducción natural restringe para que $p \to (q \to p)$ deje de ser un teorema?
   Pista: busca «lógica relevante Anderson Belnap».
2. ¿Cómo demostró Gentzen la consistencia de la aritmética en 1936 y qué papel juega el ordinal ε₀?
   Pista: busca «Gentzen consistencia aritmética epsilon cero».
3. ¿Qué son los tableaux semánticos (árboles de verdad) y en qué se parecen a la búsqueda hacia atrás en G3cp?
   Pista: busca «tableaux semánticos Beth Smullyan».
4. ¿Qué es un sistema de demostración proposicional en el sentido de Cook y Reckhow, y por qué la pregunta de si existe uno con demostraciones cortas para todas las tautologías está ligada a NP = coNP?
   Pista: busca «Cook Reckhow 1979 propositional proof systems».

## Para saber más

### Para saber más

- [Natural deduction proof editor and checker](https://proofs.openlogicproject.org/) · el verificador de Fitch de la práctica, de Kevin Klement, en inglés
- [forall x: Calgary](https://forallx.openlogicproject.org/) · el libro abierto cuyo sistema de deducción natural usa el verificador, en inglés
- [La deducción natural, en la Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/natural-deduction/) · Gentzen, Jaśkowski, Prawitz y la normalización, en inglés
- [La lógica intuicionista, en la Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/logic-intuitionistic/) · Brouwer, Heyting, BHK y Glivenko, en inglés
- [El desarrollo de la teoría de la demostración, en la Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/proof-theory-development/) · el cálculo de secuentes y el Hauptsatz, en inglés
- [El axioma ax-3 en Metamath](https://us.metamath.org/mpeuni/ax-3.html) · los axiomas de Łukasiewicz como los usa una base de teoremas verificados, en inglés
