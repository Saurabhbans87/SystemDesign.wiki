Bridge is a structural design pattern that lets you split a large class or a set of closely related classes into two separate hierarchies—abstraction and implementation—which can be developed independently of each other.

> Bridge Design Pattern separates an object’s interface (abstraction) from its implementation, allowing them to vary independently. This pattern is helpful when you want to avoid a large number of subclasses by splitting complex functionality into different classes that can work together.

Let's look at an example involving payment processing in an e-commerce application. In this scenario, you need to support multiple payment methods (like credit card and PayPal) across multiple platforms (like Web and Mobile).

> The Bridge Design Pattern lets us separate the payment method (abstraction) from the platform (implementation) so they can evolve independently.

## Step-by-Step Code with a Single Platform
* Define the PaymentMethod Interface: Represents various payment methods.
* Create Concrete Payment Methods (CreditCard and PayPal): Implementations of PaymentMethod.
* Create a Single WebPlatform: Uses any PaymentMethod implementation.
```java
// PaymentMethod Interface (abstraction for payment types)
interface PaymentMethod {
    void processPayment(String amount);
}

// Concrete PaymentMethod: CreditCard
class CreditCard implements PaymentMethod {
    @Override
    public void processPayment(String amount) {
        System.out.println("Processing credit card payment of " + amount);
    }
}

// Concrete PaymentMethod: PayPal
class PayPal implements PaymentMethod {
    @Override
    public void processPayment(String amount) {
        System.out.println("Processing PayPal payment of " + amount);
    }
}

// WebPlatform (Single Platform with Bridge)
class WebPlatform {
    private PaymentMethod paymentMethod;

    public WebPlatform(PaymentMethod paymentMethod) {
        this.paymentMethod = paymentMethod;
    }

    public void makePayment(String amount) {
        System.out.println("Initiating payment on Web Platform");
        paymentMethod.processPayment(amount);
    }
}

// Client Code
public class BridgePatternSinglePlatformExample {
    public static void main(String[] args) {
        PaymentMethod creditCard = new CreditCard();
        PaymentMethod paypal = new PayPal();

        WebPlatform webCreditCard = new WebPlatform(creditCard);
        WebPlatform webPaypal = new WebPlatform(paypal);

        webCreditCard.makePayment("100 USD"); // Payment on Web using Credit Card
        webPaypal.makePayment("50 USD");      // Payment on Web using PayPal
    }
}
```
### Output
```console
Initiating payment on Web Platform
Processing credit card payment of 100 USD
Initiating payment on Web Platform
Processing PayPal payment of 50 USD
```
### Summary
Using a bridge with one platform can help make the code flexible and ready for future expansion. However, if you don’t anticipate needing new platforms, consider if the additional layer is necessary. In cases where multiple variants are unlikely, a simpler design may be more efficient.

