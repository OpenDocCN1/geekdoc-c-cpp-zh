Table 12.3 presents an overview of what `constexpr` and `constinit` mean. The table shows what to avoid as well.

+   **Cliff notes**
+   - Never use `std::is_constant_evaluated` in a `constexpr` if.
+   - Use `constinit` to assert constant initialization and, with that, prevent the static initialization problem.