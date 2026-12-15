# Display16S_USART

Firmware en ensamblador AVR para un ATtiny2313A. Recibe texto por USART y
controla un display LED de 16 segmentos con dos registros de desplazamiento
74HC595 en cascada.

## Funcionamiento

- La USART recibe bytes con interrupción de recepción.
- El mensaje termina con un punto (`.`), que también se guarda en el búfer.
- Al completarse el mensaje, el programa lo copia al área de texto del display.
- Cada carácter se convierte en dos bytes según la tabla `Caracteres` de
  [`main.asm`](Display16S_USART/main.asm); los 16 bits se desplazan a los
  74HC595 y luego se actualizan sus salidas mediante el latch.
- Los dígitos `0`–`9` y las letras `A`–`Z` se representan con patrones de la
  tabla. Las minúsculas se convierten al mismo rango de patrones que las
  mayúsculas. Para los demás caracteres se envían los bytes `0xFF, 0xFF`.
- Mientras recorre el texto, el firmware transmite por USART el carácter que
  está mostrando. Al cargar un mensaje nuevo, transmite primero `$` y luego
  los bytes recibidos, incluido el punto final.

El almacenamiento de recepción tiene 16 bytes, contando el punto final. Por
ello, un mensaje completo puede tener como máximo 14 caracteres visibles más
el terminador. Si no llega el punto antes de llenar el búfer, el contador y el
índice se reinician y el mensaje no se presenta como completo.

## Comunicación serial

Configuración establecida en el código fuente:

| Parámetro | Valor |
| --- | --- |
| Velocidad | 19 200 bit/s nominales |
| Trama | 8 bits de datos, sin paridad, 1 bit de parada (8N1) |
| Reloj indicado en el código | 10 MHz |
| Recepción | USART RX con interrupción |
| Terminador de mensaje | `.` |

Con el reloj de 10 MHz, `UBRR = 64` y el modo de doble velocidad (`U2X`) dan
aproximadamente 19 231 bit/s. El reloj real del microcontrolador y el del
dispositivo que transmite deben ser compatibles con esa velocidad.

## Conexiones indicadas por el firmware

| ATtiny2313A | Función |
| --- | --- |
| `PD0/RXD` | Entrada de datos USART |
| `PD1/TXD` | Salida de datos USART |
| `PD4` | Reloj de desplazamiento (`SHCP/SRCLK`) de ambos 74HC595 |
| `PD5` | Datos serie (`SER/DS`) del primer 74HC595 |
| `PD6` | Reloj de almacenamiento/latch (`STCP/RCLK`) de ambos 74HC595 |

Conecta la salida serie `Q7'` del primer 74HC595 a `SER/DS` del segundo. Los dos
chips comparten `SHCP/SRCLK` y `STCP/RCLK`. El firmware desplaza primero el bit
más significativo de cada byte y pulsa `PD6` después de enviar ambos bytes.
Mantén `OE` en nivel bajo y `SRCLR/MR` en nivel alto durante el funcionamiento.
Conecta las salidas paralelas `QA`–`QH` a los segmentos según los patrones de
la tabla `Caracteres`.

El 74HC595 no limita la corriente de los LED: utiliza resistencias limitadoras
adecuadas para cada segmento y respeta los límites de corriente del display y
del registro. La correspondencia exacta entre salidas y segmentos, así como la
polaridad del display, depende del circuito; verifica el cableado y ajusta la
tabla de patrones si es necesario.

## Compilar y programar

1. Abre [`Display16S_USART.atsln`](Display16S_USART.atsln) en Atmel Studio.
2. Compila la configuración `Debug` o `Release` para el dispositivo
   `ATtiny2313A`.
3. Programa el microcontrolador con el archivo HEX generado en la carpeta de
   salida correspondiente.
4. Configura el reloj y los fusibles según el hardware. El comentario de
   [`main.asm`](Display16S_USART/main.asm) indica los valores `LOW=0xEF`,
   `HIGH=0xDF` y `EXTEND=0xFF`, y un cristal de 10 MHz; verifica que coincidan
   con tu placa antes de programarlos.

## Archivos principales

- [`Display16S_USART.atsln`](Display16S_USART.atsln): solución de Atmel Studio.
- [`Display16S_USART/Display16S_USART.asmproj`](Display16S_USART/Display16S_USART.asmproj):
  proyecto y dispositivo objetivo.
- [`Display16S_USART/main.asm`](Display16S_USART/main.asm): inicialización,
  recepción USART, visualización y tabla de caracteres.
