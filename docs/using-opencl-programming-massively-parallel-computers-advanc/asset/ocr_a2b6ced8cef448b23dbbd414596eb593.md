```
cl::Program createProgram(cl::Context &context, std::string source_code,
             const std::string params = "") {
// (1)
cl::int r;
cl::Program::Binaries binaries;
cl::Program::Sources sources;
cl::Program program;
std::vector<cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES> ();
// (2)
try {
    (3)
    binaries = loadBinaries(context, params);
}
// (4)
program = cl::Program(context, devices, binaries);
try {
    program.build(devices, NULL);
} catch (cl::Error e) {
    std::cout << "Compilation build error (" << params << ") log." <<
    std::cout << program.getBuildInfo <CL_PROGRAM_BUILD_LOG> (devices [0]) <<
    std::endl;
    throw e;
}
// (5)
} catch (cl::Error &e) {
    (6)
    sources.insert(sources.end(),
    std::make_pair(source_code.c_str(), source_code.length()));
}
// (7)
program = cl::Program(context, sources, &r);
try {
    program.build(devices, params.c_str());
} catch (cl::Error e) {
    std::cout << "Compilation build error (" << params << ") log." <<
    std::endl << program.getBuildInfo <CL_PROGRAM_BUILD_LOG> (devices [0]) <<
    std::endl;
    throw e;
}
// (8)
saveBinaries(context, program, params);
}
return program;
}
```

# Listing 2.85: Program compilation with cache in C++

The main part of this example can be seen in listing 2.85. The example uses an exceptions mechanism instead of the traditional **if-then-else**. First, it tries to load a binary program from a disk using function **loadBinaries** (marked by (3)). If it goes well, the object _program_ of type `cl::Program` is created and built using the loaded binaries (marked by (4)). After these steps, the binary OpenCL program is ready to use.

If there are errors, for example, if cached binary files cannot be found, then the