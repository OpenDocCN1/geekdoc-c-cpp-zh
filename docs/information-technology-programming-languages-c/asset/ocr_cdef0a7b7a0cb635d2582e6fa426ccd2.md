noptr-declarator-function-declaration:
attribute-specifier-seq_opt declarator ;

alias-declaration:
using identifier attribute-specifier-seq_opt = defining-type-id ;

simple-declaration:
decl-specifier-seq init-declarator_list_opt ;
attribute-specifier-seq decl-specifier-seq init-declarator_list ;
attribute-specifier-seq decl-specifier-seq ref-qualifier_opt [ identifier-list ] initializer ;

static_assert-declaration:
static_assert ( constant-expression ) ;
static_assert ( constant-expression , string-literal ) ;

empty-declaration:
;

attribute-declaration:
attribute-specifier-seq ;

decl-specifier:
storage-class-specifier
defining-type-specifier
function-specifier
friend
typedef
constexpr
inline

decl-specifier-seq:
decl-specifier attribute-specifier-seq_opt
decl-specifier decl-specifier-seq

storage-class-specifier:
static
thread_local
extern
mutable

function-specifier:
virtual
explicit

typedef-name:
identifier

type-specifier:
simple-type-specifier
elaborated-type-specifier
typename-specifier
cv-qualifier

type-specifier-seq:
type-specifier attribute-specifier-seq_opt
type-specifier type-specifier-seq

defining-type-specifier:
type-specifier
class-specifier
enum-specifier