## next meeting

- when creating a new cmake project: static library vs executable?
- How do I measure CPU cycles? How do I optimize?

## 08.08

### suggestions

### suggestions by Nik

- Keep the code adaptable and modular. If extra components like checksums, length, addressing are added, they should be easy to comment out or remove if needed.
- To avoid magic numbers, use `define` to create meaningful names that make the code more readable.
- The lower layer should be agnostic of what's happening, focusing on sending and receiving bytes, decoding, and checking for errors.
- Implement a lot of different test sentences to check all the different edge cases.
- Move the HDLC implementation into its own C file as a module, separating it from the main file.
- Avoid using queues for inter-thread communication from the interrupt to the thread, just hard-code the buffer.
- Consider using Unity or Ceedling for unit testing instead of CMocka.
- Avoid using DMA for receiving data, just use interrupt.
- Create the module for the next time a library essential for HDLC that doesn't have any hardware-specific stuff, then create some test cases to ensure everything works.
- Start implementing ECSS services with the Test Service, then the Function Management Service, and finally create the Housekeeping Service with some dummy payloads.

### next steps

- Implement the suggestions given by Nik in the current code.
- Create test cases in Python to check the implementation.
- Move the HDLC implementation into its own C file as a module.
- Implement unit testing using Unity or Ceedling for the STM32 code
- Start implementing basic ECSS services (Test Service, Function Management Service, Housekeeping Service with some dummy payloads).
- Have a follow-up meeting to discuss progress and further steps.

## 28.07

**Questions**
* How does the upsat UART work? No interrupt callback?
* How does the upsat HLDLC work? Seems to just drop packets that have errors? No rejection response?

- Memory-Chip instead of SD card
    - -> Check what other people have used for cubesats and use that. SD card had often resulted in problems over his professional career.
- I2C on Arnes PCB design -> had problems. Make sure to test that thoroughly. Everything working properly and suddenly a sensor locks up and you can not use the bus at all has happened before. Make sure to do a lot of testing.
- Nik edited the interrupt functions because the HAL library was not working:
    - https://github.com/nchronas/ecss_services/blob/rtos_switch_task_notify_fix/platform/obc/hal/stm32/uart_hal.c
    - https://github.com/nchronas/upsat-obc-software/blob/master/cubeMX/obc/Src/stm32f4xx_it.c
    - just use `HAL_UART_Receive_IT(&huart1, data->uart_buf, 1)` for characterwise processing and mirror logic from above
- For Python script: Connect Rx to Tx on USB dongle to test functionality independent of STM32
- Writing software: Reduce complexity. Do one thing at a time. Write and test Python script as one thing. Then you don't have to worry if it's Python script or the STM32 code.

#### Next Steps:

* write HLDLC receive and send functions in Python script and test that
* write HLDLC receive and send functions in STM32 code and test that

## 05.07

* Simulate ground station with python etc to send ecss bitstream
* Hldlc: Check for each character. Start flag character and end flag.  Character.
* Software injection tool. JTAG: you can read write in all parts of ram. Use it to introduce bitflips in random parts ram.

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

### Chat-GPT summary:

* Discussed the nature of embedded systems including their simplicity and challenges, particularly in debugging and the change in mindset needed for programming them.
* Talked about the need to understand timing constraints and hardware constraints in embedded systems.
* Discussed the communication protocol used in SATNOX and the need to understand when a packet starts and stops.
* Discussed ECSS protocol and its composition including the type, sequence, ID and data field header.
* Discussed the need for coding standards in embedded systems for easier development and debugging.
* Discussed the role and importance of assertions, watchdog, heartbeat and multivariables in ensuring system reliability and fault tolerance.
* Discussed the need for understanding real-time constraints in embedded projects.
* Discussed the use of FreeRTOS in the project and the importance of understanding task priorities.
* Discussed problems with using SD cards in embedded systems and the potential for using other types of memory.

#### Next Steps:

* Review the meeting content to understand the technicalities of embedded systems, communication protocols, and FreeRTOS.
* Familiarize with the coding standards for easier development and debugging.
* Understand the real-time constraints of your specific project.
* Look for alternatives for SD cards for memory storage to avoid potential problems.
* Further discussions on debugging techniques, understanding ECSS protocol and more information on FreeRTOS.
