# Pantalla LCD con recepción serial

El programa MATLAB envía por puerto serial la primera línea de `NOTICE.txt`. El sketch recibe el texto y lo muestra en una pantalla LCD 16×2 conectada por I²C. El programa Arduino inicia la pantalla en la dirección `0x27` y usa comunicación serial a 9600 baudios.

## Archivos

- `envio_primera_linea_txt_a_lcd_por_serial.m`: lee y envía la primera línea del archivo de texto desde MATLAB.
- `recepcion_serial_pantalla_lcd_i2c.ino`: recibe el texto y lo presenta en la pantalla LCD.

Verifica que `NOTICE.txt` esté en la carpeta de trabajo de MATLAB y que el puerto COM coincida con el equipo.
