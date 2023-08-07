# HLDLC

The [High-Level Data Link Control](https://de.wikipedia.org/wiki/High-Level_Data_Link_Control) is used to be able to transmit frames over the serial UART interface. Essentially it consists of a flag delimiting the frames and an encoding/decoding scheme for the case that the flag or the escape character is part of the frame data.

# ECSS

We use the standard that followed the ECSS-E-ST-70-41A standard used in cubesat: [ECSS-E-ST-70-41C](https://ecss.nl/standard/ecss-e-st-70-41c-space-engineering-telemetry-and-telecommand-packet-utilization-15-april-2016/). This standard is also used in Acubesat and also it is implemented in an existing [python library](https://spacepackets.readthedocs.io) which speeds up development time. Also an [C++ library](https://acubesat.gitlab.io/obc/ecss-services/docs/usage-mcu.html#md_docs_usage_with_microcontroller) is implemented by the Acubesat team.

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