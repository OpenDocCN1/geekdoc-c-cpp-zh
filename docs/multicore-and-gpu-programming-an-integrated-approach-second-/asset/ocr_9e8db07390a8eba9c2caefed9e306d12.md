![](bbox=[0.22, 0.1, 0.85, 0.6])

FIGURE 6.7 An example of CUDA's separate compilation process. It is assumed that the project is made up of three source code files: two containing device code (a.cu and b.cu) and one containing host code only (.cpp). The box labels ("A", etc.) match the ones used in Fig. 6.5.

parameters match the ones that are typically used by the GNU C/C++ compiler. These include -o for specifying the output destination file, -l for specifying libraries, -c for restricting the process to compilation but not linking, -O for optimization, -q for debugging information inclusion, -I for specifying include file directories, and -L for specifying library file directories.

As an example, let us consider a project made up of the following source code files, that will run on a Turing device:

+   - d.cuh: Header file for the device functions defined in a.cu and b.cu.
+   - a.cu: File containing a set of kernels.