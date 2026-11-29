3.1.2 Detecting Available Extensions from API . . . . . . . . . . . . . . . . 148

3.1.3 Using Runtime Extension Functions . . . . . . . . . . . . . . . . . . 149

3.1.4 Using Extensions from OpenCL Program . . . . . . . . . . . . . . . . 153

# 3.2 Debugging OpenCL codes . . . . . . . . . . . . . . . . . . . . . . . . 155

3.2.1 Printf . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 155

3.2.2 Using GDB . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 157

# 3.3 Performance and Double Precision . . . . . . . . . . . . . . . . . . . 162

3.3.1 Floating Point Arithmetics . . . . . . . . . . . . . . . . . . . . . 162

3.3.2 Arithmetics Precision – Practical Approach . . . . . . . . . . . . . 165

3.3.3 Profiling OpenCL Application . . . . . . . . . . . . . . . . . . . . 172

3.3.4 Using the Internal Profiler . . . . . . . . . . . . . . . . . . . . . 173

3.3.5 Using External Profiler . . . . . . . . . . . . . . . . . . . . . . . 180

3.3.6 Effective Use of Memories – Memory Access Patterns . . . . . . . . . 183

3.3.7 Matrix Multiplication – Optimization Issues . . . . . . . . . . . . . 189

# 3.4 OpenCL and OpenGL . . . . . . . . . . . . . . . . . . . . . . . . . . 194

3.4.1 Extensions Used . . . . . . . . . . . . . . . . . . . . . . . . . . 195

3.4.2 Libraries . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 196

3.4.3 Header Files . . . . . . . . . . . . . . . . . . . . . . . . . . . . 196

3.4.4 Common Actions . . . . . . . . . . . . . . . . . . . . . . . . . . 197

3.4.5 OpenGL Initialization . . . . . . . . . . . . . . . . . . . . . . . 198

3.4.6 OpenCL Initialization . . . . . . . . . . . . . . . . . . . . . . . 201

3.4.7 Creating Buffer for OpenGL and OpenCL . . . . . . . . . . . . . . . 203

3.4.8 Kernel . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 209

3.4.9 Generating Effect . . . . . . . . . . . . . . . . . . . . . . . . . 213

3.4.10 Running Kernel that Operates on Shared Buffer . . . . . . . . . . . 215

3.4.11 Results Display . . . . . . . . . . . . . . . . . . . . . . . . . 216

3.4.12 Message Handling . . . . . . . . . . . . . . . . . . . . . . . . . 218

3.4.13 Cleanup . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 219

3.4.14 Notes and Further Reading . . . . . . . . . . . . . . . . . . . . . 221

# 3.5 Case Study – Genetic Algorithm . . . . . . . . . . . . . . . . . . . . 221

3.5.1 Historical Notes . . . . . . . . . . . . . . . . . . . . . . . . . 221

3.5.2 Terminology . . . . . . . . . . . . . . . . . . . . . . . . . . . . 221

3.5.3 Genetic Algorithm . . . . . . . . . . . . . . . . . . . . . . . . . 222

3.5.4 Example Problem Definition . . . . . . . . . . . . . . . . . . . . . 225

3.5.5 Genetic Algorithm Implementation Overview . . . . . . . . . . . . . 225

3.5.6 OpenCL Program . . . . . . . . . . . . . . . . . . . . . . . . . . 226

3.5.7 Most Important Elements of Host Code . . . . . . . . . . . . . . . . 234

3.5.8 Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 241

3.5.9 Experiment Results . . . . . . . . . . . . . . . . . . . . . . . . . 241

# A Comparing CUDA with OpenCL . . . . . . . . . . . . . . . . . . . . . . . 245

# A.1 Introduction to CUDA . . . . . . . . . . . . . . . . . . . . . . . . . 245

A.1.1 Short CUDA Overview . . . . . . . . . . . . . . . . . . . . . . . . 245

A.1.2 CUDA 4.0 Release and Compatibility . . . . . . . . . . . . . . . . . 245

A.1.3 CUDA Versions and Device Capability . . . . . . . . . . . . . . . . . 247

# A.2 CUDA Runtime API Example . . . . . . . . . . . . . . . . . . . . . . . 249

A.2.1 CUDA Program Explained . . . . . . . . . . . . . . . . . . . . . . . 251