---
titulo: "Tabla de contenido"
curso: "Lógica simbólica"
url: https://aaramirez.github.io/logica-simbolica/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
