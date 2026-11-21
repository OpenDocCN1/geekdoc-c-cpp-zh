

```cpp
92   }
93   
94   // *********************************************************************
95   // OpenCL related parts
96   // *********************************************************************
97   
98   // Host function that allocates the memory and launches
99   // the GPU kernel
100  void hostFE (shared_ptr < Image > img, shared_ptr < LoadMonitor > mon)
101  {
102  BlockDescriptor work;
103  cl_int errNum;
104  cl_device_id devID;
105  cl_context context;
106  cl_event kernelComplete;
107  
108  // context and queue setup
109  setupDevice (context, q, NULL, devID, CL_DEVICE_TYPE_GPU);
110  
111  // read program source and build it
112  if (setupProgramAndKernel (devID, context, "kernel.cl", pr,
113  "mandelKernel", kern))
114  {
115  if (pr != 0)
116  printf ("Error: %s\n", getCompilationError (pr, devID));
117  cleanup ();
118  return;
119  }
120  
121  // check if SVM is supported
122  char attr[20];
123  size_t attrlen;
124  clGetDeviceInfo (devID, CL_DEVICE_VERSION, 20, (void *) attr, &
125  attrlen);
126  if (attr[7] == '1') // Character at position 7 is the OpenCL major version
127  clSupport = false;
128  
129  int threadX, threadY;
130  
131  // main thread loop
132  while (mon->getNextBlock (work, true))
133  {
134  gpuBlocks++;
135  // memory allocation and some initializations done only during
136  // the first iteration
137  if (data == 0)
138  {
139  if (OCL2support)
140  {
141  data = (unsigned char *) clSVMAlloc (context,
142  CL_MEM_READ_WRITE, work.width * work.height * sizeof(unsigned char), 0);
143  }
144  else {
145  d_data = clCreateBuffer (context, CL_MEM_READ_WRITE, work.width *
146  work.height * sizeof (unsigned char),
147  NULL, &errNum);
148  data = new unsigned char[work.width * work.height];
149  }
150  threadX = (int) ceil (work.width * 1.0 / THR_BLK_X);
151  threadY = (int) ceil (work.height * 1.0 / THR_BLK_Y);
152  threadX = (threadX + BLOCK_SIDE - 1) / BLOCK_SIDE;
153  threadY = (threadY + BLOCK_SIDE - 1) / BLOCK_SIDE;
154  }
155  if (OCL2support)
156  errNum = clSetKernelArgSVMPointer (kern, 0, data);
157  else
158  errNum = clSetKernelArg (kern, 0, sizeof (cl_mem), (void *) &data);
159  errNum |= clSetKernelArg (kern, 1, sizeof (double), (void *) &
160  work.upperx);
161  errNum |= clSetKernelArg (kern, 2, sizeof (double), (void *) &
162  work.uppery);
163  errNum |= clSetKernelArg (kern, 3, sizeof (double), (void *) &
164  work.stepx);
165  errNum |= clSetKernelArg (kern, 4, sizeof (double), (void *) &
166  work.stepy);
167  errNum |= clSetKernelArg (kern, 5, sizeof (int), (void *) &
168  work.width);
169  errNum |= clSetKernelArg (kern, 6, sizeof (int), (void *) &
170  work.height);
171  if (isError (errNum, "Failed to set kernel parameters"))
172  {
173  cleanup ();
174  return ;
175  }
176  size_t idxSpace[] = { threadX, threadY };
177  size_t localWorkSize[] = { BLOCK_SIDE, BLOCK_SIDE };
178  // launch GPU kernel
179  errNum = clEnqueueNDRangeKernel (q, kern, 2, NULL, idxSpace,
180  localWorkSize, 0, NULL, &kernelComplete);
181  if (isError (errNum, "Failed to launch kernel"))
182  {
183  cleanup ();
184  return ;
185  }
186  }
187  
188  if ( !OCL2support )
189  errNum = clEnqueueReadBuffer ( q, d_data, CL_TRUE, 0, work.width *
190  work.height * sizeof ( unsigned char ), data, 0, NULL, NULL );
191  else
192  {
193  // wait for the kernel to finish
194  cl_event evlist[ ] = { kernelComplete };
195  errNum = clWaitForEvents ( 1, evlist );
196  if ( !isError ( errNum, "Failed to wait for event" ) )
197  {
198  cleanup ( );
199  return ;
200  }
201  }
202  
203  // copy results into QImage object
204  for ( int j = 0; j < work.height; j++ )
205  for ( int i = 0; i < work.width; i++ )
206  {
207  int color = data[ j * work.width + i ];
208  img->setPixel ( work.startCol + i, work.startRow + j, qRgb ( 255 - color, 255 - color, 255 - color ) );
209  }
210  
211  // clean up allocated memory
212  cleanup ( );
213  }
214  
215 /**********************************************************************
216 int main ( int argc, char *argv[ ] )
217 {
218 double upperCornerX, upperCornerY;
219 double lowerCornerX, lowerCornerY;
220 
221 upperCornerX = atof ( argv[ 1 ] );
222 upperCornerY = atof ( argv[ 2 ] );
223 lowerCornerX = atof ( argv[ 3 ] );
224 lowerCornerY = atof ( argv[ 4 ] );
225 
226 int imgx = 3840, imgy = 2160;
227 if ( argc > 6 )
228 {
229 imgx = atoi ( argv[ 5 ] );
230 imgy = atoi ( argv[ 6 ] );
231 }
232 
233 shared_ptr < QImage > img = make_shared < QImage > ( imgx, imgy,
234 QImage::Format_RGB32 );
235 shared_ptr < LoadMonitor > mon = make_shared < LoadMonitor > ( upperCornerX, upperCornerY, lowerCornerX, lowerCornerY, imgx,
236 imgy );
237 // create and start the host threads
238 int numHostThr = thread::hardware_concurrency () - 1; // One will be used to control the device
239 unique_ptr < thread > hostThr[numHostThr];
240 for ( int i = 0; i < numHostThr; i++ )
241 hostThr[i] = make_unique < thread > ( hostThread, img, mon);
242 hostFE ( img, mon ); // use the master thread to control the device
243 // wait for remaining threads to finish
244 for ( int i = 0; i < numHostThr; i++ )
245 hostThr[i]->join ();
246 img->save ( "mandel.png", "PNG", 0 );
247 }
```

