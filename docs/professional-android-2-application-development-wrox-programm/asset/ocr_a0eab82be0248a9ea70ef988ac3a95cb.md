# # Implementing an AIDL Interface

AIDL supports the following data types:

+   - Java language primitives (int, boolean, float, char, etc.).
+   - String and CharSequence values.
+   - List (including generic) objects, where each element is a supported type. The receiving class will always receive the List object instantiated as an ArrayList.
+   - Map (not including generic) objects, when every key and element is of a supported type. The receiving class will always receive the Map object instantiated as a HashMap.
+   - AIDL-generated interfaces (covered later). An import statement is always needed for these.
+   - Classes that implement the Parcelable interface (covered next). An import statement is always needed for these.

The following sections demonstrate how to make your application classes AIDL-compatible by implementing the Parcelable interface, before creating an AIDL interface definition and implementing it within your Service.

# # Passing Class Objects as Parcelables

For non-native objects to be passed between processes, they must implement the Parcelable interface. This lets you decompose your objects into primitive types stored within a Parcel that can be marshaled across process boundaries.

Implement the writeToParcel method to decompose your class object, then implement the public static Creator field (which implements a new Parcelable.Creator class), which will create a new object based on an incoming Parcel.

Listing 15-6 shows a basic example of using the Parcelable interface for the Quake class you've been using in the ongoing Earthquake example.

![](bbox=[0.03, 0.7, 0.1, 0.75])

# ## LISTING 15-6: Making the Quake class a Parcelable

```
package com.paad.earthquake;

import java.util.Date;
import android.location.Location;
import android.os.Parcel;
import import android.os.Parcelable;

public class Quake implements Parcelable {
    private Date date;
    private Location details;
    private double magnitude;
    private String link;
```