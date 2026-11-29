# 13.3 String Class in Detail

In this section, *string* stands for the corresponding string class: `string`, `wstring`, `u16string`, `u32string`, or any other specialization of class `basic_string<>`. Type `char` stands for the corresponding character type, which is `char` for `string`, `wchar_t` for `wstring`, `char16_t` for `u16string`, or `char32_t` for `u32string`. Other types and values in italic type have definitions that depend on individual definitions of the character type or traits class. The details about traits classes are provided in Section 16.1.4, page 853.

# 13.3.1 Type Definitions and Static Values

+   string : traits_type
+   * The type of the character traits.
+   * The second template parameter of class `basic_string`.
+   * For type `string`, it is equivalent to `char_traits<char>`.

+   string : value_type
+   * The type of the characters.
+   * It is equivalent to `traits_type::char_type`.
+   * For type `string`, it is equivalent to `char`.

+   string : size_type
+   * The unsigned integral type for size values and indices.
+   * It is equivalent to `allocator_type::size_type`.
+   * For type `string`, it is equivalent to `size_t`.

+   string : difference_type
+   * The signed integral type for difference values.
+   * It is equivalent to `allocator_type::difference_type`.
+   * For type `string`, it is equivalent to `ptrdiff_t`.

+   string : reference
+   * The type of character references.
+   * It is equivalent to `allocator_type::reference`.
+   * For type `string`, it is equivalent to `char&`.

+   string : const_reference
+   * The type of constant character references.
+   * It is equivalent to `allocator_type::const_reference`.
+   * For type `string`, it is equivalent to `const char&`.