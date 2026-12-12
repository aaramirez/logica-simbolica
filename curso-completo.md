# Lógica simbólica

> La lógica como sistema formal y como herramienta de cómputo: sintaxis y semántica, deducción natural, lógica de predicados, corrección y completitud, resolución y Prolog, SAT y SMT, lógica modal y temporal, verificación de modelos y asistentes de demostración.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/logica-simbolica/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Lógica proposicional

Un lenguaje con reglas precisas, su significado y dos maneras de llegar a la verdad: calcular y deducir.

### 01. Un lenguaje formal: sintaxis y semántica

Fórmulas bien formadas, árboles sintácticos y valuaciones: la separación entre lo que se escribe y lo que significa.

- Por qué formalizar: las ambigüedades del español y el sueño de Leibniz
- De Boole y Frege a Russell, Hilbert y la crisis de los fundamentos
- Alfabeto, conectivos y fórmulas bien formadas
- Árboles sintácticos y precedencia de los conectivos
- Valuaciones y la semántica de cada conectivo
- El acertijo de Mirador escrito con proposiciones

**Laboratorios**

- El analizador de fórmulas: escribe una fórmula y mira su árbol sintáctico, o el error si no está bien formada
- Evalúa el árbol: cambia los valores de las variables y mira la verdad subir de las hojas a la raíz

**La idea clave:** La sintaxis dice qué se puede escribir y la semántica dice qué significa: se definen por separado.

### 02. Tablas de verdad, consecuencia lógica y formas normales

Tautologías, equivalencias, completitud funcional y las formas normales que usan los solucionadores.

- Tablas de verdad: satisfacible, tautología y contradicción
- Consecuencia lógica y equivalencia
- Las leyes de De Morgan, la distributiva y la doble negación
- Completitud funcional: NAND basta para todo
- Forma normal conjuntiva y forma normal disyuntiva
- La transformación de Tseitin: FNC sin explosión
- El límite: 2ⁿ filas

**Laboratorios**

- La tabla de verdad en vivo: escribe una fórmula y mira la tabla, si es tautología y sus formas normales
- Construye cualquier conectivo solo con NAND y compara las tablas
- Tseitin frente a la distribución: mira crecer el número de cláusulas con cada método

**La idea clave:** Toda fórmula proposicional tiene una forma normal conjuntiva, y Tseitin la obtiene en tamaño lineal.

### 03. Deducción natural y cálculo de secuentes

Demostrar sin tablas: reglas de introducción y eliminación, y el cálculo de secuentes de Gentzen.

- Demostrar en lugar de calcular
- Reglas de introducción y eliminación para cada conectivo
- Supuestos que se descargan: la implicación y la reducción al absurdo
- Demostraciones en árbol y al estilo de Fitch
- Lógica clásica e intuicionista: el tercero excluido
- El cálculo de secuentes de Gentzen y la eliminación del corte
- Sistemas a la Hilbert: pocos axiomas y *modus ponens*

**Laboratorios**

- El asistente de deducción natural: elige la regla en cada paso y construye la demostración en árbol
- Un secuente que se demuestra solo: el laboratorio aplica las reglas hacia atrás y muestra el árbol

**La idea clave:** Cada conectivo se define por cómo se introduce y cómo se elimina.

## Parte 2 · Lógica de predicados

Objetos, propiedades y cuantificadores: el lenguaje de la matemática y sus límites.

### 04. Predicados, cuantificadores y formalización

El lenguaje de primer orden: términos, predicados, variables libres y ligadas, y cómo traducir el español.

- Lo que la lógica proposicional no puede decir
- Términos, predicados, funciones y constantes
- Los cuantificadores ∀ y ∃ y su alcance
- Variables libres, ligadas y la sustitución sin captura
- Formalizar el español: «todo», «algún», «solo» y «ningún»
- El acertijo con cuantificadores: vecinos, dichos y relaciones
- Deducción natural para los cuantificadores

**Laboratorios**

- Traductor guiado: elige la formalización correcta de una frase y mira el contraejemplo de las incorrectas
- Sustitución sin captura: aplica una sustitución y mira cuándo hace falta renombrar una variable

**La idea clave:** El orden de los cuantificadores cambia el significado: ∀∃ no es ∃∀.

### 05. Estructuras, modelos y verdad

La semántica de Tarski: cuándo una fórmula es verdadera en una estructura y qué significa la validez.

- Estructuras: un dominio y una interpretación de cada símbolo
- La definición de verdad de Tarski
- Satisfacible, válida y consecuencia lógica en primer orden
- Contramodelos: mostrar que algo no se sigue
- Teorías y axiomas: órdenes, grupos y la aritmética de Peano
- La igualdad y los modelos finitos

**Laboratorios**

- El mundo de bloques: arma una estructura con figuras y colores y evalúa fórmulas sobre ella
- Busca el contramodelo: cambia la estructura hasta que la premisa sea verdadera y la conclusión falsa

**La idea clave:** Una fórmula es válida si es verdadera en todos los modelos; para refutarla basta uno.

### 06. Corrección, completitud y los límites de la lógica

Lo demostrable coincide con lo válido (Gödel, 1929), y lo que eso deja fuera: indecidibilidad e incompletitud.

- Corrección: lo que se demuestra es válido
- El teorema de completitud de Gödel con la construcción de Henkin
- Compacidad y sus consecuencias: modelos no estándar
- El teorema de Löwenheim-Skolem
- Church y Turing: la validez en primer orden es indecidible (la demostración está en Teoría de la computación)
- Los teoremas de incompletitud de Gödel, explicados

**Laboratorios**

- El puente entre ⊢ y ⊨: elige una fórmula y mira su demostración o el contramodelo que la refuta
- Compacidad en acción: agrega axiomas uno a uno y mira cómo sobrevive un modelo con un número infinito

**La idea clave:** Completo no quiere decir decidible: todo lo válido se demuestra, pero no hay un algoritmo que siempre responda.

## Parte 3 · Razonamiento automático

La lógica convertida en algoritmo: resolución, programación lógica y los solucionadores que hoy verifican hardware y software.

### 07. Resolución y unificación

Una sola regla de inferencia que basta para refutar: forma clausal, skolemización y el algoritmo de Robinson.

- La regla de resolución y la refutación
- Resolución proposicional: corrección y completitud por refutación
- Forma prenexa y skolemización
- El teorema de Herbrand
- Unificación y el unificador más general de Robinson (1965)
- Resolución de primer orden y sus estrategias

**Laboratorios**

- Refutación por resolución: elige pares de cláusulas y busca la cláusula vacía
- El unificador paso a paso: escribe dos términos y mira las sustituciones, o la falla por la prueba de ocurrencia

**La idea clave:** Para demostrar algo, se niega y se busca la contradicción con una sola regla.

### 08. Programación lógica con Prolog

Cláusulas de Horn como programa: resolución SLD, búsqueda con retroceso y el acertijo en pocas líneas.

- Cláusulas de Horn: hechos, reglas y consultas
- La resolución SLD y el árbol de búsqueda
- Retroceso, el corte y el orden de las cláusulas
- Listas y recursión en Prolog
- La negación como falla y la hipótesis del mundo cerrado
- El acertijo de Mirador en Prolog
- Datalog y la herencia de Prolog en bases de datos y en sistemas de tipos

**Laboratorios**

- El árbol SLD animado: lanza una consulta y mira la búsqueda, los retrocesos y las respuestas
- Reordena las cláusulas y mira cómo la misma consulta termina, tarda o no termina

**Prácticas**

- Abre SWISH, el Prolog público de SWI-Prolog en el navegador, escribe las estaciones de la Línea 1 del metro y consulta `despues(X, Y)` con `trace`. Qué observar: el orden en que Prolog prueba las cláusulas y cada retroceso.
- Resuelve el acertijo de Mirador en SWISH y pide todas las soluciones. Qué observar: que la respuesta es única y qué pasa si agregas un vecino cuyo dicho la contradice.

**La idea clave:** Un programa lógico dice qué es verdad, y la búsqueda de una demostración es la ejecución.

### 09. Satisfacibilidad: DPLL y CDCL

El problema SAT, los algoritmos que lo resuelven en la práctica y cómo codificar problemas reales como fórmulas.

- El problema SAT y por qué todo cabe en él (Cook-Levin está en Teoría de la computación)
- DPLL: propagación unitaria y literales puros
- CDCL: aprender cláusulas de los conflictos y saltar hacia atrás
- Heurísticas: VSIDS y reinicios
- Codificar problemas: sudoku, horarios y el acertijo de la cebra
- El formato DIMACS y las competencias de solucionadores
- MaxSAT y el conteo de modelos, en pocas palabras

**Laboratorios**

- DPLL animado: mira decisiones, propagaciones y retrocesos sobre una fórmula pequeña
- El grafo de implicaciones de CDCL: provoca un conflicto y mira la cláusula que se aprende
- El sudoku como SAT: genera las cláusulas, resuelve y compara cuántas decisiones necesita

**Prácticas**

- Instala el paquete `pysat` con `pip`, escribe en formato DIMACS las cláusulas del acertijo y resuélvelo con MiniSat o CaDiCaL. Qué observar: el número de variables y cláusulas frente al tiempo de solución.

**La idea clave:** Aprender del conflicto: cada fallo se guarda como una cláusula para no repetirlo.

### 10. SMT y verificación de programas

SAT más teorías: aritmética, arreglos y bit-vectores con Z3, y la lógica de Hoare para demostrar que un programa es correcto.

- Más allá de verdadero y falso: las teorías
- DPLL(T): un solucionador SAT que consulta a especialistas
- Aritmética lineal, arreglos, bit-vectores y funciones no interpretadas
- Z3 en la práctica: declarar, afirmar y pedir un modelo
- La lógica de Hoare: precondiciones, poscondiciones e invariantes
- Condiciones de verificación: del programa a una fórmula para SMT
- Dónde se usa: verificación de *drivers*, políticas de nube y ejecución simbólica

**Laboratorios**

- El acertijo en SMT-LIB: escribe las pistas con enteros y mira el modelo que devuelve el solucionador
- Hoare paso a paso: anota un bucle con su invariante y mira qué condiciones de verificación se generan

**Prácticas**

- Instala `z3-solver` con `pip` y verifica que `(x + y)² = x² + 2xy + y²` en bit-vectores de 8 bits; luego busca un desbordamiento en `x + 1 > x`. Qué observar: el contraejemplo concreto que devuelve Z3 cuando la propiedad es falsa.

**La idea clave:** Una propiedad de un programa se convierte en una fórmula, y su contraejemplo es un error real.

## Parte 4 · Más allá de la lógica clásica

Necesidad, conocimiento y tiempo: lógicas para sistemas que cambian, y las máquinas que verifican demostraciones.

### 11. Lógica modal y lógica temporal

Mundos posibles, conocimiento y tiempo: la semántica de Kripke, LTL y CTL.

- Necesario y posible: los operadores □ y ◇
- La semántica de Kripke: mundos y accesibilidad
- Los sistemas K, T, S4 y S5 y las propiedades de la accesibilidad
- Lógica epistémica: el acertijo de los niños con la cara sucia
- Lógica temporal lineal (LTL): siempre, eventualmente, hasta
- Lógica temporal ramificada (CTL) y la diferencia con LTL
- Seguridad y vivacidad: nada malo pasa, algo bueno pasará

**Laboratorios**

- El editor de Kripke: dibuja mundos y flechas y evalúa □ y ◇ en cada mundo
- Los niños con la cara sucia: anuncia ronda por ronda y mira cómo cambia lo que cada uno sabe
- Traza y fórmula: dibuja una ejecución del semáforo y evalúa fórmulas LTL sobre ella

**La idea clave:** La verdad depende del mundo, o del instante, desde donde se mira.

### 12. Verificación de modelos

Comprobar automáticamente que un sistema cumple una fórmula temporal, o devolver la ejecución que la viola.

- El sistema como estructura de Kripke
- El algoritmo de etiquetado para CTL
- LTL con autómatas de Büchi (los autómatas están en Teoría de la computación)
- La explosión de estados
- Diagramas de decisión binaria (BDD) y verificación simbólica
- Verificación acotada con SAT
- Herramientas: SPIN, NuSMV y TLA+; casos en procesadores y protocolos

**Laboratorios**

- Exclusión mutua: verifica el algoritmo de Peterson y una versión con un error, y mira el contraejemplo animado
- El BDD que se reduce: cambia el orden de las variables y mira crecer o encogerse el diagrama

**Prácticas**

- Abre el TLA+ público (la extensión de VS Code o el *toolbox*), especifica un semáforo de dos vías y comprueba que nunca hay verde en ambas. Qué observar: la traza de error cuando quitas una condición.

**La idea clave:** Si la propiedad falla, el verificador no solo lo dice: entrega la ejecución que la rompe.

### 13. Asistentes de demostración: Lean y Coq

Demostraciones que verifica una máquina, la correspondencia de Curry-Howard y el acertijo demostrado en Lean.

- De Automath a Lean y Coq (hoy Rocq)
- Curry-Howard: proposiciones como tipos, demostraciones como programas (los tipos a fondo están en Lenguajes de programación)
- Demostrar con tácticas: `intro`, `apply`, `cases`, `induction`
- La inducción estructural, ahora verificada
- La solución del acertijo, demostrada única en Lean
- Mathlib y la formalización de la matemática: el teorema de los cuatro colores y Kepler
- IA y demostración automática: lo que ya hacen los modelos y por qué el verificador sigue mandando

**Laboratorios**

- El estado de la demostración: aplica tácticas y mira cambiar las metas y las hipótesis
- Curry-Howard lado a lado: una demostración en deducción natural y el programa que le corresponde

**Prácticas**

- Abre el editor público de Lean 4 en el navegador y demuestra que `p ∧ q → q ∧ p` y que la suma de los n primeros impares es n². Qué observar: el panel de metas, que cambia con cada táctica.

**La idea clave:** Una demostración es un programa, y comprobarla es verificar su tipo.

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

---

# Estructuras, modelos y verdad

*Una fórmula de primer orden no es verdadera ni falsa sola: lo es en un mundo, con un dominio de objetos y un significado para cada símbolo. Este capítulo define esos mundos, las estructuras, y la verdad en ellos según Tarski; con eso precisa qué es una fórmula válida, qué es una consecuencia lógica y cómo un solo contramodelo basta para refutar un razonamiento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/05-modelos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Estructuras: un dominio y una interpretación de cada símbolo

En el capítulo 4, el acertijo de Mirador quedó escrito con la signatura $\sigma_M$: las constantes $\mathsf{alma}$, $\mathsf{benito}$ y $\mathsf{celia}$, la función $\mathrm{der}$ y los predicados $\mathrm{Cab}$, $\mathrm{Est}$ y $\mathrm{Acusa}$. Pero los símbolos solos no dicen nada. $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ es verdadera o falsa según de quiénes hablemos y de quién acuse a quién. Para la lógica proposicional bastaba una valuación, una tabla que dice qué letras son verdaderas. Para el primer orden hace falta un mundo entero.

> **Imagínalo así.** Una obra de teatro escrita es una lista de papeles: «el rey», «la reina», «el mensajero». Cada compañía que la monta elige un elenco, quién hace de rey y quién de mensajero, y un escenario. La frase «el mensajero le habla al rey» es verdadera en una función si en esa función el actor del mensajero le habla al del rey. La signatura es la obra; una estructura es una función con su elenco.

**Definición 5.1** (estructura). Sea $\sigma$ una signatura. Una **$\sigma$-estructura** (*structure*) $\mathcal M$ consta de

- un conjunto no vacío $M$, el **dominio** o universo (*domain*);
- para cada constante $c$, un elemento $c^{\mathcal M}\in M$;
- para cada símbolo de función $f$ de aridad $n$, una función $f^{\mathcal M}:M^n\to M$;
- para cada predicado $P$ de aridad $n$, una relación $P^{\mathcal M}\subseteq M^n$.

$c^{\mathcal M}$, $f^{\mathcal M}$ y $P^{\mathcal M}$ son las **interpretaciones** (*interpretations*) de los símbolos en $\mathcal M$.

La estructura que describe la estación, $\mathcal E$, tiene dominio $E=\{\text{Alma},\text{Benito},\text{Celia}\}$, las tres personas de carne y hueso, y

$$
\begin{aligned}
&\mathsf{alma}^{\mathcal E}=\text{Alma},\quad \mathsf{benito}^{\mathcal E}=\text{Benito},\quad \mathsf{celia}^{\mathcal E}=\text{Celia},\\
&\mathrm{Cab}^{\mathcal E}=\{\text{Alma},\text{Celia}\},\qquad \mathrm{Est}^{\mathcal E}=E,\qquad \mathrm{Acusa}^{\mathcal E}=\{(\text{Benito},\text{Alma}),(\text{Celia},\text{Benito})\},\\
&\mathrm{der}^{\mathcal E}:\ \text{Alma}\mapsto\text{Benito}\mapsto\text{Celia}\mapsto\text{Alma}.
\end{aligned}
$$

Conviene no perder de vista la diferencia entre el símbolo $\mathsf{alma}$, una marca en el papel, y su interpretación, Alma, una vecina. La misma signatura admite muchísimas otras estructuras: una con diez vecinos, otra donde todos son bribones, otra cuyo dominio son los números naturales y donde $\mathrm{Acusa}(x,y)$ significa $x<y$. Nada en la sintaxis prefiere una a otra.

Tres detalles de la definición tienen consecuencias. El dominio no puede ser vacío: si lo fuera, $\exists x\,(x=x)$ sería falsa, y varias reglas de deducción del capítulo 4 dejarían de ser correctas. Las funciones son **totales**: $\mathrm{der}$ tiene que dar un vecino para cada vecino, aunque alguno no tenga a nadie a la derecha; en ese caso se elige un valor cualquiera o se usa un predicado en lugar de una función. Y el dominio puede ser infinito, lo que en el capítulo 6 tendrá consecuencias sorprendentes.

