Este es un repositorio en el cual incluiremos algunas prácticas y ejercicios que se llevarán a cabo en el curso de "Multiprocesadores", en el cual programaremos procesos en paralelo haciendo uso de los distintos threads tanto físicos como virtuales de nuestro procesador, para comprender cómo es que funciona el mismo, y así poder generar un rendimiento óptimo al dividir las tareas de forma eficiente para que se completen en el menos tiempo posible y con la mejor eficiencia del procesador.

Para llevar a cabo la programación en paralelo, necesitaremos una herramienta que se llama Openmp.
![](https://www.google.com/search?q=openmp&safe=active&client=firefox-b-d&sxsrf=ALeKk03DaNLIz8Rrk_LQncTBJdFWnKqCBQ:1601104647055&source=lnms&tbm=isch&sa=X&ved=2ahUKEwi_iPHNo4bsAhXPW80KHdjVBSwQ_AUoAnoECBYQBA&biw=1536&bih=750&dpr=1.25#imgrc=GL3q1XUgbm_oJM&imgdii=2pqNz7IxXVq5PM)

    Obtener MinGW - Descargar y agarrar lo que necesita para obtener el compilador gcc básico y el Pakage g ++ (es realmente fácil que hacer). Siempre puede ejecutar g++ -v para asegurarse de que esté en funcionamiento
    Ejecutar mingw-get upgrade --recursive "gcc<4.7.*" "gcc-g++<4.7.*" Esta es la parte "Divertida". Debido a que en este momento no había biblioteca libgomp apoyado en su 4.9. * La versión de mi gcc no era capaz de reconocer <omp.h> la última versión 4.7.2 apoyo fue así que con esto que finalmente fue capaz de ejecutar mi OpenMP

para compilar plazo g++ -fopenmp myOpenMPFile.cpp -o myOpenMP y lo hará todo el trabajo a partir de ahí

gcc -fopenmp myOpenMPFile.cpp -o myOpenMP también trabajará para el código C
