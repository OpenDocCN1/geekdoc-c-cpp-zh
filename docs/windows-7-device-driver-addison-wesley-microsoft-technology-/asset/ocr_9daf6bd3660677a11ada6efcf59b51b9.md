+   6.7.5 I/O Targets .................................................... 156
+   6.7.6 Creating Buffers for I/O Requests ........................ 157
+   6.7.7 Canceled and Suspended Requests ........................ 158
+   6.7.8 Completing I/O Requests .................................... 160
+   6.7.9 Self-Managed I/O ............................................... 161
+   6.7.10 Accessing IRPs and WDM Structures ...................... 161

# Chapter 7 Plug and Play and Power Management ................... 163

+   7.1 Plug and Play and Power Management Overview ............ 163
+   7.2 Device Enumeration and Startup ............................... 164
+      7.2.1 Startup Sequence for a Function or Filter Device Object ..... 165
+      7.2.2 Startup Sequence for a Physical Device Object ................ 166
+      7.2.3 Device Power-Down and Removal ................................ 167
+   7.3 WMI Request Handler .............................................. 172
+   7.4 Synchronization Issues ........................................... 173
+      7.4.1 Synchronization Scope ............................................ 175
+      7.4.2 Execution Level .................................................... 177
+      7.4.3 Locks .................................................................... 178
+      7.4.4 Interaction of Synchronization Mechanisms .................... 179
+   7.5 Security .................................................................... 180
+      7.5.1 Safe Defaults ........................................................ 180
+      7.5.2 Parameter Validation .............................................. 180
+      7.5.3 Counted UNICODE Strings ........................................ 181
+      7.5.4 Safe Device Naming Techniques ................................ 181

# Chapter 8 Kernel Mode Installation and Build ................... 183

+   8.1 WDK Build Tools .................................................... 183
+   8.2 Build Environment .................................................. 185
+   8.3 Building a Project ................................................... 186
+   8.4 Building Featured Toaster ........................................ 187
+      8.4.1 Makefile and Makefile.inc ...................................... 187
+      8.4.2 The Sources File ................................................... 188
+      8.4.3 The Build ............................................................ 190
+   8.5 Installing a KMDF Driver ........................................... 190
+      8.5.1 The WDF Co-Installer ............................................ 191
+      8.5.2 The INF ................................................................ 191
+      8.5.3 INFs for KMDF Drivers ........................................... 192
+      8.5.4 wdffeatured.inf .................................................... 192