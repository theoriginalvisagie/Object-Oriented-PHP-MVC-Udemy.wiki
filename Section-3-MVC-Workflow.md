We will continue expanding on our build that we stared in [Section 2][https://github.com/theoriginalvisagie/Object-Oriented-PHP-MVC-Udemy/wiki/Section-2-MVC]

# Base Controller Class:
We are going to move to our `Controller.php` file in the `libraries` folder. This is our base controller for our framework. All the controllers we create are going to `extend` this controller.

The code defines a PHP class called Controller, which appears to be the base controller for a simple web application. The Controller class is responsible for loading models and views, making it easier to build an application following the Model-View-Controller (MVC) pattern.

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

Here is a breakdown of what is happening:

1) `class Controller { ... }`
This line defines a new class called Controller.

2) `public function model($model) { ... }`
This method, model, is used to load a model in the application. It accepts a single argument, $model, which should be the name of the model to be loaded.

3) `require_once("../app/models/".$model.".php");`
This line uses the `require_once` statement to include the PHP file for the specified model. The file path is constructed by concatenating the base path `"../app/models/"`, the name of the model in `$model`, and the file extension `".php"`.

4) `return new $model();`
This line creates a new instance of the model class and returns it. The new keyword is used to instantiate the class, whose name is stored in the `$model` variable.

5) `public function view($view, $data = array()) { ... }`
This method, view, is used to load a view in the application. It accepts two arguments: `$view`, which is the name of the view to be loaded, and `$data`, which is an optional array of data to be passed to the view. If no data is provided, it defaults to an empty array.

6) `if(file_exists("../app/views/".$view.".php")) { ... } else { ... }`
This conditional checks if the specified view file exists by using the `file_exists` function. If the file exists, it will include the file using the `require_once` statement; otherwise, it will terminate the script execution with an error message.

7) `require_once("../app/views/".$view.".php");`
This line uses the `require_once` statement to include the PHP file for the specified view. The file path is constructed by concatenating the base path `"../app/views/"`, the name of the view in `$view`, and the file extension `".php"`.

8) `die("View does not exist.");`
If the specified view file does not exist, this line will terminate the script execution and display the error message "View does not exist."

In summary, the Controller class serves as the base controller for the web application, providing methods to load models and views, following the Model-View-Controller (MVC) pattern.

After we have built the above code we can head back to our `Pages.php` file within our `controller` folder and update the code to accept and use the `Controller` base class:

```php
<?php
    class Pages extends Controller{

        public function __construct(){

        }

        public function index(){
            $data = array("tile"=>"Welcome");
            $this->view("pages/index",$data);
        }

        public function about(){
            $data = array("tile"=>"About");
            $this->view("pages/about", $data);
        }
    }
?>
```

# Loading Views:

For each controller that we create we will create a file in our `views` folder. As you can see from the last snippet of code we have two functions: `index' and `about`. We can go ahead into our `views` folder and create a new subfolder called `pages` and within that we create two more files, `index.php` and about.php`.

Our functions, take in two parameters, `$view` and `$data`. Look at the below code:
```php
 public function index(){
   $data = array("tile"=>"Welcome");
   $this->view("pages/index",$data);
 }
```

Here we are passing the view we want to access to our `view` controller along with the data it needs to use.

Head over to the `index.php` file you created and add the following:
```php
<h1><?php echo $data["title"];?></h1>
```

This reads and displays the data we passed into the view from our controller.

# Config:

We are going to define a couple of things in `config.php` that we will use throughout the application. This makes it easier for us to change things in one place.

```php
<?php
    //App Root
    define("APPROOT",dirname(dirname(__FILE__))) ;
    // URL Root
    define("URLROOT","http://localhost/mvc") ;
    // Site Name
    define("SITENAME","MVC");

    /*=====[DB PARAMS]=====*/
    define("DB_HOST","localhost");
    define("DB_USER","root");
    define("DB_PASS","");
    define("DB_NAME","tmvc");
    /*==========*/
?>
```

Don't forget to include it in your `bootstrap.php` file

Within the `bootstrap.php` file, we can very quickly end up in a position where we have hundreds of includes. PHP has a function called `spl_autoload_register()`. This includes your files for you. The only prerequisite is that the file name needs to match the class name in both spelling and case.

Change your `bootstrap.php` to the following:

```php
<?php
    // Config
    require_once("config/config.php");

    // Autoload core libs
    spl_autoload_register(function($classname){
        require_once("libraries/".$classname.".php");
    });
?>
```

# Header & Footers:

Here we are going to work on our Headers and footers so that we do not need to write the code in every file that needs it. We build them in one place and then include them everywhere.

In our `views` folder we will created a new subfolder called `inc` and then we created two files called `header.php` and `footer.php`

### header.php
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="<?php echo URLROOT;?> /css/style.css">
    <title><?php echo SITENAME;?></title>
</head>
<body>
```

### footer.php
```php
    <script src="<?php echo URLROOT;?> /js/main.js"></script>
