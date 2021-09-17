El desafío de esta semana consistió en implementar un sistema de detección de patitos para el simulador, mediante segmentación por color. Para ello, en la capacitación semanal se nos explicaron conceptos como: espacios de colores, filtros convolucionales, operaciones morfológicas y blob. Además de entregarnos comandos útiles.

Al comenzar el desafío, se me dificultó encontrar los colores correspondientes a los patos, ya que no entendía en qué espacio de color estábamos trabajando. Finalmente, me fue útil sacar un pantallazo del simulador y de uno de los patitos, para luego con el cuentagotas de ppt, hallar su color exacto. Al probar con esta combinación, tampoco funcionaba bien, así que luego de probar con muchas combinaciones, esperé a la sesión de dudas. El espacio de color era BGR y los colores eran ligeramente más oscuros/claros que los obtenidos con el cuentagotas. A modo de comparación, los colores para lower_yellow con el cuentagotas y el que funciona son respectivamente (y en espacio BGR): (0,88,179) y (15,80,150).

Luego de eso, siguiendo los comandos entregados en clases no fue tan difícil continuar el desafío.

Me gustó este desafío y lo visto en clases, conocía algunas herramientas como la máscara de recorte, pero no sabía cómo se programaban. 
Al ser un detector mediante segmentación de color no funciona de forma perfecta, ya que también detecta otras cosas dentro del rango de color ingresado (como las líneas de la calle, el amarillo de los camiones,etc). Además, el filtrar por área mínima tampoco es óptimo, ya que al irse acercando a los objetos, el detector igual los marca.


