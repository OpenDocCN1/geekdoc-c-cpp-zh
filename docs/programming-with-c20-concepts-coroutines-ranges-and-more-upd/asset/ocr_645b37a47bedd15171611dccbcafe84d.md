![](bbox=[0.146, 0.086, 0.882, 0.292])

Figure 1.3: The elements of a concept.

A concept always starts with a template-head. The reason is that concepts are predicates in generic code, which makes them templates. The template-head of a concept comes with the same power and limitations as that of any other function or class template. We can use type and non-type template parameters (NTTPs) parameters, class or typename, or a concept to declare a template type parameter.

After the template-head, Figure 1.3 shows the new keyword concept. This starts the concept and tells the compiler that this is the definition of a concept and not, for example, a variable template.

Of course, a concept must have a name. I picked MyConcept, yes I know, a great name. After the concept name, we see the equal sign followed by requirements. We assign these requirements to our concept MyConcept. As you can see, these requirements can be put together using boolean algebra. Figure 1.3 also shows that we can use either concepts or type-traits as requirements.

With that knowledge, we can look at Listing 1.10 on page 30, which uses the requires expression for Add and attaches it this time to a concept called Addable.

```
template<typename... Args>
concept Addable = requires(Args... args)
{
    (... + args);
    requires are_same_v<Args...>;
    requires sizeof...(Args) > 1;
    {( ... + args )} noexcept -> same_as<first_arg_t<Args...>>;
};
```