</body>
</html>
```

With all the views we create we will need to include our header and footer:

```php
<?php require_once(APPROOT."/views/inc/header.php");?>
<h1><?php echo $data["title"];?></h1>
<?php require_once(APPROOT."/views/inc/footer.php");?>
```

# DB Setup:

In our `config.php` file we are going to add a couple of constants for our app:

```php
<?php
    //App Root
    define("APPROOT",dirname(dirname(__FILE__))) ;
    // URL Root
    define("URLROOT","http://localhost/object-Oriented-PHP-MVC-Udemy/traversymvc") ;
    // Site Name
    define("SITENAME","MVC");

    /*=====[DB PARAMS]=====*/
    define("DB_HOST","localhost");
    define("DB_USER","root");
    define("DB_PASS","");
    define("DB_NAME","mvc");
    /*==========*/
?>
```

After this lets go to `database.php` in the `libraries` folder and add the following:
```php
<?php
    /**
     * PDO DB Class
     * Connect to DB
     * Create prepared statments
     * Bind Values
     * Return rows and values
     */

    class Database{
        private $host = DB_HOST;
        private $user = DB_USER;
        private $pass = DB_PASS;
        private $dbName = DB_NAME;

        private $dbh;
        private $stmt;
        private $error;

        public function __construct(){
            //Set DSN
            $dsn = "mysql:host=".$this->host.";dbname=".$this->dbName;
            $options = array(
                PDO::ATTR_PERSISTENT => true, 
                PDO::ATTR_ERRMODE=>PDO::ERRMODE_EXCEPTION
            );

            //Create PDO instance

            try{
                $this->dbh = new PDO($dsn, $this->user, $this->pass, $options);
            }catch(PDOException $e){
                $this->error = $e->getMessage();
                echo $this->error;
            }
        }

        // Prep Statment with query
        public function query($sql){
            $this->stmt = $this->dbh->prepare($sql);
        }

        public function bind($param, $value, $type=null){
            if(is_null($type)){
                switch(true){
                    case is_int($value):
                        $type = PDO::PARAM_INT;
                        break;
                    case is_bool($value):
                        $type = PDO::PARAM_BOOL;
                        break;
                    case is_null($value):
                        $type = PDO::PARAM_NULL;
                        break;
                    default:
                    $type = PDO::PARAM_STR;
                }
            }

            $this->stmt->bindValue($param, $value, $type);
        }

        // Execute the prepared statement
        public function execute(){
            return $this->stmt->execute();
        }
    
        // Get result set as array of objects
        public function resultSet(){
            $this->execute();
            return $this->stmt->fetchAll(PDO::FETCH_OBJ);
        }
    
        // Get single record as object
        public function single(){
            $this->execute();
            return $this->stmt->fetch(PDO::FETCH_OBJ);
        }
    
        // Get row count
        public function rowCount(){
            return $this->stmt->rowCount();
        }

    }
?>
```

For us to be able to use the database class we will need a model. Go to your `models` folder and create a new model. We are going to create `Post.php`

```php
<?php
    class Post{
        private $db;

        public function __construct(){
            $this->db = new Database();
        }

        public function getPosts(){
            $sql = "SELECT *, p.id as postID, u.id as userID, p.created_at as postCreated, u.created_at as userCreated FROM posts p
                    LEFT JOIN users u ON u.id=p.userID
                    ORDER BY p.created_at DESC";
            $this->db->query($sql);

            $results = $this->db->resultSet();

            return $results;
        }

        public function addPost($data){
            $this->db->query("INSERT INTO posts (title, userID, body) VALUES(:title, :userID, :body)");
            // Bind values
            $this->db->bind(":title", $data["title"]);
            $this->db->bind(":userID", $data["userID"]);
            $this->db->bind(":body", $data["body"]);
      
            // Execute
            if($this->db->execute()){
              return true;
            } else {
              return false;
            }
        }

        public function updatePost($data){
            $this->db->query("UPDATE posts SET title=:title, body=:body WHERE id=:id");
            // Bind values
            // echo "POST<pre>".print_r($data,true)."</pre>";
            $this->db->bind(":id", $data["id"]);
            $this->db->bind(":title", $data["title"]);
            $this->db->bind(":body", $data["body"]);
      
            // Execute
            if($this->db->execute()){
              return true;
            } else {
              return false;
            }
        }

        public function deletePost($id){
            $this->db->query("DELETE FROM posts WHERE id = :id");
            // Bind values
            // echo "POST<pre>".print_r($data,true)."</pre>";
            $this->db->bind(":id", $id);
      
            // Execute
            if($this->db->execute()){
              return true;
            } else {
              return false;
            }
        }

        public function getPostById($id){
            $this->db->query("SELECT * FROM posts WHERE id = :id");

            $this->db->bind(":id", $id);

            $row = $this->db->single();

            return $row;
        }
    }
?>
```