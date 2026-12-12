# Olimpiadas de matemáticas

> Preparación para las olimpiadas de matemáticas, de la nacional a la IMO: cómo reconocer cada familia de problemas de combinatoria, teoría de números, álgebra y geometría, las técnicas que la resuelven, problemas resueltos, simulacros con reloj y el trabajo de la delegación.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/olimpiadas-de-matematicas/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olimpiadas-de-matematicas/temario.html.

## Parte 1 · El concurso y el método

Antes de las técnicas: cómo es la prueba, cómo se califica y cómo se ataca un problema que nadie te enseñó a resolver.

### 01. Cómo es una olimpiada: formato, reglas y puntaje

Seis problemas en dos días, siete puntos por problema, puntos parciales y medallas por corte.

- El camino de una temporada: la olimpiada nacional, la Centroamericana y del Caribe, la Iberoamericana y la IMO
- El formato: tres problemas por día en cuatro horas y media, del más accesible al más difícil
- Las cuatro áreas: álgebra, combinatoria, geometría y teoría de números
- Cómo se califica: de 0 a 7 puntos, criterios de puntos parciales y la coordinación entre jefes de delegación
- Medallas por corte y menciones honoríficas: por qué un problema completo vale más que tres a medias
- La delegación como equipo: la prueba es individual, el entrenamiento y la estrategia son de todos
- Las herramientas del concursante: GeoGebra, Python para explorar y un cuaderno de problemas

**Laboratorios**

- El tablero de medallas: mueve los puntajes de una delegación por problema y mira cómo cambian los cortes y las medallas
- Califica una solución: asigna puntos a tres redacciones del mismo problema con el criterio de la coordinación y compara con la nota oficial

**Prácticas**

- Abre en el sitio oficial de la IMO las estadísticas por problema de un año reciente. Qué observar: el promedio de los problemas 1 y 4 frente al de los problemas 3 y 6, y cuántos puntos hacían falta para cada medalla.

**La técnica que te llevas:** La prueba se gana con problemas completos: primero asegurar los accesibles, después pelear los difíciles.

### 02. Cómo se ataca un problema y cómo se escribe la solución

Las heurísticas de Pólya, los casos pequeños, la exploración con computadora y una redacción que el jurado califica completa.

- Entender el enunciado: datos, incógnita, condición y qué pide demostrar
- Heurísticas de Pólya: casos pequeños, buscar un patrón, trabajar hacia atrás, generalizar, particularizar
- Explorar con computadora: una tabla de casos en Python y una figura en GeoGebra antes de demostrar
- La conjetura no es la demostración: lo que la computadora puede y no puede decirte
- Escribir la solución: afirmación, lemas, casos y un final que cierra la pregunta
- Errores de redacción que cuestan puntos: pasos omitidos, casos olvidados y «es evidente»
- Simulacro: un problema de nivel nacional en 60 minutos, resuelto y redactado

**Laboratorios**

- Un problema con pistas que se abren una a una: cada pista cuesta tiempo en el reloj y muestra el siguiente paso de la solución
- Explorador de casos pequeños: escribe una función en Python, mira la tabla de los primeros 30 casos y formula la conjetura

**Prácticas**

- Elige un problema 1 de una Olimpiada Iberoamericana reciente en el archivo público, explora casos con Python y redacta la solución completa. Qué observar: qué parte de tu redacción depende de la tabla y cuál la demuestra para todos los casos.

**La técnica que te llevas:** Explorar con casos pequeños para conjeturar, y después demostrar sin depender de la exploración.

## Parte 2 · Combinatoria

Procesos, conteos, coloraciones y juegos: el área donde menos sirve memorizar y más sirve reconocer la familia.

### 03. Problemas de invariantes y monovariantes

Un proceso que se repite: lo que nunca cambia dice qué estados son imposibles, y lo que siempre crece dice que el proceso termina.

