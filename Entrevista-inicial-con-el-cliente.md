El sistema será una aplicación escrita en Python
En este sistema de pagos, el cliente deberá introducir su nº de matricula, se le indicará el precio € que tiene que abonar.
El cliente indicará las monedas y billetes con los que va a pagar.
El sistema indicará si el dinero aportado es suficiente. Y en caso positivo:
Se mostrará la devolución a entregar al cliente (nº monedas y billetes)
Guardará en la base de datos que el pago ha sido efectuado correctamente, su valor y fecha de pago


Los administradores del parking, podrán visualizar mediante una herramienta web:

Un listado de todos los coches que están actualmente en el parking
Un listado de todos los coches (histórico) que han pasado por el parking (matricula y duración estacionamiento)
El total de ganancias obtenidas hasta el momento

Los administradores podrán abrir las barreras (remotamente) en cualquier momento

Cuando un coche llega a la salida del parking:

Volvemos a reconocer el matricula con otra cámara
Comprobamos si ha efectuado el pago correctamente
Abrimos la barrera para que el coche pueda salir del parking

Poder visualizar el numero de plazas disponibles que hay.


Datos técnicos:

Si diseñará el sistema usando Python
Se usará un raspberryPi como servidor, al cual se le instalará el sistema operativo Raspbian (modo texto)
Se montará un servidor de base de datos en la raspberryPi
Se montará un servidor web en la raspberryPI para que los administradores consulten los datos
Se conectará un servomotor y sensor proximidad y webCam a los pines de entrada de la raspberryPI
Se creará una app escrita en Python para permitir realizar el pago
Se usará una video cámara conectada a la raspberry para reconocer las matrículas, usando OpenCV para efectuar el reconocimiento
Se conectará un servo motor a la raspberry que simulará la barrera de entrada/salida al parking
Para simular el sistema de salida del parking, se usara un PC al que se conectará una webcam y se proveerá del sistema de reconocimiento de matriculas. También se conectará al PC un microcontrolador con un servomotor y un detector de presencia para controlar la barrera de salida del parking


