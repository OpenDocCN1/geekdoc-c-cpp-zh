# ranking

Specifies the service ranking to be used when advertising the service.

```
<property-placeholder>
```

Configures a property placeholder that pulls configuration details from the OSGi Configuration Admin Service. Roughly analogous to Spring's <util:property-placeholder> when used with Spring-DM's <osgi:cm-properties>.

Included in: <components>.

May contain: <default-properties>.

# Attributes:

# persistent-id

The persistent ID to bind to when pulling configuration properties from the OSGi Configuration Admin Service.

# placeholder-prefix

The prefix of the placeholder delimiter.

Default value: ${.

# placeholder-suffix

The suffix of the placeholder delimiter.

Default value: }.

# defaults-ref

References a <component> of type java.util.Properties that contains default property values for the placeholder.