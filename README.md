# Br-
# Implementación de la Instrucción `BR >` (Branch if Greater)

https://circuitverse.org/users/417764/projects/br-gt

Este módulo implementa la lógica de salto condicional para la instrucción **Branch if Greater** (`A > B`). 

En nuestra arquitectura, las instrucciones de salto no realizan operaciones aritméticas por sí mismas. En su lugar, evalúan las **Flags Globales de Estado** (`N`, `Z`, `V`) generadas por la última operación de la Unidad Aritmético Lógica (ALU), típicamente una resta (`A - B`) o una comparación.

## Lógica del Circuito

Para determinar si `A > B` de forma estricta trabajando con números signados (complemento a dos), evaluamos las siguientes condiciones:

1. **No pueden ser iguales:** La flag `Z` (Zero) debe ser `0`.
2. **Debe ser estrictamente mayor:** El resultado de la resta debe ser positivo, pero debemos tener en cuenta el posible desbordamiento (*Overflow*). 

La ecuación booleana que resuelve esto es:
**`Salida = (N XNOR V) AND (NOT Z)`**

### Explicación matemática (El porqué funciona)

Cuando la ALU calcula `A - B`, la relación de las flags `N` (Negativo) y `V` (Overflow) nos dice qué número es mayor:

* **Caso 1: Sin Overflow (`V = 0`)**
  Si no hay desbordamiento, la flag `N` dice la verdad. Para que `A > B`, el resultado de la resta debe ser positivo, por lo tanto `N = 0`. 
  *(N y V son iguales)*.

* **Caso 2: Con Overflow (`V = 1`)**
  Si hay desbordamiento, significa que la resta cruzó el límite de los bits y el signo se invirtió por error (la flag `N` nos miente). Si `N = 1`, en realidad el resultado matemático verdadero era positivo (`A > B`). 
  *(N y V son iguales)*.

Como podemos observar, `A` es mayor que `B` siempre y cuando la flag `N` tenga el **mismo valor** que la flag `V` (`0 y 0` o `1 y 1`). En lógica digital, la compuerta que devuelve `1` cuando sus dos entradas son iguales es la **XNOR** (o la negación de un XOR).

Finalmente, para asegurar que sea estrictamente mayor (y no mayor o igual), agregamos una compuerta **AND** con la flag `Z` negada (`NOT Z`).

## Entradas y Salidas
* **Entradas (1 bit):** * `N`: Flag de resultado negativo.
  * `V`: Flag de Overflow.
  * `Z`: Flag de resultado cero.
* **Salida (1 bit):** * `1` si se cumple la condición (`A > B`).
  * `0` si no se cumple la condición.
 

---

## Alternativa: Arquitectura Educativa (Estilo LC-3)

Dependiendo de cómo esté diseñada la Unidad Aritmético Lógica (ALU) del procesador de nuestro equipo, existe una segunda forma de implementar esta instrucción basada en la arquitectura del procesador didáctico LC-3.

El procesador LC-3 no utiliza la flag de Overflow (`V`) para los saltos, sino que expone tres flags de estado simplificadas: **N** (Negativo), **Z** (Cero) y **P** (Positivo). 

La instrucción `BR` en el LC-3 evalúa la siguiente condición lógica internamente:
`Salida = (n AND N) OR (z AND Z) OR (p AND P)`
*(Donde las minúsculas son los bits de la instrucción y las mayúsculas son las flags globales).*

### Lógica para `BR >` (Mayor que) en LC-3

Para lograr un salto estrictamente "Mayor que", queremos saltar únicamente cuando el resultado es Positivo. Esto corresponde a la instrucción ensambladora `BRp`.

En este caso, la instrucción activa únicamente el bit de condición `p = 1` (y `n = 0`, `z = 0`). Al reemplazar esto en la fórmula del hardware:

`Salida = (0 AND N) OR (0 AND Z) OR (1 AND P)`

La ecuación se reduce simplemente a:
**`Salida = P`**

**Conclusión para el diseño:** Si nuestra ALU expone una flag `P` dedicada en lugar de la flag `V`, el circuito para la instrucción `BR >` no requiere compuertas lógicas adicionales (ni XNOR ni AND); basta con conectar directamente la flag global `P` a la señal de salto activo. 

*(Nota: Si la ALU no tiene flag P, pero queremos usar esta lógica, la flag P se puede derivar de N y Z con la compuerta: `P = (NOT N) AND (NOT Z)`).*
