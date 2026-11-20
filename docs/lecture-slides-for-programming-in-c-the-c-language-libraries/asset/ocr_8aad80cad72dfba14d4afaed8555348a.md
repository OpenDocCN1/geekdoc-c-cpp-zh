+   - argument-dependent lookup (ADL) applies to lookup of unqualified function name
+   - during ADL, other namespaces not considered during normal lookup may be searched
+   - in particular, namespace that declares each function argument type is included in search
+   - ADL also commonly referred to as Koenig lookup