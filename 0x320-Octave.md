## 常用命令
```octave
% 新建行向量
>> a = [1 2 3]
a =

   1   2   3

% 新建列向量
>> a = [1;2;3]
a =

   1
   2
   3

% 新建 2 x 3 矩阵
>> A = [1 2; 3 4; 5 6]
A =

   1   2
   3   4
   5   6

% 新建全 1 矩阵
>> ones(3)
ans =

   1   1   1
   1   1   1
   1   1   1

>> ones(3, 2)
ans =

   1   1
   1   1
   1   1

% 新建全 0 矩阵
>> zeros(2)
ans =

   0   0
   0   0

>> zeros(3, 4)
ans =

   0   0   0   0
   0   0   0   0
   0   0   0   0

% 新建单位矩阵（对角矩阵）
>> eye(3)
ans =

Diagonal Matrix

   1   0   0
   0   1   0
   0   0   1

>> eye(2, 3)
ans =

Diagonal Matrix

   1   0   0
   0   1   0

```