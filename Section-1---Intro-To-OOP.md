# What is OOP:

OOP stands for Object Oriented Programming. This is a type of "style" of programming. OOP is a much more structured way of building software.

## Why do we use OOP?

Procedural code can become very messy very quickly as there is no standard structure that we need to follow.

Below are 5 reasons why we use OOP:

1. Cleaner & better organised
2. Modular structure
3. Better for dev teams
4. Re-usability
5. Easier to maintain

## Objects vs Classes:

People that are just starting out tend to get confused about the difference between an object and a class.

The best way to think about a class is to think about it as a blueprint. There is mainly one class and this class contains properties & methods.

Now, we can create "instances" of this class. If we take our blueprint analogy and we say, okay. I have the starting block to a car. The objects and methods inside the class will be stuff like, "How many wheels does it have?", "What size is the engine?" etc.

Our basic structure/class of our car is as follows:
 - 4 wheels
 - 2 doors
 - 2.0l engine
 - standard headlights

When we create an instance of our class/object, we essentially "copy" the basic structure and then we can create a Ferrari instance of our class.

## Classes, Properties & Methods:

Let's look at an example of creating a class:
```php
<?php
  class User{
    public $name = 'Your name';
  }
?>
```

In the above example we created a class with the name of `User` and it has a property of `$name`.
When we call this class the default `$name` property will be "Your name", but we can create a different instance of this class that does not call the default property.

```php
<?php
  $user = new User();
  $user->name = "John Doe";
?>
```

Here we are creating a new instance by using the `new` keyword and then naming this instance `$user`. We then tell php that the `$name` property of the class needs to be overridden to "John Doe".

Methods are functions contained with in a class. By using our example above with the car we can created different methods:

```php
<?php
  class Car{
    public $typeOfCar = 'Ford';
    public $wheelSize = '14inch';
    public $paintColor = 'Red';
    public $numDoors = '4';
   
    function setTypeOfCar($typeOfCar){
      $this->typeOfCar = $typeOfCar;
    }

    function setWheelSize($wheelSize){
      $this->wheelSize = $wheelSize;
    }

    function setPaintColor($paintColor){
      $this->paintColor = $paintColor;
    }

    function setNumDoors($numDoors){
      $this->numDoors = $numDoors;
    }
  }
?>
```

Here we have 4 methods `setTypeOfCar()`,`setWheelSize()`,`setPaintColor()`,`setnumDoors()` each of them doing what the name says. We have declared default properties for each of these methods at the top of the class, but now we can customise our car as follows:

```php
$ferarri = new Car();

$ferarri->setTypeOfCar("Ferarri");
$ferarri->setWheelSize("22inch");
$ferarri->setPaintColor("Green");
$ferarri->setNumDoors("2");
```

## Constructors & Destructures:

Constructors and destructors are special methods used within a class to initialise and clean up objects of that class. Constructors are called when an object is created, and destructors are called when the object is no longer needed or when the script ends. Let's use the `Car` class as an example to illustrate how constructors and destructors work in PHP:

```php
class Car {
    private $make;
    private $model;
    private $year;

    // Constructor
    public function __construct($make, $model, $year) {
        $this->make = $make;
        $this->model = $model;
        $this->year = $year;

        echo "Car object has been created: {$this->make} {$this->model} ({$this->year})\n";
    }

    // Destructor
    public function __destruct() {
        echo "Car object has been destroyed: {$this->make} {$this->model} ({$this->year})\n";
    }

    // Other methods...
}
```

In this example, we have a `Car class` with a constructor and a destructor. The constructor takes three arguments: $make, $model, and $year. When an object of the Car class is created, the constructor is automatically called, initialising the object with the given make, model, and year, and echoing a message to indicate that the object has been created.

The destructor doesn't take any arguments. When the `Car object` is no longer needed (e.g., when it goes out of scope or when the script ends), the destructor is automatically called, and a message is echoed to indicate that the object has been destroyed:

```php
$car1 = new Car('Toyota', 'Corolla', 2020);
// Output: Car object has been created: Toyota Corolla (2020)

unset($car1);
// Output: Car object has been destroyed: Toyota Corolla (2020)
```

## Access Modifiers:

Access modifiers in PHP are used to control the visibility and accessibility of class properties and methods. There are three access modifiers in PHP: `public`, `private`, and `protected`.

1) `public`: A property or method declared as public can be accessed from anywhere, including within the class itself, from child classes, and from instances of the class (objects).

```php
class MyClass {
    public $publicVar = 'I am a public variable';

    public function publicMethod() {
        echo 'I am a public method';
    }
}

$obj = new MyClass();
echo $obj->publicVar; // Output: I am a public variable
$obj->publicMethod(); // Output: I am a public method
```

