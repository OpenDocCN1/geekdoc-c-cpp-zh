+   - syntax for *template* template parameter pack named `Args`:
+     - `template <parameter_list> typename... Args` (C++17)
+     - or equivalently
+     - `template <parameter_list> class... Args`

+   - example:
+     - `template <template <class T> class... Ts>`
+     - `/* ... */`
+   - `Ts` is (template) template parameter pack that corresponds to zero or more templates

+   - syntax for *function* parameter pack named `args` whose elements have types corresponding to elements of type template parameter pack `Args`:
+     - `Args... args`

+   - example:
+     - `template <class... Ts> void func(Ts... args);`
+   - `args` is (function) parameter pack that correponds to zero or more function parameters whose types correspond to elements of type parameter pack `Ts`