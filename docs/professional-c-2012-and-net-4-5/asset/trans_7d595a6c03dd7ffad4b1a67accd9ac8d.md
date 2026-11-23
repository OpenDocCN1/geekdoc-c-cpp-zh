

本章从一个简单的 LINQ 查询开始，然后深入探讨 LINQ 的全部潜力。C# 语言提供集成查询语言，该语言会被转换为方法调用。本节向你展示转换的样子，以便你可以使用 LINQ 的所有可能性。

## 列表和实体

本章中的 LINQ 查询是在包含 1950 年至 2011 年一级方程式冠军的集合上执行的。此数据需要使用实体类和列表进行准备。

对于实体，定义了 Racer 类型。Racer 定义了多个属性和一个重载的 ToString 方法，用于以字符串格式显示车手。该类实现了 IFormattable 接口以支持不同的格式字符串变体，以及 IComparable<Racer> 接口，该接口可用于根据 LastName 对车手列表进行排序。对于更高级的查询，Racer 类不仅包含 FirstName、LastName、Wins、Country 和 Starts 等单值属性，还包含 Cars 和 Years 等多值属性。Years 属性列出了锦标赛冠军的所有年份。一些车手赢得过不止一个冠军。Cars 属性用于列出车手在冠军年份期间使用的所有汽车（代码文件 DataLibrary/Racer.cs）：

```
using System;
using System.Collections.Generic;

namespace Wrox.ProCSharp.LINQ
{
    [Serializable]
    public class Racer : IComparable<Racer>, IFormattable
    {
        public Racer(string firstName, string lastName, string country,
            int starts, int wins, int[] years, string[] cars)
        {
            this.FirstName = firstName;
            this.LastName = lastName;
            this.Country = country;
            this.Starts = starts;
            this.Wins = wins;
            this.Years = new List<int>(years);
            this.Cars = new List<string>(cars);
        }

        public string FirstName {get; set;}
        public string LastName {get; set;}
        public int Wins {get; set;}
        public string Country {get; set;}
        public int Starts {get; set;}
        public IEnumerable<int> Years { get; private set; }
        public IEnumerable<string> Cars { get; private set; }

        public override string ToString()
        {
            return String.Format("{0} {1}", FirstName, LastName);
        }

        public int CompareTo(Racer other)
        {
            if (other == null) return -1;
            return string.Compare(this.LastName, other.LastName);
        }

        public string ToString(string format)
        {
            return ToString(format, null);
        }

        public string ToString(string format, IFormatProvider formatProvider)
        {
            switch (format)
            {
                case null:
                case "N":
                    return ToString();

                case "F":
                    return FirstName;

                case "L":
                    return LastName;

                case "C":
                    return Country;

                case "W":
                    return Wins.ToString();

                case "S":
                    return Starts.ToString();

                case "A":
                    return String.Format("{0} {1}, {2}; starts: {3}; wins: {4}*",
                        FirstName, LastName, Country, Starts, Wins);

                default:
                    throw new FormatException(String.Format(
                        "Format '{0}' not supported", format));
            }
        }
    }
}
```

第二个实体类是 Team。该类仅包含名称和构造锦标赛的年份数组。类似于车手锦标赛，每年最佳车队也有构造锦标赛（代码文件 DataLib/Team.cs）：

```
[Serializable]
public class Team
{
    public Team(string name, params int[] years)
    {
        this.Name = name;
        this.Years = new List<int>(years);
    }

    public string Name { get; private set; }
    public IEnumerable<int> Years { get; private set; }
}
```

Formula1 类在 GetChampions 方法中返回车手列表。该列表填充了 1950 年至 2011 年的所有一级方程式冠军（代码文件 DataLib/Formula1.cs）：

