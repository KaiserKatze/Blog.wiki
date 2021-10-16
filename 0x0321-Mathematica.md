## 穷举复数的方根
```mathematica
ComplexRoot[x_, n_] := 
 Table[RootReduce[Power[x, 1/n] E^((2 k \[Pi] I)/n)], {k, 0, n - 1}]
```

### 实例
```mathematica
In[1]:= ComplexRoot[-8, 3]
Out[1]= {1 + I Sqrt[3], -2, 1 - I Sqrt[3]}
```
