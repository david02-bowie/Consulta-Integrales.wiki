Integración Numérica con Higher Order Functions – Método de Simpson
Índice

¿Qué son las Higher Order Functions?

Fundamento Matemático del Método de Simpson

Análisis del Código

Errores y Precisión

Ventajas del Enfoque Funcional

¿Qué son las Higher Order Functions?

Dentro del paradigma funcional, una Higher Order Function (HOF) es una función con la capacidad de:

Recibir otras funciones como argumentos,

Retornar funciones,

O ambas cosas a la vez.

Esto significa que las funciones se tratan como valores, lo que permite pasarlas, guardarlas y manipularlas igual que cualquier otro dato.

En este proyecto, la función integracion es una HOF porque recibe como parámetro una función f(x).
Gracias a eso, el programa puede integrar diferentes funciones sin cambiar la estructura interna del código.

Fundamento Matemático del Método de Simpson

El método de Simpson 1/3 es una técnica de integración numérica que aproxima el área bajo una curva ajustando un polinomio de segundo grado sobre el intervalo.

La aproximación está dada por la expresión:

∫
𝑎
𝑏
𝑓
(
𝑥
)
 
𝑑
𝑥
≈
𝑏
−
𝑎
6
[
𝑓
(
𝑎
)
+
4
𝑓
(
𝑎
+
𝑏
2
)
+
𝑓
(
𝑏
)
]
∫
a
b
	​

f(x)dx≈
6
b−a
	​

[f(a)+4f(
2
a+b
	​

)+f(b)]

Aquí, el elemento central es el punto medio:

𝑎
+
𝑏
2
2
a+b
	​


Este método logra mejores resultados que las técnicas básicas como rectángulos o trapecios, porque incorpora la curvatura de la gráfica al dar mayor peso al valor evaluado en el punto medio.

Análisis del Código

El programa está organizado en tres componentes fundamentales:

✔ 1. integracion

Acepta como parámetros:

el límite inferior a,

el límite superior b,

una función f(x).

Aplica directamente la fórmula del método de Simpson.

Devuelve la aproximación numérica de la integral.

✔ 2. error

Evalúa qué tan cerca está el valor obtenido respecto al valor teórico:

error
=
∣
 
real
−
aproximado
 
∣
error=∣real−aproximado∣

Sirve para medir la exactitud del método en cada caso.

✔ 3. Ejecución del programa

Se prueban varias funciones matemáticas reutilizando la misma función de integración, demostrando la potencia de las Higher Order Functions para simplificar y generalizar el código.

Errores y Precisión

Toda técnica numérica introduce una pequeña diferencia entre el valor real y el valor aproximado. En este trabajo, se calcula mediante:

Error
=
∣
 
Valor real
−
Valor aproximado
 
∣
Error=∣Valor real−Valor aproximado∣

El tamaño del error depende de varios factores:

Qué tan curvada sea la función,

La suavidad de la gráfica,

El tamaño del intervalo.

El método de Simpson suele ser bastante preciso cuando la función es continua y no presenta cambios bruscos en su forma.

Ventajas de la Programación Funcional

Adoptar un enfoque funcional aporta beneficios claros:

Reutilización: la misma función de integración sirve para cualquier f(x).

Claridad: la lógica de cálculo queda separada y ordenada.

Flexibilidad: se pueden usar funciones definidas o anónimas sin cambios adicionales.

Menos errores: cada módulo cumple una tarea clara.

Facilidad de prueba: cada función puede evaluarse y verificarse de forma individual.