- Cómo reconocerlo: «se repite una operación», «¿se puede llegar a…?», «demuestra que el proceso termina»
- Invariantes de paridad, de suma y de resto módulo n
- Coloraciones como invariante: el tablero de ajedrez y las fichas de dominó
- Monovariantes: una cantidad que solo crece o solo decrece y el buen orden de los naturales
- Problemas resueltos: de las fichas en una fila a un problema 3 de olimpiada internacional
- Errores típicos: un invariante que no distingue el estado inicial del final y monovariantes que no son enteros
- Simulacro: tres problemas de procesos en 90 minutos

**Laboratorios**

- El simulador de procesos: aplica la operación del enunciado a mano o al azar y mira la cantidad invariante en una gráfica que nunca se mueve
- Busca el invariante: prueba sumas, paridades y restos sobre estados que se alcanzan y estados que no, hasta encontrar el que los separa

**Prácticas**

- Resuelve los problemas de la sección de invariantes de las colecciones públicas de Art of Problem Solving. Qué observar: en cuántos el invariante es un resto módulo 2 o 3 y en cuántos hace falta una coloración.

**La técnica que te llevas:** Ante un proceso, busca lo que no cambia para demostrar imposibilidad y lo que siempre mejora para demostrar que termina.

### 04. Problemas de conteo: biyecciones, doble conteo y recursión

Contar lo que parece incontable: encontrar la biyección, contar dos veces lo mismo o escribir una recurrencia.

- Cómo reconocerlo: «¿cuántos…?», «demuestra que el número de… es igual al de…»
- Biyecciones: caminos en la cuadrícula, paréntesis y particiones
- Doble conteo: filas y columnas, pares e incidencias
- Recursión: escribir el caso n con los anteriores y verificar con los primeros valores
- Inclusión-exclusión y funciones generadoras como herramienta de concurso (la teoría está en Matemáticas discretas)
- Problemas resueltos de dificultad creciente: del conteo de rutas a una identidad combinatoria de nivel internacional
- Errores típicos: contar dos veces, olvidar el caso vacío y confundir ordenado con no ordenado
- Simulacro: tres problemas de conteo en 90 minutos

**Laboratorios**

- Verificador de conteos: escribe tu fórmula y compárala con la enumeración exhaustiva por computadora para n de 1 a 12
- La biyección animada: transforma un camino en la cuadrícula en una cadena de paréntesis y de vuelta, paso a paso

**Prácticas**

- Resuelve problemas de conteo de la Olimpiada Centroamericana y del Caribe en su archivo público y verifica cada respuesta con un programa de fuerza bruta. Qué observar: en qué valor de n la fuerza bruta se vuelve lenta y por qué la fórmula no.

**La técnica que te llevas:** Para contar algo difícil, ponlo en biyección con algo fácil o cuéntalo de dos maneras.

### 05. Problemas de existencia: el palomar, el principio extremal y las coloraciones

Demostrar que algo existe sin construirlo: cajas que se repiten, el elemento más grande y el color que se impone.

- Cómo reconocerlo: «demuestra que existen dos…», «siempre hay…», «encuentra el mínimo n tal que…»
- El palomar: cómo elegir las cajas, que es todo el problema
- El principio extremal: tomar el mayor, el menor o el más cercano y llegar a una contradicción
- Coloraciones y Ramsey en versión de concurso
- Grafos en las olimpiadas: grados, caminos y emparejamientos (la teoría está en Matemáticas discretas)
- Problemas de «el mínimo n»: la cota y el ejemplo que la alcanza
- Errores típicos: demostrar la cota y olvidar el ejemplo, o dar el ejemplo y olvidar la cota
- Simulacro: tres problemas de existencia en 90 minutos

**Laboratorios**

- El palomar visual: reparte objetos en cajas y mira cuándo es inevitable que dos caigan juntas; cambia las cajas y mira cambiar la cota
- Colorea y busca: colorea un tablero o las aristas de un grafo y el laboratorio marca la figura monocromática que se forma

**Prácticas**

- En el archivo de problemas de la IMO, busca un problema de «el mínimo n» y escribe por separado la cota y la construcción. Qué observar: cuál de las dos partes ocupa más de la solución oficial.

