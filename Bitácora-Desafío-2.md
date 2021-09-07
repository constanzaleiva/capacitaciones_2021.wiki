
El desafío de esta semana consistió en modificar el código entregado para el simulador, logrando que el duckiebot se mueva en más direcciones. Lograr esto no fue tan complicado , ya que las instrucciones entregadas en el código y en la capacitaciones fueron bastante claras. A modo de resumen, para ingresar una nueva dirección el código tiene la siguiente forma:

    # Esto es avanzar recto hacia adelante al apretar la tecla w
    if key == ord('w'): #Dentro de este paréntesis va qué tecla es la que al presionar, ejecutará la acción
        action = np.array([0.35, 0.0])  #El primer número corresponde a la velocidad lineal que tendrá el duckiebot y el segundo, la angular

Entonces, para lograr que el duckiebot solo gire, en la segunda linea debemos ingresar [(0.0, algún número)], ya que así, indicamos que se queda sin avanzar linealmente, pero si tiene velocidad angular; en este caso, para girar a la derecha debemos ingresar un número positivo, y negativo en caso contrario. Para lograr que avance girando, debemos ingresar números distintos de cero en ambos espacios, ya que de esta forma,  indicamos que corresponde a velocidad lineal y angular. Si queremos que retroceda en lugar de avanzar, ingresamos un número negativo en la primera componente. 

Por otro lado, parte de este desafío también fue la forma de entregar el código modificado, ya que tuvimos que instalar y aprender a utilizar Git. No había utilizado antes esta plataforma, así que familiarizarme con ella creo que fue lo que más me costó esta semana, sin embargo, en la capacitación se explicó muy bien para qué y cómo usar cada uno de los siguientes comandos:
* git status
* git add nombrearchivo
* git commit -m "cambio que se hizo" (para saber qué modificaciones hicimos)
* git push

Luego de lograr subir el código al repositorio y entender los comandos, logré también subir el desafío de la semana anterior.
