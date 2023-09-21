There is a doctoral thesis that contains a good overview in chapter 3: [link](https://elib.uni-stuttgart.de/handle/11682/11222). The code is published [here](https://egit.irs.uni-stuttgart.de/fsfw/fsfw) and might be suitable for usage by us. It was used in at least three very well developed satellite projects. Links to code repos: Flying Laptop, [SOURCE](https://git.ksat-stuttgart.de/source), [EIVE](https://egit.irs.uni-stuttgart.de/eive).

Also there is a nice blogpost giving an overview [here](https://robamu.github.io/post/gsoc-post/).

This gives a good overview how it makes software development easier by providing base structures:


![](https://robamu.github.io/img/gsoc-post/software_schematic.png)

A beautiful example of implementation in [SOURCE](https://git.ksat-stuttgart.de/source/sourceobsw/-/tree/main/mission). E.g. check out the device handler classes for the hardware components [here](https://git.ksat-stuttgart.de/source/sourceobsw/-/tree/main/mission/devices).

## using it on MacOS

* get [CLion](https://www.jetbrains.com/help/clion/embedded-development.html)
* use CubeMX and generate a project file with target STM32CubeIDE
* open in STM32CubeIDE and `rightclick project > Convert to C++`
* open the .ioc file in CLion: `File > open`
  * CLion will automatically generate an Cmake file
  * CLion should open up a board configurator automatically and let you choose the right board
* add `fsfw` [repo](https://github.com/Curium-Five/fsfw-test/tree/main/fsfw), the [fsfw config file](https://github.com/Curium-Five/fsfw-test/blob/main/config_default/FSFWConfig.h) to the project folder
  * `git submodule add https://egit.irs.uni-stuttgart.de/fsfw/fsfw.git fsfw
* modify Cmake file to include those and add FreeRTOS as additional library ([see](https://github.com/Curium-Five/fsfw-test/blob/main/CMakeLists.txt)):
```
file(GLOB_RECURSE FreeRTOS_SOURCES "Middlewares/Third_Party/FreeRTOS/Source/*.*")
add_library(FreeRTOS ${FreeRTOS_SOURCES})

set(LIB_FSFW_NAME fsfw)
set(LIB_OS_NAME FreeRTOS)
set(FSFW_OSAL
        freertos
        CACHE STRING "OS for the FSFW")
set(FSFW_CONFIG_PATH "config_default")
add_subdirectory(fsfw)

# this comes after add_executable

target_link_libraries(${PROJECT_NAME}.elf PRIVATE fsfw FreeRTOS)
```


[Example repo](https://github.com/Curium-Five/fsfw-test)

Then install the OpenOCD from STM for debugging (ST-Link not supported otherwise, tested on Mac OS). You need homebrew:

```
git clone https://github.com/STMicroelectronics/OpenOCD
cd OpenOCD
./bootstrap
./configure --enable-stlink --disable-werror
make
sudo make install
```

Now the binary is at `/usr/local/bin/openocd`. Then edit CLion to point to the OpenOCD binary:


![](https://i.stack.imgur.com/iHdjD.png)

Now it should work.
