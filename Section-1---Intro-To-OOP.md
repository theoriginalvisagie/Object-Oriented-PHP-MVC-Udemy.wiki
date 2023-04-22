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