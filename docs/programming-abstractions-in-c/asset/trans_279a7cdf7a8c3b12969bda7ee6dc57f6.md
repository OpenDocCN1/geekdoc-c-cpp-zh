

## 图 17-5 Expression 类的接口

```
/* File: exp.h
 *
 * This interface defines a class hierarchy for expressions,
 * which allows the client to represent and manipulate simple
 * binary expression trees.
 *
 */

#ifndef exp_h
#define exp_h

#include "evalstate.h"

/*
 * Type: ExpressionType
 * --------------------
 * This enumerated type is used to differentiate the three different
 * expression types: CONSTANT, IDENTIFIER, and COMPOUND.
 */

enum ExpressionType { CONSTANT, IDENTIFIER, COMPOUND };

/*
 * Class: Expression
 * -----------------
 * This class is used to represent a node in an expression tree.
 * Expression is an example of an abstract class, which defines
 * the structure and behavior of a set of classes but has no
 * objects of its own. Any object must be one of the three
 * concrete subclasses of Expression:
 *
 * 1. ConstantExp -- an integer constant
 * 2. IdentifierExp -- a string representing an identifier
 * 3. CompoundExp -- two expressions combined by an operator
 *
 * The Expression class defines the interface common to all
 * Expression objects; each subclass provides its own specific
 * implementation of the common interface.
 *
 * Note on syntax: Each of the virtual methods in the Expression
 * class is marked with the designation = 0 on the prototype line.
 * This notation is used in C++ to indicate that this method is
 * purely virtual and will always be supplied by the subclass.
 *
 */

class Expression {
public:
/* Constructor: Expression
 * The base class constructor is empty. Each subclass must provide
 * its own constructor.
 */
Expression();

/* Destructor: ~Expression
 * Usage: delete exp;
 *
 * The destructor deallocates the storage for this expression.
 * It must be declared virtual to ensure that the correct subclass
 * destructor is called when deleting an expression.
 */
virtual ~Expression();

/* Method: eval
 * Usage: int value = exp->eval(state);
 *
 * Evaluates this expression and returns its value in the context of
 * the specified EvalState object.
 */
virtual int eval(EvalState & state) = 0;

/* Method: toString
 * Usage: string str = exp->toString();
 *
 * Returns a string representation of this expression.
 */
virtual std::string toString() = 0;

/* Method: type
 * Usage: ExpressionType type = exp->getType();
 *
 * Returns the type of the expression, which must be one of the constants
 * CONSTANT, IDENTIFIER, or COMPOUND.
 */
virtual ExpressionType getType() = 0;
};

/*
 * Class: ConstantExp
 *
 * This subclass represents a constant integer expression.
 */
class ConstantExp: public Expression {
public:
/*
 * Constructor: ConstantExp
 * Usage: Expression *exp = new ConstantExp(value);
 * --------------------------------------------------
 * The constructor initializes a new integer constant expression
 * to the given value.
 */
ConstantExp(int value);

/*
 * Prototypes for the virtual methods
 *
 * These methods have the same prototypes as those in the Expression
 * base class and don't require additional documentation.
 */
virtual int eval(EvalState & state);
virtual std::string toString();
virtual ExpressionType getType();

/*
 * Method: getValue
 * Usage: int value = ((ConstantExp *) exp)->getValue();
 * --------------------------------------------------
 * Returns the value field without calling eval and can be applied
 * only to an object known to be a ConstantExp.
 */
int getValue();

private:
int value;
};

/*
 * Class: IdentifierExp
 *
 * This subclass represents an expression corresponding to a variable.
 */
class IdentifierExp : public Expression {
public:
/*
 * Constructor: IdentifierExp
 * Usage: Expression *exp = new IdentifierExp(name);
 * ----------------------------------------------------------
 * The constructor initializes a new identifier expression
 * for the variable named by name.
 */
IdentifierExp(std::string name);

/*
 * Prototypes for the virtual methods
 *
 * These methods have the same prototypes as those in the Expression
 * base class and don't require additional documentation.
 */
virtual int eval(EvalState & state);
virtual std::string toString();
virtual ExpressionType getType();

/*
 * Method: getName
 * Usage: string name = ((IdentifierExp *) exp)->getName();
 * ----------------------------------------------------------
 * Returns the name field of the identifier node and can be applied only
 * to an object known to be an IdentifierExp.
 */
std::string getName();

private:
std::string name;
};

/*
 * Class: CompoundExp
 * This subclass represents a compound expression consisting of
 * two subexpressions joined by an operator.
 */
class CompoundExp: public Expression {
public:
/*
 * Constructor: CompoundExp
 * Usage: Expression *exp = new CompoundExp(op, lhs, rhs);
 * ------------------------------------------------------
 * The constructor initializes a new compound expression
 * which is composed of the operator (op) and the left and
 * right subexpression (lhs and rhs).
 */
CompoundExp(std::string op, Expression *lhs, Expression *rhs);

/*
 * Prototypes for the virtual methods
 * These methods have the same prototypes as those in the Expression
 * base class and don't require additional documentation.
 */
virtual ~CompoundExp();
virtual int eval(EvalState & state);
virtual std::string toString();
virtual ExpressionType getType();

/*
 * Methods: getOp, getLHS, getRHS
 * Usage: string op = ((CompoundExp *) exp)->getOp();
 * -------------------------------------------------
 * Expression *lhs = ((CompoundExp *) exp)->getLHS();
 * Expression *rhs = ((CompoundExp *) exp)->getRHS();
 *
 * These methods return the components of a compound node and can
 * be applied only to an object known to be a CompoundExp.
 */
std::string getOp();
Expression *getLHS();
Expression *getRHS();

private:
std::string op;
Expression *lhs, *rhs;
};
#endif
```