2) `private`: A property or method declared as private can only be accessed within the class itself. It cannot be accessed from child classes or from instances of the class (objects).

```php
class MyClass {
    private $privateVar = 'I am a private variable';

    private function privateMethod() {
        echo 'I am a private method';
    }

    public function accessPrivate() {
        echo $this->privateVar;
        $this->privateMethod();
    }
}

$obj = new MyClass();
// echo $obj->privateVar; // This would result in a fatal error
// $obj->privateMethod(); // This would result in a fatal error
$obj->accessPrivate(); // Output: I am a private variable I am a private method
```

3) `protected`: A property or method declared as protected can be accessed within the class itself and from child classes, but not from instances of the class (objects).

```php
class MyClass {
    protected $protectedVar = 'I am a protected variable';

    protected function protectedMethod() {
        echo 'I am a protected method';
    }
}

class ChildClass extends MyClass {
    public function accessProtected() {
        echo $this->protectedVar;
        $this->protectedMethod();
    }
}

$obj = new ChildClass();
// echo $obj->protectedVar; // This would result in a fatal error
// $obj->protectedMethod(); // This would result in a fatal error
$obj->accessProtected(); // Output: I am a protected variable I am a protected method
```

##  Getters & Setters:

Getters and setters are methods in PHP classes that allow you to access and modify class properties in a controlled manner. They are used to implement encapsulation, which is a fundamental principle of object-oriented programming. By using getters and setters, you can validate data, control access, and enforce certain constraints when dealing with class properties:

```php
class Person {
    private $name;
    private $age;

    // Getter for the name property
    public function getName() {
        return $this->name;
    }

    // Setter for the name property
    public function setName($name) {
        if (!empty($name)) {
            $this->name = $name;
        } else {
            echo "Name cannot be empty.\n";
        }
    }

    // Getter for the age property
    public function getAge() {
        return $this->age;
    }

    // Setter for the age property
    public function setAge($age) {
        if ($age >= 0 && $age <= 120) {
            $this->age = $age;
        } else {
            echo "Age must be between 0 and 120.\n";
        }
    }
}
```

In this example, we have a `Person class` with private properties `$name` and `$age`. Instead of accessing these properties directly, we use getters (`getName()` and `getAge()`) and setters (`setName()` and `setAge()`) to access and modify their values.

The getters simply return the current value of the property, while the setters perform validation before setting the property's value. For example, `setName()` ensures that the name is not empty, and `setAge()` ensures that the age is between 0 and 120.

Here's an example of how to use the Person class:

```php
$person = new Person();

$person->setName('John Doe');
$person->setAge(30);

echo 'Name: ' . $person->getName() . "\n"; // Output: Name: John Doe
echo 'Age: ' . $person->getAge() . "\n";   // Output: Age: 30

$person->setName('');               // Output: Name cannot be empty.
$person->setAge(-5);                // Output: Age must be between 0 and 120.
$person->setAge(125);               // Output: Age must be between 0 and 120.
```

In this example, we create a Person object and use the setters to set the name and age. Then, we use the getters to retrieve and display the name and age. Finally, we try to set invalid values for the name and age, and the setters prevent these values from being assigned to the properties.

## Inheritance & Implementation:

Inheritance and implementation in PHP are concepts used in object-oriented programming to promote code reusability and modularity.

1) Inheritance: Inheritance allows a class (child class) to inherit properties and methods from another class (parent class). This enables code reusability by allowing you to create a new class that extends the functionality of an existing class without modifying the original class:

```php
// Parent class
class Animal {
    protected $name;

    public function __construct($name) {
        $this->name = $name;
    }

    public function speak() {
        echo "I am an animal and my name is {$this->name}.\n";
    }
}

// Child class
class Dog extends Animal {
    public function speak() {
        echo "Woof! I am a dog and my name is {$this->name}.\n";
    }
}

$animal = new Animal('Buddy');
$animal->speak(); // Output: I am an animal and my name is Buddy.

$dog = new Dog('Max');
$dog->speak(); // Output: Woof! I am a dog and my name is Max.
```

In this example, we have a parent class `Animal` and a child class `Dog` that inherits from `Animal` by using the `extends` keyword. The child class `Dog` inherits the constructor and the `speak()` method from the parent class but overrides the `speak()` method to provide its own implementation.

2) Implementation: Implementation refers to the process of providing concrete implementations for the methods declared in an interface. In PHP, interfaces are used to define a contract or a blueprint for a class, specifying what methods the class must implement. A class can implement an interface by using the `implements` keyword.

