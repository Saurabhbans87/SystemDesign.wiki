Chain of Responsibility is a behavioral design pattern that lets you pass requests along a chain of handlers. Upon receiving a request, each handler decides either to process the request or to pass it to the next handler in the chain.

Let's go through this with an example.

## Step 1: Define the Problem
Imagine you’re creating a logging system where: 
* There are different levels of logging: INFO, DEBUG, ERROR.
* Each level has a handler that decides if it should log the message.
* If a handler can't handle a message (e.g., the level is too high), it passes the message to the next handler.
## Step 2: Outline the Classes
* Request (LogRequest): This represents the request to log a message.
* Handler (Logger): The handler interface defines how handlers process a request and pass it on.
* Concrete Handlers: Each handler (e.g., InfoLogger, DebugLogger, ErrorLogger) will implement the handler interface.
# Step 3: Define the Code Step-by-Step
### 1. Create a Request Class (LogRequest)
```java
    public class LogRequest {
     private String message;
     private LogLevel level;

     public LogRequest(String message, LogLevel level) {
         this.message = message;
         this.level = level;
     }

     public String getMessage() {
     return message;
     }

     public LogLevel getLevel() {
     return level;
     }
    }
```
Here, LogRequest holds the log message and its level.
### 2. Define the Enum for Log Levels
```java
    public enum LogLevel {
       INFO, DEBUG, ERROR
    }
```
### 3. Create the Logger (Handler) Interface
The interface for each handler will have:

 A setNext() method to link to the next handler.
  A logMessage() method to process the request or pass it on.
```java
    public abstract class Logger {
    protected Logger nextLogger;

    public void setNext(Logger nextLogger) {
        this.nextLogger = nextLogger;
    }

    public void handleRequest(LogRequest request) {
        if (canHandle(request)) {
            logMessage(request.getMessage());
        } else if (nextLogger != null) {
            nextLogger.handleRequest(request);
        }
    }

    protected abstract boolean canHandle(LogRequest request);
    protected abstract void logMessage(String message);
    }
```
### 4. Implement Concrete Loggers (Handlers)
Each handler checks if it can handle a specific log level. If it can’t, it passes the request to the next handler.
```java
    public class InfoLogger extends Logger {
    @Override
    protected boolean canHandle(LogRequest request) {
        return request.getLevel() == LogLevel.INFO;
    }

    @Override
    protected void logMessage(String message) {
        System.out.println("INFO Logger: " + message);
    }
    }

    public class DebugLogger extends Logger {
    @Override
    protected boolean canHandle(LogRequest request) {
        return request.getLevel() == LogLevel.DEBUG;
    }

    @Override
    protected void logMessage(String message) {
        System.out.println("DEBUG Logger: " + message);
    }
    }

    public class ErrorLogger extends Logger {
    @Override
    protected boolean canHandle(LogRequest request) {
        return request.getLevel() == LogLevel.ERROR;
    }

    @Override
    protected void logMessage(String message) {
        System.out.println("ERROR Logger: " + message);
    }
    }
```
### 5. Set Up the Chain
Now, create instances of each handler and link them.
```java
    public class Main {
    public static void main(String[] args) {
        Logger infoLogger = new InfoLogger();
        Logger debugLogger = new DebugLogger();
        Logger errorLogger = new ErrorLogger();

        // Build the chain: Info -> Debug -> Error
        infoLogger.setNext(debugLogger);
        debugLogger.setNext(errorLogger);

        // Test the chain
        LogRequest request1 = new LogRequest("This is an information.", LogLevel.INFO);
        LogRequest request2 = new LogRequest("Debugging issue.", LogLevel.DEBUG);
        LogRequest request3 = new LogRequest("An error occurred.", LogLevel.ERROR);

        infoLogger.handleRequest(request1);
        infoLogger.handleRequest(request2);
        infoLogger.handleRequest(request3);
        }
     }
```
### 6. Design Questions
1. Design a Logging System
```java
Different logging levels: INFO, DEBUG, ERROR. Each log level handler should decide whether to handle the message or pass it on.
```

2. Design an ATM Withdrawal System
```java
Design a system where an ATM has multiple currency handlers (₹2000, ₹500, ₹100). A request to withdraw ₹3700 should be handled by passing it down the chain until all denominations are used.
```

3. Design a Support Ticket System
```java
Implement a help desk where:

Level 1 support handles simple issues.
Level 2 handles more complex ones.
Level 3 (manager) handles the most complex.
```
4. Build a Request Validator Chain
```java
You are given a web request. Implement a validation chain:

AuthValidator
RateLimitValidator
PayloadValidator
```

