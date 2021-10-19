Necesito que diseñéis un sistema de control de acceso a un parking.

Cuando un coche llega a la entrada del parking:

reconocemos su matricula (con una cámara), 
guardamos esa información en una base de datos en el sistema (nº matricula y fecha/hora de acceso) 
y abrimos la barrera para que el coche pueda entrar al parking (usaremos un servomotor).
La barrera se cerrará automáticamente transcurridos 2 seg, si no hay un coche debajo de ella con la que podamos chocar.


El cliente puede acceder al sistema de pagos y abonar el importe del estacionamiento (el minuto cuesta 0.1€ / hora).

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


Cuando un coche llega a la salida del parking:

Volvemos a reconocer el matricula con otra cámara
Comprobamos si ha efectuado el pago correctamente
Abrimos la barrera para que el coche pueda salir del parking

Poder visualizar el numero de plazas disponibles que hay.


![](https://github.com/Cebem2021-2022/aparcaTu/blob/main/sistema.png)

Datos técnicos:

Si diseñará el sistema usando Python
Se usará un raspberryPi como servidor, al cual se le instalará el sistema operativo Raspbian
Se montará un servidor de base de datos en la raspberryPi
Se montará un servidor web en la raspberryPI para que los administradores consulten los datos
Se conectará un servomotor a los pines de entrada de la raspberryPI
Se creará una app escrita en Python para permitir realizar el pago
Se usará una video cámara conectada a la raspberry para reconocer las matrículas, usando OpenCV para efectuar el reconocimiento
Se conectará un servo motor a la raspberry que simulará la barrera de entrada al parking
Para simular el sistema de salida del parking, se usara un PC al que se conectará una webcam y se proveerá del sistema de reconocimiento de matriculas. También se conectará al PC un microcontrolador con un servomotor y un detector de presencia para controlar la barrera de salida del parking