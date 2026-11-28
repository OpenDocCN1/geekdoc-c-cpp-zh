```
```java
// Initialize to Monday
protected Day initialValue() {
    return Day.MONDAY;
}
}

private static Day currentDay() {
    return days.get();
}
}

public static void setDay(Day newDay) {
    days.set(newDay);
}
}

// Performs some thread-specific task
public void threadSpecificTask() {
    // Do task ...
}
}

public final class DiaryPool {
    final int num0FThreads = 2; // Maximum number of threads allowed in pool
    final Executor exec;
    final Diary diary;

    DiaryPool() {
        exec = (Executor) Executors.newFixedThreadPool(num0FThreads);
        diary = new Diary();
    }
}

    public void doSomething1() {
        exec.execute(new Runnable() {
            @Override public void run() {
                diary.setDay(Day.FRIDAY);
                diary.threadSpecificTask();
            }
        });
    }
}

    public void doSomething2() {
        exec.execute(new Runnable() {
            @Override public void run() {
                diary.threadSpecificTask();
            }
        });
    }
}
```
```