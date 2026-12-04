# Robot ESP32 con MPU6050 por comunicación serial

El sketch del ESP32 lee y calibra el MPU6050, envía mediciones a MATLAB y recibe comandos para los motores. La interfaz MATLAB principal se conecta por puerto serial.

## Par serial

- `robot_esp32_mpu6050_serial.ino`: firmware ESP32 con MPU6050 y control de motores.
- `control_robot_esp32_mpu6050_serial.m`: interfaz MATLAB para operar el robot y visualizar sus datos.

## Variante Bluetooth

- `control_robot_esp32_mpu6050_bluetooth_v2.m` es otra interfaz que se conecta por Bluetooth; su firmware asociado está en la carpeta `robot-mpu6050-bluetooth`.

Comprueba el puerto COM, el cableado, el controlador de motores y las bibliotecas antes de ejecutar el proyecto.
