Parallel image processing applying grayscale filter, vertical axis reflection, and blur filter.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030161302531.bmp)

Variable declarations

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030161401357.bmp)
Creation of the 10 input and output images, with timer start.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030161500778.bmp)
Sending each image in parallel to the filtro_bn method.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030161601800.bmp)
Final part of the Main, with second time capture, and total measurement from start to finish.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030161712905.bmp)
Initialization of the filtro_bn method with all the variables it uses, assignment of height and width for any image, in addition to the creation of 3 pointers using malloc that will serve us for processing at each stage, transformation to grayscale, image rotation and blurring filter, the advantage that dynamic memory management offers us is being able to have an easy handling of the variables within the allocated space, thus avoiding memory shifts or errors when processing images.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030161925706.bmp)
Image segmented in 4, of which each part is sent in parallel to the filtro_bn1 method to make the modifications to the images, the variable seccion_alto contains the equivalent of a quarter of the height of the original image, after this, within each section we send as parameters the lower limit and the upper limit, which will help each section identify the image fragment to process.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030162112346.bmp)
Close each image and release the pointers.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030162201374.bmp)
Initialization of the filtro_bn1 method, with the declaration of all the variables used to make the modifications to the images, this function is in charge of processing the image in the specified fragment.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030162302421.bmp)
For loop that converts our color image to grayscale.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030162355600.bmp)
For loop that reflects our image on the vertical axis.

![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030162450474.bmp)
End of filtro_bn1 method, and application of the “blurring” filter to our image.

# Schedule

(All the code remains the same, except for the For loops, to change to grayscale, to reflect, and to apply the blur filter.)
For loops look like this:

For cycle to convert our image to grayscale (With Schedule method)
![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030163231201.bmp)

For cycle to make the reflection of our image (With Schedule method)
![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030163255269.bmp)

For cycle to apply the blur filter to our image (With Schedule method)
![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030163308541.bmp)

# RESULTS:
![](https://raw.githubusercontent.com/RixFlores/Multiprocesadores/master/capture_20201030174026011.bmp)










