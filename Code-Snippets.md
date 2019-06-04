# Sensor
### Speed Sensor: 
für Leute, die sich fragen, wie sie sicherstellen sollen, das im Loop nicht ein Puls übersehen wird
1. https://de.mathworks.com/matlabcentral/fileexchange/13775-multicore-parallel-processing-on-multiple-cores (--_v eraltet_)
2.  Alternative: Interrupts! (Beispiel Arduino): https://dronebotworkshop.com/robot-car-with-speed-sensors/ _Aber: Matlab Lib 4 Raspberry Pi unterstützt keine Interrupts_
=> Arduino als Zähler nutzen und via UART auslesen?!

### Ultraschallsensor:
https://github.com/Denkschmied/fire-and-ice/blob/master/sonic.py 

# Antrieb

### Antriebsmodul:
https://github.com/Denkschmied/fire-and-ice/blob/master/drive.py


* PWM via Matlab: https://de.mathworks.com/help/supportpkg/raspberrypiio/ug/the-raspberry-pi-pwm.html

### Drehzahlsensor (RPM):
* https://github.com/Denkschmied/fire-and-ice/blob/master/rpm.py