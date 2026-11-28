# Compliant Solution

When serializing a class that contains sensitive data, programs must ensure that sensitive data is omitted from the serialized form. This includes suppressing both serialization of data members that contain sensitive data and serialization of references to nonserializable or sensitive objects.

This compliant solution both avoids the possibility of incorrect serialization and protects sensitive data members from accidental serialization by declaring the relevant members as transient so that they are omitted from the list of fields to be serialized by the default serialization mechanism.

```
public class Point {
    private transient double x; // declared transient
    private transient double y; // declared transient
    public Point(double x, double y) {
        this.x = x;
        this.y = y;
    }
    public Point() {
        // no-argument constructor
    }
}

public class Coordinates extends Point implements Serializable {
    public static void main(String[] args) {
        try {
            Point p = new Point(5,2);
            FileOutputStream fout = new FileOutputStream("point.ser");
            ObjectOutputStream oout = new ObjectOutputStream(fout);
            oout.writeObject(p);
            oout.close();
        } catch (Exception e) {
            // Forward to handler
        } finally {
            if (fout != null) {
                try {
                    fout.close();
                } catch (IOException x) {
                    // handle error
                }
            }
        }
    }
}
```