**La técnica que te llevas:** Un problema de extremos tiene dos mitades: la cota que nada puede mejorar y el ejemplo que la alcanza.

### 06. Problemas de juegos, estrategias y algoritmos

Dos jugadores, un tablero y la pregunta de quién gana: simetría, posiciones ganadoras y estrategias que se pueden describir.

- Cómo reconocerlo: «juegan alternadamente», «¿quién tiene estrategia ganadora?», «describe un procedimiento que…»
- Posiciones ganadoras y perdedoras: analizar hacia atrás desde el final
- Estrategias de simetría y de emparejamiento
- El robo de estrategia: demostrar que el primero gana sin decir cómo
- Problemas de algoritmos: demostrar que un procedimiento funciona y cuántos pasos necesita
- Problemas resueltos: de los juegos de fichas a un problema de estrategia de nivel internacional
- Errores típicos: describir la estrategia de un jugador sin probar que responde a todas las jugadas del otro
- Simulacro: dos problemas de juegos en 60 minutos

**Laboratorios**

- Juega contra la computadora: elige el tamaño del juego y mira el mapa de posiciones ganadoras y perdedoras que se calcula hacia atrás
- Prueba tu estrategia: escríbela como regla y el laboratorio juega mil partidas contra rivales distintos buscando la que la rompe

**Prácticas**

- Programa en Python el análisis hacia atrás de un juego de olimpiada para tableros pequeños. Qué observar: el patrón de posiciones perdedoras que sugiere la estrategia general que después debes demostrar.

**La técnica que te llevas:** En un juego, una estrategia ganadora debe responder a todas las jugadas del rival, no solo a las razonables.

## Parte 3 · Teoría de números

Divisibilidad, restos y ecuaciones en enteros: la aritmética de siempre llevada al límite.

### 07. Problemas de divisibilidad, congruencias y órdenes

Restos que se repiten, el orden de un número módulo p y el levantamiento del exponente.

- Cómo reconocerlo: «demuestra que n divide a…», «encuentra todos los n tales que… es primo», potencias y restos
- Congruencias en versión de concurso: Fermat, Euler y Wilson (la teoría está en Matemáticas discretas)
- El orden multiplicativo: la herramienta que más problemas abre
- Valuaciones p-ádicas y el lema del levantamiento del exponente
- Primos en sucesiones y el teorema de Zsigmondy como atajo que hay que justificar
- Problemas resueltos de dificultad creciente
- Errores típicos: dividir en una congruencia sin revisar el inverso y olvidar el primo 2
- Simulacro: tres problemas de divisibilidad en 90 minutos

**Laboratorios**

- La tabla de potencias módulo p: elige p y a, mira el ciclo de restos y el orden, y verifica que divide a p − 1
- Calculadora de valuaciones: escribe una expresión y mira la potencia de cada primo que la divide para muchos n a la vez

**Prácticas**

- Explora con Python o con SageMath en línea un problema de divisibilidad de la Iberoamericana: calcula los primeros 1000 casos. Qué observar: los valores de n que funcionan y el resto módulo que los separa de los que no.

**La técnica que te llevas:** Ante una potencia y un primo, piensa en el orden: casi siempre dice cuándo se repite el resto.

### 08. Problemas de ecuaciones diofánticas

Encontrar todas las soluciones enteras: acotar, factorizar, mirar módulo algo y descender.

- Cómo reconocerlo: «encuentra todos los enteros (o primos) tales que…»
- Factorizar y repartir divisores
- Mirar módulo n para descartar casos
- Acotar: desigualdades que dejan un número finito de candidatos
- Descenso infinito y las ecuaciones de Pell como herramienta
- Problemas resueltos: de una ecuación cuadrática en dos variables a una exponencial de nivel internacional
- Errores típicos: encontrar soluciones y no demostrar que no hay más, y olvidar los negativos
- Simulacro: tres ecuaciones en 90 minutos

**Laboratorios**

- El buscador de soluciones: escribe la ecuación, elige un rango y mira las soluciones encontradas junto a la tabla de restos que descarta las demás
- Descenso visual: parte de una solución hipotética y mira cómo se construye otra más pequeña hasta la contradicción