主函数（从第206行开始）首先创建所有线程共享的两个对象，即用于管理图像数据的QImage实例（第223行）和用于划分负载的LoadMonitor实例（第224行）。线程数等于逻辑核心数减去处理设备/GPU的一个线程（第227行），由第229–230行的循环创建和初始化。

CPU线程执行hostThread函数（第77–92行）。后者使用while循环调用监视器的getNextBlock方法，并通过第83–90行的嵌套循环处理其分配的行集。

主线程通过在第232行调用主机前端hostFE函数来管理设备。hostFE函数（第99–203行）经历与清单7.21中的hostFE函数相同的步骤，例外在于操作被分为两组：一组用于设备设置和代码编译（第107–124行），另一组位于第130–200行的“监视器轮询”while循环内部，用于设置内核参数、调用内核并收集结果。

## 7.11.3 在主机和设备上使用OpenCL进行曼德尔布罗特集的混合计算

使OpenCL区别于CUDA的一个特性是，OpenCL也可以用于针对CPU。唯一需要的是一个驱动程序，如第7.1节所述。

配备CPU驱动程序后，我们可以通过明确定义仅两个线程来获得前一程序的功能等价物：一个用于处理OpenCL设备部署，另一个用于处理OpenCL CPU执行。可为此目的使用Intel OpenCL驱动程序（可于 https://software.intel.com/content/www/us/en/develop/articles/opencl-drivers.html 获取，最后访问时间：2021年12月）。

以下清单中的代码正是如此，它将所有与OpenCL相关的变量和代码封装在从第22行开始的`HostFE`类中。目标是能够从此类实例化两个对象：一个用于CPU（第76行）和一个用于GPU（第78行）。第76行创建第一个无名对象，负责实例化一个OpenCL CPU设备（`CL_DEVICE_TYPE_CPU`）并将其传递给一个线程。主线程通过在第79行调用第二个对象的`operator()`方法来处理GPU设备实例化。

`BlockDesc`结构与清单7.22中报告的相同。对于`LoadMonitor`类，唯一的区别是在调用`getNextBlock()`时不再区分设备和主机，因为分配给CPU的负载涉及所有核心而非单个核心。

### 清单7.24：使用混合执行进行曼德尔布罗特集合联合计算的主机代码

```cpp
// File : mandelOpenCL_hybrid/main.cpp

bool
loadMonitor::getNextBlock(BlockDesc & d)
{
	lock_guard < mutex > lg (1);

	if (currentCol == width)
		return false;

	d.upperY = upperY;
	d.upperX = upperX + xStep * currentCol;
	d.stepX = xStep;
	d.stepY = yStep;
	d.height = height;
	d.startCol = currentCol;
	int toAlloc = (width - currentCol >= DEVICEALLOC) ? DEVICEALLOC : width - currentCol;
	currentCol += toAlloc;
	d.width = toAlloc;
	return true;
}
//********************************************************************************
class HostFE
{
	private:
	cl_context cont = 0; // initialize for cleanup check
	cl_command_queue q = 0;
	cl_program prg = 0;
	cl_kernel kern = 0;
	bool OCL2support = true;
	unsigned char *data = 0; // image data
	cl_mem d_data = 0; // image data if OpenCL 2.0 is not supported
	shared_ptr < cl::Image > img;
	shared_ptr < cl::Buffer > mon;
	cl_device_type t;
```

