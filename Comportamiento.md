## Comportamiento

El  robot conta de 2 ruedas motrices y no tiene eje direccional por lo que tiene "controles de tanque". Lo conseguimos girar cambiando velocidades en cada lado de las ruedas. Hemos configurado los controles para que nos podamos abstraer de esto y girarlo con solo 4 acciones básicas: _forward, left, right y back_ . Estas instrucciones son las que vamos a tener en la interfaz gráfica de la aplicación del móvil al conectarnos al bluetooth.

La idea es crear un protocolo muy sencillo con el fin de poder leer y entender que movimiento vamos a realizar teniendo en cuenta que con la comunicación serial vamos a leer byte a byte, transformando cada uno a carácter o a número.

Para comandar digitalmente una acción basta con poner la primera letra de la acción a realizar quedando de la siguiente manera:

- **F**: Avanza, es decir, los dos motores hacia el mismo sentido y al frente del tractor.
- **L**: Gira hacia la izquierda, el motor izquierdo gira hacia atrás y el derecho hacia adelante.
- **R**: Gira hacia la derecha, el motor derecho gira hacia atrás y el izquierdo hacia adelante.
- **B**: Retrocede, los dos motores giran hacia atrás.
- **S**: Para cualquier velocidad comandada a alguno de los dos motores.

Para los sliders es algo más complejo, ya que la aplicación manda no sólo de 0 a 255 sino que con decimales, algo que los motores no van a saber leer, por lo tanto debemos deshacernos de ellos a la hora de leer la información.
Para leer damos dos caracteres distintos para cada rueda, en este caso **H** y **C**, envíamos la información del slider y seguido un carácter  '/' para dar a saber que vamos a dejar de leer números.

<p align="center">
  <img src="https://i.gyazo.com/9d71dff40cf3c9cc9527aad23cc65a3f.png">
</p>

