# OPERADORES ARTMETICOS

Los operadores aritméticos en el lenguaje MarGCode son esenciales para realizar operaciones matemáticas básicas entre números enteros. Estos operadores se utilizan para realizar cálculos numéricos y son fundamentales en la programación para manipular valores numéricos. A continuación, se presentan los operadores aritméticos admitidos en MarGCode:

***
* Para conocer la referencia del leguaje visita [Referencia del lenguaje](https://github.com/ejuarez83/Compiladores/wiki/Definicion-del-lenguaje)
***

#  ***1. Suma (SM*)**

La suma se realiza mediante el operador aritmético suma (SM*), el cual requiere por lo menos dos argumentos. Este operador se utiliza para sumar dos o más números entre sí. 

`<argumento 1> SM* <argumento 2> =`

Ejemplo de uso:
Reporte Declaración de variable y operación de suma

`dire1 codigo Variable1 Variable1 SI* AP* 5 SM* 10CP*`

Reporte Imprimir el resultado

`titulo Variable1`

Este ejemplo realiza la suma de 5 y 10, y almacena el resultado en la variable `Variable1`. 

Luego, imprime el valor de `Variable1`.

![image](https://github.com/ejuarez83/Compiladores/assets/163683488/b033f56c-9b66-4cba-8e99-8ba67802e4f7)

***

# ***2. Resta (MS*)**

La resta se realiza mediante el operador aritmético resta (MS*), el cual requiere al menos dos argumentos. Este operador se utiliza para restar un número de otro. 

`<argumento 1> MS* <argumento 2> =`

Ejemplo de uso:

Reporte Declaración de variable y operación de resta

`dire1 código Variable2 Variable2 SI* AP* 20 MS 8CP*`

Reporte Imprimir el resultado

`título Variable2`

Este ejemplo realizará la resta de 8 a 20 y guardará el resultado en la variable `Variable2`. Luego, se imprimirá el valor de `Variable2`.

![image](https://github.com/ejuarez83/Compiladores/assets/163683488/e8253f12-9b40-44d4-a624-641f4d668ed9)


***

# ***3. Multiplicación (SP*)**

La multiplicación se realiza mediante el operador aritmético multiplicación (SP*), el cual requiere al menos dos argumentos. Este operador se utiliza para multiplicar dos o más números. 

`<argumento 1> SP* <argumento 2> =`

Ejemplo de uso:

Reporte Declaración de variable y operación de multiplicación

`dire1 código Variable3 Variable3 SI* AP* 6 SP* 3CP*`

Reporte Imprimir el resultado

`título Variable3`

Este ejemplo realizará la multiplicación de 6 por 3 y guardará el resultado en la variable `Variable3`. Luego, se imprimirá el valor de `Variable3`.

![image](https://github.com/ejuarez83/Compiladores/assets/163683488/572b03c3-4ac0-4a28-b75e-5bc01a50ddae)


***

# ***4. División (SD*)**

La división se realiza mediante el operador aritmético división (SD*), el cual requiere al menos dos argumentos. Este operador se utiliza para dividir un número entre otro. 

`<argumento 1> SD* <argumento 2> =`

Ejemplo de uso:

Reporte Declaración de variable y operación de división

`dire1 codigo Variable4 Variable4 SI* AP* 15 SD* 5CP*`

Reporte Imprimir el resultado

`titulo Variable4`

Este ejemplo realizará la división de 15 entre 5 y guardará el resultado en la variable `Variable4`. Luego, se imprimirá el valor de `Variable4`.

![image](https://github.com/ejuarez83/Compiladores/assets/163683488/714e9036-afce-4efb-a157-79d8f0403690)

***

# ***5. Potenciación (PS*)**

La potenciación se realiza mediante el operador aritmético potenciación (PS*), el cual requiere dos argumentos: la base y el exponente. Este operador se utiliza para elevar un número a una potencia determinada. 

`<base> PS* <exponente> =`

Ejemplo de uso:

Reporte Declaración de variable y operación de potenciación

`dire1 codigo Variable5 Variable5 SI* AP* 2 PS* 3CP*`

Reporte Imprimir el resultado

`titulo Variable5`

Este ejemplo elevará 2 a la potencia de 3 y guardará el resultado en la variable `Variable5`. Luego, se imprimirá el valor de `Variable5`.

![image](https://github.com/ejuarez83/Compiladores/assets/163683488/8df18f2d-5bb3-4450-8560-ffdcb33d8615)

***

# ***6. Decremento (MM*)**

El operador de decremento (--), cuando se coloca después de una variable (postdecremento), disminuye el valor de esa variable en 1 después de usar su valor actual en la expresión en la que aparece. Si se coloca antes de la variable (predecremento), disminuye el valor de la variable en 1 antes de usar su valor actual en la expresión en la que aparece.

Ejemplo de uso:

![image](https://github.com/ejuarez83/Compiladores/assets/163683488/14a218df-c836-46eb-9a50-7a8f497f2b4f)

***

# ***7. Incremento (MP*)**

El operador de incremento (++), cuando se coloca después de una variable (postincremento), aumenta el valor de esa variable en 1 después de usar su valor actual en la expresión en la que aparece. Si se coloca antes de la variable (preincremento), aumenta el valor de la variable en 1 antes de usar su valor actual en la expresión en la que aparece.

Ejemplo de uso:

![image](https://github.com/ejuarez83/Compiladores/assets/163683488/566671f0-3091-4090-ac9c-64d088a6717c)

