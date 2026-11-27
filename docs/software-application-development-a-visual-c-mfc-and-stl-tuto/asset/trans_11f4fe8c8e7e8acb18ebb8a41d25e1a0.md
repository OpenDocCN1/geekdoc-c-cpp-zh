
x_vec[1] = 1; // 初始猜测
break;
default:
    cout << "\n MyMathProblem(), 问题类型值不正确。\n";
    valid = 0;
    break;
}
if(valid != 0)
{
    // 使用牛顿法确定满足 F(x) = 0 的 x
    //ProbObj.newt(x_vec, n, &check, funcv);
    ProbObj.newt(x_vec, n, &check);
    cout << "\n MyMathProblem(), x_vec: \n";
    ProbObj.printVector(x_vec,n);
}
// 释放内存
if(x_vec != NULL)
{
    delete[] x_vec;
    x_vec = NULL;
}
return valid;
}

// 手动编码的断言函数
int AssertManualFn(bool expr, char *file_name, int line)
{
    // 检查 expr 的真值
    if(!(expr))
    {
        // 向用户打印消息
        PrintAssertMsg(file_name, line);
        // 为该函数生成本机代码
        __asm(int 3);
    }
    return 0;
}

void PrintAssertMsg(char *file_name, int line)
{
    FILE *ofp = NULL; // 输出文件指针
    // 向用户打印消息
    printf("\n PrintAssertMsg()\n 断言失败：\n 文件 = %s\n 行 = %d\n", file_name, line);
    // 打开文件以供写入
    ofp = fopen("assert_log.txt", "w");
    // 如果无法打开文件，则发出警告
    if(ofp == NULL)
    {
        cerr << "PrintAssertMsg(): 警告！无法打开 'assert_log.txt' 文件\n";
        cout << "\a"; // 发出警报声
    }
    else
    {
        fprintf(ofp, "断言失败，文件 = %s，行 = %d。\n",
                file_name, line); // 将消息写入文件
        fclose(ofp); // 关闭文件
    }
}

// -- 牛顿方法 PNS

// 构造函数
CNewtonMethod::CNewtonMethod()
{
    cout << "\nCNewtonMethod() :CNewtonMethod()\n";

    // 初始化类成员指向 double 的指针 fvec
    fvec = NULL;
}

// 析构函数
CNewtonMethod::~CNewtonMethod()
{
    cout << "\nCNewtonMethod::~CNewtonMethod()\n";

    // 如果 fvec 尚未在 memory_delete_newt() 中被删除，则删除指向 double 的指针 fvec
    if(fvec != NULL)
    {
        delete[] fvec;
        fvec = NULL;
    }
}

// 用户定义的函数，指定希望等于零且需计算 x 的数学函数 F(x)
// 使其等于零并求解 x。
void CNewtonMethod::funcv(int n, double *x, double *f)
{
    int problem_type = PROBLEM_TYPE;

    // 初始化
    switch(problem_type)
    {
        case 0: // 标量变量的标量函数（非线性）
            f[0] = x[0]*x[0] - 1;
            break;

        case 1: // 向量变量的向量函数（线性
            // 和非线性）
            f[0] = x[0] + 2;
            f[1] = x[1]*x[1] - 1;
            break;

        case 2: // 向量变量的向量函数（线性）
            f[0] = x[0] - 1;
            f[1] = x[1] - x[0] - x[3];
            f[2] = x[2] - 2*x[1];
            f[3] = x[3] - 3*x[2];
            break;

        case 3: // 向量变量的向量函数（非线性）
            f[0] = x[0]*x[0] + x[1]*x[1] - 20; // 由 x0 = 2 满足，
            x1 = 4
            f[1] = 2*x[0]*x[1] - 16;       // 由 x0 = 2 满足，
            x1 = 4
            break;
        case 4:
            f[0] = x[0]*cos(x[1]) + 1; // 由（近似）x0 =
            2.156, x1 = 4.230 满足
            f[1] = (exp(x[0] - 2))*sin(x[1]*0.5) - 1;
            // 由（近似）x0 = 2.156, x1 = 4.230 满足
            break;
        default:
            cout << "\n CNewtonMethod::funcv(), 问题类型值不正确\n";
            break;
    }
}

