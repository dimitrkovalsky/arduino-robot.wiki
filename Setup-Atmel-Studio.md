### How to compile
Detailed video about Setup Arduino project on Atmel Studio - https://www.youtube.com/watch?t=97&v=iTTZUpzAjKc

Working params for External Arduino Command:
* **Command:** C:\Program Files (x86)\Arduino\hardware\tools\avr\bin\avrdude.exe
* **Arguments:** avrdude -C"C:\Program Files (x86)\Arduino\hardware\tools\avr\etc\avrdude.conf" -v -v -v -v -p atmega328p -c arduino -P\\.\COM3 -b115200 -D -Uflash:w:"$(ProjectDir)Debug\$(TargetName).hex":i

Be sure you have the same paths on your environment. 
