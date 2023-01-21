# Common coding design pettrans with java examples
Coding design patterns are a set of best practices and solutions to common software development problems. They are reusable, proven solutions that can be applied to different situations and can save time and improve code quality. In this blog, we will explore some common coding design patterns in Java and provide examples of how they can be used.

### 1. Singleton Pattern:

The singleton pattern is a design pattern that ensures that a class has only one instance, and provides a global access point to that instance. This is useful in situations where a single instance of a class needs to be shared across multiple parts of an application.

An example of a singleton class in Java would be a class that manages database connections. We only want one instance of this class to exist, so that all parts of the application use the same connection.

```Java
public class DatabaseConnection {
    private static DatabaseConnection instance = null;

    private DatabaseConnection() {}

    public static DatabaseConnection getInstance() {
        if (instance == null) {
            instance = new DatabaseConnection();
        }
        return instance;
    }
}
```

### 2. Observer Pattern

The observer pattern is a design pattern that allows objects to be notified when the state of another object changes. This is useful in situations where multiple objects need to be updated when a change occurs in another object.

An example of an observer pattern in Java would be a class that represents a weather station. We want multiple objects (such as weather apps) to be notified when the temperature or humidity changes.

```Java
public class WeatherStation {
    private List<Observer> observers;
    private int temperature;
    private int humidity;

    public WeatherStation() {
        observers = new ArrayList<>();
    }

    public void addObserver(Observer observer) {
        observers.add(observer);
    }

    public void removeObserver(Observer observer) {
        observers.remove(observer);
    }

    public void setTemperature(int temperature) {
        this.temperature = temperature;
        notifyObservers();
    }

    public void setHumidity(int humidity) {
        this.humidity = humidity;
        notifyObservers();
    }

    private void notifyObservers() {
        for (Observer observer : observers) {
            observer.update(temperature, humidity);
        }
    }
}
```

### 3. Factory Pattern

The factory pattern is a design pattern that creates objects without specifying the exact class of object that will be created. This is useful in situations where a class needs to create objects of different classes, but the exact class is not known until runtime.

The Factory Design Pattern is a creational design pattern that provides an interface for creating objects in a super class, but allows subclasses to alter the type of objects that will be created.

Here's an example of the factory pattern in Java:
```Java
interface Shape {
   void draw();
}

class Rectangle implements Shape {
   public void draw() {
      System.out.println("Inside Rectangle::draw() method.");
   }
}

class Square implements Shape {
   public void draw() {
      System.out.println("Inside Square::draw() method.");
   }
}

class Circle implements Shape {
   public void draw() {
      System.out.println("Inside Circle::draw() method.");
   }
}

class ShapeFactory {
   public Shape getShape(String shapeType){
      if(shapeType == null){
         return null;
      }		
      if(shapeType.equalsIgnoreCase("CIRCLE")){
         return new Circle();
      } else if(shapeType.equalsIgnoreCase("RECTANGLE")){
         return new Rectangle();
      } else if(shapeType.equalsIgnoreCase("SQUARE")){
         return new Square();
      }
      return null;
   }
}

class FactoryPatternDemo {
   public static void main(String[] args) {
      ShapeFactory shapeFactory = new ShapeFactory();
      Shape shape1 = shapeFactory.getShape("CIRCLE");
      shape1.draw();
      Shape shape2 = shapeFactory.getShape("RECTANGLE");
      shape2.draw();
      Shape shape3 = shapeFactory.getShape("SQUARE");
      shape3.draw();
   }
}

```

In this example, the ShapeFactory class is the factory class that creates objects of different Shape classes (i.e. Rectangle, Square and Circle) based on the input provided. The getShape method takes a string input and returns an object of the corresponding class. The FactoryPatternDemo class is the client class that uses the factory class to create objects of different classes.

This pattern is useful in situations where a class cannot anticipate the type of objects it must create, or when a class wants its subclasses to specify the objects it creates.

These are just a few examples of common coding design patterns in Java. By understanding and applying these patterns, developers can write better, more efficient code and solve common software development problems with ease.