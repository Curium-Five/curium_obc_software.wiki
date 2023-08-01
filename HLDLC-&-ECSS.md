# HLDLC

The [High-Level Data Link Control](https://de.wikipedia.org/wiki/High-Level_Data_Link_Control) is used to be able to transmit frames over the serial UART interface. Essentially it consists of a flag delimiting the frames and an encoding/decoding scheme for the case that the flag or the escape character is part of the frame data.

# ECSS

We use the standard that followed the ECSS-E-ST-70-41A standard used in cubesat: [ECSS-E-ST-70-41C[(https://ecss.nl/standard/ecss-e-st-70-41c-space-engineering-telemetry-and-telecommand-packet-utilization-15-april-2016/). This standard is also used in Acubesat and also it is implemented in an existing [python library](https://spacepackets.readthedocs.io) which speeds up development time.