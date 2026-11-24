yielded.atomic_number in C; atomic_number of element_yielded of malachite in Cobol; (element-atomic_number (ore-element_yielded malachite)) in Common Lisp.

As noted in Example 8.7, ML and its relatives differ from most languages in specifying that the order of record fields is insignificant. The OCaml record value (name = "Cu"; atomic_number = 29; atomic_weight = 63.546; metallic = true) is the same as the value (atomic_number = 29; name = "Cu"; atomic_weight = 63.546; metallic = true)—they will test true for equality.

OCaml's tuples, which we mentioned briefly in Section 7.2.4, and will visit again in Section 11.4.3, resemble records whose fields are ordered, but unnamed. In SML, the other leading ML dialect, the resemblance is actually equivalence: tuples are defined as syntactic sugar for records whose field names are small integers. The values ("Cu", 29), (1 = "Cu", 2 = 29), and (2 = 29, 1 = "Cu") will all test true for equality in SML.

# 8.1.2 Memory Layout and Its Impact

The fields of a record are usually stored in adjacent locations in memory. In its symbol table, the compiler keeps track of the offset of each field within each record type. When it needs to access a field, the compiler will often generate a load or store instruction with displacement addressing. For a local object, the base register is typically the frame pointer; the displacement is then the sum of the record's offset from the register and the field's offset within the record.

A likely offset for our element type on a 32-bit machine appears in Figure 8.1. Because the name field is only two characters long, it occupies two bytes in memory. Since atomic_number is an integer, and must (on most machines) be word-aligned, there is a two-byte "hole" between the end of name and the beginning of atomic_number. Similarly, since Boolean variables (in most language implementations) occupy a single byte, there are three bytes of empty space between the end of the metallic field and the next aligned location. In an array of elements, most compilers would devote 20 bytes to every member of the array.

# DESIGN & IMPLEMENTATION

# 8.1 Struct tags and typedef in C and C++

One of the peculiarities of the C type system is that struct tags are not exactly type names. In Example 8.1, the name of the type is the two-word phrase struct element. We used this name to declare the element_yielded field of the second struct in Example 8.3. To obtain a one-word name, one can say typedef struct element element_t, or even typedef struct element element; struct tags and typedef names have separate name spaces, so the same name can be used in each. C++ eliminates this idiosyncrasy by allowing the struct tag to be used as a type without the struct prefix; in effect, it performs the typedef implicitly.