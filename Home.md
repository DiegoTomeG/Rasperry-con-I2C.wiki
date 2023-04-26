# Conexión con la pantalla OLED
La comunicación de la tarjeta Raspberry pi4 con la pantalla es mediante el protocolo IIC o I2C. El lenguaje de programación empleado en esta actividad es Python, por lo que se requiere de la instalación de las librerías correspondientes, estos comandos se ejecutan desde la terminal: 

* pip3 install adafruit-circuitpython-ssd1306
* sudo apt-get install python3-pil

Basados en la disposición física de los pines de la Raspberry, se propuso el siguiente modelo de implementación en hardware, que conectan las terminales SCL, SDA, GND y VCC del display a sus respectivos puertos: 

![image](https://user-images.githubusercontent.com/119818963/234440475-f1b406a4-15f6-46c1-9f30-da43d121316c.png)
