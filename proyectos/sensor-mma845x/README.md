# Robot ESP32 con sensor MMA845x

Este proyecto integra un acelerómetro MMA845x con un ESP32 y MATLAB. El firmware lee el sensor por I²C, envía las aceleraciones por Serial y acepta comandos para el control de motores.

## Archivos

- `robot_esp32_mma845x_serial.ino`: lectura del MMA845x y comunicación serial con MATLAB.
- `control_robot_esp32_mma845x_serial.m`: interfaz MATLAB para operar el robot y visualizar la orientación estimada.

Verifica la dirección I²C, el puerto COM y el cableado antes de ejecutar el proyecto.
