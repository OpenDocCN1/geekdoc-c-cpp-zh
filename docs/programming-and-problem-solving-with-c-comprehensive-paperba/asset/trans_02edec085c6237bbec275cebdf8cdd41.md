

```cpp
void EvaluateCholesterol(ofstream& healthProfile, string name)
// This function inputs HDL (good cholesterol) and LDL (bad
// cholesterol) and prints out a health message based on their
// values on file healthProfile.
{
   int HDL;
   int LDL;

   // Prompts for and enter HDL and LDL
   cout << "Enter HDL for " << name << ": ";
   cin >> HDL;
   cout << "Enter LDL for " << name << ": ";
   cin >> LDL;
   float ratio = static_cast<float>(HDL) /
      static_cast<float>(LDL); // Calculate HDL to LDL ratio

   healthProfile << "Cholesterol Profile " << endl
      << " HDL: " << HDL << " LDL: " << LDL << endl
      << " Ratio: " << fixed << setprecision(4)
      << ratio << endl;

   // Print message based on HDL value
   if (HDL < 40)
      healthProfile << " HDL is too low" << endl;
   else if (HDL < 60)
      healthProfile << " HDL is okay" << endl;
   else
      healthProfile << " HDL is excellent" << endl;

   // Print message based on LDL value
   if (LDL < 100)
      healthProfile << " LDL is optimal" << endl;
   else if (LDL < 130)
      healthProfile << " LDL is near optimal" << endl;
   else if (LDL < 160)
      healthProfile << " LDL is borderline high" << endl;
   else if (LDL < 190)
      healthProfile << " LDL is high" << endl;
   else
      healthProfile << " LDL is very high" << endl;

   if (ratio > 0.3)
      healthProfile << " Ratio of HDL to LDL is good"
         << endl;
   else
      healthProfile << " Ratio of HDL to LDL is not good"
         << endl;
}
/********************************************************************
void EvaluateBMI(ofstream& healthProfile, string name )
// This function inputs weight in pounds and height in inches and
// calculates the body mass index. Input in English weights.
```

## 问题解决案例研究

```
{
    const int BMI_CONSTANT = 703; // Constant in English formula
    int pounds;
    int inches;

    // Enter the patient's weight and height
    cout << "Enter the weight in pounds for " << name << ": ";
    cin >> pounds;
    cout << "Enter the height in inches for " << name << ": ";
    cin >> inches;

    int bodyMassIndex = pounds * BMI_CONSTANT / (inches * inches);

    healthProfile << "Body Mass Index Profile" << endl
        << " Weight: " << pounds << " Height: "
        << inches << endl;
    healthProfile << " Body mass index is " << bodyMassIndex
        << endl;
    healthProfile << " Interpretation of BMI " << endl;

    // Print interpretation of BMI
    if (bodyMassIndex < 20)
        healthProfile << " Underweight"
            << endl;
    else if (bodyMassIndex <= 25)
        healthProfile << " Normal" << endl;
    else if (bodyMassIndex <= 30)
        healthProfile << " Overweight"
            << endl;
    else
        healthProfile << " Obese"
            << endl;
}
//**********************************************************************
void EvaluateBloodPressure(ofstream& healthProfile, string name)
    // This function gets blood pressure readings (systolic/diastolic)
    // and prints out a health message based on their values
    // on file healthProfile.
{
    // Declare the blood pressure readings
    int systolic;
    int diastolic;

    // Enter the patient's blood pressure readings
    cout << " Enter the systolic blood pressure reading for "
        << name << ": ";
    cin >> systolic;
    cout << " Enter the diastolic blood pressure reading for "
        << name << ": ";
    cin >> diastolic;

// Print interpretation of systolic reading
healthProfile << "Blood Pressure Profile " << endl
    << "Systolic: " << systolic << endl
    << "Diastolic: " << diastolic << endl;

if (systolic < 120)
    healthProfile << "Systolic reading is optimal" << endl;
else if (systolic < 130)
    healthProfile << "Systolic reading is normal" << endl;
else if (systolic < 140)
    healthProfile << "Systolic reading is high normal" << endl;
else if (systolic < 160)
    healthProfile <<
    "Systolic indicates hypertension Stage 1" << endl;
else if (systolic < 180)
    healthProfile <<
    "Systolic indicates hypertension Stage 2" << endl;
else
    healthProfile <<
    "Systolic indicates hypertension Stage 3" << endl;

// Print interpretation of diastolic reading
if (diastolic < 80)
    healthProfile << "Diastolic reading is optimal" << endl;
else if (diastolic < 85)
    healthProfile << "Diastolic reading is normal" << endl;
else if (diastolic < 90)
    healthProfile << "Diastolic reading is high normal" << endl;
else if (diastolic < 100)
    healthProfile <<
    "Diastolic indicates hypertension Stage 1" << endl;
else if (diastolic < 110)
    healthProfile <<
    "Diastolic indicates hypertension Stage 2" << endl;
else
    healthProfile <<
    "Diastolic indicates hypertension Stage 3" << endl;
}
```

