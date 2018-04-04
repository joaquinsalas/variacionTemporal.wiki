
# Variación Temporal de Características de la Capa Vegetal usando Vehículos Aéreos no Tripulados

| Othón González  | Mariano Lizarraga  | Joaquín Salas |
| ------------- | ------------- |------------- |
| IPN  | MathWorks  |IPN|


Instituto Politécnico Nacional, CICATA Querétaro, Cerro Blanco 141, Colinas del Cimatario, Querétaro, CP 76090, _salas@ieee.org_

Las termografías son una fuente de información rica y rápida, valiosa en tareas de agricultura de precisión, como la evaluación del estrés de los cultivos, el análisis de enfermedades de las plantas y la evaluación de la humedad del suelo. Tradicionalmente, los practicantes obtienen la temperatura del suelo _in-situ_ o usan satélites y otros métodos aerotransportados, que son costosos y tienen baja resolución espacial y temporal. En este informe, presentamos un método para el seguimiento a corto plazo de la variación temporal de la radiancia térmica con el uso de un sistema aéreo no tripulado (UAS). En nuestro enfoque, retro-proyectamos la reconstrucción espacial obtenida con la estructura del movimiento (SfM) para estimar la radiación térmica correspondiente a las estructuras tridimensionales. Luego, registramos los ortomosaicos resultantes usando un esquema piramidal. Usamos la primera nube de puntos como referencia fija a medida que nuevos ortomosaicos están disponibles. Finalmente, estimamos la dinámica de la radiación térmica usando la diferencia de las medidas de intensidad entre los ortomosaicos registradas.



## Introducción


Existe un amplio espectro de aplicaciones donde se puede explotar el uso de un Sistema Aéreo No Tripulado (UAS). Estas incluyen tareas tales como fotografía aérea, topografía, inspección de tuberías, monitoreo del tráfico urbano, incendios forestales o la evaluación general de incendios, observaciones de hábitats naturales, operaciones de búsqueda y rescate, entrega remota de paquetes, estimación de exhalaciones, y muestreo de gases volcánicos, por nombrar solo algunos.
Debido a los beneficios potenciales, hay esfuerzos importantes en curso para aplicar los datos generados por UAS hacia lo que se conoce como _agricultura de precisión_.

![sistema](images/systemGood.jpg?raw=true "Sistema Implementado")

En este proyecto, hemos desarrollado un sistema basado en un UAS para obtener la evolución de la radiancia térmico del suelo.  Nuestra contribución es que, hasta donde sabemos, el nuestro es la primera vez que se reporta un flujo de trabajo completo que utilizando un UAS pueda obtener la dinámica de la radiación térmica del suelo. Al usar un conjunto de imágenes capturadas con una cámara térmica, estimamos los parámetros relacionados con el movimiento de la cámara y la estructura de la escena. Luego, usando una aproximación de la posición de un punto particular  en la escena, estimamos su radiación térmica. Los valores de radiancia se incorporan a la nube de puntos y se utilizan para generar un ortomosaico. Después de su registro, la diferencia entre un ortomosaico fijo, utilizado como referencia, y un ortomosaico actual se utiliza para caracterizar la dinámica de radiancia.

 ![falcon](images/falcon.jpg?raw=true "UAV Falcon usado en el proyecto")


 ![Mision](images/mission.jpg?raw=true "Misión alrededor de un campo de cultivo")


## Objetivo

Nuestro objetivo es instaurar un nuevo proceso mediante el cual se puede obtener un estimado de la variación temporal de diversos indicadores de la misma área espacial, en particular aplicado a la caracterizacion de la capa vegetal, con mediciones que provienen de observaciones realizadas con pequeñas UAS eléctricos.

## Métodos y Materiales


* **Medición de la radiancia. ** Medimos la luminosidad mediante la retroproyección de los puntos de escena tridimensionales a sus valores de intensidad en las imágenes correspondientes.
** **Obtener estructura a partir de movimiento. Realizar un proceso de estructura a partir de movimiento (SfM) utilizando la correspondencia entre puntos a través de la secuencia. 

** **Calcular la retroproyección.** El pixel representado por un punto en la escena para una cierta imagen resulta de rotar su diferencia con la traslación de la cámara para su posición para esa imagen. 

** **Intensidad de un punto en la escena.** Finalmente, el valor de intensidad de la radiancia para un cierto punto en la escena resulta de tomar en cuenta todas aquellas imágenes en las que fue visualizado.  

* **Inercia de la Radiancia.** La evolución de la radiancia nos permite diferenciar entre diferentes porciones de la capa vegetal.  Usamos el primer ortomosaico obtenido como referencia fija. 

** **Registro de Ortomosaicos.** El sistema de referencia bajo el cual se expresan los ortomosaicos tiene incertidumbre posicional. 
 


[Sobre vuelo en la Estacada. Reconstrucción usando imágenes tomadas con cámara térmica](https://youtu.be/a9CtrBBF1-s)


* **Medición de la radiancia**. Medimos la luminosidad mediante la retroproyección de los puntos de escena tridimensionales a sus valores de intensidad en las imágenes correspondientes.

* **Registro de Ortomosaicos**. El sistema de referencia bajo el cual se expresan los ortomosaicos tiene incertidumbre posicional. Esta incertidumbre se debe a factores tales como el ruido en la medición del geo-posicionamiento y las distorsiones ópticas asociadas con las lentes de la cámara. La geo-referenciación con GPS regular crea una incertidumbre que está entre cinco y diez metros de desplazamiento. Mientras tanto, la distorsión de la lente crea artefactos en la reconstrucción,  por ejemplo, crea un {\it efecto domo} en superficies planas.

![](images/reg01-0C.jpg "Registro")


 

|   |  |
| ------------- | ------------- |
| ![](images/cont_01_02.jpg "01-02")  | ![](images/cont_01_03.jpg "01-03")  |
| ![](images/cont_01_04.jpg "01-04")  | ![](images/cont_01_05.jpg "01-05")  |
| ![](images/cont_01_06.jpg "01-06")   |  ![](images/cont_01_07.jpg "01-07")  |








