# HDLC

The [High-Level Data Link Control](https://de.wikipedia.org/wiki/High-Level_Data_Link_Control) is used to be able to transmit frames over the serial UART interface. Essentially it consists of a flag delimiting the frames and an encoding/decoding scheme for the case that the flag or the escape character is part of the frame data.

# ECSS

We use the standard that followed the ECSS-E-ST-70-41A standard used in UPSat: [ECSS-E-ST-70-41C](https://ecss.nl/standard/ecss-e-st-70-41c-space-engineering-telemetry-and-telecommand-packet-utilization-15-april-2016/). This standard is also used in Acubesat and also it is implemented in an existing [python library](https://spacepackets.readthedocs.io) which speeds up development time. Also an [C++ library](https://acubesat.gitlab.io/obc/ecss-services/docs/usage-mcu.html#md_docs_usage_with_microcontroller) is implemented by the Acubesat team.

There is a doctoral thesis that contains a good overview in chapter 3: [link](https://elib.uni-stuttgart.de/handle/11682/11222). The code is published [here](https://egit.irs.uni-stuttgart.de/fsfw/fsfw) and might be suitable for usage by us.

<p align="center">
  <img src="https://github.com/Curium-Five/obc-software/assets/4999364/bb953ee8-09b2-4c6d-aded-0c1a9b17f832" width="60%" />
</p>

<p align="center">
  <img src="https://github.com/Curium-Five/obc-software/assets/4999364/2d5fe9d1-e554-4569-9df0-c08176ab6bb0" width="60%" />
</p>

<p align="center">
  <img src="https://github.com/Curium-Five/obc-software/assets/4999364/5825a6b0-0bdf-4f1f-b9ac-60e145baec05" width="60%" />
</p>

## mission-specific packet utilization definition document

### PUS standardized service types

PUS standardized service types considered suitable for use by that mission, each one tailored according to the mission needs:

### mission-specific additional service types

All mission-specific additional service types:

### examination of the STM32 repo 

For the existing C++ library there exists a repo where the ECSS library is integrated into an STM32 [project](https://gitlab.com/acubesat/obc/mockup-4):

* The main.c runs the `main_cpp()` inside a forever loop. That function is defined in the [mockup.cpp](https://gitlab.com/acubesat/obc/mockup-4/-/blob/master/Src/mockup.cpp).
 * the function then spins up multiple tasks
  * then it also includes the files: [`#include <ECSSObjects.h>`](https://gitlab.com/acubesat/obc/mockup-4/-/blob/master/Inc/ECSSObjects.h) which does point to [`ECSSObjects.cpp`](https://gitlab.com/acubesat/obc/mockup-4/-/blob/master/Src/Platform/ECSSObjects.cpp) [`#include <ECSSPeriodicTask.h>`](link missing)
 * I converted the [C project](https://github.com/Curium-Five/uart-freertos-test) to C++. The ECSS library is included using git submodule add. Then I get

```
make -j7 all 
arm-none-eabi-gcc -o "mockup-4.elf" @"objects.list"   -mcpu=cortex-m4 -T"../" --specs=nosys.specs -Wl,-Map="mockup-4.map" -Wl,--gc-sections -static --specs=nano.specs -mfloat-abi=soft -mthumb -Wl,--start-group -lc -lm -Wl,--end-group
/Applications/STM32CubeIDE.app/Contents/Eclipse/plugins/com.st.stm32cube.ide.mcu.externaltools.gnu-tools-for-stm32.10.3-2021.10.macos64_1.0.200.202301161003/tools/bin/../lib/gcc/arm-none-eabi/10.3.1/../../../../arm-none-eabi/bin/ld: read in flex scanner failed
collect2: error: ld returned 1 exit status
make: *** [makefile:67: mockup-4.elf] Error 1
"make -j7 all" terminated with exit code 2. Build might be incomplete.
```
 

