


## 2.2.4 主程序

主程序列于函数 2.3 main 中。调用的主要函数为：

```
function [itree,tree,iter] = gmdh(n,m,nt,pii,niter,x,y,foutl) //main function for computing the tree of quadratic polynomials
function [yy,itr]=comp(zz,tree,tree,iter) // for evaluating the Ivakhnenko polynomials and coefficients
```

调用的辅助函数为：

```
function conv(mm,iter,nt,x,y,foutl) // for checking convergence
function st = stat(nc,ywork,xwork) // for statistics
function [ir,d] = sorting(d,1,index) // for sorting statistics
function MeasuredPredicted(Y,Ym,string)// for plotting
function ModelResults(Y,Ym,string) //plots results for series y and y_model
```

### 函数 2.3 main

```
% Onubolu, G. C.
% GROUP METHOD FOR DATA HANDLING (GMDH): Analysis Applying MATLAB %

% GROUP METHOD FOR DATA HANDLING (GMDH): Analysis Applying MATLAB Toolbox
Version 1.0

% MATLAB's power applied to GMDH
% Commenced: July 24, 2006
% Fully debugged: December 13, 2008

clear all;
close all;

'GMDH' % Display label.
Group Method for Data Handling

global iter;

percent=75; %percentage of total for training, nt: 75% is good
niter=0;
nprnt=1;
pii=0.0;

%data: last column is Y (the response) remaining columns are covariates, X
file.name='input.txt';
aa = load(file.name);
[len, wid] = size(aa);
n = len; % # of data points
m = wid - 1; % # of columns for X
nt = floor((percent/100)*n);
% Program for GMDH algorithm
X = aa(:, 1:m); %copy from 1st to last but one columns of original data into X
y(:,1) = aa(:, wid); %copy from last column of original data into Y
%
%Make a copy of array x(i,j) to ev(i,j), vector y(i) to ysave(i)
for i = 1:n
    ysave(i) = y(i); %save y
    for j = 1:m
        ev(i,j) = x(i,j); %save x
    end
end

%open files
fout1 = fopen('gmdh.txt', 'w+');
fout2 = fopen('observed.txt', 'w+');
fout3 = fopen('estimate.txt', 'w+');

%compute a tree of quadratic polynomials
[itree,tree,iter] = gmdh(n,m,nt,pii,niter,x,y,fout1); %itree,tree,iter
fprintf(fout1, '\n\n # Observed Estimate Diff PercDiffError\n');
fprintf(fout1, '\n===============================================================\n');

for i = 1:nt %===============================//
    for j = 1:m
        zz(j) = ev(i,j); %Read each row of X for processing
    end
    %call subroutine to evaluate the Ivakhnenko polynomial
    [yy,iter] = comp(zz, itree, tree, iter);
    er = abs(ysave(i) - yy); %yy is from comp(zz) and is global
    if (ysave(i) ~= 0 && i > nt)
        perer = abs(100.*er/ysave(i)); %save only testing data
        error(i,1) = power(er,2); error(i,2) = perer; %errors
        %save output in files
        out(i) = yy; % save in array
        diff(i) = er; %save in array
        percent_diff(i) = perer; %save in array
    end

    fprintf(fout1, '\n %8.3f %8.3f %8.3f %8.3f', ysave(i), yy, er, perer);
    fprintf(fout2, '%8.3f\n', ysave(i));
    fprintf(fout3, '%8.3f\n', yy);
end %if
end % for
fprintf(fout1, '\n Testing MSE error =%8.3f\n', mean(error(:,1)));
fprintf(fout1, '\n Testing PDiff error =%8.3f\n', mean(error(:,2)));
%end

% The Ivakhnenko polynomial is printed only if it is a simple quadratic
if (iter == 1)
    fprintf(fout1, '\n Ivakhnenko polynomial\n');
    fprintf(fout1, '\n y = a + bu + cv + duv + eu^2 + fv^2\n ');
    fprintf(fout1, '\n W1 = s = tree(1,1,1), b = tree(1,1,2), c = tree(1,1,3), d = tree(1,1,4), e = tree(1,1,5), f = tree(1,1,6)\n');
    fprintf(fout1, '\n u = x(itr(2)), v = x(itr(3))\n');
    %end
end

%Close files
fclose(fout1);
fclose(fout2);
fclose(fout3);

%print on screen
disp(' # Observed Estimate Diff PercDiffError');
disp(' ------------------------------------------------');
for i = 1:n
    XX = sprintf('%d %8.3f %8.3f %8.3f %8.3f', i, ysave(i), out(i), diff(i), percent_diff(i));
    disp(XX)
end
end

YY1 = sprintf('\n Testing MSE error =%8.3f\n', mean(error(:,1)));
YY2 = sprintf('\n Testing PDiff error =%8.3f\n', mean(error(:,2)));
disp(YY1)
disp(YY2)
% The Ivakhnenko polynomial is printed only if it is a simple quadratic
disp(' Ivakhnenko polynomial ');
disp(' W1 = s = tree(1,1,1), b = tree(1,1,2), c = tree(1,1,3), d = tree(1,1,4), e = tree(1,1,5), f = tree(1,1,6)');
W2 = sprintf('\n u = x(itr(2)), v = x(itr(3))');
disp(W1)
disp(W2)
```

% 绘制观测值和估计值的图表
Plot_Observed_EstimatedValues;
% 程序结束

## 2.3 案例研究

### 2.3.1 案例研究 1

此问题摘自 Farlow 的著作：《用于简化 GMDH 模型的 SAS 程序》：Michael H. Prager，第 291-315 页。共有 26 个数据点，包含五个输入变量（未描述）和一个输出变量，如表 2.1 所示。

