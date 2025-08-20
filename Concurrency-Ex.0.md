
```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

class Account {
    private final String name;
    private int balance;
    final Lock lock = new ReentrantLock();

    public Account(String name, int balance) {
        this.name = name;
        this.balance = balance;
    }

    public String getName() { return name; }
    public int getBalance() { return balance; }

    public boolean withdraw(int amount) {
        if (balance >= amount) {
            balance -= amount;
            return true;
        }
        return false;
    }

    public void deposit(int amount) {
        balance += amount;
    }
}

public class SafeTransferExample {

    // 두 계좌 모두 lock을 확보해야만 이체
    public static boolean transfer(Account from, Account to, int amount) {
        boolean fromLock = false;
        boolean toLock = false;

        try {
            fromLock = from.lock.tryLock();
            toLock = to.lock.tryLock();

            if (fromLock && toLock) {
                if (from.withdraw(amount)) {
                    to.deposit(amount);
                    System.out.printf("[성공] %s → %s : %d원 이체 완료%n",
                            from.getName(), to.getName(), amount);
                } else {
                    System.out.printf("[실패] %s 계좌 잔액 부족%n", from.getName());
                }
                return true; // 거래 처리됨
            } else {
                System.out.printf("[대기 취소] %s와 %s 중 하나가 이미 다른 작업 중%n",
                        from.getName(), to.getName());
                return false; // 거래 취소
            }
        } finally {
            if (fromLock) from.lock.unlock();
            if (toLock) to.lock.unlock();
        }
    }

    public static void main(String[] args) {
        Account a = new Account("A계좌", 10000);
        Account b = new Account("B계좌", 5000);

        Runnable task1 = () -> {
            for (int i = 0; i < 5; i++) {
                transfer(a, b, 1000);
            }
        };
        Runnable task2 = () -> {
            for (int i = 0; i < 5; i++) {
                transfer(b, a, 500);
            }
        };

        new Thread(task1).start();
        new Thread(task2).start();
    }
}
```