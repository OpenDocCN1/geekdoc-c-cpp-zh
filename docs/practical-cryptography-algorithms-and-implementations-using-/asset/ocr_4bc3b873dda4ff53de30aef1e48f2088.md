```
private:
    cl::Context Ctx;
    cl::Program Prog;
    cl::Device Dev;
    cl::CommandQueue Queue;

    void initDevice();

    template<OperationMode M> friend class
    AESOpenCLModeTraits
};

```

The AESOpenCLBase class, when instantiated, initializes the first available OpenCL device for the first available platform. This is performed by the object constructor, through the initDevice method. Notice that, in the class description, we specify a template friendship relation for the instances of the template class AESOpenCLModeTraits so that, upon specializing the trait to implement the required mode of operation, we will be able to access freely the private members of AESOpenCLBase.

Let us look at the implementation of initDevice:

```
void AESOpenCL::initDevice() {
    std::vector<cl::Platform> platforms;
    cl::Platform::get(&platforms);
    assert(!platforms.empty());

    std::vector<cl::Device> devices;
    platforms.front().getDevices(CL_DEVICE_TYPE_ALL, &devices);

    assert(!devices.empty());
    Ctx = cl::Context(devices);
    Dev = devices.front();
    Queue = cl::CommandQueue(Ctx, Dev);

    std::ifstream in("aes_kernel_file.cl");
    std::istreambuf_iterator<char> it(in);
    std::string src(it, std::istreambuf_iterator<char>());

    Prog = cl::Program(Ctx, src, true);
}
```