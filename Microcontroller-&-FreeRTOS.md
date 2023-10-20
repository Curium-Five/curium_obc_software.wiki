Check out these [tutorials](* check out this training https://gitlab.com/acubesat/software-management/-/wikis/New-OBSW-Members-Training
)

Also this [official handbook](https://www.freertos.org/fr-content-src/uploads/2018/07/161204_Mastering_the_FreeRTOS_Real_Time_Kernel-A_Hands-On_Tutorial_Guide.pdf) for FreeRTOS is amazing.

Real-time systems have soft and hard deadline requirements, such as e.g. needing to respond to keyboard strokes in time. But then there are also hard requirements such as responding to an airbag sensor too slowly.

Freertos is a real-time kernel or real-time scheduler. It allow application to be organized into a set of independent threads of execution. The kernel will decide which thead is ececuted based on the priority given by the designer.

Why should we use a real-time kernel?

* abstracting away timing: It gives us an API to take care of timing requirements
* maintainability: The kernel provides an API abstracting away hardware details
* modularity: tasks are independent modules, each of which should have an well-defined purpose
* team development: tasks have well-defined interfaces allowing for easier development by teams
* easier testing: if tasks are well-defined with clear intefaces they can be better tested in isolation
* code reuse: greater modularity and less interdependency results in code that can be more easily reused
* improved efficiency: using a kernel allow the software to be event-driven so no processing time is wasted for polling
* idle time: the idle task can be used to do background tasks, to measure spare processing capacity
* power management: the efficiency gains made by the RTOS allows for more idle time in low-power mode for the processor
* flexible interrupt handling: interrup handlers can be kept short by deferring the processing to a task by the application writer or an FreeRTOS daemon task
* mixed processing requirements: simple design patterns can achieve a mix of periodic, continouus and event-drive design-patterns. Additionally, hard- and soft-timing requirements can be met by selecting appropriate task and interrupt priorities.

## heap

* for safety-critical systems it is important to to prohibit dynamic memory allocation as it mitigates the risk of failed memory allocation, determinism

## task functions

* each task is a small function
* a task function should never run till its end and should not contain a `return` statement
* to make tasks useful they must be rewritten to be event-driven, so high-priority tasks enter blocked states
  * Used to induce blocked states: FreeRTOS queues, binary semaphores, counting semaphores, mutexes, recursive mutexes, event groups and direct to task notifications

<img width="364" alt="Screenshot 2023-10-20 at 15 20 35" src="https://github.com/Curium-Five/curium_obc_software/assets/4999364/93744331-4a93-4036-8114-39dbb5f709e6">

