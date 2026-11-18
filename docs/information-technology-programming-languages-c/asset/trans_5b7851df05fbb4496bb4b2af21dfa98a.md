
属性说明符序列:
  属性说明符序列_opt 属性说明符

属性说明符:
  [ [ 属性使用前缀_opt 属性列表 ] ]
  对齐说明符

对齐说明符:
  alignas ( type-id ... )
  alignas ( constant-expression ... )

属性使用前缀:
  using 命名空间名 :

属性列表:
  属性_opt
  属性列表 , 属性_opt
  属性列表 , 属性 ...

属性:
  属性标记 属性参数子句_opt

属性标记:
  标识符
  属性作用域标记

属性作用域标记:
  属性命名空间 :: 标识符

属性命名空间:
  标识符

属性参数子句:
  ( 平衡标记序列_opt )

平衡标记序列:
  平衡标记
  平衡标记序列 平衡标记

平衡标记:
  ( 平衡标记序列_opt )
  [ 平衡标记序列_opt ]
  { 平衡标记序列_opt }
  除括号、方括号或花括号以外的任何标记

## A.7 声明符

```
init-declarator-list:
  init-declarator
  init-declarator-list , init-declarator

init-declarator:
  declarator initializer_opt

declarator:
  ptr-declarator
  noptr-declarator parameters-and-qualifiers trailing-return-type

ptr-declarator:
  noptr-declarator
  ptr-operator ptr-declarator

noptr-declarator:
  declarator-id attribute-specifier-seq_opt
  noptr-declarator parameters-and-qualifiers
  noptr-declarator [ constant-expression_opt ] attribute-specifier-seq_opt
  ( ptr-declarator )

parameters-and-qualifiers:
  ( parameter-declaration-clause ) cv-qualifier-seq_opt
  ref-qualifier_opt noexcept-specifier_opt attribute-specifier-seq_opt

trailing-return-type:
  -> type-id

ptr-operator:
  * attribute-specifier-seq_opt cv-qualifier-seq_opt
  & attribute-specifier-seq_opt
  && attribute-specifier-seq_opt
  nested-name-specifier * attribute-specifier-seq_opt cv-qualifier-seq_opt

cv-qualifier-seq:
  cv-qualifier cv-qualifier-seq_opt

cv-qualifier:
  const
  volatile

ref-qualifier:
  &
  &&

declarator-id:
  ... opt id-expression

type-id:
  type-specifier-seq abstract-declarator_opt

defining-type-id:
  defining-type-specifier-seq abstract-declarator_opt

abstract-declarator:
  ptr-abstract-declarator
  noptr-abstract-declarator_opt parameters-and-qualifiers trailing-return-type
  abstract-pack-declarator

ptr-abstract-declarator:
  noptr-abstract-declarator
  ptr-operator ptr-abstract-declarator_opt

noptr-abstract-declarator:
  noptr-abstract-declarator_opt parameters-and-qualifiers
  noptr-abstract-declarator_opt [ constant-expression_opt ] attribute-specifier-seq_opt
  ( ptr-abstract-declarator )

abstract-pack-declarator:
  noptr-abstract-pack-declarator
  ptr-operator abstract-pack-declarator

noptr-abstract-pack-declarator:
  noptr-abstract-pack-declarator parameters-and-qualifiers
  noptr-abstract-pack-declarator [ constant-expression_opt ] attribute-specifier-seq_opt
  ...
```

```
parameter-declaration-clause:
  parameter-declaration-list_opt ... opt
  parameter-declaration-list , ...

parameter-declaration-list:
  parameter-declaration
  parameter-declaration-list , parameter-declaration

parameter-declaration:
  attribute-specifier-seq_opt decl-specifier-seq declarator
  attribute-specifier-seq_opt decl-specifier-seq declarator = initializer-clause
  attribute-specifier-seq_opt decl-specifier-seq abstract-declarator_opt
  attribute-specifier-seq_opt decl-specifier-seq abstract-declarator_opt = initializer-clause

function-definition:
  attribute-specifier-seq_opt decl-specifier-seq_opt declarator virt-specifier-seq_opt function-body

function-body:
  ctor-initializer_opt compound-statement
  function-try-block
  = default ;
  = delete ;

initializer:
  brace-or-equal-initializer
  ( expression-list )

brace-or-equal-initializer:
  = initializer-clause
  braced-init-list

initializer-clause:
  assignment-expression
  braced-init-list

initializer-list:
  initializer-clause ... opt
  initializer-list , initializer-clause ... opt

braced-init-list:
  { initializer-list , opt }
  { }

expr-or-braced-init-list:
  expression
  braced-init-list
```

