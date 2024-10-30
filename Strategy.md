A strategy pattern is a behavioural design pattern that allows the behavior of an object to be selected at runtime.
>In simpler terms, it allows you to change the behavior of an object by selecting from various strategies at runtime, instead of hardcoding behavior within the object.

## Step-by-Step Approach to the Strategy Pattern
Let’s imagine a shopping cart where the user can pay using different payment methods like Credit Card or PayPal. We’ll define each payment method as a separate "strategy" that the ShoppingCart class can use.

### Step 1: Define the Strategy Interface
The PaymentStrategy interface will define the method to handle payment.

    interface PaymentStrategy {
      void pay(int amount);
    }
### Step 2: Create Concrete Strategy Classes
Each payment method, such as Credit Card and PayPal, will implement the PaymentStrategy interface.

    // Payment with Credit Card
    class CreditCardPayment implements PaymentStrategy {
      private String cardNumber;
      private String cardHolder;

      public CreditCardPayment(String cardNumber, String cardHolder) {
        this.cardNumber = cardNumber;
        this.cardHolder = cardHolder;
      }

      @Override
      public void pay(int amount) {
        System.out.println("Paid " + amount + " using Credit Card.");
      }
    }

      // Payment with PayPal
    class PayPalPayment implements PaymentStrategy {
      private String email;

      public PayPalPayment(String email) {
        this.email = email;
      }

      @Override
      public void pay(int amount) {
        System.out.println("Paid " + amount + " using PayPal.");
      }
    }
### Step 3: Define the Context Class
The ShoppingCart class holds a reference to a PaymentStrategy and uses it to process payment.
    class ShoppingCart {
      private PaymentStrategy paymentStrategy;

      // Setter to switch payment strategies
      public void setPaymentStrategy(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
      }

      // Use the current strategy to process payment
      public void checkout(int amount) {
        paymentStrategy.pay(amount);
      }
    }
### Step 4: Using the Strategy Pattern
You can create a shopping cart, set different payment strategies, and call checkout.

    public class Main {
      public static void main(String[] args) {
        ShoppingCart cart = new ShoppingCart();

        // Paying with a Credit Card
        cart.setPaymentStrategy(new CreditCardPayment("1234-5678-9012", "John Doe"));
        cart.checkout(250);

        // Switching to PayPal
        cart.setPaymentStrategy(new PayPalPayment("johndoe@example.com"));
        cart.checkout(150);
      }
    }
## Key Points to Remember
* Behavior Encapsulation: Each strategy implements a behavior (in this case, payment) and can be easily added or modified without affecting other code.
* Context Holds Reference to Strategy: ShoppingCart has a PaymentStrategy reference and can switch strategies at runtime by setting a new payment method.
* Flexibility: It’s easy to add new payment methods (strategies) without modifying existing code, adhering to the Open/Closed Principle (open for extension, closed for modification).