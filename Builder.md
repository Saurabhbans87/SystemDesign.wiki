Builder Design Pattern is a creational design pattern that lets you construct complex objects step by step. Instead of calling a constructor directly, the Builder Pattern allows you to create an object by gradually building up its parts or properties, especially useful for objects with many optional parameters.

## Example Scenario: Building a House
Let’s say we’re building a system to create a House object. Each house has certain attributes, some of which are optional, such as the number of rooms, a garden, a garage, a swimming pool, etc. The Builder Pattern will allow us to create different configurations of a House without having to create multiple constructors or risk a confusing, parameter-heavy constructor.

### Step 1: Define the Product Class
Define the House class, which is the product we’re constructing. This class will have several fields, some of which are optional.
```java
public class House {
    // Required parameters
    private final int bedrooms;
    private final int bathrooms;

    // Optional parameters
    private boolean hasGarage;
    private boolean hasGarden;
    private boolean hasSwimmingPool;

    // Private constructor to prevent direct instantiation
    private House(HouseBuilder builder) {
        this.bedrooms = builder.bedrooms;
        this.bathrooms = builder.bathrooms;
        this.hasGarage = builder.hasGarage;
        this.hasGarden = builder.hasGarden;
        this.hasSwimmingPool = builder.hasSwimmingPool;
    }

    // Getters for all fields
    public int getBedrooms() {
        return bedrooms;
    }

    public int getBathrooms() {
        return bathrooms;
    }

    public boolean hasGarage() {
        return hasGarage;
    }

    public boolean hasGarden() {
        return hasGarden;
    }

    public boolean hasSwimmingPool() {
        return hasSwimmingPool;
    }

    @Override
    public String toString() {
        return "House [bedrooms=" + bedrooms + ", bathrooms=" + bathrooms +
               ", hasGarage=" + hasGarage + ", hasGarden=" + hasGarden +
               ", hasSwimmingPool=" + hasSwimmingPool + "]";
    }
}
```
In this example, the House class is immutable, meaning that its fields cannot be modified after construction.

### Step 2: Define the Builder Class
Create a HouseBuilder inner class within House. This builder class will provide methods to set optional parameters and eventually construct a House object.
```java
public static class HouseBuilder {
    // Required parameters
    private final int bedrooms;
    private final int bathrooms;

    // Optional parameters - initialized to default values
    private boolean hasGarage = false;
    private boolean hasGarden = false;
    private boolean hasSwimmingPool = false;

    // Constructor with required parameters
    public HouseBuilder(int bedrooms, int bathrooms) {
        this.bedrooms = bedrooms;
        this.bathrooms = bathrooms;
    }

    // Methods for setting optional parameters
    public HouseBuilder withGarage(boolean hasGarage) {
        this.hasGarage = hasGarage;
        return this;
    }

    public HouseBuilder withGarden(boolean hasGarden) {
        this.hasGarden = hasGarden;
        return this;
    }

    public HouseBuilder withSwimmingPool(boolean hasSwimmingPool) {
        this.hasSwimmingPool = hasSwimmingPool;
        return this;
    }

    // Method to construct the final House object
    public House build() {
        return new House(this);
    }
}
```
The HouseBuilder class:

* Takes the required parameters (bedrooms and bathrooms) in its constructor.
* Has methods to set optional features (like withGarage, withGarden, and withSwimmingPool). Each of these methods returns this (the builder instance), allowing method chaining.
* Provides a build() method that creates a House instance using the HouseBuilder instance’s properties.

### Step 3: Using the Builder Pattern
Now, let’s use the HouseBuilder to construct different configurations of House.
```java
public class Main {
    public static void main(String[] args) {
        // Creating a house with only required parameters
        House simpleHouse = new House.HouseBuilder(2, 1).build();
        System.out.println(simpleHouse);

        // Creating a house with a garden and a garage
        House gardenHouse = new House.HouseBuilder(3, 2)
                .withGarden(true)
                .withGarage(true)
                .build();
        System.out.println(gardenHouse);

        // Creating a luxury house with all features
        House luxuryHouse = new House.HouseBuilder(5, 3)
                .withGarden(true)
                .withGarage(true)
                .withSwimmingPool(true)
                .build();
        System.out.println(luxuryHouse);
    }
}
```
### Output
```console
House [bedrooms=2, bathrooms=1, hasGarage=false, hasGarden=false, hasSwimmingPool=false]
House [bedrooms=3, bathrooms=2, hasGarage=true, hasGarden=true, hasSwimmingPool=false]
House [bedrooms=5, bathrooms=3, hasGarage=true, hasGarden=true, hasSwimmingPool=true]
```
# Use Cases
The Builder Pattern is useful when:

* Creating objects with numerous optional parameters.
* You want to ensure immutability of the created object.
* Constructing complex objects that need to be created in multiple steps.

This pattern is widely used in cases where object construction is complex and involves many steps, such as creating configuration objects, constructing HTTP requests, and building complex UI components.