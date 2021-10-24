## 基本命令
```octave
% 查看帮助
>> help

  For help with individual commands and functions type

    help NAME

  (replace NAME with the name of the command or function you would
  like to learn more about; for an operator, enclose "NAME" in quotes).

  For a more detailed introduction to GNU Octave, consult the manual.
  The manual may be read from the prompt by typing

    doc

  GNU Octave is supported and developed by its user community.
  For more information visit https://www.octave.org.

% 标量的四则运算
>> 5 + 6
ans = 11
>> 3 - 2
ans = 1
>> 5 * 8
ans = 40
>> 1 / 2
ans = 0.5000
>> 6 ^ 2
ans = 36

% 逻辑运算
>> 1 == 2
ans = 0
>> 3 ~= 4  % 注意在 Octave 中是用 ~= 表示不等号！
ans = 1
>> 5 > 3
ans = 1
>> 2 > 3
ans = 0
>> xor(1, 0)
ans = 1

% 格式化输出
>> disp(sprintf('pi = %.2f', pi))  % 输出圆周率时保留两位小数
pi = 3.14

% 修改缺省设定 —— 浮点数输出长度
>> format long
>> pi
ans = 3.141592653589793
>> format short
>> pi
ans = 3.1416
```

## 矩阵（向量）的创建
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

% 使用等差级数生成向量
>> v = 1:10
v =

    1    2    3    4    5    6    7    8    9   10

>> v = 1:.1:2  % 两个冒号中间的数为等差级数的公差
v =

    1.0000    1.1000    1.2000    1.3000    1.4000    1.5000    1.6000    1.7000    1.8000    1.9000    2.0000

% 新建全 1 矩阵
>> ones(3)  % 只有一个参数 n 的时候，生成 n 阶全 1 方阵
ans =

   1   1   1
   1   1   1
   1   1   1

>> ones(3, 2)  % 有两个参数 m 和 n 的时候，生成 m x n 全 1 矩阵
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

% 使用均匀分布，随机生成向量（矩阵）
>> rand(3)
ans =

   0.155224   0.323357   0.159372
   0.394633   0.106613   0.551962
   0.242102   0.297846   0.083343

>> rand(2, 3)
ans =

   0.9994   0.9105   0.9927
   0.9844   0.3591   0.2273

% 使用正态分布，随机生成向量（矩阵）
>> randn(4)
ans =

   1.0652e-01  -9.1467e-01   2.4689e-01  -5.4153e-01
   8.7758e-02   1.4742e-02  -2.1584e+00   2.6434e+00
   8.9189e-02  -1.2087e+00  -2.9656e-03   8.3867e-02
  -9.4063e-01  -1.8879e+00   6.9707e-01  -6.7233e-01

>> randn(2, 3)
ans =

   0.3555  -0.1851  -0.9824
   1.6620   1.5384  -1.0654

% 生成幻方
>> magic(3)
ans =

   8   1   6
   3   5   7
   4   9   2
```

## 矩阵（向量）的性质
```octave
% 返回矩阵 A 的形状大小（3 行 2 列）
>> A = [1 2; 3 4; 5 6]
A =

   1   2
   3   4
   5   6

>> size(A)  % 注意：在只有矩阵（向量）作为参数时，size 函数的返回值也是矩阵！
ans =

   3   2

>> size(A, 1)  % 给 size 函数提供第二个参数，可以获得矩阵（向量）在指定方向的大小（行数或列数）
               % 其中 1 表示纵向大小（行数），2 表示横向大小（列数）
ans = 3
>> size(A, 2)
ans = 2

% 矩阵（向量）的长度 —— 返回矩阵（向量）在所有方向上最长的大小
>> length(A)
ans = 3    % A 的行数大于列数，故而返回行数

% 取出向量中最大的元素
>> v = [1 15 2 0.5];
>> val = max(v)
val = 15
>> [val, ind] = max(v)
val = 15
ind = 2

% 取出矩阵的各列向量中最大的元素
>> max(A)
ans =

   5   6

>> [val, ind] = max(A)
val =

   5   6

ind =

   3   3

% 根据各元素是否满足指定逻辑判断条件，将浮点数向量变为布尔向量
>> v < 3
ans =

  1  0  1  1

% 找出向量中满足指定逻辑判断条件的元素的索引
>> find(v < 3)
ans =

   1   3   4

% 找出矩阵中满足指定逻辑判断条件的元素的索引（行序、列序）
>> A = magic(3);
>> [r,c] = find(A >= 5)
r =

   1
   2
   3
   1
   2

