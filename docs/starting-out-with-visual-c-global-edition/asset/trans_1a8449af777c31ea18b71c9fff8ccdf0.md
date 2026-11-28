

```
// Get the phone's brand.
phone.Brand = brandTextBox.Text;

// Get the phone's model.
phone.Model = modelTextBox.Text;

// Get the phone's price.
if (decimal.TryParse(priceTextBox.Text, out price))
    phone.Price = price;
    else
    {
        // Display an error message.
        MessageBox.Show("Invalid price");
    }
}

private void addPhoneButton_Click(object sender, EventArgs e)
{
    // Create a CellPhone object.
    CellPhone myPhone = new CellPhone();

    // Get the phone data.
    GetPhoneData(myPhone);

    // Add the CellPhone object to the List.
    phoneList.Add(myPhone);

    // Add an entry to the list box.
    phoneListBox.Items.Add(myPhone.Brand + " " +
        myPhone.Model);

    // Clear the TextBox controls.
    brandTextBox.Clear();
    modelTextBox.Clear();
    priceTextBox.Clear();

    // Reset the focus.
    brandTextBox.Focus();
}

private void phoneListBox_SelectedIndexChanged(object sender, EventArgs e)
{
    // Get the index of the selected item.
    int index = phoneListBox.SelectedIndex;

    // Display the selected item's price.
    MessageBox.Show(phoneList[index].Price.ToString("c"));
}

private void exitButton_Click(object sender, EventArgs e)
{
    // Close the form.
    this.Close();
}
}
```

## Checkpoint

- 9.16 当你创建一个类类型的数组时，数组的每个元素将以什么值初始化？
- 9.17 你如何用对类的对象的引用来初始化一个类类型的数组？
- 9.18 你如何指定`List`可以持有的类类型？

## 9.5 在问题中查找类及其职责

开发面向对象程序时，你的首要任务之一是识别需要创建的类。通常，你的目标是识别问题中存在的不同类型的现实世界对象，然后在应用程序中为这些类型的对象创建类。

多年来，软件专业人士开发了许多在给定问题中查找类的技术。一种简单而流行的技术涉及以下步骤：

- 1. 获取问题域的书面描述。
- 2. 识别描述中的所有名词（包括代词和名词短语）。
- 3. 精炼列表，仅包含与问题相关的类。

让我们更仔细地看看每个步骤。

## 编写问题域描述

问题域是与问题相关的现实世界对象、各方和主要事件的集合。如果你充分了解试图解决的问题的性质，你可以自己创建问题域描述。如果你不彻底了解问题的性质，你应该让专家为你编写描述。

例如，假设我们正在编程一个应用程序，Joe's Automotive Shop的经理将使用它为客户打印服务报价单。以下是专家（也许是Joe本人）可能编写的描述：

> Joe's Automotive Shop 服务外国汽车，并专门服务于Mercedes、Porsche和BMW制造的汽车。当客户将汽车带到店里时，经理会获取客户的姓名、地址和电话号码。然后，经理确定汽车的品牌、型号和年份，并向客户提供服务报价单。服务报价单显示估计的零件费用、估计的人工费用、销售税和总估计费用。

问题域描述应包括以下任何内容：

- 诸如车辆、机器或产品之类的实物对象
- 个人扮演的任何角色，例如经理、员工、客户、教师、学生等等
- 业务事件的结果，例如客户订单，或者在此情况下，服务报价单
- 记录保存项目，例如客户历史记录和工资记录

## 识别所有名词

下一步是识别所有名词和名词短语。（如果描述包含代词，也要包括它们。）让我们再看一遍之前的问题域描述。这次名词和名词短语以粗体显示。

Joe's Automotive Shop 服务外国汽车，并专门服务于Mercedes、Porsche和BMW制造的汽车。当客户将汽车带到店里时，经理会获取客户的姓名、地址和电话号码。然后，经理确定汽车的品牌、型号和年份，并向客户提供服务报价单。服务报价单显示估计的零件费用、估计的人工费用、销售税和总估计费用。