Here's an example of implementation in PHP:

```php
// Interface
interface Drawable {
    public function draw();
}

// Class implementing the Drawable interface
class Circle implements Drawable {
    private $radius;

    public function __construct($radius) {
        $this->radius = $radius;
    }

    public function draw() {
        echo "Drawing a circle with radius {$this->radius}.\n";
    }
}

// Class implementing the Drawable interface
class Rectangle implements Drawable {
    private $width;
    private $height;

    public function __construct($width, $height) {
        $this->width = $width;
        $this->height = $height;
    }

    public function draw() {
        echo "Drawing a rectangle with width {$this->width} and height {$this->height}.\n";
    }
}

$circle = new Circle(5);
$circle->draw(); // Output: Drawing a circle with radius 5.

$rectangle = new Rectangle(10, 20);
$rectangle->draw(); // Output: Drawing a rectangle with width 10 and height 20.
```

In this example, we have an interface `Drawable` that defines a single method `draw()`. We also have two classes, `Circle` and `Rectangle`, which both implement the Drawable interface by providing their own implementations for the `draw()` method. This guarantees that both classes have a `draw()` method, which is useful when working with collections of drawable objects.

In summary, inheritance and implementation in PHP allow you to create modular, reusable, and maintainable code by reusing properties and methods from parent classes and implementing methods from interfaces.

## Static Methods & Properties:

In PHP, static methods and properties are elements of a class that can be accessed directly, without creating an instance of the class. They are prefixed with the keyword `static` and belong to the class itself, not to any particular instance of the class. This makes them ideal for utility functions and global data that doesn't need to be associated with specific objects.

1) Static Properties:
Static properties are used to store class-level data, which is shared among all instances of a class. To declare a static property, you use the `static` keyword followed by the property's visibility (public, protected, or private) and the property's name. To access a static property, you use the class name followed by the scope resolution operator `::` and the property name.

```php
class MyClass {
    public static $myStaticProperty = "Hello, World!";
}

echo MyClass::$myStaticProperty; // Output: Hello, World!
```

2) Static Methods:
Static methods are functions that belong to a class but do not require an instance of the class to be called. Like static properties, static methods are defined using the `static` keyword followed by the method's visibility (public, protected, or private) and the method's name. To call a static method, you use the class name followed by the scope resolution operator `::` and the method name.

```php
class MyClass {
    public static function myStaticMethod() {
        return "Hello, World!";
    }
}

echo MyClass::myStaticMethod(); // Output: Hello, World!
```

Keep in mind that static methods cannot access non-static properties and methods, as they are not associated with any instance of the class. If you need to access an instance-specific property or method, you should create an instance of the class and use instance methods and properties instead.

Static methods and properties are useful in certain situations. You might consider using them when:

1) Utility functions: 
If you have a function that doesn't depend on the state of an object and performs a generic operation, you can make it a static method. This avoids the need to create an instance of the class just to call that method. For example, utility functions for data validation, string manipulation, or mathematical calculations can be static methods.

```php
class StringUtil {
    public static function toUpperCase($str) {
        return strtoupper($str);
    }
}

echo StringUtil::toUpperCase('hello'); // Output: HELLO
```

2) Singelton patter:
In some cases, you may want to limit a class to a single instance. By using static properties and methods, you can implement the Singleton pattern, ensuring that only one instance of the class exists.

```php
class Singleton {
    private static $instance;

    private function __construct() {}

    public static function getInstance() {
        if (self::$instance === null) {
            self::$instance = new self();
        }
        return self::$instance;
    }
}

$instance1 = Singleton::getInstance();
$instance2 = Singleton::getInstance();
var_dump($instance1 === $instance2); // Output: bool(true)
```

3) Global state or configuration: 
Static properties can be used to store global state or configuration data that should be shared among all instances of a class. For example, you might use a static property to store a database connection or a configuration setting.

```php
class Database {
    private static $connection;

    public static function setConnection($connection) {
        self::$connection = $connection;
    }

    public static function getConnection() {
        return self::$connection;
    }
}

Database::setConnection($myConnection);
$connection = Database::getConnection();
```

4) Constants: 
PHP allows you to define class constants using the `const` keyword. Although not exactly static properties, class constants serve a similar purpose, allowing you to store constant values that are shared among all instances of a class. Use constants for values that do not change during the execution of a script.

```php
class Constants {
    const PI = 3.14159265359;
}

echo Constants::PI; // Output: 3.14159265359
```

Remember that static methods and properties have some limitations, such as not being able to access non-static properties and methods. Use them judiciously, and prefer instance methods and properties when you need to work with object-specific state or behavior.