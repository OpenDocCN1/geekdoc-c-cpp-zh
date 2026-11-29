# Commentary

There is no guarantee that the value for the `__TIME__` macro will be obtained on the same day as the value for the `__DATE__` macro. It is possible, for instance, for the value `__TIME__` macro to be obtained first (returning `23:59:59`) followed by the value of the `__DATE__` macro (returning a date on the following day). The discussion given for the `__DATE__` macro also applies here.

# Common Implementations

The extent to which host platforms on which the translators execute maintains an accurately time of day can vary significantly. The realtime clock in many PCs often drifts by several seconds in a day. The Internet time protocol, ntp, provides one method of ensuring that the error in the estimated current time does not become too large over long periods.

# Coding Guidelines

A common use of the `__TIME__` macro is to provide program build configuration management information (e.g., the time at which a source file was translated). As such great accuracy is rarely required. During development there may be many builds and build times becomes important if more than one is performed in a day. Issues such as the values of the macros `__TIME__` and `__DATE__` being synchronized refer to the same day is a configuration management issue and is outside the scope of these coding guidelines.

# **2013** If the time of translation is not available, an implementation-defined valid time shall be supplied.

# Commentary

The discussion given for the `__DATE__` macro also applies here.

# **2014** The following macro names are conditionally defined by the implementation:

# Commentary

Specifying that these macro names are conditionally defined simplifies the writing of source that may need to be processed by C90 implementations (which are unlikely to have defined these macro names). The affect on program conformance status of using conditional features is discussed elsewhere.

# C99

Support for conditionally defined macros is new in C99.

# C++

Support for conditionally defined macros is new in C99 and none are defined in the C++ Standard.

# Coding Guidelines

Like the `__STDC__` macro these conditionally defined macros represent two pieces of information. However, these macros are not required to be defined by an implementation. The extent to which implementations will define these macros to have values other than those specified in the standard are not known. The very infrequent use of these macros (which may be because they are new, or because source that needs to make use of the information they provide not yet common) a guideline recommendation similar to that given for the `__STDC__` macro is not considered cost effective.

# **2015** `__STDC_IEC_559__` The integer constant 1, intended to indicate conformance to the specifications in annex F (IEC 60559 floating-point arithmetic).

# Commentary

The C Standard does not specify how conformance to the specification in annex F is to be measured.

# C99

Support for the `__STDC_IEC_559__` macro is new in C99.