就目前而言，**Expression** 类导出构造函数、字符串转换和求值函数。然而，还有其他针对表达式的操作，你起初可能会认为它们属于这个接口。例如，解释器的主程序会调用函数 **parseExp**，从某种意义上说，它属于表达式类型的行为。这一观察引发了这样一个问题：**exp.h** 接口是否也应该导出该函数。

虽然 **parseExp** 必须在代码的某处定义，但通过 **exp.h** 接口导出它可能不是最佳设计策略。在完整的解释器中，解析器需要大量代码——足以证明将此阶段作为一个独立的完整模块是合理的。在本章介绍的精简版解释器中，代码要小得多。即便如此，将解释器的各个阶段划分为独立模块仍然有道理，原因如下：

- 1. 得出的模块化分解更接近你在实际中倾向于遇到的结构。完整的解释器被划分为独立模块；即使在我们受限的示例中遵循这一惯例，也能澄清各个部分如何组合在一起。

- 2. 随着功能的增加，程序将更易于维护。在大型系统实现早期就确定正确的模块结构，能让该系统随时间平滑演进得更容易。如果你从单一模块开始，后来发现程序过于庞大，通常比在程序演进早期分离模块需要更多工作。

- 3. 为解析器使用独立模块，可以更容易地替换新实现。采用模块化设计的主要优势之一在于，这样更容易将一个接口的一种实现替换为另一种。例如，本章后面关于“Parsing”的部分定义了 **parseExp** 函数的两种不同实现。如果 **parseExp** 由 **exp.h** 接口导出，那么替换新实现会比从独立模块导出 **parseExp** 更加困难。

出于这些原因，**exp.h** 接口仅导出表示表达式所需的类型，以及构造函数和导出函数。**parseExp** 函数由名为 **parser.h** 的独立接口导出。

## 实现 Expression 子类

抽象的 **Expression** 超类不声明任何数据成员。这种设计是合理的，因为没有数据值是所有节点类型共有的。每个特定子类都有其独特的存储需求——一个整数节点需要存储一个整数