*Diagrama: **Una signatura y una de sus estructuras.** A la izquierda, en una columna, los símbolos de $\sigma_M$: $\mathsf{alma}$, $\mathsf{benito}$, $\mathsf{celia}$, $\mathrm{Cab}$, $\mathrm{Acusa}$. A la derecha, la estructura $\mathcal E$: tres círculos para Alma, Benito y Celia, los caballeros pintados de azul y el bribón de rojo, y dos flechas de acusación, de Benito a Alma y de Celia a Benito. Flechas punteadas llevan cada constante a su persona; $\mathrm{Cab}$ apunta al conjunto azul y $\mathrm{Acusa}$, a las flechas.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-1))

## La definición de verdad de Tarski

¿Cuándo es verdadera $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ en una estructura? La respuesta intuitiva es «cuando para cada vecino hay alguien a quien acusa». Alfred Tarski convirtió esa intuición en una definición matemática en 1933, en un trabajo en polaco sobre el concepto de verdad en los lenguajes formales. El truco está en las variables libres: para decidir si $\exists y\,\mathrm{Acusa}(x,y)$ es verdadera hay que saber quién es $x$, y eso lo dice una asignación.

**Definición 5.2** (asignación y valor de un término). Una **asignación** (*variable assignment*) en $\mathcal M$ es una función $s$ que da a cada variable un elemento de $M$. Si $d\in M$, $s[x\mapsto d]$ es la asignación igual a $s$ salvo en $x$, que va a $d$. El **valor** de un término $t$ en $\mathcal M$ bajo $s$, $t^{\mathcal M}[s]$, se define así: $x^{\mathcal M}[s]=s(x)$, $c^{\mathcal M}[s]=c^{\mathcal M}$ y $f(t_1,\dots,t_n)^{\mathcal M}[s]=f^{\mathcal M}(t_1^{\mathcal M}[s],\dots,t_n^{\mathcal M}[s])$.

**Definición 5.3** (satisfacción (Tarski)). La relación $\mathcal M\models\varphi[s]$, «$\mathcal M$ satisface $\varphi$ bajo $s$», se define por inducción sobre $\varphi$:

$$
\begin{aligned}
\mathcal M\models P(t_1,\dots,t_n)[s] &\iff (t_1^{\mathcal M}[s],\dots,t_n^{\mathcal M}[s])\in P^{\mathcal M}\\
\mathcal M\models (t_1=t_2)[s] &\iff t_1^{\mathcal M}[s]=t_2^{\mathcal M}[s]\\
\mathcal M\models \neg\varphi[s] &\iff \mathcal M\not\models\varphi[s]\\
\mathcal M\models (\varphi\wedge\psi)[s] &\iff \mathcal M\models\varphi[s]\ \text{y}\ \mathcal M\models\psi[s]\\
\mathcal M\models \forall x\,\varphi[s] &\iff \mathcal M\models\varphi[s[x\mapsto d]]\ \text{para todo}\ d\in M\\
\mathcal M\models \exists x\,\varphi[s] &\iff \mathcal M\models\varphi[s[x\mapsto d]]\ \text{para algún}\ d\in M
\end{aligned}
$$

y los demás conectivos, como en la lógica proposicional.

La definición parece decir lo obvio: «$\forall$ significa para todo». La ganancia es que es **recursiva sobre la sintaxis**: la verdad de una fórmula se reduce a la de sus partes, hasta llegar a las atómicas, que se consultan en la estructura. Una frase del lenguaje objeto, $\forall x$, se explica con una frase del **metalenguaje** (*metalanguage*), «para todo $d\in M$», el castellano matemático en que razonamos. Tarski insistió en esa separación porque sin ella aparece la paradoja del mentiroso: un lenguaje suficientemente rico no puede definir su propia verdad. Es el **teorema de indefinibilidad de Tarski** (*undefinability theorem*), primo hermano de la incompletitud de Gödel del capítulo 6.

Evaluemos $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ en $\mathcal E$. Hay que revisar $\exists y\,\mathrm{Acusa}(x,y)$ con $x$ en cada uno de los tres vecinos. Con $x\mapsto\text{Benito}$, basta $y\mapsto\text{Alma}$. Con $x\mapsto\text{Celia}$, basta $y\mapsto\text{Benito}$. Con $x\mapsto\text{Alma}$ no hay ningún $y$: Alma no acusa a nadie. La fórmula es falsa en $\mathcal E$, y Alma es el **contraejemplo** del $\forall$. Para el $\exists$ se busca un **testigo** (*witness*); para el $\forall$, un contraejemplo refuta.

*Diagrama: **El árbol de evaluación.** La evaluación de $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ en $\mathcal E$ como un árbol. La raíz, $\forall x$, se abre en tres ramas, $x\mapsto$ Alma, Benito y Celia. Cada una se abre en tres ramas para $y$. Las hojas son las consultas atómicas a la estructura, con ✓ o ✗. Benito encuentra testigo en Alma y Celia en Benito (ramas verdes); en la rama de Alma las tres hojas son ✗ (rojas), y esa rama sola hace falso el $\forall$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-2))

El árbol muestra el costo: con un dominio de $n$ elementos y $k$ cuantificadores anidados, la evaluación directa revisa hasta $n^k$ casos. Es polinomial para una fórmula fija, y así evalúan sus consultas las bases de datos, pero exponencial en el número de cuantificadores. Para dominios infinitos, como los naturales, la definición sigue siendo correcta, pero ya no es un algoritmo: no se puede revisar cada $d\in\mathbb N$.

Dos lemas sostienen todo lo que sigue. El primero dice que la asignación solo importa en las variables libres.

**Lema 5.4** (lema de coincidencia). Si $s$ y $s'$ coinciden en las variables libres de $\varphi$, entonces $\mathcal M\models\varphi[s]$ si y solo si $\mathcal M\models\varphi[s']$. En particular, si $\varphi$ es un enunciado, su verdad no depende de la asignación, y se escribe $\mathcal M\models\varphi$.

**Demostración · [Lema 5.4](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-coincidencia).** Primero, por inducción sobre términos: si $s$ y $s'$ coinciden en las variables de $t$, entonces $t^{\mathcal M}[s]=t^{\mathcal M}[s']$; es inmediato en variables y constantes, y en $f(t_1,\dots,t_n)$ sale de la hipótesis inductiva. Luego, por inducción sobre $\varphi$. En las atómicas, las variables libres son las de sus términos, que tienen el mismo valor bajo $s$ y $s'$. Los conectivos pasan directamente de la hipótesis inductiva. Para $\forall x\,\varphi$: las variables libres de $\varphi$ están en $\mathrm{VL}(\forall x\,\varphi)\cup\{x\}$. Para cada $d\in M$, las asignaciones $s[x\mapsto d]$ y $s'[x\mapsto d]$ coinciden en ese conjunto: en $x$ valen $d$ y en el resto coinciden por hipótesis. Por la hipótesis inductiva, $\mathcal M\models\varphi[s[x\mapsto d]]$ si y solo si $\mathcal M\models\varphi[s'[x\mapsto d]]$, y eso vale para todo $d$. El caso de $\exists$ es igual. $\square$

∎

El segundo justifica la sustitución sin captura del capítulo 4: sustituir en la sintaxis es lo mismo que cambiar la asignación en la semántica.

**Lema 5.5** (lema de sustitución). Si $t$ está libre para $x$ en $\varphi$, entonces $\mathcal M\models\varphi[t/x]\,[s]$ si y solo si $\mathcal M\models\varphi\,[s[x\mapsto t^{\mathcal M}[s]]]$.

**Demostración · [Lema 5.5](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-sustitucion).** Sea $d=t^{\mathcal M}[s]$. Para términos, $u[t/x]^{\mathcal M}[s]=u^{\mathcal M}[s[x\mapsto d]]$, por inducción sobre $u$: si $u=x$ ambos lados valen $d$, y si $u$ es otra variable o una constante, la sustitución no lo toca. Para fórmulas, por inducción; el único caso con contenido es $\forall y\,\psi$ con $y\neq x$. Como $t$ está libre para $x$, o bien $x$ no está libre en $\psi$ (y la sustitución no cambia nada; se concluye por el [Lema 5.4](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-coincidencia)), o bien $y$ no aparece en $t$. En el segundo caso, para cada $e\in M$, el valor de $t$ bajo $s[y\mapsto e]$ sigue siendo $d$, por el [Lema 5.4](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-coincidencia) aplicado a términos, y la hipótesis inductiva da que $\mathcal M\models\psi[t/x]\,[s[y\mapsto e]]$ equivale a $\mathcal M\models\psi\,[s[y\mapsto e][x\mapsto d]]$. Como $x\neq y$, esa asignación es $s[x\mapsto d][y\mapsto e]$, y cuantificando sobre $e$ queda el resultado. $\square$

∎

La condición «libre para» es exactamente la que impide la captura. Si se omite, el lema falla: en $\mathcal E$, con $\varphi=\exists y\,\mathrm{Acusa}(y,x)$ y $t=y$, el lado derecho con $s(y)=\text{Alma}$ dice «alguien acusa a Alma», verdadero, y el izquierdo, $\exists y\,\mathrm{Acusa}(y,y)$, «alguien se acusa a sí mismo», falso.

> **Laboratorio interactivo: El mundo de bloques**
>
> Un tablero con seis casillas en fila. En cada una puedes poner un bloque y elegir su forma (cubo, tetraedro o dodecaedro) y su tamaño (chico o grande), o dejarla vacía. Los bloques son el dominio, y los predicados $\mathrm{Cubo}(x)$, $\mathrm{Grande}(x)$ e $\mathrm{Izq}(x,y)$ («$x$ está a la izquierda de $y$») se interpretan mirando el tablero. Debajo, una lista de enunciados se evalúa en vivo con la definición de Tarski: al elegir uno, el laboratorio marca el testigo de cada $\exists$ o el contraejemplo de cada $\forall$ que decide su valor.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-lab-1

## Satisfacible, válida y consecuencia lógica en primer orden

Con la verdad en una estructura se definen los conceptos que en la lógica proposicional se definían con las filas de la tabla. Cada fila se convierte en una estructura, y la diferencia es que las estructuras ya no se pueden listar: hay de todos los tamaños, también infinitos.

**Definición 5.6** (satisfacible, válida y consecuencia). Sea $\varphi$ un enunciado y $\Gamma$ un conjunto de enunciados.

- $\mathcal M$ es un **modelo** (*model*) de $\Gamma$ si $\mathcal M\models\gamma$ para cada $\gamma\in\Gamma$; se escribe $\mathcal M\models\Gamma$.
- $\Gamma$ es **satisfacible** (*satisfiable*) si tiene al menos un modelo.
- $\varphi$ es **válida** o lógicamente verdadera (*valid*) si $\mathcal M\models\varphi$ en toda estructura $\mathcal M$; se escribe $\models\varphi$.
- $\varphi$ es **consecuencia lógica** (*logical consequence*) de $\Gamma$ si todo modelo de $\Gamma$ es modelo de $\varphi$; se escribe $\Gamma\models\varphi$.

Son válidas, por ejemplo, $\forall x\,\mathrm{Cab}(x)\to\mathrm{Cab}(\mathsf{alma})$, $\exists y\,\forall x\,R(x,y)\to\forall x\,\exists y\,R(x,y)$ y toda instancia de una tautología proposicional, como $\exists x\,P(x)\vee\neg\exists x\,P(x)$. Son satisfacibles pero no válidas $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$ y $\exists x\,\neg\mathrm{Cab}(x)$. Y el conjunto de fórmulas del acertijo de Mirador, junto con «Benito es caballero», es insatisfacible: no tiene ningún modelo.

**Proposición 5.7** (todo se reduce a satisfacibilidad). Para todo conjunto de enunciados $\Gamma$ y todo enunciado $\varphi$:

1. $\models\varphi$ si y solo si $\{\neg\varphi\}$ es insatisfacible;
2. $\Gamma\models\varphi$ si y solo si $\Gamma\cup\{\neg\varphi\}$ es insatisfacible;
3. si $\Gamma=\{\gamma_1,\dots,\gamma_n\}$ es finito, $\Gamma\models\varphi$ si y solo si $\models(\gamma_1\wedge\dots\wedge\gamma_n)\to\varphi$.

**Demostración · [Proposición 5.7](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-reduccion).** (2) Si $\Gamma\models\varphi$ y $\mathcal M\models\Gamma$, entonces $\mathcal M\models\varphi$, así que $\mathcal M\not\models\neg\varphi$: ningún modelo de $\Gamma$ satisface $\neg\varphi$. Recíprocamente, si $\Gamma\cup\{\neg\varphi\}$ no tiene modelos, todo modelo de $\Gamma$ falla en $\neg\varphi$, es decir, satisface $\varphi$. (1) es el caso $\Gamma=\varnothing$. (3) Por la definición de Tarski, $\mathcal M\models(\gamma_1\wedge\dots\wedge\gamma_n)\to\varphi$ si y solo si $\mathcal M$ no satisface todas las $\gamma_i$ o satisface $\varphi$; que eso ocurra en toda $\mathcal M$ es $\Gamma\models\varphi$. $\square$

∎

Esta reducción es el plan de trabajo de toda la tercera parte del curso. Para demostrar que algo se sigue, se niega la conclusión y se muestra que no hay modelo: eso hace la resolución del capítulo 7, y eso hacen los solucionadores SAT y SMT de los capítulos 9 y 10 cuando responden `unsat`. Cuando responden `sat`, entregan un modelo, que es un contramodelo del razonamiento original.

*Diagrama: **El mapa de los enunciados.** Un rectángulo con todos los enunciados de una signatura, partido en tres franjas: a la izquierda, los insatisfacibles (falsos en toda estructura); a la derecha, los válidos (verdaderos en toda estructura); en el medio, ancha, la franja de los satisfacibles pero no válidos. Ejemplos en cada una: $P(\mathsf{alma})\wedge\neg P(\mathsf{alma})$; $\forall x\,\exists y\,\mathrm{Acusa}(x,y)$; $\forall x\,P(x)\to P(\mathsf{alma})$. Una flecha doble marcada «$\neg$» lleva cada válido a un insatisfacible y deja el medio en el medio.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-3))

## Contramodelos: mostrar que algo no se sigue

Para afirmar $\Gamma\models\varphi$ hay que hablar de **todas** las estructuras, y eso exige una demostración. Para negarlo basta **una**: un modelo de $\Gamma$ en el que $\varphi$ sea falsa. Ese modelo es un **contramodelo** (*countermodel*). Esta asimetría es el patrón del capítulo.

**Ejemplo 5.8** (∀∃ no implica ∃∀). $\forall x\,\exists y\,R(x,y)\not\models\exists y\,\forall x\,R(x,y)$. Contramodelo: dominio $\{0,1\}$ y $R=\{(0,1),(1,0)\}$. Cada elemento tiene un $R$-sucesor, pero ninguno es sucesor de los dos: $0$ no es sucesor de $0$ y $1$ no lo es de $1$. Es la ronda de la junta del capítulo 4, con dos vecinos.

**Ejemplo 5.9** (dos existenciales no hacen uno). $\exists x\,P(x),\ \exists x\,Q(x)\not\models\exists x\,(P(x)\wedge Q(x))$. Contramodelo: dominio $\{0,1\}$, $P=\{1\}$ y $Q=\{0\}$. Hay un caballero y hay alguien en la estación, pero el caballero no está en la estación. Este error, unir dos testigos que pueden ser distintos, es el que la condición de $\exists\mathrm{E}$ del capítulo 4 impide.

*Diagrama: **Dos contramodelos mínimos.** A la izquierda, el de $\forall x\,\exists y\,R(x,y)\not\models\exists y\,\forall x\,R(x,y)$: dos puntos, 0 y 1, con una flecha de ida y otra de vuelta; debajo, «premisa ✓, conclusión ✗». A la derecha, el de $\exists x\,P(x),\exists x\,Q(x)\not\models\exists x\,(P(x)\wedge Q(x))$: dos puntos, uno dentro del óvalo $P$ y el otro dentro del óvalo $Q$, sin intersección. Cada contramodelo es un dibujo que se revisa a ojo.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-4))

¿Cómo se encuentra un contramodelo? Para signaturas pequeñas y dominios chicos, por fuerza bruta: con un predicado binario sobre un dominio de $n$ elementos hay $2^{n^2}$ interpretaciones, 16 con $n=2$ y 512 con $n=3$. Los **buscadores de modelos finitos** (*finite model finders*), como Mace4, de William McCune, o el analizador de Alloy, del grupo de Daniel Jackson en el MIT, traducen la búsqueda a un problema SAT de los del capítulo 9 y prueban dominios cada vez más grandes. Alloy se usa para encontrar errores en el diseño de protocolos y de modelos de datos: el contramodelo es un escenario concreto que viola la especificación.

La búsqueda tiene dos límites, y los dos vienen del capítulo 6. Si no encuentra contramodelo hasta tamaño $n$, puede que exista uno más grande: la ausencia de contramodelos chicos no prueba nada. Y hay razonamientos inválidos cuyos únicos contramodelos son infinitos, como el de la última sección de este capítulo; para esos, ninguna búsqueda finita termina.

> **Laboratorio interactivo: Busca el contramodelo**
>
> Elige un razonamiento de la lista: unas premisas y una conclusión con un predicado binario $R$ y uno unario $P$. Arma una estructura: el tamaño del dominio (de 1 a 4), la matriz de $R$ y los elementos que cumplen $P$. Cada premisa y la conclusión se evalúan en vivo; ganas cuando todas las premisas son verdaderas y la conclusión, falsa. Si te rindes, el botón «Buscar» revisa todas las estructuras hasta el tamaño elegido y te muestra la primera que sirve, o te dice que no hay ninguna.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-lab-2