**Prácticas**

- Busca con fuerza bruta en Python las soluciones de una ecuación exponencial de un archivo de olimpiadas con exponentes hasta 30. Qué observar: que la lista de soluciones se estabiliza pronto y qué módulo explica por qué no aparecen más.

**La técnica que te llevas:** Encontrar las soluciones es la mitad; la otra mitad es demostrar que no hay más.

## Parte 4 · Álgebra

Desigualdades, ecuaciones funcionales, polinomios y sucesiones: manipular con un plan y no al azar.

### 09. Problemas de desigualdades

Medias, Cauchy-Schwarz, reordenamiento y la elección de la desigualdad correcta según la forma del enunciado.

- Cómo reconocerlo: variables positivas, una condición como a + b + c = 1 y «demuestra que…»
- Medias aritmética, geométrica y armónica y cuándo se alcanza la igualdad
- Cauchy-Schwarz y su forma de Engel (el lema de Titu)
- Reordenamiento, Chebyshev y la convexidad de Jensen
- Homogeneizar y normalizar; la suma de cuadrados (SOS)
- Verificar antes de demostrar: probar la desigualdad numéricamente con Python y encontrar el caso de igualdad
- Errores típicos: aplicar una desigualdad en el sentido equivocado y perder el caso de igualdad
- Simulacro: tres desigualdades en 90 minutos

**Laboratorios**

- El explorador de desigualdades: escribe los dos lados y mueve las variables con deslizadores; mira la diferencia y dónde se acerca a cero
- ¿Qué desigualdad aplico? Elige AM-GM, Cauchy-Schwarz o reordenamiento en cada paso y mira si la cadena llega o se pasa

**Prácticas**

- Toma una desigualdad de una olimpiada nacional del archivo público y busca su mínimo con `scipy.optimize.minimize` desde muchos puntos al azar. Qué observar: dónde se alcanza la igualdad, que es la pista de qué desigualdad usar.

**La técnica que te llevas:** El caso de igualdad dice qué desigualdad usar: cada paso de la cadena debe conservarlo.

### 10. Problemas de ecuaciones funcionales

Encontrar todas las funciones que cumplen una igualdad: sustituciones, inyectividad y el caso de Cauchy.

- Cómo reconocerlo: «encuentra todas las funciones f de los reales en los reales tales que…»
- Sustituciones que hablan: x = 0, y = x, y = −x y la que anula un término
- Inyectividad, sobreyectividad y puntos fijos
- La ecuación de Cauchy y por qué hacen falta hipótesis extra
- Funciones en los naturales: inducción y sucesiones
- Problemas resueltos de dificultad creciente
- Errores típicos: encontrar la función y no verificarla, o suponer continuidad que el enunciado no da
- Simulacro: dos ecuaciones funcionales en 60 minutos

**Laboratorios**

- La mesa de sustituciones: elige valores para x y y, mira la igualdad que resulta y arma la cadena de hechos que se van sabiendo de f
- Candidatos que fallan: propone una función y el laboratorio busca el par (x, y) que rompe la ecuación

**Prácticas**

- Resuelve dos ecuaciones funcionales de la IMO de los últimos diez años en su archivo oficial y compara con las soluciones de la comunidad. Qué observar: cuántas sustituciones necesitó cada solución y cuál fue la que abrió el problema.

**La técnica que te llevas:** Sustituye con intención: cada valor debe anular algo o revelar una propiedad de f.

### 11. Problemas de polinomios y sucesiones

Raíces, coeficientes y divisibilidad de polinomios, y sucesiones definidas por recurrencia.

- Cómo reconocerlo: «el polinomio P con coeficientes enteros cumple…», «la sucesión definida por…»
- Raíces y coeficientes: las fórmulas de Vieta
- Polinomios con coeficientes enteros: a − b divide a P(a) − P(b)
- Interpolación y diferencias finitas
- Sucesiones por recurrencia: periodicidad, acotación y fórmula cerrada
- Problemas resueltos de dificultad creciente
- Errores típicos: olvidar las raíces complejas o repetidas y suponer que la sucesión converge
- Simulacro: tres problemas en 90 minutos

