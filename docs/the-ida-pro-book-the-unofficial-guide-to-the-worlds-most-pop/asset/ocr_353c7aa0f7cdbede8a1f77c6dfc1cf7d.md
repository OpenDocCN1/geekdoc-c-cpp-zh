understanding of the underlying assembly. Once we spend some time considering how our example algorithm works, we might shorten the preceding IDC script to the following:

```
```
    auto var_4, addr;
    for (var_4 = 0; var_4 < 0xc3c1; var_4++) {
        addr = 0x8048880 + var_4;
        PatchByte(addr, Byte(addr) ^ 0x4b);
    }
```
```

As an alternative, if we did not wish to modify the database in any way, we could replace the PatchByte function with a call to Message if we were dealing with ASCII data, or as an alternative we could write the data to a file if we were dealing with binary data.

# IDAPython

IDAPython is a plug-in developed by Gergely Erdelyi that integrates a Python interpreter into IDA. Combined with supplied Python bindings, this plug-in allows you to write Python scripts with full access to all of the capabilities of the IDC scripting language. One clear advantage gained with IDAPython is access to Python's native data-handling capabilities as well as the full range of Python modules. In addition, IDAPython exposes a significant portion of IDA's SDK functionality, allowing for far more powerful scripting than is possible using IDC. IDAPython has developed quite a following in the IDA community. Ilak's blog$^{11}$ contains numerous interesting examples of problem solving with Python scripts, while questions, answers, and many other useful IDAPython scripts are frequently posted in the forums at OpenRCE.org.$^{12}$ In addition, third-party tools such as BinNavi$^{13}$ from Zynamics rely on IDA and IDAPython in order to perform various subtasks required by the tools.

Since IDA 5.4, Hex-Rays has been including IDAPython as a standard plug-in. Source code for the plug-in is available for download on the IDA-Python project page,$^{14}$ and API documentation is available on the Hex-Rays website.$^{15}$ IDA enables the plug-in only when Python is found to be installed on the computer on which you are running IDA. The Windows version of IDA ships with and installs a compatible version of Python,$^{16}$ while the Linux and OS X versions of IDA leave proper installation of Python up to you. On Linux, the current version of IDA (6.1) looks for Python 2.6. IDAPython is compatible with Python 2.7, and IDA will work just fine if you create symlinks

+   11. See `http://www.hexblog.com`.
+   12. See `http://www.openrce.org/articles/`.
+   13. See `http://www.zynamics.com/binnavi.html`.
+   14. See `http://code.google.com/p/idapython/`.
+   15. See `http://www.hex-rays.com/idapro/idapython_docs/index.html`.
+   16. See `http://www.python.org/`.