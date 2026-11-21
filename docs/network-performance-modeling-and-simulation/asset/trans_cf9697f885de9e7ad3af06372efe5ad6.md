

终止小元传输，释放缓冲区，*并返回到状态 Acquire 以处理另一个传出小元。

## 10.4.2. 消息、小元和缓冲区

SMURPH 消息（第 10.3.5 节）表示一对通信主机之间交换的逻辑信息单元，例如，传输的文件、视频场景或语音数据包。在我们的 ATM 模型中，此类单元具有以下结构：

```
message ATMMessage {
    int VCI, Type, SeqNum;
    FLAGS Attributes;
};
```

VCI 属性标识消息所属的会话。在主机端，ATM 会话由会话建立时其接口 ATM 交换机返回给主机的 VCI 标识。属性 Type 指示消息类型，用于识别各种信令消息，并区分数据消息和信令消息。SeqNum 是消息的序列号；其作用是使接收方能够检测丢失的消息。Attributes 是一组二进制标志，用于描述消息的一些属性。例如，在“数据”消息类中，某些消息可能实际承载数据，而其他一些消息可能表示确认。

消息的某些属性是隐式的，其自动声明不可见。此类属性的示例包括 Length（消息长度，以位为单位）和 Receiver（消息寻址的主机站标识符）。消息的全局属性及其一般特征（例如，长度分布、到达过程、延迟敏感性）在流量模式（第 10.3.5 节）中描述。

单个 ATM 小元由以下数据类型描述：

```
packet Cell {
    int VCI, Type, SeqNum; FLAGS Attributes;
    void setup (ATMMessage *m) {
        VCI = m -> VCI; Type = m -> Type;
        SeqNum = m -> SeqNum++; Attributes = m -> Attributes;
    };
};
```

*在该层级必须区分小元和小元缓冲区的原因，是为了能够正确实现释放传出小元所占存储的操作。

所有属性均继承自 ATMmessage。假设每个小元均源自某条消息。作为从消息（ATMmessage）中获取数据包（Cell）的标准 SMURPH 操作的副产品，数据包的 setup 方法会被调用，其参数指向数据包被提取自的方法。每次获取小元时，消息的序列号都会加一。因此，对于从同一消息派生的每两个连续小元，第二个小元的序列号等于第一个小元的序列号加 1。

到达交换机的小元在重传前会被缓冲。尽管缓冲存储的完整结构取决于缓冲策略，但我们可以考虑一种通用的小元缓冲区类型，其定义如下：

```
class CBuf {
  char CellHolder [sizeof (Cell)];
  void load (Cell *c) { *((Cell*) CellHolder) = *c; };
  Cell *cell () { return (Cell*) CellHolder; };
  virtual void free () { };
};
```

属性 CellHolder 只是一个能够容纳小元的字节数组。前两个方法用于访问此存储：load 方法用指示的小元加载缓冲区，cell 方法返回当前存储在缓冲区中的小元的指针。最后一个方法应调用以释放缓冲区：其内容取决于交换机处的缓冲池组织方式。

类型 CBuf 是通用的，必须扩展才能有用。一个完整的缓冲区类型通常会指定其他属性，例如，将缓冲区放入列表、集合或更复杂的层次结构所需的链接。这些属性将由交换机的 dataCell 方法和缓冲区的 free 方法引用。

## 10.4.3. 交换机示例

在本节中，我们将讨论一种示例交换机架构的片段，该架构采用特定的缓冲策略：与每个输出端口关联的 FIFO 缓冲区池。该策略处理两种小元类型*，分别称为“红色”和“绿色”。如果端口队列中没有空间容纳新小元，交换机会先尝试丢弃一个红色小元。如果没有此类小元，交换机将丢弃一个绿色小元。

下面我们列出示例交换机的小元缓冲区类型声明。该类型是第 10.4.2 节中讨论的类型 CBuf 的扩展。

```
class FifoItem : public CBuf {
    friend class Fifo;
    FifoItem *prev, *next; Fifo *Pool;
    FifoItem (Cell *cl) {
        load (cl); prev = next = NULL; Pool = NULL;
    };
    void free () { Pool->Used--; delete this; };
};
```

该扩展包含三个指针；其中两个（prev 和 next）提供实现 FIFO 队列所需的双向列表链接，第三个（Pool）指向缓冲区链接所在的缓冲池（FIFO 队列）。标准构造函数根据指定的小元构建缓冲区，并将三个指针初始化为 NULL。free 方法释放分配给缓冲区结构的内存，并递减缓冲池的使用计数。

