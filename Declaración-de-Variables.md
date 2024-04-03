# Declaración de Variables:

*La declaración de variables nos permite reservar un espacio en la memoria para poder guardar o almacenar los datos que nosotros le asignemos y así poder usarlos en un programa.*

***

* ### Declaración de una variable tipo INT

Reporte Declaración de variable entera

`Dire1 LA* código LC* <nombre_int1> PC* => Var { int } edad ; `

Reporte Asignación de valor

`<nombre_int1> SI* <numero>  PC* => edad = 25;`

Reporte Operaciones

`Dire1 LA* código LC* <nombre_int2> SI* <nombre_var1> SM* <numero>  PC* => Var { int } resultado = edad + 5;`


* ****
* ### Declaración de una variable tipo FLOAT

Reporte Declaración 

`Dire1 LA* nombre LC* <nombre_float1> PC* => Var { float } altura ;`

Reporte Asignación de Valor
 
`<nombre_float1> SI* <numero>  PC* => altura = 1.75;`

Reporte Operaciones

`Dire1 LA* nombre LC* <nombre_float2> SI*  <nombre_float1> SP* <numero> PC* =>  Var { float } nuevo_valor = altura * 2;`

* ****
* ### Declaración de una variable tipo DOUBLE

Reporte Declaración de variable

`Dire1 LA* ingenieria LC* <nombre_double1> PC* => Var { double } pi ;`

Reporte Asignación de Valor
 
`<nombre_db1> SI* <numero> PC* => pi = 3.14159;`

Reporte Operaciones

`Dire1 LA* ingenieria LC* <nombre_double2> SI* <nombre_double1> SP* <numero> SP* <numero> PC* =>  Var { double } area = pi * 3 * 4;`

* ****
* ### Declaración de una variable tipo CHAR

Reporte Declaración de variable

`Dire1 LA* carnet LC* <nombre_char1> PC* => Var { char } inicial ;`

Reporte Asignación de Valor
 
`<nombre_char1> SI* CS* <valor_alfanum> CS* PC* => inicial = 'A';`

Reporte Operaciones

`Dire1 LA* carnet LC* <nombre_char2> SI* <nombre_char1> SM* <numero> PC* =>  Var { char } siguiente = inicial + 1;`

* ****
* ### Declaración de una variable tipo BOOL

Reporte Declaración de variable

`Dire1 LA* alumno LC* <nombre_bool1> PC* => Var { bool } es_mayor_edad ;`

Reporte Asignación de Valor
 
`<nombre_bool1> SI* mora PC* => es_mayor_edad = true;`

Reporte Operaciones

`Dire1 LA* alumno LC* <nombre_bool2> SI* AP* <nombre_bool1> MYQ* SI* <numero> CP* PC* =>  Var { bool } puede_votar = (edad >= 18);`

* ****
* ### Declaración de una variable tipo STRING 

Reporte Declaración de variable

`Dire1 LA* lenguaje LC* <nombre_string1> PC* => Var {string} nombre;`

Reporte Asignación de Valor
 
`<nombre_string1> SI* SC* <nombre/caract> SC* PC* => nombre = "MarGCode";`

Reporte Operaciones

`Dire1 LA* lenguaje LC* <nombre_string2> SI* SC* <caract> SC* SM* <nombre_string1> PC* =>  Var { string } saludo = "Hola, " + nombre;`


***

# Clases, Atributos e Instancias

***

***Las clases** son una clase es un modelo o plantilla para crear objetos. definen los atributos y métodos que los objetos de esa clase tendrán.*

***Los atributos** son variables que pertenecen a una clase. Representan las características o propiedades de los objetos de esa clase.*

***Los constructores** son un método especial de una clase que se llama automáticamente cuando se crea un objeto de esa clase. Se utiliza para inicializar los atributos de los objetos.*

***Una instancia** es un objeto específico creado a partir de una clase. Cada instancia tiene sus propios valores para los atributos de la clase y puede llamar a los métodos definidos en esa clase.*


***


* ### Declaracion de una Clase

Ejemplo de declaracion de una clase: 

Reporte Definición de una clase

`graduacion LA* alumno LC* <nombre_de_clase> => Public { bool } miClase`

Reporte Atributo privado            

`LA* privado DP*                         => { private:`

`lenguaje <nombre_de_atributo> PC* LC*   => String miAtributo; }`

Aqui definimos una clase llamada `"miClase"` con el atributo public booleano , y luego se declarar un atributo privado de tipo String que en este caso es miAtributo. 

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/13c0297f-ef7e-4156-bb35-0e862e7f8b40)