c =

   1
   2
   2
   3
   3

% 在矩阵的各列向量中分别找出最大的元素，输出一个行向量
>> max(A,[],1)
ans =

   8   9   7

% 在矩阵的各行向量中分别找出最大的元素，输出一个列向量
>> max(A,[],2)
ans =

   8
   7
   9
```

## 矩阵（向量）的切片（分块）
```octave
% 从矩阵中取出指定行和列的元素
>> A = [1 2; 3 4; 5 6];
>> A(3,2)
ans = 6

% 从矩阵中取出指定行的行向量
>> A(2,:)
ans =

   3   4

% 从矩阵中取出指定列的列向量
>> A(:,2)
ans =

   2
   4
   6

% 指定行数不是标量而是向量时，取出指定的若干行重构为矩阵
>> A([1 3],:)
ans =

   1   2
   5   6

% 对指定列的列向量重新赋值
>> A(:,2) = [10; 11; 12]
A =

    1   10
    3   11
    5   12

% 在矩阵右侧扩增列向量（或矩阵）
>> A = [A, [100; 101; 102]]
A =

     1    10   100
     3    11   101
     5    12   102

% 在矩阵下侧扩增行向量（或矩阵）
>> B = [A; [7 7 7]]
B =

     1    10   100
     3    11   101
     5    12   102
     7     7     7

% 提取矩阵的所有元素，以先列后行的顺序，重构为列向量
>> A(:)
ans =

     1
     3
     5
    10
    11
    12
   100
   101
   102

% 找出整个矩阵中最大的一个元素
>> max(max(A))
ans = 9
>> max(A(:))
ans = 9
```

## 矩阵（向量）的运算
```octave
% 矩阵加法、减法、乘法
>> A = [1 2; 3 4]
A =

   1   2
   3   4

>> B = [5 6; 7 8]
B =

   5   6
   7   8

>> A + B
ans =

    6    8
   10   12

>> A - B
ans =

  -4  -4
  -4  -4

>> A * B
ans =

   19   22
   43   50

% 矩阵的转置
>> A'
ans =

   1   3
   2   4

% 矩阵逐项运算
>> A + 1
ans =

   2   3
   4   5

>> A - 2
ans =

  -1   0
   1   2

>> A .* 11
ans =

   11   22
   33   44

>> A ./ 2
ans =

   0.5000   1.0000
   1.5000   2.0000

>> 1 ./ A
ans =

   1.0000   0.5000
   0.3333   0.2500

>> A .^ 2
ans =

    1    4
    9   16

>> log(A)
ans =

        0   0.6931
   1.0986   1.3863

>> exp(A)
ans =

    2.7183    7.3891
   20.0855   54.5982

>> abs([1;-2;-3])
ans =

   1
   2
   3

>> -ans
ans =

  -1
  -2
  -3

% 对向量各元素逐项求积
>> v = [1 15 2 0.5];
>> prod(v)
ans = 15

% 对矩阵各列分别逐项求和，输出一个行向量
>> C = magic(9);
>> sum(C, 1)
ans =

   369   369   369   369   369   369   369   369   369

% 对矩阵各行分别逐项求和，输出一个列向量
>> sum(C, 2)
ans =

   369
   369
   369
   369
   369
   369
   369
   369
   369

% 对矩阵主对角线上元素逐项求和
>> sum((C .* eye(9))(:))
ans = 369
>> trace(C)  % 矩阵的迹
ans = 369

% 对矩阵辅对角线上元素逐项求和
>> sum((C .* flipud(eye(9)))(:))
ans = 369

% 对向量各元素向下取整
>> floor(v)
ans =

    1   15    2    0

% 对向量各元素向上取整
>> ceil(v)
ans =

    1   15    2    1

% 矩阵的逆
>> inv(A)
ans =

  -2.0000   1.0000
   1.5000  -0.5000

% 矩阵的伪逆
>> pinv([1,1,0;1,1,0;0,0,0])
ans =

   0.2500   0.2500        0
   0.2500   0.2500        0
        0        0        0
```

## 利用 Octave 访问文件系统，加载、保存数据文件
```octave
% 查看当前目录路径
>> pwd
ans = C:\Users\Administrator

% 打开指定目录
>> cd E:\Temp

% 列举当前目录下所有文件夹、文件
>> ls
 Volume in drive E has no label.
 Volume Serial Number is 000E-4EF5

 Directory of E:\Temp

