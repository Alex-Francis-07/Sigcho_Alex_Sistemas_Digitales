# Pantallas LCD 16x2 con ESP32

**Sistemas Digitales - Semana 5**

## Pantalla LCD

LCD significa pantalla de cristal líquido. No emite luz por sí sola, utiliza una luz de fondo para visualizar los caracteres.

- 16 columnas x 2 filas = 32 caracteres visibles.
- Cada carácter se forma con una matriz de 5 x 8 puntos.
- Las columnas van de 0 a 15 y las filas de 0 a 1.
- El HD44780 es el controlador encargado de dibujar los caracteres.
- El ESP32 envía códigos ASCII. Ejemplo: A = 65, B = 66.

## Memorias del HD44780

| Memoria | Función |
| --- | --- |
| CGROM | Caracteres que vienen de fábrica. |
| DDRAM | Guarda los códigos de los caracteres mostrados. |
| CGRAM | Permite crear 8 caracteres propios (0 al 7). |

## Pines de la LCD

| Pin | Función |
| --- | --- |
| 1 - VSS | Tierra (GND). |
| 2 - VDD | Alimentación de 5 V. |
| 3 - V0 | Contraste, se regula con un potenciómetro. |
| 4 - RS | 0 = comando, 1 = dato. |
| 5 - R/W | Lectura o escritura. A GND para escribir. |
| 6 - E | Habilita la escritura mediante un pulso. |
| 7 al 14 - D0 a D7 | Pines de datos. |
| 15 y 16 - A y K | Luz de fondo. |

En el modo de 4 bits solo se utilizan D4 a D7 para los datos. Se envía el byte en dos partes.

## Módulo I2C

El PCF8574 recibe los datos por I2C y controla la LCD. Permite ahorrar pines y cables.

- SDA: transmite los datos.
- SCL: señal de reloj.
- Direcciones comunes: `0x27` y `0x3F`.
- El tornillo del módulo regula el contraste.

| LCD I2C | ESP32 |
| --- | --- |
| GND | GND |
| VCC | VIN (5 V) |
| SDA | GPIO21 |
| SCL | GPIO22 |

La conexión directa en modo de 4 bits utiliza 6 GPIO, mientras que I2C utiliza 2 GPIO y 4 cables en total. Si el módulo usa líneas I2C a 5 V, lo ideal es utilizar un conversor de nivel lógico para el ESP32 de 3,3 V.

## Funciones de la librería LiquidCrystal_I2C

| Función | Para qué sirve |
| --- | --- |
| `lcd.init()` | Inicializar la pantalla. |
| `lcd.backlight()` | Encender la luz de fondo. |
| `lcd.setCursor(col, fila)` | Ubicar el cursor. |
| `lcd.print()` | Mostrar texto o números. |
| `lcd.clear()` | Borrar la pantalla. |
| `lcd.noBacklight()` | Apagar la luz de fondo. |

**Importante:** escribir los textos fijos en `setup()` y actualizar los valores en `loop()`. Evitar borrar toda la pantalla en cada vuelta porque produce parpadeos. Apagar la luz de fondo cuando no se necesite ayuda a reducir el consumo.
