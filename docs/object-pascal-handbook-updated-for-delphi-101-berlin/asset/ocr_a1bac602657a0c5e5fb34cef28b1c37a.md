How can we create an interface to this `TAthlete` object and refer to both operations in the `IWalker` and `IJumper` interfaces? Well, we cannot do that exactly, because there isn't a base interface we can use. Interfaces allow for a more dynamic type checking and type casting, though, so what we can do is convert an interface to a different one, as long as the object we are referring to supports both interfaces, something the compiler will be able to find out only at runtime. This is the code for that scenario:

```
procedure TForm1.Button3Click(Sender: TObject);
var
  Inf: IWalker;
begin
  Inf := TAthlete.Create;
  Inf.Position := 0;
  Show (Inf.Walk);
  Show (Inf.Run);
  Show ((Inf as IJumper).Jump);
end;
```

Of course, we could have picked either of the two interfaces, and converted that to the other. Using an as cast is a way to do a runtime conversion, but there are more options when you are dealing with interfaces, as we'll see in the next section.

# Interface Polymorphism

In the previous section we have seen how you can define multiple interfaces and have a class implement two of them. Of course, this could be extended to any number. You can also create a hierarchy of interfaces, as an interface can inherit from an existing interface:

```
ITripleJumper = interface (IJumper)
  ['0876F202-A4D3-11D2-8551-CCA30C584521']
  function TripleJump: string;
end;
```

This new interface type has all of the methods (and properties) of its base interface type and adds a new method. Of course, there are interface compatibility rules much the same as classes.

What I want to focus on in this section, though, is a slightly different topic, which is interface-based polymorphism. Given a general base class object, we can invoke a virtual method and be sure the correct version will be called. The same can happen for interfaces. With interfaces, however, we can go a step beyond and often have dynamic code that queries for an interface. Given that the object to interface relationship can be quite complex (an object can implement multiple interfaces and