[.]     [..]    featuresX.dat

% 加载数据
>> load featuresX.dat

% 保存数据
>> x = rand(1, 100);
>> save x.mat x         % 以二进制模式保存
>> save x.txt x -ascii  % 以文本模式保存

% 删除文件
>> delete x.mat
```

## 工作区控制
```octave
% 查看内存中的变量符号（简报）
>> who
Variables visible from the current scope:

A    ans  v

% 查看内存中的变量符号（详情）
>> whos
Variables visible from the current scope:

variables in scope: top scope

   Attr Name        Size                     Bytes  Class
   ==== ====        ====                     =====  =====
        A           3x2                         48  double
        ans         1x22                        22  char
        v           1x3                         24  double

Total is 31 elements using 94 bytes

% 清理内存中的变量符号
>> clear
```

## 制图
```octave
% 绘制函数图像
>> t = 0:.01:.98;  % 确定定义域
>> y1 = sin(2*pi*4*t);  % 计算在指定定义域（采样点）上的函数值
>> y2 = cos(2*pi*4*t);
>> plot(t, y1);  % 绘制函数 y1(t) 的图形
>> hold on;  % 保留已绘制的函数图像
>> plot(t, y2, 'r');  % 绘制函数 y2(t) 的图形（这里第三个参数'r'表示用红线描绘 y2(t) 的函数图像）
>> xlabel('time');  % 给横轴命名
>> ylabel('value');  % 给纵轴命名
>> legend('sin', 'cos');  % 绘制图例
>> title('Sine/Cosine function');  % 给图片起个标题
>> print -dpng 'sin_cos.png';  % 将图片保存到当前目录下
>> clf  % （逐个）清除图片内容
>> close  % （逐个）关闭图片预览窗口

% 打开多个窗口分别绘制函数图像
>> figure(1), plot(t,y1); figure(2), plot(t,y2);  % 在 Figure 1 中绘制 y1(t)，在 Figure 2 中绘制 y2(t)

% 在一张图片中分行分列，在格子里分别展示函数图像
>> subplot(1,2,1), plot(t,y1); subplot(1,2,2), plot(t,y2);  % 将图片分为一行二列共计两个格子，第一个格子绘制 y1(t)，第二个格子绘制 y2(t)

% 用伪色绘制数值矩阵
>> imagesc(magic(5));
>> imagesc(magic(15)), colorbar, colormap gray;
```

## 条件控制
### if 语句
```octave
>> a = 42;
>> if a == 1,
  disp("The value is ONE!");
elseif a == 2,
  disp("The value is TWO!");
else,
  disp("The value is neither ONE nor TWO!");
end;
The value is neither ONE nor TWO!
```

### for 循环
```octave
>> for i=0:1:10;
  printf("%i! = %i\n", i, factorial(i));
end;
0! = 1
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
6! = 720
7! = 5040
8! = 40320
9! = 362880
10! = 3628800
```

### while 循环、break 语句、continue 语句、if 语句
```octave
>> v=[2, 4, 8, 16, 32, 64, 128, 256, 512, 1024]
>> i = 0; while true,
  i = i + 1;
  if v(i) < 64; continue; end;
  if v(i) > 64; break; end;
  printf("All I want is 64!\n");
end;
All I want is 64!
```

## 定义函数
```octave
% 在内置函数以外，自定义新的函数
>> function y = Square(x)
  y = x^2;
end;
>> y = Square(4)
y = 16

% 定义同时返回多个函数值的函数
>> function [y1, y2] = SquareAndCube(x)
  y1 = x^2;
  y2 = x^3;
end;
>> [y1, y2] = SquareAndCube(5)
y1 = 25
y2 = 125

% 经典损失函数 MSE （均方差）
>> function J = costFunctionJ(X, y, theta)
    % X is the "design matrix" containing training examples.
    % y is the class labels.
    m = size(X, 1);  % number of training examples
    pred = X * theta;  % predictions of hypothesis on all m examples
    sqrErrors = (pred - y).^2;  % squared errors

    J = 1/(2*m) * sum(sqrErrors);
end;
```

## 优化算法
```octave
function [jVal, gradient] = costFunction(theta)
  jVal = [...code to compute J(theta)...];
  gradient = [...code to compute derivative of J(theta)...];
end

options = optimset('GradObj', 'on', 'MaxIter', 100);
initialTheta = zeros(2,1);
   [optTheta, functionVal, exitFlag] = fminunc(@costFunction, initialTheta, options);
```