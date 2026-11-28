

```text
accessor-modifier:
    protected
    internal
    private
    protected internal
    internal protected

accessor-body:
    block
    ;

event-declaration:
    attributes_opt event-modifiers_opt event type variable-declarators ;
    attributes_opt event-modifiers_opt event type member-name
    { event-accessor-declarations }

event-modifiers:
    event-modifier
    event-modifiers event-modifier

event-modifier:
    new
    public
    protected
    internal
    private
    static
    virtual
    sealed
    override
    abstract
    extern

event-accessor-declarations:
    add-accessor-declaration remove-accessor-declaration
    remove-accessor-declaration add-accessor-declaration

add-accessor-declaration:
    attributes_opt add block

remove-accessor-declaration:
    attributes_opt remove block

indexer-declaration:
    attributes_opt indexer-modifiers_opt indexer-declarator { accessor-declarations }

indexer-modifiers:
    indexer-modifier
    indexer-modifiers indexer-modifier

indexer-modifier:
    new
    public
    protected
    internal
    private
    virtual
    sealed
    override
    abstract
    extern

indexer-declarator:
    type this [ formal-parameter-list ]
    type interface-type . this [ formal-parameter-list ]

operator-declaration:
    attributes_opt operator-modifiers operator-declarator operator-body

operator-modifiers:
    operator-modifier
    operator-modifiers operator-modifier

operator-modifier:
    public
    static
    extern

operator-declarator:
    unary-operator-declarator
    binary-operator-declarator
    conversion-operator-declarator

unary-operator-declarator:
    type operator overloadable-unary-operator ( type identifier )

overloadable-unary-operator: one of
    + - ! ~ ++ -- true false

binary-operator-declaration:
type operator overloadable-binary-operator ( type identifier , type identifier )

overloadable-binary-operator:
    +
    -
    *
    /
    %
    &
    |
    ^
    <<
    >>
    ==
    !=
    >
    <
    >=
    <=

conversion-operator-declaration:
implicit operator type ( type identifier )
explicit operator type ( type identifier )

operator-body:
block
;

constructor-declaration:
attributes_opt constructor-modifiers_opt constructor-declarator constructor-body

constructor-modifiers:
constructor-modifier
constructor-modifiers constructor-modifier

constructor-modifier:
    public
    protected
    internal
    private
    extern

constructor-declarator:
    identifier ( formal-parameter-list_opt ) constructor-initializer_opt

constructor-initializer:
    : base ( argument-list_opt )
    : this ( argument-list_opt )

constructor-body:
    block
    ;

static-constructor-declaration:
    attributes_opt static-constructor-modifiers identifier ( ) static-constructor-body

static-constructor-modifiers:
    extern_opt static
    static extern_opt

static-constructor-body:
    block
    ;

destructor-declaration:
    attributes_opt extern_opt ~ identifier ( ) destructor-body

destructor-body:
    block
    ;
```

## B.2.8 结构体

```text
struct-declaration:
    attributes_opt struct-modifiers_opt partial_opt struct identifier type-parameter-list_opt
    struct-interfaces_opt type-parameter-constraints-clauses_opt struct-body ;_opt

struct-modifiers:
    struct-modifier
    struct-modifiers struct-modifier

struct-modifier:
    new
    public
    protected
    internal
    private

struct-interfaces:
  : interface-type-list

struct-body:
  { struct-member-declarations_opt }

struct-member-declarations:
  struct-member-declaration
  struct-member-declarations struct-member-declaration

struct-member-declaration:
  constant-declaration
  field-declaration
  method-declaration
  property-declaration
  event-declaration
  indexer-declaration
  operator-declaration
  constructor-declaration
  static-constructor-declaration
  type-declaration
```

## B.2.9 数组

```text
array-type:
  non-array-type rank-specifiers

non-array-type:
  type

rank-specifiers:
  rank-specifier
  rank-specifiers rank-specifier

rank-specifier:
  [ dim-separators_opt ]

dim-separators:
  ,
  dim-separators ,

array-initializer:
  { variable-initializer-list_opt }
  { variable-initializer-list , }

variable-initializer-list:
  variable-initializer
  variable-initializer-list , variable-initializer

variable-initializer:
  expression
  array-initializer
```

## B.2.10 接口

```text
interface-declaration:
  attributes_opt interface_opt partial_opt interface
  identifier variant-type-parameter-list_opt interface-base_opt
  type-parameter-constraints-clauses_opt interface-body ;_opt

interface-modifiers:
  interface-modifier
  interface-modifier interface-modifier

interface-modifier:
  new
  public
  protected
  internal
  private

variant-type-parameter-list:
  < variant-type-parameters >

variant-type-parameters:
  attributes_opt variance-annotation_opt type-parameter
  variant-type-parameters , attributes_opt variance-annotation_opt type-parameter

variance-annotation:
  in
  out

interface-base:
  : interface-type-list

interface-body:
  { interface-member-declarations_opt }

interface-member-declarations:
interface-member-declaration
interface-member-declarations interface-member-declaration

interface-member-declaration:
interface-method-declaration
interface-property-declaration
interface-event-declaration
interface-indexer-declaration

interface-method-declaration:
attributes_opt new_opt return-type identifier type-parameter-list
( formal-parameter-list_opt ) type-parameter-constraints-clauses_opt ;

interface-property-declaration:
attributes_opt new_opt type identifier { interface-accessors }

interface-accessors:
attributes_opt get ;
attributes_opt set ;
attributes_opt get ; attributes_opt set ;
attributes_opt set ; attributes_opt get ;

interface-event-declaration:
attributes_opt new_opt event type identifier ;

interface-indexer-declaration:
attributes_opt new_opt type this [ formal-parameter-list ] { interface-accessors }
```

## B.2.11 枚举

```text
enum-declaration:
attributes_opt enum-modifiers_opt enum identifier enum-base_opt enum-body ;_opt

enum-base:
: integral-type

enum-body:
{ enum-member-declarations_opt , }
{ enum-member-declarations_opt , }

enum-modifiers:
enum-modifier
enum-modifiers enum-modifier

enum-modifier:
new
public
protected
internal
private

enum-member-declarations:
enum-member-declaration
enum-member-declarations , enum-member-declaration

enum-member-declaration:
attributes_opt identifier
attributes_opt identifier = constant-expression
```

## B.2.12 委托

```text
delegate-declaration:
attributes_opt delegate-modifiers_opt delegate return-type
identifier variant-type-parameter-list_opt
( formal-parameter-list_opt ) type-parameter-constraints-clauses_opt ;

delegate-modifiers:
delegate-modifier
delegate-modifiers delegate-modifier

delegate-modifier:
new
public
protected
internal
private
```

## B.2.13 特性

```text
global-attributes:
global-attribute-sections

global-attribute-sections:
global-attribute-section
global-attribute-sections global-attribute-section

global-attribute-section:
[ global-attribute-target-specifier attribute-list ]
[ global-attribute-target-specifier attribute-list , ]

global-attribute-target-specifier:
global-attribute-target:

global-attribute-target:
assembly
module

attributes:
attribute-sections

attribute-sections:
attribute-section attribute-section
attribute-sections attribute-section

attribute-section:
[ attribute-target-specifier_opt attribute-list ]
[ attribute-target-specifier_opt attribute-list , ]

attribute-target-specifier:
attribute-target:

attribute-target:
field
event
method
param
property
return
type

attribute-list:
attribute
attribute-list , attribute

attribute:
attribute-name attribute-arguments_opt

attribute-name:
type-name

attribute-arguments:
( positional-argument-list_opt )
( positional-argument-list , named-argument-list )
( named-argument-list )
```
