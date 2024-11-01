Decorator is a structural design pattern that lets you attach new behaviors to objects by placing these objects inside special wrapper objects that contain the behaviors.

### Real-World Example

In software development, loan system in a banking application. Here, different types of loans (like home loans or car loans) can have additional features (decorators) such as insurance coverage, interest rate reductions, or early payment options. Using the Decorator Pattern, we can add these features to any loan type without changing the base loan classes.

### Example: Loan System with Add-On Features

In this example, we have a basic loan and can decorate it with additional features like insurance and interest discounts. Each feature adds a cost and modifies the loan's description.

### Step-by-Step Code in Java
* Define the Loan Interface: This is the base for all loans and defines methods like getCost and getDescription.
* Create the Concrete Component (BasicLoan): Represents a basic loan with standard cost and description.
* Create the Decorator Class: Wraps a Loan and allows for additional functionality.
* Create Concrete Decorators (Insurance, InterestReduction): These add specific features to the loan.

```java
// Loan Interface (Component)
interface Loan {
    double getCost();
    String getDescription();
}

// Concrete Component: BasicLoan
class BasicLoan implements Loan {
    private double amount;

    public BasicLoan(double amount) {
        this.amount = amount;
    }

    @Override
    public double getCost() {
        return amount; // Base loan amount
    }

    @Override
    public String getDescription() {
        return "Basic Loan of $" + amount;
    }
}

// Decorator Class
abstract class LoanDecorator implements Loan {
    protected Loan loan;

    public LoanDecorator(Loan loan) {
        this.loan = loan;
    }

    @Override
    public double getCost() {
        return loan.getCost();
    }

    @Override
    public String getDescription() {
        return loan.getDescription();
    }
}

// Concrete Decorator: Insurance
class InsuranceDecorator extends LoanDecorator {
    public InsuranceDecorator(Loan loan) {
        super(loan);
    }

    @Override
    public double getCost() {
        return super.getCost() + 500; // Adding insurance cost
    }

    @Override
    public String getDescription() {
        return super.getDescription() + " + Insurance";
    }
}

// Concrete Decorator: Interest Reduction
class InterestReductionDecorator extends LoanDecorator {
    public InterestReductionDecorator(Loan loan) {
        super(loan);
    }

    @Override
    public double getCost() {
        return super.getCost() * 0.95; // Applying a 5% discount
    }

    @Override
    public String getDescription() {
        return super.getDescription() + " + Interest Reduction";
    }
}

// Client Code
public class DecoratorPatternFinancialExample {
    public static void main(String[] args) {
        // Basic loan
        Loan loan = new BasicLoan(10000);
        System.out.println(loan.getDescription() + " - Total Cost: $" + loan.getCost());

        // Add insurance
        loan = new InsuranceDecorator(loan);
        System.out.println(loan.getDescription() + " - Total Cost: $" + loan.getCost());

        // Add interest reduction
        loan = new InterestReductionDecorator(loan);
        System.out.println(loan.getDescription() + " - Total Cost: $" + loan.getCost());
    }
}
```
### Explanation
* Loan Interface: Represents the base type of any loan product.
* BasicLoan (Concrete Component): Implements Loan and provides a simple loan with a fixed amount.
* LoanDecorator (Decorator): Holds a reference to a Loan and delegates its methods. Subclasses add specific features.
* InsuranceDecorator: Adds insurance coverage, increasing the loan cost by 00.
* InterestReductionDecorator: Applies an interest reduction, decreasing the loan cost by 5%.
### Output
The output will show the loan with each additional feature and the updated cost:
```console
Basic Loan of $10000 - Total Cost: $10000.0
Basic Loan of $10000 + Insurance - Total Cost: $10500.0
Basic Loan of $10000 + Insurance + Interest Reduction - Total Cost: $9975.0
```

### Real-World Usage in Financial Software
In financial software, the Decorator Pattern is useful for dynamically adding features to financial products:

* Loan Add-Ons: Adding insurance, interest rate modifications, or other optional features to base loan products.
* Account Types: Adding premium features (e.g., overdraft protection, interest rate benefits) to bank accounts.
* Investment Products: Adding options for risk management, premium services, or tax benefits to investment products.

By using the Decorator Pattern, financial institutions can add new features to products without altering the core product code, keeping the system flexible and extensible.