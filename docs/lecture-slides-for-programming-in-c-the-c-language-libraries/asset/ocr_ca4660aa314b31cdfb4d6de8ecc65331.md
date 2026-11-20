+   - if exception due to parameter passing must be avoided:
+     - pass by reference; or
+     - ensure **noexcept** move and/or copy constructor as appropriate; or
+     - ensure function invoked in manner such that copy elision is guaranteed

+   - if exception due to return by value must be avoided:
+     - ensure **noexcept** move or copy constructor as appropriate; or
+     - ensure that function invoked in manner such that copy elision is guaranteed