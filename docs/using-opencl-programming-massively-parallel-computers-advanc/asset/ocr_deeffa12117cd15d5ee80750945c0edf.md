```
1 cl::Program createProgram(cl::Context &context, std::string fname,
2     const std::string params = "") {
3     cl::Program::Sources sources;
4
5     cl::Program program;
6     std::vector < cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES > ();
7
8     std::ifstream source_file(fname.c_str());
9     std::string source_code(
10         std::istreambuf_iterator < char> (source_file),
11         (std::istreambuf_iterator < char> ()));
12     sources.insert(sources.end(),
13         std::make_pair(source_code.c_str(), source_code.length()));
14     program = cl::Program(context, sources);
15
16     try {
17         program.build(devices, params.c_str());
18     } catch (cl::Error e) {
19         std::cout << "Compilation build error log:" << std::endl <<
20         program.getBuildInfo < CL_PROGRAM_BUILD_LOG > (devices [0]) << std::endl;
21         throw e;
22     }
23
24     return program;
25 }
```

# Listing 2.47: OpenCL program compilation – C++ code