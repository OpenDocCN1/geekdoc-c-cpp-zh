

## PRACTICE 9.3

修改脚本 textscanex 以计算数字列的平均值。

## Comparison of input file functions

要比较这些输入文件函数的用法，请考虑一个名为 xypoints.dat 的文件示例，该文件按以下格式存储某些数据点的 x 和 y 坐标：

```
>> type xypoints.dat
x2.3y4.56
x7.7y11.11
x12.5y5.5
```

我们希望能够将 x 和 y 坐标存储在向量中，以便绘制这些点。该文件中的行是字符和数字的组合，因此无法使用 load 函数。有必要将字符与数字分开，以便我们可以创建向量。以下是完成此任务的脚本大纲：

```
fileInpCompare.m
fid = fopen('xypoints.dat');
if fid == -1
    disp('File open not successful')
else
    % Create x and y vectors for the data points
    % This part will be filled in using different methods

    % Plot the points
    plot(x,y,'k*')
    xlabel('x')
    ylabel('y')

    % Close the file
    closeresult = fclose(fid);
    if closeresult == 0
        disp('File close successful')
    else
        disp('File close not successful')
    end
end
```

我们将使用四种不同的方法完成此脚本的中间部分：fgetl、fscanf（两种方式）和 textscan。

要使用 fgetl 函数，需要循环直到到达文件末尾，将每行读取为字符串，并将字符串解析为各个组件，将包含实际 x 和 y 坐标的字符串转换为数字。可以按以下方式完成：

```
% using fgetl
x = [];
y = [];
while ~feof(fid)
    aline = fgetl(fid);
    aline = aline(2:end);
    [xstr rest] = strtok(aline,'y');
    x = [x str2num(xstr)];
    ystr = rest(2:end);
    y = [y str2num(ystr)];
end
```

要改用 fscanf 函数，需要指定文件中每行的格式为：一个字符、一个数字、一个字符、一个数字和换行符。由于创建的矩阵将把文件中的每行存储在单独的列中，因此维度将为 4 x n，其中 n 是文件中的行数（由于我们不知道 n，因此改用 inf 指定）。x 字符将位于矩阵的第一行（每个元素中 'x' 的 ASCII 等效值），x 坐标将位于第二行，'y' 的 ASCII 等效值将位于第三行，第四行将存储 y 坐标。代码如下：

```
% using fscanf
mat = fscanf(fid, '%c%f%c%f\n', [4 inf]);
x = mat(2,:);
y = mat(4,:);
```

请注意，格式字符串中的换行符是必需的。数据文件本身是通过在 MATLAB Editor/Debugger 中输入创建的，要移到下一行使用了 Enter 键，这相当于换行符。它是文件中每行末尾的一个实际字符。重要的是要注意，如果 fscanf 函数正在查找数字，它会跳过空白字符（包括空格和换行符）。但是，如果它正在查找字符，则会读取一个空白字符。

在这种情况下，在从文件第一行读取 'x2.3y4.56' 之后，如果格式字符串为 '%c%f%c%f'（不带 '\n'），它将尝试再次使用 '%c%f%c%f' 进行读取，但第一个 '%c' 读取的下一个字符将是换行符——然后它会为 '%f' 找到第二行上的 'x'——这不是我们想要的！（这与前面示例的区别在于，之前我们每行读取一个数字后跟一个字符。因此，在查找下一个数字时，它会跳过换行符。）

由于我们知道文件中的每行都包含 'x' 和 'y'，而不仅仅是任何随机字符，我们可以将此构建到格式字符串中：

```
% using fscanf method 2

mat = fscanf(fid, '*x%f*y\n', [2 inf]);
x = mat(1, :);
y = mat(2, :);
```

在这种情况下，字符 'x' 和 'y' 不会被读入矩阵，因此矩阵只有 x 坐标（第一行）和 y 坐标（第二行）。

