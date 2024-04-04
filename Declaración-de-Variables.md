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

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/540f08a8-391c-41dc-bce4-5c2172ad5a25)



***


# Impresión de Mensaje En Consola

Reporte Impresión de un mensaje a consola

`titulo SC* Hola, mundo! SC* PC*   =>  Printf "Hola, Mundo!";`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/01ec0a65-4202-4f01-8b8e-1e3ba1f6cb16)


***


# Ciclos

## Ciclo For
Reporte ciclo for para imprimir los números del 1 al 10

`Código main AP* CP* LA*`

`Código i PC*`

`Reporte ciclo for para imprimir los números del 1 al 10`

`asignacion AP* i SI* 1 PC* i nim 10 PC* I MP* CP* LA*`

`titulo AP* <imprime resultado> C* i CP* PC*`

`LC*`

`grado 0 PC*`

`LC*`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/e3a0c85c-1940-40cf-b36c-156ac91fad36)

