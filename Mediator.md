Mediator is a behavioural design pattern that restricts direct communications between the objects and forces them to collaborate only via a mediator object.

## Let's Start with a Simple Scenario
Imagine an airport control tower where multiple airplanes communicate. Instead of each airplane trying to manage direct communications with every other plane (which could get messy), they communicate through the control tower. The control tower is the mediator here.

Each plane is a colleague that needs to communicate with others. When a plane wants to take off or land, it sends its request to the control tower, which checks if the runway is clear or occupied and responds accordingly.

## Thinking Through the Code Structure

* Mediator Interface: Define a Mediator interface to handle communication between objects (planes).
* Concrete Mediator (Control Tower): This class implements the Mediator interface. It manages the interaction between planes.
* Colleagues (Airplanes): Define the Airplane class as a colleague that sends messages to the mediator instead of directly communicating with other planes.

## Step-by-Step Code Implementation

### 1. Define the Mediator Interface
The mediator interface will define methods for managing requests, like take-off or landing requests.

    public interface AirTrafficControl {
         void requestToLand(Airplane airplane);
         void requestToTakeOff(Airplane airplane);
    }

### 2. Create the Concrete Mediator (Control Tower)
The Control Tower will manage the communication between the planes. It will store the current state of the runway (whether it’s clear or occupied) and control access based on that.

    public class ControlTower implements AirTrafficControl {
      private boolean runwayOccupied = false;

      @Override
      public void requestToLand(Airplane airplane) {
        if (!runwayOccupied) {
            System.out.println(airplane.getName() + " is landing.");
            runwayOccupied = true;  // Set the runway as occupied
        } else {
            System.out.println(airplane.getName() + " has to wait; runway is occupied.");
        }
       }

      @Override
      public void requestToTakeOff(Airplane airplane) {
         if (runwayOccupied) {
            System.out.println(airplane.getName() + " is taking off.");
            runwayOccupied = false;  // Free up the runway
         } else {
            System.out.println(airplane.getName() + " is clear for takeoff.");
         }
       }
      }

### 3. Define the Colleagues (Airplanes)
Each Airplane will communicate with the ControlTower for landing and take-off requests. It doesn’t need to know about other airplanes—it only communicates through the ControlTower.

    public class Airplane {
      private String name;
      private AirTrafficControl controlTower;

      public Airplane(String name, AirTrafficControl controlTower) {
        this.name = name;
        this.controlTower = controlTower;
      }

      public String getName() {
        return name;
      }

      public void requestLanding() {
        System.out.println(name + " requesting to land.");
        controlTower.requestToLand(this);
      }

      public void requestTakeOff() {
        System.out.println(name + " requesting to take off.");
        controlTower.requestToTakeOff(this);
      }
    }

### 4. Client Code to Test the Setup
Finally, the client code will set up the ControlTower and create instances of Airplane that will communicate through it.

    public class Main {
      public static void main(String[] args) {
        // Create the mediator
        ControlTower controlTower = new ControlTower();

        // Create airplanes that will communicate through the control tower
        Airplane plane1 = new Airplane("Flight 101", controlTower);
        Airplane plane2 = new Airplane("Flight 202", controlTower);

        // Request landing and takeoff through the control tower
        plane1.requestLanding();  // Output: Flight 101 is landing.
        plane2.requestLanding();  // Output: Flight 202 has to wait; runway is occupied.
        plane1.requestTakeOff();  // Output: Flight 101 is taking off.
        plane2.requestLanding();  // Output: Flight 202 is landing.
      }
    }

### Final Thought
* ControlTower (Mediator) coordinates Airplane (Colleagues).
* Airplane communicates indirectly with others through ControlTower.

The Mediator pattern simplifies interactions and makes the system more modular. Each component only communicates through the mediator, which makes the overall structure easier to manage and extend.