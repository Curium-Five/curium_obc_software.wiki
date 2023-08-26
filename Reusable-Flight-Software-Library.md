There is a doctoral thesis that contains a good overview in chapter 3: [link](https://elib.uni-stuttgart.de/handle/11682/11222). The code is published [here](https://egit.irs.uni-stuttgart.de/fsfw/fsfw) and might be suitable for usage by us. It was used in at least three very well developed satellite projects. Links to code repos: Flying Laptop, [SOURCE](https://git.ksat-stuttgart.de/source), [EIVE](https://egit.irs.uni-stuttgart.de/eive).

Also there is a nice blogpost giving an overview [here](https://robamu.github.io/post/gsoc-post/).

This gives a good overview how it makes software development easier by providing base structures:


![](https://robamu.github.io/img/gsoc-post/software_schematic.png)

A beautiful example of implementation in [SOURCE](https://git.ksat-stuttgart.de/source/sourceobsw/-/tree/main/mission). E.g. check out the device handler classes for the hardware components [here](https://git.ksat-stuttgart.de/source/sourceobsw/-/tree/main/mission/devices).

## using it on MacOS

configure cubestm project with makefile. This is a new feature, you need the [latest CubeIDE (13.1)](https://www.st.com/en/development-tools/stm32cubeide.html#get-software)
```
brew install armmbed/formulae/arm-none-eabi-gcc
```