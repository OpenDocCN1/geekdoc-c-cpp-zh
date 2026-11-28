

```java
public static void main(String[] args) {
    CaseInsensitiveString cis = new CaseInsensitiveString("Java");
    String s = "java";
    System.out.println(cis.equals(s)); // Returns true
    System.out.println(s.equals(cis)); // Returns false
}
```

由于对 String 对象进行操作，CaseInsensitiveString.equals() 方法违反了第二个协定要求（对称性）。由于存在不对称性，对于仅大小写不同的 String 对象 s 和 CaseInsensitiveString 对象 cis，cis.equals(s) 返回 true，而 s.equals(cis) 返回 false。

## 合规解决方案

在这个合规解决方案中，CaseInsensitiveString.equals() 方法被简化为仅对 CaseInsensitiveString 类的实例进行操作，从而保持了对称性。

```java
public final class CaseInsensitiveString {
    private String s;

    public CaseInsensitiveString(String s) {
        if (s == null) {
            throw new NullPointerException();
        }
        this.s = s;
    }

    public boolean equals(Object o) {
        return o instanceof CaseInsensitiveString &&
               ((CaseInsensitiveString)o).s.equalsIgnoreCase(s);
    }

    public int hashCode() {/* ... */}

    public static void main(String[] args) {
        CaseInsensitiveString cis = new CaseInsensitiveString("Java");
        String s = "java";
        System.out.println(cis.equals(s)); // Returns false now
        System.out.println(s.equals(cis)); // Returns false now
    }
}
```

## 不合规代码示例（传递性）

这个不合规代码示例定义了一个扩展 Card 类的 XCard 类。

```java
public class Card {
    private final int number;

    public Card(int number) {
        this.number = number;
    }

    public boolean equals(Object o) {
        if (!(o instanceof Card)) {
            return false;
        }

        Card c = (Card)o;
        return c.number == number;
    }

    public int hashCode() { /* ... */ }
}

class XCard extends Card {
    private String type;

    public XCard(int number, String type) {
        super(number);
        this.type = type;
    }

    public boolean equals(Object o) {
        if (!(o instanceof Card)) {
            return false;
        }

        // Normal Card, do not compare type
        if (!(o instanceof XCard)) {
            return o.equals(this);
        }

        // It is an XCard, compare type as well
        XCard xc = (XCard)o;
        return super.equals(o) && xc.type == type;
    }

    public int hashCode() { /* ... */ }

    public static void main(String[] args) {
        XCard p1 = new XCard(1, "type1");
        Card p2 = new Card(1);
        XCard p3 = new XCard(1, "type2");
        System.out.println(p1.equals(p2)); // Returns true
        System.out.println(p2.equals(p3)); // Returns true
        System.out.println(p1.equals(p3)); // Returns false
        // violating transitivity
    }
}
```

在这个不合规代码示例中，p1 和 p2 相等，p2 和 p3 相等，但 p1 和 p3 不相等，违反了传递性要求。问题在于 Card 类不知道 XCard 类的存在，因此无法确定 p2 和 p3 的 type 字段具有不同的值。

## 合规解决方案

不幸的是，在这种情况下，不可能在子类中添加值或字段来扩展可实例化的类（与抽象类相对），同时仍保持 equals() 协定。应使用组合而非继承来达到预期效果 [Bloch 2008]。这个合规解决方案采用了这种方法，通过在 XCard 类中添加一个私有 card 字段并提供一个公共 viewCard() 方法。

```java
class XCard {
    private String type;
    private Card card; // Composition

    private XCard(int number, String type) {
        card = new Card(number);
        this.type = type;
    }

    public Card viewCard() {
        return card;
    }

    public boolean equals(Object o) {
        if (!(o instanceof XCard)) {
            return false;
        }

        XCard cp = (XCard)o;
        return cp.card.equals(card) && cp.type.equals(type);
    }

    public int hashCode() { /* ... */ }

    public static void main(String[] args) {
        XCard p1 = new XCard(1, "type1");
        Card p2 = new Card(1);
        XCard p3 = new XCard(1, "type2");
        XCard p4 = new XCard(1, "type1");
        System.out.println(p1.equals(p2)); // Prints false
        System.out.println(p2.equals(p3)); // Prints false
        System.out.println(p1.equals(p3)); // Prints false
        System.out.println(p1.equals(p4)); // Prints true
    }
}
```

## 不合规代码示例（一致性）

统一资源定位符（URL）既指定资源的位置，也指定访问资源的方法。根据类 URL 的 Java API 文档 [API 2006]：

如果两个 URL 对象具有相同的协议、引用等效的主机、在主机上具有相同的端口号以及相同的文件和文件片段，则它们相等。

如果两个主机名都可以解析为相同的 IP 地址，则认为两个主机等效；否则，如果任一主机名无法解析，则主机名必须不区分大小写地相等；或者两个主机名都等于 null。

已知 equals() 方法的定义行为与 HTTP 中的虚拟主机不一致。

虚拟主机允许 Web 服务器在同一台计算机上托管多个网站，有时共享相同的 IP 地址。不幸的是，在设计 URL 类时未预料到这种技术。因此，当两个完全不同的 URL 解析为相同的 IP 地址时，URL 类认为它们相等。

与 URL 对象的 equals() 方法相关的另一个风险是，其在连接互联网时使用的逻辑与断开连接时不同。连接互联网时，equals() 方法遵循 Java API 中描述的步骤；断开连接时，它对两个 URL 执行字符串比较。因此，URL.equals() 方法违反了 equals() 的一致性要求。

考虑一种违规情况，它允许组织的员工通过 http://mailwebsite.com 访问外部邮件服务。该应用程序的设计旨在通过充当临时防火墙来拒绝访问其他网站。然而，狡猾或恶意的用户仍然可以访问非法网站 http://illegitimatewebsite.com，前提是该网站与合法网站托管在同一台计算机上，因此共享相同的 IP 地址。更糟糕的是，攻击者可以注册多个网站（用于网络钓鱼目的），直到其中一个在同一台计算机上注册，从而击败防火墙。

```java
public class Filter {
    public static void main(String[] args) throws MalformedURLException {
        final URL allowed = new URL("http://mailwebsite.com");
        if (!allowed.equals(new URL(args[0]))) {
            throw new SecurityException("Access Denied");
        }
        // Else proceed
    }
}
```

## 合规解决方案（字符串）

这个合规解决方案比较两个 URL 的字符串表示，从而避免了 URL.equals() 的陷阱。

```java
public class Filter {
    public static void main(String[] args) throws MalformedURLException {
        final URL allowed = new URL("http://mailwebsite.com");
        if (allowed.toString().equals(new URL(args[0]).toString())) {
            throw new SecurityException("Access Denied");
        }
        // Else proceed
    }
}
```

这个解决方案仍然存在问题。字符串表示不同的两个 URL 仍可以引用同一资源。但是，在这种情况下，该解决方案会安全地失败，因为 equals() 协定得以保持，系统永远不会错误地接受恶意 URL。

## 合规解决方案（URI.equals()）

统一资源标识符（URI）包含用于标识资源的字符字符串；这是比 URL 更一般的概念。java.net.URI 类提供基于字符串的 equals() 和 hashCode() 方法，满足 Object.equals() 和 Object.hashCode() 的一般协定；它们不调用主机名解析，不受网络连接影响。URI 还提供 URL 所不具备的规范化和标准化方法。最后，URI.toURL() 和 URL.toURI() 方法在两个类之间提供了易于转换。程序应使用 URLs

