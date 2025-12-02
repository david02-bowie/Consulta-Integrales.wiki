# Integración Numérica con Higher Order Functions – Método de Simpson

## ¿Qué son las Higher Order Functions?

En programación funcional, una *Higher Order Function* (HOF) es una función que puede:

- Recibir otra función como parámetro.
- Retornar una función como resultado.
- O realizar ambas acciones.

Este tipo de funciones permite tratar a las funciones como valores, lo que facilita su reutilización, composición y abstracción.  
En el contexto de este proyecto, la función encargada de la integración numérica actúa como una HOF porque recibe como argumento una función matemática f(x).  
Gracias a esto, la misma estructura puede emplearse para integrar cualquier función sin modificar la lógica principal.

---

## Fundamento Matemático del Método de Simpson

El método de Simpson 1/3 es un procedimiento numérico para aproximar integrales definidas mediante la construcción de un polinomio parabólico que aproxima la curva entre dos puntos.

La fórmula general es:

\[
\int_a^b f(x)\, dx \approx \frac{b-a}{6} \left[ f(a) + 4f\left(\frac{a+b}{2}\right) + f(b) \right]
\]

Donde:

- \( a \): límite inferior  
- \( b \): límite superior  
- \( \frac{a+b}{2} \): punto medio del intervalo  

El peso 4 asignado al término del punto medio mejora la representación de la curvatura de la función, haciendo que Simpson supere en precisión a métodos como rectángulos y trapecios cuando la función es suave.

---

## Análisis del Código

El programa está dividido en tres componentes principales:

### ✔ Función de Integración  
Es la encargada de aplicar directamente la fórmula del método de Simpson.  
Recibe:

- Una función matemática f(x),
- El límite inferior del intervalo,
- El límite superior del intervalo.

Retorna la aproximación de la integral usando el esquema de Simpson 1/3.

### ✔ Función de Error  
Permite evaluar la precisión del método mediante:

\[
\text{Error} = |\, \text{Valor real} - \text{Valor aproximado} \,|
\]

Esto proporciona una medida clara para comparar resultados entre diferentes funciones o intervalos.

### ✔ Ejecución General  
El código aplica la misma función de integración a varias funciones matemáticas, demostrando la reutilización lograda gracias al enfoque funcional y a las Higher Order Functions.

---

## Errores y Precisión

Toda aproximación numérica implica un margen de error respecto al valor exacto.  
El error utilizado se define como:

\[
E = |\, \text{Real} - \text{Aproximado} \,|
\]

Factores que influyen en la precisión:

- El grado de curvatura de la función.
- Qué tan suave es la gráfica.
- El tamaño del intervalo elegido.
- La presencia de discontinuidades o cambios bruscos.

El método de Simpson tiende a ofrecer errores pequeños cuando la función es continua y no presenta variaciones abruptas.

---

## Ventajas de la Programación Funcional

Usar un enfoque funcional aporta varias mejoras importantes:

- **Reutilización de código:** una sola función de integración sirve para múltiples funciones f(x).
- **Claridad estructural:** cada elemento del cálculo está separado y cumple un rol específico.
- **Flexibilidad:** se pueden enviar funciones anónimas, funciones definidas o expresiones directamente.
- **Reducción de errores:** las partes del programa están aisladas, facilitando pruebas y depuración.
- **Mantenibilidad:** es sencillo extender o adaptar el programa con nuevas funciones a integrar.

---

## Bibliografía

- Burden, R. & Faires, J. *Análisis Numérico*. Cengage Learning.
- Atkinson, K. *An Introduction to Numerical Analysis*. Wiley.
- Chapra, S. & Canale, R. *Métodos Numéricos para Ingenieros*. McGraw-Hill.
- Documentación oficial de Scala: https://docs.scala-lang.org/

---
