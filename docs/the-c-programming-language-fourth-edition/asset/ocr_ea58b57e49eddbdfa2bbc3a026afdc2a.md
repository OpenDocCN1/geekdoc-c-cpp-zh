```
res[i] = inner_product(ci,ci.end(),&v[0],double(0));
}
return res;
}
```

Some forms of inner_product are referred to as “dot product.”

# 40.6.3 partial_sum() and adjacent_difference()

The partial_sum() and adjacent_difference() algorithms are inverses of each other and deal with the notion of incremental change.

Given a sequence a, b, c, d, etc., adjacent_difference() produces a, b–a, c–b, d–c, etc.

Consider a vector of temperature readings. We could transform it into a vector of temperature changes like this:

```
vector<double> temps;
void f()
{
adjacent_difference(temps.begin(),temps.end(),temps.begin());
}
```

For example, 17, 19, 20, 20, 17 turns into 17, 2, 1, 0, –3.

Conversely, partial_sum() allows us to compute the end result of a set of incremental changes: template<typename In, typename Out, typename BinOp>

```
Out partial_sum(In first, In last, Out res, BinOp op)
```