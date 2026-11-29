
The progress of the build can be viewed in a VS Code terminal window by clicking on the View ▶ Terminal menu option. When the build completes successfully, a mini-report showing the memory usage of the application will be displayed.

During the build process, behind the scenes as it were, services provided by West such as repository management and the driving of the application build process will be doing most of the work. These services are invoked internally by nRF Connect for VS Code.

To flash the application to the target board, the board, of course, must be connected to the workstation using a USB cable plugged into the correct USB port, used for programming, on the board, and connected to a USB port on the development workstation. If correctly plugged in, the board will be discoverable and will be visible in the boards listed in the Connected devices view. Clicking the Flash option in the Actions View will flash the application to the board. The details of the flashing process will be displayed in the Terminal Panel, if it is open. If all goes well, an LED on the board will be seen to be blinking.

## Introduction to the Zephyr RTOS Device Driver Model and the Zephyr RTOS Device Driver APIs and Data Structures

The kinds of Zephyr applications commonly built to gain familiarity with building multitasking Zephyr RTOS applications typically involve things such as flashing one or more LEDs, detecting button presses, and sending messages to a PC terminal over a serial (UART) port. Because Zephyr runs on hardware platforms that do not have an MMU (Memory Management Unit) and hence do not support virtual memory, the Zephyr device driver model is not the same as the device driver models found in Linux, Windows, or macOS systems. Hence, part of the process of learning Zephyr RTOS programming is to learn about the Zephyr RTOS device driver model and its associated APIs. The Zephyr device driver modelling framework has borrowed the devicetree language from Linux for specifying processor and board configurations. However, the way devicetree files are used in Zephyr RTOS is quite different from the way they are used in Linux.

## CHAPTER 3 ZEPHYR RTOS APPLICATION DEVELOPMENT ENVIRONMENTS AND ZEPHYR APPLICATION BUILDING PRINCIPLES

As already mentioned, application configuration involves both Kconfig and devicetree aspects. As a rule of thumb, the devicetree is used to describe the hardware and its boot-time configuration such as the peripherals on a board, the boot-time clock frequencies, interrupt lines, etc. Kconfig is used to configure which software support to build into the final image, for example, whether to add networking support, which drivers are needed by the application, and such.

The devicetree syntax takes a certain amount of effort and practice to master. For many projects, the devicetree details do not have to be given in full as the final devicetree can be built up from processor and target board devicetree files combined with project-specific overlays. The devicetree textual description is parsed and compiled as part of the build process. The textual devicetree syntax is illustrated in Figure 3-21.

```
/dts-v1/;
/
{
    a-node {
        subnode_label: a-sub-node {
            foo = <3>;
        };
    };
};
```

**Figure 3-21.** Devicetree .dts file example

The /dts-v1/; line means the file's contents are in version 1 of the DTS syntax. The preceding tree has three nodes: a root node named "/", a node named a-node, which is a child of the root node, and a node named a-sub-node, which is a child of a-node.

Nodes can have zero or more labels. A label can be thought of as a unique shorthand that can be used to refer to the labelled node elsewhere in the devicetree. In the preceding code snippet, a sub-node has a label subnode_label. Devicetree nodes have paths that identify their locations in the tree. A devicetree path is a string separated by slashes (/). The root node's path is a single slash "/". In general, a node path is formed by concatenating the node's ancestors' names with the name of the node itself. For example, the full path to a-sub-node is /a-node/a-sub-node.

Devicetree nodes can also have properties, which are, quite simply, name/value pairs. A property value can be any sequence of bytes. A property can be given as an array of cells, where a cell is simply a 32-bit unsigned integer. In the preceding code snippet, the node a-sub-node has a property named foo, whose value is a cell with value 3. The size and type of foo's value are implied by the enclosing angle brackets (< and >) in the DTS. Most often, devicetree nodes correspond to some piece of hardware, and the node hierarchy reflects the physical arrangement/layout of the hardware.

The devicetree also provides aliases that can be used to reference other nodes in the devicetree. It is possible to have collections of aliases. In the following devicetree snippet, the /aliases node contains properties that are aliases, in this case just a single alias. The name of the property is the name of that alias, and the value of the property is a reference to a node in the devicetree. The & is analogous to C's address of operator.

```
/ {
        aliases {
                subnode_alias = &subnode_label;
        };
};
```

The preceding code snippet assigns the node a-sub-node, referenced by its label subnode_label to the alias subnode_alias.

The Zephyr devicetree build process generates a C header that contains the required devicetree data abstracted behind a C macro API framework. Information about a particular devicetree node can be obtained via the corresponding C macro, which is referred to as a node identifier for that device. The two common macros used in practice are DT_NODELABEL(), which is used to access a node via its label, and DT_ALIAS(), which is used to access a node via an alias. An alias can be thought of as an abbreviation of a full node label and can be used as an easier-to-remember label as opposed to having to provide a full path. Using the preceding snippet, the node identifier of the a-sub-node could be obtained via DT_NODELABEL(subnode_label).

The DT_PROP() macro can be used to retrieve the value assigned to a certain devicetree property. For example, to get the value assigned to the foo property, the macro DT_PROP(DT_NODELABEL(subnode_label), foo) could be used.

A specific devicetree node is referenced by the full path to that node in the devicetree, for example, /external-bus/ethernet@0, where a user wishes to obtain an answer to a question such as “which device is eth0?” having to provide a full path may involve time spent searching through the devicetree. An aliases node can be thought of as providing a shorter user and application-friendly alias for the full device path, for example:

```
aliases {
    ethernet0 = &eth0;
    serial0 = &serial0;
};
```

Writing a Zephyr application may involve getting a driver-level struct device corresponding to a particular devicetree node. The following example, based on the Zephyr documentation, illustrates how this can be done in application code. It is based on the following example devicetree fragment pertaining to a serial device serial@40002000:

```
/ {
    soc {
        serial0: serial@40002000 {
            status = "okay";
            current-speed = <115200>;
            /* ... */
        };
    };

    aliases {
        my-serial = &serial0;
    };

    chosen {
        zephyr,console = &serial0;
    };
};
```

The /chosen node is a special node that contains properties that have values describing system-wide settings, and the DT_CHOSEN() macro can be used to get the node identifier for a chosen node.

Devicetree nodes can be referenced using the ampersand (&) character and the label.

To overwrite a property, the node has to be referenced using the ampersand character and the label. Devicetree entries occurring later in the devicetree overwrite earlier entries (the sequence order is important).
