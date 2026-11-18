# Table 57 — Other transformations (continued)

| Template | Condition | Comments |
|---|---|---|
| `template <class ... T> struct common_type;` | | The member typedef type shall be defined as set out below. All types in the parameter pack T shall be complete or (possibly cv) void. A program may specialize this trait if at least one template parameter in the specialization is a user-defined type. [Note: Such specializations are needed when only explicit conversions are desired among the template arguments. —end note] |
| `template <class T> struct underlying_type;` | T shall be an enumeration type (7.2) | The member typedef type shall name the underlying type of T. |
| `template <class Fn, class... ArgTypes> struct result_of<Fn(ArgTypes...)>;` | Fn shall be a callable type (20.8.1), reference to function, or reference to callable type. The expression decltype(INVOKE(declval<Fn>(), declval<ArgTypes>()...)) shall be well formed. | The member typedef type shall name the type decltype(INVOKE(declval<Fn>(), declval<ArgTypes>()...)) |

+   1 [Note: A typical implementation would define aligned_storage as:
+   
+   template <std::size_t Len, std::size_t Alignment>
+   struct aligned_storage {
+   typedef struct {
+   alignas(Alignment) unsigned char _data[Len];
+   } type;
+   };
+   —end note]

+   2 It is implementation-defined whether any extended alignment is supported (3.11).

+   3 The nested typedef common_type<T>::type shall be defined as follows:
+   
+   template <class ...T> struct common_type;
+   
+   template <class T> struct common_type<T> {
+   typedef T type;
+   };
+   
+   template <class T, class U> struct common_type<T, U> {
+   typedef decltype(true ? declval<T>() : declval<U>()) type;
+   };
+   
+   template <class T, class U, class ... V> struct common_type<T, U, V...> {

§ 20.9.7.6