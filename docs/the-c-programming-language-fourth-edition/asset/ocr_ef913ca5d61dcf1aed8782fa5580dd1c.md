An object of built-in type is trivially copyable, and has standard layout.
Also, an array of trivially copyable objects is trivially copyable and an array of standard layout objects has standard layout.

Consider an example:

```
template<typename T>

void mycopy(T* to, const T* from, int count);
```

I'd like to optimize the simple case where T is a POD. I could do that by only calling mycopy() for PODs, but that's error-prone: if I use mycopy() can I rely on a maintainer of the code to remember never to call mycopy() for non-PODs? Realistically, I cannot. Alternatively, I could call std::copy(), which is most likely implemented with the necessary optimization. Anyway, here is the general and optimized code:

# Structures, Unions, and Enumerations

# Chapter 8

```
template<typename T>

void mycopy(T* to, const T* from, int count)
{

if (is_pod<T>::value)

memcpy(to,from,count*sizeof(T));

else

for (int i=0; i!=count; ++i)

to[i]=from[i];
```