// 牛顿方法：C 语言数值算法 第 9.7 节
//void CNewtonMethod::newt(float x[], int n, int *check, void(*vecfunc)
//(int, float[], float[]))
void CNewtonMethod::newt(double *x, int n, int *check)
{
    int i;
    int its;
    int j;
    int *indx = NULL;
    double d;
    double den;
    double f;
    double fold;
    double stpmax;
    double sum;
    double test;
    double temp;
    double **fjac = NULL;
    double *g = NULL;
    double *p = NULL;
    double *xold = NULL;

    // 内存分配
    indx = memory_ivector(n);
    g = memory_dvector(n);
    p = memory_dvector(n);
    xold = memory_dvector(n);
    fvec = memory_dvector(n);       // 在 newt() 中全局使用的全局变量
    以及 fmin()，并作为参数传递给 fdjac() 和 funcv()。
    fjac = memory_matrix(n,n);

    // nrfuncv = vecfunc;
    f = fmin(x, n);        // fvec 也由此调用计算
    test = 0.0;            // 测试初始猜测是否为根。使用比
    简单的 TOLF 更严格的测试。
    for(i=0; i<n; i++)
    {
        if(fabs(fvec[i]) > test)
        {
            test = fabs(fvec[i]);
        }
    }
    if(test < 0.01*TOLF)
    {
        *check = 0;
        memory_delete_newt(indx, g, p, xold, fjac, n);
        return;
    }
    for(sum=0.0, i=0; i<n; i++)
    {
        sum += SQR(x[i]);     // 计算线搜索的 stpmax
    }
    stpmax = STPMX*FMAX(sqrt(sum), (double)n);
    // 迭代循环开始
    for(its = 0; its < MAXITS; its++)
    {
        fdjac(n, x, fvec, fjac);
        for(i=0; i<n; i++)
        {
            for(sum=0.0, j=0; j<n; j++)
            {
                sum += fjac[j][i]*fvec[j];
            }
            g[i] = sum;
        }
        for(i=0; i<n; i++)
        {
            xold[i] = x[i];         // 存储 x
        }
        fold = f;                 // 存储 f
        for(i=0; i<n; i++)
        {
            p[i] = -fvec[i];        // 线性方程组的右端
        }
        ludcmp(fjac, n, indx, &d);  // 通过 LU 分解求解线性方程组
        lubksb(fjac, n, indx, p);
        // lnsrch 返回新的 x 和 f。它还在新的 x 处计算 fvec
        x 时调用 fmin。
        // lnsrch(n, xold, fold, g, p, x, &f, stpmax, check, fmin);
        lnsrch(n, xold, fold, g, p, x, &f, stpmax, check);
        test = 0.0;               // 测试函数值上的收敛
        for(i=0; i<n; i++)
        {
            if(fabs(fvec[i]) > test)
            {
                test = fabs(fvec[i]);
            }
        }
    }

    if(test < TOLF)
    {
        *check = 0;
        memory_delete_newt(indx, g, p, xold, fjac, n);
        return;
    }

    // 检查 f 的梯度是否为零，即虚假收敛。
    if(*check)
    {
        test = 0.0;
        den = FMAX(f, 0.5*n);
        for(i=0; i<n; i++)
        {
            temp = fabs(g[i])*FMAX(fabs(x[i]), 1.0)/den;
            if(temp > test)
            {
                test = temp;
            }
        }
        *check = (test < TOLMIN ? 1 : 0);
        memory_delete_newt(indx, g, p, xold, fjac, n);
        return;
    }

    // 测试 delta x 上的收敛
    test = 0.0;
    for(i=0; i<n; i++)
    {
        temp = (fabs(x[i] - xold[i]))/FMAX(fabs(x[i]), 1.0);
        if(temp > test)
        {
            test = temp;
        }
    }

    if(test < TOLX)
    {
        memory_delete_newt(indx, g, p, xold, fjac, n);
        return;
    }

    // 结束 "for its"
    nrerror("newt 中超过 MAXITS");
}

// 函数最小化：C 语言数值算法 第 9.7 节
double CNewtonMethod::fmin(double *x, int n)
{
    int i;
    double sum;

    // (CNewtonMethod::*nrfuncv) (n, x, fvec);
    funcv(n, x, fvec);
    for(sum = 0.0, i=0; i<n; i++)
    {
        sum += SQR(fvec[i]);
    }

    return 0.5*sum;
}

// 有限差分雅可比方法：C 语言数值算法 第 9.7 节
// void CNewtonMethod::fdjac(int n, float x[], float fvec[], float *df,
// void (*vecfunc)(int, float [], float []))
void CNewtonMethod::fdjac(int n, double *x, double *fvec, double **df)
{
    int i;
    int j;
    double h;
    double temp;
    double *f = NULL;
    // 内存分配
    f = memory_dvector(n);
    for(j=0; j<n; j++)
    {
        temp = x[j];
        h = EPS*fabs(temp);
        if(h == 0.0)
        {
            h = EPS; // 原始 NR 代码
            // h = (double)EPS; // BF 已更改
        }
        x[j] = temp + h; // 减少有限精度错误的技巧
        h = x[j] - temp;
        funcv(n, x, f);
        x[j] = temp;
        for(i=0; i<n; i++)
        {
            df[i][j] = (f[i] - fvec[i])/h; // 前向差分公式
        }
    }// 结束 for j
    // 释放内存
    if(f != NULL)
    {
        delete[] f;
        f = NULL;
    }
}

// 行搜索方法：C 语言数值算法 第 9.7 节
// void CNewtonMethod::lnsrch(int n, float xold[], float fold, float g[],
// float p[], float x[], float *f, float stpmax, int *check, float (*func)
// (float [], int n))
void CNewtonMethod::lnsrch(int n, double *xold, double fold, double *g,
double *p, double *x, double *f, double stpmax, int *check)
{
    int i;
    double a;
    double alam;
    double alam2;
    double alammin;
    double b;
    double disc;
    double f2;
    double rhs1;
    double rhs2;
    double slope;
    double sum;
    double temp;
    double test;
    double tmplam;
    *check = 0;
    for(sum=0.0, i=0; i<n; i++)
    {
        sum += p[i]*p[i];
    }
    // 如果尝试的步长太大，则进行缩放。
    sum = sqrt(sum);
    if(sum > stpmax)
    {
        for(i=0; i<n; i++)
        {
            p[i] *= stpmax/sum;
        }
    }
    for(slope = 0.0, i=0; i<n; i++)
        slope += g[i]*p[i];
    if(slope >= 0.0)
    {
        nrerror("lnsrch() 中存在舍入误差问题。");
    }
    // 计算 lambda 最小值。
    test = 0.0;
    for(i=0; i<n; i++)
    {
        temp = fabs(p[i])/FMAX(fabs(xold[i]), 1.0);
        if(temp > test)
        {
            test = temp;
        }
    }
    // 始终首先尝试完整的牛顿步长
    // 断言（BP 已更改）
    assert(test != 0.0);
    alam = 1.0;
    // 迭代循环开始
    for(;;)
    {

