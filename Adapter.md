Adapter Design Pattern is a structural design pattern that allows incompatible interfaces to work together. It acts as a bridge between two incompatible classes by wrapping one class's interface in a way that makes it compatible with another interface. 

> This is especially useful when you have existing code that you want to use with a new system, but the interfaces don’t match.

## Key Concepts
* Target Interface: The interface that the client expects.
* Adaptee: The existing class or interface that needs to be adapted.
* Adapter: A class that implements the target interface and wraps the adaptee, converting its interface into one the client expects.

## Scenario
Let's say we have an application that only works with JSON data, but we receive data from an external system in XML format. Instead of rewriting the entire application to handle XML, we can create an XML-to-JSON Adapter that converts XML data to JSON before our app processes it.
### Step 1: Define the Target Interface (JSON Handler)
```java
// Target interface that the application expects (handles JSON data)
interface JsonHandler {
    void processJson(String jsonData);
}
```
### Step 2: Create the Adaptee (XML Library)
```java
// Adaptee class that works with XML data
class XmlHandler {
    public String getXmlData() {
        return "<data><name>John Doe</name><age>30</age></data>";
    }
}
```
### Step 3: Implement the Adapter
The adapter will convert XML data to JSON format before passing it to the application.
```java
import org.json.JSONObject;
import org.json.XML;

class XmlToJsonAdapter implements JsonHandler {
    private XmlHandler xmlHandler;

    public XmlToJsonAdapter(XmlHandler xmlHandler) {
        this.xmlHandler = xmlHandler;
    }

    @Override
    public void processJson(String jsonData) {
        // Convert XML to JSON
        String xmlData = xmlHandler.getXmlData();
        JSONObject json = XML.toJSONObject(xmlData); // Convert XML to JSON
        System.out.println("Processing JSON Data: " + json.toString());
    }
}
```
Here, we use a library (like org.json.XML) to convert XML to JSON within the adapter.
### Step 4: Client Code
The application uses the adapter to handle XML data as if it were JSON.
```java
public class AdapterPatternExample {
    public static void main(String[] args) {
        XmlHandler xmlHandler = new XmlHandler();
        JsonHandler jsonHandler = new XmlToJsonAdapter(xmlHandler);

        // Application processes data as JSON, regardless of the original XML format
        jsonHandler.processJson("data"); // Internally, this converts XML to JSON before processing
    }
}
```
### Explanation
* JsonHandler (Target Interface): The interface that the application expects, which processes data in JSON format.
* XmlHandler (Adaptee): The existing XML library that retrieves data in XML format.
* XmlToJsonAdapter (Adapter): Converts the XML data from XmlHandler into JSON format, making it compatible with JsonHandler.