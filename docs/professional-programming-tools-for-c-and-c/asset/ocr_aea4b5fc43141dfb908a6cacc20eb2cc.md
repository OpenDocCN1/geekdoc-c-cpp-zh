+   5. Your build system and number of installation and build steps should be simple enough for your target audience to use.

# # Wrangling Shared Libraries

Shared (dynamically linked) libraries are probably the biggest issue for C and C++ code distribution. Your ideal tactic for distribution and future-proofing your program is to reduce the number of libraries that your program uses. A small dose of not invented here syndrome can help with that.

+   1. Determine all of your release binary's dependencies. Beware! Dependencies may also have dependencies, and you should itemise these too.

+   2. Think about removing libraries from your project that you can replace with small drop-in libraries or by writing the required functions yourself. This protects you from future licence issues, and loss-of-support issues you can't control, as well as simplifying your library distribution problem.

+   3. Where possible, and within their licence terms, you can compile libraries as static; which removes an external dependency and builds it into your program instead. This also adds size to your binary, and may it take longer to compile your release build. The catch here is if you use another external library that also links to this library - you might get a dependency confusion. This can be problematic for static linking core language libraries like libc.

+   4. There may be some system library dependencies - usually video drivers and core operating system libraries - that you can assume will be available in some compatible form on the user's computer. These are much more likely to be ABI-stable (application binary interface) between versions, and you are unlikely to be allowed to distribute them anyway, so cross these off the list.

+   5. Everything else needs to be distributed with your program. On Windows the .exe will search in its own folder for the DLL files it needs - you should be able to put them all there. To test this you can try to run your program from an empty folder, and add the DLL files one at a time to fix any complaint pop-ups. On Linux and macOS this is not the case, and requires the use of tools and library path changes.

+   6. The compiler's language run-time libraries used to build your program