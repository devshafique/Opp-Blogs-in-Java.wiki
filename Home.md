Model-View-Controller (MVC) is a design pattern that separates the representation of data from the user interface. This allows for easier modification and maintenance of code, as well as a more clear separation of concerns.

MVC consists of three main components: the model, the view, and the controller. The model represents the data and the business logic of the application. The view represents the user interface, and the controller handles user input and updates the model and view accordingly.

Here is a simple example of an MVC pattern implemented in Java:
`class Model {
    private int value;

    public int getValue() {
        return value;
    }

    public void setValue(int value) {
        this.value = value;
    }
}`