上述声明中提到的类 Fifo 作为 FifoItem 的“友元”，表示与给定输出端口关联的实际存储。其完整结构如下：

```
class Fifo {
    FifoItem *Head, *Tail; int MaxSize, Used;
    void discard (FifoItem *f) {
        if (f->prev != NULL) f->prev->next = f->next;
        if (f->next != NULL) f->next->prev = f->prev;
        if (f == Tail) Tail = f->prev;
        if (f == Head) Head = f->next;
        f->free ();
    };
    Fifo (int s) {
        Head = Tail = NULL; MaxSize = s; Used = 0;
    };
    CBuf *head () {
        CBuf *h;
        if (Head) {
            h = Head;
            if ((Head = Head->next) != NULL) Head->prev = NULL;
            return h;
        } else return NULL;
    };
    void add (Cell *cl) {
        FifoItem *f;
        if (Used == MaxSize) {
            for (f = Tail; f != NULL; f = f->prev)
                if (flagSet (f->cell) (). Attributes, RED) break;
                discard (? ? f : Tail);
        }
        f = new FifoItem (cl); f->Pool = this;
        if (Head) {
            Tail->next = f; f->prev = Tail; Tail = f;
        } else
            Tail = Head = f;
        Used++;
    };
};
```

两个指针属性 Head 和 Tail 分别指向队列中的第一个和最后一个小元缓冲区。MaxSize（由构造函数设置）给出缓冲池的最大容量，Used 指示当前队列中存储了多少个小元。head 方法从队列中移除第一个小元缓冲区，并返回指向该缓冲区的指针。请注意，直到负责传输小元的输出进程完成其任务并为小元缓冲区执行 free 之前，缓冲区都不会被释放（参见第 10.4.1 节）。

希望将小元存入 FIFO 存储的进程应调用 add 并将小元指针作为参数。如果缓冲池已满（Used == MaxSize），该方法将丢弃最后入队的红色小元，或者如果找不到红色小元，则直接丢弃最后一个小元。随后，add 创建一个包含该小元的新 FifoItem，将其追加到 FIFO 列表末尾，并将使用计数加一。

现在我们准备查看交换机类型的声明。

```
station ASwitch : Switch {
    ConnPool *Connections; Fifo **Buffers; TIME Ctimeout;
    int *RouteSize, *Routes, *Allocated, *Bandwidth;
    void setup (int np) {
        Switch::setup (np);
        Connections = new ConnPool; Buffers = new Fifo* [np];
        RouteSize = new int [np]; Routes = new int [np];
        Allocated = new int [np]; Bandwidth = new int [np];
        for (int i = 0; i < np; i++) Allocated [i] = 0;
    }
    void callCell (Cell*, int);
    int admit (Cell*);
    void cancel (Cell*, int);
    void dataCell (Cell *cl, int BIdx) {
Buffers [BIdx] -> add (cl);
Arrivals [BIdx] -> put ();
};
CBuf *acquire (int BIdx) {
return Buffers [BIdx] -> head ();
};
};
};
```

唯一未指定的类型是 ConnPool，用于描述交换机当前正在处理的连接集合。除 Connections 之外，连接建立过程（此处不讨论）还使用四个整数数组、属性 CTimeout 以及三个方法：callCell、admit 和 cancel。

数组 Buffers 表示与各个输出端口关联的 FIFO 缓冲区集合。尽管该数组由 ASwitch 的 setup 方法创建，但用缓冲池填充它（以及 setup 方法未填充的其他数组）的操作将由负责构建网络并为各个交换机分配特定配置参数的模块执行。

类型 ASwitch 重新定义了 Switch 的虚方法，用于描述其缓冲策略（dataCell 和 outCell）以及连接建立算法（callCell）。dataCell 执行的简单操作是将新小元添加到与端口关联的 FIFO 缓冲区中。同样，outCell 从指示输出端口对应的缓冲区中提取第一个传出小元（头部）。

## 参考文献

- 1. S. BUDKOWSKI and P. DEMBINSKI, Computer Networks and ISDN Systems, 3, 3-23, (1987).
- 2. T. BOLOGNESI and E. BRINKSMA, Computer Networks and ISDN Systems, 14, 25-59, (1987).
- 3. L. LOGRIPPO et al., Software Practice and Experience, 18, 557-563, (1988).
- 4. G. HOLZMANN, Design and Validation of Computer Protocols (Prentice-Hall, 1971).
- 5. R. MILLS and S. SKINNER, "CONMET III: The New Enterprise-wide Performance Analysis Tool," in Proceedings of MAS-COTS'93, (San Diego, CA, Jan. 1993), 349-350.

