Abstract Factory Design Pattern is a creational design pattern that provides an interface for creating families of related or dependent objects without specifying their concrete classes.

Unlike the Factory Method Pattern, which is focused on creating a single type of object, the Abstract Factory Pattern is intended for situations where we need to create groups of related objects. 

### Example: Vehicle Manufacturing System
The goal is to produce either electric or petrol vehicles, specifically Car and Bike. We’ll use the Abstract Factory Pattern to create these vehicle types based on their power source.

### Solution: Using the Abstract Factory Pattern
* Two Types of Products: Car and Bike
* Two Variants for Each Product: Electric and Petrol

### Step 1: Define Abstract Product Interfaces
Define interfaces for the two types of vehicles, Car and Bike.
```java
// Car interface
public interface Car {
    void drive();
}

// Bike interface
public interface Bike {
    void ride();
}
```
### Step 2: Create Concrete Product Classes for Each Type and Variant
Next, implement the Car and Bike for each variant: ElectricCar, PetrolCar, ElectricBike, and PetrolBike.
```java
// Concrete class for Electric Car
public class ElectricCar implements Car {
    @Override
    public void drive() {
        System.out.println("Driving electric car quietly...");
    }
}

// Concrete class for Petrol Car
public class PetrolCar implements Car {
    @Override
    public void drive() {
        System.out.println("Driving petrol car with engine sound...");
    }
}

// Concrete class for Electric Bike
public class ElectricBike implements Bike {
    @Override
    public void ride() {
        System.out.println("Riding electric bike smoothly...");
    }
}

// Concrete class for Petrol Bike
public class PetrolBike implements Bike {
    @Override
    public void ride() {
        System.out.println("Riding petrol bike with engine noise...");
    }
}
```
Each class represents a specific implementation of a vehicle type and variant.

### Step 3: Define the Abstract Factory Interface
Create an abstract factory interface, VehicleFactory, with methods to create Car and Bike.
```java
public interface VehicleFactory {
    Car createCar();
    Bike createBike();
}
```
### Step 4: Create Concrete Factory Classes for Each Variant
Each variant (Electric and Petrol) will have its own factory class that creates the appropriate Car and Bike.
```java
// Factory for Electric Vehicles
public class ElectricVehicleFactory implements VehicleFactory {
    @Override
    public Car createCar() {
        return new ElectricCar();
    }

    @Override
    public Bike createBike() {
        return new ElectricBike();
    }
}

// Factory for Petrol Vehicles
public class PetrolVehicleFactory implements VehicleFactory {
    @Override
    public Car createCar() {
        return new PetrolCar();
    }

    @Override
    public Bike createBike() {
        return new PetrolBike();
    }
}
```
### Step 5: Using the Abstract Factory in Client Code
The client code uses VehicleFactory to create a car or bike based on the selected variant without knowing the specific implementations.
```java
public class Main {
    public static void main(String[] args) {
        // Choose the type of vehicle (Electric or Petrol)
        VehicleFactory factory = getFactory("ELECTRIC");

        // Create the vehicles
        Car car = factory.createCar();
        Bike bike = factory.createBike();

        // Use the vehicles
        car.drive();      // Output: Driving electric car quietly...
        bike.ride();      // Output: Riding electric bike smoothly...
    }

    // Method to choose the appropriate factory based on type
    public static VehicleFactory getFactory(String type) {
        if ("ELECTRIC".equalsIgnoreCase(type)) {
            return new ElectricVehicleFactory();
        } else if ("PETROL".equalsIgnoreCase(type)) {
            return new PetrolVehicleFactory();
        }
        throw new IllegalArgumentException("Unknown type: " + type);
    }
}
```
### Output:
```console
Driving electric car quietly...
Riding electric bike smoothly...
```
### Explanation
* Encapsulation of Object Creation: The client code only interacts with the VehicleFactory interface, which abstracts away the creation of specific vehicle types.
* Easy to Switch Variants: The client can easily switch between electric and petrol vehicles by changing the factory instance.
* Simplified Structure: This example is straightforward, with only two products (Car and Bike) and two variants, making it easy to understand.
# Summary
This example illustrates a simplified use of the Abstract Factory Pattern for a vehicle manufacturing system. By using abstract factories for Electric and Petrol variants, the system provides flexibility and consistency in producing different types of vehicles. This pattern makes it easy to expand if new vehicle types or variants are added, without changing existing code.