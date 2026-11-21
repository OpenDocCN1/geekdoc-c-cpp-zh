```
NVCC = nvcc
CC = g++
CUDA_LINK_FLAGS = -rdc=true -arch=compute_75 -code=sm_75
CUDA_COMPILE_FLAGS = -device-c -arch=compute_75 -code=sm_75
CC_COMPILE_FLAGS = -O3 -f/usr/include/openmpi
CC_LINK_FLAGS = -lm -lstddc++ -lmpi -l/usr/lib -lpthread -lmpi_cxx

all : aesMPI aesCuda aesCUDAStreams

aesMPI : main.o rijndael_host.o rijndael_device.o
${NVCC} ${CUDA_LINK_FLAGS} ${CC_LINK_FLAGS} $^ -o $@

main.o : main.cpp rijndael.h
${CC} ${CC_COMPILE_FLAGS} -c main.cpp

rijndael_host.o : rijndael_host.cu rijndael.h rijndael_device.h
${NVCC} ${CUDA_COMPILE_FLAGS} ${CC_COMPILE_FLAGS} -c ->
rijndael_host.cu

rijndael_device.o : rijndael_device.cu rijndael.h rijndael_device.h
${NVCC} ${CUDA_COMPILE_FLAGS} ${CC_COMPILE_FLAGS} -c ->
rijndael_device.cu

aesCUDA : aesCUDA.o rijndael_host.o rijndael_device.o
${NVCC} ${CUDA_LINK_FLAGS} ${CC_LINK_FLAGS} $^ -o $@

aesCUDA.o : aesCUDA.cu rijndael.h
${NVCC} ${CUDA_COMPILE_FLAGS} ${CC_COMPILE_FLAGS} -c aesCUDA->
.cu

aesCUDAStreams : aesCUDA.o rijndael_host_streams.o rijndael_device.o
${NVCC} ${CUDA_LINK_FLAGS} ${CC_LINK_FLAGS} $^ -o $@

rijndael_host_streams.o : rijndael_host_streams.cu rijndael.h ->
rijndael_device.h
${NVCC} ${CUDA_COMPILE_FLAGS} ${CC_COMPILE_FLAGS} -c ->
rijndael_host_streams.cu

clean:
rm *.o
```

An issue that can be encountered is that the third-party libraries to be linked with your project require the generation of “position-independent code.” This can be accomplished by the use of the -fPIC or -fPIE compiler flags. These flags cannot be passed directly to nvcc, but they have to “pass through” to the GCC compiler. The appropriate nvcc flag to achieve this is -Xcompiler ‘-fPIC’.