## Teorías y axiomas: órdenes, grupos y la aritmética de Peano

Hasta aquí, la estructura venía primero y la fórmula después. La matemática suele hacerlo al revés: se escriben axiomas y se estudia todo lo que los cumple.

**Definición 5.10** (teoría). Una **teoría** (*theory*) es un conjunto de enunciados $T$. Sus **modelos** son las estructuras $\mathcal M$ con $\mathcal M\models T$. La **teoría de una estructura** $\mathcal M$ es $\mathrm{Th}(\mathcal M)=\{\varphi:\mathcal M\models\varphi\}$, el conjunto de todos los enunciados verdaderos en ella. Una teoría es **completa** (*complete*) si para cada enunciado $\varphi$ contiene $\varphi$ o es consecuencia de ella $\neg\varphi$.

Tres teorías aparecen en todas partes.

**Órdenes.** Con un predicado binario $<$, la teoría de los **órdenes estrictos lineales** tiene tres axiomas:

$$
\forall x\,\neg(x<x),\qquad \forall x\,\forall y\,\forall z\,(x<y\wedge y<z\to x<z),\qquad \forall x\,\forall y\,(x<y\vee x=y\vee y<x).
$$

Sus modelos son $\mathbb N$, $\mathbb Z$, $\mathbb Q$, $\mathbb R$ con su orden usual, la Línea 1 del metro de Ciudad Ejemplo con «va antes que» y cualquier lista ordenada. Agregando $\forall x\,\forall y\,(x<y\to\exists z\,(x<z\wedge z<y))$, la **densidad** (*density*), quedan fuera $\mathbb N$, $\mathbb Z$ y los órdenes finitos de más de un elemento, y siguen $\mathbb Q$ y $\mathbb R$. Ningún enunciado de primer orden en el lenguaje de $<$ distingue $\mathbb Q$ de $\mathbb R$, aunque uno sea numerable y el otro no; el capítulo 6 explica por qué.

**Grupos.** Con una constante $e$, una función binaria $\cdot$ y una unaria ${}^{-1}$:

$$
\forall x\,\forall y\,\forall z\,((x\cdot y)\cdot z=x\cdot(y\cdot z)),\qquad \forall x\,(x\cdot e=x\wedge e\cdot x=x),\qquad \forall x\,(x\cdot x^{-1}=e\wedge x^{-1}\cdot x=e).
$$

Sus modelos son los grupos: los enteros con la suma, los giros de un cuadrado, las permutaciones de un mazo, los restos módulo 8 de la lanzadera de la Línea 1. La teoría de grupos no es completa: $\forall x\,\forall y\,(x\cdot y=y\cdot x)$ es verdadero en unos grupos y falso en otros, así que ni ella ni su negación son consecuencia de los axiomas.

**Aritmética de Peano.** Giuseppe Peano publicó en 1889 sus axiomas de los naturales, siguiendo ideas de Richard Dedekind de 1888. En primer orden, con $0$, el sucesor $S$, $+$ y $\cdot$, la **aritmética de Peano** (*Peano arithmetic*, PA) tiene seis axiomas y un esquema:

$$
\begin{aligned}
&\forall x\,\neg(S(x)=0) && \forall x\,\forall y\,(S(x)=S(y)\to x=y)\\
&\forall x\,(x+0=x) && \forall x\,\forall y\,(x+S(y)=S(x+y))\\
&\forall x\,(x\cdot 0=0) && \forall x\,\forall y\,(x\cdot S(y)=x\cdot y+x)\\
&\big(\varphi(0)\wedge\forall x\,(\varphi(x)\to\varphi(S(x)))\big)\to\forall x\,\varphi(x) && \text{para cada fórmula }\varphi .
\end{aligned}
$$

El último renglón no es un axioma sino infinitos, uno por cada fórmula: es el **esquema de inducción** (*induction schema*). El principio de inducción de Peano habla de *todo subconjunto* de los naturales, y eso es segundo orden; en primer orden solo se puede hablar de los subconjuntos que alguna fórmula define. Esa diferencia, que parece técnica, deja entrar en el capítulo 6 modelos de PA con números «infinitos» más grandes que todo natural.

*Diagrama: **Una teoría, muchos modelos.** Una tabla con cuatro estructuras en columnas, $\{1,2,3\}$, $\mathbb N$, $\mathbb Z$ y $\mathbb Q$, todas con su orden, dibujadas como puntos sobre una recta. En filas, cinco axiomas: irreflexiva, transitiva, lineal, sin máximo y densa. Cada casilla lleva ✓ o ✗. Las tres primeras filas son ✓ en todas; «sin máximo» elimina $\{1,2,3\}$; «densa» elimina además $\mathbb N$ y $\mathbb Z$. Cada axioma agregado achica el conjunto de modelos.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/05-modelos.html#05-diagrama-5))

## La igualdad y los modelos finitos

En este curso la igualdad es un símbolo lógico: $t_1=t_2$ siempre se interpreta como la identidad, «son el mismo objeto». No se elige, a diferencia de los demás predicados. Con ella el primer orden puede contar.

$$
\lambda_n=\exists x_1\cdots\exists x_n\bigwedge_{1\le i<j\le n}x_i\neq x_j
$$

dice «hay al menos $n$ elementos», y $\neg\lambda_{n+1}$, «hay a lo más $n$». Su conjunción fija el tamaño exacto. En el acertijo, $\mathsf{alma}\neq\mathsf{benito}\wedge\mathsf{alma}\neq\mathsf{celia}\wedge\mathsf{benito}\neq\mathsf{celia}$ es la hipótesis, escondida en el capítulo 4, de que los tres nombres son de tres personas distintas. Sin ella hay estructuras raras: una con un solo vecino que se llama a la vez Alma, Benito y Celia. En ese mundo, ¿se cumplen los dichos? Benito acusaría a Alma, es decir, a sí mismo, y la regla (A) exigiría $\mathrm{Cab}\leftrightarrow\neg\mathrm{Cab}$ para ese único vecino: imposible. Las bases de datos y Prolog evitan esta clase de sorpresas suponiendo que nombres distintos son objetos distintos, la **hipótesis de nombres únicos** (*unique names assumption*), que el capítulo 8 vuelve a encontrar.

Si se prefiere tratar $=$ como un predicado cualquiera, hay que agregar axiomas: reflexividad, simetría, transitividad y que sea una **congruencia** (*congruence*), es decir, que se pueda reemplazar iguales por iguales dentro de funciones y predicados, como $\forall x\,\forall y\,(x=y\to(\mathrm{Cab}(x)\to\mathrm{Cab}(y)))$. Así lo hacen algunos demostradores automáticos; otros tienen reglas especiales, como la **paramodulación** (*paramodulation*), porque los axiomas de igualdad multiplican las búsquedas.

Con la igualdad aparece la pregunta de qué tamaños de modelo admite una teoría. Algunas tienen solo modelos finitos de ciertos tamaños: los axiomas de grupo junto con $\forall x\,(x\cdot x=e)$ y $\lambda_2\wedge\neg\lambda_5$ tienen modelos con 2 y 4 elementos, pero no con 3. Otras no tienen ningún modelo finito.

**Proposición 5.11** (un orden sin máximo). La teoría $T_\infty$ con los axiomas

$$
\forall x\,\neg R(x,x),\qquad \forall x\,\forall y\,\forall z\,(R(x,y)\wedge R(y,z)\to R(x,z)),\qquad \forall x\,\exists y\,R(x,y)
$$

es satisfacible, pero no tiene ningún modelo finito.

**Demostración · [Proposición 5.11](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-solo-infinitos).** $\mathbb N$ con $R$ interpretada como $<$ es un modelo: $<$ es irreflexiva y transitiva, y cada $n$ cumple $n<n+1$. Supongamos ahora un modelo $\mathcal M$ con dominio finito de $k$ elementos. Partiendo de cualquier $d_0$, el tercer axioma da $d_1$ con $R(d_0,d_1)$, luego $d_2$ con $R(d_1,d_2)$, y así hasta $d_k$. Son $k+1$ elementos en un dominio de $k$, así que por el principio del palomar hay $i<j$ con $d_i=d_j$. Por transitividad, aplicada a la cadena $d_i,d_{i+1},\dots,d_j$, vale $R(d_i,d_j)$, es decir, $R(d_i,d_i)$, contra el primer axioma. $\square$

∎

Por eso un buscador de modelos finitos no termina con $T_\infty$: se queda probando tamaños para siempre. Y por eso «no tiene modelos finitos» es una propiedad que hay que demostrar, no comprobar.

Para terminar, una pregunta natural: ¿cuándo dos estructuras son «la misma»? Si una biyección entre los dominios respeta cada constante, función y predicado, las estructuras son **isomorfas** (*isomorphic*), y por inducción sobre las fórmulas se demuestra que satisfacen exactamente los mismos enunciados. Al revés no vale: estructuras que satisfacen los mismos enunciados, las **elementalmente equivalentes** (*elementarily equivalent*), pueden no ser isomorfas, como $\mathbb Q$ y $\mathbb R$ con su orden. Lo que el primer orden ve de una estructura infinita es menos que la estructura.

### Práctica (en la terminal): La definición de Tarski en cincuenta líneas

Vas a programar la definición de verdad como una función recursiva, evaluar el acertijo en la estructura de la estación, buscar por fuerza bruta los contramodelos de este capítulo y comprobar que el orden sin máximo no tiene modelos chicos. Entra a la carpeta `logica` del curso y activa el entorno, como en el capítulo 1 (`cd` y `activate`).

1. Guarda este programa como `modelos.py`:

```
"""Estructuras finitas y la definición de verdad de Tarski: evaluar fórmulas y buscar contramodelos.

Una fórmula es una tupla: ("R", "x", "y"), ("no", f), ("y", f, g), ("o", f, g), ("si", f, g),
("todo", "x", f), ("existe", "x", f). Sin bibliotecas. Uso: python modelos.py
"""
from itertools import product

def verdad(M, f, s):
    """¿M ⊨ f[s]? M = (dominio, interpretación); s asigna objetos a variables."""
    D, I = M
    op = f[0]
    if op == "no":
        return not verdad(M, f[1], s)
    if op == "y":
        return verdad(M, f[1], s) and verdad(M, f[2], s)
    if op == "o":
        return verdad(M, f[1], s) or verdad(M, f[2], s)
    if op == "si":
        return (not verdad(M, f[1], s)) or verdad(M, f[2], s)
    if op == "todo":
        return all(verdad(M, f[2], {**s, f[1]: d}) for d in D)
    if op == "existe":
        return any(verdad(M, f[2], {**s, f[1]: d}) for d in D)
    if op == "=":
        return s.get(f[1], f[1]) == s.get(f[2], f[2])
    args = tuple(s.get(t, I.get(t, t)) for t in f[1:])   # variable, constante u objeto
    return args in I[op]

def estructuras(n, binarios=("R",), unarios=()):
    """Todas las estructuras con dominio {0, ..., n-1} para los predicados dados."""
    D = range(n)
    pares = [(a, b) for a in D for b in D]
    for bits_b in product([0, 1], repeat=len(pares) * len(binarios)):
        I = {}
        for k, R in enumerate(binarios):
            I[R] = {p for p, b in zip(pares, bits_b[k * len(pares):]) if b}
        for bits_u in product([0, 1], repeat=n * len(unarios)):
            J = dict(I)
            for k, P in enumerate(unarios):
                J[P] = {(d,) for d, b in zip(D, bits_u[k * n:]) if b}
            yield (list(D), J)

def contramodelo(premisas, conclusion, hasta=3, **firma):
    for n in range(1, hasta + 1):
        for M in estructuras(n, **firma):
            if all(verdad(M, p, {}) for p in premisas) and not verdad(M, conclusion, {}):
                return M
    return None

# 1. La estructura del acertijo de Mirador
MIRADOR = (["Alma", "Benito", "Celia"],
           {"Cab": {("Alma",), ("Celia",)}, "Est": {("Alma",), ("Benito",), ("Celia",)},
            "Acusa": {("Benito", "Alma"), ("Celia", "Benito")},
            "alma": "Alma", "benito": "Benito", "celia": "Celia"})
dicho_alma = ("existe", "x", ("y", ("Est", "x"), ("no", ("Cab", "x"))))
regla_A = ("todo", "x", ("todo", "y", ("si", ("Acusa", "x", "y"),
           ("y", ("si", ("Cab", "x"), ("no", ("Cab", "y"))), ("si", ("no", ("Cab", "y")), ("Cab", "x"))))))
print("Mirador cumple el dicho de Alma:", verdad(MIRADOR, dicho_alma, {}))
print("Mirador cumple la regla A:", verdad(MIRADOR, regla_A, {}))

# 2. ∀x∃y R(x,y) no implica ∃y∀x R(x,y): el contramodelo más chico
TE = ("todo", "x", ("existe", "y", ("R", "x", "y")))
ET = ("existe", "y", ("todo", "x", ("R", "x", "y")))
M = contramodelo([TE], ET, binarios=("R",))
print("Contramodelo de TE |= ET:", M[0], sorted(M[1]["R"]))
print("Contramodelo de ET |= TE:", contramodelo([ET], TE, binarios=("R",)))

# 3. ∃x P(x), ∃x Q(x) no implican ∃x (P(x) ∧ Q(x))
M = contramodelo([("existe", "x", ("P", "x")), ("existe", "x", ("Q", "x"))],
                 ("existe", "x", ("y", ("P", "x"), ("Q", "x"))), binarios=(), unarios=("P", "Q"))
print("Contramodelo de P y Q por separado:", M[0], sorted(M[1]["P"]), sorted(M[1]["Q"]))

# 4. Un orden estricto sin máximo: ¿tiene modelos finitos?
irreflexiva = ("todo", "x", ("no", ("R", "x", "x")))
transitiva = ("todo", "x", ("todo", "y", ("todo", "z", ("si", ("y", ("R", "x", "y"), ("R", "y", "z")), ("R", "x", "z")))))
for n in range(1, 5):
    hay = any(all(verdad(N, f, {}) for f in (irreflexiva, transitiva, TE)) for N in estructuras(n))
    print(f"Orden estricto sin máximo con {n} elementos:", "sí" if hay else "no")
```

2. Córrelo:

```
# Windows
python modelos.py

# macOS y Linux
python3 modelos.py
```

3. Agrega al dominio de `MIRADOR` un cuarto vecino, `"Vecino 4"`, que no está en la estación ni acusa a nadie, y comprueba que las dos fórmulas siguen siendo verdaderas.

