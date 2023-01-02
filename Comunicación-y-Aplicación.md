## Comunicación y aplicación

Con el fin de lograr comandar movimientos que no sean preprogramados a la placa y necesitemos de otros sensores para que el tractor pueda navegar, se incluye una comunicación que permita al usuario poder comandar las acciones que va a realizar el tractor en tiempo real.

### Comunicación

La parte de la comunicación funciona con un módulo Bluetooth que se puede conectar al Arduino y poder comunicarse con él mediante la comunicación serial. A su vez, este módulo permite leer, byte a byte, todo aquello que se le conecte a él mediante Bluetooth. 

### Aplicación

Para lograr una comunicación externa con el tractor y con el Bluetooth vamos a necesitar de otro dispositivo que sea capaz de conectarse a este módulo.
Se puede usar desde otro módulo conectado a un Arduino, un mando de consola o en nuestro caso, un móvil.

Desde móvil se pueden usar varias aplicaciones ya elaboradas para poder comunicarte con el módulo, esto nos ayuda a realizar distintas pruebas de funcionamiento pero no del comportamiento del robot en sí.

![](https://i.gyazo.com/a925e911567fd4672e9f0db7aefdfaa5.png)

Debido a que estas aplicaciones son de uso general y normalmente desde comandos de texto además de diseño simple, hemos optado por crear nuestra propia aplicación orientada a las distintas necesidades y comportamientos que queremos que tenga el robot y que sea fácil de entender visualmente para que cualquiera la use.

Existen varias aplicaciones y webs que permitan el desarrollo de una app que nos permita comunicarnos con un módulo Bluetooth.
Nosotros hemos probado usando las siguientes:

#### [RemoteXY](https://remotexy.com/)
Esta aplicación esta pensada para lo que necesitamos, una aplicación que pueda comunicarse con una placa Arduino, por lo que existían muchas facilidades a la hora de desarrollar. Finalmente no es la que hemos usado ya que la versión gratuita ofrece un número de botones limitados que estaban por debajo de los que teníamos pensado usar.

<p align="center">
  <img width="277" height="600" src="http://espcopter.com/wp-content/uploads/2018/07/remotexy.png">
</p>

#### [MIT App Inventor](https://appinventor.mit.edu/)
Con esta web se pueden desarrollar aplicaciones de todo tipo, no solo destinadas a nuestro propósito con el módulo. Esto permite que se pueda diseñar como queramos y poder personalizar visualmente la aplicación. Además, la programación del funcionamiento funciona con programación por bloques, lo que hace más sencillo entender como queremos que funcione.
Finalmente nos hemos decantado por esta, ya que, muestra facilidad y bastante margen de personalización para desarrollar la app.

<p align="center">
  <img width="277" height="600" src="https://i.gyazo.com/8b9d9b55d00c17c48a17d57b5b75392f.png">
</p>

El sistema de visualización simulada en el móvil es algo tosco pero así sería el esquema visual dentro de la web.

Y la programación es la siguiente:

<p align="center">
  <img width="277" height="600" src="https://i.gyazo.com/60fa55f2d0d7de2f50e4cef5e57a621f.png">
</p>

Como vemos se define la lógica de búsqueda del dispositivo y comandado de acciones bastante fácil.

Esto da lugar a la versión final desde el móvil:

<p align="center">
  <img width="277" height="600" src="https://github.com/alcabmo/Mecatronica-Proyecto/blob/main/resources/app_resize.jpg">
</p>

Que contiene lo siguiente:
- 4 botones (de color negro) que sirven para comandar acciones al robot mientras son pulsados: avanzar, girar y retroceder.
- Botón de stop, que para toda acción que se esté realizando.
- Dos slider, su función es elegir número entre 0 y 255 para comandar mediante PWM la velocidad deseada al robot.
- Dos botones para enviar, a cada rueda, la información de su slider correspondiente.
- Botón de conexión, este botón abre la lista de dispositivos disponibles a los que conectarse, aquí es donde se elige el HC-05.