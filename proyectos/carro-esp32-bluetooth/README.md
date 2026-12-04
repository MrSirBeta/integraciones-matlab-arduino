# Carro ESP32 por Bluetooth

Esta carpeta reúne el firmware del carro y sus controles en MATLAB. Las interfaces envían órdenes por Bluetooth; algunas versiones también leen la distancia y la velocidad de las ruedas. El nombre del dispositivo ESP32 debe coincidir con el configurado en cada programa MATLAB.

## Archivos

- `control_carro_esp32_bluetooth.ino`: firmware del carro para ESP32.
- `control_esp32_con_teclas_wasd.m`: control manual con teclas WASD.
- `control_esp32_wasd_con_distancia.m`: control WASD y lectura de distancia.
- `control_esp32_distancia_y_velocidad.m`: control y seguimiento de distancia/velocidad.
- `control_esp32_velocidad_distancia_bluetooth.m`: control Bluetooth con visualización de velocidad y distancia.

Revisa en el código los parámetros de Bluetooth y el hardware antes de ejecutar el proyecto.
