## 15 de Agosto
* Se comenzó la investigación del robot OTTO DIY. Información obtenida en la página oficial https://www.ottodiy.com/ 
* Se definieron los objetivos y requerimientos.

## 20 de Agosto 
* Se recolectó la información requerida para poder comenzar con el proyecto:
  - Investigamos cómo usar un broker MQTT y como hacer imágenes en Docker.
  - Como usar Python Flask para hacer un servidor HTTP.
  - Como hacer que el robot funcione como cliente MQTT.

## 1 de Septiembre
* Se investigó cómo funciona un transistor para amplificar corriente y como conectarlo.

## 5 de Septiembre
* Se entregó el Plan de Proyecto.

## 15 de Septiembre
* Se recibe el kit Otto: su impresión 3d, Nodemcu Wifi ESP8266, 4 Mini Servos Tower Pro Sg90, Hc-sr04 Sensor De Distancia Ultrasónico, 

## 20 de Septiembre
* Se desarmó el Otto para comenzar las pruebas y mediciones para alimentar a los servos.
* Compramos 4 transistores NPN 2N2222A, Resistencia de 220Ω y Protoboard 830 Puntos.
* Comenzamos con las pruebas para alimentar un servo conectándolo con un transistor.
* Quemamos un transistor. Compramos un transistor nuevo. 😬

## 29 de Septiembre
* Se realizaron pruebas para comprobar cómo deberían estar conectados los 4 transistores con los 4 servos.
* Se tomaron mediciones y se concluyó qué conexión correspondía.
* Se armó el Otto.

## 8 de Octubre
* Se montó el broker mosquitto con el protocolo MQTT en Docker. Se intentó con el siguiente código:
  - mosquitto.conf
  - persistence true
  - persistence_location _/mosquitto/data/_
  - log_dest file _/mosquitto/log/mosquitto.log_

* No se logró establecer una conexión, entonces se probó una configuración diferente:
  - allow_anonymous true
  - listener 1883
  - persistence true
  - persistence_location _/mosquitto/data/_
  - log_dest file _/mosquitto/log/mosquitto.log_

* Se comprobó la comunicación con dos clientes: MQTT Explorer en una computadora y con MQTT Client en un teléfono móvil.
* Se levantó un access point con la computadora.

## 10 de Octubre
* Se investigó sobre Kafka 
  - https://www.baeldung.com/ops/kafka-docker-setup
  - https://developer.confluent.io/quickstart/kafka-docker/
  - https://towardsdatascience.com/how-to-install-apache-kafka-using-docker-the-easy-way-4ceb00817d8b

## 13 de Octubre
* Entrega del primer informe de avance

## 24 de Octubre
* Se llevó la implementación del circuito de alimentación en placa perforada de 5x5

## 31 de Octubre
* Añadir soporte para nodemcu en IDE Arduino (https://create.arduino.cc/projecthub/electropeak/getting-started-w-nodemcu-esp8266-on-arduino-ide-28184f)
* Se configuro el ancho minimo y maximo de pulso para la libreria Servo.h (mediante experimentación se determinó el rango (500-2400)
* Se alinearon los servos y las partes del robot para que 90 grados sea la posición 0
* Se creo un docker-compose que levanta un servidor web flask y el broker mosquitto

## 14 de Noviembre
* Configuración del broker mosquitto para el uso de autenticación usuario/contraseña [(Fuente consultada)](https://mosquitto.org/documentation/authentication-methods/#password-files)
<table>
<tr><td>User</td><td>Password</td></tr>
<tr><td>Flask</td><td>DefaultFlask</td></tr>
<tr><td>Otto</td><td>DefaultOtto</td></tr>
</table>

* Se añadió a la aplicación de flask el cliente MQTT (usando la librería paho-mqtt) [(Fuente consultada)](https://stackoverflow.com/questions/30899484/python-flask-calling-functions-using-buttons#answer-30900608)

## 16 de Noviembre
* Se añadió un broker Kafka virtualizado en Docker [Fuente consultada](https://developer.confluent.io/quickstart/kafka-docker/)
* Se utilizó kafka-python para el cliente kafka del servidor flask. Fue necesario modificar la imagen del servidor para utilizar la versión más reciente de python [Fuente consultada](https://kafka-python.readthedocs.io/en/master/)

## 20 de Noviembre
* Se implementan movimientos basicos del otto, como caminar.
* Posicionando los servos directamente los movimientos son poco fluidos y bruscos

## 24 de Noviembre
* Se comenzó la implementación de la vista de la pagina web.
* Se investigó las posibles variantes para cambiar de tipo de comunicación (de Mosquitto a Kafka y viceversa) desde la pagina web.
* Se implementa un oscilador con retardos para los movimientos y una funciones senoidal para los movimientos que oscilan entre valores iguales

## 28 de Noviembre
* Se completo la lista de movimientos
* Se agrega el ultrasonido para movimientos con deteccion de obstaculos

## 30 de Noviembre
* Finalización de la vista de la pagina web.
* Finalización de la pagina web en cuanto a la comunicación con el broker Mosquitto, la pagina logra enviar mensajes de cada movimiento y el broker los escucha. Para recibir los mensajes desde el broker mosquitto:
  - mosquitto_sub -h localhost -t test -u Otto -P DefaultOtto

## 6 de Diciembre
* No podemos lograr que el servidor web se comunique con el broker kafka, parece que el problema esta en la instalación del broker local. Para descartar estos problemas y para poder probar el cliente kafka, utilizamos un broker de kafka gratuito en la nube. (Cloud Karafka)
* Seguimos teniendo problemas con el cliente de la libreria kafka_python, nos pasamos a la version de python 3.9 [Segun sugiere esta respuesta] (https://stackoverflow.com/a/72515120/12369320) para usar la libreria confluent_kafka, basandonos en el ejemplo de producer sugerido por el servicio de CloudKarafka (https://github.com/CloudKarafka/python-kafka-example)
* Se logro que el servidor produzca mensajes para el broker. Lo siguiente es trabajar para lograr hostear el broker kafka de manera local.
* Se incorporó el uso de un archivo para almacenar variables de entorno con información sensible tales como contraseñas y nombres de usuario [Segun lo sugerido en esta respuesta](https://stackoverflow.com/a/22652670/12369320)

## 7 de Diciembre
* Se implementa el uso de secret_key para asegurar el programa, pudiendo utilizar mensajes flash de python flask.
  - app.secret_key = 'super secret key'
* Se realiza un vector de funciones, para llamar a la funcion de cada movimiento con el mensaje recibido por mqtt
* Se logro levantar el contenedor de kafka de forma local y se comprobo que la comunicacion entre el servidor flask y el broker funciona correctamente

## 12 de Diciembre
* Desarrollo del proxy mqtt en python, que corre en un contenedor de docker.
* Desarrollo de scripts para la medición de *round-trip time*

