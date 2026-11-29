ec.assign(n,cat) ec={n,cat}; cat is an error_category; n represents an error; n is a value of type EE for which is_error_code_enum<EE>::value==true; noexcept

ec=n ec={n,&generic_category}; ec=make_error_code(n); n represents an error; n is a value of type EE for which is_error_code_enum<EE>::value==true; noexcept

ec.clear() ec={0,&generic_category()}; noexcept

n=ec.value() n is ec’s stored value; noexcept

cat=ec.category() cat is a reference to ec’s stored category; noexcept

s=ec.message() s is a string representing ec potentially used as an error message: ec.category().message(ec.value())

bool b {ec};

Convert ec to bool; b is true if ec represents an error; that is, b==false means “no error”; explicit

ec==ec2

Either or both of ec and ec2 can be an error_code; to compare equal ec and ec2 must have equivalent category()s and equivalent value()s; if ec and ec2 are of the same type, equivalence is defined by = =;