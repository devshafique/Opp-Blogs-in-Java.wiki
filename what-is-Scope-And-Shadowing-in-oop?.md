## Scope And Shadowing

Scope and shadowing are important concepts in object-oriented programming (OOP) that refer to the visibility and accessibility of variables and methods within a program.

Scope refers to the portion of a program where a variable or method can be accessed. In Java, there are three types of scope: local, instance, and class.

Local scope refers to variables and methods that are defined within a block of code, such as within a method or a loop. These variables and methods are only accessible within that block of code and are not visible outside of it.

Instance scope refers to variables and methods that are defined within a class, but outside of any method. These variables and methods are associated with an instance of the class and are accessible within any method of that instance.

Class scope refers to variables and methods that are defined within a class, but are marked as "static." These variables and methods are associated with the class itself and are accessible from any instance of the class.

Shadowing occurs when a variable or method with the same name is defined in a more localized scope, such as within a method or loop. In this case, the more localized variable or method "shadows" the variable or method defined in a larger scope, making it inaccessible within that localized scope.

Here's an example of scope and shadowing in Java:
```Java
class Example {
    int x = 10; // instance variable
    static int y = 20; // class variable

    public void method1() {
        int x = 30; // local variable
        System.out.println(x); // prints 30
        System.out.println(this.x); // prints 10
        System.out.println(y); // prints 20
    }

    public static void main(String[] args) {
        Example example = new Example();
        example.method1();
    }
}

```

In this example, there are three variables named "x": an instance variable with a value of 10, a local variable within the method "method1" with a value of 30, and a class variable "y" with a value of 20.

Within the "method1" method, the local variable "x" shadows the instance variable "x," making it inaccessible. However, the instance variable can still be accessed using the "this" keyword, which refers to the current instance of the class. The class variable "y" is accessible from within the method because it is marked as "static."

It is important to be aware of scope and shadowing when writing OOP code in order to avoid confusion and unexpected behavior.