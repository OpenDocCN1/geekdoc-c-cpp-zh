C (and C++) are the only commonly used languages that contain a preprocessor, so this type of optional construct-handling functionality is not available in most other languages.

# ### Common implementations

If an implementation does not support an optional construct appearing in source code, a translator often fails to translate it. This failure invariably occurs because identifiers are not defined. In the case of optional functions, which a translator running in a C90 mode to support implicit function declarations may not diagnose, there will be a link-time failure.

# ### Coding Guidelines

Use of a feature test macro highlights the fact that support for a construct is optional. The extent to which this information is likely to be already known to the reader of the source will depend on the extent to which a program makes use of the optional constructs. For instance, repeated tests of the __STDC_IEC_559__ macro in the source code of a program that extensively manipulates IEC 60559 format floating-point values complicates the visible source and conveys little information. However, testing this macro in a small number of places in the source of a program that has a few dependencies on the IEC 60559 format is likely to provide useful information to readers.

Use of a feature test macro does not guarantee that a program correctly performs the intended operations; it simply provides a visual reminder of the status of a construct. Whether an **#else** arm should always be provided (either to handle the case when the construct is not available, or to cause a diagnostic to be generated during translation) is a program design issue.

# ### Example

```
    #include <fenv.h>

    void f(void)
    {
        #ifdef __STDC_IEC_559__
            fesetround(FE_UPWARD);
        #endif /* The case of macro not being defined is ignored. */

        #ifdef __STDC_IEC_559__
            fesetround(FE_UPWARD);
        #else
            #error Support for IEC 60559 is required
        #endif

        #ifdef __STDC_IEC_559__
            fesetround(FE_UPWARD);
        #else
            /*
             * An else arm that does nothing.
             * Does this count as handling the alternative?
             */
        #endif
        }

```

97 For example:

```
    #ifdef __STDC_IEC_559__  /* FE_UPWARD defined */
        /* ... */
        fesetround(FE_UPWARD);
        /* ... */
    #endif

```