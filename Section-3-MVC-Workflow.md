We will continue expanding on our build that we stared in [Section 2][https://github.com/theoriginalvisagie/Object-Oriented-PHP-MVC-Udemy/wiki/Section-2-MVC]

# Base Controller Class:
We are going to move to our `Controller.php` file in the `libraries` folder. This is our base controller for our framework. All the controllers we create are goign to `extend` this controller.

```php
<?php
    /**
     * Base Controller
     * Loads models and views
     */

    class Controller{
        // Load the Model
        public function model($model){
            // Look for model file 
            require_once("../app/models/".$model.".php");

            //Instantiate model
            return new $model();
        }

        // Load View
        public function view($view, $data = array()){
            // Look for view file 
            // echo "HERE". $view;
            if(file_exists("../app/views/".$view.".php")){
                require_once("../app/views/".$view.".php");
            }else{
                die("View does not exist.");
            }
        }
    }

    
    
?>
```