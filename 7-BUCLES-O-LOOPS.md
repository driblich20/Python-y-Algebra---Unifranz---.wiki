Por lo general se requiere que las declaraciones sean ejecutadas de manera secuencial, eso significa que deben seguir un orden, en la programacion es muy usual que se repita un bloque de codigo durante un cierto numero de veces.

Los bucles proporcionan la opcion de repetir un bloque o varios bloques de codigo durante una cierta cantidad de veces.

El diagrama para representar este tipo de declaracion es:

![](http://www.javaya.com.ar/imagentema/foto044.jpg)

En Python existen dos tipos de declaraciones de bucles primarias:

* Los bucles "while"
* Los bucles "for"

## Bucles WHILE (Mientras)

La declaracion del bucle **while** en Python, ejecuta repetidamente un bloque de codigo, mientras la condicion que sea evaluada sea Verdadera (True), y su notacion en Python es:
 
`while expresion:`

             `declaraciones de codigo`

Donde:

expresion: Condicion booleana a ser evaluada, si esta condicion es Verdadera (True), ejecutara las "declaraciones de codigo", en el momento que se vuelva falsa (False), el bucle termina, y sigue con la siguiente linea del codigo fuera del bucle.

**OJO: El bucle debe terminar algun instante, pues sino sera un bucle infinito, y habra que interrumpir la ejecucion del programa, mediante Ctrl + C**

declaraciones de codigo: Operaciones a ser ejecutadas una cierta cantidad de veces.

## Bucles FOR

Los bucles FOR cumplen la funcion de iterar a una secuencia determinada, esta puede ser una **cadena de caracteres o una lista**, su sintaxis es la siguiente:

`for var_a_iterar in secuencia:`

               `declaraciones_de_codigo`


secuencia: Puede ser bien una **cadena de caracteres o una lista**, la var_a_iterar sera el primer elemento de la lista (empezando siempre desde el indice 0)

var_a_iterar: Es una variable que adquiere el primer valor de la secuencia, recorriendola hasta terminar.

