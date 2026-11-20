There are three things here that relate to serializing a document object:

+   1. The DECLARE_DYNCREATE() macro.
+   2. The Serialize() member function.
+   3. The default class constructor.

DECLARE_DYNCREATE() is a macro that enables objects of the CSketcherDoc class to be created dynamically by the application framework during the serialization input process. It's matched by a complementary macro, IMPLEMENT_DYNCREATE(), in the class implementation. These macros apply only to classes derived from Cobject, but as you will see shortly, they aren't the only pair of macros that can be used in this context. For any class that you want to serialize, Cobject must be a direct or indirect base because it adds the functionality that enables serialization to work. This is why the CElement class was derived from Cobject. Almost all MFC classes are derived from Cobject and are serializable.

> NOTE The Hierarchy Chart in the Microsoft Foundation Class Reference for Visual C++ shows those classes, that are not derived from Cobject. Note that CArchive is in this list.

The CSketcherDoc class definition also includes a declaration for a virtual function Serialize(). Every class that's serializable must include this function. It's called to perform both input and output serialization operations on the data members of the class. The object of type CArchive that's passed as an argument determines whether the operation that is to occur is input or output. You'll explore this in more detail when considering the implementation of serialization for the document class.

Note that the class explicitly defines a default constructor. This is also essential for serialization to work because the default constructor is used by the framework to synthesize an object when reading it from a file. The synthesized object produced by the no-arg constructor is filled out with the data from the file to set the values of the data members of the object.

# Serialization in the Document Class Implementation

There are two bits of the SketcherDoc.cpp file that relate to serialization. The first is the IMPLEMENT_DYNCREATE() macro that complements the DECLARE_DYNCREATE() macro:

```
// SketcherDoc.cpp : implementation of the CSketcherDoc class
//
#include "stdafx.h"
// SHARED_HANDLERS can be defined in an ATL project implementing preview,
// thumbnail and search filter handlers and allows sharing of document code
// with that project.
#ifndef SHARED_HANDLERS
#include "Sketcher.h"
#endif
```