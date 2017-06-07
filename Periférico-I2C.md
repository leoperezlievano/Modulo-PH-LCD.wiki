## Diagrama de flujo, periférico I²C

![Diagrama_i2c.png](https://bitbucket.org/repo/K8okjo/images/871024902-Diagrama_i2c.png)

## Diagrama de Caja, del periférico I²C

![Caja i2c.jpg](https://bitbucket.org/repo/da6nGnx/images/2995213554-Caja%20i2c.jpg)

## Diagrama del periférico i²C bus Wishbone 

![Whisbone periférico I2C](https://bitbucket.org/repo/K8okjo/images/543207603-Diagrama-wishbone-i2c.png)

## Protocolo de comunicación (I²C)

Se empleará un único protocolo de comunicación para los dos módulos que se realizarán gracias a que tanto el sensor de color como la pantalla tienen protocolo de comunicación I²C. El protocolo tiene una comunicación que se basa en dos señales una señal de reloj y una señal de datos,  en la imagen podemos ver las dos señales y las dos condiciones para que la comunicación funcione, La condición de inicio y de parada.

![Comunicacion](https://bitbucket.org/repo/gkbknX5/images/3069288782-i2c.gif)

Está comunicación permite que un maestro controle a diferentes esclavos por medio de sus dos lineas de comunicación colocando en impedancia alta a los módulos mientras se comunica con un periférico.

## Simulaciones
A continuación se presenta una simulación de una rutina de lectura/escritura del módulo I2C implementado.

![I2c_1.png](https://bitbucket.org/repo/da6nGnx/images/1005588608-I2c_1.png)

![I2c_2.png](https://bitbucket.org/repo/da6nGnx/images/2279180056-I2c_2.png)