### 输入

- 自变量数量 = 5
- 数据点数量 = 26
- GMDH 在停止前执行的层数 = 1
- 每次迭代变量数量的分数增加 = 0.2

### 输出

由于有五个输入，两两变量组合的对数为 \(\binom{m}{2} = m(m-1)/2 = 5(5-1)/2 = 10\) 对。因此，数组 \(d\) 中有 10 个目标函数（外部准则值），按非递减顺序排列。理解如何解释 GMDH 算法的输出非常重要，这些输出列为 GMDH _输出信息_。在本示例中，我们使用了总数据集的 70% 进行训练。

从第一次迭代（层级）开始，有五个输入参数，因此根据关系式 \(p = m(m-1)/2\)（其中 \(m = 5\)），我们有 p = 10 对输入。我们可以列出这些对如下：\((x_{i,1}, x_{i,2})\)、\((x_{i,1}, x_{i,3})\)、\((x_{i,1}, x_{i,4})\)、\((x_{i,1}, x_{i,5})\)、\((x_{i,2}, x_{i,3})\)、\((x_{i,2}, x_{i,4})\)、\((x_{i,2}, x_{i,5})\)、\((x_{i,3}, x_{i,4})\)、\((x_{i,3}, x_{i,5})\) 和 \((x_{i,4}, x_{i,5})\)，其中 \(i \in [n_u + 1, n]\) 表示检验数据集。检验误差的最小值为 \(EPI = 0.006\)，而下一个值为 0.007。这些值分别对应 GMDH 网络第一层中的神经元 2 和 8。这表明神经元 2 是最佳的

### 表 2.1. 五输入单输出问题（摘自 Farlow 的著作）。

| # | x1 | x2 | x3 | x4 | x5 | y |
|---|---|---|---|---|---|---|
| 1 | 1.4324 | 21.482 | 1.3957 | 1.4309 | 23.5353 | 22.185 |
| 2 | 0.3434 | 21.6878 | -0.0306 | -4.7577 | 22.1819 | 15.2626 |
| 3 | 0.2527 | 22.2133 | 1.8564 | -4.0028 | 24.1853 | 15.1236 |
| 4 | -1.0725 | 22.8959 | -0.9865 | -1.006 | 23.6404 | 16.1317 |
| 5 | -0.6404 | 23.0648 | -1.9811 | -0.535 | 21.2181 | 15.0551 |
| 6 | -1.0965 | 23.3373 | 0.8944 | 2.819 | 23.4471 | 18.493 |
| 7 | 1.0645 | 24.8361 | -1.4909 | 3.495 | 22.1102 | 15.4711 |
| 8 | 0.6644 | 26.582 | -1.0806 | 0.7533 | 25.8578 | 15.4483 |
| 9 | -0.6407 | 26.9486 | -0.6113 | -7.0433 | 25.5455 | 15.0973 |
| 10 | 0.648 | 27.2197 | 0.4729 | -0.511 | 28.3249 | 16.2165 |
| 11 | -0.8836 | 27.7938 | -1.0194 | 2.3419 | 25.581 | 15.656 |
| 12 | 0.7592 | 28.8897 | 1.83 | -4.83 | 31.906 | 17.2672 |
| 13 | 1.2589 | 29.3235 | 0.6369 | -4.5846 | 27.9323 | 19.076 |
| 14 | -0.2705 | 30.1815 | 0.1823 | -1.4904 | 29.8858 | 15.1402 |
| 15 | -1.0699 | 30.4115 | -1.3615 | 0.1228 | 29.6108 | 15.7351 |
| 16 | -0.6103 | 30.9182 | -0.279 | -5.1598 | 31.744 | 15.6332 |
| 17 | -0.054 | 31.2739 | 1.4213 | -1.8428 | 33.0698 | 15.0727 |
| 18 | -0.0472 | 31.7831 | -0.3899 | 0.0973 | 30.9779 | 14.9354 |
| 19 | 0.2489 | 23.8578 | -1.4783 | 0.0080 | 22.4089 | 15.0456 |
| 20 | 0.0113 | 24.4009 | -0.8482 | 1.0198 | 23.7643 | 15.1338 |
| 21 | -1.2599 | 25.3547 | 1.9878 | 1.4693 | 26.5690 | 21.4214 |
| 22 | -0.9801 | 25.8602 | 1.4458 | 1.2403 | 25.5077 | 18.1862 |
| 23 | 0.8444 | 26.0204 | 1.0789 | 2.3604 | 27.3899 | 17.2739 |
| 24 | 0.9876 | 28.3329 | 1.5969 | -2.4026 | 30.8196 | 18.4304 |
| 25 | -1.1676 | 28.9977 | 0.5527 | -4.3260 | 30.2551 | 18.6360 |
| 26 | -0.6454 | 32.2099 | -0.2656 | -2.0461 | 31.0517 | 15.7772 |

因为它具有最小的 EPI 值 0.006，其次是神经元 8。这意味着在第一层中，神经元 2 连接到 (x1, x2, x4)，而神经元 8 连接到 (x1, x3, x4)。神经元 2 的六个系数给定在 tree[1][1][i] 中，而神经元 8 的系数给定在 tree[1][2][i] 中，对应于用于 Ivakhnenko 多项式的六个系数，其中 i = 1, ..., 6。我们接受对应于神经元 2、8、3、9 和 4 的 50% 最佳解以进入下一层级或迭代。

在 GMDH 网络的第二次迭代（层级）中，检验误差的最小值为 EPI = 0.002。该值对应神经元 1 或 8。这表明神经元 1 或 8 是最佳的。最佳

