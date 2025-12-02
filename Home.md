Integración Numérica con el Método de Simpson 1/3
Usando Programación Funcional en Scala

📌 1. Introducción

La integración numérica permite aproximar el valor de una integral definida cuando resolverla de forma analítica es complejo, imposible o poco práctico.
En este trabajo se implementa el Método de Simpson 1/3, una técnica clásica que aproxima la integral usando una parábola (polinomio de grado 2) que interpola tres puntos de la función.

Además, se utiliza programación funcional en Scala, aplicando:

Funciones de orden superior

Funciones como parámetros

Estilo declarativo

Uso de map para procesar varias integrales de manera concisa

📌 2. Fundamento Teórico del Método de Simpson 1/3

La integral definida se expresa como:
∫ₐᵇ f(x) dx

El método aproxima esta integral mediante un polinomio cuadrático que pasa por:
f(a),  f( (a + b) / 2 ),  f(b)

Fórmula del Método de Simpson 1/3
Simpson ≈ (b - a) / 6 * [ f(a) + 4·f( (a+b)/2 ) + f(b) ]

Interpretación gráfica

* Se divide el intervalo [a, b] en dos partes.

* Se evalúan tres puntos: límite inferior, punto medio y límite superior.

* Se ajusta una parábola que modela la función en ese tramo.

* Se calcula el área bajo esa parábola.

📌 3. Diseño de la Función integracion

La función debe cumplir:

Parámetros
f(x) → función matemática  
a    → límite inferior  
b    → límite superior
Pasos internos

1️⃣ Calcular el punto medio:
x_med = (a + b) / 2

2️⃣ Evaluar la función:
f(a), f(x_med), f(b)

3️⃣ Aplicar Simpson:
(b - a) / 6 * [ f(a) + 4·f(x_med) + f(b) ]

📌 4. Cálculo del Error Aproximado

El error absoluto se calcula con la fórmula:

Error = | esperado - obtenido |

Este valor permite comparar la precisión del método.

📌 5. Conclusiones del Trabajo

El Método de Simpson 1/3 ofrece una aproximación eficiente y sencilla.

La programación funcional en Scala permite expresar los cálculos de forma declarativa.

Las funciones de orden superior evitan repetición de código al integrar múltiples funciones distintas.

El error absoluto permite evaluar objetivamente la precisión numérica.

Scala demuestra ser una herramienta poderosa para aplicaciones matemáticas.

📌 6. Bibliografía / Fuentes

Apunte académico Programación Funcional y Reactiva – Higher Order Functions

Burden & Faires, Numerical Analysis

Stewart, Cálculo de una variable

Scala Documentation – Higher Order Functions:
https://docs.scala-lang.org/