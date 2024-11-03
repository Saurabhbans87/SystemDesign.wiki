The Factory Pattern defines an interface for creating objects, but lets subclasses decide which class to instantiate. This is useful for promoting loose coupling in the code.

### Example: Financial Product Factory
Let’s consider a scenario where we need to create different types of financial products, such as BankAccount and Loan. Using the Factory Pattern, we can encapsulate the logic for creating these products in a factory class.

### Step-by-Step Code in Java
* Create a Product Interface: This defines the methods that all financial products must implement.
* Implement Concrete Products: Create classes for specific products like SavingsAccount, CurrentAccount, and PersonalLoan.
* Create the Factory Class: This class will have a method that returns instances of the products based on input parameters.

```java
// Product Interface
interface FinancialProduct {
    void getDetails();
}

// Concrete Product: SavingsAccount
class SavingsAccount implements FinancialProduct {
    @Override
    public void getDetails() {
        System.out.println("This is a Savings Account with interest rate of 3%.");
    }
}

// Concrete Product: CurrentAccount
class CurrentAccount implements FinancialProduct {
    @Override
    public void getDetails() {
        System.out.println("This is a Current Account with no interest.");
    }
}

// Concrete Product: PersonalLoan
class PersonalLoan implements FinancialProduct {
    @Override
    public void getDetails() {
        System.out.println("This is a Personal Loan with an interest rate of 10%.");
    }
}

// Factory Class
class FinancialProductFactory {
    public FinancialProduct createProduct(String productType) {
        switch (productType.toLowerCase()) {
            case "savings":
                return new SavingsAccount();
            case "current":
                return new CurrentAccount();
            case "loan":
                return new PersonalLoan();
            default:
                throw new IllegalArgumentException("Unknown product type: " + productType);
        }
    }
}

// Client Code
public class FactoryPatternExample {
    public static void main(String[] args) {
        FinancialProductFactory factory = new FinancialProductFactory();

        // Creating a Savings Account
        FinancialProduct savingsAccount = factory.createProduct("savings");
        savingsAccount.getDetails();

        // Creating a Current Account
        FinancialProduct currentAccount = factory.createProduct("current");
        currentAccount.getDetails();

        // Creating a Personal Loan
        FinancialProduct personalLoan = factory.createProduct("loan");
        personalLoan.getDetails();
    }
}
```
### Output
The output will show the details of each created product:
```console
This is a Savings Account with interest rate of 3%.
This is a Current Account with no interest.
This is a Personal Loan with an interest rate of 10%.
```
### Explanation
* FinancialProduct (Product Interface): This interface defines a common method (getDetails) that all financial products must implement.
* SavingsAccount, CurrentAccount, PersonalLoan (Concrete Products): These classes implement the FinancialProduct interface and provide specific details about each type of product.
* FinancialProductFactory (Factory Class): This class contains a method (createProduct) that takes a string parameter to determine which product to create, encapsulating the instantiation logic.
* Client Code: The client uses the factory to create various financial products without needing to know the details of their creation.
### Summary
The Factory Pattern is a powerful way to manage object creation, allowing for flexibility and maintainability. By using a factory, you can easily extend your application by adding new product types without modifying existing code, adhering to the Open/Closed Principle of software design.


# E-Commerce Payment Processing System
### Scenario Requirements
You’re designing a payment processing system for an e-commerce platform. The platform allows customers to make payments using various methods such as:

* Credit Card
* PayPal
* Bank Transfer
* Cryptocurrency

Each payment method has unique processing steps, fees, and validation requirements. For example:

* Credit Card payments need to verify card information and run security checks.
* PayPal payments require API integration with PayPal’s services.
* Bank Transfer requires bank-specific handling.
* Cryptocurrency payments may need wallet verification and validation.
* The goal is to design a system that:

### Supports Multiple Payment Types.
* Is Extensible: Easily adds new payment methods without changing the client code.
* Is Flexible and Decoupled: Client code should interact only with a common payment interface, not with specific payment implementations.

```java
public interface Payment {
    void processPayment(double amount);
}

// Concrete payment method for Credit Card
public class CreditCardPayment implements Payment {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing credit card payment of $" + amount);
        // Specific credit card payment logic (e.g., validate card details)
    }
}

// Concrete payment method for PayPal
public class PayPalPayment implements Payment {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing PayPal payment of $" + amount);
        // Specific PayPal payment logic (e.g., API call to PayPal)
    }
}

// Concrete payment method for Bank Transfer
public class BankTransferPayment implements Payment {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing bank transfer payment of $" + amount);
        // Specific bank transfer logic (e.g., validate bank account)
    }
}

// Concrete payment method for Cryptocurrency
public class CryptoPayment implements Payment {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing cryptocurrency payment of $" + amount);
        // Specific cryptocurrency payment logic (e.g., verify wallet)
    }
}

public class PaymentFactory {
    public static Payment createPayment(String paymentType) {
        if (paymentType == null || paymentType.isEmpty()) {
            return null;
        }
        switch (paymentType.toUpperCase()) {
            case "CREDITCARD":
                return new CreditCardPayment();
            case "PAYPAL":
                return new PayPalPayment();
            case "BANKTRANSFER":
                return new BankTransferPayment();
            case "CRYPTO":
                return new CryptoPayment();
            default:
                throw new IllegalArgumentException("Unknown payment type: " + paymentType);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        // Example usage
        Payment payment1 = PaymentFactory.createPayment("CREDITCARD");
        payment1.processPayment(150.75); // Output: Processing credit card payment of $150.75

        Payment payment2 = PaymentFactory.createPayment("PAYPAL");
        payment2.processPayment(200.00); // Output: Processing PayPal payment of $200.00

        Payment payment3 = PaymentFactory.createPayment("CRYPTO");
        payment3.processPayment(300.50); // Output: Processing cryptocurrency payment of $300.50
    }
}
```
### Explanation
* Decoupling of Payment Creation: The factory encapsulates the payment creation logic, allowing the client to request a payment type without knowing the concrete class.
* Flexibility to Add New Payment Types: If a new payment method (like GooglePay) needs to be added, we only need to add a new class for it and update the factory method in PaymentFactory.
* Error Handling: The factory can throw an exception for unknown payment types, ensuring that only supported payment types are processed.