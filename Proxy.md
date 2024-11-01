Proxy Design Pattern is a structural pattern that provides a surrogate or placeholder for another object to control access to it. This can be useful in various scenarios, such as implementing lazy loading, access control, logging, or remote method invocation.

>The Proxy Pattern acts as an intermediary or placeholder for another object, allowing you to control the access and operations performed on that object.

### Real-World Example in Financial Product: Bank Account Access Control
In a financial application, consider a scenario where you need to manage access to a bank account object. You may want to restrict access to certain operations based on user roles (e.g., regular user vs. admin) or implement additional logging for sensitive operations like withdrawals or balance checks.

Using the Proxy Pattern, we can create a proxy for the bank account that adds these controls while keeping the original account class intact.

### Example: Bank Account with Proxy
In this example, we’ll create a proxy for a bank account that implements access control for the withdraw method based on user roles.

### Step-by-Step Code in Java
* Create the Bank Account Interface: Define the methods for a bank account.
* Implement the Real Subject (BankAccount): Represents the actual bank account with core operations.
* Create the Proxy Class (BankAccountProxy): Implements the same interface and adds access control logic.
* Client Code: Uses the proxy to interact with the bank account.
```java
// Subject Interface
interface BankAccount {
    void deposit(double amount);
    void withdraw(double amount);
    double getBalance();
}

// Real Subject: BankAccount
class RealBankAccount implements BankAccount {
    private double balance;

    public RealBankAccount(double initialBalance) {
        this.balance = initialBalance;
    }

    @Override
    public void deposit(double amount) {
        balance += amount;
        System.out.println("Deposited: $" + amount);
    }

    @Override
    public void withdraw(double amount) {
        if (amount <= balance) {
            balance -= amount;
            System.out.println("Withdrew: $" + amount);
        } else {
            System.out.println("Insufficient funds!");
        }
    }

    @Override
    public double getBalance() {
        return balance;
    }
}

// Proxy Class: BankAccountProxy
class BankAccountProxy implements BankAccount {
    private RealBankAccount realAccount;
    private String userRole;

    public BankAccountProxy(RealBankAccount realAccount, String userRole) {
        this.realAccount = realAccount;
        this.userRole = userRole;
    }

    @Override
    public void deposit(double amount) {
        realAccount.deposit(amount);
    }

    @Override
    public void withdraw(double amount) {
        if (userRole.equals("admin")) {
            realAccount.withdraw(amount);
        } else {
            System.out.println("Access denied: Only admins can withdraw funds.");
        }
    }

    @Override
    public double getBalance() {
        return realAccount.getBalance();
    }
}

// Client Code
public class ProxyPatternFinancialExample {
    public static void main(String[] args) {
        RealBankAccount realAccount = new RealBankAccount(1000);
        
        // User with limited access (e.g., regular user)
        BankAccount userAccountProxy = new BankAccountProxy(realAccount, "user");
        userAccountProxy.deposit(200);
        userAccountProxy.withdraw(100); // Allowed
        userAccountProxy.withdraw(200); // Allowed
        System.out.println("Balance: $" + userAccountProxy.getBalance());
        
        // User with admin access
        BankAccount adminAccountProxy = new BankAccountProxy(realAccount, "admin");
        adminAccountProxy.withdraw(300); // Allowed
        System.out.println("Balance: $" + adminAccountProxy.getBalance());
    }
}
```
### Output
The output will show the behavior based on user roles:
```console
Deposited: $200.0
Withdrew: $100.0
Withdrew: $200.0
Balance: $900.0
Withdrew: $300.0
Balance: $600.0
```
### Explanation
* BankAccount (Subject Interface): Defines the methods for a bank account, including deposit, withdraw, and getBalance.
* RealBankAccount (Real Subject): Implements the BankAccount interface and represents a real bank account. It contains the core business logic for managing the account balance.
* BankAccountProxy (Proxy Class): Implements the same interface and controls access to the real bank account. It checks the user's role before allowing withdrawal operations.
* Client Code: Demonstrates how to interact with the proxy, showing both limited and full access based on user roles.

### Real-World Usage in Financial Software
* Access Control: Use proxies to manage permissions for various operations based on user roles (e.g., customers vs. admins).
* Logging and Auditing: Implement logging in the proxy for sensitive operations, helping in audits and tracking user actions.
* Remote Access: Use proxies for remote services where the actual service is not on the same server, allowing seamless communication.

The Proxy Pattern is a powerful design pattern that provides a flexible way to control access and enhance functionalities without modifying the underlying components, which is crucial in financial applications where security and logging are paramount.