```
using System.Collections.Generic;

namespace Wrox.ProCSharp.LINQ
{
    public static class Formula1
    {
        private static List<Racer> racers;

        public static IList<Racer> GetChampions()
        {
            if (racers == null)
            {
                racers = new List<Racer>(40);
                racers.Add(new Racer("Nino", "Farina", "Italy", 33, 5,
                    new int[] { 1950 }, new string[] { "Alfa Romeo" }));
                racers.Add(new Racer("Alberto", "Ascari", "Italy", 32, 10,
                    new int[] { 1952, 1953 }, new string[] { "Ferrari" }));
                racers.Add(new Racer("Juan Manuel Fangio", "Argentina", 51, 24,
                    new int[] { 1951, 1954, 1955, 1956, 1957 },
                    new string[] { "Alfa Romeo", "Maserati", "Mercedes", "Ferrari" }));
                racers.Add(new Racer("Mike", "Hawthorn", "UK", 45, 3,
                    new int[] { 1958 }, new string[] { "Ferrari" }));
                racers.Add(new Racer("Phil", "Hill", "USA", 38, 3, new int[] { 1961 },
                    new string[] { "Ferrari" }));
                racers.Add(new Racer("John", "Surtees", "UK", 11, 6,
                    new int[] { 1964 }, new string[] { "Ferrari" }));
                racers.Add(new Racer("Jim", "Clark", "UK", 72, 25,
                    new int[] { 1963, 1965 }, new string[] { "Lotus" }));
                racers.Add(new Racer("Jack", "Brabham", "Australia", 125, 14,
                    new int[] { 1959, 1960, 1966 }));
                racers.Add(new Racer("Denny", "Hulme", "New Zealand", 112, 8,
                    new int[] { 1967 }, new string[] { "Brabham" }));
                racers.Add(new Racer("Graham", "Hill", "UK", 176, 14,
                    new int[] { 1962, 1968 }, new string[] { "BRM", "Lotus" }));
                racers.Add(new Racer("Jochen", "Rindt", "Austria", 60, 6,
                    new int[] { 1970 }, new string[] { "Lotus" }));
                racers.Add(new Racer("Jackie", "Stewart", "UK", 99, 27,
                    new int[] { 1969, 1971, 1973 },
                    new string[] { "Matra", "Tyrrell" }));
                // ...
                return racers;
            }
        }

        private static List<Team> teams;

        public static IList<Team> GetConstructorChampions()
        {
            if (teams == null)
            {
                teams = new List<Team>
                {
                    new Team("Vanwall", 1958),
                    new Team("Cooper", 1959, 1960,
                        new int[] { 1964, 1967, 1975, 1976, 1977, 1979, 1982,
                            1983, 1986, 1991, 1995, 2001, 2002, 2003, 2004, 2007, 2008,
                            2009, 2010 }),
                    new Team("BRM", 1962),
                    new Team("Lotus", 1963, 1965, 1968, 1970, 1972, 1973, 1978),
                    new Team("Brabham", 1966, 1967),
                    new Team("Matra", 1969),
                    new Team("Tyrrell", 1971),
                    new Team("McLaren", 1974, 1984, 1985, 1988, 1989, 1990, 1991, 1998),
                    new Team("Williams", 1980, 1981, 1986, 1987, 1992, 1993, 1994, 1996),
                    new Team("Brabham", 1995),
                    new Team("Renault", 2005, 2006),
                    new Team("Brawn GP", 2009),
                    new Team("Red Bull Racing", 2010, 2011)
                };
            }
            return teams;
        }
    }
}
```

## LINQ 查询

使用这些准备好的列表和实体，你可以执行 LINQ 查询——例如，按胜场数最高排序获取所有来自巴西的世界冠军的查询。要完成此任务，你可以使用 List<T> 类的方法，例如 FindAll 和 Sort 方法。但是，使用 LINQ 时，一旦你习惯了，就会有更简单的语法（代码文件 LINQ Intro/Program.cs）：

```
private static void LinqQuery()
{
    var query = from r in Formula1.GetChampions()
                where r.Country == "Brazil"
                orderby r.Wins descending
                select r;

    foreach (Racer r in query)
    {
        Console.WriteLine("{0:A1}", r);
    }
}
```

此查询的结果显示按胜场数排序的来自巴西的世界冠军：

- 艾尔顿·塞纳, 巴西; 开赛次数: 161, 胜场: 41
- 纳尔逊·皮奎特, 巴西; 开赛次数: 204, 胜场: 23
- 埃默森·菲蒂帕尔迪, 巴西; 开赛次数: 143, 胜场: 14

### 语句

```
from r in Formula1.GetChampions()
where r.Country == "Brazil"
orderby r.Wins descending
select r;
```

是 LINQ 查询。from、where、orderby、descending 和 select 子句是此查询中的预定义关键字。

查询表达式必须以 from 子句开头，并以 select 或 group 子句结尾。在中间，你可以选择使用 where、orderby、join、let 和其他 from 子句。

> 注意 变量 query 只是被赋予了 LINQ 查询。查询并非由此赋值执行，而是在使用 foreach 循环访问查询时立即执行。这将在“延迟查询执行”部分中更详细地讨论。