**Qué observar:** la estructura de la estación cumple el dicho de Alma y la regla (A). El contramodelo de $\forall\exists\models\exists\forall$ que encuentra la búsqueda es el del [Ejemplo 5.8](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-ej-ae), `[(0, 1), (1, 0)]`, y para la dirección válida la búsqueda devuelve `None`. Para el orden sin máximo, la respuesta es «no» con 1, 2, 3 y 4 elementos, como dice la [Proposición 5.11](https://aaramirez.github.io/logica-simbolica/05-modelos.html#mo-solo-infinitos); la búsqueda con 4 elementos ya revisa $2^{16}=65.536$ estructuras. En `verdad`, el caso `"todo"` es literalmente la línea del $\forall$ de la definición de Tarski: `{**s, f[1]: d}` es $s[x\mapsto d]$.

> **En la práctica.** **Una base de datos es una estructura finita.** Las tablas de una base de datos relacional son las interpretaciones de los predicados, y sus filas, los elementos del dominio. Una consulta SQL es una fórmula, y ejecutarla es aplicar la definición de Tarski: el motor recorre los dominios como el árbol de evaluación de este capítulo, aunque con índices y planes de ejecución para no revisar los $n^k$ casos. Las restricciones de integridad (`CHECK`, claves foráneas) son axiomas de una teoría, y una base de datos válida es un modelo de esa teoría. Del lado del diseño, Alloy y TLA+ (capítulo 12) buscan contramodelos de especificaciones, y Nitpick, en el asistente Isabelle, busca contramodelos de conjeturas antes de que alguien pierda una tarde tratando de demostrar algo falso.

## Ejercicios

**Ejercicio 5.1** ★☆☆. En la estructura $\mathcal E$ de la estación, evalúa: (a) $\exists x\,\exists y\,(\mathrm{Acusa}(x,y)\wedge\mathrm{Cab}(y))$; (b) $\forall x\,(\mathrm{Cab}(x)\to\neg\exists y\,\mathrm{Acusa}(y,x))$; (c) $\mathrm{Cab}(\mathrm{der}(\mathsf{alma}))$.

**Pista.** Para (b), busca un caballero al que alguien acuse.

**Solución.** (a) Verdadera: testigos $x=$ Benito, $y=$ Alma. (b) Falsa: Alma es caballero y Benito la acusa. (c) $\mathrm{der}^{\mathcal E}(\text{Alma})=\text{Benito}$, que no es caballero: falsa.

**Ejercicio 5.2** ★☆☆. Da un contramodelo de $\forall x\,(P(x)\vee Q(x))\models\forall x\,P(x)\vee\forall x\,Q(x)$.

**Pista.** Dos elementos bastan, uno en cada predicado.

**Solución.** Dominio $\{0,1\}$, $P=\{0\}$, $Q=\{1\}$. Cada elemento está en $P$ o en $Q$, pero ni todos están en $P$ ni todos en $Q$.

**Ejercicio 5.3** ★★☆. Demuestra que $\exists x\,(P(x)\to\forall y\,P(y))$ es válida, la llamada «paradoja del bebedor»: en todo bar no vacío hay alguien tal que, si él bebe, todos beben.

**Pista.** Separa dos casos en una estructura cualquiera: todos cumplen $P$, o alguno no.

**Solución.** Sea $\mathcal M$ una estructura. Si $P^{\mathcal M}=M$, cualquier $d$ (el dominio no es vacío) sirve de testigo, porque el consecuente $\forall y\,P(y)$ es verdadero. Si algún $d$ no está en $P^{\mathcal M}$, ese $d$ es testigo, porque el antecedente $P(d)$ es falso. En ambos casos $\mathcal M\models\exists x\,(P(x)\to\forall y\,P(y))$. Observa que la demostración usa que el dominio no es vacío y el tercero excluido.

**Ejercicio 5.4** ★★☆. Escribe un enunciado con solo la igualdad que sea verdadero exactamente en las estructuras con un número par de elementos, o explica por qué no lo intentarías con lo que sabes hasta ahora.

**Pista.** Con $\lambda_n$ se puede decir «al menos $n$» y «exactamente $n$». ¿Alcanza una fórmula finita para todos los pares?

**Solución.** No existe. Para dominios de tamaño acotado se puede escribir la disyunción de «exactamente 2», «exactamente 4», etc., pero un solo enunciado no distingue todos los pares de todos los impares: un enunciado con solo la igualdad tiene el mismo valor en todos los dominios de tamaño mayor que su número de cuantificadores. La demostración usa juegos de Ehrenfeucht-Fraïssé, que no están en este curso; el capítulo 6 muestra una consecuencia parecida con la compacidad: ningún enunciado dice «el dominio es finito».

**Ejercicio 5.5** ★★★. Sea $\pi:M\to N$ un isomorfismo entre $\mathcal M$ y $\mathcal N$. Demuestra por inducción que, para toda fórmula $\varphi$ y toda asignación $s$, $\mathcal M\models\varphi[s]$ si y solo si $\mathcal N\models\varphi[\pi\circ s]$.

**Pista.** Primero prueba $\pi(t^{\mathcal M}[s])=t^{\mathcal N}[\pi\circ s]$ para términos. En el caso de $\forall$, usa que $\pi$ es sobreyectiva.

**Solución.** Para términos, por inducción, usando $\pi(c^{\mathcal M})=c^{\mathcal N}$ y $\pi(f^{\mathcal M}(\bar a))=f^{\mathcal N}(\pi\bar a)$. Para atómicas, $(\bar a)\in P^{\mathcal M}$ si y solo si $(\pi\bar a)\in P^{\mathcal N}$, y la igualdad se conserva porque $\pi$ es inyectiva. Los conectivos son directos. Para $\forall x\,\varphi$: $\mathcal M\models\forall x\,\varphi[s]$ si y solo si para todo $d\in M$, $\mathcal M\models\varphi[s[x\mapsto d]]$, si y solo si (hipótesis inductiva) para todo $d$, $\mathcal N\models\varphi[\pi\circ s[x\mapsto\pi(d)]]$. Como $\pi$ es sobreyectiva, $\pi(d)$ recorre todo $N$, y eso es $\mathcal N\models\forall x\,\varphi[\pi\circ s]$.

## Con la IA

### Prompt para la IA: Pedir contramodelos

```
Te doy un razonamiento en primer orden con premisas y conclusión. Si no es válido, dame el contramodelo más chico que encuentres, con el dominio y la interpretación de cada símbolo, y muéstrame cómo se evalúan las premisas y la conclusión con la definición de Tarski. Si crees que es válido, dímelo y no inventes un contramodelo.
```

### Prompt para la IA: Revisar un modelo

```
Te paso una estructura finita y una fórmula con tres cuantificadores anidados. Evalúala paso a paso, diciendo en cada cuantificador qué elemento es el testigo o el contraejemplo. Después yo cambio un par de la interpretación y tú me dices qué rama del árbol de evaluación cambió.
```

## La idea clave

Una estructura da un dominio no vacío y un significado a cada símbolo, y la definición de Tarski dice, por recursión sobre la fórmula, cuándo un enunciado es verdadero en ella. Con eso se definen los modelos de una teoría, la validez (verdad en todas las estructuras) y la consecuencia lógica (verdad en todos los modelos de las premisas), y todo se reduce a la satisfacibilidad. La asimetría es el corazón del capítulo: para afirmar que algo es válido hay que hablar de todos los modelos, finitos e infinitos, pero para refutarlo basta uno.

## Pruébate

### Pruébate

- **¿Qué tiene una estructura que no tiene una valuación proposicional?**
  Respuesta: Un dominio de objetos y una interpretación para cada constante, función y predicado; la valuación solo da verdadero o falso a cada letra.
- **¿Por qué hace falta una asignación para evaluar $\exists y\,\mathrm{Acusa}(x,y)$?**
  Respuesta: Porque $x$ es libre: su valor depende de a quién se refiera $x$. Para enunciados, por el lema de coincidencia, la asignación no importa.
- **¿Qué diferencia hay entre un testigo y un contraejemplo?**
  Respuesta: Un testigo es un elemento que hace verdadero un $\exists$; un contraejemplo es uno que hace falso un $\forall$.
- **¿Cómo se reduce $\Gamma\models\varphi$ a la satisfacibilidad?**
  Respuesta: $\Gamma\models\varphi$ si y solo si $\Gamma\cup\{\neg\varphi\}$ no tiene modelos.
- **¿Por qué el esquema de inducción de Peano tiene infinitos axiomas?**
  Respuesta: Porque en primer orden no se puede cuantificar sobre subconjuntos; se escribe un axioma por cada fórmula $\varphi$.
- **¿Por qué un buscador de modelos finitos no termina con un orden estricto sin máximo?**
  Respuesta: Porque esa teoría es satisfacible pero solo tiene modelos infinitos: ningún tamaño finito funciona.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la paradoja del mentiroso y cómo la usa Tarski para mostrar que un lenguaje no puede definir su propia verdad?
   Pista: busca «Tarski undefinability theorem liar paradox».
2. ¿Qué son los juegos de Ehrenfeucht-Fraïssé y para qué sirven en teoría de bases de datos?
   Pista: busca «Ehrenfeucht-Fraïssé games finite model theory».
3. ¿Qué es el espectro de un enunciado y qué dice el problema del espectro de Scholz?
   Pista: busca «spectrum problem Scholz 1952 NE».
4. ¿Qué es la «semántica de juegos» de Hintikka, en la que un verificador y un refutador eligen testigos?
   Pista: busca «game-theoretical semantics Hintikka».
5. ¿Por qué Alloy busca contramodelos en «ámbitos pequeños» y qué es la hipótesis del ámbito pequeño?
   Pista: busca «small scope hypothesis Alloy Jackson».

## Para saber más

### Para saber más

- [Tarski's Truth Definitions](https://plato.stanford.edu/entries/tarski-truth/) · la entrada de la Enciclopedia de Filosofía de Stanford sobre la definición de verdad, en inglés
- [Model Theory](https://plato.stanford.edu/entries/model-theory/) · la entrada de la misma enciclopedia sobre la teoría de modelos, en inglés
- [Alloy](https://alloytools.org/) · el lenguaje y analizador de Daniel Jackson para buscar contramodelos de especificaciones, en inglés
- [Sets, Logic, Computation](https://builds.openlogicproject.org/) · libro abierto del Open Logic Project con estructuras, satisfacción y teorías, en inglés

---

# Corrección, completitud y los límites de la lógica

*Hay dos maneras de saber que algo se sigue: demostrarlo con reglas (⊢) o comprobar que vale en todos los modelos (⊨). Este capítulo demuestra que en primer orden coinciden, con la construcción de Henkin, y saca las consecuencias: compacidad, modelos no estándar, Löwenheim-Skolem. Después muestra lo que queda fuera: la validez no se puede decidir con un algoritmo y la aritmética tiene verdades que ninguna teoría razonable demuestra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html.

El material de Computación está en proceso de curado: puede tener errores.

## Corrección: lo que se demuestra es válido

Los capítulos 3 y 4 construyeron un juego de reglas, la deducción natural, para escribir demostraciones: $\Gamma\vdash\varphi$ dice que hay una derivación de $\varphi$ cuyos supuestos abiertos están en $\Gamma$. El capítulo 5 definió otra cosa, la consecuencia lógica: $\Gamma\models\varphi$ dice que $\varphi$ es verdadera en todo modelo de $\Gamma$. La primera es **sintaxis**, un juego con símbolos que una computadora revisa sin entender nada. La segunda es **semántica**, y habla de todas las estructuras posibles, también las infinitas. Este capítulo trata del puente entre las dos.

> **Imagínalo así.** Una calculadora de bolsillo manipula dígitos con reglas fijas; nunca «ve» cantidades. Confiamos en ella por dos garantías: que cada resultado que muestra es el correcto (no se equivoca) y que puede calcular cualquier suma que le pidamos (no se queda corta). La corrección y la completitud son esas dos garantías para las reglas de la lógica: no demuestran nada falso, y no les falta nada verdadero.

Para fórmulas con variables libres, $\Gamma\models\varphi$ quiere decir que para toda estructura $\mathcal M$ y toda asignación $s$, si $\mathcal M\models\gamma[s]$ para cada $\gamma\in\Gamma$, entonces $\mathcal M\models\varphi[s]$.

**Teorema 6.1** (teorema de corrección). Si $\Gamma\vdash\varphi$, entonces $\Gamma\models\varphi$.

La **corrección** (*soundness*) se demuestra por inducción sobre la derivación: se muestra que cada regla convierte consecuencias lógicas en consecuencias lógicas. Para la parte proposicional, la comprobación es la misma que en el capítulo 3, una fila de la tabla a la vez; lo nuevo son los cuantificadores.

**Demostración · [Teorema 6.1](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-correccion).** Por inducción sobre la altura de la derivación de $\varphi$ desde $\Gamma$, probamos que toda estructura $\mathcal M$ y asignación $s$ que satisfacen los supuestos abiertos satisfacen $\varphi$.

*Supuesto.* Si la derivación es solo $\varphi$, con $\varphi\in\Gamma$, es inmediato.

*Conectivos.* Cada regla proposicional se verifica con la cláusula de Tarski del conectivo. Por ejemplo, en $\to\mathrm{I}$, si toda $(\mathcal M,s)$ que satisface $\Gamma\cup\{\psi\}$ satisface $\chi$, entonces toda $(\mathcal M,s)$ que satisface $\Gamma$ o falla en $\psi$ o satisface $\chi$, es decir, satisface $\psi\to\chi$.

*$\forall\mathrm{E}$.* Si $\Gamma\models\forall x\,\varphi$ y $(\mathcal M,s)$ satisface $\Gamma$, entonces $\mathcal M\models\varphi[s[x\mapsto d]]$ para todo $d$, en particular para $d=t^{\mathcal M}[s]$. Por el lema de sustitución del capítulo 5, eso es $\mathcal M\models\varphi[t/x]\,[s]$.

*$\exists\mathrm{I}$.* Si $\mathcal M\models\varphi[t/x]\,[s]$, por el lema de sustitución $\mathcal M\models\varphi[s[x\mapsto t^{\mathcal M}[s]]]$, y $t^{\mathcal M}[s]$ es el testigo de $\exists x\,\varphi$.

*$\forall\mathrm{I}$.* Por hipótesis inductiva, $\Gamma'\models\varphi[y/x]$, donde $\Gamma'\subseteq\Gamma$ son los supuestos abiertos y $y$ no es libre en $\Gamma'$ ni en $\forall x\,\varphi$. Sea $(\mathcal M,s)$ que satisface $\Gamma'$ y sea $d\in M$. Como $y$ no es libre en $\Gamma'$, por el lema de coincidencia $s[y\mapsto d]$ también satisface $\Gamma'$, así que $\mathcal M\models\varphi[y/x]\,[s[y\mapsto d]]$. Por el lema de sustitución, $\mathcal M\models\varphi\,[s[y\mapsto d][x\mapsto d]]$, y como $y$ no es libre en $\forall x\,\varphi$, por coincidencia, $\mathcal M\models\varphi[s[x\mapsto d]]$. Valiendo para todo $d$, $\mathcal M\models\forall x\,\varphi\,[s]$.

*$\exists\mathrm{E}$.* Tenemos $\Gamma\models\exists x\,\varphi$ y $\Gamma\cup\{\varphi[y/x]\}\models\chi$, con $y$ no libre en $\Gamma$, en $\exists x\,\varphi$ ni en $\chi$. Sea $(\mathcal M,s)$ que satisface $\Gamma$. Hay un testigo $d$ con $\mathcal M\models\varphi[s[x\mapsto d]]$. La asignación $s'=s[y\mapsto d]$ satisface $\Gamma$ (coincidencia) y $\varphi[y/x]$ (sustitución, más coincidencia porque $y$ no es libre en $\exists x\,\varphi$). Por hipótesis, $\mathcal M\models\chi[s']$, y como $y$ no es libre en $\chi$, $\mathcal M\models\chi[s]$. $\square$

∎

Las condiciones sobre las variables nuevas del capítulo 4 aparecieron en la demostración justo donde se usó el lema de coincidencia: sin ellas, el teorema sería falso. La corrección tiene un uso práctico inmediato: **un contramodelo demuestra que algo no se puede demostrar**. Si hubiera una derivación de $\forall y\,\exists x\,R(x,y)\vdash\exists x\,\forall y\,R(x,y)$, la conclusión sería verdadera en todo modelo de la premisa, y la ronda de la junta muestra que no lo es.

## El teorema de completitud de Gödel con la construcción de Henkin

La dirección inversa es la difícil: si $\varphi$ es verdadera en *todas* las estructuras, ¿existe una derivación? David Hilbert y Wilhelm Ackermann plantearon la pregunta en 1928, y Kurt Gödel la respondió en su tesis doctoral de 1929, publicada en 1930. La demostración que se enseña hoy es la de Leon Henkin, de 1949, y tiene una idea muy bella: si un conjunto de fórmulas no lleva a contradicción, se construye un modelo **con las propias fórmulas como materia prima**.

**Teorema 6.2** (teorema de completitud (Gödel, 1929)). Sea $\sigma$ una signatura numerable. Si $\Gamma\models\varphi$, entonces $\Gamma\vdash\varphi$. Equivalentemente: todo conjunto de enunciados **consistente** (*consistent*), es decir, del que no se deriva $\bot$, tiene un modelo.

Las dos formas son equivalentes: si $\Gamma\not\vdash\varphi$, entonces $\Gamma\cup\{\neg\varphi\}$ es consistente (si derivara $\bot$, por reducción al absurdo $\Gamma\vdash\varphi$); un modelo de ese conjunto es un contramodelo de $\Gamma\models\varphi$. Demostramos la segunda forma en cuatro pasos. Para simplificar, trabajamos con enunciados.

*Diagrama: **La construcción de Henkin.** Un flujo de cuatro etapas, de izquierda a derecha. (1) $\Gamma$ consistente. (2) Testigos: por cada $\exists x\,\varphi$ se agrega una constante nueva $c_\varphi$ y el axioma $\exists x\,\varphi\to\varphi[c_\varphi/x]$. (3) Lindenbaum: se recorren todos los enunciados y se agrega cada uno o su negación, sin perder la consistencia, hasta un conjunto $\Delta$ maximal. (4) El modelo de términos: el dominio son los términos cerrados, y $P(t)$ es verdadera si $P(t)\in\Delta$. Debajo, la promesa que une las etapas: «φ es verdadera en el modelo si y solo si φ está en Δ».* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-1))

**Paso 1: testigos.** El problema de construir un modelo con símbolos es que $\Gamma$ puede afirmar $\exists x\,\neg\mathrm{Cab}(x)$ sin nombrar a nadie. Henkin le da un nombre a cada existencial.

**Lema 6.3** (agregar un testigo conserva la consistencia). Si $\Gamma$ es consistente y $c$ es una constante que no aparece en $\Gamma$ ni en $\varphi$, entonces $\Gamma\cup\{\exists x\,\varphi\to\varphi[c/x]\}$ es consistente.

**Demostración · [Lema 6.3](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-testigo).** Supongamos que $\Gamma\cup\{\exists x\,\varphi\to\varphi[c/x]\}\vdash\bot$. Por reducción al absurdo, $\Gamma\vdash\neg(\exists x\,\varphi\to\varphi[c/x])$, y de ahí, por reglas proposicionales, $\Gamma\vdash\exists x\,\varphi$ y $\Gamma\vdash\neg\varphi[c/x]$. Como $c$ no aparece en $\Gamma$, en la derivación de $\neg\varphi[c/x]$ podemos cambiar $c$ por una variable $y$ que no aparezca en ella, y sigue siendo una derivación correcta desde $\Gamma$: $\Gamma\vdash\neg\varphi[y/x]$. Como $y$ no es libre en $\Gamma$, $\forall\mathrm{I}$ da $\Gamma\vdash\forall y\,\neg\varphi[y/x]$, y por De Morgan para cuantificadores (capítulo 4), $\Gamma\vdash\neg\exists x\,\varphi$. Junto con $\Gamma\vdash\exists x\,\varphi$, $\Gamma\vdash\bot$: contradicción. $\square$

∎

Agregar constantes crea enunciados existenciales nuevos que también necesitan testigo. Se repite: $\sigma_0=\sigma$, y $\sigma_{n+1}$ agrega una constante $c_\varphi$ por cada enunciado $\exists x\,\varphi$ de $\sigma_n$. La unión $\sigma_H$ sigue siendo numerable. Se agregan a $\Gamma$ todos los **axiomas de Henkin** $\exists x\,\varphi\to\varphi[c_\varphi/x]$. El conjunto resultante, $\Gamma_H$, es consistente: una derivación de $\bot$ usaría solo un número finito de axiomas de Henkin, y se pueden agregar de a uno, cada vez con una constante que no aparece en los anteriores (los de menor nivel primero), aplicando el [Lema 6.3](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-testigo).

**Paso 2: Lindenbaum.**

**Lema 6.4** (lema de Lindenbaum). Todo conjunto consistente $\Gamma_H$ de enunciados de una signatura numerable está contenido en un conjunto $\Delta$ consistente y **maximal**: para cada enunciado $\psi$, $\psi\in\Delta$ o $\neg\psi\in\Delta$.

**Demostración · [Lema 6.4](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-lindenbaum).** Como la signatura es numerable, los enunciados se pueden listar: $\psi_0,\psi_1,\psi_2,\dots$ Sea $\Delta_0=\Gamma_H$ y $\Delta_{n+1}=\Delta_n\cup\{\psi_n\}$ si eso es consistente, o $\Delta_n\cup\{\neg\psi_n\}$ si no. Cada $\Delta_n$ es consistente: si $\Delta_n\cup\{\psi_n\}$ y $\Delta_n\cup\{\neg\psi_n\}$ fueran ambos inconsistentes, tendríamos $\Delta_n\vdash\neg\psi_n$ y $\Delta_n\vdash\neg\neg\psi_n$, y $\Delta_n$ sería inconsistente. Sea $\Delta=\bigcup_n\Delta_n$. Es maximal por construcción. Es consistente porque una derivación de $\bot$ usa un número finito de supuestos, todos en algún $\Delta_n$. $\square$

∎

Un conjunto maximal consistente se comporta como una lista completa de verdades. Se comprueba sin dificultad que es cerrado por derivación ($\Delta\vdash\psi$ implica $\psi\in\Delta$) y que $\neg\psi\in\Delta$ si y solo si $\psi\notin\Delta$, $\psi\wedge\chi\in\Delta$ si y solo si ambos están, y así con los demás conectivos. Lo que aportan los testigos es la cláusula del existencial: $\exists x\,\varphi\in\Delta$ si y solo si $\varphi[t/x]\in\Delta$ para algún término cerrado $t$. De izquierda a derecha, por el axioma de Henkin, $t=c_\varphi$ sirve. De derecha a izquierda, por $\exists\mathrm{I}$.

**Paso 3: el modelo de términos.** El dominio se fabrica con los términos cerrados de $\sigma_H$. Como $\Delta$ puede decir $\mathsf{alma}=\mathrm{der}(\mathsf{celia})$, se identifican los términos que $\Delta$ declara iguales: $t\sim u$ si $(t=u)\in\Delta$. Las reglas de la igualdad hacen de $\sim$ una equivalencia compatible con funciones y predicados, y el modelo $\mathcal M_\Delta$ es:

$$
M_\Delta=\{[t]: t\ \text{término cerrado}\},\qquad c^{\mathcal M_\Delta}=[c],\qquad f^{\mathcal M_\Delta}([t_1],\dots,[t_n])=[f(t_1,\dots,t_n)],
$$

$$
([t_1],\dots,[t_n])\in P^{\mathcal M_\Delta}\iff P(t_1,\dots,t_n)\in\Delta .
$$

Por inducción sobre términos, el valor de cada término cerrado $t$ en $\mathcal M_\Delta$ es su propia clase, $[t]$.

**Paso 4: el lema de verdad.**

**Lema 6.5** (lema de verdad). Para todo enunciado $\psi$ de $\sigma_H$: $\mathcal M_\Delta\models\psi$ si y solo si $\psi\in\Delta$.

**Demostración · [Lema 6.5](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-verdad).** Por inducción sobre el número de conectivos y cuantificadores de $\psi$. Para atómicas es la definición de $P^{\mathcal M_\Delta}$ (y de $\sim$, para la igualdad). Para los conectivos, se usan las propiedades de $\Delta$: por ejemplo, $\mathcal M_\Delta\models\neg\psi$ si y solo si $\mathcal M_\Delta\not\models\psi$, si y solo si (hipótesis inductiva) $\psi\notin\Delta$, si y solo si $\neg\psi\in\Delta$. Para el existencial:

$$
\begin{aligned}
\mathcal M_\Delta\models\exists x\,\varphi
&\iff \mathcal M_\Delta\models\varphi\,[x\mapsto[t]]\ \text{para algún término cerrado}\ t &&\text{(todo elemento es un } [t])\\
&\iff \mathcal M_\Delta\models\varphi[t/x]\ \text{para algún}\ t &&\text{(lema de sustitución)}\\
&\iff \varphi[t/x]\in\Delta\ \text{para algún}\ t &&\text{(hipótesis inductiva)}\\
&\iff \exists x\,\varphi\in\Delta &&\text{(testigos de Henkin).}
\end{aligned}
$$

El universal se reduce al existencial con $\forall x\,\varphi\leftrightarrow\neg\exists x\,\neg\varphi$. $\square$

∎

Como $\Gamma\subseteq\Delta$, el lema de verdad da $\mathcal M_\Delta\models\Gamma$, y olvidando las constantes nuevas queda una $\sigma$-estructura que es modelo de $\Gamma$. Eso termina la demostración del teorema de completitud. $\square$

*Diagrama: **El puente entre ⊢ y ⊨.** Dos orillas. A la izquierda, la sintaxis: $\Gamma\vdash\varphi$, con un árbol de derivación pequeño, finito, que una computadora revisa. A la derecha, la semántica: $\Gamma\models\varphi$, con una nube de estructuras, finitas e infinitas, todas con ✓. De izquierda a derecha, la flecha de la corrección («lo demostrado es válido»); de derecha a izquierda, la de la completitud («lo válido se demuestra», Gödel 1929, Henkin 1949). Debajo de cada flecha, su herramienta: inducción sobre derivaciones; el modelo de términos.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-2))

