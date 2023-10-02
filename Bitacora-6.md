  Durante el desafío de esta semana, la capacitación se realizo acerca de la autonomía, específicamente, la autonomía para vehículos autónomos; aprendimos acerca de los tipos de autonomía, los diferentes niveles de este y como se diferencian entre sí. Luego de esto, se nos propuso el siguiente desafío: Implementar un sistema de autonomía paralela de nivel 3. 
 Para ello: 
 1. Encendimos el Duckiebot. 

 2. Realizamos una copia del archivo joy_challenge.py 

 3. Modificamos el archivo para agregar un nodo nuevo, el cual se suscribió a dos tópicos (la posición del pato y los mensajes publicados del joystick) y publicaba en un tercero (del cual publicaba la información en las ruedas de nuestro robot). Nuestra idea como equipo fue: que al momento de que la cámara detectara un objeto, dependiendo de la distancia a la que se encontraba, el joystick podía mover o no al robot. Cuando el objeto estuviese a una distancia menor a 250, el joystick se desactivaba y solo se podía rotar el robot; de esta manera, el robot solo podía avanzar si el objeto (en este caso el pato) no estuviese a la vista. 

A pesar de que teníamos la idea clara, y trabajamos durante toda la sesión, no alcanzamos a terminar el objetivo. Esto se debió principalmente a que nuestro código fallaba y el joystick no respondía, independiente de la distancia a la que se encontraba el objeto detectado. 
Para concluir, durante el desarrollo de esta sesión trabajamos para implementar un sistema de autonomía para nuestro Duckiebot, siguiendo las definiciones entregadas en clase, y a pesar de no terminar con el objetivo planteado para la sesión, los conocimientos acerca de los niveles de autonomía nos servirán para continuar con el proceso de automatización de Duckietown 