# hardware design

## overview

The total number of devices is 45:

1. **stm32f405**: 1 device
   - Main microcontroller chip for real-time applications.

2. **stm32mp13-i2c**: 1 device
   - Communication interface for low-speed peripherals.

3. **nxp,pca9547**: 2 devices
   - Multiplexes 8 I2C buses for connecting any master IC to I2C slaves.

4. **ti,mcf8315a**: 4 devices
   - Imaging devices that could represent cameras or image sensors.

5. **melexis,mlx90640**: 6 devices
   - Infrared thermal sensors for non-contact temperature measurements.

6. **st,pca9685**: 1 device
   - Controls LEDs or servo motors.

7. **st,a3g4250d**: 1 device
   - Tracks rotation or twist with a 3-axis digital gyroscope.

8. **ti,bq76920**: 1 device
   - Integrated battery monitor and protector for single-cell Li-Ion batteries.

9. **microchip,mcp23017**: 2 devices
   - 16-bit I/O expanders for the I2C bus.

10. **adi,ad5254**: 4 devices
    - Quad channel, I2C, nonvolatile memory, digital potentiometers.

11. **ltc,ltc2991**: 2 devices
    - Octal I2C voltage, current, and temperature monitors.

12. **invensense,icm20948**: 1 device
    - 9-axis MotionTracking device that combines gyroscope, accelerometer, compass, and a DMP.

13. **invensense,iam20380**: 1 device
    - High performance 3-axis gyroscope.

14. **pts,mppt**: 4 devices
    - Maximum Power Point Trackers for solar charging optimization.

15. **diodes,AP22653Q**: 8 devices
    - Single channel current-limited load switches.

16. **ti,ina202**: 4 devices
    - Zero-drift, current-sensing amplifiers with integrated comparators.

17. **pts,payload**: 4 devices
    - Payload devices connected to the system, including UART, I2C, and power control capabilities.

# hardware setup and tips

## connecting the UPSAT OBC PCB via SWD for flashing

connect all SWD pins and the 3.3 volts power line to the STLINK (on Nucleo/Disco board)

* <img width="500" alt="Screenshot 2023-07-06 at 14 29 54" src="https://github.com/Curium-Five/obc-software/assets/4999364/f0e99a8f-9579-4e35-8e3b-823ad90693c0">
* <img width="500" alt="Screenshot 2023-07-06 at 14 24 56" src="https://github.com/Curium-Five/obc-software/assets/4999364/fc7349b8-332e-4a49-9863-9de08d40cfd1">
* <img width="500" alt="Screenshot 2023-07-06 at 14 26 46" src="https://github.com/Curium-Five/obc-software/assets/4999364/e64b0371-8db8-40b9-8252-5a1165858bc4">
