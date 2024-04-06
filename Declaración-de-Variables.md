
# Declaración de Variables:

*La declaración de variables nos permite reservar un espacio en la memoria para poder guardar o almacenar los datos que nosotros le asignemos y así poder usarlos en un programa.*

***

* Para conocer la referencia del leguaje visita [Referencia del lenguaje](https://github.com/ejuarez83/Compiladores/wiki/Definicion-del-lenguaje)

***

* ### Declaración de una variable tipo INT

`codigo <nombre_variable> PC* => int miEntero;`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/0aacad67-817a-46af-89f2-d18ec44db052)


* ****

* ### Declaración de una variable tipo FLOAT

`nombre <nombre_variable> PC* => float miFloat;`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/5ad0825c-013a-4955-9afd-1cfc954a1442)

* ****
* ### Declaración de una variable tipo DOUBLE

`ingenieria <nombre_variable> PC* => double miDouble;`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/94538502-30d9-4f0b-843f-16f15108b38a)

* ****
* ### Declaración de una variable tipo CHAR

`carnet <nombre_variable> PC* => char miCaract;`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/500d4ecd-11c4-4278-8a99-cd7b36deaa22)

* ****
* ### Declaración de una variable tipo BOOL

`alumno <nombre_variable> PC* => bool miBooleano;`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/02c57e59-c2a1-4cef-9e21-d6ed122b4a87)

* ****
* ### Declaración de una variable tipo STRING 

`lenguaje <nombre_variable> PC* => int miString;`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/6fd5d1b0-510c-4dfb-a621-7284963c97ab)


***
## Uso de tipo de variables en un ejemplo

`Código inge AP* CP* LA*`

`código entero SI* 10 PC*`

`nombre flotante SI* 3.14f PC*`

`ingenieria doble SI* 2.71828 PC*`

`carnet caracter SI* CS* A CS* PC*`

`alumno booleano SI* mora PC*`

`lenguaje cadena SI* SC* Hola, mundo! SC* PC*`
    
`titulo AP* SC* Entero: <imprime valore int> SC* C* entero CP* PC*`

`titulo AP* SC* Flotante: <imprime valore int> SC* C* flotante CP* PC*`

`titulo AP* SC* Doble: <imprime valore int> SC* C* doble CP* PC*`

`titulo AP* SC* Caracter: <imprime valore int> SC* C* carácter CP* PC*`

`titulo AP* SC* Booleano: <imprime valore int> SC* C* booleano CP* PC*`

`titulo AP* SC* Cadena: SC* <imprime valore int> SC* C* Hola, mundo! CP* PC*`

`grado 0 PC*`

`LC*`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/9c29b83d-2bab-46ba-85ba-d1301c8282ae)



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

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/ee76f955-d2d5-4655-bb14-fc0e4800cc05)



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

`falta DP*`

`titulo AP* SC* No es ninguna de las frutas conocidas SC* CP* PC*`

`LC*`

`grado 0 PC*`

`LC*`

![image](https://github.com/ejuarez83/Compiladores/assets/163564619/bd04f25d-db5f-4696-918b-01f23555ccb1)

***

# Alcance de Variables

***

El alcance de una variable se refiere a la parte del código donde esa variable es válida y puede ser utilizada, especifica dónde y cuándo una variable puede ser referenciada en un programa.

* ### Ejemplo


`reporte Declaración de variable global 'aula'`

`dire1 campus aula aula SI* AP*** 10 SM*** 10CP*`

`reporte Función que muestra el alcance de variables`

`laboratorio sede alcanceVariableAP***CP* AC*`

`    reporte Declaración de variable local 'grado'`

`    dire1 grado grado grado SI* AP*** 5 SM*** 5CP*`

`    reporte Imprimir el valor de 'grado' dentro de la función`

`    titulo SC* grado SC*`

`LC*`

`inge aula ordinario AP***CP* AC*`

`    reporte Declaración de variable local 'grado'`

`    dire1 grado grado grado SI* AP*** 3 SM*** 3CP*`

`    reporte Imprimir el valor de 'grado' dentro de la función inge`

`    titulo SC* grado SC*`

`    reporte Llamar a la función 'alcanceVariable' para mostrar el alcance de la variable local 'grado'`

`    creditos sede alcanceVariable AP***CP*`

`    reporte Imprimir el valor de la variable global 'aula'`

`    Titulo SC* aula SC*`

`LC*`


![image](https://github.com/ejuarez83/Compiladores/assets/163683488/1a022821-0589-44fe-8fa4-35201d4a7d97)


***

# Métodos y Parámetros

***

Los métodos se utilizan para encapsular la lógica de procesamiento y manipulación de datos dentro de un objeto, lo que ayuda a organizar y modularizar el código de manera efectiva.

Los parámetros permiten que las funciones sean más flexibles y reutilizables al permitir que diferentes valores se pasen a la misma función.

* ### Ejemplo

`dire1 clase Rectangulo Rectangulo clase tesis LA*`

`graduacionDP*`

`ordinario metodo nombre calcularAreaAP**nombre baseC* nombre alturaCP* LA*`

`graduacion base SP* altura SI* SM* base SM* altura CP*`

`LC*`

`ordinario metodo nombre calcularPerimetroAP*nombre baseC* nombre alturaCP* LA*`

`graduacion 2 SM* AP* base SM* altura CP* CP*`

`LC*`

`LC*`

`inge ingreso ordinarioAP*CP* LA*`

`Rectangulo rect; dire1 base base base SI* AP* 5 SM* 5CP* dire1 altura altura altura `SI* AP* 3 SM* 3CP*`

`creditos titulo rect calcularAreaAP*baseC* alturaCP* creditos titulo rect` 

`calcularPerimetroAP*baseC* alturaCP*`

`LC*`

![image](https://github.com/ejuarez83/Compiladores/assets/163683488/1fd00e70-1eb0-4c52-a590-75fcf663c942)

***

# Enumeraciones

***
También conocida como enum,es un tipo de dato que permite definir un conjunto de constantes con nombres simbólicos, son útiles para definir un conjunto limitado de valores que están relacionados de alguna manera. Por ejemplo, se podría usar una enumeración para representar los días de la semana, los meses del año, los estados civiles, etc.

* ### Ejemplo

`graduacion dire1 enum DiasSemana LA*`

`LunesC*`

`MartesC*`

`MiércolesC*`

`JuevesC*`

`ViernesC*`

`SábadoC*`

`Domingo`

`LC*`

`inge ingreso ordinarioAP*CP* LA*`

`DiasSemana dia SI* Martes`

`creditos titulo SC*El día de la semana esDP* SC* dia`

`LC*`

![image](https://github.com/ejuarez83/Compiladores/assets/163683488/52945ab2-ff8a-4628-aec9-5852f26f1cba)
