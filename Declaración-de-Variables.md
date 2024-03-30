**Declaración de Variables:**

*La declaración de variables nos permite reservar un espacio en la memoria para poder guardar o almacenar los datos que nosotros le asignemos y así poder usarlos en un programa.*

***

* ****Declaración de una variable tipo INT****

// Declaración de variable entera

`Dire1 LA* código LC* <nombre_int1> PC* => Var { int } edad ; `

// Asignación de valor

`<nombre_int1> SI* <numero>  PC* => edad = 25;`

// Operaciones

`Dire1 LA* código LC* <nombre_int2> SI* <nombre_var1> SM* <numero>  PC* => Var { int } resultado = edad + 5;`


* ****
* ****Declaración de una variable tipo FLOAT****

// Declaración 

`Dire1 LA* nombre LC* <nombre_float1> PC* => Var { float } altura ;`

// Asignación de Valor
 
`<nombre_float1> SI* <numero>  PC* => altura = 1.75;`

// Operaciones

`Dire1 LA* nombre LC* <nombre_float2> SI*  <nombre_float1> SP* <numero> PC* =>  Var { float } nuevo_valor = altura * 2;`

* ****
* ****Declaración de una variable tipo DOUBLE****

// Declaración de variable

`Dire1 LA* ingenieria LC* <nombre_double1> PC* => Var { double } pi ;`

// Asignación de Valor
 
`<nombre_db1> SI* <numero> PC* => pi = 3.14159;`

// Operaciones

`Dire1 LA* ingenieria LC* <nombre_double2> SI* <nombre_double1> SP* <numero> SP* <numero> PC* =>  Var { double } area = pi * 3 * 4;`

* ****
* ****Declaración de una variable tipo CHAR****

// Declaración de variable

`Dire1 LA* carnet LC* <nombre_char1> PC* => Var { char } inicial ;`

// Asignación de Valor
 
`<nombre_char1> SI* CS* <valor_alfanum> CS* PC* => inicial = 'A';`

// Operaciones

`Dire1 LA* carnet LC* <nombre_char2> SI* <nombre_char1> SM* <numero> PC* =>  Var { char } siguiente = inicial + 1;`

* ****
* ****Declaración de una variable tipo BOOL****

// Declaración de variable

`Dire1 LA* alumno LC* <nombre_bool1> PC* => Var { bool } es_mayor_edad ;`

// Asignación de Valor
 
`<nombre_bool1> SI* mora PC* => es_mayor_edad = true;`

// Operaciones

`Dire1 LA* alumno LC* <nombre_bool2> SI* AP* <nombre_bool1> MYQ* SI* <numero> CP* PC* =>  Var { bool } puede_votar = (edad >= 18);`

* ****
* Declaración de una variable tipo STRING 

// Declaración de variable

`Dire1 LA* lenguaje LC* <nombre_string1> PC* => Var {string} nombre;`

// Asignación de Valor
 
`<nombre_string1> SI* SC* <nombre/caract> SC* PC* => nombre = "MarGCode";`

// Operaciones

`Dire1 LA* lenguaje LC* <nombre_string2> SI* SC* <caract> SC* SM* <nombre_string1> PC* =>  Var { string } saludo = "Hola, " + nombre;`