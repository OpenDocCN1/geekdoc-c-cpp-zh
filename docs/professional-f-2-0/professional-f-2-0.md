# F# 2.0 高级指南











# PART 0

## Beginnings

## CHAPTER 1: Primer

### Primer

### WHAT'S IN THIS CHAPTER?

- 理解策略
- 回顾 Lambda 演算
- 类型推断
- 理解可变性
- 创建自己的绑定

面向对象编程与我们相伴已近二十年，甚至更久；通过 C# 和 Visual Basic 语言以及它们运行的平台（CLR）来表达这些概念的做法则更近一些，仅始于 2002 年。围绕面向对象范式的社区和生态系统庞大，关于面向对象思维方式的各种陷阱和难点已有大量讨论和经验，分歧出现时，也有理性且激烈的辩论。从 40 多年前诞生之初，到对昨日才发明的语言的探索，面向对象的语言方法得到了业内一些最聪明的语言和工具设计师的关注，并对围绕语言的辅助特性（如垃圾回收、强类型与弱类型、编译与解释及其各种混合体、全保真元数据、参数化类型等）采取了高度排列组合的方法；似乎没有任何一块石头被留下未翻转。

面向对象语言的主要目标之一是建立用户定义类型（UDT），这些类型不仅能捕捉用户领域周围的抽象，还能在同一领域内的各种不同场景中无需修改地重用这些类型。有时这个领域是业务导向的——21 世纪初，这类类型被称为业务对象，后来又称为领域类型。有时领域是基础设施性的，例如表现或通信，这些类型通常被收集在一个称为框架或类库的大型包中。尽管 C++ 类库在 C++ 兴盛时期起步相对缓慢，但快速、廉价的网络访问与愿意分享努力的志愿者相结合，导致这些基础设施包的数量激增，远超行业此前见过的任何规模。

不幸的是，尽管 C++、Java 和 .NET 取得了巨大成功，但面向对象的原始前提——开发者可以“现成”获取对象并无需修改地重用它们——除了基础设施领域外，尚未在其他任何领域实现。即使在该领域，关于只能通过更改构成这些基础设施类型的底层源代码才能改变的微妙设计点，争论和重复造轮子的现象依然激烈。

更重要的是，随着 20 世纪的结束和 21 世纪的临近，开发者开始发现“边缘”，即面向对象范式中没有简单答案的局限性。这些边缘促使面向对象社区稍微修改其方法，将对象放入容器中，并依赖容器提供一组面向对象方法难以轻易捕获的服务。这些组件容器（以 Enterprise Java Beans 标准及其后来更轻量级的继任者 Spring，以及 COM+/EnterpriseServices 为例）获得了一些认可，但从未被使用它们的开发者完全喜爱。

随着时间的推移，这些容器被修改为采用更粗粒度的方法，寻求一定程度的简化以实现更好的互操作性，这些新的领域包获得了一个新名称：服务。尽管面向服务架构（SOA）听起来是一种全新的编程风格，但试图将传统面向对象概念引入服务导向领域的开发者发现，即使是最简单的设计也让他们苦苦挣扎。

尽管有围绕面向对象设计（最初称为设计模式，后来简称为模式）的深入讨论提供指导，但开发者越是试图根据周围企业的现实来建模其软件，就越难以实现承诺的可重用性。与此同时，一种有争议的认识随之而来：面向对象语言不仅未能产生开发者或用户可以直接“现成”重用的那套“积木玩具”，而且有些领域完全违背了面向对象语言的某些建模特性——有些领域在对象中建模只是复杂且别扭。

然后，悄然间，一个新问题出现了：底层硬件不再稳步提升性能，而是开始响应不同的鼓点，即多核。突然间，程序员过去面对的是单线程或轻度多线程环境中的问题，而现在硬件要求额外的性能只能来自代码的更高度并行化。20 世纪的面向对象开发者可以假设单个逻辑执行线程会针对其对象运行，而 21 世纪的开发者必须假设许多逻辑执行线程会同时猛烈地作用于他们的对象。其含义是，开发者现在必须考虑他们定义的类型上每个操作上多线程的所有可能交互，这如同达摩克利斯之剑般悬在面向对象程序员头顶，即使新世纪的第一个十年即将结束，这一威胁依然存在。

本章试图展示 C# 和 Visual Basic 开发者（以及在某种程度上他们的表亲和前辈 Java 和 C++ 开发者）在独家使用面向对象范式时所面临的一些技术挑战。起初，挑战将通过


开发者使用现成工具和技术可获得的编程技术，但随着问题的堆积，将这些工具转变为更多东西的愿望也会随之增长，即某种能够展示超越传统面向对象编程的新方法的必要性，并能更简洁、更直接地探索和揭示这些概念的新语言。

## 设置

想象一个系统，一个简单的系统（作为起点），用于跟踪学生、讲师以及他们教授的课程。遵循传统的面向对象思想，定义了几个领域类型，这里使用 C# 2.0，尽管定义它们的实际语言——C#、Visual Basic、C++/CLI（任何 .NET 语言都可以）——差别不大：

```
class Person
{
   private string m_first;
   private string m_last;
   private int m_age;

   public Person(string fn, string ln, int a)
   {
      FirstName = fn;
      LastName = ln;
      Age = a;
   }

   public string FirstName
   {
      get { return m_first; }
      set { m_first = value; }
   }

   public string LastName
   {
      get { return m_last; }
      set { m_last = value; }
   }

   public int Age
   {
      get { return m_age; }
      set { m_age = value; }
   }
}

class Student : Person
{
   private string m_major;

   public Student(string fn, string ln, int a, string maj)
      : base(fn, ln, a)
   {
      Major = maj;
   }
   public string Major
   {
       get { return m_major; }
       set { m_major = value; }
   }
}

class Instructor : Person
{
    private string m_dept;

    public Instructor(string fn, string ln, int a, string dept)
        : base(fn, ln, a)
    {
        Department = dept;
    }

    public string Department
    {
        get { return m_dept; }
        set { m_dept = value; }
    }
}

class Class
{
    private string m_name;
    private List<Student> m_students = new List<Student>();
    private Instructor m_instructor;

    public Class(string n)
    {
        Name = n;
    }

    public string Name
    {
        get { return m_name; }
        set { m_name = value; }
    }

    public Instructor Instructor
    {
        get { return m_instructor; }
        set { m_instructor = value; }
    }

    public List<Student> Students
    {
        get { return m_students; }
    }
}
```

与大多数此类系统一样，该系统开始时很简单：系统中有两种“人”，即学生和讲师，课程由讲师教授给学生。因此，从基本部分构建起来，讲师和学生的列表可能如下所示：

```
class Program
{
    static List<Student> Students = new List<Student>();
    static List<Instructor> Instructors = new List<Instructor>();

    static Program()
    {
        Instructors.Add(new Instructor("Al", "Scherer", 38,
            "Computer Science"));
        Instructors.Add(new Instructor("Albert", "Einstein", 50,
            "Physics"));
        Instructors.Add(new Instructor("Sigmund", "Freud", 50,
            "Psychology"));
        Instructors.Add(new Instructor("Aaron", "Erickson", 35,
            "Underwater Basketweaving"));

        Students.Add(new Student("Matthew", "Neward", 10,
            "Grade school"));
        Students.Add(new Student("Michael", "Neward", 16,
            "Video game design"));
        Students.Add(new Student("Charlotte", "Neward", 38,
            "Video game design"));
        Students.Add(new Student("Ted", "Neward", 39,
            "Computer Science"));
    }
}
```

显然，在实际程序中，这些对象列表将以某种形式的长期存储（例如关系数据库）存储，但目前这已足够。

## 又到一年一度的时候……

新学年开始时，会创建新课程并将其录入系统——同样，示例中将其建模为一个简单的列表：

```
List<Class> classesFor2010 = new List<Class>();
classesFor2010.Add(new Class("Scala for .NET Developers"));
classesFor2010.Add(new Class("F# for .NET Developers"));
classesFor2010.Add(new Class(
    "How to play pranks on teachers"));
classesFor2010.Add(new Class(
    "Baskets of the Lower Amazon"));
classesFor2010.Add(new Class("Child Psych"));
classesFor2010.Add(new Class("Geek Psych"));
```

课程设置完成后（讲师将稍后分配，在讲师确定谁是图腾柱上最底层、不得不实际授课的人之后），学生需要登录系统并注册课程：

```
Console.Write("Please enter your first name: ");
string first = Console.ReadLine();
Console.Write("\nPlease enter your last name: ");
string last = Console.ReadLine();
```

学生输入这些信息后，这两个字符串必须以某种方式调和为一个 Student 对象，这个过程通常涉及搜索列表：

```
foreach (Student s in Students)
{
    if (s.FirstName == first && s.LastName == last)
    {
        // ... Do something
    }
}
```

这感觉有些草率——经过更深入的思考，几件事显得“错误”。

首先，如果列表变大，会出现明显的瓶颈；对于只有半打讲师和几十名学生的学校来说，这种简单的逐一比较足够好用，但如果系统发展到包含全球各地校区和数百万学生，它将很快崩溃。

其次，当需要为课程选择讲师时，会发生类似的搜索需求，而反复重复 foreach 循环违反了 DRY（不要重复自己）原则——没有可重用性。如果搜索以某种方式得到优化，这个问题只会进一步放大，因为优化需要针对每个搜索进行。

> 乍看之下，似乎可以将这些顾虑视为无关紧要，因为如果数据存储在关系数据库中，性能和可扩展性问题就变成了 SQL 和数据库调优的问题。暂时请关注要点，并相信这仅仅是冰山一角。

那么，解决这个问题的显而易见的面向对象方案是，为存储学生和讲师创建自定义数据结构：

```
class InstructorDatabase
{
    private List<Instructor> data = new List<Instructor>();
    public InstructorDatabase() { }

    public void Add(Instructor i) { data.Add(i); }
    public Instructor Find(string first, string last)
    {
        foreach (Instructor i in data)
        {
            if (i.FirstName == first && i.LastName == last)
                return i;
        }
        return null;
    }
}

class StudentDatabase
{
    private List<Student> data = new List<Student>();
    public StudentDatabase() { }

    public void Add(Student i) { data.Add(i); }

    public Student Find(string first, string last)
    {
    	foreach (Student i in data)
    	{
    		if (i.FirstName == first && i.LastName == last)
    			return i;
    	}
    	return null;
    }
}
```

乍一看，这似乎是个好主意，但仔细审视会发现，这两个类仅在一个方面不同——它们“封装”的数据类型。第一种情况是讲师列表，第二种情况是学生列表。

敏锐的 C# 2.0 程序员立刻喊道：“泛型！”在忍受了房间里程序员们困惑的目光之后，他试图将它们合并为一个类型，如下所示：

```
class Database<T>
{
	private List<T> data = new List<T>();
	public Database() { }
	public void Add(T i) { data.Add(i); }
	public T Find(string first, string last)
	{
		foreach (T i in data)
		{
			if (i.FirstName == first && i.LastName == last)
				return i;
		}
		return null;
	}
}
```

但不幸的是，C# 编译器会对 Find() 中的代码提出异议，因为泛型类型 T 无法保证具有名为 FirstName 和 LastName 的属性。可以通过在泛型声明中添加类型约束来解决这个问题，以确保传递给 Database 的类型始终是继承自 Person 的类型，从而具有 FirstName 和 LastName 属性，如下所示：

```
class Database<T> where T: Person
{
	private List<T> data = new List<T>();
	public Database() { }
	public void Add(T i) { data.Add(i); }
	public T Find(string first, string last)
	{
		foreach (T i in data)
		{
			if (i.FirstName == first && i.LastName == last)
				return i;
		}
		return null;
	}
}



## 策略模式

在设计模式术语中，策略是一种设置，其中实现算法的对象可以被传入执行，而客户端无需了解算法的实际细节。更重要的是，合适的策略可以在运行时选择，而不是在编译时决定（有人可能会说是硬编码）。这几乎完全符合这里所需的内容，只不过在这里被变化的“算法”是评估每个潜在匹配项的标准。

在经典的策略实现中，一个接口定义了算法的参数和结果类型：

```csharp
interface ISearchCriteria<T>
{
    bool Match(T candidate);
}
```

这样一来，Database 就可以被编写成完全无需了解搜索标准：

```csharp
class Database<T> where T : class
{
    private List<T> data = new List<T>();

    public T Find(ISearchCriteria<T> algorithm)
    {
        foreach (T i in data)
        {
            if (algorithm.Match(i))
                return i;
        }

        return null;
    }
}
```

类型约束仍然是必要的，因为当搜索失败时，Database 需要返回 "null"。但现在至少 Database 又是泛型的了。不幸的是，使用它仍有不足之处：

```csharp
class Program
{
    static Database<Student> Students = new Database<Student>();
    static Database<Instructor> Instructors =
        new Database<Instructor>();

    class SearchStudentsByName : ISearchCriteria<Student>
    {
        private string first;
        private string last;
        public SearchStudentsByName(string f, string l)
        {
            first = f;
            last = l;
        }
        public bool Match(Student candidate)
        {
            return candidate.FirstName == first &&
                candidate.LastName == last;
        }
    }

    static void Main(string[] args)
    {
        // ...
        Student s = null;
        while (s == null)
        {
            Console.Write("Please enter your first name:");
            string first = Console.ReadLine();
            Console.Write("\nPlease enter your last name:");
            string last = Console.ReadLine();
            s = Students.Find(
                new SearchStudentsByName(first, last));
            if (s == null)
                Console.WriteLine("Sorry! Couldn't find you");
        }
        // Do something with s
    }
}
```

哎呀。代码在执行搜索时确实变得容易使用了一点，但现在每次需要进行不同种类的搜索时，都必须编写一个新类，并且该类在可能编写搜索的每个地方都必须可访问。

幸运的是，精通 C# 2.0 的开发人员了解委托及其极其强大的表亲——匿名方法。（同样幸运的是，精通 C# 2.0 的开发人员知道在读书时不应该在人满为患的房间里大喊大叫。）

## 委托策略

基于接口的整个策略方法可以被消除，取而代之的是定义良好的委托类型和一个匿名方法的实例：

```csharp
delegate bool SearchProc<T>(T candidate);
class Database<T> where T : class
{
    private List<T> data = new List<T>();
    public Database() { }

    public void Add(T i) { data.Add(i); }
    public T Find(SearchProc<T> algorithm)
    {
        foreach (T i in data)
        {
            if (algorithm(i))
                return i;
        }
        return null;
    }
}
```

真正的节省体现在学生登录代码进行查找的地方；因为搜索现在接受一个委托实例，查找 Student 的标准可以根据情况丰富或简单：

```csharp
Student s = null;
while (s == null)
{
    Console.Write("Please enter your first name:");
    string first = Console.ReadLine();
    Console.Write("\nPlease enter your last name:");
    string last = Console.ReadLine();
    s = Students.Find(delegate(Student c) {
        return
            c.FirstName == first &&
            c.LastName == last
    });

    if (s == null)
        Console.WriteLine("Sorry! Couldn't find you");
}
// Do something with s
```

现在，所有性能优化规则都可以在 Database<T> 类中完成，因为客户端代码仍然不知道搜索是如何进行的。相反，它只需指定要匹配什么（或者说，如何进行匹配，而不是如何进行搜索）。

然而，Database 还没有完成：如果 Database 后来需要找出所有教授特定科目的 Instructors，它需要在匹配标准时能够返回多个对象：

```csharp
class Database<T> where T : class
{
    private List<T> data = new List<T>();

    // ...

    public T[] FindAll(SearchProc<T> algorithm)
    {
        List<T> results = new List<T>();
        foreach (T i in data)
        {
            if (algorithm(i))
                results.Add(i);
        }
        return results.ToArray();
    }
}
```

C# 2.0 预见到了其中的大部分情况，并已将这些委托类型预定义为 FCL 的一部分：Predicate<T> 和 Func<T> 委托类型，前者用于产生 bool 结果（类似于之前定义的 SearchProc），后者用于简单地对传入的值“执行操作”（例如将其打印到控制台或类似操作）。本着“未编写或删除的代码意味着没有编写 bug 的代码，或不会被维护以便以后引入 bug”的精神，这意味着代码可以重构以删除冗余的委托类型声明并使用那些已经定义好的类型：

```csharp
class Database<T> where T : class
{
    private List<T> data = new List<T>();
    public Database() { }

    public void Add(T i) { data.Add(i); }
    public T Find(Predicate<T> algorithm)
    {
        foreach (T it in data)
            if (algorithm(it))
                return it;
        return null;
    }

    public T[] FindAll(Predicate<T> algorithm)
    {
        List<T> results = new List<T>();
        foreach (T i in data)
            if (algorithm(i))
                results.Add(i);
        return results.ToArray();
    }
}
```

关于 Database 的其他尚未实现（但应该实现）的操作很快就浮现在脑海中，例如对返回的每个对象执行某种操作。准确地说，Database<T> 应该支持三种操作：Filter、Map 和 Reduce：

```csharp
delegate U Accumulator<T, U>(U src, U result);
class Database<T> where T : class
{
    private List<T> data = new List<T>();
    public Database() { }
    public void Add(T i) { data.Add(i); }
    public IEnumerable<T> Filter(Predicate<T> pred)
    {
        List<T> results = new List<T>();
        foreach (T it in data)
        if (pred(it))
        results.Add(it);
        return results;
    }
    public IEnumerable<U> Map<U>(Func<T, U> transform)
    {
        List<U> results = new List<U>();
        foreach (T it in data)
        results.Add(transform(it));
    }
    public U Reduce<U>(U startValue, Accumulator<T, U> accm)
    {
        U result = startValue;
        foreach (T it in data)
        result = accm(it, result);
        return result;
    }
    public T Find(Predicate<T> algorithm)
    {
        return Filter(algorithm).GetEnumerator().Current;
    }
    public T[] FindAll(Predicate<T> algorithm)
    {
        return new List<T>(Filter(algorithm)).ToArray();
    }
}
```

当这三种操作到位后，任何其他操作都可以通过它们的各种组合来定义。

通过将参数定义为 IEnumerable<T>，而不是像早期定义那样作为原始数组，可以使用任何类型的 IEnumerable<T>，包括列表、数组，甚至使用 C# 2.0 yield return 语句定义的匿名迭代器：

```csharp
public IEnumerable<T> Filter2(Predicate<T> pred)
{
    foreach (T it in data)
    if (pred(it))
    yield return it;
}
public IEnumerable<U> Map2<U>(Func<T, U> transform)
```


{
    foreach (T it in data)
        yield return (transform(it));
}

就其目的而言，Filter 是最容易理解的——它将 Predicate 应用于 Database 中的每个元素，如果 Predicate 返回 true，则包含该元素。

Map 不那么直观——它将一个 Func（一个操作）应用于 Database 中的每个元素，将其转换为其他东西，通常（虽然不总是）是不同类型。例如，如果系统需要提取所有 Students 的年龄列表，Map 可以将 Student 转换为年龄：

```
foreach (int a in
    Students.Map(delegate(Student it)
    { return it.Age; }))
{
    Console.WriteLine(a);
}
```

最后，Reduce 是最复杂的，很大程度上因为它是最基本的——Map 和 Filter 都可以重写为使用 Reduce。Reduce 接受集合、一个知道如何从元素中提取单个信息并对其执行某些操作以产生滚动结果并返回该结果的委托。使用 Reduce 最容易做的事情是获取集合中所有元素的计数，每次递增该累加器值：

```
int count =
    Students.Reduce(0, delegate(Student st, int acc)
    {
        return acc++;
    });
```

或者，如果出于某种原因，所有 Students 年龄的总和很重要，Reduce 可以通过每次将年龄添加到累加器中来生成它：

```
int sumAges =
    Students.Reduce(0, delegate(Student st, int acc)
    {
        return st.Age + acc;
    });
```

说实话，这是无用的信息——更有趣的是所有 Students 年龄的平均值，但用 Reduce 计算这个有点棘手——因为平均值定义为总和除以集合中的元素数量，Reduce 需要使用两次：

```
float averageAge =
    (Students.Reduce(0, delegate(Student st, float acc)
    {
        return st.Age + acc;
    }))
    /
    (Students.Reduce(0, delegate(Student st, float acc)
    {
        return acc + 1;
    }));
```

但更有趣的是，一组 Students 可以通过应用相同的方法并将 Student 转换为字符串表示来“减少”为 XML 表示：

```
string studentXml =
    (Students.Reduce("<students>",
        delegate(Student st, string acc)
        {
            return acc +
                "*<student>" +
                st.FirstName +
                "</student>";
        }));
```

如果其中一些听起来很熟悉，那是因为其中大部分后来被扩展为 C# 3.0 版本的主要部分。LINQ（Language-Integrated Query，语言集成查询）围绕这些相同的核心原则。利用 C# 3.0 从类“外部”定义新方法的能力（扩展方法），C# 3.0 在 .NET Framework 类库中发现的集合类上直接定义了一系列这些方法，从而使 Database 类型更加简单：

```
class Database<T> where T : class
{
    private List<T> data = new List<T>();
    public Database() { }
    public void Add(T i) { data.Add(i); }
    public T Find(Predicate<T> algorithm)
    {
        return data.Find(algorithm);
    }
    public T[] FindAll(Predicate<T> algorithm)
    {
        return data.FindAll(algorithm).ToArray();
    }
}
```

当然，如果持有 Student 对象的 List<T> 可供公开使用，也许通过名为 AsQueryable 的属性，如 LINQ 的惯例，那么 Students 的年龄可以使用 LINQ 表达式进行计数、求和和平均：

```
count =
    Students.AsQueryable.Aggregate(0, (acc, st) => ++acc);
sumAges =
    Students.AsQueryable.Aggregate(0,
        (acc, st) => st.Age + acc);
averageAge =
    Students.AsQueryable.Aggregate(0.0F,
        (acc, st) => ++acc)
    /
    Students.AsQueryable.Aggregate(0.0F,
        (acc, st) => st.Age + acc);
```

从前面的代码可以推断，LINQ Aggregate 扩展方法在道德上等同于前面编写的 Reduce。如已演示，这意味着 LINQ 可以用于将一组 Students“减少”为 XML 表示。

C# 3.0 还提供了一种稍微简洁的方式来指定要传递给 Database 的那些委托，称为 lambda 表达式：

```
Student s = null;
while (s == null)
{
    Console.Write("Please enter your first name:");
    string first = Console.ReadLine();
    Console.Write("\nPlease enter your last name:");
    string last = Console.ReadLine();
    s = Students.Find(c => c.FirstName == first &&
        c.LastName == last);
    if (s == null)
        Console.WriteLine("Sorry! Couldn't find you");
}
// Do something with s
```

这个名称的词源在计算机科学历史中源远流长，可以追溯到一位名叫 Alonzo Church 的数学家，他发现了一个微妙而非常强大的想法：如果将数学函数视为可以像参数一样传递的东西（就像委托一样），那么所有数学运算都可以归约为将函数作为参数的函数。这项工作后来被称为 lambda 演算，以希腊符号命名，该符号用作函数名称的占位符符号。

## Lambda 演算（简要）

不深入学术细节，Church 观察到，如果实际函数可以传递，那么通常看起来截然不同且独立的各种操作可以合并为一个高阶函数。

考虑以下两个基本数学运算及其 C# 等效项：

```
static int Add(int x, int y) { return x + y; }
static int Mult(int x, int y) { return x * y; }
static void MathExamples()
{
    int x = 2;
    int y = 3;
    int added = x + y;
    int multed = x * y;
    int addedagain = Add(x, y);
    int multedagain = Mult(x, y);
}
```

Church 意识到，如果将实际操作——加法、乘法或其他任何操作——抽象为参数，那么这两个操作都可以用单个函数来描述：

```
delegate int BinaryOp(int lhs, int rhs);
static int Operate(int l, int r, BinaryOp op)
{
    return op(l, r);
}
static void MathExamples()
{
    int x = 2;
    int y = 3;
    // using explicit anonymous methods
    int added = Operate(delegate(int l, int r) { return l+r; });
    int multed = Operate(x, y, delegate(int l, int r) { return l*r; });
    // using lambda expressions
    int addedagain = Operate(x, y, (l, r) => l + r);
    int multedagain = Operate(x, y, (l, r) => l * r);
}
```

这样使用时，意义不大，因为直接写 x + y 似乎显而易见，但现在操作与执行操作的实际点被抽象出来，任何类型的操作都可以传入。

这有一些有趣的含义。例如，考虑一个再常见不过的业务规则：Classes 与特定的研究领域相关联（这现在必须作为 Class 对象上的另一个属性 Field 出现），因为只有某些类型的学生可以修读某些类型的 Classes——例如，学习计算机科学的 Student 可以修读计算机科学 Classes，学习视频游戏设计的 Student 也可以，但计算机科学专业的学生被禁止修读任何无法帮助他们更好地学习计算机科学的东西，例如水下编织 Classes。与此同时，视频游戏设计是一个相当开放的专业，接受几乎所有内容，除了时尚设计 Classes，而物理专业学生需要知道一些物理和计算机科学，但不需要其他内容，等等。（像它的许多同类一样，这个业务规则在最初制定时各方面都很合理，而公司里仍在任的人都不记得最初为什么制定它，所以现在不要质疑它！）当 Student 注册 Class 时，需要执行此业务规则，但在哪里？

这种验证在历史上一直困扰着面向对象设计师；有效执行规则需要来自两个不同地方的知识，即 Student 和 Class。因此，它似乎违背了合理的放置逻辑：如果验证例程位于 Student 上，那么 Student 类就必须了解系统中每种 Class，这明显违反了关注点分离原则，如果验证例程位于 Class 上，情况则相反。

但是，如果将验证抽象出来，现在验证可以在不需要知道实际细节的情况下发生：

```
delegate bool MajorApproval(Class cl);
class Student : Person
{
    // ...
    private MajorApproval m_majorApproval;
    // ...
    public MajorApproval CanTake
{



get { return m_majorApproval; }
}

```csharp
class Class
{
    // ...

    public bool Assign(Student s)
    {
        if (s.CanTake(this))
        {
            Students.Add(s);
            return true;
        }
        return false;
    }
}
```

现在，验证代码可以保存在第三个地方，因此既不局限于 Student，也不局限于 Class，而是放在双方都能访问的某个位置，例如 Student 构造函数可以访问的某个 ProgramSignup 集合（或者 Class.Assign 方法可以直接查询，具体取决于开发者的审美观）：

```csharp
Program.Validation["ComputerScience"] =
    c => c.Field == "Computer Science";
Program.Validation["Physics"] =
    c => c.Field == "Computer Science" ||
    c.Field == "Physics";
Program.Validation["Psychology"] =
    c => c.Field == "Psychology" ||
    c.Field == "Grade school";
Program.Validation["Grade school"] =
    c => c.Field == "Grade school";
Program.Validation["Video game design"] =
    c => c.Field == "Underwater Basketweaving";
```

应该指出，是的，类似的东西可以用传统的面向对象方式来建模，通常是将规则建模为函数对象（如前面提到的策略模式），有时称为函子，并且已经存在很长时间了；C 和 C++ 使用函数指针来做这种事情已经几十年了。

不过，λ 演算不仅允许“提取”操作并捕获它。按照最初的表述，λ 演算还指出，如果一个函数可以接受另一个函数作为参数，那么所有函数本质上都是一元函数，尽管它们看起来可能不是这样。

例如，回到基本的数学运算——加法，前面的基本 C# 方法：

```csharp
static int Add(int x, int y) { return x + y; }
static void MoreMathExamples()
{
    int result = Add(2, 3);
}
```

在 λ 演算中，这个操作可以被视为要求一个函数接受一个 int 和另一个函数，而那个第二个函数接受一个 int 并返回一个 int。因此，在 C# 2.0 中，将其转换为符合 λ 演算含义的形式，从将 Add 方法转换为委托操作开始：

```csharp
private delegate int Operation(int l, int r);
static void MoreMathExamples()
{
    int result = Add(2, 3);
    Operation add1 = delegate(int l, int r) { return l + r; };
    int result2 = add1(2, 3);
}
```

这意味着委托可以拆分为两个不同的委托——第一个返回一个委托，而那个委托又知道如何执行实际操作：

```csharp
delegate int InnerOp(int r);
delegate InnerOp DelegateOp(int l);
static void MoreMathExamples()
{
    int result = Add(2, 3);
    Operation add1 = delegate(int l, int r) { return l + r; };
    int result2 = add1(2, 3);
    DelegateOp add2 = delegate(int l)
    {
        return delegate(int r)
        {
            return l + r;
        };
    };
    int result3 = add2(2)(3);
}
```

这个过程被称为柯里化，以数学家 Haskell Curry 命名（至少在数学家中很有名）。因为这一系列步骤应该不仅适用于整数，通过泛型的快速应用，可以使其适用于任何类型：

```csharp
Func<int, int, Func<int, int>> add4 =
    delegate(int l)
    {
        return delegate(int r)
        {
            return l + r;
        };
    };
int result4 = add4(2)(3);
```

在此基础上，整个过程可以通过创建一个标准用途的方法来进一步泛型化：

```csharp
delegate U Op<T1, T2, U>(T1 arg1, T2 arg2);
delegate U Op<T1, U>(T1 arg1);
```

```csharp
static Op<T1, Op<T2, U>> Curry<T1, T2, U>(Op<T1, T2, U> fn)
{
    return delegate(T1 arg1)
    {
        return delegate(T2 arg2)
        {
            return fn(arg1, arg2);
        };
    };
}
```

```csharp
static void MoreMathExamples()
{
    int result = Add(2, 3);

    Operation add2 = delegate(int l, int r) { return l + r; };
    int result2 = add2(2, 3);

    DelegateOp add3 = delegate(int l)
    {
        return delegate(int r)
        {
            return l + r;
        };
    };

    int result3 = add3(2)(3);

    Func<int, Func<int, int>> add4 =
        delegate(int l)
        {
            return delegate(int r)
            {
                return l + r;
            };
        };

    int result4 = add4(2)(3);

    Op<int, int, int> add5 =
        delegate(int l, int r) { return l + r; };
    int result5 = add5(2, 3);

    Op<int, Op<int, int>> curriedAdd = Curry(add5);
    int result6 = curriedAdd(2)(3);
}
```

这晦涩难懂，没有哪个正常的 C# 开发者会这样写 add……除非他们想以高度泛型的方式构建函数调用函数的链条：

```csharp
Op<int, int> increment = curriedAdd(1);
int result7 = increment(increment(2));
```

虽然一开始这样思考似乎很别扭，但以这种方式组合函数意味着一种新的可重用性水平已经打开，即将操作（方法）拆分成更小的片段，然后以新颖有趣的方式重新组合。

这种用法最明显的应用是以各种方式将函数“管道化”在一起，从而允许在面向对象领域前所未有的水平上重用行为。现在可以将功能编写成小块，甚至简单到只是简单的操作，然后将它们组合在一起，例如可能用于 Web 应用程序输入验证代码的场景。然而，要在一种不会让普通 C# 开发者抓狂（如果还没有的话）的语法中实现这一点是困难的，这引出了下一个问题——如果我们能以某种方式让语法更简洁、更易于阅读和理解，那会怎样？

## 类型推断

从所有这些中可以明显看出一件事，特别是 `Curry` 方法的定义：这是高度泛型化的代码，不易阅读。它与 `List<T>` 相去甚远！幸运的是，C# 3.0 引入了匿名局部变量，实际上是在告诉编译器，现在由它负责确定声明的局部变量的类型：

```csharp
var add9 = Curry(add5);
int result9 = add9(2)(3);
```

在这里，编译器使用变量声明周围的上下文，在编译时准确地确定局部变量的类型应该是什么。换句话说，尽管 `var` 语法听起来模棱两可，但这仍然是一个完整的静态类型变量声明——只是程序员不必显式声明，因为编译器可以自行推断。

理论上，这意味着编译器现在可以将代码的“物理细节”责任从程序员肩上移开：

```csharp
var x = 2;
var y = 3;
var add10 = add9(x)(y);
```

x 和 y 是局部变量，还是属性声明？如果这些是类的成员，它们是字段、属性，甚至是方法吗？`add10` 是方法还是委托？更重要的是，程序员在乎吗？（在几乎所有场景中，可能都不在意。）

理想情况下，这可以贯穿整个语言——这样字段、属性、方法参数等都可以根据上下文和用法推断，例如：

```csharp
// This is not legal C# 3.0
class Person
{
    public Person(var firstName, var lastName, var age)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int Age { get; set; }
    public string FullName
    {
        get { return FirstName + " " + LastName; }
    }
}
```

C# 3.0 通过自动属性声明提供了一些这样的功能——它承担创建字段以及返回和赋值给该字段的 get/set 逻辑的任务，但不幸的是，C# 3.0 在将 var 声明用作方法参数或字段时会出错。而且 3.0 仅允许对局部变量声明进行推断——任何尝试将这些内容用作对象中的字段都将需要显式声明，并可能需要所有那些令人不安的尖括号。

此外，回顾前面的示例，C# 的一些语法遗产开始显得别扭——具体来说，如果编译器将直接推断类型，那么将 var 用作类型前缀有些多余，那么为什么还要继续使用它呢？

```csharp
// This is not legal C# 3.0
class Person
{
    public Person(firstName, lastName, age)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }
    public FirstName { get; set; }
    public LastName { get; set; }
    public Age { get; set; }
    public FullName (
        get { return FirstName + " " + LastName; }
    )
}
```

尽管如此，尽管编译器竭尽全力，但有时仍需要提供类型以避免歧义，例如当编译器无法推断类型或发现多个可能的推断时。可以假设 FirstName 和 LastName 是字符串，因为 FullName 属性将它们与一个常量字符串相加，这是（presumably）只有字符串才能做的事情。然而，Age 是一个歧义：它可能是系统中几乎任何对象类型，因为它从未在能让编译器推断其数值状态的上下文中使用。因此，编译器需要一点帮助才能把一切都做对。

不过，如果类型声明前缀语法被抛弃了，那么就需要有别的东西来取代它，例如可选的类型声明后缀语法：

```csharp
// This is not legal C# 3.0
class Person
{
    public Person(firstName, lastName, age : int)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }
    public FirstName { get; set; }
    public LastName { get; set; }
    public Age { get; set; }
    public FullName (
        get { return FirstName + " " + LastName; }
    )
}
```





当然，类型不必是编译器推断的唯一事物；因为 public 是方法、构造函数和属性最常见的访问修饰符，而 private 是字段最常见的访问修饰符，让这些成为推断的默认值。

```
// This is not legal C# 3.0
class Person
{
    Person(firstName, lastName, age : int)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }
    FirstName ( get; set; )
    LastName ( get; set; )
    Age ( get; set; )
    FullName ( )
    get ( return FirstName + " " + LastName; )
}
```

在语法受到审视时，构造函数语法有点奇怪——为什么重复类型名称是必要的？而且，因为大多数类型都有一个主构造函数，所有其他构造函数（如果有多个构造函数的话）都会委托给它，那么该构造函数在类型声明中应该占据更突出的位置：

```
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    FirstName ( get; set; )
    LastName ( get; set; )
    Age ( get; set; )
    FullName ( )
    get ( return FirstName + " " + LastName; )
}
```

问题是，构造函数体现在缺失，构造函数参数到相应属性的赋值也丢失了，除非以某种方式类的主体可以充当构造函数的主体，并且属性声明知道如何与这些参数“对齐”：

```
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    FirstName ( get { firstName } set; )
    LastName ( get { lastName } set; )
    Age ( get { age } set; )
    FullName ( )
    get ( return FirstName + " " + LastName; )
}
```

不幸的是，语法变得难以解析，特别是当构造函数体现在隐式地“在”类内部时。它将难以知道什么表示类的成员，什么表示构造函数体内的局部变量。即使编译器能做到，程序员可能也做不到，因此明确声明什么是成员、什么不是成员将很有帮助。

```csharp
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    member FirstName { get { firstName } set; }
    member LastName { get { lastName } set; }
    member Age { get { age } set; }
    member FullName {
        get { return FirstName + " " + LastName; }
    }
}
```

如果编译器要推断属性，就让它推断默认属性实现，即针对字段背景的 get/set 对，并赋予其第一个值：

```csharp
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    member FirstName = firstName;
    member LastName = lastName;
    member Age = age;
    member FullName = FirstName + " " + LastName;
}
```

## 当然，方法也会有类似的推断处理：

```csharp
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    member FirstName = firstName;
    member LastName = lastName;
    member Age = age;
    member FullName = FirstName + " " + LastName;
    override ToString() {
        return String.Format("{0} {1} {2}",
            FirstName, LastName, Age);
    }
}
```

语言范围的类型推断证明是一件相当有益的事情。幸运的是，编译器仍然完全了解这些构造的类型，因此静态类型安全仍然可行。但是，如果这个编译器要继续减轻程序员的负担，那么某种设施来解决并发安全编程的负担是必要的。

除此之外，语言可以开始使早期 C# 操作中的显式“泛型”声明变得不那么必要，因为现在编译器将有能力推断参数的实际类型，并随之推断它们作为泛型类型参数：

```
var swap = delegate (l, z) {
    var temp = r; r = l; l = temp;
};
```

在这里，编译器可以推断 l 和 z 是相同的类型，但该实际类型完全无关紧要，因为任何类型（类或结构体，用户定义或 BCL）都可以满足 l 和 z 的推断类型参数。

这将使早期关于柯里化的大量代码变得容易写和理解得多。

## 不可变性

正如一个老笑话所说，一个人走进医生的办公室说：“医生，我每次这么做都疼”，然后用拇指戳自己的眼睛。医生毫不迟疑地说：“好吧，别这么做，你就会没事了。”并发专家长期有一个类似的笑话：如果在程序每次更改状态时编写锁定代码很痛苦，那就不要更改状态，你就会没事了。毕竟，如果变量从不更改其状态，那么就不可能进行更新操作，因此围绕这些更新的锁定代码也是不必要的。

尽管完全不可变变量状态（也称为“纯函数式语言”）的支持者继续对那些偏爱部分可变变量状态（即“非纯语言”）优点的人进行喧嚣且详尽的争论，但 .NET 生态系统中太多系统和库依赖于在运行程序中更改变量状态的能力，以至于无法完全放弃可变状态的想法。话虽如此，.NET 程序中的许多对象在初始化时仍然是不可变的，许多其他类型也可以在很少关注或更改其用法的情况下做到这一点：

```
Person talbott = new Person("Talbott", "Crowell", 29);
Person olderTalbott = new Person(talbott.FirstName,
    talbott.LastName, talbott.Age + 1);
```

然而，强制执行这一点要求编写类类型的开发人员确保无法修改这些实例的内容。这意味着字段必须标记为只读，并且属性只有“get”处理程序。

然而，如果假设大多数对象在创建后将保持不变，那么与其假设对象默认应为可变的，不如语言做出相反的假设，并要求使用关键字来指示可变性。

多亏了推断的强大功能，程序员不再需要为代码如何投影到底层 CLR 的低级物理细节而烦恼。此外，也许令人惊讶的是，之前的语法都不需要更改——编译器只是选择以不同的方式生成代码，即默认不可变而不是可变。

当然，现在情况已经反过来了，如果程序员确实想要修改对象内部的能力，程序员必须明确标记类中需要可变的部分：

```
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    member FirstName = firstName;
    member LastName = lastName;
    mutable member Age = age;
    member FullName = FirstName + " " + LastName;
    override ToString() {
        return String.Format("{0} {1} {2}",
            FirstName, LastName, Age);
    }
}
```

这不足以使多线程执行的世界安全，但它将减少编写线程安全代码所需的思考量。

## 表达式，而非语句

虽然语言语法和语义仍在讨论中，但传统命令式语言中的一个不一致之处呈现出来，可能予以纠正：命令式语言中的某些构造是表达式，产生一个结果值，而其他构造是语句，根本不产生任何值。在某些语言中，特别是那些源自 C++ 语系分支的语言中，终极的不一致呈现出来：两个几乎做同一件事的不同语言构造，除了一个是语句而另一个是表达式之外：

```
var anotherResult = false;
if (x == 2)
    anotherResult = true;
else
    anotherResult = false;
var yetAnotherResult = (x == 2) ? true : false;
```

这种不一致令人恼火。特别是当它可以应用于各种其他构造时——为什么 switch/case 没有类似的表达式构造？

```
var thirdResult =
switch (x)
{
    case 0: "empty"; break;
    case 1: "one"; break;
    case 2: "two"; break;
    default: "many"; break;
};
```





如果每个（或几乎每个）语言构造都是表达式，这意味着该语言采用更多“输入产出输出”风格，这强化了可测试程序的一般性质，而不仅仅是一系列语句。

### 摘要

本章开头列举了面向对象思维的一系列缺陷，并详细描述了一种新语言可能的样子——一种将函数和方法视为一等公民、编译器能够从更多语言构造中推断静态类型信息、变量和字段不可变性作为默认设置、表达式构成语言核心而非命令式语句的语言。

简而言之，我们刚刚创建了一种与 F# 编程语言惊人相似的语言。本书其余部分详细介绍了该语言。

# 第一部分

## 基础

- 第 2 章：词法结构
- 第 3 章：原始类型
- 第 4 章：控制流
- 第 5 章：复合类型
- 第 6 章：模式匹配

## 词法结构

### 本章内容

- 理解基本语法
- 定义值和标识符

在任何语言中，程序员开始理解语言背后的概念之前，都必须先奠定一些基本的词法概念——诸如“什么构成注释？”或“标识符名称允许什么？”之类的问题，尽管从很多方面看本质上很枯燥，但在深入了解语言的结构和形式之前，必须先定义这些问题。

F# 的词法结构在很大程度上源于其直接祖先 OCaml，而 OCaml 本身是纯函数式语言 ML 的衍生物。这意味着在大部分情况下，尽管 F# 在语法上力求 .NET 友好，但 C# 和 Visual Basic 开发者仍能发现许多新颖有趣的语法构思，其中一些会令人惊讶。幸运的是，其中大部分会是令人愉快的惊喜，因为 F# 的许多语法比微软提供的其他 .NET 语言限制更少。

### 注释

开始学习任何语言最简单的地方，是对“注释”做一个简单的定义（即编译器在处理过程中会忽略的语法）。F# 支持三种不同风格的注释：

- 使用 (* 和 *) 分隔符的多行注释，例如：

```
(* This is
a multi-line
comment *)
```

请注意，多行注释支持嵌套，这意味着多行注释只有在结束注释对的数量与其前面的开始注释对数量匹配时才会终止。

- 使用 `//` 分隔符的单行注释，它表示注释直到下一行结束，例如

```
// This is a single-line comment
```

- 使用 `///` 分隔符的文档注释，它表示一种特殊的注释形式（类似于 C# 中相同形式的注释），可用于提取其后元素的文档。

在三种注释中，多行注释形式在常规 F# 用法中不常见，大部分情况下仅存在以支持 F# 交叉编译 OCaml 代码。

文档注释支持 C# 文档语法支持的大部分（如果不是全部）相同种类的 XML 文档“提示”，例如：

```
/// <summary>This is a cool function</summary>
/// <remarks>Use it wisely...</remarks>
```

请注意，如果开发者主要在常规使用中坚持使用单行注释和文档注释形式，则可以通过多行注释形式暂时移除代码片段，鉴于多行注释的嵌套特性，这尤其有用。

### 标识符

F# 中的标识符通常遵循与 C# 或 C++ 相同的规则，即允许任何由定义为字母（大写或小写）、数字和下划线的 Unicode 字符组合，前提是第一个字符必须是字母。对于 C# 开发者来说，这与 C# 的运作方式相同。

与大多数语言一样，F# 保留某些字符组合供其自身使用，通常作为语言中的关键字。F# 将以下内容定义为不可接受的标识符，要么是因为它们是关键字，要么是因为 F# 团队希望为未来使用保留它们（这意味着它们可能在未来的 F# 语言版本中成为关键字）：

```
abstract and as assert atomic base begin break checked class component const constraint constructor continue default delegate do done downcast downto eager elif else end event exception extern external false finally fixed for fun function functor global if in include inherit inline interface internal land lazy let lor lsl lsr lxor match member method mixin mod module mutable namespace new null new object of open or override parallel private process protected public pure rec return sealed sig static struct tailcall then to trait true try type upcast use val virtual void volatile when while with yield
```

这些标识符并非全部当前都在使用，有些可能最终永远不会被使用，这取决于语言未来的发展方向。即使语言后来允许使用它们，上述单词也绝不应被用作标识符，至少为了开发者的理智也不应如此。

此外，当标识符以 ?、! 或 # 结尾时，F# 会保留一种特殊语法供其自身使用。最明显的例子是用于异步工作流的 let! 语法。同样，即使语言在后续版本中允许使用它们，也应避免使用。

以下是一些标识符示例和非法标识符：

```
let y = 1
let aReallyLongIdentifierName = 2
let _underscoresAre_OK_too = 3
let _someNumbers1234AfterALetter = 4
```

请注意，与所有集成 Microsoft Visual Studio 的语言一样，IDE 会用无处不在的“红色波浪线”标记非法标识符。

> 与大多数语言一样，F# 也有其惊喜时刻，即某些看似可行的东西会产生意外结果。语言中出现了一个有趣的边缘情况；如果使用包含 & 符号的标识符，它似乎可以工作。例如，考虑 let abc&foo = 5。然而，这里发生的并不是创建单个标识符，而是两个标识符（& 两侧各一个），每个都具有相同的值。

在 F# 必须从碰巧与保留字具有相同语法的程序集中使用标识符（类、方法、字段、属性或其他元素）的情况下，F# 启用了双反引号语法，允许对标识符进行“转义”：只需将原本被禁止的术语用双反引号字符包裹起来（如 `assert`），F# 解析器就会欣然接受。然而，作为一般规则，F# 开发者应避免使用此语法来重载现有的 F# 关键字或保留字，并应小心避免创建可能与其他语言（如 C# 和 Visual Basic）保留字冲突的标识符，这些语言很可能会使用 F# 程序集，只要能避免就应尽量避免。此语法主要旨在方便使用非 F# 语言编写的程序集，因为其他程序员可能意外创建了与 F# 保留字冲突的标识符。

### 预处理器指令

F# 与 C# 一样，使用“哈希标记”来指示预处理器指令，即指导解析器如何考虑解析行为的指令。F# 使用少量预处理器指令，所有这些指令都采用传统的 C 风格哈希语法，例如 #line 或 #light。这些指令由编译器在考虑语言的任何其他方面之前进行处理，除了在编译期间产生的任何影响外，不提供任何运行时开销或影响。F# 编译器识别的完整预处理器指令列表如下：

- #line：设置紧随此行之后的源文件的行号。默认情况下，F# 文件的第一行是 1。
- #if #else #endif：顾名思义，这些指令在编译时评估是否已定义标识符（通常使用传递给编译器的 -define 标志），并



取 #if 和 #else 之间的代码，或 #else 和 #endif 之间的代码进行处理。请注意，这意味着未被选中的代码块中的任何语法或语义错误都永远不会被编译器检查。

以后可能会向语言中添加其他预处理器指令，具体取决于未来的发展方向。

## 重要空白

语言经常需要找到某种方式将一段代码与其周围的代码“区分开来”——例如，决策语句的“真”分支或函数或方法的主体——而有些语言选择使用某种语法“配对”，例如 C# 的 “{”/”}” 字符或 Visual Basic 的 “Begin”/”End” 标记，F# 则选择使用重要空白，通过块缩进作为将代码块与周围上下文区分开来的手段。

此外，F# 也不要求显式的行结束符*，这意味着总体而言，该语言在代码中拥有远少的语法“标记”，而是依赖于缩进的隐式结构来指示代码的结构。请注意，这意味着开发人员必须小心地在程序主体中保持缩进级别的一致对齐，因为 F# 使用“前一”行的缩进级别来精确知道块何时结束。例如，在以下代码中：

```
let outer =
    let x = 1
    if x = 1 then
        System.Console.WriteLine("Hello, F#")
    else
        System.Console.WriteLine("Uh... how did this happen?")
```

outer 声明创建一个作用域块，在其中，声明了一个新值 x，以及一个 if/then/else 语句（将在第 4 章中详细讨论），其真分支和假分支各自形成一个新块。

如果出于某种原因，else 块偏移了一个或多个空白字符——缩进过多或过少——语言可能不知道这个 else 与哪个 if 块配对，并会将整个结构标记为错误（实际上，对于这个精确的示例，编译器能够进行调整……但程序员可能没有那么幸运，其他不那么平凡的示例会标记错误）：

```
let outer =
    let x = 2
    if x = 1 then
        System.Console.WriteLine("Hello, F#")
    if x = 1 then
        System.Console.WriteLine("Again!")
    else
        System.Console.WriteLine("Uh... how did this happen?")
```

请注意，通过关闭 `#light` 模式，可以将 F# 还原为空白不重要的语言，但这将强制使用 `begin`、`end`、`in` 和 `;` 标记来表示块，遵循 OCaml 语言的语法（F# 最初打算与其语法等价，当时它“只是”一种研究语言）。大多数 F# 开发人员同意 `#light` 模式是使用的更优模式，并且它将是本书其余部分代码示例所假定的模式。

### 摘要

F# 使用许多与现有 .NET 语言相似的词法结构，但也有几种对该平台来说全新的词法惯例。在大多数情况下，有经验的 .NET 开发人员可以无需太多工作即可适应 F# 的特性，但与 C#/Visual Basic 相比，确实存在一些“坑”。幸运的是，随着新 F# 开发人员对该语言获得经验，这些问题会迅速消失。

## 原始类型

### 本章内容

- 理解原始类型
- 声明原始类型实例
- 应用运算符

与所有运行在 CLR 之上的语言一样，F# 语言提供了一组核心原始类型，提供基本的整数和浮点数运算功能、字符串支持、布尔类型等。总体而言，这些类型映射到相应的 CLS 类型（System.Int16、System.Int32 等），如下文所述，但有些类型是 F# 特有的，来自 F# 库。这些类型对其他语言（如 C# 和 Visual Basic .NET）完全可访问，但显然在那里没有原生语言支持，需要像使用任何其他 .NET 类型一样使用它们（即，通过完全限定的类型名）。

### 布尔类型

F# 中最简单的原始类型可能是 bool 类型，它对应于 CLR 的基础 System.Boolean 类型，并有两个可能的值：true 和 false。

布尔值支持常见的逻辑运算范围，包括 &&（逻辑 AND）和 ||（逻辑 OR），其余行为与任何其他 .NET 语言中的布尔值相同。

## 数值类型

F# 支持大量数值类型，大小从 8 位到 64 位，既有有符号版本也有无符号版本，如下所示：

| 类型 | 描述 | .NET 名称 | 字面量 |
|---|---|---|---|
| Byte | 8 位无符号整数 | System.Byte | 3uy, 0xPuy |
| Sbyte | 8 位有符号整数 | System.SByte | 3y, 0xPy |
| int16 | 16 位有符号整数 | System.Int16 | 3s, 0xPs |
| uint16 | 16 位无符号整数 | System.UInt16 | 3us, 0xPus |
| int, int32 | 32 位有符号整数 | System.Int32 | 3, 0xP |
| uint32 | 32 位无符号整数 | System.UInt32 | 3u, 0xPu |
| int64 | 64 位有符号整数 | System.Int64 | 3L, 0xPL |
| uint64 | 64 位无符号整数 | System.UInt64 | 3UL, 0xFUL |
| nativeint | 机器字长整数 | System.IntPtr | 3n, 0xB8000n |
| unativeint | 机器字长无符号整数 | System.UIntPtr | 3un, 0xB8000un |
| bigint | 任意大小整数 | System.Numerics.BigInteger | 3I |

这些类型中的每一种都可以初始化为十进制、十六进制、八进制或二进制常量。十进制常量仅用数值本身表示，而其他三种可能带有前缀标志，指示其是十六进制（0x 或 0X）、八进制（0o 或 0O）还是二进制（0b 或 0B）。这意味着以下字面量，0xF、0o20、15 和 0b1111，都是相同的值（15）。

对于这些类型中的每一种（bigint 类型除外），都支持传统的代数运算符，提供未检查的（即，如果值超出可用表示大小则会回绕）加法、减法、乘法、除法和取模运算。如果溢出应抛出异常（类型为 System.OverflowException）的运算定义在 Microsoft.FSharp.Core.Operators 模块中；打开模块和使用其中定义的运算符将在第 11 章中详细讨论。任何整数除以零都会引发标准的 System.DivideByZeroException。

由于溢出的危险，即使使用最大精度的类型，bigint 类型也是处理极大值（例如美国预算总额或编程语言书籍作者的版税支票）的首选类型。（从技术上讲，根据语言规范，bigint 类型不是原始类型，但考虑到其语法和作用，将其视为原始类型对所有实际目的都有帮助。）

nativeint 和 unativeint 类型通常仅用于与原生代码进行互操作，这些代码接收和生成机器字大小的值，即指针。它们很少，如果有的话，用于算术目的。

Microsoft.FSharp.Core.Operators 模块还定义了一系列数学运算，如下所列，其行为与名称所暗示的一致。（这些运算符也为浮点类型定义，将在后面描述。）

- abs
- cos
- sin
- tan
- cosh
- sinh
- tanh
- acos
- asin
- atan
- ceil
- floor
- truncate
- exp
- log
- log10
- **

这并非详尽列表，而是该命名空间中运算符的代表性示例。这些运算符的行为均与名称所暗示一致；ceil 返回天花板（向上取整），floor 返回地板（向下取整），truncate 返回浮点值的舍入（传统的最接近零语义）整数值。幂运算（乘方）使用 ** 运算符进行。

打开模块（为了使用这些运算符所必需的）将在第 11 章中讨论。

此外，定义了以下比较运算：

- <
- <=
- >
- >=





- =
- <>
- 最小
- 最大

再说，每个都按其名称所暗示的方式行为。（C# 和 C++ 开发者，请特别注意，等号使用一个 =，而不是两个，而不等号使用 <> 而不是 C 系列语言的 !=。赋值在 F# 中的处理方式不同，如第 13 章所述。）

## 位运算

前面提到的所有整数类型都支持位运算——即考虑底层位表示的运算——例如 AND、OR、异或（Exclusive OR）等等。与 C 系列语言相比，执行这些运算的运算符决非传统风格，但并不难理解或遵循。请参考以下内容：

| 运算符 | 描述 | 示例（带结果） |
| :--- | :--- | :--- |
| `&&&` | 按位 AND | `0b1111 &&& 0b1100 -> 0b1100` |
| `|||` | 按位 OR | `0b1111 ||| 0b1100 -> 0b1111` |
| `^^^` | 按位异或 | `0b1111 ^^^ 0b1100 -> 0b0011` |
| `~~~` | 按位 NOT | `~~~ 0b11110000uy = 0b00001111uy` |
| `<<<` | 按位左移 | `0b0110 <<< 1 -> 0b1100` |
| `>>>` | 按位右移 | `0b0110 >>> 1 -> 0b0011` |

通常情况下，F# 中不需要位运算，因为它们在传统 C/C++ 代码中的主要用途是携带各种“标志”风格的信息，或将简洁值打包到单个变量中以节省空间；在 F# 中，“标志”通常有更好的表示方式（详情见第 5 章），而且 CLR 会自行打包值以节省空间，因此此类措施往往适得其反。

## 浮点类型

F# 语言中的浮点类型用于存储不应或不能舍入为整数的值。

| 类型 | 描述 | .NET 名称 | 字面量 |
| :--- | :--- | :--- | :--- |
| `single, float32` | 32 位 IEEE 浮点数 | `System.Single` | `3.2f, 1.3e4f` |
| `double, float` | 64 位 IEEE 浮点数 | `System.Double` | `3.2, 1.3e4` |
| decimal | 高精度十进制 | System.Decimal | 19M, 3.2M |
| bignum | 任意精度有理数 | Microsoft.FSharp.Math.bignum | 19N, 3.2N |

与所有使用基于 IEEE 的 `System.Single` 和 `System.Double` 类型的 CLR 语言一样，浮点运算本质上是不准确的——将 1.0 和 1.0 相加不一定会得到 2.0，而可能得到 1.9999999。因此，任何需要高精度的操作都应使用 `decimal` 或 `bignum` 类型，而不是 `single`/`float32` 或 `double`/`float`。

与 `decimal`、`single` 或 `double` 不同，`bignum` 类型不以十进制格式存储其表示，而是倾向于将其存储为实际分数，同时跟踪分子和分母。这保证了最高精度，但代价是当需要将其转换为浮点表示时，必须直接进行分数运算。幸运的是，F# 对 `bignum` 类型支持所有主要数学运算，并执行相应的分数运算。

> 随着 Visual Studio 2010 的发布，Microsoft 将 `bignum` 的定义移至 F# PowerPack，这是一组有用的、近乎必不可少的补充材料，可免费下载，网址为 http://fsharppowerpack.codeplex.com。

还要注意，F# 理解两个特殊的浮点常量，（正）`Infinity` 和（负）`-Infinity`，它们是任何浮点数除以零的结果。

## 算术转换

与 C 系列语言不同，F# 不会在数值类型之间执行隐式类型转换，而是要求手动转换。这与 C# 或 C++ 不同，在 C# 或 C++ 中，通常期望从整数到浮点值进行转换；这意味着以下 C# 代码：

```
int x = 12;
float y = 2.0;
var result = x / y; // returns 6.0
```

翻译成 F# 时，必须显式转换，如下所示：

```
let i = 4 // int constant
let f = 4.0 // float32 constant
// let result = i * f will fail; i and f not the same type
// let result = (float32 i) * f
```

转换是通过显式命名要转换的目标类型来完成的，方式与 C# 中的向下转型类似，但不带括号。不过请注意，转换周围的括号是必需的——如果没有括号，编译器会先看到乘法，尝试先将 `i` 和 `f` 相乘，然后再将结果转换为 `float32`，这会导致编译失败，因为 `i` 和 `f` 仍然不是同一类型。

## 字符串和字符类型

F# 与所有基于 CLR 的语言一样，内置了字符串类型的概念，即作为单个实体操作的字符序列。字符串类型是基类库中 `System.String` 类型的别名，并支持在那里定义的所有方法；因此，要获取字符串的长度，只需使用 Length 属性，就像 C# 或 Visual Basic 所做的那样。

| 类型 | 描述 | 字面量 | .NET 名称 |
| :--- | :--- | :--- | :--- |
| string | 字符串 | "Katie" | System.String |
| byte[] | 字节数组字面量 | "ABCD"B | System.Byte[] |
| char | 字符 | 'c' | System.Char |

请注意，字符串可以是“转义”的，这意味着字符串通常将反斜杠字符（`\`）视为“转义”字符，以允许字符串中出现不可打印的字符序列（例如换行符或新行字符）；也可以是“逐字”的，这意味着字符串内容永远不会被转义。逐字字符串必须以 `@` 字符开头（与 C# 相同），如下所示：

```
// This is an escaped string--double backslashes are
// necessary to represent a single backslash character
"C:\\Prog\\FSharp\\Examples\" // escaped string;
// Verbatim string--no escaping takes place
@"C:\\Prog\\FSharp\\Examples"
```

请注意，在 F# 中，字符串也可以跨行，而无需关闭字符串、在下一行重新打开新字符串并连接两者（如 C# 中所必需的那样）。这称为 _多行字符串字面量_。

字节数组字面量类型在处理二进制协议和文件格式时很有用，特别是对于内容流中出现的魔数和开始/结束序列。

字符串也可以使用 `+` 运算符或 .NET Framework 类库类 `System.Text.StringBuilder` 进行连接，就像其他 CLR 语言一样。

由于 F# 字符串在 CLR 层面是 `System.String`，因此 `System.String` 类的所有成员对 F# 代码也都可访问，所以 C# 和 Visual Basic 程序员熟悉的常规操作（例如用于返回字符串长度的 `Length` 属性）也都可访问。有关 F# 与其他 CLR 语言的兼容性和互操作性的更多内容，请参见第 18 章。

*实际上，这并不完全正确——F# 字符串是 F# 自己的字符串类型的实例，但所有 `System.String` 成员在 F# 字符串上都可用，因此从实际角度来看，该说法仍然成立。*

## 单元类型

F# 中的 Unit 类型是一种特殊类型，在传统的面向对象或命令式编程语言中没有直接等价物。实际上，对于 C# 和 Visual Basic 开发者来说，Unit 是 null 和 System.Void 的组合。本质上，unit 是表示“无类型”（类似于 System.Void）的类型，且只有一个值（由字面量 () 给出，类似于 null）。当表达式返回的值需要表示“没有值可返回”的情况时，会使用它。*

熟悉 C# 和 Visual Basic 的开发者最初可能会对对 null 和 void 的普遍蔑视感到困惑；特别是 null，是这些语言用于指示返回值中缺乏响应的常用资源。F# 提供了表示缺乏响应的替代方式——option 类型——并在第 5 章中详细说明。

> 请注意，F# 确实支持 null 和 void 关键字，并且它们的用法与预期一致——前者作为值，后者作为类型，但这两个关键字的主要用途集中在 .NET 互操作性方面。有关 null 和 void 的更多内容，请参见第 18 章。

## 度量单位类型

除了这里提供的原始类型之外，F# 还提供了一种功能，通常称为度量单位（units-of-measure），它允许 F# 程序员为原始类型的实例添加一些附加信息，旨在描述该值的“单位”。这旨在更好地支持现实世界，在现实世界中，计算经常显式或隐式地应用单位系统。

例如，考虑物理模拟程序中一个需要计算从枪支发射的炮弹轨迹的函数。** 炮弹将具有初始速度，但该速度会随时间根据其角度和重力拉力而减少。

*显然，这是一个令人困惑的陈述，且实践中的程序员无需花太多时间担心——只需知道，在 C# 中可能适用 void 或 null，或在 VB 中适用 Nothing 的地方，应使用 unit 和 1 代替。*

**该程序的完整源代码可在 Chris Smith 的博客上找到，名为“Burning Land。”





定义新的度量单位需要一个简单的声明，指定该度量单位将使用的名称，并由编译器识别的 Measure 特性进行标注。（特性在第 12 章中有更详细的描述。）声明后，此度量单位可用于“标注”原始类型的值或变量（通常为 float、float32 或 decimal 类型，尽管有符号整数类型也可接受），并提供额外的类型检查，以确保度量单位不会以非法方式组合。因此，给定以下声明：

```
[<Measure>] type usd
[<Measure>] type euro
```

编译器识别出两个要定义的新度量单位类型，一个代表（presumably）美元，另一个代表欧元。

因此，以下函数定义了 usd 到 euro 的转换，编译器将度量单位转换视为函数签名的一部分：

```
let usdRoyaltyCheck = 1500000.00<usd>
let usdToEuro (dollars : float<usd>) =
dollars * 1.5<euro/usd>
```

在编译器的 Intellisense 窗口中描述时，它清楚地表明 usdToEuro 函数以类型为 float<usd> 的单个参数作为输入，并返回类型为 float<euro> 的值作为函数结果。它之所以知道这一点，是因为转换常量被定义为度量单位，就像所有转换常量一样，表示为 <euro> 与 <usd> 的比率，在此例中为 1.5 <euro> 对应 <usd>。

请注意，这并不意味着 F# 编译器内置了物理、会计、数学或任何其他领域的知识——单位只是按原样解析和比较，从而让 F# 开发人员可以根据需要或意愿自由创建自己的单位和单位系统。单位可以由任何合法标识符调用，其名称不假设任何特定关系，因此 <> 和 <> 并非内在理解——寻求将 <> 转换为 <> 的程序员必须显式编写该函数。

### LITERAL VALUES

### 字面量值

需要注意的是，F# 编译器费尽心机向开发人员隐藏映射到底层 CLR 的一些物理特性。

例如，请考虑以下 F# 代码：

```
let s = "Hello world!"
```

这与 C# 或 Visual Basic 开发人员所假设的相反，它不创建常量值，而是创建一个属性，其内容预先初始化为先前定义的值。

通常，这不是问题；这可以说是一件好事——C# 和 Visual Basic 开发人员花费太多时间思考其代码的物理布局特性，显式地将字段和属性声明为独立实体，而 95% 的时间两者将以一对一的方式映射。即使考虑到 C# 3.0 中自动生成属性的存在，开发人员仍必须显式思考物理布局——例如，旨在产生常量值的名称应该是属性、字段还是方法？它是否应通过静态方法产生单例对象？等等。通过从语言语法中移除其中一些“低级”问题，F# 设法避免了围绕这些决策的许多不必要的争论。

存在少数几种情况，最显著的是在 C#/F# 互操作（参见第 18 章）和模式匹配（参见第 6 章）中，确保名称/值绑定定义为常量字段值是必要的；为此，使用 Literal 特性标注名称：

```
[<Literal>]
let S2 = "Hello world again!"
```

这现在强制 F# 编译器将 s2 编译为为 F# 文件创建的类中的常量静态字段。

### SUMMARY

### 摘要

F# 具有一组与其他基于 CLR 的语言类似的基本类型，在语法和语义上有一些细微差别，并有一些传统 CLR 语言（C#、Visual Basic）不直接拥有的扩展类型。其中许多附加类型最初是为了支持 F# 作为“数学/科学”语言的原始研究角色而创建的，但结果证明在通用编程领域也很有用，例如，bigint 在会计应用中很有用，而 decimal 和 bignum 都将特别应用于货币计算和高精度数学。

F# 开发人员还可以发现，在任何进行现实世界计算的地方，语言中的度量单位功能都很有帮助——显然，物理学中常规进行的数学计算（无论是模拟器还是指导控制软件）可以发现度量单位很有用，会计程序也是如此，特别是那些处理已知货币集合或涉及时间计算的程序。

## Control Flow

## 控制流

### WHAT'S IN THIS CHAPTER?

### 本章内容？

- Branching with if/else
- Looping with while/do
- Looping with for
- Handling exceptions

- 使用 if/else 进行分支
- 使用 while/do 进行循环
- 使用 for 进行循环
- 处理异常

Much, if not all, of the power of a programming language derives from its capability to branch based according to particular criteria and values in various ways, also known as control flow expressions. Like its sister languages on the .NET platform, F# has a wide range of powerful control flow constructs, including one whose power is such that it merits its own chapter, pattern-matching, discussed in Chapter 6.

编程语言的很大（如果不是全部）力量源于其根据特定条件和值以各种方式进行分支的能力，也称为控制流表达式。与 .NET 平台上的其姐妹语言一样，F# 拥有广泛的强大控制流结构，包括一种功能强大到值得单独成章的结构，即模式匹配，将在第 6 章中讨论。

### BASIC DECISIONS: IF

### 基本决策：IF

The simplest control flow construct to understand and come to know, of course, is the simple branching construct based on a single Boolean decision criteria: the if construct:

当然，最容易理解和掌握的控制流结构是基于单个布尔决策条件的简单分支结构：if 结构：

```
let x = 12
if x = 12 then
    System.Console.WriteLine("Yes, x is 12")
```

The then keyword is mandatory, indicating the end of the criteria test and the start of the body of the code to execute in the case when the test passes true. For this reason, parentheses are unnecessary around the criteria test.

then 关键字是强制性的，表示条件测试的结束以及在测试通过为 true 时要执行的代码体的开始。因此，条件测试周围不需要括号。

Also, similar to C# refuses to allow anything other than a Boolean expression to be used in the comparison clause of its if statement, F# refuses to automatically convert non-bool values into bool values, so the following refuses to compile:

此外，类似于 C# 拒绝允许除布尔表达式以外的任何内容用于其 if 语句的比较子句，F# 拒绝自动将非布尔值转换为布尔值，因此以下代码拒绝编译：

```
let x = 12
if x then
    System.Console.WriteLine("Yep, x")
```

The issue here isn't one of trying to prevent programmers from accidentally performing an assignment (as was the case in C/C++ years ago), but that the F# language refuses to perform implicit primitive type conversions. The solution, therefore, is to always make sure the test criterion is a Boolean one, by adding a <= null or <> 0 as the case requires.

这里的问题不是试图防止程序员意外执行赋值（多年前 C/C++ 中的情况），而是 F# 语言拒绝执行隐式原始类型转换。因此，解决方案是始终确保测试条件是布尔条件，根据需要添加 <= null 或 <> 0。

Also, F# uses the mathematical (= single-equals) operator to do relational/equality comparisons, and <> to do inequality comparisons, as opposed to the C-family traditional == and !=. This is common practice in functional languages, largely because functional languages (including F#) don't use = for assignment.

此外，F# 使用数学（= 单等号）运算符进行关系/相等比较，并使用 <> 进行不等式比较，而不是 C 系列语言传统的 == 和 !=。这是函数式语言中的常见做法，很大程度上是因为函数式语言（包括 F#）不使用 = 进行赋值。

For those cases where either/or kinds of decision making needs to be done, if/then also supports an else clause, like this:

对于需要进行非此即彼决策的情况，if/then 还支持 else 子句，如下所示：

```
let x = 12
if x = 12 then
    System.Console.WriteLine("Yes, x is 12")
else
    System.Console.WriteLine("Nope, it's not 12")
```

Again, as discussed in Chapter 2, the code blocks corresponding to the if/then and else clauses are defined by their indentation from the previous lines, regardless of the actual number of spaces from the left margin. As a result, else must always appear on a separate line from the end of the if/then code block in front of it. But, this also means that there is no dangling else problem as seen in other languages — the else block is associated with the if/then block that starts at the same level of indentation.

同样，如第 2 章中所讨论，if/then 和 else 子句对应的代码块由其从前一行的缩进定义，无论左边距的实际空格数量如何。因此，else 必须始终出现在其前面的 if/then 代码块末尾的单独行上。但这也意味着没有其他语言中常见的悬空 else 问题——else 块与起始缩进级别相同的 if/then 块相关联。

In some scenarios, a particular decision may not be binary in nature, but trinary or quadrinary, testing multiple conditions before ultimately yielding a final value; in F#, these can be made all part of one if/then construct by using the elif keyword to perform another conditional test and (possible) block of code to execute:

在某些场景中，特定决策可能不是二元性质的，而是三元或四元，在最终产生最终值之前测试多个条件；在 F# 中，可以使用 elif 关键字将这些全部作为一个 if/then 结构的一部分，以执行另一个条件测试和（可能的）要执行的代码块：

```
let x = 12
if x = 12 then
    System.Console.WriteLine("Yes, x is 12")
elif x = 24 then
    System.Console.WriteLine("Well, now x is 24")
else
    System.Console.WriteLine("I have no clue what x is")
```

Any number of elif clauses can be defined, and the else clause is not required, regardless of however many elif clauses there might be.

可以定义任意数量的 elif 子句，无论可能有多少个 elif 子句，else 子句都不是必需的。

As discussed in Chapter 1, as with most functional languages, in F# most language constructs are not statements but expressions, which yield values, and this is true of the if/then as well. This means that the preceding could be rewritten to the arguably more readable form:

如第 1 章所讨论，与大多数函数式语言一样，在 F# 中大多数语言结构不是语句而是表达式，它们产生值，if/then 也是如此。这意味着前面的内容可以重写为可以说更易读的形式：

```
let x = 12
let msg = if x = 12 then "Yes, x is 12" else "Nope, not 12"
System.Console.WriteLine(msg)
```

In this respect, C# developers will recognize that if/then/else is actually more like the ternary operator from C# (the so-called ?: operator) than the traditional if/else from that language. In the preceding example, the expression result from the then clause is used as the value for the entire if/then/else expression if x is 12; and if not, then the expression result from the else

在这方面，C# 开发人员会认识到 if/then/else 实际上更像 C# 中的三元运算符（所谓的 ?: 运算符），而不是该语言中的传统 if/else。在前面的示例中，如果 x 为 12，则 then 子句的表达式结果用作整个 if/then/else 表达式的值；如果不是，则来自 else 的表达式结果



子句被使用。（这也适用于 if/then/elif/else 结构，无论使用了多少个 elif 子句。）

这会带来更深层的影响，起初可能会让 C# 开发者感到困惑。因为整个 if/then/else 会产生一个值，这意味着表达式的两边（或者在 if/then/elif/else 的情况下，所有边）必须产生同一种类型的值，这意味着以下代码无法编译：

```
let x = 12
let mag = if x = 12 then "Yes" else false
System.Console.WriteLine(mag)
```

这会导致编译失败，指向表达式中的 false 部分，并说：“此表达式的类型为 bool，但此处与 string 类型一起使用。”起初这可能会令人困惑；F# 编译器指出表达式 false 的类型为 bool（这显而易见），这明显与由其前面的 if/then 子句确立的预期返回类型 string 相冲突。

起初，认为 if/then 会返回一个值可能显得奇怪，尤其是考虑到前面的示例中没有返回明显的值。意识到 F# 的 if/then 始终返回一个值可能会有所帮助，即使该值是函数值 ()，也称为 unit。在 F# 交互式中执行前面的示例有助于加深这一印象：

```
C:\Projects\Publications\Books\ProF#\ fsi.exe
Microsoft F# Interactive, (c) Microsoft Corporation, All Rights Reserved
F# Version 1.9.6.2, compiling for .NET Framework Version v2.0.50727
Please send bug reports to fsbugs@microsoft.com
For help type #help;;
> let x = 12;;
val x : int
> if x = 12 then System.Console.WriteLine("Yep, 12")
> else System.Console.WriteLine("Nope, something else");;
Yep, 12
val it : unit = ()
>
```

F# 交互式控制台在执行 if/then/else 表达式后，会打印该表达式的结果，即 ()，类型为 unit。（请记住，来自第 3 章，unit 和 () 大致相当于 C# 的 null-and-void 或 Visual Basic 的 Nothing-and-Nil。）

## 循环：WHILE/DO

分支决策提供了一种流程控制形式，而其明显的扩展是分支到先前执行点的控制流程样式，也称为循环。F# 支持多种不同的循环结构，最简单的是 while 结构，只要布尔条件保持为真，它就会执行一段代码块：

```
while (System.DateTime.Now.Minute <> 0) do
    System.Console.WriteLine("Not yet the top of the hour...")
```

在这种情况下，只要当前时间仍为 0 分之后的任意分钟数，布尔条件就保持为真，循环体就会执行。同样，与前面的 `if` 结构一样，定义 while 循环体的代码块需从左边距缩进若干空格。同样，与 `if/then` 条件一样，`while` 测试的条件必须明确为布尔表达式。

与 `if/then/else` 结构不同，`while` 是一条语句，因此不产生任何值。出于这一（以及其他）原因，在偏向函数式的代码中，while 不太受青睐，取而代之的是对函数的递归，如第 13 章所讨论。

## 循环：FOR

同样，正如 `while/do` 可以根据每次执行代码块前的布尔条件值反复执行代码块一样，`for` 结构可用于执行一段代码，该代码基于一个在每次循环中以某种方式递增的变量，并且在每次进入代码块时都会针对布尔条件进行测试：

```
for i = 1 to System.DateTime.Now.Hour do
    System.Console.Write("Cuckoo! ")
```

请注意，`for` 表达式在第 16 章讨论序列类型时会变得强大得多（因此也将再次被提及）。前面形式的 `for` 表达式在 F# 语言定义中被称为 *简单 for 表达式*，只能与整数绑定一起使用（如前面示例中的 `i`）；任何在简单 for 表达式中尝试使用其他类型的原始类型或非原始类型的行为都会导致错误。

此外，简单 for 表达式还有一种额外形式，执行递减操作而不是递增：

```
for i = 10 downto 1 do
    System.Console.WriteLine("i = {0}*, i")
```

官方而言，`downto` 语法仅为了 OCaml 向后兼容而受支持，但短期内从语言中移除的迹象并不明显。

简单 for 表达式是语句而非表达式，因此不产生任何结果值。（然而，第 16 章讨论的更通用、更强大的序列 `for` 结构可以产生值，使用略有不同的语法。）同样，与 `while` 一样，在更偏向函数式的代码中，简单 for 表达式会被一种更函数式的风格所取代，这也在第 14 章中讨论。

## 异常

在 .NET 平台上，异常表示一种表示和处理失败的通用方式，而 `F#` 语言（请原谅这个双关语）也不例外。`F#` 可以抛出异常、捕获抛出的异常，并定义新的异常类型。

在 `F#` 中处理异常的方式与 .NET 生态系统其他部分大致相同。定义了一个 *受保护块*，之所以如此命名，是因为它将由一组异常捕获子句（由 `with` 关键字给出）或一个一般子句（由 `finally` 关键字给出）保护，无论受保护块以何种方式退出（无论是异常还是常规方式），该子句都会执行。请注意，这会让 C# 开发者感到惊讶的是，F# 不支持两者兼备——F# 语言中没有 try...with...finally 结构。

### try...with

在 try...with 和 try...finally 两种形式中，try 关键字开始（缩进的）受保护块，with 关键字设置各种子句，如果抛出异常，异常实例将与这些子句进行比较，以确定应执行哪个子句作为异常处理机制：

![](img/1a8325e3442402ea66a50047eacf6e46_58_0.png)

```
let results =
    try
        let req = System.Net.WebRequest.Create(
            "Not a legitimate URL")
        let resp = req.GetResponse()
        let stream = resp.GetResponseStream()
        let reader = new System.IO.StreamReader(stream)
        let html = reader.ReadToEnd()
        html
    with
        | :? System.UriFormatException ->
            "You gave a bad URL"
        | :? System.Net.WebException as ex ->
            "Some other exception: " + ex.Message
        | ex -> "We got an exception: " + ex.Message
results
```

代码片段 FlowControl.fs

这个特定示例尝试下载并返回对 URL 的 HTTP 请求结果，但由于给定的 URL 不是合法 URL，System.Net.WebRequest 类将抛出异常。抛出的异常实例将与 with 部分中的三个子句进行比较，第一个匹配项（按从上到下的顺序）将执行子句的主体，即 -> 语法右侧的内容。

with 部分的不同可能性由竖线 (|) 字符分隔，这种方式故意让人联想到模式匹配（在第 6 章中描述）。这是一种有限形式的模式匹配，此处使用的模式在语言的两部分中将保持一致。

with 部分中的前两个子句（也称为“规则”子句）是类型模式，本质上是将异常与 : ? 符号右侧给出的类型进行测试，方式与 C# 或 Visual Basic 相同。如果异常是该给定类型（或派生类型），则匹配已触发，并执行 -> 右侧的内容。请注意，在第一种形式中，异常实例本身不需要或不可用；要使实例可用（例如，为了从异常实例内部获取信息，如其 Message 属性），必须在 as 子句中为其命名。

第三个子句匹配任何异常，并将异常实例绑定到给定的名称（在此例中为 ex），以便在 -> 主体的右侧使用。该命名值将是 System.Exception 类型，因此其所有成员都可用。





此外，第四种子句类型是通配符模式，用于不需要异常实例且 F# 程序员希望有“捕获-all”情况的场景。通配符模式由 _ 字符给出。

请注意，如前例所示，try...with 构造是一个表达式，因此会产生一个值。这意味着，与前面描述的 if 构造类似，try...with 的各个“分支”都必须产生类型兼容的值；在前面的例子中，try 块的主体和每个 with 子句都返回一个字符串（然后作为整个表达式的结果返回）。

## try...finally

try...finally 异常处理形式与 try...with 类似，区别在于 finally 子句未指定异常实例，因为无论受保护块如何退出，它都会执行。请注意，与其姐妹语言 C# 类似，如果从受保护块内抛出异常，finally 子句不会处理该异常，而只是执行，然后允许异常继续向上传播到调用栈。

```
let results =
    try
        12 / 0
    finally
        System.Console.WriteLine("In finally block")
```

同样，与 try...with 形式一样，try...finally 形式是一个表达式，意味着它会产生返回值；但是，因为 finally 子句本身不是实际结果，而只是提供清理的一种方式，从 finally 子句“返回”值不会对代码产生任何影响。换句话说，前面示例的这个版本

```
let results =
    try
        12 / 0
    finally
        System.Console.WriteLine("In finally block")
        5
```

不会产生值 5，但仍会将异常传播到更高的栈帧，因为异常尚未被捕获。

还可以使用 rethrow 重新抛出在 catch 块中抛出并捕获的异常。

与所有 .NET 语言一样，重新抛出异常会导致运行时立即开始在当前栈帧之上查找 catch 处理程序——抛出的异常和重新抛出的异常之间没有区别。

## 引发和抛出异常

在 F# 中引发异常是通过 raise 完成的，如下所示：

```
try
    raise (new System.Exception("I don't wanna!"))
finally
    System.Console.WriteLine("In finally block")
```

在 F# 中引发异常的行为实际上与在 C# 中使用 `throw` 或在 Visual Basic 中使用 `Throw` 相同，即构造一个 `exception` 实例（捕获当时线程堆栈的快照），并立即开始退出栈帧以查找合适的异常处理程序。

## 定义新异常类型

尽管 .NET 异常类型的全部范围都可供 F# 程序员引发，但一般来说，抛出一个不特定于该库的异常类型被视为不良做法；换句话说，在设计新组件时，F# 程序员应小心定义特定于该组件的异常类型，以便捕获异常的程序员可以区分不同组件抛出的异常并相应处理。

F# 提供了两种定义新异常类型的机制：一种与其余 .NET 生态系统提供最大兼容性，另一种只需微小工作量。第一种是以类似 C# 或 Visual Basic 的方式定义新类类型，在第 8 章中有更详细讨论：只需创建一个直接或间接从 System.Exception 派生的新类。

第二种涉及 F# `exception` 关键字，在最简单的情况下，定义一个继承自 F# 基异常类 `exn` 的异常类型：

```
exception MyException
```

以这种方式定义的 `MyException` 类型定义了一个新的 .NET 类类型，如果用 C# 编写，则如下所示：

```
public class MyExceptionException : Exception
{
    public MyExceptionException() { ... }
    public int CompareTo(Exception ex) { ... }
    public int CompareTo(object o) { ... }
    public bool Equals(Exception ex) { ... }
    public bool Equals(object o) { ... }
    public int GetHashCode() { ... }
    public int GetStructuralHashCode() { ... }
}
```

请注意类名——F# 编译器已悄悄将后缀 `Exception` 追加到在 F# 中定义的异常类型名称，因为这是 .NET 约定，所有异常类型名称都应如此命名。在 F# 内部，这没有影响，但从其他语言调用 F# 代码时，需要考虑这一点。

### 摘要

F# 的控制处理原语大部分与其他语言的控制原语相同，区别在于函数（在第 13 节中描述）通常会介入，接管 C# 和 Visual Basic 程序员习惯使用其他语言构造来处理的某些流程控制行为。例如，大部分命令式循环（while/do 和简单的 `for` 表达式）将改为使用递归和模式匹配来编写。F# 中的大部分流程控制构造可以完全使用模式匹配构造来重写，如在第 6 节中更详细讨论。

## 复合类型

### 本章内容

- 理解选项类型
- 使用元组
- 使用数组、列表和序列
- 创建和使用映射和集合

与许多其他 .NET 语言一样，F# 不仅提供一组用于描述数据基本原子（字符串、整数等）的原始类型，还提供一组用于将这些原子聚合为更大结构的类型。这些 _复合类型_ 也内置于语言中，在某些情况下直接镜像 .NET 基类库或 CLR 中的功能。

在许多情况下，F# 开发者会发现，这些复合类型可以用于其他语言开发者通常需要创建完整类类型的场景。例如，与许多函数式语言一样，F# 开发者可以发现，一组函数加上一个元组类型实例或列表实例就足以模拟问题领域，而无需创建独立类来表示数据。F# 库的大部分正是以这种方式构建的，封装在模块中（有关词法作用域，请参见第 11 章）。

### 选项类型

最容易理解的复合类型是 _选项类型_，它本质上是一种或/或类型，在某些方面类似于布尔数据类型，但目的和用途完全不同。

选项与布尔值类似，因为给定选项只有两个可接受值：_None_，表示没有值；_Some_，表示有值。如上述描述所容易推断，选项被用作对象导向语言传统上用于区分“无”和“有”的 null 检查的替代方案：

```
let nothing : string option = None
let something : string option = Some("Ted Neward")
System.Console.WriteLine("nothing = {0}", nothing)
System.Console.WriteLine("something = {0}", something.Value)
```

如这里所示，选项与另一种类型绑定，即作为 Some 值一部分“携带”的实际类型，在此例中为字符串。（Option 类型是泛型类型，.NET 开发者应该很熟悉，F# 中的泛型在第 10 章讨论。）F# 允许我们用两种不同方式指定选项类型：一种使用 T option 语法（如这里所示），另一种使用更类似 .NET/BCL 的语法，这对 C# 开发者来说可能更熟悉：

```
let nothing : Option<string> = None
let something : Option<string> = Some("Ted Neward")
System.Console.WriteLine("nothing = {0}", nothing)
System.Console.WriteLine("something = {0}", something.Value)
```

需要注意的是，这两种语法完全等价，生成完全相同的 IL；前者受函数式语言程序员青睐，但后者对面向对象开发者可能更舒适，直到函数式风格变得更直观。（我们在本章后面查看列表声明时会看到类似的语法。）

选项类型旨在作为一种简单类型，用于区分（如其名称所示）“一些”数据和“无”数据。从实际角度看，Option 充当一种措施，避免开发者需要担心 null 对象值，以及在忘记在解引用可能为 null 的值之前测试 null 时不可避免地抛出 NullReferenceException。因为 None 与其他任何对象一样是一个对象实例，“None 完全可以作为比较和方法调用的目标：

```
let possibleValue =
    if (System.DateTime.Now.Millisecond % 2) = 0 then
        None
    else
        Some("Have a happy day!")
    if possibleValue.IsSome then
        System.Console.WriteLine("Ah, we got a good value. Good!")
        System.Console.WriteLine(possibleValue.Value)
```

这使得使用 Option 远优于使用 null，并在很大程度上消除了运行时抛出异常的一个重要来源。（将此视为一条规范性建议：将 Option 优先于 null 作为指示缺少数据或响应的返回类型。）

如前面的代码所示，测试选项值的 Some-ness 可以有几种不同的方法。Option 类型上直接定义了几个属性，例如已经显示的 IsSome 属性，如果底层 Option 是某个值的 Some，则返回 true，就像 IsNone 在底层 Option 实例设置为 None 时返回 true 一样。访问 Some 的值是通过 Value 属性完成的，但需要注意的是，对于 None，Value 将返回 null，因此仅在 IsSome 为 true 时才访问它。

从技术上讲，这并不正确——None 值在底层实际上是 null（出于优化原因），但许多 F# API 专门编写为静默处理 null-ness。这赋予了 None 是“真实”对象值的概念。





以下任何代码在调用时都会抛出异常，因此粗心使用 `None` 仍可能创建 `NullReferenceExceptions`:

```fsharp
let nothing : string option = None
if nothing.Equals(None) then
    System.Console.WriteLine("None.Equals(None)*")
System.Console.WriteLine(nothing.GetHashCode())
System.Console.WriteLine(nothing.ToString())
```

F# 出于效率和性能原因这样做，因此尽管编译器试图让 `None` 看起来像是一个合法的值，但在试图过度探究内部机制时要小心。大多数情况下，使用 `IsSome`（或依赖下面描述的函数）是测试 `Some`-ness 或 `None`-ness 的首选方法。

## Option 函数

F# 在 `Option` 模块中提供了一组函数，这些函数也可用于访问 `Option` 类型的成员，并相较于直接使用属性提供了一些增强功能。例如，`Option.iter` 是一个方法，它会针对 `Option` 实例执行传入的函数，但仅当该 `Option` 实例是 `Some` 而非 `None` 时才执行（否则不执行任何操作）：

```fsharp
let possibleValue =
    if (System.DateTime.Now.Millisecond % 2) = 0 then
        None
    else
        Some("Have a happy day!")
Option.iter (fun o -> System.Console.WriteLine(o.ToString()))
    possibleValue
```

| NAME | EFFECT |
| :--- | :--- |
| bind fn o | 对 `Option` 实例 `o` 执行函数 `fn`，返回一个值，但仅当 `o` 是 `Some` 时才执行 |
| count o | 如果 `o` 是 `None` 则返回 `0`，如果 `o` 是 `Some` 则返回 `1` |
| exists fn o | 对 `Option` 实例 `o` 执行函数 `fn`，返回 true 或 false，但仅当 `o` 是 `Some` 时才执行 |
| forall fn o | 对 `Option` 实例 `o` 执行函数 `fn`，将 `o.Value` 传入 `fn`，并期望返回 true 或 false，但仅当 `o` 是 `Some` 时才执行 |
| get o | 返回 option 中的值（如果 `o` 是 `Some`），否则抛出异常（如果 `o` 是 `None`） |
| iter fn o | 对 `Option` 实例 `o` 执行函数 `fn`，将 `o.Value` 传入 `fn`，但仅当 `o` 是 `Some` 时才执行 |
| isNone o | 如果 `o` 是 `None` 则返回 true，如果 `o` 是 `Some` 则返回 false |
| `isSome o` | 如果 `o` 是 None 则返回 false，如果 `o` 是 Some 则返回 true |
| `toArray o` | 将 `Option` 实例 `o` 转换为大小为 0 或 1 的数组，具体取决于 `o` 是 `Some` 还是 `None` |
| `toList o` | 将 `Option` 实例 `o` 转换为长度为 0 或 1 的列表，具体取决于 `o` 是 `Some` 还是 `None` |

细心的读者会注意到，这些方法中的许多在集合类上更有意义，且 `Option` API 的大部分设计都围绕这样一个概念：`Option` 是一个单槽集合。这也使得在使用其他复合类型（如 `Lists` 或 `Arrays`）时拥有一致的 API。

## 元组

元组将两个或多个未命名的值分组为一个有序的值集合，该集合被描述为单个值：

```fsharp
let myName = ("Ted", "Neward")
let myDescription = ("Ted", "Neward", 38, 98053)
```

元组由括号内的逗号分隔值描述，因此在前面的代码片段中，列出的两个元组分别为 `string` 和 `string` 类型，以及 `string`、`string`、`int` 和 `int` 类型，或者更准确地说，在 F# 语法中为 `(string * string)` 和 `(string * string * int * int)`。这是两个独立且唯一的类型，即使它们没有被赋予正式名称，因此任何尝试在期望 `(string * string * int * int)` 的地方使用 `(string * string)` 都会失败。

任何类型列表（无论数量还是顺序）与另一个元组等价的元组都被视为相同类型。因此，在以下示例中：

```fsharp
let myName = ("Ted", "Neward")
let herName = ("Sarah", "Michelle", "Gellar")
```

两个值 `myName` 和 `herName` 属于完全不同的类型，因此不兼容，而在：

```fsharp
let myName = ("Ted", "Neward")
let cityState = ("Phoenix", "AZ")
```

值 `myName` 和 `cityState` 尽管代表明显不同的预期值，但都是 `(string * string)`，因此类型等价。从正式角度讲，这种等价性称为 *结构等价*，意味着这两个值在内容上是相等的，即使它们可能或不可能是相同的类型。* 因此，当运行以下代码时：

* 事实上，这并非该术语的精确定义，但在此讨论中已足够。

```fsharp
System.Console.WriteLine("myName = herName? {0}",
    myName.GetType().Equals(herName.GetType()))
System.Console.WriteLine("myName = cityState? {0}",
    myName.GetType().Equals(cityState.GetType()))
```

打印出的结果值将为 False 和 True。

访问元组内部的单个值通常有三种方法。首先，F# 库提供了函数（`fst` 和 `snd`）用于从元组中返回单个元素。其次，可以使用模式匹配从元组中提取元素（将在第 6 章中描述），或者第三，可以根据元组内部的值绑定一组新的单个值。

第一种方法使用 F# 库函数 `fst` 和 `snd`（“first”和“second”）从元组值中提取第一个或第二个元素：

```fsharp
let me = ("Ted", "Neward")
let firstName = fst me
let lastName = snd me
System.Console.WriteLine("Hello, {0} {1}", firstName, lastName)
```

每个函数仅返回该特定元素，且 `fst` 和 `snd` 函数的限制要求元组必须是一对（2 元素元组）。出于此原因，任何三元组（3 元素元组）或包含更多元素的元组都无法通过此方法访问。

第三种方法使用新值从元组中提取元素，如下所示：

```fsharp
let me = ("Ted", "Neward", 38, "Redmond", "WA")
let (firstName, lastName, age, city, state) = me
System.Console.WriteLine("Hello, {0} {1}", firstName, lastName)
```

这实际上是模式匹配的简写形式（将在第 6 章中讨论），因此使用通配符 (_) 来忽略元组中的某些元素也可行：

```fsharp
let me = ("Ted", "Neward", 38, "Redmond", "WA")
let (firstName, _, _, city, _) = me
System.Console.WriteLine("Hello, {0}, how's {1}",
    firstName, city)
```

请注意，可以使用任何类型的名称绑定，因此如果我们有一个数组（有关需要单独提取值的元组数组的更多信息，请参见下一节），我们可以再次使用 `for` 来实现：

```fsharp
let people = [|
    ("Ted", "Neward", 38, "Redmond", "WA")
    ("Katie", "Ellison", 30, "Seattle", "WA")
    ("Mark", "Richards", 45, "Boston", "MA")
    ("Rachel", "Reese", 27, "Phoenix", "AZ")
    ("Ken", "Sipe", 43, "St Louis", "MO")
    ("Naomi", "Willson", 35, "Seattle", "WA")
|]
```

```fsharp
for (firstName, lastName, _, _, _) in people do
    System.Console.WriteLine("{0} {1}", firstName, lastName)
```

与其他 .NET 语言倾向于使用自定义值类型（即继承自 System.ValueType 的类型，在 C# 中也称为 struct，在 Visual Basic 中称为 Structure）不同，F# 鼓励使用元组。请注意，在 F# 中仍然可以创建新类型（详情见第 7 章），但这应仅限于需要创建新的“原始类型”的特定情况，而不仅仅是创建“值的束”，后者是元组类型的领域。

## 数组

如大多数 .NET 开发者所知，数组是在内存中按顺序布置的同质集合，提供快速随机访问功能。然而，由于对象数组只是对可变对象引用的数组，因此在函数式编程中不鼓励使用数组作为构造。作为 CLR 平台的正式成员，F# 语言为数组提供了一套完整的功能，与列表和其他集合类型的功能类似，但除了与底层 CLR 平台及用其他语言编写的程序集进行互操作性之外，F# 代码“在野外”很少使用它。对于新的 F# 程序员，一般建议是使用列表（见下一节）而不是数组。

### 数组构造

最容易理解的数组是空数组，由一对空的数组括号表示：

```fsharp
let emptyArray = [| |]
```

数组也可以通过用分号分隔值来初始化内容，如下所示：

```fsharp
let arrayOfIntegers = [| 1; 2; 3; 4; |]
```

或者通过将内容分到各自的行上：

```fsharp
let arrayOfStrings = [|
    "Fred"
    "Wilma"
    "Barney"
    "Betty"
|]
```

两种样式效果同样好，选择主要取决于哪一种对相关开发人员来说更清晰。

如果数组要包含相同的值，可以使用 Array 模块中的 create 函数来构造数组：

```fsharp
let arrayOfZeroes = Array.create 10 0
let arrayOfTeds = Array.create 10 "Ted"
```

Array.create 函数以初始大小和初始值作为参数，并相应地构造数组。

数组也可以通过范围表达式初始化，即向语言提供起始值和结束值，它会推断其余内容，用起始值、结束值和中间内容初始化列表：

```fsharp
let arrayOfIntegers = [| 1 .. 10 |] // [| 1; 2; 3; ... 10 |]
```





范围表达式还可以带有一个“步长”，即一个增量值，只要产生的值小于或等于结束值，就会将其反复添加到起始值上：

```
let arrayOfEvenIntegers = [ 0 .. 2 .. 10 ]
// [ 0; 2; 4; ...; 10; ]
```

步长可以是任何数值步长，范围表达式也可以支持浮点值：

```
let arrayOfFloatsToTen = [ 0.0 .. 0.5 .. 10.0 ]
```

> 请注意，在此版本中，F# 将继续支持浮点范围表达式，但会生成一个警告，因为语言设计师保留在以后版本中删除该功能的权利。

对于那些范围表达式的“步长”形式不足以创建所需数组的情况，例如创建 1 到 10 的平方数组（1、4、9、16 等等），你可以使用 `Array.create` 函数构建一个数组，然后使用循环结构用所需的平方值填充它：

```
let mutableArray = Array.create 10 0
for i in 0 to 9 do
    mutableArray.[i] <- i*i
```

请注意，在 F# 中，数组索引从 0 开始，正如上帝所意图的那样。

虽然这是一种“传统”的实现方式，但 F# 提供了一种更好的方法，即直接在数组初始化器中使用循环结构：

```
let arrayBuiltInList = [ for i in 1 .. 10 -> i * i ]
```

在这种情况下，我们使用“for ->”结构的第二种形式，即 *序列表达式*，将在本章后面关于序列的部分中描述。其净结果是循环实际上被“展开”到初始化器“内部”，每个结果都会创建一个新值并初始化到数组中。在此示例中，结果是一个 int 数组，大小为 10 个单元，包含 1、4、9、16 等等。

描述数组类型的 F# 语法与 `Option` 类似，是在类型描述符末尾追加“array”，因此 F# 中的整数数组描述为 `int array`。在某些场景中这可能很重要，例如必须显式描述数组类型时，比如构建对象数组：

```
let (arrayOfObjects : obj array) = []
    (1 :> obj)
    ("two" :> obj)
    (3.0 :> obj)
]
```

在此示例中，不仅数组本身需要显式描述为 `obj array`（其中 `obj` 是 F# 中 `System.Object` 的同义词），各个元素也必须显式上转换为 `obj` 类型。

## 数组访问

访问数组的成员，如前面在讨论通过循环列表来初始化其成员时所示，是通过数组上的 [] 方法完成的：

```
let people = [|
    ("Ted", "Neward", 38, "Redmond", "WA")
    ("Mark", "Richards", 45, "Boston", "MA")
    ("Rachel", "Appel", 27, "Pittsburgh", "PA")
    ("Neal", "Ford", 43, "Atlanta", "GA")
    ("Maeem", "Wilson", 35, "Seattle", "WA")
|]
let thirdPerson = people.[2]
```

请注意，此处用法中的“点”是必需的——F# 语言希望保持一致性，因此将 [] 视为方法调用，以使其与其他可访问的方法（例如从 System.Array 继承的方法）保持一致。（幸运的是，F# 编译器会对此表达式“做正确的事”，在发出字节码时将其转换为单操作码表达式，因此这样做不会损失性能。）

修改数组内容就像将访问表达式放在赋值运算符左侧一样简单：

```
// Happy Birthday, Mark!
people.[2] <- ("Mark", "Richards", 46, "Boston", "MA")
```

与在 .NET 平台上使用数组的任何情况一样，这通过存储对对象的新引用来修改数组，对原先引用的对象没有影响。

## 数组函数

Array 模块提供了大量可操作数组的方法，并为数组提供了比 BCL 提供的更丰富的功能集。使用它们通常只需提供要操作的数组实例以及操作所需的任何参数（例如要应用于数组每个元素的函数）。例如，要遍历数组并显示其内容，C# 或 Visual Basic 程序员可能会想手动编写迭代循环：

```
let array = Array.create 10 0
for i = 0 to array.Length - 1 do
    System.Console.WriteLine(array.[i])
```

这样做要求开发人员使用整数索引从数组中提取元素，在某些情况下可能会很别扭。与 C# 和 Visual Basic 一样，F# 允许一种 for 形式来在内部处理迭代细节，并简单地将元素提供给循环体进行处理：

```
for p in array do
    System.Console.WriteLine(p)
```

然而，函数式程序员发现更简单的做法是将一个（通常是匿名）函数直接传递给 Array.iter 函数，该函数包含“操作”代码（在此示例中为循环体），Array.iter 函数遍历数组，提取当前元素，并将其传递给“操作”函数进行处理：

```
Array.iter (fun it -> System.Console.WriteLine(it.ToString()))
array
```

对传统的面向对象开发人员来说，一开始这样做可能看起来很奇怪，但实际上这会创造更多可重用性和更易扩展的机会。要理解原因，请想象数组很大，包含数千个元素。以串行方式遍历每个元素会带来巨大的性能损失，特别是当每个元素独立处理，因此可以在其自己的线程上处理时（取决于底层硬件、CPU 核心）。但是编写启动线程（或从系统线程池借用线程）的代码可能很别扭且难以调试，当然也不是我们想要编写两次的东西。

幸运的是，如果将并行迭代代码编写一次并放入模块中的函数中（也许将其命名为 `Parallel.Array`），我们可以修改前面的示例以利用它，从而得到一个（虚构的）示例：

```
Parallel.Array.iter
(fun it -> System.Console.WriteLine(it.ToString()))
array
```

这是一种强大的可重用性形式，并在 .NET 4 中使用 Array.Parallel 支持。

接下来给出了 Array 模块提供的一些函数，大致按类别分组。

## 数组元函数

这些函数（大致上）操作数组本身，而不是数组中的单个元素，用于创建新数组、连接两个数组等操作。这些在 F# 文档中有记录，请参阅该文档以获取更多详细信息。

| append ar1 ar2 | 创建一个包含 ar1 和 ar2 元素的新数组（按该顺序） |
| :--- | :--- |
| average ar | 假设数组类型支持三个成员（+、DivideByInt 和 get_Zero），计算 ar 中元素的平均值 |
| averageBy fn ar | 假设数组类型支持三个成员（+、DivideByInt 和 get_Zero），通过对 ar 中的每个元素调用 Fn 来计算元素的平均值 |
| blit ar1 st1 ar2 st2 len | 从 ar1 的 st1 处读取 len 个元素并将其复制到 ar2 从 st2 处开始 |
| concat seq | 创建一个由给定数组序列 seq 的所有元素组成的数组 |
| copy src | 创建数组 src 的副本 |
| create sz init | 创建一个大小为 sz、初始值（和类型）为 init 的新数组 |
| empty<'t> | 返回给定类型 t 的空数组 |

（续）

| fill ar st len val | 从 `st` 开始，用 `len` 个 `val` 值填充数组 `ar` |
| :--- | :--- |
| get ar i | 返回数组 `ar` 中的第 `i` 个元素；与 `ar.[i]` 同义 |
| init sz gen | 创建一个大小为 `sz` 的数组，并使用 `gen` 函数计算初始内容 |
| isEmpty ar | 如果数组 `ar` 为空，则返回 true |
| length ar | 返回 `ar` 的长度；与 `ar.Length` 同义 |
| ofList lst | 将列表 `lst` 转换为数组 |
| ofSeq seq | 将序列 `seq` 转换为数组 |
| partition predFn ar | 将 `ar` 分割为两个数组（作为元组返回），分别包含 `predFn` 返回 true 和 false 的元素 |
| rev ar | 返回一个新数组，包含 `ar` 的内容，顺序相反 |
| set ar i val | 将 `ar` 中的第 `i` 个元素设置为 `val`；与 `ar.[i] <- val` 同义 |
| sub ar st len | 创建一个新数组，包含从 `ar` 的 `st` 处开始的 `len` 个元素的子范围 |
| toList ar | 将数组 `ar` 转换为列表 |
| toSeq ar | 将数组 `ar` 转换为序列 |
| unzip ap <br> unzip3 ap | 将对数组 `ap` 转换为两个（或三个）独立数组，作为元组返回 |
| zip ar1 ar2 <br> zip3 ar1 ar2 ar3 | 将 `ar1` 和 `ar2`（以及 `ar3`）的元素组合成一个对（或三元组）数组，其中 `ar1` 和 `ar2` 的第 0 个元素将配对，以此类推 |

## 数组应用操作

这些函数操作数组的内容，通常通过将函数作为参数并将其应用于数组中的每个元素来生成结果，结果可以是单个值或另一个数组。

| choose fn ar | 将 `fn` 应用于 `ar` 中的每个元素，如果 `fn` 对该元素返回 `Some (x)`，则将其包含在返回的数组中 |
| :--- | :--- |
| exists fn ar | 如果 `ar` 中的任何元素传递给 `fn` 后返回 true，则返回 true |
| filter fn ar | 返回一个数组，包含 `ar` 中那些传递给 `fn` 后使其返回 true 的元素 |
| find fn ar | 返回 `ar` 中第一个传递给 `fn` 后返回 true 的元素；如果 `ar` 中不存在这样的元素，则抛出异常 |





| Function | Description |
|---|---|
| findIndex fn ar | 返回 ar 中第一个传给 fn 后返回 true 的元素的索引；如果不存在这样的元素，则抛出异常 |
| fold fn s ar | 将 fn 应用于 ar 中的每个元素，将 s 与元素一起传入，允许 s 在所有调用中充当累加器；从 ar 的第 0 个元素开始 |
| foldBack fn s ar | 将 fn 应用于 ar 中的每个元素，将 s 与元素一起传入，允许 s 在所有调用中充当累加器；从 ar 的最后一个（第 n 个）元素开始 |
| forall fn ar | 如果 ar 中的所有元素传给 fn 后都返回 true，则返回 true |
| iter fn ar | 将 fn 应用于 ar 中的每个元素；fn 预期返回 unit |
| iteri fn ar | 将 fn 应用于 ar 中的每个元素；fn 接收元素及其索引，并预期返回 unit |
| map fn ar | 将 fn 应用于 ar 中的每个元素；fn 预期产生一个值，该值被放入数组并返回 |
| mapi fn ar | 将 fn 应用于 ar 中的每个元素；fn 接收元素及其索引，并预期产生一个值，该值被放入数组并返回 |
| reduce fn ar | 将 fn 应用于 ar 中的每个元素；fn 接收元素及其下一个元素，从第 0 个元素开始 |
| reduceBack fn ar | 将 fn 应用于 ar 中的每个元素；fn 接收元素及其前一个元素，从最后一个（第 n 个）元素开始 |
| try_find fn ar | 返回 ar 中第一个使 fn 返回 true 的元素，如果不存在这样的元素，则返回 None |
| try_findIndex fn ar | 返回 ar 中第一个使 fn 返回 true 的元素的索引，如果不存在这样的元素，则返回 None |
| try_findIndex fn ar | 返回 ar 中第一个使 fn 返回 true 的元素的索引，如果不存在这样的元素，则返回 None |

数组模块中还有一些其他函数，但其中许多只是这些函数的额外变体（例如 iter2，只是 iter 的一种形式，可以同时对两个数组操作），或者“内置”了要应用于每个元素的函数（例如 max 和 min 函数，它们的作用正如其名称所暗示的那样）。

## 列表

列表是单一类型的有序集合，与元组一样，构成函数式编程的主要支柱。在内部，列表只是链表，这意味着列表的构建和提取速度极快且空间高效。但是，列表中元素的随机访问将比数组慢得多；幸运的是，大多数函数式编程更偏好递归而非迭代，而递归非常适合一次从列表中提取一个元素进行处理。

### 列表构建

最容易理解的列表是空列表，由一对空括号表示：

```
let emptyList = []
```

不过，带有内容的列表要有趣得多，可以通过在括号中包含值（同样，全部为同一类型）来初始化，值之间用分号或回车符分隔：

```
let listOfIntegers = [ 1; 2; 3; 4; ]
let listOfStrings = [
    "Fred"
    "Wilma"
    "Barney"
    "Betty"
]
```

与数组一样，这两种列表样式同样有效——虽然前者更适合简短或易于初始化的列表，但后者在列表中的每个元素占用更多空间时很有用，无论是因为它需要伴随描述其内容的注释，还是因为每个元素的初始化需要超过几个字符的场景：

```
let listOfStrings = [
    *Fred*    // Flintstone
    *Wilma*   // Flintstone
    *Barney*  // Rubble
    *Betty*   // Rubble
]
```

与数组一样，列表也可以通过范围表达式初始化：

```
let listOfIntegersToTen = [ 1 .. 10 ]    // { 1; 2; 3; ... 10; }
let listOfEvenIntsToTen = [ 0 .. 2 .. 10 ]
// [ 0; 2; 4; ... 10; ]
let listOfFloatsToTen = [ 0.0 .. 0.5 .. 10.0 ]
```

还可以使用 ::（读作 "cons"）运算符将现有列表取出并向其前面追加新元素，该运算符左侧接受一个元素，右侧接受一个列表，并根据结果生成一个新列表：

```
let consedList = 1 :: 2 :: 3 :: 4 :: []
```

关于 consedList 有两点需要注意：首先，请注意最右侧的元素是空列表。这是因为 cons 运算符的最右侧参数必须是一个列表，否则操作将失败。这也引出了第二点，即 cons 运算符是右结合的，这意味着前面的代码，以更显式（且繁琐）的形式编写，看起来像

```
let consList = 1 :: (2 :: (3 :: (4 :: ([]))))
```

这说明在每种情况下，运算符右侧的项目都将是一个列表。请注意，这也意味着每个操作都会创建并返回一个新列表对象，直到最终创建的列表对象被绑定到 `consList`。在这方面，列表的行为与 .NET `System.String` 对象的行为类似，原因大多相同。

关注性能敏感代码的开发者可能会发现上一段令人不安。每个 `cons` 操作都需要将列表内容复制到新列表，然后再复制到下一个新列表，如此循环，这听起来像是可怕的努力浪费。

别担心。有两点使这种情况更容易接受。首先，列表是单链表，这意味着每个值都存储在其自己的节点中。其次，因为列表是不可变的，它们可以跨列表共享节点，从而降低“复制”列表的总成本。（值得注意的是，这种节点“共享”在可变列表中是不可能的，这强化了不可变数据结构的内在有用性，使得使用不可变列表通常比使用可变列表快得多。）

对于范围表达式的“步进”形式不足以创建所需列表的情况，例如创建 1 到 10 的平方列表（1、4、9、16 等等），你可以使用循环结构（来自第 4 章）来构建列表，类似于以下内容：

```
let mutable forBuiltList = []
for i = 1 to 10 do
    forBuiltList <- (i * i) :: forBuiltList
```

但这感觉非常别扭，原因有多种。首先，因为列表是不可变的，对 `forBuiltList` 进行连接只会产生一个新列表，而不会修改原始列表，因此需要在循环的每个步骤中将其捕获到可变局部变量中（使用 mutable 关键字，如第 8 章所述）。其次，因为 `forBuiltList` 现在是一个可变引用，任何开发者都可以在其初始构建后修改其内容，从而创建潜在的逻辑漏洞。

幸运的是，与数组一样，`F#` 语言允许在列表初始化器中使用序列表达式：

```
let forBuiltList = [ for i in 1 .. 10 -> i * i ]
```

与数组的情况一样，结果是一个包含 1 到 10 的值的平方的 `int` 列表。

> 如果你在阅读本书时认真地输入示例，你可能会注意到这两个列表并不完全相同。虽然它们都是包含 1 到 10 的平方的 `int` 列表，但第一个列表是从 10 开始递减的平方列表，而第二个列表是从 1 开始递增的列表。这是因为在第二种情况下，元素会自动追加到列表中，而在第一种情况下，它们是手动前置的。这只是强化了第二种语法是更优先使用的语法的想法，因为它更可能是开发者真正想要的。

对于开发者想要将两个列表合并在一起的情况，F# 提供了 @（连接）运算符，它接受列表并根据合并后的内容生成一个新列表：

```
let concatList = listOfIntegers @ listOfIntegers
// [ 1; 2; 3; 4; 1; 2; 3; 4; ]
```

在这些情况下，生成的列表都是单一类型的列表，无论是 int、string 还是元组类型（string * string * int * string * string）。

因为列表在 F# 代码中非常常见，语言提供了一种特定的类型语法来描述列表，即在列表元素类型后加上后缀“list”。因此，目前为止所见列表的各自类型将由 F# 描述为：

```
listOfIntegers : int list
listOfStrings : string list
listOfPeopleTuples : (string*string*int*string*string) list
listOfFloatsToTen : float list
consedList : int list
forBuiltList : int list
concatList : int list
```

在某些场景下，创建包含多种类型的列表会很有帮助（或必要），但尝试天真的方法会惨遭失败：

```
let notWorthyApproach = [ 1; "2"; 3.0; ]
```

这是因为编译器查看列表的第一个元素（一个 int），并假设列表的其余部分也应该是 int 值，而接下来的两个值显然不是。

对于要求“万能列表”的情况，F# 语言允许使用“对象列表”，尽管语法通常需要类型描述符来强制编译器将其视为对象列表：

```
let objectList : obj list = [
(1 :> obj)
("2" :> obj)
(3.0 :> obj)
]
```

这里需要“上转换”运算符，以便 F# 编译器将它们视为 obj 形式（而不是像自然情况那样假设它们是其声明类型的字面量——分别是 int、string 和 float），并且上转换周围的括号是将其全部视为一个表达式所必需的。（这里的别扭可以说是一个刻意的决定，因为 F# 更希望程序员找出与列表交互的更强类型化方式。）

### 列表访问

初始化后，可以使用多种方法访问列表的元素。

第一种方法是使用列表实例本身的 Head 和 Tail 属性，它们分别返回列表中的第一个对象和列表的其余部分（作为列表）：

```
let people = [
("Ted", "Neward", 38)
("Mark", "Richards", 45)
```





("Naomi", "Wilson", 38)
("Ken", "Sipe", 43)
]
let peopleHead = people.Head
System.Console.WriteLine(peopleHead)

对于单元素列表，Head 将返回该元素，而 Tail 将返回一个空列表。然而，与数组不同，列表不提供高效的随机访问操作——列表只能作为头部和尾部元素访问。但是，如果 .NET 开发者希望访问列表的第 n 个项目，可以通过 `List<>` 类上定义的 "Item" 索引器属性获得。不过，这样做有两个缺点。其一，由于列表是单向链表，访问距离列表头部越远的元素将越来越慢。其二，这样做可能会让阅读代码的人感到困惑，因为函数式语言传统上不支持对列表元素进行任意访问。因此，在使用前最好仔细考虑此方法及其性能影响。

The Head and Tail properties provide effectively the same result as the List module methods* head and tail, respectively:

```
let people = [
    ("Ted", "Neward", 38)
    ("Mark", "Richards", 45)
    ("Naomi", "Wilson", 38)
    ("Ken", "Sipe", 43)
]
let firstPerson = List.head people
System.Console.WriteLine(firstPerson)
```

F# 程序员应使用哪种风格在一定程度上取决于程序员的审美和舒适度。话虽如此，然而，寻求理解和掌握函数式风格的程序员将更倾向于使用 List 方法，因为这些方法可以部分应用；有关更多详细信息，请参见第 13 章。

与数组一样，列表也可以通过变量绑定来提取，但这种做法较少见且可能有风险；例如，以下代码可以编译和运行，但会生成一个警告，指出并未考虑所有可能的匹配。（这一点将在第 6 章中进一步讨论。）

```
let people = [
    ("Ted", "Neward", 38)
    ("Mark", "Richards", 45)
    ("Naomi", "Wilson", 38)
    ("Ken", "Sipe", 43)
]
let personOne :: rest = people
System.Console.WriteLine(personOne)
```

因此，这种形式使用较少，取而代之的是递归使用 `Head`/`List.head` 和 `Tail`/`List.tail`。

列表还可以使用 .[ ] 方法（IL 级别的 `Item` 属性）或 `List.nth` 函数来访问列表中的第 n 个项目，但在 F# 代码中很少这样做，因为每次此类访问

* 请注意，在早期版本的 F# 中，这些被称为 hd 和 tl，大量 F# 代码和示例仍将它们如此使用。

will require traversing the linked list from the beginning until the n-th item is found (O(n) performance). Given how trivially easy it is to convert between arrays and lists, using the toArray or toList functions found on each, in general it will be preferable to convert the list to an array to do random access.

## 列表方法

The List module (see Chapter 11 for details on modules and namespaces) provides a large number of functions for use with lists, even more than those provided for Array. As with the Array module functions, the List module functions frequently take a function as a parameter to apply to the various elements within the List, and many of the same functions appear in both modules under the same names and declarations so as to maintain consistency.

以下列出了一些 List 函数，大致按类别分组。

## 列表元函数

这些函数（与为 Array 模块列出的函数一样）操作列表本身，而不是其中的内容。通常，这些函数创建或复制列表，或对列表整体执行某些操作，这与 Array 部分中描述的函数的方式大致相同。这里有大量重复，因此熟悉操作在数组上如何工作的 F# 程序员已经知道操作在列表上将如何工作，反之亦然。

| Function | Description |
|---|---|
| append lst1 lst2 | 创建一个包含 lst1 和 lst2 元素的新列表（按该顺序） |
| concat seq | 创建一个由给定列表序列 seq 的所有元素组成的列表 |
| empty<'t> | 返回给定类型 t 的空列表 |
| head lst | 返回 lst 的头部（第一个元素）；与 lst.Head 同义；与 tl 不同，hd 始终返回单个对象，而不是列表 |
| init sz gen | 使用 gen 函数 sz 次来计算初始内容，创建大小为 sz 的列表 |
| isEmpty lst | 如果列表 lst 为空，则返回 true |
| length lst | 返回 lst 的长度；与 lst.Length 同义 |
| nth lst i | 返回列表 lst 中的第 i 个元素；与 lst.[i] 同义 |
| ofArray ar | 将数组 ar 转换为列表 |
| ofSeq seq | 将序列 seq 转换为列表 |
| partition predFn lst | 将 lst 拆分为两个列表（作为元组返回），分别包含 predFn 返回 true 和 false 的元素 |
| rev lst | 返回一个新列表，包含 lst 的内容，顺序相反 |
| tail lst | 返回 lst 的尾部（其余部分）；与 lst.Tail 同义；与 hd 不同，tl 始终返回一个列表，即使其长度为零或一个元素 |
| `toArray lst` | 将列表 lst 转换为数组 |
| `toSeq lst` | 将列表 lst 转换为序列 |
| `unzip lp`<br>`unzip3 lp` | 将对（或三元组）列表 lp 转换为两个（或三个）单独的列表，作为元组返回 |
| `zip lst1 lst2`<br>`zip3 lst1 lst2 lst3` | 将 lst1 和 lst2（和 lst3）的元素组合成对（或三元组）列表，其中 lst1 和 lst2（和 lst3）的第 0 个元素将配对（或三元组），以此类推 |

## 列表应用操作

这些函数作用于列表的内容，通常通过将一个函数作为参数，对每个元素调用一次，并将该元素作为参数传入（也称为将函数“应用”到每个元素），以产生结果，要么是单个值，要么是将所有结果分组到另一个列表中。

| Function | Description |
|---|---|
| `choose fn lst` | 将 fn 应用于 lst 中的每个元素，如果 fn 对该元素返回 Some(x)，则将其包含在返回的列表中 |
| `exists fn lst` | 如果 lst 中的任何元素传递给 fn 后返回 true，则返回 true |
| `filter fn lst` | 返回一个列表，由 lst 中传递给 fn 后使其返回 true 的元素组成 |
| `find fn lst` | 返回 lst 中传递给 fn 后返回 true 的第一个元素；如果 lst 中不存在这样的元素，则引发异常 |
| `findIndex fn lst` | 返回 lst 中传递给 fn 后返回 true 的第一个元素的索引；如果不存在这样的元素，则引发异常 |
| `first fn lst` | 将 fn 应用于 lst 中的每个元素，一旦 fn 为某个元素找到 Some(x) 即返回；如果未找到，则返回 None |
| `fold f s lst` | 将 fn 应用于 lst 中的每个元素，将 s 随元素一起传入，允许 s 在所有调用中充当累加器；从 lst 的第 0 个元素开始 |
| `foldBack f s lst` | 将 fn 应用于 lst 中的每个元素，将 s 随元素一起传入，允许 s 在所有调用中充当累加器；从 lst 的最后一个（第 n 个）元素开始 |
| `forall fn lst` | 如果 lst 中的所有元素传递给 fn 后都返回 true，则返回 true |
| `iter fn lst` | 将 fn 应用于 lst 中的每个元素；fn 预期返回 unit |
| `iteri fn lst` | 将 fn 应用于 lst 中的每个元素；fn 接收元素及其索引，并预期返回 unit |
| `map fn lst` | 将 fn 应用于 lst 中的每个元素；fn 预期产生一个值，该值被放入列表并返回 |
| `mapi fn lst` | 将 fn 应用于 lst 中的每个元素；fn 接收元素及其索引，并预期产生一个值，该值被放入列表并返回 |
| `map_concat fn lst` | 将 fn 应用于 lst 中的每个元素；fn 接收元素及其索引，并预期产生一个值，该值被放入列表并返回 |
| `reduce fn lst` | 将 fn 应用于 lst 中的每个元素；fn 接收元素及其下一个元素，从第 0 个元素开始 |
| `reduceBack fn lst` | 将 fn 应用于 lst 中的每个元素；fn 接收元素及其前一个元素，从最后一个（第 n 个）元素开始 |
| `tryFind fn lst` | 返回 lst 中 fn 返回 true 的第一个元素，如果不存在这样的元素，则返回 None |
| `tryFindIndex fn lst` | 返回 lst 中 fn 返回 true 的第一个元素的索引，如果不存在这样的元素，则返回 None |

List 模块中还有一些其他函数，但其中许多只是这些函数的变体（例如 iter2 只是一种可以同时对两个列表操作的 iter 形式），或者将要应用于每个元素的函数“内置”（例如 average 函数，它计算支持加法和除法操作的数组元素的平均值）。

## 使用列表和数组

由于对传统面向对象程序员来说，最初使用 List 和 Array 模块中描述的函数可能会感到困惑，几个示例可能有助于澄清它们的用法。

在 C# 和 Visual Basic 中，当在 Person 对象数组（或列表）中查找姓氏为 "Neward" 的 Person 时，大多数程序员会编写一个 foreach 循环，检查 Person 对象的 LastName 属性以查看是否匹配所讨论的条件。要在 F# 中执行此操作，假设已定义一个名为 Person 的类，则应改为编写：

```
let people = [
    new Person("Ted", "Neward", 38)
    new Person("Mark", "Richards", 45)
    new Person("Ken", "Sipe", 43)
    new Person("Naomi", "Wilson", 38)
    new Person("Michael", "Neward", 16)
    new Person("Matthew", "Neward", 9)
]
let newardsFound =
    Array.find (fun it : Person -> it.LastName = "Neward")
    people
System.Console.WriteLine(newardsFound)





如果，然而，目标是了解所有达到饮酒年龄的人，那么查找操作将希望获取所有年龄大于或等于 21 的 Person。因为这可能是任意数量的 Person，并且需要全部返回，因此最好将其作为另一个数组返回：

```
let drinkers =
    Array.filter (fun (it : Person) -> it.Age >= 21) people
```

当然，所有超过 21 岁的人都值得喝一杯啤酒，而这需要应用到数组中的每个元素上：

```
Array.iter (fun (it : Person) ->
    System.Console.WriteLine("Have a beer {0}!", it.FirstName))
drinkers
```

当这种函数式风格与管道运算符（在第 13 章中讨论）一起使用，将这些操作串联起来时，其真正的威力便显而易见了：

```
people |> Array.filter (fun (it : Person) -> it.Age >= 21)
|> Array.iter (fun (it : Person) ->
    System.Console.WriteLine("Have a beer, {0}!",
    it.FirstName))
```

当过滤和迭代函数被命名后，代码几乎变成了自然语言：

```
people |> Array.filter isADrinker |> Array.iter haveABeer
```

或者，可以为过滤和迭代操作中涉及的函数命名，以使其更具可读性：

```
let isADrinker (ar : Person array) =
    Array.filter (fun (p : Person) -> p.Age >= 21) ar
let haveABeer (ar : Person array) =
    Array.iter (fun (p : Person) ->
        System.Console.WriteLine("Have a beer, {0}!",
        p.FirstName))
people |> isADrinker |> haveABeer
```

当然，所有这些操作同样适用于数组或列表，只需将类型描述符转换为使用 Person list 而非 Person array，或者在某些情况下完全省略类型描述符，让 F# 推断类型即可。

F# 像大多数函数式语言一样，以这种方式处理集合时无出其右。大多数 C# 和 VB 开发人员在使用 LINQ 一段时间后，会发现 LINQ 中内置的许多完全相同的概念在 F#（以及其他函数式语言）中也存在。更深层次地，如果初学 F# 的程序员想要体验几个令人震撼的时刻，他们应该回到旧的 SQL 代码中，用元组替换列，用元组列表替换表，并看看在 F# 中使用函数进行列表访问和操作有多快感觉几乎与标准 SQL 操作（SELECT、INSERT、UPDATE、DELETE）相同。

关于在关系数据库中使用 F# 的更多内容将在第 19 章中介绍。

## 序列

序列，根据 F# 语言的正式定义，只是 .NET 平台上定义的 IEnumerable 类型的同义词。因此，每当 F# 函数跨集合生成迭代器时，它通常是序列类型。然而，由于函数式语言有着使用生成器（产生值的函数，包括看似无限大或惰性计算的函数）作为其他函数值来源的丰富历史，F# 为序列类型（seq）提供了一套比 .NET 开发人员预期的更广泛的函数库。

默认情况下，序列类型只是一个值生产者；换句话说，当获取序列时，序列本身并不知道它持有并将返回什么值——相反，它内部有知道如何生成下一个预期值的代码。出于这个原因，序列通常被认为是惰性的，这意味着它们不会初始化以包含最终将生成的所有值。*

*这并非函数式程序员使用“惰性”一词时所想的完全相同，但这是一个相关概念，对于不习惯函数式术语的程序员来说，这感觉相当惰性。

相比之下，获取序列最简单的方法是创建一个，使用 seq 关键字和一段代码块，每次序列被要求生成一个值时都会产生一个结果，如下所示：

```
let x = seq { for i = 1 to 10 do yield i }
```

需要注意的是，序列尚未生成任何值——x 只是一个值生成器，每次被要求生成值时，它都会执行 for 构造的下一个分支。这意味着序列内部的循环根本不是一个循环，而是一系列可执行语句——与看似显而易见的情况相反，并没有一组等待返回的 10 个整数集合。

当我们在序列循环中加入一些明显的副作用时，这会变得更加明显，例如：

```
let y = seq { for i = 1 to 10 do
    System.Console.WriteLine("Generating {0}", i)
    yield i }
```

运行时，屏幕上不会出现这样的“Generating”行，因为到目前为止，序列仅已被创建，而未被要求生成值。Console.WriteLine 操作不会发生，直到序列被要求生成一个值，例如当我们将序列转换为 IEnumerable 并询问其当前值时：

```
let y = seq { for i = 1 to 10 do
    System.Console.WriteLine("Generating {0}", i)
    yield i }
let yEnum = y.GetEnumerator()
if yEnum.MoveNext() then
    System.Console.WriteLine(yEnum.Current)
```

一旦调用 MoveNext()，就会在屏幕上生成“Generating 1”，因为正是在那个时刻，序列被要求生成其第一个值。不会生成其他值，因为只需要那个特定的值——任何未来的值都将按需等待生成。

请注意，可以通过从序列的 GetEnumerator() 方法获取新的 IEnumerable，或者简单地在不同的 Seq 模块调用中使用序列，随时“重置”序列。但是，重要的是要意识到，保存序列“当前状态”的是 `IEnumerator`，而不是序列本身。

这意味着 F# 可以允许其他语言会认为是“不可能”的序列，例如永不终止的序列。想象一下，我们有一个程序需要多次模拟掷三个六面骰子。这可以通过一个生成 3 到 18（包含）之间随机数的无限序列来近似。我们可以概括创建它的函数，以生成任何最小值和最大值之间的随机数：

```
let randomNumberGenerator minVal maxVal =
    let randomer =
        new System.Random()
    seq {
        while (true) do
            yield (randomer.Next(maxVal - minVal) + minVal)
    }

let diceRolls = (randomNumberGenerator 3 18) |> Seq.take 6
Seq.iter
    (fun (roll : int) ->
        System.Console.WriteLine("You rolled a " +
            roll.ToString()))
diceRolls
```

（有关编写函数的详细信息，请参见第 13 章。）此代码使用 `Seq.take` 函数从序列中获取前六个值，这些值应在 3 到 18 之间，然后将生成的六个“掷骰子”序列交给 `Seq.iter` 函数，以便将每个掷骰子打印到控制台。

在第 4 章中，我们看到 for 循环可以用范围表达式初始化，这使得以顺序步进格式遍历数字集合变得相当容易。事实证明，范围表达式是一种序列表达式，因此表达式 `seq { 0 .. 2 }` 生成一个由值 0、1 和 2 组成的序列。但是——这个表达式与我们之前看到的列表或数组示例之间的区别在于，如前面所讨论的，序列尚未生成这些值，但将按需生成。

> 顺便提一下，范围表达式的这种行为实际上对任何用户定义的类型都开放，而不仅仅是数值。任何定义了成员方法 (...) 和 (...) 的类型，如第 8 章关于定义运算符方法的章节中所讨论，都可以在范围表达式中使用。

将序列与“for 推导”结合是一件微不足道且自然的事情，如下所示：

```
let squares = seq { for i in 0 .. 10 -> (i, i*i) }
```

这将生成一个由 0 到 10 的数字及其平方组成的 `int * int` 元组序列；但同样，序列的惰性特性意味着 `for` 循环的主体尚未执行，而是正在等待被要求提供第一个值。





序列的应用远不止于数字计算，特别是在程序外部的数据实例流作为主要数据项的任何地方。例如，开发人员经常遍历目录或一系列目录，查找特定类型的文件进行处理。如果我们将文件本身视为问题中的数据项，那么目录或一组目录就成为序列的脚手架：

```
let dir d =
    let di = new System.IO.DirectoryInfo(d)
    seq ( for fi in di.GetFileSystemInfos() -> fi )
```

这使得获取系统根目录下的所有文件变得容易：

```
let rootFiles = dir @"C:\"
```

当然，有了序列，遍历这些文件并显示它们的名称就变得微不足道了：

```
let printFileInfo (fi : System.IO.FileSystemInfo) =
    System.Console.WriteLine("{0}*", fi.FullName)
for fi in rootFiles do printFileInfo fi
```

但序列的真正威力再次体现在其惰性上；通常，试图构建系统上所有文件的列表需要程序进行大量的 I/O 来收集所需的所有数据，但如果生成的是序列而不是普通列表，则在开发人员开始浏览序列之前不会执行任何磁盘 I/O：

```
let rec recursiveDir d =
    let di = new System.IO.DirectoryInfo(d)
    seq {
        for f in di.GetFiles() do yield f
        for sd in di.GetDirectories() do
            yield! recursiveDir sd.FullName
    }
let allFiles = recursiveDir @"C:\"
for fi in allFiles do printFileInfo fi
```

这里同时发生了几件事：第一，序列是从两个源构建的，而不是迄今演示过的单个源表达式；第二，我们没有使用 yield 关键字将单个实例返回给序列，而是使用 yield! 关键字将一个序列产出到序列中，基本上将递归获得的序列的结果追加到正在生成的序列中。这个第二个序列，即生成额外序列的序列，必须是序列块中的最后一个表达式。然而，在此之前可以使用任意数量的项生成表达式。

与数组和列表类型一样，序列在 Seq 模块中定义了大量函数，可以大致分为几个类别，如下所述。

## Seq "Meta" 函数

这些函数，与数组模块中列出的函数一样，操作的是列表本身，而不是其中的内容。通常，这些函数创建或复制序列，或对序列整体执行某些操作，方式与数组部分中描述的函数大致相同。这里有大量的重复，以便熟悉操作在数组上如何工作的 F# 程序员已经知道操作将如何在序列上工作，反之亦然。

| Operation | Description |
|---|---|
| `append seq1 seq2` | 创建一个包含 `seq1` 和 `seq2` 元素的新序列（按该顺序） |
| `cache seq` | 创建一个带有 `seq` 中相同值的缓存序列，但只需要计算/计算一次 |
| `cast seq` | 从相同类型的另一个序列创建一个序列 |
| `concat sseq` | 创建一个由序列的序列 `sseq` 中的所有元素组成的单个序列 |
| `delay fn` | 返回一个由 `fn` 构建的序列（`fn` 预期接受 unit 并返回一个序列），每次请求序列的 `IEnumerator` 时都会构建 |
| `distinct seq` | 创建一个由给定序列 `seq` 的所有唯一元素组成的序列 |
| `empty<t>` | 返回给定类型 `t` 的空列表 |
| `head seq` | 返回 `seq` 的头（第一个元素） |
| `initInfinite fn` | 创建一个使用 `fn`（接受 int `i`）来生成序列所需第 i 个元素的序列 |
| `isEmpty seq` | 如果 `seq` 为空，则返回 true |
| `length seq` | 返回 `seq` 的长度 |
| `nth seq i` | 从序列 `seq` 中返回第 i 个元素 |
| `ofArray ar` | 将数组 `ar` 转换为序列 |
| `ofList lst` | 将列表 `lst` 转换为序列 |
| `readonly seq` | 创建一个委托给传递的序列 `seq` 的新序列；这确保 `seq` 不能通过类型转换进行突变或修改 |
| `singleton obj` | 创建一个仅包含单个对象 `obj` 的序列 |
| `skip n seq` | 从序列 `seq` 的项中创建一个序列，跳过前 n 个项 |
| `skipWhile fn seq` | 从序列 `seq` 的项中创建一个序列，如果 `fn` 对给定项返回 true，则跳过该项 |
| `take n seq` | 从序列 `seq` 的前 n 个项中创建一个序列 |
| `takeWhile fn seq` | 仅当 `fn` 对给定项返回 true 时，才从序列 `seq` 的项中创建一个序列 |
| `toArray seq` | 从序列 `seq` 创建一个数组 |
| `toList seq` | 从序列 `seq` 创建一个列表 |
| `truncate n seq` | 返回一个由序列 `seq` 中不超过 n 个项组成的序列 |
| `windowed n seq` | 返回序列 `seq` 的“滑动窗口”序列，作为大小为 n 的数组序列 |

## Seq “应用”操作

这些函数作用于序列的内容，通常通过将函数作为参数，为每个元素调用一次，并将该元素作为参数传入（也称为“将函数应用于每个元素”），以产生结果，要么是单个值，要么是将所有结果分组到另一个序列中。

| Function | Description |
|---|---|
| choose fn seq | 将 fn 应用于 seq 中的每个元素，如果 fn 对该元素返回 Some(x)，则将其包含在返回的序列中 |
| compareWith fn seq1 seq2 | 使用比较函数 f（预期接受两个参数，每个元素一个，并返回 int）将 seq1 的每个元素与 seq2 进行比较，返回一个 int |
| exists fn seq | 如果 seq 中的任何元素传递给 fn 时返回 true，则返回 true |
| filter fn seq | 返回由 seq 中传递给 fn 后使其返回 true 的元素组成的序列 |
| find fn seq | 返回 seq 中第一个传递给 fn 时返回 true 的元素；如果不存在这样的元素，则抛出异常 |
| findIndex fn seq | 返回 seq 中第一个传递给 fn 时返回 true 的元素的索引；如果不存在这样的元素，则抛出异常 |
| fold fn s seq | 将 fn 应用于 seq 中的每个元素，将 s 与元素一起传入，允许 s 在所有调用中充当累加器 |
| forall fn seq | 如果 seq 中的所有元素传递给 fn 时都返回 true，则返回 true |
| iter fn seq | 将 fn 应用于 seq 中的每个元素；fn 预期返回 unit |
| iteri fn seq | 将 fn 应用于 seq 中的每个元素；fn 接收元素及其索引，并预期返回 unit |
| map fn seq | 将 fn 应用于 seq 中的每个元素；fn 预期产生一个值，该值被放入序列并返回 |
| mapi fn seq | 将 fn 应用于 seq 中的每个元素；fn 接收元素及其索引，并预期产生一个值，该值被放入序列并返回 |
| reduce fn seq | 将 fn 应用于 seq 中的每个元素；fn 接收元素及其下一个元素 |
| tryFind fn seq | 返回 seq 中第一个使 fn 返回 true 的元素，如果不存在这样的元素，则返回 None |
| tryFindIndex fn seq | 返回 seq 中第一个使 fn 返回 true 的元素的索引，如果不存在这样的元素，则返回 None |

Seq 模块中有一些其他函数，但其中许多只是前面函数的额外变体（例如 iter2，只是一种可以同时对两个序列操作的 iter 形式），或者“内置”了要应用于每个元素的函数（例如 average 函数，它计算元素支持加法和除法操作的序列的平均值）。

## 映射

映射，或 .NET FCL 倾向于称之为字典的集合，是对象到对象配对的集合，最常用作名称-值或键-值对，其中键通常是字符串，值可以是任何特定类型。虽然映射未被官方支持为 F# 语言构造，但它们被足够常用，我们可以将其视为一种语言构造，并且拥有许多有趣的库支持函数，使其使用几乎微不足道。

## 映射构造

创建新映射相对容易。如果我们将映射可视化为配对列表，那么 Map.ofList 函数使将两元素元组列表转换为映射变得容易：

```
let nicknames = Map.ofList [
    "Ted", new Person("Ted", "Neward", 38);
    "Katie", new Person("Katie", "Ellison", 30);
    "Mike", new Person("Michael", "Neward", 16)
]
```

官方，此函数返回的类型是 Map<string, string>，返回的对象与其余 .NET FCL 完全兼容——它实现了 IDictionary<> 接口和 ICollection<> 接口，但仍然是“F# 风格”的，因为这也是 System.Collections.Generic.KeyValuePair<string, string> 项的序列。

映射也可以从数组（使用 Map.ofArray）或序列（使用 Map.ofSeq）构建；语法与前面的代码几乎相同，根据需要使用序列或数组表示法。

与数组和列表一样，映射是类型安全的、类型参数化的构造，拒绝接受不兼容类型的内容（作为键或值），因此 Map<string, string> 不会接受除字符串以外的任何内容作为键或值。同样，与列表一样，构建时映射是不可变的，因此对映射的任何“修改”操作（Add 或 Remove）都不会修改映射的内容，而是返回一个包含修改的新映射：

```
let moreNicknames = nicknames.Add("Mark", new Person("William", "Richards", 45))
```

IDictionary<> 实例也可以使用 dict 函数从两元素元组序列显式构建：

```
let numberMappings = dict [
    (1, "One"); (2, "Two"); (3, "Three")
]
```

然而，尽管表面上相似，dict 并不严格返回 F# 映射——返回的对象并不完全实现与 Map.ofList 返回的对象相同的 API，因此，dict 返回的对象不会被各种 Map 函数接受为参数



（如下所示）。这也有其他影响；例如，对dict返回的对象调用Add()会修改内部集合，而不是返回一个新对象。

编写F#代码时，大多数情况下，应优先使用Map函数创建映射，并使用dict创建与.NET FCL兼容的dictionary<>对象，以便与.NET生态系统的其余部分更轻松地进行互操作。（有关F#/.NET互操作性的详细信息，请参见第18章。）

## 映射访问

访问映射中的值有两种方式，与列表和数组类型一样，其中一种更像.NET风格，另一种更像F#风格。两者在概念上都依赖于使用键值对的“键”来查找键值对的“值”。

以.NET风格访问映射中的值涉及以传统方式使用内置Item属性，仿佛集合是一个以键类型作为参数的数组：

```
let ted = nicknames.["Ted"]
System.Console.WriteLine(ted)
```

另一种方法（函数式程序员更偏好的方法）涉及Map模块上定义的find函数：

```
let ted = Map.find "Ted" nicknames
System.Console.WriteLine(ted)
```

两种不同方法的原因将在第3部分“函数式编程”中变得更加清晰，届时将介绍和解释函数及函数组合；目前，只需认识到两种风格产生完全相同的结果，即与传入的字符串键匹配的值的Person对象，或者如果映射中找不到键，则抛出异常：

```
try
    let noone = nicknames.["Katie"]
    System.Console.WriteLine(noone)
with
| ex -> System.Console.WriteLine("Katie not found")
```

```
try
    let noone = Map.find "Katie" nicknames
    System.Console.WriteLine(noone)
with
| ex -> System.Console.WriteLine("Katie not found")
```

异常处理在第4章中讨论。

读完Option类型的章节后，可能会觉得F#应该支持某种查找操作，该操作返回一个Option实例，如果找到则返回Some(value)，如果键不存在则返回None，而不是在失败时抛出异常。持此观点的读者是正确的；同样，有两种不同的无异常查找形式可用，一种更像FCL风格，另一种更像F#风格：

```
let notfound = nicknames.TryFind("Katie")
System.Console.WriteLine(
    if notfound = None then "Not found"
    else notfound.Value.ToString()
)
```

```
let notfound = Map.tryFind "Katie" nicknames
System.Console.WriteLine(
if notfound = None then "Not found"
else notfound.Value.ToString()
)
```

> 更惯用的写法是对返回的Option使用模式匹配，如第6章所述。

此外，如果你想测试键是否存在于映射中，而不是返回与键对应的值，可以使用ContainsKey()实例方法或Map.tryFindKey函数。

### 映射函数

Map模块拥有多种可操作映射的函数，如下所示：

| Function | Description |
|---|---|
| add k v map | 将键值对(k, v)添加到映射中并返回新集合 |
| containsKey k map | 如果映射包含键k，则返回true |
| exists fn map | 如果映射中至少有一个键值对传递给fn后返回true，则返回true |
| filter fn map | 返回一个新映射，包含fn返回true的绑定 |
| find k map | 在映射中查找元素k，如果不存在则抛出异常 |
| findKey fn map | 查找使fn返回true的键，如果没有键匹配则抛出异常 |
| fold f s map | 在映射的每个键值对上执行fn，将累积状态s传递给每个函数并捕获返回的状态（以传递给下一对） |
| foldBack f s map | 类似于fold，但从映射末尾开始向前进行 |
| forall fn map | 如果映射中所有键值对的fn都计算为true，则返回true |
| isEmpty map | 如果映射为空，则返回true |
| iter fn map | 在映射的每个键值对上执行fn |
| map fn map | 通过在映射的每个键值对上执行fn来创建一个新映射 |
| ofArray ary | 返回由ary中的元素组成的新映射 |
| ofList lst | 返回由lst中的元素组成的新映射 |
| ofSeq seq | 返回由seq中的元素组成的新映射 |
| partition fn map | 构建两个映射（作为元组返回），第一个由fn返回true的键值绑定组成，第二个为其余绑定 |
| pick fn map | 返回映射中fn返回Some的第一个元素 |
| remove k map | 返回不包含键k给出的键值对的映射 |
| toArray map | 将映射转换为(key, value)元组的数组 |
| toList map | 将映射转换为(key, value)元组的列表 |
| toSeq map | 将映射转换为(key, value)元组的序列 |
| tryFind k map | 类似于find，但不抛出异常，而是返回一个option（Some或None） |
| tryFindKey fn map | 类似于findKey，但不抛出异常，而是返回一个option（Some或None） |
| tryPick fn map | 类似于pick，但不抛出异常，而是返回一个option（Some或None） |

其中大部分不言自明，尤其是与List和Array中同名方法进行比较，以及在第3部分介绍高阶函数之后。

## 集合

集合是F#中另一种不是作为内置类型实现，但拥有足够语法支持以使其“感觉”像内置类型（如映射）的示例。从根本上说，集合是一种强类型对象集合，强制执行“不允许重复”原则：

```
let setOfPeople = Set.ofList [ new Person("Ned", "Neward", 39);
 new Person("Ted", "Neward", 38);
 new Person("Ted", "Neward", 38); ]
```

```
for p in setOfPeople do
 System.Console.WriteLine(p)
```

运行时，只会显示一个对象，另外两个被判定为重复项并因此被丢弃。

返回的对象是一个Set<>，在此特定情况下为Set<Person>，与前面的映射一样，实现了.NET开发者对集合类型所期望的许多.NET FCL类型：具体来说，是IComparable、ICollection和IEnumerable。（有关F#中接口继承的详细信息，请参见第9章。）

它还实现了与序列对应的接口，因此在任何期望序列的地方，都可以传入相应的强类型集合来代替。

与映射一样，集合也可以使用set函数来构造，该函数接受一个列表并将其转换为集合：

```
let setOfNicknames = set [ "Ted"; "Theo"; "Tio";
            "Ted"; "Ted"; "Teddy" ]
for p in setOfNicknames do
    System.Console.WriteLine(p)
```

然而，对于set来说，返回的对象与Set.ofList（或Set.ofArray或Set.ofSeq，分别用于从数组或序列构造集合）返回的对象是完全相同的类型，因此两者之间没有实际区别。

区分集合与其他集合的一点是，放入集合中的类型必须以某种方式可比较，以便集合可以确定对象实例是否已存在于集合中。在F#中，这意味着相关类型必须实现IComparable接口（如第9章所述），因此任何不支持IComparable的类型（例如基类型System.Object）都无法放入集合；尝试这样做会生成错误，无论是在编译时还是运行时。

然而，鉴于集合中的对象是可比较的，集合可以提供一些有趣的附加功能，例如查找集合中所有项的最大值和最小值。这些功能既可作为Set<>对象上的实例方法，也可作为Set模块中的库方法。

再次像它的表亲映射一样，集合是一个不可变集合，这意味着任何修改集合的尝试都会导致创建并返回一个新集合。然而，更有趣的是，除了简单的添加和删除集合中的元素外，集合还支持各种“集合论”操作，例如交集、并集、差集以及超集和子集比较操作的测试，所有这些都得益于集合对其内容强加的“比较要求”。

一般来说，集合适用于领域对象，因为领域对象通常希望或需要在领域内保持唯一，而集合操作可以减少开发人员需要编写的代码。

### 摘要

F#为F#程序员提供了若干强大的复合类型，超出了底层.NET BCL提供的类型。列表是一等公民，也是收集同质值组的首选方式，但数组也得到完全支持。Option类型提供了一种更安全的方式来处理“无值”可能性，元组类型提供了一种更强大的方法来处理紧密分组的值集，而无需创建命名的独立类型。序列是对象的泛型流，可以是具体的有限数据集，也可以是按需生成的惰性值。映射和集合是集合类型，拥有一些有用的库支持，使它们看起来像语言支持的内置类型，并作为无需更改语言本身即可将额外功能分层到F#中的示例，此外它们本身也是有用的实体。





## 模式匹配

### 本章内容

- 理解模式和模式匹配
- 使用模式匹配类型
- 应用模式守卫
- 使用主动模式

比迄今为止探讨的任何其他结构都更甚，模式匹配是区分 F# 与 .NET 家族中其他语言的特征。模式匹配是函数式语言的标志，其强大之处正在以各种形式迅速进入其他语言。

### 基础

从根本上讲，模式匹配表面上看起来像是 C 系列语言中 switch/case 结构的变体：对一个值进行测试，并根据其内容，评估几个不同的“分支”代码之一：

```
let x = 12
match x with
| 12 -> System.Console.WriteLine("It's 12")
| _ -> System.Console.WriteLine("It's not 12")
```

语法与 C# 的 switch/case 有些相似；分解一下，模式匹配由以下部分组成：

- match 关键字，位于要评估的表达式之前
- with 关键字，表示开始一个或多个要比较的值
- 每个匹配子句开头的垂直管道字符 (|)，用于求值
- 匹配子句，可以采用本章后面描述的几种不同形式
- 箭头 (->)，将匹配子句与如果匹配子句成功要执行的表达式分开

与 F# 语法一致，下划线 (_) 字符在使用时充当通配符：任何不匹配前面子句的内容都将匹配这个子句。

请注意，与命令式语言中的 switch/case 不同，模式匹配是一个表达式，这意味着它在求值时也会产生一个值：

```
let y = match x with
  | 12 -> 24
  | _ -> 36
```

这意味着模式匹配中的各个子句都必须产生兼容类型的值，就像 if/then 结构一样（有关详细信息，请参见第 4 章）。

不过，如果就此结束讨论，你就会错过模式匹配能做的所有其他有趣的事情，例如将值提取到局部变量绑定中：

```
let people = [
  ("Ted", "Neward", 38)
  ("Mark", "Richards", 45)
  ("Naomi", "Wison", 38)
  ("Ken", "Sipe", 43)
]
List.iter
  (fun (p) ->
    match p with
    | (fn, ln, a) ->
      System.Console.WriteLine("() ()*", fn, ln)
    | _ ->
      failwith "Unexpected value"
  )
people
```

代码片段 PatternMatching.fs

在前面的代码中，List.iter 函数针对列表中的每个字符串/字符串/整数元组执行匿名函数。（有关列表和元组的更多信息，请参见第 5 章；有关匿名函数的更多信息，请参见第 13 章。）本示例的重要部分是第一个匹配子句：如果匹配的值是一个三部分元组——F# 根据匹配子句使用三部分元组语法 ((fn, ln, a)) 推断出这一点——那么元组的各个元素将分别绑定到局部变量 fn、ln 和 a。由于前面的示例从未实际使用元组的第三部分，我们可以再次利用通配符模式来指示它对表达式的其余部分无关紧要：

```
let people = [
  ("Ted", "Neward", 38)
  ("Mark", "Richards", 45)
  ("Naomi", "Wison", 38)
  ("Ken", "Sipe", 43)
]
List.iter
  (fun (p) ->
    match p with
    | (fn, ln, _) ->
      System.Console.WriteLine("() ()*", fn, ln)
    | _ ->
      failwith "Unexpected value"
  )
people
```

代码片段 PatternMatching.fs

匹配表达式本身不必只是一个变量，并且经常用于使值在匹配子句中更容易匹配：

```
let p = new Person("Ken", "Sipe", 45)
let lastName = match (p.FirstName, p.LastName, p.Age) with
| ("Ken", "Sipe", _) -> p.LastName
| _ -> ""
```

> 本章中的许多示例引用了 Person 类，该类在第 8 章中定义。

在这种情况下，匹配表达式是一个三部分元组，由 Person 类型的三个属性（FirstName、LastName 和 Age）构成。因此，只有当 p.FirstName 匹配常量值 "Ken"、p.LastName 匹配 "Sipe" 且 p.Age 匹配任何值（因为使用了通配符 _）时，箭头右侧的表达式才会被求值。如果未匹配，则将匹配第二个匹配子句（通配符表达式），产生一个空字符串。

仅仅因为 Person 有三个属性并不意味着我们必须使用所有这些属性；由于我们不关心 Person p 的年龄，上述表达式可以更简单地写成：

```
let p = new Person("Ken", "Sipe", 45)
let lastName = match (p.FirstName, p.LastName) with
| ("Ken", "Sipe") -> p.LastName
| _ -> ""
```

同样，匹配正在定义由 p.FirstName 和 p.LastName 组成的元组，然后将其与可能的表达式类型和值进行匹配，以找到要执行的代码块。

这种匹配各种可能类型和值并将这些值绑定到局部变量以供后续使用的能力，使模式匹配成为对集合（例如列表）执行数据操作任务的宝贵结构：

```
let people = [
  new Person("Ted", "Neward", 38)
  new Person("Ken", "Sipe", 43)
  new Person("Michael", "Neward", 16)
  new Person("Matthew", "Neward", 9)
  new Person("Mark", "Richards", 45)
  new Person("Naomi", "Wilkson", 18)
  new Person("Amanda", "Sipe", 18)
]
List.iter
  (fun (p : Person) ->
    match (p.FirstName, p.LastName) with
    | (fn, "Sipe") ->
      System.Console.WriteLine("Hello, {0}!", fn)
    | (fn, "Richards") ->
      System.Console.WriteLine("Go away, {0}!", fn)
    | _ ->
      System.Console.WriteLine("Who the heck are you?")
  )
people
```

代码片段 PatternMatching.fs

使用模式匹配筛选数据集合（如前面的 Persons 列表）是 F# 中的常见惯用法，使用 Option 类型进行模式匹配以避免在搜索数据集合时出现空引用（及随后的异常）也是如此。在 F# 语言的所有语法结构中，模式匹配可能是最有价值的——因此也是最重要的——学习内容。

## 模式类型

可用于匹配表达式主体的各种不同匹配构造。请注意，这些构造中的任何一种都可以与任何其他模式类型组合，允许 F# 开发人员根据心情“混合搭配”。这有时会产生一些令人惊讶的效果，并可能导致一些令人惊讶的结果——请记住，匹配是自上而下求值的，并且为了提供帮助，F# 编译器会尽力查找永远不会允许任何进一步匹配成功的匹配，或者当模式匹配遗漏某个特定值或值范围时。然而，编译器并不完美，当它在运行时检测到未匹配的构造时，将生成并抛出 MatchFailure 异常。

### 常量模式

如前所示，模式匹配可以以与任何 C 系列语言中的 switch/case 构造完全相同的方式匹配常量值：

```
let x = (new System.Random()).Next(5)
let message = match x with
| 0 -> "zero"
| 1 -> "one"
| 2 -> "two"
| 3 -> "three"
| 4 -> "four"
| 5 -> "five"
| _ -> "Unknown: " + x.ToString()
```

![](img/1a8325e3442402ea66a50047eacf6e46_93_0.png)

代码片段 PatternMatching.fs

正如人们所料，只有当 x 中存储的值等于单个匹配子句中的值时，匹配才会生效，例如，如果 x 包含值 3，则 message 的相应结果将为 "three"。官方上，这种相等性求值是使用 F# 方法 FSharp.Core.Operators. (=) 完成的（有关定义运算符方法的更多详细信息，请参见第 8 章）。

请注意，null 是可以匹配的可接受常量值，尽管 F# 代码通常不赞成使用 null，而是更倾向于使用 Option 类型（请参见第 5 章），使用 None 表示没有值。

与 switch/case 不同，可以匹配多个常量，从而轻松构建状态机或真值表：

![](img/1a8325e3442402ea66a50047eacf6e46_94_0.png)

```
let x = (new System.Random()).Next(2)
let y = (new System.Random()).Next(2)
let quadrant = match x, y with
| 0, 0 -> "(0,0)"
| 0, 1 -> "(0,1)"
| 0, 2 -> "(0,2)"
| 1, 0 -> "(1,0)"
| 1, 1 -> "(1,1)"
| 1, 2 -> "(1,2)"
| 2, 0 -> "(2,0)"
| 2, 1 -> "(2,1)"
| 2, 2 -> "(2,2)"
System.Console.WriteLine("We got {0}", quadrant)
```

代码片段 PatternMatching.fs

在前面的代码中，F# 编译器会发出关于可能未匹配情况的警告，因为它无法确定 x 和 y 的范围仅限于 0 和 2。这是 F# 试图帮助避免运行时异常，因为它无法确定 x 和 y 的值将限制在 0 到 2 的范围内（由 Random.Next() 方法调用定义）。

### 变量绑定（“命名”）模式

如果匹配子句由以小写字母开头的名称组成，则它是变量绑定模式，并引入一个新的局部变量，将值绑定到该变量中以供箭头右侧的表达式使用：

```
let p = new Person("Rachel", "Reese", 25)
let message = match p.FirstName with
| fn -> "Hello, " + fn
System.Console.WriteLine("We got {0}", message)
```

诚然，这个特定示例有点牵强，因为我们可以通过简单地访问 Person 对象的 FirstName 属性来获得相同的值，但当与其他模式（例如元组或列表模式）结合使用时，这将变得更加有用。当与常量模式结合使用时，它允许一个有用的“默认”情况：

```
let p = new Person("Rachel", "Apple", 25)
let message = match p.FirstName with
| "Rachel" -> "It's one of the Rachii!"
| fn -> "Alas, you are not a Rachii, " + fn
System.Console.WriteLine("We got {0}", message)
```





以这种方式绑定的变量作用域限于 match 构造本身。

## AND、OR 模式

模式可以使用布尔运算符 "|"（表示“或”）进行组合，以便当两个子句中的任何一个匹配时，将计算右侧表达式：

```
let p = new Person("Rachel", "Reese", 25)
let message = match p.FirstName with
| "Rachel" | "Scott" ->
    "Hello, " + p.FirstName
| _ ->
    "Who are you, again?"
System.Console.WriteLine("We got {0}", message)
```

模式还可以使用 & 连接两个子句，两者都必须匹配才能触发右侧表达式，但大多数情况下，这将局限于下一节讨论的活动模式的使用。

## 字面量模式

鉴于已经讨论过的 F# 将值绑定到名称以及模式匹配规则，合理地期望以下代码能够工作：

```
let rachel = "Rachel"
let p = new Person("Rachel", "Reese", 25)
let message = match p.FirstName with
| rachel -> "Howdy, Rachel!"
System.Console.WriteLine("We got {0}", message)
```

而且，它会工作——它会工作得太好，以至于当我们尝试向模式匹配添加任何其他子句时，编译器会告诉我们：

```
let p = new Person("Rachel", "Reese", 25)
let message = match p.FirstName with
| Rachel -> "Hey, whoever you are!"
| _ -> "Howdy, whoever you are!"
System.Console.WriteLine("We got {0}", message)
```

F# 编译器将发出警告，指出通配符子句永远不会被匹配，这似乎很奇怪。然而，进一步调查发现，尽管进行了直接的字面量赋值，F# 不会将 rachel 视为用于比较的常量。相反，它引入了一个新绑定，更准确地说，F# 在模式匹配期间将匹配的值（p.FirstName）绑定到一个新名称 rachel。

要告诉 F# 将绑定 "rachel" 在模式匹配中视为字面量值，应将 .NET 特性 "Literal"（在第 3 章中介绍）放在引入它的 let 表达式上：

```
[<Literal>]
let Rachel = "Rachel"
let p = new Person("Rachel", "Reese", 25)
let message = match p.FirstName with
    | Rachel -> "Howdy, Rachel!"
    | _ -> "Howdy, whoever you are!"
System.Console.WriteLine("We got {0}", message)
```

现在警告消失了，模式匹配行为符合预期。

> 请注意，为了让语言将 Literal 识别为实际字面量，它必须大写；将 Literal 标识符保留为 "rachel" 仍然会触发警告。

## 元组模式

从技术上讲，我们已经见过元组匹配了；在常量模式部分，我们展示了以下内容：

![](img/1a8325e3442402ea66a50047eacf6e46_96_0.png)

```
let x = (new System.Random()).Next(2)
let y = (new System.Random()).Next(2)
let quadrant = match x, y with
    | 0, 0 -> "(0,0)"
    | 0, 1 -> "(0,1)"
    | 0, 2 -> "(0,2)"
    | 1, 0 -> "(1,0)"
    | 1, 1 -> "(1,1)"
    | 1, 2 -> "(1,2)"
    | 2, 0 -> "(2,0)"
    | 2, 1 -> "(2,1)"
    | 2, 2 -> "(2,2)"
System.Console.WriteLine("We got {0}", message)
```

代码片段 PatternMatching.fs

```
let t = ("Aaron", "Bricksom", 35)
let message = match t with
    | (first, last, age) ->
        "Howdy, " + first + " " + last +
        ", I'm glad to hear you're " +
        age.ToString() + "!"
System.Console.WriteLine("We got {0}", message)
```

元组和模式匹配配合得很好，以至于可以假设，无论何处使用元组，都会使用模式匹配来提取和操作元组内部的数据。

## as 模式

`as` 关键字允许我们同时从元组中提取值，并将新名称绑定到原始元组：

```
let message = match t1 with
    | (x,y) as t2 ->
        x.ToString() + " * " +
        y.ToString() + " * " +
        t2.ToString()
System.Console.WriteLine("We got {0}", message)
```

在这种情况下，原始元组值（t1）不仅被提取到单独的值 x1 和 y1 中，还被提取到元组值 t2 中。这种模式匹配类型并不常见，至少这种形式不常见；有关详细信息，请参阅“超越匹配”部分。

## 列表模式

模式匹配也可用于匹配和提取列表中的值，通常是将列表的头和尾提取到局部值中：

```
let numbers = [1; 2; 3; 4; 5]
let rec sumList ns = match ns with
    | [] -> 0
    | head :: tail -> head + sumList tail
let sum = sumList numbers
System.Console.WriteLine("Sum of numbers = {0}", sum)
```

在这里，列表要么与空列表匹配，要么列表的头被提取到局部值 "head" 中，列表的尾（如果传入的列表恰好只有一个元素，则可能为空）被提取到局部值 "tail" 中。这是 F# 中一种极常见的惯用法，特别是因为其线程安全性（因为所有状态都保存在堆栈上，而不是在临时变量中；有关 F# 和不可变状态的更多信息，请参见第 14 章）。

但是请注意，匹配列表的其他形式也是可能的；例如，以下是提取列表前几个值的一种更冗长的方式：

```
let message = match numbers with
    | [] -> "List is empty!"
    | [one] ->
        "List has one item: " + one.ToString()
    | [one; two] ->
        "List has two items: " +
        one.ToString() + " " + two.ToString()
    | _ ->
        "List has more than two items"
System.Console.WriteLine(message)
```

同样，由于模式匹配是自上而下进行的，通配符仅在列表包含三个或更多项目时才匹配。但是，一般来说，由于这种列表匹配风格没有方便的方法来匹配任意长度的列表，首选的方式是递归使用 head :: tail 模式。

## 数组模式

正如模式匹配可以匹配列表一样，模式匹配也可以匹配数组：

```
let numbers = [| 1; 2; 3; 4; 5 |]
let message = match numbers with
    | [| |] -> "Array is empty!"
    | [| one |] ->
        "Array has one item: " + one.ToString()
    | [| first; two |] ->
        "Array has two items: " +
            first.ToString() + " " + two.ToString()
    | _ -> "Array has more than two items"
System.Console.WriteLine(message)
```

但是，由于数组缺乏像列表那样轻松“撕下”数组一部分并递归处理其余部分的简单方法，数组很少被用作模式匹配的源或目标。

## 区分联合模式

对区分联合（在第 7 章中描述）的模式匹配与对其他类型的模式匹配差别不大，区别在于编译器会进行合理性检查，以确保对区分联合值的匹配仅包含可能远程可能的匹配子句。

```
type Color =
    | Black
    | Blue
    | Cyan
    | Gray
    | Green
    | Magenta
    | DarkBlue
    | Red
    | White
    | Yellow
```

```
let color = Black
let message = match color with
    | Black -> "Black!"
    | Blue -> "Blue!"
    | _ -> "Something other than black or blue"
System.Console.WriteLine(message)
```

区分联合是模式匹配的强大伴侣，就像元组一样。

## 记录模式

记录类型（在第 7 章中有更多描述）也可以以与元组非常相似的方式进行模式匹配（并提取值）。事实上，由于记录类型在许多方面只是“一个元组”，因此对记录类型进行模式匹配只是对元组类型进行模式匹配的扩展：

```
type Author =
    | Author of string * string * int
```

```
let ted = Author("Ted", "Neward", 38)
```

```
match ted with
    | Author(first, last, age) ->
        System.Console.WriteLine("Hello, {0}", first)
```

记录类型在第 7 章中有更详细的介绍，并且在那里给出了更多使用记录进行模式匹配的示例。

## 模式守卫

尽管各种模式类型固有的强大功能，F# 开发者仍然会定期遇到这样的情况：模式匹配显然是最佳控制结构，但匹配条件与现有模式类型中的任何一种都不完全是一对一的匹配。对于这些情况，F# 语言提供了在模式上放置 *when 子句* 的功能，这实际上是一个必须通过的布尔检查，才能触发子句：

```
let p = new Person("Rick", "Minerich", 35)
let message = match (p.FirstName) with
    | _ when p.Age > 30 ->
        "Never found"
    | "Minerich" when p.FirstName <> "Rick" ->
        "Also never found"
    | "Minerich" ->
        "Hiya, Rick!"
    | _ ->
        "Who are you?"
System.Console.WriteLine("We got {0}", message)
```

实质上，when 子句赋予 F# 开发者将任何任意条件附加到模式匹配的能力，超出了已描述的各种模式匹配规则定义的条件。此功能可能被严重滥用，因为可以使用布尔运算符将任意数量的 when 子句串联在一起，如下所示：

```
let p = new Person("Rick", "Minerich", 35)
let isOldFogey (person : Person) =
    match person with
    | _ when person.Age > 35 ||
        (person.FirstName = "Ted" &&
        person.LastName = "Neward") ||
        (person.FirstName = "Aaron" &&
        person.LastName = "Erickson") ->
        true
    | _ -> false
System.Console.WriteLine("{0} is an old fogey: {1}", p, isOldFogey p)
```

在这些情况下，通常最好重构代码，更有意识地定义限制条件，要么将模式匹配拆分为多个匹配，要么使用活动模式，要么完全拆分为单独的函数。

对前面代码的第一次重构可能会产生：

```
let isOldFogey (person : Person) =
    let isOld (p : Person) =
```





```
p.Age > 35
let isTed (p : Person) =
    p.FirstName = "Ted" && p.LastName = "Neward"
let isAaron (p : Person) =
    p.FirstName = "Aaron" && p.LastName = "Ericsson"
match p with
    | _ when isOld p || isTed p || isAaron p ->
        true
    | _ ->
        false
System.Console.WriteLine("(0) is an old fogey: (1)",
    p, isOldFogey p)
```

但应该指出，可以完全重写 match 以更有效地利用模式匹配，并将 when 的使用减少到最小情况：

```
let isOldFogey' (p : Person) =
    match p.Age, p.FirstName, p.LastName with
    | _, "Ted", "Neward" -> true
    | _, "Aaron", "Ericsson" -> true
    | a, _, _ when a > 35 -> true
    | _ -> false
System.Console.WriteLine("(0) is an old fogey: (1)",
    p, isOldFogey' p)
```

大多数情况下，当 F# 新手开发人员想要使用 when 子句时，应该多花一点时间看看是否有其他模式匹配结构可以实现相同的效果。

> 上述两个重构中使用的撇号和双撇号，源自数学中的“素”和“双素”，可能会让资深 C# 开发人员感到困惑（书中的一位审阅者也是如此）。虽然合法，但使用撇号可能会让 F# 新手难以理解语法，并且肯定会让其他 .NET 语言难以消费在名称中使用它的函数或成员。因此，F# 开发人员可能应该考虑将其使用限制在局部作用域的成员（代码的外部用户看不到）和临时重构中。

## 主动模式

如果对模式匹配有任何批评，那就是目前模式匹配至少局限于 F# 编译器理解的类型——这意味着像业务对象类型这样的复杂组合类型不符合条件。这在历史上意味着函数式语言避免了传统面向对象意义上的“抽象”，而是倾向于通过简单地将数据元素捆绑在一起并将其称为数据类型来实现“轻量级抽象”。

借助 F#，通过引入 *主动模式*，这一限制或多或少消失了。本质上，主动模式是可从模式匹配规则内部使用的函数，提供了迄今所描述的模式匹配之外的灵活性和可扩展性。

主动模式可以分为三种一般形式：单情况主动模式，用于在模式匹配中将一种数据类型转换为另一种；部分情况主动模式，在数据转换可能或很可能失败时有助于匹配；以及多情况主动模式，它可以获取输入数据并将其分解为几种不同的分组之一。

### 单情况

单情况主动模式在概念上最容易理解：它允许 F# 开发人员指定一个从模式匹配内部（而不是在匹配之前）调用的函数，以便对数据进行处理或转换。

例如，当开发人员开始习惯使用模式匹配时，很常见的是想要用它来处理各种多情况逻辑，例如我们想要确定文本是否匹配特定输入模式的情况。在 Web 应用程序中，可以想象开发人员想要确定文本字符串是否包含“危险”输入（例如某种形式的嵌入式 HTML 标签）的验证场景：

```
let inputData = "This is some <script>alert( )</script> data"
let contains (inStr : string) =
    inStr.Contains "<script>"
System.Console.WriteLine("Does the text contain bad data? " +
    (contains inputData).ToString())
```

显然，实际实现会筛选远超 <script> 标签的内容，因此需要改进：

```
let inputData = "This is some <script>alert( )</script> data"
let contains (archStr : string) (inStr : string) =
    inStr.Contains archStr
System.Console.WriteLine("Does the text contain bad data? " +
    (contains "<script>" inputData).ToString())
```

但使用此方法需要列出用户输入字符串中可能出现的所有“坏标签”，这会变得乏味：

```
let inputData = "This is some <script>alert( )</script> data"
let contains (inStr : string) =
    inStr.Contains archStr
let goodInput inStr =
    contains "<script>" inStr ||
    contains "<body>" inStr ||
    contains "<embed>" inStr ||
    contains "<applet>" inStr
System.Console.WriteLine("Does the text contain bad data? " +
    (goodInput inputData).ToString())
```

坦率地说，这正是模式匹配最初意图建模的事物，以避免编写此类代码。不幸的是，在模式匹配中尝试使用 contains() 会导致模式匹配对 contains() 调用的结果进行匹配，这并不完全是这里所需要的，特别是因为我们需要反复调用 contains()（每个潜在的“坏”输入调用一次）。

单情况主动模式登场了。通过定义主动模式——一个周围带有“香蕉夹”的函数——该函数可以作为模式匹配的一部分被调用，如下所示：

```
let (|Contains|) archStr (inStr : string) =
    inStr.Contains archStr
let isSafeHtml inputData =
    match inputData with
    | Contains "<script>" true -> false
    | Contains "<object>" true -> false
    | Contains "<embed>" true -> false
    | Contains "<applet>" true -> false
    | _ -> true
```

从这个角度看，主动模式似乎并没有节省太多时间或空间，但其逻辑等价物写出来后，将是一系列嵌套的“if”或模式匹配语句，逐个测试每种可能性，然后才最终得出结果。

传递给 Contains 模式函数的参数似乎与模式匹配内部的使用不完全匹配。这是因为第一个参数（Contains() 示例中的 archStr）来自匹配子句（<script>），而第二个参数（inStr）来自被匹配的值（inputData）。无论主动识别器（F# 语言用于 Contains() 函数的术语）有多少个参数，函数定义中的最后一个参数始终是被匹配的值。匹配子句末尾的 true 是实际测试——如果 Contains() 调用返回 true，它将与测试中的值（文本“true”）匹配，因此匹配子句成功。

### 部分情况

部分情况主动模式在很多方面是单情况主动模式的变体，因为它允许可能成功也可能不成功的匹配；换句话说，它能够将输入空间“分区”为一个或多个可能的变体。要理解这意味着什么，让我们回到之前的输入验证场景。如果我们能将正则表达式纳入其中，输入验证本身将变得更容易——换句话说，如果我们能将输入“分区”为要么匹配给定正则表达式，要么不匹配。为此，我们可以编写一个部分情况主动模式——再次使用“香蕉夹”表示法——来定义它：

```
let inputData = "This is some <script>alert()</script> data"
let (|Contains|_) pat inStr =
    let results =
        System.Text.RegularExpressions.Regex.Matches(inStr, pat)
    if results.Count > 0
    then Some [ for m in results -> m.Value ]
    else None
```

```
let matchStuff inputData =
    match inputData with
    | Contains "http://*/*" -> *Contains urls*
    | Contains "^[^@]+\\.[^@]+\\..*" -> *Contains emails*
    | Contains "<script>" -> *Found script*
    | Contains "<object>" -> *Found object*
    | _ -> Didn't find what we were looking for
System.Console.WriteLine(matchStuff inputData)
```

部分情况模式匹配的定义特征有两点；首先，函数名称中定义的“通配符”字符（如前面代码中的 (|Contains|_|)）旨在传达这样一个概念：这不一定总能产生成功的结果；其次，函数的返回值是 Option 类型，Some 返回结果（在我们的示例中我们忽略了它），而 None 表示匹配不成功。

请注意，我们可以有多个部分情况模式匹配；事实上，可以有尽可能多的来帮助完成匹配。因此，举一个不同的例子（借用第 8 章中定义的 Person 类），我们可以编写多个部分情况模式匹配结构，以便更轻松地使用 Reflection 查找类型的特定部分：

```
let AllBindingFlags =
    BindingFlags.NonPublic ||| BindingFlags.Public |||
    BindingFlags.Instance ||| BindingFlags.Static
let (|Field|_|) name (t : System.Type) =
    match t.GetFields(AllBindingFlags) with
    | fi :: _ when fi.Name = name -> Some fi
    | fi <> null then Some(fi) else None
let (|Method|_|) name (t : System.Type) =
    let fi = t.GetMethod(name, AllBindingFlags)
    if fi <> null then Some(fi) else None
let (|Property|_|) name (t : System.Type) =
    let fi = t.GetProperty(name, AllBindingFlags)
    if fi <> null then Some(fi) else None
let matchPerson =
    let message =
        match pt with
        | Property "FirstName" pi ->
            "Found property " + pi.ToString()
        | Property "LastName" pi ->
            "Found property " + pi.ToString()
        | _ -> "There's other stuff, but who cares?"
    System.Console.WriteLine(message)
```

> 请注意，此示例假设 System.Reflection 命名空间已按第 11 章所述打开。

与基于 Reflection 的示例可能暗示的，以及前面的语法似乎强调的相反，这段代码不会找到传入类型上的所有不同属性、字段和方法；相反，与模式匹配的情况一致，它找到第一个成功的匹配，并将其作为模式匹配表达式的结果返回。这意味着部分情况模式适合在从对象中提取其值之前找到特定元素（例如任何传入对象上的 FirstName 属性）：

```
let AllBindingFlags =
    BindingFlags.NonPublic ||| BindingFlags.Public |||
    BindingFlags.Instance ||| BindingFlags.Static
let (|Field|_|) name (inst : obj) =
    let fi = inst.GetType().GetField(name, AllBindingFlags)
    if fi <> null



then Some(fi.GetValue(inst))
    else None
let (|MethodInfo|) name (inst : obj) =
    let fi = inst.GetType().GetMethod(name, AllBindingFlags)
    if fi <> null
        then Some(fi)
    else None

let (|PropertyInfo|) name (inst : obj) =
    let fi = inst.GetType().GetProperty(name, AllBindingFlags)
    if fi <> null
        then Some(fi.GetValue(inst, null))
    else None

let rm = new Person("Rick", "Minerich", 29)
// Does it have a first name? Get the value if it does
let message = match rm with
    | Property "FirstName" ->
        "No FirstName value to found"
    | _ ->
        "No FirstName to be found"
System.Console.WriteLine(message)

这有时被称为鸭子类型（“如果它走起路来像鸭子，叫起来像鸭子，就把它当作鸭子”），在 Python 和 Ruby 等动态语言中。

这也是 AND 模式（在“AND、OR 模式”一节中简要提及）可以派上用场的地方；如果所讨论的对象在被视为可用于处理的良好对象之前需要同时具备 FirstName 属性和 LastName 属性，那么模式匹配中的 AND 将要求两个属性都存在，然后才会评估箭头后面的操作：

let rm = new Person("Rick", "Minerich", 29)
// Does it have a first name AND a last name?
let message = match rm with
    | Property "FirstName" fnval &
        Property "LastName" lnval ->
        "Full name is " + fnval.ToString() + " " + lnval.ToString()
    | Property "FirstName" ->
        "No FirstName value to found"
    | Property "LastName" ->
        "No LastName value to found"
    | _ ->
        "No name to be found"
System.Console.WriteLine(message)

部分情况的活动模式显然也可用于反射之外的各种其他场景；其中一个领域是处理 XML 文档，在其中，明智地使用活动模式可以充当结构化且类型安全的 XPath 查询形式。（有关在 F# 中使用 XML 的更多信息，请参见第 20 章。）

## 多情况

之前面向反射的示例存在一个问题：它匹配一个 Type 并尝试按从上到下的顺序查找匹配项，一旦成功就会立即退出其余的匹配表达式。如果我们只是想测试某个特定类型是否支持某个特定操作，这没问题；但如果目标是将给定类型分解为其组成部分（例如我们在 ILDasm 或 Reflector 等工具中看到的情况），那么多情况活动模式就派上用场了：

```
let (|Property|Method|Field|Constructor|) (mi : MemberInfo) =
    if (mi :? FieldInfo) then
        FieldInfo(mi.Name, (mi :?> FieldInfo).FieldType)
    elif (mi :? MethodInfo) then
        MethodInfo(mi.Name, (mi :?> MethodInfo).ReturnType)
    elif (mi :? PropertyInfo) then
        Property(mi.Name, (mi :?> PropertyInfo).PropertyType)
    elif (mi :? ConstructorInfo) then
        Constructor("*", mi.DeclaringType)
    else
        failwith "Unrecognized Reflection type"
```

> 同样，此示例假设代码中已打开 System.Reflection，如第 11 章所述。

在这种情况下，我们使用动态类型测试（有关向下转换的详细信息，请参见第 9 章）来确定 MemberInfo 实例的子类型，并从该子类型中提取值以供使用。

从语法上讲，请注意，多情况活动模式在香蕉括号内包含所有可能的结果值，而缺少通配符字符意味着在调用此函数时，结果必须以某种方式匹配其中一个值（如前示例中的 Property、Method、Field 或 Constructor）。应在模式匹配中返回的数据被收集到一个元组中，位于模式匹配名称（Property、Method 等）下，并返回。

使用时，多情况活动模式（如所有模式匹配构造一样）可以将值绑定到本地值绑定，在此情况下，使用前面的定义，可以相对轻松地提取所讨论反射元素的名称和类型：

```
for p in typeof<Person>.GetMembers(AllBindingFlags) do
    match p with
    | Property mm, ty ->
        System.Console.WriteLine(
            "Found prop {1} {0}", mm, ty)
    | Method mm, ty ->
        System.Console.WriteLine(
            "Found fld {1} {0}", mm, ty)
    | Constructor mm, rt ->
        System.Console.WriteLine(
            "Found mth {1} {0}...", mm, rt)
    | Constructor _ _ ->
        System.Console.WriteLine("Found ctor")
```

不过，做完这些后，会出现一个令人不快的问题：在当前的多情况模式匹配定义下，我们会丢失方法的参数，而构造函数实际上并没有名称或返回类型。这是因为按当前编写方式，多情况模式匹配假设在每种情况下，我们都希望返回一个字符串和 System.Type 元组。

幸运的是，多情况活动模式不要求每种可能性返回相同的类型；它返回一个 Choice<> 类型，本质上将各个匹配返回的每种潜在类型构建成一个大的标记联合类型。因此，我们可以让 Constructor 元组仅返回构造函数的参数，并让 Method 元组返回名称、返回类型和方法的参数。

```
let (|Property|Method|Field|Constructor|) (mi : MemberInfo) =
    if (mi :? FieldInfo) then
        FieldInfo(mi.Name, mi.FieldType)
    elif (mi :? MethodInfo) then
        let mi = (mi :> MethodInfo)
        Method(mi.Name, mi.ReturnType, mi.GetParameters())
    elif (mi :? PropertyInfo) then
        let pi = (mi :> PropertyInfo)
        Property(pi.Name, pi.PropertyType)
    elif (mi :? ConstructorInfo) then
        let ci = (mi :> ConstructorInfo)
        Constructor(ci.GetParameters())
    else
        failwith "Unrecognized Reflection type"
```

这现在在显示类型的各个部分时，为我们提供了更好的数据提取能力：

```
let pt = (new Person("", "", 0)).GetType()
let AllBindingFlags =
    BindingFlags.NonPublic ||| BindingFlags.Public |||
    BindingFlags.Instance ||| BindingFlags.Static
for p in pt.GetMembers(AllBindingFlags) do
    match p with
    | Property(nm, ty) ->
        System.Console.WriteLine(
            "Found Property {0}", nm, ty)
    | Field(nm, ty) ->
        System.Console.WriteLine(
            "Found fld {1} {0}", nm, ty)
    | Method (m, rt, parms) ->
        System.Console.WriteLine(
            "Found mth {0} {1}...", m, rt)
    | Constructor(parms) ->
        System.Console.WriteLine("Found ctor")
```

当然，这种方法的巨大优势在于，随着代码试图支持更多反射类型（事件、委托、泛型等），活动模式可以简单地扩展以添加这些额外类型，而使用它们只需遵循传统的模式匹配风格即可。

多情况活动模式有时也被称为数据分解，因为它本质上允许将一个对象（在此例中为 System.Type 实例）分解（拆解）为其组成部分并进行处理。

### 摘要

模式匹配是 F# 语言以及函数式语言的基本组成部分，应被视为理解任何用 F# 编写的代码的绝对关键。它提供了远超 C# 或 Visual Basic 所提供的基本 switch/case 多 if 功能，使开发人员能够进行数据分解，并将复杂的数据结构分解为更小的部分以进行分析和提取。

# 第二部分

## 对象

- 第 7 章：复杂复合类型
- 第 8 章：类
- 第 9 章：继承
- 第 10 章：泛型
- 第 11 章：打包
- 第 12 章：自定义属性

## 复杂复合类型

### 本章内容？

- 理解类型缩写
- 使用枚举
- 创建判别联合
- 理解结构体
- 使用记录类型

复杂复合类型在第 5 章中探讨的简单复合类型（如元组、选项和集合类型（列表、数组、序列、集和映射））与第 8 章中探讨的更传统的类类型之间起到了桥梁作用。与由单一类型的多个元素组成的简单复合类型不同，复杂复合类型的特征在于形成复杂复合类型的多个部分，例如由其他类型组成的单个元素。

### 类型缩写

元组的一个缺点是，元组在其基本形式中仍然没有名称——从词汇上讲，谈论传递 `string * string * int * float` 类型比谈论传递 Employee 实例要困难得多。

幸运的是，F# 通过允许类型缩写来缓解这个问题（不仅适用于元组），类型缩写实际上只不过是对现有类型名称的名称声明：

```
type MenuItem =
    string * string * float

type RestaurantMenu =
    MenuItem list
```





在其他所有方面，类型的行为与通常一样：

```
let diner : RestaurantMenu = [
    ("Grand Slam", "two eggs, two bacon, three hotcakes", 2.99);
    ("Chicken strips", "Five strips and sauce", 3.99)
]
for (name, desc, price) in diner do
    System.Console.WriteLine("{0} costs {1}", name, price)
```

需要注意的是，如果不加干预，F# 编译器会将 diner 实例推断为 string * string * float list 类型，而不是 RestaurantMenu 类型，这就是为什么本示例中的声明需要类型标注的原因。

同样需要注意的是，系统中并未引入任何新功能，只是为已存在的类型赋予了一个新名称。该类型在编译期间会被“擦除”，因此任何试图在运行时查找类型缩写名称的尝试（例如通过反射）都会失败。类型缩写只是为源代码增加了一定的可读性。

类型缩写也可用于元组以外的类型；例如，如果经验表明无符号 32 位整数有更好的名称，则可以这样命名：

```
type ui32 = System.UInt32
```

然而，盲目重命名现有类型应谨慎进行——毫无思考地重命名类型可能会降低代码的可读性，而不是提高它。

## 枚举类型

要创建与 C# 或 Visual Basic 中枚举类型等价的类型，F# 使用了一些与之前见过的略有不同的语法；由于此代码向程序中引入了新类型，因此使用关键字 type，然后以类似模式匹配语法（将在第 6 章中探讨）的形式列出枚举类型的各种可能性：

```
type Soda =
    | Coke = 1
    | DietCoke = 2
    | SevenUp = 3
```

与 C# 或 Visual Basic 中的枚举类型不同，F# 在创建枚举时要求为每个可能的情况显式赋值——这是因为在 CLR 的视角下，枚举类型只是建立在更基本类型（通常是无符号 int32）之上的占位符。（F# 为其自身的枚举类型概念提供了一种更好的类型和更优雅的语法，称为判别联合类型，将在下一节中探讨。）

枚举类型中的每个情况都必须是 .NET 枚举允许的基础类型之一的常量值：sbyte、byte、int16、uint16、int32、uint32、int64 或 uint64，或者 char。任何尝试使用该列表之外的类型都会导致错误。更重要的是，枚举中的每个情况都必须是相同的类型。

使用时，F# 编译器坚持使用与 C# 或 Visual Basic 中枚举类型语或多或少相符的语法，即，访问其值时，每次使用都必须显式限定类型名：

```
let drink = Soda.DietCoke
```

尝试直接使用值名称（例如直接使用 DietCoke）将会失败。特别是，在模式匹配结构中，直接使用这些值会生成警告，但更重要的是，无法产生所需的结果：

```
let drink = Soda.DietCoke
let message =
    match drink with
    | Coke -> "Ah, so refreshing!"
    | DietCoke -> "Just one calorie!"
    | _ -> "Bleah"
System.Console.WriteLine(message)
```

运行此代码时，无论 drink 中的值是什么，第一个匹配总是会成功。编写正确的模式匹配应如下所示：

```
let drink = Soda.DietCoke
let message =
    match drink with
    | Soda.Coke -> "Ah, so sweet!"
    | Soda.DietCoke -> "Just one calorie!"
    | _ -> "Bleah"
System.Console.WriteLine(message)
```

> 对于好奇的读者，F# 编译器之所以知道要强制执行这种类型限定访问，是因为 F# 编译器会在 Soda 类型上发出一个特性，即 RequiresQualifiedAccess 特性。这是一个 F# 特定的特性，仅由 F# 编译器识别；有关详细信息，请参见第 12 章。

由于枚举类型底层的值是另一个 .NET 原子值，并且其他 .NET 语言允许这样做，F# 允许通过在枚举值实例前加上原始类型，将枚举类型转换为其底层值：

```
let rawValue = int Soda.DietCoke
```

将其转换回来使用 enum-> 语法：

```
let rawInt = 2
let unknownDrink = enum<Soda>(rawInt)
let message =
    match unknownDrink with
    | Soda.Coke -> "Ah, so sweet!"
    | Soda.DietCoke -> "Just one calorie!"
    | _ -> "Bleah"
System.Console.WriteLine(message)
```

然而，这样做相对危险，就像在 C# 或 Visual Basic 代码中一样，因为原始值（前示例中的 rawInt）可以是任何可接受的 32 位整数值，而计算出的枚举类型不一定与传入的整数匹配。这使得枚举类型“不完美”，因为枚举类型可能持有其可接受值列表之外的值：

![](img/1a8325e3442402ea66a50047eacf6e46_112_0.png)

```
let rawInt = 20
let unknownDrink = enum<Soda>(rawInt)
let message =
    match unknownDrink with
    | Soda.Coke -> "Ah, so sweet!"
    | Soda.DietCoke -> "Just one calorie!"
    | Soda.SevenUp -> "Clear soda!"
    | _ -> "failup! This should never happen!"
System.Console.WriteLine(message)
```

代码片段 ComplexCompositeTypes.fs

不幸的是，对于编写此代码的程序员来说，不应该发生的事终将发生。

对于希望以标志样式组合值的情况（例如夏令营，营员们常常学习将苏打水混合在一起，那时被称为“自杀苏打水”），F# 允许在类型声明上使用 CLR System.Flags 特性，并为各个情况使用十六进制值：

```
[<System.Flags>]
type Soda =
    | SuicideSoda
    | Coke = 0x0001
    | DietCoke = 0x0002
    | SevenUp = 0x0004
    | Grenadine = 0x0008
```

这使 F# 程序员能够完全自由地创建他们完美的饮品：

```
let perfectDrink = SuicideSoda.Coke ||| SuicideSoda.Grenadine
```

然后可以使用典型的位掩码编码来提取构成完美饮品的值：

```
System.Console.WriteLine("It contains Coke? {0}",
    (if perfectDrink &&& SuicideSoda.Coke =
        SuicideSoda.Coke
    then "true" else "false"))
System.Console.WriteLine("It contains DietCoke? {0}",
    (if perfectDrink &&& SuicideSoda.DietCoke =
        SuicideSoda.DietCoke then "true" else "false"))
```

由于此处创建的枚举类型是 .NET 兼容的枚举类型，因此 System.Enum 定义的所有方法也可用于它们，有时可以简化对它们的操作：

```
let enumNames = System.Enum.GetNames(typeof<Soda>)
let enumValues = System.Enum.GetValues(typeof<Soda>)
```

虽然这当然是一种可接受的编程风格，但在 F# 中使用枚举类型与判别联合类型相比相形见绌，因此，枚举类型通常仅用于 F# 需要与 .NET 框架其余部分进行互操作的场景。

一般来说，F# 开发者不会编写许多这种“老派”的枚举类型，除非 F# 代码需要从其他 .NET 语言轻松访问；对于大多数目的，接下来描述的判别联合类型要强大和灵活得多。

## 判别联合类型

判别联合是一种特殊的类型，其可能值被限定在一组有界的可能值中，类似于 C# 或 Visual Basic 中枚举类型的工作方式，但具有大大增强的功能。与 C# 或 Visual Basic 中的枚举类型不同，判别联合不仅可以定义一组有界的值，还可以定义一组可接受值的类型。

例如，考虑“颜色”这一概念。颜色值可以有多种不同的格式：红/绿/蓝（RGB）三元色、青/品红/黄/黑（CMYK）四元值、十六种可能的基本颜色之一（红色、蓝色、深红色、深蓝色等），等等。在 C# 中，要捕捉所有这些不同的可能性是困难的，因为每种不同的表示都必须建模为单独的类，所有这些类都继承自一个基 Color 类，其唯一目的是充当各种派生类型的占位符。

然而，在 F# 中，这种类型自然属于判别联合的能力范围。首先，捕捉 Color 是几个预定义值之一的想法相当容易：

```
type Color =
    | Black
    | White
    | Cyan
    | Gray
    | Green
    | Magenta
    | DarkBlue
    | Red
    | White
    | Yellow
```

出乎意料的是，它相对容易使用，特别是因为与枚举类型相比，F# 类型推断器可以更确定判别联合值的使用方式：

```
let c = Black
System.Console.WriteLine(c)
```

不幸的是，这会产生相当令人失望的输出（CompositeComplexTypes+Color，假设此代码是从“CompositeComplexTypes.fs”编译而非在交互窗口或 FSI.exe 中运行），因此幸运的是，判别联合与模式匹配的配合比枚举类型更好：

```
let message =
    match c with
    | Black -> "Black"
    | _ -> "Not black"
System.Console.WriteLine(message)





然而，正如任何室内设计学生都会指出的，世界上的颜色远不止这九种，尽管尝试在单个判别联合案例中列出所有颜色可能是一个有趣的练习，但去当地艺术品商店（或杂货店）买一盒128色蜡笔可能会很快让人放弃这个尝试。（Seashell真的是一种颜色吗？）幸运的是，判别联合不仅允许你在其中定义离散元素，如前所示，还允许一些“类型案例”，可以将数据元素附加到其中：

```fsharp
type Color =
    | Black
    | White
    | Cyan
    | Gray
    | Green
    | Magenta
    | NavyBlue
    | Red
    | Blue
    | Yellow
    | RGB of int * int * int
    | CMYK of int * int * int * int
```

现在，除了拥有基本颜色之外，判别联合还允许用户使用多种不同的颜色表示方案来描述颜色：

```fsharp
let c = RGB(0,0,0)
```

同样，判别联合在模式匹配中表现出色，无论使用基本颜色名称还是其对应的RGB或CMYK值，都能相对容易地生成漂亮的字符串：

![](img/1a8325e3442402ea66a50047eacf6e46_114_0.png)

```fsharp
match c with
    | Black | RGB(0, 0, 0) -> "Black"
    | White | RGB(255, 255, 255) -> "White"
    | Red | RGB(255, 0, 0) -> "Red"
    | Blue | RGB(0, 0, 255) -> "Blue"
    | Cyan | RGB(64, 128, 128) -> "Cyan"
    | Gray | RGB(192, 192, 192) -> "Gray"
    | Green | RGB(0, 255, 0) -> "Green"
    | Magenta -> "Magenta"
    | Yellow -> "Yellow"
    | RGB(r, g, b) ->
        System.String.Format("({0},{1},{2})",
            r, g, b)
    | CMYK(c, m, y, k) ->
        System.String.Format("({0},{1},{2},{3})",
            c, m, y, k)
```

实际上，这段代码可能应该“与”判别联合类型“保持在一起”，作为按需生成RGB三元组（作为int * int * int元组）的一种方式；幸运的是，判别联合像结构体一样，可以在其上定义自定义方法，使用第8章中描述的语法：

```fsharp
type Color =
    | RGB of int * int * int
    | CMYK of int * int * int * int
    | Black
    | Blue
    | Green
    | Red
    | White
    | Cyan
    | Gray
    member this.RGBValue =
        match this with
        | RGB(r, g, b) -> (r, g, b)
        | Red -> (255, 0, 0)
        | Green -> (0, 255, 0)
        | Blue -> (0, 0, 255)
        | Black -> (0, 0, 0)
        | White -> (255, 255, 255)
        | Cyan -> (64, 128, 128)
        | Gray -> (192, 192, 192)
        | CMYK(c, m, y, k) ->
            failwith "I have no idea how to do this"
```

可以想象类似的方法来返回给定颜色的CMYK值。（返回字符串表示，即`ToString()`方法的工作，将推迟到覆盖基类方法——在此例中为`System.Object`——的内容在第9章中介绍。）

需要注意的是，F#编译器可以帮助进行模式匹配，通过求值来确保匹配子句中满足所有可能的匹配，这是编译器无法对枚举类型做到的，因为枚举类型的“不完整性”（这意味着枚举类型可以凭空创建，因为它们只不过是常量数值上的常规名称）。

判别联合在定义基于树的结构时也非常常见，例如在语言设计和解析中常用的结构，或任何层次结构中。

```fsharp
type BinaryTree =
    | Node of BinaryTree * obj * BinaryTree
    | Empty
```

这是因为，如所示，判别联合允许定义包含递归定义的案例，例如`Node`是一个三部分元组，存储的数据元素以及左节点和右节点，它们可以是额外的`Node`或`Empty`。遍历这棵树成为一个相对容易的练习，可以使用第8章中描述的成员方法语法或第13章中描述的模块级函数语法：

```fsharp
type BinaryTree =
    | Node of obj * BinaryTree * BinaryTree
    | Empty
    member bt.Contents =
        match bt with
        | Empty -> ""
        | Node(data, left, right) ->
            "(" + left.Contents + ")" +
            "." + data.ToString() + "." +
            "(" + right.Contents + ")"
```

然后使用这棵树可以相对容易：

```fsharp
let authorTree =
    Node("Ted",
        Node("Aaron",
            Empty,
            Empty),
        Node("Talbott",
            Node("Rick", Empty, Empty),
            Empty))
System.Console.WriteLine(authorTree.Contents)
```

当与高阶函数（在第13章中描述）结合时，对树中的元素进行操作变得轻而易举：

```fsharp
type BinaryTree =
    | Node of obj * BinaryTree * BinaryTree
    | Empty
member bt.Contents =
    match bt with
    | Empty -> ""
    | Node(data, left, right) ->
        "*(" + left.Contents + ")" +
        "" + data.ToString() + "" +
        "*(" + right.Contents + ")*"
member bt.iter (fn : obj -> unit) =
    match bt with
    | Empty -> ()
    | Node(data, left, right) ->
        left.iter(fn)
        fn(data)
        right.iter(fn)
```

```fsharp
authorTree.iter(System.Console.WriteLine)
```

鉴于前面的authorTree示例，这将打印Aaron、Ted、Rick和Talbott。如果需要，可以添加右递归下降或其他树遍历路径。

需要注意的是，F#编译器将前面的代码转换为面向对象开发者所要求的几乎完全相同的构造：BinaryTree类型成为抽象基类，定义了两个子类Node和Empty，因此在期望BinaryTree类型的地方可以传递其中任何一个。此外，从基类继承了一个Is属性，因此给定任何BinaryTree实例，我们可以调用IsNode或IsEmpty来确定它是否是这两种类型之一。除此之外，由于Empty案例不包含其他数据，它可以通过单例实例来表示，F#编译器通过创建一个隐藏在名为（不出所料）Empty的静态属性后面的单个实例来处理此问题。

请记住，大多数时候，F#开发者不需要知道判别联合与底层CLR对应关系的所有这些细节——事实上，我们可以争辩说，心中牢记所有这些细节会分散F#开发者的注意力。提及此事有两个目的：一是，看到语言构造如何与CLR对应有时可以提供关于其用途的洞察；二是，这是F#语言希望从开发者那里“隐藏”事物编译的物理细节的一个示例，以减少开发者必须牢记的复杂性数量。

在一些面向对象纯粹主义者可能视为异端断言的事情中，一些传统在面向对象语言中使用基于继承的类树表示的更简单的层次结构，可以使用判别联合更容易地建模：

```fsharp
type Employee =
    | Grunt of string
    | Manager of string * Employee list
member e.Name =
    match e with
    | Grunt(n) -> n
    | Manager(n, _) -> n
```

由于这是一个判别联合，确定给定Employee有多少员工为其工作变得微不足道，Grunts返回空列表（毕竟，如果一个人是杂兵，他就没有直接下属）：

```fsharp
type Employee =
    | Grunt of string
    | Manager of string * Employee list
member e.Name =
    match e with
    | Grunt(n) -> n
    | Manager(n, _) -> n
member e.Subordinates =
    match e with
    | Grunt(_) -> []
    | Manager(_, es) -> es
```

通过明智地应用递归、高阶函数和模式匹配，这可以变得更简单，以便绝对轻松地计算给定Employee的帝国规模：

```fsharp
type Employee =
    | Grunt of string
    | Manager of string * Employee list
member e.Name =
    match e with
    | Grunt(n) -> n
    | Manager(n, _) -> n
member e.Subordinates =
    match e with
    | Grunt(_) -> []
    | Manager(_, es) -> es
member e.Empire =
    match e with
    | Grunt(_) -> []
    | Manager(_, es) ->
        List.collect
        (fun e : Employee -> e.Empire) es
```





直截了当地说，任何传统面向对象开发者会考虑使用组合模式（Composite pattern，来自 Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides 合著的《可复用面向对象软件的基础：面向对象设计模式》，也称为 GoF 书籍）的场景，大多可以用判别联合（discriminated union）来替换，并得到更小的代码库。

判别联合也让状态模式（State pattern，同样来自 GoF 书籍）的编码和实现变得简单：

```
type State =
  | New
  | Opened
  | Closed
member s.Open() =
  match s with
  | New => Opened
  | Opened => Opened
      failwith "Error to Open an Opened state"
  | Closed => Opened
member s.Close() =
  match s with
  | New =>
      failwith "Error to Close a New state"
  | Opened => Closed
  | Closed => Closed
```

同样，得益于 F# 编译器在模式匹配构造中能进行的编译器检查，如果向判别联合中添加了新状态，任何未能包含该新状态的模式匹配代码都会立即触发编译器错误。

## 结构体

结构体，在 .NET 术语中也称为“值类型”，并非传统意义上的对象。相反，值类型是旨在托管在其他对象内部，或足够简单以表示真实、可触摸值（如数字）的类型。所有 .NET 原始类型都是值类型——这是 .NET 团队的一个刻意设计决策，专门为了让 .NET 环境避免 Java 所具有的两极分化的类型系统，同时仍能避免完整对象所伴随的开销（例如垃圾回收）。

> 有关 .NET 值类型的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/34dy8tws(VS.71).aspx。

在 F# 中创建值类型时，type 关键字再次派上用场，如下所示，用于表示 2D 图表上笛卡尔点的值类型：

```
[<Struct>]
type Point =
  member this.X = 0
  member this.Y = 0
```

这里需要强调几点。首先，应用于类型声明的 F# 自定义特性 `Struct` 才是将其定义为 .NET 值类型的关键——如果省略它，该类型将被定义为一个完整的类，隐式继承自 `System.Object`（正如所有优秀的类所做的那样），而不是作为值类型隐式继承自 `System.ValueType` 并拥有必要的 CLR 支持来将其视为值类型（例如，当作为方法中的局部变量声明时，它存储在堆栈上，等等）。

其次，此类型有两个可用成员 `X` 和 `Y`，在此情况下，它们被定义为返回常量值 `0`。这些将被编译为值类型上的只读属性，F# 开发者无需进行任何额外工作——这支持 F# 的愿望，即让 .NET 开发者无需担心字段与属性等低级“物理”细节（在该等细节无关紧要时）。还要注意两个成员声明中的 `this` 前缀——这个自我标识符的作用与 C# 中的 this 或 Visual Basic 中的 `Me` 相同，只不过 `F#` 允许开发者选择该前缀的样式。因此，如果我们认为这样能让代码更易读，可以将前面的代码重写如下：

```
[<Struct>]
type Point =
    member pt.X = 0
    member p.Y = 0
```

重要的是要认识到，F# 编译器将自我标识符名称“限定”在成员声明本身，因此如果为不同成员使用不同的自我标识符名称有意义，大可放心这么做。（不过，你很难说服其他 F# 开发者这是个好主意。）来自 C# 背景的开发者建议继续使用 this 作为常见的自我标识符前缀，而来自 Visual Basic 背景的开发者建议继续使用 me。（来自 Perl 背景的开发者大概就无可救药了。）

使用 Point 值类型很简单：

```
let origin = new Point()
System.Console.WriteLine("Point = {0}, {1}", origin.X, origin.Y)
```

然而，目前的 Point 并不是一个有用的值类型，因为它在构造时缺乏设置图表 X 和 Y 坐标值的方法。通常，这是通过构造函数完成的：

```
[<Struct>]
type Point(x : int, y : int) =
    member pt.X = x
    member pt.Y = y
```

现在，事情开始与其他 .NET 语言真正分道扬镳；在此例中，“主构造函数”在类型名称旁内联声明，并接受两个参数，两者均为 32 位有符号整数值。请注意，这些参数随后在各自的属性成员中被使用；默默地，F# 编译器已捕获构造函数的参数，并将值存储为同名字段（分别为 `x` 和 `y`），以便在类型中稍后使用。

使用带有新构造函数的 Point 类型很简单：

```
let notOrigin = new Point(12, 12)
System.Console.WriteLine("Point = {0}, {1}", notOrigin.X, notOrigin.Y)
```

请注意，因为这是一个值类型，且 CLR 要求如此，值类型始终会定义一个无参数构造函数：

```
let origin = new Point()
System.Console.WriteLine("Point = {0}, {1}", origin.X, origin.Y)
```

这有两个含义——这意味着每个创建的值类型都有一个无参数构造函数，无论我们是否定义过一个；同时也意味着我们无法定义自己的无参数构造函数，即使我们想要。（CLR 坚持要求值类型的无参数构造函数对值类型的全部内容执行零位模式初始化。如果我们能定义自己的无参数构造函数，该约束可能会被违反。）

迄今为止尝试使用 Point 类型的开发者会注意到，Point 类型是一个只读值；尝试更改 X 或 Y 的值会导致编译器错误。通常，这对值类型来说是更可取的，因为这不仅有助于强制实施一定程度的线程安全，而且坦率地说，这也很合理——我们不会改变数字 1 来保存新值，而是以某种方式操作它并存储那个新值：

```
let newPoint = new Point(notOrigin.X - 6, notOrigin.Y - 6)
System.Console.WriteLine("Point = {0}, {1}", newPoint.X, newPoint.Y)
```

然而，有时 .NET 开发者坚持要求值类型必须具有可变语义，F# 通过使用 mutable 修饰符支持这一点：

```
[<Struct>]
type MutPoint =
    val mutable X : int
    val mutable Y : int
```

然而，这样做意味着值类型不能有自定义构造函数。F# 还会通过强制开发者在构建可变 Point 实例时使用 mutable 关键字，以及要求使用不同的语法来执行破坏性更新（C# 和 Visual Basic 开发者称之为“赋值”）以设置值类型 X 和 Y 成员的值，来惩罚偏好可变性的开发者：

```
let mutable mutPt = new MutPoint()
mutPt.X <- 10
mutPt.Y <- 10
System.Console.WriteLine("Point = {0}, {1}",
    mutPt.X, mutPt.Y)
```

请注意，使用这种形式时，F# 编译器生成的代码会大不相同——x 和 y 成员现在将生成为公共可访问的字段，而不是读/写属性。（将 x 和 y 显式定义为读/写属性的语法在第 8 章中给出。）

这一切旨在帮助 F# 开发者“默认”使用不可变对象和类型，如第 14 章中更详细所述，同时仍允许访问 .NET 中“旧式”的做法。一般来说，初学者 F# 开发者最好尽早尽可能地采用不可变方法。

顺便说一句，从技术上讲，我们之前关于自定义特性 `[<Struct>]` 使此类型声明成为值类型的话并不完全准确；如果你选择，可以使用替代的 F# 语法：

```
type AnotherPoint(x : int, y : int) =
    struct
        member pt.X = x
        member pt.Y = y
    end
```

一些开发者可能认为这比带特性注解的版本更易读，而另一些人则更喜欢之前的语法。使用哪种在审美上更吸引人即可；不过，就撰写本文时而言，基于特性的版本似乎在 F# 开发者中更为广泛接受。

结构体可以在其上定义方法、属性、静态成员和其他成员类型，如第 8 章所述，不过一般来说，值类型应相对“轻量”，仅支持那些使使用值类型更加容易的操作。此外，虽然结构体不能从其他基类继承（这是底层 CLR 强制执行的限制），但它们可以重写基类中定义的方法；鉴于 F# 已经对 Equals() 和 GetHashCode() 做得不错，剩下唯一可重写的成员就是 ToString()，其语法在第 9 章中有描述。不过，作为预览，它出现在这里，并附带 Point 的完整定义：

```
[<Struct>]
type Point(x : int, y : int) =
    struct
        member pt.X = x
        member pt.Y = y
    override pt.ToString() =
        System.String.Format("({0},{1})", x, y)
```

### 值类型的隐式成员

经验丰富的 .NET 开发者可以回想，值类型有一些它从 System.Object 通过 System.ValueType 继承的成员；尽管我们将继承和重写方法的完整讨论推迟到第 9 章，但重要的是要注意，F# 创建的值类型遵循值类型的一般契约，并定义一个 Equals() 方法，该方法自动执行结构相等性比较：

```
let a = new Point(12, 12)
let b = new Point(12, 12)
System.Console.WriteLine("a = b? {0}",
    if (a = b) then "yes" else "no")
System.Console.WriteLine("a.Equals(b)? {0}",
    if (a.Equals(b)) then "yes" else "no")
```

由此可知，F# 也能像确定相等性一样轻松地确定不等性：

```
System.Console.WriteLine("a <> b? {0}",
    if (a <> b) then "yes" else "no")
```

不过，F# 还可以进行一些推断的关系性比较：

```
let c = new Point(6, 12)
let d = new Point(18, 12)
let e = new Point(12, 6)
let f = new Point(12, 18)
System.Console.WriteLine("a > c? {0}",



```
if (a > c) then "yes" else "no") // yes
System.Console.WriteLine("a > d? {0}",
if (a > d) then "yes" else "no") // no
System.Console.WriteLine("a > e? {0}",
if (a > e) then "yes" else "no") // yes
System.Console.WriteLine("a > f? {0}",
if (a > f) then "yes" else "no") // no
System.Console.WriteLine("a < c? {0}",
if (a < c) then "yes" else "no") // no
System.Console.WriteLine("a < d? {0}",
if (a < d) then "yes" else "no") // yes
System.Console.WriteLine("a < e? {0}",
if (a < e) then "yes" else "no") // no
System.Console.WriteLine("a < f? {0}",
if (a < f) then "yes" else "no") // yes
```

F# 编译器之所以能做到这一点，是因为它定义值类型以实现标准 .NET 接口 System.Collections.IComparer，并使用 Microsoft.FSharp.Core.LanguagePrimitives 中定义的“泛型比较器”来逐个字段比较值类型中的各个字段，一旦发现两个正在比较的值类型之间存在差异，就会立即返回“大于”或“小于”。对于许多类型，例如我们的 Point 示例，这已经足够了。不过，总的来说，依赖内置比较逻辑不如显式定义 Points 之间的关系可取，因此如果需要这种关系比较，则应在 Point 上显式定义这些运算符，如第 9 章所述。

顺便说一句，生成的值类型还实现了标准 .NET 接口 System.Collections.IEqualityComparer，以便 F# 值类型在存储于 .NET 集合时能“和谐共处”。

同样，F# 定义了一个 GetHashCode() 方法，在计算值类型的哈希码时会考虑值类型的内部位模式。

```
System.Console.WriteLine("a.GetHashCode() = {0}",
a.GetHashCode())
System.Console.WriteLine("b.GetHashCode() = {0}",
b.GetHashCode())
System.Console.WriteLine("a hash = b hash? {0}",
a.GetHashCode() = b.GetHashCode()) // true
```

请注意，这意味着如果在 GetHashCode() 调用之间值类型的内部内容发生了变化，返回的哈希码可能会不同——这又是一个优先使用不可变值类型的原因。

## 结构体与模式匹配

总的来说，结构体与模式匹配不太兼容；当以看似最自然的方式在模式匹配中使用结构体时，编译器会报错：

```
let message =
match a with
| Point(0, 0) -> "You're at the origin!"
| Point(12, 12) -> "You're at 12, 12"
| Point(_, _) -> "Who knows where you are?"
// "The pattern discriminator 'Point' is not defined"
```

总的来说，让 `structs` 与模式匹配配合使用的最简单方法是将值类型的成员拆解为元组（如果值类型可以轻松转换为基础原始类型，例如 int32，则可转换为其他原始类型），然后对该元组进行匹配，如下所示：

```
let newPoint = new Point(0,0)
let message =
    match (newPoint.X, newPoint.Y) with
    | (0, 0) -> "You're at the origin!"
    | (_, 12) -> "You're at 12, 12!"
    | (_, _) -> "Who knows where you are?"
System.Console.WriteLine(message)
```

或者，可以定义一个主动模式规则，描述在模式匹配期间如何转换为值类型，如第 6 章所述：

```
let (|Point|) (x : int, y : int) (inPt : Point) =
    inPt.X = x && inPt.Y = y
let message =
    match newPoint with
    | Point(0, 0) true -> "You're at the origin!"
    | Point(12, 12) true -> "You're at 12,12!"
    | _ -> "Who knows where you are?"
System.Console.WriteLine(message)
```

不同的 F# 开发者倾向于选择其中一种，具体取决于情况的审美偏好。

## 记录类型

记录类型在元组和经典“类”类型之间处于中间位置，后者如经典面向对象语言中所定义。元组是一种轻量级的数据捆绑，但元组的问题在于其成员没有名称，整个类型也没有名称：

```
let ted = ("Ted", "Neward", 38)
let aaron = ("Aaron", "Erickson")
let rick = ("Rick", "Minerich", "I'd rather not say")
```

如第 5 章所述，每个元组都是完全不同类型的实例，因为元组的内容不同。我们可以通过创建单案例判别联合来为元组类型命名，并更容易确保各作者至少具有相同的基本结构：

```
type Author =
    | Author of string * string * int

let ted = Author("Ted", "Neward", 38)
let aaron = Author("Aaron", "Erickson", 35)
let rick = Author("Rick", "Minerich", 0)
```

但不幸的是，这并不能很好地隐藏数据存储在元组中的事实，而且元组中各组成元素缺乏任何形式的每原子“名称”，这意味着误解仍然可能发生：

```
let talbott = Author("Crowell", "Talbott", 35)
```

或许更令人不安的是，从元组中提取单个元素可能会很痛苦，例如当我们想要显示作者的名字时：

```
let authors = [
    Author("Ted", "Neward", 38);
    Author("Aaron", "Erickson", 35);
    Author("Rick", "Minerich", 0);
    Author("Crowell", "Talbott", 35)
]
for a in authors do
    match a with
    | Author(first, last, age) ->
        System.Console.WriteLine("Hello, {0}", first)
```

尽管模式匹配非常有用且强大，但我们并未对其情有独钟，以至于每次想要从底层元组中提取值时都必须使用它。诚然，我们可以在判别联合上定义属性来为元组中的每个元素做到这一点，如下所示：

```
type Author = |
    Author of string * string * int
member a.FirstName =
    match a with
    | Author(first, _, _) -> first
member a.LastName =
    match a with
    | Author(_, last, _) -> last
member a.Age =
    match a with
    | Author(_, _, age) -> age
```

但这开始显得繁琐且容易出错，与之相比，直接将 `Author` 定义为值类型看起来简单得多。

我们真正想要的是一个类似元组的简单结构，但可以为其命名，并且其组成元素也可以命名：

```
type AuthorRecord =
    { FirstName : string
      LastName : string
      Age : int }
```

这就是 F# 所称的“记录类型”，在许多方面，它看起来像一个标准 .NET 类。尽管存在这种相似性，记录类型相对于标准类仍有一些优势，最显著的是其使用方式：

```
let ted = { FirstName = "Ted"; LastName = "Neward"; Age = 38 }
System.Console.WriteLine("Hello, {0}", ted.FirstName)
```

与传统类不同，记录类型并非仅因为程序员在“new”表达式中使用类型名而被识别为记录类型，而是因为 F# 编译器会检查括号表达式中各个命名元素，并发现它们与声明的记录类型一一对应。这意味着如果开发者忘记提供其中某个命名元素，将导致编译器错误：

```
let aaron = { FirstName = "Aaron"; LastName = "Erickson" }
```

编译器会拒绝上述代码，并报错：未为类型‘ComplexCompositeTypes.AuthorRecord’的字段‘Age’提供赋值。这为我们提供了元组类型所缺乏的类型安全性，此外还有一个额外的好处：

```
let talbott = (
    LastName = "Crowell"; FirstName = "Talbott"; Age = 35 )
```

因为字段是按名称标识的，所以可以按任何顺序初始化，只要在构造时最终包含所有字段即可。

不过，这里有一个需要注意的地方。因为我们依赖 F# 编译器根据所用字段推断记录类型的能力，如果存在两个具有相同组成字段的记录类型，编译器将很难将两者区分开：

```
type ProgrammingLanguage =
    { Name : string
      YearsInUse : int }
type SpokenLanguage =
    { Name : string
      YearsInUse : int }
```

不幸的是，编译器并不总会在存在歧义时通知开发者——它可能会简单地选择匹配的第一个（或最后一个）记录类型：

```
let english = { Name = "English"; YearsInUse = 1000 }
System.Console.WriteLine( "english IS-A {0}",
    english.GetType()) // SpokenLanguage
let fsharp = { Name = "F#"; YearsInUse = 5 }
System.Console.WriteLine( "fsharp IS-A {0}",
    fsharp.GetType()) // SpokenLanguage
```

在这种情况下，程序员必须在使用字段时显式指定类型名以消除歧义：

```
let englishLanguage = {
    SpokenLanguage.Name = "English"
    SpokenLanguage.YearsInUse = 1000
}
System.Console.WriteLine( "english IS-A {0}",
    englishLanguage.GetType()) // SpokenLanguage
let fsharp = {
    ProgrammingLanguage.Name = "F#"
    ProgrammingLanguage.YearsInUse = 5
}
System.Console.WriteLine( "fsharp IS-A {0}",
    fsharp.GetType()) // ProgrammingLanguage
```

记录类型在创建实例时也有一个优势，即语言允许对记录进行“克隆”：可以使用另一个同类型记录类型实例的值作为默认值来创建记录类型实例：

```
type Person =
    FirstName : string
    LastName : string
    FavoriteColor : string
let ted = {



FirstName = "Ted",
LastName = "Black",
FavoriteColor = "Black"
)
let michael = ( ted with FirstName = "Michael" )
let matthew = ( ted with FirstName = "Matthew" )

这会生成三个 Person 实例，每个实例的 LastName 都设置为 "Neward"，FavoriteColor 都设置为 "Black"。当然，如果后续代码将其中某个实例的 FavoriteColor 设置为 "Red"，另外两个实例不受影响。

与其他 F# 类型一样，记录类型也可以在其上定义成员，例如：

```
type Person =
    string
    LastName : string
    member p.FullName =
        System.String.Format("{0} {1}",
            p.FirstName, p.LastName)
```

记录类型还可以用作模式匹配的一部分，例如：

```
let people = [
    ted; matthew;
    { FirstName="Aaron"; LastName="Erickson";
      FavoriteColor="White" }
    { FirstName="Rick"; LastName="Minerich";
      FavoriteColor="Blue"; }
    { FirstName="Talbott"; LastName="Crowell";
      FavoriteColor="Red" }
]
```

```
for n in people do
    match n with
    | { Person.LastName = "Neward" } ->
        System.Console.WriteLine("Hi, {0}!", n.FirstName)
    | _ ->
        System.Console.WriteLine("Who are you, {0}?",
            n.FullName)
```

相比传统类，这是一个优势，因为传统类必须要么被解构为原始类型，要么使用主动模式规则来构建。

默认情况下，记录类型的成员字段是不可变的；如果需要一个具有可变字段的记录类型实例，则必须再次应用 `mutable` 关键字：

```
type MutPerson =
    ( mutable FirstName : string
      mutable LastName : string
      mutable Age : int )
```

记录类型的并非所有成员都需要是可变的；挑选那些需要可变的成员，其余保持不可变：

```
type MutPerson =
    { FirstName : string
      LastName : string
      mutable Age : int
      mutable Spouse : MutPerson )
```

但是，与其他关于（不）可变性的讨论一样，一般偏好在证明可变性的必要性之前，优先使用不可变性。

## 记录类型的隐式成员

与值类型一样，F# 免费提供一些常见成员的实现。具体来说，与值类型一样，F# 编译器基于结构相等性推断出 Equals() 和 GetHashCode() 的实现——也就是说，如果两个记录类型实例是同一种记录类型，并且按字段逐一包含相同的内容，则它们被视为相等并具有相同的哈希码。此外，与值类型一样，可以推断出一定量的关系比较代码，从而使简单的记录类型能够相互比较：

```
let a = ( FirstName="Ted", LastName="Neward"; Age=38 )
let b = ( FirstName="Ted", LastName="Neward"; Age=38 )
System.Console.WriteLine( "a = b ?",
if a = b then "yes" else "no" )
System.Console.WriteLine( "a.Equals(b) ?",
if a.Equals(b) then "yes" else "no" )
System.Console.WriteLine( "a <> b ?",
if a <> b then "yes" else "no" )
```

与值类型一样，比较是按字段逐一进行的；如果需要对各种操作有更多控制，请直接在记录类型上声明并实现这些成员。

### 摘要

F# 定义了一些有用的构造，它们充当通向完整类类型的一种“铺垫”，这些类型通常非常有用，可作为类层次结构的补充或替代。枚举类型通常仅在与其他 .NET 语言的互操作场景中有用，除非需要标志和多情况值。判别联合是表示一组有界类型和数据值（定义每个有界情况）的一种非常强大的方式。值类型在 .NET 环境中定义新“原始类型”很有用。记录类型提供一种“轻量级类”能力，可作为带有某些内置行为的“命名元组”类型非常强大。

但是，当 .NET 开发者需要的不亚于一个完整的类类型时，F# 支持此类定义，如下一章所述。

## 类

### 本章内容

- 定义类
- 创建字段和构造函数
- 声明成员
- 使用访问修饰符
- 使用类型扩展

对于有经验的 C# 或 Visual Basic 开发者来说，这一章很可能是本书迄今为止概念上最不新鲜的内容——正如 F# 参考文档明确指出的那样，面向对象编程是 .NET 生态系统的主导范式，类是 .NET 开发者组织代码的核心手段。因此，类和对象是（或至少应该是）熟悉的领域，F# 支持其他语言提供的完整面向对象功能。虽然 F# 语法经常以更简洁的方式表达相同概念，但总体而言，有 C# 或 Visual Basic 对象经验的开发者会发现 F# 中的类是一个平稳的过渡。

一个更大的危险潜伏着——作为对象与函数的融合，F# 提供的远不止是构建面向对象应用程序的“另一种语法”。就像 C++ 的危险在于将其用作“更好的 C”而未看到其更深层的能力一样，对初学者 F# 开发者的危险在于将其用作“更好的 C#”而未看到对象设施之外的内容，从而忽略了对象与函数综合的潜在力量。

### 基础

要创建一个新的空类，F# 再次使用 `type` 关键字，并使用 `class`/`end` 标记来指示类声明的开始和结束：

```
type Example =
    class
    end
```

这将向程序集中引入一个新类，尽管它没什么用。因为类通常没有状态或行为（通常两者都有）就没什么用，所以我们首先应该在类中引入某种状态。

### 字段

向 F# 类中引入字段的最简单方法是通过 `val` 关键字，它需要一个类型注解来指示字段应持有的类型：

![](img/1a8325e3442402ea66a50047eacf6e46_129_0.png)

```
type Person =
    class
        val firstName : string
        val lastName : string
    end
```

代码片段 Class.fs

然而，与 C# 和 Visual Basic 开发者可能认为显而易见的情况相反，`val` 构造在定义的类中引入的不仅仅是一个字段。它还会引入一个同名的只读属性，隐式返回该名称字段中持有的值。

应当指出，先前展示的 `class` 和 `end` 标记仅在类内部没有成员时才需要，这是一种确实罕见的情况。当存在成员时，可以完全省略这些标记：

```
type Person =
    val firstName : string
    val lastName : string
```

F# 编译器将推断要编译的实际类型（`class`、`interface` 或 `struct`）。然而，由于推断有时会出错，F# 提供了一组自定义属性，以明确此类型的编译形式，因此前面代码最常见的声明形式将如下所示：

```
[<Class>]
type Person =
    val firstName : string
    val lastName : string
```

默认情况下，遵循 F# 语言的一般风格，此类型中描述的字段是不可变的，初始化后不能更改。要将其变为可变字段，F# 要求字段声明使用 `mutable` 关键字修饰，并且对字段的任何修改都需要使用“破坏性更新”运算符（左箭头运算符，写作 `<-`）进行：

```
[<Class>]
type Person =
    val firstName : string
    val mutable lastName : string
```

此时，尽管类型已定义，但不存在允许创建其实例的方法。与 C# 或 Visual Basic 语言不同，F# 编译器不会自动创建构造函数方法。因此，这项工作留给我们来完成。




## 构造函数

回顾面向对象世界中的知识，构造函数是在创建对象实例时调用的方法，其目的是使用对象正常运作所需的必要数据来初始化该对象实例。作为良好的面向对象公民，F# 自然提供了使用 new 关键字和类型推断参数列表来定义构造函数的功能：

```
[<Class>]
type Person =
    val firstName : string
    val mutable lastName : string
    new (fn, ln) = { firstName = fn; lastName = ln }
```

代码片段 Class.fs

通常，一个类可能需要不止一个构造函数，只要构造函数的方法签名在参数数量或类型上相互区分，该类就可以拥有任意数量的构造函数：

```
[<Class>]
type Person =
    val firstName : string
    val mutable lastName : string
    new () = { firstName = ""; lastName = "" }
    new (fn, ln) = { firstName = fn; lastName = ln }
```

代码片段 Class.fs

通常情况下，一个构造函数常常希望“链式调用”另一个构造函数，以减少构造函数内重复逻辑的可能性。在 F# 中，这可以这样实现：

```
[<Class>]
type Person =
    val firstName : string
    val mutable lastName : string
    new () = Person ("", "")
    new (fn, ln) = { firstName = fn; lastName = ln }
```

代码片段 Class.fs

如果一个链式构造函数（如之前定义的无参数构造函数）希望在链式构造函数调用后执行一些额外逻辑，可以通过追加关键字 then 并定义一个缩进正确的代码块来实现：

```
[<Class>]
type Person =
    val firstName : string
    val mutable lastName : string
    new () = Person ("", "") then
        System.Console.WriteLine("In Example ctor")
    new (fn, ln) = { firstName = fn; lastName = ln }
```

代码片段 Class.fs

周期性地，构造函数中编写的代码可能希望引用正在实例化的对象。F# 不会预定义一个“特殊名称”来标识方法、属性或构造函数正在操作的对象，就像 C# 或 Visual Basic 中的 this 或 Me 引用那样。相反，F# 使用在构造函数或成员上显式声明的自标识符。对于构造函数，自标识符是在构造函数声明之后但其主体之前使用 as 子句来完成的：

```
[<Class>]
type Person =
    val firstName : string
    val mutable lastName : string
    new () as this = Person("", "") then
        System.Console.WriteLine("**")
    System.Console.WriteLine(this)
    new (fn, ln) = { firstName = fn; lastName = ln }
```

代码片段 Class.fs

如果存在 as 子句且引入的名称从未使用（就像前面示例中主构造函数上的子句那样），编译器会发出警告。使用的名称作用域限定在构造函数或类主体中（视情况而定），且不必相同：

```
[<Class>]
type Person =
    val firstName : string
    val mutable lastName : string
    new () as this = Person("", "") then
        System.Console.WriteLine("**")
    System.Console.WriteLine(this)
    new (fn, ln) = { firstName = fn; lastName = ln }
    new (fn) = Person(fn, "")
    new (fn, ln) = { firstName = fn; lastName = ln }
```

一般来说，大多数类都会定义一个所有其他构造函数都委托给它的主构造函数，例如前面示例中的两个参数的版本。为了体现这一点，F# 鼓励定义主构造函数，其签名出现在类型定义行上，位于类中所有其他成员之上：

```
// NOTE. This will not compile as-is
[<Class>]
type Person(fn, ln) =
    val firstName : string
    val mutable lastName : string
    new () as this = Person("", "") then
        System.Console.WriteLine("**")
    new (fn, ln) = { firstName = fn; lastName = ln }
```

不过，这样做时，会突然触发几件事。

首先，编译器会对两个 val 声明的字段定义提出异议——它会指出它们需要同时设为可变并标记 DefaultValue 自定义特性，这很容易做到：

```
[<Class>]
type Person(fn, ln) =
    [<DefaultValue>]
    val mutable firstName : string
    [<DefaultValue>]
    val mutable lastName : string
    new () as this = Person("", "") then
    System.Console.WriteLine(this)
```

不过，F# 编译器对主构造函数也做了一些有趣的事情——几件“事情”。首先，在主构造函数上定义的任何参数也会被隐式声明为类上的字段。因此，如前面所写，Person 类型现在有四个字段：fn、ln、firstName 和 lastName。由于那两个 val 声明的字段本质上只是用来保存两个字符串，因此不再需要声明这些字段，我们可以将示例精简为：

```
[<Class>]
type Person(fn : string, ln : string) =
    new () as this = Person("", "") then
    System.Console.WriteLine(this)
```

接下来，主构造函数执行典型的构造函数步骤，即将传入的数据复制到字段中，从而免除了 F# 开发人员显式执行该步骤的需要。这就是为什么这里编写的主构造函数没有真正的“主体”。

尽管有这种自动行为，主构造函数可能仍希望执行一些额外逻辑，就像其他构造函数一样。这种逻辑仅作为 do 前缀表达式简单地“出现在”类主体中：

```
[<Class>]
type Person(fn : string, ln : string) =
    do System.Console.WriteLine("{0} {1}", fn, ln)
    new () as this = Person("", "") then
    System.Console.WriteLine(this)
```

do 是必要的，因为语言坚持要求任何表达式结果（例如调用 Console.WriteLine 方法产生的“unit”结果）都必须被丢弃。多个语句可以链接在单个 do 表达式下：

```
[<Class>]
type Person(fn : string, ln : string) =
    do
    System.Console.WriteLine("{0}", fn)
    System.Console.WriteLine("{0}", ln)
    new () as this = Person("", "") then
    System.Console.WriteLine(this)
```

> 主构造函数现在需要为其参数提供类型标注，因为编译器需要知道这两个参数的类型，因为 WriteLine 有太多可能的重载。这是 F# 中的常见情况：编译器可以在大多数情况下进行类型推断，但偶尔会感到困惑，需要一点类型标注方面的帮助。

`do` 表达式或代码块有一个特定的限制，即它必须出现在任何其他成员声明或定义之前（我们将在后面讨论）。

不过，`F#` 开发人员通常希望定义中间值，以保存从主构造函数传入的值计算得出的数据，而不是不得不定义一个显式的 val 声明字段并通过 `do` 表达式进行连接（并且需要一个自标识符，以便我们可以从 `do` 表达式内部引用该字段）：

```
[<Class>]
type Person(fn : string, ln : string) as this =
    [<DefaultValue>]
    val mutable fullName : string
    do
        this.fullName <- fn + " " + ln
        new () as this = Person("", "") then
        System.Console.WriteLine(this)
```

实际上，有一种更短、更简单、更符合 `F#` 惯用法的方式，即通过 `let` 表达式：

```
[<Class>]
type Person(fn : string, ln : string) =
    let fullName = fn + " " + ln
    new () as this = Person("", "") then
        System.Console.WriteLine(this)
```

以这种方式在类中引入的任何作为 `let` 绑定的绑定，默认都是类中的只读私有字段。当然，它们不必源自构造函数参数；这里任何表达式都是可接受的：

![](img/1a8325e3442402ea66a50047eacf6e46_133_0.png)

```
[<Class>]
type Person(fn : string, ln : string) =
    let fullName = fn + " " + ln
    let constructionDate = System.DateTime.Now
    let leapYearBaby =
        if constructionDate.Month = 2 &&
            constructionDate.Day = 29 then
            true
        else false
    new () as this = Person("", "") then
        System.Console.WriteLine(this)
```

代码片段 Class.fs

如前面的代码所推断的那样，编译器按声明中出现的顺序计算主构造函数的主体，因此在后续绑定表达式中引用先前的绑定名称是完全合法的。

默认情况下，当编译器构建引用这些字段的代码时（无论是通过 `let` 绑定引入的，还是在主构造函数签名中，编译器都假设这些是不可变的只读字段，并禁止在初始化时尝试修改它们。这是一个反复出现的


贯穿 F# 语言的主题，如果需要可变元素，F# 通过在 let 绑定声明上使用 mutable 关键字修饰符来允许这样做：

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    let constructionDate = System.DateTime.Now
    let leapYearBaby =
        if constructionDate.Month = 2 &&
            constructionDate.Day = 29
        then true
        else false
    do
        if constructionDate = System.DateTime.Now then age <- age+1
        (!) if as this = Person(*, **, *, 0) then
            System.Console.WriteLine(this)
        new (fn, ln) as this = Person(fn, ln, 0) then
            System.Console.WriteLine(this)
```

代码片段 Class.fs

虽然声明的元素仍然是类内部的，但现在可以通过方法调用或属性设置器（下文将介绍）来修改它。

关于使用 let 与 val 声明的区别，需要注意的是 val 始终引入一个字段，而 let 绑定可以引入方法或字段，由编译器确定哪个更合适。因此，F# 开发者可能会发现自己在需要确保引入字段（而非属性或返回常量值的方法）的情况下，偶尔会选择使用 val。

## 创建

定义类型后，创建该类型的实例与 C# 或 Visual Basic 中的过程惊人地相似：new 关键字，后跟类型名，再后跟构造函数参数集的预期值，会导致 CLR 创建该类型的实例并调用其构造函数：

```
let p1 = new Person("Ted", "Neward", 38)
```

类型上定义的任何构造函数都可供使用，每个都按预期返回一个新对象：

```
let p1 = new Person("Ted", "Neward", 38)
let p2 = new Person("Aaron", "Erickson")
let p3 = new Person()
```

按照经典 CLR 传统，这些对象都是垃圾回收、引用跟踪的对象，只有在对对象的最后一个引用超出作用域时才会被销毁，在此例中，这将在方法退出时发生。

## 成员

大多数时候，仅向类型提供构造函数不足以使其有用——类通常还希望拥有访问构造期间传入数据（或从该数据派生的数据）的手段，以及/或提供类用户可能希望使用的行为。针对这些情况，F# 允许向类提供成员，通常使用 member 关键字，后跟自标识符前缀，然后是成员希望被知晓的名称；迄今为止，此类成员的示例已经演示过：

![](img/1a8325e3442402ea66a50047eacf6e46_135_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let fullName = fn + " " + ln
    let constructionDate = System.DateTime.Now
    let leapYearBaby =
        if constructionDate.Month = 2 &&
            constructionDate.Day = 29
        then true
        else false
    new () as Person("", "", 0) then
        System.Console.WriteLine(p)
    new (fn, ln) as this as Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.IsPerson = true
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
```

代码片段 Class.fs

通常，F# 编译器根据成员名称后的定义推断成员的类型——是方法还是属性。在前面的例子中，因为 IsPerson 成员只是返回一个常量值，F# 推断 IsPerson 成员为只读布尔属性。

## 属性

在类型上定义其他属性通常可以采用与先前演示相同的形式，通常提供对构造期间传入数据的访问：

![](img/1a8325e3442402ea66a50047eacf6e46_135_1.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let fullName = fn + " " + ln
    let constructionDate = System.DateTime.Now
    let leapYearBaby =
        if constructionDate.Month = 2 &&
            constructionDate.Day = 29
        then true
        else false
    new () as Person("", "", 0) then
        System.Console.WriteLine(p)
    new (fn, ln) as this as Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.IsPerson = true
    member p.FirstName = fn
```

延续 F# 语言类型推断特性的精神，编译器推断这三个新属性的类型分别为 string、string 和 int。并且，延续 F# 语言偏好不可变性的精神，所有三个属性都被假定为只读。

然而，推断有时可能是错误的，F# 语言提供了一种语法来使成员被明确识别为属性。或者在某些场景中，属性需要的代码不仅仅是返回字段值的副本。无论哪种情况，属性只需指定一个正确缩进的 with get () 子句，这将是与属性名称关联的 getter 方法的主体：

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let fullName = fn + " " + ln
    let constructionDate = System.DateTime.Now
    let leapYearBaby =
        if constructionDate.Month = 2 &&
            constructionDate.Day = 29
        then true
        else false
    new () as p = Person("", "", 0) then
        System.Console.WriteLine(p)
    new (fn, ln) as this = Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.FirstName = fn
    member p.LastName = ln
    member p.FirstName = ln
    member p.Age = a
    member p.FullName with get() = fullName
    member p.NameAndAge
    with get () =
        System.String.Format("{0} ({1} years old)",
            p.FullName, p.Age)
```

请注意，在前面的示例中，FullName 属性使用 let 引入的 fullName 字段，这与 FullName 属性执行连接操作有微妙的区别；fullName let 绑定在对象构造期间只求值一次，而如果属性执行连接操作，则会在每次属性 get 请求时执行。鉴于这些字段目前都是只读的，这种重复的连接将是 CPU 周期的浪费。

在更倾向于读写属性的情况下，成员定义只需包含一个 with set 子句，指定一个单一参数作为隐式传入给设置器的值。与 F# 语言中的大多数其他情况一样，如果可以推断，则无需显式指定此参数类型。因为大多数读写属性都希望作用于后备字段，F# 开发者必须显式定义一个由属性修改的可变字段，同样通常使用 `let` 绑定。并且，因为大多数可写属性也希望可读，提供 `get` 和 `set` 子句将要求第一个使用关键字 `with` 设置，第二个使用 `and`；常见的惯用法如下：

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    let constructionDate = System.DateTime.Now
    let leapYearBaby =
        if constructionDate.Month = 2 &&
            constructionDate.Day = 29
        then true
        else false
    new () as p = Person("", "", 0) then
        System.Console.WriteLine(p)
    new (fn, ln) as this = Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = ln
    with get() = age
    and set(newAge) = age <- newAge
    member p.FullName with get() = fullName
    with get() =
        System.String.Format("{0} ({1} years old)",
            p.FullName, p.Age)
```

代码片段 Class.fs

请注意，set 子句再次使用破坏性更新运算符（左箭头运算符，<-）将可变字段中存储的值替换为传入的任何值。

当然，通常在盲目地将新值复制到字段之前，会希望先进行一定量的验证，并且与几乎所有其他 .NET 语言一样，F# 允许在属性成员的 `get` 或 `set` 子句中使用完整的方法体：

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    new () as p = Person("", "", 0) then
        System.Console.WriteLine(p)
    new (fn, ln) as this = Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    System.Console.WriteLine(this)
    member p.IsPerson = true
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age
```



with get() = age
and set(newAge) =
    match newAge with
    | newAge when newAge > 0 ->
        age <- newAge
    | _ ->
        failwith "Age cannot be 0 or less"
member p.FullName with get() = fullName
member p.NameAndAge
    with get() =
        System.String.Format("{0} ({1}) years old",
            p.FullName, p.Age)

访问属性几乎与其他 .NET 语言中使用的形式完全相同，即通过对象引用上的属性名进行点限定访问：

```fsharp
let p1 = new Person("Ted", "Neward", 38)
let p2 = new Person("Aaron", "Erickson")
let p3 = new Person()
for p in [p1; p2; p3] do
    System.Console.WriteLine("{0} is ({1}) years old",
        p.FullName, p.Age)
```

如果属性可写，则通过（再次）使用破坏性更新（左箭头）运算符进行更新，如下所示：

```fsharp
p1.Age <- p1.Age+1
```

## 命名属性初始化

在构造对象的新实例时，如果类上定义了一个或多个属性，F# 允许在构造函数语法中初始化这些属性：

```fsharp
let ted = new Person("Ted", "Neward", Age=38)
```

这允许更具表现力的编程风格，并减少了赋值语句的数量，从而使编写的代码在风格上更具函数式，即使被实例化的类更多是传统的命令式类型。

使用这种风格，开发人员可以通过提供无参数构造函数和一组读/写属性，实现高度灵活的构造风格：

```fsharp
[<Class>]
type FlexiPerson(fn, ln, a) =
    let mutable firstName = fn
    let mutable lastName = ln
    let mutable age = a
    new () = new Person("", "", 0)
    member fp.FirstName
with get() = firstName and set(n) = firstName <- n
member fp.LastName
with get() = lastName and set(n) = lastName <- n
member fp.Age
with get() = age and set(n) = age <- n
```

代码片段 Class.fs

这样，开发人员就可以精确选择在构造期间应初始化哪些属性：

```fsharp
let p5 = new FlexiPerson()
let p6 = new FlexiPerson(FirstName="Ted")
let p7 = new FlexiPerson(LastName="Neward", Age=38)
```

但是，这样做会带来一些缺点，首先是每个属性都必须是可变的，从而创建潜在的线程同步点，这可能需要额外的编码和测试。第二个缺点源于这样一个事实：开发人员必须确保无论设置了哪些属性或未设置哪些属性，对象都可供使用，这意味着要考虑构造期间所有可能属性设置的全排列，并测试每个排列。

使用可选参数（本章后面“方法”部分中描述）也可以实现类似的灵活性。在构造函数中：

```fsharp
[<Class>]
type OptiPerson(?firstName, ?lastName, ?age) =
    member fp.FirstName
    with get() = firstName
    member fp.LastName
    with get() = lastName
    member fp.Age
    with get() = age
```

这允许在构造中实现类似的灵活性：

```fsharp
let op5 = new OptiPerson()
let op6 = new OptiPerson(firstName="Ted")
let op7 = new OptiPerson(firstName="Neward", age=38)
```

但是，第二个缺点，即确保类对所有可能的构造函数排列仍然安全可用的问题，依然存在。

通常，这种基于属性的初始化语法用于构造具有大量属性的传统命令式面向对象类型，例如 WinForms 库。

## 索引器属性

在 CLR 中，类通过一种称为索引器的特殊属性提供一种集合接口是常见的；在 C# 语言中，这使用方括号运算符在语言中出现，而 Visual Basic 使用圆括号运算符，两者都故意提醒程序员在各自的语法中访问数组元素。（`System.Collections.Generic` 命名空间中的 `Dictionary<K, V>` 类就是其中之一。）

在 F# 中，创建索引器可以采用几种形式。

要复制经典的 C# 形式（即属性可以通过方括号语法访问的形式），请定义一个名为 `Item` 的属性，这是 CLR 中索引器属性的常规名称，并使用这种略有改变的属性语法形式：

```fsharp
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    new () as this = Person("", "", 0) then
        System.Console.WriteLine(this)
    new (fn, ln) as this = Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p1.Age
        with get() = age
        and set(newAge) =
            match newAge with
            | newAge when newAge > 0 ->
                age <- newAge
            | _ ->
                failwith "Age cannot be 0 or less"
    member p1.FullName with get() = fullName
    member p1.NameAndAge
        with get() =
            System.String.Format("{0} ({1}) years old",
                p1.FullName, p1.Age)
    member p.AgeGracefully() =
        System.Console.WriteLine("I feel wiser!")
        p.Age <- p.Age + 1
    member p.Item
        with get(organ) =
            match organ with
            | "Heart" -> "Ba-dump"
            | "Stomach" -> "Growl"
            | "Mouth" -> "Chomp chomp swallow"
            | "Brain" -> "Crackle crackle"
            | _ -> ""
```

访问索引器时，F# 形式与 C# 略有不同，即方括号形式仍被视为类的成员，因此必须加点前缀，就像任何其他成员访问一样：

```fsharp
System.Console.WriteLine("{0}'s heart says {1}",
    p1.LastName, p1.["Heart"])
```

就像属性可以定义为只读或读写一样，索引器属性也可以定义为只读（如前面的代码所示）、读写，或很少定义为只写。如果定义了可写的索引器属性，则其 set 子句必须定义为返回 unit。

可以定义多个索引器属性，只要索引器的 get（和/或 set）的参数在类型或数量上有所不同即可。

或者，如果索引器只需要从 F#（或允许访问索引属性的其他语言，例如 Visual Basic）访问，则可以为属性名称使用任何名称：

![](img/1a8325e3442402ea66a50047eacf6e46_141_0.png)

```fsharp
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    new () as this = Person("", "", 0) then
        System.Console.WriteLine(this)
    new (fn, ln) as this = Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age
        with get() = age
        and set(newAge) =
            match newAge with
            | nAge when nAge > 0 ->
                age <- nAge
            | _ ->
                failwith "Age cannot be 0 or less"
    member p.FullName with get() = fullName
    member p.NameAndAge
        with get() =
            System.String.Format("{0} ({1}) years old",
                p.FullName, p.Age)
    member p.AgeGracefully() =
        System.Console.WriteLine("I feel wiser!")
        p.Age <- p.Age + 1
    member p.Item
        with get(organ) =
            match organ with
            | "Stomach" -> "Ba-dump"
            | "Throat" -> "Growl"
            | "Mouth" -> "Chomp chomp swallow"
            | "Brain" -> "Crackle crackle"
            | _ -> ""
    member p.Organ with get(name) =
        match name with
        | "Stomach" -> "Ba-dump"
        | "Throat" -> "Growl"
        | "Mouth" -> "Chomp chomp swallow"
        | "Brain" -> "Crackle crackle"
        | _ -> ""
```

对于习惯于方括号风格索引器的人来说，使用这种命名索引器属性看起来有点别扭，因为现在属性名称必须接受一个参数，这使其看起来更像方法调用：

```fsharp
let p1 = new Person("Jason", "Mauer")
System.Console.WriteLine("{0}'s heart says {1}",
    p1.FullName, p1.Organ("Heart"))
```

与任何索引属性一样，命名索引器属性可以定义为只读（如前面的代码所示）、读写，或很少定义为只写。命名索引器属性也可以重载，只要索引器属性的参数在数量和/或类型上有所不同即可：

![](img/1a8325e3442402ea66a50047eacf6e46_142_0.png)

```fsharp
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    new () as this = Person("", "", 0) then
        System.Console.WriteLine(this)
    new (fn, ln) as this = Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.IsPerson = true
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age
        with get() = age
        and set(newAge) =
            match newAge with
            | newAge when newAge > 0 ->
                age <- newAge
            | _ ->
                failwith "Age cannot be 0 or less"
    member p.FullName with get() = fullName
    member p.NameAndAge
        with get() =
            System.String.Format("{0} ({1}) years old",
                p.FullName, p.Age)
    member p.Organ
        with get() =
            match organ with
            | "Heart" -> "Ba-dump"
            | "Stomach" -> "Growl"
            | "Mouth" -> "Chomp chomp swallow"
            | "Brain" -> "Crackle crackle"
            | _ -> ""
    member p.Organ
        with get(name) =
            match name with
            | "Heart" -> "Ba-dump"
            | "Stomach" -> "Growl"
            | "Mouth" -> "Chomp chomp swallow"
            | "Brain" -> "Crackle crackle"
            | _ -> ""
    member p.Organ
```



with get(id) =
    match id with
    | 1 -> "Ba-dump*"
    | 2 -> "Growl!"
    | 3 -> "Chomp chomp swallow"
    | 4 -> "Crackle crackle"
    | _ -> "*"

请注意，对于任何给定的索引器属性（无论是否命名），其 get/set 子句必须为任何给定定义指定匹配的参数列表；换句话说，get 子句的参数列表必须与 set 子句的参数列表匹配。

## 方法

从概念上讲，方法与函数（参见第 13 章）并无太大区别，因为两者都模拟某种行为，并且经常可以互换。作为工作定义，我们将“作为类一部分定义的行为”定义为方法，将“在类外部定义的行为”定义为函数，尽管这些定义并非绝对。不过，为了充分披露，请注意，尽管函数和方法在概念上相似——两者都模拟行为，两者都接受若干参数并产生一个值，等等——F# 语言有时确实将两者视为截然不同的实体，因此虽然两者经常可以互换，但并非总是如此，而且函数能做而方法不能做的事情有很多，反之亦然。

类上方法的定义可以采用两种形式：如果方法仅用于内部定义，可以通过 let 绑定引入；而如果方法旨在作为公共定义，则通常通过成员定义来实现。

定义成员方法与定义属性并无显著区别，只不过方法的参数在方法名称后立即以括号中的参数列表形式捕获，这与 C# 中看到的风格类似：

![](img/1a8325e3442402ea66a50047eacf6e46_143_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
```

调用方法与任何其他 .NET 语言非常相似，使用对象引用、方法的点限定名称以及要作为参数传递给方法的值列表：

```
p1.Greet(p2, "Howdy!")
```

方法参数列表中的参数可以推断，也可以通过类型注释显式指定，或者两者混合，如所示。方法的返回类型从方法体中定义的最后一个表达式推断得出，无需声明显式返回类型。

![](img/1a8325e3442402ea66a50047eacf6e46_144_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
```

到目前为止，方法与它们的 C# 表亲并无太大区别。

然而，方法也可以采用 F# 所称的“柯里化”形式编写（因为这种格式看起来就像我们在第 13 章讨论柯里化函数时的样子），其中方法后的参数可以在方法名称后列出，无需括号：

![](img/1a8325e3442402ea66a50047eacf6e46_144_1.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.CurriedGreet target message =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, target)
```

这种形式仅在参数被推断时才被接受；使用这种风格时，不能存在类型描述符。从风格上讲，许多 F# 方法都采用这种方式编写，尤其是因为这样做时，方法可以像函数一样被柯里化，而使用带括号的风格则需要完整的参数集（标记为可选的参数除外）。

由于 F# 元组与 C# 方法之间的语法相似，重要的是要指出，这两个方法是合法的重载，因为它们代表两个完全不同的方法签名：

```
member p.Greet(target : Person, message) =
    System.Console.WriteLine("{0} says {1} to {2}",
        p.FullName, message, target.FullName)
// ...
member p.Greet(target : Person, message : string) =
    System.Console.WriteLine("{0} says {1} to {2}",
        p.FullName, message, target.FullName)
```

第一个是接受单个参数（即一个双参数元组（Person * string））的方法。第二个是接受两个参数（一个是 Person，另一个是 string）的方法。在大多数直接调用情况下，F# 可以静默“转换”或接受任一语法，但重要的是要意识到两者不同：只有第一种形式会被柯里化，而第二种形式将支持方法重载（因为元组参数的类型不同）。因此，在单个类中混合使用这两种风格是极不推荐的。

> 上面的段落略具误导性。虽然 F# 语言允许开发者定义同时使用柯里化和元组参数的重载方法，但调用它们则是另一回事。尝试编写 p1.Greet(p2)（假设 p1 和 p2 是 Person 对象）会导致编译器禁止该调用，并指出“此方法的一个或多个重载具有柯里化参数。请考虑重新设计这些成员以采用元组形式的参数。”因此，再次强调，虽然基于柯里化与元组风格参数进行重载在理论上是可能的，但这确实是极其不推荐的。

## 重载方法

与其他 .NET 语言一样，F# 环境支持重载方法：名称相同，但签名在参数数量（即方法的 arity）、参数类型或两者上有所不同的方法：

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.Greet(otherPerson : Person) =
        System.Console.WriteLine("{0} says 'Howdy!' to {1}",
            p.FullName, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
```

代码片段 Class.fs

与 C# 或 Visual Basic 一样，F# 不允许基于返回类型进行重载——重载方法的参数列表必须以某种方式不同，以便根据方法调用中传递的参数选择正确的方法。此外，F# 在处理重载方法和柯里化风格方法时极其困难；因此，作为一般规则，对于给定的方法名称，应选择柯里化风格或重载风格，但不能两者兼用。

因为 F# 不会像 C# 或 Visual Basic 那样进行那么多隐式转换（例如自动将 int 扩展为 float 或 double），所以希望避免进行显式扩展转换的 F# 开发者会发现重载方法很有用。然而，总体而言，目前社区 F# 代码中创建的重载方法不如 C# 或 Visual Basic 代码中那么多，因此新 F# 开发者在创建大量重载方法时应谨慎行事。

## 命名参数

在调用时，F# 允许使用命名参数以无序方式指定方法参数，这与 Visual Basic 支持的方式类似，适用于那些参数调用顺序难以记忆的方法：

![](img/1a8325e3442402ea66a50047eacf6e46_146_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.Greet(otherPerson : Person) =
        System.Console.WriteLine("{0} says 'Howdy!' to {1}",
            p.FullName, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.WhoWhatWhereWhenWhy(what,
        where,
        whenn : System.DateTime,
        why) =
        System.String.Format("({0} is doing {1} at {2} on {3} " +
            "because {4})",
            p.FullName, what, where, whenn, why)
```

代码片段 Class.fs





注意，方法的声明与类上的任何其他方法并无不同；F# 编译器会有效地“重新排序”参数调用的顺序，以便与被调用的方法正确对齐：

```
let pl = new Person("Meredith", "Solomon", 28)
    let window =
        pl.WhoWhatWhereWhenWhy(
            whenever=System.DateTime.Now,
            where="in the sitting room",
            what="relaxing",
            whys="because I'm tired")
    System.Console.WriteLine(window)
```

被调用的方法不必用 F# 编写；任何使用任何 .NET 语言编写的方法都可以使用命名参数来调用：

```
System.Console.WriteLine(args=[||], format="This is a message")
```

此功能适用于 F# 调用的任何 .NET 程序集，因为 CLR 要求语言将参数名称作为编译信息的一部分捕获并存储在程序集中以供以后使用。在调用编写时假定具有命名参数语言功能（如 Visual Basic 所提供的功能）的程序集上的方法时，这尤其有用。（与此最常见的场景是调用 Microsoft Office 程序集，这些程序集是编写时假定有 Visual Basic 客户端。）

## 可选参数

某些方法可能有一组可变的参数，可以单独传递、成组传递，或作为完整集合传递；换句话说，给定的方法可能有多达四个潜在参数，如果 F# 仅支持方法重载，则需要编写 24 个不同的方法重载来支持所有可能的排列。

因为 F# 认识到有时方法根本不需要某些或所有参数，F# 允许在方法定义中使用 ? 将方法参数标记为可选：

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable a = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.Greet(otherPerson : Person) =
        System.Console.WriteLine("{0} says \"Howdy\" to {1}",
            p.FullName, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.WhoWhatWhereWhenWhy(what,
        where,
        whenn : System.DateTime,
        why) =
    System.String.Format("{0} is doing {1} at {2} on {3} " +
    "because {4}",
    p.FullName, what, where, whenn, why)
member p.Alibi(?what : string,
    ?where : string,
    ?whenn : System.DateTime,
    ?why : string) =
()
```

以这种方式标记参数后，其类型声明会略有变化，变为声明或推断类型的 Option 实例。因此，在前面的示例中，每个字符串参数现在都隐式声明为 string 选项，DateTime 实例也是如此。

调用方法可以使用传统的位置语法、命名参数语法，甚至两者的组合：

```
let alibi1 = p1.Alibi("relaxing", "in the sitting room",
System.DateTime.Now, "because I'm tired")
let alibi2 = p1.Alibi("relaxing", "in the sitting room",
why="because I'm tired",
whenn=System.DateTime.Now)
```

由于有大量 Option 实例，使用传统的 if/else 构造实现此方法的主体可能比较棘手；顺便说一句，模式匹配在这里也非常有用：

```
member p.Alibi(?what : string,
?where : string,
?whenn : System.DateTime,
?why : string) =
match (what, where, whenn, why) with
| (Some(wht), Some(whr), Some(whn), Some(why)) ->
System.String.Format("{0} did {1} {2} on {3} because {4}",
p.FullName, wht, whr, whn, why)
| (None, None, None, None) ->
System.String.Format("{0} has no alibi at all",
p.FullName)
| _ ->
System.String.Format("{0} has no alibi at all",
p.FullName)
```

有关模式匹配的更多详细信息，请参见第 6 章。

可选参数必须出现在参数列表中的任何非可选参数之后。可选参数也仅适用于成员，而不适用于类内部通过 let 绑定声明的函数。

F# 不提供任何默认参数值（例如 C++ 等语言中具有的默认参数值），但可以通过在成员方法可以找到的某个位置定义 defaultArg 函数来实现大致相同的效果：

```
member p.AnotherAlibi(what : string, ?when : string,
    ?why : string) =
    let when = System.DateTime.Now
    let defaultArg x y = match x with None -> y | Some(v) -> v
    let wht = defaultArg what "nothing"
    let whn = defaultArg when System.DateTime.Now
    let why = defaultArg why "of no reason"
    System.String.Format("{0} did {1} '{2}' because '{3}'",
        p.FullName, wht, whn, why)
```

![](img/1a8325e3442402ea66a50047eacf6e46_149_0.png)

按名称调用可选参数时，可以通过在命名可选参数前加上 ? 来显式传递 Option 值（Some(x) 或 None），就像声明时一样：

```
let alibi3 = p.Alibi("relaxing", "in the sitting room",
    ?why=Some("because I'm tired"),
    when=System.DateTime.Now)
```

当然，方法参数也可以显式声明为 Option 类型，而无需使用前面的语法。一般来说，F# 开发人员会再次希望在两种语法中选择一种并保持一致，至少在单个类、模块或程序集内保持一致。

## 静态成员

将成员声明为静态（即不与该类型的任何特定实例关联的成员）与其他语言中的做法非常相似：修饰符 static 出现在成员定义之前。成员定义上没有自标识符前缀，因为该成员不与类型的实例关联，因此不需要标识。

属性可以声明为静态，方法也可以：

```
[<Class>]
type Skynet() =
    static member CreateTerminator() =
        new Person("T", "800", 0)
    static member AfterJudgmentDay
        with get() =
            let jd = new System.DateTime(1997, 8, 29)
            System.DateTime.Now.ToBinary() > jd.ToBinary()
```

访问静态属性与大多数其他 .NET 语言一样，只需在方法或属性前加上类型名称：

```
let T800 =
    if Skynet.AfterJudgmentDay then
        Skynet.CreateTerminator()
    else
        new Person("Arnold", "Schwarzenegger", 50)
```

字段也可以声明为静态，使用与实例字段类似的基于 val 的语法，并伴随着关于共享状态的通常严厉警告和避免使用的建议：

```
[<Class>]
type Skynet() =
    [<DefaultValue>]
    static val mutable private terminatorsBuilt : int64
    static member CreateTerminator() =
        static val mutable terminatorsBuilt <- Skynet.terminatorsBuilt+1L
        new Person("T", "800", 0)
    static member AfterJudgmentDay =
        with
            let jd = new System.DateTime(1997, 8, 29)
            System.DateTime.Now.ToBinary() > jd.ToBinary()
    static let humansKilled = 3000000000L
```

代码片段 Class.fs

static let 创建一个不可变的私有字段，除非使用 mutable 关键字前缀，如本章前面关于 let 声明字段的讨论中所述。请注意，与 val 声明的静态字段一样，let 声明的字段在引用时也需要加上类型名称前缀，即使在类型内部也是如此。

## 运算符重载

F# 允许定义名称实际上是一组非字母数字符号的方法，这在其他语言中通常称为运算符重载。从技术上讲，这个术语在这里不合适，因为 F# 不仅允许定义名称与传统运算符（+、- 等）匹配的方法，还允许定义从未定义过的新运算符。

定义运算符与定义静态方法类似，只是使用运算符符号而不是字母数字名称，并将其括在括号中：

```
[<Class>]
type Munchkin() =
    let mutable lv = 1
    let mutable armor : Item =



```
```fsharp
new Item("Clothes of Ineptitude", "Armor", 0)
member m.Level
    with get() = lv
member m.Armor
    with get() = armor
    and set(i) = armor <- i
member m.GoUpALevel() =
    lv <- lv + 1
member m.TotalBonus =
    lv.ArmorBonus
static member (==) (m : Munchkin, mi : MunchkinItem) =
    m.Armor <- mi
    m
```
```

代码片段 Class.fs

这随后隐式地允许以中缀样式记法使用该方法，而不是通常用于方法调用的显式点名样式：

```
```fsharp
let ted = new Munchkin()
let coolArmor = new Item("Functional Plate", "Armor", 5)
ted <=> coolArmor
```
```

编译时，运算符方法将使用常规 .NET 运算符方法名称进行编译（例如 F# 方法 (>) 对应的 op_Greater），或者按照标准 .NET 约定，被修饰为带 op_ 前缀的方法名称，如 F# 规范中所述。例如，前面的方法将被转换为名为 op_LessLessEqualsEquals 的静态方法。

通常，运算符不应更改其操作对象的值，而应返回带有更改值的新对象，例如：

```
```fsharp
[<Complex>]
type Complex(r : int32, i : int32) =
    member c.R = r
    member c.I = i
    static member (+) (c1 : Complex, c2 : Complex) =
        new Complex(c1.R + c2.R, c1.I + c2.I)
    static member (-) (c1 : Complex, c2 : Complex) =
        new Complex(c1.R - c2.R, c1.I - c2.I)
```
```

代码片段 Class.fs

除了更具函数式风格之外，第二个示例没有并发或可变状态问题。

按原样编写，定义的运算符是二元运算符，意味着它们需要两个参数来处理；如果运算符希望是一元运算符，意味着它只接受一个参数（例如取负运算符，它将正数变为负数，或反之亦然），则运算符名称在其定义中必须以 ~- 前缀：

```
```fsharp
[<Complex>]
type Complex(r : int32, i : int32) =
    member c.R = r
    member c.I = i
    static member (+) (c1 : Complex, c2 : Complex) =
        new Complex(c1.R + c2.R, c1.I + c2.I)
    static member (~-) (c1 : Complex, c2 : Complex) =
        new Complex(c1.R - c2.R, c1.I - c2.I)
    static member (~~) (c : Complex) =
        new Complex(~(c.R), c.I)
```
```

代码片段 Class.fs

虽然关于在运算符上过于花哨或巧妙的常规警告依然适用，但由于我们可以为给定类型定义新运算符，这提供了一个机会来创建简洁的代码，同时仍然避免在 C++ 中尝试运算符重载时经常伴随的“意外的含义重载”。例如，如果 Persons 经常使用 IComparable.CompareTo() 接口方法相互比较，我们可以定义一个运算符来以简洁方式执行该比较：

```
static member (<<<) (lhs : Person, rhs : Person) =
    match (lhs.FullName.CompareTo(rhs.FullName)) with
    | x when x > 0 || x < 0 -> x
    | _ -> lhs.Age.CompareTo(rhs.Age)
```

这随后允许我们以传统的中缀样式记法执行 CompareTo() 比较：

```
let compare = p1 <==> p2
```

有些开发者声称这段代码过于晦涩，但显然没有预定义的 <==> 运算符记法，这整齐地消除了对运算符重载的主要传统批评（即语义混淆）。无论如何，与语言的所有特性一样，F# 开发者不需要使用此功能，但现有语言的大部分是使用这些构造定义的，并且很可能至少需要理解这种语法。

## 委托和事件

委托——本质上是托管函数指针——其历史可以追溯到编程的早期，当时 C 程序员会将过程指针传递给其他例程，以允许那些例程在没有预先知道要调用哪些过程的情况下进行“回调”。这种技术被使用了多年，以实现原始形式的高阶编程（如第 13 章所讨论），并促进通知机制，同时仍保持组件之间的解耦。后一种方法是 .NET 中大多数委托的使用方式，通常与事件紧密配合，尽管随着函数式编程风格开始渗透到生态系统中，这种情况正在发生变化。

F# 类中的事件有两种形式。第一种是其他 .NET 语言中表达的基本事件形式，即委托中心事件，其中有兴趣接收事件通知的客户端通过语言关键字生成的隐式 add 和 remove 方法，将委托实例（当然遵守所有传统的委托规则）注册到语言托管的委托列表中。然而，另一种方法是一种更强大的机制，F# 程序可以利用 F# 语言的一些核心功能，例如事件筛选和 lambda 表达式，同时仍然为希望使用 F# 类型的其他 .NET 语言提供相同的基于委托的功能。

## 订阅

与事件交互的最简单方法是注册到现有事件，例如 .NET Framework 类库中各部分公开的事件——这样的一个事件是 AppDomain 类型上的 ProcessExit 事件，每当承载 AppDomain 的进程退出时都会触发。有关 AppDomain 及其与进程关系的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/system.appdomain.aspx。

获取 AppDomain 不比在 AppDomain 类上调用相应的静态属性更困难：

```
let ad = System.AppDomain.CurrentDomain
```

但是，在检索到 AppDomain 后，注册到 ProcessExit 需要一个委托实例——具体来说，它包装一个接受 object 和 EventArgs 作为参数且不返回任何内容的方法。这意味着 F# 必须以某种方式获取一个 F# 方法并将其包装到委托实例中。

通常，F# 开发者不需要显式委托，原因有二。首先，因为 F# 语言将函数作为一等公民支持（如第 13 章所示），因此不需要像在惯用的 C# 和 Visual Basic 中常见的那样，将方法包装到委托中来传递。其次，更重要的是，因为 F# 语言的设计目标是对底层 CLR 平台具有完全的保真度和感知能力，F# 编译器通常会自动处理从 F# 函数或方法到 .NET 委托的转换，无需程序员显式干预。例如，如果 F# 类型具有一个满足 ProcessExit 事件参数要求的方法，则可以直接将其传递给事件，无需任何进一步修改：

```
type Watcher() =
    static member GoingAway(args : System.EventArgs) =
        System.Console.WriteLine("Going away now...")
let ad = System.AppDomain.CurrentDomain
ad.ProcessExit.Add(Watcher.GoingAway)
```

诚然，前面的代码“幕后”正在发生许多其他事情，但对于绝大多数 .NET FCL 事件来说，这已经足够了。然而，更深入的理解需要更深入地探索委托，才能欣赏 F# 对委托和事件的支持。

## 委托

从正式定义来看，委托实例是 System.Delegate 类型的实例，或者更常见的是其子类型 System.MulticastDelegate 的实例。委托实例通常由 C# 或 Visual Basic 编译器“幕后”构建，以响应开发者使用语言关键字（例如 delegate）表示需要委托。委托必须创建为特定的声明委托类型，同样通常使用关键字和类似方法或过程声明的语法来声明。

乍一看，F# 的委托支持与其姐妹语言的支持差别不大。例如，声明显式委托类型使用 `delegate` 关键字和显式函数签名：

```
type Notify = delegate of string -> string
```

在 .NET 术语中，这会创建一个继承自 `System.MulticastDelegate` 的类，就像在 C# 或 Visual Basic 中声明的一样。这意味着，除此之外，它具有那些语言中声明的委托类型上存在的隐式 `Invoke` 和 `BeginInvoke`/`EndInvoke` 方法，并且可以像任何其他委托实例一样使用。

并且，为了符合委托精神，创建此委托类型的实例与其他 .NET 语言中的做法相同——对象被 `new` 出来，并在调用委托时传递要包装的方法或函数的引用：

![](img/1a8325e3442402ea66a50047eacf6e46_154_0.png)

```
type Child() =
    member this.Respond(msg : string) =
        System.Console.WriteLine("You want me to {0}? No!", msg)
        "No"

let c = new Child()
let mp = new Notify(c.Respond)
let response = mp.Invoke("Clean your room!")
System.Console.WriteLine(response)
```

但是请注意，在 C# 或 Visual Basic 中，委托的调用“就像”调用方法或函数一样发生，而 F# 则需要显式调用 `Invoke` 方法来调用委托包装的方法。

由于这是 `MulticastDelegate` 的一个实例，所有 .NET 开发者熟悉的操作和行为——通过 `Combine` 方法将它们链接在一起，通过 `BeginInvoke`/`EndInvoke` 对异步调用它们，等等——都同样受到支持。C# 声明的委托能做的事情，F# 声明的委托也能做。

但是需要注意的是，如果 F# 声明的委托打算供其他语言使用，则委托类型的精确声明至关重要。特别是，F# 开发者必须密切关注委托的柯里化参数形式和元组参数形式之间的区别：

```
type CurriedDelegate = delegate of int * int -> int
type TupledDelegate = delegate of (int * int) -> int
type DelegateTarget() =
    member this.CurriedAdd (x : int) (y : int) = x + y
    member this.TupledAdd (x : int, y : int) = x + y
```





尝试将一种形式声明的方法与另一种形式声明的委托一起使用会导致错误——柯里化参数方法只能用于柯里化参数委托，元组参数方法和委托亦然：

```
let dt = new DelegateTarget()
let cd1 = new CurriedDelegate(dt.CurriedAdd)
//let cd2 = new CurriedDelegate(dt.TupledAdd)
// will not compile
let td1 = new TupledDelegate(dt.TupledAdd)
//let td2 = new TupledDelegate(dt.CurriedAdd)
// will not compile
```

不过，F# 编译器会迅速纠正任何试图混用两者的开发人员，因此在实践中，这比乍看之下要不那么令人担忧。对于 C# 和 Visual Basic 开发人员来说，这两种委托类型天差地别，不会出现任何混淆。（哪种形式从 C# 或 Visual Basic 使用更容易一直存在争议，并且可能将继续如此。）

## 委托事件

在 F# 类型上创建基于委托的事件要求 F# 开发人员创建 DelegateEvent 类型的成员，（因为这是泛型）需要一个类型参数来描述用作事件通知回调的委托类型。例如，如果有一个 F# 类型（如下所示）来模拟摇滚乐队：

![](img/1a8325e3442402ea66a50047eacf6e46_155_0.png)

```
type RockBand(name : string) =
    member rb.Name = name
    member rb.HoldConcert(city : string) =
        System.Console.WriteLine("Rockin' {0}!")
```

代码片段 Class.fs

想要通知其歌迷俱乐部：

![](img/1a8325e3442402ea66a50047eacf6e46_155_1.png)

```
type Fan(home : string) =
    member f.FavoriteBandComingToTown(city : string) =
        if home = city then
            System.Console.WriteLine("I'm so going!")
        else
            System.Console.WriteLine("Darn")
```

代码片段 Class.fs

当它在某个特定城市巡演时，必须公开 ConcertHandler 类型的事件：

```
type ConcertHandler = delegate of obj * string -> unit
type RockBand(name : string) =
    let concertEvent = new DelegateEvent<ConcertHandler>()
    member rb.Name = name
    [<CLIEvent>]
    member rb.OnConcert = concertEvent.Publish
    member rb.HoldConcert(city : string) =
        concertEvent.Trigger([| rb; city |])
        System.Console.WriteLine("Rockin' {0}!", city)
```

这样 Fan 就可以向 RockBand 注册并接收这些更新：

```
type Fan(home : string, favBand : RockBand) as f =
    do
        favBand.OnConcert.AddHandler(ConcertHandler(
            f.FavoriteBandComingToTown))
    member f.FavoriteBandComingToTown(_ : obj) (city : string) =
        if home = city then
            System.Console.WriteLine("I'm SO going!")
        else
            System.Console.WriteLine("Darn")
```

现在，创建一个 RockBand 和几个 Fan：

```
let rb = new RockBand("The Functional Ya-Yas")
let f1 = new Fan("Detroit", rb)
let f2 = new Fan("Cleveland", rb)
let f3 = new Fan("Detroit", rb)
let f4 = new Fan("Detroit", rb)
```

当 RockBand 开始巡演时，Fan 将收到相应的通知。

当然，有经验的 .NET 开发人员会发现，此事件处理示例背后的委托类型属于较旧且较劣的风格——从 .NET 2.0 开始，首选的风格是使用 FCL 声明的 EventHandler 类型，（如果在 F# 中声明）它看起来像这样：

```
type EventHandler = delegate of obj * System.EventArgs -> unit
```

其中第一个参数是事件的“发送者”（RockBand），第二个参数是 EventArgs 派生类，用作描述事件的数据元素集合。因此，调整为这种更合适的风格后，前面的代码将转换为更符合 .NET 生态系统的形式：

```
type ConcertEventArgs(city : string) =
    inherit System.EventArgs()
    member cea.City = city
    override cea.ToString() =
        System.String.Format("{0}", city)
```

```
type RockBand(name : string) =
    let concertEvent = new DelegateEvent<System.EventHandler>()
    member rb.Name = name
    [<CLIEvent>]
    member rb.OnConcert = concertEvent.Publish
    member rb.HoldConcert(city : string) =
        concertEvent.Trigger([| rb;
        new ConcertEventArgs(city) |])
        System.Console.WriteLine("Rockin' {0}!", city)
```

```
type Fan(home : string, favBand : RockBand) as f =
    do
        favBand.OnConcert.AddHandler(
            System.EventHandler(f.FavoriteBandComingToTown))
    member f.FavoriteBandComingToTown(
        (_ : obj),
        (args : System.EventArgs) =
            let cea = args :?> ConcertEventArgs
            if home = cea.City then
                System.Console.WriteLine("I'm SO going!")
            else
                System.Console.WriteLine("Darn")
```

`FavoriteBandComingToTown` 方法中的 "_" 是占位符参数名，表示该方法从不使用它，因此无需为其命名；方法体中的 ":?>" 是动态向下转换运算符（如第 9 章所述），用于将传递的参数转换为 `ConcertEventArgs` 类型。

从风格上看，`Fan` 类中的事件处理程序通常是一个匿名函数，写法如下：

```
type Fan(home : string, favBand : RockBand) as f =
    do
        favBand.OnConcert.AddHandler(
            fun (_ : obj) (args : System.EventArgs) ->
                let cea = args :?> ConcertEventArgs
                if home = cea.City then
                    System.Console.WriteLine("I'm SO going!")
                else
                    System.Console.WriteLine("Darn")
        )
```

两种方法（匿名事件处理程序与命名方法）在结构上没有区别，因此开发人员应根据自己的审美偏好选择其中一种。

## 超越委托事件：事件

就目前而言，迄今为止在 F# 中展示的对事件的支持有些平淡——可以合理地认为，C# 或 Visual Basic 中对事件的支持可与之匹敌甚至超越它。不过，F# 还通过 `Event` 模块提供了以更函数式风格处理事件的额外支持，例如使用管道和筛选器处理事件流。（柯里化在第 13 章中介绍，管道在第 17 章中介绍。）

例如，`Event.add` 函数将接受一个函数（成员或其他）并将其注册到公开的事件上，而 `Event.filter` 将接受一个返回布尔结果的函数，并且仅在筛选函数返回 true 时才传递该事件：

```
rb.OnConcert
|> Event.filter
    (fun evArgs ->
        let cea = evArgs :?> ConcertEventArgs
        if cea.City = "Sacramento" then false
        // Sacramento is dead to rock bands
        else true
|> Event.add
    (fun evArgs ->
        let cea = evArgs :?> ConcertEventArgs
        System.Console.WriteLine("{0} is rockin' {1}",
            rb.Name, cea.City))
```

这可以产生强大的事件处理效果，尤其是考虑到 Event 模块中提供的各种函数。从事事件处理的 F# 开发人员最好在编写大量事件处理程序代码之前，先尝试使用那里的函数。

还可以通过构造 `Event<'T>` 类型的实例并注册函数（在事件通过其 `Trigger` 方法触发时调用，通过调用 `Event.add`）来将事件暴露给仅供 F# 使用的代码，其工作方式与 `DelegateEvent` 非常相似。`Event` 对象的优势在于它只是一个对象，而不是关键字或特殊语言元素，但其劣势在于它仅适用于其他 F# 代码。

## 访问修饰符

访问修饰符用于控制类型内成员的可见性，范围从“可访问 CLR 进程空间中的任何元素”(`public`)，到“仅可访问同一类型内的元素”(`private`)。不过，如前所述，F# 编译器通常会为大多数成员推断适当的默认访问修饰符，因此无需显式访问修饰符。

当需要对特定成员的访问控制有更多控制时，访问修饰符可以出现在成员声明中，位于 `member` 关键字之后、成员名称之前（如果是实例成员，则在自身标识符前缀之前）：

```
[<Class>]
type Sport(name) =
    member private p.Rules
    with get() = ""
```

可用的访问控制修饰符与 C# 和 Visual Basic 语言中找到的修饰符列表大致相同：

- public: 对访问无限制；任何其他 .NET 程序元素都可以找到并使用此元素。
- private: 仅允许从封闭类型（或模块或命名空间）访问。
- internal: 仅允许从定义此元素的程序集访问。

此外，F# 语言实现者已经预留了关键字 `protected`，大概是为了在未来版本的 F# 中引入它，以充当类似于其 C# 表亲的访问修饰符（仅允许从封闭类型或其派生类型之一访问）。





F# 允许在类型的各个不同部分上使用访问修饰符，包括方法、属性（get 和 set 子句，可能不需要设置为相同的可访问性级别）、构造函数（主构造函数除外）或字段。F# 要求类内部的任何 let 绑定始终为 internal，因此这些绑定上永远不允许使用访问修饰符。

在某些位置存在一些语法限制。对于构造函数，访问修饰符出现在 new 关键字之前。当用于 val 声明的字段时，访问修饰符必须出现在“mutable”关键字之后（如果存在）。

F# 还允许为类型添加访问修饰符，方式与为类型的单个成员添加修饰符类似。对于类型，访问修饰符出现在 type 关键字之后，但在其名称之前：

```
[<Class>]
type internal Sport(name) =
    member p.Rules
    with get() = ""
```

对于“private”类型，该类型在声明它的文件之外不可见；原因将在第 11 章讨论模块和命名空间时变得更加清晰。此外，类型的主构造函数将获得与类型本身相同的可见性，因为类型希望主构造函数的可访问性与类型本身不同的情况极为罕见。

F# 类中声明元素的默认可访问性如下：

![](img/1a8325e3442402ea66a50047eacf6e46_159_0.png)

```
[<Class>]
type (* public *) ExampleClass(field1 : string) =
    (<DefaultValue()>)
    val mutable private valField : string
    // Always private
    let mutable mutField2 = "Changeable"
    let helper = field1 + ", helped"
    (* public *)
    new () =
        new ExampleClass("")
    member (* public *) e.Property
    with (* public *) get() = field1
    member (* public *) e.ReadWriteProp
    with (* public *) get() = mutField2
    and (* public *) set(value) = mutField2 <- value
```

一般来说，如前所述，由于成员声明的元素默认标记为 public，而 let 绑定默认为 internal（即程序集范围内可访问），大多数 F# 开发者发现他们使用访问修饰符的频率远不如他们的 C# 或 Visual Basic 同行。

虽然不常见，但可以使用以下语法在类型上定义私有构造函数，甚至包括主构造函数：

```
[<Class>]
type PrivatePerson(fn, ln, a) =
    private new() = PrivatePerson("", "", 0)
    static member Create(fn, ln, a) = new PrivatePerson(fn, ln, a)
    static member Create() = new PrivatePerson()
```

通常，私有构造函数用于阻止直接构造，而是通过“工厂方法”延迟构造，如前面示例中定义的那样。

## 类型扩展

从历史上看，面向对象开发者常常陷入两难境地：为了使代码最易于维护，最好封装类的细节，但同样的维护工作往往需要以类创建者从未打算且因此从未提供便捷访问的方式扩展类。结果，一些开发者采取了诸如至少将所有字段和方法声明为“protected”这样激进（且违反直觉）的措施，以便允许维护者扩展类并完全访问该类的内部。不幸的是，这种做法从历史上看随着时间的推移导致了无法维护的代码，因为封装本应提供的保证（即修改给定字段的所有代码都包含在一个类中的确定性）现在被打破了。

随着 C# 3.0 的引入，Microsoft 在一定程度上改变了游戏规则，引入了扩展方法，即定义在第三方类上的静态方法，可以看起来像是在原始类上声明的，而不需要继承关系。F# 提供了一个类似的功能，称为类型扩展，用于做大致相同的事情，但方式稍微简单一些且能力更强。

假设一名 F# 开发者发现有必要扩展如下定义的类：

```
[<Class>]
type Student(name : string, subject : string) =
    member s.Name = name
    member s.Subject = subject
```

如果代码在与原始定义相同的命名空间或模块中扩展，则该扩展称为内在扩展（因为代码扩展是其正在定义的同一单元固有的），基本上编译器将定义缝合到一个类型中，方式与它对 C# 或 Visual Basic 中的部分类型定义所做的方式大致相同。否则，扩展代码必须位于一个模块中（有关命名空间和模块之间差异的讨论，请参见第 11 章），并且称为扩展成员。当包含扩展成员的模块被打开时，该成员将变得可用，就像它是在原始类型上定义的实例或静态方法一样，再次类似于 C# 3.0 的扩展方法功能。

在语法上，定义类型扩展看起来有点像类型定义，但有一些限制：

```
type Student with
    member s.FullDescription = s.Name + " " + s.Subject
```

因为编译器在这里在玩一些语法把戏，并没有更改类型内部的基本定义，因此不能向类型添加新字段，无论是作为 val 声明还是 let 声明。

### 类型扩展可以添加构造函数：

```
type Student with
    new() = Student("", "")
    member s.FullDescription = s.Name + " " + s.Subject
```

并且，虽然在没有定义字段的能力的情况下这样做意义不大，但可以引入接受原始类型上定义的构造函数之外的其他参数的构造函数：

![](img/1a8325e3442402ea66a50047eacf6e46_161_0.png)

```
type Student with
    new() = Student("", "")
    new(name, subject, school) =
        Student(name, subject)
    member s.FullDescription = s.Name + " " + s.Subject
```

代码片段 Class.fs

静态成员（以及由此延伸的“运算符”）也是允许的，实例方法和静态方法也是如此。

因为类型扩展不是类型的一部分，类型扩展对私有成员的访问权限与任何其他类型的任何其他方法或函数一样没有额外权限——也就是说，它没有任何权限，尝试引用私有成员将生成编译时错误。

由于此功能实际上是编译器的产物，类型扩展可以作用于 .NET 环境中定义的任何类型，包括在基类库中定义的类型：

```
type System.String with
    member s.IsUpper =
        s.ToUpper() = s
```

但是，一般来说，应谨慎对待类型扩展，因为现在与类相关的功能被“分散”到多个不同的位置，这与面向对象开发的基本观点相矛盾，即将与给定类型相关的所有关注点收集到一个位置（类）中。与许多语言特性一样，当审慎使用时，类型扩展可以显著简化代码，但当被随意滥用时，类型扩展可以将原本写得很好的代码变成一团连母亲都不爱（或无法阅读）的混乱。

### 总结

F# 支持用于定义传统类设计的完整面向对象特性，以及一些新想法，这些新想法要么完全缺失于 Visual Studio 环境中的其兄弟语言，要么刚刚被引入。然而，我们对 F# 面向对象世界的探索尚未完成，因为 F# 也支持继承，没有继承的面向对象讨论是不完整的。

## 继承

### 本章内容：

- 在 F# 中理解继承
- 理解字段和构造函数调用
- 使用强制转换
- 定义和使用接口
- 应用对象表达式

在面向对象术语中，继承经常用于指实现继承，其中给定类型可以表达与另一个类型的关系，有效地导入该父类型的所有数据和行为。最初（在 Smalltalk 和 C++ 中）被认为是面向对象设计过程的基石，后来在 Java 和 C# 等语言中被批评并重新设计为拆分为实现继承和接口继承，但继承仍然代表一种强大且有用的技术，不仅用于表达类型之间的关系，还用于确保与一组类型相关的行为始终定义在同一个地方。作为面向对象语言家族的正式成员，F# 为类型之间的继承提供了全面支持，并带有新语言特有的额外“变体”。

### 基础

假设在 F#（或如果需要，在另一个 .NET 语言中）定义了一个基类型，大致如下：

```
[<Class>]
type Person(fn, ln, a) =
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
```



我们可以通过在派生定义的开头引用该基类型来定义一个从该基类型继承的新类型：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person(fn, ln, a)
    member p.Subject = sub
    member p.School = sch
```

这在派生类型和基类型之间建立了 IS-A 关系，因此基类型上定义的任何成员在派生类型中也可访问，此外还可以访问派生类型上定义的成员，如预期所示：

```fsharp
let s = new Student("Ted", "Pattison", 50, "Beer",
    "DeveloperMentor")
System.Console.WriteLine("{0} {1} attends {2} and studies {3}",
    s.FirstName, s.LastName, s.School, s.Subject)
```

默认情况下，与任何在 .NET 框架之上运行的语言一样，如果类没有显式定义继承关系，则它继承自终极基类 System.Object。这意味着 F# 中的每个类型，就像在 C# 或 Visual Basic 中定义的每个类型一样，最终都会扩展该核心基类，要么直接，要么通过其父类型间接扩展。

任何从基类型派生的类型都可以在期望基类型的地方传递，这构成了经典面向对象多态的基础。通常，F# 类型推断会使其不如在其他面向对象语言中看到的那么明显，但类型描述符可以使这种关系变得明显：

```fsharp
[<Class>]
type Person(fn, ln, a) =
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
```

将 Student 传递给期望的 Person 按预期工作：

```fsharp
let s = new Student("Ted", "Pattison", 50, "Beer",
    "DeveloperMentor")
let p = new Person("Ted", "Neward", 38)
p.Greet(s)
```

请注意，如前所述，基类型很容易是在 C# 或 Visual Basic 中定义的，而派生类型在 F# 中，或者反之。几乎没有限制，继承可以在 CLR 上跨语言边界自由运作。

## 字段和构造函数

通常，派生类型不仅引入新方法和属性，还引入要存储在对象实例中的新数据元素。在 F# 中，因为数据元素通常通过主构造函数引入，所以在派生类型上引入新数据元素的语法非常简单，如下所示：

```fsharp
[<Class>]
type Person(fn, ln, a) =
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
```

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person(fn, ln, a)
    member p.Subject = sub
    member p.School = sch
```

代码片段 Inheritance.fs

就像基类中的主构造函数会悄悄引入字段来保存这些构造函数值，以贯穿对象实例的整个生命周期一样，派生类中的主构造函数也会引入字段。但是，对于通过 inherit 子句传递给基类构造函数的那些数据元素，F# 编译器足够智能，不会重复引入相同的字段；换句话说，在前面的示例中，F# 编译器知道前三个参数是用于基类的，因此 Student 类型中定义了两个字段，而不是五个。

但是，如果派生类型引用了构造函数中定义的任何参数，情况就不同了：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person(fn, ln, a)
    member s.FullName = fn + " " + " of " + sch
    member s.Subject = sub
    member s.School = sch
```

代码片段 Inheritance.fs

在这里，因为主构造函数中定义的数据元素在派生类的定义中被直接引用，F# 编译器会在派生类中创建一个新字段来保存该数据。这意味着数据现在被复制了一次——一次在对象基部分的字段中，一次在对象派生部分的字段中。

为避免这种情况，派生类可以使用基类上定义的属性：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person(fn, ln, a)
    member s.FormalName = s.FirstName + " of " + sch
    member s.Subject = sub
    member s.School = sch
```

这还会产生良好的副作用，即确保调用属性-get 子句中定义的字段周围的任何额外逻辑，例如任何计算、惰性解析或缓存行为。

与 .NET 中的任何继承关系一样，派生类必须调用基类构造函数，但任何此类构造函数都可以使用：

```fsharp
[<Class>]
type Person(fn, ln, a) =
    new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
```

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person()
    member s.FormalName = s.FirstName + " of " + sch
    member s.Subject = sub
    member s.School = sch
```

当然，派生类型可以自由定义主构造函数之外的自己的构造函数，委托给派生类型的主构造函数（然后再推迟到基类型构造函数，以此类推，沿着继承链向上）：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person()
    new() = Student("", "", 0, "", "")
    new(fn, ln, a) = Student(fn, ln, a, "", "")
    member s.FormalName = s.FirstName + " of " + sch
    member s.Subject = sub
    member s.School = sch
```

如果派生类型想要任何私有 let 绑定或 do 表达式，它们出现在 inherit 子句之后，但在任何成员声明之前：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person()
    let y = 0.0
    do System.Console.WriteLine("Whoo-hoo! College!")
    new() = Student("", "", 0, "", "")
    new(fn, ln, a) = Student(fn, ln, a, "", "")
    member s.FormalName = s.FirstName + " " + s.LastName
    member s.School = sch
```

如果派生类型提供主构造函数，则派生类型构造函数无法直接调用基类型构造函数——所有调用都必须通过派生类型上的主构造函数进行，然后再推迟到所选的基构造函数。

但是，在派生类型缺少或省略主构造函数的情况下，派生类型必须在其自己的构造函数中指定要调用哪个基类型构造函数：

![](img/1a8325e3442402ea66a50047eacf6e46_167_0.png)

```fsharp
[<Class>]
type Person2 =
    val firstName : string
    val lastName : string
    val age : int32
    new(fn, ln, a) = ( {FirstName=fn; lastName=ln; age=a} )
    new() = ( {FirstName = ""; lastName = ""; age = 0} )
    member p.FirstName = p.firstName
    member p.LastName = p.lastName
    member p.Age = p.age
```

```fsharp
[<Class>]
type Student2 =
    inherit Person2
    val subject : string
    val school : string
    new(fn, ln, a, subj, sch) =
        ( inherit Person2(fn, ln, a) ; subject = subj; school = sch )
    new() =
        ( inherit Person2() ; subject = "" ; school = "" )
    member s.Subject = s.subject
    member s.School = s.school
```

请注意，基类型中是否存在主构造函数对派生类型没有影响：

![](img/1a8325e3442402ea66a50047eacf6e46_167_1.png)

```fsharp
[<Class>]
type Person2(fn, ln, a) =
    let firstName = fn
    let lastName = ln
    let age = a
    new() = Person2("", "", 0)
    member p.FirstName = firstName
    member p.LastName = lastName
    member p.Age = age
```

但是，考虑到主构造函数的普遍性和实用性，F# 开发者不太可能经常看到这种形式被使用。

## 重写

如前所述，当类型从基类型继承时，它会继承该基类型的所有行为。例如，F# 中定义的每个类型都会自动从 `System.Object` 基类型继承 `ToString()` 方法（以及其他方法），因为 .NET 生态系统中的每个类最终都继承自 `System.Object`。但是，`ToString()` 的默认行为对大多数类型来说不尽如人意，因为它通常只是打印出类型名称：

```fsharp
let p = new Person("Ken", "Sipe", 40)
let p_str = p.ToString()
System.Console.WriteLine(p_str)
// prints "Inheritance+Person"
```

这种行为虽然无需我们额外工作就能获得，但还不够好，不值得保留。

幸运的是，大多数 C# 或 Visual Basic 开发者都知道，.NET 环境允许派生类通过在派生类型上定义相同的方法来重写（替换）基类型方法的行为，而 `F#` 也不例外：

![](img/1a8325e3442402ea66a50047eacf6e46_168_0.png)

```fsharp
[<Class>]
type Person(fn, ln, a) =
    new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
    override p.ToString() =
        System.String.Format("Person: {0} {1} {2}",
            fn, ln, a)
```

试图重写基类型方法的方法与定义新方法成员之间的关键区别在于使用关键字 `override` 代替 `member`。编译器随后确保


方法名称及其签名必须与基类型中定义为可重写的方法完全一致，否则将报错。

> 请注意，仍然可以引入同名同签名的新方法，但这样做会“隐藏”基类型中同名的方法，并导致编译器生成警告。这种行为有时是可取的，称为隐藏，但通常意味着开发者未意识到该方法已存在。作为一般做法，应避免隐藏。

如果重写的方法体想要调用基类型方法体，可以使用预定义关键字 `base` 来引用基类型：

```
[<Class>]
type Person(fn, ln, a) =
    new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
    override p.ToString() =
        let typename = base.ToString()
        System.String.Format("{0}: {1} {2} *",
            fn, ln, a, "**")
```

不过，除非类型具有显式的继承子句，否则这样做会报错；换句话说，前面的示例在修改为以下内容之前都是错误的：

![](img/1a8325e3442402ea66a50047eacf6e46_169_0.png)

```
[<Class>]
type Person(fn, ln, a) =
    inherit System.Object()
    new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
    override p.ToString() =
        let typename = base.ToString()
        System.String.Format("{0}: {1} {2} *",
            fn, ln, a, "**")
```

请注意，其他成员（即属性）也可以像方法一样被重写。这样做的语法与这里所示的完全相同。（也就是说，不使用 member，而使用 override。）

## 抽象成员

通常，基类型希望确保派生类型创建特定于它们的自定义行为——在 F# 中，这是通过 `abstract` 关键字完成的，并且需要与迄今所见略有不同的语法。具体来说，将成员指定为 `abstract` 要求提供该成员的类型描述符，对于方法而言，即其方法签名：

```
[<Class>]
type Person(fn, ln, a) =
    inherit System.Object()
    new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
    override p.ToString() =
        let pname = base.ToString()
        System.String.Format("{0}: {0} {1} {2}",
            fn, ln, a, "")
abstract Work : unit -> unit
```

方法签名的语法与预期略有不同——与大多数语言一样，它描述了方法的参数和返回类型，但不是用括号包裹的逗号分隔参数列表（如 C# 中所见），F# 使用基于箭头的表示法，每个参数之间用右箭头分隔，返回类型出现在表示法的末尾。

> > 这种基于箭头的表示法符合 F# 的历史根源，即 ML 语言。有兴趣的读者可以阅读 Ullman 的《ML 编程语言》来了解这种语法为何合理，也可以翻到第 13 章关于柯里化方法的讨论。

如果类型定义了抽象方法（如前面的示例所示），则类型本身必须使用 `AbstractClass` 特性而非 `Class` 特性进行标记。除了在 CLR 级别使用 `abstract` 修饰符标记类之外，F# 编译器和 .NET 运行时还会阻止直接实例化此类型，派生类型必须在实例化前为所有抽象方法提供重写实现：

```
[<AbstractClass>]
type Person(fn, ln, a) =
    inherit System.Object()
    // new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
    override p.ToString() =
        let typename = base.ToString()
        System.String.Format("{0}: {1} {2} {3}",
            fn, ln, a, "")
abstract Work : unit -> unit
```

```
[<Class>]
type Student(fn, ln, a, sch) =
    inherit Person(fn, ln, a)
    let gpa = 0.0
    do System.Console.WriteLine("Whoo-hoo! College!")
    new() = Student("", "", 0, "")
    new(fn, ln, a) = Student(fn, ln, a, "", "")
    member s.FirstName = s.FirstName + " " + s.LastName + sch
    member s.Subject = sch
    member s.Gpa = gpa
    override s.Work() =
        System.Console.WriteLine("Studying!")
```

请注意，前面基类型中定义的第二个构造函数现在必须被注释掉，因为基类型定义为抽象类型，因此无法实例化。另一方面，主构造函数不受影响。

## 默认

如果类型希望为派生类型提供自定义方法的机会，同时仍提供一个派生类型可以直接使用而无需自定义的实现，F# 允许类型定义一个与抽象成员声明配对的“默认”成员。这一对操作对应于 C# 中的 virtual 关键字或 Visual Basic 中的 Overridable 关键字：

![](img/1a8325e3442402ea66a50047eacf6e46_171_0.png)

```
[<Class>]
type Person(fn, ln, a) =
    inherit System.Object()
    new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
    override p.ToString() =
        let typename = base.ToString()
        System.String.Format("{0}: {1} {2} {3}",
            fn, ln, a, "")
    abstract Work : unit -> unit
    default p.Work() =
        System.Console.WriteLine("Working!")
```

抽象声明和默认实现都是将此标记为可重写方法所必需的。省略抽象声明会导致编译器报错，找不到可与默认实现一起重写的抽象成员；省略默认实现则要求将类型标记为 AbstractClass 以避免错误。

如前所述，任何成员（方法或属性）都可以标记为抽象，同样，任何成员都可以实现默认实现：

```
[<Class>]
type Person(fn, ln, a) =
    inherit System.Object()
    new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
    override p.ToString() =
        let typename = base.ToString()
        System.String.Format("{0}: {1} {2} {3}",
            fn, ln, a, "")
    abstract Work : unit -> unit
    default p.Work() =
        System.Console.WriteLine("Working!")
    abstract Salary : int32 with get
    default p.Salary with get() = 0
```

属性成员一如既往，可以指定为 get、set 或两者兼具，甚至可以跨类型“拆分”，一个在基类型上实现，一个在派生类型上实现：

![](img/1a8325e3442402ea66a50047eacf6e46_172_0.png)

```
[<AbstractClass>]
type Person(fn, ln, a) =
    inherit System.Object()
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
    override p.ToString() =
        let typename = base.ToString()
        System.String.Format("{0}: {1} {2} {3}",
            fn, ln, a, "")
    abstract Work : unit -> unit
    default p.Work() =
        System.Console.WriteLine("Working!")
    abstract Salary : int32 with get, set
    default p.Salary with get() = 0
```

```
[<Class>]
type Student(fn, ln, a, sub, sch) =
```

inherit Person(fn, ln, a)
let gpa = 0.0
do System.Console.WriteLine("Whoo-hoo College!")
new() = Student(" * ", 0, "", "")
new(fn, ln, a) = Student(fn, ln, a, "", "")
member s.FormalName = s.FirstName + " " + s.LastName
member s.Subject = sub
member s.School = sch
override s.Work() =
    System.Console.WriteLine("Studying!")
override s.Salary =
    with set(v) = System.Console.WriteLine(v)

将属性的行为拆分并非常有之需，但知道在需要这种方案的那些特殊情况下，这样的解决方案是可行的，这总是令人欣慰的。

> 对于关注CLR冷知识的人来说，CLR实际上支持更深层次的“拆分”，即IL允许定义一个属性，其中get是抽象/虚拟的而set不是，或者反之。早期版本的F#意外地支持了这一点，但在Beta 2中将其移除了。

## 类型转换

使用继承时，经常需要知道给定对象实例是否为特定派生类型；请记住，在.NET环境中，对对象的引用并不总是指向该派生类型的对象，因为如前所述，派生类型对象可以传递到任何期望基类型的地方：

```
[<Class>]
type Person(fn, ln, a) =
    // ... as above
```

```
[<Class>]
type Student(fn, ln, a, sub, sch) =
    // ... as above
```

```
let s = new Student("Ted", "Pattison", 50, "Beer",
```

```
let p = new Person("Ted", "Neward", 38)
```

```
p.Greet(s)
```

在这个特定示例中，定义的方法对传入的对象类型并无实际了解，只知道其继承链中某个环节涉及Person。要了解传入对象的更多信息，F#允许使用不同的转换运算符执行几种不同的转换操作，具体取决于所需的转换类型。

## 向上转换

通常，在面向对象语言中，将对象转换为基类型引用并非必要，因为语言可以自动完成这种转换，例如int到long。同样，在类型推断语言中，编译器通常可以被信任来推断对象使用或创建时的正确引用类型。

然而，偶尔需要使用基类型引用，而由于F#不执行任何隐式转换，可能会出现问题。例如，仅仅尝试创建一个基类型引用并将其指向派生类型对象会失败：

```
// This will NOT compile
let p : Person = new Student("Ken", "Sipe", 40)
```

尽管Student继承自Person，F#仍不允许此代码编译。从技术上讲，这在任何语言中都是非法语句——因为Person和Student不是同一类型，因此不应编译。大多数开发者从未将其视为错误，仅仅是因为C#和Visual Basic允许隐式转换——即从Student到Person的向上转换。

由于F#不执行任何隐式转换，因此需要显式向上转换。在F#中，这使用运算符(:>)和要转换到的类型来完成，如下所示：

```
let p = new Student("Ken", "Sipe", 40) :> Person
```

与F#中几乎所有其他语言元素一样，:>的使用是一个表达式——它返回右侧描述类型的引用。左操作数是要执行转换的对象或引用，右操作数是要转换到的类型。此转换的正确性在编译时检查，因为编译器应拥有确保这是合法操作所需的所有信息，因此此转换要么成功，要么编译失败。

虽然不那么常用，但:>运算符也可以被upcast替换，其语法与运算符有些相似：

```
let p2 : Person = upcast new Student("Ken", "Sipe", 40)
```

然而，在这种情况下，引用被转换的类型是从表达式左侧推断的，这使得upcast比运算符等价形式稍微简洁一些。然而，在实践中，:>在F#代码中出现得更频繁，因为使用upcast时类型通常无法正确推断。

## 向下转换

当然，向上转换的对立面是熟悉的向下转换，数百万开发者熟知、喜爱（也讨厌）它，即语言尝试获取由基类型引用的派生类型对象并生成指向派生类型的引用。在F#中，这再次通过运算符完成，即:?>运算符：

```
let p : Person = new Student("Ken", "Sipe", 40) :> Person
let s : Student = p :?> Student
```

由于此转换的合法性直到运行时才能确定，F#程序员应像C#和Visual Basic开发者对待其中任何转换一样，对这一操作采取同样的防御性措施。如果向下转换失败，将抛出通常的.NET ClassCastException。

为避免潜在的`ClassCastException`，可以使用`:?`运算符测试对象是否可以成功转换。其用法与`downcast`运算符非常相似，区别在于它返回一个布尔值，指示转换是否成功。

与向上转换一样，向下转换也可以使用`downcast`以类似关键字的形式编写：

```
let p2 : Person = upcast new Student("Ken", "Sipe", 40)
let a2 : Student = downcast p2
```

同样，与upcast一样，`downcast`的使用相对罕见，仅在转换目标类型可以从表达式左侧轻松推断的情况下有用，这通常足以构成限制，使得`:?`运算符更可取。

## 灵活类型

由于在.NET平台上运行的大多数其他语言中向上转换是自动完成的，.NET Framework的许多方法大量使用基类型参数。在许多情况下，F#开发者希望创建允许类似功能的类和方法，但需要显式执行`upcast`的需求在短时间内会显得乏味且令人烦恼。

幸运的是，F#支持一种称为_灵活类型约束_的特殊引用类型指定。在代码中，它缩写为`#Person`，表示任何继承自`Person`的类型都可作为参数：

```
type Printer() =
    member this.PrintName (p : #Person) =
        System.Console.WriteLine("0", p.FirstName)
```

这样就允许使用任何具有该类型在其血统中或是指定精确类型的对象：

```
// using "p" and "s" from earlier...
let printer = new Printer()
printer.PrintName(p)
printer.PrintName(s)
```

（从形式上讲，在声明引用时，F#语言实际上是使用`upcast`运算符将引用声明为带有类型约束的泛型参数，如下所示：

```
type Printer() =
    member this.PrintName (p : #Person) =
        System.Console.WriteLine("0", p.FirstName)
    member this.GenericName (p : 'a when 'a :> Person) =
        System.Console.WriteLine("0", p.FirstName)
```

泛型在第10章中有更详细的介绍。）

## 装箱和拆箱

CLR的一个新颖特性是其使用统一类型系统树，这意味着CLR中的所有类型都继承自单个基类（System.Object，在F#中也称为obj），包括所有原始类型。考虑到Object上有许多方法，需要某种方法分派表和对象“同步锁”，这意味着每个对象都有开销，而原始类型不希望承担任何额外开销，CLR不得不想出一些原始魔法，使统一类型系统在大多数情况下能够良好工作。

解决方案，正如博览群书的C#和Visual Basic开发者已经知道的，是在CLR中创建两条指令，box和unbox，它们在必要时将值类型（CLR中用于表现为原始类型的类型的术语——详情见第3章）转换为对象引用，反之亦然。通常，这些指令由C#或Visual Basic编译器自动插入到编译后的代码中，因为这两种语言都支持自动隐式转换。由于F#不支持自动隐式转换，F#开发者有时会发现需要“手动”执行装箱或拆箱，这分别使用F#语言关键字box和unbox来完成：

```
let oi = box 42
System.Console.WriteLine("oi's type is {0}", oi.GetType())
let i : int32 = unbox oi
System.Console.WriteLine("i's type is {0}", i.GetType())
```

与向下转换指令一样，unbox调用从表达式左侧推断要拆箱到的类型，在此例中为int32。

## 相等性、哈希和比较

由于CLR中的所有类型最终都继承自System.Object基类，并且该类型上定义的四个方法中有两个涉及对象比较（Equals和GetHashCode），.NET程序员经常需要在其自定义类型定义上定义这些方法的适当实现。由于定义这些方法的普遍性，F#提供了一些额外支持，以便更轻松地定义它们。

当然，F#开发者始终可以直接定义这两个方法的重写实现（有一些限制，如这里所述），但F#还提供了几个自定义特性，让F#开发者告诉编译器该类型应具有哪种相等性和比较语义：

- Microsoft.FSharp.Core.ReferenceEquality
- Microsoft.FSharp.Core.StructuralEquality
- Microsoft.FSharp.Core.CustomEquality
- Microsoft.FSharp.Core.NoEquality
- Microsoft.FSharp.Core.StructuralComparison
- Microsoft.FSharp.Core.CustomComparison
- Microsoft.FSharp.Core.NoComparison




本次讨论的核心在于：所定义的类型应被视为对象——即它具有明确的身份感，即使两个对象内容相同，用户也希望能够区分它们——还是视为值——即仅实例的内容重要，如果两个对象内容相同，即使它们是不同的对象，也被视为等价。通常，开发者使用 Object.Equals 的自定义重写来定义某种结构等价性和/或比较，并依赖 Object.Equals（或静态方法 Object.ReferenceEquals）的默认行为来提供身份相等性测试。但 F# 引入元组类型和判别联合后，这有点打乱了常规——例如，如果开发者创建一个判别联合，他们可能希望对 F# 语言在比较和/或相等性方面如何处理它有更多控制。

前两者生成的 Equals() 方法将提供与 .NET 开发者对引用类型（直接继承自 System.Object 的类型）和值类型（继承自 System.ValueType 的类型，例如 C# 中使用 struct 或 Visual Basic 中使用 Structure 的类型）所习惯的相似的相等性实现。

换句话说，ReferenceEquality 将生成一个 Equals 方法，仅当两个引用指向同一个对象时才返回 true。（实际上，ReferenceEquality 不会为 Equals 或 GetHashCode 生成新方法，而是默认使用从 System.Object 继承的方法。）

使用 StructuralEquality 将强制 F# 编译器生成一个 Equals 方法，该方法将比较类型中的每个字段是否相等，这意味着每个字段也必须具有 StructuralEquality 语义。如果将 StructuralEquality 放在非值类型定义上，F# 编译器将拒绝它。

如果使用 CustomEquality，编译器将强制该类型上存在 Equals 方法。如果 F# 开发者提供自定义 Equals 方法，或实现 System.IEquatable 或 System.Collections.IStructuralEquatable 接口，F# 编译器将坚持要求在该类型上定义 CustomEquality 特性。

正如可以推断的那样，NoEquality 不做任何事情，但编译器也会注意到这一点，并在任何需要“相等性”类型约束的地方禁止使用此类型。（类型约束在第 10 章中有更详细的描述。）

正如其名称所暗示的那样，StructuralComparison 将生成一个 System.IComparable 的实现，它会“做正确的事”，即比较每个字段，并根据每个字段的大小比较返回 -1、0 或 1，因此（例如）两个元组在比较时会表现得符合预期：

```
let t1 = (1, 1)
let t2 = (1, 1)
let t3 = (1, 2)
System.Console.WriteLine("{0}", (t1 = t2)) // true
System.Console.WriteLine("{0}", (t1 < t3)) // true
System.Console.WriteLine("{0}", (t3 < t1)) // false
```

NoComparison 不生成任何内容，而 CustomComparison 假设（并强制要求）该类型上将定义 System.IComparable 接口的自定义实现。

由于 CLR 值类型和引用类型的特定限制，以及关于相等性和比较如何工作的各种假设，这意味着这些特性只能在特定类型上以特定组合使用：

- 无
- [<NoComparison>]
- [<NoEquality; NoComparison>]
- 在结构类型上使用 [<CustomEquality; NoComparison>]
- 在非结构体结构类型上使用 [<ReferenceEquality>]
- 在非结构体结构类型上使用 [<ReferenceEquality; NoComparison>]
- 在结构类型上使用 [<StructuralEquality; NoComparison>]
- 在结构类型上使用 [<CustomEquality; CustomComparison>]
- 在结构类型上使用 [<StructuralEquality; CustomComparison>]
- 在结构类型上使用 [<StructuralEquality; StructuralComparison>]

可以看出，这些特性大多仅对结构类型有用，而非“类”类型。更多详情可在 F# 规范中找到。

在实践中，对于引用类型的定义，F# 提供了一些内置函数，使计算哈希或对任意两种类型进行泛型比较几乎变得微不足道：hash 和 compare。它们的用法如下所示：

```
[<AbstractClass>]
type Person (fn, ln, a) =
    inherit System.Object()
    override this.GetHashCode () =
        hash (fn, ln, a) // convert to tuple, then take hash
    override this.Equals (other) =
        compare this (other :> Person) = 0
```

> 如果你在阅读本书时认真地输入示例代码，你会发现编译器对本示例和接下来的示例都会报错，抱怨类型 Person 不支持 System.IComparable 接口。请记住这一点，你将在下一节（介绍接口后）修复这个问题。

因为 compare 要求被比较的两个对象必须是同一类型，而 Object.Equals 方法将其参数描述为 Object，所以向下转型是必要的。在实践中，开发者会在做出盲目假设之前先测试这个向下转型（除非他们能接受转型失败时抛出异常的默认行为）。

这两个函数可以使自定义关系运算符（<、> 等）的定义几乎变得微不足道。

```
[<AbstractClass>]
type Person (fn, ln, a) =
    inherit System.Object()
    override this.GetHashCode() =
        hash (fn, ln, a)
    override this.Equals(other) =
        compare this (other :?> Person) = 0
    member p.FirstName = fn
    member p.LastName = ln
    static member op_Equality (l, r) = (compare l r) = 0
    static member op_LessThan (l, r) = (compare l r) < 0
    static member op_GreaterThan (l, r) = (compare l r) > 0
```

然而，只有当该类型需要被 F# 以外的语言使用时，才有必要定义这些运算符（op_Equality、op_LessThan 和 op_GreaterThan）；只要该类型实现了 IComparable 接口，F# 就知道如何通过为 =、<、> 及其同类定义的标准运算符来使用它。

## 接口

与 C# 和 Visual Basic 相熟的开发者已经知道，接口定义了一组行为（方法、属性等），任何实现类都必须提供这些行为，否则将被视为抽象类，因此无法实例化。在 .NET 环境中，接口用于允许一个类型属于一组相关类型，而无需占用（唯一的）实现继承位，因为一个类型可以继承任意数量的接口。

F# 既允许接口实现，即 F# 类型可以将接口作为其定义的一部分，也允许接口定义，即 F# 可以定义新的接口类型。这样做的语法与类型定义高度一致，以至于 F# 开发者在定义时通常可以忽略类与接口之间的细节差异。

同样，这符合 F# 让开发者专注于问题而非代码布局物理细节的愿望。然而，对于习惯于完全控制这些细节的开发者来说，这可能显得过于微妙；幸运的是，对于那些希望完全控制的开发者，F# 又提供了一些构造，以使接口的设计和实现更加显式。

### 实现

在 F# 类型上实现接口与从基类继承并无太大区别，尽管语法略有不同。然而，实现接口的结果却截然不同。

假设接口已在某处预定义（在 CLR 框架类库中，或在 F# 编译器正在编译的程序集中），在 F# 中实现接口如下所示：

```
[<AbstractClass>]
type Person(fn, ln, a) =
    inherit System.Object()
    override this.GetHashCode() =
        hash (fn, ln, a) // convert to tuple, then take hash
    override this.Equals(other) =
        compare (this :> Person) = 0
    interface System.IComparable with
        member this.CompareTo(other : Person) =
            let ln1 : string = this.LastName
            let ln2 : string = other.LastName
            if ln < 0 then
                let tfn : string = this.FirstName
                let fn = tfn.CompareTo(other.FirstName)
                if fn <> 0 then
                    let ta : int = this.Age
                    ta.CompareTo(other.Age)
                else
                    fn
            else
                ln
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
```

在语法上，要实现接口，类型使用关键字 `interface`、要实现的接口类型和关键字 `with`，然后为该接口中的每个成员提供定义。如果类型想要实现多个接口，它们只需各自出现在自己的接口块中，顺序由开发者决定：

```
[<AbstractClass>]
type Person(fn, ln, a) =
    inherit System.Object()
    interface System.IComparable with
        member this.CompareTo(other) =
            let other : object ?> Person
            let ln : string = this.LastName
            let ln2 : string = other.LastName
            if ln < 0 then
                let tfn : string = this.FirstName
                let fn = tfn.CompareTo(other.FirstName)
                if fn <> 0 then
                    let ta : int = this.Age
                    ta.CompareTo(other.Age)
                else
                    fn
            else
                ln
        else
            fn
```



```
In
interface System.IFormattable with
    member this.ToString(s : string,
        fp : System.IFormatProvider) : string =
        "Not interesting enough to implement yet"

member p.FirstName = fn
member p.LastName = ln
member p.Age = a
```

> 请注意，此代码（未定义 Equals() 或 GetHashCode()）与先前的示例不同，会从 F# 编译器生成一条警告——它识别 IComparable 接口，并注意该类型未提供 Object.Equals() 的重写，而后者通常与 IComparable 同时出现。因此，它会自动生成基于 IComparable 定义的 Object.Equals() 重写实现，但建议开发者显式提供一个。

F# 要求在实现接口时必须定义所有接口成员——在当前语言定义中，不可能让某个成员未定义，并强制从该类派生的类提供该定义。但是，在少数希望出现这种行为的特殊情况下（例如，开发者希望确保从 Person 派生的类可通过 ICloneable 接口进行克隆，但又不想为其定义默认行为时），情况并非全无希望：

```
[<AbstractClasses>]
type Person(fn, ln, a) =
    inherit System.Object()
    interface System.ICloneable with
        member this.Clone() : obj =
            this.DoTheCloneThing()
        abstract DoTheCloneThing : unit -> obj
```

现在，基类 Person 是 ICloneable，其 Clone() 方法会调用抽象方法 DoTheCloneThing，因此必须在派生类型中实现。

## 调用接口方法

F# 与 C# 或 Visual Basic 有显著不同：在实现接口时定义的方法被称为显式接口方法定义。这意味着，在对象类型上调用接口方法的常用 C# 或 Visual Basic 技巧不再有效，初次发现这一点时，许多经验丰富的 .NET 开发者可能会感到困惑。

例如，请参考此 F# 示例：

```
let p = new Student("Rachel", "Reese", 28,
    "Silverlight", "Agilitrain")
let pclone = p.Clone() // will NOT compile
```

尽管 Student 继承自 Person，而 Person 又实现了 ICloneable 接口，但此示例中的第二行无法编译——F# 不识别 Student 类型上的 Clone 方法。要调用 Clone 方法，F# 要求调用必须通过 ICloneable 引用进行：

```
let pClone = (p :> System.ICloneable).Clone()
```

虽然这对习惯了自动隐式转换的 C# 和 Visual Basic 开发者来说可能显得别扭，但在实际中，F# 的类型推断通常可以使这种显式向上转换变得不必要，尤其是在使用灵活的类型约束时。

## 定义

在 F# 中定义接口实际上非常简单，因为定义接口的语法与定义类类型的语法非常相似——特性从 Class 更改为 Interface，且所有成员都必须是抽象的，除此之外一切保持不变：

```
[<Interface>]
type IDrinker =
    abstract Drink : unit -> unit
    abstract FavoriteDrink : string
```

与类一样，接口可以定义方法或属性，这些方法或属性必须在实现类型上实现。如果类型未能实现接口的所有成员，则实现类型必须标记为抽象，这与未能实现所有基类型成员的类相同。

实现 F# 定义的接口与实现在 FCL 中定义的接口没有区别：

```
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person(fn, ln, a)
    let gpa = 0.0
    do System.Console.WriteLine("Whoo-hoo! College!")
    new() = Student("", "", 0, "", "")
    new(fn, ln, a) = Student(fn, ln, a, "", "")
    interface IDrinker with
        member this.Drink() =
            System.Console.WriteLine("Chug! Chug! Chug!")
        member this.FavoriteDrink = "Keystone Light"
    member s.Subject = s.FirstName + " + " + "of " + sch
    member s.Subject = sub
    member s.School = sch
```

在某些情况下，接口可能希望扩展另一个接口，为实现类型提供额外的成员以供定义：

```
[<Interface>]
type IEater =
    abstract Eat : unit -> unit
    abstract FavoriteFood : string
[<Interface>]
type IGlutton =
    inherit IDrinker
    inherit IEater
    abstract EatAndDrink : unit -> unit
```

任何实现 IGlutton 接口的类型现在都必须为 IDrinker、IEater 的成员以及 IGlutton 中引入的新方法提供定义。

## 对象表达式

有时，F# 开发者希望创建接口或派生类型的实现，但该类型的实现使用频率极低，以至于似乎不值得为其创建命名类型。在这些场景中，F# 允许创建对象表达式，本质上是一种匿名命名类型，它实现给定接口或从基类继承，并在创建时提供必要的实现：

```
let p = { new IDrinker with
    member this.Drink() =
        System.Console.WriteLine("Sip")
    member this.FavoriteDrink =
        "Macallan 25" }
p.Drink ()
```

从对象表达式返回的引用是 new 关键字后指定的类型。对象表达式也可用于任何类型，无论是抽象类型还是其他类型：

```
let p2 = { new Person ("Ted", "Neward", 38) with
    member this.DoTheCloneThing() = null
    member this.Work() =
        System.Console.WriteLine("Writing a book!") }
p2.Work ()
```

如所示，对象表达式的任何构造函数参数都跟在类型名称之后，与任何其他构造语句一样。表达式周围的花括号也是必需的，不能省略。

### 总结

如前所述，F# 支持完整的面向对象特性，这意味着 F# 可以做任何其他面向对象语言能做的事情，包括实现继承以及定义和使用接口的能力。F# 是一门“功能齐全”的面向对象语言。

但有时，目的不是通过继承来增加可变性。相反，必要的设计手法是创建能够在类定义中使用的特定类型或一组类型上进行变化的类。这被称为参数多态，更通俗地说称为泛型，将是下一章的主题。

## 泛型

### 本章内容

- 在 F# 中理解泛型
- 使用泛型类型
- 应用类型约束
- 使用静态解析类型

对于经验丰富的 C# 或 Visual Basic 开发者来说，本章可能既熟悉又令人沮丧地不同。泛型在函数式语言中一直起着关键作用，很大程度上要归功于这些语言的类型推断特性，因此在编写 F# 代码时，泛型将被使用得更加频繁。这既是福也是祸：福在于，代码通常会“悄悄”地比 C# 或 Visual Basic 开发者最初意图的更具可重用性和可扩展性；祸在于，在编写面向对象代码时可以安全忽略的泛型和类型系统的一些更深层、更晦涩的角落，现在必须直面，并征服程序员心中的“恶魔”。

### 基础

通常，开发者编写代码时会使用最终将包含值并以特定方式操作这些值的占位符；我们称这些占位符为“变量”，如果这些变量是类实例的一部分，则称为“字段。”泛型（也称为参数化类型）使开发者能够使用变量或字段的类型占位符来编写代码。泛型允许编译器继续执行完全的静态类型检查，同时编写可与多种不同类型一起使用的类，所有这些都在编译时进行静态检查。





在 C# 和 Visual Basic 等语言中，为除最简单情况之外的任何场景编写泛型代码都会变得令人沮丧且困难，因为这些语言要求在任何使用类型的地方都必须使用显式类型描述符。例如，一个泛型“队列”类，即先进先出（FIFO）数据结构，用于维护推入其中的项目顺序，在 C# 中大致如下：

```csharp
public class Queue<T>
{
    public void Clear();
    public bool Contains(T t);
    public int Count { get; }
    public T Dequeue();
    public void Enqueue(T o);
    public T Peek();
}
```

用 Visual Basic 编写的它的表亲看起来并不简单多少，只是标点符号不同：

```vb
Class Queue(Of T)
    Public Overridable Sub Clear()
    Public Overridable Function Contains(t As T) As Boolean
    Public Overridable ReadOnly Property Count As Integer
    Public Overridable Function Dequeue() As T
    Public Overridable Sub Enqueue(t As T)
    Public Overridable Function Peek() As T
End Class
```

稍后，开发人员可能想要获取该 Queue 并向其中放入一堆 Person 对象，由于 Queue 在构造时使用 Person 类型实例化，这意味着编译器可以确保只有 Person 对象被放入 Queue 中。任何尝试将非 Person 对象放入该 Queue 的操作都会在编译时失败，从而防止错误发生。

```csharp
Queue<Person> line = new Queue<Person>();
line.Enqueue(new String("Will this fail?"));
```

对于大多数 C# 和 VB 开发人员，关于泛型的故事或多或少到此结束：参数化类型提供类型安全的集合，除此之外，它们变得笨拙且难以使用，因此很少出现。例如，任何尝试将 Student（派生自 Person）放入仅限 Person 的 Queue 中都会成功，但尝试在期望 Queue of Persons 的地方传递 Queue of Students 则不会，这会让面向对象开发人员抓狂。

参数化类型在函数式编程语言中有着悠久而丰富的历史，并且，得益于类型推断，其使用频率往往远超面向对象社区。因为编译器在某些情况下可以推断泛型类型，有时关于参数化类型唯一要说的就是它们存在，开发人员无需在此之后担心它。

但在许多情况下，F# 代码会想要或需要使参数化更加显式，而 F# 语言提供了一些简单的规则来实现这一点。

## 类型参数

创建泛型类型非常容易，语法上与 C# 开发人员已经使用的相似。要使用泛型创建经典的“栈”（LIFO），类型参数放置在类型名称声明后的尖括号内，该参数名称可在其余部分中用作类型替代：

```
type Stack<'T> =
    let mutable data = []
    member this.Push(elem : 'T) =
        data <- elem :: data
    member this.Pop() =
        let temp = data.Head
        data <- data.Tail
        temp
    member this.Length() =
        data.Length
```

代码片段 MeasurementLog.xaml

> 请注意，这几乎不是最高效的实现，但足以用于演示。

请注意，类型参数前加有单引号；这是类型参数必不可少的一部分。从历史上看（追溯到其 OCaml 时代），正如 C# 偏好名为“T”和“U”等等的类型参数，F# 偏好名为‘a 和 ‘b 的类型参数，因此从惯用法角度看，前面的代码应重写为：

```
type Stack<'a> =
    let mutable data = []
    member this.Push(elem : 'a) =
        data <- elem :: data
    member this.Pop() =
        let temp = data.Head
        data <- data.Tail
        temp
    member this.Length() =
        data.Length
```

类型声明中可以出现多个参数，只要它们用逗号分隔即可：

```
type TwoArgGeneric<'a, 'b>(a : 'a, b : 'b) =
    let va = a
    let vb = b
    override tag.ToString() =
        System.String.Format("TwoArgGeneric({0},{1})", a, b)
```

创建泛型类型的实例很简单，使用与创建非泛型对象实例类似的语法，但在括号中传递类型参数：

```
let sl = new Stack<System.String>()
```

在（几乎）任何期望类型的表达式中，都可以使用类型参数。因此，例如，类型参数可以用于 typeof 表达式，以获取其所代表类型的 Type 对象：

```
type Reflector<'a>() =
    member r.GetMembers() =
        let ty = typeof<'a>
        ty.GetMembers()
```

当然，在这里将整个类型泛型化有点不必要，因为该类型仅在 GetMembers() 方法内部使用。在这种情况下，类型参数可以局限于方法本身，使其成为方法类型参数。

## 成员类型参数

成员类型参数是泛型的局部化用法，将类型参数的使用范围限制在其声明所在的方法上：

```
type Reflector2() =
    static member GetMembers<'a>() =
        typeof<'a>.GetMembers()
```

泛型方法的典型用法通常不需要特殊语法，因为类型推断通常可以从其上下文中选出正确的类型，但在需要给出显式类型的情况下（如前面的代码所示），请将带括号的类型参数放在方法名和参数列表（如果有）之间：

```
let stringMembers = Reflector2.GetMembers<System.String>()
```

当然，如果需要，类型可以在类型作用域和方法作用域同时拥有（不同的）类型参数。

## 类型约束

编译器需要小心的一件事是做出它无法兑现的承诺。例如，在以下代码中（这段代码无法编译），编译器无法确定这会起作用：

```
type InterestingType<'a>(data : 'a) =
    member it.DoIt() =
        data.DoSomething()
```

具体来说，因为 DoSomething() 不是保证会出现在为 'a 传入的任何类型上的方法（当创建 InterestingType 实例时），编译器无法确定该调用会起作用。因此，它无法编译这段代码，并抱怨“Lookup on Object of Indeterminate Type Based on Information Prior to This Program Point。”

有几种解决方案可供选择。一种是完全取消泛型，改用传统的面向对象技术来处理此问题，即创建一个声明 DoSomething 方法的接口，并强制传递给 InterestingType 构造函数的任何类型都是该接口的实例：

```
[<Interface>]
type IDoSomething =
    abstract DoSomething : unit -> unit

type OOInterestingType(data : IDoSomething) =
    member it.DoIt() =
        data.DoSomething()
```

然而，这样做有一些缺点，源于类型在编译时并不完全已知——只知道类型的一部分（它继承自 IDoSomething 接口）。虽然这在简单的演示中足够了，但并不总是可行。

第二种方法是使用类型约束，这是一种由编译器强制执行的声明，在使用时必须满足：

```
[<Interface>]
type IDoSomething =
    abstract DoSomething : unit -> unit

type InterestingType<'a when 'a :> IDoSomething>(data : 'a) =
    member it.DoIt() =
        data.DoSomething()
```

类型参数声明中的 when 子句告诉编译器，无论为该参数传入什么类型都必须满足要求，在此情况下，鉴于 :> 语法，这意味着 ‘a 类型必须继承自指定类型（IDoSomething）。

以下各节将探讨 F# 编译器强制执行的许多其他类型约束。

### 类型约束

如前文所示，类型约束要求类型参数继承自指定类型，或者如果指定类型是接口，则类型参数实现该接口。

### 相等约束

相等约束要求类型具有与同类型的其他值进行相等比较的能力：

```
type MustBeEquatable<'a when 'a : equality>(data : 'a) =
    member it.Equal(other : 'a) =
        data = other
```

这是一种常用约束，与下一节介绍的比较约束一起使用。





## 比较约束

比较约束要求类型支持执行比较操作：

```
type MustBeComparable<'a when 'a : comparison>(data : 'a) =
    member it.Greater(other : 'a) =
        data > other
    member it.Lesser(other : 'a) =
        data < other
```

当然，类型如何实现其小于或大于支持完全取决于该类型本身，只要它满足这两个操作的基本签名即可。

## null 约束

null 约束只是在约束子句中列出 null：

```
type MustBeNullable<'a when 'a : null>(data : 'a) =
    class
    end
```

使用时，这会告诉编译器类型参数必须是“可为 null 的”，即常量值 null 是其可接受的值。在 .NET 4.0 中，这意味着每种类型（归功于 .NET 2.0 引入的可为 null 的类型）都是可接受的；唯一的例外是 F# 列表、元组、函数、类、记录或联合类型。

## 构造函数约束

顾名思义，构造函数约束要求给定的构造函数成员存在且可访问：

```
type MustBeConstructible<'a when 'a : (new : unit -> 'a)> =
    member it.NewIt() =
        new 'a()
```

这在给定组件需要在特定上下文中实例化的情况下特别有用——不必使用反射来调用构造函数，可以放心地直接调用构造函数（并且性能更好），因为编译器已确保其存在。

## 值类型和引用类型约束

有时，需要将可接受的类型限制为值类型集或引用类型集：

```
type MustBeStruct<'a when 'a : struct()> =
    class
    end

type MustBeClass<'a when 'a : not struct()> =
    class
    end
```

请注意，`not` 并不是类型约束的一般“反向”，而是引用类型约束的正式部分。也就是说，我们不能编写 "not null" 来创建“不可为 null”的类型约束。

## 其他约束

其他约束类型（枚举类型约束、委托约束和非托管约束）可用，但 F# 文档将其标记为“不打算用于常见用途”。显式成员约束也被贴上了这样的标签，但它在 F# 代码和示例中出现得足够多，因此了解如何读取它是个好主意，即使不建议随意使用。

## 静态解析的类型参数

在某些情况下，F# 编译器可以完全消除泛型类型参数，并简单地在编译时将类型参数替换为实际类型。声明类型参数时，这类类型参数使用插入符号（`^`）而不是单引号字符表示，并且它们最常与前一节列出的类型约束一起使用。特别是，它们在 F# 库中被频繁使用，因此 F# 开发者至少应该能够读懂它们。

顾名思义，静态解析的类型参数与“常规”类型参数的主要区别在于，静态解析的类型参数在编译时被替换（类似于 C++ 模板参数），而不是在运行时用于实例化泛型类型，如“经典” .NET 泛型那样。因此，“常规”泛型与静态解析类型参数泛型之间存在一些差异。

首先，静态解析的类型参数不能用于类型——只有方法和函数（在第三部分“函数式编程”中描述）可以拥有静态解析的类型参数。例如，可以编写一个执行一些奇怪或高度专业化数学运算的泛型函数：

```fsharp
let inline ( +# ) ( x : ^a ) ( y : ^a ) =
    x + y

let result = 1 +# 2
System.Console.WriteLine("result = {0}", result)
```

此外，如前面的示例所示，静态解析的类型参数可以用于内联函数，而“常规”泛型参数则不能。（函数和内联函数在第 13 章中有更多描述。）

由于静态解析的类型参数在编译时解析，它们允许一种额外的泛型约束类型。

## 显式成员约束

显式成员约束告诉编译器确保给定成员存在于类型上，例如方法或属性：

```fsharp
type MustBeDoItable<'a when 'a : (member DoIt : unit -> unit)>() =
    class
    end
```

这可以作为前面使用的基于继承的约束的可能替代方案，假设编译时替换是可接受的（而不是运行时替换）。但是，一般来说，如果需要指定多个成员，将这些成员放入接口并将其用作约束会更容易。

### 总结

F# 对参数化类型的支持丰富而强大，尤其是在与约束和静态解析的类型参数结合使用时，使编写可重用代码更加强大。但是，仅仅编写可重用代码只是可重用性故事的一部分；代码必须打包成一种促进可重用性并减少名称冲突的形式，这是下一章的主题。

## 打包

### 本章内容

- 了解模块和命名空间
- 在 F# 中定义程序集

虽然想象编写的类可以独立存在很美好，但现代开发环境的现实表明，一个类成千上万甚至几十万个其他类中脱颖而出，而只有有限的字符组合能产生有意义的名称。为了避免像 `OurCompanyGenericLinkedList` 这样的冗长名称，需要某种更高级的打包和语法分区系统。在 .NET 世界中，这种打包系统称为程序集，语法分区称为命名空间。作为 CLR 语言，F# 同时支持两者，但还从其函数式传统中引入了一种新机制——模块。

### 命名空间

.NET 支持一种词法作用域系统，允许同名的不同类型彼此整齐地分隔开来，这被称为命名空间。从本质上讲，命名空间只是类型名前缀，在实际使用中通常可以通过某种命名空间包含语句（例如 C# 中的 `using` 或 Visual Basic 中的 `Imports`）来避免。命名空间几乎没有运行时组件——CLR 内部通过其完全限定名引用每种类型。因此，命名空间纯粹是程序员的便利。

### 引用命名空间

在 F# 代码中，要将命名空间中的类型列表包含在顶级可访问名称列表中，请使用 `open` 关键字，后跟命名空间名称：

```
open System
open System.Diagnostics
open System.Reflection
```

可以在各种作用域中使用 open 语句，但由于该语句的效果仅在其使用点之后才会显现，一些惯用的 F# 用法认为所有此类 open 语句都应出现在 F# 源文件或脚本的顶部。

与大多数 .NET 语言一样，当命名空间通过 open 语句引用后，使用类型名时可以省略命名空间前缀：

```
Console.WriteLine("Much shorter, thank you")
```

与许多其他 .NET 语言一样，F# 会自动为 F# 程序员打开许多不同的命名空间，因为这些命名空间中的类型被认为非常常见，要求 F# 程序员手动打开它们会很麻烦。因此，每个 F# 文件在文件顶部都有一个“静默”的打开列表，仿佛开发者写了：

```
open Microsoft.FSharp.Core
open Microsoft.FSharp.Core
open Microsoft.FSharp.Core.LanguagePrimitives
open Microsoft.FSharp.Core.Operators
open Microsoft.FSharp.Core.Text
open Microsoft.FSharp.Collections
open Microsoft.FSharp.Core.ExtraTopLevelOperators
```

这个列表中最明显缺失的是任何常见的 .NET Framework 类库命名空间，例如 System。

### 定义命名空间

由于命名空间作为一种机制，用于将同名类彼此分隔并防止意外的名称冲突，因此 F# 开发者定义自己的类型所在的命名空间也很重要。在 F# 中这样做出乎意料地容易——namespace 后跟所需的命名空间会打开一个新命名空间，该命名空间保持打开状态，直到被新的命名空间声明替换。（不过，缺少命名空间声明确实意味着代码定义在“空”命名空间中——稍后会详细说明。）

因此，在 Examples 命名空间中定义类型 Person 将如下所示：

![](img/1a8325e3442402ea66a50047eacf6e46_193_0.png)

```
namespace Examples

    open System

    type Person(fn : string, ln : string, a : int) =
        member this.FirstName = fn
        member this.LastName = ln
        member this.Age = a
        override this.ToString() =
            String.Format("{0} is {1} years old",
                this.FirstName, this.LastName, this.Age)

namespace MoreExamples

type Student() =
    override this.ToString() = "Student"
```





这定义了两个类型，一个正式名为 Examples.Person，另一个正式名为 MoreExamples.Student。F# 不允许命名空间嵌套；要创建“嵌套”命名空间，例如 Examples.Cool，必须在命名空间声明中给出完整的“嵌套”名称。

请注意，F# 不允许在 F# 文件的第一个命名空间声明之前出现任何代码，因此常规的 F# 编程习惯会让第一行表示所使用的命名空间，否则整个文件都不使用命名空间。

## 模块

模块源自 F# 的函数式根基，通过其继承的 OCaml 编程语言而来。传统上，函数式语言需要一种方法将函数与其他可能同名的函数分隔开，但又不希望像 .NET 开发者随意抛弃命名空间那样“丢失”那个名称容器前缀。例如，add 可能有多种不同的含义，而 List.add 澄清了这一点。

使 F# 的情况更加复杂的是，如前所述，CLR 中的命名空间本质上是平台之上语言的抽象，而不是 CLR 认可的正式构造。因此，命名空间“拥有”顶层函数的函数式风格在与其他 .NET 语言互操作时可能会带来问题。结果，F# 选择引入另一种机制，即模块，表面上看似乎与命名空间直接冲突。然而，模块和命名空间的行为有显著差异，并服务于不同的目的。

## 引用模块

要使用模块，F# 再次重用 open 关键字以产生类似的效果——打开模块会使该模块内声明的函数和类型可用，而无需使用完全限定名。在此层面上，命名空间和模块之间几乎没有区别，大多数 F# 程序员在使用它们时甚至不会知道其中的区别。

## 定义模块

定义模块相对简单，与命名空间一样：module 关键字后跟一个合法的标识符名称开始模块定义，该模块声明的作用域一直持续到被新的声明替换：

```
module Examples
module Examples =
    open System

type Person(fn : string, ln : string, a : int) =
    member this.FirstName = fn
    member this.LastName = ln
    member this.Age = a
    override this.ToString() =
        String.Format("{0} {1} is {2} years old.",
        this.FirstName, this.LastName, this.Age)
module MoreExamples =
    type Student() =
        override this.ToString() = "Student"
```

Code snippet Packaging.fs

然而，这里发生了一些微妙且略有不同的事情：第一个 `module` 声明正在为所有后续声明建立一个总体容器，因此前面示例中 `Person` 类型的正式名称将是 `Examples.Person`。之所以重构，是因为每个后续模块声明都是“顶层”声明内部的一种 `type` 定义，这一点从第二个声明需要 `=` 且其内容必须缩进可以看出，这与类型定义的要求相同。

F# 编译器会自动为每个给定的 F# 源文件分配一个默认模块/命名空间名称，将其定义为源文件本身（去掉扩展名）。然而，此规则仅适用于单文件 F# 应用程序或脚本；多文件应用程序或库必须在第一行有 `namespace` 或 `module` 声明，因此即使不需要，提供一个也是好习惯。

请注意，命名空间可以（并且经常会）包含模块，如下所示：

![](img/1a8325e3442402ea66a50047eacf6e46_195_0.png)

```
namespace Packaging
module Examples =
    open System
    type Person(fn : string, ln : string, a : int) =
        member this.FirstName = fn
        member this.LastName = ln
        member this.Age = a
        override this.ToString() =
            String.Format("{0} {1} is {2} years old.",
            this.FirstName, this.LastName, this.Age)
module MoreExamples =
    type Student() =
        override this.ToString() = "Student"
```

Code snippet Packaging.fs

F# 库的大部分是用这种风格编写的。

模块和命名空间在定义方面存在巨大差异，更引人注目的是它们的内容：命名空间只能在其中定义类型，而模块可以在其中定义类型和/或函数和/或值（参见第 13 章）：

```
module Packaging

open System

module FunctionalExample =
    let doSomething() =
        Console.WriteLine("I did something!")
    let aValue = 5
```

面向对象思维可能会将 F# 模块视为一个文件大小的类，它自动包含其中所有顶层声明的元素，这并不完全错——在 IL 层面，如果没有其他模块或命名空间声明，模块会被编译为类，模块级函数作为静态方法，模块级值作为属性。

这就引发了一个棘手的问题：F# 开发者应该偏好模块还是带有静态成员的类型，并且没有明确的答案。一般来说，似乎普遍意见倾向于代码将如何被使用——如果代码将由其他 F# 程序使用，则偏好模块（就像 F# 库的大部分情况一样），但如果代码旨在供其他 .NET 语言使用，那么带有静态成员的类可能是更好的方法。特别是，如果目标是创建 C# 2.0 静态类的道德等价物，那么 F# 模块是正确的选择。

### 摘要

F# 同时支持命名空间和模块，这是围绕类型的传统“名称游戏”中的一个新变化。一般来说，F# 开发者可以发现最佳做法是使用命名空间来声明“高级别”名称（例如公司名称），并使用模块将紧密相关的函数和值分组在一起，在一个提供与类相似——但不完全相同——功能的构造中。

## 自定义特性

## 本章内容

- 了解 F# 中的特性语法
- 定义新的自定义特性
- 应用自定义特性

自定义特性构成 .NET 平台的核心部分，作为 Microsoft 语言家族中一名十足的成员，F# 使用和支持自定义特性，与 C# 或 Visual Basic 一样轻松且广泛。

## 使用自定义特性

与大多数 .NET 语言一样，F# 使用多种 BCL 定义的特性来帮助描述代码应如何被编译和使用，不仅由其他用 F# 编写的程序使用，也由用其他语言编写的其他 .NET 程序使用。

与其他语言中定义的自定义特性一样，自定义特性可以出现在 F# 定义语言原子的几乎任何地方，因此自定义特性可以出现在（除其他位置外）字段、方法或类型上，其方式高度类似于 C# 和 Visual Basic 自定义特性语法的结合，同时使用方括号和尖括号：

```
open System

[<Serializable>]
type Person(FirstName : string, LastName : string, Age : int) =
    override p.ToString() =
        String.Format("Person: {0} {1} {2}",
            FirstName, LastName, Age)
```

可以推断，这定义了一个名为 Person 的类，其上标注了 BCL 定义的 `Serializable` 特性，指示该类可以使用标准 BCL 序列化类和方法进行序列化。

如果特性定义或需要附加信息（例如，在编译针对标注了 `Obsolete` 特性的已弃用方法或类时要显示的可选消息），则这些参数会按顺序或作为名称-值对传递，具体取决于特性的定义方式。关于按顺序参数和名称-值对参数之间差异的更多细节将在“创建和使用”部分中介绍。

然而，由于 F# 提供了一些 C# 和 Visual Basic 都不具备的额外语法元素，例如模块级函数和绑定（有关函数的更多细节请参见第三部分“函数式编程”，有关模块的更多细节请参见第 11 章），F# 还允许在函数级别定义自定义特性：

```
[<EntryPoint>]
let Main args =
// ...
```

如第 18 章中更详细地描述，这在该名称-值绑定定义的静态元素（属性或方法）上定义了自定义特性，稍后可以通过反射或其他形式的元数据消费者（例如许多 Visual Studio 工具使用的非托管元数据 COM 接口）来发现。在此特定情况下，如下文所述，`EntryPoint` 特性告诉 F# 编译器应用程序中的入口点在哪里定义，而不仅仅是假设此程序集中要编译的最后一个文件是入口点。

以下是 .NET 环境和/或 F# 语言定义的自定义特性列表，以及该特性在编译和/或执行期间产生的效果。

## EntryPoint

此特性由 F# 语言定义，以帮助程序员定义程序中要执行的入口点（第一行代码）；它在 F# 类库项目中没有效果。

通常，如果没有此特性，F# 会将项目中的最后一个模块（文件）编译为入口点，并将模块级定义的序列编译为要执行的代码行；这正是允许 F# 编写如下一行程序的原因：

```
Console.WriteLine("Hello world!")
```

作为功能齐全的 .NET 应用程序。然而，在某些情况下，F# 开发者可能希望（或需要）采用更类似 C# 或 Visual Basic 的方式来处理应用程序的入口点，并将入口点定义为类的成员方法：

```
type App() =
    [<EntryPoint>]
    member this.Main(args) =
        System.Console.WriteLine("Hello world!")
        0
```

虽然这会编译通过，但在运行时会抛出异常，声明标注了 EntryPoint 的方法必须是静态的。当定义标注了 EntryPoint 的静态方法时，



然而，F# 编译器最终（通过一个警告）揭示了 F# 希望 EntryPoint 使用的惯用方式：在模块级别函数上：

```
type App() =
    member public __.Main(args) =
        System.Console.WriteLine("Hello world!")
        0
```

```
[<EntryPoint>]
let Main(args) =
    let app = new App()
    app.Main(args)
```

或者，App 中的方法也可以是静态的，尽管常见的 .NET 惯用法认为，拥有一个单例 App 对象实例可以是存放单例数据和设置的有用位置。

请注意，F# 编译器将强制要求标记了 EntryPoint 的方法接受一个参数（表示传递给应用程序的命令行参数的字符串数组），并隐式返回 int（应用程序的“退出代码”）。

当然，与所有 .NET 应用程序一样，命令行参数始终可以通过 System.Environment 方法 GetCommandLineArgs() 检索，退出代码可以在终止前通过 System.Environment.ExitCode 属性或 System.Environment.Exit() 方法调用设置，因此不需要显式的 EntryPoint。

## 已弃用

当 System.Obsolete 特性定义在类型、方法、命名空间、模块或其他 F# 元素上时，当代码（无论是 F# 还是其他语言）使用该元素时，可以生成一个警告：

```
open System

type ObsoleteExperiment() =
    [<Obsolete>]
    member __.TestMethod() =
        System.Console.WriteLine("Don't use this!")
```

```
let e = new ObsoleteExperiment()
e.TestMethod()
```

编译时，对 TestMethod() 的调用会生成 F# 编译器的警告：“此构造已弃用。” 因为这是 BCL 级别的特性，更重要的是，其他编译器（例如 C# 或 Visual Basic 编译器）也会遵循该特性并发出类似或相同的警告。

如果被弃用功能的作者愿意，还可以向客户端传递一条消息，说明为什么不应使用此特定构造：

```
type ObsoleteExperiment() =
    [<Obsolete("This method really just sucks")>]
    member e.AnotherMethod() =
        null.ToString()
```

此消息随后会出现在编译器警告中，紧跟在标准的“此构造已弃用”文本之后。

如预期，此特性应仅在代码重构期间使用，以向客户端指示此构造最终可能会被删除（删除时会破坏客户端代码）。实际上，Obsolete 还有一个有趣的副作用：带有 Obsolete 注释的方法不会出现在 Visual Studio IntelliSense 下拉列表中，这是为了尽量减少其在新代码或重构客户端代码中的使用。

## 条件编译

System.Diagnostics.Conditional 特性将代码标记为条件编译，具体取决于编译期间是否指定了编译器定义的字符串（通常是 "DEBUG"，表示 Debug 生成的编译器定义字符串）为“开启”。如果在编译期间不存在该字符串，则对带有 Conditional 注释的方法的调用根本不会发生。

例如，考虑这个类：

```
open System
open System.Diagnostics
type ConditionalDemo(data : string, count : int) =
    [<Conditional("DEBUG")>]
    member c.DumpInternals() =
        Console.WriteLine("(data: {0}, count: {1})",
            data, count)
    override c.ToString() =
        String.Format("ConditionalDemo()")
```

DumpInternals 方法实际上只会在调试生成期间执行，因为方法调用的编译仅在将 "DEBUG" 字符串作为编译器标志传递的条件下才会发生：

```
let cd = new ConditionalDemo("password*", 5)
Console.WriteLine(cd.ToString())
cd.DumpInternals()
```

因此，最后一行（对 DumpInternals 的调用）将仅出现在 Debug 生成中。

此特性旨在让 .NET 开发人员免于使用 #if/#endif 标记将调试或诊断代码括起来，以将其排除在 Release 生成之外。

## 参数数组

当 System.ParamArray 特性定义在方法（或函数）参数列表的最后一个参数上时，它告诉 .NET 环境将此视为可变参数方法：

```
open System
type ParamArrayExperiment () =
    member e.TestMethod( [<ParamArray>] args : obj array ) =
        for o in args do
            System.Console.WriteLine(o.ToString())
```

```
let e = new ParamArrayExperiment ()
e.TestMethod("one", 2, 3.0)
e.TestMethod("This is just one argument")
e.TestMethod() // No arguments, empty array
```

ParamArray 特性必须出现在参数列表的最后一个参数上，并且在 ParamArray 参数之前的任何参数在调用时仍必须存在，以便方法调用能正确编译。

F# 还允许将此特性应用于传递给函数的参数：

```
let varargsFunction([<ParamArray>] args : obj array) =
    for o in args do
        System.Console.WriteLine(o.ToString())
```

然而，仅仅因为我们可以将特性放在函数上，并不意味着 F# 允许使用可变参数样式调用函数：

```
varargsFunction("one", 2, 3.0)
// error: This expression was expected to have type obj array
// but here has type 'a * 'b * 'c
```

这里的问题是，从语法上讲，F# 希望将逗号分隔的列表视为构成传递给函数的单个参数的元组类型实例，而不是将它们收集到数组中进行传递。因此，从惯用法上讲，ParamArray 仅用于类的方法。

> 请注意，调用该函数的其他 .NET 语言可能会将其视为可变参数数组，具体取决于语言的详细信息；有关更多详细信息，请参见第 18 章。

## Struct、Class、AbstractClass、Interface、Literal 和 Measure

这些特性是 F# 特有的，用于描述 F# 类型应如何映射到底层 CLR（在 Struct、Class、AbstractClass 或 Interface 的情况下）、F# 类型应如何编译（在 Literal 的情况下），或 F# 类型应如何相对于其他 F# 类型来查看（在 Measure 的情况下）。

Struct 在第 7 章中描述，Class 和 AbstractClass 在第 8 章中描述，Interface 在第 9 章中描述。Literal 和 Measure 在第 3 章中描述。

## 程序集特性

各种 Assembly 特性用于配置 F# 在编译期间将发出到已编译程序集中的程序集级别清单元数据。这些与 Visual Studio 编译器从“属性”页面为 Visual C# 和 Visual Basic 项目生成的特性相同，但考虑到 F# 最近才加入 Visual Studio 家族，希望设置这些值的 F# 开发人员应假设他们需要“手动”完成，即在项目的一个 .fs 文件中使用 assembly 前缀指定这些特性。例如，要将程序集标记为版本 1.0.0.0，所有者为 Neward and Associates，一个 .fs 文件应包含：

```
open System.Reflection

[<assembly:AssemblyVersion("1.0.0.0")>]
[<assembly:AssemblyCopyright("© 2010 Neward & Associates")>]
do
()
```

请注意，要将特性“附加”到类型或函数级别之外的内容，F# 编译器要求所有程序集级别特性都附加到文件顶层声明的 do 块上。通常，将这些特性放入包含程序入口点的同一文件中（如果指定了入口点）通常是最简单的。

这些特性（AssemblyFileVersion、AssemblyDescription、AssemblyTitle、AssemblyCopyright、AssemblyTrademark、AssemblyCompany、AssemblyKeyFile 等）在 System.Reflection 命名空间的 MSDN 文档中有更详细的描述——除了 F# 语法之外，它们与 C# 或 Visual Basic 中描述的示例完全相同。

## 默认成员

当用于类型时，此特性指示该类型的默认成员，通常在其他 .NET 语言中用作访问索引器属性的简写方式。

## Serializable 和 NonSerialized

Serializable 特性用于将类型标记为可序列化，这是一种过程，通过该过程对象实例可以被减少为字节流，然后从同一字节流中重新实例化，并包含序列化时所具有的相同字段数据。NonSerialized 特性用于将字段标记为在标记了 Serializable 的类型中免于此序列化过程。

有关 Serializable 和 NonSerialized 的更多详细信息，请参阅 MSDN 文档和 System.Runtime.Serialization 命名空间。

## 自动打开

这是仅适用于 F# 的特性，可在程序集级别使用。使用时，它接受一个字符串作为参数，指示命名空间或模块名称。引用此程序集时，此特性中指定的命名空间或模块会自动打开，就像 F# 程序员在引用该程序集的脚本或源文件中键入了 open <namespace> 一样。

在 F# 之外它没有意义。

## 其他特性

.NET BCL 中充满了用于各种技术特定场景的其他特性，例如 Windows Communication Foundation (WCF) 代码中用于指示服务和客户端通信绑定的自定义特性。这些特性的使用遵循与前面特性相同的模式，对这些特性的更深入介绍将随第 IV 部分“应用程序”中的相应文本一起提供。





当然，F# 开发者随时可以创建自己的自定义特性，如下一节所述。但是，除非 F# 开发者构建类似于 Entity Framework、WCF 或其他面向基础设施的库或工具，否则大多数自定义特性只会被使用，而不会被创建。

## 创建与使用

### 创建

任何精通在 C# 或 Visual Basic 中创建自定义特性的开发者，都会发现在 F# 中创建自定义特性的过程惊人地相似。这并非偶然，要归功于 F# 作为既是函数式语言又是面向对象语言的混合特性。

从根本上说，在 F# 中创建自定义特性类型包括定义一个继承自 `System.Attribute` 基类的新类型，并使用一个特性（`AttributeUsage`）来装饰该新类型，以描述新类型可以作为特性使用的位置，并确保新类型可以被其他 .NET（F# 或其他）程序集找到。然后，要在 F# 或其他语言中使用它，只需引用包含自定义特性的程序集并在需要的地方使用该特性。（这假设有人——编译器、库或运行时环境——会以某种方式使用反射来发现该特性，我们将在下一节中介绍。）

例如，设想一个需求：如果抛出异常，客户要求识别负责生成异常代码的程序员或团队（可能是为了解雇他们，或者至少威胁要收走他们的视频游戏特权）。因为 Exception 基类定义了一个成员，提供对生成异常的成员的反射访问（`TargetSite`），所以在捕获异常时，我们可以查询异常的来源，看它是否带有我们的自定义特性，如果有，就显示编写该代码的罪魁祸首及其可怜的借口。

首先，需要定义自定义特性。从本质上讲，自定义特性只是一个继承自 `System.Attribute` 基类的类：

```
type BlameAttribute() =
    inherit System.Attribute()
```

此时，它已成为特性家族的正式成员，可以在代码中使用：

```
<Blame()>
let faultyMethod() =
    null.ToString()
```

目光敏锐的读者会注意到，该类定义为 `BlameAttribute`，但使用时为 `Blame`；这是一种 .NET 约定，源自 .NET 的早期时代，并一直被所有 .NET 语言所遵循。从语法上完全可以定义不带“Attribute”后缀的自定义特性，但这样做在代码评审中可能会遭到反对，并在下次团队会议上承担臭名昭著的“买甜甜圈”职责。

然而，此自定义特性需要携带一些额外数据，正如之前所述的需求，即最后修改此有缺陷代码的程序员，以及一个可选的原因，说明此代码为何如此糟糕。从使用角度来看，这意味着我们希望这样使用它：

```
[<Blame("Aaron Erickson")>]
let faultyMethod() =
    null.ToString()
```

或者如果他想提供一个借口，如下所示：

```
[<Blame("Aaron Erickson", Reason="I told it's not done!")>]
let faultyMethod() =
    null.ToString()
```

换句话说，这意味着该特性需要一个必需参数和一个可选参数。对于特性来说，这意味着类必须具有一个构造函数参数（必需参数）和一个可读写字段或属性（可选参数）。如第 8 章所述，这意味着特性必须如下所示：

```
open System
type BlameAttribute(owner : string) =
    inherit Attribute()

    let mutable reason = ""

    member public b.Owner
        with get() = owner
    member public b.Reason
        with get() = reason
        and set(value) = reason <- value

override b.ToString() =
    String.Format("Blame {0}({1}",
        b.Owner,
        if b.Reason = ""
        then ", just because!"
        else ", because " + b.Reason)
```

限制 BlameAttribute 可以使用的位置类型可能会有所帮助——例如，在方法参数上定义 Blame 没有意义——这可以通过在 BlameAttribute 本身上使用另一个特性，即 AttributeUsage 特性来实现：

```
[<AttributeUsage(AttributeTargets.Assembly |||
    AttributeTargets.Class |||
    AttributeTargets.Constructor |||
    AttributeTargets.Enum |||
    AttributeTargets.Field |||
    AttributeTargets.Interface |||
    AttributeTargets.Method |||
    AttributeTargets.Module |||
    AttributeTargets.Property |||
    AttributeTargets.Struct)>]
type BlameAttribute(owner : string) =
// ...
```

这为编译器提供了必要的支持，以确保 `Blame` 只能放置在程序集、模块、类、枚举、接口、结构、构造函数、字段或方法上。

此时，该特性已可供使用；然而，在运行时实际提取它需要更多代码，这些代码不在特性本身内，而在想要使用该特性的代码内。

### 使用

使用自定义特性需要使用 .NET 的反射 API，它提供对 .NET 程序集中包含的完整保真元数据的访问。对 .NET 反射 API 的完整讨论超出了本特定问题的范围，但幸运的是，`Exception` 类提供了一种简单的解决方法：因为 `Exception` 对象的 `TargetSite` 属性提供了生成异常的反射元素，所以使用它来查找责任方相对简单，前提是附加了 `Blame` 特性。

当然，必须先捕获异常：

```
try
    faultyMethod() |> ignore
with
| ex ->
    Console.WriteLine("Bam!")
```

每个反射对象（无论它表示方法、字段、属性、类还是其他反射元素）都有一个定义在其上的方法 `GetCustomAttributes()`，它返回一个对象数组，包含在该反射元素上定义的任何自定义特性。因此，例如，当前面的有缺陷代码被调用时，Exception 对象的 `TargetSite` 将指向一个表示 `faultyMethod` 方法的 `System.Reflection.MethodInfo` 对象。在其上调用 `GetCustomAttributes()` 时，它将返回在 `faultyMethod` 上定义的任何自定义特性，目前只有一个。

但是，由于给定的反射元素可以有零到多个自定义特性，`GetCustomAttributes()` 提供了一种简单的方法来过滤掉所有自定义特性，只保留感兴趣的那一种，方法是传入该特性的 `System.Type`。

`GetCustomAttributes()` 还接受一个布尔参数，指示搜索自定义特性时是否应考虑元素的父类定义版本——例如，如果所涉及的方法是派生类的重写成员，是否应搜索基类中定义的该方法版本，以查看那里是否也出现了自定义特性？

因此，提取 `Blame` 特性的代码如下所示：

```
try
    faultyMethod() |> ignore
with
| ex ->
    let tgt = ex.TargetSite
    let custAttrs =
        tgt.GetCustomAttributes(typeof<BlameAttribute>, true)
    if custAttrs.Length > 0 then
        Console.WriteLine("Aha! {0}", custAttrs.[0])
    else
        Console.WriteLine("Nobody to blame, sorry!")
```

请注意，`GetCustomAttributes()` 返回的自定义特性数组是一个 `obj` 数组，如果需要访问 `BlameAttribute` 的特定属性，则需要进行向下转换：

```
try
    faultyMethod() |> ignore
with
    | ex ->
        let tgt = ex.TargetSite
        let custAttrs =
            tgt.GetCustomAttributes(typeof<BlameAttribute>, true)
        if custAttrs.Length > 0 then
            let blame = (custAttrs.[0]) :?> BlameAttribute
            Console.WriteLine("Aha! {0} did it!", blame.Owner)
        else
            Console.WriteLine("Nobody to blame, sorry!")
```

坏程序员。没有披萨。

当然，这种相同的技术也可用于为类型和成员提供可在运行时访问的文档，类似于 Ruby 或 Python 等动态语言提供的功能，以便使用 F# REPL 的 F# 开发者在 REPL 开发期间可以发现类型及其附带的文档。自定义特性也可以应用于十几种其他场景，仅受 .NET 开发者想象力的限制。

### 总结

与任何优秀的 .NET 公民一样，F# 提供对 CLR 所需元数据的完整保真访问，而这种访问至少部分是通过定义、应用和使用自定义特性来实现的。语法与 C# 或 Visual Basic 使用的语法惊人地相似——但在许多方面更加简洁——因此对于有经验的 .NET 开发者转向 F# 来说，这不应该成为任何障碍。





# PART III 函数式编程

- CHAPTER 13: 函数
- CHAPTER 14: 不可变数据
- CHAPTER 15: 数据类型
- CHAPTER 16: 列表处理
- CHAPTER 17: 管道与组合

## 函数

### 本章内容

- 关于函数的推理
- 理解类型限制
- 使用一等公民函数
- 函数的部分应用

你对函数的思考方式，是 F# 与其他 .NET 语言最显著的区别之一。这并不取决于函数在底层是如何表示的。相反，这更多与函数在概念上的使用方式有关。

在使用 F# 的函数式风格进行编程时，函数被视为与任何对象一样的另一种数据类型。函数经常被传入其他函数，也从其他函数返回。它们还经常通过部分应用或闭包在内部存储数据。

虽然其他语言也可以做到这一点，但这并不是一个经常使用的特性，需要一些时间来适应。然而，随着时间的推移，你会发现，通过更频繁地利用这些函数式特性，你可以在代码简洁性和清晰度方面带来很多好处。的确，F# 的很多力量都来自于这种避免对象、专注于函数的风格。

### 传统函数调用

传统上，在 C、C++ 和 C# 等主流命令式语言中，我们将函数视为与程序中流动的数据完全不同的东西。函数接收一组数据，对这些数据进行一些操作，并且很可能以某种方式改变程序的状态。它们就像程序执行流经的通道，沿途改变各种数据状态。

不幸的是，这种方法使得构建可重用组件变得困难。如果没有传递函数的能力，就很难在运行时组合新结构、为测试替换组件，或者让子组件与其父组件通信。多年来，出现了各种技术来缓解这一问题。

最早的技术之一是使用函数指针（又称委托）。函数指针允许我们传递内存中函数的位置，以便稍后调用。然而，这些函数指针定义起来很麻烦，而且通常缺乏类型安全。此外，由于使用这种技术的语言通常只有编译时类型检查，往往需要构建临时的运行时类型系统。

另一种常见的技术是使用抽象继承。这种技术的一般概念是：你定义一个抽象类，要求填充某些成员函数。然后，你将函数作为这个抽象类的具体实现来传递。然而，这种方法需要编写大量额外代码，而且由于继承类可能有隐藏的私有变量，会出现对未指定行为的依赖。

还有另一种是事件机制。事件允许我们通过一种特殊的机制（用于调用函数指针集合）轻松地将回调注入现有代码。然而，除了使用函数指针固有的运行时类型问题外，由于依赖于订阅者，它还有一大堆其他问题。我们如何确保调用的是正确的订阅者？我们如何确保订阅者正确取消订阅？此外，顺序通常无法保证，尤其是在进行许多异步调用时。这些因素的组合会使事件驱动编程变成一团纠结的依赖关系。

正如你将在第 14 章中发现的，使用这些结构时出现的许多问题源于仅编译时的类型系统或共享状态的使用。然而，即使忽略这些问题，我们发现即使是为了使用一个额外的可组合调用，也必须编写大量额外代码。出于这个原因，命令式程序员通常避免这些语言特性，因为它们会给程序增加大量冗余。相反，他们选择编写僵化的代码，并使用复制粘贴作为主要的代码重用形式。

### 数学函数

在函数式编程中，函数被视为一等公民语言结构。像在数学中一样，函数可以被部分填充并赋值给变量。函数可以被传入其他函数，也可以从其他函数返回。它们甚至可以在其他函数内部内联编写，共享父函数的输入变量。

这使得在 F# 中编写代码比其他语言更像数学。你经常在运行时通过其他函数来组合函数。然后，你可以将数据推入生成的函数以获得结果。

与其设计对象的行为（该对象由其他对象组成），不如设计函数的行为（该函数由其他函数组成）。这些想法在根本上非常相似，但无需不断定义对象，你就能生成更少的结构代码。另一个主要区别是，与对象不同，函数具有不可变的内部状态。给定相同的参数集，它们始终具有相同的行为。这使得它们更容易测试，并且更有可能完全按照你的意图执行。

### 从 C# 过渡

如果你对 C# lambda 表达式非常熟悉，那么你就已经领先一步了。C# lambda 表达式可以说是一等公民语言元素。它们会捕获作用域内的变量。它们甚至提供了一些有限的类型推断。F# 函数（和 lambda 表达式）支持所有这些特性以及更多。

首先，它们具有更好的类型推断。你很少需要定义 F# 函数的输入和输出类型。这是因为 F# 编译器使用强大的 Hindley-Milner 类型推断算法（http://www.codecommit.com/blog/scala/what-is-hindley-milner-and-why-is-it-cool）。仅这一点就大大减少了代码量。

这意味着不需要构建中间对象来在函数之间移动数据。也就是说，参数可以一次传入一个，并且可以返回多种数据类型的集合。这意味着不需要定义仅用于在函数之间移动数据的中间类。

第三，F# 函数支持尾递归优化。这意味着，如果编写方式使得递归调用始终在返回前的最后一步发生，F# 函数不会溢出栈。这允许你在更多情况下利用递归，并确信你的递归函数将按预期执行。

也许相对于 C# lambda 表达式最大的特性是，F# 函数不需要包含在显式类中。使用 F# 的交互窗口，你可以一次一个函数地组合程序，尝试不同的想法。这使得开发速度更快，因为不需要先建立僵化的面向对象设计，就可以简单地尝试新想法。面向对象架构可以在程序的基本思想成熟后再应用。这种编写软件风格的最大好处之一是，测试最终是函数级别的，因此不需要为架构变更不断重写。

### 函数参数和返回值

F# 中的函数参数和返回值与其他 .NET 语言略有不同。它们具有不同的语法，并且默认使用类型推断。这两个特性都直接来自 F# 的 ML 传统。

然而，由于 F# 与 C# 或 VB 一样编译为 IL，它最终也受限于相同的底层类型表示。比任何其他 .NET 平台语言都更为重要的是，理解这个类型系统及其在泛化和限制方面的能力局限。同样，学习通过利用 F# 的 inline 关键字来增强类型泛化和限制，从而超越这些限制，将是一大助益。

### 自动泛化和限制

在 F# 中，每个函数参数的类型都会尽可能通过上下文自动解析。编译器检查参数的使用方式，并尝试提供满足底层 CLR 类型系统允许的最一般情况的类型。这个过程称为自动泛化。




请看这个函数，它只是返回两个参数中的最小值：

```
> let min arg1 arg2 = if arg1 < arg2 then arg1 else arg2;;
```

```
val min : 'a -> 'a -> 'a when 'a : comparison
```

这里，类型推断引擎发现 arg1 和 arg2 在 min 函数内部使用小于运算符进行了比较，因此推断出 min 的参数必须与小于运算符的参数具有相同的限制。也就是说，它们必须是相同的类型，并且具有比较约束。小于运算符也可以是另一个函数。在这种情况下，参数类型将根据该其他函数的签名进行推断。

这里有几个重要的注意事项。首先，如果未观察到数值运算符在其他上下文中使用，则它们会被解析为 int。例如，如果你在没有任何上下文的情况下定义一个简单的 add 函数，你可能期望它推广到加法运算符的所有潜在输入。情况并非如此；相反，它默认会接受并返回整数。

```
> let add a b = a + b;;
```

```
val add : int -> int -> int
```

如果你为编译器提供此函数的外部上下文，它将根据该上下文解析参数。

```
> let add a b = a + b
add 2.0 3.0;;
```

```
val add : float -> float -> float
```

然而，由于函数签名现在已被确定为接受两个浮点数并返回另一个浮点数，如果你现在尝试将此函数与 int 类型一起使用，它将失败。

```
> add 2 3;;
add 2 3;;
^^^^^
C:\Users\Rick\AppData\Local\Temp\stdin(6,5): error FS0001: This expression
was expected to have type
float
but here has type
int
```

当然，这远非理想。为什么你需要为每种基本数据类型编写 add 函数的特定版本？幸运的是，你不需要。解决这个问题的方法是：内联关键字和静态解析的类型参数。

## 内联关键字

与其他支持此关键字的语言类似，当使用内联定义函数时，生成的函数会在编译时直接注入到调用它的位置。在旧语言中，这样做是为了执行速度。在紧密循环中，函数调用可能会有显著的开销。

然而，随着现代处理器的出现，这已不再是大问题。如今，我们的处理器经常空闲，缺乏信息。函数调用的成本通常只是整体开销中的一小部分。此外，现代编译器在优化方面要好得多，并且在适当的时候通常会自动进行内联。出于这些原因，C# 和 VB.NET 语言选择不包含此功能。

在 F# 中，内联主要用于其对类型推断的影响。内联函数支持更强大的类型推断，因为它不像其他函数那样紧密受 CLR 规则的约束。它可以根据静态解析的类型参数推断参数。

因此，与前一节中我们看到的 add 函数被自动限制为只接受单一类型的输入参数不同，如果我们将相同的函数定义为内联，它现在可以接受任一类型。

```
> let inline add a b = a + b;;

val inline add :
   ^a -> ^b -> ^c
   when (^a or ^b) : (static member ( + ) : ^a * ^b -> ^c)

> add 2.0 3.0;;
val it : float = 5.0

> add 2 3;;
val it : int = 5
```

在这种情况下，编译器正在对加法运算符进行泛型化，尽管它本身并非泛型。只要传递的参数支持接受另一种类型的加法运算符，它就会正确解析。唯一的注意事项是，这种推断只能在编译时发生。定义为内联的函数无法从其他 .NET 语言使用。

## 类型标注

在 F# 中，有时有必要显式描述你的类型参数。大多数时候，类型推断之所以工作不正确，是由于程序其他地方存在 bug。然而，偶尔编译器无法为你确定参数的类型，或者会推断出你不期望的类型。无论哪种情况，理解类型标注对于有效编写 F# 代码都是必不可少的。

基本类型标注语法很简单；你只需将参数用括号括起来，在参数名后添加冒号，然后在其后表达类型。

```
> let plusOne (x: int) = x + 1;;
```

```
val plusOne : int -> int
```

在此示例中，我们正在标注 x，但返回类型仍被推断。要标注返回类型，请在参数列表后放置冒号，后跟要返回的类型。

```
> let plusOne x : int = x + 1;;
```

```
val plusOne : int -> int
```

返回类型以及每个参数都可以单独标注，也可以不标注。

```
> let plus x (y: double) = x + y;;
```

```
val plus : double -> double -> double
```

通常只需标注一个参数，就能确保类型推断正确工作，或者找到导致程序编译失败的那个讨厌的 bug。这最终有点像多米诺骨牌。当一个类型被正确识别时，许多其他类型也会迎刃而解。一旦其周围的类型被解析，错误的代码就会显而易见。

## 泛型和类型约束

F# 的类型系统不仅限于基本类型。它支持与其他 .NET 语言一样完整的泛型和类型约束范围。事实上，其类型系统可以自动推断其中的大部分。

例如，如果你编写一个使用 `equals` 运算符比较两个参数的函数，参数会自动泛型化为具有 `equality` 比较约束的泛型类型。

```
> let areEqual arg1 arg2 =
    arg1 = arg2;;

val areEqual : 'a -> 'a -> bool when 'a : equality
```

然而，在进行类型标注时，也可以显式强制这些约束。这可以通过应用 `when` 关键字来完成。

```
> let areEqual<'a when 'a : equality> (arg1: 'a) (arg2: 'a) =
    arg1 = arg2;;

val areEqual : 'a -> 'a -> bool when 'a : equality
```

在某些情况下，你可能希望对一个类型施加多个约束。为此，请使用 `and` 关键字分隔每个约束。

```
> let isNull<'a when 'a : equality and 'a : null> (arg: 'a) =
    arg = null;;

val isNull : 'a -> bool when 'a : equality and 'a : null
```

常用泛型类型约束列表如下。

| 约束 | 示例 |
| :--- | :--- |
| 类型（或父类型） | <'a when 'a : Object> |
| 可空 | <'a when 'a : null> |
| New() | <'a when 'a : ( new: unit -> 'a )> |
| 值类型 | <'a when 'a : struct> |
| 引用类型 | <'a when 'a : not struct> |
| 比较 | <'a when 'a : comparison> |
| 相等 | <'a when 'a : equality> |

## 静态解析的类型参数

如前一节关于 `inline` 关键字所述，F# 还支持一组更丰富的仅限编译时的类型约束。要使用它们，你必须用称为静态解析的类型参数的东西来替换泛型类型参数。以这种方式定义的参数仅可用于标记为 `inline` 的 `F#` 函数。

一个特别有用的示例是成员限制类型约束。此约束允许你在方法、属性甚至运算符上泛型化类型。

```
type PresentFromTheGods (isGood) =
    member x.IsGood : bool = isGood

let inline IsItGood< ^a when ^a : (member IsGood : bool) > (container: ^a) =
    let isgood = (^a : (member IsGood : bool ) container)
    isgood
```

在此示例中，`IsItGood` 函数可以接受任何具有可读取且返回 `bool` 的 `IsGood` 属性的对象。当传递由成员限制静态解析类型参数定义的类型的参数时，必须使用某些特殊语法来提取该成员的值。这里，容器的 `IsGood` 成员的值被提取到 `isgood` 变量中，然后被返回。

```
> IsItGood (new PresentFromTheGods(true));;
val it : bool = true
```

在编译时，内联代码将生成以替代函数调用。这允许共享代码，该代码速度快且约束宽松。

然而，如本示例所示，静态解析的类型参数具有相当晦涩的语法。在大多数情况下，最好坚持使用内联推断和 CLR 支持的类型约束的组合。这样，你可以确保它们在运行时保持有效，并且当从其他语言调用 F# 程序集时，你的函数将可用。

## 部分应用

在此示例中，add 的两个参数中只传递了一个。在应用值 1 后，`x` 参数被固定为 1。其结果是一个新函数，该函数将向传入的任何整数添加 1。

部分应用是指只向函数传递一些参数。这允许参数存储在函数中，并随其隐式传递。剩余参数可以在可用时或当你希望执行函数时稍后应用。

```
> let add x y = x + y
let addOne = add 1;;

val add : int -> int -> int
val addOne : (int -> int)

> addOne 5;;
val it : int = 6
```




部分应用有很多好处。如在第 17 章中所示，它使函数能够更容易地组合。此外，您不再需要随函数一起传递单独的一组参数。您可以将反复使用的参数直接烘焙在内部，然后只需传递部分应用的函数。这减少了代码的大小，因为无需构建仅包含给定函数或类的反复使用输入的容器类。

## 柯里化

在 F# 中，部分应用是通过称为柯里化的过程完成的。柯里化函数是在内部被分解为一系列单参数函数的函数。当传入一个参数时，会返回另一个函数，其参数是下一个参数。此过程会持续到所有参数都填充完毕并执行函数。F# 会自动为您完成此操作，但让我们来看看它在概念上是什么样子。

```
> let explicitCurryAddTwoNumbers x =
    function y -> x + y

val explicitCurryAddTwoNumbers : int -> int -> int
```

这里有一个函数，它接受单个参数 x，并返回另一个带有不同参数 y 的函数。这个返回的函数在内部捕获了 x，以便稍后使用。这种在父级中绑定变量的捕获称为闭包。

```
> let plusOne = explicitCurryAddTwoNumbers 1;
val plusOne : (int -> int)
> plusOne 2;
val it : int = 3
```

将值传递给函数后，会返回绑定了 x 的内部函数。然后可以将另一个参数应用到该函数上。这在功能上等同于 F# 中的隐式柯里化。

```
> let addTwoNumbers x y = x + y
let plusOne = addTwoNumbers 1;;

val addTwoNumbers : int -> int -> int
val plusOne : (int -> int)
> plusOne 2;
val it : int = 3
```

通过比较上面的两个示例可以看出，显式柯里化为每个参数需要一个额外的嵌套函数。例如，三个参数将需要两个嵌套函数。

```
> let explicitCurryAddThreeNumbers x =
    function y -> function z -> (x + y + z);;

val explicitCurryAddThreeNumbers : int -> int -> (int -> int)
```

虽然在不支持柯里化的语言中也可以这样做，但使用闭包模拟它会很快变得乏味。您需要显式地嵌套每个函数，并且每次调用函数时，都只能一次传递一个参数。F# 默认支持柯里化，因此不需要执行其中任何一步。

## 函数和方法的限制

尽管它们很有用，但为了效率和互操作性，F# 对函数和柯里化方法施加了一些限制。如果不事先了解这些限制，可能会造成相当大的困难，因为它们有些不直观。

首先，定义在类作用域之外的函数不能重载。从概念上讲，这是有道理的，因为自由浮动函数绑定到一个不包含其完整类型签名的名称。

```
> let square x: int = x * x
let square x: double = x * x;;
error FS0037: Duplicate definition of value 'square'
```

与数据值一样，您不能在同一作用域内拥有多个同名实例。但是，只要类型签名完全相同，就可以将函数绑定到子作用域中的现有名称。这些限制都不适用于类方法。与其他 .NET 语言一样，类方法可以重载。

```
> type SquareHelper =
    static member square (x: int) = x * x
    static member square (x: double) = x * x;;
type SquareHelper =
    class
        static member square : x:int -> int
        static member square : x:double -> double
    end
```

但是，柯里化的类方法不能重载。并且任何带有多个参数的成员默认都会被柯里化。

```
> type BadMultHelper =
    static member multiply (x: int) (y: int) = x * y
    static member multiply (x: double) (y: double) = x * y;;
```

方法 'multiply' 具有柯里化参数，但与该类型中的另一个方法同名。带有柯里化参数的方法不能重载。请考虑使用接受元组参数的方法。

可以通过为函数参数使用元组语法来防止类方法的柯里化。

```
> type GoodMultHelper =
    static member multiply (x: int, y: int) = x * y
    static member multiply (x: double, y: double) = x * y;;
type GoodMultHelper =
    class
        static member multiply : x:int * y:int -> int
        static member multiply : x:double * y:double -> double
    end
```

不要担心仅为了传递参数而可能创建元组对性能的潜在影响。实际上，F# 的元组参数在底层会转换为带有离散参数的普通 .NET 调用。两种类型的函数从其他 .NET 语言来看都是一样的。唯一的真正区别在于它们在 F# 语言语法中的使用方式。

## 函数作为一等公民

根据 *计算机程序的构造和解释* (http://mitpress.mit.edu/sicp/full-text/book/book.html)，如果一种语言构造没有比该语言中的其他构造更多的限制，则被视为一等公民。特别是，列出了以下属性：

- 它可以作为参数传递。
- 它可以作为结果返回。
- 它可以存储在变量和数据结构中。

如果您考虑函数指针，那么您可能会说即使是卑微的 C 语言也满足大部分这些要求。然而，与大多数从它继承语法的命令式语言一样，C 缺乏在运行时创建新函数的能力。函数不能组合或部分应用。在这方面，它们明显不如甚至一个 `struct` 数据类型。

随着 2.0 版中匿名委托的引入，C# 函数也具有之前列出的所有属性，虽然使用起来有些笨拙，但可以被视为一等语言构造。与 F# 的主要区别在于，将函数视为一等公民很简单，需要很少的语法，并在编写惯用语言风格时几乎无处不在。

## 递归函数

就像数据类型可以引用自身一样，真正的一等函数也应该能够这样做。事实上，它应该能够使用该引用调用自身，就像调用任何其他函数一样。这样做的函数称为递归函数，使用递归函数的过程称为递归。

要在 F# 中编写递归函数，必须使用 `rec` 关键字定义函数。该关键字以一种方式绑定函数，使其对自身可见。

```
let rec pow x n = if n <> 0
                       then x * pow (x) (n - 1)
                       else 1.0
```

这个 `pow` 函数将其参数 x 乘以 n 次方。它通过反复调用自身来实现此目的，每次将其 n 参数的值减一，并将 x 与上次调用 `pow` 的结果相乘。但是，在 F# 中，这是 `pow` 的一个糟糕实现。

要理解原因，您首先需要了解该函数在运行时如何执行。每次 `pow` 调用自身时，都会生成另一个堆栈帧。在理想情况下，n 最终变为零，`pow` 将返回 1 而不是再次调用自身。然后每个分层调用都会返回，结果将乘以 x。最后，所有这些乘法的结果将被返回。但是，每个函数调用都会占用额外的堆栈内存，而堆栈的大小是有限的。如果 n 太大，最终您的程序将耗尽堆栈内存并抛出 StackOverflowException。

```
> pow 2.0 10000;;
Process is terminated due to StackOverflowException.
```

这，加上每个额外函数调用的开销，构成了反对在其他 .NET 语言中使用递归的有力论据。但是，F# 支持两个特性，使其在递归方面非常出色。首先，F# 已经过大量优化，以允许深度递归。

```
> pow 2.0 10000;;
val it : float = 1.071508607e+301
```

其次，它有一个称为尾调用优化的特性，允许编译器在底层将某些递归调用转换为快速循环。其前提是，这仅适用于最终调用不留任何待完成工作的递归函数。如果在调用自身后，函数需要做除返回之外的任何事情，则无法优化。这听起来可能会使尾调用递归几乎无用，但如您将在本节和后续章节中看到，它对速度和安全性都至关重要。

要使上述示例变为尾递归，您需要以一种方式定义相同的问题，即在递归调用后不导致任何工作。这最容易通过引入一个新参数来完成，用于保存您之前依赖堆栈保存的任何内容。在执行递归时仅用于将自身数据传递给自身的函数参数称为累加器。

```
let rec tailpow x n r = if n <> 0 then tailpow (r * x) (n - 1) r else r
```

在这个更好的示例中，r 充当累加器。它保存之前计算的结果。它不是在递归调用返回时惰性执行计算，而是在每个步骤执行计算并将结果传递给 r。最后，当 n 等于零时，返回结果。

拥有额外参数似乎是个大问题。但是，将此函数嵌入另一个函数中以隐藏累加器是一件简单的事。

```
let pow x n =
    let rec tailpow (x:float) n r = if n <> 0 then tailpow x (n - 1) (r * x) else r

tailpow x n 1.0
```

事实上，使用“在运行时创建函数”部分中提到的技术，这会变得更加容易，并为递归打开了更多可能性。

## 高阶函数

高阶函数是利用一等函数的某一特定属性的函数。也就是说，它们接受和/或返回其他函数。作为示例，请看一个接受另一个无参数函数的简单函数。





```
> let square x = x * x
let performAndAddOne func = func() + 1;;

val square : int -> int
val performAndAddOne : (unit -> int) -> int

> performAndAddOne (fun () -> square 2);;
val it : int = 5
```

我们传入的函数不接受任何参数，并返回 2 的平方。当此函数传递给 performAndAddOne 时，它会被执行，返回 4，然后向其加 1。这里有趣的是不是做了什么，而是如何做。传入的函数，以及它被传递进去的函数，同样可以操作复杂的二进制数据。

.NET 框架中另一个稍微高级一点的示例是 List<T> 的泛型 ForEach 函数。ForEach 接受一个函数并将其应用于数据集中的每个成员。常见的函数式示例包括 map、reduce 和 fold，这些将在第 16 章中讨论。

超越高阶函数是什么这一简单概念，更复杂的理念是它们能实现什么。归根结底，它们允许程序员以一系列离散的数据转换来定义程序，而不是一系列状态的变化。的确，这一理念是函数式编程的核心。

在没有高阶函数的语言中，while、do-while、for 和 foreach 必须在编译器中实现。泛型 map、reduce 和 fold 也是如此。即使使用某种命令式风格，高阶函数也能让你自己编写这些结构。

```
> let rec forEach (func: 'a -> unit) (collection: list<'a>) =
    if (Seq.isEmpty collection) then
        ()
    else
        func (List.head collection)
        forEach func (List.tail collection)

let printNum num = printfn "%i" num

let testList = [ 0; 1; 2; 3; 4 ];;

val forEach : ('a -> unit) -> 'a list -> unit
val printNum : int -> unit
val testList : int list = [0; 1; 2; 3; 4]

> forEach printNum testList;;
0
1
2
3
4
val it : unit = ()
```

没有递归等一些更高级的构造，高阶函数除了语法糖之外几乎没有价值。确实，本书这一部分中呈现的所有有用内容，当它们一起使用时，才使函数式编程如此有用。

从中需要记住的一个重要理念是，与许多函数式编程构造一样，高阶函数支持面向语言的编程。通过利用它们，你现在可以完成以前需要新编译器才能做的大部分事情。

## 存储函数

虽然仅凭能够从其他函数传递和返回函数就能做很多事情，但以与其他数据类型相同的方式存储函数则赋予了更大的能力。例如，这种技术通常被用来在同一作用域中反复重用部分应用的函数。

```
> let processEachDataset (data1, data2, data3) =
    let transform = getDataTransform()
    let newData1 = transform data1
    let newData2 = transform data2
    let newData3 = transform data3
    (newData1, newData2, newData3);
```

```
val processEachDataset : 'a -> 'a -> 'a -> 'a -> 'a * 'a * 'a
```

你也可以使用之前积累的一组函数来执行一些工作。

```
> let processDatasetWithCurrentTransforms data =
    let transforms = getDataTransforms()
    let rec applyTransforms data transforms =
        match transforms with
        | [] -> data
        | thisTransform :: otherTransforms ->
            applyTransforms (thisTransform data) otherTransforms
    applyTransforms data transforms;;
```

```
val processDatasetWithCurrentTransforms : 'a -> 'a
```

这的一个特别强有力的示例是 F# 的异步工作流。使用 Async 模块，你可以获取一组函数并将其发送到独立线程中执行，只需少量代码。如果没有将函数放入集合的能力，像这样的强大构造就不可能实现。

## 在运行时创建函数

能够从其他函数传递和返回函数本身就很强大。极大地增强这一点的是能够在运行时创建新函数。

在 F# 中，可以通过多种方式实现这一点，每种方式都适用于广泛的实际应用。闭包提供了绑定函数定义作用域之外变量的能力。一等函数组合用于从其他函数构建新函数。

### 闭包

词法闭包是运行时创建新函数的最简单方式。简单来说，当一个函数在另一个函数内部定义时，它会绑定在父函数作用域中定义在它之前的值。这可以用于任何一等语言构造：值、对象和函数。

回想一下学校里学过的函数近似导数。你可能记得它可以表示为 f(x + dx) - f(x - dx) / (2 * dx)，其中 dx 是一个接近零的数。没有高阶函数，以非特定方式计算这一点相当困难。有了高阶函数，可以按以下方式为单个 x 值计算函数的导数：

```
let approximateDerivative f dx = (f(x + dx) - f(x - dx)) / 2.0 * dx;;
```

然而，没有创建函数的方法，这只能在某些点上找到导数值。使用闭包，你可以创建一个函数，该函数为给定函数创建近似导数函数。

```
let approxDerivative f dx =
    let derivative x = (f(x + dx) - f(x - dx)) / 2.0 * dx in
    derivative
```

在这个示例中，函数和 dx 值被传递到父函数中，并被 derivative 函数捕获。这个新函数现在可以返回，包含这些绑定的值。

这最简单的含义是，在反复调用同一个函数时，你不再需要一遍又一遍地传递相同的参数。相反，你可以简单地创建一个封闭不变参数的嵌入函数并调用它。这非常有益，尤其是在处理可变变量时。你不再需要考虑它们可能会改变绑定函数的行为。一旦绑定，值将不会改变，除非通过引用进行突变。

### Lambda 表达式

Lambda 表达式只是无名函数的特殊语法。它可以完全内联定义。它还可以像任何其他函数一样进行柯里化并封闭变量。它甚至可以赋值给变量。但是，不必如此。

Lambda 表达式语法很简单，只需使用 fun 关键字，后跟参数列表，然后是函数内容。再次回到导数示例，如果使用 Lambda 表达式，闭包版本看起来会更简洁：

```
let lambdaDerivative f dx = fun x -> (f(x + dx) - f(x - dx)) / 2.0 * dx
```

在这个示例中，函数被直接返回，不需要任何中间构造。语法简洁易懂，非常适合传递给其他函数或从其他函数返回。

在调用许多将另一个函数作为参数的 F# 库函数时，此功能特别有用。以这种方式编写的代码比单独的函数定义读起来容易得多。

但是，使用多行 Lambda 表达式时要小心。它们很容易失控，并且难以与周围上下文区分开来。它们也很难编写测试。出于这些原因，如果你的 Lambda 表达式超过一两行，通常最好在单独的函数中定义它。

### 与部分应用的组合

如前所述，柯里化允许你通过仅应用函数所需的一部分参数来部分组合函数。在导数示例中，你可以使用部分应用来构建导数函数，而无需使用闭包。考虑初始示例：

```
let calcApproxDerivative f dx x = (f (x + dx) - f (x - dx)) / 2.0 * dx
```

既然这个函数已经存在，我们可以使用部分应用来相当轻松地构建特定的导数函数：

```
let square (x: float) = x * x
let derivativeOfSquare = calcApproxDerivative square 0.001;;
```

因此，虽然不如闭包灵活，但在许多情况下，可以利用部分应用来做同样的事情。

### 摘要

熟悉 F# 的第一项任务是掌握类型推断系统。这并不困难；你只需学习类型推断系统如何做出决策即可。当出问题时，使用 Visual Studio 将鼠标悬停在值上并查看其推断类型。很快就会明显在哪里需要类型标注。

接下来，尝试使用闭包、部分应用和 Lambda 表达式。虽然在 C# 和 VB.NET 中可以完全避免，但熟悉 F# 的最重要步骤之一是习惯于将函数视为一等语言公民。

这些理念与你在惯用 C# 中习惯的大不相同。熟练利用这些构造主要需要练习。不要害怕在交互窗口中尝试并看看会发生什么。





## 不可变数据

### 本章内容

- 了解不可变性的好处
- 负责任地管理状态和突变
- 传递引用
- 提升性能

"functional" 这个术语与 "object oriented" 类似，因为它代表了一组语言设计选择及相关的设计方法论。在本章中，你将通过语言特性和方法论的结合，探索 F# 中函数式编程的数据方面。当你到达另一端时，你将了解不可变数据结构为什么如此重要，并拥有以安全方式处理突变的方法。

### 状态的问题

多年来，绝大多数程序员都将以可变形式组合的数据以及对该数据的操作封装在称为类的构造中。除了这种方法论带来的诸多优势之外，还伴随着一些不常被讨论的缺点。这些缺点中的大部分源于将这些类用作黑箱，每个类都封装了程序状态的一部分。这种状态被一团未指定的行为所隐藏，这种行为隐含在类的方法定义中。

在使用这些类时，你会发现自己无法直接理解其实现。对类方法的同一次调用可能会产生不同的结果，而且经常如此。这个问题不仅限于单个类，因为许多类会相互突变，或者通过复杂的事件网络相互关联。单个方法调用可能会在整个程序中引起状态变化的连锁反应。

你对这些程序进行推理的基础是站不住脚的。随着每次调用可能的状态变化数量增加，潜在错误的数量也随之增加。对单个类的一次更改可能会导致程序完全不同部分出现错误。这个问题在很大程度上被异步、并行或事件驱动编程所加剧。

如果你曾尝试为大型遗留类构建测试框架，你很可能亲身经历过这一点。当行为由大量有状态的构造定义时，很难精确地确定行为模型。现代测试和设计方法论已被发明出来，以帮助缓解其中一些问题，但很少有工作来对抗根源。

好消息是，通过采用函数式方法，你可以消除绝大多数这些错误。通过将你的思维转变为以不可变数据和对该数据的转换为中心，大多数这些问题都会烟消云散。由于所有输入和输出都暴露出来，你可以确保调用只做你期望的事情。中间程序状态不会暴露，因为数据是不可变的，并且更改主要通过原子引用交换来完成。

### 状态安全

毫无疑问，现代面向对象语言最大的问题是，它们使得几乎不可能保证任何类型的状态安全。这一单一问题导致了从现代并发噩梦到难以测试的代码泛滥的一切。许多最佳实践集合已经出现以提供帮助。然而，它们在性能和代码大小方面都付出了高昂的代价，因为它们缺乏语言支持。

### 程序范围的状态安全

当数据和对该数据的操作密不可分地交织在一起时，会出现几个问题。首先，对象图会受到同时且冲突的状态变化的影响。其次，无法确保数据处于正确状态以使调用成功完成。第三，看似无关对象的更改可能会影响调用的输出。为了更好地理解这些问题，有必要更详细地检查它们，并查看拥有不可变数据如何防止这类错误的发生。

源于对有状态对象图的同时操作的错误是函数式编程备受关注的主要原因之一。类被视为黑箱的一个不幸副作用是，在不检查你正在使用的类的内容的情况下，你永远无法确定它是以线程安全的方式编写的。

```fsharp
type UnsafeAccessClass() =
    let mutable i = 0
    member this.IncrementTenAndGetResult() =
        i <- i + 10
        i
```

正如你所看到的，当对 UnsafeAccessClass.IncrementTen() 的多次调用在不同线程中发生时，输出将取决于线程执行的顺序。为了探索可能发生的情况，请看这个小框架，它通过将此类拆分为每行的调用来查看基于离散时序的可能输出。

```fsharp
open System
open System.Threading

type UnsafeAccessClass() =
    let mutable i = 0
    member this.IncrementTen() =
        i <- i + 10
        this

    member this.GetResult() = i
```

```fsharp
let asyncExecuteClass (ac: UnsafeAccessClass) (firstSleep: int, secondSleep: int) =
    async {
        Thread.Sleep(firstSleep * firstSleep * 20)
        let incremented = ac.IncrementTen()
        Thread.Sleep(secondSleep * secondSleep * 20)
        let result = incremented.GetResult()
        return result, DateTime.Now.Ticks
    }
```

```fsharp
let compareUnsafeExecution firstThreadSleeps secondThreadSleeps =
    let ac = new UnsafeAccessClass()
    let thread1 = [ asyncExecuteClass ac firstThreadSleeps;
                    asyncExecuteClass ac secondThreadSleeps ]
    let results = Async.RunSynchronously (Async.Parallel thread1)
    if snd results.[0] <= snd results.[1] then
        [ "1st", (fst results.[0]); "2nd", (fst results.[1]) ]
    else
        [ "2nd", (fst results.[1]); "1st", (fst results.[0]) ]
```

### 让我们检查每种可能的输出情况。

![](img/1a8325e3442402ea66a50047eacf6e46_225_0.png)

```fsharp
// Execution Order: 1,1,2,2
let case1 = compareUnsafeExecution (1, 2) (3, 4)
// Execution Order: 2,2,1,1
let case2 = compareUnsafeExecution (3, 4) (1, 2)
// Execution Order: 1,2,1,2
let case3 = compareUnsafeExecution (1, 3) (2, 4)
// Execution Order: 2,1,2,1
let case4 = compareUnsafeExecution (2, 4) (1, 3)
// Execution Order: 1,2,2,1
let case5 = compareUnsafeExecution (1, 4) (2, 3)
// Execution Order: 2,1,1,2
let case6 = compareUnsafeExecution (2, 3) (1, 4)
```

```fsharp
val case1 : (string * int) list = [("1st", 10); ("2nd", 20)]
val case2 : (string * int) list = [("2nd", 20); ("1st", 20)]
val case3 : (string * int) list = [("1st", 20); ("2nd", 20)]
val case4 : (string * int) list = [("1st", 20); ("1st", 20)]
val case5 : (string * int) list = [("2nd", 20); ("1st", 20)]
val case6 : (string * int) list = [("1st", 20); ("2nd", 20)]
```

请注意，即使只是这个只有一个突变变量和两个线程的简单示例，也有六种可能的执行顺序。其结果是两种可能的返回值和两种可能的返回顺序。顺序的数量将随线程数量呈指数级增长。更糟糕的是，不同可能结果的数量与突变数量和线程数量都呈指数关系。

现在，让我们检查给定不可变类时的可能输出。

```fsharp
type SafeAccessClass(i) =
    new() = SafeAccessClass(0)
    member this.IncrementTen() = new SafeAccessClass(i + 10)
    member this.GetResult() = i
```

```fsharp
val case1 : (string * int) list = [("1st", 10); ("2nd", 10)]
val case2 : (string * int) list = [("2nd", 10); ("1st", 10)]
val case3 : (string * int) list = [("1st", 10); ("2nd", 10)]
val case4 : (string * int) list = [("2nd", 10); ("1st", 10)]
val case5 : (string * int) list = [("2nd", 10); ("1st", 10)]
val case6 : (string * int) list = [("1st", 10); ("2nd", 10)]
```

代码片段 ThreadTestImmutable.fs

请注意，无法保证返回顺序。然而，不可变性与 F# 异步工作流的结合使这成为一个非问题。

System.Drawing 命名空间的几乎所有部分都以类似的方式工作，并且必须采取广泛的步骤来确保 Clone() 调用在正确的位置执行。这些类的使用者通常会对内部类数据的状态做出底层假设，结果往往灾难性。使用不可变数据时，这类考虑完全变得不必要。

这导致了在调用之前确保数据处于正确状态的问题。方法调用可能要求特定的顺序才能正确初始化内部数据结构，或者可能会对方法输入的状态做出假设。这导致需要显式的前置条件来验证这些假设是否为真。当这些前置条件被违反时，可能会导致运行时失败。

让我们快速看一下 C# 中常用的一种模式中隐式要求的方法调用顺序示例：

```fsharp
exception NotInitialized

type InitializeClass() =
    let mutable initialized = false
    member this.Initialize() =
        initialized <- true
    member this.Perform() =
        if not initialized then raise NotInitialized
```

由前置条件需求产生的问题有两个方面。首先，如果程序员忘记了哪怕一个前置条件，数据可能处于错误状态并导致抛出未处理类型的异常。其次，纠正此类程序流问题要好得多



在编译时。如前一章所讨论，可以通过利用 F# 类型系统来防止大部分前置条件的需求。不可变性也大有帮助，因为它确保类字段的内容在构建后不会改变。仅这两个特性就消除了对大部分前置条件检查的需求。

最后，还有一个问题：看似无关的对象可能以意想不到的方式相互影响。由于类通常持有共享或双向引用，一个类中的更改可能导致另一个类出现意外行为。为此，请看一个简单的设置类及其引用类。

![](img/1a8325e3442402ea66a50047eacf6e46_227_0.png)

```
type ListGenerationManager() =
    let mutable GenerateInstances = 0
    member this.InstancesToGenerate
        with get () = GenerateInstances
        and set value = GenerateInstances <- value
    member this.GetIntegerGenerator() = new IntegerListGenerator(this)
    member this.GetFloatGenerator() = new FloatListGenerator(this)

and IntegerListGenerator(manager: ListGenerationManager) =
    member this.GenerateInstances() =
        List.init manager.InstancesToGenerate (fun i -> int i)

and FloatListGenerator(manager: ListGenerationManager) =
    member this.GenerateInstances() =
        List.init manager.InstancesToGenerate (fun i -> float i)
```

代码片段 ListGenerationManager.fs

在存在不可见共享状态的情况下，如果不梳理所有共享该状态的类的构建或使用位置就试图修复 bug，这极其困难。如果不完全了解其上下文，就无法正确推断其行为。此外，尝试更改被引用的类可能会导致其消费者中出现意外的行为变化。正如运行时状态变化会在这些对象之间涟漪般传播一样，行为变化的影响也是如此。

使用不可变数据时，您可以确信这类情况不会发生，因为对象内部状态的更改总是伴随着新对象的构建。这从根本上防止了对象间行为依赖的产生。

使用不可变数据进行编程时，这些常见问题都很容易避免。给定相同的输入集，您的函数将可靠地产生相同的输出。数据被转换和传递，而不是被封装并保留。正如您所料，这大大减少了给定程序中与状态相关的 bug 数量。由于您的数据无法更改，您可以放心，这类意外情况不会发生。

## 本地数据状态安全

可变数据的一个大问题是，在调用后很难或不可能推断变量的内容会是什么。这是在大多数现代面向对象语言中编程时需要大量调试工具的部分原因。传入的列表会保持相同的顺序吗？您作为输入提供的数据转换结果是否仍然包含相同的值？更糟的是，即使发现了由数据意外突变引起的 bug，找出突变发生的确切位置也可能很耗时。更改可能发生在对象被传递或持有的任何地方。

当类以这种方式设计时，会创建一种情况，即调用顺序和数据处理变得非常重要。如果不极其小心，结果就是脆弱的代码。一个很好的例子是 .NET List 类。任何使用此类的调用都可能导致其内容发生变化。

```
type ListData =
    struct
        val mutable Number: int
        val mutable Name: string
        new (number, name) = ( Number = number; Name = name )
        override this.ToString() =
            String.Format( "Number: {0}, Name: {1}", this.Number, this.Name )
    end
```

```
let clrList = new List<ListData>( [| new ListData(1, "Johnny");
                                         new ListData(5, "Lisa");
                                         new ListData(3, "Mark") |]);
```

```
> clrList.ToArray();;
val it : ListData [] =
    [|Number: 1, Name: Johnny; Number: 5, Name: Lisa; Number: 3, Name: Mark|]
```

```
let sortedClrList =
    let ListDataComparison (d1:ListData) (d2:ListData) =
        d1.Number - d2.Number in
    clrList.Sort( ListDataComparison )
clrList
```

```
> sortedClrList.ToArray();;
val it : ListData [] =
    [|Number: 1, Name: Johnny; Number: 3, Name: Mark; Number: 5, Name: Lisa|]
```

```
> clrList.ToArray();;
val it : ListData [] =
    [|Number: 1, Name: Johnny; Number: 3, Name: Mark; Number: 5, Name: Lisa|]
```

```
let reversedClrList =
    clrList.Reverse()
    clrList
```

```
> reversedClrList.ToArray();;
val it : ListData [] =
    [|Number: 5, Name: Lisa; Number: 3, Name: Mark; Number: 1, Name: Johnny|]
```

```
> sortedClrList.ToArray();;
val it : ListData [] =
    [|Number: 5, Name: Lisa; Number: 3, Name: Mark; Number: 1, Name: Johnny|]
```

```
> clrList.ToArray();;
val it : ListData [] =
    [|Number: 5, Name: Lisa; Number: 3, Name: Mark; Number: 1, Name: Johnny|]
```

避免数据突变的一种常用方法是每次传递类时都显式克隆它。这会给您的程序增加额外代码并使其变慢，但至少能提供某种安全感。

```
let clrList = new List<ListData>( [ new ListData(1, "Johnny");
new ListData(5, "Lisa");
new ListData(3, "Mark") ]);

let sortedClrList =
    let newList = new List<ListData>(clrList)
    let ListDataComparison (d1:ListData) (d2:ListData) =
        d1.Number - d2.Number in
    newList.Sort( ListDataComparison )
    newList

> sortedClrList.ToArray();;
val it : ListData [] =
[|Number: 1, Name: Johnny; Number: 3, Name: Mark; Number: 5, Name: Lisa|]

> clrList.ToArray();;
val it : ListData [] =
[|Number: 5, Name: Lisa; Number: 3, Name: Mark; Number: 1, Name: Johnny|]
```

F# 竭尽全力防止您意外突变列表的内容，并且它在编译时这样做。事实上，即使 ListData 的成员被标记为 mutable，以下示例也无法编译。数据结构及其内容的不可变属性得以保持。

```
> let incrementedClrList =
clrList.ForEach( fun data -> data.Number <- data.Number + 1 )
clrList
```

```
error FS0256: A value must be mutable in order to mutate the contents or take the address of a value type, e.g. 'let mutable x = ...'.
```

不幸的是，其他 .NET 语言不提供此类保证。在这些语言中，必须付出巨大努力并承担巨大低效来避免突变。以下 C# 示例可以编译，并且在不引发任何错误的情况下使用。

```
public static List<ListData> IncrementAllInList(List<ListData> list)
{
list.ForEach((data => data.Number += 1));
return list;
}
```

因此，在使用这些语言时，在将列表传递到程序的其他部分之前进行深度克隆通常是明智的。这是您可以确信元素的顺序或内容都不会改变的唯一方法。此过程通常非常耗费资源，并且实现起来可能很痛苦。

另一种方法是使用 List.AsReadOnly 构建 .NET 列表的只读版本。但是，这返回一个 IList，因此无法在需要标准列表的地方使用。此外，使用只读列表可能防止重新排序、元素添加和元素删除，但它无法阻止消费者直接修改元素本身。除非您控制整个 API，否则 AsReadOnly 及其返回的 IList 只不过是对大伤口的创可贴。

现在，在 C# 中，您明智地实现 `ICloneable` 和泛型 `List<T>` 的 `DeepClone()` 扩展方法，以便让自己更轻松。然而，.NET 框架的绝大部分由不实现 `ICloneable` 的 `structs` 和 sealed 类组成。因此，必须为每个 `List-DataType` 组合创建单独的深度克隆扩展方法。

```
let deepClone (list : List<ListData>) =
    let newList = new List<ListData>()
    list.ForEach ( fun data ->
        newList.Add( new ListData( data.Number, data.Name ) ) )
    newList
```

幸运的是，F# 自带许多不可变数据结构，使用它们可以消除这些问题。现在，请看使用 `F#` 列表的类似代码（有关 `F#` 列表的更多信息，请参见第 5 章）。

```
> let initialList = [ new ListData(1, "Johnny");
    new ListData(5, "Lisa");
    new ListData(3, "Mark") ];
val initialList : ListData list =
  [Number: 1, Name: Johnny; Number: 5, Name: Lisa; Number: 3, Name: Mark]
> let sortedList =
    let numberSelector (d: ListData) = d.Number in
    List.sortBy numberSelector initialList
val sortedList : ListData list =
  [Number: 1, Name: Johnny; Number: 3, Name: Mark; Number: 5, Name: Lisa]
> let reversedList = List.rev initialList
val reversedList : ListData list =
  [Number: 3, Name: Mark; Number: 5, Name: Lisa; Number: 1, Name: Johnny]
```

请注意，构建后，您始终可以对 `F#` 列表实例的内容充满信心。它永远不会被调用意外更改。结合不可变列表成员，这使得在编写测试或在调试器中逐步执行之前，就能轻松推断代码将做什么。

为了进一步增强推断代码的能力，函数式程序的构建方法与面向对象程序不同。如您所注意到的，您不是使用类来创建黑盒，而是使用不可变数据结构和返回新数据的函数。这种做法确保在查看代码时，可以轻松了解正在做什么以及这些效果应用在哪里，即使面对超出范围的代码更改也是如此。

## 数据突变

`F#` 的一个优势是，尽管它鼓励不可变性，但它不是纯函数式编程语言。也就是说，`F#` 允许数据突变。这一区别使程序员能够为其实现的算法使用最具表现力的范式，而不是被迫使用晦涩或低效的代码。





然而，这将状态安全的全部责任都压在了你身上。虽然纯函数式语言会强迫程序员规范行为，但构建出包含前两节讨论过的所有问题的 F# 程序也是完全可能的。因此，仔细考虑你在程序中用于进行状态更改的模式非常重要。

## 避免突变

成为一名高效的 F# 程序员的重要部分，就是学习在可能的情况下尽量避免使用 mutable 关键字。一旦你掌握了语言结构，就会发现绝大多数情况下数据突变完全没有必要。通常只有在开始使用命令式 .NET 框架类（例如 WinForms）时，才需要大量使用可变数据。

举例来说，假设要根据数字的最小因子将数字放入桶中。使用可变数据，这项任务可以按如下方式完成：

![](img/1a8325e3442402ea66a50047eacf6e46_231_0.png)

```
let leastFactor n =
    let max = int (sqrt (float n))
    let mutable lastTried = 1
    let mutable keepLooping = true
    while keepLooping &&
        lastTried <= max
        if n % lastTried = 0 || lastTried > max
            then keepLooping <- false
        if lastTried > max then n else lastTried

let bucketByLeastFactors numbers =
    let mutable buckets = Array.create (1 + List.max numbers) []
    for number in numbers do
        let lf = leastFactor number
        buckets.[lf] <- [number] @ buckets.[lf]
    buckets

let printFactorBuckets factorBuckets =
    for i in 0 .. (Array.length factorBuckets) - 1 do
        let factoredList = factorBuckets.[i]
        if not (List.isEmpty factoredList) then
            printfn "%d -> %A" i factoredList

let factorBuckets = bucketByLeastFactors [ 0 .. 25 ]
```

```
> printFactorBuckets factorBuckets;
0 -> [0]
1 -> [1]
2 -> [24; 22; 20; 18; 16; 14; 12; 10; 8; 6; 4; 2]
3 -> [21; 15; 9; 3]
5 -> [25; 5]
7 -> [7]
11 -> [11]
13 -> [13]
17 -> [17]
19 -> [19]
23 -> [23]
```

乍一看，这里似乎只能使用可变数据，因为至少你需要一个地方来将因数累积到桶中。但是，如果你重新组织数据流，就会发现在所有情况下它都是不必要的。

```
let leastFactor n =
    let maxFactor = int (sqrt (float n))
    let rec factorTest = function
        | i when i > maxFactor -> n
        | i when n % i = 0 -> i
        | i -> factorTest (i + 1)
    factorTest 2

let bucketByLeastFactors (numbers: int list) =
    let rec addToBucket bucketIndex n bucketsList =
        let neededBuckets = bucketIndex - List.length bucketsList
        if neededBuckets > 0 then
            addToBucket bucketsList @
                (bucketsList @ [ for i in 0 .. neededBuckets -> [] ])
        else
            List.mapi
                (fun i bucket ->
                    if bucket |> List.exists ((=) i) then (n @ bucket)
                    else bucket)
                bucketsList
            List.fold
                (fun bucketsList n -> addToBucket (leastFactor n) n bucketsList)
                List.empty
                numbers

let printFactorBuckets factorBuckets =
    List.iteri
        (fun i factored ->
            if List.length factored > 0
            then printfn "%d -> %A" i factored)
        factorBuckets

let factorBuckets = bucketByLeastFactors [ 0 .. 25 ]
```

FactorBucketsImmutable.fs

```
> printFactorBuckets factorBuckets

0 -> [0]
1 -> [1]
2 -> [2; 22; 20; 18; 16; 14; 12; 10; 8; 6; 4; 2]
3 -> [21; 15; 9; 3]
5 -> [25; 5]
7 -> [7]
11 -> [11]
13 -> [13]
17 -> [17]
19 -> [19]
23 -> [23]
```

首先，比较 leastFactor 函数。可变迭代示例已通过拆分为子情况，改为尾递归迭代函数。它仍然有效地从 2 迭代到 maxFactor，但不是直接循环并突变变量，而是在每次迭代中以递增一的可能因子调用 factorTest 函数。

对 bucketByLeastFactors 的修改要广泛得多。因为目标是构建一个列表的列表，你必须将此数据结构穿过每个待分解的数字。访问每个数字后，都会返回一个新的 bucketsList。实际上，这就是 List.fold 所做的事情。

通过 (leastFactor n) 调用生成最小因子后，结果连同当前数字和当前 bucketsList 一起传递给 addToBucket 函数。该函数接受一个 bucketList，并返回一个新的 bucketList，其中传入的数字被追加到最小因子索引处的桶中。

具体做法是先检查相应的桶是否存在；如果不存在，则追加足够数量的桶以确保其存在，并使用新扩展的 bucketList 递归调用自身。如果存在，则通过 List.map 函数创建一个新的列表列表。列表之间的唯一区别是，最小因子索引处的桶在前面追加了新分解的数字。然后返回此 bucketList，并在 List.fold 的下一次迭代中使用。

起初，掌握这一点可能有点困难。此示例包含两种递归模式和两个 List 模块函数。F# 提供了相当多的构造，有助于减轻不可变性的负担。熟练掌握 F# 的第一步是学习这些模式和构造，以便你能有效地使用不可变数据进行编程。经过少量练习，它们会变得和你在面向对象编程中多年使用的设计模式和循环一样熟悉。

刚开始使用 F# 时，学习所有这些内容的前景可能相当令人生畏。最重要的是要记住，将可变数据隔离在单个函数的范围内。这种做法提供了不可变性的大部分安全性，但无需深入了解函数式模式和不可变数据结构。

## 气泡与赋值

一种相对安全的状态突变技术，且易于上手，就是气泡与赋值。只要可能，你应始终将更改气泡式地向上传递到调用栈，并在同一作用域内进行变量赋值。

```
let simulationLoop () =
    let worldState = getInitialWorldStateArray()
    while simulationIsRunning() do
        let changes = getWorldStateChanges(worldState)
        for change in changes do
            let i, j, newValue = change
            worldState[i, j] <- newValue
    updateUI(worldState)
```

这是一个结构示例，无法编译。

只需将更改返回到当前作用域，然后再应用它们，就可以将状态更改隔离到这个单一函数中。getWorldStateChanges 函数的每次迭代都会返回一组未应用的更改到 worldState 数组。这些更改随后以非常受控的方式逐一应用到数组中。

这种简单技术易于理解，在许多情况下都很有效。它将状态更改限制在定义可变数据的作用域内，并且通常开销较低。权衡之处在于，你在数据可从何处访问以及可以轻松使用的数据类型方面受到限制。

## 引用单元

你常常会发现气泡与赋值技术过于限制。在这些情况下，引用单元通常是最简单的解决方案。使用引用单元时，状态突变是通过原子引用赋值操作完成的。这会用一个新实例替换整个数据实例。由于你的状态被封装在堆分配的引用中，你现在可以从闭包或其他函数内部对其进行突变。

进行引用交换最常见的方式是通过引用单元。为此，使用 ref 关键字定义引用单元，使用引用赋值运算符对其赋值，并使用解引用运算符检索其底层值。

```
> let refint = ref 10;;
val refint : int ref = {contents = 10;}
> refint := 20;;
> refint;;
val it : int ref = {contents = 20;}
> let normalInt = ! refint;;
val normalInt : int = 20
```

因为使用引用单元实际上将你的类型装箱在引用类型中，所以现在可以从引用单元或任何包含它的闭包可访问的任何位置对其进行突变。因此，仔细考虑引用单元的位置及其访问位置的影响非常重要。众所周知，即使是审慎地使用全局变量，也可能导致并行化、代码复用以及对正在发生的事情进行推理方面出现重大问题。然而，全局变量只是更大范围的反模式中的最坏情况。任何广泛可访问的可变数据都将具有这些相同的特征，尽管程度较轻。

```
let gameLoop actors display input =
    let mutable isRunning = true
    let worldState = ref (getInitialWorldStateArray())
    let applyChanges changes =
        for (i,j,value) in changes do
```



(!worldState).[i].[j] <- value
while gameIsRunning do
  for actor in actors do
    applyChanges (actor.getChanges !worldState)
    applyChanges (input.getChanges !worldState)
    display.update worldState
  gameIsRunning <- not input.quit

> 这是一个结构示例，无法编译。

请注意，在前面的示例中，所有状态更改都局限于这一个函数。作为一般经验法则，最好将可变数据的赋值和传递限制在尽可能小的范围内。

现在，考虑以下最坏情况示例：

```
let gameIsRunning = ref true
let worldState: option<option<int> array array> ref = ref None

let initializeWorldStateArray () =
  worldState := Some(getInitialWorldStateArray())

let updateGameStateFromActors () =
  for actor in !actors do
    actor.updateWorldState worldState

let updateGameStateFromUserInput () =
  userInput.updateWorldState worldState
  gameIsRunning := not userInput.quit

let updateUI () = ui.update worldState

let gameLoop () =
  initializeWorldStateArray()
  while !gameIsRunning do
    updateGameStateFromActors()
    updateUI()
    updateGameStateFromUserInput()
```

> 这是一个结构示例，无法编译。

这实际上是一堆可变变量和函数，它们透明地操作这些变量。由于你甚至不需要函数包装器来访问或更改数据，因此该程序的状态可以在任何地方静默更改，几乎无法调试。以这种方式构建的代码也臭名昭著地难以重用或并行化。如果你改为通过将可变引用声明移到堆栈下方并将所需更改推送到堆栈上方来靠近你的引用，可变性的负面影响将被隔离到整体代码的一小部分中。始终最好将可变数据的访问和赋值限制在尽可能小的范围内。

## 按引用传递

尽管常被忽略，但按引用传递是执行变更的一种非常有效的方式。由于只有获得特殊访问权限的函数才能操作引用，你可以放心，隐藏的变更不会在其他地方发生。按引用传递需要执行三个步骤。首先，变量必须标记为可变。其次，你必须使用装箱运算符将值包装在引用单元中。第三，函数必须使用 byref 关键字标注，以将其参数作为引用。

```
> let mutable number = 10
let doubleNumber (number: int byref) = number <- 2 * number
doubleNumber (&number);;
> number;;
val it : int = 20
```

通过使用 byref 关键字，执行变更的调用会变得显眼，因为它们现在需要应用装箱运算符。

```
let gameLoop actors display input =
    let mutable gameIsRunning = true
    let mutable worldState = getInitialWorldStateArray()
    let applyChanges changes (worldState: 'a option [] [] byref) =
        List.iter
            (fun (i,j,value) -> (worldState).[i].[j] <- value)
            changes
    while gameIsRunning do
        for actor in actors do
            applyChanges (actor.getChanges worldState) (&worldState)
            applyChanges (input.getChanges worldState) (&worldState)
            display.updateWorld worldState
        gameIsRunning <- not input.quit
```

> 这是一个结构示例，无法编译。

实际上，byref 关键字在调用者和被调用者之间建立了一个契约，表明其有权变更引用。因此，这是执行直接变更的最安全方式。

## 消息传递

增强状态变更安全性的一种非常有效的方式是通过消息传递。这涉及使用判别联合子类型（参见第 7 章，“复杂组合类型”）作为可能消息的枚举，以及与该消息对应的数据。简单来说，类型名称（即消息）描述要进行的更改，而类型本身包含完成该更改所需的数据。消息传递最常用于描述使用邮箱的编程。然而，如你将在第 15 章“数据类型”的“数据和状态流”小节中看到，邮箱并不是获得消息传递安全性优势所必需的。

## 性能注意事项

正如你在“数据安全”一节中所见，.NET 构造的可变性会使代码难以推理。通过谨慎复制可以在一定程度上缓解这一问题，但这种做法有显著的性能影响。这就是为什么 F# 的不可变数据结构的设计旨在尽量减少必须被回收的对象数量。

例如，对列表进行更改时，新实例中仅替换受更改影响的部分。在实践中，这种底层智能实现的使用在很大程度上减轻了不可变性的性能开销。这些以及其他优化，就是为什么在使用 F# 时始终避免对性能做出假设非常重要。

一个重要的技巧是，你可以在 F# 交互窗口中启用计时。这是一种快速检查新代码性能的方法，无需使用分析器或计时工具。

```
> #time;;
--> Timing now on
> let l = [0 .. 1000000];;
Real: 00:00:00.390, CPU: 00:00:00.390, GC gen0: 5, gen1: 2, gen2: 0
```

要关闭它，只需再次输入该命令。

```
> #time;;
--> Timing now off
```

然而，由于并非所有优化都可用于 F# 交互，因此最终最好在 Release 模式下使用分析器分析生成的程序集，以查找性能缓慢的区域。最多，#time 功能只能让你大致了解情况。

以这种方式测试编写的每一行代码都会很乏味且耗时，因此了解每个基本 F# 数据结构的底层实现和性能特征非常重要。为方便起见，我将扩展第 7 章中之前所述的内容。

## 列表

F# 列表是不可变的单向链表，因此设计用于从左到右的访问。头部访问和迭代访问始终是 O(1)。然而，索引到特定元素是 O(n)，其中 n 是列表中节点的索引。出于此原因，大型 F# 列表最好仅用于前向迭代操作。幸运的是，函数式编程在很大程度上面向数据的迭代处理，并且由于其不可变性和数据共享，列表通常是你的最佳选择。

由于链表的元素访问是 O(n)，使用它们时仔细考虑实现的性能特征非常重要。在追加两个列表时，最好尽可能将较长的列表放在右侧。这样可以将右侧列表的整个结构与新创建的列表共享。

```
> let smallList = [ 0 .. 100]
let bigList = [ 0 .. 10000000];;
> smallList @ bigList;;
Real: 00:00:00.000, CPU: 00:00:00.000, GC gen0: 0, gen1: 0, gen2: 0
> bigList @ smallList;;
Real: 00:00:02.214, CPU: 00:00:02.215, GC gen0: 29, gen1: 17, gen2: 0
```

使用递归函数生成列表时，顺序和运算符使用都是重要的考虑因素。如果你的递归函数将元素追加到列表的右侧，则每次递归调用时追加操作都会变慢。然而，还要记住，如果在列表操作的左侧有递归调用，则你的函数无法利用尾递归优化，执行速度会更慢，并且存在栈溢出的风险。出于这些原因，在大多数情况下，最好使用累加器、列表推导式或 List.init 迭代生成列表。

一个简单的例子是列表反转。以下天真的实现将产生 O(n^2) 性能。

```
let rec badReverse list =
    if list.IsEmpty then []
    else badReverse list.Tail @ [list.Head]
```

查看此示例时，你的脑海中应立即出现两个警示。首先，list.Head（单个元素）出现在追加运算符的右侧，这意味着它会非常慢。

```
> badReverse [ 0 .. 10000];;
Real: 00:00:05.105, CPU: 00:00:05.101, GC gen0: 396, gen1: 90, gen2: 1
val it : int list =
[10000; 9999; 9998; 9997; 9996; 9995; 9994; 9993; 9992; 9991; 9990;
9988; 9987; 9986; 9985; 9984; 9983; 9982; 9981; 9980; 9979; ...]
```

其次，递归调用在左侧，因此不会使用尾递归优化。这意味着你面临栈溢出的风险。

```
> badReverse [ 0 .. 100000];;
```

进程因 StackOverflowException 而终止。

如果你改为在列表反转中传递一个累加器，则可以在 O(n) 时间内完成该操作，且没有栈溢出的风险。通常，“传递累加器”这句话的意思仅仅是每次递归时将中间值传递给自己。此主题在第 16 章中有更深入的讨论。

```
let appendReverse list =
    let rec recReverse rest reversed =
        if rest.IsEmpty then reversed
        else recReverse rest.Tail ([rest.Head] @ reversed)
```





recReverse list []

> appendReverse [0 .. 100000];;
Real: 00:00:00.033, CPU: 00:00:00.031, GC gen0: 1, gen1: 0, gen2: 0
val it : int list =
[100000; 99999; 99998; 99997; 99996; 99995; 99994; 99993; 99992; 99991;
 99990; 99989; 99988; 99987; 99986; 99985; 99984; 99983; 99982; 99981; ...]

这里还存在第三个问题。单个元素被反复添加，但使用的是 append 而不是 cons。每当向列表中反复添加单个元素时，最好使用 `cons` 运算符，而不是创建一个新列表并将其追加到其中；`cons` 只是创建一个新的列表节点，而 append 包含大量逻辑以确保覆盖两个列表的所有可能状态。对于多达 100,000 个元素的列表，影响可以忽略不计。但是，当你有数百万个元素时，影响就会变得非常显著。

```
let consReverse list =
    let rec recReverse rest reversed =
        if list.IsEmpty rest then reversed
        else recReverse list.Tail (rest.Head :: reversed)
    recReverse list []

> let list = [0 .. 100000];;
Real: 00:00:00.291, CPU: 00:00:00.296, GC gen0: 7, gen1: 7, gen2: 2

> appendReverse list;;
Real: 00:00:00.345, CPU: 00:00:00.343, GC gen0: 6, gen1: 4, gen2: 1

> consReverse list;;
Real: 00:00:00.064, CPU: 00:00:00.062, GC gen0: 2, gen1: 2, gen2: 0
```

为了进一步简化，你可以使用模式匹配语法。这使得两个递归情况彼此更加突出。

```
let patternMatchingReverse list =
    let rec recReverse rest reversed =
        match rest with
        | [] -> reversed
        | head::tail -> recReverse tail (head::reversed)
    recReverse list []
```

但是，与大多数情况一样，最佳解决方案是使用内置列表模块运算符，因为它们简洁、安全，并且在设计时考虑了性能。

```
> List.rev [0 .. 100000];;
Real: 00:00:00.015, CPU: 00:00:00.015, GC gen0: 0, gen1: 0, gen2: 0
```

使用这些运算符时，你可以确信底层实现已经以智能的方式完成，并且你的代码会让其他人容易理解。另外，如果你一睹 F# 源代码的芳容，你会发现库列表操作几乎全部是通过模式匹配实现的。当没有现有的列表操作符合你的需求时，模式匹配通常是最佳选择。

## 数组

F# 数组在各方面都是传统的 .NET 数组。它们在内存中是连续的，与其他 .NET 语言一样，索引始终是 O(1)。此外，由于数组本身是 CLR 引用类型的一种特殊类，它们是存储和操作内存中其他值类型集合的最有效方式。但是，向数组追加元素或以其他方式更改其结构通常需要完全重新分配。因此，在管理不需要随机访问的大型数据集时，列表是更好的选择。

还需要注意的是，F# 不强制执行数组的不可变性。

```
> let a = [| 0 .. 5|];
val a : int [] = [|0; 1; 2; 3; 4; 5|]

> a.[0] <- 1;;
val it : unit = ()

> a;;
val it : int [] = [|1; 2; 3; 4; 5|]
```

在 F# 中使用数组时，你必须始终牢记其内容可能会更改，尤其是在将其传递给标准 .NET 库的情况下。当然，当你完全控制对数组的访问时，这并不那么成问题。F# 赋值需要一个容易识别的特殊运算符。另外，在为共享可变数据集设计快速并发时，数组通常是理想的选择。

但是，如数据变异部分所讨论的，最好仔细选择可变数据的作用域。在使用全局共享可变数组之前，请务必仔细考虑。

## 序列

F# seq 只是 IEnumerable 接口的实例。与列表类似，序列索引是 O(n)，其中 n 是评估每个前序元素内容的代价。使用序列的好处是它们在调用时求值，并且易于管理。但是，如果不小心，这种延迟求值可能会带来高昂的性能代价。例如，虽然 seq 分配成本很低，但如果反复迭代，性能可能会非常慢。

```
> let simpleSeq = seq { for i in 0 .. 1000000 do yield i }
Real: 00:00:00.000, CPU: 00:00:00.000, GC gen0: 0, gen1: 0, gen2: 0
> for i in 0 .. 10 do Seq.iter (fun i -> ()) simpleSeq
Real: 00:00:01.241, CPU: 00:00:01.232, GC gen0: 0, gen1: 0, gen2: 0
```

缓解这种情况的一种方法是使用 Seq.cache。此函数将生成一个序列，在生成时缓存其输出的每个值。下次使用该序列时，已访问的元素不需要再次求值。但是，Seq.cache 仅对昂贵的元素计算速度快。它不会消除 IEnumerable 本身的开销。

```
> let cachedSeq = Seq.cache simpleSeq;;

Real: 00:00:00.000, CPU: 00:00:00.000, GC gen0: 0, gen1: 0, gen2: 0
```

```
> for i in 0 .. 10 do Seq.iter (fun i -> ()) cachedSeq;;

Real: 00:00:00.688, CPU: 00:00:00.686, GC gen0: 73, gen1: 0, gen2: 0
```

对于反复迭代的序列，通常更好的方法是在第一个可用机会将其转换为列表。虽然转换会带来与初始序列遍历相同的代价，但额外的迭代将便宜得多。

```
> let listFromSeq = Seq.toList simpleSeq

Real: 00:00:00.313, CPU: 00:00:00.312, GC gen0: 7, gen1: 2, gen2: 1
```

```
> for i in 0 .. 10 do List.iter (fun i -> ()) listFromSeq

Real: 00:00:00.031, CPU: 00:00:00.031, GC gen0: 0, gen1: 0, gen2: 0
```

在这种情况下，由于元素数量庞大，创建列表的代价相当高昂。但是，仅进行十次迭代，转换为列表也是值得的，因为它几乎快了一倍。

当然，当使用基于引用可变数据的函数求值的序列时，此技术不适用。但是，出于上述状态安全部分所述的相同原因，通常应避免这种使用序列的方式。

## 元组

也许仅次于列表，元组是 F# 中最常用的数据结构之一。最常见的是，它们用于方便地将一组函数输入和输出绑定在一起，并使函数式代码更加易读。在 .NET 4.0 及更高版本中，F# 元组是 .NET 元组类型，并构成 System 命名空间。

虽然有些人担心将元组实现为引用类型的设计决策，但经过大量测试后发现，这对绝大多数应用程序几乎没有或没有区别，并大大提高了元组互操作性。* 在性能至关重要的情况下，例如在紧密循环中进行数值计算，使用预定义的结构体代替元组可能会带来微小的性能提升。
*http://msdn.microsoft.com/en-us/magazine/dd942828.aspx

## 记录

记录类似于 C# 匿名类型，并且使用方式大致相同。它们允许你快速生成带有命名字段的仅数据类，用于数据处理。与元组类似，记录是不可变引用类型这一事实可能会带来少量额外开销。在某些情况下，你可能会发现使用结构体代替它们可以带来性能提升。

## 结构体

从根本上说，F# 结构体与任何其他 .NET 语言中的结构体没有区别。由于它们是值类型，其性能特征与类有显著不同；结构体最好仅在使用许多小对象会造成显著性能或内存开销的情况下使用。

由于结构体是值类型，它们可以分配在执行堆栈上而不是堆上，并且不需要垃圾回收；结构体的内存占用也比类小得多。但是，还需要注意的是，每次传递值类型时，它都会被复制。因此，随意使用结构体实际上可能会降低程序的性能。

结构体有益的一个例子是反复创建大量小数据实例，例如在图像处理中。

```
type StructData =
    struct
        val R: byte
        val G: byte
        val B: byte
        new( r, g, b ) = { R = r; G = g; B = b }
    end
```

```
type RecordData = ( R: byte; G: byte; B: byte )
```

```
let pixels = 1920 * 1200
> let structArray = [ for i in 0 .. pixels do
    yield new StructData( 0uy, 0uy, 0uy ) ]
```

```
Real: 00:00:00.387, CPU: 00:00:00.390, GC gen0: 0, gen1: 0, gen2: 0
```

```
> let recordArray = [ for i in 0 .. pixels do
    yield ( R = 0uy; G = 0uy; B = 0uy ) ]
```

```
Real: 00:00:00.846, CPU: 00:00:00.780, GC gen0: 5, gen1: 2, gen2: 0
```

在这些情况下，为了获得最佳性能，最好仅使用数组和值类型的组合，即结构体、枚举和原始类型。当仅使用值类型时，整个数据结构可以在内存中连续布局。这非常适合快速成员访问和缓存。

F# 中结构体的少数区别之一是，成员默认是不可变的。这是通过自动属性生成实现的。由于结构体主要用于增强性能，而访问属性时所需的额外调用确实需要花费少量额外时间，因此有用的是，当结构体成员定义为可变时，它们会改为生成为公共可访问的字段。

```
type MutableStructData =
    struct
        val mutable R: byte
        val mutable G: byte
        val mutable B: byte
        new( r, g, b ) = { R = r; G = g; B = b }
    end
```

与处理可变数据时一样，在进行此优化之前，考虑此设计决策的数据安全影响很重要。在绝大多数情况下，你会发现删除一次调用的改进可以忽略不计。即使每次迭代都访问每个 RGB 值



in every pixel in the equivalent of a 20MP image, my tests saw only a 10% performance improvement. Also, it's important to always keep in mind that value types are copied when passed unless they are inside an array or another reference type. This means that when you mutate them the changes will not show up in any parent function or method.

## SUMMARY

As you saw in this chapter, F# gives you the tools to mitigate many of the problems inherent in object-oriented programming by providing a set of useful data constructs. Data immutability helps make your programs safe, parallelizable, and easy to understand.

However, F# neither enforces your use of immutable data structures nor good mutation practices. Without proper application F# code can be just as buggy, rigid, and difficult to maintain as any other language. This especially goes for the optimizations mentioned in the performance considerations section of this chapter. As the benefits only rarely outweigh the risks, it is best to always optimize only after your profiler has shown a problem. If you take only one thing away from this chapter, make it the careful consideration of all variables mutable.

## Data Types

### WHAT'S IN THIS CHAPTER?

- Understanding ambiguously defined data
- Encapsulating state in types
- Leveraging discriminated unions
- Defining recursive data types

Specifying types is often thought of as merely a way to tell your computer how to handle the contents of some location in memory. However, as time has progressed, it has been discovered that data types actually can do much more. Beyond telling the compiler which operations to perform on binary data, types can provide a powerful way to label the conceptual meaning of your data. In effect, they become contracts about the semantic meaning of that data. Both data and functions labeled in this way are easier to reason about and can help to ensure the correctness of your code.

### AMBIGUOUSLY TYPED DATA

A problem rife in current mainstream design methodologies is the frequent use of ambiguously typed data. A bool, a double, an exception and a null are all very general. They each carry no meaning other than that which is given to them by their surrounding context. The compiler can do nothing to check if your method inputs, and their internal uses are valid.

What's stopping you from passing a double that represents a probability into a method that wants a specific scalar measurement? Even NASA, with its legendary software QA, has experienced defects of this type. One of these failures has even caused the failure of a very expensive mission. You may be surprised to learn that null references and mishandled exceptions are exactly the same class of defect. They are both caused by inadequately constrained inputs and outputs. They both also cost countless hours wasted bug-fixing time each year.

To combat this, F# has two features: units of measure (See Chapter 3, “Primitive Types”) and discriminated unions (See Chapter 7, “Composite Types”). Units of measure allow you to give semantic meaning to basic types and ensure that they are not allowed in places they don’t belong. Discriminated unions allow you to do the same but for any type of function inputs and outputs. In leveraging these constructs you can greatly reduce the number of bugs in your programs.

### FAILING FAST

The fail fast methodology applies well to all types of programming. When a program is designed to fail fast, computation isn’t wasted, incorrect state changes are not made, and you are left in a better situation to correctly compensate for the specific type of failure right when it happens.

In using object-oriented design, you often think of failing fast as most important because incorrect state changes must be avoided at all costs. However, in statically checked functional programming, you think of failing fast to prevent incorrect programs from ever executing in the first place. Compile time is the fastest time of failure, the easiest to correct, and has the least impact on your users. The more classes of error that your compiler can protect you from, the more likely your code is to be correct after the first successful compilation.

### SPECIFICITY

As mentioned in the chapter overview, using runtime preconditions to constrain data is a less than ideal solution. This practice greatly increases the chance of runtime failure from untested edge cases or errors introduced by the modification of code. If instead you can encode the specific meaning and constraints implied by that meaning into your types, you can easily avoid most of these types of errors. F#’s powerful type system allows you to do just that, and without a significant increase in the size of your code, a decrease in its performance or an increased maintenance cost.

In the data safety section of Chapter 14, “Immutable Data,” you saw how immutability can help enhance your ability to reason about code. However, although it is easier to reason about the state of an immutable list, immutability in no way constrains its contents. That is, you can still pass an unordered list into a function that requires an ordered one.

![](img/1a8325e3442402ea66a50047eacf6e46_245_0.png)

```
let nLargestNumbers n sortedNumbers =
    let rec nFirstElements n list =
        match n with
        | 0 -> []
        | _ -> match list with
                | [] -> []
                | h::t -> [ h ] @ nFirstElements (n - 1) t
nFirstElements n sortedNumbers
```

*Code snippet nLargestNumbers.fs*

In some cases, your first inclination might be to check the order of that list as a precondition. However, ensuring the correct ordering of a list is an O(n) operation. As previously shown, you could just sort the list each time the function is called, but this is an O(nLog(n)) operation. Wouldn’t it be better if you could somehow encode the ordering of the list in its type?

As you’ll see in this section, by leveraging discriminated unions you can both enforce these states for function inputs and label the state of your function outputs.

### Option as an Example

A great place to start when thinking about the F# type system is the option type. As discussed in Chapter 5, “Composite Types,” the option type allows you to encode the lack of a value in a much more type safe way than null. The reason the option type is such a great place to start is that this same idea of encoding meaning in the type system can be used in many other ways.

```
let getFormattedWebData url =
    let webData = getWebData url
    match webData with
    | Some(data) -> formatData data
    | None -> None
```

Option wraps another type and must be explicitly unwrapped later to be used. The returned information about the state must be dealt with before the data can be touched. As `Option<T>` must be explicitly checked before being opened, you are forced to verify its contents before trying to perform any computation with it. The great value in this is that when you have instances of types that aren’t options, you can be sure that they contain a value. This is in contrast with null, which may always be present and so must repeatedly be checked for, thus littering your code with frequent precondition checks and potentially causing unexpected runtime null reference exceptions.

Now, it is important to know that when dealing with standard CLR libraries you may still encounter null in F#. In these cases it is always best to wrap these calls to return an option type immediately. However, when using with the F# specific libraries, the option type is used by default and this need not be a consideration.

### Encapsulating State in Types

You just learned about how the option type gives you the advantage of no longer having to perform runtime precondition null checks on data’s state as your checks are instead being enforced by the type system. This same idea can be extended beyond simply replacing null. In actuality, it can be used to encode and enforce any discretely identifiable piece of state information.

As a trivial example, consider an ordered list. With some algorithms the difference between having an appropriately ordered data set or an unordered data set can be the difference between O(n) and possible O(n^2) performance. Others, which are written to depend on ordering, will not function at all.

One example of the latter is the removal of duplicates. With a sorted list this is a simple O(n) operation. Without ordering, this process requires a completely different, and much more complex, algorithm.





```fsharp
let removeDupesFromOrdered orderedList =
    List.foldBack (fun element noDupes ->
        match noDupes with
        | [] -> [element]
        | (h::..) -> if element = h then noDupes
                     else element :: noDupes)
    orderedList []
> removeDupesFromOrdered [0; 1; 1; 2; 3; 4; 5; 5; 6];
val it : int list = [0; 1; 2; 3; 4; 5; 6]
```

如果你希望确保只有已排序的列表可以传递给你的函数，在 C# 中这可能意味着继承自 ReadOnlyCollection，并可能为列表添加一个返回新排序实例的扩展方法。然而，这将需要编写大量代码，并且由于构造函数不会被继承，可能还需要随每个额外的 .NET 框架版本更新该代码。

然而，在 F# 中你可以利用判别联合（discriminated union）特性，用显著更少的代码做到同样的事情，其方式与 option 类型的实现类似。

```fsharp
type OrderedList<'a> = | OrderedList of 'a list
let toOrderedList list = OrderedList(List.sort list)
let toList (OrderedList orderedList) = orderedList
```

![](img/1a8325e3442402ea66a50047eacf6e46_247_0.png)

```fsharp
let removeDuplicatesFromOrderedList (orderedList: OrderedList<'a>) =
    let removeDupes list =
        List.foldBack (fun element noDupes ->
            match noDupes with
            | [] -> [element]
            | (h::..) -> if element = h then noDupes
                         else element :: noDupes)
        list
    match orderedList with
    | OrderedList list -> OrderedList(removeDupes list)
```

代码片段 OrderedList.fs

如你所见，使用此版本的 removeDuplicates 时，你不再能使用普通列表。

```fsharp
removeDuplicatesFromOrderedList [0; 1; 1; 2; 2; 3]
error FS0001: This expression was expected to have type
OrderedList<'a>
but here has type
'b list
```

要使用此函数，你现在必须包装你的列表，以在类型系统中编码它是已排序的。

```fsharp
> let orderedList = toOrderedList [0; 1; 1; 2; 2; 3]
val orderedList : OrderedList<int> = OrderedList [0; 1; 1; 2; 2; 3]
> removeDuplicatesFromOrderedList orderedList
val it : OrderedList<int> = OrderedList [0; 1; 2; 3]
```

更有趣的是，你可以将多种不同的数据状态编码到一个判别联合类型中。这使你的函数能够接受或返回多种不同的信息状态，并以此针对每种可能的情况以最佳方式行为。

```fsharp
type PropertyList<'a> =
    | Normal of 'a list
    | Ordered of 'a list
    | NoDuplicates of 'a list

let CreateNoDuplicatesListFromPropertyList list =
    function
    | NoDuplicates(_) -> list
    | Normal(noProperty) ->
        NoDuplicates(noProperty |> Set.ofList |> List.ofSeq)
    | Ordered(ordered) ->
        NoDuplicates (List.foldBack (fun element noDupes ->
            match noDupes with
            | [] -> if element = h then noDupes
            | (h::t) -> else element :: noDupes) ordered []
```

通过将原本隐含在调用顺序中的信息，使用类型包装器使此假设显式化，你正在将上下文约束移入类型系统。这将通过确保你的数据只会进入正确的函数来提高代码的编译时安全性。这还允许你验证那些原本需要通过前置条件或类包装器显式验证且耗时的事情，例如列表的内部状态。

## 避免异常

将状态包装在类型中带来的一项重要改进是无需使用异常。异常在性能上代价高昂，在行为上也具有危险性。此外，需要大量 try 块会显著降低代码的可读性。

在大多数情况下，异常并不十分“异常”，因此不必与普通函数返回值表现不同。在绝大多数情况下，它们只是在缺乏判别联合的语言中实现多种函数输出类型的一种方式。

在 F# 中，与其频繁使用异常，不如将各种返回状态编码在判别联合中。在你可能想返回 null 的情况下，如前所述，你使用 option 类型。然而，当你想要创建自己的返回类型集时，你需要定义自己的判别联合。

```fsharp
type UriOutput =
    | Uri of System.Uri
    | Malformed of string

let buildUri stringUri =
    try Uri (new System.Uri(stringUri) )
    with | _ -> Malformed(stringUri)
```

如本示例所示，将现有的 .NET 方法调用包装在返回判别联合的函数中通常是有利的。这样，你可以大大提高代码的可读性。在 F# 中，异常及其无作用域的 try-with 块在大多数情况下已不再必要。当每种状态都被显式枚举时，你的代码更易于维护，也显著更易于阅读。

## 数据与状态流

正如你在异常中所见，判别联合允许你将许多不同的数据状态直接编码到类型中，从而确保它们得到正确处理。以这种方式设计系统是一个简单的四步过程。作为示例，考虑一个 `WebClient` 接口，它接受 `Uri` 或 `String`，并返回找到的数据类型对应的正确数据结构。

首先，使用判别联合类型枚举你的输入状态。

```fsharp
type WebClientInput =
    | StringInput of String
    | UriInput of System.Uri
```

其次，对你的可能输出状态做同样的处理。

```fsharp
type WebClientOutput =
    | MalformedUri of string
    | TextContent of string
    | BinaryContent of byte []
    | NoContent
    | WebClientException of System.Net.WebException
```

第三，你必须构建函数，在适当的情况下返回每种这些状态。

```fsharp
let downloadWithWebClient (inputUri: WebClientInput) =
    let downloadFromUri (uri: System.Uri) =
        try
            use client = new System.Net.WebClient()
            let dlData = client.DownloadData(uri)
            if dlData.Length = 0 then NoContent
            else if client.ResponseHeaders["content-type"]
                .StartsWith("text/")
            then
                let dlText =
                    System.Text.Encoding.Default.GetString(dlData)
                TextContent(dlText)
            else
                BinaryContent(dlData)
        with
            | :? System.Net.WebException as e -> WebClientException(e)
    match inputUri with
    | UriInput(classUri) -> downloadFromUri classUri
    | StringInput(stringUri) ->
match buildUri stringUri with
| Uri(s) -> downloadFromUri s
| Malformed(s) -> MalformedUri(s)
```

代码片段 DownloadWithWebClient.fs

最后，消费并适当处理你预期的返回状态。

![](img/1a8325e3442402ea66a50047eacf6e46_250_0.png)

```fsharp
let printWebClientOutput clientOutput =
match clientOutput with
| MalformedUri(uri) -> printfn "Input Uri was malformed: %s" uri
| TextContent(content) -> printfn "Page Content: %s" content
| BinaryContent(content) -> printfn "Binary Data: %d" content.Length
| NoContent -> printfn "No content was found."
| WebClientException(s) -> printfn "Exception: %s" (s.ToString())
```

代码片段 DownloadWithWebClient.fs

当未处理所有返回状态时，F# 编译器会发出警告。这比异常提供了更安全的数据处理风格，异常在函数签名中根本没有编码。此外，由于 match 语句支持通配符，你只需考虑当前上下文相关的状态。

![](img/1a8325e3442402ea66a50047eacf6e46_250_1.png)

```fsharp
open System.IO
let downloadToFile (inputUri: WebClientInput) outputLocation =
match downloadWithWebClient inputUri with
| TextContent(text) -> File.WriteAllText(outputLocation, text)
| BinaryContent(binary) -> File.WriteAllBytes(outputLocation, binary)
| _ -> printfn "Download Failed."
```

代码片段 DownloadToFile.fs

需要注意的是，使用通配符时，当 match 语句中未覆盖某些状态时，你将不再收到编译器警告。出于这个原因，在生产代码中通常最好显式匹配所有状态。这确保了在未来的代码更改中不会遗漏潜在相关的状态。

在此示例中，所有可能的输入和输出都被离散地定义。其妙处在于，你现在可以以显式且优雅的方式处理这些情况。如果你想添加额外的输入类型，只需扩展 WebClientInput 并在 match 语句中添加另一个情况即可。同样，如果你想添加另一个输出情况，只需扩展 WebClientOutput 并将此情况作为函数的新返回值添加即可。这使得在需要时添加新的输入类型和输出状态变得简单。

## 递归定义的数据类型

除了在提高类型安全性方面的用途外，判别联合还可以通过递归类型定义来定义复杂的数据结构。递归类型定义是判别



在某些子类型在其定义中利用自身或子类型的联合中。一个简单的例子就是二叉树。

```
type BinaryTree<'a> =
    | Node of BinaryTree<'a> * BinaryTree<'a>
    | Leaf of 'a
```

代码片段 BinaryTree.fs

在这种情况下，节点可以是叶子，也可以包含两个二叉树的元组。这种技术可以快速构建数据结构，而在其他语言中实现同样的结构可能需要数量级更多的代码。

有人可能会争辩说，虽然定义被简化了，但由于节点本身不包含任何方法，为这种数据结构实现功能可能更加困难。正如你将在下面的深度优先搜索示例中看到的，情况并非如此。将以前面向对象的代码外部化是一件简单的事。

![](img/1a8325e3442402ea66a50047eacf6e46_251_0.png)

```
let rec dfs tree leafData =
    match tree with
    | Leaf n -> if n = leafData then Some n else None
    | Node(a,b) -> let dfsA = dfs a leafData in
                    if Option.isSome dfsA then dfsA
                    else dfs b leafData
```

```
let binaryTree =
    Node(
        Node( Leaf(1), Leaf(2) ),
        Node( Leaf(3), Node( Leaf(4), Leaf(5) ) ) );;

val binaryTree : BinaryTree<int> =
    Node (Node (Leaf 1,Leaf 2),Node (Leaf 3,Node (Leaf 4,Leaf 5)))

dfs binaryTree 5;;
val it : int option = Some 5

dfs binaryTree 33;;
val it : int option = None
```

![](img/1a8325e3442402ea66a50047eacf6e46_251_1.png)

代码片段 BinaryTree.fs

如你所见，递归数据类型定义是非常强大的构造。当与递归函数结合时，它们可以用很少的代码构建原本会是复杂且难以维护的数据结构。

虽然起初可能有点令人生畏，但经过一点练习，从对象调用其子对象的定义转换为函数对每个数据结构节点进行递归的定义是一件轻而易举的事。在大多数情况下，这可以通过将原本会是this构造的内容替换为正在操作的对象来完成。掌握这一点是从命令式语言转向F#并变得高效所需的众多范式转变之一。

### 摘要

虽然仔细考虑以何种方式对数据进行类型化可能看起来更加困难，但这与花时间思考如何在面向对象编程中构建类并没有显著区别。在前期花一点时间从概念上思考你的数据，可以在清晰度和安全性方面带来巨大的好处。

通过让编译器为你工作，你可以在编译时捕获更多种类的错误，而无需希望你的测试能检查那些特定类型的边缘情况。在许多情况下，你可以完全避免使用异常，也不需要处理它们引入到代码中的额外概念开销。这一切都归结为更少的技术债务和更高质量的代码。这对编写代码的程序员和后来必须维护它的人来说都是一大胜利。

## 列表处理

### 本章内容

- 理解集合处理抽象
- 集合子集化
- 转换集合
- 理解累加器
- 利用扫描和折叠

F#的函数式编程在处理线性数据结构时尤其出色。线性数据结构是指遍历每个节点具有线性性质的任何结构。也就是说，数据结构中的每个元素都可以相对于前一个元素按顺序访问。列表和序列属于此类。数组也部分符合，因为它们通常以这种方式访问。

F#特别适合此任务的主要原因是语言框架提供了大量的构造。F#为操作和分析其每个数据结构提供了大量函数。尽管数量庞大，但这些函数提供的优雅和简洁是F#在列表处理方面出色的基本原因之一。

### 集合抽象

思考处理列表元素的方式有很多种。你甚至可以将编程史的很大一部分视为线性数据集处理的历史。首先，考虑命令式列表迭代的谱系。在最低层次上，有谦卑的JMP指令，你必须从头构建列表；在高级语言中，这类似于`goto`语句。在稍高一层的抽象级别上，有`while`语句，它以牺牲跳转目标的一些灵活性为代价，更清晰地表达了在满足条件之前重复执行某事的概念。这也是迭代背后最基本的想法。在这种用灵活性换取清晰度的进一步交换中，有`for`语句，它为我们提供了一种直接表达迭代的方式。

然后，在命令式迭代的最高层次上，有`foreach`语句。`foreach`语句清晰简洁，但缺少`for`能做的很多事情。事实上，使用`foreach`进行显式迭代以外的事情的困难，正是它如此清晰的原因。你牺牲了确定顺序和跳过元素的能力，以便一眼扫视一小段非常富有表现力的代码并立即理解它的作用。

因此，命令式语言为控制执行流提供了一组一维且越来越受限的选项。在光谱的一侧，是自由的`goto`语句，在另一侧是受限的`foreach`语句。

另一方面，函数式编程提供了一组更丰富的工具。在进程的一侧是递归，在另一侧是大量向外投射的高阶函数。这些函数的名称如`filter`、`map`、`reduce`和`fold`。尽管在表达清晰度上与`foreach`相似，但每个函数都用于优雅地表达不同的想法。

## 模块函数

与.NET库不同，在.NET库中，修改数据结构通常是通过在特定数据结构实例上调用类方法来完成的，F#为每个数据结构提供静态模块。在绝大多数情况下，这些模块函数不会修改其参数；相反，它们返回一个已执行修改的新数据结构。

在本章中，将讨论许多集合模块函数。需要注意的是，此处讨论的并非每个`构造`都适用于所有数据结构，或者以完全相同的方式工作。例如，`Seq`模块会延迟工作，而`List`和`Array`会立即执行操作。

目标不在于为你提供模块函数的全面指南，而在于为你提供理解它们解决的问题类别、如何使用它们来解决这些问题以及理解语言文档中使用的术语所需的知识。

## 集合子集

子集函数用于查找现有集合中满足某些谓词的部分。谓词只是一个函数，它接受某个类型的实例，并根据某些标准返回`true`或`false`。在这些情况下，谓词函数必须接受与集合元素相同的类型。由于其简单性，它们是使用高阶函数学习列表处理时理想的起点。

## filter

filter接受一个集合和该集合包含类型的谓词。然后它返回一个仅包含谓词返回true的元素的集合。

```
> let names = ["Sally"; "Donny"; "Johnny"; "Josephine"; "Jose"; "Al"];
val names : string list = ["Sally"; "Donny"; "Johnny"; "Josephine"; "Jose"; "Al"]
```

```
> let joNames = List.filter (fun (name: string) -> "Jo" = name.Substring(0,2)) names;
val joNames : string list = ["Johnny"; "Josephine"; "Jose"]
```

与F#列表处理函数的绝大部分一样，filter不会修改原始集合。相反，它返回一个包含操作输出的全新集合。在这种情况下，filter lambda内部的类型必须用注释限定；可以通过使用前向管道运算符（如第17章所述）来避免这一点。

filter的用处可能显而易见。可以将其视为F#版本的SQL WHERE子句。它用于将集合缩减为剩余计算或所需输出所需的元素子集。

## partition

partition与filter类似；你传入它的函数具有完全相同的签名。它们之间的区别在于，虽然filter仅返回函数返回true的元素，但partition还会在第二个集合中返回函数返回false的元素。

```
> let numbers = [1 .. 10];;
val numbers : int list = [1; 2; 3; 4; 5; 6; 7; 8; 9; 10]
```

```
> let even, odd = List.partition (fun x -> x % 2 = 0) numbers;;
val odd : int list = [1; 3; 5; 7; 9]
val even : int list = [2; 4; 6; 8; 10]
```

在此示例中，第一个列表的元素被分区为奇数和偶数子集。由于partition返回两个列表的元组，因此使用元组赋值语法将结果绑定到两个独立的变量。

乍一看，partition的主要好处似乎在于它允许你只需一次遍历就将数据集切分为两部分。然而，作为多遍过滤的额外好处，无需担心丢失或重复元素。生成的集合可以



## 元素转换

元素转换会对集合中的每个元素独立执行给定函数。在所有情况下，结果都是一个新集合，保持初始集合的元素顺序。

这些函数的定义特征是，每个元素的转换不依赖于其他元素的结果。这样做的一个好处是，它们通常可以并行执行，从而获得显著的性能提升。另一个好处是它们易于思考，因为你只需要考虑每个元素发生了什么。

### map

在最基本的形式中，map 接受一个集合和一个转换函数。该函数应用于每个元素，并在结果集合中创建相应的新元素。这对于从元素类型转换到大型数据集计算的大量事情都很有用。

```
> let friends = ["Sally"; "Donny"; "Jay"; "Josephine"];
val friends : string list = ["Sally"; "Donny"; "Jay"; "Josephine"]
> let lowercaseFriends =
    List.map
    (fun (str: string) -> str.ToLower())
    friends;
val lowercaseFriends : string list = ["sally"; "donny"; "jay"; "josephine"]
```

在这个示例中，friends 列表中的名称通过转换为小写来规范化。这是通过对每个元素调用 ToLower() 完成的。请注意，每个转换都是独立的，不需要列表中其他节点的信息。

还有几个略微更复杂的 map 变体。考虑合并长度相等的数据集，其中这些数据集的顺序表示这些数据集元素之间某种意义对应关系。map2（其中 n 是数字）允许你一次跨多个数据结构进行映射。如果集合长度不相等，较长集合中的剩余元素将被忽略。

例如，你可能有一个名称列表和一个生日列表，其中这些列表中的索引代表同一个唯一的人。你可以使用 map2 将这些生日与人关联起来。

```
> let birthdays = ["August 20th"; "April 10th"; "December 31st"; "October 3rd"];;
val birthdays : string list =
    ["August 20th"; "April 10th"; "December 31st"; "October 3rd"]
> let friendsWithBirthdays =
    List.map2
(fun name birthday -> sprintf "%s was born on %s" name birthday)
friends birthdays;;
```

```
val friendsWithBirthdays : string list =
["Sally was born on August 20th"; "Donny was born on April 10th";
"Jay was born on December 31st"; "Josephine was born on October 3rd"]
```

同样，map3 允许你对三个集合这样做。它就像 map2 一样，只是它接受三个列表和一个三元函数。

```
> let places = ["Hartford, CT"; "Los Angeles, CA"; "Tokyo, Japan";
"Munich, Germany"];;
```

```
val places : string list =
["Hartford, CT"; "Los Angeles, CA"; "Tokyo, Japan"; "Munich, Germany"]
```

```
> let friendsBirthdaysAndLocation =
List.map3
(fun name birthday loc ->
sprintf "%s was born on %s and lives in %s" name birthday loc)
friends birthdays places;;
```

```
val friendsBirthdaysAndLocation : string list =
["Sally was born on August 20th and lives in Hartford, CT";
"Donny was born on April 10th and lives in Los Angeles, CA";
"Jay was born on December 31st and lives in Tokyo, Japan";
"Josephine was born on October 3rd and lives in Munich, Germany"]
```

由于元素可能已经在其顺序中具有规定的含义，因此通常很有用知道当前正在映射的元素的索引。这就是 mapi 发挥作用的地方。它就像 map 一样，只是它将集合中的当前索引作为第一个参数传递给你的函数。

```
> let users = ["Sally"; "Donny"; "Johnny"; "Josephine"; "Jose"];;
```

```
val users : string list = ["Sally"; "Donny"; "Johnny"; "Josephine"; "Jose"]
```

```
> let usersWithUniqueNumber = List.mapi (fun i user -> (i, user)) users;;
```

```
val usersWithUniqueNumber : (int * string) list =
[(0, "Sally"); (1, "Donny"); (2, "Johnny"); (3, "Josephine"); (4, "Jose")]
```

当顺序很重要时，mapi 很有用。它可以与数据库表中的 id 具有类似的实用性。它可能用于检查邻居元素或保留初始顺序。例如，你可能希望在使用 partition 之前为每个元素赋予一个 id，以便以后可以重新组合它们。

mapi2 只是 mapi 和 map2 的组合。它接受两个集合和一个函数。然后它一次给你的函数一个来自这些集合的每个元素及其索引。

```
> let lastnames = ["Struthers"; "Osmond"; "Depp";
"de Beauharnais"; "Canseco"];;
```

```
val lastnames : string list =
["Struthers"; "Osmond"; "Depp"; "de Beauharnais"; "Canseco"]
```

```
> let usersWithLastnamesAndUniqueNumbers =
 List.mapi2
 (fun i first last -> (i, sprintf "%s %s" first last))
 users lastnames;;
```

```
val usersWithLastnamesAndUniqueNumbers : (int * string) list =
 [(0, "Sally Struthers"); (1, "Donny Osmond"); (2, "Johnny Depp");
 (3, "Josephine de Beauharnais"); (4, "Jose Canseco")]
```

在所有情况下，使用 map 的基本思想保持一致。它用于将集合中每个元素的含义映射到新集合的单个元素，即从一个或多个集合转换为另一个长度和顺序相等的集合。

### choose

Choose 实际上是 map 和 filter 的组合。思考如何使用此函数的区别在于，你选择的每个函数应用的返回类型必须是选项类型。包装在 Some 中的返回值包含在结果集合中，而 None 表示当前计算不应包含在结果中。

```
> let friends = ["Sally"; "Donny"; "Jay"; "Johnny";
 "Josephine"; "Jose"];;
```

```
val friends : string list =
 ["Sally"; "Donny"; "Jay"; "Johnny"; "Josephine"; "Jose"]
```

```
> let lowercaseShortNames =
 List.choose
 (fun (x: string) ->
 match x with
 | x when x.Length > 5 -> None
 | x -> Some(x.ToLower()))
 friends;;
```

```
val lowercaseShortNames : string list = ["sally"; "donny"; "jay"; "jose"]
```

在这个示例中，长度超过五个字符的名称通过在遇到它们时返回 None 来过滤。较短的名称转换为小写并用 Some 包装，以表示它们应包含在结果中。

选择使用 choose 而不是单独的 map 和 filter，可以节省浪费的 map 计算和第二次遍历集合所关联的时间。此外，在许多情况下，当操作在单个步骤中完成时，操作的目的可能更清晰。

### collect

Collect 是 map 的一种变体，其中每个元素的求值预期返回一个新集合。然后将这些集合组装起来以产生单个结果集合。

```
> let partiallyParsedNames = ["Thomas; Richard;"; "Derk; Kant; Kafka";
 "Captain Crunch; Mister Rogers"];;
```

```
val partiallyParsedNames : string list =
 ["Thomas"; "Richard"; "Derk"; "Kant"; "Kafka"; "Captain Crunch"; "Mister Rogers"]
> let parsedNames =
 List.collect
 (fun (field:string) ->
 Array.toList (
 field.Split([| ";" |], System.StringSplitOptions.None )))
 partiallyParsedNames;

val parsedNames : string list =
 ["Thomas"; "Richard"; "Derk"; "Kant"; "Kafka"; "Captain Crunch";
 "Mister Rogers"]
```

有趣的是，collect 可以产生与 choose 相同的过滤行为。当你想要排除一个元素时，只需返回一个空列表。

```
> let friends = ["Sally"; "Donny"; "Jay"; "Johnny"; "Josephine"; "Jose"];
val friends : string list =
 ["Sally"; "Donny"; "Jay"; "Johnny"; "Josephine"; "Jose"]
> let lowercaseShortNames =
 List.collect
 (fun x ->
 match x with
 | x when x.Length > 5 -> []
 | x -> [ x.ToLower() ])
 friends
val lowercaseShortNames : string list = ["sally"; "donny"; "jay"; "jose"]
```

最常见的是，当你想要扁平化集合的集合时，collect 很有用。它还可以用于在飞行中将单个复杂元素拆分为新集合的子部分。一个特别有用的示例是在整理大量可能分隔符不正确的文本数据时。

## 累加器

在继续之前，理解累加器的概念以及“将累加器穿过计算”意味着什么很重要。回想标准 foreach 循环的概念，累加器是在该循环之外定义的变量，用于在每次迭代之间保持状态。累加器在函数式编程中有用，原因与命令式编程中循环外变量完全相同。

因为在函数式编程中避免变量的突变，而不是更新外部值，你返回你希望在当前元素求值后该外部变量的内容是什么。这个累积值在每次



每次一个元素从上一次求值到当前应用被求值时。这就是所谓的“累加器线程”。

## reduce

reduce 的核心是一个简单的想法：取一组元素，将其浓缩为同一类型的单个实例。除此之外，它对于比较或求和集合元素非常有用。

使用 reduce 时，需要传入一个归约函数和一个集合。在初始元素求值时，集合的前两个元素会被传入归约函数。之后，会传入当前元素和累加器。此过程按从左到右的顺序遍历整个集合。当所有元素都被访问后，返回累加器。

```
> let friends = ["Sally"; "Donny"; "Jay"; "Johnny";
>             "Josephine"; "Jose"]
val friends : string list =
  ["Sally"; "Donny"; "Jay"; "Johnny"; "Josephine"; "Jose"]
> let longestName =
    List.reduce
    (fun longest: string (this:string) ->
     if longest.Length > this.Length then longest else this)
    friends;
val longestName : string = "Josephine"
```

在此示例中，累加器是迄今找到的最长名称。对于每个元素，将当前最长名称的长度与当前元素的长度进行比较，然后返回两者中较大的一个。集合中的每个元素都以这种方式进行测试。在所有元素都被测试后，累加器将包含列表中最长的字符串。最终返回的就是这个累加器。

在某些情况下，从集合的右侧而不是左侧开始执行 reduce 是有益的。在这种情况下，可以使用 reduceBack。这是 reduce 的一种变体，它执行相同的操作，只是顺序相反。从功能上讲，它相当于先反转集合，然后执行普通的 reduce。

```
> let longestName =
    List.reduceBack
    (fun (this: string) (longest:string) ->
     if longest.Length > this.Length then longest else this)
    friends;
val longestName : string = "Josephine"
```

需要注意的是，使用 reduceBack 时，归约函数的参数顺序是颠倒的。第二个参数是累加器，而不是第一个。这种差异是为了反映遍历集合的顺序。

几个更简单的集合函数可以非常简单地用 `reduce` 来实现。想到的有 `average`、`max`、`min`、`count`、`countBy` 和 `sum`。这些函数都对集合进行操作，并返回一个与集合元素类型相同的单个整数。为了确保你对累加器的工作原理有扎实的理解，我建议尝试用 `reduce` 实现每个这些函数。

## fold

从概念上讲，`fold` 与 `reduce` 非常相似，但更加通用。区别源于这样一个事实：`fold` 的累加器可以与其输入集合的元素类型不同。因此，`fold` 要求传入累加器的初始值。

使用 `fold` 时，需要传入一个折叠函数、一个集合和一个初始累加器值。完成后，返回最终的累加器值。`fold` 访问每个元素一次，将给定函数应用于当前元素和累加器。与 `reduce` 类似，这是按从左到右的顺序对集合内容进行的。

```
> let strings = ["the"; "quick"; "brown"; "fox"; "jumps";
>     "over"; "the"; "lazy"; "dog"];;
val strings : string list =
  ["the"; "quick"; "brown"; "fox"; "jumps"; "over"; "the"; "lazy"; "dog"]
> let totalLength =
List.fold
(fun acc (str: string) -> acc + str.Length)
0
strings;;
val totalLength : int = 35
```

在此示例中，累加器是迄今测量的所有 `strings` 的总长度。对于每个元素，将累加器与当前列表的长度相加，并将该值作为下一个值返回。如你所见，累加器的初始值为零。

与 `reduce` 类似，`fold` 也有一个名为 `foldBack` 的从右到左的版本。一个特别有用的情况是在折叠列表以构建另一个列表时。

```
> let spacedStrings =
List.foldBack
(fun str acc ->
    if List.isEmpty acc then [str] @ acc
    else [str] @ [" "] @ acc)
strings
[];;
val spacedStrings : string list =
  ["the"; " "; "quick"; " "; "brown"; " "; "fox"; " "; "jumps"; " "; "over";
   " "; "the"; " "; "lazy"; " "; "dog"]
```

在此示例中，第一次迭代时列表为空，这允许正确插入空格。由于最右侧的元素是第一个被访问的，因此在应用折叠函数时累加器为空。

如果使用 fold 而不是 foldBack，对于长列表来说，这个简单的操作将非常昂贵。如第 14 章优化部分所讨论的，向列表尾部追加需要销毁该列表并构建一个全新的列表。通过向后折叠，你可以简单地向累加器列表的头部追加，同时保持初始顺序并保留现有列表结构。实际上，你是在从右到左构建一个新列表，同时以相同的顺序访问初始列表。

fold 和 foldBack 都有允许你同时对两个集合进行折叠的实现。这些名为 fold2 和 foldBack2。与 map2 类似，两个集合可以包含不同的类型。但是与 map2 不同，fold2 和 foldBack2 要求输入列表长度相同。

```
> let punctuation = ["."; ","; ":"; ";"; "?"; "!"; "-"; "—"; "–"; "("; ")"];
val punctuation : string list = ["."; ","; ":"; ";"; "?"; "!"; "-"; "—"; "–"; "("; ")"]
> let totalLengthWithPunctuation =
List.fold2
(fun acc (str: string) (punct: string) ->
    acc + str.Length + punct.Length)
0
strings
punctuation;;
val totalLengthWithPunctuation : int = 44
```

在此处，句子标点符号被保存在一个单独的列表中。为了获取字符的总数，fold2 被用来同时对两个列表进行累加器线程处理，并累加内部字符串的总长度。

因为累加器不必与集合的内容是相同的类型，fold 最终成为最动态的列表处理构造之一。事实上，列表上的几乎任何其他函数都可以用 fold 或 foldBack 来编写。这包括 filter、map 和 reduce。例如，要实现 map，你只需让累加器与集合的类型相同，并在遍历集合时构建结果。

## scan

就像 fold 是 reduce 的扩展一样，scan 是 fold 的扩展。虽然 fold 只返回最终计算的结果，但 scan 返回所有中间结果的集合。在这方面，scan 就像 fold 和 map 的结合。

scan 的应用与 fold 完全相同：你传入一个集合、一个扫描函数和一个初始累加器值。扫描函数接受集合的一个元素和之前的累加器，并返回下一个累加器值。每个元素被访问一次，给定函数应用于当前元素和累加器。完成后，返回所有累加器值的集合。

```
> let wordOffset =
    List.scan
        (fun acc (str: string) -> acc + str.Length)
        0
    strings;

val wordOffset : int list = [0; 3; 8; 13; 16; 21; 25; 28; 32; 35]
```

通过应用与前面 fold 示例中相同的函数，你可以创建一个偏移索引，用于要连接的字符串。此例中唯一的区别是，scan 返回累加器的每个中间值，而不仅仅是最终值。

与大多数其他基于累加器的函数一样，scan 也有一个名为 scanBack 的从右到左的版本。

```
> let backwardWordOffset =
    List.scanBack
        (fun str (acc: string) -> acc + str.Length)
        strings
        0;

val backwardWordOffset : int list = [35; 32; 27; 22; 19; 14; 10; 7; 3; 0]
```

在此处应用相同的函数，我们得到的是每个单词距离句子末尾的距离。请注意，与其他从右到左的累加器函数一样，扫描函数和 scanBack 都采用反向顺序的参数。

### 摘要

掌握 F# 大量列表处理函数可能看起来是一项艰巨的任务。幸运的是，大多数只是同几个想法的变体。一个好的起点是只使用 filter、map 和 fold。如果你能自信地应用仅这三个函数，那么在需要时，其余的都会变得容易。

如果在阅读时你认为一些更复杂的函数，例如 scan，可能并不那么有用，那你很可能是正确的。始终使用尽可能不复杂的构造是最好的。这意味着应该优先使用 fold 而不是 scan 和 filter，优先使用 reduce 或 map 而不是 fold。然而，对于计算序列的前置依赖转换，scan 等复杂函数是非常棒的工具。





## 管道与组合

## 本章内容

- 了解管道运算符
- 了解组合运算符
- 管道函数组合入门
- 使用高级函数组合

函数式语言有什么特点使其在数据结构处理方面如此强大？答案之一是可组合性。与 `for` 或 `foreach` 等内置语言结构不同，`map` 和 `reduce` 等函数式抽象本身就是函数。它们是头等公民，与你自己编写的任何函数无异。这意味着它们更加灵活，因为可以一次构建一个参数，进行传递，甚至可以与其他函数组合。

基于这种可组合性，衍生出一种称为管道的面向数据编程技术。在管道中，函数通过特殊运算符组合或链接在一起。这允许你将一个函数的结果直接且明确地传递给下一个函数。通过这种方式，程序可以构建为一系列离散的数据转换。正如你将看到的，这种方法能产生简洁且富有表达力的数据处理程序。

## 基础组合与管道

使用组合和管道编写代码时，有四个主要运算符。每个运算符都结合了两种理念：向左或向右执行操作，并要么进行管道数据传递，要么进行函数组合。组合使用时，它们提供了一组强大的工具，让你能够编写简洁且视觉效果良好的代码。

## 管道

在管道中，每个函数调用的结果会直接传递给下一个函数。数据通过这一系列管道，经历转换、过滤和标准化。最终，当数据到达另一端时，你将得到所需的结果，如一组简单步骤所解释的那样。

尽管这种编程风格在命令式-面向对象编程语言中长期以来被认为具有争议性，但函数式语言为你提供了以安全且可读的方式进行此类操作的工具。最终结果是非常简洁且易于维护的代码。LINQ 是一个很好的示例。尽管最初设计用于方便 SQL 风格的查询，但它也可以大幅扩展，用于 C# 和 VB.NET 中的声明式和基于转换的编程。然而，即使是 LINQ 提供的功能，也远远无法比拟原生函数式组合所提供的灵活性。

### 正向管道 (|>)

正向管道运算符用于从左侧或上一行将参数传递给函数。例如，给定如下数据集：

```
type Place = { Name: string; Population: int }

let places = [ ( Name = "New York"; Population = 9000000; )
( Name = "Los Angeles"; Population = 4000000; )
( Name = "Frankfurt"; Population = 700000; )
( Name = "Tokyo"; Population = 13000000; ) ]
```

构建一个查询来查找人口超过 500 万的城市，然后通过将名称转换为大写来规范这些城市的名称，这很简单。

```
> let over5MilUpercase =
places
|> List.filter (fun p -> p.Population > 5000000)
|> List.map (fun p -> p.Name.ToUpper()) ;;
```

```
val over5MilUpercase : string list = ["NEW YORK"; "TOKYO"]
```

不要被运算符看起来像纯粹语法的表象所迷惑；就像 F# 中的大多数其他结构一样，它们在底层都是函数。如果我们在 F# 交互窗口中检查该运算符，这一点就很明显了。

```
> (|>);;
```

```
val it : ('a -> ('a -> 'b) -> 'b) = <fun:it@1>
```

这与普通函数的唯一区别在于，二元运算符（接受两个参数的运算符）会从左右两侧提取参数，并且优先级较低。

查看类型签名，你会发现它并不复杂。左侧接受一个类型为 'a 的值，右侧接受一个函数 ('a -> 'b)。然后它返回与函数参数相同类型的值 ('b)。传入的函数用于将输入类型转换为输出类型。如果我们自己编写这个函数，它将如下所示：

```
> let pf input func = func input;
val pf : 'a -> ('a -> 'b) -> 'b
> (pf);
val it : ('a -> ('a -> 'b) -> 'b) = <fun:clo@3>
```

因此，在前面的示例中，places 位于运算符左侧，对应函数类型签名中的第一个 ('a)。右侧发生了一些稍微复杂的事情；filter 首先使用一种称为偏式应用的语言特性，仅用一个参数进行求值。此特性在第 13 章中有详细讨论。

```
> List.filter (fun p -> p.Population > 5000000);
val it : Place list -> Place list = <fun:it@4-13>
```

filter 的偏式应用表示接受一个 Place 列表并返回一个 Place 列表，完美契合正向管道运算符类型签名右侧的 ('a -> 'b)。运算符从右侧获取这个偏式应用的 filter 函数，并从 ('a) 将 places 值应用于它。就像直接用 places 列表调用 filter 一样，返回另一个列表 ('b)。

```
> places
|> List.filter (fun p -> p.Population > 5000000);
val it : Place list = [(Name = "New York"; Population = 9000000);
(Name = "Tokyo"; Population = 13000000);]
```

每次使用管道运算符时，都会重复此过程。在下一行，新筛选后的 places 列表从右侧获取，一个偏式应用的 map 也从右侧获取。然后返回将此 places 列表应用于映射函数的结果。

就是这样。正向管道运算符仅仅改变了你指定函数和参数的顺序。秘诀在于，运算符先获取值（来自左侧），再获取函数（来自右侧）。这允许将上一行的结果应用于当前行的函数。

这个运算符是 F# 中最常用的运算符之一。由于 F# 编译器是单遍的，将主要参数放在上一行也意味着其类型可以在函数应用之前进行求值。这大大改进了类型推断，从而在许多情况下消除了对类型注解的需求。

### 反向管道 (<|)

反向管道运算符用于从右侧或下一行将参数传递给函数。它与正向管道非常相似，只是参数顺序相反。它从右侧获取输入，并将其应用于左侧的函数。

请看下面的示例，其中城市被筛选为人口低于 500 万，然后使用反向管道运算符转换为大写。

```
> let over5MillUppercase =
    List.map (fun (p: Place) -> p.Name.ToUpper() )
    |> (List.filter (fun (p: Place) -> p.Population > 5000000)
    <| places);;

val over5MillUppercase : string list = ["NEW YORK"; "TOKYO"]
```

在这里，places 列表被反向管道传递给 filter 函数。接着，该结果再被反向管道传递给 map。除了顺序相反之外，这里的主要区别是需要额外的括号来确保正确的运算顺序。这是因为 F# 从上到下、从左到右对函数内容中的所有内容都以相同优先级进行求值。如果没有括号，编译器会尝试将 filter 直接管道传递到上一行的偏式应用 map 函数，导致编译失败。

在底层，反向管道运算符的底层函数与正向运算符完全相同，只是参数顺序相反。

```
> (<|);;

val it : (('a -> 'b) -> 'a -> 'b) = <fun:it@5-2>

> let pb func input = func(input);;
val pb : ('a -> 'b) -> 'a -> 'b

> (pb);;

val it : (('a -> 'b) -> 'a -> 'b) = <fun:clo@7-3>
```

在这里，你可以看到 ('a -> 'b) 对应从左侧获取的函数，'a 对应从右侧获取的值，'b 对应结果。('a -> 'b) 函数用于将 'a 转换为 'b。

尽管它在行位移方面的使用远不如正向管道运算符常见，但反向管道运算符常用于避免同一行子表达式周围的括号。

```
Seq.map (fun x -> x * 2) (Seq.init 10 (fun i -> i * 2))
Seq.map (fun x -> x * 2) <| Seq.init 10 (fun i -> i * 2)
```

这两个示例是等价的。然而，第二个示例可以说更具可读性，因为它的括号更少。这种可读性的提升在同一行执行许多小操作以填充函数参数的情况下尤其显著。

### 组合

考虑这样一种情况：你想要对数据集应用一系列操作。在面向对象语言中，你可能会基于接口构建一系列类，或者编写匹配的函数



某个委托，然后将它们添加到定义为接受其共享基础类型的泛型集合中。然后可以遍历此集合，依次将每个转换应用于前一个转换的结果。

这种方法的巨大好处在于，一系列操作可以在运行时动态定义。然而，这种方法有一个严重的限制。使用这种方法，每个转换都必须接受并返回相同的类型。类型的单一更改意味着处理类或委托无法添加到您的集合中。

另一种方法可能是像之前看到的管道那样执行操作。每个函数调用的结果直接传递给下一个，最终为您提供所需的结果。在面向对象语言中，这相当于对许多静态方法的结果进行链式调用。

使用这种方法，您解决了组合不同类型操作的问题。然而，由于每个管道步骤或静态方法调用都被编译到位且无法更改，您放弃了在运行时定义使用哪些操作的能力。

在 F# 中，您可以通过一种称为函数组合的功能同时拥有这两个特性。组合运算符允许您将任何两个具有兼容类型签名的函数组合成一个，而无需执行其中任何一个。除此之外，这还允许您在运行时构建大量数据转换函数集合，并使用许多不同的中间类型。

## 正向组合 (=>)

正向组合运算符接受两个函数并将它们组合成一个单一函数，其中左侧函数首先应用于输入，然后右侧函数应用于该结果。尽管概念简单，但此运算符可以深刻改变您的代码能做什么。

看看正向组合如何在正向管道示例中使用。

```
> let findNamesOfPlacesOver5MilInUppercase =
    List.filter (fun p -> p.Population > 5000000)
    >> List.map (fun p -> p.Name.ToUpper());;

val findNamesOfPlacesOver5MilInUppercase : (Place list -> string list)

> findNamesOfPlacesOver5MilInUppercase places;

val it : string list = ["NEW YORK"; "TOKYO"]
```

深入了解实际组合，您会看到部分应用的 filter 和 map 函数被组合成一个单一函数，该函数以第一个函数的类型作为输入并返回第二个函数的类型。

```
> List.filter (fun p -> p.Population > 5000000);;

val it : (Place list -> Place list) = <fun:it@16-8>

> List.map (fun p -> p.Name.ToUpper());;

val it : (Place list -> string list) = <fun:it@17-10>
```

```
> List.filter (fun p -> p.Population > 5000000)
>> List.map (fun p -> p.Name.ToUpper());;

val it : (Place list -> string list) = <fun:it@18-15>
```

尽管功能强大，但正向组合运算符实际上只是内部的一个简单函数。

```
> (>>);;

val it : (('a -> 'b) -> ('b -> 'c) -> 'a -> 'c) = <fun:it@26-16>
```

正向组合运算符接受左侧类型为 `('a -> 'b)` 的一个函数和右侧类型为 `('b -> 'c)` 的另一个函数。然后它返回另一个函数 `('a -> 'c)`，该函数接受与第一个函数相同的类型，但返回与第二个函数相同的类型。

```
> let fc fun1 fun2 input = fun2 (fun1 input);;

val fc : ('a -> 'b) -> ('b -> 'c) -> 'a -> 'c
> (fc);;

val it : (('a -> 'b) -> ('b -> 'c) -> 'a -> 'c) = <fun:clo@28>
```

在内部，这两个函数通过简单地在彼此内部调用来组合。使用运算符时，参数函数被部分应用，但输入变量保持自由。这允许生成的函数在任何以后的时间以预期的输入类型进行调用。

## 反向组合 (<<)

反向组合运算符接受两个函数并将它们组合成一个单一函数，其中右侧函数首先应用于输入，然后左侧函数应用于该结果。正如您可能预料到的，这与正向组合完全相同，只是参数顺序相反。

看看如何使用反向组合运算符来制作与正向管道中显示的示例功能等效的示例。

```
> let findNamesOfPlacesOver5MilInUppercase =
    List.map (fun p: Place -> p.Name.ToUpper())
    << List.filter (fun p: Place -> p.Population > 5000000);;
val findNamesOfPlacesOver5MilInUppercase : (Place list -> string list)
> findNamesOfPlacesOver5MilInUppercase places;;
val it : string list = ["NEW YORK"; "TOKYO"]
```

部分应用的 filter 和 map 函数被一起组合。这与正向组合版本中的情况相同，只是参数顺序相反。然后将地点列表传递给此组合函数并返回结果。

正如您可能猜到的，反向组合运算符的签名与正向版本相同，只是参数顺序相反。

```
(<<);;

val it : (('a -> 'b) -> ('c -> 'a) -> 'c -> 'b) = <fun:it@8>
```

与正向组合正好相反，左侧接受类型为 ('a -> 'b) 的左侧函数和类型为 ('c -> 'a) 的右侧函数。这些被组合成一个新函数，类型为 ('c -> 'b)，其中 'c 是右侧函数的输入类型，'b 是左侧函数的输出类型。

```
> let fb fun1 fun2 input = fun1 (fun2 input);;

val fb : ('a -> 'b) -> ('c -> 'a) -> 'c -> 'b
> (fb);;

val it : (('a -> 'b) -> ('c -> 'a) -> 'c -> 'b) = <fun:clo@9>
```

这与正向组合的方式完全相同。左侧和右侧的输入函数被部分应用到运算符的内部函数中，然后返回该函数。求值时，输入首先应用于右侧函数，然后将该结果应用于左侧函数。

## 应用管道和组合

构建数据管道时最需要牢记的是所涉及函数的输入和输出类型。当数据通过管道传入函数时，该数据必须具有该函数所期望的相同签名。同样，在组合两个函数时，第一个函数的输出类型必须与第二个函数的输入类型匹配。

如果您了解 C# 或 VB.NET 类型系统，这应该对您来说非常合乎逻辑。正如人们所说，方钉子塞不进圆孔里。然而，与其他 .NET 语言不同，F# 永远不会自动将您的数据转换为不同的类型。这甚至适用于用其他语言编写的类。类实例的向上转换和向下转换必须始终明确说明。此外，int 和 float 等不同的数值类型必须显式相互转换。在编写任何 F# 程序时牢记这一点都很有用，但在使用组合和管道时尤其重要。

## 从循环到管道

来自命令式编程世界，要从思考循环中的突变转变为思考函数管道中的转换，需要一定的视角转变。这种视角的转变在于关注您想在离散步骤中做什么，而不是如何一次性完成所有事情。

看看这个简单的示例，您正在尝试在几个度假胜地之间做决定。

```
type VacationLocation =
    { Name : string; Pop : int; Density : int; Nightlife : int }
let destinations =
    [ ( Name = "New York"; Pop = 9000000; Density = 27000; Nightlife = 9 )
      ( Name = "Munich"; Pop = 13000000; Density = 4300; Nightlife = 7 )
      ( Name = "Tokyo"; Pop = 13000000; Density = 15000; Nightlife = 3 )
      ( Name = "Rome"; Pop = 2700000; Density = 5500; Nightlife = 5 ) ]
let findVacationImperative data =
    let mutable outputList = [ ]
    for i = 1 to List.length data - 1 downto 0 do
        let current = data.[i]
        let size = current.Pop / current.Density
        if current.Nightlife >= 5 &&
            size > 200 &&
            current.Density <= 8000
        then
            outputList <- List.Cons(current.Name, outputList)
    outputList;
```

![](img/1a8325e3442402ea66a50047eacf6e46_271_0.png)

代码片段 FindVacationImperative.fs

```
> findVacationImperative destinations;
val it : string list = ["Munich"; "Rome"]
```

在这个命令式版本中，数据集被传入，如果它通过一组谓词，则记录的名称值被添加到列表中。这里有很多事情您不需要去思考。首先，您需要显式构建和维护一个数据结构来存储数据。其次，程序流程必须通过反向循环和 if 语句显式控制。第三，所有这些逻辑都纠缠在一起，难以以有意义的方式提取。如果您只想找到满足某些条件的城市名称，为什么每个数据块的移动都必须显式说明？最终它变成了一团乱麻。

使用管道时，这个示例要清晰得多。要转换为管道，if 语句中的每个谓词都更改为 filter 语句。过滤后，我们使用 map 执行转换为仅城市名称。示例中的其他所有内容都可以丢弃。

```
let findVacationPipeline data =
    data
    |> List.filter (fun x -> x.Nightlife >= 5)
    |> List.filter (fun x -> x.Pop / x.Density >= 200)
```

![](img/1a8325e3442402ea66a50047eacf6e46_271_1.png)





```
|> List.filter (fun x -> x.Density <= 8000)
|> List.map (fun x -> x.Name);
```

代码片段 FindVacationPipeline.fs

```
> findVacationPipeline destinations;;
val it : string list = ["Munich"; "Rome"]
```

记录集合只是简单地通过一系列过滤器传递，并转换为输出格式。每个步骤都明确其执行的操作，并且可以轻松更改或删除。程序员无需花费太多时间思考每个步骤具体是如何执行的。

## 从管道到组合

那么，如果你要将此构建成一个可以帮助数百万人找到最佳度假目的地的网站，该怎么办呢？一种灵活的方法是动态构建一组由用户提供的值定义的过滤函数。

```
> let getSimpleVacationPipeline nightlifeMin sizeMin densityMax =
List.filter (fun x -> x.Nightlife > nightlifeMin)
>> List.filter (fun x -> x.Pop / x.Density > sizeMin)
>> List.filter (fun x -> x.Density <= densityMax);;
```

```
val getSimpleVacationPipeline :
int -> int -> int -> (VacationLocation list -> VacationLocation list)
```

你可以直接调用 getSimpleVacationPipeline 函数，并为每个给定的过滤器传入相应的值。调用时，为每个过滤器提供的 lambda 表达式会对其使用的参数值形成闭包。这些过滤函数随后被组合成一个返回的单一函数。你可以拿到这个组合过滤函数，并在稍后的时间点用它来执行过滤步骤。

```
> let myPipeline = getSimpleVacationPipeline 5 200 8000;;
val myPipeline : (VacationLocation list -> VacationLocation list)
```

```
> let applyVacationPipeline data filterPipeline =
data
|> filterPipeline
|> List.map (fun x -> x.Name);;
```

```
val applyVacationPipeline :
'a -> ('a -> VacationLocation list) -> string list
```

```
> applyVacationPipeline destinations myPipeline;;
val it : string list = ["Munich"; "Rome"]
```

在此示例中，myPipeline 是通过调用 getSimpleVacationPipeline 返回的组合过滤函数。随后，这个组合过滤器连同数据集一起被传入 applyVacationPipeline 函数。该函数将数据推入组合过滤器，然后执行与纯管道示例中使用的相同简单映射操作。

## 高级组合

虽然有趣，但前一个示例中静态的过滤器集对于我们的用例来说是不够的。任何合理的 Web 界面都会允许用户开启或关闭过滤器。为了获得所需的功能，你需要进一步利用选项类型和标识函数的组合。

选项类型在第 15 章“数据类型。”中已讨论过。它只是提供了一种方式来表示一个值可能存在也可能不存在。这很类似于 null 的概念，但要安全得多。标识函数同样很简单。它只是一个预定义的函数，接受一个值并立即返回它。你可以将其视为一种空操作，用于使转换函数的动态粘合过程更加顺畅。在 F# 中，标识函数的名称是 id。

通过将管道构建函数的每个参数设为选项类型，你可以简单地通过选择输入值是某个值还是无，来指定每个对应的函数是否应添加到过滤器管道中。

![](img/1a8325e3442402ea66a50047eacf6e46_273_0.png)

```
> let getVacationPipeline nightlifeMin sizeMin densityMax searchName =
match nightlifeMin with
| Some (n) -> List.filter (fun x -> x.Nightlife >= n)
| None -> id
>> match sizeMin with
| Some (s) -> List.filter (fun x -> x.Pop / x.Density >= s)
| None -> id
>> match densityMax with
| Some (d) -> List.filter (fun x -> x.Density <= d)
| None -> id
>> match searchName with
| Some (sn) -> List.filter (fun x -> x.Name.Contains(sn))
| None -> id
```

代码片段 GetVacationPipeline.fs

```
val getVacationPipeline :
int option ->
int option ->
int option ->
string option -> (VacationLocation list -> VacationLocation list)
```

既然每个输入参数都是选项类型，我们就可以将它们指定为 Some 或 None 来开启或关闭每个过滤器。当值作为 None 传入时，返回的是标识函数而不是过滤器。请注意，此示例中添加了一个新的名称搜索过滤器，用于演示传入 None 的情况。

```
> let myPipeline = getVacationPipeline (Some 5) (Some 200) (Some 8000) None;
val myPipeline : (VacationLocation list -> VacationLocation list)
> applyVacationPipeline destinations myPipeline;
val it : string list = ["Munich"; "Rome"]
```

因此，由于为前三个过滤器传入了值，它们都被包含在组合中。名称搜索过滤器被排除，因为其参数传入的是 None。结果是一个与前一个示例完全相同的过滤器，但它是基于输入的可用性组合而成的。

你可能已经注意到，这个版本的 getVacationPipeline 已经有点庞大，并且包含大量重复代码。作为最后一步，可以将重复代码提取到一个单独的函数中。这一步相当高级，但将使未来添加新过滤器变得容易得多。

![](img/1a8325e3442402ea66a50047eacf6e46_274_0.png)

```
> let getVacationPipeline nightlifeMin sizeMin densityMax searchName =
    let getFilter filter some =
        match some with
        | Some (v) -> List.filter (filter v)
        | None -> id
    >> getFilter (fun nlMax x -> x.Nightlife >= nlMax) nightlifeMin
    >> getFilter (fun sMax x -> x.Pop / x.Density >= sMax) sizeMin
    >> getFilter (fun dMin x -> x.Density <= dMin) densityMax
    >> getFilter (fun sName x -> x.Name.Contains(sName)) searchName;
```

代码片段 GetVacationPipelineRefactored.fs

```
val getVacationPipeline :
int option ->
int option ->
int option ->
string option -> (VacationLocation list -> VacationLocation list)
```

在此示例中，所有重复代码都已重构为一个名为 getFilter 的函数。该函数接受一个带有两个参数的过滤函数和一个选项类型。传递给每个过滤函数的新参数是一个占位符，如果选项类型存在，其值将被填入其中。你可以在 getFilter 内部看到这一步，表现为 (filter v)。在缺失的值被填入后，过滤函数作为参数传递给 List.filter。与之前的每个示例一样，部分组合的 List.filter 被返回，并通过函数组合运算符与其邻居组合。

虽然简洁且可用，但此示例绝非 F# 能达到的极限。你可以想象将一组可能的过滤器表示为一个列表，将它们对应的可选输入表示为另一个列表。这些列表可以使用前向组合运算符和类似于 getFilter 的函数进行折叠。然而，这只是许多可能方向中的一个。当函数只是另一种数据类型时，可能性几乎是无限的。

### 摘要

将函数视为数据的能力，结合 F# 强大的数据操作构造库，赋予你一种可以构建非常强大的数据操作程序的语言，同时这些程序也简短且易于阅读。这是 F# 的核心优势之一。要发挥这一优势，你首先需要很好地理解组合和管道操作。接下来，花些时间尝试各种列表操作函数。很快，你就会获得足够的直觉来构建组合辅助函数，甚至可能是你自己的数据结构。关键在于实践。

# 第四部分

## 应用

- 第 18 章：C#
- 第 19 章：数据库
- 第 20 章：XML
- 第 21 章：ASP.NET MVC
- 第 22 章：Silverlight
- 第 23 章：服务

## 18

## C#

### 本章内容

- 从 F# 调用 C# 库
- 探索 C# 库的复杂性
- 从 C# 调用 F# 库
- 为 C# 使用构建 F# 库
- 避免常见陷阱

虽然 F# 本身肯定很有用，但如果它无法利用用 C# 等其他语言编写的程序，那么它对于通用用途来说将远不如它可能达到的那样实用。而且 C# 程序也能从使用新的 F# 程序中获益良多。本章解释了这两种语言如何互操作，并提供了一些使互操作更加容易的技巧。

### 概述

F# 作为一门引人注目的函数式语言，最重要的原因之一是它在 .NET 平台上的软件开发人员中拥有最广泛的应用前景。它并非唯一的函数式语言，因为它不仅可以利用 .NET 框架，还有许多其他语言——包括 Clojure 和 Scheme 的实现。使 F# 与众不同的不仅是它作为 Visual Studio 一部分被“包含在盒子里”，还有由此带来的下游影响，即它将可供更广泛的开发人员群体使用，从而带来更广泛的技能可用性，有助于建立一个人才基础，使组织更有可能考虑使用该语言。

当然，如果这些更趋于规避风险的组织无法在其 F# 程序中利用现有的 C# 投资，那么这一切都不可能实现。虽然生活在一个“理想程序员世界”里会很不错，在那里人们可以挑选和选择自己要编程的旧代码库



to, 现实是，如果一种语言无法建立在已经完成的工作之上，它就永远不会获得显著的使用。

## 从 F# 调用 C# 库

鉴于 .NET 平台上编写的大量代码是用 C# 编写的，如果不在某个时点调用 C# 代码，几乎不可能编写出有意义的 F# 程序。本节涵盖简单情况，更有趣的是，一些从 F# 方面难以处理的更复杂情况。

## 简单方法调用场景

绝大多数 F# 到 C# 的集成场景都是直观的。请考虑下面这个有些平凡的 C# 类：

```
namespace CSharpLibrary
{
    public class CSharpLibraryUsedWithFSharp
    {
        public int SomeMutableProperty { get; set; }
        public int AnotherMutableProperty { get; set; }

        public CSharpLibraryUsedWithFSharp()
        {
        }

        public bool SomeFunction(int firstParam, int secondParam)
        {
            return true;
        }
    }
}
```

如果这个类位于名为 CSharpLibrary 的项目中，该项目编译为类库，在从 F# 项目引用该库后，可以编写以下内容来调用 SomeFunction：

```
module FSharpCallingCSharp
open System
open CSharpLibrary
// typical call to C#
let newCSharpObject = new CSharpLibraryUsedWithFSharp()
let someResult = newCSharpObject.SomeFunction(42, 69)
```

在 F# 中处理 C# 对象的语义与在 C# 中处理 C# 对象并没有太大区别。C# 中的最后两行几乎看起来没有任何区别：

```
var newCSharpObject = new CSharpLibraryUsedWithFSharp();
var someResult = newCSharpObject.SomeFunction(42, 69);
```

在这个层面上，从 C# 迁移到 F# 只是将 var 替换为 let 并删除分号的简单问题。你可能会好奇，这有什么大不了的。然而，正如预期的那样，幕后还有更多内容。当尝试使用 F# 管道语法调用 C# 方法时，这一点变得尤为明显：

![](img/1a8325e3442402ea66a50047eacf6e46_279_0.png)

//this works
// alsoResult = (42, 69) |> newCSharpObject.SomeFunction
//but you can't do this stuff
let wontWork = newCSharpObject.SomeFunction 42 69
let alsoWontWork = 69 |> 42 |> newCSharpObject.SomeFunction
let neitherWillThisAttemptedCurryingExample = 69 |> newCSharpObject.SomeFunction
代码片段 FSharpCallingCSharp.fs

以管道形式来看，这更清楚的是，从 F# 角度看，带有多个参数的方法实际上是一个带有单个参数的方法，该参数以元组形式从 F# 呈现。因此，在 F# 中使用 C# 函数时，通常不会有相同的函数组合选项。请考虑以下常见的 F# 柯里化示例：

```
let someFSharpFunction a b = a + b
let curriedFunction = 42 |> someFSharpFunction
let actualResult = 69 |> curriedFunction
```

虽然前面的内容在 F# 中是一个简单的练习，但对在 C# 中定义的方法这样做，如果可能的话，大多数人也不会认为是优雅的方式。

## C# 对象构造

在 F# 中构造 C# 对象大多很简单：

```
let newCSharpObject = new CSharpLibraryUsedWithFSharp()
```

F# 中的 new 设施大多按 C# 开发者预期的方式工作。带参数的构造也采用熟悉的形式：

```
let paramsOnly = new CSharpLibraryUsedWithFSharp(11,22)
```

在 C# 3.0 中，引入了一项新功能，即对象初始化器，它允许提供（通常为）可变属性的初始属性值。F# 中的属性初始化也差不多：

```
let initializersOnly =
    new CSharpLibraryUsedWithFSharp(
        SomeMutableProperty = 55,
        AnotherMutableProperty = 56)
```

F# 方面的关键区别在于使用的是括号，而不是像 C# 中那样的花括号。如果要将显式构造函数参数与属性初始化器混合使用，显式参数应放在前面：

```
let paramsAndInitializers =
    new CSharpLibraryUsedWithFSharp(
        11,
        22,
        SomeMutableProperty = 55,
        AnotherMutableProperty = 56)
```

## F#、C# 和 null

惯用的 F# 代码尽可能避免使用 null，而是倾向于使用选项类型来表达值缺失的情况。然而，存在一些情况，你可能需要调用确实需要提供适当 C# 风格参数的 C# 代码：

```
//this works
let shouldBeTrue = String.IsNullOrEmpty(null)
//this does not work
let doesNotCompile = String.IsNullOrEmpty(None)
```

需要注意的是，在 F# 的世界里，大多数时间都应避免使用 null。当调用可能返回 null 的 C# 代码时，通常更安全的做法是检查该条件并在问题源头将其包含，如下所示：

![](img/1a8325e3442402ea66a50047eacf6e46_280_0.png)

//pretend this is your normal null spewing C# function
let someRandomStringFunctionThatMightReturnNull =
    match DateTime.Now.Day with
    | 31 -> "This is a 31st Day in a 31 Day Month, Yipee*"
    | _ -> null

//this is how you will protect against such functions in your F# code
let wontBeNull =
    match someRandomStringFunctionThatMightReturnNull with
    | null -> None
    | v -> Some(v)
代码片段 FSharpCallingCSharp.fs

在前面的示例中，someRandomStringFunctionThatMightReturnNull 代表一个典型的 C# 函数，它违反了 F# 关于避免 null 的规则。这个函数不是惯用的 F#，但有助于说明 C# 程序有时会返回给我们什么。wontBeNull 值调用该函数，但在 match 语句中进行调用，如果返回 null，则将其转换为 None，否则，如果存在这样的值，则生成带有嵌入值的 Some。在调用非 F# 库（包括 C# 程序）时，应使用此模式，这些库要么：

- a. 已知在某些情况下会返回 null
- b. 来自可能返回 null 的外部 API——或者不确定其是否会返回 null

精明的 C# 程序可能会注意到，带有简单类型的选项，例如 `Some(42)`，实际上与 C# 中的 `Nullable<int>` 相似。事实上，它们在某些方面是相似的。然而，在 F# 中，`Some(x)` 允许 x 为任何类型的对象，这使程序员不仅在表达“对象缺失”的意图时更加明确，还允许处理非对象和对象的泛型函数始终使用相同的结构来区分 `Some(T)` 和 `None`。

## F# 和 C# 期望委托的方法

调用期望委托参数的 C# 方法，虽然不难，但也不完全直观。F# 函数到 C# 特定委托签名没有自动转换。请考虑以下 C# 代码：

![](img/1a8325e3442402ea66a50047eacf6e46_281_0.png)

```csharp
public class CSharpLibraryUsedWithFSharp
{
    public int SomeMutableProperty { get; set; }
    public int AnotherMutableProperty { get; set; }

    public delegate int BinaryIntegerMathOp(int op1, int op2);

    public CSharpLibraryUsedWithFSharp()
    {
    }

    public int PerformMathOnMyProperties(BinaryIntegerMathOp op)
    {
        return op(SomeMutableProperty, AnotherMutableProperty);
    }
}
```
代码片段 CSharpLibraryUsedWithFSharp.cs

已声明一个名为 `BinaryIntegerMathOp` 的委托类型，它接受两个整数并将其转换为单个整数。方法 `PerformMathOperationOnMyProperties` 接受 `BinaryIntegerMathOp` 作为参数并返回操作结果。

以下是 C# 程序员在使用 F# 时可能首先采用的解决问题的方法：

![](img/1a8325e3442402ea66a50047eacf6e46_281_1.png)

```fsharp
let delegateExample = new CSharpLibraryUsedWithFSharp(
    SomeMutableProperty = 55,
    AnotherMutableProperty = 56)
let addNumbersAsDelegate =
    new CSharpLibraryUsedWithFSharp.BinaryIntegerMathOp(
        fun x y -> x + y)

let subNumbersAsDelegate =
    new CSharpLibraryUsedWithFSharp.BinaryIntegerMathOp(
        fun x y -> x - y)
let shouldBe11 =



delegateExample.PerformMathOnMyProperties(addNumbersAsDelegate)
let shouldBeMinusOne =
    delegateExample.PerformMathOnMyProperties(subNumbersAsDelegate)
```

代码片段 F#CallingCSharp.fs

在此示例中，声明并使用了特定的委托类型。当方法有多个重载，这些重载接受具有相同参数和返回类型的委托时，可能需要这种约定，以消除应调用哪个方法的歧义。但是，如果不是这种情况，可以使用以下更简单、更符合 F# 惯用法的语法：

```
let simplerForm
    = delegateExample.PerformMathOnMyProperties(fun x y -> x + y)
let subSimplerForm
    = delegateExample.PerformMathOnMyProperties(fun x y -> x - y)
```

## F# 和 C# 事件

在 C# 类中使用事件相当简单。请考虑以下发布事件的类：

![](img/1a8325e3442402ea66a50047eacf6e46_282_0.png)

```
public class CSharpLibraryUsedWithFSharp
{
    public delegate void BeerFinishingHandler(string nameOfBeer);
    public event BeerFinishingHandler FinishedABeer;

    public void HaveADrinkingBinge()
    {
        if (FinishedABeer != null)
        {
            FinishedABeer("Belgian Trappist");
            FinishedABeer("Three Philosophers");
            FinishedABeer("Red Hook");
            FinishedABeer("Stella");
            FinishedABeer("Another Stella");
            //as time goes by, standards get lower
            FinishedABeer("Pabst Blue Ribbon");
            FinishedABeer("Bud Light");
            //throw a type mismatch exception?
            FinishedABeer("Zima");
        }
    }
}
```

代码片段 CSharpLibraryUsedWithFSharp.cs

在 F# 中，订阅事件与在 C# 中所做的差不多，尽管语法可以说更简洁一些：

```
let eventExample = new CSharpLibraryUsedWithFSharp()
eventExample.add_FinishedABeer( fun s -> printfn "Drank a %s" s )
do eventExample.HaveADrinkingBinge()
```

订阅事件与典型的委托传递非常相似，如前面的代码通过 add_FinishedABeer 所示。当 C# 具有公共事件时，会自动生成 add_FinishedABeer 方法，这可比作 C# 中 += 事件赋值运算符所做的操作。

当然，有时您可能希望取消订阅事件。乍一看，公开的方法 remove_FinishedABeer 看起来很有希望：

```
//won't remove the event, since it is a different function instance
eventExample.remove_FinishedABeer( fun s -> printfn "Drank a %s" s )
```

当然，问题在于 remove 方法需要知道要移除什么，因为给定事件可能有多个订阅者。前面的代码不会引发异常，但因为 fun s -> printfn "Drank a %s" s 被转换为与最初传递给 add_FinishedABeer 方法的委托不同的实例，所以它什么也不做，因为通过传递简单的 F# 函数创建的新委托找不到。

要移除订阅，我们必须保留传递用于处理事件的原始委托的引用：

![](img/1a8325e3442402ea66a50047eacf6e46_283_0.png)

```
let anotherEventExample = new CSharpLibraryUsedWithFSharp()
let handleMyBeer = new CSharpLibraryUsedWithFSharp.BeerFinishingHandler(
    fun s -> printfn "Drank a %s" s )
anotherEventExample.add_FinishedABeer( handleMyBeer )
//this remove will work, since it is the same delegate instance
anotherEventExample.remove_FinishedABeer( handleMyBeer )
```

代码片段 FSharpCallingCSharp.fs

在此示例中，创建了对委托的显式引用。之所以有效，是因为 remove 使用委托的引用相等性来指示要移除哪个委托。remove 中使用的实例必须与相应的 add 中使用的实例相同，移除才能真正生效。

## F# 到 C# 总结

虽然大多数情况下从 F# 调用 C# 很简单，但在某些情况下，C# 概念如何转换为可能希望利用该功能的 F# 代码并不完全清楚。这在传递函数、委托、处理事件以及处理 null 等非主流 F# 概念的领域尤其如此。然而，当您切换到在 C# 中使用 F# 库时，事情会变得更有趣。

## 从 C# 调用 F# 库

随着组织开始采用 F#，一个非常有说服力的用例是将用 F# 编写的执行计算和数学运算的专用模块集成到现有的 C# 程序中。大部分情况下，从 C# 代码使用 F# 程序很简单。但是，可以做某些事情，使 F# 库更易于外部程序理解，无论这些程序是用 C#、其他 CLR 语言，甚至其他 F# 程序编写的。

## 调用 F# 的基础

当 C# 调用 F# 时，发生的大部分交互都与您预期的完全一样。请考虑 F# 中的以下类型定义：

```
namespace FSharpLibraryUsedWithCSharp
open System
type FSharpLibrary() =
    member this.MethodCallNoParameters() =
        42
    member this.NoParamsMakesAReadOnlyProperty =
        "I am a property result"
    member this.MethodCallWithParameters x y =
        x + y
    member this.MethodCallWithTupleFormParameters(x,y) =
        x * y
```

![](img/1a8325e3442402ea66a50047eacf6e46_284_0.png)

代码片段 FSharpCallingCSharp.fs

如前面在 F# 中定义的类型和函数所示，给定的 F# 类型可以定义成员的各种方式。从 C# 方面来看，对 MethodCallNoParameters 的调用如下所示：

```
var someFSharpObject = new FSharpLibrary();
var simpleFunction = someFSharpObject.MethodCallNoParameters();
```

最重要的是，如果所需的签名是零参数方法，而不是属性，则应在 F# 中的成员名称后加上一组空括号。如果没有括号，该成员将采用只读属性的形式：

```
var withoutParmsIAmAProperty = someFSharpObject.NoParamsMakesAReadOnlyProperty;
```

调用带有参数的成员，无论这些参数在 F# 中是以元组形式定义的，都像在 C# 中像正常参数一样操作：

```
var withParameters = someFSharpObject.MethodCallWithParameters(1, 2);
var withParametersTupleForm =
    someFSharpObject.MethodCallWithTupleFormParameters(1, 2);
```

值得注意的是，尽管在 F# 程序内部，元组形式会被传递给 MethodCallWithTupleFormParameters，但从 C# 程序这样做是行不通的：

```
//worth mentioning that this does not *not* compile
var passingAsTupleAsParameters =
    someFSharpObject.
    .MethodCallWithTupleFormParameters(new Tuple<int, int>(1, 2));
```

## C# 程序中的 F# 元组

虽然不建议在外部 API 中将元组用作外部返回值，但如果从 F# 函数向 C# 程序返回元组，它将采用 .NET 4.0 中新元组类型的形式。请考虑前一节中定义的类型上的以下 F# 成员：

```
member this.MemberThatReturnsATuple() =
    ("Aaron", "Erickson", 37, new DateTime(2010, 3, 1))
```

从 C# 程序员的角度来看，此成员将返回类型为 Tuple<string, string, int, DateTime> 的对象。

```
var someTuple = someSharpObject.MemberThatReturnsATuple();
    var firstValue = someTuple.Item1;
    var secondValue = someTuple.Item2;
    var thirdValue = someTuple.Item3;
    var lastValue = someTuple.Item4;
```

元组非常有用，但从 C# 程序的角度来看，它们不够描述性，尤其是在使用它们的上下文之外，因为 Item1、2、3 等项的名称并不能真正描述太多内容。

## 从 C# 处理 F# 记录

F# 记录通常作为包含只读属性的容器传递给 C#。请考虑在 F# 中定义的以下简单记录类型，以及 FSharpLibrary 中返回记录实例的成员：

```
type PersonRecord = (FirstName:string;LastName:string;Age:int)
```

```
type FSharpLibrary() =
    member this.MemberReturnsARecord() =
        (FirstName="Aaron";LastName="Erickson";Age=37)
```

这是 F# 程序向 C# 程序返回信息的常见方式。尤其是考虑到 F# 处理对象的情况不那么常见，因此，某种会被视为不良实践、备受诟病的“贫血领域”对象，在通过 F# API 等集成界面移动信息时，完全没问题。

从 C# 的角度来看，这段代码并不寻常：

```
var someRecord = someSharpObject.MemberReturnsARecord();
    var firstName = someRecord.FirstName;
    var lastName = someRecord.LastName;
    var age = someRecord.Age;
```

记录类型中的每个属性都按预期工作。如我们所料，F# 对象的属性是不可变的，就像在 F# 那一侧一样。

从 C# 创建 F# 记录也很简单：

```
//creation of a record (notice the generated ctor)
var aPerson = new PersonRecord("Matthew", "Erickson", 8);
```

值得注意的是，当 F# 编译记录时，它会生成适当的构造函数，用于对记录中的不可变值进行初始填充。以这种方式使用的记录并非不好



things to pass through an API seam, especially for things that would take the role in C# of a data transfer object.

## 将函数传递给 F# 函数

As understood from previous chapters where function composition is discussed, it is common for F# programs to accept functions as parameters. Consider the following F# member:

```
member this.MemberThatTakesAFunction a b func =
    func a b
```

This member is a simplistic member that applies func to a and b. Simple enough in F#, but this kind of thing becomes painful to use from C#:

```
//<calling a member that takes a function as a parameter
var uglyFunc = FuncConvert.ToFSharpFunc<int, FSharpFunc<int, int>>(
    a => FuncConvert.ToFSharpFunc<int, int>(b => a + b)
);
var operation = someFSharpObject.MemberThatTakesAFunction(2, 2, uglyFunc);
```

In the preceding example, few would disagree that the preceding uglyFunc, is misnamed. Not only does it require a reference to FSharp.Core to make the code at all (almost always a bad sign), but it also forces construction of the function in an unintuitive manner. Although it does reveal how the F# composes functions, there is no simple mapping from a more intuitive Func<int, int, int> you would use in C# to the int->int->int that F# is expecting. As a result, it forces the programmer to go through the F# mechanics of composition in C#, and as a result, writing a lot of unidiomatic and confusing C# code in the process.

A better way to allow C# to pass functions to F# code is to use the Func<> or Action<> types, as appropriate:

```
member this.IsBetterForCSharpInterop(a,b,func:Func<int,int,int>) =
    func.Invoke(a, b)
```

which can be called from C# and other .NET languages more idiomatically:

```
var betterResult =
    someFSharpObject.IsBetterForCSharpInterop(2, 2, (a, b) => a + b);
```

As a general rule, you should use natural F# functions when operating with other F# code, but when designing an API that will likely be called from other CLR languages, use Func<> or Action<> with those outside APIs.

## 从 C# 处理 F# 判别联合

Discriminated unions, from the standpoint of the C# programmer, have the appearance of Enums, but do not quite match up with them. As a result of this, it is not terribly common for F# programmers to expose discriminated unions in APIs. However, if an API returns such a discriminated union, it is helpful to have a sense of what will happen. Consider the following:

```
type CoolColors = Green | Blue | Purple
type FSharpLibrary() =
    member this.ReturnADiscriminatedUnion() =
        Blue
```

The preceding code is simple F# code that returns CoolColors.Blue, which is part of the CoolColors discriminated union. The following is perfectly good C# code that utilizes this:

```
var shouldBeBlue = someSharpObject.ReturnADiscriminatedUnion();
var shouldBeTrue = shouldBeBlue == CoolColors.Blue;
```

As can be seen, it is almost like working with an enumeration. However, unlike an enumeration, there is no ability to use the discriminated union in a switch statement, or do anything nearly as powerful as an F# match construct. One of the reasons discriminated unions are not recommended for use in APIs is that they tend to cause a number of ugly constructs in languages that are not suited for using them, such as:

![](img/1a8325e3442402ea66a50047eacf6e46_287_0.png)

```
if (shouldBeBlue == CoolColors.Blue)
{
    // do blue stuff
}
else if (shouldBeBlue == CoolColors.Green)
{
    // do green stuff
}
else if (shouldBeBlue == CoolColors.Plaid)
{
    // do crazy stuff
}
```

Code snippet CSharpLibraryUsedWithFSharp.cs

The preceding example is exactly the kind of C# code that most programmers want to get away from, especially given that anything that is making a decision like that in C# code based on a discriminated union could probably do so with much more clarity inside the F# library. Although it may be necessary in a case where you deal with third-party libraries, it is generally better to deal with discriminated unions in the world of F# rather than in C#.

## 从 C# 使用 F# 选项类型

F# option types are another one of those cases that may sometimes leak outside of the F# world but probably should remain in the F# world at least until there is a clean mapping in the CLR from F# to the rest of the CLR languages. Consider an API written in F# containing something like the following that uses an option int as a return value:

```
member this.ReturnAnOption() =
    if DateTime.Now.Hour = 6 then
        Some(6)
    else
        None
```

The poor C# user who uses this API is going to need to not only reference FSharp.Core (which has the type definition for options), but will also need to do something like the following to convert the option into a more appropriate type for C#:

```
//getting back an option
var mightHaveSomething = someFSharpObject.ReturnAnOption();
var someNullable =
    mightHaveSomething == FSharpOption<int>.None
    ? new int()
    : mightHaveSomething.Value;
```

Of course, there are some key differences between Nullable and F# options. Nullable applies only to structs, whereas FSharpOption applies to any kind of object. The F# programming is also more explicit in that it can differentiate between a null object and None — though truth be told, in practice, most of the time null and None have the same semantic meaning from the perspective of the C# programmer.

## 编写 F# API 的经验法则

In this chapter so far, various means of dealing with what C# programmers might call “F# oddities” have been covered. Over time, it is likely that many of these concepts from F# that are not easily expressed in the CLR will find their way in, much like Tuple<> has become a core part of the .NET framework. However, until something is in that core, it is far safer to write APIs that conform to things that map easily to other languages as they are currently defined.

To help write APIs that will interoperate nicely with other languages, consider the following rules of thumb:

- Avoid using `Tuple` as return types from APIs. Even though the concepts are supported in C# and other CLR languages in .NET 4.0, code that works with Tuple<> is often hard to read outside the context where the Tuple is defined.

- Avoid `FSharpOption` unless you are confident your API consumer can take a dependency on FSharp.Core. The FSharpOption<> type is, arguably, a better Nullable than a Nullable, something that can help C# programmers move away from using null as a sentinel value meaning None. However, the drawback of forcing the direct dependency to FSharp.Core is an important consideration, as is the complexity of dealing with a legacy codebase where Nullable and FSharpOption might end up getting mixed together, creating even more confusion than you started with.

- Record types are all good — use them at will. F# Record types allow a programmer to do in one line of F# code what often takes many lines of C#, expressing the concept of an immutable holder of data (that is, for transfer between systems) very cleanly.

- Avoid use of discriminated unions in public APIs. These are great for internal F# code, but to C# code, the language constructs for dealing with them in a way idiomatic to good C# simply are not present.

- Do not use F# native functions as parameter types in public APIs. Prefer Func<> and Action<> over native F# functions in APIs that pass functions around, as there is a great deal of pain involved for languages other than F# to create proper F# functional constructs.

- Use each language for its purpose. For the same reason C# is likely better than F# for expressing hardcore OO concepts, F# is better than C# for doing things like functional composition. Within those areas of strength, it is best to stick with the language at hand. Don't try to use F# to compose functions written in C#, and don't try to use F# in some elaborate C# inheritance chain. In an API where one interoperates with the other, select concepts that are cleanly expressed in both languages when working over the seam.

## 总结

There are great reasons for being a polyglot — that is, proficient in multiple languages in a manner that allows the programmer to use each language where it is best suited. Many enterprise solutions have aspects that are best expressed in functions, such as business intelligence and complex calculations, where other aspects are best expressed in objects. By knowing not only how to use both languages, but also how to use them together, the .NET programmer is well suited to not only get the best of both worlds, but also to do so in a way that does not make both F# and C# code bases difficult to maintain.





## 数据库

## 本章内容

- 实现基本的 CRUD 操作
- 理解 ORM 与 F# 的交互方式
- 创建自己的映射层
- 实现 DDL 功能

几乎没有哪个有趣的应用程序不以某种方式使用数据。如果我们要用 F# 编写有趣的程序，那么在某个时刻，很可能会涉及数据库。本章解释了如何使用 F# 访问数据库，并介绍了一个用于在 F# 中处理数据的示例框架。

## 概述

F# 的核心优势之一是处理大量数据并对其进行有趣的操作。F# 早期的大多数示例都围绕诸如 Xbox 360 TrueSkill 计算等内容（http://blogs.technet.com/app/archive/2008/06/16/trueskill-in-f.aspx）。该案例涉及从 Xbox 360 主机玩家那里收集大量信息，并利用这些信息生成排名，以便在多人游戏中进行更智能的玩家匹配，这是 F# 发挥优势的典型用例。这些情况——大量原始输入信息可通过复杂算法处理以产生商业价值——非常适合 F# 语言。

你可能会开始注意到，F# 的一些声明式属性与用于数据库交互的主要语言（即结构化查询语言 SQL）的声明式特性之间存在相似之处。例如，SQL 中的 select 构造与 F# 中的 seq.map 构造非常相似。同样可以将 where 的概念映射到 Seq.filter，以及基于 Seq 的各种其他构造（此处无意双关）。仔细审视，F# 作为一种函数式语言，理想地拥有你使用 SQL 所能做的一切功能，并额外拥有可以轻松在 .NET 框架上利用的优势。它允许将处理数据的代码（使用 F#）与检索数据的代码（使用 SQL）分开。

本章将演示使用 F# 处理数据的各种方式。它涵盖使用核心 ADO.NET 库的基础知识、引入 ORM 时会发生什么，然后探索一些更适合 F# 的数据处理方式。

## 使用 ADO.NET 检索数据

如果没有首先获取一些数据，你几乎无法做任何事情。幸运的是，在 .NET 框架上有多种方式可以检索数据。然而，最基本的方法就是直接使用 ADO.NET 原语来完成此任务。假设存在以下内容：

- Microsoft SQL Server 2008 的本地实例
- 集成安全性，当前用户对本地服务器具有管理访问权限
- 名为 DemoData 的本地数据库

## 创建数据库连接

在上述假设下，可以使用以下代码创建数据库连接：

```
module RawADOExample
open System.Data
open System.Data.SqlClient
//raw ADO example
let readPeople =
    use connection =
        new SqlConnection(
            "Server=localhost;Integrated security=SSPI;database=DemoData")
```

大多数熟悉其他 .NET 语言的人会发现上述代码行与在 C# 中完成相同任务的类似代码行并无太大区别。当然，需要注意的是，与许多使用外部资源并实现 IDisposable 以释放这些资源的对象一样，在实例化它们时使用 use 绑定非常重要。这类似于在 C# 中将代码放入 using 块中。

创建到其他数据源的连接，关键在于查找支持 IDbConnection 接口的其他具体类；如果你偏好使用非 MS SQL Server 的数据源，则有大量可选方案。

## 读取数据

当然，仅靠连接本身无法做太多事情。执行查询需要一个保存查询的命令对象。查询本身是 SQL 代码，在本示例中，可以以字符串形式使用：

```
module RawAdoExample
open System.Data
open System.Data.SqlClient
//raw ADO example
let readPeople =
    use connection = new SqlConnection(
        "Server=localhost;Integrated security=SSPI;database=DemoData")
    use command = new SqlCommand("select firstname, lastname from person", connection)
```

同样，这与你用任何其他 .NET 语言编写的用于访问数据库的代码并无太大区别。然而，目前还没有做任何真正有趣的事情。如果想要检索实际数据，则需要执行命令。如果假设 person 表的 firstname 和 lastname 列可以作为字符串读取（即 varchar、char 或类似类型），则可以使用以下记录类型作为容器：

```
type Person = { Id:int; FirstName:string; LastName:string }
```

下一步是实际运行查询，获取结果，并填充 Person 记录列表：

```
module RawAdoExample
open System.Data
open System.Data.SqlClient
type Person = { Id:int; FirstName:string; LastName:string }
//raw ADO example
let readPeople =
    use connection =
        new SqlConnection("Server=localhost;Integrated security=SSPI;database=DemoData")
    connection.Open()
    use command = new SqlCommand("select firstname, lastname from person", connection)
    use rawResult = command.ExecuteReader()
    let people = seq {
        while rawResult.Read() do
            yield {
                Id = rawResult.["FirstName"] :> int;
                FirstName = rawResult.["FirstName"] :> string;
                LastName = rawResult.["LastName"] :> string
            }
    }
    people |> Seq.toList
```

对于熟悉 ADO.NET 工作原理的人来说，这是一个熟悉的模式。会调用 command.ExecuteReader()，它提供一个 SqlDataReader，通过该读取器可以访问数据。在示例中，对旧的 while-Read()-next 循环进行了 F# 风格的处理。在此情况下，结果被编译为一个序列表达式，该表达式指定如何遍历循环并将结果读入 Person 记录中。需要注意的是，与所有序列定义一样，目前实际上还没有发生任何事情——这段代码仅指定如何读取序列。直到下一行 people |> Seq.toList 才会实际读取它，该行遍历 people 序列并实例化一个实际的 Person 记录列表。

## 筛选数据

虽然一次性对给定表中所有记录的选择结果执行 Seq.filter 操作看起来很简单，但此类操作仅适用于非常小的数据集，无法扩展。因此，在处理较大的数据库时，将在数据源处让数据库承担部分筛选工作的需求会凸显出来。当然，这正是数据库最擅长的事情，不让数据库协助查询数据工作将是非常愚蠢的。

在本示例中，假设目标是根据数据库中的 FirstName 列实现对人员的查询。此类代码需要向查询中添加一个参数对象，以指定要查询的名字：

```
let retrievePeopleNamed firstName =
    use connection =
        new SqlConnection("Server=localhost;Integrated security=SSPI;database=DemoData")
    connection.Open()
    use command =
        new SqlCommand("select firstname, lastname from person where firstname = @firstname",connection)
    let parameter = new SqlParameter("@firstName",firstName)
    do command.Parameters.Add(parameter) |> ignore
    let rawResult = command.ExecuteReader()
    let people =
        while rawResult.Read() do
            yield (
                Id = rawResult.["FirstName"] :> int;
                FirstName = rawResult.["FirstName"] :> string;
                LastName = rawResult.["LastName"] :> string
            )
    people |> Seq.toList
```

代码片段 RawADOExample.fs

第一个关键区别是在用于构建命令的字符串中包含 @firstname 文本：

```
use command =
    new SqlCommand("select firstname, lastname from person where firstname = @firstname",connection)
```





@firstname 字面量是参数将要放置的占位符。使用参数的这种方法很重要，因为如果没有它们，SQL 注入漏洞几乎总会被引入：

```
use command = new SqlCommand("select firstname, lastname from person where firstname = ' + firstname, connection)
```

如果用户决定耍聪明，提交一个为 '; drop database 的 firstName，想象可能会出现一些严重问题，这绝非危言耸听！

当查询和占位符到位后，可以添加参数：

```
let parameter = new SqlParameter("firstName",firstname)
do command.Parameters.Add parameter |> ignore
```

## 插入、更新和删除

使用相同的命令和参数概念，下一步是实现其他三个主要数据库操作。以下代码演示了如何在绝大多数数据库中执行这些操作：

![](img/1a8325e3442402ea66a50047eacf6e46_294_0.png)

```
let doCreateUpdateDelete() =
    use connection =
        new SqlConnection("Server=localhost;Integrated security=SSPI;database=DemoData")
        connection.Open()

    //create
    use createCommand =
        new SqlCommand("insert into person (firstname,lastname) values (@firstname,@lastname)", connection)
    let firstNameParameterCreate = new SqlParameter("@FirstName", "Aaron")
    let lastNameParameterCreate = new SqlParameter("@LastName", "Erickson")
    do createCommand.Parameters.Add firstNameParameterCreate |> ignore
    do createCommand.Parameters.Add lastNameParameterCreate |> ignore
    do createCommand.ExecuteNonQuery() |> ignore

    //update
    use updateCommand =
        new SqlCommand("update person set firstname=@firstname, lastname=@lastname where id=@id", connection)
    let firstNameParameterUpdate = new SqlParameter("@FirstName", "Not")
    let lastNameParameterUpdate = new SqlParameter("@LastName", "Sure")
    let idParameterUpdate = new SqlParameter("@id", 42)
    do updateCommand.Parameters.Add firstNameParameterUpdate |> ignore
    do updateCommand.Parameters.Add lastNameParameterUpdate |> ignore
    do updateCommand.Parameters.Add idParameterUpdate |> ignore
    do updateCommand.ExecuteNonQuery() |> ignore

    //delete
    use deleteCommand = new SqlCommand("delete person where id=@id", connection)
    let idParameterDelete = new SqlParameter("@id", 42)
    do deleteCommand.Parameters.Add idParameterDelete |> ignore
    do deleteCommand.ExecuteNonQuery() |> ignore
```

读取示例与这些示例之间的唯一区别在于使用 .ExecuteNonQuery()，这是使用 ADO.NET 执行不从数据库返回记录的操作的标准方法。除此之外，将参数插入标准 SQL 查询的完全相同的技术适用。

然而，在任何语言中使用原生 ADO.NET（包括 F#）一个引人注目的地方是，完成本质上非常简单的任务所需的代码量非常大。当人们考虑到 Microsoft TrueSkill 系统的整个代码库大约只有 100 行 F# 代码时，用 15 行代码来完成三个简单的操作似乎过于繁琐。幸运的是，有基于 ADO.NET 构建的框架来帮助处理这种复杂性。

## F# 与对象关系映射

对于对原生 ADO.NET 的冗长感到沮丧的人来说，寻求缓解的第一个地方可能是外面许多对象/关系映射层，例如 NHibernate 或 Microsoft Entity Framework。尽管在 Ted Neward 的著名文章《计算机科学的越南战争》（http://blogs.tedneward.com/2006/06/26/The-Vietnam+Of+Computer+Science.aspx）中得出了普遍结论，但在许多情况下，ORM 对于许多类型的问题都是一个很好的解决方案。

你需要记住 ORM 中的 'O' 代表什么——即它期望对象。当然，对象往往具有一种通常被假定为可变的状态。此外，大多数 ORM 要求属性为虚拟属性，以便可以重写其实现来执行诸如惰性加载之类的操作。

以下是本章前面示例中 Person 记录的典型实现，如果你打算将其与 NHibernate 一起使用：

![](img/1a8325e3442402ea66a50047eacf6e46_295_0.png)

```
type NHPerson() = class
    let mutable _id : int = 0
    let mutable _firstName : string = ""
    let mutable _lastName : string = ""

abstract Id : int with get, set
default x.Id with get() = _id and set(v) = _id <- v

abstract FirstName : string with get, set
default x.FirstName with get() = _firstName and set(v) = _firstName <- v

abstract LastName : string with get, set
default x.LastName with get() = _lastName and set(v) = _lastName <- v
end
```

代码片段 NHibernateExample.fs

Entity Framework v4（支持 POCO 对象的第一个版本）的情况也非常相似，唯一的重要区别是不需要为不会被惰性加载的属性进行抽象声明。几乎所有 ORM 都有一种或另一种“特殊操作”，需要对对象执行这些操作才能与 ORM 配合工作。

无论哪种情况都存在问题。大多数 ORM 系统依赖于可变性。ORM 系统用于对象构建的内部机制通常类似于：

- 1. 创建对象，通常通过无参数构造函数。
- 2. 根据配置文件映射设置属性——或者也许是一种类似 FluentNhibernate 的基于流畅约定的映射。
- 3. 使用动态代理机制，拦截对惰性加载属性的访问，提交额外查询以加载所述属性。

如前所述，F# 程序通常避免可变性。如果允许可变性的唯一原因是为了支持 ORM，则尤其如此。如果我们考虑 F# 的原因之一是要摆脱可变性，那么为了让 ORM 工作而引入它实际上是一步倒退。一般来说，除非有外部定义的要求必须使用 ORM，否则我们建议软件开发人员避免在 F# 中使用 ORM 技术。

## 介绍 F# Active Record (FAR)

F# Active Record (FAR) 是我创立的一个开源项目，它使得可以获得类似 ORM 的功能，但采用的是“约定优于配置”的方式，同时拥抱一种更符合 F# 惯用法的方法。

FAR 的理念是使从数据库行到 F# 记录的映射变得极其简单，同时保持函数式编程风格。它并非设计用于涵盖我们可能想要与数据库进行的所有操作。事实上，它倾向于简单性，省略边缘情况功能，以使包含的功能非常强大且可预测。

## 读取数据

例如，请考虑以下 Person 记录定义：

```
type Person = {Id:int;FirstName:string;LastName:string;Age:int}
```

填充 Person 对象序列的代码应该类似于这样：

```
use context = new ForSqlContext ("SomeConnectionString")
let people = context.SequenceFrom<Person> ()
```

在这种情况下，people 现在是一个 seq<Person>，后续 F# 代码可以对其进行操作。假设目标数据库中有一个与 Person 类型名称匹配的表名，并且该表中有与 Id、FirstName、LastName 和 Age 记录属性对应的列。只要类型名称与表名匹配、属性名称与列名匹配的约定成立，这种方法就有效。虽然这显然不能在所有情况下都适用，但在大量情况下它是适用的。正是在这些可以维持约定的情况下，这种方法可以导致系统中映射代码数量的急剧下降。

有关“约定优于配置”的更多信息，请参见 http://en.wikipedia.org/wiki/Convention_over_configuration。

在 Person 表行数较少的情况下，这种方法效果特别好。对小集进行过滤，只需将带有适当谓词的 Seq.filter 应用于以下结果即可。

谓词是一个返回 true 或 false 的函数。在此上下文中，过滤谓词需要以我们要过滤的类型的一个参数开头，并解析为布尔值：

```
let me = people |> Seq.filter (fun p -> p.FirstName = "Aaron" )
```

然而，这不是一种可扩展的方法。如果 people 更像是美国社会保障数据库中的人员列表，而不是小公司的员工列表，那么将该序列从数据库加载到内存中进行分析并不是最具可扩展性的方法。

## 查询数据

为了不必将所有记录加载到内存中，需要一种方法可以轻松地告诉系统，谓词（即指定 p -> p.FirstName = "Aaron" 的部分）应该在数据库中分析。使用 FAR，执行此操作的技术如下：

```
use context = new ForSqlContext ("SomeConnectionString")
let me = context.SequenceFrom<Person>( <@ fun p -> p.FirstName = "Aaron" @> )
```

与前一个版本相比，请注意两个关键区别。第一个是谓词被传递给了上下文对象的 SequenceFrom 方法。该方法的目的是分析传入的谓词，将该谓词转换为将用于数据库管理系统查询的适当原始 SQL 代码，并以类似于无参数且仅返回所有内容的 SequenceFrom 版本的方式检索结果。

另一个关键区别是谓词被引用了（使用 <@ @> 语法）。在此情况下，引用谓词是必要的，因为 SequenceFrom 方法需要分析谓词以对其求值，并生成最终将针对数据库运行的数据库查询。请记住，引用的关键原因之一是“以其他方式”执行代码。在这种情况下，希望针对数据执行谓词。为了实现这一点，谓词必须转换为在查询发生位置有用的形式，而查询发生的位置恰好是在数据库中，而不是在 F# 中。

## 添加数据

在数据库中创建新记录几乎和读取它们一样简单：

```
type Person = {Id:int;FirstName:string;LastName:string;Age:int}
type Cat = {PetName:string;Color:string;IsCute:bool;IsMean:bool}
```

```
[<Test>]
```

```
static member TestReadPeopleAndPets =
```

```
use context = new ForSqlContext ("SomeConnectionString")
do context.Create (Id=1;FirstName="Aaron";LastName="Erickson";Age=37) |> ignore
do context.Create (Id=2;FirstName="Erin";LastName="Erickson";Age=34) |> ignore
do context.Create (Id=3;FirstName="Adriana";LastName="Erickson";Age=13) |> ignore
do context.Create (Id=4;FirstName="Matthew";LastName="Erickson";Age=8) |> ignore
```




let people =
    context.SequenceFrom<Person>( <@ fun p -> p.LastName = "Erickson" @> )
    |> Seq.toArray

Assert.AreEqual(people.Length, 4)

do context.Create {PetName="Puppy Cat";Color="Ginger";IsCute=true;IsMean=false}
|> ignore
do context.Create {PetName="Dmitry";Color="Blue-Gray";IsCute=true;IsMean=true}
|> ignore

let theCats =
    context.SequenceFrom<Cat>() |> Seq.toArray

Assert.AreEqual(theCats.Length, 2)

代码片段 DALTestDriver.fs

在此示例中，Person 和 Cat 类型使用简单的 F# 记录类型声明。使用为读取数据而创建的 ForDataContext，Create 方法可用于向数据库添加行。

Create 方法是泛型的，因为它可以检测传递给它的记录类型，并使用该记录的类型来确定应将记录插入到哪个表。Create 方法返回受影响的行数，在大多数创建行的操作中，该数值通常应为 1。在前面的示例中，由于结果不需要用于后续处理，因此它被简单地传递给 ignore，然后添加下一条记录。

## 更新数据

与 create 类似，Update 使用基于约定的极简方法：

```
do context.Update {Id=3;FirstName="Adriana";LastName="Erickson";Age=13} |> ignore
```

Update 使用一种约定：以 Id 结尾的第一个属性被视为数据库用途的标识，更新将基于该标识进行。它大致可翻译为以下 SQL 代码：

```
update person set firstname='Adriana', lastname='Erickson', age=13 where id=3
```

如果数据库中的 Id 列是 personid 而不是简单的 id，只要 personid 是记录中以 id 结尾的第一个字段，以下代码也可正常工作：

```
do context.Update {PersonId=3;FirstName="Adriana";LastName="Erickson";Age=13}
|> ignore
```

## 删除数据

如您所料，删除操作也没有偏离我们的简单公式：

```
do context.Delete {Id=4;FirstName="Matthew";LastName="Erickson";Age=8} |> ignore
```

前面的代码指定了一个查询，在此示例中大致可翻译为：

```
delete from person where id=4
```

从技术角度看，删除操作只需要 Id 字段。但是，由于记录类型定义了表，且记录不允许其他字段为空值，因此示例中指定了记录的其余部分。

## 不支持的功能

该库能够保持简单的原因之一是它明确是无状态的。没有变更跟踪，没有 attach/detach 的概念，也没有假装该库除了充当 F# 记录类型的生产者或消费者之外还是什么。其他会使更传统的 ORM 系统变得复杂的事物，例如配置文件、映射和需要继承的基类，也被避免，以支持简单性和工作方式的可预测性。

## 即将推出

撰写本文时，有些功能尚未实现，但预计在出版时会完成。对存储过程、内部连接以及更广泛的谓词类型的支持正在开发中。可在 http://github.com/ericksao/FAR 上关注本项目的进展。

## FAR 的工作原理

成为一名优秀软件开发人员的原则之一是至少要对库的工作原理有一定程度的了解。因此，本节探讨了 FAR 库的内部机制。

## 依赖项

为了分解查询，将使用 .NET 反射以及 Microsoft.FSharp.Quotations 的各种元素。同时，将使用 System.Data.SqlClient 以便创建适当的连接和命令。尽管未来版本可能会通过从解析问题中提取数据库特定问题来重构此部分，但目前假设目标数据库是 Microsoft SQL Server：

```
module FSharpActiveRecord
open System
open System.Reflection
open System.Data.SqlClient
open Microsoft.FSharp.Quotations
open Microsoft.FSharp.Quotations.DerivedPatterns
```

## 实用程序

接下来的两个例程为创建库中各种特定方法将使用的典型 ADO.NET 原语提供了封装：

```
let MakeConnection connectionString =
    new SqlConnection(connectionString)

let MakeCommand commandText connection =
    new SqlCommand(commandText, connection)
```

这些函数为系统中需要连接的各种例程提供了一种方式，至少在方法本身中不必依赖 System.Data.SqlClient 的具体细节。

下一个例程是一个重要的实用程序，它允许您获取字符串序列并返回逗号分隔的列表：

![](img/1a8325e3442402ea66a50047eacf6e46_300_0.png)

```
// ConvertToCommaSeparatedString courtesy of Mark Needham, ThoughtWorks
let ConvertToCommaSeparatedString (value:seq<string>) =
    let rec convert (innerVal:list<string>) acc =
        match innerVal with
        | [] -> acc
        | hd::[] -> convert [] (acc + hd)
        | hd::tl -> convert tl (acc + hd + ", ")
    convert (Seq.toList value) ""
```

代码片段 FSharpDAL.fs

在生成 SQL 时，经常需要生成列名和参数等内容的逗号分隔列表。由于列表末尾不应有逗号，因此在生成列表时需要区分最后一项和其他项。这个例程非常适合此需求。

如果需要生成大量 SQL，接下来需要的东西是将原始 F# 类型转换为反映其 SQL 对应项的字符串：

![](img/1a8325e3442402ea66a50047eacf6e46_300_1.png)

```
let FSharpTypeToSqlType fSharpType size =
    match fSharpType, size with
    | t, Some(s) when t = typeof<string> -> sprintf "varchar(%i)" s
    | t, _ when t = typeof<string> -> "varchar(255)"
    | t, _ when t = typeof<int> -> "int"
    | t, _ when t = typeof<bool> -> "bit"
    | t, _ when t = typeof<DateTime> -> "datetime"
    | t, _ when t = typeof<char> -> "bit"
    | _ -> raise (new NotSupportedException())
```

代码片段 FSharpDAL.fs

此例程接受一个类型（作为 .NET Type 对象）和一个作为 int 选项的大小。根据类型和大小的组合，它生成 SQL 类型签名。这种类型的例程在需要从 .NET 类型驱动 SQL 类型的情况下特别有用，例如在数据库中创建表时。

## 表创建

这对于基于记录类型创建表的情况特别有用：

```
let private CreateTable tableName columns connectionString =
    let columnList =
        columns
        |> Seq.map (fun name, colType, size ->
            sprintf "%s %s" name (FSharpTypeToSqlType colType size))
        |> String.concat " , "
    let CreateTable = sprintf "create table %s (%s)" tableName columnList
    use connection = connectionString |> SqlConnection
    use createCommand = MakeCommand CreateTable connection
    do connection.Open() |> ignore
    do createCommand.ExecuteNonQuery() |> ignore

let CreateTableFor<'a> connectionString =
    let tableName = typeof<'a>.Name
    let columnSpecSelector = (p:PropertyInfo) -> (p.Name, p.PropertyType, None)
    let columnSpecs = typeof<'a>.GetProperties() |> Seq.map columnSpecSelector
    do CreateTable tableName columnSpecs connectionString
```

![](img/1a8325e3442402ea66a50047eacf6e46_301_0.png)

代码片段 FSharpDAL.fs

CreateTableFor 是一个泛型函数，它接受一个将用作创建表模板的记录类型和一个用于连接实际数据库的连接字符串。使用 .NET 反射，它使用 Seq.map 创建一组 (type * name * size) 元组（columnSpecs）。它将 tableName（来自泛型类型）、columnSpecs 和连接字符串传递给私有 CreateTable 方法，该方法负责将内容转换为可针对数据库执行的 SQL create table 脚本。

得益于已有的某些实用函数，生成 SQL 的工作变得容易。创建脚本中的列表部分（通常采用 sometype somesize, anothername anothertype anothersize 等形式）通过将元组映射到 FSharpToSqlType 并使用 sprintf 进行格式化来处理。

接下来，格式化 SQL 的其余部分，将表和 columnList 组合在一起，然后执行典型的 ADO.NET 工作，创建运行实际查询所需的连接和命令。

FAR 库包含许多类似 CreateTable 的例程，可简化数据库创建、销毁以及其他类似任务，这些任务在集成测试的设置和拆卸中尤其重要。有关这些例程的更多详细信息，请参阅本书的示例代码或 FAR 库网站。



## 查询处理

这个库真正有用的部分是将惯用的 F# 代码转换为 SQL。但是，要使其工作，需要以下内容：

```
let makeSimpleSelect table fields =
    let commaSeparatedFields = fields |> ConvertToCommaSeparatedString
    sprintf "select %s from %s" commaSeparatedFields table
```

这个第一个例程接受一个表名和一个表示数据库字段的 seq<string>。然后它生成一个我们通常用于单个表的典型 SQL 查询。例如，传入 Person 和 [FirstName,LastName] 将生成：

select firstname,lastname from person

这是一个不错的开头，但如果你希望能够随记录类型一起传递更复杂的谓词，还需要做更多工作。更复杂的查询需要解析表达式并构建表示它的树结构，以便将其转换为 SQL。首先以判别联合的形式定义以下树结构：

```
type ParseNode =
    | EqualNode of Type list * Expr list
    | AndNode of ParseNode option * ParseNode option
    | OrNode of ParseNode option * ParseNode option
    //Other nodes as needed
```

前面的示例是可表示解析树的简化版本。它将以等式测试作为树中的终端节点，这些节点可以与 and 和 or 的各种组合结合。例如 p.FirstName = "Aaron" and (p.LastName = "Erickson" or p.LastName="Burr") 可能如下所示：

![](img/1a8325e3442402ea66a50047eacf6e46_302_0.png)

两个例程将使用此树。一个需要获取 F# 引用的谓词并生成树；另一个将递归遍历树以生成等效的 SQL 代码。

## 生成解析树

首先声明一个上下文，我们将从中运行包含连接对象的查询：

```
type forDataContext =
    val connection : SqlConnection
    new(connectionString) = { connection = connectionString |> MakeConnection }
    with
    interface IDisposable with
    member disposable.Dispose() =
        disposable.connection.Close()
```

在此类型中，创建了依赖于此共享上下文的成员。第一个是生成解析树的例程：

```
static member private ParseCriteria<'a> (criteria:Expr<'a -> bool>) =
    let rec predicateParser expr =
        match expr with
        | SpecificCall <@ (=) @> (optionExpr, types, exprs) -> Some(EqualNode(types, exprs))
        | SpecificCall <@ (&&) @> (optionExpr, types, exprs) -> Some(AndNode(predicateParser exprs.[0], predicateParser exprs.[1]))
        | SpecificCall <@ (||) @> (optionExpr, types, exprs) -> Some(OrNode(predicateParser exprs.[0], predicateParser exprs.[1]))
        | Patterns.IfThenElse (left, middle, right) ->
            match middle with
            | Patterns.Call(optionExpr, types, exprs) -> Some(AndNode(predicateParser left, predicateParser middle))
            | Patterns.Value(value, valueType) -> Some(OrNode(predicateParser left, predicateParser right))
            | _ -> None
        | _ -> None
```

使用 ParseCriteria 的总体目标是获取引用的谓词并生成一个 SQL 字符串和一系列有序参数，这些参数将应用于该字符串以执行查询。包含 Microsoft.FSharp.Quotations 和 Microsoft.FSharp.Quotations.DerivedPatterns 命名空间使此解析变得简单得多。大部分工作由递归的 predicateParser 例程完成，它递归遍历提供的谓词，将表达式树映射为我们可以更轻松使用的内容。

SpecificCall 是一个活动模式，用于将给定的引用表达式（例如 <@ (=) @>）与树中包含的内容进行匹配。在 F# 中，这对于 EqualNode 类型效果很好，匹配时它会发出一个 EqualNode，其中包含可用于生成等式 SQL 表达式的一对表达式和类型。

SpecificCall 的其他实例在人们预期它们会工作的某些情况下起作用，如果存在，它们将发出相应的 AndNode 或 OrNode。AndNode 和 OrNode 都接受两个参数，分别用于左侧和右侧，这些参数将通过对提供的表达式树的相应左侧和右侧进行递归调用 predicateParser 来提供。

当然，还有一种特殊情况，即有时会对树应用优化。如果出于某种原因，引用的 and 或 or 被转换为谓词中的 IfThenElse 调用，则也需要处理这些情况。IfThenElse 是另一个可用于匹配该情况的活动模式。And 和 Or 都会以可识别的方式转换为 IfThenElse。如果 IfThenElse 中的中间节点是 Call，则可以推断它是从 (&&) 转换而来，并相应地处理。如果它是 Value，则可以推断它是从 (||) 转换而来。

所有这些的结果是，只要表达式符合规则，我们就能从中更清晰地生成 SQL，如下所示：

![](img/1a8325e3442402ea66a50047eacf6e46_304_0.png)

```
let paramEnumerator =
    let paramNames = 1
    |> Seq.unfold (fun i -> Some(i+1,i))
    |> Seq.map (fun i -> sprintf "param%i" i)
    paramNames.GetEnumerator()

let nextParam() =
    paramEnumerator.MoveNext() |> ignore
    paramEnumerator.Current

let paramList = new System.Collections.Generic.List<string * obj>()

let rec queryString (treeNode:ParseNode option) =
    match treeNode with
    | Some(node) ->
        match node with
        | EqualNode (left,right) ->
            match (right.[0],right.[1]) with
            | (Patterns.PropertyGet (option,property,someList),
               Patterns.Value(value,ValueType)) ->
                let p = nextParam()
                paramList.Add (p, option.GetPropertyValue(property.Name, p))
                sprintf "%s = @%s" property.Name p
            | _ -> raise (InvalidOperationException())
        | AndNode (left,right) ->
            sprintf "(%s and %s)" (queryString left) (queryString right)
        | OrNode (left,right) ->
            sprintf "(%s or %s)" (queryString left) (queryString right)
    | None -> "*"
```

这里需要做几件事。第一步是生成将转换为整体 SQL 查询末尾 where 子句的 SQL。下一步是生成一组参数对象，这些对象将与 ADO.NET 命令对象一起用于串联查询参数。

为了创建参数列表，需要使用一个可添加项并保存参数名称和值的可变列表结构。还需要一个生成唯一参数名称的东西。这些参数需要在解析过程中按需生成。paramEnumerator 是一个实用程序，可用于作为查询中保证唯一的参数的某种分发器。nextParam() 函数执行此生成器，由 queryString 在执行工作时使用。然后 paramList 用于在 queryString 工作时累积这些参数。

queryString 的真正工作是处理各种节点情况，要么仅生成 SQL（EqualNode 的情况），要么——在 AndNode 或 OrNode 的情况下——获取递归 queryString 调用的结果并将结果组合在一起，形成适当的语法。

所有这些都汇总在 ParseCriteria 的完整实现中：

![](img/1a8325e3442402ea66a50047eacf6e46_305_0.png)

// 获取谓词
// 生成由以下内容组成的元组：
// 参数化 SQL * 参数
static member private ParseCriteria<'a> (criteria:Expr<'a -> bool>) =

```
let rec predicateParser expr =
    match expr with
    | SpecificCall <@ (=) @> (optionExpr, types, exprs) -> Some(EqualNode(types, exprs))
    | SpecificCall <@ (&&) @> (optionExpr, types, exprs) -> Some(AndNode(predicateParser exprs.[0], predicateParser exprs.[1]))
    | SpecificCall <@ (||) @> (optionExpr, types, exprs) -> Some(OrNode(predicateParser exprs.[0], predicateParser exprs.[1]))
    | Patterns.IfThenElse (left, middle, right) ->
        match middle with
        | Patterns.Call(optionExpr, types, exprs) -> Some(AndNode(predicateParser left, predicateParser middle))
        | Patterns.Value(value, valueType) -> Some(OrNode(predicateParser left, predicateParser right))
        | _ -> None
    | _ -> None
```

```
let parsedResult =
    match criteria with
    | Patterns.Lambda(var, lambda) -> predicateParser lambda
    | _ -> None
```

```
let paramEnumerator =
    let paramNames = 1
    |> Seq.unfold (fun i -> Some(i+1,i))
    |> Seq.map (fun i -> sprintf "param%i" i)
    paramNames.GetEnumerator()
```

```
let nextParam() =
    paramEnumerator.MoveNext() |> ignore
    paramEnumerator.Current
```

```
let paramList = new System.Collections.Generic.List<string * obj>()
```

```
let rec queryString (treeNode:ParseNode option) =
    match treeNode with
    | Some(node) ->
        match node with
        | EqualNode (left,right) ->
            match (right.[0],right.[1]) with
            | (Patterns.PropertyGet (option, property, someList),
               Patterns.Value(value, valueType)) ->
                let p = nextParam()
                paramList.Add (p, option.GetPropertyValue(property.Name, p))
                sprintf "%s = @%s" property.Name p
            | _ -> raise (InvalidOperationException())
        | AndNode (left,right) ->
            sprintf "(%s and %s)" (queryString left) (queryString right)
        | OrNode (left,right) ->
            sprintf "(%s or %s)" (queryString left) (queryString right)
    | None -> "*"



-> sprintf "%s%s" (queryString left) (queryString right)
| None -> "**"

queryString parsedResult, paramlist.ToArray()

代码片段 FSharpDAL.fs

```
member private context.OpenConnectionIfNeeded() =
    if (context.connection.State <> Data.ConnectionState.Open)
        then context.connection.Open()

// core routine that takes sql + parameters and yields readers that
// eventually get composed into records we want to work with
member private context.DoQuery query (rawParameters:array<string * #obj>) =
    use command = MakeCommandQuery context.connection
    do rawParameters.
        |> Array.map fun r -> new SqlParameter(fst r,snd r )
        |> Array.iter (fun p -> command.Parameters.Add p |> ignore )
    do context.OpenConnectionIfNeeded()
    let reader = command.ExecuteReader()
    seq { while reader.Read() do yield reader }

member private context.DoCommand command (rawParameters:array<string * #obj>) =
    use command = MakeCommand command context.connection
    do rawParameters.
        |> Array.map fun r -> new SqlParameter(fst r,snd r )
        |> Array.iter (fun p -> command.Parameters.Add p |> ignore )
    do context.OpenConnectionIfNeeded()
    command.ExecuteNonQuery()
```

代码片段 FSharpDAL.fs

这些方法使用与执行原始 ADO 以创建和使用连接及命令时相似的技术。唯一的区别是它们以更通用的方式这样做。有了这些实用方法后，下一步是实现查询接口：

```
// core routine that composes and executes the query
member private context.SequenceFrom<'a>
    (whereClause:string, parameters:array<string * #obj>) =
    let tableName = typeof<'a>.Name
    let memberNameSelector = (m:MemberInfo) = m.Name
    let propertyInfos = typeof<'a>.GetProperties() |> Seq.map memberNameSelector
    let query = makeQuery<'a> tableName propertyInfos
        whereClause
    let creator = Reflection.FSharpValue.PreComputeRecordConstructor(
        typeof<'a>, BindingFlags.Public)
    let data = context.DoQuery query parameters
    let keys = Seq.map (fun k) -> reader.[k] ) |> Seq.toArray
    data |> Seq.map(
fun r -> creator(readObjectsFromReaderByField r propertyNames) :?> 'a )
//Performs queries where you have (for now) simple object.Property = someValue
member context.SequenceFrom<'a> (criteria:Expr<'a -> bool>) =
    let queryAndParams = criteria |> ForDataContext.ParseCriteria
    context.SequenceFrom<'a> (
        (sprintf "where %s" (fst queryAndParams)),(snd queryAndParams))
```

公共版本获取带引号的谓词 *条件*，生成 SQL 查询和参数集，并调用私有的 `SequenceFrom`，它期望以字符串形式提供 *where* 子句，以及将用作参数的参数名和对象元组数组。

在 `SequenceFrom` 的私有重载中，将构建查询的其余部分。F# 反射用于构建一种机制（*创建者*，如前示例所示），用于根据从 `SqlDataReader` 返回的结果创建 F# 记录。

设置好创建者后，下一步是调用 `context.DoQuery`，它会产生一个 `DataReader`，在迭代时会遍历记录。返回的是一个序列迭代器，它将 `SqlDataReader` 的每个状态转换为相应的记录类型。值得注意的是，之所以返回 `seq<'a>`，是有原因的。库的用户可以选择只获取前五个元素，这样做会使用 MS SQL Server 的内置只向前游标功能，以避免为了仅获取前五个元素而通过网络传输整行集。

总而言之，为了方便想要读取所有记录的人，添加了此重载：

```
//simple case where we are getting all the rows from a table
member context.SequenceFrom<'a>() =
    context.SequenceFrom<'a>(String.Empty,Array.empty)
```

## 其他 CRUD 操作的实现

幸运的是，其他操作实现起来要简单得多。以 create 为例：

```
member context.Create someObject =
    let tableName = someObject.GetType().Name
    let columnsAndValues =
        someObject.GetType().GetProperties() |> Seq.map(
            fun p -> (p.Name,p.GetValue(someObject,Array.empty)))
    let columnsValuePair =
        columnsAndValues
        |> Seq.map(fun pair -> fst pair)
        |> Convert.ToCommaSeparatedString
    let convertToValueParameterBucket columnsValuePair =
        columnsValuePair
        |> Seq.map(fun pair -> sprintf "%s" (fst pair))
        |> Convert.ToCommaSeparatedString
    let query =
        sprintf "insert into %s(%s) values (%s)"
            tableName
            (columnsAndValues |> columnNames)
            (columnsAndValues |> convertToValueParameterBucket)
    let parameters = columnsAndValues |> Seq.toArray
    context.DoCommand query parameters
```

对于无需分析解析树的非查询操作，常见模式是对泛型进行一些反射，以符合约定的方式从提供的记录中读取值，构造 SQL 命令并执行它。delete 和 update 的实现仅在生成的 SQL 上有所不同；其余几乎全部相同。

## F# Active Record 的用例

FAR 作为一个库，旨在提供一个简单、极简且具有说明性的实现，涵盖 F# 应用程序可能访问数据的大量（但并非详尽）场景。它以这种方式实现，使库能够独立于领域，避免继承或任何其他使记录能与 FAR 配合使用的特殊“东西”。如果你有一个记录，并且有一个与之匹配的表和列，FAR 就可以工作。

### 总结

在本章中，我们介绍了 F# 程序与数据交互的方式，特别是符合 F# 开发者习惯的方式。你可以选择使用原始 ADO.NET、使用 F# Active Record，或使用更面向对象的框架之一。在所有这些方式中，重要的是要尽量减少编写的样板代码量，以便你可以专注于处理数据，而不仅仅是收集数据。

## 20

## XML

### 本章内容

- 让 F# 与 XML 协同工作
- 在 F# 中使用 LINQ to XML
- 了解 F# 与 DOM 如何协同工作
- 应用主动模式进行 XML 解析

XML 对大多数软件开发人员来说都是生活的一部分，无论使用何种语言。它无处不在，从仅包含少量设置的配置文件，到美国国家海洋和大气管理局以 XML 格式提供的海量天气数据存储。尽管历史将评判拥有所有这些 XML 是否是个好主意，但事实是它就在那里。无论喜欢还是讨厌，开发人员都必须处理它。

在本章中，你将学习如何在 F# 中使用 .NET 框架 `System.Xml` 命名空间中提供的 XML 处理工具。本章介绍了简化大多数 XML 处理任务的技术。特别关注演示如何使用 XPath 和主动模式等工具来简化处理和转换 XML 的任务。

### 概览

归根结底，大多数处理 XML 的事物都会执行以下操作：

- 读取 XML，通常将其存储为某种语言表示形式
- 查询 XML，通常再次提取其部分内容为某种语言表示形式
- 处理 XML，有时生成更多 XML 或产生某些副作用
- 持久化 XML，以便其他程序可以参与处理 XML 的乐趣

有关构成 XML 语法和规范套件的各种 W3C 标准的更多详细信息，我们推荐 W3C 网站。

### F# 与 LINQ to XML

在读取和处理 XML 的各种方式中，.NET 3.5 引入的 LINQ to XML 可能是在 F# 中查询和处理 XML 最简单的方式。

### 读取

想象编写一个从互联网读取天气预报并向用户展示平均预期温度的应用程序。当使用 Yahoo 开发者 API 中的天气服务读取天气报告时，必须从 Yahoo API URL http://weather.yahooapis.com/forecastrss?w=2484280 请求响应。该调用产生的请求如下：

```
<?xml version="1.0" encoding="UTF-8" standalone="yes" ?>
<rss version="2.0" xmlns:yweather="http://xml.weather.yahoo.com/ns/rss/1.0"
xmlns:geo="http://www.w3.org/2003/01/geo/wgs84_pos#">
<channel>
<title>Yahoo Weather - Romeoville, IL</title>
<link>http://us.rd.yahoo.com/dailynews/rss/weather/Romeoville__IL/</link>
<http://weather.yahoo.com/forecast/USIL1019_f.html</link>
<description>Yahoo Weather for Romeoville, IL</description>
<language>en-us</language>
<lastBuildDate>Sun, 20 Dec 2009 4:44 pm CST</lastBuildDate>
<ttl>60</ttl>
<yweather:location city="Romeoville" region="IL" country="United States"/>
<yweather:units temperature="F" distance="mi" pressure="in" speed="mph"/>
<yweather:wind chill="27" direction="0" speed="0"/>
<yweather:atmosphere humidity="83" visibility="5" pressure="30.07" rising="1" />
<yweather:astronomy sunrise="7:15 am" sunset="4:24 pm"/>

<title>Yahoo Weather</title>
<width>142</width>
<height>18</height>
<link>http://weather.yahoo.com/</link>
<url>http://l.yimg.com/a/i/us/nws/th/main_142b.gif</url>
</image>
<title>Conditions for Romeoville, IL at 4:44 pm CST</title>
<geo:lat>41.64</geo:lat>
<geo:long>-88.08</geo:long>
<link>http://us.rd.yahoo.com/dailynews/rss/weather/Romeoville__IL/</link>
```




```
http://weather.yahoo.com/forecast/USIL1019_f.html<link>
<pubDate>Sun, 20 Dec 2009 4:44 pm CST</pubDate>
<yweather:condition text="Cloudy" code="26" temp="27" date="Sun, 20 Dec 2009
4:44 pm CST" />
</description><![CDATA[
<img src="http://l.yimg.com/a/i/us/we/52/26.gif"/><br />
<br>Current Conditions:<br />
Cloudy, 27 F<BR />
<BR />Forecast:<br /><BR />
Sun - Light Snow Early: High: 29 Low: 23<br />
Mon - Light Snow Early: High: 25 Low:<br />
<br />
<a href="http://us.rd.yahoo.com/dailynews/rss/weather/Romeoville__IL/
http://weather.yahoo.com/forecast/USIL1019_f.html">Full Forecast at Yahoo!
Weather</a></BR></BR>
[provided by <a href="http://www.weather.com">The Weather Channel</a>)]<br/>
]]></description>
<pubDate>Sun" date="20 Dec 2009" low="23" high="29"
text="Light Snow Early" code="14" />
<yweather:forecast day="Mon" date="21 Dec 2009" low="25" high="28"
text="Cloudy" code="26" />
<guid isPermaLink="false">USIL1019_2009_12_20_16_44_CST</guid>
</item>
</channel>
</rss>
```

虽然手动阅读整个请求并解析它可能是一个有趣的练习，但使用 F# 的 LINQ to XML 为我们提供了一种更简单的方法来完成此任务。首先，从 LINQ to XML 将 URL 的结果读入 XDocument：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
```

当你拥有有效的 XDocument 引用时，开始读取 XML 最简单的方法就是检查元素并对其进行一些操作：

```
let readTheElements =
    weatherXml.Elements()
    |> Seq.iter ( fun e -> do printfn "%s" e.Value )
```

前面的函数获取文档根级别的所有元素（在此示例中，为顶层 RSS 源中的单个元素），并将其输出到标准输出（在此示例中为控制台）。这不仅包括文档顶层的元素，还包括所有层级的元素。元素序列被传递给 Seq.iter，它将该函数应用于序列中的每个 XElement。应用于每个元素的函数获取该元素，将其打印到屏幕上，并返回 unit。

当然，以这种方式针对 XML 进行查询时，经常会出现关于元素顺序的问题。在前面的示例中，顺序与任务无关，因此未指定。话虽如此，由于 XML 的顺序通常由生成 XML 的网站的实现特定因素控制，因此依赖文档中的隐式顺序通常不是个好主意。如果我们想控制处理顺序，首选方法是获取 Elements() 返回的序列，并使用适当的显式排序函数通过 Seq.orderBy 处理结果。

当然，我们当然可以通过仅仅读取 XML 并以某种方式对其进行处理来完成许多有趣的工作，但 LINQ to XML 的真正威力在于其查询能力。事实上，如果你只是读取 XML 并使用 `for` 循环和 `if` 语句自行编写查询，那么你并未真正利用 F# 或 LINQ to XML 的威力来使代码更具可读性和效率。

## 查询

LINQ-to-XML 的构建目的就是使查询 XML 文档的代码更具可读性。回顾之前访问包含即将发布的天气预报的 URL 并将其解析为 XML 文档以供进一步使用的简短 F# 代码片段：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
```

前面的语句创建了一个 weatherXml 函数，该函数返回表示伊利诺伊州 Romeoville 天气预报的 XDocument。XDocument 是大多数 LINQ-to-XML 操作的根，并具有从各种不同来源创建 XDocument 实例的工厂方法：

| 方法 | 用途 |
|---|---|
| XDocument.Load | 基于 URL、TextReader、XmlReader 或流创建 XDocument。 |
| XDocument.Parse | 基于 XML 内容字符串创建 XDocument。 |

生成的 XDocument 提供了可用于进一步查询的基础。例如，要生成本地命名空间中元素名称为 forecast 的所有元素序列，我们对 XDocument 的后代 XElements 应用筛选器，使用 Seq.filter 高阶函数：

![](img/1a8325e3442402ea66a50047eacf6e46_312_0.png)

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
let forecasts =
    weatherXml.Descendants()
    |> Seq.filter (fun e -> e.Name.LocalName = "forecast" )
```

weatherXml 返回的对象上的 Descendants() 方法返回给定元素下方的所有 XElement 序列。在 XDocument 上调用时，该序列表示特定 XDocument 中的所有 XElement。

如果我们接下来假设要查找所有 forecast 元素的所有属性，这可以通过再管道化两行代码轻松完成：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
let allForecastAttributes =
    weatherXml.Descendants()
    |> Seq.filter ( fun(e) -> e.Name.LocalName = "forecast" )
    |> Seq.collect ( fun(e) -> e.Attributes() )
```

Seq.map 从每个元素收集属性，其结果是一个序列的序列，包含各个 forecast 元素的所有属性。思考该行结果的一个好方法是想象一系列属性堆，每个堆都与其来源元素相关。下一行 Seq.concat 将所有属性放入单个属性序列中，将所有单独的“堆”堆叠成一个属性堆栈。

从此，我们可能只关心与预报中的低温或高温相关的属性。要收集这些属性，我们添加以下内容：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
let allHighAndLowAttributes =
    weatherXml.Descendants()
    |> Seq.filter ( fun(e) -> e.Name.LocalName = "forecast" )
    |> Seq.collect ( fun(e) -> e.Attributes() )
    |> Seq.filter ( fun(a) -> a.Name.LocalName = "high" ||
    a.Name.LocalName = "low" )
```

allHighAndLowAttributes 函数返回一个 XAttribute 对象序列，即名为 "high" 和 "Low" 的属性，用于计算 Yahoo 天气服务提供的所有预报的预期平均温度。从此，如果我们想计算平均值，只需将值从字符串转换为 double，然后计算平均值即可：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
let averageForecastTemp =
    weatherXml.Descendants()
    |> Seq.filter ( fun(e) -> e.Name.LocalName = "forecast" )
    |> Seq.collect ( fun(e) -> e.Attributes() )
    |> Seq.filter ( fun(a) -> a.Name.LocalName = "high" ||
    a.Name.LocalName = "low" )
    |> Seq.map ( fun(a) -> a.Value |> Double.Parse )
    |> Seq.average
```

此处添加了两条语句。首先，`Seq.map` 语句获取每个属性的 `Value` 属性并将其解析为 double。出于清晰起见，这里假设属性值为数字；我们也可以使用 `Double.TryParse` 来筛选掉任何非数值属性。

添加的第二条语句将生成的 double 值取平均，使用 `Seq.average`。

当然，这段代码的可读性和可重用性还有很大提升空间，因此对函数进行更恰当的命名并移除 URI 中的魔法数字，快速重构后的代码如下：

```
let getYahooWeather id =
    let weatherXml =
        sprintf "http://weather.yahooapis.com/forecasts?w=%d" id |>
        XDocument.Load
    let byForecastElements (e:XElement) =
        e.Name.LocalName = "forecast"
    let elementToAttributes (e:XElement) =
        e.Attributes()
    let eHighTemp =
        a.High.[0]
    let eLowTemp =
        a.Low.[0]
    let attributeLocalName = "high" |> a.Name.LocalName = "Low"
    let attributeValueToDouble (a:XAttribute) =
        a.Value |> Double.Parse
    let averageForecastTemp =
        weatherXml.Descendants()
        |> Seq.filter byForecastElements
        |> Seq.collect elementToAttributes
        |> Seq.filter byHighAndLowAttributes
        |> Seq.map attributeValueToDouble
        |> Seq.average
    averageForecastTemp
let avgRomeovilleTmp = 2484280 |> getYahooWeather
printfn "Avg Forecast Temp for Romeoville, IL is %g" avgRomeovilleTmp
Code snippet XmlDemo.fs
```

虽然最后这一步并未为查询增加太多功能，但它确实使查询的操作更易于理解。它还提供了一种手段，或许可以利用构建此查询所用的部分来组合其他查询。

## 处理

当然，仅从某个来源获取预报并重新发布并不十分有用。许多处理 XML 的应用程序希望以某种方式处理 XML，以给原始文档增加价值。

在此用例中，目标是获取伊利诺伊州 Romeoville 的天气信息，并添加一些关于此类“度假胜地”的有用信息。让我们再次编写一个函数，根据地点的 Yahoo “Where on Earth ID”创建天气 XDocument：



let getYahooWeather id =
    sprintf "http://weather.yahooapis.com/forecastrss?w=%d" id |>
    XDocument.Load

要添加信息，我们需要创建一个表示社区信息的 XElement：

```
let makeCommunityInfoElement (s:string) =
    new XElement(XName.Get("communityInfo"),s)
```

关于此语句值得注意的是，如果 s 未被限制为 string，XElement 构造函数将无法确定调用哪个构造函数重载。这是因为有两个构造函数，它们的第一个参数都是 XName，并与第二个参数组合。

有了这些工具，所需要的只是一个函数，用于在文档中合适的位置插入 XElement。如果希望在所有单独的预报元素之后插入一个元素，请编写以下内容：

![](img/1a8325e3442402ea66a50047eacf6e46_315_0.png)

```
let insertCommunityInfo (doc:XDocument) (commInfo:XElement) =
    let last sequence =
        Seq.skip (sequence |> Seq.length - 1 )
        Seq.head
    let lastForecast =
        doc.Descendants()
        |> Seq.filter (fun(e) -> e.Name.LocalName = "forecast")
        |> last
    do commInfo |> lastForecast.AddAfterSelf
```

代码片段 XmlDemo.fs

很快就会发现，seq<'a> 上没有 last 方法，因此需要自行编写一个。这样做的方法是使用 Seq.skip 跳过到倒数第二个项目，传入基于 Seq.length - 1 的长度，然后取结果单项序列的 Seq.head。

编写出可行的 last 实现后，我们可以通过 document.Descendants() 获取所有元素，按 forecast 筛选，然后使用 last 获取最后一个项目，从而更轻松地获取最后一个预报。

有了 lastForecast，下一步是获取 communityInfo XElement 并将其传递给 AddAfterSelf 方法。在此情况下，使用 do 语法可以更明确地指定后续内容将产生副作用。虽然我们可以通过将 AddAfterSelf 的结果传递给 ignore 来达到相同的效果，但使用 do 语法更明确地向代码读者表明，我们正在做一件会产生副作用的事情，即通过添加元素来更改 XML 结构。

接下来，使用以下内容将所有内容整合在一起：

```
let townDoc = 2484280 |> getYahooWeather
let townInfo =
    "Fine Bedroom Community with Two Sushi Bars" |>
    makeCommunityInfoElement
do insertCommunityInfo townDoc townInfo
```

这里的代码只是获取一个要操作的 XDocument，获取一个要添加到树中的 XElement，然后使用 insertCommunityInfo 将新的 XElement 附加到 XDocument。同样，do 语句用于指示我们预期该行会产生副作用。

这只是你可以用来处理 XML 的众多示例之一。还可以调用以下方法，以提供处理 XML 树的各种方式。

| 方法 | 用途 |
|---|---|
| Add | 将指定内容作为子项添加 |
| AddAfterSelf | 将指定内容立即添加到此节点之后 |
| AddAnnotation | 将对象添加到注释列表 |
| AddBeforeSelf | 将指定内容立即添加到此节点之前 |
| AddFirst | 将指定内容作为第一个子项添加 |
| Remove | 从此节点的父级中删除此节点 |
| RemoveAll | 删除所有节点和属性 |
| RemoveAnnotations | 删除所有注释 |
| RemoveAttributes | 删除所有属性 |
| RemoveNodes | 删除所有节点 |
| ReplaceAll | 使用指定内容替换此元素的子节点和属性 |
| ReplaceAttributes | 使用指定内容替换此元素的属性 |
| ReplaceNodes | 使用指定内容替换子节点 |
| ReplaceWith | 使用指定内容替换此节点 |
| SetAttributeValue | 设置属性的值，添加属性，或删除属性 |
| SetElementValue | 设置子元素的值，添加子元素，或删除子元素 |
| SetValue | 设置此元素的值 |

http://msdn.microsoft.com/
当然，关于带有副作用的编程的标准警告适用于使用这些方法更改 XML 文档的任何代码。将这些方法与 async 工作流或任何其他技术（如可能以不同顺序执行操作的 PLinq）一起使用，可能会导致难以重现的错误。

## 写作

在 .NET 框架中，编写 XML 使用类似的技术，几乎所有技术都涉及使用 `XmlWriter` 类执行 XML 序列化的方法。给定名为 `townDoc` 的 `XDocument`，将 XML 文件写出的最简单方法就是执行以下操作：

```
let writeToXml (doc:XDocument) (file:string) =
    use xmlWriter = file |> XmlWriter.Create
    do doc.WriteTo xmlWriter
do writeToXml townDoc "yourOutput.xml"
```

运行此代码将 `townDoc` 的内容序列化到当前目录中的 `yourOutput.xml` 副本，如果文件已存在则会覆盖它。这里一个特别重要的步骤是将 `use` 绑定与 `xmlWriter` 一起使用，以便在 `writeToXml` 完成时关闭 `xmlWriter` 对象，从而刷新底层流缓冲区。

> 请注意，这些示例都不关心异常处理。因为这些示例对任何抛出的异常（例如我们想要写入的文件被锁定）都无能为力，所以假设异常将由调用栈中更上层的内容来处理。

### 将 XML 写入内存或其他基于流的资源

经常需要将内容序列化到文件以外的目标。以下代码将文档序列化到 `MemoryStream`：

![](img/1a8325e3442402ea66a50047eacf6e46_317_0.png)

```
let writeToMemory (doc:XDocument) =
    use stream = new MemoryStream()
    use xmlWriter = stream |> XmlWriter.Create
    do doc.WriteTo xmlWriter
    //do something with the memory stream
do writeToMemory townDoc
```

代码片段 XmlDemo.fs

在前面的内存写入示例中，我们可以创建一个 `stream`（请注意再次使用 use 绑定，使用 `stream` 创建 `XmlWriter`，并将相同的 `WriteTo` 方法与生成的 `XmlWriter` 一起使用。与将 XML 写入文件相比，这里的唯一区别是我们显式创建要写入的流类型。大多数其他类型的 XML 输出将以类似的方式工作。

### F# 和 XML DOM

F# 同样轻松地支持 XML DOM，当然也支持任何其他用于处理 XML 内容的基于 .NET 的 API。尽管 LINQ-to-XML 当然很方便，但许多开发人员（或他们的经理！）更倾向于继续使用 DOM，因为 XML DOM 作为 W3C 标准的地位。

> 请注意，从技术上讲，Microsoft 的 DOM 实现并不 100% 符合 W3C DOM 规范，因为它采用了几个 DOM API 并将其转换为更适合 C#/.NET 的形式。话虽如此，从概念上讲，它们是相同的。

## 读取

在 F# 中使用 XML DOM 读取 XML 与使用 LINQ-to-XML 的方式有些相似：

```
let getYahooWeatherDOM id =
    use xmlReader =
        sprintf "http://weather.yahooapis.com/forecastrss?w=%d" id |
        XmlReader.Create
    let xmlDoc = new XmlDocument()
    do xmlDoc.Load xmlReader
    xmlDoc
```

代码片段 XmlDemo.fs

API 之间的一个关键区别是，XmlDocument 对象本身是显式创建的，而不是像我们在 LINQ to XML 中所做的那样使用工厂方法。XmlReader 对象也是单独创建的。然后 XmlDocument 的 load 方法将 XmlReader 作为参数，填充 XmlDocument。

当然，加载 XmlDocument 对象还有其他方式，例如以下方式：

| 方法 | 用途 |
|---|---|
| XmlDocument.Load | 基于文件、TextReader、XmlReader 或流创建 XmlDocument。 |
| XmlDocument.LoadXml | 基于 XML 内容字符串创建 XmlDocument。请注意，LoadXml 不属于 DOM 标准。 |

要开始简单地从文档读取，请运行以下内容：

```
let weatherDom = 2844280 |> getYahooWeatherDOM
do weatherDom.SelectNodes("*") |> Seq.cast<XmlNode> |> Seq.iter ( fun(e) -> do printfn "%s" e.Value )
```

通过 XML DOM 读取时会出现几个复杂之处。第一个复杂之处是，XML 所涉及的不仅仅是简单的读取操作，我们将使用 XPath，这是一种用于处理 XML 的标准查询语言。XmlDocument 对象的 SelectNodes 方法将 XPath 查询作为参数。用于查找文档顶层所有元素的查询是一个简单的通配符 ("*")，如上文与 SelectNodes 一起使用所示。





处理 DOM 时的另一复杂性在于，XPath 查询的结果不支持 IEnumerable<T> 接口，而使用大多数 Seq 方法与文档交互需要该接口。如果我们想要使用 Seq 方法，任何 SelectNodes 查询的结果都必须传递给 Seq.cast<XmlNode>，它接受一个 IEnumerable 并生成一个 IEnumerable<T>。请注意，如果源集合中的任何对象不派生自 XmlNode，这将会失败；幸运的是，SelectNodes 返回的所有内容实际上都派生自 XmlNode，因此在这种情况下这不是问题。

## 查询

使用 XML DOM 进行更深入的查询需要更熟悉 XPath 语法。在之前使用 LINQ to XML 的查询示例中，解决问题需要检索文档中值为 high 和 low 的所有属性。下面是一些演示查询感兴趣属性的不同方法的查询，包括对解决问题有用的所有 high 或 low 查询：

```
let weatherDom = 2848280 |> getYahooWeatherDOM
let allAttributesInTheDocument = weatherDom.SelectNodes("/*/@*")
let allLowAttributes = weatherDom.SelectNodes("/*/@low*")
//the query we really want...
let allLowOrHighAttributes =
    weatherDom.SelectNodes("/*/@low | /*/@high*")
```

代码片段 XmlDemo.fs

这里有三个不同的查询——它们都以越来越精确的方式演示了如何找到我们要查找的属性。"/*/" 字符串告诉 XPath 递归遍历整个文档层次结构。然后 "@" 符号告诉 XPath 查找属性。在第二个查询中，我们进一步指定要查找的属性名称（在此例中为 low）。"/*/@low | /*/@high" 查询同时指定 high 和 low 属性。

回顾一下，问题标准要求检索平均温度。要再次获取平均温度，请执行以下操作：

```
let weatherDom = 2848280 |> getYahooWeatherDOM
let allLowOrHighAttributes =
    weatherDom.SelectNodes("/*/@low | /*/@high*")
let nodeValueToDouble (n:XmlNode) =
    n.Value |> Double.Parse
let averageTemp =
    allLowOrHighAttributes
    |> Seq.cast<XmlNode>
    |> Seq.map nodeValueToDouble
    |> Seq.average
```

代码片段 XmlDemo.fs

与之前仅读取元素的解决方案一样，此解决方案需要使用 Seq.cast<XmlNode> 将 XPath 查询的结果转换，以便可以对其执行进一步的 Seq 操作。转换为 XmlNode 后，下一步是将表示温度的属性字符串转换为 double（使用我们之前的 nodeValueToDouble 函数）。转换为 double 序列后，可以使用 Seq.average 计算平均值。

## 处理

XML DOM 提供了大量操作 XML 文档的方法。在之前的 LINQ-to-XML 示例中，信息被添加到了天气预报中。在 DOM 中过程类似，它从创建应添加到 DOM 的 XmlNode 开始：

```
let communityInfo = weatherDom.CreateElement("communityInfo")
do communityInfo.InnerText <- "Fine Community with Two Sushi Bars"
```

DOM 中的一个关键区别是，DOM 中元素的创建是通过你想要在其中创建元素的父文档完成的，这正是前面 weatherDom.CreateElement("communityInfo") 所做的。设置内容是单独的一行代码，其中 InnerText 属性被更改为包含我们想要的内容。

```
let insertCommunityInfoDom (doc:XmlDocument) (commInfo:XmlNode) =
    let last sequence =
        sequence
        |> Seq.skip (sequence |> Seq.length - 1)
        |> Seq.head
    let lastForecast =
        doc.SelectNodes("//*[local-name()='forecast']")
        |> Seq.cast<XmlNode>
        |> last
    do lastForecast.ParentNode.InsertAfter(commInfo, lastForecast) |>
        ignore
    do insertCommunityInfoDom weatherDom commInfo
```

![](img/1a8325e3442402ea66a50047eacf6e46_320_0.png)

插入例程的工作方式也略有不同。从 LINQ-to-XML 示例中借用了 last 的实现（参见之前的 LINQ-to-XML 部分）。不过，相似之处到此为止。获取最后一个 forecast 元素稍微复杂一些，因为需要首先将指定 forecast 元素的 XPath 查询传递给 XmlDocument。

请注意，forecast 元素实际上位于 yweather 命名空间中。在 LINQ-to-XML 示例中，查询很容易基于 element_name.LocalName，因为名称限定为 yweather 命名空间。使用 XPath 时，我们必须使用 XPath local-name() 函数来实现类似结果。我们也可以努力将命名空间附加到 SelectNodes 查询——然而，这样做需要相当多的工作，并且在这里可能没有必要。

检索天气节点后，下一步是使用 Seq.cast 将其熟悉地转换为 XmlNode 序列，然后获取最后一个元素。找到最后一个元素后，在 ParentNode 上调用 InsertAfter，无论它是什么，并将其传递给新的 XmlNode，以及将要追加的 lastForecast 节点。虽然此调用会返回 XmlNode，但因为不需要从 XmlNode 获取任何进一步内容，因此可以安全地将其传递给 ignore。

## 写入

使用 XML DOM 将 XML 写入文件或流，与 LINQ-to-XML 一样简单，甚至更简单。要保存到文件，只需调用 Save 方法，传递文件名或完全限定路径：

```
weatherDom.Save("yourOutput.xml")
```

如果要保存到流，无论是 MemoryStream 还是任何其他继承自 Stream 的对象，也要传递 Stream 对象：

```
weatherDom.Save(someStream)
```

值得注意的是，将 XML 写出很大程度上基于 .NET IO 功能，很好地确保了 XML 处理问题与有关如何持久化此类 XML 的问题相分离。这一通用功能有助于确保你编写的任何处理 XML 的代码都非常专注于 XML 处理，而不是 IO 问题。

## F#、XML 和主动模式

如果我们去除对尖括号和结构的迷恋，仔细观察一个 XML 文档，一个有趣的事情就会出现：XML 看起来非常像名称-值对、名称-值-属性三元组（其中属性本身是名称-值对的列表）、名称-值-子元素三元组（其中子元素是另一个列表），或者名称-值-属性-子元素四元组。换句话说，从某个角度来看，XML 文档基本上是嵌套在层次关系中的元组列表。

考虑到这一观点，以及主动模式（在第 6 章中详细描述）在 F# 中用于进行“数据分解”的事实，合理地期望主动模式可以帮助将 XML 树分解为 F# 可以更轻松处理的更易接受的数据结构。事实证明确实如此，但这需要与命令式程序员习惯的查询和处理方法略有不同。

让我们使用一个略有不同的 XML 模型，它比天气服务返回的 XML 稍微简单一些（可以说，更像在公司内网中飞来飞去的 XML），用于描述各种著名（和/或臭名昭著）的角色：

```
<data>
    <item>
        <person gender="male">
            <name>Ted Neward</name>
            <age>38</age>
            <languages>
                <language>English</language>
                <language>French</language>
                <language>C#</language>
                <language>Java</language>
                <language>F#</language>
                <language>Scala</language>
            </languages>
        </person>
    </item>
</data>
```

![](img/1a8325e3442402ea66a50047eacf6e46_321_0.png)

```
</item>
<item>
<person gender="male">
<name>Han Solo</name>
<age>35</age>
<languages>
<language>Imperial Standard</language>
<language>Wookiee</language>
</languages>
</person>
</item>
<item>
<person gender="male">
<name>Gaius Baltar</name>
<age>35</age>
<languages>
<language>Colonial English</language>
<language>Cylon</language>
</languages>
</person>
</item>
</data>
```

代码片段 XMLActiveExample1.xml

这里的目标是使用主动模式将此文档分解为反复出现的重复 `person` 结构，并将其转换为在 F# 程序中更易于使用的形式。

回顾主动模式的讨论，有三种基本形式的主动模式可用：单情况主动模式，它将数据从一种形式转换为另一种形式；部分情况主动模式，它有助于在数据转换失败可能或很可能时进行匹配；以及多情况主动模式，它可以获取输入数据并将其分解为一个或多个不同的数据分组。尽管前面的示例中只出现了一种结构（`person` 结构），但合理地假设其他数据结构可能、将会或确实会在文档中稍后出现。这意味着部分情况或多情况主动模式最适合从文档中提取数据；两者之间的决定将取决于 F# 程序员是否认为自己知道文档中包含的完整数据类型集合。

这不是一个可以随意丢弃的决定——XML 文档通常用于期望或希望数据中存在一定歧义的情况。然而，组织之间来回发送的大部分 XML 旨在成为嵌套在尖括号之间的封闭数据类型集合，当接收到未知 XML 文档时会抛出不可恢复的错误。如果期望或希望存在歧义，则应考虑部分情况；如果不是，则多情况主动模式成为首选武器。

仅出于教学目的，两种方法都予以考虑。

## 多情况主动模式

多情况主动模式需要一个单一函数，采用“香蕉夹”样式编写，其中包含 XML 文档可以分解为的所有可能原子。为了简便


首先，考虑一个将文档分解为 Node 和 Leaf 元素的主动模式，展示文档的基本主动结构：

```
let (|Node|Leaf|) (node : #System.Xml.XmlNode) =
    if node.HasChildNodes then
        Node (node.Name, seq { for x in node.ChildNodes -> x })
    else
        Leaf (node.InnerText)
```

由于此主动模式的参数可以是 XmlNode 或其任何子类型，因此类型描述符前加了 '#' 前缀以指示子类型可用性（如第 9 章所述）。

在模式匹配语句中使用此模式匹配规则变得相对简单，使我们能够以漂亮的缩进形式打印任何 XML 文档的内容：

```
let printXmlNode =
    let rec printXmlNode indent node =
        match node with
        | Leaf (text) ->
            printfn "%s%s" indent text
        | Node (name, nodes) ->
            printfn "%s%s" indent name
            nodes |> Seq.iter (printXmlNode (indent + " "))
    printXmlNode "" node
```

正如所料，由于树结构非常适合通过树节点进行递归下降遍历，外部 printXml 函数由一个内部递归感知函数组成以执行实际工作，在下降过程中穿插一个 'indent' 字符串（仅由空白字符组成），以输出格式良好的文本到控制台。

当然，仅将叶子和节点分解本身并无用处，更有用的是将 <person> 元素及其子元素提取为 F# 中易于使用的结构。鉴于 <person> 元素的结构相对简单，最容易想象将数据提取为元组，具体为 string * string * int * seq<string> 元组类型，表示人的性别、姓名、年龄以及他们说的语言列表。通过主动模式提取此数据将如下所示：

```
let (|Node|Leaf|Person) (node : #System.Xml.XmlNode) =
    if node.Name = "person" then
        let pGender = node.Attributes.Item("gender").Value
        let pName = node.Item("name").InnerText
        let pAge = System.Int32.Parse(node.Item("age").InnerText)
        let pLangNodes = node.Item("languages")
        let pLangs =
            seq { for l in pLangNodes.ChildNodes -> l.InnerText }
        Person (pName, pGender, pAge, pLangs)
    else if node.HasChildNodes then
        Node (node.Name, seq { for x in node.ChildNodes -> x })
    else
        Leaf (node.InnerText)
```

然后可以通过传统的模式匹配构造从 XML 中获取各个“部分”：

```
let printXml node =
    let rec printXmlIndent indent node =
        match node with
        | Person (n, g, a, ls) ->
            printfn "%sPerson: %s, %s, %d speaks %d langs" indent n g a (Seq.length ls)
        | Leaf (text) ->
            printfn "%s%s" indent text
        | Node (name, nodes) ->
            printfn "%s%s:" indent name
            nodes |> Seq.iter (printXmlIndent (indent + " "))
    printXmlIndent "" node
printXml xmlDoc
```

如果需要，可以从模式匹配和主动模式规则中删除 Leaf 子句，但 Node 子句必须保留，除非编写特定规则来匹配构成 XmlDocument 根 XmlNode 的 DocumentElement。一般来说，保留 Node 子句似乎是明智的，并配合一个强制递归下降更深入树中的匹配：

```
let (|Node|Person|) (node : #System.Xml.XmlNode) =
    if node.Name = "person" then
        let pGender = node.Attributes.Item("gender").Value
        let pName = node.Item("name").InnerText
        let pAge = Int32.Parse(node.Item("age").InnerText)
        let pLangNodes = node.Item("languages")
        let plangs =
            seq { for l in pLangNodes.ChildNodes -> l.InnerText }
        Person (pName, pGender, pAge, plangs)
    else if node.HasChildNodes then
        Node (seq { for x in node.ChildNodes -> x })
    else
        failwith ("Unexpected data: " + node.ToString())
let printXml node =
    let rec printXmlIndent indent node =
        match node with
        | Person (n, g, a, ls) ->
            printfn "%sPerson: %s is %s, %d, and speaks %d languages" indent n g a (Seq.length ls)
        | Node (name, nodes) ->
            printfn "%s%s:" indent name
            nodes |> Seq.iter (printXmlIndent (indent + " "))
    printXmlIndent "" node
printXml xmlDoc
```

通常，仅在开发和调试期间才会打印到控制台——大多数时候，将数据作为元组序列或其他强类型对象从 XML 文档中提取出来更有用。这意味着重写模式匹配本身以返回元组序列：

![](img/1a8325e3442402ea66a50047eacf6e46_325_0.png)

```
let extract node =
    let rec extract node =
        match node with
        | Person (n, g, a, ls) ->
            Seq.singleton (n, g, a, ls)
        | Node (nodes) ->
            Seq.collect (fun n -> extract n) nodes
    extract node
let results = extract xmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
```

代码片段 XMLActivePatternDemo.fs

当然，到了某个阶段，元组可能希望成为功能完备的领域对象：

![](img/1a8325e3442402ea66a50047eacf6e46_325_1.png)

```
type Person(name : string, gender : string,
             age : int, langs : seq<string>) =
    member p.Name with get() = name
    member p.Gender with get() = gender
    member p.Age with get() = age
    member p.Languages with get() = langs
    override p.ToString() =
        String.Format("Person: {0} is {1}, {2}, and speaks {3}",
                      name, gender, age.ToString(), (Seq.reduce (fun s1 s -> s1 + ", and " + s) langs))
```

代码片段 XMLActivePatternDemo.fs

发生这种情况时，主动模式规则会考虑到这一点，返回 Person 对象而不是元组：

![](img/1a8325e3442402ea66a50047eacf6e46_325_2.png)

```
let (|Node|Person|) (node : #System.Xml.XmlNode) =
    if node.Name = "person" then
        let pGender = node.Attributes.Item("gender").Value
        let pName = node.Item("name").InnerText
        let pAge = Int32.Parse(node.Item("age").InnerText)
        let pLangList = node.Item("languages")
        let pLangs =
            seq { for l in pLangList.ChildNodes -> l.InnerText }
        Person (new Person(pName, pGender, pAge, pLangs))
    else if node.HasChildNodes then
        Node (seq { for x in node.ChildNodes -> x })
    else
        failwith ("Unexpected data: " + node.ToString())
```

代码片段 XMLActivePatternDemo.fs

这反过来使从 XML 到领域对象序列的转换略有不同：

```
let extract node =
    let rec extract node =
        match node with
        | Person (p) ->
            Seq.singleton p
        | Node (nodes) ->
            Seq.collect (fun n1 -> extract n1) nodes
    extract node
let results = extract xmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
```

![](img/1a8325e3442402ea66a50047eacf6e46_326_0.png)

代码片段 XMLActivePatternDemo.fs

extract 函数的结果将是 seq<Person>，这大约是 F# 程序员所能期望的最直接的提取结果。当 XML 中可以出现多个领域对象时，事情变得稍微有趣一些（归功于 F# 的类型推断）；目前 F# 类型推断器假设 extract 从 XML 文档中生成 Person 对象序列。如果向系统中引入新的领域类型，例如：

```
type Ship(name : string, jumpCapable : bool) =
    member s.Name with get() = name
    member s.Jump with get() = jumpCapable
    override s.ToString() =
        String.Format("{0} {1}", name, jumpCapable.ToString())
```

![](img/1a8325e3442402ea66a50047eacf6e46_326_1.png)

代码片段 XMLActivePatternDemo.fs

那么从 XML 中提取它就简单得多，正如我们所期望的那样：

```
let (|Node|Person|Ship|) (node : #System.Xml.XmlNode) =
    if node.Name = "person" then
        let pGender = node.Attributes.Item("gender").Value
        let pName = node.Item("name").InnerText
        let pAge = Int32.Parse(node.Item("age").InnerText)
        let plangNode = node.Item("languages")
        let plangs =
            seq { for i in plangNode.ChildNodes -> i.InnerText }
        Person (new Person(pName, pGender, pAge, plangs))
    else if node.Name = "ship" then
        let sName = node.Item("name").InnerText
        let sJump = node.Attributes.Item("jump").Value
        Ship (new Ship(sName,
            if (sJump = "true") then true else false))
    else if node.HasChildNodes then
        Node (seq { for x in node.ChildNodes -> x })
    else
        failwith ("Unexpected data: " + node.ToString())
```

![](img/1a8325e3442402ea66a50047eacf6e46_326_2.png)

代码片段 XMLActivePatternDemo.fs


但是模式匹配规则需要稍作更改；如果将 Ship 子句直接插入模式匹配中，编译器会报错。

```fsharp
let extract node =
    let rec extract node =
        match node with
        | Person (p) ->
            Seq.singleton p
        | Ship (s) ->
            Seq.singleton s
        | Node (nodes) ->
            Seq.collect (fun n -> extract n) nodes
extract node
let results = extract xmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
```

具体来说，Ship 子句不返回 Person 对象。这是因为 F# 的类型推断器假设 extract 函数想要接收 XmlNode 并返回 Person 对象序列，而 Ship 对象显然不是。如果 Ship 继承自 Person，那么编译器显然可以接受，但按目前的写法，Ship 并不继承。

幸运的是，Ship 和 Person 都继承自同一个基类 System.Object，因此只需告诉 F# 编译器这一点，在模式匹配期间将域对象向上转换为 System.Object，并要求编译器将结果视为 Object 序列而非 Person 序列即可：

```fsharp
let extract node : seq<obj> =
    let rec extract node : seq<obj> =
        match node with
        | Ship (s) ->
            Seq.singleton (s :> obj)
        | Person (p) ->
            Seq.singleton (p :> obj)
        | Node (nodes) ->
            Seq.collect (fun n -> extract n) nodes
extract node
let results = extract xmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
```

现在，可以向活动模式规则中添加任意数量的域类型，并从 extract 函数返回。

不幸的是，多案例解决方案的缺点在于，当 XML 文档的上游源向 XML 流中抛入一些“新”内容时会出问题。当然，客户端实际上不会这样做，但即便如此，一个更健壮的解决方案应该允许一定程度的容错。

## 部分案例活动模式

在之前略有不同的 XML 示例基础上，我们可以向要解析并提取为域对象的 XML 文档中引入一些“未知”结构：

![](img/1a8325e3442402ea66a50047eacf6e46_328_0.png)

```xml
<data>
    <item>
        <person gender="male">
            <name>Ted Neward</name>
            <age>38</age>
            <languages>
                <language>English</language>
                <language>French</language>
                <language>C#</language>
                <language>Java</language>
                <language>F#</language>
                <language>Scala</language>
            </languages>
        </person>
    </item>
    <item>
        <person gender="male">
            <name>Han Solo</name>
            <age>35</age>
            <languages>
                <language>Imperial Standard</language>
                <language>Wookiee</language>
            </languages>
        </person>
    </item>
    <ship jump="true">
        <name>Millenium Falcon</name>
    </ship>
    <ship>
        <name>Princess</name>
        <fairyTalePrincess>
            <name>Sleeping Beauty</name>
            <ending>Happy</ending>
        </fairyTalePrincess>
    </ship>
    <fairyTalePrincess>
        <name>Cinderella</name>
        <ending>Happy</ending>
    </fairyTalePrincess>
    <item>
        <person gender="male">
            <name>Gaius Baltar</name>
            <age>35</age>
            <languages>
                <language>English</language>
                <language>Cylon</language>
            </languages>
        </person>
    </item>
</data>
```

```xml
<ship jump="true">
<name>Galactica</name>
</ship>
</data>
```

代码片段 XMLActiveExample2.xml

那些 fairyTalePrincess 元素从哪里来？显然，如儿童电视节目所暗示的，它们是“格格不入的那一个”，但我们能怎么办？客户端有时不会发送预期的数据。

部分案例活动模式要求为 XML 可能提取成的每种“事物”创建一个函数，并在名称末尾使用通配符来指示这可能并不总是成功，而部分匹配正是在此处更有优势。因为部分匹配模式不会假设它拥有源（XML 节点）可能提取成的所有可能情况，因此它能够整洁高效地跳过任何它不理解的源。

首先，为我们了解的两种类型 Person 和 Ship 创建部分匹配活动模式规则：

![](img/1a8325e3442402ea66a50047eacf6e46_329_0.png)

```fsharp
let (|Person|_|) (node : #System.Xml.XmlNode) =
    if node.Name = "person" then
        let pGender = node.Attributes.ItemOf("gender").Value
        let pName = node.Item("name").InnerText
        let pAge = Int32.Parse(node.Item("age").InnerText)
        let pLangNode = node.Item("languages")
        let pLang =
            Some( for l in pLangNode.ChildNodes -> l.InnerText )
        Some( new Person(pName, pGender, pAge, pLang))
    else
        None

let (|Ship|_|) (node : #System.Xml.XmlNode) =
    if node.Name = "ship" then
        let sName = node.Item("name").InnerText
        let sJump = node.Attributes.ItemOf("jump").Value
        Some( new Ship(sName,
            if sJump="true" then true else false))
    else
        None
```

代码片段 XMLActivePatternDemo.fs

再次请注意，部分匹配的每个规则都必须产生 Option 类型，即 Some<T> 或 None。除此之外，从 XML 文档中提取域对象的部分匹配规则与多案例匹配中使用的规则非常相似。这其实令人欣慰——这意味着从一种风格重构到另一种风格相对简单。

![](img/1a8325e3442402ea66a50047eacf6e46_330_0.png)

仍然存在一个问题，即代码在遇到 person 或 ship 元素之前会先遇到某些节点，还有像 fairyTalePrincess 这样的无法识别的元素。这些都在模式匹配本身中得到处理：

```fsharp
let extract node : seq<obj> =
    let rec extract node : seq<obj> =
        match node with
        | Ship (s) ->
            Seq.singleton (s :> obj)
        | Person (p) ->
            Seq.singleton (p :> obj)
        | node when node.HasChildNodes ->
            let children = seq{ for n in node.ChildNodes -> n }
            Seq.collect (fun (n) -> extract n) children
        | _ ->
            Seq.empty
    extract node
```

代码片段 XMLActivePatternDemo.fs

同样，我们只需稍微帮助 F# 编译器一下，定义返回的序列为 Object 序列即可。与其为 Node 对象创建一个显式的部分匹配规则（Node 其实并不是我们想要处理的数据类型），不如在这种情况下使用模式守卫来判断节点是否有子对象，如果有，则遍历每个子对象并递归调用 extract。而令人惊叹的 *收尾一击* 是，如果节点不匹配这三个条件中的任何一个，可以返回一个空序列。

稍后，如果存在已知可以忽略的元素——即可以确定它对我们没有任何意义的元素，解析器可以识别该元素，并将其作为信号来修剪正在解析的 XML 层次结构：

![](img/1a8325e3442402ea66a50047eacf6e46_330_1.png)

```fsharp
let extract node : seq<obj> =
    let rec extract node : seq<obj> =
        match node with
        | Ship (s) ->
            Seq.singleton (s :> obj)
        | Person (p) ->
            Seq.singleton (p :> obj)
        | node when node.HasChildNodes ->
            let children = seq{ for n in node.ChildNodes -> n }
            Seq.collect (fun (n) -> extract n) children
        | node when node.Name = "fairyTalePrincess" ->
            Seq.empty
        | _ ->
            Seq.empty
    extract node
```

代码片段 XMLActivePatternDemo.fs

这将防止遍历 fairyTalePrincess 元素下方的节点，并节省一些匹配和递归调用。对于像 fairyTalePrincess 这样的小元素，这不会产生巨大影响；但在由数百个子元素组成的多兆字节 XML 文档中，它会产生影响。





无论使用部分案例还是多案例方法，其净结果都是一种相对容易且可扩展的方式来解析XML文档并将数据提取为强类型领域对象以供进一步处理。

```
let results = extract XmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
```

由于提取的结果是一系列强类型对象，我们可以再次使用模式匹配来遍历序列，并对其中包含的对象做一些更有意义的事情：

![](img/1a8325e3442402ea66a50047eacf6e46_331_0.png)

```
let results = extract XmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
    match r with
    | ? Ship as s ->
        Console.WriteLine("The ship {0} {1}",
            s.Name,
            if s.Jump = true
            then "is jump-capable"
            else "is slower-than-light")
    | ? Person as p ->
        Console.WriteLine("Found {0}", p.Name)
    | _ ->
        ()
```

代码片段 XMLActivePatternDemo.fs

无论需要完成什么工作，F#的主动模式特性都允许编写易读且易维护的代码。

### 摘要

在本章中，我们介绍了如何使用F#处理XML，采用F#程序员最常用的两种方法：LINQ-to-XML和XML DOM。避免使用XPath的LINQ-to-XML方法当然可行；但是，XPath（尤其是当你合作的人理解XPath时）往往能产生更简洁的查询。使用哪种方法是一个选择问题，通常由你所在的团队、可能拥有的任何组织标准，或者在没有这些约束的情况下，个人偏好来决定。

## ASP.NET MVC

### 本章内容

- 构建网站
- 将C#视图与F#控制器和模型集成
- 正确分离关注点
- 理解应用于F#的MVC模式

虽然F#在开发栈的许多领域都是强有力的竞争者，但它传统上不被认为是UI层代码开发的绝佳候选者。这对于WinForms等平台尤其如此，WinForms促进了一种状态感，这种状态感不仅贯穿UI，还贯穿UI可能绑定的对象模型。WinForm时代的大多数UI技术（包括ASP.NET WebForms）都与将控制对象突变作为核心机制的理念相关联，通过该机制你可以在演示对象（MVP模式）或ViewModel（MVVM模式）与可变UI对象（如具有.Text属性的控件）之间促进交互。对于这种有状态模型，F#仅仅是.NET框架上一种平庸的OO语言，除了作为另一种语言选择之外，没有真正引人注目的应用。

然而，对于那些较少依赖状态维护的其他模型（例如MVC框架），F#则要引人注目得多。在本章中，你将学习如何将F#与ASP.NET MVC框架一起使用。我们将演示一个编写ASP.NET MVC应用程序的示例，展示如何使用F#来简化Web开发。

### 概述

说ASP.NET WebForms的设计旨在为来自Windows开发世界的程序员使Web开发“安全”，这并不过分引起争议，其中事件与控件绑定，处理在服务器上进行。不幸的是，这种抽象尝试是Joel Spolsky所谓的“漏抽象”（http://www.joelonsoftware.com/Articles/LeakyAbstractions.html）的绝佳例子。也就是说，尽管我们竭力掩盖开发是在Web上进行的事实，但客户端用户点击与服务器端处理响应之间的延迟，意味着大多数开发人员最终不得不担心框架试图抽象掉的那些细节相关的问题。

换句话说，在ASP.NET WebForms中，你不需要写太多代码，Requests、Responses以及使Web编程真正工作的管道就会显露出来。在ASP.NET WebForms中，几乎没有什么事情可以做而不意识到该应用程序是在Web上运行的。带有点击事件的窗口抽象会非常快地崩溃！

ASP.NET MVC源于这样一个前提：开发人员最好承认Web应用程序最好被视为它们实际是的HTML服务，而不是为一组非常不同的假设设计的编程模型的抽象。该框架在设计时考虑了可测试性，这也无妨。然而，从有状态模型向基于服务的模型的转变对F#程序员有其他重要影响。

如第23章所述，F#是一种用于服务开发的优秀语言。ASP.NET MVC仅仅是一种更复杂的服务类型，它基于HTTP请求提供HTML，而不是提供JSON或XML。在本章中，我们将演示使用F#和ASP.NET MVC框架编写完全无状态的应用程序。

### FORECAST'R — 世界上最简单的天气预报网站

为了演示这一点，本章在第20章开始的天气示例基础上构建了一个网站，实现以下用户故事：

> 作为一个人，为了快速确定我是否应该穿轻便夹克、大衣、雨衣、比基尼，或者在预测的僵尸接管的情况下穿防弹衣，我想知道会有什么样的天气。

要构建这个，应遵循以下步骤：

- 构建模拟天气预报的领域。
- 创建可以填充领域的仓库。
- 构建一个控制器，为外部服务访问领域提供手段。
- 添加利用控制器并使系统可供人类使用的ASP.NET MVC网站。

要开始，我鼓励你熟悉Tomas Petricek在其博客上描述的项目设置步骤：http://tomasp.net/blog/fsharp-mvc-web.aspx。此设置解释了如何设置一个F#/C#混合项目，该项目使用C#编写视图，但其他所有内容都使用F#。

### 建模领域

如果我们要建立一个天气预报网站，它可能需要一个涵盖不同类型可能天气的模型。这样的模型可能如下开始：

```
namespace FSharpBook.Models
type SkyType =
    | Sunny
    | Overcast
    | PartlyCloudy
    | Snow
    | Rain
    | Hurricane
    | Zombies
```

代码片段 ForecastModel.fs

SkyType是一个判别联合，表示可能的不同天气类型。可以添加其他类型，但这是一个良好的初始列表，允许开发人员知道是否需要大衣。可以添加其他类型（例如，PartlySunny、Showers等），但当前集合对于一个非常简单的网站应该足够了。

当然，仅仅给出温度指示是不够的，仅仅因为是晴天并不意味着不需要外套。没有温度，可能是晴天，但外面冷彻骨髓的-30度。知道预报的位置也很有用，以防用户输入了Paris，却得到了Paris, Texas而不是Paris, France。以下内容添加到同一文件ForecastModel.fs中：

```
type Forecast = { Location:string; AverageTemperature:double; Skies:SkyType }
```

为了实现用户故事中要求的简单预报模型，一个带有Location、AverageTemperature和Skies的简单记录类型将决定天气是否潮湿以及有多冷或多热。

当然，需要某种东西来提供获取预报的手段。为此，应该创建一个仓库，从中可以获取预报信息。

模型的作用不仅在于它做什么，还在于它不做什么。它不做任何从外部来源检索实际预报数据的工作——那是仓库的关注点。它也不关心任何内容如何呈现——那是视图的关注点，而不是模型。模型中唯一应包含的内容是关于如何在内部表示天气的考虑，以及可能添加的任何行为。例如，可以向Forecast添加行为，使其能够返回指定应穿什么类型服装的内容。假设用户可能感兴趣的服装选择如下：

```
type Attire =
    | Bikini
    | Normal
    | LightJacket
```

![](img/1a8325e3442402ea66a50047eacf6e46_334_0.png)

![](img/1a8325e3442402ea66a50047eacf6e46_334_1.png)





- 大衣
- 雨衣
- 冲锋衣
- 防弹衣

Code snippet ForecastModel.fs

```
type Forecast with Attire() =
    member forecast.ToAttire() =
        match forecast.AverageTemperature,forecast.Skies with
        | temp,sky when temp > 75.0 && sky = Sunny || sky = PartlyCloudy -> Bikini
        | temp,sky when temp > 65.0 && sky = Sunny || sky = PartlyCloudy -> Normal
        | temp,sky when temp > 50.0 && sky = Sunny || sky = PartlyCloudy -> LightJacket
        | temp > 45.0 && sky = Sunny || sky = PartlyCloudy -> LightJacket
        | _,Rain -> Raincoat
        | temp when temp < 20.0 -> Parka
        | _,Hurricane -> Coat
        | _,Snow -> Parka
        | Zombies -> BodyArmor
        | _ -> Coat //when in doubt, wear a coat...
```

Code snippet ForecastModel.fs

从 `Forecast` 到 `Attire` 的转换是基于将适当的 `AverageTemperature` 和 `Skies` 组合映射到适当的 `Attire`。因此，在温度超过 75 且至少为 `PartlyCloudy` 天空的情况下，推荐将是 `Bikini`。还有各种其他建议，包括在 `Zombies` 发生时的 `BodyArmor`。

请注意，在模型定义中稍后重新打开 `Forecast` 类型，在此情况下，是为了添加新行为。在 F# 中这并不罕见，因为经常需要添加一个使用早先未知类型的方法，这是由于顺序求值造成的。（请记住，类型在定义之前不能使用。）

对于一个模拟天气预报和着装建议的简单网站来说，这当然是一个很好的起步模型。有了这个基础，下一阶段是继续实现一个可以从中检索预报的仓库。

## 创建仓库

仓库通常被视为可用于填充领域的信息来源。在许多应用程序中，仓库可以采用关系数据库的形式，例如 Postgres、MS SQL Server 或 Oracle。CouchDB、MongoDB、db4o 等也是仓库的绝佳候选者。

无论选择何种技术，领域对象都不应需要知道它。也就是说，它们应该是**持久化无知**的。考虑到存储领域创新速度的加快，以及未来可能想要将例如 SQL Server 仓库替换为更偏向云端的技术的可能性日益增加，这一点尤为重要。

然而，在此情况下，不需要传统数据存储。简单的“Forecast’R”网站仅使用各种 Yahoo API 来收集天气和位置信息。仓库方法的签名如下：

![](img/1a8325e3442402ea66a50047eacf6e46_336_0.png)

```
namespace FS#arp.Book.Repositories
open System
open System.Xml.Linq
open FS#arp.Book.Models

type YahooForecastRepository() =
    static member GetForecastByLocation locationName =
```

Code snippet ForecastRepository.fs

## 检索“地球上的位置 ID”

当然，目标是根据位置名称检索单个预报。第 20 章提供了一种基于 Yahoo“地球上的位置 ID”（WOEID）从天气预报中收集信息的方法，但仅为了保持简单而提供了该 ID 的特定数字。然而，此应用程序需要根据文本位置查询获取此类 ID，才能派上用场。因此，仓库例程中的第一行：

```
let yahooWhereOnEarthIds =
    YahooForecastRepository.GetWhereOnEarthIdsByLocation locationName
```

有关 Yahoo“地球上的位置 ID”的更多信息，请访问 developer.yahoo.com/geo/geoplanet/。

此例程预计将返回一个或多个“地球上的位置 ID”。在此情况下，它被实现为仓库的静态成员，因为仓库本身没有状态。实现如下：

![](img/1a8325e3442402ea66a50047eacf6e46_336_1.png)

```
static member GetWhereOnEarthIdsByLocation locationName =
// visit http://developer.yahoo.com/geo/geoplanet/ to get your
// own appid
let appid = ""
let yahooUrlLookup =
    sprintf "http://where.yahooapis.com/v1/places.q('%s')?appid=%s"
    locationName appid
let locationsDoc =
    XDocument.Load
let yahooWhereOnEarthIds =
    locationsDoc.Descendants()
    |> Seq.filter (fun e -> e.Name.LocalName = "woeid")
    |> Seq.map (fun e -> e.Value |> Int32.Parse)
yahooWhereOnEarthIds
```

Code snippet ForecastRepository.fs

撰写本文时，Yahoo Geoplanet API 的工作方式是向特定 URL 发送简单的 HTTP GET 请求。例如，如果要查找新泽西州的 WOEID，请向以下示例发出 HTTP GET 请求：

```
http://where.yahooapis.com/v1/places.q('New Jersey')?appid=YourAppID
```

在此示例中，将 YourAppID 替换为由 Yahoo Geoplanet 服务预配的您的 ID。

返回的是包含大量有关新泽西州信息的 XML 内容。然而，要求是忽略其中的大部分信息，仅返回响应中与“地球上的位置 ID”相关的一组整数。文件本身包含一组本地名称为 woeid 的元素，每个元素（可能有多个）都包含感兴趣的整数。按 LocalName 过滤，然后解析为 Int32 后，将返回与位置相关的“地球上的位置 ID”序列。

## 从“地球上的位置 ID”到天气内容

主仓库例程的接下来四行允许检索与 GetWhereOnEarthIdsByLocation 返回的第一个“地球上的位置 ID”相关的特定文档：

```
static member GetForecastByLocation locationName =
    let yahooWhereOnEarthIds =
        YahooWeatherRepository.GetWhereOnEarthIdsByLocation locationName
    let firstWoeid = id
    let yahooWeatherRSSUrl =
        sprintf "http://weather.yahooapis.com/forecastrss?w=%d" id
    yahooWeatherRSSUrl |> XDocument.Load
    let weatherDoc = yahooWhereOnEarthIds |> Seq.head |> getForecastDoc
```

第一步是实现一个作用域限定为 GetForecastByLocation 的名为 getForecast-Doc 的函数。它接受一个 id，预计是指“地球上的位置 ID”的整数。下一步是通过将公共 Yahoo Weather 预报 RSS URL 模板与“地球上的位置 ID”组合来构建 URL。接下来，将构建的 URL 传递给 XDocument.Load，它提供与给定“地球上的位置 ID”相关的 Yahoo Weather 内容。

最后一行是调用在前三行中定义的函数的地方。从“地球上的位置 ID”序列开始，取出第一个（做出行政决策，即第一个结果最可能是用户想要的），并将其传递给 getForecastDoc 函数，结果是一个包含可用于填充预报领域的天气信息的 XDocument。

## 挖掘内容

例程的下一组行使用第 20 章开发的技能来深入内容并查找有关天气的信息：

![](img/1a8325e3442402ea66a50047eacf6e46_338_0.png)

```
let firstLocationElement (elems:seq<XElement>) =
    elems |> Seq.filter (fun e -> e.Name.LocalName = "location") |> Seq.head
let locationNameFromElement (elem:XElement) =
    XmlHelpers.getAttr elem "city" + ", " +
    XmlHelpers.getAttr elem "region" + ", " +
    XmlHelpers.getAttr elem "country"
let currentConditions (elems:seq<XElement>) =
    let findFirstConditionElement (elems:seq<XElement>) =
        elems |> Seq.filter (fun e -> e.Name.LocalName = "condition") |> Seq.head
    let conditionText =
        XmlHelpers.getAttr (findFirstConditionElement elems) "text"
        |> YahooForecastRepository.ForecastTextToSkyType
    let averageTemperatures (elems:seq<XElement>) =
        elems
        |> Seq.map (fun e -> e.Attributes())
        |> Seq.concat
        |> Seq.filter (
            fun a -> a.Name.LocalName = "low" || a.Name.LocalName = "high")
        |> Seq.map (fun a -> a.Value) |> Double.Parse
        |> Seq.average
```

Code snippet ForecastRepository.fs

要填充领域，需要当前条件指定的位置名称和平均温度。前面的行使用 LINQ to XML 来收集所需信息。

从领域角度来看，这里唯一真正有趣的事情是，API 提供的原始文本被转换为天气的领域语言。此转换通过 YahooForecastRepository.ForecastTextToSkyType 进行：

![](img/1a8325e3442402ea66a50047eacf6e46_338_1.png)

```
static member private ForecastTextToSkyType (text:string) =
    match text with
    | t when t.Contains "Partly Cloudy" -> SkyType.PartlyCloudy
    | t when t.Contains "Rain" -> SkyType.Rain
    | t when t.Contains "Snow" -> SkyType.Snow
    | t when t.Contains "Hurricane"
    || t.Contains "Tropical Storm" -> SkyType.Hurricane
    | t when t.Contains "Overcast" -> SkyType.Overcast
    | _ -> SkyType.Zombies
```

Code snippet ForecastRepository.fs

这允许将任意字符串转换为给定的 SkyType，最终成为着装建议的基础。此示例从少量映射开始，提供了良好的起点。将此包含在仓库中是一个选择，因为此特定映射可能特定于此仓库。其他存储库（例如，某些外语天气服务）可能有代表不同 SkyType 值的不同术语。





## 返回天气结果

当然，大量的设置和解析例程已经完成，为以下内容设置了所需条件：

![](img/1a8325e3442402ea66a50047eacf6e46_339_0.png)

```
static member GetForecastByLocation locationName =
    let yahooWhereOnEarthIds =
        YahooForecastRepository.GetWhereOnEarthIdsByLocation locationName
    let getForecastDoc id =
        let yahooWeatherRSSUrl = sprintf
            "http://weather.yahooapis.com/forecasts?w=%d" id
        yahooWeatherRSSUrl |> XDocument.Load
    let weatherDoc = yahooWhereOnEarthIds |> Seq.head |> getForecastDoc
    let firstLocationElement (elems:seq<XElement>) =
        elems |> Seq.filter (fun(e) -> e.Name.LocalName = "location" ) |> Seq.head
    let firstLocationElement = weatherDoc.Descendants()
    |> firstLocationElement
    XmlHelpers.getAttr "city"
    +", "+ XmlHelpers.getAttr elem "region"
    + ", "+ XmlHelpers.getAttr elem "country"
    let currentConditions (elems:seq<XElement>) =
        let findFirstConditionElement (elems:seq<XElement>) =
            elems
            |> Seq.filter (fun(e) -> e.Name.LocalName = "condition" ) |> Seq.head
        let forecastText =
            XmlHelpers.getAttr ( elems |> findFirstConditionElement ) "text"
        forecastText |> YahooForecastRepository.ForecastTextToSkyType
    let averageTemperatures (elems:seq<XElement>) =
        elems
        |> Seq.collect
            (fun(e) -> e.Attributes())
        |> Seq.filter
            (fun a -> a.Name.LocalName = "low" ||| a.Name.LocalName = "high")
        |> Seq.map (fun(a) -> a.Value |> Double.Parse)
        |> Seq.average
    let convertDocToForecastModel (doc:XDocument) =
        (
            Location = doc.Descendants()
            |> firstLocationElement
            |> locationNameFromElement;
            AverageTemperature = doc.Descendants() |> averageTemperatures;
            Skies = doc.Descendants() |> currentConditions
        )
    weatherDoc |> convertDocToForecastModel
```

这些最后几行提供了一个函数，用于将来自 Yahoo Weather API 的 XDocument 转换为 Weather 的领域模型。函数 convertDocToForecastModel 是其他已定义函数的组合。最后一行只是将实际文档传递给该函数，以便返回实际结果。

值得注意的是，与我们可能编写的许多存储库实现相比，这个返回相当复杂。更典型的存储库可能基于更传统的数据库代码，如第 19 章所示。

## 创建控制器

当领域设置完成且已编写能够填充领域的存储库后，下一步是实现一种将领域连接到更有趣事物的方法。在 ASP.NET MVC 框架中，这表现为控制器。简单来说，控制器是一种将领域暴露给外部世界的手段，通常是某个 View。

思考控制器的一个好方法是思考某个用户可能如何在逻辑上与应用程序交互。一个用于查看预报的简单站点肯定需要一个 Index 页面，该页面可能包含说明，或许还有一个供用户输入查询的框。当然，需要某种东西来处理查询。拥有一个显示结果的页面也是个明智的主意——最好是显示前述查询的结果。

### 设置控制器

启动控制器，添加一个文件，也许是 controllers.fs，并添加以下代码：

![](img/1a8325e3442402ea66a50047eacf6e46_340_0.png)

```
namespace FSharp.Book.Controllers
open System.Web.Mvc
open FSharp.Book.Models
open FSharp.Book.Repositories
open System.Web.Routing

[<HandleError>]
type ForecastController() =
    inherit Controller()
```

代码片段 Controllers.fs

按照惯例，ASP.NET MVC 中的所有控制器类都以 Controller 结尾。名称中 Controller 之前的部分（在此例中为 Forecast）将成为 View 逻辑在将路由映射到控制器时使用的控制器名称。控制器应该了解领域（在 FSharp.Book.Models 中）以及存储库（在 FSharp.Book.Repositories 中）。初始实现将使用这些类的具体版本，尽管当然可以（并且最终是可取的！）使用依赖注入将控制器映射到领域和存储库。

当然，值得注意的是，该类继承自 Controller，后者提供了大量开箱即用的默认控制器功能，这些功能将在构建此示例站点时使用。

### Index 操作

坦白说，Index 页面不会做太多事情。预计上面会有一些文字，或许还有一个可能接收一些信息的表单。然而，控制器及其定义的操作都不太关心那个表单。表单实际包含的内容是 View 的责任。已知 Index 页面无论由谁或什么使用，都显示相同的内容。Index 在 forecastController 中定义如下：

```
member forecastController.Index() =
    forecastController.View()
```

前面的代码规定，当请求 `Index` 时，为该 Index 提供默认视图。请注意，成员必须始终附加 () 以指示将调用该例程的框架存在零个参数——尽管在纯 F# 程序中通常省略括号，但框架期望签名是一个适当的零参数成员，如果没有括号将无法正确映射。

### DoQuery 操作

当然，拥有实际执行某些操作的代码会很有用。此示例中编写的第二个操作 `Submit` 将执行该角色。

当表单被提交时，无论是由 `Index` 页面，还是理论上任何其他具有向 `Forecast` 控制器的 `Submit` 操作发布表单的页面，都需要对其做一些有用的事情。有几种选择。许多人使用的一种天真方法是直接在提交操作上完成工作，返回一个渲染预报的 `View`。虽然这种方法很简单，但会引起图 21-1 所示类型消息带来的极大烦恼。

![](img/1a8325e3442402ea66a50047eacf6e46_341_0.png)

图 21-1

为了绕过这个问题，表单处理器将实现一种通常称为 PRG 模式的方法。PRG 代表 Post、Redirect 和 Get。这有几个优点——其中之一是它避免了浏览器抱怨需要重新发布表单。另一个优点，可能比这更有说服力，是它允许将表单处理与其产生的视图渲染分离。实现 PRG 模式的代码实际上非常简单：

```
member forecastController.Submit(locationQuery:string) =
    let rvd = new RouteValueDictionary()
    rvd.Add("locationQuery", locationQuery)
    forecastController.RedirectToAction("for", "forecast", rvd)
```

预报控制器始终将 `locationQuery` 作为参数。这可能是某个向此页面发布表单的表单字段，但它在表单上的外观对控制器来说并不重要——控制器只需要知道，在调用此例程时，某物已将其正确映射。需要做的是创建一个重定向，指向实际将渲染结果的控制器和操作。

实现此目的的一种技术是创建一个带有该参数的 `RouteValueDictionary` 对象。创建字典并添加项的方法的前两行代码实现了该目标。第三行是对 `RedirectToAction` 的调用，这是 `Controller` 基类上的一个方法，它知道如何根据操作、控制器名称以及可选的持有参数的 `RouteValueDictionary` 来重定向新的 `GET` 请求。





## For 操作

最后一个操作名为 For，因为它在可视化可能读取 /Forecast/For?someQuery 的 URL 时很有帮助。For 的工作是实际渲染用户感兴趣的预报。事实证明，实现此目的的方法其实相当简单：

```
member forecastController.For(locationQuery:string) =
    locationQuery
    |> YahooForecastRepository.GetForecastByLocation
    |> YahooForecastController.View
```

同样，预期 locationQuery 将作为参数从视图传递。仓库知道如何根据查询检索单个预报，因此最简单的做法是将查询管道传入仓库，从而提供预报。然后将该结果管道传入 View，该 View 大概以这种方式构建来渲染领域对象。

当然，关于直接在视图上渲染领域对象，存在几种观点。对于像本例这样简单的情况（对象并不十分复杂），这种做法工作良好。然而，有时，人们可能希望将比完整领域对象更不复杂的对象发送到视图。在这些情况下，表示对象、ViewModel 或其他抽象可以派上用场。但是，即使存在这些对象之一，它也应当明确位于 MVC 框架的领域模型部分，而不是控制器中，以免你不小心最终得到一个“臃肿控制器”，这通常是一种代码异味，发生在混合了领域和控制器关注点时。

## 创建一些视图帮助程序

需要注意的是，视图尚未完全准备好实现。需要做一些事情才能让领域对象在视图中很好地渲染。Attire 和 SkyType 对象虽然确实处于对领域逻辑有用的良好形式中，但没有可靠的方法将其转换为字符串。当然，我们可以检查它们的类型并基于此输出字符串，但即便如此，仍然需要一种方法将类似“Partly Cloudy”的内容转换为，比如说，“Partly Cloudy”，或者如果网站需要以西班牙语渲染，则转换为“Parcialmente Nublado”。

将此类视图特定关注点放在主控制器或模型的同一位置是不良做法，因此为了保持关注点分离，请将这些内容放在项目名为 ViewHelpers 的单独区域中。第一个新文件将帮助我们渲染各种 SkyType 值：

![](img/1a8325e3442402ea66a50047eacf6e46_342_0.png)

```
module SkyTypeRenderer
    open FSharpBook.Models

let ToWeatherString sky =
    match sky with
    | Sunny -> "Sunny"
    | Overcast -> "Overcast"
    | PartlyCloudy -> "Partly Cloudy"
    | Snow -> "Snow"
    | Rain -> "Rain"
    | Hurricane -> "Hurricane"
    | Zombies -> "Oh NO! ZOMBIES!!!"

let ToImageFileName sky =
    match sky with
    | PartlyCloudy -> "PartlyCloudy"
    | Zombies -> "Zombies"
    | _ -> "ToWeatherString sky"
```

代码片段 SkyTypeRenderer.fs

第一个文件允许我们完成两项视图特定的操作。它为 `sky` 的每个状态创建一个 `string`（以便在特定视图中渲染），并将天气类型映射到文件名，在处理特定视图时，这些文件名又是已知的。

第二个文件将帮助将各种 `Attire` 定义映射到字符串：

```
module AttireRenderer
open FSharpBook.Models

let ToAttireString attire =
    match attire with
    | Bikini -> "Bikini"
    | Normal -> "Normal"
    | LightJacket -> "Light Jacket"
    | Coat -> "Coat"
    | Raincoat -> "Raincoat"
    | Parka -> "Parka"
    | BodyArmor -> "Body Armor"
```

代码片段 AttireRenderer.fs

当然，在生产系统中，这里使用这些渲染器所做的工作，最好是使用特定于区域设置的资源文件来完成，这样在系统国际化时，通过替换适当的资源，国际化工作会更容易完成。

## 创建视图

如果一切做得正确，视图中几乎不应该有代码，除非是少数非常简单的绑定帮助程序。这种系统的圣杯是一个完全没有代码的视图。也就是说，视图应由用户界面设计师负责的标记组成，而任何此类设计师难以理解的内容都应放在其他类型的组件中。

示例站点有两个视图。当用户访问默认页面时呈现的 Index 视图，以及显示结果的结果视图（在此例中为 for.aspx）。Index 视图（Index.aspx）非常简单：

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage" %>

<asp:Content ID="titleContent" ContentPlaceHolderID="TitleContent" runat="server">
    Forecast The simplest weather forecast system in the Universe!
</asp:Content>

<asp:Content ID="mainContent" ContentPlaceHolderID="MainContent" runat="server">
<div id="queryText">
<% using (Html.BeginForm("DoQuery", "forecast", FormMethod.Post)) { %>
    I want to know the weather forecast for:
    <%= Html.TextBox("LocationQuery") %>
    <input type="submit" value="Get Forecast" />
<% } %>
</div>
</asp:Content>
```

*代码片段 Views/Forecast/Index.aspx*

值得注意的是，此处少量代码是用 C# 编写的，而不是 F#。虽然可能可以让标记在 F# 中工作，但这需要大量使用 `web.config` 文件的工作，并且在撰写本文时，当然并不开箱即用。鉴于本意就是要尽量减少视图中的代码，在此情况下，决定将仅限视图的代码保留在 C# 中——但尽可能少写。

坦率地说，此处的代码做的事情很少。正在使用框架中的简单帮助程序来生成一些 HTML 代码。`Html.BeginForm` 是用于输出表单元素的框架帮助程序函数；`Html.TextBox` 对表示文本框的 Input 元素做同样的事情。此处真正需要做的只是指定要提交到的控制器以及预期的操作。我们也可以同样轻松地编写：

```
<form action="/forecast/DoQuery" method="post">
```

当然，使用帮助程序的好处是，它可以帮助确保输出正确，因为如果我们处于从虚拟目录运行网站的情况，前面的代码可能不正确。话虽如此，也可能存在设计师希望对输出有更多控制并选择编写原始 HTML 的情况。鉴于 HTML 帮助程序的唯一职责是输出格式适当的 HTML，让 HTML 设计师手动编码它不会破坏网站。

预报视图的代码稍微复杂一些，但并不糟糕：

![](img/1a8325e3442402ea66a50047eacf6e46_344_0.png)

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage" %>

<%@ Import Namespace="FSharpBook" %>
<%@ Import Namespace="FSharpBook.Models" %>

<asp:Content ID="titleContent" ContentPlaceHolderID="TitleContent" runat="server">
    <%
        var forecastModel = (Forecast) ViewData.Model;
    %>
    Forecast for <%= forecastModel.Location %>
</asp:Content>

<asp:Content ID="mainContent" ContentPlaceHolderID="MainContent" runat="server">
    <%
        var forecastModel = (Forecast) ViewData.Model;
    %>
    <table><tr>
    <td>
<div id="weatherIcon">
    <img src="../../Content/<%= 
    SkyTypeRenderer.ToImageFileName(forecastModel.Skies) %>.gif" alt="<%= 
    SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %> Graphic" />
</div>
<div id="weatherText">
    <%= SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %>
</div>
<td>
<td>
<td>
<div id="weatherIntroText">We are forecasting that the weather in <%= 
forecastModel.Location %> will be:</div>
<div id="averageTemperatureDisplay">
    <%= forecastModel.AverageTemperature %> degrees with <%= 
    SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %>
</div>
<div>
    Consider wearing <%= AttireRenderer.ToAttireString(forecastModel.ToAttire()) %>
</div>
<tr>
</tr>
<%= Html.ActionLink("Back to Index","Index","Forecast") %>
</asp:Content>
```

代码片段 Views/Forecast/For.aspx

同样，这是用 C# 完成的，但使用了最少量的可执行代码。页面的标题部分以用户友好的标题开头，以便当最终用户打开多个浏览器窗口时，他们会知道哪个是预报页面。ViewData.Model 携带一个对象，表示页面应绑定到的内容。在此情况下，为了使其正常工作，对模型的强类型引用很有用：

```
<% var forecastModel = (Forecast) ViewData.Model; %>
```

这允许编写以下设置标题文本的片段：

```
Forecast for <%= forecastModel.Location %>
```

页面主体需要稍微多一些工作。请注意，每个页面内容区域（由 <asp:Content> 标记分隔）都有独立的作用域，因此有必要再次为 forecastModel 放入强类型声明：

```
<% var forecastModel = (Forecast) ViewData.Model; %>
```

遇到的第一段代码是用于显示天气图标的。视图帮助程序有一个提供文件名的例程。页面将利用它来提供用于显示图像的 HTML：

```
<div id="weatherIcon">
    <img src="../../Content/<%= 
    SkyTypeRenderer.ToImageFileName(forecastModel.Skies) %>.gif" alt="<%= 
    SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %> Graphic" />
</div>
```





在这种情况下，代码将图像文件的字符串追加到 Content 路径，然后在末尾添加 .gif。像所有优秀的网页公民一样，该网站还提供 alt 文本，该文本利用了在视图助手中编写的 ToWeatherString 方法，以便网站也有图像的文本表示。

相同的代码也将用于为天气标题生成 alt 文本：

```
<div id="weatherText">
    <%= SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %>
</div>
```

同样，页面正在使用 SkyTypeRenderer 将 forecastModel.Skies 表示的逻辑天气类型转换为页面用于渲染的实际字符串。

接下来的几个部分遵循相同的模式：

```
<div id="weatherIntroText">We are forecasting that the weather in <%= forecastModel.Location %> will be: </div>
<div id="averageTemperatureDisplay">
    <%= forecastModel.AverageTemperature %> degrees with <%= SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %>
</div>
```

最后一部分是提出衣物建议的地方。同样，逻辑并不十分复杂；只需渲染模型：

```
Consider wearing <%= AttireRenderer.ToAttireString(forecastModel.ToAttire()) %>
```

如果视图比这复杂得多，例如渲染一个简单的领域模型，那么编写 ViewModel 以及一些用于从更复杂的领域转换到 ViewModel 的类可能是明智的，以便将视图中添加复杂逻辑的可能性降至最低。进入视图的代码往往不会被重用，并且往往允许不特定于特定视图的关注点泄漏到视图中，导致重复和难以维护。

### 摘要

在本章中，我们学习了如何在 ASP.NET MVC 应用程序中利用 F#——并在此过程中，利用 F# 及其不鼓励变更的特性来构建一个简单而健壮的网站。在我们实现的简单 ASP.NET MVC 网站中，你会注意到的一件引人注目的事情是：变量一旦赋值，就没有任何情况会更改其值。Web 开发的一个现实是，跨多个请求的状态，虽然有时有用，但并不是媒介固有的一部分，不像普通 WinForm 或 WPF 应用程序那样。如果状态很少或没有，每个请求动作类型就变成了一个范围更有限的独立程序。虽然这并不能消除 bug，但它确实在各种请求的细节之间提供了一层隔离，使任何给定动作的代码更易于理解、管理和测试。

## 22

## Silverlight

## 本章内容

- 使用 Visual Studio 项目模板
- 使用 Silverlight 工具包
- 使用数据绑定

Silverlight 是 .NET 最受欢迎的新特性之一，用于直播奥运会、Netflix HD 流媒体和金融分析仪表板，并迅速成为主要企业应用程序开发平台。Silverlight 是用于执行 .NET 代码的 Web 浏览器插件运行时环境。最初被称为 WPF/E（Windows Presentation Framework Everywhere），Silverlight 提供了一个强大的基于矢量的演示引擎，用于创建动态内容。大多数 Silverlight 开发使用 C# 或 VB.NET 进行。但由于底层运行时环境是与 F# 代码兼容的特殊 CLR，一些小调整就可以在 Silverlight 应用程序中释放 F# 的全部潜力。

## 概述

Silverlight 是一个用于开发企业和公共 Web 应用程序的富互联网应用程序（RIA）平台。Silverlight 3 及更高版本包括对脱机应用程序和网络状态感知的支持，以启用脱机模式。Silverlight 4 支持打印、本地字体、网络摄像头、麦克风、组策略对象支持以及许多其他功能，使其成为 Web 和企业开发的绝佳平台。

Silverlight 开发的推荐架构将应用程序分为两层（不包括数据库层）。客户端层包括表现层逻辑，例如客户端验证和动画，以及可能需要的一些客户端业务逻辑，用于轻量级计算以减少与服务器的往返。请参见图 22-1。应用程序服务器层包括服务器端验证、业务逻辑和数据库交互。客户端层在 Silverlight 中实现，并作为 XAP 文件部署，在浏览器中的 Silverlight CLR 运行时内执行。应用程序服务器层可以使用 RIA Services 或包括 Azure、XML Web Services 和 OData 在内的多种服务平台实现。在确定业务逻辑放置位置时，敏感知识产权是一个考虑因素。此外，需要安全访问的数据应在服务器上进行过滤。例如，如果用户不允许访问项目名称，则在客户端缓存项目名称不明智。过滤项目名称的业务逻辑将在应用程序服务器上运行。

![](img/1a8325e3442402ea66a50047eacf6e46_348_0.png)

## FIGURE 22-1

通过利用用户计算机的处理能力来处理表现数据的任何快速响应，Silverlight 相对于 ASP.NET 等其他 Web 开发平台具有优势。由于 CLR 是多线程且支持 GPU 加速的，它也比 Flash 更丰富的开发平台。由于 F# 的内置构造（如异步工作流），F# 可以轻松充分利用 Silverlight 在客户端的多线程功能，利用多核计算时代每个系统产生的越来越多的内核。

使用隔离存储，Silverlight 应用程序可以在客户端计算机上缓存数据和用户首选项，以供脱机使用或在应用程序连接到后端系统时实现更快的响应。但是请注意，将敏感数据、敏感逻辑和知识产权放在防火墙后面是明智的。XAP 文件只是一个名称不同的 ZIP 文件，其内容可以被逆向工程。如果只有员工可以访问和下载 Silverlight 应用程序，而不是托管在 Web 上并面向任何拥有 Internet 连接的人的公开可访问应用程序，那么基于 Silverlight 构建的企业应用程序在逆向工程方面可能关注较少。在系统设计阶段，规划 Silverlight 应用程序中代码的执行方式和位置非常重要。适当的规划和架构考虑了安全性、可扩展性和性能。

## 软件运行时和开发者要求

如前所述，Silverlight 是用于执行 .NET 代码的 Web 浏览器插件运行时环境。它使用一种特殊的 CLR，可在 Windows 和 Macintosh 计算机上运行。此外，通过名为 Moonlight 的 Mono 项目，Silverlight 也非正式地在 Linux 上可用。官方支持 Windows XP 到 Windows 7 上的 IE 7、IE 8 和 Google Chrome 中的 Silverlight 3 和 4。对于 Mac，Silverlight 3 在 Intel 硬件上的 Safari 中受支持。下表显示了 Silverlight 版本的官方支持情况：

| | IE 6 SP2 | IE 7 & 8 | Firefox 3 | Safari | Google Chrome |
|---|---|---|---|---|---|
| Windows Vista/7 | | Silverlight 1, 2, 3, and 4 | | Silverlight 1 and 2 | Silverlight 2, 3, and 4 |
| Windows XP/2003 | Silverlight 1, 2, 3, and 4 | Silverlight 1, 2, 3, and 4 | | Silverlight 1 and 2 | Silverlight 2, 3, and 4 |
| Mac OS 10.4/10.5 Intel | | | Silverlight 1, 2, and 3 | Silverlight 1, 2, and 3 | |

Silverlight 1.0 于 2007 年发布到 Web，仅支持 JavaScript。自 2008 年发布的 Silverlight 2 起，Silverlight 已包含 .NET 运行时环境。因为 Silverlight 需要一种特殊的轻量级 CLR，所以需要编译器目标来生成 Silverlight 兼容的 MSIL。Visual Studio 提供模板以简化生成过程。

Visual Studio 2010 包含一个名为“F# Silverlight Library”的项目模板，用于创建可以在 Silverlight 应用程序的浏览器中执行的代码。不幸的是，Visual Studio 2010 不包含用纯 F# 构建整个 Silverlight 应用程序的模板，但可以使用 C# 或 VB.NET 模板构建 Silverlight 应用程序项目，并引用 F# 类库来实现所有逻辑。F# 团队开发人员 Dmitry Lomov 编写的一个 F# Silverlight 应用程序模板已在 MSDN Code Gallery 上提供，但存在局限性和已记录的问题。也许随着其不断成熟，它将被包含在某个 Silverlight 或 F# 版本中。

开发 Silverlight 的最佳免费扩展之一是 Silverlight 工具包。来自 CodePlex 的 Silverlight 工具包提供丰富的图表工具和控件，用于构建 Silverlight 应用程序。各种第三方组件供应商还提供其他 Silverlight 控件。

使用 Visual Studio 2008 进行 F# Silverlight 开发需要 F# CTP 和 Microsoft Silverlight 3 Tools for Visual Studio 2008 SP1（可在 Microsoft Download Center 上找到），此外还需要 Luke Hoban 的“F# for Silverlight” Silverlight 3.0 项目模板（可在 MSDN Code Gallery 上找到，网址为）：

```
http://code.msdn.microsoft.com/fsharpsilverlight
```





取决于开发所使用的 Visual Studio 版本（2008 或 2010）以及目标 Silverlight 版本（3 或 4），需要下载各种组件。请注意，Visual Studio 2008 不支持 Silverlight 4 开发。图 22-2 显示了所需的组件。

| Visual Studio 2008 SP1 | Visual Studio 2010 |
| :--- | :--- |
| **Silverlight 3 开发** | **Silverlight 4 开发** |
| F# 2.0 CTP（从 Microsoft Download Center 下载） | (Visual Studio 2010 包含 F#) |
| Silverlight 3 Tools for Visual Studio 2008 SP1（从 Microsoft Download Center 下载）• 包含 SDK | (Visual Studio 2010 包含 Silverlight 3 以及 Silverlight 3 的 F# 运行时和 F# Silverlight Library 项目模板) Silverlight 4 Tools for Visual Studio 2010（从 Microsoft Download Center 下载）• 包含 SDK • 包含 Silverlight 4 的 F# 运行时 |
| F# Silverlight 3.0 模板（从 code.msdn.microsoft.com 下载） | |
| Silverlight 3 Toolkit 2009 年 11 月版（从 CodePlex 下载） | Silverlight 4 Toolkit（从 CodePlex 下载） |

图 22-2

## Visual Studio 项目模板

Visual Studio 中用于托管 XAML 文件并生成 XAP 文件的关键项目模板称为 Silverlight 应用程序项目模板。Silverlight 应用程序模板会创建两个项目，一个用于生成 Silverlight XAP 文件，另一个用于构建网站，以托管 Silverlight 二进制文件以及客户端应用程序与服务器通信所需的任何服务。

C# 或 VB Silverlight 应用程序包含用于布局用户界面的 XAML 文件。Silverlight 和 WPF（Windows Presentation Framework）都使用 XAML 进行用户界面开发。Silverlight 与 WPF 之间只有细微差别；事实上，可以编写可同时编译为 Silverlight 和 WPF 的应用程序。两者之间的相似之处绝非偶然；Silverlight 的原始名称是 WPF/E 或 Windows Presentation Framework Everywhere。因此，使用其中一个框架所获得的技能可以轻松迁移到另一个框架。

网站项目默认包含一个用于测试 Silverlight 应用程序的 ASP.NET 页面，尽管 Silverlight 托管不需要 ASP.NET，只需 HTML。此项目模板非常适合快速应用程序开发，因为它便于构建和运行 Silverlight 应用程序，并自动将调试器连接到 Visual Studio“Cassini”服务中的 Web 服务器进程以及浏览器上的 Silverlight 进程。它还会将 XAP 文件部署到 HTML 引用的 ClientBin 文件夹中。

设置生成环境后，在 F# 中创建一些示例数据并将其绑定到图表，即可基本了解图表工具。为了演示结合 F# 和 Silverlight 的简便性和强大功能，本章演示了如何通过将数据传递到仅三行代码的 F# 函数中实现的移动平均算法来操作图表。移动平均常用于金融应用程序，以在数据系列波动大且不规则时可视化趋势。F# 不仅提供了一种表达和操作数据的绝佳方式，还可用于分析数据。结合 Silverlight，F# 可以成为操作和可视化数据的强大工具。

### Silverlight 应用程序

Silverlight 应用程序模板是一种特殊的 Visual Studio 项目模板，它会编译并生成一个设计为在浏览器的 Silverlight 运行时中运行的包。该项目包括 XAML（用于描述 UI 的 XML）、.NET 程序集以及图像等其他资源，这些资源被打包成 XAP 文件以部署到 Web 服务器。浏览器使用引用 Web 服务器上 XAP 文件的 HTML 标签下载 XAP 文件。当浏览器下载 XAP 文件后，它会在一种特殊的 .NET CLR 中执行 XAP，该 CLR 设计为可在包括 Macintosh 和 Linux 在内的操作系统之间移植。此模型与其他浏览器插件（如 JVM（Java Virtual Machine）和 Adobe Flash）类似。

> > Silverlight 相对于 Flash 对 F# 程序员的一大优势在于，它允许 F# 开发人员对浏览器客户端逻辑和服务器端逻辑使用单一语言。这减少了对 JavaScript、AJAX 及其他客户端脚本语言和框架的需求。它还允许更好地利用客户端资源，例如内存和 CPU。

### 创建 Silverlight 应用程序

对于 C# 和 VB，Silverlight 类别中有三个 Visual Studio 项目模板：

- Silverlight 应用程序
- Silverlight 类库
- Silverlight 导航应用程序

第一个模板是启动完整 Silverlight 应用程序的最简单模板。它包含两个 XAML 文件（一个用于应用程序本身，一个用于页面）。第二个模板（即 C#/VB Silverlight 类库）相当于 F# Silverlight 库模板。第三个模板适用于需要多个屏幕的应用程序，它通过使用 Silverlight 3 和 .NET 4 中 System.Windows 命名空间的 Visual State Manager 提供导航框架。构建多页导航且无需承担浏览器回发和整页重新加载的开销时，导航应用程序模板非常有用。

Silverlight 应用程序模板向导会提示选择 Silverlight 版本。Visual Studio 2010 仅包含 Silverlight 3，Silverlight 4 开发需要安装 Visual Studio 2010 的 Silverlight 4 Tools。使用 Visual Studio 2008 时，可以安装 Visual Studio Tools 来支持 Silverlight 3（不支持 4）。本书中的示例使用 Silverlight 3，但无需任何更改即可与 Silverlight 4 一起使用。模板向导的结果是一个包含两个项目的单个解决方案。默认情况下，两个项目名称相同，但 Web 项目带有 .Web 后缀，以区分 Silverlight 应用程序（创建 XAP 文件）和托管应用程序的网站（托管 XAP、HTML 和/或 ASPX 以及其他服务器端服务，如 RIA 服务或 Web 服务）。事实上，第二个项目是可选的，因为第一个项目可以在没有 Web 项目的情况下在 Visual Studio 中编译和运行。Web 项目不是必需的，因为当将 Silverlight 应用程序（而非 Web 项目）设置为启动项目并按 F5 启动时，测试 HTML 页面会放置在 bin 目录中，Visual Studio 会启动浏览器/调试器实例来调试 XAP 文件。

在解决方案资源管理器中，Silverlight 项目包含两个 XAML 文件：App.xaml 和 MainPage.xaml。这两个文件包含用 C#（或 VB）编写的代码隐藏。本章后面的一个示例仅包含一行 C# 代码，用于将所有工作委托给 F# 库。

### XAP

编译 Silverlight 项目时，生成过程会将其打包为 XAP 文件。如前所述，XAP 文件实际上是带有 .xap 扩展名的 zip 文件。将扩展名更改为 .zip 可方便查看内容。事实上，调试部署问题时，此技术通常很有用。

### 在浏览器中测试 Silverlight

Web 项目在解决方案资源管理器中包含两个 TestPage 文件，一个是 ASPX TestPage（ASP.NET），另一个是 HTML。使用哪个都无所谓，但最初 ASPX 页面被设置为默认启动页。可以使用上下文菜单中的“设置为启动页”在两者之间切换。项目生成后，Web 项目包含一个名为 ClientBin 的文件夹，生成过程会将生成 Silverlight 项目所创建的 XAP 文件复制到该文件夹中。

使用 Visual Studio 2010 时，MainPage.xaml 的设计器窗口初始为一个空白矩形表面，尺寸为 300 像素乘 400 像素，准备好放置 UI 组件。验证生成过程是否正常工作以及 Silverlight 先决条件是否已正确安装和配置的一种方法是，从工具箱将 Button 控件拖动到表面上，将其放置在左上角，然后按 F5 运行应用程序。如果一切正常且生成成功，浏览器窗口将弹出，页面上只有一个按钮。

Visual Studio 2008 可能需要直接操作 XML，或使用 Microsoft Expression 等设计器工具来直观布局组件。要直接在 XAML 中添加按钮，请将 Button 元素放置在 Grid 元素内部（位于 <Grid x:Name="LayoutRoot"> 标记和 </Grid> 标记之间）：

```
<Button Content="Button" Height="23" HorizontalAlignment="Left" Margin="14,14,0,0" Name="button1" VerticalAlignment="Top" Width="75" />
```

### XAML

XAML 是一种 XML 实现，全称为 eXtensible Application Markup Language，用于 Silverlight 应用程序中以描述 UI 元素、布局和行为（例如动画）。




XAML 文件以类似于 Web Forms 的方式包含代码隐藏文件。XML 用于声明按钮和图表等图形组件以及名称和类型等重要属性。

检查上一节中创建的 MainPage.xaml 的 XAML 可发现：

```
<UserControl x:Class="SilverlightAppTest.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="640"
    d:DesignWidth="480">
    <Grid x:Name="LayoutRoot">
        <Button Content="Button"
            Height="23"
            HorizontalAlignment="Left"
            Margin="14,14,0,0"
            Name="button1"
            VerticalAlignment="Top"
            Width="75" />
    </Grid>
</UserControl>
```

此用户控件的 XAML 包含几个需要添加的命名空间，以支持其他控件和库。UserControl 元素是根 XAML 文档元素，包含所有其他元素。Grid 元素具有一个值为 LayoutRoot 的 name 属性，该属性在本章后面的示例中用于向 F# 传递 UI 句柄。网格内是上一节中添加的按钮。按钮包含用于描述其大小和位置的属性，但最重要的是有一个 name 属性，该属性在 F# 内用于获取对该组件的句柄以注册 Click 等事件。

在基本 Silverlight 生成环境准备就绪后，可以轻松开始构建 F# Silverlight 库，并立即获取反馈以验证 Silverlight 库在 Silverlight CLR 中是否正常运行。

## F# Silverlight 库

F# Silverlight 库与 F# 库类似，区别在于生成脚本面向 Silverlight CLR，后者比完整的 .NET CLR 有更多限制。由于面向 Silverlight CLR，此项目不能被其他非 Silverlight 项目引用。

库项目可以包含 Silverlight 事件处理代码、应用程序逻辑、对主机服务器的服务调用以及所有 Silverlight 应用程序代码。也可以完全在 F# 中构建整个 Silverlight UI，但由于 Silverlight 利用 XAML 进行演示分离，以启用 Microsoft Expression 等设计器工具（使独立团队能够并行进行图形设计和开发），因此最好尽量通过在 XML 中声明性地实现 UI 来避免编写 UI 代码。

要验证 F# Silverlight 库是否已正确连接并在浏览器中执行，请在项目模板提供的 Module1.fs 中创建一个简单的 HelloWorld 函数，并从 Silverlight 应用程序调用该函数。

```
module Module1

let HelloFromFSharp =
    "hello from F# at " + System.DateTime.Now.ToString()
```

从 Silverlight 应用程序项目引用 Silverlight 库，并向按钮添加事件处理程序。可以通过在 Visual Studio 2010 的设计器曲面上双击添加的按钮，并将以下代码行添加到设计器生成的事件处理程序中来完成此操作：

```
button1.Content = Module1.HelloFromFSharp;
```

对于 Visual Studio 2008，请通过向 Button 元素添加以下属性和值，在 XAML 中使用 XML 连接事件处理程序：

```
Click="button1_Click"
```

然后在 MainPage 的代码隐藏中，添加一个 C# 方法来处理该事件：

```
private void button1_Click(object sender, RoutedEventArgs e)
{
    button1.Content = Module1.HelloFromFSharp;
}
```

要将事件处理程序移至 F#，请传递 XAML 树中的根对象（例如 UserControl）并查找要注册事件的控件，如稍后在 WireUpEvents 函数中所示。有了对控件的引用后，可以使用 F# 如下添加事件处理程序：

```
control.EventName.Add [fun _] ->
    // event handler code here
```

UserControl 以及 Silverlight 中所有继承自 System.Windows.FrameworkElement 的控件都包含一个名为 FindName 的有用方法，用于按名称查找控件。需要向所需的控件类型进行向下转换：

```
let button1 : Button = downcast container.FindName("button1")
```

通过查找控件并添加事件处理程序来连接控件。

```
static member WireUpEvents (container:UserControl) =
    let button1 : Button = downcast container.FindName("button1")
    button1.Click.Add(fun _) ->
        button1.Content <- Module1.HelloFromFSharp
```

现在，Silverlight 应用程序中的 C# 代码可以在 InitializeComponent 之后，向 MainPage 部分类构造函数添加一行代码：

```
public MainPage()
{
    InitializeComponent();
    SilverlightEvents.WireUpEvents(this.LayoutRoot);
}
```

SilverlightEvents.fs 文件的完整源代码包含一个命名空间和一个 open 语句，用于限定 Silverlight 控件：

```
namespace FSharpPro

open System.Windows.Controls

type SilverlightEvents() =
    static member WireUpEvents (container:UserControl) =
        let button1 : Button =
            downcast container.FindName("button1")

        button1.Click.Add(fun() ->
            button1.Content <- Module1.HelloFromFSharp
        )
```

## 对 F# Silverlight 库进行单元测试

上一节介绍了如何使用 C# 模板构建 Silverlight 应用程序，以测试 Silverlight 库。良好的单元测试应排除依赖项，仅关注单个功能单元。不幸的是，由于 Silverlight 库编译为仅可由 Silverlight 应用程序引用的 DLL（.NET 程序集），因此仅从测试项目引用此项目无法生成。在不使用 Silverlight 应用程序的情况下测试 F# Silverlight 库的一种技术是创建常规 F# 库，并在项目中为 Silverlight 库中的每个 F# 源文件放置一个文件链接。此新项目包含所有源代码，但设置为针对常规 CLR 进行编译。可以引用新库来生成和运行其他测试项目，并使用任何 .NET 测试库（包括 NUnit 或 Visual Studio Team Test）。

Silverlight 工具包包含用于 Silverlight 项目的 C# 和 VB 单元测试模板。这些模板也可用于测试 F# Silverlight 库。

## Silverlight 工具包

要使用下文描述的图表控件，请从位于 http://www.codeplex.com/Silverlight 的 CodePlex 下载并安装 Silverlight 工具包。

工具包有两个版本：一个适用于 Silverlight 3，一个适用于 Silverlight 4。如有需要，请下载适当的一个或两个并安装。

Silverlight 工具包提供一整套丰富的控件，包括 DatePicker、TabControl 和 TreeView 等成熟组件。它还包括数据可视化控件，用于创建散点图、饼图、气泡图、柱状图和折线图。

如前所述，该工具包还包含用于 C# 和 VB 的 Silverlight 单元测试应用程序项目模板。

## 折线图和区域图

折线图非常易于使用。只需在 XAML 画布上放置一个图表，然后向其添加 LineSeries。要创建区域图，只需使用 AreaSeries 代替 LineSeries。LineSeries 可以使用 XAML 声明，在设计时从静态资源加载，或在运行时以编程方式创建。有关折线图的示例，请参见图 22-3。

![](img/1a8325e3442402ea66a50047eacf6e46_356_0.png)

图 22-3

要将图表添加到用户控件，请向 UserControl 元素添加 XML 命名空间。

```
xmlns:chartingToolkit="clr-namespace:System.Windows.Controls.DataVisualization.Charting;assembly=System.Windows.Controls.DataVisualization.Toolkit"
```

然后将 Chart 元素添加到 Grid 元素的内容中。

```
<chartingToolkit:Chart
    Title="Chart Title"
    Name="chart1"
    Margin="12, 41,12, 0"
    Height="274">
    </chartingToolkit:Chart>
```

XAML 用于通过将点集合放置在 Chart 元素内来声明性地添加折线系列。Visual Studio 2010 会在设计器中自动显示图表（请参见图 22-4）。

```
<chartingToolkit:LineSeries
    DependentValuePath="Y"
    IndependentValuePath="X"
    <chartingToolkit:LineSeries.ItemsSource>
    <PointCollection>
    <Point>0,15</Point>
    <Point>35, 5</Point>
    <Point>60, 3</Point>
    <Point>85, 15</Point>
    <Point>100,50</Point>
    </PointCollection>
    </chartingToolkit:LineSeries.ItemsSource>
    </chartingToolkit:LineSeries>
```

## 设计器工具

Visual Studio 2010 包含一个内置设计器，用于启用 Silverlight XAML 的 WYSIWYG（所见即所得）设计。（请参见图 22-5。）这允许调整背景


渐变和其他设计元素，可在不重新生成并在浏览器中运行应用程序的情况下获得快速反馈。

![](img/1a8325e3442402ea66a50047eacf6e46_357_0.png)

图 22-4

![](img/1a8325e3442402ea66a50047eacf6e46_357_1.png)

图 22-5

Visual Studio 2008 中未内置适用于 Silverlight 的 XAML 设计器。Expression Blend 允许设计师打开 Visual Studio 解决方案文件并修改 XAML，甚至无需 Visual Studio 即可启动应用程序（参见图 22-6）。可以将 Expression Blend 用作设计器工具，以获得与 Visual Studio 2010 中相同的 WYSIWYG 功能，在某些方面甚至更出色。

![](img/1a8325e3442402ea66a50047eacf6e46_358_0.png)

图 22-6

Expression Blend 3 针对 Visual Studio 2008 和 Silverlight 3 的开发与设计。Expression Blend 4 针对 Visual Studio 2010 和 Silverlight 4 的开发与设计。当开发人员和设计师可以同时处理同一文件时，就有更多机会协作并提供快速反馈和开发周期。如果开发人员也承担设计工作，则两种工具可以同时在同一解决方案上一起使用。在 Visual Studio 和 Expression Blend 之间切换时，当另一工具更新时，每个工具都会提示。可以在 Visual Studio 的“工具” -> “选项”下禁用此提示，以便 Visual Studio 自动检测并更新显示，而无需烦人的对话框。Expression Blend 中没有此类设置。但是，如果使用 Expression Blend 进行 XAML 修改，并使用 Visual Studio 编写 F# 代码，则两者配合使用效果非常好。

## 数据绑定

Silverlight 中的数据绑定（与 WPF 类似）可以使用 XAML 以声明方式完成，也可以使用 Binding 类以编程方式完成。

## 设计时数据绑定

Silverlight 的一个优点是能够在设计时绑定数据。这有助于设计师了解应用程序在使用示例数据时的外观。要在设计时绑定图表数据，一种方法是提供一系列可由 Visual Studio 2010 设计器加载的点。可以使用带有面向对象成员的类型来定义系列数据点。请注意，可以将这些数据点设为不可变。以下示例 F# 代码定义了一个用于存储每个数据点的数据类型：

```
type SeriesDataPoint(index, value) =
    member this.Index with get() = index
    member this.Value with get() = value
```

以下 Silverlight Toolkit 示例中提供的 C# 示例所建模的示例数据集公开了一个可由 XAML 设计器加载的静态成员。这使用了一个 ObjectCollection 实例（来自 System.Windows.Controls 命名空间），其中包含 10 个使用先前定义的 SeriesDataPoint 类型的数据点。访问 ObjectCollection 类型需要引用 System.Windows.Controls.Toolkit 程序集。

```
open System.Windows.Controls

type SampleDataSet() =
    static member SampleSeries =
        let data = new ObjectCollection()
        data.Add(new SeriesDataPoint(0, 124.1))
        data.Add(new SeriesDataPoint(1, 124.3))
        data.Add(new SeriesDataPoint(2, 125.7))
        data.Add(new SeriesDataPoint(3, 115.4))
        data.Add(new SeriesDataPoint(4, 115.9))
        data.Add(new SeriesDataPoint(5, 125.0))
        data.Add(new SeriesDataPoint(6, 133.6))
        data.Add(new SeriesDataPoint(7, 126.1))
        data.Add(new SeriesDataPoint(8, 127.3))
        data.Add(new SeriesDataPoint(9, 137.3))
        data
```

![](img/1a8325e3442402ea66a50047eacf6e46_359_0.png)

为了让 XAML 设计器加载此 ObjectCollection，请在 App.xaml 文件中将 SampleDataSet 类声明为资源。

## 将资源添加到应用程序 XAML 元素

要提供设计时绑定，必须使用 XAML 向 Silverlight 应用程序添加 Application.Resources 元素。修改由 Silverlight 应用程序模板提供的 App.xaml 文件，将生成以下 XAML：

![](img/1a8325e3442402ea66a50047eacf6e46_359_1.png)

```
<Application
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    x:Class="FSharpSilverlightDemo.App"
    >
    <Application.Resources>
        <!-- put resources here -->
    </Application.Resources>
</Application>
```

要加载数据，还需要向 Application 元素应用一个额外的 XML 命名空间来引用 SampleDataSet 类型。请注意，此 XML 命名空间包含 CLR 命名空间和程序集名称。

```
xmlns:sampleData="clr-namespace:ProFSharp.SeriesData;assembly=ProFSharp.SeriesData"
```

当 XML 命名空间已正确添加到 App.xaml 文件后，即可插入资源。这样可以在 MainPage.xaml 中引用 SampleDataSet 类，以用于设计时绑定。

```
<Application.Resources>
    <sampleData:SampleDataSet x:Key="SampleDataSet"/>
</Application.Resources>
```

最后，要查看图表在设计时的外观，请包含一个 LineSeries 元素，并使用花括号语法 {Binding SampleSeries, Source={StaticResource SampleDataSet}) 将其绑定到 SampleDataSet.SimpleSeries 成员。

```
<chartingToolkit:Chart
    Title="Simple Series Data"
    Names="c#1"
    Margin="11,12,0,0"
    Height="274">
    <chartingToolkit:Chart.Series>
        <chartingToolkit:LineSeries
            Title="Sample Line 1"
            ItemsSource="{Binding SampleSeries,"
            Source="{StaticResource SampleDataSet}"
            DependentValueBinding="{Binding Index}"
            IndependentValueBinding="{Binding Value}" />
    </chartingToolkit:Chart.Series>
</chartingToolkit:Chart>
```

![](img/1a8325e3442402ea66a50047eacf6e46_360_0.png)

代码片段 MainPage.xaml

在前面的示例中，IndependentValueBinding 属性将行系列绑定到 SeriesDataPoint 类的 Index 属性。DependentValueBinding 属性绑定到 Value 属性。使用这两个属性，图表可以在带有 x 轴和 y 轴的笛卡尔坐标系上显示点。Index 绘制在 x 轴上，Value 绘制在 y 轴上。

```
type SeriesDataPoint(index, value) =
    member this.Index with get() = index //IndependentValueBinding
    member this.Value with get() = value //DependentValueBinding
```

编译后，Visual Studio 2010 中的 XAML 设计器可以加载静态资源并将系列绑定到图表。请注意，Visual Studio 2008 不支持设计器，因此如果不运行应用程序，此图表将不可见。如果开发团队仅限于使用 Visual Studio 2008 进行 Silverlight 3 开发，则可以在 Expression Blend 3 中找到设计时支持。Expression Blend 4 旨在与 Visual Studio 2010 解决方案配合使用。

## 编程方式数据绑定

要在运行时以编程方式添加系列，请将数据（`ObjectCollection`）分配给 `LineSeries.ItemsSource` 属性。以下代码定义了一个辅助函数，用于将 `DependentValueBinding` 绑定到 "Value" 属性，将 `IndependentValueBinding` 绑定到 "Index" 属性。请注意，此辅助函数将数据作为参数：

```
namespace ProSharp.ChartHelper

open System.Windows.Controls.DataVisualization.Charting
open System.Windows.Data //for data binding

type DataConverter =
    static member CreateLineSeries title data =
        let series = new LineSeries()
        series.ItemsSource <- data
        series.DependentValueBinding <- new Binding("Value")
        series.IndependentValueBinding <- new Binding("Index")
        series.Title <- title
        series
```

以下示例演示如何添加另一个事件处理程序，并将按钮连接起来，以使用先前定义的辅助函数从第二个静态示例系列添加第二个行系列：

```
buttonLoadSampleData.Click.Add(fun() ->
    let data = SampleDataSet.SampleSeries2
    let series = DataConverter.CreateLineSeries "Series 2" data
    chart.Series.Add(series)
)
```

将系列添加到图表会自动更新 Silverlight 显示。使用此方法更新现有图表的问题是，它要求清除系列并创建新系列并将其添加到图表中。此方法会导致新系列以不同颜色出现，因为图表假设它是一个全新的系列。要就地修改系列，并让 Silverlight Toolkit 图表对更改进行动画处理，`SeriesDataPoint` 必须实现 `INotifyPropertyChanged` 接口：

![](img/1a8325e3442402ea66a50047eacf6e46_361_0.png)

```
namespace ProSharp.ComponentModel

type SeriesDataPoint(index:int, value:float) =
    let mutable v = value
    let PropertyChanged = Event<_, _>()

    member this.Index
        with get() = index
    member this.Value
        with get() = v
        and set(value) =
            v <- value
```





```
propertyChanged.Trigger(this,
PropertyChangedEventArgs("Value"))
interface INotifyPropertyChanged with
[<CLIEvent>]
member this.PropertyChanged = propertyChanged.Publish
```

代码片段 SeriesDataPoint.fs

INotifyPropertyChanged 接口只包含一个成员，即 PropertyChanged 事件。实现此事件的一种方法是使用 CLIEventAttribute 来装饰事件，并使用事件的 Publish 属性来发布事件。已向 Value 属性添加了 setter，以使 SeriesDataPoint 可变。在前面的示例中，如果对 'Value' 属性进行更改，setter 将使用 Trigger 方法触发事件，并将属性名称作为 EventArgs 的一部分传递。

如果执行 Silverlight Toolkit 示例应用程序，多个图表会每两秒自动更新一次。此效果是通过实现 INotifyPropertyChanged 接口实现的。有了用于更新图表的框架，现在可以使用 Silverlight Toolkit 可视化一些有趣的数据操作。

## 计算移动平均

单独的数据可视化可能很有趣，但数据中的趋势或模式通常更有用。在金融领域和经济学中，移动平均是一种常用模型，常应用于时间序列数据，以帮助分析师理解趋势并帮助预测序列的未来方向。但在数据中查找模式对于包括安全攻击检测或商业智能应用在内的一系列解决方案也很有用。F# 中计算移动平均的算法会获取数据，将其分块为窗口，并计算每个窗口的平均值：

![](img/1a8325e3442402ea66a50047eacf6e46_362_0.png)

```
let MovingAverage period data =
    Seq.windowed period data
    |> Seq.map Array.average
let testdata = [ 1.0 .. 10.0 ]
let result = MovingAverage 4 testdata
```

代码片段 Economics.fs

这三个 let 语句在 F# 解释器中的输出为：

```
val MovingAverage : int -> seq<float> -> seq<float>
val testdata : float list =
[1.0; 2.0; 3.0; 4.0; 5.0; 6.0; 7.0; 8.0; 9.0; 10.0]
val result : seq<float> =
```

在 FSI 中查看结果会显示序列中的前几个项目。

```
> result;;
val it : seq<float> = seq [2.5; 3.5; 4.5; 5.5; ...]
>
```

结果是基于应用的周期计算的移动平均。前四个点的平均值为 (1 + 2 + 3 + 4) / 4 = 2.5，这是系列结果的第一个值。第二个结果是 (2 + 3 + 4 + 5) / 4 = 3.5，依此类推贯穿整个序列。Seq.windowed 函数返回一个序列，该序列生成输入元素的滑动窗口，作为指定大小的数组。

如果 testData 值包含十个元素（浮点数 1 到 10），则 Seq.windowed 4 testdata 返回十个数组，每个数组包含四个元素：

```
> Seq.windowed 4 testdata;
val it : seq<float[]> =
seq
[|[1.0; 2.0; 3.0; 4.0]; [|2.0; 3.0; 4.0; 5.0|];
[|3.0; 4.0; 5.0; 6.0|]; [|4.0; 5.0; 6.0; 7.0|]; ...|]
```

获取该窗口序列，并使用管道前向运算符将其传入 Seq.map 函数，以应用每个数组的平均值。

```
Seq.windowed period data
|> Seq.map Array.average
```

在图表上叠加移动平均可提供原始数据的增强视图。使用滑块控件或其他输入控件，用户界面可以为移动平均周期函数提供输入，并提供一个参数来动画化图表。

## 将所有内容整合在一起

使用 C# 或 VB Silverlight 应用程序项目来托管 XAML 并生成 XAP 文件，使用 F# Silverlight 库项目来存放所有应用程序逻辑，并使用 Silverlight Toolkit 来提供可视化，应用程序框架已准备好生成一些有趣的图表。利用 INotifyPropertyChanged 为数据点提供动画，并使用滑块控件让用户能够更改移动平均周期窗口的范围，以下示例将整合一个 MovingAverageModel，以将 SeriesDataPoint 集合存储为泛型 List。当 UpdateSeries 方法作为鼠标事件的结果被调用时，会计算一个新的移动平均值并更新数据点的 Value 属性。

```
type internal MovingAverageModel(chart:Chart, slider:Slider) =
// used for animated data binning
let mutable m_dynamicItemsSource =
new System.Collections.Generic.List<SeriesDataPoint>()
// stores the original data
let mutable m_data = []
// stores the moving average range (window size)
let mutable m_range = 1
member private this.GetMovingAverageSeries movingAverage =
let title = String.Format("{0} Moving Average", m_range)
DataConverter.ConvertSequenceToAreaSeries title movingAverage
member private this.InitSeries =
chart.Series.Clear()
// generate moving average using range and data
let movingAverage = MovingAverage m_range m_data
// build both AreaSeries sets
let series1 =
    DataConverter.ConvertSequenceToAreaSeries "Original Data" m_data
let series2 = this.GetMovingAverageSeries movingAverage
chart.Series.Add(series1)
// generate dynamic item source used for animated data binding
let array = List.toArray(m_data)
let max = array.Length - 1
for i = 0 to max do
    m_dynamicItemsSource.Add(new SeriesDataPoint(i, array.[i]))
series2.ItemsSource <- m_dynamicItemsSource
chart.Series.Add(series2)
this.UpdateSeries()
()
```

```
member this.Init() =
    //Initialize members
    m_dynamicItemsSource <-
        new System.Collections.Generic.List<SeriesDataPoint>()
    m_range <- (int slider.Value)
    m_data <- List.ofSeq <| GenerateData 200.0 50.0 50
    this.InitSeries()
```

```
//naive forcast algorithm based on historical flow
member internal this.Forcast last index =
    let distance = index - last + 2
    let pastPoint = m_dynamicItemsSource.Item(last - distance)
    let lastPoint = m_dynamicItemsSource.Item(last - 1)
    let trend = lastPoint.Value - pastPoint.Value
    lastPoint.Value + trend
```

```
member internal this.UpdateSeries() =
    m_range <- (int slider.Value)
    let movingAverage = MovingAverage m_range m_data |> Seq.toList
    for point in m_dynamicItemsSource do
        if point.Index < movingAverage.Length then
            point.Value <- movingAverage.Item(point.Index)
        else
            point.Value <- this.Forcast movingAverage.Length point.Index
    let legend = chart.Series.[1].LegendItems.Item(0) :> LegendItem
    legend.Content <- m_range.ToString() + " * Moving Average"
    ()
```

```
member this.UpdateMovingAverage(args: RoutedPropertyChangedEventArgs<float>) =
    let oldVal = int args.OldValue
    let newVal = int args.NewValue
    if oldVal = newVal then
        ()
    elif (Math.Abs(oldVal - newVal) > 4) then
        m_range <- newVal
        this.UpdateSeries()
    else
        m_range <- newVal
        ()
```

代码片段 SilverlightEvents.fs

要完成应用程序，需将模型连接到图表。添加滑块和按钮，并添加事件处理程序以触发模型生成新数据。可从图书网站 www.wrox.com 下载的示例代码将生成图 22-7 中所示的图表。

```
static member WireUpMovingAverageChart (container:UserControl) =
let chart = Chart:DowntimeAverageChart container.FindName("ChartMovingAverage*")
let slider : Slider = downtime container.FindName("sliderMovingAverage*")
let model = new MovingAverageModel(chart, slider)
model.Init()
let buttonNewData : Button = downtime container.FindName("buttonNewData")
buttonNewData.Click.Add(fun _ -> model.Init())
slider.MouseLeftButtonUp.Add(fun _ -> model.UpdateSeries())
slider.ValueChanged.Add(fun(callback) -> model.UpdateMovingAverage(callback))
()
```

代码片段 SilverlightEvents.fs

![](img/1a8325e3442402ea66a50047eacf6e46_365_0.png)

## 图 22-7

此示例随机生成数据。对于真实应用程序，下一步将是使用 RIA Services 或另一项 Silverlight 可访问的服务添加服务器端组件。Silverlight 有能力使用 RESTful 服务、WCF、Web 服务等。通过将数据源放在服务器上，可以控制和保护数据。也许该服务可能需要每月


订阅，可能会按优先级限流，或基于安全角色提供有限访问权限。
通过构建服务，所有这些场景都是可能的。而这些服务也可以使用 F# 构建。

### 摘要

本章利用 F# 的强大功能来构建丰富、动态且响应迅速的 Silverlight 应用程序。目前，F# Silverlight 应用程序模板的工具有限，但可以使用 C# 或 VB Silverlight 应用程序模板将所有重要代码委托给 F# Silverlight 库。因为 Microsoft 为 Silverlight 实现了 FSharp.Core.dll（F# 运行时），F# 代码可以在包括 Macintosh OS、Firefox 和 Google Chrome 浏览器在内的多种操作系统上的多种浏览器中运行。Silverlight 是一个灵活的应用程序框架，适用于公共 Web 应用程序和企业应用程序。因为 Silverlight 是客户端技术，它可以轻松部署在任何 Web 服务器上，包括 Linux 和基于 UNIX 的系统。只要用户在浏览器中安装了 Silverlight 插件，他们就可以充分利用它提供的所有功能。这就是为什么 Silverlight 被用于从奥运会转播到金融顾问实时仪表板的各种场景。F# 和 Silverlight 合在一起是一对强大的组合。

## 服务

### 本章内容

- 定义服务协定
- 托管 F# 服务
- 实现协定
- 消费服务

令人惊讶的是，即使在 2010 年出版时，当前生产中的大多数应用程序也倾向于通过创建多余耦合的机制与其他系统进行交互。仍然常见的机制包括文件轮询（系统 A 轮询 FTP 服务器，直到系统 B 在正确位置放置一个文件）和共享数据库。前者是浪费的，后者随着系统的增长和演变会带来各种痛苦。共享数据库尤其糟糕，因为它们通常是一扇“无保护的门”，数据可以在没有任何验证或业务规则的情况下进入。它们还实际上变成了一个巨大的 API，每个表、每个列和每个行都增加了在进行更改时必须测试的范围。

### 概述

为了避免这种命运并为互操作提供更好的替代方案，面向服务架构（SOA）应运而生。开发服务以在平台之间提供接口，以便我们可以将系统的功能开放给其他系统，同时保持这些系统的完整性。服务可以采用 Web 服务的形式，但它们并不总是需要通过 Web 提供，这一理念在 Microsoft Windows Communication Foundation 中得到了深度支持。服务的形式不如它所做的事情重要，关键是要以正确的方式编写它，使其相关（满足业务需求）、可重用、可扩展且安全。

许多服务的一个重要方面是，在其他条件相同的情况下，无状态服务优于有状态服务。正如本书多次强调的那样，F# 非常适合不需要状态的应用程序。在服务领域，几乎从不需要状态。即使在有状态服务的情况下，状态也通常持久化在应用程序数据库或某种状态服务器中，以便如果下一个请求来自不同的服务器，它可以获取上下文并继续工作。这使得 F# 程序特别适合面向服务的应用程序，如第 21 章所指出的，该章比较了通过 HTTP 提供 HTML 的服务和通过应用程序服务边界上的其他协议提供其他内容（无论是 XML、JSON 还是其他内容）的服务。

本章重点介绍在 F# 中实现服务。特别关注使用 F# 在 WCF 中定义服务协定、实现协定，并通过基于 F# 的领域模型来履行这些协定。接着介绍如何配置和托管服务。最后，它展示了基于 F# 的服务消费示例。

## 基于 F# 的天气服务

尽管提供预报的基本网站可能有一定用处，但天气数据在其他系统中可能有其他用途，这并非不可想象。例如，假设需要一项服务来提醒佛罗里达州的农民保护他们的柑橘作物。这样的系统可能希望调用一个天气服务，该服务对短期内的预期温度进行平均，以便作物可以在合理的提前量内得到保护。

### 服务协定

就像使用测试来确保开发“以终为始”（向斯蒂芬·柯维致歉）被视为良好实践一样，在编写服务时也有必要这样做。换句话说，在编写实现代码之前，询问_此服务应该做什么_是有帮助的。

为此，首先假设该服务应向用户提供天气预报信息，包括预期平均温度、推荐着装和预期天气等项目。如果已知所需内容的大致形状，下一步是从编写数据协定开始，以定义结果的形状：

```
namespace ProfSharp.Services
    open System
    open System.ServiceModel
    open System.Runtime.Serialization
```

```
[<DataContract>()]
type Forecast() =
    let mutable _city : string = String.Empty
    let mutable _averageExpectedTemperature : double = 0.0
    let mutable _recommendedAttire : string = String.Empty
    let mutable _weather : string = String.Empty
    [<DataMember()>]
    member public f.City
        with get() = _city and set(v) = _city <- v
    [<DataMember>]
    member public f.AverageExpectedTemperature
    with
    get() = _averageExpectedTemperature and
    set(v) = _averageExpectedTemperature <- v
    [<DataMember>]
    member public f.RecommendedAttire
    with get() = _recommendedAttire and set(v) = _recommendedAttire <- v
    [<DataMember>]
    member public f.Weather
    with get() = _weather and set(v) = _weather <- v
```

请注意，这里存在一些在惯用 F# 代码中通常不存在的事物。首先，在 Microsoft WCF 服务世界中，非原始类型（即字符串、int、double 等）需要在数据协定中描述。该类型标记为 [<DataContract>]，每个要通过网络传输的成员都标记有 [<DataMember>] 属性。

还值得注意的是，这些数据协定采用可变类型的形式。之所以需要这样做，主要是为了序列化，因为预计使用该服务的客户端在接收对象时需要使用序列化来重新填充对象。截至撰写本文时，WCF 不会以 F# 认为典型的方式（即你可能用来填充记录的方式）来注水对象，因此，为了允许客户端设置属性，数据协定必须定义可变属性。

数据协定也可以定义为接口，这将允许我们在 F# 侧为数据协定的具体实现构建一个不可变版本。虽然这对 F# 来说稍微更符合惯用法，但对于充当简单 DTO 的对象来说，在这种情况下添加的代码通常不值得麻烦。

当然，仅有 DataContract 并不十分有用。还需要一种检索与 DataContract 匹配的对象或对象的方法。这些是使用服务协定和操作协定定义的：

```
[<ServiceContract>]
type IWeatherService =
[<OperationContract>]
abstract member GetForecastFor: place:string -> Forecast
```

通常，天气服务将实现将字符串转换为与数据协定定义匹配的预报的内容。从表面上看，操作协定非常直接。但是，重要的是要注意，由于 WCF 的工作方式，操作协定中的任何参数都必须命名，否则在托管服务时会引发异常。

当服务协定到位后，下一步是考虑如何满足服务协定的条件。一个好的起点是使用之前可能开发过的任何领域模型。




## 利用领域模型

领域模型的一个好处是，它们可以轻松地在不同的上下文中重用。预报领域模型之前在第 21 章的 ASP.NET MVC 网站上下文中使用过。该领域模型表示如下：

![](img/1a8325e3442402ea66a50047eacf6e46_370_0.png)

```fsharp
namespace FSharpBook.Models
type SkyType =
    | Sunny
    | Overcast
    | PartlyCloudy
    | Snow
    | Rain
    | Hurricane
    | Zombies

type Forecast = ( Location:string; AverageTemperature:double; Skies:SkyType )

type Attire =
    | Bikini
    | Normal
    | LightJacket
    | Coat
    | Raincoat
    | Parka
    | BodyArmor

type Forecast with
    member forecast.ToAttire() =
        match forecast.AverageTemperature,forecast.Skies with
        | temp,sky when temp > 75.0 && sky = Sunny || sky = PartlyCloudy -> Bikini
        | temp,sky when temp > 65.0 && sky = Sunny || sky = PartlyCloudy -> Normal
        | temp,sky
        when temp > 45.0 && sky = Sunny || sky = PartlyCloudy -> LightJacket
        | _.Rain -> Raincoat
        | temp when temp < 20.0 -> Parka
        | _.Snow -> Coat
        | _.Hurricane -> Parka
        | _.Zombies -> BodyArmor
        | _ -> Coat //when in doubt, wear a coat...
```

代码片段 ForecastModel.fs

前面的模型构成了服务将提供接口的推荐引擎。从某种意义上说，所做的一切就是将在 ASP.NET MVC 网站上下文中开发的用户界面替换为提供相同信息的系统界面。

值得注意的是，能够重用 MVC 上下文中之前示例的模型，是坚持关注点分离原则如此重要的一个重要原因。如果 HttpRequest 之类的对象混入了模型，或者更糟的是，将模型与特定的表现逻辑绑定，那么重用模型将需要大量的重构工作。此外，如果有人想要更新模型，更新将不得不在两个地方进行。这确实非常糟糕！

## 编写服务控制器

正如开发人员为 MVC 应用程序充当控制器，以便将 HTTP 请求转换为对领域模型的适当调用一样，在开发服务时，会使用能够接收外部请求并适当路由它们的控制器。虽然重用同一个 MVC 控制器很诱人，但这可能会带来比我们需要的更多复杂性，因为 MVC 中将 HTTP 请求中的复杂参数集映射到路由的需求并不存在。因此，将使用一个复杂性远低于此的服务控制器模型。

### 渲染天气

服务控制器上的一些需求将与 ASP.NET MVC 控制器上所需的内容相似。具体来说，需要一种方法将领域中的代数数据类型转换为服务契约中的适当字符串。以下方法是从第 21 章的视图帮助程序项目中迁移过来的，以帮助完成该任务：

![](img/1a8325e3442402ea66a50047eacf6e46_371_0.png)

```fsharp
module WeatherRendering
open FSharpBook.Models

let ToWeatherString sky =
    match sky with
    | Sunny -> "Sunny"
    | Overcast -> "Overcast"
    | PartlyCloudy -> "Partly Cloudy"
    | Snow -> "Snow"
    | Rain -> "Rain"
    | Hurricane -> "Hurricane"
    | Zombies -> "Oh NO! ZOMBIES!!!"

let ToAttireString attire =
    match attire with
    | Bikini -> "Bikini"
    | Normal -> "Normal"
    | LightJacket -> "Light Jacket"
    | Coat -> "Coat"
    | Raincoat -> "Raincoat"
    | Parka -> "Parka"
    | BodyArmor -> "Body Armor"
```

代码片段 ForecastModelRendering.fs

前面的代码将天气类型转换为字符串，以便客户端轻松消费。当然，可以想象未来版本的服务可能会指定用于呈现结果的首选区域性。如果发生这种情况，这只会意味着这些方法将接受一个参数，并且可能会在资源文件中查找适当的字符串。

### 帮助服务控制器

ASP.NET MVC 自带了 ModelBinder 之类的对象，帮助程序员获取模型，只要遵循各种约定，就可以在视图中呈现该模型。在服务控制器的世界中，不存在此类概念。因此，服务控制器倾向于使用库，或者包含将模型概念转换为服务契约可以理解的术语的例程。在此示例中，需要将模型中的 Forecast 转换为在数据契约中定义的 Forecast 类型：

```fsharp
namespace ProfSharp.Services
open FSharpBook.Models
open WeatherRendering
type ForecastServiceRenderer() =
    static member Render (forecast:Forecast) =
        let renderedForecast = new ProfSharp.Services.Forecast()
        renderedForecast.AverageExpectedTemperature <- forecast.AverageTemperature
        renderedForecast.City <- forecast.Location
        renderedForecast.RecommendedAttire <- forecast.ToAttire()
        |> WeatherRendering.ToAttireString
        renderedForecast.Weather <- forecast.Skies |> WeatherRendering.ToWeatherString
        renderedForecast
```

代码片段 ServiceRenderer.fs

此处的目标是将 FSharpBook.Models.Forecast 转换为 ProfSharp.Services.Forecast。幸运的是，这样做并不困难，只需提供一个创建 ProfSharp.Services.Forecast 并将 FSharpBook.Models.Forecast 的属性映射过去的函数即可。在从 F# 记录世界转换到更广泛的 CLR 及其之外的对象世界时，这是一种相当常见的做法。

### 服务控制器实现

幸运的是，在不需要担心呈现给如此复杂的生物（即人类）的 WCF 服务上下文中，服务控制器的实现要简单得多：

```fsharp
namespace ProfSharp.Services
open FSharpBook.Repositories
type ForecastServiceController() =
    member forecastController.For(locationQuery:string) =
        |> YahooForecastRepository.GetForecastByLocation
        |> ForecastServiceRenderer.Render
```

代码片段 ServiceController.fs

有两个例程特别有趣。我们正在重用 YahooForecastRepository.GetForecastByLocation（参见第 21 章）来提供检索模型的方法。下一步是将该模型传递给 ForecastServiceRenderer.Render，以便它们可以返回一个符合 DataContract 的对象形式的内容，回传到服务主机。

### 服务实现

最后一块拼图，控制器已就位，是编写实现 IWeatherService 的内容：

```fsharp
namespace ProFSharp.Services
open System.ServiceModel
[<ServiceBehavior(ConfigurationName="Weather")>]
type YahooWeatherService() =
    interface IWeatherService with
        member s.GetForecastFor place =
            (new ForecastServiceController()).For(place)
```

![](img/1a8325e3442402ea66a50047eacf6e46_373_0.png)

代码片段 ServiceImplementation.fs

服务实现通常会将大部分细节委托给控制器。此处的目的是将控制器所做的操作与服务契约中的特定操作进行映射。很难不注意到这里缺乏代码——服务实现本身不同于 ASP.NET MVC 世界中的视图——它理想应当由尽可能少的代码组成。处理领域的大部分操作都应该（并且确实）委托给控制器。实现就位后，是时候深入服务主机本身的实现了。

### 实现服务主机

自 2001 年以来，服务已经取得了长足进步，当时 .NET 世界中的大多数人认为 Service 一词等同于 Web Service，而 SOA 只是在代码库的各处撒上 WebMethod 特性。WCF 是一项重要技术，可以摆脱必须承载 IIS 及其所有管理开销来托管服务的负担。事实上，编写用于托管服务的代码出奇地简单：

![](img/1a8325e3442402ea66a50047eacf6e46_373_1.png)

```fsharp
module ServiceHost
open System.ServiceModel
open ProFSharp.Services

let startServicing() =
    let host = new ServiceHost( typeof<YahooWeatherService>, [||] )
    host.Open()
    printfn "Press the 'any' key to stop hosting the service"
    System.Console.ReadKey() |> ignore

startServicing()
```

代码片段 ServiceHost.fs

提供此示例是因为它在控制台应用程序上下文中可用。我们也可以同样轻松地在 Windows 服务（又称在后台运行的守护进程，切勿与 WCF 服务混淆）的上下文中运行它，而无需与最终用户交互。真正的


重要的代码行不是那些打印到控制台并要求你按“任意”键的行，而是以下几行：

```
let host = new ServiceHost( typeof<YahooWeatherService>, Array.empty )
host.Open()
```

ServiceHost 类知道如何读取配置文件，并根据该配置开始处理请求。只有到这一步，本章之前代码中包含的所有属性才开始被解释。当然，如果没有配置文件告诉 ServiceHost 该做什么，Open() 方法将会失败：

![](img/1a8325e3442402ea66a50047eacf6e46_374_0.png)

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <system.serviceModel>
        <behaviors>
            <serviceBehaviors>
                <behavior name="serviceBehavior">
                    <serviceMetadata httpGetEnabled="false" />
                </behavior>
            </serviceBehaviors>
        </behaviors>
        <services>
            <service behaviorConfiguration="serviceBehavior" name="Weather">
                <clear />
                <endpoint address=""
                    binding="WeatherService"
                    addresses="basicHttpBinding"
                    name="basicHttp"
                    contract="ProSharp.Services.IWeatherService" />
                <endpoint binding="mexHttpBinding" name="mex"
                    contract="IMetadataExchange" />
            </service>
        </services>
        <client>
            <add addresses="http://localhost:8000/WeatherService" />
        </client>
    </system.serviceModel>
</configuration>
```

代码片段 App.config

前面的代码（通常位于类似 app.config 的文件中）指定了服务主机将如何工作。其中大部分是样板代码，但特别重要的是 <endpoint> 和 <host> 中的属性。<endpoint> 将 URL 映射到协定（在此例中，WeatherService 映射到 ProSharp.Services.IWeatherService）。<host> 向 ServiceHost 提供有关将使用哪个端口和 URL 来访问服务的信息。

当然，配置服务有很多种方法，这里的目的不是逐一介绍。图书 Wrox Professional WCF 4: Windows Communication Foundation with .NET 4 是深入了解 WCF 服务主机配置细节的绝佳资源。

现在，在让这些东西实际工作之前，我们需要考虑一些前提条件。具体来说，大多数系统并未配置为允许任何标识在任意随机端口上开始提供服务。需要做的一件事是设置权限，允许应用程序——或者如果选择了该路线，则是 Windows 服务——托管请求，在此例中，这些请求是 HTTP 请求。允许给定标识提供 HTTP 服务的典型命令如下：

```
netsh http add urlacl url=http://+:8000/WeatherService user=YourUserId
```

当权限允许 ServiceHost 提供 HTTP 请求时，即可启动服务主机。为确保服务响应正常，请打开浏览器并将其指向 `http://localhost:8000/WeatherService`，以确保 HTTP 请求返回有效响应。

## 使用服务

在 WCF 世界中，使用服务通常是指针对 URL 运行 `svcutil.exe`，这将生成一个可编译为可用于使用服务的内容的 C# 文件。

### 生成服务存根

如果 URL `http://localhost:8000/WeatherService` 返回有效响应，可以将其作为参数传递给 `svcutil.exe`（来自你的 .NET Framework SDK），这将生成包含以下代码的文件：

![](img/1a8325e3442402ea66a50047eacf6e46_375_0.png)

//<auto-generated>
//    This code was generated by a tool.
//    Runtime Version:2.0.50727.4927
//
//    Changes to this file may cause incorrect behavior and will be lost if
//    the code is regenerated.
// </auto-generated>
//------------------------------------------------------------------------------
namespace ProFSharp.Services
{
    using System.Runtime.Serialization;
    [System.Diagnostics.DebuggerStepThroughAttribute()]
    [System.CodeDom.Compiler.GeneratedCodeAttribute("System.Runtime.Serialization", "3.0.0.0")]
    [System.Runtime.Serialization.DataContractAttribute(Name="Forecast*", Namespace="http://schemas.datacontract.org/2004/07/ProFSharp.Services")]
    public partial class Forecast : object, System.Runtime.Serialization.IExtensibleDataObject
    {
        private System.Runtime.Serialization.ExtensionDataObject extensionDataField;
        private double AverageExpectedTemperatureField;
        private string CityField;
        private string RecommendedAttireField;
        private string WeatherField;

        public System.Runtime.Serialization.ExtensionDataObject ExtensionData
        {
            get
            {
                return this.extensionDataField;
            }
            set
            {
                this.extensionDataField = value;
            }
        }

        [System.Runtime.Serialization.DataMemberAttribute()]
        public double AverageExpectedTemperature
        {
            get
            {
                return this.AverageExpectedTemperatureField;
            }
            set
            {
                this.AverageExpectedTemperatureField = value;
            }
        }

        [System.Runtime.Serialization.DataMemberAttribute()]
        public string City
        {
            get
            {
                return this.CityField;
            }
            set
            {
                this.CityField = value;
            }
        }

        [System.Runtime.Serialization.DataMemberAttribute()]
        public string RecommendedAttire
        {
            get
            {
                return this.RecommendedAttireField;
            }
            set
            {
                this.RecommendedAttireField = value;
            }
        }

        [System.Runtime.Serialization.DataMemberAttribute()]
        public string Weather
        {
            get
            {
                return this.WeatherField;
            }
            set
            {
                this.WeatherField = value;
            }
        }
    }

    [System.CodeDom.Compiler.GeneratedCodeAttribute("System.ServiceModel", "3.0.0.0")]
    [System.ServiceModel.ServiceContractAttribute(ConfigurationName="IWeatherService")]
    public interface IWeatherService
    {
        [System.ServiceModel.OperationContractAttribute(Action="http://tempuri.org/IWeatherService/GetForecastFor", ReplyAction="http://tempuri.org/IWeatherService/GetForecastForResponse")]
        ProFSharp.Services.Forecast GetForecastFor(string place);
    }

    [System.CodeDom.Compiler.GeneratedCodeAttribute("System.ServiceModel", "3.0.0.0")]
    public interface IWeatherServiceChannel : IWeatherService,
        System.ServiceModel.IClientChannel
    {
    }

    [System.Diagnostics.DebuggerStepThroughAttribute()]
    [System.CodeDom.Compiler.GeneratedCodeAttribute("System.ServiceModel", "3.0.0.0")]
    public partial class WeatherServiceClient :
        System.ServiceModel.ClientBase<IWeatherService>, IWeatherService
    {
        public WeatherServiceClient()
        {
        }

        public WeatherServiceClient(string endpointConfigurationName) :
            base(endpointConfigurationName)
        {
        }

        public WeatherServiceClient(string endpointConfigurationName, string remoteAddress) :
            base(endpointConfigurationName, remoteAddress)
        {
        }

        public WeatherServiceClient(string endpointConfigurationName,
            System.ServiceModel.EndpointAddress remoteAddress) :
            base(endpointConfigurationName, remoteAddress)
        {
        }

        public WeatherServiceClient(System.ServiceModel.Channels.Binding binding,
            System.ServiceModel.EndpointAddress remoteAddress) :
            base(binding, remoteAddress)
        {
        }

        public ProFSharp.Services.Forecast GetForecastFor(string place)
        {
            return base.Channel.GetForecastFor(place);
        }
    }
}
```

代码片段 YahooWeatherService.cs

是的，这是大量生成的代码；仔细观察会发现，这只是大量隐藏了构建对刚刚实现的服务发出适当请求的丑陋实现细节的样板代码。大部分可以忽略，但要使用它，需要将其放入 .NET C# Windows DLL 项目中，以便需要使用此功能的 F# 代码可以轻松调用。

生成的代码定义了一个 WeatherServiceClient，它能够读取配置（告知其向哪个地址发出请求），并处理响应，使结果与 DataContract 中指定的形式相匹配。

### 编写服务使用者

假设前面的示例已放入我们可以从 F# 项目引用的项目中，调用服务并不太困难。但是，要使用它，需要配置客户端的映射，以便它知道向哪里发出调用：

![](img/1a8325e3442402ea66a50047eacf6e46_378_0.png)

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <system.serviceModel>
        <bindings>
            <basicHttpBinding>
                <binding name="basicHttpBinding_IWeatherService" closeTimeout="00:01:00" openTimeout="00:01:00"
                    receiveTimeout="00:10:00" sendTimeout="00:01:00" allowCookies="false"
                    bypassProxyOnLocal="false" hostNameComparisonMode="StrongWildcard"
                    maxBufferSize="65536" maxBufferPoolSize="524288"
                    maxReceivedMessageSize="65536">
                    messageEncoding="Text" textEncoding="utf-8" transferMode="Buffered"
                    useDefaultWebProxy="true">
                    <readerQuotas maxDepth="32" maxStringContentLength="8192" *
```




```
maxArrayLength="16384" 
    maxBytesPerRead="4096" maxNameTableCharCount="16384" />
  <security mode="None">
    <transport clientCredentialType="None" proxyCredentialType="None"
      realm=""/>
    <extendedProtectionPolicy policyEnforcement="Never" />
  </security>
  <message clientCredentialType="UserName" algorithmSuite="Default" />
</binding>
</basicHttpBinding>
</bindings>
<client>
  <endpoint address="http://localhost:8000/WeatherService/WeatherService"
    binding="basicHttpBinding" bindingConfiguration="basicHttp"
    contract="IWeatherService" name="basicHttp" />
</client>
</system.serviceModel>
</configuration>
```

代码片段 App.config

前面的示例为将创建 `WeatherServiceClient` 的代码提供了一种方式，使其知道调用的地址，以及围绕超时等内容的各种参数。`<endpoint>` 配置尤为重要，应与主机配置中指定的 `<endpoint>` 匹配。大多数优秀的 WCF 书籍都会提供关于如何使用所有提供的设置的充分细节。幸运的是，默认设置足以让我们看到使用 `WeatherServiceClient` 时 F# 代码的工作方式：

![](img/1a8325e3442402ea66a50047eacf6e46_379_0.png)

```
open ProFSSharp.Services

let getWeatherFor place =
    use myWeatherService = new WeatherServiceClient()
    let theWeather = place |> myWeatherService.GetForecastFor

    printf "The weather in %s should average %g degrees with %s, wear %s!"
        theWeather.City
        theWeather.AverageExpectedTemperature
        theWeather.Weather
        theWeather.RecommendedAttire
    printf "\n\nPress any key to continue"
    System.Console.ReadKey() |> ignore

getWeatherFor "Romeoville, IL"
```

代码片段 Program.fs

客户端本身是一个 `IDisposable` 资源，因此在检索它时确保使用 `use` 绑定非常重要。除此之外，使用该服务的机制只是惯用的 F# 代码。

### 摘要

服务是程序员向外部系统提供了解领域模型窗口的一种方式。它们是以更可预测的方式实现互操作性的关键。没有可靠的服务，经验表明互操作性仍会发生——通过数据库，而任何维护过旧式“集成数据库”的人都知道，这比通过服务要容易出错得多。如果你对此表示怀疑，不妨问问自己：当你开始拥有读取由其他程序以难以预测的方式频繁修改的数据的程序时，会发生什么，以及这类程序的测试负担会是什么样子。

## 索引

- << (后向组合), 274–275
- <| (后向管道), 271–272
- >> (前向组合), 273–274
- |> (前向管道), 270–271
- _（下划线）作为通配符, 86

### A

- 缩写，类型, 105–106
- 抽象继承, 210
- abstract 关键字, 168, 170
- 抽象成员，重写和, 168–169
- 抽象成员，特性, 168, 201
- 抽象, 95
- 集合抽象, 257–258
- 有漏洞的抽象, 342
- 访问
  - 数组, 62
  - 列表元素, 68–70
  - 映射, 80–81
  - 属性, 135
- 访问修饰符
  - 成员, 155
  - 类型, 156
- 累加器, 263–264
  - fold 函数, 264–266
  - reduce 函数, 264–265
  - scan 函数, 266–267
- 主动模式, 95–96
  - 多用例, 99–101
  - 部分用例, 97–99
  - 单用例, 96–97
  - XML 和, 329–330
  - 多部分, 330–335
  - 部分用例, 336–339
- ADO.NET
  - 数据检索, 298–302
  - 数据库连接，创建, 298
  - 删除操作, 301–302
  - 筛选数据, 300–301
  - 插入操作, 301–302
  - 读取数据, 299–300
  - 更新操作, 301–302
- allHighAndLowAttributes 函数, 321
- 环境属性类型数据, 247–348
- AND 运算符, 90
- API（应用程序编程接口），编写, 294–295
- AppDomain, 150
- 应用程序操作
  - 数组, 64–65
  - 列表, 71–72
  - 序列, 78–79
- 区域图，F# Charting 工具包, 365–366
- 参数函数, 211–215
  - 自动泛化, 211–212
    - 泛型类型, 214
  - 部分应用, 215–218
  - 静态解析的类型参数, 215
  - 类型约束, 214
- 算术常量, 41–42
- 函数的元数, 142
- 数组模式, 93
- Array.create 函数, 60
- 数组
  - 访问, 62
  - 括号, 60
  - 构造, 60–61
  - 函数, 62–65
    - 应用程序操作, 64–65
    - 元函数, 63–64
  - 不可变性和, 242
  - 字节数组字面量, 42
  - 范围表达式, 60
  - 语法, 61
  - 使用, 72–73
- 箭头函数表示法, 168
- as 子句, 128
- as 关键字, 92
- as 模式, 92
- ASP.NET MVC
  - Forecast'r, 342
  - 控制器, 349–351
  - 模型, 343-344
  - 仓库, 344-348
  - 视图，创建, 352-355
  - 视图帮助程序, 351-352
  - 天气结果, 348
  - Where On Earth ID, 345-346
  - 概述, 341-342
- 程序集特性, 201-202
- 异步工作流，不可变性和, 228
- 特性
  - AbstractClass, 168
  - 自定义, 197-198
  - AbstractClass, 201
  - 程序集特性, 201-202
  - AutoOpen, 202
  - Class, 201
  - Conditional, 200
  - 构造函数, 205-206
  - 创建, 203-205
  - DefaultMember, 202
  - EntryPoint, 198-199
  - GetCustomAttributes() 方法, 205
  - Interface, 201
  - NonSerialized, 202
  - Obsolete, 199-200
  - ParamArray, 200-201
  - Serializable, 202
  - Struct, 201
  - Obsolete, 198-199
  - RequireQualifiedAccess, 107
  - Serializable, 198
  - 自动泛化, 211-212
  - AutoOpen 特性, 202

### B

- 后向组合 (<), 274-275
- 函数周围的香蕉剪辑, 96
- 基类库, 42
- BeginInvoke 方法, 151
- bigint 类型, 38
- 二元运算符, 148
- BinaryTree 类型, 112
- 绑定
  - let, 130, 140
  - 成员, 140
- 位运算符, 40
- birlAttribute 类, 203
- bool 类型, 37
- 布尔类型, 37
- 装箱/取消装箱, 174-177
- 括号，数组, 60
- 浏览器，Silverlight 测试, 362
- 冒泡和赋值, 235-236
- 业务对象, 3
- byref 关键字, 238

### C#

- 调用 F#, 290
- 判别联合, 292-293
- 事件, 288-289
- F# 元组, 290-291
- 函数，传递给 F# 函数, 292
- 列表，从 F# 调用, 284-289
- 方法，调用, 287-288
- 对象，构造, 285-286
- 选项类型, 293-294
- 概述, 283-284
- 记录, 291-292

### C# 2.0

- 2.0, 204
- 数据库, 13
- 筛选器, 13, 15
- Func, 15
- Func<>, 13
- 函数, 211
- IEnumerable<>, 14
- 映射, 13
- Predicate<>, 13
- reduce, 13, 15

### C# 3.0

- Lambda 表达式, 17
- List<>, 16
- 方法，新, 16
- 调用
  - 函数, 209-210
  - 方法, 140-141, 145
  - 接口, 179-180
  - 屏幕, 284-285
- 承载类型, 56
- 强制转换, 171
- 装箱/取消装箱, 174-177
- 向下转换, 172-173
- 灵活类型, 173
- 向上转换, 172
- 更改控制台颜色, 127
- 字符, 42
- choose 函数, 262-263
- Church, Lorenzo, 17
- class 特性, 201
- 类库, 4
- 类标记, 125-126
- 类方法，柯里化, 217

### C

- ClassCastException, 173
- 类
  - 访问修饰符, 155–157
  - BlankAttribute, 203
  - 类标记, 125–126
  - 构造函数方法，创建, 126–131
  - 构造函数，多个, 127
  - 创建, 131
  - DelegatedEvent 类型, 152–154
    - MulticastDelegate, 151
    - 定义, 150
    - 订阅, 150
    - 类型, 151
  - 定义, 49–152
  - 结束标记, 125–126
  - 事件, 149
    - 订阅, 150
  - Exception, 205
  - 字段, 122
    - 可变, 126
    - 静态, 147
    - val 关键字, 126
  - 函数, 211
  - 成员
    - member 关键字, 132
    - 方法, 140–146
    - 属性, 132–140
    - 静态成员, 146–149
  - 方法，定义, 140
  - System.String, 42
  - 类型扩展, 157–158
  - type 关键字, 125
- 子句
  - as, 128
  - elif, 48
  - inherit, 164
- CLI 生产者, 203
- Clojure, 283
- 克隆记录, 121–122
- 闭包, 222
- CMYK（青/品红/黄/黑）颜色, 109
- 集合
  - 数组, 257–258
  - foreach 语句, 258
  - 集合，子集, 258
  - filter 函数, 259
  - 分区, 259–260
- 颜色值, 109
- COM+/企业服务, 4
- 注释, 31–32
  - 文档, 32
  - 文档注释, 32
  - XML 和, 32
  - 多行, 32
  - 单行, 32
- 比较, 174–177
- 比较约束, 188
- 比较运算符, 39–40
- 仅编译时类型约束, 215
- 复杂复合类型
  - 缩写, 105–106
  - 判别联合类型, 109–114
  - 枚举类型, 106–109
  - 记录类型, 119–123
    - 实现, 123
  - 字符串, 114–117
  - 模式匹配和, 118–119
  - 值类型隐式成员, 117–118
- 组件容器, 4
- 复合类型
  - 数组
    - 访问, 61
    - 构造, 60–61
    - 函数, 61–65
    - 使用, 72–73
  - 列表, 65
    - 访问, 68–70
    - 构造, 66–68
    - 方法, 70–72
    - 使用, 72–73
  - 映射
    - 访问, 80–81
    - 构造, 79–80
    - 函数, 81–82
  - 选项类型, 55–58
  - 序列, 57–58
    - 创建, 74–79
  - 集合, 82–84
  - 元组, 58–60
- 组合, 272–273
  - 高级, 278–279
  - 应用, 275–279
  - 后向组合 (<<), 274–275
  - 前向组合 (>>), 273–274
- Conditional 特性, 200
- Console.WriteLine 方法, 129
- 约束
  - 比较, 88–89
  - 约束，十进制, 38
  - 约束，参见类型约束
  - 构造函数约束, 188
- 构造函数
  - 链式, 126–131
  - 创建, 127
  - 定义, 127
  - 委托类型, 164
  - 继承, 163–166
  - 多个, 127
  - 主构造函数, 128
- 复制数据, 129





- 逻辑, 129
- 自身标识符, 128
- 值类型, 116

## C
- 使用服务
  - 服务存根生成, 385-388
  - 编写服务消费者, 388-389
- 自定义特性的使用, 205-206
- 容器, 4
- 控制流表达式, 47
- 继续, 60
- CreateableFactoryFor 函数, 308
- 库里，哈斯凯尔, 20
- 柯里化, 20, 216
- 自定义特性, 197-198
  - 抽象类, 201
  - 程序集特性, 201-202
    - 程序集标题, 202
  - 类, 200
  - 条件性, 200
  - 使用, 205-206
  - 创建, 203-205
  - 默认成员, 202
  - 入口点, 198-199
  - GetCustomAttributes() 方法, 205
  - 接口特性, 201
  - 封送特性, 202
  - 已过时, 199-200
  - 参数数组, 200-201
  - 可序列化, 202
  - 结构, 201
- 自定义比较, 175
- 自定义相等, 175

## D
- 数据绑定
  - 设计时, 368-370
  - 以编程方式, 371-372
- 数据上下文, 232-233
  - 避免, 233-235
  - 冒泡和赋值, 235-236
  - 消息传递, 238-239
  - 按引用传递, 238
  - 引用调用, 236-238
- 自定义数据结构, 8-9
- 数据类型, 247
  - 递归重新定义, 253-254
- 数据...
  - 添加数据, FAR, 304-305
  - 连接，创建, 298
  - 删除操作, 301-302
  - 删除数据, FAR, 305-306
  - 筛选, 300-301
  - 插入操作, 301-302
  - 概述, 297-298
  - 谓词, 304
  - 查询, FAR, 304
  - 读取数据, 299-300
    - FAR, 303-304
  - 表创建, FAR, 308
  - 更新操作, FAR, 301-302
  - 更新查询, FAR, 305
- 更新, 229-230
- 调试, 229-230
- 十进制常量, 38
- 决策, 47-49
- 声明，静态成员, 146
- DeepClone() 方法, 232
- 默认方法, 202
- 定义
  - 接口, 180-181
  - 运算符, 147-148
- 委托约束, 189
- 委托策略, 12-17
- DelegateEvent 类型, 152-154
- 委托, 149
  - 方法和, 287-288
  - 多播委托, 151
  - 多播, 150
  - 类型, 151
- 数据库中的删除操作, 301-302
- 删除数据库数据, FAR, 305-306
- 依赖项, FAR, 306
- 派生类
  - 构造函数, 164
  - 方法，自定义, 169
  - 属性, 164
- Descendents() 方法, 320-321
- 设计模式, 4
- 设计器工具 (Silverlight Toolkit), 366-368
- 破坏性更新运算符, 134
- 指令，预处理器, 33-34
- 判别联合类型, 39
- 不同联合类型, 109-114, 292-293
  - 模式匹配, 110
  - 基于树的结构, 111
- do 表达式, 130
- 文档注释, 32
  - XML 和, 32
- 文档, 3
- DoQuotes, 350
- 向下转换, 172-173
- DRY (不要重复自己), 8
- 鸭子类型, 99
- DumpInternals 方法, 200

## E
- 元素转换, 260
  - choose 函数, 262–263
  - map 函数, 260–262
- elif 子句, 48
- #else 指令, 33
- 在...中封装类型, 249–251
- 结束标记, 25–126
- 相等, 33
- F# 交互式, 33
- EndInvoke 方法, 151
- 企业 Java Bean, 4
- 入口点, 198–199
- 枚举类型, 106–107
- 枚举类型约束, 189
- 相等, 117, 174–177
- Equals 方法, 187
- Equals 方法, 117
- Equals 方法, 174
- Event.add 函数, 154
- Event.filter 函数, 154
- 事件, 210
- 事件, 149, 288–289
  - 进程退出, 150
  - 处理, 150, 189
  - 筛选, 150, 289
- 异常类, 205
- 异常, 50–51, 251–252
  - 引发, 52–53
  - 抛出, 52–53
  - try..., finally, 52
  - try...with, 51
  - 类型，定义, 53
- 显式成员约束, 189–190
- 表达式
  - 控制流, 47
  - do, 130
  - lambda, 222–223
  - let, 130
  - 对象表达式, 181
  - 模式匹配, 86–87
  - 范围, 60, 60
  - 序列, 61
  - 与语句相比, 27–28
- 扩展
  - 成员, 157
  - 方法, 157

## F
- F#
  - 由 C# 调用, 290
  - 词法结构, 31
- F# Silverlight 库, 359, 363–365
- 快速失败, 248
- FAR (F# Active Record)
  - 添加数据, 304–305
  - 删除数据, 305–306
  - 依赖项, 306
  - 库, 308
  - 查询，处理, 309–314
  - 查询数据, 304
  - 查询数据, 303–304
  - 表创建, 308
  - 更新数据, 305
  - 用例, 315
  - 实用程序, 307–308
- FaultyUtilityMethod, 205
- 字段
  - 类, 126
  - 继承, 163–166
  - 可变的, 126
  - 静态的, 147
  - val 关键字, 126
  - 初始化, 121
- FIFO (先进先出), 184
- 筛选, 15
- filter 函数, 259
- 数据库筛选, 300–301
- 一等函数, 218–223
- 灵活类型, 173
- 浮点类型, 40–41
- fold 函数, 265–266
- for 循环, 50
- For 操作，实现, 314–315
- ForEach, 220
- ForEach 语句, 258
- Foreach, 342
  - 控制器, 349
  - DoQuery 操作, 350
  - For 操作, 351
  - 索引操作, 349–350
  - 索引视图, 349
  - 模型, 343–344
  - 仓库，创建, 344–348
  - 视图，创建, 352–355
  - 视图帮助程序, 351–352
  - 天气结果, 348
  - Where On Earth ID, 345–346
- 正向管道运算符 (|>), 273–274
- 正向管道运算符 (|>), 270–271
- 框架库, 291
- FSharpLib, 291
- Func<>, 13
- 函数调用, 209–210
  - 抽象继承, 210
- 事件处理, 210
- 函数指针, 210
- 函数指针, 210
- 函数
  - allHighAndLowAttributes, 321
  - 参数, 211-215
  - 自动泛化, 211-212
  - 泛型类型, 214
  - 部分应用, 215-218
  - 特化类型参数, 215
  - 类型约束, 214
  - Array.create, 60
  - 数组, 62-65
    - 应用操作, 64-65
    - 元函数, 63-64
  - hammocks, 96
  - CF, 211
  - choice, 262-263
  - 类, 211
  - create, 60
  - CreateTableFor, 308
  - 柯里化, 216
  - Event.add, 154
  - Event.filter, 154
  - fill, 259
  - fill 类, 218-223
  - fold, 265-266
  - ForEach, 220
  - getWorldStateChanges, 236
  - 高阶, 17, 219-221
  - inline 关键字, 212-213
  - lambda 演算, 19-20
  - last, 235
  - map, 260-262
  - Map.ofList, 79
  - 映射, 81-82
  - 数学, 210
  - 方法和, 140
  - 模块函数, 258
  - nextPart, 311
  - 运算符, 57-58
  - paramList(), 311
  - ParseCriteria, 310
  - partition, 259-260
  - 传递, 17
  - 传递给 F# 函数, 292
  - 管道, 21-22
  - pow, 218
  - reduce, 218-219
  - reduce, 264-265
  - removeDuplicates, 250
  - 限制, 217-218
  - 返回值, 211-215
  - 运行时创建, 221
    - 闭包, 222
    - lambda 表达式, 222-223
    - 部分应用和, 223
  - scan, 266-267
  - 存储, 221
  - 尾递归优化, 211
  - 类型标注, 213-214
  - 类型推断, 211
  - 类型类, 44
- 函数, 19

## G
- 泛型类型, 214
- 泛型, 9
  - 概述, 183-184
  - 静态解析类型参数，显式成员约束, 189-190
  - 类型约束, 186-187
    - 约束, 188
    - 约束, 188
    - 委托约束, 189
    - 枚举类型约束, 189
    - 相等约束, 187
    - null 约束, 188
    - 引用类型约束, 188-189
    - 类型约束, 187
    - 类型约束, 189
    - 值类型约束, 188-189
  - 类型参数, 185-186
- get() 方法, 133
- GetCustomAttributes() 方法, 205
- GetEnumerator() 方法, 74
- GetHashCode() 方法, 118
- GetHashCode 方法, 174
- getWorldStateChanges 函数, 236
- 受保护块, 30

## H
- 哈希标记, 33-34
- 哈希, 174-177
- 高阶函数, 17, 219-221

## I
- ICloneable 接口, 179
- IComparable 接口, 179
- IComparable.CompareTo() 接口方法, 149
- IDbConnection 接口, 298
- 标识符, 32–33
  - 非法的, 33
  - 自身标识符, 128
- IEnumerable<T>, 14
- IEnumerator, 74
- if 构造, 47–49
- #if 指令, 33
- 非法标识符, 33
- 不可变性, 26–27
  - 不可变集合和, 228
  - 数据突变, 232–239
  - 性能注意事项, 239–245
    - 数组, 242
    - 列表, 239–242
    - 记录, 243
    - 序列, 242–243
    - 字符串, 243–245
    - 元组, 243
  - 不可变类，输出, 228
- 隐式转换, 172
- 索引器属性, 136–140
- 不等式, 117
- 推断相对性, 117
- inherit 子句, 164
- 继承
  - 抽象, 210
  - 转换, 171
  - 装箱/拆箱, 174–177
  - 向下转换, 172–173
  - 灵活类型, 173
  - 向上转换, 172
  - 构造函数, 163–166
  - 字段, 163–166
  - 接口
    - 定义, 180–181
    - 实现, 177–180
    - 方法调用, 179–180
    - 对象表达式, 181
  - 重写和, 166–167
    - 抽象成员, 168–169
    - 密封, 171
  - 概述, 161–162
  - 结构, 117
  - System.Object 类, 162
- 初始化
  - 字段, 121
  - 命名属性, 135–136
  - 属性, 285–286
- 内联
  - 内联 if, 211–213
  - 内联函数, 213
- 输入类型，转换为输出类型, 271
- 输入验证，分区主动模式, 97
- 数据库中的插入操作, 301–302
- 实例，InterestType, 186
- int 属性, 133
- InterestType 实例, 186
- 接口特性, 201
- interface 关键字, 178
- 接口方法，IComparable.CompareTo(), 149
- 接口
  - 定义, 180–181
  - ICloneable, 179
  - IComparable, 179
  - IDbConnection, 298
  - 实现, 177–180
  - 方法
    - 调用, 179–180
    - 定义, 180
  - 属性，定义, 180
  - 查询接口，实现, 313–314
- 内置运算符, 127
- IS-A 关系, 162
- 隔离存储, 568
- iter 方法, 112
- 迭代，foreach 语句, 258

## J-K
- JVM (Java 虚拟机), 361
- 关键字
  - as, 32
  - en, 92
  - with, 134
  - abstract, 168, 170
  - byref, 238
  - inline, 211–213
  - interface, 178
  - member, 132
  - module, 133–135
  - mutable, 116, 126, 131
  - new, 131
  - open, 191–192
  - override, 166
  - protected, 155
  - rec, 218
  - seq, 74
  - then, 47, 127
  - type, 106, 114–115, 125
  - var, 126

## L
- lambda 演算, 17–22
  - 函数, 19–20
- lambda 表达式, 17, 222–223
- 语言范围类型推断, 25





## L

- 叶子元素, 331
- 漏抽象, 342
- leastFactor 函数, 235
- let 绑定, 130
- 方法, 140
- let 表达式, 130
- 词法闭包, 222
- 词法结构, 31
- 库
  - C#, 从 F# 调用, 284–289
  - 从 C# 调用, 289–294
  - 类库, 4
- LIFO (后进先出), 185
- 折线图 (Silverlight 工具包), 365–366
- #line 指令, 33
- 线性数据, 257
- LINQ (语言集成查询), 16
- LINQ to XML
  - 处理 XML, 322–324
  - 查询 XML, 320–322
  - 读取 XML, 318–320
- Linux, Silverlight, 359
- 列表模式, 92
- 列表, 65, 239–242
  - 访问, 68–70
  - 构造, 66–68
  - 方法
    - 应用操作, 71–72
    - 元函数, 70–71
    - 使用, 72–73
- List<>, 17
- 字节数组字面量, 42
- 字面量模式, 90–91
- 字面量值, 44–45
- 本地数据状态安全, 229–232
- 循环
  - for, 50
  - 序列和, 74
  - while/do, 49–50

## M

- 成员类型参数, 186
- 成员
  - 扩展成员, 157
  - member 关键字, 132
- 方法
  - 元数, 142
  - 调用, 140–141
  - 定义, 140
  - 一等公民, 140
  - let 绑定, 140
  - 成员绑定, 140
  - 命名参数, 143–144
  - 可选参数, 144–146
  - 重载, 142–143
  - 返回类型, 141
- 属性, 132–140
  - 索引器属性, 136–140
- 静态
  - 声明, 146
  - 运算符重载, 147–149
  - 类型扩展, 158
- MemoryStream, 325
- 消息传递, 数据突变和, 238–239
- 元函数
  - 元数, 63–64
  - 列表, 70–71
  - 序列, 76–77
- 方法签名, 语法, 168
- 方法
  - 元数, 142
  - BeginInvoke, 151
  - 调用, 140–141, 145
  - 节, 140–284, 285
  - Console.WriteLine, 129
  - DeepClone(), 232
  - 定义, 140
  - 委托, 287–288
  - Descendants(), 320–321
  - DumpInternals(), 200
  - Equals(), 151
  - Equals(), 174
  - Equals(), 117
  - 扩展方法, 157
  - faultyMethod, 205
  - 函数和, 140
  - get(), 133
  - GetCustomAttributes(), 205
  - GetHashCode(), 74
  - GetHashCode(), 174
  - GetHashCode(), 118
  - 接口
    - 调用, 179–180
    - IComparable.CompareTo(), 149
  - iter, 112
  - let 绑定, 140
  - 列表
    - 应用操作, 71–72
    - 元函数, 70–71
  - 成员绑定, 140
  - 命名参数, 143–144
    - 可选参数, 144–146
  - 重载, 142–143
  - override 关键字, 143
    - 参数, 顺序, 143–144
  - 移除, 289
  - 限制, 217–218
  - 返回类型, 141
  - TestMethod(), 199
  - ToString(), 111, 166
- Microsoft.FSharp.Core.LanguagePrimitives, 118
- Microsoft.FSharp.Core.Operators 模块, 运算符, 39
- ML 编程语言, 168
- 模块函数, 258
- module 关键字, 193–195
- 模块
  - 定义, 193–195
  - 引用, 193
  - 右, 359
- 移动平均计算, 372–373
- 多情况主动模式, 96, 99–101
  - XML 和, 330–335
- 多核, 4
- 多行注释, 32
- 多行文本, 151
- MulticastDelegate, 42
- mutable 关键字, 116, 126
  - let 绑定, 131
- 突变。参见数据突变
- map 函数, 260–262
- Map.OfList 函数, 79
- 映射, 对象关系映射, 302–303
- 映射
  - 访问, 80–81
  - 构造, 79–80
  - 函数, 81–92
- 数学函数, 210
- 成员访问, 40
- 成员声明元素, 156
- member 关键字, 132

## N

- 命名参数, 143–144
- 命名模式, 89–90
- 命名属性, 初始化, 135–136
- 命名空间
  - 定义, 192–193
  - 嵌套, 193
  - 引用, 191–192
- nativeint 类型, 39
- 嵌套, 命名空间, 193
- .NET 程序, 不可变性, 26
- new 关键字, 131
- Neward, Ted, 302
- nextParam() 函数, 311
- NilInherit, 302
- NoComparison, 175
- 节点元素, 331
- NonEquality, 175
- NonSerializable 特性, 202
- 表示法, 基于箭头, 168
- null
  - 常量值, 89
  - 约束, 188
  - 参数, 286–287
- 数值类型, 38–40

## O

- 面向对象语言
  - 边缘, 4
  - 目标, 3–4
- 对象关系映射, 302–303
- 对象
  - C#, 构造, 285–286
  - 表达式, 181
  - 反射, 205
- Observable 特性, 198–200
- OCaml, 31
- open 关键字, 191–192
- 运算符
  - 代数, 38
  - 二元, 40
  - 位运算, 48
  - 比较, 39–40
  - 定义, 147–148
  - 破坏性更新运算符, 134
  - Microsoft.FSharp.Core.Operators 模块, 39
  - 重载, 147–149
  - 右结合, 67
  - 一元, 48
- 选项类型, 55–57, 249
  - 从, C#, 293–294
  - 函数, 57–58
- 可选参数, 144–146
- Option<T>, 249
- OR 模式, 90
- ORM 对象关系映射, 302–303
- 重载方法, 142–143
- 重载运算符, 147–149
- override 关键字, 166
- 重写
  - 继承, 和, 166–167
  - 抽象成员, 168–169
  - 默认, 169–171
  - 方法, 117

## P

- 打包
  - 模块
    - 定义, 193–195
    - 引用, 193
  - 命名空间
    - 定义, 192–193
    - 引用, 191–192
    - 引用, 200–201
- ParamAttribute, 200
- paramAnonymizer, 311
- 参数化类型, 184
- 参数
  - 成员类型, 186
  - 命名, 143–144
  - null, 286–287
  - 可选, 144–146
  - 类型参数, 185–186
- paramList() 函数, 311
- 解析树, 309–314
- ParseCriteria, 312–313
- ParseCriteria 函数, 310
- 解析, 语法, 25–26
- 对函数参数的部分应用, 217–218
- 部分函数创建和, 223
- 部分情况主动模式, 96, 97–99
  - XML 和, 336–339
- partition 函数, 259–260
- 按引用传递, 238
- 传递函数, 17
  - 到 F# 函数, 292
- 通过柯里化传递函数和, 238–239
- 模式保护, 94–95
- 模式匹配
  - 判别联合类型, 110
  - 表达式, 86–87
  - 概述, 85–88
  - 结构体和, 118–119
  - 语法, 85–86
- 模式
  - AND, 90
  - as, 92
  - 主动, 95–96
  - 数组, 93
  - 常量模式, 88–89
  - 判别联合, 93
  - 列表, 92
  - 字面量, 90–91
  - 命名, 89–90
  - OR, 90
  - 记录, 93–94
  - 元组, 91
  - 变量绑定, 89–90
  - when 子句, 94
- 性能注意事项, 不可变性和, 239
  - 数组, 242
  - 列表, 239–242
  - 记录, 243
  - 序列, 242–243
  - 字符串, 243–245
  - 结构体, 245
- 对性能敏感的代码, 67
- Petrick, Tomas, 342
- 管道
  - 应用, 275–279
  - 后向管道 (|>), 271–272
  - 转换为, 276–277
  - 前向管道运算符, 270–271
  - 函数, 21–22
- Point 值类型, 115–116
- 指针, 函数指针, 210
- pow 函数, 218
- predicateParser 例程, 310
- 谓词, 304
- Predicate<T>, 13
- 运算符优先级, 33–34
- 前缀, 350
- PRG 模式, 350
- 主构造函数, 128
  - 复制数据, 129
  - 声明, 115
  - 逻辑, 129
- 原始类型, 37
- ProcessBuilder 事件, 150
- 进程
  - LINQ-to-XML, 322–324
  - XML DOM, 328
- 程序范围状态安全, 226–229
- 编程式数据绑定, 371–372
- 属性
  - 访问, 135
  - 声明, 23
  - 定义, 132–133
  - 派生类, 164
  - get() 方法, 133
  - 索引器属性, 136–140
  - 初始化, 285–286
  - int, 133
  - 命名, 初始化, 135–136
  - 只读, 初始化, 133
  - 静态成员定义, 133
  - 静态, 146
  - string, 133
  - TargetSite, 205
- protected 关键字, 155

## Q

- 查询
  - FAR, 304
  - 接口, 实现, 313–314
  - LINQ-to-XML, 320–322
  - 处理, FAR, 309–314
  - XML DOM, 327–328
- queryString, 311

## R

- Rachel, 90
- 引发异常, 52–53
- 引发异常, 数组, 60
- RAG (红/黄/绿) 颜色, 109
- 读/写属性, 成员定义, 133
- 读取数据, 299–300
  - FAR, 303–304
- 读取 XML
  - LINQ-to-XML, 318–320
  - XML DOM, 326–327
- rec 关键字, 218
- 记录类型, 93–94
- 记录类型, 119–123
  - 克隆记录, 121–122
  - 隐式成员, 123
- 记录
  - 从 C#, 291–292
  - 克隆, 121–122
  - 不可变性, 243
- 递归函数, 218–219
- 递归重定义数据类型, 253–254
- reduce 函数, 264–265
- reduce 调用, 236–238
- 引用类型约束, 188–189
- ReferenceEquality, 175
- 引用, 按引用传递, 238
- 引用类型
  - 模块, 193
  - 命名空间, 191–192
  - 反射对象, 205
- remove 方法, 289
- removeDuplicates 函数, 250
- 存储库, Forecast, 创建, 344–348
- RequiresQualifiedAccess 特性, 107
- 限制
  - 函数, 217–218
  - 方法, 217–218
  - 返回类型, 方法, 141
- 返回值, 211–215
- RIA (富互联网应用程序), 357
- 右结合运算符, 67
- 运行时
  - 函数创建, 221
  - 闭包, 222
  - Lambda 表达式, 222–223
  - 部分应用和, 223
  - 前置条件, 248

## S

- scan 函数, 266–267
- Scheme, 283
- 作用域, 113
- 搜索, 13
- 搜索者, 128
- seq 关键字, 74
- seq 模块
  - 序列表达式, 61
- SequenceFrom, 重载, 314
- 序列, 74–79
  - 应用操作, 78–79
  - 不可变性和, 242–243
  - 循环, 74
- Seq 模块, 76–77
- Serializable 特性, 198, 202
- 服务控制器
  - 帮助, 381–382
  - 渲染天气, 381
- 面向服务架构。参见 SOA (面向服务架构)
- 服务存根生成, 385–388
- 服务, 4
  - 组合
    - 服务存根生成, 385–388
    - 编写服务存根消费者, 388–389
  - 领域模型, 380
  - 天气服务
    - 合约, 378–379
    - 实现, 383
    - 服务控制器, 381–382
    - 服务主机实现, 383–385
- 集合, 82–83
- 有意义的空白, 34–35
- Silverlight
  - 应用程序, 361–363
  - 数据绑定, 368–370
  - 设计时, 368–370
  - 编程式, 371–372
  - 开发者要求, 359–360
  - F# Silverlight 库, 359, 363–365
  - 隔离存储, 358





## S

- Linux, 359
- 移动平均计算, 372–373
- 概述, 337–358
- Silverlight 工具包, 359
  - 区域图, 363–366
  - 设计器工具, 366–368
  - 折线图, 365–366
  - 软件运行时, 359–360
  - 测试浏览器, 362
  - XAML, 362–363
  - XAP, 362
- Silverlight 应用程序模板向导, 361–362
- 单用例操作模式, 96–97
- 单行注释, 32
- SOA (面向服务的架构), 4, 377
- SpecificCall, 310
- 特异性, 248–254
- SpecFlow, 312
- Spring, 4
- SQL (结构化查询语言), 297–298
  - 命令对象, 执行, 313
- StackOverflowException, 219
- 状态, 225–226
  - 在类型中封装, 249–251
  - 状态流, 252–253
- 无状态
  - 本地数据, 229–232
  - 程序范围, 226–229
- 语句
  - foreach, 258
  - 与表达式相比, 27–28
- 静态字段, 147
- 静态方法
  - 声明, 146
  - 运算符重载, 147–149
- 静态属性, 146
- 静态解析的类型参数, 215
  - 显式成员约束, 189–190
- 存储函数, 221
- 策略, 10–12, 102
- 策略模式, 12–17
- 字符串属性, 133
- 字符串类型, 42
- 字符串, 串联, 42
- Struct 特性, 201
- 结构体
  - 不可变性与, 243–245
  - 继承, 117
  - 不可变性与, 118–119
  - 值类型隐式成员, 117–118
  - 值类型, 114
- 结构等价, 58
- StructuralComparison, 175
- StructureEquality, 175
- 订阅委托/事件, 150, 289
- 子集, 258
  - 筛选函数, 259
  - 分区函数, 259–260
- 语法, 24, 33
  - 数组, 61
  - 方法签名, 168
  - 解析, 25–26
  - 模式匹配, 85–86
- System.Collections.IStructuralEquatable 接口, 175
- System.IEquatable, 175
- System.Object 类, 继承, 162
- System.String 类, 42

## T

- 表, 创建, 308
- 尾递归优化, 211
- TargetSite 属性, 205
- TestMethod() 方法, 199
- then 关键字, 47, 127
- 抛出异常, 52–53
- ToString() 方法, 111, 166
- 翻译函数, 262
  - choose 函数, 262–263
  - map 函数, 260–262
- 基于树的结构, 区分联合与, 111
- try...finally 块, 52
- try...with 块, 51
- 元组模式, 91
- 元组, 与模式匹配, 119
- 元组, 58–60
  - 不可变性与, 243
  - 在 C# 程序中, 290–291
- 类型缩写, 105–106
- 类型注解, 函数, 213–214
- 类型约束, 186–187, 214
  - 比较约束, 188
  - 构造函数约束, 185
  - 构造函数约束, 188
  - 委托约束, 189
  - 枚举类型约束, 189
  - 相等约束, 187
  - null 约束, 188
  - 引用类型约束, 188–189
  - 类型约束, 187
  - 非托管约束, 189
  - 值类型约束, 188–189
- 类型声明语法, 23
- 类型扩展, 157–158
  - 内置扩展, 157
  - 成员访问, 158
- 类型推断, 22–26, 184, 211
  - 语言范围, 25
- type 关键字, 106
  - 类, 125
  - 值类型, 114–115
- 类型参数, 185–186
  - 成员类型参数, 186
- 类型安全, 11
- 类型安全集合, 184
- 类型
  - 访问修饰符, 156
  - 类型不明确的数据, 247–248
  - bigint 类型, 38
  - bool 类型, 37
  - 布尔值, 37
  - 装箱, 56
  - 复杂复合
    - 缩写, 105–106
    - 区分联合类型, 109–114
    - 枚举类型, 106–109
    - 记录类型, 119–123
    - 结构体, 114–119
  - 复合
    - 选项, 55–58
    - 元组, 58–60
  - DelegateEvent, 152–154
  - 委托, 151
  - 领域类型, 3
  - 封装状态, 249–251
  - 枚举类型, 106–109
  - 异常定义, 53
  - 灵活, 173
  - 浮点数, 40–41
  - 语言范围类型推断, 26
  - nativeint 类型, 39
  - 数值类型, 38–40
  - 选项类型, 249
  - 参数化, 184
  - PDT (用户定义类型), 3–4
  - 未初始化的定义类型, 3–4
  - 单位, 43
  - 单位, 43–44

## U

- UDT (用户定义类型), 3–4
- 一元运算符, 148
- nativeint 类型, 39
- 拆箱调用, 174
- 下划线 (_) 作为通配符, 86
- 单位类型, 43
- 单位类型, 43–44
- 非托管约束, 189
- 向上转换运算符, 68
- 向上转换, 172
- 数据库中的更新操作, 301–302
- 更新运算符, 破坏性更新运算符, 134
- 更新数据库数据, FAR, 305
- updateFailure 函数, 44
- 实用程序, 参数化, 311
- 实用程序, FAR, 307–308

## V

- vsi 关键字, 126
- 验证, 抽象化, 18
- 值类型约束, 188–189
- 值类型
  - 构造函数, 116
  - 创建, 114–115
  - 隐式成员, 117–118
  - Point, 115–116
  - 结构体, 114
- 变量绑定模式, 89–90
- 《计算机科学的越南》, 302
- Visual Studio
  - 项目模板, 360–361
  - Silverlight
    - 应用程序, 361–363
    - F# Silverlight 库, 363–365
    - 在浏览器中测试, 362
    - XAML, 362–363
    - XAP, 362

## W

- WCF (Windows Communication Foundation), 202
- 天气预报网站, 342
  - 控制器, 349
  - For 操作, 351
  - DoQuery 操作, 350
  - index 操作, 349–350
  - 设置, 349
  - 模型, 343–344
  - 仓库, 创建, 344–348
  - 视图, 创建, 352–355
  - 视图帮助程序, 351–352
  - 天气结果, 348
  - Where On Earth ID, 345–346
- 天气服务
  - 协定, 378–379
  - 服务控制器
    - 帮助, 381–382
    - 实现, 382
    - 渲染天气, 381
    - 服务主机实现, 383–385
  - 服务实现, 383
- when 子句, 94
- Where On Earth ID, 345–346
- while/do 循环, 34–35
- 通配符字符, 54–55
- 通配符字符, 部分用例活动模式, 98
- 通配符子句, 90
- 通配符模式, 52
- 通配符 (_), 86
- with 关键字, 134
- WPF (Windows Presentation Framework), 360
- 写入 XML, 325
- XAML, 325
- XML DOM, 329

## X-Z

- XML, 362–363
  - 文件, 360
  - 资源, 369–370
  - Silverlight, 361–363
- XAP 文件, 358, 362
- XAttribute 对象, 321
- XDocuments, 319–322
- XElement, 323
- XML DOM, 325–326
  - 处理 XML, 328
  - 查询 XML, 327–328
  - 读取 XML, 326–327
  - 写入 XML, 327
- XML (可扩展标记语言)
  - 活动模式, 329–330
  - 多播, 330–335
  - 部分用例, 336–339
  - 文档注释与, 32
- LINQ-to-XML, 读取 XML, 318–320
- 概述, 317–318
- 处理
  - LINQ-to-XML, 322–324
  - XML DOM, 328
- 读取, LINQ-to-XML 与, 318–320
- 写入, 325
- 到内存, 325
- XML DOM, 329
- XmlDocument 对象, 326
- XmlReader 对象, 326
- XmlWriter, 327
- 零位模式初始化, 116

