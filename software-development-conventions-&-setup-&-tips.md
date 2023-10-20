## Software development guide
* **Function Names**
  * Functions are prefixed with both the type they return, and the file they are defined within. For example:
   * `vTaskPrioritySet()` returns a void and is defined within task.c.
   * xQueueReceive() returns a variable of type BaseType_t and is defined within queue.c.
   * pvTimerGetTimerID() returns a pointer to void and is defined within timers.c.


## Guides from others
* use [this .gitignore](https://github.com/Curium-Five/uart_and_debugging_bare_metal_test/blob/main/.gitignore)
* use STM32CubeIDE
* check out [acubesats guide](https://gitlab.com/acubesat/software-management/-/wikis/New-OBSW-Members-Training)