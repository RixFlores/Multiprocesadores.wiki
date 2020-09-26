En este caso vamos a programar una multiplicación de matrices utilizando hilos, y midiendo el tiempo de ejecución que tarda la matriz en ser multiplicada por una constante.

Primero necesitamos incluir nuestras librerías, <stdio.h> y "omp.h" y definir nuestro número de hilos.

Después vamos a declarar todas las matrices y variables que usaremos, así como el documento .Txt en el cual vamos a guardar los resultados de nuestra multiplicación.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/mm1.bmp)

Después vamos a llenar las matrices A y B que van a multiplicarse para darnos la matriz C, en este caso las llenaremos con números del 0 al 99.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/mm2.bmp)

Una vez hecho esto, crearemos 3 ciclos for anindados en los cuales vamos a ir guardando la matriz C que se conforma de fila x columna de la matriz A y B.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/mm3.bmp)

Una vez que hayamos terminado eso, vamos a tomar la primer medición de tiempo, y crearemos nuestro #pragma omp parallel que ejecutara en cada hilo de forma paralela todo lo que contenga esa sección, y en este caso es un #pragma omp for, que va a ejecutar 2 ciclos for anidados, cuyo propósito es multiplicar cada elemento de la matriz C x 65, y del mismo modo irlo almacenando en el archivo.Txt que creamos al inicio de nuestro programa.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/mm4.bmp)

Una vez finalizada la ejecución de nuestros ciclos for anidados, vamos a tomar el segundo tiempo, y vamos a restar ambos para obtener el tiempo que le tomó a nuestro procesador generar la multiplicación de la matriz C por la constante 65, y por último cerramos el documento .Txt y obtenemos los resultados.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/mm5.bmp)

Resultados:

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/mm6.bmp)

Tiempo de ejecución: 

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/mm7.bmp)





