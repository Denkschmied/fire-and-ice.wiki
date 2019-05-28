# Sensor
* Speed Sensor (1): für Leute, die sich fragen, wie sie sicherstellen sollen, das im Loop nicht ein Puls übersehen wird
1. https://de.mathworks.com/matlabcentral/fileexchange/13775-multicore-parallel-processing-on-multiple-cores (--_v eraltet_)
2.  Alternative: Interrupts! (Beispiel Arduino): https://dronebotworkshop.com/robot-car-with-speed-sensors/ , was aber ggF Probleme in RP macht:  https://de.mathworks.com/matlabcentral/answers/285299-read-linear-encoder-using-raspberry-pi-and-simulink (Matlab Lib 4 Raspberry Pi unterstützt keine Interrupts)
=> Arduino als Zähler nutzen und via UART auslesen?!

### Ultraschallsensor:
https://github.com/Denkschmied/fire-and-ice/blob/master/sonic.py 

# Antrieb

### Antriebsmodul:
https://github.com/Denkschmied/fire-and-ice/blob/master/drive.py


* PWM via Matlab: https://de.mathworks.com/help/supportpkg/raspberrypiio/ug/the-raspberry-pi-pwm.html