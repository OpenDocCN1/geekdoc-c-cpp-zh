

下面显示了一个读取这些数据并回显打印它们的脚本：

```
textscanex.m
% Reads data from a file using textscan
fid = fopen('subjexp.dat');
if fid == -1
    disp('File open not successful')
else
    % Reads numbers and characters into separate elements
    % in a cell array
    subjdata = textscan(fid,'%f %c');
    len = length(subjdata{1});
    for i = 1:len
        fprintf('%5.1f %c\n',subjdata{1}(i),subjdata{2}(i))
    end
    closeresult = fclose(fid);
    if closeresult == 0
        disp('File close successful')
    else
        disp('File close not successful')
    end
end
```

执行此脚本将产生以下结果：

```
>> textscanex
5.3 a
2.2 b
3.3 a
4.4 a
1.1 b
File close successful
```

## 练习 9.3

修改脚本 textscanex 以计算数字列的平均值。

### 9.1.2.1 输入文件函数比较

要比较这些输入文件函数的用法，请考虑一个名为 'xypoints.dat' 的文件示例，该文件按以下格式存储某些数据点的 x 和 y 坐标：

```
>> type xypoints.dat
x2.3y4.56
x7.7y11.11
x12.5y5.5
```

我们希望能够将 x 和 y 坐标存储在向量中，以便绘制这些点。该文件中的行存储了字符和数字的组合，因此无法使用 load 函数。有必要将字符与数字分开，以便我们可以创建向量。以下是完成此任务的脚本大纲：

```matlab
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

要使用 fgetl 函数，需要循环直到到达文件末尾，将每一行读取为字符串，并将字符串解析为各个组件，并将包含实际 x 和 y 坐标的字符串转换为数字。这可以通过以下方式完成：

```matlab
% using fgetl
x = [];
y = [];
while feof(fid) == 0
    aline = fgetl(fid);
    aline = aline(2:end);
    [xstr, rest] = strtok(aline,'y');
    x = [x str2double(xstr)];
    ystr = rest(2:end);
    y = [y str2double(ystr)];