## 问题解决案例研究

以下是示例输入和输出。

### 控制台

```
Enter the patient's first name: Stephen
Enter the patient's last name: Stark
Enter the patient's middle initial: S
Enter HDL for Stephen S. Stark: 60
Enter LDL for Stephen S. Stark: 120
Enter the weight in pounds for Stephen S. Stark: 180
Enter the height in inches for Stephen S. Stark: 72
Enter the systolic blood pressure reading for Stephen S. Stark: 130
Enter the diastolic blood pressure reading for Stephen S. Stark: 80
```

### 文件档案

```
Patient's name Steven S. Stark
Cholesterol Profile
HDL: 60 LDL: 120
Ratio: 0.5000
HDL is excellent
LDL is near optimal
Ratio of HDL to LDL is good
Body Mass Index Profile
Weight: 180 Height: 72
Body mass index is 24
Interpretation of BMI
Normal
Blood Pressure Profile
Systolic: 130 Diastolic: 80
Systolic reading is high normal
Diastolic reading is normal
```

测试：该程序共有九个输入：Name 中的两个字符串和一个字符，EvaluateCholesterol 中的两个整数值，EvaluateBMI 中的两个浮点数值，以及 EvaluateBloodPressure 中的两个整数值。Name 的输入仅被打印，因此进行一个简单的测试以验证其是否读取并连接其输入即可。其他每个函数都需要单独检查，选择出现在各函数 if 语句断点处的值。我们将在测试与调试部分演示此测试过程。

## 软件工程提示 函数实现的概念隐藏与物理隐藏

![](img/072322c3be4443731901ac3fb2a79d1a_472_0.png)

尽管程序 **Profile** 相当复杂，但 **main** 函数看起来很简单；它甚至不包含控制结构。所有控制结构都包含在各个函数中。这是通过将每个主要控制结构简化为由函数调用执行的抽象动作来隐藏程序复杂性的示例。例如，在 **Profile** 程序中，评估患者的 BMI 是一个抽象动作，表现为对 **EvaluateBMI** 的调用。该动作的逻辑属性与其实现分离。设计的这一方面称为 **控制抽象**。

控制抽象可以作为决定哪些模块应编码为函数、哪些应直接编码的准则。如果一个模块包含控制结构，那么它是实现为函数的良好候选。然而，即使一个模块不包含控制结构，你仍需考虑其他因素。该模块是否冗长，或是否从多个位置调用？如果是，你应该使用函数。

与控制抽象有些相关的是 **功能内聚** 的概念，它指出一个模块应恰好执行一个抽象动作。如果你能用一个句子且不使用连词（**和**）来陈述模块执行的动作，那么它就是高度内聚的。具有多个主要目的的模块缺乏内聚性。除了 **main**，程序 **Profile** 中的所有函数都具有良好的内聚性。

仅部分实现一个目的的模块也缺乏内聚性。此类模块应与与其直接相关的其他模块合并。例如，设置一个单独的函数来打印日期的第一个数字是没有意义的，因为打印日期是一个抽象动作。

模块设计的第三个相关方面是其通信复杂度，它反映了通过模块接口传递的数据量——例如，参数的数量。模块的 **通信复杂度** 通常是其内聚性的指标。通常，如果一个模块需要大量参数，要么它试图完成太多事情，要么它只是部分实现了一个目的。在这种情况下，你应该退后一步，看看是否有另一种划分问题的方法，使得模块之间传递的数据量最小化。程序 **Profile** 中的模块具有低通信复杂度。

控制抽象。将动作的逻辑属性与其实现分离。
功能内聚。模块应恰好执行一个抽象动作的原则。
通信复杂度。通过模块接口传递的数据量的度量。

## 测试与调试

模块化设计的一个优势是，在所有模块的代码编写完成之前很久，你就可以测试程序。如果我们分别测试每个模块，那么就可以将模块组装成一个完整的程序，并对程序的正确性有更大的信心。在本节中，我们介绍了一种单独测试模块的技术。

