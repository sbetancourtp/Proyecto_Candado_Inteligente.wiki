
## IMPLEMENTACIÓN I2S


### FUNCIONAMIENTO

Para realizar la parte de audio del proyecto principal, se nos dio la función de elaborar un módulo de audio basado en I2S el cual se muestra en la siguiente imagen.

![](https://github.com/sbetancourtp/Proyecto_Candado_Inteligente/blob/master/grupo_I2S_1/imagenes_digital/devicee.png)

Cuando le es dada la orden de funcionar, a traves de la entrada *INIT*, el módulo debe estar en capacidad de hacer un envío síncrono de datos desde la salida de datos seriales *SD*, de tal forma que esta transmisión genere un sonido correspondiente. A su vez genera una señal *BUSY*, para indicar que está ocupado.                                                                                      

### CAJA FUNCIONAL

Las conexiones internas del diagrama se muestran en la siguiente figura. Como se puede observar, al módulo le entra una señal de reloj, una entrada de datos en paralelo (DIN), una señal de INIT que da inicio al funcionamiento y un RESET. Posteriormente esta entrada de datos en paralelo pasa por un bus serial y llega al perifèrico por el PIN SERIAL DATA (SD), simultaneamente se genera una señal BUSY en la salida que indica si el bus està transmitiendo datos, ademàs la señal de reloj de la salida es distinta a la de la entrada, ya que pasa por el divisor de frecuencia del mòdulo.

![](https://github.com/sbetancourtp/Proyecto_Candado_Inteligente/blob/master/grupo_I2S_1/imagenes_digital/module_inside.png)

### DIAGRAMA DE FLUJO
El diagrama de flujo para nuestro protocolo se muestra a continuación.

![](https://github.com/sbetancourtp/Proyecto_Candado_Inteligente/blob/master/grupo_I2S_1/imagenes_digital/diagrama_flujoo.png)

El hardware para cada uno de los submódulos con los que funciona el diagrama se encuentra en el repositorio del proyecto.

### Maquina de estados
Para nuestro proyecto usamos el siguiente digrama de estados 
![](https://github.com/sbetancourtp/Proyecto_Candado_Inteligente/blob/master/grupo_I2S_1/imagenes_digital/estados_bueno.png)

### PERIFÉRICO

El periférico a utilizar es el *PCM5102*, mostrado en la suguiente figura.

 ![](https://ae01.alicdn.com/kf/HTB1kw6mrH9YBuNjy0Fgq6AxcXXaS/For-Raspberry-Pi-pHAT-Sound-Card-I2S-IIC-Interface-Module-PCM5102-Module-Audio-Board-With-Stereo.jpg_640x640.jpg)

Este dispositivo integrado incluye un conversor digital/análogo estereo y circuitería adicional de soporte para generar la mayor confiabilidad posible de transmisión.

El circuito integrado tiene 20 pines, como se muestra en la figura, los cuales tienen sus respactivas funciones mostradas en la tabla. Al hacer las conexiones internas se ven reducidos a 11 pines.

![](https://i.stack.imgur.com/IGJ0X.jpg)

![](https://github.com/sbetancourtp/Proyecto_Candado_Inteligente/blob/master/grupo_I2S_1/imagenes_digital/tabla_pcm.png)

La mayoría de estos pines sirven para hacer el seteo correcto de la señal, filtrados, etc. Pero aparte de estos pines extras, los principales son los siguientes.

* LRCLK(WS): Señal encargada de discriminar entre los dos canales de la salida estereo.
* SERIAL DATA(SD):  Canal por el cual el periférico recibe los datos de transmisión.
* BCLK: Reloj con la frecuencia de transmisión de los datos seriales.

