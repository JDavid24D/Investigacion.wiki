PROGRAMACION FUNCIONAL Y REACTIVA
**Propósito de la actividad**
* Reforzar el uso de funciones de orden superior.
* Practicar cómo pasar funciones como argumentos dentro de otras funciones.

Descripción
En este trabajo vamos a aplicar un método de integración numérica llamado Regla de Simpson 1/3, un procedimiento muy usado cuando queremos aproximar una integral definida sin resolverla simbólicamente.
<img width="672" height="207" alt="image" src="https://github.com/user-attachments/assets/34fde149-8eb3-4c57-9030-fec1086f5bca" />

¿Para qué sirve Simpson 1/3?
Este método es útil en situaciones como:
- Cuando la integral no se puede resolver mediante técnicas tradicionales.
- Cuando se necesita una estimación rápida.
- Cuando no se conoce una solución exacta para la función.

1. Implementación de Simpson 1/3
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val xBarra = (a + b) / 2.0
  (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
}

Significado de cada parámetro
a: límite inferior de la integral.
b: límite superior de la integral.
f: función que se desea integrar (recibe un Double y devuelve un Double).
La fórmula toma los valores de la función en el inicio, en el punto medio y en el final del intervalo.

2. Cálculo del error aproximado
Para comparar el resultado obtenido con un valor teórico, se utiliza:

def errorAprox(valorEsperado: Double, valorObtenido: Double): Double =
  math.abs(valorEsperado - valorObtenido)

Esto nos dice cuánto se aleja la aproximación del valor real.

3. Funciones usadas en los ejemplos

Funciones separadas para que el código sea más comprensible y modular:

* def f1(x: Double): Double = -x * x + 8 * x - 12
* def f2(x: Double): Double = 3 * x * x
* def f3(x: Double): Double = x + 2 * x * x - x * x * x + 5 * Math.pow(x, 4)
* def f4(x: Double): Double = (2 * x + 1) / (x * x + x)
* def f5(x: Double): Double = Math.exp(x)
* def f6(x: Double): Double = 1.0 / (x - 1)
* def f7(x: Double): Double = 1.0 / (1 + x * x)

4. Resultado de las Integrales con Simpson 1/3
-Valor obtenido por la aproximación numérica
-Valor esperado (referencia teórica o calculada)
-Error aproximado
<img width="679" height="789" alt="image" src="https://github.com/user-attachments/assets/a6d37b7c-ac4e-4243-9a59-7fba8fc7b44f" />
