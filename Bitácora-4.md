El objetivo de esta misión fue hacer un freno de emergencia que impida que el duckiebot atropelle patitos. Para ello, utilizaremos los desafíos anteriores como, el detector de patos. En la capacitación aprendimos sobre visión computacional, sistema de coordenadas utilizado y una ecuación importante que relaciona los tamaños reales de objetos y sus tamaños en pixeles; todos estos conocimientos fueron de gran utilidad a la hora de realizar el desafío.
En primer lugar, se definen las funciones que utilizaremos en el detector, estas fueron:
- mov_duckiebot: determina el conjunto de teclas que utilizaremos para mover el duckiebot

- det_duckie: basada en el detector de patos realizado en el desafío anterior, esta función entrega una lista con las coordenadas del cuadrado que enmarca el patito detectado. (Se modifico el área mínima de detección, ya que en el mapa utilizado solo el patito tiene color amarillo, por lo que filtrar por tamaños específicos no es tan importante, y al agrandar el área mínima, podemos obtener más información)

- draw_dets: dibuja en imagen del simulador los rectángulos verdes que enmarcan a los patitos detectados

- red_alert: hace que la imagen del simulador adquiera un tinte rojo (utilizada para marcar cuando estamos muy cerca de un patito)

A continuación se calcula el valor de la constante C, igual a la distancia focal por la altura real del patito. Para calcular la distancia focal, utilizaremos la expresión vista en la capacitación, donde reemplazaremos:
-p : la altura en pixeles vista por el simulador
- Dr : la distancia real en el simulador
- hr: la altura real del patito, que la obtenemos del mapa en que trabajamos 
En este caso, dado que f es constante, utilizaremos un punto fijo: cuando nos posicionamos en uno de los cuadros blancos del mapa, la distancia real al pato será igual a 1 tile= 1metro. La altura en pixeles será mostrada y en este caso, igual a 55. Y por último, la altura real del patito 0.08 metros.
De esta forma, se llega a que f=687.5 y por ende, C=55.

Una vez hecho esto, se utiliza lo realizado anteriormente para armar el freno:
En primer lugar, siguiendo las instrucciones del código y utilizando las funciones ya creadas, se detectan los patitos y se guarda su información en la lista dets: dets=det_duckie(obs).

Luego se dibujan los cuadros que marcan la detección de patitos:  draw_dets(obs, dets).

A continuación, se define la distancia real del duckiebot al patito, utilizando la fórmula de distancia entre dos puntos y la notación de python.

Luego, utilizando la lista creada con las detecciones de patitos, definimos el alto del pato en pixeles como el entregado por el rectángulo de dicha detección. Y definimos la distancia aproximada d_aprox como la constante calculada, dividida en el alto en pixeles (también según la relación entregada en la capacitación).

Una vez que probé que todo lo anterior funcionaba y arreglé pequeños errores, pude dedicarme a ver la alerta. Para ello, logré primero que la imagen se ponga con tinte rojo al estar muy cerca de un patito utilizando la función red_alert. Y por último,  definimos lo que ocurrirá con el duckiebot cuando la alerta esté activa (alert == True). En primera instancia, había definido que el duckiebot frenara ( action == np.array([0.0, 0.0]) ); sin embargo, al probarlo noté que una vez frenaba no era posible volver a moverlo, por lo que en su lugar, definí que retrocediera action = np.array([-0.3, 0.0]).
