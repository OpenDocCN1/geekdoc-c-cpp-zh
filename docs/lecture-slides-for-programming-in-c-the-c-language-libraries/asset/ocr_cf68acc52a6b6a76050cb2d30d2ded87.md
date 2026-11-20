![](bbox=[0.106, 0.273, 0.886, 0.415])

+   - intrusive_ptr itself has same memory cost as raw pointer

+   - managed object (of type T) must provide means for reference counting, which is accessed through user-provided functions intrusive_ptr_add_ref and intrusive_ptr_release