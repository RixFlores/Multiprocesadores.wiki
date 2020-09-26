En esta práctica vamos a cambiar el color de una imagen alterando pixel por pixel, y debemos considerar que toda imagen a color esta compuesta por una mezcla de RGB, Red, Blue y Green, por lo que cada pixel involucra 3 partes, una por cada color, en sus debidos porcentajes.

Una vez considerado esto, explicaremos el código que ejecutamos para conseguir este cambio de colores: 

Primero declaramos en la parte superior todas nuestras librerías, incluida "omp.h", ya que vamos a paralelizar nuestras tareas. 
Tomamos una imagen para poder llevar a cabo nuestro código