> **Laboratorio interactivo: El puente entre ⊢ y ⊨**
>
> Elige una fórmula de la lista. Si es válida, el laboratorio construye su demostración en deducción natural línea a línea, con el botón «Siguiente paso», y dice qué regla se usó y qué condición se revisó. Si no es válida, dibuja el contramodelo y evalúa la fórmula en él. En todos los casos, la lectura recuerda qué teorema garantiza que no existe la otra cosa: un contramodelo de una fórmula demostrada (corrección) o una demostración de una fórmula con contramodelo (completitud, leída al revés).
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-lab-1

## Compacidad y sus consecuencias: modelos no estándar

Una derivación es un objeto finito: usa un número finito de premisas. Esa trivialidad, combinada con la completitud, da uno de los resultados más usados de la lógica.

**Teorema 6.6** (teorema de compacidad). Un conjunto de enunciados $\Gamma$ tiene un modelo si y solo si cada subconjunto finito de $\Gamma$ tiene un modelo.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-compacidad).** Si $\Gamma$ tiene un modelo, ese modelo lo es de cada subconjunto. Recíprocamente, si $\Gamma$ no tiene modelo, $\Gamma\models\bot$; por completitud, $\Gamma\vdash\bot$; la derivación usa un subconjunto finito $\Gamma_0\subseteq\Gamma$, así que $\Gamma_0\vdash\bot$; por corrección, $\Gamma_0\models\bot$, y $\Gamma_0$ no tiene modelo. $\square$

∎

Gödel la obtuvo en 1930 para lenguajes numerables, y Anatoli Maltsev la extendió en 1936 a lenguajes de cualquier tamaño. Sus consecuencias muestran lo que el primer orden **no puede** decir.

**Corolario 6.7** (la finitud no es expresable). Si una teoría $T$ tiene modelos finitos de tamaño arbitrariamente grande, tiene un modelo infinito. En consecuencia, ningún conjunto de enunciados tiene como modelos exactamente las estructuras finitas.

**Demostración · [Corolario 6.7](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-finitud).** Sea $\Gamma=T\cup\{\lambda_n:n\ge2\}$, donde $\lambda_n$ dice «hay al menos $n$ elementos» (capítulo 5). Un subconjunto finito de $\Gamma$ contiene solo finitos $\lambda_n$, con $n\le N$; un modelo finito de $T$ con al menos $N$ elementos lo satisface. Por compacidad, $\Gamma$ tiene un modelo, y ese modelo satisface todos los $\lambda_n$: es infinito. Si un conjunto $\Phi$ tuviera como modelos exactamente las estructuras finitas, tendría modelos finitos de todo tamaño y, por lo anterior, uno infinito. $\square$

∎

La consecuencia más famosa es sobre los naturales. Sea $\mathrm{Th}(\mathbb N)$ el conjunto de **todos** los enunciados verdaderos en $\mathbb N$ con $0$, $S$, $+$, $\cdot$ y $<$. Agreguemos una constante nueva $c$ y los infinitos axiomas

$$
c>\overline{0},\quad c>\overline{1},\quad c>\overline{2},\quad\dots,\qquad\text{donde}\ \overline{n}=\underbrace{S(S(\cdots S}_{n}(0)\cdots)).
$$

Cada subconjunto finito tiene modelo: el propio $\mathbb N$, interpretando $c$ como un número mayor que todos los $\overline n$ que aparecen. Por compacidad, hay un modelo $\mathcal N$ de todo el conjunto. En $\mathcal N$ valen todos los enunciados verdaderos de la aritmética y, sin embargo, hay un elemento $c^{\mathcal N}$ mayor que todo natural. Es un **modelo no estándar** (*nonstandard model*) de la aritmética: Thoralf Skolem construyó el primero en 1934.

*Diagrama: **Un modelo no estándar de la aritmética.** Una recta. A la izquierda, los naturales estándar $0,1,2,3,\dots$ como puntos que se alejan hacia la derecha. Después de ellos, sin tocarse, varios segmentos, cada uno una copia de los enteros $\dots,c-1,c,c+1,\dots$, sin primero ni último elemento. Entre dos copias cualesquiera hay otra (las copias están ordenadas como los racionales). Un rótulo: «todo enunciado verdadero en ℕ es verdadero aquí»; otro, señalando $c$: «mayor que todo natural».* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-3))

Como $\mathcal N$ cumple los mismos enunciados que $\mathbb N$, en él todo elemento tiene sucesor y todo elemento distinto de cero tiene antecesor; por eso alrededor de $c$ hay una copia entera de $\mathbb Z$. Un modelo no estándar numerable tiene siempre el orden de $\mathbb N$ seguido de copias de $\mathbb Z$ ordenadas como $\mathbb Q$. Nada de esto contradice a Dedekind, que demostró que los axiomas de Peano en **segundo orden** caracterizan $\mathbb N$ salvo isomorfismo: lo que falla es el primer orden, cuyo esquema de inducción solo habla de conjuntos definibles. La misma idea, aplicada a los reales, le dio a Abraham Robinson en los años 60 el **análisis no estándar** (*nonstandard analysis*), con infinitesimales rigurosos.

> **Laboratorio interactivo: Compacidad en acción**
>
> Agrega los axiomas $c>\overline{0}$, $c>\overline{1}$, $c>\overline{2}$… uno a uno con el botón, o mueve el deslizador para tener los $n$ primeros. La recta muestra un modelo dentro de $\mathbb N$ que sobrevive: $c$ se mueve un paso a la derecha para cumplir el axioma nuevo, y la lectura dice qué valor tiene. Al marcar «todos los axiomas», ningún natural sirve, y el dibujo cambia al modelo no estándar: después de los naturales aparece la copia de $\mathbb Z$ donde vive $c$.
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-lab-2

## El teorema de Löwenheim-Skolem

La demostración de Henkin dice algo más que «hay un modelo»: el modelo de términos está hecho con los términos cerrados de una signatura numerable, así que es **numerable** (finito o del tamaño de $\mathbb N$). Eso es, casi sin trabajo extra, la primera mitad del teorema.

**Teorema 6.8** (teorema de Löwenheim-Skolem). Sea $\Gamma$ un conjunto de enunciados de una signatura numerable.

1. (Hacia abajo.) Si $\Gamma$ tiene un modelo, tiene un modelo numerable.
2. (Hacia arriba.) Si $\Gamma$ tiene un modelo infinito, tiene modelos de todo cardinal infinito $\kappa$.

**Demostración · [Teorema 6.8](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#cc-ls).** (1) Si $\Gamma$ tiene modelo, por corrección es consistente, y el modelo de términos de la demostración de completitud es numerable.

(2) Agreguemos $\kappa$ constantes nuevas $c_i$ y los enunciados $c_i\neq c_j$ para $i\neq j$. Un subconjunto finito menciona finitas constantes, y el modelo infinito de $\Gamma$ lo satisface interpretándolas como elementos distintos. Por compacidad, todo el conjunto tiene un modelo, con al menos $\kappa$ elementos. La versión general de la parte (1), para signaturas de tamaño $\kappa$ (la demostración de Henkin con $\kappa$ constantes), da uno de tamaño exactamente $\kappa$. $\square$

∎

Leopold Löwenheim probó la primera parte en 1915, y Skolem la simplificó y generalizó en 1920 y 1922; la versión hacia arriba se debe a Alfred Tarski. El resultado tiene una consecuencia que en su momento pareció un escándalo, la **paradoja de Skolem** (*Skolem's paradox*). La teoría de conjuntos de Zermelo-Fraenkel se escribe en primer orden con una signatura numerable, un solo predicado $\in$, y demuestra que existen conjuntos no numerables, como $\mathbb R$. Si es consistente, por Löwenheim-Skolem tiene un modelo numerable. ¿Cómo puede un modelo numerable contener un conjunto no numerable?

No hay contradicción. «No numerable» significa «no existe una biyección con $\mathbb N$», y dentro del modelo esa biyección no existe; desde afuera, vemos que el «$\mathbb R$ del modelo» tiene solo una cantidad numerable de elementos, y la biyección que lo demuestra no es un elemento del modelo. La numerabilidad es relativa al modelo. La lección es la del capítulo 5, ahora en grande: ninguna teoría de primer orden con un modelo infinito determina su modelo salvo isomorfismo. Los axiomas del orden denso sin extremos, por ejemplo, tienen como modelos a $\mathbb Q$, numerable, y a $\mathbb R$, no numerable, y ningún enunciado de primer orden en el lenguaje de $<$ los distingue.

¿Por qué no usar entonces la lógica de segundo orden, que sí caracteriza $\mathbb N$ y $\mathbb R$? Porque se pierde todo lo anterior: en segundo orden no hay compacidad ni Löwenheim-Skolem, y tampoco hay un sistema de demostración correcto y completo. Per Lindström demostró en 1969 que, en un sentido preciso, la lógica de primer orden es la más fuerte que tiene a la vez compacidad y Löwenheim-Skolem hacia abajo. Sus limitaciones de expresión son el precio de sus buenas propiedades.

## Church y Turing: la validez en primer orden es indecidible (la demostración está en Teoría de la computación)

La completitud dice que toda fórmula válida tiene una demostración. Eso sugiere un algoritmo: dada $\varphi$, buscar una demostración. Las derivaciones se pueden enumerar, de la más corta a la más larga, como se enumeran las cadenas de un alfabeto; revisar que una cadena es una derivación correcta es mecánico. Si $\varphi$ es válida, la búsqueda la encuentra tarde o temprano.

¿Y si no es válida? La búsqueda no termina nunca. Para decidir, haría falta también buscar un contramodelo, pero los contramodelos pueden ser infinitos, como en la última sección del capítulo 5, y esos no se pueden enumerar. Hilbert y Ackermann llamaron a esta pregunta, en 1928, el **problema de la decisión** (*Entscheidungsproblem*): ¿hay un algoritmo que decida si una fórmula de primer orden es válida? La respuesta llegó en 1936, por dos caminos independientes.

**Teorema 6.9** (teorema de Church y Turing (1936)). No existe un algoritmo que, dada una fórmula de primer orden, decida si es válida. Sí existe uno que se detiene y dice «válida» exactamente cuando lo es: la validez es **semidecidible** (*semi-decidable*), o recursivamente enumerable.

Alonzo Church lo demostró con el cálculo lambda y Alan Turing con sus máquinas. La idea de Turing es escribir, para cada máquina $T$ y cada entrada $w$, una fórmula $\varphi_{T,w}$ que es válida si y solo si $T$ se detiene con $w$; si la validez fuera decidible, el problema de la parada también lo sería. La demostración completa, con la reducción y la indecidibilidad de la parada, está en el capítulo de reducciones de [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html); aquí solo importa la frase del patrón: **completo no quiere decir decidible**. Hay un procedimiento que encuentra todas las demostraciones, pero no uno que diga cuándo no hay ninguna. Boris Trakhtenbrot agregó en 1950 un giro: si solo se consideran las estructuras finitas, la validez ni siquiera es semidecidible, y además no hay un sistema de demostración correcto y completo para ella.

*Diagrama: **Qué se puede decidir.** Tres franjas concéntricas de enunciados de primer orden. En el centro, los fragmentos decidibles: la lógica proposicional (tablas de verdad), la lógica monádica (solo predicados de un argumento, Löwenheim 1915), la clase $\exists^*\forall^*$ de Bernays y Schönfinkel y la aritmética de Presburger, sin multiplicación (1929). En la franja siguiente, la validez de primer orden en general: semidecidible, porque las demostraciones se enumeran (completitud). Afuera, lo que no es ni siquiera semidecidible: la validez en estructuras finitas (Trakhtenbrot, 1950) y la verdad en $\mathbb N$ (Gödel, 1931).* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-4))

Los demostradores automáticos viven con esto todos los días. Vampire o E, ante una conjetura, responden «demostrado», «hay contramodelo» o, después del tiempo límite, «no sé». Los solucionadores SMT de la tercera parte usan fragmentos decidibles siempre que pueden: Z3 decide la aritmética lineal, que es parte de la aritmética de Presburger, y la herramienta Ivy restringe a propósito las especificaciones de protocolos distribuidos a la clase de Bernays y Schönfinkel, para que la verificación siempre termine.

## Los teoremas de incompletitud de Gödel, explicados

En 1931, dos años después de la completitud, Gödel publicó un resultado con un nombre casi opuesto. Conviene separar los dos sentidos de «completo». El teorema de 1929 habla de un **sistema de deducción**: demuestra todas las fórmulas válidas, las verdaderas en todos los modelos. El de 1931 habla de una **teoría**: ¿decide cada enunciado, demostrándolo o refutándolo? Una teoría con modelos que no se parecen entre sí, como la de grupos, no es completa, y eso no sorprende a nadie. Lo sorprendente es que la aritmética no se puede completar.

