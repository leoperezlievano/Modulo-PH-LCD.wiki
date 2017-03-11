[←Volver a la página inicial](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki)

# Funcionalidad

Para la visualización de las variables del AutoAcuarium se hará uso de una pantalla LCD, la cual le permitirá al usuario verificar de forma rápida y sencilla el estado en el cual se encuentra al acuario.

Se usará una pantalla LCD SSD-1306 de 0,96" y resolución de 128x64 píxeles, esta tiene una interfaz I²C la cual permite un facil manejo y versatilidad debido a que diferentes módulos hacen uso de este protocolo de comunicación. Para el funcionamiento correcto de la pantalla, es necesario usar una alimentación de 7V a 15V con una corriente máxima de salida de 100uA y una corriente máxima de entrada de 15mA. A pesar de ser un pantalla con ua resolución de 128x64 tiene un modo especial de escritura, se tiene la escritura de las 128 columnas sin embargo las 64 filas se llenan de 8 bits en 8 bit, lo cual seria equivalente a decir que consta de 8 filas de bytes. Es necesario emplear una memoria RAM interna para poder modificar los valores de la pantalla se forma secuencial y por bits.

![Pantalla que se utiliza en el modulo.](http://static.mercadoshops.com/lcd-oled-128x64-096-pulg_iZ88595977XsZ81411643XpZ3XfZ81411643-422487222-3XvZlargexIM.jpg)

##Diagrama de caja negra del módulo

![Diagrama de caja negra de la pantalla](https://bitbucket.org/repo/K8okjo/images/2527674061-Diagrama%20caja%20negra%20pantalla.png)

##Diagrama de flujo del módulo

![Diagrama de flujo interno del módulo de pantalla](https://bitbucket.org/repo/K8okjo/images/187994539-Diagrama%20de%20flujo%20pantalla.png)

[←Volver a la página inicial](https://github.com/leoperezlievano/Modulo-PH-LCD/wiki)