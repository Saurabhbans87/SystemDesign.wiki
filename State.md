State Design Pattern is a behavioral design pattern that allows an object to change its behavior when its internal state changes. This pattern is particularly useful when an object’s behavior depends on its state, and the state can change during the object’s lifecycle.

 >The State Design Pattern is useful when an object’s behavior changes based on its internal state.

 >Instead of using lots of conditionals (like if or switch statements), the State pattern allows you to represent different states as separate classes, making the code cleaner and easier to manage.

### 1. Context(VendingMachineContext)
The context is responsible for maintaining the current state of the vending machine and delegating state-specific behavior to the appropriate state object.

    public class VendingMachineContext {
      private VendingMachineState state;

      public void setState(VendingMachineState state) {
        this.state = state;
      } 

      public void request() {
        state.handleRequest();
      }
    }
### 2. State Interface (VendingMachineState)
This interface defines the contract that all concrete state classes must implement. It typically contains a method or methods representing the behavior associated with each state of the vending machine.

    public interface VendingMachineState {
      void handleRequest();
    }
### 3. Concrete States (Specific Vending Machine States)
Concrete state classes represent specific states of the vending machine, such as “ReadyState,” “ProductSelectedState,” and “OutOfStockState.” Each concrete state class implements the behavior associated with its respective state, like allowing product selection, processing payment, or displaying an out-of-stock message.

    public class ReadyState implements VendingMachineState {
      @Override
      public void handleRequest() {
        System.out.println("Ready state: Please select a product.");
      }
    }

    public class ProductSelectedState implements VendingMachineState {
      @Override
      public void handleRequest() {
        System.out.println("Product selected state: Processing payment.");
      }
    }

    public class PaymentPendingState implements VendingMachineState {
      @Override
      public void handleRequest() {
        System.out.println("Payment pending state: Dispensing product.");
      }
    }

    public class OutOfStockState implements VendingMachineState {
      @Override
      public void handleRequest() {
        System.out.println("Out of stock state: Product unavailable. Please select another product.");
      }
    }

    public class Main {
      public static void main(String[] args) {
        // Create context
        VendingMachineContext vendingMachine = new VendingMachineContext();

        // Set initial state
        vendingMachine.setState(new ReadyState());

        // Request state change
        vendingMachine.request();

        // Change state
        vendingMachine.setState(new ProductSelectedState());

        // Request state change
        vendingMachine.request();

        // Change state
        vendingMachine.setState(new PaymentPendingState());

        // Request state change
        vendingMachine.request();

        // Change state
        vendingMachine.setState(new OutOfStockState());

        // Request state change
        vendingMachine.request();
      }
    }