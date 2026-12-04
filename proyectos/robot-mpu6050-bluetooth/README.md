# Robot ESP32 con MPU6050 por Bluetooth

Este proyecto reúne el firmware del ESP32 y las interfaces de MATLAB para leer el MPU6050, controlar el robot por Bluetooth y enviar trayectorias o comandos de movimiento.

## Archivos

- `robot_esp32_mpu6050_bluetooth.ino`: firmware del ESP32; maneja el sensor y la comunicación Bluetooth.
- `control_robot_esp32_mpu6050_bluetooth.m`: interfaz MATLAB para el control y la visualización.
- `control_robot_esp32_mpu6050_bluetooth_comentado.m`: versión comentada para estudiar el flujo del programa.

Configura el nombre del dispositivo Bluetooth y el canal de conexión según el ESP32.
