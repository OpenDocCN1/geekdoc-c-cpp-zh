```
// Does not compare with first day of week any longer;
// Uses default comparison with epoch
return super.after(when);
}

@Override public int compareTo(Calendar anotherCalendar) {
    return compareDays(
        super.getCalendarImplementation().getFirstDayOfWeek(),
        anotherCalendar.getFirstDayOfWeek());
}

private int compareDays(int currentFirstDayOfWeek,
                        int anotherFirstDayOfWeek) {
    return (currentFirstDayOfWeek > anotherFirstDayOfWeek ? 1
        : (currentFirstDayOfWeek == anotherFirstDayOfWeek ? 0 : -1;
}

public static void main(String[] args) {
    CalendarImplementation cil = new CalendarImplementation();
    cil.setTime(new Date());
    // Day of last Sunday (before now)
    cil.set(Calendar.DAY_OF_WEEK, Calendar.SUNDAY);

    CalendarImplementation ci2 = new CalendarImplementation();
    CompositeCalendar c = new CompositeCalendar(cil);
    // expected to print true
    System.out.println(c.after(ci2));
}
}
```

Note that each method of the class ForwardingCalendar redirects to methods of the contained CalendarImplementation class, from which it receives return values; this is the forwarding mechanism. The ForwardingCalendar class is largely independent of the implementation of the class CalendarImplementation. Consequently, future changes to CalendarImplementation are unlikely to break ForwardingCalendar and are also unlikely to break CompositeCalendar. Invocations of the overriding after() method of CompositeCalendar perform the necessary comparison by using the CalendarImplementation.compareTo() method as required. Using super.after(when) forwards to ForwardingCalendar, which invokes the CalendarImplementation.after() method as required. As a result, java.util.Calendar.after() invokes the Calendar.compareTo() method as required, resulting in the program correctly printing true.

# Risk Assessment

Modifying a superclass without considering the effect on subclasses can introduce vulnerabilities. Subclasses that are developed without awareness of the superclass implementation