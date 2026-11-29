

### 清单 2.85: 带缓存的 C++ 程序编译

```cpp
cl::Program createProgram(cl::Context &context, std::string source_code,
             const std::string params = "") {
// (1)
cl_int r;
cl::Program::Binaries binaries;
cl::Program::Sources sources;
cl::Program program;
std::vector<cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES>();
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
    std::cout << "Compilation build error (" << params << ") log." << std::endl;
    std::cout << program.getBuildInfo<CL_PROGRAM_BUILD_LOG>(devices[0]) << std::endl;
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
    std::cout << "Compilation build error (" << params << ") log." << std::endl;
    std::cout << program.getBuildInfo<CL_PROGRAM_BUILD_LOG>(devices[0]) << std::endl;
    throw e;
}
// (8)
saveBinaries(context, program, params);
}
return program;
}
```

本示例的主要部分可以在清单 2.85 中看到。该示例使用异常机制，而不是传统的 **如果-那么-否则**。首先，它尝试使用函数 **加载二进制文件** 从磁盘加载二进制程序（由 (3) 标记）。如果成功，类型为 `cl::Program` 的对象 _程序_ 将使用加载的二进制文件创建并构建（由 (4) 标记）。完成这些步骤后，二进制 OpenCL 程序即可使用。

如果出现错误，例如找不到缓存的二进制文件，则会生成异常。该异常在由 (5) 标记的块中被捕获。然后从字符串 source_code 给出的源代码（由 (6) 标记的行）加载程序。然后使用方法 cl::Program::build 进行编译和构建。如果编译成功，则使用函数 saveBinaries（由 (8) 标记的行）将二进制文件写入磁盘。函数 loadBinaries 和 saveBinaries 分别在清单 2.86 和 2.87 中。

请注意，即使可以加载二进制程序，它仍然需要构建。这允许 OpenCL 实现执行一些预处理——例如，动态链接到某些库。

二进制程序的加载可以在清单 2.86 中看到。它被封装在名为 loadBinaries 的函数中。它首先获取上下文中的设备列表。这是使用方法 cl::Context::getInfo 并由 CL_CONTEXT_DEVICES 参数化完成的。这是必要的，因为 OpenCL 允许针对指定设备进行编译。在示例中，编译在所有可用设备上执行，但也可以只针对一个设备编译。接下来，函数 loadBinaries 遍历所有设备，对于每个设备，它尝试打开由函数 generateFileName 生成名称的文件。该函数可以在清单 2.88 中看到，它仅根据设备名称生成文件名。生成文件名后，应用程序检查该文件是否存在。如果存在，则将其加载并放入程序二进制对象中。OpenCL 提供了表示二进制程序的 cl::Program::Binaries 类。如果所有所需数据都可用，它将返回一个准备好的 cl::Program::Binaries 对象。如果文件不存在或发生其他任何问题，它会抛出类型为 cl::Error 的异常。

保存二进制程序表示的函数可以在清单 2.87 中看到。它介绍了函数 saveBinaries，该函数从上下文中获取二进制程序表示并将其保存到文件中——每个程序编译过的设备一个文件。

首先，清单 2.87 中的函数 saveBinaries 获取程序编译所针对的设备列表（由 (2) 标记的行）。这是使用方法 cl::Program::getInfo 并指定 CL_PROGRAM_DEVICES 完成的。它还必须检索二进制数据的大小。这是使用相同的方法但指定 CL_PROGRAM_BINARY_SIZES 完成的。下一步是在由 (3) 标记的循环中为每个二进制程序数据分配内存。二进制文件使用带有参数 CL_PROGRAM_BINARIES 的方法 cl::Program::getInfo 获得。该方法将二进制程序表示填充到 char 数组的向量中。请注意，OpenCL 实现可以以任何格式返回此数据，因此它可以是汇编代码、x86 可执行二进制文件或其他一些数据。OpenCL 提供的唯一信息是数据的大小和数据本身。

数据的实际保存在由 (5) 标记的 for 循环中执行。它为每个设备保存二进制文件。文件名使用清单 2.88 中显示的函数 generateFileName 生成——与 loadBinaries 中使用的相同函数。

本示例的完整源代码可在附带磁盘上找到。请注意，此方法的预期用途是优化程序加载时间，因此将其用作代码混淆手段非常危险。不同版本的硬件，甚至同一硬件上的不同版本驱动程序，可以使用不同的程序表示。

