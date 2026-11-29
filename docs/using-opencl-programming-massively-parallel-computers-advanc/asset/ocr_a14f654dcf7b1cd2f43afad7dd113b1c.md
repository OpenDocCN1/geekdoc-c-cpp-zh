```
std::vector < cl::Platform > platforms; // list of available platforms
cl::Context_properties context_properties [3];
// First we have to obtain available platforms
cl::Platform::get(&platforms);
// next we have to select one platform, we can choose first one available.
context_properties [0] = (cl_context_properties)CL_CONTEXT_PLATFORM;
context_properties [1] = (cl_context_properties)(platforms [0])();
context_properties [2] = (cl_context_properties)0;
// now we can initialize our contextual context
context = cl::Context(CL_DEVICE_TYPE_ALL, context_properties);
// next we have to prepare command queue
contextDevices = context.getInfo < CL_CONTEXT_DEVICES > ();
// next we have to prepare command queue
queue = cl::CommandQueue(context, contextDevices [0]);
```

Listing 2.82: Initialization of necessary objects

The program is represented by the _program_ variable. It will store the compiled program – in this example, it is only one kernel. This kernel is represented by the variable _vectSumKernel_.

# ## 2.13.1. Initialization

Initialization steps common for many OpenCL applications are in listing 2.82. A few temporary variables are used in initialization – _platforms_ and _context_properties_. The first one is used for storing a list of available platforms and is set by the `cl::Platform::get` method. The second variable stores the properties that will be used to create a new context. Properties is a list of `cl_context_properties` values. The end of this list is marked by the 0 value. In the example, the only information stored in this list is the selected platform. It is the first platform available. The context is created by the constructor `cl::Context`. It takes the type of devices that will be included in the context and the list of properties.

Next, the command queue is created. The command queue is the element that actually executes commands on the devices. The host cannot directly call kernels; it has to put them in a queue. It is also possible to define multiple command queues.

# ## 2.13.2. Preparation of OpenCL Programs

The kernel is the same as in the C example; it can be seen in listing 2.83. The kernel source is stored in a variable called _vectSumSrc_. This approach has the benefit of being very simple, but after any change to the kernel code, the whole project must be recompiled.

The compilation process is shown in listing 2.84. It consists of four steps; load the sources into a list of sources, create a program, compile it and create a kernel object from the program. `cl::Program::Sources` is actually a vector of pairs: string and its length. The second step is done by the constructor `cl::Program`. It takes the context – the program will exist within this context – and the list of sources. This