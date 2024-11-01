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