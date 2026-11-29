+   When a client queries for IUnknown, an object must always return the same IUnknown pointer regardless of which interface QueryInterface is called from.

The basic process of implementing UMDF callback interfaces is similar to IUnknown. Most of the implementation details are governed by the requirements of the individual methods.