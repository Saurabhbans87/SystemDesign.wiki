The Memento Design Pattern is used to save the state of an object so it can be restored later, often called an "undo" feature. In this pattern, you have three main components:

* Originator: The object whose state you want to save.
* Memento: The storage class that captures and stores the state of the Originator.
* Caretaker: Manages the saved states (mementos), allowing you to undo/redo as needed.

## Let’s Think Through a Scenario
Imagine a text editor with an undo feature. You type words in a document, but if you make a mistake, you can undo and revert to an earlier state.

Here’s the structure we’ll use:

* TextEditor: This is the Originator. It maintains the text content and creates/restores mementos of itself.
* EditorMemento: This is the Memento that stores the TextEditor's state.
* History: This is the Caretaker, managing a list of mementos so you can undo changes.

## Step-by-Step Code Implementation
### 1. Define the Memento Class (EditorMemento)
The EditorMemento class will hold the saved state (in this case, the text content).
    public class EditorMemento {
      private final String content;

      public EditorMemento(String content) {
         this.content = content;
      }

      public String getContent() {
         return content;
      }
    }
### 2. Define the Originator Class (TextEditor)
The TextEditor class will create and restore mementos of itself. It has methods to write text, save its state to a Memento, and restore from a Memento.
    public class TextEditor {
      private String content;

      public void write(String newContent) {
         content = newContent;
      }

      public EditorMemento save() {
         return new EditorMemento(content);  // Saves the current state
      }

      public void restore(EditorMemento memento) {
         content = memento.getContent();  // Restores to the saved state
      }

      public String getContent() {
         return content;
      }
    }
### 3. Define the Caretaker Class (History)
The History class manages multiple EditorMemento instances, allowing us to keep track of different states.
    import java.util.Stack;

    public class History {
    private Stack<EditorMemento> mementoStack = new Stack<>();

      public void save(EditorMemento memento) {
         mementoStack.push(memento);
      }

      public EditorMemento undo() {
         if (!mementoStack.isEmpty()) {
             return mementoStack.pop();
         }
        return null;
      }
    }
### 4. Client Code to Test the Setup
Now, let’s tie everything together in a client program. This will simulate writing, saving, and undoing changes in the text editor.

    public class Main {
      public static void main(String[] args) {
        TextEditor editor = new TextEditor();
        History history = new History();

        // Write and save some text
        editor.write("Hello, World!");
        history.save(editor.save());
        System.out.println("Content after write: " + editor.getContent());  // Output: Hello, World!

        // Make a change and save it
        editor.write("Hello, Java!");
        history.save(editor.save());
        System.out.println("Content after update: " + editor.getContent());  // Output: Hello, Java!

        // Undo to previous state
        editor.restore(history.undo());
        System.out.println("Content after undo: " + editor.getContent());  // Output: Hello, World!

        // Undo again (if needed)
        editor.restore(history.undo());
        System.out.println("Content after second undo: " + editor.getContent());  // Output: Empty or previous state
      }
    }
### Quick Recap
* EditorMemento stores a snapshot of the TextEditor’s state.
* TextEditor (Originator) creates and restores its own mementos.
* History (Caretaker) keeps track of all saved mementos to allow undo operations.

With this structure, each part of the pattern handles a specific responsibility, making the code flexible and easy to manage. This allows you to implement an undo feature easily by creating mementos as needed and restoring the TextEditor's state as desired.

