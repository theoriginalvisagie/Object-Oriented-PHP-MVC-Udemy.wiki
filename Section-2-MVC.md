# What is MVC?

Model-View-Controller (MVC) is a software design pattern commonly used for developing user interfaces, particularly web applications. It separates the application logic into three interconnected components, which makes it easier to maintain, scale, and test the code. The three components are the Model, View and Controller.

## Model:
Represents the application's data and business logic. It manages the storage, retrieval, and manipulation of data, often interacting with databases or other data sources.

Example: In a blog application, the Model would be responsible for managing posts and comments, as well as performing operations like creating, reading, updating, and deleting (CRUD) these entities.

## View: 
Represents the presentation layer of the application, which is responsible for displaying the data to the user. It typically consists of HTML templates and styling (CSS).

Example: In a blog application, the View would be responsible for displaying the list of posts, showing the content of a specific post, and rendering the comment section.

## Controller:

Acts as an intermediary between the Model and the View. It receives user input from the View, processes it, updates the Model if necessary, and then updates the View to reflect any changes in the Model.

Example: In a blog application, the Controller would be responsible for handling user actions, such as submitting a new post, adding a comment, or deleting a post.

To better illustrate MVC, let's consider a simple blog application example:

1) A user visits the blog homepage. The Controller receives the request and asks the Model to fetch the list of posts.
2) The Model retrieves the posts from the database and returns them to the Controller.
3) The Controller then provides the data to the View, which renders the list of posts in a visually appealing format for the user to see.
4) If the user decides to add a comment to a post, they enter their comment and click the "Submit" button.
5) The Controller receives the user's input, validates it, and asks the Model to store the new comment in the database.
6) The Model updates the database and informs the Controller that the action has been completed successfully.
7) The Controller then updates the View, which displays the new comment to the user.

***

In summary, the MVC pattern enables a clear separation of concerns, making it easier to manage, modify, and test different parts of the application independently.

