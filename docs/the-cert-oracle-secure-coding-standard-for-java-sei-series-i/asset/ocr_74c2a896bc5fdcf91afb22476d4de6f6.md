```
class Coordinates {
    private int x;
    private int y;

    public class Point {
        public void getPoint() {
            System.out.println("(" + x + "," + y + ")");
        }
    }
}

class AnotherClass {
    public static void main(String[] args) {
        Coordinates c = new Coordinates();
        Coordinates.Point p = c.new Point();
        p.getPoint();
    }
}
```

# Compliant Solution

Use the private access specifier to hide the inner class and all contained methods and constructors.

```
class Coordinates {
    private int x;
    private int y;

    private class Point {
        private void getPoint() {
            System.out.println("(" + x + "," + y + ")");
        }
    }
}

class AnotherClass {
    public static void main(String[] args) {
        Coordinates c = new Coordinates();
        Coordinates.Point p = c.new Point(); // fails to compile
        p.getPoint();
    }
}
```

Compilation of AnotherClass now results in a compilation error because the class attempts to access a private nested class.