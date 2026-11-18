
Effect on original feature: A valid C++ 2003 program that uses one of these special member functions in a context where the definition is not required (e.g., in an expression that is not potentially evaluated) becomes ill-formed.

## 12.4 (destructors)

Change: User-declared destructors have an implicit exception specification.

Rationale: Clarification of destructor requirements.

Effect on original feature: Valid C++ 2003 code may execute differently in this International Standard. In particular, destructors that throw exceptions will call `terminate()` (without calling `unexpected()`) if their exception specification is `noexcept` or `noexcept(true)`. For a throwing virtual destructor of a derived class, `terminate()` can be avoided only if the base class virtual destructor has an exception specification that is not `noexcept` and not `noexcept(true)`.

## C.2.6 Clause 14: templates

### 14.1 Change: Remove export

Change: Remove export

Rationale: No implementation consensus.

Effect on original feature: A valid C++ 2003 declaration containing `export` is ill-formed in this International Standard.

### 14.3 Change: Remove whitespace requirement for nested closing template right angle brackets

Change: Remove whitespace requirement for nested closing template right angle brackets

Rationale: Considered a persistent but minor annoyance. Template aliases representing nonclass types would exacerbate whitespace issues.

Effect on original feature: Change to semantics of well-defined expression. A valid C++ 2003 expression containing a right angle bracket (">") followed immediately by another right angle bracket may now be treated as closing two templates. For example, the following code is valid in C++ 2003 because ">>" is a right-shift operator, but invalid in this International Standard because ">>" closes two templates.

```
template <class T> struct X { };
template <int N> struct Y { };
X< Y< 1 > 2 > > x;
```

### 14.6.4.2 Change: Allow dependent calls of functions with internal linkage

Change: Allow dependent calls of functions with internal linkage

Rationale: Overly constrained, simplify overload resolution rules.

Effect on original feature: A valid C++ 2003 program could get a different result than this International Standard.

## C.2.7 Clause 17: library introduction

### 17 - 30 Change: New reserved identifiers

Change: New reserved identifiers

Rationale: Required by new features.

Effect on original feature: Valid C++ 2003 code that uses any identifiers added to the C++ standard library by this International Standard may fail to compile or produce different results in this International Standard. A comprehensive list of identifiers used by the C++ standard library can be found in the Index of Library Names in this International Standard.

### 17.6.1.2 Change: New headers

Change: New headers

Rationale: New functionality.

Effect on original feature: The following C++ headers are new:
- `<array>`
- `<atomic>`
- `<chrono>`
- `<codecvt>`
- `<condition_variable>`
- `<forward_list>`
- `<future>`
- `<initializer_list>`
- `<mutex>`
- `<random>`
- `<ratio>`
- `<regex>`
- `<scoped_allocator>`
- `<system_error>`
- `<thread>`
- `<tuple>`
- `<typeindex>`
- `<type_traits>`
- `<unordered_map>`
- `<unordered_set>`
In addition the following C compatibility headers are new:
- `<ccomplex>`
- `<cfenv>`
- `<cinttypes>`
- `<cstdalign>`
- `<cstdbool>`
- `<cstdint>`
- `<ctgmath>`
- `<cuchar>`
Valid C++ 2003 code that #includes headers with these names may be invalid in this International Standard.

### 17.6.3.2

Change: Function swap moved to a different header

Rationale: Remove dependency on <algorithm> for swap.

Effect on original feature: Valid C++ 2003 code that has been compiled expecting swap to be in <algorithm> may have to instead include <utility>.

### 17.6.4.2.2

Change: New reserved namespace

Rationale: New functionality.

Effect on original feature: The global namespace posix is now reserved for standardization. Valid C++ 2003 code that uses a top-level namespace posix may be invalid in this International Standard.

### 17.6.5.3

Change: Additional restrictions on macro names

Rationale: Avoid hard to diagnose or non-portable constructs.

Effect on original feature: Names of attribute identifiers may not be used as macro names. Valid C++ 2003 code that defines override, final, carries_dependency, or noreturn as macros is invalid in this International Standard.

## C.2.8 Clause 18: language support library

[diff.cpp03.language.support]

### 18.6.1.1

Change: Linking new and delete operators

Rationale: The two throwing single-object signatures of operator new and operator delete are now specified to form the base functionality for the other operators. This clarifies that replacing just these two signatures changes others, even if they are not explicitly changed.

Effect on original feature: Valid C++ 2003 code that replaces global new or delete operators may execute differently in this International Standard. For example, the following program should write "custom deallocation" twice, once for the single-object delete and once for the array delete.

```
#include <cstdlib>
#include <cstddef>
#include <new>

void* operator new(std::size_t size) throw(std::bad_alloc) {
  return std::malloc(size);
}

void operator delete(void* ptr) throw() {
  std::puts("custom deallocation");
  std::free(ptr);
}

int main() {
  int* i = new int;
  delete i;          // single-object delete
  int* a = new int[3];
  delete [] a;       // array delete
  return 0;
}
```

### 18.6.1.1

Change: operator new may throw exceptions other than std::bad_alloc

Rationale: Consistent application of noexcept.

Effect on original feature: Valid C++ 2003 code that assumes that global operator new only throws std::bad_alloc may execute differently in this International Standard.

## C.2.9 Clause 19: diagnostics library [diff.cpp03.diagnostics]

### 19.4

Change: Thread-local error numbers

Rationale: Support for new thread facilities.

Effect on original feature: Valid but implementation-specific C++ 2003 code that relies on errno being the same across threads may change behavior in this International Standard.

## C.2.10 Clause 20: general utilities library [diff.cpp03.utilities]

### 20.6.4

Change: Minimal support for garbage-collected regions

Rationale: Required by new feature.

Effect on original feature: Valid C++ 2003 code, compiled without traceable pointer support, that interacts with newer C++ code using regions declared reachable may have different runtime behavior.

### 20.8.3, 20.8.4, 20.8.5, 20.8.6, 20.8.7, 20.8.8

Change: Standard function object types no longer derived from std::unary_function or std::binary_function

Rationale: Superseded by new feature.

Effect on original feature: Valid C++ 2003 code that depends on function object types being derived from unary_function or binary_function will execute differently in this International Standard.

## C.2.11 Clause 21: strings library [diff.cpp03.strings]

### 21.3

Change: basic_string requirements no longer allow reference-counted strings

Rationale: Invalidation is subtly different with reference-counted strings. This change regularizes behavior for this International Standard.

Effect on original feature: Valid C++ 2003 code may execute differently in this International Standard.

### 21.4.1

Change: Loosened basic_string invalidation rules

Rationale: Allow small-string optimization.

Effect on original feature: Valid C++ 2003 code may execute differently in this International Standard. Some const member functions, such as data and c_str, no longer invalidate iterators.

## C.2.12 Clause 23: containers library [diff.cpp03.containers]

### 23.2

Change: Complexity of size() member functions now constant

Rationale: Lack of specification of complexity of size() resulted in divergent implementations with inconsistent performance characteristics.

Effect on original feature: Some container implementations that conform to C++ 2003 may not conform
