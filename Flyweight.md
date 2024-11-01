Flyweight Design Pattern is a structural pattern used to minimize memory usage by sharing common parts of objects instead of creating new instances for every use case. It’s especially useful when dealing with a large number of similar objects, as it helps reduce the overhead of memory consumption.

>The Flyweight Pattern allows you to share common data among multiple objects, significantly reducing memory usage when dealing with a large number of instances.

### Real-World Example in Financial Product: Transaction Processing System
In a financial application, suppose you have a transaction processing system that handles various transactions like deposits, withdrawals, and transfers. Each transaction might have common attributes like the transaction type and currency but may differ in specific details like the amount and timestamp.

Using the Flyweight Pattern, we can create a shared representation for transaction types while allowing individual transactions to hold specific details.

Example: Transaction Processing with Flyweight
In this example, we’ll create a system for managing transactions where the common data (transaction type) is shared across multiple transactions.

### Step-by-Step Code in Java
* Create a Flyweight Interface: This defines methods for the shared attributes of transactions.
* Create Concrete Flyweight Classes: Represent different transaction types.
* Create a Factory Class: This manages the creation and sharing of Flyweight objects.
* Create the Context Class: This holds the unique state of each transaction.

```java
import java.util.HashMap;
import java.util.Map;

// Flyweight Interface
interface TransactionType {
    void execute(double amount);
}

// Concrete Flyweight Class: Deposit
class DepositTransaction implements TransactionType {
    @Override
    public void execute(double amount) {
        System.out.println("Deposited: $" + amount);
    }
}

// Concrete Flyweight Class: Withdrawal
class WithdrawalTransaction implements TransactionType {
    @Override
    public void execute(double amount) {
        System.out.println("Withdrew: $" + amount);
    }
}

// Flyweight Factory
class TransactionFactory {
    private Map<String, TransactionType> transactionTypes = new HashMap<>();

    public TransactionType getTransactionType(String type) {
        if (!transactionTypes.containsKey(type)) {
            switch (type.toLowerCase()) {
                case "deposit":
                    transactionTypes.put(type, new DepositTransaction());
                    break;
                case "withdrawal":
                    transactionTypes.put(type, new WithdrawalTransaction());
                    break;
                default:
                    throw new IllegalArgumentException("Unknown transaction type: " + type);
            }
        }
        return transactionTypes.get(type);
    }
}

// Context Class: Transaction
class Transaction {
    private TransactionType transactionType;
    private double amount;

    public Transaction(TransactionType transactionType, double amount) {
        this.transactionType = transactionType;
        this.amount = amount;
    }

    public void execute() {
        transactionType.execute(amount);
    }
}

// Client Code
public class FlyweightPatternFinancialExample {
    public static void main(String[] args) {
        TransactionFactory factory = new TransactionFactory();

        // Create several transactions, sharing transaction types
        Transaction transaction1 = new Transaction(factory.getTransactionType("deposit"), 150.00);
        Transaction transaction2 = new Transaction(factory.getTransactionType("withdrawal"), 50.00);
        Transaction transaction3 = new Transaction(factory.getTransactionType("deposit"), 200.00);
        Transaction transaction4 = new Transaction(factory.getTransactionType("withdrawal"), 30.00);

        // Execute transactions
        transaction1.execute();
        transaction2.execute();
        transaction3.execute();
        transaction4.execute();
    }
}
```
### Output
The output will show the actions taken for each transaction:
```console
Deposited: $150.0
Withdrew: $50.0
Deposited: $200.0
Withdrew: $30.0
```

### Real-World Usage in Financial Software
* Stock Trading Systems: Multiple trades may share the same attributes (e.g., stock symbol, transaction type) but differ in unique attributes (e.g., quantity, price).
* Payment Processing: Different payment methods (credit card, PayPal, etc.) can share common validation and processing logic while having unique details.
* Bank Account Management: Different account types (savings, checking) can share common operations like interest calculation while maintaining their unique attributes.

The Flyweight Pattern is particularly effective when dealing with large datasets, as it reduces the memory footprint by sharing common data, leading to more efficient applications.









