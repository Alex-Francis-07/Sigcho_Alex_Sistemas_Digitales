# Procesamiento digital de señales con ESP32

**Sistemas Digitales - Semana 5**

## Procesamiento digital de señales (DSP)

Consiste en convertir señales físicas en números para que el microcontrolador pueda procesarlos.

- Señal analógica: continua, puede tomar diferentes valores.
- Señal digital: valores discretos representados mediante números.
- ADC: convierte un voltaje analógico en un número digital.

**Cadena de procesamiento:** sensor -> ADC (muestreo y cuantización) -> código (escala, filtra y decide) -> salida (LCD, LED o red).

## Muestreo

Consiste en tomar valores de una señal cada cierto intervalo de tiempo.

- `Ts`: tiempo entre dos muestras, en segundos.
- `fs`: cantidad de muestras por segundo, en Hz.
- Fórmula: `fs = 1 / Ts`.

Ejemplo: si Ts = 0,1 s, entonces fs = 10 Hz.

**Nyquist:** `fs > 2 * fmax`. La frecuencia de muestreo debe superar el doble de la frecuencia máxima de la señal.

**Aliasing:** ocurre cuando se muestrea demasiado lento y aparece una frecuencia falsa. Fórmula: `f_falsa = |f - k * fs|`, con k entero que minimiza el resultado.

## Cuantización y resolución

Cuantizar es aproximar cada muestra al escalón más cercano. El error ideal de redondeo es de hasta medio escalón.

| Resolución | Niveles | Valores |
| --- | ---: | --- |
| 3 bits | 8 | 0 a 7 |
| 10 bits (Arduino UNO) | 1024 | 0 a 1023 |
| 12 bits (ESP32) | 4096 | 0 a 4095 |

- Niveles = 2^N.
- LSB = fondo de escala / 2^N (tamaño de un escalón).
- ESP32 a 0 dB: 1100 mV / 4096 ≈ 0,27 mV por escalón, según el modelo de clase.
- Más resolución no significa necesariamente mayor exactitud.

## ADC del ESP32

| Característica | ADC1 | ADC2 |
| --- | --- | --- |
| Canales | 8 | 10 |
| GPIO | 32 al 39 | 0, 2, 4, 12 al 15 y 25 al 27 |
| Funciona con Wi-Fi activo | Sí | No |

El GPIO34 pertenece al ADC1 y es solo de entrada.

### Atenuación y calibración

La referencia interna del ADC es aproximadamente 1,1 V. La atenuación permite ampliar el rango de voltaje medido.

| Atenuación | Rango confiable (según clase) |
| --- | --- |
| 0 dB | 100 - 950 mV |
| 2,5 dB | 100 - 1250 mV |
| 6 dB | 150 - 1750 mV |
| 11 dB | 150 - 3100 mV |

El decibelio (dB) utiliza una escala logarítmica para comparar magnitudes. En el ADC se usa para expresar la atenuación.

`analogRead()` devuelve el valor crudo y `analogReadMilliVolts()` devuelve milivoltios calibrados.

## Sensor LM35

Entrega 10 mV por cada grado Celsius. Se alimenta con 5 V y su salida va al GPIO34.

- Voltaje: `V(mV) = 10 * T`.
- Temperatura: `T(°C) = V(mV) / 10`.

| Temperatura | Salida |
| --- | --- |
| 2 °C | 20 mV |
| 25 °C | 250 mV |
| 100 °C | 1000 mV |
| 150 °C | 1500 mV |

Para medir la temperatura del aula se recomienda 0 dB, con un rango confiable de 10 a 95 °C. Usar `10.0` al dividir para no perder los decimales.

## Ruido y filtro de promedio móvil

- Hardware: condensador cerámico de 100 nF entre la entrada ADC y GND.
- Software: tomar varias muestras y calcular su promedio para reducir el ruido.
- Con 10 muestras a 10 Hz se obtiene el promedio del último segundo.
- El búfer circular reemplaza la muestra más antigua por la nueva.
- Más muestras = menos ruido, pero una respuesta más lenta.

**Histéresis:** utilizar dos umbrales para evitar que una alarma se encienda y apague constantemente. Ejemplo: encender a 28 °C y apagar a 26 °C.
