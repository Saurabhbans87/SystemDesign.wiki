Observer Design Pattern is a behavioral design pattern that defines a one-to-many dependency between objects. When one object (the subject) changes state, all its dependents (observers) are notified and updated automatically.

### When to Use the Observer Pattern
 > Real-time updates: When you need many objects to receive updates from a single source.

 > Decoupling: To reduce dependencies between components. Observers can react to changes without needing to tightly integrate with the source.

 > Publish-Subscribe Systems: Useful in situations like news apps, stock market updates, or message boards where updates should be pushed to multiple users/subscribers.

### Example Scenario: Weather Application
Consider a weather station that collects data like temperature, humidity, and pressure. Multiple displays (observers) such as TV, mobile apps, and desktop widgets need to be notified each time the weather changes.

### Steps to Implement the Observer Pattern
* Define the Observer Interface: An interface for the observer that will update its state.
* Define the Subject Interface: An interface for the subject, with methods to attach, detach, and notify observers.
* Create Concrete Implementations of the Subject and Observer.
* Client Code: Demonstrates how observers subscribe to the subject and react to updates.

    import java.util.ArrayList;
    import java.util.List;

      // Observer Interface
      interface Observer {
        void update(String weather);
      }

      // Subject Interface
      interface Subject {
        void addObserver(Observer observer);
        void removeObserver(Observer observer);
        void notifyObservers();
      }

      // ConcreteSubject Class
      class WeatherStation implements Subject {
         private List<Observer> observers = new ArrayList<>();
         private String weather;

      @Override
      public void addObserver(Observer observer) {
        observers.add(observer);
      }

      @Override
      public void removeObserver(Observer observer) {
        observers.remove(observer);
      }

      @Override
      public void notifyObservers() {
        for (Observer observer : observers) {
            observer.update(weather);
        }
      }

       public void setWeather(String newWeather) {
         this.weather = newWeather;
         notifyObservers();
        }
       }

        // ConcreteObserver Class
       class PhoneDisplay implements Observer {
          private String weather;

          @Override
          public void update(String weather) {
            this.weather = weather;
            display();
        }

         private void display() {
           System.out.println("Phone Display: Weather updated - " + weather);
         }
      }

         // ConcreteObserver Class
         class TVDisplay implements Observer {
           private String weather;

           @Override
           public void update(String weather) {
               this.weather = weather;
               display();
           }

          private void display() {
            System.out.println("TV Display: Weather updated - " + weather);
           }
         }

        // Usage Class
        public class WeatherApp {
           public static void main(String[] args) {
            WeatherStation weatherStation = new WeatherStation();

             Observer phoneDisplay = new PhoneDisplay();
             Observer tvDisplay = new TVDisplay();

             weatherStation.addObserver(phoneDisplay);
             weatherStation.addObserver(tvDisplay);

             // Simulating weather change
             weatherStation.setWeather("Sunny");

             // Output:
             // Phone Display: Weather updated - Sunny
            // TV Display: Weather updated - Sunny
          }
       }