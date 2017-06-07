## Diagrama de Flujo Pantalla
Además de la memoria ROM, se hace uso de un periférico I2C para enviar los datos hacia la pantalla. Se hace uso de los comandos especificados para lograr decodificar y enviar las ordenes al módulo SSD1306.
La pantalla SSD1306, posee una memoria RAM interna de 128x64 posiciones que corresponden a un bit o punto que puede estar en estado ALTO (encendido) o BAJO (apagado).
![flujo_pantalla.jpg](https://bitbucket.org/repo/K8okjo/images/892917092-flujo_pantalla.jpg)


## Diagrama Periférico Fuente
Para lograr una escritura en la pantalla OLED SSD1306, se instanció una memoria ROM de 1Kbyte x 8 bits, que guarda los caracteres que se van pintar en la pantalla como mapas de bits de 6x8 como un periférico del procesador LM32.
![Diagrama-wishbone-fuente.jpg](https://bitbucket.org/repo/K8okjo/images/551860335-Diagrama-wishbone-fuente.jpg)

## Funciones software
Se implementaron varias funciones en el procesador LM32 para lograr leer los datos arrojados por los módulos hardware del proyecto y traducir los valores en data capaz de ser pintada en en la pantalla haciendo uso del módulo "Memoria ROM"; las principales funciones que permiten el funcionamiento del módulo "PANTALLA" están descritas a continuación:

* **print_char:** Función capaz de recibir un caracter de 8 bits, y traducir dicho caracter en su dirección correspondiente dentro de la memoria ROM implementada.
* **print_cadena_ascii:** Recibe una cadena de caracteres de tipo char, toma cada caracter y con ayuda de la función print_char, pinta cada uno de los caracteres de la cadena en la pantalla SSD1306.
* **print_entero_ascii:** Recibe un número entero, y retorna una dirección de la memoria ROM correspondiente a cada dígito del número en cuestión.

Aunque dentro del archivo "soc-hw.h" y "soc-hw.c" se encuentran instanciadas muchas más funciones, todas dependen las funciones anteriormente descritas.