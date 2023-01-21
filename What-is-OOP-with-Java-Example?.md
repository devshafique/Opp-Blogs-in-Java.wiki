## Object-oriented programming?
Object-oriented programming (OOP) is a programming paradigm that uses objects and their interactions to design applications and computer programs. It is based on the concept of objects, which have properties and methods, and are used to represent real-world entities. OOP has four main principles: encapsulation, inheritance, polymorphism and abstraction. In this blog post, we will discuss the basics of OOP and provide a coding example in Java to help you understand how it works.

### Encapsulation:
Encapsulation is the practice of keeping an object's properties and methods private, and allowing them to be accessed only through a public interface. This ensures that the object's internal state is not accidentally modified by other parts of the program, and also allows the object's implementation to be changed without affecting other parts of the program.

### Inheritance:
Inheritance allows one class to inherit the properties and methods of another class, making it easy to reuse code and create a hierarchy of classes. For example, a class called "Car" might inherit from a class called "Vehicle", which would contain properties and methods common to all vehicles.

### Polymorphism:
Polymorphism allows objects of different classes to be treated as objects of a common base class. For example, a program that takes a "Vehicle" object as an input could also take a "Car" object, since a "Car" is a type of "Vehicle".

### Abstraction:
Abstraction is the process of hiding the implementation details and showing only the necessary information to the user. It helps to reduce complexity and increase reusability.

Here is an example of a class called "Animals" in Java that demonstrates encapsulation, inheritance, polymorphism, and abstraction:
```Java
abstract class Animals {
    private int age;
    private String name;

    public Animals(int age, String name) {
        this.age = age;
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public String getName() {
        return name;
    }

    //abstract method for sound
    public abstract void makeSound();
}

class Mammal extends Animals {
    private boolean hasFur;

    public Mammal(int age, String name, boolean hasFur) {
        super(age, name);
        this.hasFur = hasFur;
    }

    public boolean getHasFur() {
        return hasFur;
    }

    @Override
    public void makeSound() {
        System.out.println("Mammal sound");
    }
}

class Bird extends Animals {
    private boolean canFly;

    public Bird(int age, String name, boolean canFly) {
        super(age, name);
        this.canFly = canFly;
    }

    public boolean getCanFly() {
        return canFly;
    }

    @Override
    public void makeSound() {
        System.out.println("Bird sound");
    }
}

class TestPolymorphism {
    public static void main(String[] args) {
        Animals animal1 = new Mammal(5, "dog", true);
        Animals animal2 = new Bird(3, "parrot", true);
        animal1.makeSound();
        animal2.makeSound();
    }
}

```

In this example, the "Animals" class is an abstract class, which means that it cannot be instantiated. It has two private properties, "age" and "name", and two public methods, "getAge()" and "getName()", that allow the properties to be accessed. The class also has an abstract method "makeSound()".

The "Mammal" and "Bird" classes inherit from the "Animals" class, and add new properties, "hasFur" and "canFly" respectively. These classes also override the "makeSound()" method and provide their own implementation.

In the "TestPolymorphism" class, we create two objects, "animal1" and "animal2", of different classes, "Mammal" and "Bird", respectively, but we refer to them as an "Animal" type. The polymorphism allows the program to treat these objects as objects of the common base class "Animals" and call the "makeSound()" method on them.

This example demonstrates encapsulation by keeping the properties and methods of the objects private and accessing them through public methods, inheritance by creating a hierarchy of classes and reusing the properties and methods of the base class, polymorphism by treating objects of different classes as objects of a common base class and abstraction by hiding the implementation details and showing only the necessary information to the user.