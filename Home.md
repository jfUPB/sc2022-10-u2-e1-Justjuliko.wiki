# * Justificación del Examen 2

***
Para resolver la primera función "**getArray**" tuve que crear dos entradas, una para el tamaño y otra para la entrada de datos, esto lo hice con el fgets para que quedara en un arreglo de caracteres, para luego convertir esos datos en integer haciendo uso de sscanf.
Ademas, haciendo uso del malloc alojé los datos en la memoria dinámica (el HEAP).

***
Para la segunda función "**arrayCommon**" ya fue un poco mas complicado, al principio no sabia muy bien como hacer para darle un valor al tamaño del arrOut, a lo que al final llegué comparando los dos arreglos y cogiendo el size mas grande, si eran iguales simplemente usaba el del arrIn2.
Luego comparé cada dato haciendo uso de un contador que iba leyendo cada dato y guardándolo, así, si en algún momento el dato del contador coincidía con el del otro arreglo, se mandaría ese dato al arrOut.