physical strings, identical symbols are the same physical object. You can tell by getting the unique object identifier of the symbol several times, like so:

```
>> 'string'.object_id
=> 3092010
>> 'string'.object_id
=> 3089690
>> :symbol.object_id
=> 69618
>> :symbol.object_id
=> 69618
```

Hashes sometimes show up in unusual circumstances. For example, Ruby does not support named parameters, but you can simulate them with a hash. Throw in a little syntactic sugar, and you can get some interesting behavior:

```
>> def tell_the_truth(options={})
>>   if options[:profession] == :lawyer
>>     'it could be believed that this is almost certainly not false.'
>>   else
>>     true
>>   end
>> end
>> nil
>> tell_the_truth
>> true
>> tell_the_truth(:profession => :lawyer )
=> "it could be believed that this is almost certainly not false."
```

This method takes a single optional parameter. If you pass nothing in, options will be set to an empty hash. If you pass in a :profession of :lawyer, you will get something different. The result is not fully true, but it is almost just as good, because the system will evaluate it as true. Notice that you didn't have to type in the braces. These braces are optional for the last parameter of a function. Since array elements, hash keys, and hash values can be almost anything, you can build some incredibly sophisticated data structures in Ruby, but the real power comes when you start to get into code blocks.

# Code Blocks and Yield

A code block is a function without a name. You can pass it as a parameter to a function or a method. For example:

```
>> 3.times {puts 'hiya there, kidd0'}
hiya there, kidd0
hiya there, kidd0
hiya there, kidd0
```