**Teorema 6.10** (primer teorema de incompletitud (Gödel, 1931; Rosser, 1936)). Sea $T$ una teoría consistente, cuyos axiomas se pueden reconocer con un algoritmo y que demuestra los hechos básicos de la aritmética (por ejemplo, la aritmética de Peano del capítulo 5). Entonces hay un enunciado $G_T$ tal que $T\not\vdash G_T$ y $T\not\vdash\neg G_T$.

La demostración completa es larga y técnica; sus ideas caben en tres pasos.

**Aritmetización.** Cada símbolo recibe un número, y cada fórmula, una sucesión de símbolos, recibe un número único, su **número de Gödel** (*Gödel number*) $\ulcorner\varphi\urcorner$. Gödel usó potencias de primos: el $k$-ésimo símbolo es el exponente del $k$-ésimo primo, y la factorización única permite recuperar la fórmula. Una derivación es una sucesión de fórmulas, y también recibe un número. «$d$ es el número de una derivación en $T$ de la fórmula de número $n$» es una relación entre números, calculable con un algoritmo, y Gödel mostró que se puede escribir con una fórmula aritmética $\mathrm{Der}_T(d,n)$. Con ella se define $\mathrm{Prov}_T(n)=\exists d\,\mathrm{Der}_T(d,n)$: «la fórmula de número $n$ es demostrable en $T$».

**Lema diagonal.** Para cada fórmula $\psi(x)$ con una variable libre hay un enunciado $\delta$ tal que $T\vdash\delta\leftrightarrow\psi(\overline{\ulcorner\delta\urcorner})$. Es un enunciado que dice de sí mismo «tengo la propiedad $\psi$». No hay trampa: es el mismo truco con que un programa imprime su propio código, como en la práctica de esta sección, y su versión para programas es el teorema de recursión de Kleene.

**El enunciado de Gödel.** Se aplica el lema diagonal a $\neg\mathrm{Prov}_T(x)$: queda un $G_T$ con

$$
T\vdash G_T\leftrightarrow\neg\mathrm{Prov}_T(\overline{\ulcorner G_T\urcorner}),
$$

un enunciado que dice «yo no soy demostrable en $T$». Si $T$ demostrara $G_T$, habría una derivación con algún número $d$; como $\mathrm{Der}_T$ representa fielmente la relación, $T\vdash\mathrm{Der}_T(\overline d,\overline{\ulcorner G_T\urcorner})$, de ahí $T\vdash\mathrm{Prov}_T(\overline{\ulcorner G_T\urcorner})$, y por la equivalencia, $T\vdash\neg G_T$: $T$ sería inconsistente. Así que $T\not\vdash G_T$. Que tampoco demuestre $\neg G_T$ necesitaba en 1931 una hipótesis algo más fuerte que la consistencia, la $\omega$-consistencia; John Barkley Rosser la eliminó en 1936 con un enunciado un poco más astuto: «si hay una demostración de mí, hay una más corta de mi negación».

*Diagrama: **La construcción del enunciado de Gödel.** Tres cajas en fila. (1) Aritmetización: una fórmula, $0=0$, se convierte en el número $2^1\cdot3^5\cdot5^1=2430$, y una derivación en otro número. (2) $\mathrm{Prov}_T(x)$: una fórmula de la aritmética que dice «$x$ es el número de algo demostrable». (3) Lema diagonal: una flecha que sale de $G$ y vuelve a $G$, con el rótulo «$G\leftrightarrow\neg\mathrm{Prov}_T(\ulcorner G\urcorner)$». Debajo, las dos ramas: si $T\vdash G$, $T$ es inconsistente; si $T$ es consistente, $G$ no se demuestra, y entonces lo que dice $G$ es verdad.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html#06-diagrama-5))

Lo que dice $G_T$ es verdad en $\mathbb N$: efectivamente no es demostrable. Así que hay enunciados **verdaderos en $\mathbb N$ y no demostrables en $T$**. Agregar $G_T$ como axioma no arregla nada: la teoría nueva cumple las mismas hipótesis y tiene su propio enunciado de Gödel. Y ¿cómo encaja con la completitud? Si $T\not\vdash G_T$, por completitud hay un modelo de $T$ donde $G_T$ es falso. Ese modelo no puede ser $\mathbb N$: es uno no estándar, en el que hay un elemento que «es» el número de una derivación de $G_T$, aunque no corresponde a ninguna derivación real, porque es un número infinito.

**Teorema 6.11** (segundo teorema de incompletitud). Si $T$ cumple las hipótesis del primer teorema, y $\mathrm{Con}_T$ es el enunciado aritmético «$\neg\mathrm{Prov}_T(\overline{\ulcorner 0=1\urcorner})$», entonces $T\not\vdash\mathrm{Con}_T$: una teoría así no demuestra su propia consistencia.

La idea es que el argumento anterior, «si $T$ es consistente, $G_T$ no es demostrable», se puede formalizar dentro de $T$, y da $T\vdash\mathrm{Con}_T\to G_T$. Si $T$ demostrara $\mathrm{Con}_T$, demostraría $G_T$. El programa de Hilbert, que buscaba demostrar la consistencia de la matemática con métodos finitarios, quedó herido de muerte. Gerhard Gentzen demostró en 1936 la consistencia de la aritmética de Peano, pero con un principio que la propia aritmética no demuestra: la inducción transfinita hasta el ordinal $\varepsilon_0$.

Durante décadas, el enunciado de Gödel pareció una curiosidad artificial. Hoy se conocen enunciados naturales que la aritmética de Peano no decide: el teorema de Goodstein, sobre unas sucesiones que crecen muchísimo antes de bajar a cero, demostrado en 1944 con ordinales y probado independiente de PA por Laurence Kirby y Jeff Paris en 1982; y una variante del teorema de Ramsey, de Paris y Leo Harrington, de 1977. La relación de la incompletitud con la indecidibilidad del problema de la parada se desarrolla en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html): si la verdad aritmética se pudiera enumerar con un algoritmo, se podría decidir si una máquina se detiene.

### Práctica (en la terminal): Fórmulas que son números y un programa que se nombra a sí mismo

Vas a programar la numeración de Gödel con potencias de primos, codificar y decodificar fórmulas de la aritmética, y correr un programa que imprime su propio código: la autorreferencia del lema diagonal, sin trampa. Entra a la carpeta `logica` del curso y activa el entorno, como en el capítulo 1 (`cd` y `activate`).

1. Guarda este programa como `godel.py`:

```
"""Numeración de Gödel: cada fórmula es un número, y un programa puede hablar de sí mismo.

Sin bibliotecas. Uso: python godel.py
"""
SIMBOLOS = "0S+*=()~&|>Ax yz"          # ~ no, & y, | o, > implica, A para todo; x, y, z variables
CODIGO = {c: i + 1 for i, c in enumerate(SIMBOLOS)}

def primos():
    n = 2
    while True:
        if all(n % p for p in range(2, int(n ** 0.5) + 1)):
            yield n
        n += 1

def numero(formula):
    """⌜φ⌝ = 2^c1 · 3^c2 · 5^c3 · ...: el k-ésimo primo elevado al código del k-ésimo símbolo."""
    g = 1
    for p, c in zip(primos(), formula):
        g *= p ** CODIGO[c]
    return g

def formula(g):
    """Decodifica: la factorización en primos es única, así que el número guarda la fórmula entera."""
    letras = []
    for p in primos():
        if g == 1:
            return "".join(letras)
        e = 0
        while g % p == 0:
            g //= p
            e += 1
        letras.append(SIMBOLOS[e - 1])

for f in ["0=0", "S0=S0", "Ax(x+0=x)"]:
    g = numero(f)
    print(f"{f:10} -> {len(str(g)):3} cifras, empieza con {str(g)[:20]}... -> {formula(g)}")

# Autorreferencia sin trampa: un programa que imprime su propio código (el lema diagonal en miniatura)
s = 's = %r\nprint(s %% s)'
print("--- programa autorreferente ---")
print(s % s)
```

2. Córrelo:

```
# Windows
python godel.py

# macOS y Linux
python3 godel.py
```

3. Copia las dos líneas que aparecen después de «programa autorreferente» en un archivo `yo.py` y córrelo con `python yo.py`. Después agrega a `SIMBOLOS` el símbolo `E` (existe) y codifica `Ex(x=S0)`.

**Qué observar:** `0=0` tiene el número $2^1\cdot3^5\cdot5^1=2430$, y `Ax(x+0=x)`, de nueve símbolos, ya tiene 62 cifras: los números de Gödel crecen muy rápido, pero nadie necesita escribirlos, solo saber que existen y que se calculan. Cada número vuelve a su fórmula, porque la factorización en primos es única. `yo.py` imprime exactamente su propio código: no lee su archivo, lo reconstruye a partir de una plantilla que se aplica a sí misma, `s % s`. El lema diagonal hace lo mismo con fórmulas, y $\mathrm{Prov}_T$ es la plantilla.

> **Un caso real.** **Una auditoría de un protocolo que se detuvo en «no sé».** Un equipo que verifica un protocolo de consenso para una base de datos distribuida escribe sus invariantes en primer orden con cuantificadores sobre nodos y mensajes, y los entrega a un solucionador SMT. Para la mayoría de las propiedades responde en segundos: demostrada, o un contraejemplo con tres nodos. Para una, se queda en «desconocido» después de horas. No es una falla de la herramienta: con cuantificadores alternados, la validez es indecidible, y el solucionador no tiene garantía de terminar. La salida habitual, la que siguen herramientas como Ivy, es reescribir la especificación dentro de un fragmento decidible, por ejemplo sin alternancias $\forall\exists$ que generen términos sin fin, o aportar a mano el invariante inductivo. Saber dónde está la frontera entre lo decidible y lo semidecidible ahorra días de espera.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Usa la corrección para demostrar que $\exists x\,P(x)\wedge\exists x\,Q(x)\not\vdash\exists x\,(P(x)\wedge Q(x))$.

**Pista.** Basta un contramodelo; el capítulo 5 tiene uno.

**Solución.** Si hubiera una derivación, por corrección la conclusión sería verdadera en todo modelo de la premisa. En el dominio $\{0,1\}$ con $P=\{1\}$ y $Q=\{0\}$ la premisa es verdadera y la conclusión falsa. Luego no hay derivación.

**Ejercicio 6.2** ★★☆. Usa la compacidad para mostrar que no hay un conjunto de enunciados, en la signatura de los grafos (un predicado binario $E$ simétrico e irreflexivo), cuyos modelos sean exactamente los grafos conexos.

**Pista.** Agrega dos constantes $a$ y $b$ y los enunciados «no hay camino de largo $n$ entre $a$ y $b$», uno por cada $n$.

**Solución.** Supongamos que $\Phi$ define la conexidad. Sea $\Gamma=\Phi\cup\{\neg\pi_n(a,b):n\ge1\}$, donde $\pi_n(a,b)$ dice «hay un camino de largo $n$ de $a$ a $b$» (con $n-1$ existenciales intermedios). Un subconjunto finito, con $n\le N$, tiene como modelo un camino de largo $N+1$ con $a$ y $b$ en los extremos: es conexo y no hay camino de largo $\le N$ entre ellos. Por compacidad, $\Gamma$ tiene un modelo; es conexo (satisface $\Phi$), pero entre $a$ y $b$ no hay camino de ningún largo: contradicción.

**Ejercicio 6.3** ★★☆. Explica por qué la demostración de completitud no da un algoritmo para decidir la validez, aunque cada paso parece mecánico.

**Pista.** Mira el lema de Lindenbaum: ¿qué hay que saber en cada paso?

**Solución.** En cada paso, Lindenbaum pregunta si $\Delta_n\cup\{\psi_n\}$ es consistente, es decir, si no se deriva $\bot$. Eso es decidir la no derivabilidad, que es tan indecidible como la validez. La construcción es matemáticamente correcta (cada pregunta tiene respuesta), pero no es un algoritmo.

**Ejercicio 6.4** ★★★. Demuestra que si $T$ tiene un modelo infinito, hay un modelo de $T$ con un elemento que no es el valor de ningún término cerrado de la signatura.

**Pista.** Agrega una constante $c$ y los enunciados $c\neq t$ para cada término cerrado $t$.

**Solución.** Sea $\Gamma=T\cup\{c\neq t: t\ \text{término cerrado de}\ \sigma\}$. Un subconjunto finito menciona finitos términos $t_1,\dots,t_k$; en el modelo infinito de $T$, sus valores son a lo más $k$ elementos, y se interpreta $c$ como otro elemento. Por compacidad, $\Gamma$ tiene un modelo, y en él $c$ es distinto del valor de cada término cerrado de $\sigma$.

**Ejercicio 6.5** ★★★. Sea $T$ la aritmética de Peano, supuesta consistente. Explica por qué $T\cup\{\neg G_T\}$ es consistente y por qué sus modelos no pueden ser $\mathbb N$.

**Pista.** Si $T\cup\{\neg G_T\}$ fuera inconsistente, ¿qué demostraría $T$?

**Solución.** Si $T\cup\{\neg G_T\}\vdash\bot$, por reducción al absurdo $T\vdash G_T$, lo que contradice el primer teorema. Así que es consistente y, por completitud, tiene un modelo $\mathcal M$. En $\mathcal M$ vale $\neg G_T$, que equivale a $\mathrm{Prov}_T(\overline{\ulcorner G_T\urcorner})$: hay un elemento que satisface $\mathrm{Der}_T(d,\overline{\ulcorner G_T\urcorner})$. Si $\mathcal M$ fuera $\mathbb N$, ese $d$ sería el número de una derivación real de $G_T$, imposible. Luego $\mathcal M$ es no estándar y $d$ es un número infinito.

## Con la IA

### Prompt para la IA: Las dos completitudes

```
Explícame con un ejemplo concreto la diferencia entre el teorema de completitud de 1929 y el de incompletitud de 1931. Usa la teoría de grupos para el primero y la aritmética de Peano para el segundo, y termina con una pregunta para comprobar que entendí la diferencia; no me des la respuesta hasta que conteste.
```

### Prompt para la IA: Revisar una aplicación de la compacidad

```
Te paso un argumento por compacidad para mostrar que una propiedad no es expresable en primer orden. Revisa que cada subconjunto finito tenga modelo de verdad, que el modelo final contradiga la propiedad y que no haya confundido «finitamente satisfacible» con «satisfacible».
```

## La idea clave

En primer orden, lo demostrable y lo válido coinciden: la corrección dice que las reglas no demuestran nada falso, y la completitud de Gödel, con el modelo de términos de Henkin, que no les falta nada. De ahí salen la compacidad y Löwenheim-Skolem, que muestran lo que el primer orden no puede fijar: la finitud, los naturales salvo isomorfismo, el tamaño de los modelos. Pero completo no quiere decir decidible: todo lo válido se demuestra, pero no hay un algoritmo que siempre responda (Church y Turing), y ninguna teoría razonable de la aritmética demuestra todas sus verdades (Gödel, 1931).

## Pruébate

### Pruébate

- **¿Qué dice la corrección y para qué sirve un contramodelo con ella?**
  Respuesta: Que todo lo demostrable es válido; por eso un contramodelo prueba que algo no se puede demostrar.
- **¿Para qué agrega Henkin constantes nuevas?**
  Respuesta: Para que cada enunciado existencial tenga un testigo con nombre; así el modelo hecho de términos cerrados satisface los existenciales.
- **¿Por qué la compacidad es consecuencia de la completitud?**
  Respuesta: Porque una derivación de $\bot$ usa solo finitas premisas: si $\Gamma$ no tiene modelo, algún subconjunto finito ya es inconsistente, y por corrección no tiene modelo.
- **¿Qué es un modelo no estándar de la aritmética?**
  Respuesta: Un modelo de todos los enunciados verdaderos en $\mathbb N$ que tiene elementos mayores que todo natural; existe por compacidad.
- **¿Qué diferencia hay entre semidecidible y decidible para la validez?**
  Respuesta: Semidecidible: hay un algoritmo que dice «válida» cuando lo es, pero puede no terminar cuando no lo es. Decidible: siempre termina con la respuesta correcta.
- **¿Qué dice el enunciado de Gödel $G_T$ y por qué es verdadero?**
  Respuesta: Dice «no soy demostrable en $T$»; si $T$ es consistente, efectivamente no lo es, así que lo que dice es cierto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Lindström y por qué se lo considera una caracterización de la lógica de primer orden?
   Pista: busca «Lindström theorem 1969 compactness Löwenheim-Skolem».
2. ¿Qué es la $\omega$-consistencia y qué truco usó Rosser para no necesitarla?
   Pista: busca «Rosser trick omega-consistency».
3. ¿Qué son las sucesiones de Goodstein y por qué su terminación necesita ordinales?
   Pista: busca «Goodstein sequence hereditary base notation epsilon zero».
4. ¿Qué es la hipótesis del continuo y qué tiene que ver con la independencia que demostraron Gödel (1938) y Cohen (1963)?
   Pista: busca «continuum hypothesis independence forcing Cohen».
5. ¿Qué es la aritmética de Presburger, quién la decidió en 1929 y cuánto cuesta decidirla?
   Pista: busca «Presburger arithmetic decision procedure doubly exponential Fischer Rabin».

## Para saber más

### Para saber más

