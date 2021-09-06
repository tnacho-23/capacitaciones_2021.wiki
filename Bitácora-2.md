# Git y Movimiento del duckiebot

## Iniciación en GitHub
Esta semana, se pidió crear una cuenta en github, añadir el repositorio de _duckietown_ a nuestro perfil y ser capaz de modificar el contenido del repositorio desde nuestro computador. Si bien esto no estaba dentro del desafío semanal, me parece importante mencionarlo pues era algo nuevo y me gustaría dejar registro de ello.

## Moviendo al duckiebot
El desafío de agregar comportamientos al duckiebot no me pareció muy complejo, pues teniendo en cuenta que el comportamiento del robot depende de 2 parámetros, no es complejo agregar al código que se entregó cosas similares al ejemplo que ya trae (moverse hacia adelante). Es más, solamente copiando la instrucción de moverse hacia adelante, pegarla y modificar la tecla que se quiere leer y las instrucciones de velocidad lineal y angular, se puede resolver el desafío.

Sin embargo, quise lograr que el programa leyera dos teclas al mismo tiempo, pero no lo pude lograr. De hecho cambié la forma en que se da la instrucción dentro del código en la búsqueda de lograr lo que quería. Incluso le agregué un par de cosas al programa para intentar identificar cómo se leían las teclas (cada vez que apreto w,a,s,d imprime qué tecla estoy presionando), y en apoyo con el personal de duckietown, llegué a la conclusión que no se pueden leer dos teclas al mismo tiempo.
