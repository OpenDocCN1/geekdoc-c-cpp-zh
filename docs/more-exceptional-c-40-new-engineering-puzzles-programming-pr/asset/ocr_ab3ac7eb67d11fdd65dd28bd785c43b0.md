```
```cpp
class BaseE2 : public BaseB
{
public:
virtual int BaseEReadBuf( const char* p ) = 0;
private:
int ReadBuf( const char* p ) // override inherited
{
return BaseEReadBuf( p ); // to call new func
}
};
```
```

```
```cpp
class Derived : public BaseA2, public BaseE2
{
/* ... */
public:
// or "private:", depending whether other
// code should be able to call these directly
int BaseEReadBuf( const char* );
// overrides BaseA::BaseEReadBuf indirectly
// via BaseE2::BaseEReadBuf
int BaseEReadBuf( const char* );
// overrides BaseE2::BaseEReadBuf indirectly
// via BaseE2::BaseEReadBuf
};
```
```

BaseA2 and BaseE2 may also need to duplicate constructors of BaseA and BaseE so that Derived can invoke them. But that's it. (Often a simpler way than duplicating the constructors in code is to have BaseA2 and BaseE2 derive virtually so that Derived has direct access to the base constructors.) BaseA2 and BaseE2 are abstract classes, so they don't need to duplicate any other BaseA or BaseE functions or operators, such as assignment operators.

Now everything works as it should.

```
```cpp
// Example 26-2(a): Why attempt #2 works
Derived d;
BaseA* pba = d;
BaseE* pbe = d;
pba->ReadBuf( "sample buffer" );
// calls Derived::BaseEReadBuf
pbe->ReadBuf( "sample buffer" );
// calls Derived::BaseEReadBuf
```
```

Further-derived classes need only to know that they must not further override ReadBuf itself. If they do, it will disable the renaming stubs that we installed in the intermediate classes.