## A.8 类

[gram.class]

```
class-name:
  identifier
  simple-template-id

class-specifier:
  class-head { member-specification_opt }

class-head:
  class-key attribute-specifier-seq_opt class-head-name class-virt-specifier_opt base-clause_opt
  class-key attribute-specifier-seq_opt base-clause_opt

class-head-name:
  nested-name-specifier_opt class-name
```

```
class-virt-specifier:
  final
class-key:
  class
  struct
  union
member-specification:
  member-declaration member-specification_opt
  access-specifier : member-specification_opt
member-declaration:
  attribute-specifier-seq_opt decl-specifier-seq_opt member-declarator-list_opt ;
  function-definition
  using-declaration
  static_assert-declaration
  template-declaration
  deduction-guide
  alias-declaration
  empty-declaration
member-declarator-list:
  member-declarator
  member-declarator-list , member-declarator
member-declarator:
  declarator virt-specifier-seq_opt pure-specifier_opt
  declarator brace-or-equal-initializer_opt
  identifier_opt attribute-specifier-seq_opt : constant-expression
virt-specifier-seq:
  virt-specifier
  virt-specifier-seq virt-specifier
virt-specifier:
  override
  final
pure-specifier:
  = 0
```

## A.9 派生类

[gram.derived]

```
base-clause:
  : base-specifier-list
base-specifier-list:
  base-specifier ... opt
  base-specifier-list , base-specifier ... opt
base-specifier:
  attribute-specifier-seq_opt class-or-decltype
  attribute-specifier-seq_opt virtual access-specifier_opt class-or-decltype
  attribute-specifier-seq_opt access-specifier virtual_opt class-or-decltype
class-or-decltype:
  nested-name-specifier_opt class-name
  nested-name-specifier template simple-template-id
  decltype-specifier
```

```
access-specifier:
  private
  protected
  public
```

## A.10 特殊成员函数 [gram.special]

```
conversion-function-id:
  operator conversion-type-id
conversion-type-id:
  type-specifier-seq conversion-declarator_opt
conversion-declarator:
  ptr-operator conversion-declarator_opt
ctor-initializer:
  : mem-initializer-list
mem-initializer-list:
  mem-initializer ... opt
  mem-initializer-list , mem-initializer ... opt
mem-initializer:
  mem-initializer-id ( expression-list_opt )
  mem-initializer-id braced-init-list
mem-initializer-id:
  class-or-decltype
  identifier
```

## A.11 重载 [gram.over]

```
operator-function-id:
  operator operator
operator: one of
  new delete new[] delete[]
  + - * / %
  ! = < > += -- == ** /= %=
  ~ &= |= <<= >>= <<= >>=
  <-> () []
  --
  ,
  ->* ->
literal-operator-id:
  operator string-literal identifier
  operator user-defined-string-literal
```

## A.12 模板 [gram.temp]

```
template-declaration:
  template < template-parameter-list > declaration
template-parameter-list:
  template-parameter
  template-parameter-list , template-parameter
template-parameter:
  type-parameter
  parameter-declaration
```

```
type-parameter:
  type-parameter-key ... opt identifier_opt
  type-parameter-key identifier_opt = type-id
  template < template-parameter-list > type-parameter-key ... opt identifier_opt
  template < template-parameter-list > type-parameter-key identifier_opt = id-expression
type-parameter-key:
  class
  typename
simple-template-id:
  template-name < template-argument-list_opt >
template-id:
  simple-template-id
  operator-function-id < template-argument-list_opt >
  literal-operator-id < template-argument-list_opt >
template-name:
  identifier
template-argument-list:
  template-argument ... opt
  template-argument-list , template-argument ... opt
template-argument:
  constant-expression
  type-id
  id-expression
typename-specifier:
  typename nested-name-specifier identifier
  typename nested-name-specifier template_opt simple-template-id
explicit-instantiation:
  extern_opt template declaration
explicit-specialization:
  template <> declaration
deduction-guide:
  explicit_opt template-name ( parameter-declaration-clause ) -> simple-template-id ;
```

## A.13 异常处理 [gram.except]

```
try-block:
  try compound-statement handler-seq
function-try-block:
  try ctor-initializer_opt compound-statement handler-seq
handler-seq:
  handler handler-seq_opt
handler:
  catch ( exception-declaration ) compound-statement
exception-declaration:
  attribute-specifier-seq_opt type-specifier-seq declarator
  attribute-specifier-seq_opt type-specifier-seq abstract-declarator_opt
  ...
```
