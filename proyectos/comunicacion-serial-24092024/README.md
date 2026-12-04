# Control PWM Arduino por comunicación serial

En este proyecto, MATLAB envía por el puerto serial un valor PWM de 0 a 255 desde un control deslizante. El sketch del Arduino lee ese byte y regula la salida PWM del pin 9. Ambos archivos deben usar la misma velocidad serial (9600 baudios).

## Archivos

- `control_pwm_arduino_serial.m`: interfaz MATLAB para cambiar el valor PWM.
- `control_pwm_arduino_serial.ino`: recepción serial y salida PWM en el pin 9.

Revisa el puerto COM y la placa antes de ejecutar MATLAB.
