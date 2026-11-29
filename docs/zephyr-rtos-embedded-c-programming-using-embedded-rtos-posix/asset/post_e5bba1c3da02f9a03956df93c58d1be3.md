
```c
#endif

/* Display sensor data and erase previous data */
printf("\0033\0144");
printf("X-NUCLEO-IKS01A2 sensor dashboard\n\n");
/* lsm6dsl accel */
printf("LSM6DSL: Accel (m.s-2):"
       " x: %.1f, y: %.1f, z: %.1f\n",
       sensor_value_to_double(&accel[0]),
       sensor_value_to_double(&accel[1]),
       sensor_value_to_double(&accel[2]));
/* lsm6dsl gyro */
printf("LSM6DSL: Gyro (dps):"
       " x: %.3f, y: %.3f, z: %.3f\n",
       sensor_value_to_double(&gyro[0]),
       sensor_value_to_double(&gyro[1]),
       sensor_value_to_double(&gyro[2]));
#ifdef CONFIG_LSM6DSL_EXT0_LPS22HB
printf("LSM6DSL: Temperature: %.1f C\n",
       sensor_value_to_double(&temp));
printf("LSM6DSL: Pressure:%.3f kPa\n",
       sensor_value_to_double(&press));
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LIS2MDL
printf("LSM6DSL: Magn (gauss):"
       " x: %.3f, y: %.3f, z: %.3f\n",
       sensor_value_to_double(&magn[0]),
       sensor_value_to_double(&magn[1]),
       sensor_value_to_double(&magn[2]));
#endif
#ifdef CONFIG_LSM6DSL_TRIGGER
    printk("%d: lsm6dsl acc trig %d\n",
           cnt++, lsm6dsl_trig_cnt);
#endif
    k_sleep(K_MSEC(2000));
}
}
}
```

## Summary

This chapter introduced the Zephyr RTOS device driver model and the key role played in it by devicetrees. The devicetree syntax was reviewed and also the use of binding files (which are written in YAML syntax) to describe the rules to be obeyed by the devicetree contents, including data types. The process of generating the devicetree-based device header files and how these are used in actual applications was reviewed. The basics of the I2C and SPI protocols were reviewed, and, finally, an example involving an application using an actual I2C sensor device was explored.

## References

- 1. By Em3rgent0rdr - Own work, CC0 https://commons.wikimedia.org/w/index.php?curid=134759387
- 2. www.electronicshub.org/how-to-use-i2c-in-stm32f103c8t6/
- 3. https://github.com/devicetree-org/devicetree-specification/releases/download/v0.4-rc1/devicetree-specification-v0.4-rc1.pdf
- 4. Zephyr project devicetree documentation https://docs.zephyrproject.org/2.7.5/guides/dts/intro.html
- 5. Zephyr Developer Summit (2021) presentation. "A deep dive into the Zephyr 2.5 (and 2.6) device model www.youtube.com/watch?v=sWaxQyIGeBY
- 6. Zephyr\samples\shields\x_nucleo_iks01a2\sensorhub\
- 7. www.st.com/resource/en/datasheet/lsm6dsl.pdf
- 8. https://docs.zephyrproject.org/latest/build/dts/api/bindings/i2c.nordic,nrf-twim.html
- 9. https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrfx/drivers/twim/index.html

## Building Zephyr RTOS Applications Using Renode

When developing relatively complex embedded systems applications, it can be useful to start developing firmware and application software before actual hardware is available. Development kits based on the selected target processor are useful but are limited because they may not support all the peripherals that will be used in the actual application. Many development kits support the addition (plugging in) of peripherals either because they provide Arduino connectors to which shields containing the needed peripherals can be used or because they provide connectors such as PMod [1] connectors or Mikroe [2] connectors for attaching various sensors and peripherals. An alternative approach is to use an emulator such as Renode to emulate the target system and develop and test application code on.

The use of Zephyr RTOS in the development of IoT embedded applications, in other words, applications that involve multiple devices that are part of a network which can involve both wired and wireless communications links, is growing rapidly, driven by the adoption of Zephyr RTOS by companies such as Nordic, STM, Microchip, and Silabs.

More and more complex applications are being developed to tighter and tighter development deadlines. Some of the applications have safety-critical and security applications in addition to having to satisfy real-time requirements. There is therefore a need to develop and test application code and associated firmware in parallel with the development of the hardware.

Modern continuous integration and continuous delivery approaches depend on being able to automate testing, version control, and delivery. Testing and test automation can benefit from the availability of a powerful and extensible emulator such as Renode.

In addition to being used for developing and testing networked multi-node applications, Renode can be used for the development of single node applications, especially where actual target boards are not yet available.

An emulator is not the same thing as a simulator. A good way of distinguishing between the two is to imagine a car simulator or flight simulator. If the car or flight simulator could actually carry the user from place to place, it would be an emulator.

Complex application development may involve part simulation and part emulation, for instance, emulating a microcontroller core, but simulating peripherals and sensors or communications links.

To place Renode in context, it is important to distinguish between simulators and emulators and to consider the advantages and disadvantages of using emulators and simulators in the development of embedded systems applications.

| | Emulator | Simulator |
|---|---|---|
| Purpose | Substitutes an actual device | Reveals application behavior |
| Coding | Both assembler and compiled high level language code | High-level language using the simulator API |
| Environment being imitated | Both software and hardware aspects | End behavior of the software (what the user will experience) |
| Performance | Can be slow | Typically, runs compiled code, hence faster |
| Use cases | Testing at the level of detailed internal behavior | Testing the external (visible/experienced) behavior |

## Simulator Use Cases

- Developing software when the target devices have not been decided on or are not available, or are expensive
- When evaluating how an application interacts with users or some external environment
- Checking effects of using different kinds of peripheral, for example:
  - Using UI (User Interface) devices with different screen sizes and different screen resolutions

## Emulator Use Cases

- Checking how application software interacts with the hardware or a combination of the hardware and an OS (Operating System)
- Note: It may not be possible to emulate all hardware units.
- In continuous integration testing approaches, for example, when using an Agile development methodology where there is a requirement to carry out testing during the early stages of the project life cycle
- Emulator-based automation testing makes it possible to test in parallel with the development process life cycle
- More powerful/insightful debugging involving measuring things such as:
  - CPU load
  - Memory consumption
  - Network loads

## Advantages of Simulators and Emulators

- Saving money when testing network application performance as it is not necessary to actually build and administer a physical network
- Ability to use scalability and pay-as-you-go benefits of cloud computing to scale up as needed
  - As well as relative ease of cloud deployment
- The convenience of using virtual emulator and simulator devices for test automation purposes

## Disadvantages of Simulators and Emulators

- Because simulators and emulators are virtual copies and not the actual devices, the test results may not be completely accurate. It will be necessary to be aware of the possibility of false-positive and false-negative results.
- Not all features can be tested with emulators and simulators, for example:
  - Battery performance
  - CPU performance
  - Memory consumption
  - Video and audio quality
  - Connectivity issues involving, for example, Wi-Fi and BLE networks
  - Color display details
- Staying up to date with the underlying physical devices and their peripherals and drivers.

## Renode

- Renode [3] is designed to be a “whole-system emulator” that can be used in continuous integration and continuous development (CI/CD) scenarios on multiple devices.
- It is capable of simulating systems with multiple cores and multiple heterogeneous CPUs.
