Command is a behavioral design pattern that turns a request into a stand-alone object that contains all information about the request.
In the Command Design Pattern, the key elements are:

* **Receiver**: The object that knows how to perform the specific action (like a light or fan).
* **Command**: An object that calls the receiver to do something. Each command represents a request or action (like "turn on the light").
* **Invoker**: The object that triggers or invokes commands (like a remote control).

Let’s think through these elements with a real-world scenario, and then we’ll translate that directly into code. Imagine you have a TV and a Remote Control.

### Step 1: Think about What Needs to Be Done (Commands)

Consider the commands that a remote control might send to a TV:

* Turn on the TV
* Turn off the TV

These are the actions you want the TV to perform. So, each of these commands will be encapsulated in a separate command class.

### Step 2: Define Who Will Perform the Action (Receiver)

The TV is the actual device that performs these actions:

* It can turn itself on.
* It can turn itself off.

So, our Receiver will be the TV class, and it will contain the actual methods to turn on and turn off.

### Step 3: Define the Command Classes

Each command class will:

* Take the TV as its receiver.
* Implement an execute() method that calls the appropriate action on the TV (like turning it on or off).

### Step 4: Define Who Triggers the Commands (Invoker)

The Remote Control will serve as the Invoker. It doesn’t need to know what a TV is or how it works. It only knows how to execute commands.

### Define the Command Interface: This defines a general execute() method that all commands will use.

    public interface Command {
        void execute();
    }

### Define the Receiver (TV): The TV class will have methods to turn on and turn off.

    public class TV {
      public void turnOn() {
         System.out.println("TV is turned ON.");
      }

      public void turnOff() {
        System.out.println("TV is turned OFF.");
      }
    }

### Create Concrete Commands: Each command class will use the TV to perform a specific action.
    // TurnOnCommand for turning on the TV.

    public class TurnOnCommand implements Command {
        private TV tv;

        public TurnOnCommand(TV tv) {
          this.tv = tv;
        }

        @Override
        public void execute() {
          tv.turnOn();  // Calls the method on the TV
        }
    }

    // TurnOffCommand for turning off the TV.

    public class TurnOffCommand implements Command {
        private TV tv;

        public TurnOffCommand(TV tv) {
          this.tv = tv;
        }

        @Override
        public void execute() {
          tv.turnOff();  // Calls the method on the TV
        }
    }

### Create the Invoker (Remote Control): This class will store a command and execute it when requested.

    public class RemoteControl {
      private Command command;

      // Set the command to be executed
      public void setCommand(Command command) {
         this.command = command;
      }

      // Execute the command
      public void pressButton() {
         command.execute();
      }
    }

### Write the Client Code: The client code will set up everything and actually use the commands.

    public class Main {
      public static void main(String[] args) {
        // Create the receiver
        TV tv = new TV();

        // Create commands
        Command turnOnCommand = new TurnOnCommand(tv);
        Command turnOffCommand = new TurnOffCommand(tv);

        // Create the invoker (Remote Control)
        RemoteControl remote = new RemoteControl();

        // Turn on the TV
        remote.setCommand(turnOnCommand);
        remote.pressButton();  // Output: TV is turned ON.

        // Turn off the TV
        remote.setCommand(turnOffCommand);
        remote.pressButton();  // Output: TV is turned OFF.
        }
     }
## Realistic Restaurant Workflow
The Customer first places an order with the Waiter, who then passes it to the Chef. The Chef prepares the dish and hands it back to the Waiter, who serves it to the Customer. 

Here’s how we can implement this using the Command Design Pattern with this realistic workflow.

* Customer places an order.
* Waiter (Invoker) takes the order and notifies the Chef (Receiver).
* The Chef prepares the order.
* Once ready, the Chef gives the dish to the Waiter, who then serves it to the Customer.

### Step 1: Command Interface
The command interface defines two main methods: execute (for placing the order) and serve (for delivering the prepared food).
```java
interface Command {
    void execute(); // To place the order
    void serve();   // To serve the prepared order
}
```
### Step 2: Concrete Command Classes
Each command (like OrderPizzaCommand or OrderPastaCommand) will have an execute method to notify the chef and a serve method to deliver the prepared food to the Customer.
```java
// Concrete command for ordering pizza
class OrderPizzaCommand implements Command {
    private Chef chef;
    private String dish = "Pizza";

    public OrderPizzaCommand(Chef chef) {
        this.chef = chef;
    }

    @Override
    public void execute() {
        chef.prepare(dish); // Notify chef to prepare pizza
    }

    @Override
    public void serve() {
        System.out.println("Waiter is serving the Pizza to the customer.");
    }
}

// Concrete command for ordering pasta
class OrderPastaCommand implements Command {
    private Chef chef;
    private String dish = "Pasta";

    public OrderPastaCommand(Chef chef) {
        this.chef = chef;
    }

    @Override
    public void execute() {
        chef.prepare(dish); // Notify chef to prepare pasta
    }

    @Override
    public void serve() {
        System.out.println("Waiter is serving the Pasta to the customer.");
    }
}
```
### Step 3: Receiver: Chef
The Chef is responsible for preparing the dish and letting the waiter know it’s ready.
```java
class Chef {
    public void prepare(String dish) {
        System.out.println("Chef is preparing " + dish + ".");
    }
}
```
### Step 4: Invoker: Waiter
The Waiter takes the order from the Customer (through a command), executes it by calling execute(), and then serves it once ready by calling serve().
```java
class Waiter {
    private Command command;

    // Set the current command
    public void setCommand(Command command) {
        this.command = command;
    }

    // Place the order (invoke the Chef to prepare)
    public void takeOrder() {
        System.out.println("Waiter has taken the order from the customer.");
        command.execute();  // Notify chef to prepare the order
    }

    // Serve the order to the customer
    public void serveOrder() {
        command.serve();  // Serve the prepared order to the customer
    }
}
```
### Step 5: Client Code (Customer Orders)
The Customer places an order, the Waiter takes it, passes it to the Chef, and then serves it to the Customer when it’s ready.
```java
public class Restaurant {
    public static void main(String[] args) {
        // Create the receiver (Chef)
        Chef chef = new Chef();

        // Create commands for ordering Pizza and Pasta
        Command orderPizza = new OrderPizzaCommand(chef);
        Command orderPasta = new OrderPastaCommand(chef);

        // Create the invoker (Waiter)
        Waiter waiter = new Waiter();

        // Customer orders pizza
        waiter.setCommand(orderPizza);
        waiter.takeOrder();  // Waiter notifies chef to prepare pizza
        waiter.serveOrder(); // Waiter serves pizza to customer

        System.out.println();

        // Customer orders pasta
        waiter.setCommand(orderPasta);
        waiter.takeOrder();  // Waiter notifies chef to prepare pasta
        waiter.serveOrder(); // Waiter serves pasta to customer
    }
}
```
### Output
```console
Waiter has taken the order from the customer.
Chef is preparing Pizza.
Waiter is serving the Pizza to the customer.

Waiter has taken the order from the customer.
Chef is preparing Pasta.
Waiter is serving the Pasta to the customer.
```
## Key Points:
* Encapsulation: Each dish is encapsulated as a command object, so the Waiter can manage and execute various types of orders without knowing their specifics.
* Separation of Responsibilities: The Chef only focuses on preparing the dish, while the Waiter handles taking and serving orders.
* Flexibility: New commands can easily be added (like OrderSaladCommand) without modifying the existing classes, making the system extensible.




