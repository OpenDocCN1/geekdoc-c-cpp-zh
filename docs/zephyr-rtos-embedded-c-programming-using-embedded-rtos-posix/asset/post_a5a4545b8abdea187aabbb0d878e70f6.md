
- Ability to use scalability and take advantage of the pay-as-you-go benefits of cloud computing to scale up as and when required, and also take advantage of the relative ease of cloud deployment
- The convenience of using virtual emulator and simulator devices for test automation purposes

### Disadvantages of Simulators and Emulators

- Because simulators and emulators are virtual copies and not the actual devices, the test results may not be completely accurate and possibly may be quite inaccurate.
- Hence, it is necessary to be aware of the possibility of false-positive and false-negative results.
- Not all features can be tested with emulators and simulators. Examples include features such as
  - Battery performance
  - CPU performance
  - Memory consumption
  - Video and audio quality
  - Connectivity issues involving, for example, Wi-Fi and BLE networks
  - Color display details
- Staying up to date with the underlying physical devices and their peripherals and drivers

## Summarizing Renode

- Renode is designed to be a "whole-system emulator" that can be used in continuous integration and continuous development (CI/CD) scenarios on multiple devices.
- Renode is capable of simulating systems having multiple cores and systems having multiple heterogeneous CPUs.
- Renode has built-in support for a variety of widely used network protocols.
- Renode has built-in emulation for commonly used processor architectures such as ARM, RISC-V, PowerPC, and x86.
- Renode provides a good environment for exploring Zephyr RTOS programming in a hardware-agnostic environment.
- Renode can use the same firmware as that used in production and run it against emulated cores, peripherals, and even sensors and actuators.
- The extensive networking support and multisystem emulation capabilities provided in Renode make it a good candidate for testing systems made up of multiple communicating devices.
- Using Renode makes it possible to start development firmware code before the hardware is ready and also to test the firmware on multiple different target architectures.

## CHAPTER 3 ZEPHYR RTOS APPLICATION DEVELOPMENT ENVIRONMENTS AND ZEPHYR APPLICATION BUILDING PRINCIPLES

- Using Renode can lead to faster iteration cycles by avoiding the flash loading delays inherent when loading compiled code to actual targets.
- Because Renode is built using the Mono/C# framework, it can run on multiple workstation operating systems without modification.
- Renode is focused on embedded devices, unlike QEMU, which is more focused on emulating systems designed for use with higher-level OSes (e.g., Linux computers).

The details of getting started with Renode and running Zephyr RTOS examples in Renode will be covered in a later chapter.

## References

- 1. https://crascit.com/professional-cmake/
- 2. https://ninja-build.org/manual.html
- 3. https://nrconnect.github.io/vscode-nrf-connect/guides/overview.html
- 4. ESP32 Logging library reference https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/log.html
- 5. https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/introduction.html
- 6. https://docs.zephyrproject.org/latest/develop/toolchains/zephyr_sdk.html

## CHAPTER 4

### Zephyr RTOS Multithreading

Building Zephyr application requires a basic understanding of the Zephyr build system. This involves being able to make sense of the Kconfig and devicetree files used in the sample projects and then using these files as a starting point for your own projects. Mostly, the project-specific files are relatively simple and build on the Kconfig files and devicetree files in the various parts of the Zephyr source code tree. Using the west tool hides much of the underlying complexity.

The Zephyr project provides more than just an operating system kernel. It utilizes tools for developing, releasing, and maintaining a firmware application. Tools that include CMake, a toolchain with compilers, flash and debug tools together with a Zephyr repository that has the sources for the kernel itself, protocol stacks, device drivers, filesystems, and other components.