![Model1](https://user-images.githubusercontent.com/67701001/233927542-54af5375-d94a-4e17-a7cb-affa23312a90.png)


# Creating Your Own MVC project:

Most languages can follow the MVC patter, but we are specifically going to look at how to do it in PHP. A lot of modern tech uses principles from MVC such as Laravel, CodeIgniter, Symphony etc.

## Folder Structure:
First thing is first we will set up a folder structure as below and then start working through the files to build up our framework.

- MVC
  - app
    - config
    - controllers
    - libraries
      - core.php // creates array from url
      - database.php // CRUD applications for db (model uses this)
      - controller.php // lodes models from other views
    - views
    - helpers
    - .htacess // Options - Indexes
    - bootstrap.php // includes file
  - public
    - css
      - style.css
    - js
      - main.js
    - img
    - .htaccess
    - index.php
  - .htaccess

## Directing Everything Through `index.php`;

We want to direct everything through the `index.php` file in our public folder. We do this by using a `.htaccess` file. We will create the file in our public folder:

```htaccess
<IfModule mod_rewrite.c>
  Options -Multiviews
  RewriteEngine On
  RewriteBase /mvc/public
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteRule  ^(.+)$ index.php?url=$1 [QSA,L]
</IfModule>
```

Since we have a `bootstrap.php` file in our app where all our includes are going to be, we will call that file in our `index.php` file:

```php
<?php
  require_once("../app/bootstrap.php");
?>
```

## The Core:

Let's add one more `.htaccess` file to limit down what is accessible a bit more. Create a new file in your root and add the following:

```htaccess
<IfModule mod_rewrite.c>
  RewriteEngine on
  RewriteRule ^$ public/ [L]
  RewriteRule (.*) public/$1 [L]
</IfModule>
```

Open up the `bootstrap.php` file and then include all the following:

```php
    // Config
    require_once("config/config.php");
    //Load Libraries
    // require_once("libraries/Core.php");
    // require_once("libraries/Controller.php");
    // require_once("libraries/Database.php");

    // Autoload core libs
    spl_autoload_register(function($classname){
        require_once("libraries/".$classname.".php");
    });
```

Next open the `core.php` file and add the following:

```php
<?php
    /** App Core Class
     *  Creates URL & loads controller
     *  URL format - /controller/method/params
     */

    class Core{
        protected $currentController = "Pages";
        protected $currentMethod = "index";
        protected $params = [];

        public function __construct(){
            //print_r($this->getUrl());
           $url = $this->getUrl();
           //Look for first value in controllers

           if(file_exists("../app/controllers/".ucwords($url[0]). ".php")){
               //If file exists
               $this->currentController = ucwords($url[0]);
               //Unset 0 index
               unset($url[0]);
           }

           //Require Controller
           require_once("../app/controllers/".$this->currentController.".php");

           $this->currentController = new $this->currentController;

           //Check for second param -> method to be called
           if(isset($url[1])){
               //Check to see if method exists
               if(method_exists($this->currentController, $url[1])){
                   $this->currentMethod = $url[1];
                   unset($url[1]);
               }
           }

           //get params
           $this->params = $url ? array_values($url) : [];

           //Call callback with array of params
           call_user_func_array([$this->currentController, $this->currentMethod], $this->params);

        //    echo "HERE".$this->currentMethod;
        }

        public function getUrl(){
            // echo $_GET['url'];
            if(isset($_GET['url'])){
               
                //Split Url to use
                $url = rtrim($_GET['url'],"/");
                $url = filter_var($url, FILTER_SANITIZE_URL);

                //Turn into array
                $url = explode("/",$url);
                return $url;
            }
        }
    }
?>
```

In order for us to use the core functionality we need to instantiate it in our public `index.php` file:

```php
<?php
    require_once("../app/bootstrap.php");

    //Init core lib
    $init = new Core;
?>
```

Next head over to your `controllers` folder and create a file called `Pages.php`. This is the default file that will be loaded if the system cannot find the controller specified in the url:

```php
class Pages{
  public function __construct(){
    echo "Pages Loaded";
  }
}
```

## Methods & Parameters:

In the code above that we created for the `cotroller.php` there is this block of code:

```php
//Require Controller
    require_once("../app/controllers/".$this->currentController.".php");

    $this->currentController = new $this->currentController;

     //Check for second param -> method to be called
     if(isset($url[1])){
       //Check to see if method exists
       if(method_exists($this->currentController, $url[1])){
          $this->currentMethod = $url[1];
           unset($url[1]);
        }
     }
```

Within this code we are looking/doing the following:

1) `require_once("../app/controllers/".$this->currentController.".php");`
This line uses the `require_once` statement to include the PHP file for the specified controller. The file path is constructed by concatenating the base path `"../app/controllers/"`, the name of the controller in `$this->currentController`, and the file extension `".php"`.

2) `$this->currentController = new $this->currentController;`
This line creates a new instance of the controller class and assigns it to the `$this->currentController` property. The new keyword is used to instantiate the class, whose name is stored in the `$this->currentController` property.

3) `if(isset($url[1])){ ... }`
This conditional checks if the second element of the `$url` array is set. If it is, it means that there might be a method to be called in the controller.

4) `if(method_exists($this->currentController, $url[1])){ ... }`
This conditional checks if the method specified in `$url[1]` actually exists within the instantiated controller. The `method_exists` function returns true if the method exists and false otherwise.

5) `$this->currentMethod = $url[1];`
If the method exists, this line assigns the method name to the `$this->currentMethod` property.

6) `unset($url[1]);`
This line removes the method name from the `$url` array by unsetting its second element (i.e., the method name). This is typically done to clean up the array and leave only the remaining parameters that might be passed to the method.

Overall, this code snippet is responsible for loading and instantiating the correct controller and determining the method to be called based on the provided URL.