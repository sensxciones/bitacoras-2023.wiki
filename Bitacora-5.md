* **Mencionar las actividades realizadas respecto al curso y el desafío semanal** 

  Durante esta sesión, fueron propuestos tres desafíos: estimar la distancia del robot al objeto detectado, mejorar el detector para otros tipos de objeto y calibrar la cámara del robot. 

Para lograr esto, primero nos conectamos al Duckiebot. Luego, realizamos un pull desde github para empezar a modificar el archivo ..., el cual detecta los objetos en frente de la cámara. En este caso, buscamos dentro de las calibraciones antiguas del robot la distancia focal de la cámara, para así modificar el template y hacer que el programa imprimiría la distancia estimada a la que se encuentra el objeto detectado. Esta variable se obtuvo a partir de la razón (concepto de geometría visto durante la capacitación) pixeles/distancia focal = altura objeto/distancia estimada, en donde ya teníamos los valores de las 3 variables.
Después de varios intentos, la consola nos entrego los valores que esperábamos
Luego, para proceder al segundo desafío, ingresamos nuevas variables al archivo, para así definir un nuevo color para detectar (como equipo, decidimos intentar la detección del color verde). Para ello, primero investigamos los valores correspondientes a verde en HSV, para así ingresarlos en las variables ... y ... , las cuales le indican a la cámara los valores inferiores y superiores en los que detectar el color. Luego de esto, utilizamos el mismo código anterior para programar la detección del color. 
  Para lograr todos los objetivos, utilizamos varios de los conceptos vistos durante la capacitación, principalmente la razón utilizada para determinar la distancia de los objetos detectados. 
 
  A pesar de los avances realizados en esta sesión, nos faltó completar el último desafío planteado. La razón de esto fue principalmente por temas de tiempo, ya que tuvimos problemas al principio de la sesión para conectarnos con nuestro robot, ya que no pudimos utilizar el pc que utilizamos 

* **¿Qué aprendizajes obtuviste al realizar el desafío?** 
  Aprendimos a calibrar y programar la cámara de nuestro robot para realizar detección y estimación de la distancia de diferentes tipos de objetos. 

  