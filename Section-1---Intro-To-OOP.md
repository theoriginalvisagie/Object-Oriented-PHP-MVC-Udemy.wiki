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