- [Gödel's Incompleteness Theorems](https://plato.stanford.edu/entries/goedel-incompleteness/) · la entrada de la Enciclopedia de Filosofía de Stanford, con las ideas de la demostración y sus malentendidos, en inglés
- [Kurt Gödel](https://plato.stanford.edu/entries/goedel/) · la vida y la obra de Gödel, incluida la completitud de 1929, en inglés
- [Sets, Logic, Computation](https://builds.openlogicproject.org/) · libro abierto del Open Logic Project con la demostración de Henkin, compacidad y Löwenheim-Skolem completas, en inglés
- [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html) · el curso de esta biblioteca donde se demuestran la indecidibilidad de la parada y la de la validez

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

---

# Verificación de modelos

*El capítulo 11 dio el idioma para decir cómo debe comportarse un sistema: nunca dos verdes, toda solicitud se atiende. Este capítulo da las máquinas que lo comprueban solas. Un verificador de modelos recorre todos los estados de un sistema, el semáforo del cruce de Centro o un algoritmo de exclusión mutua, y responde con un sí o con la ejecución exacta que rompe la propiedad. El enemigo es el número de estados, y la mitad del capítulo trata de las ideas que lo domaron: diagramas de decisión binaria y verificación acotada con SAT.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El sistema como estructura de Kripke

Una demostración a mano, como las de la lógica de Hoare del capítulo 10, necesita que alguien encuentre el invariante. La **verificación de modelos** (*model checking*) toma otro camino: si el sistema tiene un número finito de estados, se pueden recorrer todos. La idea la propusieron, de forma independiente, Edmund Clarke y Allen Emerson en Estados Unidos (1981) y Jean-Pierre Queille y Joseph Sifakis en Francia (1982). Los tres primeros recibieron por ella el premio Turing de 2007.

> **Imagínalo así.** Para saber si un laberinto tiene salida, se puede razonar sobre su forma o se puede recorrer cada pasillo marcando los que ya se visitaron. Lo segundo es tedioso para una persona, pero una computadora lo hace sin aburrirse, y si encuentra la salida (o la trampa) puede decir exactamente por dónde se llega. Un verificador de modelos es ese recorrido exhaustivo, con la fórmula del capítulo 11 como lista de lo que hay que buscar.

**Definición 12.1** (estructura de Kripke de un sistema). Una **estructura de Kripke** (*Kripke structure*) es $K = (S, S_0, R, L)$, con $S$ un conjunto finito de estados, $S_0 \subseteq S$ los estados iniciales, $R \subseteq S \times S$ una relación de transición **total** (todo estado tiene al menos un sucesor) y $L : S \to \mathcal{P}(\mathrm{Prop})$ la función que dice qué variables valen en cada estado. Un **camino** es una sucesión infinita $s_0 s_1 \cdots$ con $s_i R s_{i+1}$. El problema de verificación de modelos es decidir si $K, s \models \varphi$ para todo $s \in S_0$.

Es el modelo de Kripke del capítulo 11 con los mundos convertidos en estados del sistema. Un estado es una foto de todas las variables; una transición, un paso atómico. El semáforo del cruce de Centro de la práctica del capítulo 11 tiene dos variables, `ns` y `eo`, cada una en rojo, verde o amarillo. De las nueve combinaciones, desde el estado inicial (rojo, rojo) se alcanzan cinco: los dos en rojo, una dirección en verde o en amarillo con la otra en rojo. Una dirección solo pasa a verde si las dos están en rojo.

*Diagrama: **El semáforo del cruce de Centro como estructura de Kripke.** Cada caja es un estado (la luz norte-sur y la este-oeste); la flecha corta marcada «inicio» señala el estado inicial. Desde (rojo, rojo) el controlador puede abrir cualquiera de las dos direcciones; cada una recorre verde, amarillo y rojo y vuelve al centro. Los cinco estados alcanzables cumplen $\lnot(ns_v \land eo_v)$. A la derecha, en gris, el estado (verde, verde), que sí se alcanza si se quita la condición «la otra está en rojo» de una de las transiciones: la flecha punteada.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-1))

Un programa concurrente se modela igual. El **algoritmo de Peterson** (1981) garantiza que dos procesos no entren a la vez a su **sección crítica** (*critical section*) usando tres variables compartidas: una bandera por proceso, que dice «quiero entrar», y un turno, que dice quién cede. El proceso $i$ (con $j$ el otro) hace:

```
bandera[i] := verdadero
turno := j
esperar hasta que (no bandera[j]) o (turno = i)
-- sección crítica --
bandera[i] := falso
```

Cada proceso tiene cinco posiciones en su código (afuera, levantando la bandera, cediendo el turno, esperando y adentro), y el estado global es el par de posiciones más las tres variables. Hay $5 \cdot 5 \cdot 2 \cdot 2 \cdot 2 = 200$ combinaciones, de las que se alcanzan 34. La propiedad de seguridad es $\mathbf{AG}\,\lnot(cs_0 \land cs_1)$: nunca los dos adentro.

> **Laboratorio interactivo: Exclusión mutua: verifica el algoritmo de Peterson y versiones con errores, y mira el contraejemplo animado**
>
> Elige una versión del algoritmo. El laboratorio explora todos los estados alcanzables a lo ancho, como un verificador de modelos, y dice cuántos son, si alguno viola la exclusión mutua y si alguno queda bloqueado. Si hay un error, la traza más corta aparece paso a paso: avanza con «Paso» y mira qué proceso se mueve y cómo cambian las variables. Prueba invertir el orden de las dos primeras líneas: ¿por qué importa?
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-lab-1

## El algoritmo de etiquetado para CTL

Para CTL, el algoritmo de Clarke, Emerson y Sistla (1986) calcula, para cada subfórmula, el conjunto de estados donde vale, desde las más chicas hacia afuera. Por la definición del capítulo 11 bastan tres operadores temporales, $\mathbf{EX}$, $\mathbf{EU}$ y $\mathbf{EG}$, porque los demás se escriben con ellos. Sea $\mathrm{Sat}(\varphi) = \{s \in S : K, s \models \varphi\}$ y sea $\mathrm{Pre}(T) = \{s : \text{existe } t \in T \text{ con } sRt\}$ el conjunto de predecesores.

$$
\mathrm{Sat}(\mathbf{EX}\varphi) = \mathrm{Pre}(\mathrm{Sat}(\varphi)).\tag{12.1}
$$

$$
\mathrm{Sat}(\mathbf{E}[\varphi\,\mathbf{U}\,\psi]) = \text{el menor } Z \text{ con } Z = \mathrm{Sat}(\psi) \cup (\mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z)).\tag{12.2}
$$

$$
\mathrm{Sat}(\mathbf{EG}\varphi) = \text{el mayor } Z \text{ con } Z = \mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z).\tag{12.3}
$$

Los dos últimos son **puntos fijos** (*fixpoints*). El menor se calcula desde abajo: se empieza con los estados donde vale $\psi$ y se agregan, una y otra vez, los estados con $\varphi$ que tienen un sucesor ya marcado. El mayor se calcula desde arriba: se empieza con todos los estados con $\varphi$ y se quitan los que no tienen sucesor dentro del conjunto, hasta que nada cambia.

**Teorema 12.2** (corrección del etiquetado). Las ecuaciones [(12.2)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:eu) y [(12.3)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:eg) son correctas, y el algoritmo de etiquetado decide $K, s \models \varphi$ en tiempo $O(|\varphi| \cdot (|S| + |R|))$.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#teo-etiquetado).** *EU.* Sea $Z_0 = \emptyset$ y $Z_{k+1} = \mathrm{Sat}(\psi) \cup (\mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z_k))$. Por inducción en $k$, $Z_k$ es el conjunto de estados desde los que algún camino cumple $\varphi\,\mathbf{U}\,\psi$ con $\psi$ alcanzada en menos de $k$ pasos: en $Z_1$ están los que cumplen $\psi$ ya; un estado entra en $Z_{k+1}$ si cumple $\psi$ o si cumple $\varphi$ y tiene un sucesor desde el que se llega en menos de $k$ pasos. La sucesión crece y está acotada por $S$, que es finito, así que se estabiliza en a lo sumo $|S|$ pasos; el límite es la unión de todos los $Z_k$, que es exactamente $\mathrm{Sat}(\mathbf{E}[\varphi\,\mathbf{U}\,\psi])$, y es el menor punto fijo porque cualquier punto fijo contiene a cada $Z_k$ (otra vez por inducción).

*EG.* Si $s \models \mathbf{EG}\varphi$, hay un camino $s = s_0 s_1 \cdots$ con $\varphi$ en todos sus estados; el conjunto $Z$ de los estados de ese camino cumple $Z \subseteq \mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z)$, y por eso está contenido en el mayor punto fijo. Recíprocamente, si $Z = \mathrm{Sat}(\varphi) \cap \mathrm{Pre}(Z)$ y $s \in Z$, entonces $s$ cumple $\varphi$ y tiene un sucesor $s_1 \in Z$, que cumple $\varphi$ y tiene un sucesor $s_2 \in Z$, y así para siempre: el camino $s s_1 s_2 \cdots$ atestigua $\mathbf{EG}\varphi$.

*Costo.* $\mathbf{EU}$ se calcula con una búsqueda hacia atrás desde $\mathrm{Sat}(\psi)$ que visita cada estado y cada arista una vez. $\mathbf{EG}$ se calcula restringiendo el grafo a $\mathrm{Sat}(\varphi)$, hallando sus componentes fuertemente conexas no triviales con el algoritmo de Tarjan y buscando hacia atrás desde ellas: lineal también. Cada una de las $|\varphi|$ subfórmulas cuesta $O(|S| + |R|)$.

∎

El algoritmo no solo dice «no»: con las marcas, un camino desde el estado inicial a un estado que rompe la propiedad se reconstruye siguiendo predecesores. Ese **contraejemplo** (*counterexample*) es lo que hace útil al método en la práctica: quien diseña no recibe un veredicto, recibe la ejecución que lo explica.

*Diagrama: **Etiquetado de E[φ U ψ] y de EG φ.** Arriba, el menor punto fijo: se marcan primero los estados con $\psi$ ①, luego, ronda por ronda, los estados con $\varphi$ que tienen un sucesor marcado ②③, hasta que nada cambia ④. Abajo, el mayor punto fijo: se parte de todos los estados con $\varphi$ ① y se quitan los que no tienen sucesor dentro ②③; lo que queda son los ciclos con $\varphi$ y lo que llega a ellos ④.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-2))

## LTL con autómatas de Büchi

Para LTL el recorrido es otro, porque una fórmula habla de caminos enteros. Moshe Vardi y Pierre Wolper (1986) lo resolvieron con autómatas. Un autómata finito acepta palabras finitas; para palabras infinitas, como las trazas, se usa el **autómata de Büchi** (*Büchi automaton*), propuesto por Julius Richard Büchi en 1962: es un autómata no determinista que acepta una palabra infinita si alguna de sus corridas pasa **infinitas veces** por un estado de aceptación. Los autómatas finitos y su teoría están en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

**Teorema 12.3** (Vardi y Wolper, 1986). Para toda fórmula LTL $\varphi$ existe un autómata de Büchi $A_\varphi$ con a lo sumo $2^{O(|\varphi|)}$ estados que acepta exactamente las trazas que cumplen $\varphi$. En consecuencia, $K \models \varphi$ si y solo si el producto $K \times A_{\lnot\varphi}$ no acepta ninguna palabra.

La segunda parte es la que se usa y se demuestra en una línea: $K \models \varphi$ quiere decir que toda traza de $K$ cumple $\varphi$, es decir, que ninguna traza de $K$ cumple $\lnot\varphi$, es decir, que el lenguaje de $K$ y el de $A_{\lnot\varphi}$ no se intersecan. El producto de dos autómatas reconoce la intersección, como en el caso finito.

Que el producto no acepte nada se decide buscando un **lazo de aceptación**: un estado de aceptación alcanzable desde el inicio y que esté en un ciclo. Esa forma de lazo es la del capítulo 11: un prefijo y un ciclo que se repite, y por eso los contraejemplos de vivacidad siempre son lazos. La búsqueda se hace con la **búsqueda en profundidad anidada** (*nested depth-first search*, Courcoubetis, Vardi, Wolper y Yannakakis, 1992): una primera búsqueda recorre el producto y, cada vez que termina con un estado de aceptación, lanza una segunda búsqueda que intenta volver a él. Todo en tiempo lineal en el tamaño del producto.

*Diagrama: **Verificar LTL con autómatas.** La propiedad $\varphi$ se niega ① y se traduce a un autómata de Büchi $A_{\lnot\varphi}$ ②, que acepta las trazas malas. El producto con el sistema $K$ ③ tiene como estados pares (estado del sistema, estado del autómata). La búsqueda en profundidad anidada ④ busca un lazo que pase por un estado de aceptación: si no hay, $K \models \varphi$; si hay, ese lazo es el contraejemplo, un prefijo seguido de un ciclo.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-3))

El costo es lineal en $|K|$ y exponencial en $|\varphi|$. Como las fórmulas que se escriben en la práctica son cortas y los sistemas son enormes, lo que importa es lo primero. Y $|K|$ es justamente el problema.

## La explosión de estados

Un sistema con $n$ componentes, cada uno con $k$ estados locales, puede tener hasta $k^n$ estados globales. Diez procesos de diez estados son $10^{10}$; un registro de 64 bits tiene $2^{64} \approx 1{,}8 \cdot 10^{19}$ valores. Este crecimiento, la **explosión de estados** (*state explosion*), no es un detalle de implementación: el problema de alcanzabilidad en sistemas descritos de forma compacta (por ejemplo, con variables booleanas y una relación de transición dada como fórmula) es PSPACE-completo.

*Diagrama: **Cuántos estados.** Barras en escala logarítmica: el semáforo del cruce de Centro (5 estados), Peterson con dos procesos (34), diez procesos de diez estados ($10^{10}$), un registro de 64 bits ($1{,}8 \cdot 10^{19}$) y el rango que la verificación simbólica alcanzó desde 1990, más de $10^{20}$ estados. La línea vertical marca lo que cabe en la memoria de una computadora si cada estado ocupa unos bytes: alrededor de $10^{10}$.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-4))

La respuesta ha sido un repertorio de técnicas que se combinan. La **reducción de orden parcial** (*partial order reduction*) explora una sola de las intercalaciones de acciones independientes, porque llegan al mismo estado. La **simetría** trata como uno solo a los estados que solo difieren en el nombre de procesos idénticos. La **abstracción** reemplaza el sistema por uno más chico que lo sobreaproxima, y la refina cuando aparece un contraejemplo falso (*CEGAR*, Clarke y otros, 2000). Pero los dos saltos más grandes vinieron de cambiar la representación: dejar de guardar los estados uno por uno.

## Diagramas de decisión binaria (BDD) y verificación simbólica

Un conjunto de estados descritos con $n$ variables booleanas es una función booleana $f : \{0, 1\}^n \to \{0, 1\}$, la que vale 1 en los estados del conjunto. En 1986 Randal Bryant propuso representar esas funciones con **diagramas de decisión binaria ordenados y reducidos** (*reduced ordered binary decision diagrams*, ROBDD, o simplemente BDD).

La base es la **expansión de Shannon**: para cualquier variable $x$,

$$
f = (\lnot x \land f|_{x=0}) \lor (x \land f|_{x=1}).\tag{12.4}
$$

Aplicada a todas las variables en un orden fijo, da un árbol de decisión con $2^n$ hojas. El BDD es ese árbol comprimido con dos reglas: se **comparten** los subárboles iguales y se **eliminan** los nodos cuyas dos ramas llevan al mismo lugar.

**Definición 12.4** (BDD reducido y ordenado). Fijado un orden $x_1 < x_2 < \cdots < x_n$, un BDD es un grafo dirigido acíclico con dos terminales, 0 y 1, y nodos internos etiquetados con una variable, cada uno con una arista «bajo» (la variable vale 0) y una «alto» (vale 1), de modo que las variables aparecen en orden creciente en todo camino. Es **reducido** si ningún nodo tiene sus dos aristas hacia el mismo hijo y no hay dos nodos distintos con la misma variable y los mismos hijos.

**Teorema 12.5** (Bryant, 1986: canonicidad). Para cada orden de variables, toda función booleana tiene exactamente un BDD reducido y ordenado.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#teo-canonico).** Por inducción en el número de variables de las que $f$ depende de verdad. Si no depende de ninguna, es constante y su BDD es el terminal 0 o el 1. Si no, sea $x_i$ la primera variable del orden de la que depende. La raíz de cualquier BDD reducido de $f$ tiene que estar etiquetada con $x_i$: si fuera una variable anterior, la función no dependería de ella y sus dos hijos representarían la misma función, que por hipótesis inductiva tiene un solo BDD, así que los hijos serían el mismo nodo, lo que la reducción prohíbe; si fuera una posterior, $f$ no dependería de $x_i$. Los hijos de la raíz representan $f|_{x_i=0}$ y $f|_{x_i=1}$, que dependen de menos variables y, por hipótesis inductiva, tienen un único BDD reducido cada una. Como la reducción comparte los nodos iguales, esos dos BDD son subgrafos determinados, y la raíz es única. La existencia sale de aplicar las dos reglas al árbol de decisión hasta que no se puedan aplicar.

∎

La canonicidad tiene una consecuencia práctica enorme: dos funciones son iguales si y solo si sus BDD son el mismo grafo, y con la tabla de nodos compartida de las implementaciones eso se comprueba comparando dos punteros. Las operaciones booleanas ($\land$, $\lor$, $\lnot$ y la cuantificación $\exists x$) se calculan recursivamente con la expansión de Shannon en tiempo proporcional al producto de los tamaños.

El tamaño depende mucho del orden. Con $f = x_1 y_1 \lor x_2 y_2 \lor x_3 y_3$, el orden intercalado $x_1 < y_1 < x_2 < y_2 < x_3 < y_3$ da un BDD de 6 nodos internos, y el orden separado $x_1 < x_2 < x_3 < y_1 < y_2 < y_3$ da 14. Con $n$ pares, el primero crece como $2n$ y el segundo como $2^{n+1} - 2$: el diagrama separado tiene que recordar cuáles $x$ valieron 1 antes de ver cualquier $y$. Encontrar el mejor orden es NP-difícil, y hay funciones, como la multiplicación de enteros, cuyos BDD son exponenciales con cualquier orden (Bryant, 1991).