### 清单 2.86: 二进制程序表示的加载

```cpp
cl::Program::Binaries loadBinaries(cl::Context &context, std::string params = "") {
  cl::Program::Binaries binaries;
  std::vector<cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES>();
  std::string bin_file_name;
  std::vector<cl::Device>::iterator d;
  char *bin_data = NULL;

  for (d = devices.begin(); d != devices.end(); ++d) {
    bin_file_name = generateFileName(*d, params);
    std::ifstream bin_file(bin_file_name.c_str(), std::ios::in | std::ios::binary);
    if (bin_file.is_open()) {
      size_t bin_size;
      char new_line;
      bin_file.read((char *)&bin_size, sizeof(bin_size));
      bin_file.read((char *)&new_line, sizeof(new_line));
      bin_data = new char[bin_size];
      bin_file.read(bin_data, bin_size);
      binaries.insert(binaries.begin(), std::make_pair(bin_data, bin_size));
      bin_file.close();
    } else {
      throw cl::Error(-999, "BinariesNotAvailable");
      break;
    }
  }
  return binaries;
}
```

### 清单 2.87: 保存二进制程序表示

```cpp
void saveBinaries(cl::Context &context, cl::Program &program,
    std::string params = "") {
// (1)
std::string bin_file_name;
std::vector<cl::Device> devices = context.getInfo<CL_CONTEXT_DEVICES>();
std::vector<size_t> bin_sizes;
std::vector<char *> bin_binaries;
std::vector<cl_device_id> bin_devices;
// (2)
bin_devices = program.getInfo<CL_PROGRAM_DEVICES>();
bin_sizes = program.getInfo<CL_PROGRAM_BINARY_SIZES>();
// (3)
for (::size_t i = 0; i < bin_sizes.size(); i++) {
bin_binaries.insert(bin_binaries.end(), new char[bin_sizes[i]]);
}
// (4)
program.getInfo(CL_PROGRAM_BINARIES, &bin_binaries);
// (5)
for (::size_t i = 0; i < devices.size(); i++) {
bin_file_name = generateFileName(devices[i], params);
std::ofstream bin_file(bin_file_name.c_str(), std::ios::out | std::ios::binary);
// (6)
if (bin_file.is_open()) {
char newLine = '\n';
bin_file.write((char *)&bin_sizes[i], sizeof(size_t));
bin_file.write((char *)newLine, sizeof(newLine));
bin_file.write(bin_binaries[i], bin_sizes[i]);
bin_file.close();
} else {
std::cout << "Error writing binary program!" << std::endl;
exit(-2);
}
}
// (7)
for (::size_t i = 0; i < bin_sizes.size(); i++) {
delete bin_binaries[i];
}
}
```

### 清单 2.88: 为二进制程序表示生成文件名的函数

```cpp
std::string generateFileName(cl::Device &device, std::string params) {
  std::string bin_file_name;
  std::string vendor_name, device_name, app_ver = __TIME__ " " __DATE__;
  device_name = device.getInfo<CL_DEVICE_NAME>();
  vendor_name = device.getInfo<CL_DEVICE_VENDOR>();
  bin_file_name = "compiled_" + app_ver + "_" + vendor_name + "_" + device_name + "_" + params + ".bin";
  for (::size_t j = 0; j < bin_file_name.length(); j++) {
    if (((bin_file_name[j] >= 'a') && (bin_file_name[j] <= 'z')) ||
        ((bin_file_name[j] >= 'A') && (bin_file_name[j] <= 'Z')) ||
        ((bin_file_name[j] >= '0') && (bin_file_name[j] <= '9')) ||
        (bin_file_name[j] == '.')) {
      bin_file_name[j] = '-';
    }
  }
  return bin_file_name;
}
```

## 2.13.4. 计算

计算是程序中完成工作的部分。大多数应用程序遵循：输入、计算、输出的模式。清单 2.89 中的示例也不例外。输入通过使用静态定义的向量来模拟，其值称为 vector1 和 vector2。结果存储在向量（数组）result 中。向量长度非常小，只有 3 个元素，但对于本示例来说已足够。首先，显示输入数据。

输入向量应放入上下文中。上下文中也应该有一个存储结果的位置。构造函数 cl::Buffer 在给定上下文中创建缓冲区。

