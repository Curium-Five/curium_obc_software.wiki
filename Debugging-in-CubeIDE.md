# printf like a pro

Add this to your code and then just use `printf` to print things via serial wire:

```
/* USER CODE BEGIN 0 */

int _write(int file, char *ptr, int len)
{
  /* Implement your write code here, this is used by puts and printf for example */
  int i=0;
  for(i=0 ; i<len ; i++)
    ITM_SendChar((*ptr++));
  return len;
}

/* USER CODE END 0 */
```

Configure CubeIDE as follows to enable the output view:

* enable SWV and match Core Clock to `HCLK` in the clock configuration:
  * <img width="300" alt="Screenshot 2023-07-03 at 01 01 35" src="https://github.com/Curium-Five/obc-software/assets/4999364/935a666b-07e0-4179-b704-f33a5b2df13e">
  * <img width="91" alt="Screenshot 2023-07-03 at 01 03 15" src="https://github.com/Curium-Five/obc-software/assets/4999364/6085c4aa-b903-4143-93ee-ff9aa1bdaf2d">

* Open the viewer terminal with `Window > Show view > other > SWV > SWV ITM Data console`.
* run code in Debug mode and resume execution
* Then `SWV ITM Data console > Add Port > 0`, `SWV ITM Data console > Settings > set checkmark for port 0`
* `SWV ITM Data console > Start Trace`
