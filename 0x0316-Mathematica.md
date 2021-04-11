穷举复数的方根：
```mathematica
ComplexRoot[x_, n_] := 
 Table[RootReduce[Power[x, 1/n] E^((2 k \[Pi] I)/n)], {k, 0, n - 1}]
```