**Laboratorios**

- El polinomio que se mueve: arrastra sus raíces en el plano complejo y mira cambiar los coeficientes con Vieta
- La sucesión en la gráfica: escribe la recurrencia y los valores iniciales y mira si se vuelve periódica, crece o se acota

**Prácticas**

- Calcula con SymPy los primeros 50 términos de una sucesión de un problema de olimpiada y factoriza cada uno. Qué observar: el patrón de divisibilidad que el problema pide demostrar.

**La técnica que te llevas:** En un polinomio con coeficientes enteros, la diferencia de los argumentos divide a la diferencia de los valores.

## Parte 5 · Geometría

Ver la figura correcta: ángulos, círculos, transformaciones y, cuando no queda otra, las cuentas.

### 12. Problemas de ángulos y cuadriláteros cíclicos

La cacería de ángulos, los cuatro puntos en una circunferencia y los puntos notables del triángulo.

- Cómo reconocerlo: «demuestra que los puntos son concíclicos», «demuestra que el ángulo…»
- La figura bien hecha: regla, compás y GeoGebra para no engañarse
- Ángulos inscritos y criterios de cuadrilátero cíclico
- Puntos notables: incentro, circuncentro, ortocentro y el lema del incentro-excentro
- Ángulos dirigidos para no depender de la configuración
- Problemas resueltos de dificultad creciente
- Errores típicos: demostrar solo para la figura dibujada y confiar en una figura mal hecha
- Simulacro: tres problemas de geometría en 90 minutos

**Laboratorios**

- Geometría dinámica: arrastra los vértices del triángulo y mira qué cuadriláteros siguen siendo cíclicos y cuáles no
- Cacería de ángulos guiada: marca un ángulo, el laboratorio deduce los que se siguen y muestra el que falta para terminar

**Prácticas**

- Construye en GeoGebra la figura de un problema de geometría de la Centroamericana y mueve los puntos libres. Qué observar: qué propiedad se mantiene en todas las posiciones y qué configuración especial no debes usar en la demostración.

**La técnica que te llevas:** Si cuatro puntos parecen estar en una circunferencia, demuéstralo con ángulos: es la puerta de casi todo el problema.

### 13. Problemas de potencia de un punto, homotecias y semejanzas

Ejes radicales, rectas concurrentes y transformaciones que llevan una figura difícil a una fácil.

- Cómo reconocerlo: «demuestra que las rectas concurren», «demuestra que los puntos están alineados», tangencias
- Potencia de un punto, eje radical y centro radical
- Ceva y Menelao para concurrencia y colinealidad
- Homotecias y semejanzas en espiral
- Reflexiones, rotaciones y una mirada a la inversión
- Problemas resueltos de dificultad creciente
- Errores típicos: usar Ceva sin signos y aplicar una transformación sin verificar a dónde va cada punto
- Simulacro: dos problemas en 60 minutos

**Laboratorios**

- Tres circunferencias y sus ejes radicales: arrástralas y mira que los tres ejes siempre se cortan en un punto
- La homotecia en vivo: elige centro y razón y mira cómo una circunferencia tangente se lleva a la otra

**Prácticas**

- Resuelve un problema de concurrencia del archivo de la Iberoamericana con potencia de un punto y verifica la figura en GeoGebra. Qué observar: qué circunferencias auxiliares tuviste que dibujar y cuál de ellas no estaba en el enunciado.

**La técnica que te llevas:** Para demostrar concurrencia o colinealidad, busca el punto o la transformación que lo hace evidente.

### 14. Cuando la figura no basta: trigonometría, coordenadas y complejos

Los métodos de cálculo que siempre funcionan si la cuenta se elige bien, y cómo verificarla con computadora.

