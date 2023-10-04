* watchdog task – `wdg_task`
  * `WDG_TASK_DELAY_MS = 200` in `conf.h`
    * the interval of the `wdg_task` for resetting the `IWDG1` iff all subsystems have been reset
  * `MAX_TASKS_NUM` and `CHARS_PER_TASK` in [watchdog.h](https://github.com/Curium-Five/curium_obc_software/blob/main/Core/Inc/watchdog.h)
  * The task will reset `IWDG1` iff all subsystems have been reset. The hardware watchdog needs to be reset every 4095/128Hz = 31,99 seconds. Its tick frequency is 32768kHz/256=128Hz. If not it will reset the entire system.
  * Make sure to use [`watchdog_register`](https://github.com/Curium-Five/curium_obc_software/blob/main/Core/Src/watchdog.c) for tasks.
  