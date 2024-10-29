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


