If f.target_type()==typeid(F), p points to the
contained object, otherwise, p==nullptr; noexcept
f=nullptr
Is f empty? noexcept
nullptr==f==nullptr
f=nullptr !(f==nullptr)
nullptr!=f !(f==nullptr)
swap(f,f2) f.swap(f2)
For example:
int f(double);
function<int(double)> fct {f}; // initialize to f
int g(int);
void user()
{
fct = [](double d) { return round(d); };
// assign lambda to fct
fct = f;
// assign function to fct
fct = g;
// error : incorrect return type