West is a multipurpose tool. It enables the management of multiple repositories. Zephyr application development makes use of libraries and features from folders that are cloned from different repositories or projects, and it is the west tool that keeps control of which commits to use from the different projects, which, considerably, simplifies the task of adding and removing modules. The concept underlying the use of west is that of a west workspace, which contains one manifest repository and multiple projects. The manifest repository, itself, controls which commits to use from the different projects on which the application will be based. The Zephyr west tool can, importantly, also pull in code from other third-party projects such as cryptographic libraries, hardware abstraction layers (HALs), protocol stacks, and the MCUboot bootloader.

west is implemented in Python 3 and has plug-in capabilities that allow extension commands and their associated features such as build tools, code flashing tools, and debugging tools to be added in.

A west command consists of the top-level west command, which can take a number of common options, followed by a sub-command to run and then options and arguments for that sub-command:

```
west [<common-opts>] <command> [opts] [args]
```

A west workspace is a directory on a development system consisting of a .west subdirectory and a west manifest repository. The Zephyr source code is cloned onto a development system by creating a west workspace using the west init command.

A west manifest is a YAML file, usually named west.yml, which describes the projects, or the Git repositories that make up the west workspace. When working on more advanced Zephyr applications and having to maintain and track multiple versions, knowledge of Git is essential. Git, YAML, and the structure of manifest files are covered in greater depth in more advanced follow-on courses.

### Kconfig

The Zephyr project adopted the Kconfig approach used in the Linux build framework, largely because of the need to tackle the same issues as those involved in Linux kernel building, namely, having to handle a large complex code base with many components.

Typical Zephyr application projects will use only a subset of all the available components, and building a kernel with just the components required by the application will result in a smaller executable file. Kconfig is used to configure the Zephyr kernel and subsystems at build time in order to adapt the resulting kernel for specific application and platform needs.

A Zephyr application is built by linking the kernel object code formed by compiling the kernel for the specified configuration with the object code generated by compiling the code that constitutes the application (see Figure 4-1).

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_140_0.png)

### Figure 4-1. Generating an executable

This is different from Linux, where the kernel is built separately from the applications that run on a Linux platform. Applications, in Linux, run in a virtual memory space distinct from the Linux kernel memory space. They are loaded dynamically and access kernel (operating) system resources via system calls.

Kconfig files contain details of the required configuration options (often referred to as symbols). Kconfig files also specify dependencies between symbols that help determine which configurations are valid. Symbols can be grouped into hierarchy, which gives rise to a hierarchical menu and submenu structure. This makes it possible to develop graphical configuration tools that are simpler to use than an approach based on editing a large text file. When the project Kconfig file is processed, a header file autoconf.h is produced. This contains macros that can be tested at build time and used to "compile out" code for unused features. This strategy can greatly reduce the size of the final executable.

The initial configuration for an application is constructed by merging the configuration settings from three sources, namely, a BOARD-specific configuration file stored in boards/<architecture>/<BOARD>/defconfig, CMake cache entries prefixed with CONFIG_, and application configuration settings provided in a project configuration file prj.conf by default. The prj.conf files for typical projects are relatively small in size and relatively easy to understand.

### Devicetrees and Devicetree Configuration

The motivation underlying devicetrees is to minimize the number of separate projects involving devices and boards that are mostly similar but which differ in their details. In the earlier days of Linux before the devicetree framework was devised, there were many separate projects corresponding to various ARM processor-based boards, which led to a proliferation of projects, each of which had to be maintained separately. The number of processors and boards supported by Zephyr made the devicetree approach a "natural fit." When working with devicetrees, there are two types of devicetree input files: devicetree source files, which contain the devicetree itself, and devicetree bindings, which describe the contents, including data types, of a "correct" devicetree for a particular application.

The build system uses devicetree sources and bindings to generate a C header whose contents can be utilized in an actual application via the Zephyr devicetree.h API. Devicetree overlays can be used to modify larger devicetree files by overriding specific settings in the larger file. Later in this course, we will introduce the devicetree syntax and how to create suitable overlays for working with adding an I2C or SPI sensor to an application project.
