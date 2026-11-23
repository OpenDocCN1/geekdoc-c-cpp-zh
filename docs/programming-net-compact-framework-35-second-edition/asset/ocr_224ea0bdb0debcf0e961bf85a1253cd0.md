.NET Framework was excluded from the Compact Framework. For this reason, the Compact Framework does not support any server-side capabilities. Creating the following, then, will require that you rely on the Win32 API.

+   - Web server: Who would have thought that Windows Mobile (or Windows Embedded CE) might be useful as a Web server? In fact, there are third-party solutions that enable this support. In addition, you could write your own Web server, but it would require quite a bit of code, including all of the network plumbing code.
+   - Web services client: The Compact Framework helps you create Web services clients, but has no support for building a Web services server. You must instead write your own support using the Win32 API and the native socket library.

In summary, some situations require the Win32 API including for device drivers, when extending the operating system, and to build server-side code. Otherwise, managed code suffices.

# 1.1.1.2 Win32 Weaknesses

Charles Petzold, the Windows programming author, calls Win32 the “assembly language of Windows.” Like CPU-level machine language, Win32 provides a set of low-level primitives. These primitives are not built to be programmer-friendly but rather to make operating system features available to application programs. The Win32 API is notoriously quirky and inconsistent.

One of its quirks involves the lack of inherent support for object-oriented programming (OOP). Most programmers would agree that OOP is a good thing. OOP concepts of encapsulation, inheritance, and polymorphism provide structure and enhance discipline in code. While OOP is pervasive today, it was not when the first version of Windows was being built. Win32—and its Win16 predecessor—were created before OOP tools were widely available to PC programmers. That is the main reason the Win32 API is a procedural programming interface and not an object-oriented programming interface. While it might be argued that Win32 is object-based—with object creation APIs and their associated handles—the API has none of the features normally associated with OOP.

The most significant weakness of the Win32 API is that it requires programmers to be very careful when creating and destroying operating system objects. A failure in this regard creates a memory leak. A memory leak on