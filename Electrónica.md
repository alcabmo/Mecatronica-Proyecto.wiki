## Electrónica

La electrónica del tractor se basa en los siguientes componentes:

| **Componente** | **Descripción** |
| -- | -- |
| [Arduino](https://docs.arduino.cc/static/9d6ed041fec691039663ae42f50fabcc/A000066-datasheet.pdf) | Arduino Uno |
| [Shield](http://www.handsontec.com/dataspecs/L298N%20Motor%20Driver.pdf) | L298N Dual H-Bridge Motor Driver |
| [Motor x2](https://www.arduino.cc/documents/datasheets/DCmotor6_9V.pdf) | 2 x DC motor 6/9V |
| [Bluetooth](https://4.imimg.com/data4/CT/HK/MY-5859485/bluetooth-module.pdf) | Módulo Bluetooth HC-05 |
| [Bateria](https://es.rs-online.com/web/p/pilas-de-9v/5145928) | Pila Petaca 9V |

La placa Arduino puede ser cualquiera siempre y cuando tenga, al menos, ocho pines de datos, de los cuales dos de ellos deben tener modulación por ancho de pulsos, es decir PWM para poder dar voltaje de 0-255 a los motores y otros dos de esos pines permitan la comunicación serial para poder usarse con el Bluetooth y poder leer de lo que recibe.

Se puede añadir un interruptor a estos componentes que permita el encendido y apagado del tractor, dado que la petaca de 9V tiene corta duración.
Ya que desde esta petaca se da potencia al Arduino y al Shield.

Estos componentes conforman el siguiente circuito que contiene el tractor en su interior:

![](https://github.com/alcabmo/Mecatronica-Proyecto/blob/main/resources/circuito.jpg?raw=true)