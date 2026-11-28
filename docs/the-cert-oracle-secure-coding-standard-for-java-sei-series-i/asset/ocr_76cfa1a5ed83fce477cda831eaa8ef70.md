```
protected final Object readResolve() throws NotSerializableException {
    return INSTANCE;
}
}
public class NumberData extends Number {
// ...
}
```

This compliant solution uses composition rather than extension of the Number class.
More information on singleton classes is available in rule MSC07-J.

# Noncompliant Code Example

This noncompliant code example uses a custom-defined readObject() method but fails to perform input validation after deserialization. The design of the system requires the maximum ticket number of any lottery ticket to be 20,000. However, an attacker can manipulate the serialized array to generate a different number on deserialization.

```
public class Lottery implements Serializable {
    private int ticket = 1;
    private SecureRandom draw = new SecureRandom();

    public Lottery(int ticket) {
        this.ticket = (int) (Math.abs(ticket % 20000) + 1);
    }

    public int getTicket() {
        return this.ticket;
    }

    public int roll() {
        this.ticket = (int) ((Math.abs(draw.nextInt()) % 20000) + 1);
        return this.ticket;
    }

    public static void main(String[] args) {
        Lottery l = new Lottery(2);
        for (int i = 0; i < 10; i++) {
            l.roll();
            System.out.println(l.getTicket());
        }
    }
}
```