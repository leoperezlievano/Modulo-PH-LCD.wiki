# Pantalla

![](https://bitbucket.org/repo/goGz9j/images/1220720284-pantalla.gif)

## Funcionalidad

Para la visualización de las variables del AutoAcuarium se hará uso de una pantalla LCD, la cual le permitirá al usuario verificar de forma rápida y sencilla el estado en el cual se encuentra al acuario.

Se usará una pantalla LCD SSD-1306 de 0,96" y resolución de 128x64 píxeles, esta tiene una interfaz I²C la cual permite un fácil manejo y versatilidad debido a que diferentes módulos hacen uso de este protocolo de comunicación. Para el funcionamiento correcto de la pantalla, es necesario usar una alimentación de 7V a 15V con una corriente máxima de salida de 100uA y una corriente máxima de entrada de 15mA. A pesar de ser un pantalla con ua resolución de 128x64 tiene un modo especial de escritura, se tiene la escritura de las 128 columnas sin embargo las 64 filas se llenan de 8 bits en 8 bit, lo cual seria equivalente a decir que consta de 8 filas de bytes. Es necesario emplear una memoria RAM interna para poder modificar los valores de la pantalla se forma secuencial y por bits.

## Diagrama de Flujo Pantalla
Además de la memoria ROM, se hace uso de un periférico I2C para enviar los datos hacia la pantalla. Se hace uso de los comandos especificados para lograr decodificar y enviar las ordenes al módulo SSD1306.
La pantalla SSD1306, posee una memoria RAM interna de 128x64 posiciones que corresponden a un bit o punto que puede estar en estado ALTO (encendido) o BAJO (apagado).
![flujo_pantalla.jpg](https://bitbucket.org/repo/K8okjo/images/892917092-flujo_pantalla.jpg)

## Diagrama de flujo del módulo

![Diagrama de flujo interno del módulo de pantalla](https://bitbucket.org/repo/K8okjo/images/187994539-Diagrama%20de%20flujo%20pantalla.png)

## Diagrama de caja, módulo ROM_fuente

![diag_fuente.jpg](https://bitbucket.org/repo/da6nGnx/images/2292626158-diag_fuente.jpg)

El módulo de fuente en cuanto a desarrollo de hardware consta únicamente de una ROM, como lo indica el diagrama de caja. En la ROM se encuentran los diferentes caracteres a ser pintados en pantalla, cada carácter consta de 6x8 bits para poder formar las letras como lo muestra la siguiente imagen, con la letra A. La ROM nos permite tener direccionados cada uno de los caracteres, de forma que por medio del software únicamente se manda la dirección del carácter que se quiere pintar en pantalla y el modulo devuelve los seis valores correspondientes a la letra a escribir (no son ocho, pues las letras se encuentran acostadas, para aprovechar el tamaño de la ROM de 1024x8).

![](https://bitbucket.org/repo/gkbknX5/images/1508245414-letra%20A.png)

## Diagrama Periférico Fuente
Para lograr una escritura en la pantalla OLED SSD1306, se instanció una memoria ROM de 1Kbyte x 8 bits, que guarda los caracteres que se van pintar en la pantalla como mapas de bits de 6x8 como un periférico del procesador LM32.
![Diagrama-wishbone-fuente.jpg](https://bitbucket.org/repo/da6nGnx/images/222557478-Diagrama-wishbone-fuente.jpg)

## Funciones software
Se implementaron varias funciones en el procesador LM32 para lograr leer los datos arrojados por los módulos hardware del proyecto y traducir los valores en data capaz de ser pintada en en la pantalla haciendo uso del módulo "Memoria ROM"; las principales funciones que permiten el funcionamiento del módulo "PANTALLA" están descritas a continuación:

* **print_char:** Función capaz de recibir un caracter de 8 bits, y traducir dicho caracter en su dirección correspondiente dentro de la memoria ROM implementada.
* **print_cadena_ascii:** Recibe una cadena de caracteres de tipo char, toma cada caracter y con ayuda de la función print_char, pinta cada uno de los caracteres de la cadena en la pantalla SSD1306.
* **print_entero_ascii:** Recibe un número entero, y retorna una dirección de la memoria ROM correspondiente a cada dígito del número en cuestión.

Aunque dentro del archivo "soc-hw.h" y "soc-hw.c" se encuentran instanciadas muchas más funciones, todas dependen las funciones anteriormente descritas.