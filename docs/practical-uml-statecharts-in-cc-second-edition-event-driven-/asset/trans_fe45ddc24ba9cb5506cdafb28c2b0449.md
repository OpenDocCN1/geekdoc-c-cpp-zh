

- (18) Bomb "构造函数"还会初始化秘密拆弹代码，该代码在实例化时分配给炸弹。

- (19) 初始转换初始化me->timeout扩展状态变量，如图3.2(1)所示。

- (20) 初始转换通过事件处理器接口（文件statetbl.h）中定义的TRAN()宏，将状态更改为"setting"状态。

- (21) 转换函数负责测试守卫条件，守卫条件实现为if语句。

- (22) 转换函数负责通过TRAN()宏更改当前活动状态。

- (23) 带参数的事件（例如TICK事件）在此情况下，需要从通用基础结构Event显式转换为特定派生结构TickEvt。

- (24) 选择伪状态被编码为一个if语句，用于测试选择点的所有出口守卫条件。

## 3.4.3 后果

状态表实现技术有以下后果。

- 1. 它直接映射到状态机的高度规则的状态表表示。

- 2. 它要求枚举用作状态表索引的状态和信号。

- 3. 因为状态和信号用作数组索引，所以两者都必须是连续的并从零开始。

- 4. 它为事件分发提供了相对良好且确定的性能（O(const)，不考虑动作执行）。

- 5. 它促进通用事件处理器的代码复用，该处理器通常很小。

- 6. 它需要一个大的状态表，该表通常是稀疏的。但是，由于状态表是常量，它通常可以存储在ROM而非RAM中。

- 7. 它需要对状态表进行复杂的初始化，该初始化必须隐式匹配枚举的状态和信号。考虑到状态机拓扑的变化，手动维护此初始化既乏味又容易出错。例如，添加新状态需要在状态表中添加并初始化整行。

注意

由于状态表的复杂初始化和快速增长，程序员通常认为添加新状态或事件代价高昂。这种看法常常阻止程序员演进状态机。相反，他们倾向于滥用扩展状态变量和守卫条件。

- 8. 它需要大量表示动作的细粒度函数。

- 9. 在C/C++中实现时，它通常大量依赖函数指针（参见第3.7.1节），因为状态表通常包含大量此类函数指针。

- 10. 它不是层次化的。虽然可以扩展状态表以实现状态嵌套、入口/退出动作和转换守卫，但这些扩展要求将整个转换链硬编码到转换动作函数中，这容易出错且不够灵活。

## 3.4.4 技术的变体

在C/C++中，状态表实现似乎有两种主要变体。具体状态机可以从通用状态表事件处理器派生（继承），也可以包含一个状态表处理器（聚合）。此处介绍的技术属于继承类别。然而，聚合方法也似乎相当流行（例如，参见[Douglass 99, 01]）。聚合引入了上下文类的间接层——即，一个包含扩展状态变量的结构，聚合的状态表事件处理器代表该结构执行动作。继承消除了这种间接，因为StateTable类同时扮演上下文类（状态机类）的角色。换句话说，得益于继承，每个派生状态机（如Bomb2）同时也是“一个”StateTable。

二维状态表表示的主要缺点是难以显示基于不同守卫条件的守卫条件和导致不同状态的转换，如添加到表3.1的注释所示。因此，一些作者使用一维状态转换表，如表3.2所示。

## 表3.2: 定时炸弹的一维状态转换表

| 当前状态 | 事件（参数） | [守卫] | 下一状态 | 动作 |
|---|---|---|---|---|
| setting | UP | [me->timeout < 60] | setting | ++me->timeout; BSP_display (me->timeout); |
| setting | DOWN | [me->timeout > 1] | setting | --me->timeout; BSP_display (me->timeout); |
| setting | ARM | | timing | me->code = 0; |
| setting | TICK | | setting | |
| timing | UP | | timing | me->code <<= 1; me->code |= 1; |
| timing | DOWN | | timing | me->code <<= 1; |
| timing | ARM | [me->code == me->defuse] | setting | |
| timing | TICK (fine_time) | [e->fine_time == 0] | choice | --me->timeout; BSP_display (me->timeout); |
| timing | | [me->timeout == 0] | final | BSP_boom(); |
| timing | | [else] | timing | |

[Díaz-Herrera 93]。在此情况下，表可以明确包含事件参数、守卫条件和动作。

在一维状态表的直接实现中，转换是包含以下内容的更复杂对象：

- * 指向守卫函数的指针
- * 下一状态
- * 动作函数指针列表

## 3.5 面向对象状态设计模式

实现状态机的面向对象方法称为状态设计模式[Gamma+ 95]。该模式的意图是使状态机对象在从一个状态转换到另一个状态时，在运行时看起来改变了其类。将状态模式应用于定时炸弹状态机的一个实例显示为UML类图<sup>6</sup>，如图3.6所示。

![](img/7492738fd56bd2632c3f3134e0cf0873_158_0.png)

## 图3.6: 应用于定时炸弹状态机的面向对象状态设计模式 [Gamma+ 95]。

该模式的关键思想是引入一个抽象类BombState来表示定时炸弹的状态。BombState声明了所有状态共有的接口，其中每个操作对应一个事件。BombState的子类（如SettingState和TimingState）通过重写从BombState继承的操作来实现特定于状态的行为。例如，SettingState通过定义SettingState::onUP()操作以其自身特定的方式处理UP事件。添加新事件需要向抽象BombState类添加新操作，添加新状态需要添加BombState的新子类。

上下文类Bomb3将状态维护为指向BombState子类的指针（参见状态数据成员）。Bomb3还包含定时炸弹使用的所有扩展状态变量，例如timeout、code和defuse。类Bomb3提供与BombState相同的接口，即每个处理的事件对应一个操作。Bomb3中的事件处理器操作通过状态指针将所有特定于状态的请求委托给当前状态对象。在此技术中，状态更改对应于更改当前状态对象，这在上下文类操作tran()中完成。

6 附录B包含UML表示法的快速摘要，其中包括类图。

### 3.5.1 示例实现

清单3.5展示了使用面向对象状态模式实现的定时炸弹状态的C++代码。未提供C实现，因为该模式非常依赖多态性，在C中实现多态性并不十分简单。

```
Listing 3.5 Time-bomb state machine implemented using the State design pattern (file bomb3.cpp)
(1) class Bomb; // context class, forward declaration
(2) class BombState {
(3) public:
    virtual void onUP (Bomb3 *) const;
    virtual void onDOWN(Bomb3 *) const;
    virtual void onARM (Bomb3 *) const;
(4) virtual void onTICK(Bomb3 *, uint8_t const);
(5) };
(6) class SettingState : public BombState {
(7) public:
    virtual void onUP (Bomb3 *context) const;
    virtual void onDOWN(Bomb3 *context) const;
    virtual void onARM (Bomb3 *) const;
(8) };
(9) class TimingState : public BombState {
(10) public:
    virtual void onUP (Bomb3 *context) const;
    virtual void onDOWN(Bomb3 *context) const;
    virtual void onARM (Bomb3 *) const;
    virtual void onTICK(Bomb3 *context, uint8_t fine_time) const;
};
(11) class Bomb3 {
(12) public:
    Bomb3(uint8_t defuse) : m_defuse(defuse) {}
(13) void init(); // the init() FSM interface
(14) void onUP () { m_state->onUP (this); }
    void onDOWN() { m_state->onDOWN(this); }
    void onARM () { m_state->onARM (this); }
```

