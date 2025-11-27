Método de Simpson 1/3 e Implementación en Scala
 1. Introducción

La integración numérica es una herramienta fundamental cuando una integral definida no puede resolverse de forma analítica o cuando se requiere una aproximación rápida.
El método de Simpson 1/3 es uno de los métodos más utilizados por su buena precisión y su facilidad de implementación.

En este trabajo se desarrolló una solución utilizando programación funcional en Scala, aplicando conceptos como:

Funciones de orden superior

Expresiones lambda

Estructuras inmutables

Evaluación mediante map

Uso de funciones como valores

La implementación calcula las aproximaciones numéricas de varias integrales y determina el error respecto a valores esperados.
2. Fundamento Teórico del Método de Simpson 1/3

El método aproxima el área bajo la curva usando un polinomio de segundo grado que interpola tres puntos:
el extremo izquierdo 𝑎, el punto medio 𝑥𝑚 y el extremo derecho b.