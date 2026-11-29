```
switch (Lexer::ts.current().kind) {
case Lexer::Kind::number:
// floating-point constant
{
double v = Lexer::ts.current().number_value;
Lexer::ts.get();
return v;
}
case Lexer::Kind::name:
{
double& v = Table::table[Lexer::ts.current().string_value];
if (Lexer::ts.get().kind == Lexer::Kind::assign) v = expr(true); // "="
seen: assignment return v;
}
case Lexer::Kind::minus:
// unary minus
return -prim(true);
case Lexer::Kind::lp:
{
double e = expr(true);
```