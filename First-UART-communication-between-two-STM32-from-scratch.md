# Workflow for creating this from scratch

1. Open CubeMX or open CubeMX within the CubeIDE
2. select the appropriate board (e.g. STM32F411E-Disco)
   
   <img width="299" alt="Screenshot 2023-06-27 at 16 12 44" src="https://github.com/PTS-Skunkworks/obc-software/assets/4999364/650ebe43-b1fe-4bca-929b-3d7c79a50a70">
3. `Pinout & Configuration > U(S)ART1 > Mode Asynchronous`
4. `Middleware & Software > FREERTOS > Interface CMSIS_V2`
   1. `Tasks & Queues > add two new tasks with same priority
5. (bugfix for STM32F411E-Disco: `Clock Configuration > set PLL Source Mux to HSE and double the clock dividers behind it`. Ignore the error message about clock config. Will work anyways.)
6. `GENERATE CODE`

 - [code by @scheherant]()
 - [code by @kryptokommunist](https://github.com/PTS-Skunkworks/uart-freertos-test)