end
```

要改用 **fscanf** 函数，需要指定文件中每一行的格式为一个字符、一个数字、一个字符、一个数字和换行符。由于将要创建的矩阵将文件中的每一行存储在单独的列中，因此维度将为 4 x n，其中 n 是文件中的行数（由于我们不知道，因此指定 inf）。x 字符将位于矩阵的第一行（每个元素中 'x' 的 ASCII 等效值），x 坐标将位于第二行，'y' 的 ASCII 等效值将位于第三行，第四行将存储 y 坐标。代码如下：

```matlab
% using fscanf
mat = fscanf(fid, '%c%f%c%f\n', [4, inf]);
x = mat(2,:);
y = mat(4,:);
```

请注意，格式字符串中的换行符是必要的。数据文件本身是通过在 MATLAB 编辑器/调试器中输入创建的，要移到下一行使用了 Enter 键，这相当于换行符。它是文件中每一行末尾的一个实际字符。重要的是要注意，如果 **fscanf** 函数正在查找数字，它将跳过空白字符（包括空格和换行符）。但是，如果它正在查找字符，它将读取空白字符（包括换行符）。

在这种情况下，在从文件的第一行读取 'x2.3y4.56' 之后，如果格式字符串为 '%c%f%c%f'（不带 '\n'），它将尝试再次使用 '%c%f%c%f' 进行读取，但它为第一个 '%c' 读取的下一个字符将是换行符，然后它将在第二行中为 '%f' 找到 'x'——这不是我们想要的！（这与之前的示例不同之处在于，之前我们在每一行中读取一个数字后跟一个字符。因此，在查找下一个数字时，它会跳过换行符。）

由于我们知道文件中的每一行都包含字母 'x' 和 'y'，而不仅仅是任何随机字符，我们可以将此构建到格式字符串中：

```matlab
% using fscanf method 2
mat = fscanf(fid, 'x%fy%f\n', [2, inf]);
x = mat(1,:);
y = mat(2,:);
```

在这种情况下，字符 'x' 和 'y' 不会被读入矩阵，因此矩阵只有 x 坐标（在第一行）和 y 坐标（在第二行）。

最后，要使用 textscan 函数，我们可以在格式字符串中为 'x' 和 'y' 字符放入 '%c'，或者像 fscanf 那样将它们构建进去。如果将它们构建进去，格式字符串本质上指定文件中有四列，但它只会将带有数字的列读入单元数组 xydat 中的列向量。不需要换行符的原因是，使用 textscan 时，格式字符串指定文件中列的外观，而使用 fscanf 时，它指定文件中每一行的格式。因此，这是一种略有不同的查看文件格式的方式。

```matlab
% using textscan
xydat = textscan(fid, 'x%fy%f');
x = xydat{1};
y = xydat{2};
```

总结一下，我们现在已经了解了从文件读取的四种方法。load 函数只有在文件中的值都是相同类型且文件中每一行的数量相同时才能工作，这样它们就可以全部读入矩阵。如果不是这种情况，则必须使用较低级别的函数。要使用这些函数，必须先打开文件，然后在读取完成后关闭它。

**fscanf** 函数将读入矩阵，将字符转换为其 ASCII 等效值。textscan 函数将改为读入单元数组，该数组将文件中的每一列存储为单元数组中的单独列向量。最后，fgetl 函数可以在循环中使用，以将文件中的每一行读取为单独的字符串；然后必须使用字符串操作函数将字符串拆分为片段并转换为数字。

### 快速问题！

如果数据文件采用以下格式，可以使用哪些文件输入函数来读取它？

| 48 | 25 | 23 | 23 |
|---|---|---|---|
| 12 | 45 | 1 | 31 |
| 31 | 39 | 42 | 40 |

### 答案

可以使用任何文件输入函数，但由于文件仅包含数字且每行有四个，load 函数将是最简单的。

## 9.1.3 写入文件

有几个较低级别的函数可以写入文件。与其他低级函数一样，文件必须首先打开以进行写入（或追加），并且在写入完成后应关闭。

> **注意**
> 向屏幕写入时，fprintf 返回的值不可见，但可以存储在变量中。

我们将专注于 **fprintf** 函数，它可以用于写入文件，也可以用于向文件追加。要一次写入一行到文件，可以使用 **fprintf** 函数。我们当然一直在使用 **fprintf** 向屏幕写入。屏幕是默认输出设备，因此如果未指定文件标识符，输出将发送到屏幕；否则，它将发送到指定的文件。屏幕的默认文件标识符号是 1。一般形式是：

```
fprintf(fid, 'format', variable(s));
```

**fprintf** 函数实际上返回写入文件的字节数，因此如果不希望看到该数字，应使用分号抑制输出，如下所示。

以下是写入名为“tryit.txt”的文件的示例。

```
>> fid = fopen('tryit.txt', 'w');
>> for i = 1:3
fprintf(fid, 'The loop variable is %d\n', i);
end
>> fclose(fid);
```

**fopen** 函数调用中的权限字符串指定文件是打开以进行写入。与从文件读取一样，实际上应检查 **fopen** 和 **fclose** 的结果以确保它们成功。**fopen** 函数尝试打开文件以进行写入。如果文件已存在，则内容将被擦除，就好像文件不存在一样。如果文件当前不存在（这通常是常态），则会创建一个新文件。**fopen** 可能会失败，例如，如果没有空间创建这个新文件。

要查看写入文件的内容，我们可以打开它（用于读取）并循环使用 **fgetl** 读取每一行：

```
>> fid = fopen('tryit.txt');
>> while ~feof(fid)
aline = fgetl(fid);
disp(aline)
end
The loop variable is 1
The loop variable is 2
The loop variable is 3
>> fclose(fid);
```

当然，我们也可以使用 type 显示内容。

