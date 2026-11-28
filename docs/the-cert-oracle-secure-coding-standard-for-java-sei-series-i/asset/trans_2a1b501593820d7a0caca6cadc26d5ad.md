

```
throw new IllegalArgumentException(
    "Transfer cannot be completed"
);
}
ba.balanceAmount += amount;
this.balanceAmount -= amount;
}
}
public static void initiateTransfer(final BankAccount first,
    final BankAccount second, final double amount) {
Thread transfer = new Thread(new Runnable() {
    public void run() {
    first.depositAmount(second, amount);
    }
});
transfer.start();
}
```

此类的对象容易发生死锁。拥有两个银行账户的攻击者可以构造两个线程，从两个不同的 BankAccount 对象实例 a 和 b 发起余额转账。例如，考虑以下代码：

```
BankAccount a = new BankAccount(5000);
BankAccount b = new BankAccount(6000);
initiateTransfer(a, b, 1000); // starts thread 1
initiateTransfer(b, a, 1000); // starts thread 2
```

每个转账都在其自身的线程中执行。第一个线程通过将金额存入账户 b 然后从账户 a 提取相同金额，以原子方式将金额从 a 转移到 b。第二个线程执行反向操作；也就是说，它将金额从 b 转移到 a。在执行 depositAmount() 时，第一个线程获取对象 a 的锁。第二个线程可能在第一个线程之前获取对象 b 的锁。随后，第一个线程将请求对象 b 的锁，该锁已由第二个线程持有。第二个线程将请求对象 a 的锁，该锁已由第一个线程持有。这构成了死锁条件，因为两个线程都无法继续。

此不合规代码示例可能会死锁，也可能不会，具体取决于平台的调度细节。当 (1) 两个线程以不同顺序请求相同的两个锁，且 (2) 每个线程都获得一个阻止另一个线程完成其转账的锁时，就会发生死锁。当两个线程请求相同的两个锁，但一个线程在另一个线程开始之前完成其转账时，可以避免死锁。同样，如果两个线程以相同顺序请求相同的两个锁（如果两者都将资金从一个账户转移到第二个账户，就会发生这种情况），或者涉及不同账户的两个转账并发发生，也可以避免死锁。

## 合规解决方案（私有静态最终锁对象）

此合规解决方案在执行任何账户转账之前，通过在私有静态最终锁对象上同步来避免死锁。

```
final class BankAccount {
    private double balanceAmount; // Total amount in bank account
    private static final Object lock = new Object();

    BankAccount(double balance) {
        this.balanceAmount = balance;
    }

    // Deposits the amount from this object instance
    // to BankAccount instance argument ba
    private void depositAmount(BankAccount ba, double amount) {
        synchronized (lock) {
            if (amount > balanceAmount) {
                throw new IllegalArgumentException(
                        "Transfer cannot be completed");
            }
            ba.balanceAmount += amount;
            this.balanceAmount -= amount;
        }
    }

    public static void initiateTransfer(final BankAccount first,
            final BankAccount second, final double amount) {
        Thread transfer = new Thread(new Runnable() {
            @Override public void run() {
                first.depositAmount(second, amount);
            }
        });
        transfer.start();
    }
}
```

在此场景中，当两个线程使用两个不同的 BankAccount 对象同时尝试向对方账户转账时，不会发生死锁。一个线程将获取私有锁，完成其转账，并在另一个线程能够继续之前释放锁。

此解决方案会带来性能损失，因为私有静态锁将系统限制为顺序执行转账。涉及四个不同账户（具有不同目标账户）的两个转账无法并发执行。随着 BankAccount 对象数量的增加，此损失会显著增加。因此，此解决方案无法很好地扩展。

## 合规解决方案（有序锁）

此合规解决方案确保多个锁以相同顺序获取和释放。它要求对 BankAccount 对象具有一致的顺序。因此，BankAccount 类实现 java.lang.Comparable 接口并重写 compareTo() 方法。

```
final class BankAccount implements Comparable<BankAccount> {
    private double balanceAmount; // Total amount in bank account
    private final Object lock;

    private final long id; // Unique for each BankAccount
    private static long nextID = 0; // Next unused ID

    BankAccount(double balance) {
        this.balanceAmount = balance;
        this.lock = new Object();
        this.id = this.nextID++;
    }

    @Override public int compareTo(BankAccount ba) {
        return (this.id > ba.id) ? 1 : (this.id < ba.id) ? -1 : 0;
    }

    // Deposits the amount from this object instance
    // to BankAccount instance argument ba
    public void depositAmount(BankAccount ba, double amount) {
        BankAccount former, latter;
        if (compareTo(ba) < 0) {
            former = this;
            latter = ba;
        } else {
            former = ba;
            latter = this;
        }
        synchronized (former) {
            synchronized (latter) {
                if (amount > balanceAmount) {
                    throw new IllegalArgumentException(
                            "Transfer cannot be completed");
                }
                ba.balanceAmount += amount;
                this.balanceAmount -= amount;
            }
        }
    }

    public static void initiateTransfer(final BankAccount first,
            final BankAccount second, final double amount) {
        Thread transfer = new Thread(new Runnable() {
            @Override public void run() {
                first.depositAmount(second, amount);
            }});
        transfer.start();
    }
}
```

每当发生转账时，两个 BankAccount 对象都会被排序，以便先获取第一个对象的锁，再获取第二个对象的锁。当两个线程尝试在同一两个账户之间进行转账时，它们都会先尝试获取第一个账户的锁，再获取第二个账户的锁。因此，一个线程会获取两个锁，完成转账，并在另一个线程能够继续之前释放两个锁。

与之前的合规解决方案不同，此解决方案允许多个并发转账，只要转账涉及不同的账户。

## 合规解决方案（ReentrantLock）

在此合规解决方案中，每个 BankAccount 都有一个 java.util.concurrent.locks.ReentrantLock。这种设计允许 depositAmount() 方法尝试获取两个账户的锁，如果失败则释放锁，并在必要时稍后重试。

```
final class BankAccount {
    private double balanceAmount; // Total amount in bank account
    private final Lock lock = new ReentrantLock();
    private final Random number = new Random(123L);

    BankAccount(double balance) {
        this.balanceAmount = balance;
    }

    // Deposits amount from this object instance
    // to BankAccount instance argument ba
    private void depositAmount(BankAccount ba, double amount)
            throws InterruptedException {

        while (true) {
            if (this.lock.tryLock()) {
                try {
                    if (ba.lock.tryLock()) {
                        try {
                            if (amount > balanceAmount) {
                                throw new IllegalArgumentException(
                                        "Transfer cannot be completed");
                            }
                            ba.balanceAmount += amount;
                            this.balanceAmount -= amount;
                            break;
                        } finally {
                            ba.lock.unlock();
                        }
                    }
                } finally {
                    this.lock.unlock();
                }
            }
        }

        int n = number.nextInt(1000);
        int TIME = 1000 + n; // 1 second + random delay to prevent livelock
        Thread.sleep(TIME);
    }

    public static void initiateTransfer(final BankAccount first,
            final BankAccount second, final double amount) {

        Thread transfer = new Thread(new Runnable() {
            public void run() {
                try {
                    first.depositAmount(second, amount);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt(); // Reset interrupted status
                }
            }
        });
    }
}
```

