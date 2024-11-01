Composite is a structural design pattern that lets you compose objects into tree structures and then work with these structures as if they were individual objects.

>The Composite Design Pattern lets you build tree-like structures of objects where individual objects and composed objects (groups of objects) are treated the same way. This makes it easy to handle complex structures with recursive parts, where each part can contain other parts.

## Real-World Example
A classic example is a file system:

* Files are individual elements (leaf nodes).
* Folders can contain files or other folders, allowing you to treat both files and folders in a unified way.

Let’s create a file system example where both files and folders are treated similarly, allowing us to perform operations like "display" on any structure.

### Step-by-Step Code in Java
* Define the Component Interface: This is the interface for both File and Folder, defining common operations.
* Create Leaf Class (File): Implements the component interface and represents individual items.
* Create Composite Class (Folder): Implements the component interface and can contain multiple File or Folder objects.

```java
import java.util.ArrayList;
import java.util.List;

// Component Interface
interface FileSystemComponent {
    void display(String indent);
}

// Leaf Class: File
class File implements FileSystemComponent {
    private String name;

    public File(String name) {
        this.name = name;
    }

    @Override
    public void display(String indent) {
        System.out.println(indent + "File: " + name);
    }
}

// Composite Class: Folder
class Folder implements FileSystemComponent {
    private String name;
    private List<FileSystemComponent> components = new ArrayList<>();

    public Folder(String name) {
        this.name = name;
    }

    public void addComponent(FileSystemComponent component) {
        components.add(component);
    }

    @Override
    public void display(String indent) {
        System.out.println(indent + "Folder: " + name);
        for (FileSystemComponent component : components) {
            component.display(indent + "    ");
        }
    }
}

// Client Code
public class CompositePatternExample {
    public static void main(String[] args) {
        // Create files
        File file1 = new File("file1.txt");
        File file2 = new File("file2.txt");
        File file3 = new File("file3.txt");

        // Create folders and add files/folders to them
        Folder folder1 = new Folder("Folder1");
        Folder folder2 = new Folder("Folder2");

        folder1.addComponent(file1);
        folder1.addComponent(file2);

        folder2.addComponent(folder1); // Adding folder1 to folder2
        folder2.addComponent(file3);

        // Display the structure
        folder2.display("");
    }
}
```
### Output
```console
Folder: Folder2
    Folder: Folder1
        File: file1.txt
        File: file2.txt
    File: file3.txt
```

The Composite Pattern is ideal for handling tree-like structures, where you need to treat individual and composite objects in a uniform way.



