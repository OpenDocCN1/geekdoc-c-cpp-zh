| Member Type | Description |
| :--- | :--- |
| `traits_type` | Traits (i.e., character traits) |
| `value_type` | Traits::char_type (i.e., character type) |
| `allocator_type` | Allocator |
| `size_type` | allocator_traits<Allocator>::size_type |
| `difference_type` | allocator_traits<Allocator>::difference_type |
| `reference` | value_type& |
| `const_reference` | const value_type& |
| `pointer` | allocator_traits<Allocator>::pointer |
| `const_pointer` | allocator_traits<Allocator>::const_pointer |
| `iterator` | random-access iterator type |
| `const_iterator` | const random-access iterator type |
| `reverse_iterator` | reverse iterator type (reverse_iterator<iterator>) |
| `const_reverse_iterator` | const reverse iterator type (reverse_iterator<const_iterator>) |