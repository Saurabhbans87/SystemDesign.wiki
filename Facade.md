Facade is a structural design pattern that provides a simplified interface to a library, a framework, or any other complex set of classes.

>The Facade Pattern provides a simplified interface to a larger, complex set of classes. This is especially useful when a client needs to perform multiple operations that are often complex or repetitive.

### Real-World Example in Financial Product: Investment Portfolio Management
In a financial system, managing an investment portfolio involves various steps, such as buying stocks, bonds, and funds, calculating the portfolio value, and handling different asset allocations. This requires interacting with multiple components. 

Using the Facade Pattern, we can create a simplified interface for these complex operations, making it easy for a client (e.g., a mobile app or front-end service) to manage a portfolio with minimal code.

### Example: Portfolio Management Facade
Let’s create a facade for managing an investment portfolio. The facade will simplify operations like buying assets, selling assets, and checking the total value of the portfolio. The individual classes for stocks, bonds, and funds are hidden behind the facade, which provides a simple API to manage these assets.

### Step-by-Step Code in Java
* Define Subsystem Classes (Stock, Bond, Fund): Each class represents a type of investment with its own methods.
* Create the PortfolioFacade: This provides a simple interface to manage the portfolio, handling the complexities of buying, selling, and retrieving the value of investments.

```java
// Subsystem Class: Stock
class Stock {
    public void buyStock(String stockName, int quantity) {
        System.out.println("Bought " + quantity + " shares of " + stockName);
    }

    public void sellStock(String stockName, int quantity) {
        System.out.println("Sold " + quantity + " shares of " + stockName);
    }
}

// Subsystem Class: Bond
class Bond {
    public void buyBond(String bondName, int quantity) {
        System.out.println("Bought " + quantity + " units of bond " + bondName);
    }

    public void sellBond(String bondName, int quantity) {
        System.out.println("Sold " + quantity + " units of bond " + bondName);
    }
}

// Subsystem Class: Mutual Fund
class MutualFund {
    public void buyFund(String fundName, int units) {
        System.out.println("Bought " + units + " units of fund " + fundName);
    }

    public void sellFund(String fundName, int units) {
        System.out.println("Sold " + units + " units of fund " + fundName);
    }
}

// Facade Class: PortfolioFacade
class PortfolioFacade {
    private Stock stock;
    private Bond bond;
    private MutualFund mutualFund;

    public PortfolioFacade() {
        this.stock = new Stock();
        this.bond = new Bond();
        this.mutualFund = new MutualFund();
    }

    public void buyAssets(String assetType, String name, int quantity) {
        switch (assetType.toLowerCase()) {
            case "stock":
                stock.buyStock(name, quantity);
                break;
            case "bond":
                bond.buyBond(name, quantity);
                break;
            case "fund":
                mutualFund.buyFund(name, quantity);
                break;
            default:
                System.out.println("Invalid asset type");
        }
    }

    public void sellAssets(String assetType, String name, int quantity) {
        switch (assetType.toLowerCase()) {
            case "stock":
                stock.sellStock(name, quantity);
                break;
            case "bond":
                bond.sellBond(name, quantity);
                break;
            case "fund":
                mutualFund.sellFund(name, quantity);
                break;
            default:
                System.out.println("Invalid asset type");
        }
    }

    public void getPortfolioValue() {
        System.out.println("Calculating total portfolio value...");
        // Mock total value calculation for simplicity
        System.out.println("Total portfolio value: $100,000");
    }
}

// Client Code
public class FacadePatternFinancialExample {
    public static void main(String[] args) {
        PortfolioFacade portfolio = new PortfolioFacade();

        portfolio.buyAssets("stock", "AAPL", 10);
        portfolio.buyAssets("bond", "GovtBond10Y", 5);
        portfolio.buyAssets("fund", "IndexFund", 20);

        portfolio.getPortfolioValue();

        portfolio.sellAssets("stock", "AAPL", 5);
    }
}
```
### Output
The output will show the sequence of actions in a simple way:
```console
Bought 10 shares of AAPL
Bought 5 units of bond GovtBond10Y
Bought 20 units of fund IndexFund
Calculating total portfolio value...
Total portfolio value: $100,000
Sold 5 shares of AAPL
```
### Explanation
* Stock, Bond, MutualFund (Subsystem Classes): Represent individual types of assets, each with its own buy and sell methods.
* PortfolioFacade (Facade Class): Simplifies the management of various assets. It provides methods like buyAssets, sellAssets, and getPortfolioValue, hiding the complexity of managing different asset types.
* Client Code: Uses the PortfolioFacade to perform operations on the portfolio without directly interacting with individual classes.

### Real-World Usage in Financial Software
* Investment Portfolios: A facade can manage portfolios with a simplified API for common operations (e.g., adding, removing, and checking investments).
* Bank Account Management: A facade can handle complex processes like applying for loans, depositing funds, and viewing statements.
* Insurance System: A facade can simplify claims processing, payments, and policy management, making the system easier to use.

The Facade Pattern is ideal for systems with multiple subsystems that clients frequently interact with, providing a clean, organized entry point for complex systems.