- Cuándo calcular: el problema que no cede a la síntesis y el reloj que corre
- Trigonometría: ley de senos, de cosenos y la forma trigonométrica de Ceva
- Coordenadas cartesianas con el origen bien elegido
- Números complejos en la circunferencia unitaria
- Coordenadas baricéntricas: la cuenta de las olimpiadas internacionales
- Verificar la cuenta con SymPy antes de escribirla
- Errores típicos: elegir coordenadas que vuelven la cuenta imposible y errores de álgebra que nadie revisa
- Simulacro: un problema resuelto dos veces, con síntesis y con cuentas

**Laboratorios**

- Elige el sistema: el mismo problema en cartesianas, complejos y baricéntricas, con el largo de la cuenta de cada uno
- El verificador simbólico: escribe tus expresiones y el laboratorio comprueba con SymPy que la igualdad final es una identidad

**Prácticas**

- Resuelve con números complejos un problema de geometría de la IMO de nivel 1 o 4 y verifica cada paso con SymPy. Qué observar: cuántas líneas de cuenta te ahorró poner la circunferencia como unitaria.

**La técnica que te llevas:** Si la síntesis no llega, una cuenta bien elegida siempre llega: el truco está en el sistema de coordenadas.

## Parte 6 · Entrenamiento y día de prueba

Cómo se entrena una delegación semana a semana y cómo se juegan las nueve horas de la prueba.

### 15. El entrenamiento semanal de una delegación

Un plan por áreas, un banco de problemas, la pizarra compartida y la revisión cruzada de redacciones.

- El plan de la temporada: áreas fuertes, áreas débiles y el calendario de pruebas
- La semana típica: teoría corta, problemas largos y un simulacro
- El banco de problemas: etiquetar cada problema por familia, técnica y dificultad
- El trabajo en equipo: sesiones de pizarra, explicar la solución al otro y revisar redacciones ajenas
- El papel del entrenador: elegir problemas, corregir con el criterio oficial y cuidar el ánimo
- Las herramientas: un cuaderno digital con LaTeX, un repositorio de soluciones y un registro de horas

**Laboratorios**

- El planificador de la temporada: marca tu nivel por área y mira la semana de entrenamiento que propone, con los problemas del banco
- Revisión cruzada: corrige la redacción de un compañero ficticio con el criterio de 7 puntos y compara tu nota con la del entrenador

**Prácticas**

- Arma tu banco de problemas en una hoja de cálculo con 20 problemas de archivos públicos de olimpiadas, etiquetados por familia y técnica. Qué observar: qué familia te cuesta más tiempo por problema resuelto.

**La técnica que te llevas:** Se mejora en lo que se mide: cada problema del banco con su familia, su técnica y tu tiempo.

### 16. Simulacros completos y el día de la prueba

Dos días de cuatro horas y media: cómo repartir el tiempo, qué escribir cuando no se resuelve y cómo revisar.

- La estrategia de tiempo: leer los tres problemas, elegir el orden y poner límites
- Qué hacer atascado: volver a los casos pequeños, cambiar de problema o escribir lo que se tiene
- Puntos parciales: los avances que el criterio premia y los que no
- Revisar y pasar en limpio en los últimos treinta minutos
- Entre el primer y el segundo día: descansar y no discutir soluciones
- Después de la prueba: la coordinación y cómo defiende el jefe de delegación cada punto
- Simulacro completo: dos pruebas de tres problemas con el reloj oficial y la corrección con criterio

**Laboratorios**

- El reloj de simulacro: corre las cuatro horas y media, registra en qué problema estás y al final mira tu reparto del tiempo frente al recomendado
- El tablero de estrategias: compara «todo al problema 1», «repartir parejo» y «asegurar dos» sobre cien simulacros y mira las medallas esperadas

**Prácticas**

- Haz un simulacro completo con una IMO de hace al menos cinco años del archivo oficial, en dos días y con reloj, y califícate con las soluciones publicadas. Qué observar: en qué hora resolviste cada problema y cuántos puntos perdiste por redacción y no por ideas.

**La técnica que te llevas:** Una prueba se planifica como un partido: asegurar lo accesible, poner límites de tiempo y escribir todo lo que vale puntos.