*Diagrama: **Del árbol de decisión al BDD.** A la izquierda, el árbol completo de $f = (a \land b) \lor c$ con el orden $a < b < c$: siete nodos de decisión y ocho hojas. En el centro, después de compartir las hojas y los subárboles iguales. A la derecha, el BDD reducido: tres nodos internos y dos terminales. Las aristas punteadas son «la variable vale 0» y las llenas, «vale 1».* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-5))

> **Laboratorio interactivo: El BDD que se reduce: cambia el orden de las variables y mira crecer o encogerse el diagrama**
>
> Elige una función y un orden de variables; el laboratorio construye el BDD reducido y lo dibuja. Mueve las variables con los botones para cambiar el orden y mira el número de nodos. Con «Pares», compara el orden intercalado con el separado. Con «Mirador», el acertijo base: ¿cuántos caminos llevan al 1?
>
> Se usa en la página: https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-lab-2

Con BDD se hace **verificación simbólica** (*symbolic model checking*): los conjuntos de estados y la relación de transición, $T(\vec{s}, \vec{s}{}')$, son BDD, y el predecesor de un conjunto $Z$ se calcula como una fórmula,

$$
\mathrm{Pre}(Z) = \exists \vec{s}{}'.\; T(\vec{s}, \vec{s}{}') \land Z(\vec{s}{}'),\tag{12.5}
$$

sin enumerar ningún estado. Los puntos fijos de [(12.2)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:eu) y [(12.3)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:eg) se iteran con BDD hasta que dos iteraciones dan el mismo grafo, lo que la canonicidad hace instantáneo. Kenneth McMillan construyó así el verificador SMV en su tesis (1992), y el artículo de Burch, Clarke, McMillan, Dill y Hwang de 1990 se tituló, con razón, «Symbolic Model Checking: $10^{20}$ States and Beyond».

## Verificación acotada con SAT

Los BDD a veces explotan. A fines de los noventa, con los solucionadores CDCL del capítulo 9 cada vez más rápidos, Armin Biere, Alessandro Cimatti, Edmund Clarke y Yunshan Zhu (1999) propusieron otra salida: no buscar en todos los estados, sino preguntar si hay un contraejemplo de **a lo sumo $k$ pasos**, y hacerle esa pregunta a un solucionador SAT. Es la **verificación acotada** (*bounded model checking*, BMC).

Para una propiedad de seguridad $\mathbf{G}P$, con estado inicial $I$ y transición $T$, la fórmula es

$$
\mathrm{BMC}_k \;=\; I(s_0) \;\land\; \bigwedge_{i=0}^{k-1} T(s_i, s_{i+1}) \;\land\; \bigvee_{i=0}^{k} \lnot P(s_i).\tag{12.6}
$$

Cada $s_i$ es una copia de las variables de estado. Si $\mathrm{BMC}_k$ es satisfacible, el modelo es una ejecución concreta de $k$ pasos que rompe la propiedad; si es insatisfacible, no hay contraejemplos de ese largo, y se prueba con $k + 1$.

**Proposición 12.6** (corrección y completitud acotada). $\mathrm{BMC}_k$ es satisfacible si y solo si existe una ejecución desde un estado inicial que alcanza un estado sin $P$ en a lo sumo $k$ pasos. Si $d$ es el diámetro del grafo de estados (la mayor distancia de un estado inicial a un estado alcanzable), entonces $K \models \mathbf{G}P$ si y solo si $\mathrm{BMC}_d$ es insatisfacible.

**Demostración · [Proposición 12.6](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#prop-bmc).** Una asignación que satisface $\mathrm{BMC}_k$ da estados $s_0, \dots, s_k$ con $s_0$ inicial, cada par consecutivo unido por $T$ y algún $s_i$ sin $P$: es la ejecución buscada. Recíprocamente, una ejecución así, alargada hasta $k$ pasos con cualquier sucesor (la relación es total), satisface la fórmula. Para la segunda parte, todo estado alcanzable lo es por un camino de a lo sumo $d$ pasos, así que si hay un estado malo alcanzable, $\mathrm{BMC}_d$ lo encuentra.

∎

El diámetro suele ser enorme o desconocido, así que en la práctica BMC se usa para **encontrar errores**, y muy bien: los contraejemplos cortos son los más comunes y los más fáciles de entender. Para **demostrar** la propiedad se le agregan técnicas como la **inducción $k$** (*k-induction*) o IC3 (Aaron Bradley, 2011), que construye un invariante inductivo con muchas consultas SAT pequeñas. Hoy los verificadores de hardware combinan BDD, BMC e IC3 y lanzan los tres en paralelo.

*Diagrama: **El sistema desenrollado $k$ veces.** Cada columna es una copia de las variables de estado ($s_0, s_1, \dots, s_k$); las cajas entre columnas son copias de la relación de transición $T$. A la izquierda, la restricción inicial $I(s_0)$; abajo, la disyunción «$P$ falla en alguna columna». Toda la figura es una sola fórmula, y un modelo de ella se lee de izquierda a derecha como una ejecución.* ([ver el diagrama](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#12-diagrama-6))

### Práctica (en la terminal): Verificación acotada del semáforo con Z3

Vas a escribir la ecuación [(12.6)](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#eq:bmc) para el semáforo del cruce de Centro y a buscar, para $k = 0, 1, \dots, 10$, una ejecución que llegue a dos verdes, en la versión correcta y en una con un error. Usa la carpeta `logica` del capítulo 10 con el entorno activado.

1. Guarda este programa como `bmc.py`:

```
"""Verificacion acotada (BMC) del semaforo del cruce de Centro con Z3."""
from z3 import Int, Solver, And, Or, sat

ROJO, VERDE, AMARILLO = 0, 1, 2
NOMBRE = {ROJO: "rojo", VERDE: "verde", AMARILLO: "amarillo"}

def paso(ns, eo, ns2, eo2, con_error):
    """La relacion de transicion T(s, s'): una luz cambia y la otra se queda."""
    guarda_ns = (ns == ROJO) if con_error else And(ns == ROJO, eo == ROJO)
    return Or(
        And(guarda_ns, ns2 == VERDE, eo2 == eo),
        And(ns == VERDE, ns2 == AMARILLO, eo2 == eo),
        And(ns == AMARILLO, ns2 == ROJO, eo2 == eo),
        And(eo == ROJO, ns == ROJO, eo2 == VERDE, ns2 == ns),
        And(eo == VERDE, eo2 == AMARILLO, ns2 == ns),
        And(eo == AMARILLO, eo2 == ROJO, ns2 == ns),
    )

def bmc(k_max, con_error):
    for k in range(k_max + 1):
        ns = [Int(f"ns_{i}") for i in range(k + 1)]
        eo = [Int(f"eo_{i}") for i in range(k + 1)]
        s = Solver()
        s.add(ns[0] == ROJO, eo[0] == ROJO)                                   # I(s0)
        s.add([paso(ns[i], eo[i], ns[i + 1], eo[i + 1], con_error) for i in range(k)])  # T
        s.add(And(ns[k] == VERDE, eo[k] == VERDE))                            # el estado malo en el paso k
        if s.check() == sat:
            m = s.model()
            traza = [(NOMBRE[m[ns[i]].as_long()], NOMBRE[m[eo[i]].as_long()]) for i in range(k + 1)]
            return k, traza
    return None, None

for con_error in (False, True):
    k, traza = bmc(10, con_error)
    titulo = "con el error" if con_error else "correcto"
    if traza is None:
        print(f"Semaforo {titulo}: ningun contraejemplo de hasta 10 pasos")
    else:
        print(f"Semaforo {titulo}: dos verdes en el paso {k}")
        for i, (a, b) in enumerate(traza):
            print(f"  paso {i}: norte-sur {a:8} este-oeste {b}")
```

2. Córrelo:

```
# Windows
python bmc.py

# macOS y Linux
python3 bmc.py
```

**Qué observar:** la versión correcta no tiene contraejemplos de hasta 10 pasos; como el grafo tiene diámetro 2, eso ya la demuestra, por [Proposición 12.6](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html#prop-bmc). En la versión con el error (la norte-sur pasa a verde sin mirar la otra luz), Z3 encuentra en el paso 2 la ejecución rojo-rojo, rojo-verde, verde-verde: primero abre la este-oeste y después la norte-sur, sin esperar. Fíjate en que el programa busca el estado malo justo en el paso $k$; como $k$ crece de uno en uno, el primero que encuentra es el más corto.

## Herramientas: SPIN, NuSMV y TLA+; casos en procesadores y protocolos

**SPIN**, de Gerard Holzmann en los Bell Labs, verifica protocolos descritos en el lenguaje Promela contra propiedades LTL, con la búsqueda anidada y reducción de orden parcial; recibió el premio ACM al sistema de software en 2001. **NuSMV** y su sucesor **nuXmv**, de la Fundación Bruno Kessler en Italia, heredan el SMV de McMillan y combinan BDD, BMC e IC3 para CTL y LTL. **UPPAAL** agrega relojes para sistemas de tiempo real. Y **TLA+**, el lenguaje de especificación de Leslie Lamport, describe un sistema como un estado inicial y una relación de pasos en lógica temporal de acciones; su verificador TLC recorre los estados de forma explícita y Apalache los traduce a SMT.

**Procesadores.** En 1994 se descubrió que la división en coma flotante del Pentium de Intel daba resultados incorrectos en casos raros, por unas entradas que faltaban en una tabla. El reemplazo de los chips le costó a la empresa unos 475 millones de dólares, y desde entonces Intel, AMD, ARM y los demás fabricantes verifican formalmente unidades aritméticas, protocolos de coherencia de caché y controladores con verificadores de modelos y demostradores.

**Protocolos y servicios en la nube.** El protocolo de coherencia de caché, el control de un ascensor o el consenso entre réplicas tienen pocos estados por componente y muchas intercalaciones: el terreno ideal del método.

> **Un caso real.** En 2015, ingenieros de Amazon Web Services publicaron en *Communications of the ACM* cómo usaban TLA+ desde 2011. Equipos de servicios como S3 y DynamoDB escribieron especificaciones de sus algoritmos de replicación y recuperación, de unas cientos de líneas cada una, y las verificaron con TLC. En DynamoDB, el verificador encontró un error que requería una traza de 35 pasos, que ninguna prueba ni revisión de diseño había detectado. El artículo cuenta que los ingenieros, que al principio dudaban, terminaron usando las especificaciones también como documentación precisa del diseño y para hacer optimizaciones con confianza.

### Práctica (en el navegador): Un semáforo en TLA+ con Spectacle

Vas a especificar el semáforo del cruce de Centro en TLA+ y a comprobar en el navegador que nunca hay verde en las dos direcciones. Spectacle es un intérprete de TLA+ escrito en JavaScript que corre en la página, gratuito y sin registro.

1. Abre [Spectacle](https://will62794.github.io/spectacle/#!/home), ve a la pestaña **Spec**, borra el contenido y pega esta especificación:

```
---- MODULE Semaforo ----
VARIABLES ns, eo

Init == ns = "rojo" /\ eo = "rojo"

NsVerde    == ns = "rojo" /\ eo = "rojo" /\ ns' = "verde" /\ UNCHANGED eo
NsAmarillo == ns = "verde" /\ ns' = "amarillo" /\ UNCHANGED eo
NsRojo     == ns = "amarillo" /\ ns' = "rojo" /\ UNCHANGED eo
EoVerde    == eo = "rojo" /\ ns = "rojo" /\ eo' = "verde" /\ UNCHANGED ns
EoAmarillo == eo = "verde" /\ eo' = "amarillo" /\ UNCHANGED ns
EoRojo     == eo = "amarillo" /\ eo' = "rojo" /\ UNCHANGED ns

Next == NsVerde \/ NsAmarillo \/ NsRojo \/ EoVerde \/ EoAmarillo \/ EoRojo

NuncaDosVerdes == ~(ns = "verde" /\ eo = "verde")
====
```

2. En la pestaña **Actions** de la izquierda, haz clic en las acciones disponibles para recorrer a mano algunos estados.
3. En la pestaña **Check** de la derecha, escribe `NuncaDosVerdes` y pulsa **Check Invariant**.
4. Vuelve a **Spec**, borra `eo = "rojo" /\ ` de la línea de `NsVerde` y repite el paso 3. Pulsa **View Trace**.

**Qué observar:** con la especificación correcta, Spectacle responde que el invariante se cumple y que exploró 5 estados, los mismos de la figura del semáforo. Sin la condición, lo viola después de explorar 3 estados, y la traza tiene tres pasos: rojo-rojo, rojo-verde y verde-verde, la misma que encontró `bmc.py`. Si prefieres una instalación local, la extensión de TLA+ para VS Code (necesita Java) corre el verificador TLC sobre el mismo archivo.

> **En la práctica.** **Dónde entra la verificación de modelos en un proyecto.** Casi nunca se verifica el código completo: se verifica el diseño del algoritmo concurrente o distribuido, que es donde se esconden los errores que las pruebas no reproducen. Una especificación de TLA+ o de Promela de unos cientos de líneas, con dos o tres procesos y mensajes que se pierden o se duplican, encuentra la mayoría de esos errores en minutos. En hardware el flujo está industrializado: cada bloque se entrega con aserciones temporales (capítulo 11) y un verificador formal las demuestra o devuelve una traza de ondas que el ingeniero abre en el mismo visor que usa para la simulación.

## La idea clave

Un sistema finito es una estructura de Kripke, y comprobar una fórmula temporal es recorrerla. Para CTL, el algoritmo de etiquetado calcula puntos fijos en tiempo lineal; para LTL, la propiedad negada se vuelve un autómata de Büchi y se busca un lazo de aceptación en el producto. El obstáculo es la explosión de estados, y las dos grandes respuestas cambian la representación: los BDD guardan conjuntos enormes como grafos canónicos cuyo tamaño depende del orden de las variables, y la verificación acotada le pregunta a un SAT por contraejemplos de $k$ pasos. SPIN, NuSMV y TLA+ llevan estas ideas a procesadores, protocolos y servicios en la nube. Si la propiedad falla, el verificador no solo lo dice: entrega la ejecución que la rompe.

## Pruébate

### Pruébate

- **¿Por qué se pide que la relación de transición de una estructura de Kripke sea total?**
  Respuesta: Porque las fórmulas temporales se evalúan sobre caminos infinitos; un estado sin sucesor cortaría los caminos. Un sistema que se detiene se modela con un lazo en su estado final.
- **¿Qué diferencia el cálculo de E[φ U ψ] del de EG φ?**
  Respuesta: E[φ U ψ] es un menor punto fijo: se empieza con los estados con ψ y se agregan predecesores con φ. EG φ es un mayor punto fijo: se empieza con todos los estados con φ y se quitan los que no tienen un sucesor dentro del conjunto.
- **¿Por qué el contraejemplo de una propiedad LTL de vivacidad es un lazo?**
  Respuesta: Porque el producto con el autómata de Büchi acepta una traza mala solo si pasa infinitas veces por un estado de aceptación; en un grafo finito eso exige un ciclo alcanzable que contenga ese estado.
- **¿Cuántos nodos internos tiene el BDD de $x_1 y_1 \lor x_2 y_2 \lor x_3 y_3$ con el orden intercalado y con el separado?**
  Respuesta: 6 con el intercalado y 14 con el separado.
- **Si $\mathrm{BMC}_{20}$ es insatisfacible, ¿está demostrada la propiedad?**
  Respuesta: Solo si el diámetro del sistema es a lo sumo 20. Si no, puede haber un contraejemplo más largo; para demostrarla hace falta inducción k o IC3.
- **¿Por qué la canonicidad de los BDD acelera el cálculo de puntos fijos?**
  Respuesta: Porque dos conjuntos son iguales si y solo si sus BDD son el mismo grafo, y con nodos compartidos eso se compara en tiempo constante: detectar que la iteración se estabilizó es inmediato.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la reducción de orden parcial y qué condiciones garantizan que no se pierdan errores al explorar menos intercalaciones?
   Pista: busca «partial order reduction ample sets stubborn sets».
2. ¿Cómo funciona IC3 (también llamado PDR) y por qué no necesita desenrollar el sistema como BMC?
   Pista: busca «IC3 Bradley 2011 property directed reachability».
3. ¿Qué es la abstracción por predicados y cómo la refina CEGAR a partir de un contraejemplo falso?
   Pista: busca «CEGAR counterexample-guided abstraction refinement Clarke 2000».
4. ¿Qué es la equidad en un verificador de modelos y cómo se expresa en SPIN o en TLA+ (*weak fairness*, *strong fairness*)?
   Pista: busca «TLA+ weak fairness WF_vars».
5. ¿Qué son los autómatas temporizados y cómo decide UPPAAL la alcanzabilidad con relojes de valores reales?
   Pista: busca «timed automata region graph Alur Dill 1994».

## Para saber más

### Para saber más

- [Spectacle](https://will62794.github.io/spectacle/#!/home) · intérprete de TLA+ en el navegador, con ejemplos de protocolos, en inglés
- [The TLA+ Home Page](https://lamport.azurewebsites.net/tla/tla.html) · la página de Leslie Lamport con el lenguaje, el libro y los cursos en video, en inglés
- [Spin](https://spinroot.com/) · el verificador SPIN, con tutoriales y ejemplos de Promela, en inglés
- [NuSMV](https://nusmv.fbk.eu/) · el verificador simbólico, con su manual y ejemplos, en inglés
- [How Amazon Web Services Uses Formal Methods](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) · el artículo de 2015 sobre TLA+ en Amazon, en inglés
- [Bounded Model Checking](https://www.cs.cmu.edu/~emc/papers/Books%20and%20Edited%20Volumes/Bounded%20Model%20Checking.pdf) · el capítulo de Biere, Cimatti, Clarke, Strichman y Zhu sobre BMC, en inglés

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
