# <entry>

Defines an entry of a `<map>`. Analogous to Spring's `<entry>` element.

Included in: `<map>`.

May contain: `<key>`, `<component>`, `<ref>`, `<idref>`, `<value>`, `<null>`, `<list>`, `<set>`, `<map>`, `<props>`, `<ref-list>`, `<ref-set>`, `<reference>`, `<service>`.

Attributes:

**key** Specifies a key for the entry.

**key-ref** Refers to a `<component>` (by its ID) as the key for the entry.

**value** Specifies a value for the entry.

**value-ref** Refers to a `<component>` (by its ID) as the value for the entry.

# <idref>

An error-proof way to inject a reference to another `<component>` into a property or constructor argument. Analogous to Spring's `<idref>` element.

Attributes:

**component** References the ID of the `<component>` to wire into a property or constructor argument's value.

# <key>

Defines a key for a `<map>` or `<prop>`. Analogous to Spring's `<key>` element.

May contain: `<component>`, `<ref>`, `<idref>`, `<value>`, `<list>`, `<set>`, `<map>`, `<props>`, `<ref-list>`, `<ref-set>`, `<reference>`, `<service>`.

# <list>

Defines a list component. Analogous to Spring's `<list>` element.