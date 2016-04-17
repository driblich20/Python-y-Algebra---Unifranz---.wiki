# Hola Mundo!
Primeramente Python es un lenguaje **interpretado**, a diferencia de los lenguajes tradicionales (Java, C, C++) que compilaban el codigo para poder correrlo, Python ejecuta cada línea de codigo mientras lo corre simultáneamente.
Un programa de Python es llamado **script**.

Para ejecutar un codigo de Python seguiremos los siguientes pasos:
- Instalar Python 2.7.11 (https://www.python.org/downloads/).
- Abrir IDLE (Python GUI), que es el ambiente de desarrollo integrado.
- Aparecera una pantalla como esta: 

![](http://www.w3resource.com/python/images/python-shell.png)

- Escribir `print "Hola Mundo"` y apretar Enter
- Debajo aparecera en letras azules las palabras Hola Mundo.

Como se observa es muy sencillo imprimir información mediante la función de Python `print` seguido de comillas dobles o simples y dentro de estas el texto que se desee mostrar.

# Palabras reservadas
Las palabras que usa exclusivamente Python para realizar alguna accion son: 
* and	
* exec	
* not
* assert	
* finally	
* or
* break	
* for	
* pass
* class	
* from	
* print
* continue	
* global	
* raise
* def	
* if	
* return
* del	
* import	
* try
* elif	
* in	
* while
* else	
* is	
* with
* except	
* lambda	
* yield
Estas palabras siempre estan escritas en letras minusculas.
Dichas palabras no se pueden utilizar como nombres de variables, funciones o clases, pues producira un error.

# Sangria
Python no hace el uso de llaves para delimitar un bloque de código, en lugar de eso utiliza un sistema de **sangria**, los bloques de codigo se asocian mediante lineas de sangria al empezar el codigo interior por ejemplo:

`if 4 > 3:`

        print "4 es mayor"

`else:`

        print "3 no es mayor a 4"

Se observa que las lineas de codigo para imprimir dentro del condicional `if` estan con lineas de sangria, aunque la cantidad de espacios para la sangria es variable, el codigo dentro de un bloque deben estar a la misma altura, por ejemplo este codigo produciria un error:

`if True`:

        print "Answer"

        print "True"

`else`:

        print "Answer"
 
    `print "False"`

# Citacion 
Python acepta comillas simples (') o comillas dobles (") o triples (''' o """), las triples se usan para marcar un espacio grande de texto, por ejemplo:

`palabra = "hola"`

`otra = 'Como estas'`

`parrafo = """ Este es un texto largo asignado a la variable parrafo, se hace el uso de comillas triples para denotar un texto largooooooooooooooo"""` 

# Comentarios en Python
La documentacion es fundamental a la hora de realizar un software pues nos ayuda a entender en nuestras propias palabras que hace un codigo especifico en alguna parte, pues en consecuencia de comentar adecuadamente el codigo, se tiene el riesgo de olvidar que hace cierta parte del codigo, teniendo que leerlo y volver a entenderlo, ademas que si alguien modifica el codigo, le sera dificultoso tener que enteder por si solo el codigo nuevamente.
Los comentarios son textos que Python no reconoce como codigo, por lo que al ejecutarse o interpretarse al leer cada linea, si encuentra un comentario no lo tomara en cuenta y continuara, los comentarios son denotados mediante el simbolo de numeral **#** y tambien mediante triple comilla, por ejemplo:

 `nombre_usuario = "Pepe" # Esta es la variable que almacena el nombre del usuario`

 `# Este codigo no es reconocido por Python` 

`""" Este es un comentario largo que no podria entrar en una linea sola, por lo que habria que poner varios numerales, o de manera mas sencilla incluir todos en uno mediante las comillas triples """`
 