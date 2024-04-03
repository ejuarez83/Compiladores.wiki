**OPERADORES ARTMETICOS**

Los operadores aritméticos en el lenguaje MarGCode son esenciales para realizar operaciones matemáticas básicas entre números enteros. Estos operadores se utilizan para realizar cálculos numéricos y son fundamentales en la programación para manipular valores numéricos. A continuación, se presentan los operadores aritméticos admitidos en MarGCode:

***

* ***1. Suma (SM*)**

La suma se realiza mediante el operador aritmético suma (SM*), el cual requiere por lo menos dos argumentos. Este operador se utiliza para sumar dos o más números entre sí. 

`<argumento 1> SM* <argumento 2> =`

Ejemplo de uso:
Reporte Declaración de variable y operación de suma

`dire1 codigo Variable1 Variable1 SI* AP* 5 SM* 10CP*`

Reporte Imprimir el resultado

`titulo Variable1`

Este ejemplo realiza la suma de 5 y 10, y almacena el resultado en la variable `Variable1`. 

Luego, imprime el valor de `Variable1`.

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/ffcba59e-d8f2-469d-9122-0243d748cb1b)

***

* ***2. Resta (MS*)**

La resta se realiza mediante el operador aritmético resta (MS*), el cual requiere al menos dos argumentos. Este operador se utiliza para restar un número de otro. 

`<argumento 1> MS* <argumento 2> =`

Ejemplo de uso:

Reporte Declaración de variable y operación de resta

`dire1 código Variable2 Variable2 SI* AP* 20 MS 8CP*`

Reporte Imprimir el resultado

`título Variable2`

Este ejemplo realizará la resta de 8 a 20 y guardará el resultado en la variable `Variable2`. Luego, se imprimirá el valor de `Variable2`.

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/7829ecc6-7f16-4d78-8b68-16059c1e42e9)


***

* ***3. Multiplicación (SP*)**

La multiplicación se realiza mediante el operador aritmético multiplicación (SP*), el cual requiere al menos dos argumentos. Este operador se utiliza para multiplicar dos o más números. 

`<argumento 1> SP* <argumento 2> =`

Ejemplo de uso:

Reporte Declaración de variable y operación de multiplicación

`dire1 código Variable3 Variable3 SI* AP* 6 SP* 3CP*`

Reporte Imprimir el resultado

`título Variable3`

Este ejemplo realizará la multiplicación de 6 por 3 y guardará el resultado en la variable `Variable3`. Luego, se imprimirá el valor de `Variable3`.

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/3fd8cf47-e98e-499b-830a-638a86c8b1aa)


***

* ***4. División (SD*)**

La división se realiza mediante el operador aritmético división (SD*), el cual requiere al menos dos argumentos. Este operador se utiliza para dividir un número entre otro. 

`<argumento 1> SD* <argumento 2> =`

Ejemplo de uso:

Reporte Declaración de variable y operación de división

`dire1 codigo Variable4 Variable4 SI* AP* 15 SD* 5CP*`

Reporte Imprimir el resultado

`titulo Variable4`

Este ejemplo realizará la división de 15 entre 5 y guardará el resultado en la variable `Variable4`. Luego, se imprimirá el valor de `Variable4`.

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/20333986-0812-4435-8873-3959415b0da5)

***

* ***5. Potenciación (PS*)**

La potenciación se realiza mediante el operador aritmético potenciación (PS*), el cual requiere dos argumentos: la base y el exponente. Este operador se utiliza para elevar un número a una potencia determinada. 

`<base> PS* <exponente> =`

Ejemplo de uso:

Reporte Declaración de variable y operación de potenciación

`dire1 codigo Variable5 Variable5 SI* AP* 2 PS* 3CP*`

Reporte Imprimir el resultado

`titulo Variable5`

Este ejemplo elevará 2 a la potencia de 3 y guardará el resultado en la variable `Variable5`. Luego, se imprimirá el valor de `Variable5`.

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/f31194ce-0377-4e74-89cc-bd87130cdab4)