请注意，有些名词重复出现。以下列表显示所有名词，且不重复任何名词：

- 地址
- BMW
- 汽车
- 汽车
- 客户
- 估计人工费用
- 估计零件费用
- 外国汽车
- Joe's Automotive Shop
- 制造商
- 经理
- Mercedes
- 型号
- 姓名
- Porsche
- 销售税
- 服务报价单
- 店铺
- 电话号码
- 总估计费用
- 年份

## 精炼名词列表

问题描述中出现的名词仅仅是成为类的候选项。未必有必要为它们全部创建类。下一步是精炼列表，仅包含解决当前特定问题所需的类。我们来看看名词可能从潜在类列表中被排除的常见原因。

### 1. 有些名词实际上意思相同。

在此示例中，以下名词集指代同一事物：

- car、cars 和 foreign cars
  这些都指汽车的一般概念。
- Joe's Automotive Shop 和 shop
  这两者都指公司“Joe’s Automotive Shop”。

我们可以为每个集合确定一个类。在此示例中，我们任意从列表中删除cars和foreign cars，并使用car一词。同样，我们从列表中删除Joe's Automotive Shop，并使用shop一词。更新后的潜在类列表如下：

- 地址
- BMW
- 汽车
- 汽车
- 客户
- 估计人工费用
- 估计零件费用
- 外国汽车
- Joe's Automotive Shop
- 制造商
- 经理
- Mercedes
- 型号
- 姓名
- Porsche
- 销售税
- 服务报价单
- 店铺
- 电话号码
- 总估计费用
- 年份

> 因为在此问题中，car、cars 和 foreign cars 意思相同，我们已删除cars 和 foreign cars。同样，因为 Joe's Automotive Shop 和 shop 意思相同，我们已删除 Joe's Automotive Shop。

### 2. 有些名词可能代表解决问题时无需关注的项目。

快速回顾问题描述，提醒我们应用程序应该做什么：打印服务报价单。在此示例中，我们可以从列表中删除两个不必要的类：

- 我们可以将shop从列表中删除，因为我们的应用程序只需关注单个服务报价单。它不需要处理或确定任何公司范围的信息。如果问题描述要求我们保存所有服务报价单的总计，那么为店铺创建一个类就有意义了。
- 我们不需要为经理创建类，因为问题陈述没有指示我们处理任何关于经理的信息。如果有多个店铺经理，并且问题描述要求我们记录哪位经理生成了每个服务报价单，那么为经理创建一个类就有意义了。

此时更新后的潜在类列表如下：

- 地址
- BMW
- 汽车
- 汽车
- 客户
- 估计人工费用
- 估计零件费用
- 外国汽车
- Joe's Automotive Shop
- 制造商
- 经理
- Mercedes
- 型号
- 姓名
- Porsche
- 销售税
- 服务报价单
- 店铺
- 电话号码
- 总估计费用
- 年份

> 我们的问题描述没有指示我们处理任何关于店铺或任何关于经理的信息，因此我们已将它们从列表中删除。

### 3. 有些名词可能代表对象，而不是类。

我们可以将Mercedes、Porsche和BMW作为类排除，因为在此示例中，它们都代表特定的汽车，可以被视为汽车类的实例。此时，更新后的潜在类列表如下：

- 地址
- BMW
- 汽车
- 汽车
- 客户
- 估计人工费用
- 估计零件费用
- 外国汽车
- Joe's Automotive Shop
- 制造商
- 经理
- Mercedes
- 型号
- 姓名
- Porsche
- 销售税
- 服务报价单
- 店铺
- 电话号码
- 总估计费用
- 年份

> 我们已排除Mercedes、Porsche和BMW，因为它们都是汽车类的实例。这意味着这些名词标识对象，而不是类。

### 4. 有些名词可能代表可以分配给变量的简单值，不需要类。

