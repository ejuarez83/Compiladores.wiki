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

# Clases, Atributos, Constructores e Instancias

***

***Las clases** son una clase es un modelo o plantilla para crear objetos. definen los atributos y métodos que los objetos de esa clase tendrán.*

***Los atributos** son variables que pertenecen a una clase. Representan las características o propiedades de los objetos de esa clase.*

***Los constructores** son un método especial de una clase que se llama automáticamente cuando se crea un objeto de esa clase. Se utiliza para inicializar los atributos de los objetos.*

***Una instancia** es un objeto específico creado a partir de una clase. Cada instancia tiene sus propios valores para los atributos de la clase y puede llamar a los métodos definidos en esa clase.*


***


* ### Ejemplo

Reporte Definición de una clase
    graduación clase Fruta LA*
    Privado lenguaje nombre PC*
    Privado lenguaje color PC*
    Privado alumno madura PC*

    Reporte Constructor
    tesis Fruta AP* lenguaje nombre C* lenguaje color C* alumno madura CP*
    LA*
        diplomado P* nombre SI* nombre PC*
        diplomado P* color SI* color PC*
        diplomado P* madura SI* madura PC*
    LC*

    Reporte Método para obtener el nombre de la fruta
    graduacion lenguaje obtenerNombre AP* CP* LA*
        grado diplomado P* nombre PC*
    LC*

    reporte Método para obtener el color de la fruta
    graduacion lenguaje obtenerColor AP* CP* LA*
        grado diplomado P* color PC*
    LC*

    Reporte Método para verificar si la fruta está madura
    graduacion alumno estaMadura AP* CP* LA*
        grado diplomado P* madura PC*
    LC*
    LC*
    código campus AP* CP* LA*

    Reporte Crear instancias de diferentes frutas
    Fruta manzana SI* extraordinario Fruta AP* SC* Manzana SC* C* SC* Rojo SC* C* mora CP* PC*
    Fruta banana SI* extraordinario Fruta AP* SC* Banana SC* C* SC* Amarillo SC* C* tramite CP* PC*
    Fruta uva SI* extraordinario Fruta AP* SC* Uva SC* C* SC* Verde SC* C* mora CP* PC*

    Reporte Acceder a los atributos y métodos de las instancias
    titulo AP* SC* La <fruta> es de color <color> C* manzana P* obtenerNombre AP* CP* C* manzana P* obtenerColor AP* CP* CP* PC*
    titulo AP* SC* La <fruta> es de color <color> C* banana P* obtenerNombre AP* CP* C* banana P* obtenerColor AP* CP* CP* PC*
    titulo AP* SC* Las <frutas> son de color <color> C* uva P* obtenerNombre AP* CP* C* uva P* obtenerColor AP* CP* CP* PC*

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/336e5fe6-8f01-4efc-9c93-b42a9131c2f1)


***


# Impresión de Mensaje En Consola

Reporte Impresión de un mensaje a consola

`titulo SC* Hola, mundo! SC* PC*   =>  Printf "Hola, Mundo!";`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/ce165b83-4256-43e9-8496-9668468eff58)


***


# Ciclos

## Ciclo For
Reporte ciclo for para imprimir los números del 1 al 10

`Código inge AP* CP* LA*`

`Código i PC*`

`Reporte ciclo for para imprimir los números del 1 al 10`

`asignacion AP* i SI* 1 PC* i MEQ* 10 PC* i MP* CP* LA*`

`titulo AP* <imprime resultado> C* i CP* PC*`

`LC*`

`grado 0 PC*`

`LC*`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/1b890c20-d63c-471f-ae2a-668356e890c6)


***


## Ciclo While

`Código inge AP* CP* LA*`

`int i SI* 1 PC*`

`Reporte Ciclo while para imprimir los números del 1 al 10`

`carrera AP* i NIM* 10 CP* LA*`

`titulo AP* <imprime resultado> C* i CP* PC*`

`i MP* PC*`

`grado 0 PC*`

`LC*`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/edd4265d-0236-4306-aba6-afad07f15ad0)



***

## Ciclo Do-While

`Código inge AP* CP* LA*`

`retrasada carnet SP* frutas AC* CC* SI* LA* SC* manzana SC* C* SC* pera SC* C* SC* plátano SC* C* SC* uva SC* LC* PC*`

`Reporte Ciclo Do - while`

`titulo AP* SC* Ciclo do-while SC* CP* PC*`

`código i SI* 0 PC*`

`créditos LA*`

`titulo AP* C* <imprime resultados> C* frutas AC* i CC* CP* PC*`

`MP* I PC*`

`LC* carrera AP* i MEQ* 4 CP* PC*`

`grado 0 PC*`

`LC*`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/8bd7154c-fc2e-4b90-8dc7-5b1cb8e10122)


***

## Ciclo If

`Código inge AP* CP* LA*`

`código numero SI* 5 PC*`

`Reporte Ciclo if para verificar si el número es positivo`

`campus AP* <número> MYQ* 0 CP* LA*`

`titulo AP* SC* El número es positivo SC* CP* PC*`

`LC*`

`grado 0 PC*`

`LC*`


![image](https://github.com/ejuarez83/Compiladores/assets/163564619/b1d8b20c-8529-4d7b-9b15-394e572dbc8a)


***


## Ciclo If-Else

`Código inge AP* CP* LA*`

`código numero SI* -5 PC*`

`Reporte bloque if-else para verificar si el número es positivo o negativo`

`campus AP* <numero> MYQ* 0 CP* LA*`

`titulo AP* SC* El número es positivo SC* CP* PC*`

`LC* aula LA*`

`titulo AP* SC* El número es negativo o cero SC* CP* PC*`

`LC*`

`grado 0 PC*`

`LC*

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/199eb0e1-aeb8-41ec-ba8a-2f4850a4f107)


***


## Ciclo Switch

`Código inge AP* CP* LA*

`retrasada carnet SP* fruta SI* SC* plátano SC* PC*

`titulo AP* SC* Estructura de control switch SC* CP* PC*`

`ordinario AP* fruta AC* 0 CC* CP* LA*`

`caso CS* m CS* DP*`

`titulo AP* SC* Es una manzana SC* CP* PC*`

`descuento PC*`

`caso CS* p CS* DP*`

` titulo AP* SC* Es una pera SC* CP* PC*`

` descuento PC*`

`caso CS* s CS* DP*`

`titulo AP* SC* Es una sandia SC* CP* PC*`

`descuento PC*`

`default:`

`titulo AP* SC* No es ninguna de las frutas conocidas SC* CP* PC*`

`LC*`

`grado 0 PC*`

`LC*`


![image](https://github.com/ejuarez83/Compiladores/assets/163564619/a020cc65-8e3f-46cc-ad16-efd53f0f4ac1)


