##### Resumen

Después de aprender la lección 24, 25 y 26, vamos a utilizar el registro de
desplazamiento 74HC595 para controlar la visualización del segmento. La pantalla
mostrará el número de 9-0.

##### Componentes a utilizar

(1) x Elegoo Uno R3
(1) x 830 tie-puntos breadboard
(1) x 74HC595 IC
(1) x 1 Pantalla de 7 dígitos segmentada
(8) x 220 ohm resistencias
(26) x M-M cables (cables de puente de macho a macho)

##### Introducción del componente

Display de siete segmentos.
Abajo está el diagrama de pines de siete segmentos.

La siguiente tabla muestra la tabla de correspondencias pantalla de siete segmentos
74HC595 pin
74HC595 pin
Seven shows remarkable
control pin (stroke)
Q07 (A)
Q16 (B)
Q24 (C)
Q32 (D)
Q41 (E)
Q59 (F)
Q610 (G)
Q75 (DP)

##### Procedimiento

###### Paso 1: conexión 74HC595

En primer lugar, el cableado está conectado a la alimentación y tierra:
VCC (pin 16) y Señor (pin 10) conectado a 5V
GND (pin 8) y OE (pin 13) a tierra
Pin conexión DS, ST_CP y SH_CP:
DS (pin 14) conectado al pin de tablero UNO R3 2 (la cifra por debajo de la línea
amarilla)
ST_CP (pin 12, perno de pestillo) conectado al pin de tablero UNO R3 3 (línea azul de
la figura abajo)
SH_CP (pin 11, pin de reloj) conectado al pin de tablero UNO R3 4 (figura debajo de
la línea blanca)

###### Paso 2: conectar el display de siete segmentos

El display de siete segmentos 3, 8 pin a UNO R3 Junta GND (este ejemplo utiliza el
cátodo común, si se utiliza el ánodo común, por favor conecte el 3, 8 pines para
tablero UNO R3 + 5V)
Según la tabla anterior, conecte el 74HC595 Q0 ~ Q7 a siete segmentos pantalla pin
132 / 165 correspondiente (A ~ G y DP) y luego cada pie en una resistencia de 220 ohmios en
serie.