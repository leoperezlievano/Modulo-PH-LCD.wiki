## Diagrama de Flujo Pantalla
Además de la memoria ROM, se hace uso de un periférico I2C para enviar los datos hacia la pantalla. Se hace uso de los comandos especificados para lograr decodificar y enviar las ordenes al módulo SSD1306
![flujo_pantalla.jpg](https://bitbucket.org/repo/K8okjo/images/892917092-flujo_pantalla.jpg)

## Memoria ROM:

Se instanció una memoria ROM de 1Kbyte x 8 bits , que guarda los caracteres que se van pintar en la pantalla como mapas de bits de 6x8.


## Diagrama Periférico Fuente
Para lograr una escritura en la pantalla OLED SSD1306, se instanció una memoria ROM como un periférico del procesador LM32.
![Diagrama-wishbone-fuente.jpg](https://bitbucket.org/repo/K8okjo/images/551860335-Diagrama-wishbone-fuente.jpg)

## Funciones software
Se implementaron varias funciones en el procesador LM32 para lograr leer los datos arrojados por los módulos hardware del proyecto y traducir los valores en data capaz de ser pintada en en la pantalla haciendo uso del módulo "Memoria ROM"