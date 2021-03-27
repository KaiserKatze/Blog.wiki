穷举复数的方根：
```mathematica
ComplexRoot[x_, n_] := 
 For[k = 0, k < n, k++, 
  Print[RootReduce[Power[x, 1/n]*E^((2 k \[Pi] I)/n)]]]
```