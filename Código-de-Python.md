Este código tiene como objetivo imprimir en una pantalla OLED, utilizando la interfaz I2C, los nombres de algunas personas y recibir un mensaje desde el usuario para mostrarlo en la pantalla. En estas líneas se están importando las librerías necesarias para poder interactuar con la pantalla OLED y manejar la interfaz I2C, así como la librería PIL para crear imágenes y fuentes.

<html><body><pre>
#Actividad I2C

from board import SCL, SDA
import busio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
import time
</pre></body></html>

Aquí se están inicializando la interfaz I2C y la pantalla OLED con sus respectivas dimensiones. Después se está limpiando la pantalla y mostrándola. Al igual que con el width y el height se utilizan para las dimensiones de la pantalla

<html><body><pre>
i2c = busio.I2C(SCL, SDA)
disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)
disp.fill(0)
disp.show()
width = disp.width
height = disp.height
</pre></body></html>

En esta función se está creando una nueva imagen con el tamaño de la pantalla y se está dibujando un rectángulo y los nombres de algunas personas utilizando una fuente por defecto. Luego se muestra la imagen en la pantalla, se espera 2 segundos y se borra la imagen para mostrar el siguiente nombre.

<html><body><pre>
def imprimeNombres():
    image = Image.new('1', (width, height))
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
    draw.rectangle((200,200,width,height), outline=300, fill=270)
    #draw.line((5,15, 100, 15), fill=270)
    #draw.line((5,50, 100, 50), fill=270)
    draw.text((15, 10), 'José Diego', font=font, fill=270)
    disp.image(image)
    disp.show()
    time.sleep(2)
    draw.text((15, 20), 'Pamela', font=font, fill=270)
    disp.image(image)
    disp.show()
    time.sleep(2)
    draw.text((15, 30), 'Victor Manuel', font=font, fill=270)
    disp.image(image)
    disp.show()
    time.sleep(2)
    draw.text((15, 40), 'Ángel', font=font, fill=270)
    disp.image(image)
    disp.show()
</pre></body></html>

En esta función se está creando una nueva imagen y se está dibujando un rectángulo. Se pide al usuario que ingrese un mensaje y se dibuja el mensaje en la imagen. Luego se muestra la imagen en la pantalla. Aquí se está llamando a las funciones "imprimeNombres()" y "terminal()" para que se ejecuten y se muestren los nombres y el mensaje ingresado por el usuario en la pantalla OLED.

<html><body><pre>
def terminal():
    image2 = Image.new('1', (width, height))
    draw2 = ImageDraw.Draw(image2)
    font = ImageFont.load_default()
    draw2.rectangle((200,200,width,height), outline=300, fill=270)
    mensaje = input("Escribe un mensaje : ")
    draw2.text((40, 20), mensaje, font=font, fill=270)
    disp.image(image2)
    disp.show()

imprimeNombres()
terminal()
</pre></body></html>

## Terminal
A continuación se muestra la ejecución de la actividad desde la terminal. Primero se verifica la conexión del display y que la tarjeta lo reconozca. Después se escriben en el display los nombres de los integrantes del equipo, y por último se le pide al usuario escribir un mensaje a mostrar en pantalla: 

![image](https://user-images.githubusercontent.com/119818963/234441514-e0284672-be1e-420a-ab81-ecad0531c13f.png)
