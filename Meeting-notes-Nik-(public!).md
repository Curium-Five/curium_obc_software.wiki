## 30.06
* Use a debugger to understand system
* use miniterm/minicom to connect to the microcontrollers
    * use printk instead of printf
* have a coding standard see upsat/qubik standard
* using assertion helps (upsat used C_ASSERT), on mcu you don't have stack
* critical variables stored multiple times
* increasing FreeRTOS stack size if weird things happen
* if you don't store huge amount of data, do not use SD card. Use permanent memory chip instead.
* ensure all optimization options in the compilers are turned off. So debugging works.
* priority on getting a development/debbuging setup working


## 05.07

* Simulate ground station with python etc to send ecss bitstream
* Hldlc: Check for each character. Start flag character and end flag.  Character.
* Software injection tool. JTAG: you can read write in all parts of ram. Use it to introduce bitflips in random parts ram.