最后，要使用 textscan 函数，我们可以在格式字符串中为 'x' 和 'y' 字符放入 '%c'，或者像 fscanf 那样将它们构建进去。如果我们将它们构建进去，格式字符串本质上指定文件中有四列，但它只会将包含数字的列读入单元数组 xydat 中的单元向量。换行符不是必需的原因是 textscan。格式字符串指定文件中列的外观，而使用 fscanf 时，它指定文件中每行的格式。因此，这是一种略有不同的查看文件格式的方式。

```
% using textscan

xydat = textscan(fid, '*x%f*y%f');
x = xydat{1};
y = xydat{2};
```

总结一下，我们现在已经了解了从文件读取的四种方法。load 函数只有在文件中的值都是同一类型且每行的值数量相同时才能工作，这样才能将它们读入矩阵。如果不是这种情况，必须使用较低级别的函数。要使用这些函数，必须先打开文件，然后在读取完成后关闭它。

fscanf 函数将读入矩阵，将字符转换为其 ASCII 等效值。textscan 函数则会读入单元数组，该数组将文件中的每列存储为单元数组中的单独列向量。最后，fgetl 函数可以在循环中用于将文件中的每行作为单独的字符串读取，然后必须使用操作函数将字符串拆分为片段并转换为数字。

## QUICK QUESTION!

如果数据文件采用以下格式，可以使用哪个文件输入函数来读取它？

```
48 25 23 23
12 45 1 31
31 39 42 40
```

答案：任何文件输入函数都可以使用，但由于文件仅包含数字，load 函数将是最简单的。

## 9.1.3 写入文件

有几个较低级别的函数可以写入文件。我们将重点介绍 fprintf 函数，它可以用于写入文件，也可以用于向文件追加内容。

要一次写入一行到文件，可以使用 fprintf 函数。像其他低级函数一样，文件必须先打开以进行写入（或追加），并在写入完成后关闭。当然，我们一直在使用 fprintf 向屏幕写入。屏幕是默认输出设备，因此如果未指定文件标识符，输出将发送到屏幕；否则，它将发送到指定的文件。屏幕的默认文件标识符号是 1。一般形式是

```
fprintf(fid, 'format', variable(s));
```

fprintf 函数实际上返回写入文件的字节数，因此如果不想看到该数字，应使用分号抑制输出，如下所示。

以下是写入名为 tryit.txt 的文件的示例：

```
>> fid = fopen('tryit.txt', 'w');
>> for i = 1:3
    fprintf(fid,'The loop variable is %d\n', i);
end
>> fclose(fid);
```

fopen 函数调用中的权限字符串指定文件是打开以进行写入。就像从文件读取时一样，应该真正检查 fopen 和 fclose 的结果，以确保它们成功。fopen 尝试打开文件以进行写入。如果文件已存在，则内容将被擦除，就好像文件不存在一样。如果文件当前不存在（这是常态），则会创建一个新文件。fopen 可能会失败，例如，如果没有空间创建这个新文件。

> 注意
> 向屏幕写入时，fprintf 返回的值不可见，但可以存储在变量中。

要查看写入文件的内容，我们可以打开它（用于读取）并循环使用 fgetl 读取每一行：

```
>> fid = fopen('tryit.txt');
>> while ~feof(fid)
    aline = fgetl(fid)
end
```

```
aline =
The loop variable is 1
aline =
The loop variable is 2
aline =
The loop variable is 3
>> fclose(fid);
```

当然，我们也可以直接使用 type 显示内容。

这里是另一个示例，将矩阵写入文件。首先创建一个 2 x 4 矩阵，然后使用格式字符串 '%d %d %d %d' 将其写入文件，这意味着矩阵中的每列将作为文件中的单独一行写入。

```
>> mat = [20 14 19 12; 8 12 17 5]
mat =
    20    14    19    12
     8    12    17     5
```

```
>> fid = fopen('randmat.dat', 'w');
>> fprintf(fid, '%d %d %d %d', mat);
>> fclose(fid);
```

由于这是一个矩阵，可以使用 load 函数将其读入。

```
>> load randmat.dat
>> randmat
randmat =
    20     8
    14    12
    19    17
    12     5
```

```
>> randmat'
ans =
    20    14    19    12
     8    12    17     5
```

