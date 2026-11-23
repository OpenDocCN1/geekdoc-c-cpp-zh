

name. 也就是说，**多态**是指通过一种称为_晚期绑定_的特殊机制，将多个含义关联到一个函数名的能力。**多态**是称为_面向对象编程_的编程哲学的关键组成部分之一。_晚期绑定_，因此也是**多态**，是本节的主题。

## 晚期绑定

_虚函数_是指在某种意义上可以在定义之前使用的函数。例如，一个图形程序可能有几种图形，如矩形、圆形、椭圆等等。每个图形可能是不同类的对象。例如，Rectangle类可能有高度、宽度和中心点的成员变量，而Circle类可能有中心点和半径的成员变量。在一个设计良好的编程项目中，它们可能都是名为Figure的单一父类的后代。现在，假设你想要一个在屏幕上绘制图形的函数。要绘制圆形，你需要与绘制矩形不同的指令。因此，每个类都需要有一个不同的函数来绘制其图形。然而，因为这些函数属于类，它们都可以称为draw。如果r是Rectangle对象，c是Circle对象，那么r.draw()和c.draw()可以是用不同代码实现的函数。这一切都并非新鲜事，但现在我们转向新内容：在父类Figure中定义的_虚函数_。

现在，父类Figure可能有适用于所有图形的函数。例如，它可能有一个名为center的函数，通过擦除图形然后在屏幕中心重新绘制它来将图形移动到屏幕中心。Figure::center可能使用函数draw在屏幕中心重新绘制图形。当你考虑将继承的函数center与Rectangle和Circle类的图形一起使用时，你开始看到这里存在复杂性。

为了更清楚、更生动地说明这一点，假设类Figure已经编写并使用，稍后我们添加一个全新类型的图形的类，例如类Triangle。现在，Triangle可以是类Figure的派生类，因此函数center将从类Figure继承；因此，函数center应该适用于（并正确执行）所有Triangle。但这里有一个复杂之处。函数center使用draw，而函数draw对每种图形类型都不同。继承的函数center（如果不做特殊处理）将使用类Figure中给出的函数draw的定义，而该函数draw对Triangle不正确。我们希望继承的函数center使用函数Triangle::draw，而不是函数Figure::draw。但是，当在类Figure中定义并编译函数center时，类Triangle（因此函数Triangle::draw）甚至还没有编写！函数center如何可能对Triangle正确地工作呢？编译器在编译center时对Triangle::draw一无所知。答案是，只要draw是虚函数，它就可以适用。当你将函数声明为虚函数时，你是在告诉编译器：“我不知道这个函数是如何实现的。等到它在程序中被使用时，再从对象实例中获取实现。”在运行时确定过程实现的技术称为晚期绑定或动态绑定。虚函数是C++提供晚期绑定的方式。介绍到此为止。我们需要一个例子来使其生动起来（并教你如何在程序中使用虚函数）。为了解释C++中虚函数的细节，我们将使用一个非绘图应用领域中的简化示例。

## C++中的虚函数

假设你正在为汽车零件商店设计一个记录保存程序。你希望程序具有通用性，但不确定能否考虑到所有可能的情况。例如，你想跟踪销售，但无法预见所有类型的销售。最初，只有面向到店购买特定零件的零售客户的常规销售。然而，稍后你可能希望添加打折销售，或带运费的邮购销售。所有这些销售都针对具有基本价格的商品，并最终产生账单。对于简单销售，账单就是基本价格，但如果你稍后添加折扣，那么某些账单也将取决于折扣的大小。你的程序需要计算每日总销售额，直观上这应该只是所有单个销售账单的总和。你可能还想计算当天最大和最小的销售额或当天的平均销售额。所有这些都可以从单个账单中计算出来，但计算账单的函数将在稍后添加，直到我们决定你将处理哪些类型的销售。为了适应这一点，我们将计算账单的函数设为虚函数。（为了在本示例中保持简单，我们假设每笔销售只针对一件商品，尽管使用派生类和虚函数可以处理多件商品的销售，但这里不会这样做。）

显示15.9和15.10包含类Sale的接口和实现。所有类型的销售都将是类Sale的派生类。类Sale对应于没有附加折扣或费用的单件商品的简单销售。注意函数bill的函数声明中的保留字virtual（显示15.9）。注意（显示15.10）成员函数savings和重载的运算符<都使用函数bill。由于bill被声明为虚函数，我们可以稍后定义类Sale的派生类并定义它们的函数bill版本，而我们与类Sale一起给出的成员函数savings和重载运算符<的定义，将使用与派生类对象对应的函数bill版本。

## 显示15.9 基类Sale的接口

```
//This is the header file sale.h.
//This is the interface for the class Sale.
//Sale is a class for simple sales.
#ifndef SALE_H
#define SALE_H

#include <iostream>
using namespace std;

namespace salesavitch
{

    class Sale
    {
    public:
        Sale();
        Sale(double the_price);
        virtual double bill() const;
        double savings(const Sale& other) const;
        //Returns the savings if you buy other instead of the calling object.
    protected:
        double price;
    };

    bool operator <(const Sale& first, const Sale& second);
    //Compares two sales to see which is larger.
}//salesavitch

#endif // SALE_H
```

## 显示15.10 基类Sale的实现（第1部分，共2部分）

```
//This is the implementation file: sale.cpp
//This is the implementation for the class Sale.
//The interface for the class Sale is in
//the header file sale.h.
#include "sale.h"

namespace salesavitch
{
    Sale::Sale() : price(0)
    {
    }

    Sale::Sale(double the_price) : price(the_price)
    {
    }
```

## 显示15.10 基类Sale的实现（第2部分，共2部分）

```
15     double Sale::bill() const
16     {
17         return price;
18     }
19
20     double Sale::savings(const Sale& other) const
21     {
22         return ( bill() - other.bill() );
23     }
24
25     bool operator <(const Sale& first, const Sale& second)
26     {
27         return (first.bill() < second.bill());
28     }
29     }//salesavitch
```

例如，显示15.11展示了派生类DiscountSale。请注意，类DiscountSale需要为其函数bill的版本提供不同的定义。尽管如此，当成员函数savings和重载运算符<与类DiscountSale的对象一起使用时，它们将使用给定的函数bill定义版本

## 显示15.11 派生类DiscountSale（第1部分，共2部分）

```
1     //This is the interface for the class DiscountSale.
2     #ifndef DISCOUNTSALE_H
3     #define DISCOUNTSALE_H
4     #include "sale.h"
5
6     namespace salesavitch
7     {
8         class DiscountSale : public Sale
9         {
10        public:
11            DiscountSale();
12            DiscountSale(double the_price, double the_discount);
13            //Discount is expressed as a percent of the price.
14            virtual double bill() const;
15        protected:
16            double discount;
17        };
18    }//salesavitch
19    #endif //DISCOUNTSALE_H
```

