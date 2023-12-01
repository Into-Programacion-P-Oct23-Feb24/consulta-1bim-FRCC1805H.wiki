#   Consulta 1 
## Ingreso de datos por teclado en python 
### Entrada o lectura de datos en Python
Leer datos por teclado en Python se hace usando la función input(). Esta función generará una interrupción en el programa, esperando por una entrada. Dicha entrada, se entiende completada una vez el usuario presiona "enter" para confirmar los datos ingresados.
### Lectura de datos en Python
La función print() en Python es una función incorporada que se utiliza para mostrar mensajes en la pantalla. Es muy útil cuando se desea mostrar el resultado de una operación o simplemente para imprimir un mensaje para el usuario.
### Lectura números en Python, usando input(), int() y float()
1. De forma predeterminada, la función input() convierte la entrada en una cadena, aunque escribamos un número. Si intentamos hacer operaciones, se producirá un error.
2. Si se quiere que Python interprete la entrada como un número entero, se debe utilizar la función int()
3. De la misma manera, para que Python interprete la entrada como un número decimal, reales, se debe utilizar la función float()
4. Pero si el usuario no escribe un número, las funciones int() o float() producirán un error.
# Consulta 2
## Condicionales y ciclos en Phython
### La condicion IF en Python 
Para comprender mejor cómo funciona el condicional if, una muy buena forma es partiendo de un ejemplo. Supongamos que queremos verificar si el resultado de una suma ingresada por el usuario es correcto o no. Para este ejemplo, el condicional if, es el encargado de verificar si el resultado ingresado corresponde o no a la respuesta correcta de la suma. El condicional if, funciona verificando la condición ingresada y de acuerdo a su valor de verdad (falso o verdadero) lleva a cabo o no una serie de instrucciones.
### La condición IF , Else en Python
Es posible que no solo queramos hacer algo si una determinada condición se cumple, sino que además queramos hacer algo de lo contrario. Es aquí donde entra la cláusula else. La parte del if se comporta de la manera que ya hemos explicado, con la diferencia que si esa condición no se cumple, se ejecutará el código presente dentro del else. Nótese que ambos bloque de código son excluyentes, se entra o en uno o en otro, pero nunca se ejecutarán los dos.
### Operador ternario en Python
El operador ternario o ternary operator es una herramienta muy potente que muchos lenguajes de programación tienen. En Python es un poco distinto a lo que sería en C, pero el concepto es el mismo. Se trata de una cláusula if, else que se define en una sola línea y puede ser usado por ejemplo, dentro de un print().
## Sentencia SWITCH en Python
El switch es una herramienta que nos permite ejecutar diferentes secciones de código dependiendo de una condición. Su funcionalidad es similar a usar varios [if](https://ellibrodepython.com/if-python), pero por desgracia Python no tiene un switch propiamente dicho. Sin embargo, hay formas de simular su comportamiento que te explicamos a continuación.
Ya sabemos que el uso del [if](https://ellibrodepython.com/if-python) junto con else y elif nos permite ejecutar un código determinado dependiendo de una condicion.
Una de las principales diferencias, es que usando if con elif, no todos los bloques tienen el mismo tiempo de acceso. Todas las condiciones van siendo evaluadas hasta que se cumple y se sale. Imaginemos que tenemos 100 condiciones.
Si es 1: Se evalúa el primer if, y como se cumple la condición se ejecuta y se sale.
Si es 70: Se va evaluando cada condición, hasta llegar al 70. Es decir, tienen que evaluarse 70 condiciones.
## Bucles en Python 
[En Python](https://datascientest.com/es/como-generar-un-wordcloud-con-python), los bucles se utilizan para repetir varias veces la ejecución de una parte de un programa.

Hay dos tipos de bucles:

* Los bucles for : Cuando se sabe de antemano cuántas veces se va a repetir el programa
* Los bucles While : Cuando no se conoce de antemano el número de repeticiones del programa
###  Ciclo WHILE
Los ciclos while son también una estructura cíclica, que nos permite ejecutar una o varias líneas de código de manera repetitiva sin necesidad de tener un valor inicial e incluso a veces sin siquiera conocer cuando se va a dar el valor final que esperamos, los ciclos while, no dependen directamente de valores numéricos, sino de valores booleanos, es decir su ejecución depende del valor de verdad de una condición dada, verdadera o falso, nada más. De este modo los ciclos while, son mucho más efectivos para condiciones indeterminadas, que no conocemos cuando se van a dar a diferencia de los ciclos for, con los cuales se debe tener claro un principio, un final y un tamaño de paso.
* La palabra “break” para salir del bucle infinito.
* Mostrar caracteres especiales como la doble comilla utilizamos el prefijo “\”  prevenir errores al momento de ejecutar el algoritmo.












