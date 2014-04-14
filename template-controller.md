#Template Specific Controller
This page will describe how you should use a template specific controller. 

##Creating a Controller
###Create the File
There are various ways of making the file you need. Lets look at what will happen in the terminal. The controller's name must be in the format of [template-name]_controller.php. For this example we will be working with show as the show description page of artist's.

```bash
$ [make-file] [processwire-install]/site/templates/controllers/show_controller.php
```

This means that there is a template that uses mvc in processwire called show. Now we can use the controller to initialize data for the page.

###Add the Class
Now we must add to the file the required class name. The Controller must extend ApplicationController and The name of the class must be [template]Controller, where [template] begins with a capital letter in this instance.
```php
<?php
//show_controller.php

class ShowController extends ApplicationController { }
?>
```

##Initialize
The initialize function will override the one in the class ApplicationController as it extends the class. Therefore the solution is to initialize what is required and to run the initialize function from the parent.
```php
<?php
//show_controller.php

class ShowController extends ApplicationController {
    private songs = [];

    function set_play_list($array) {
        $this->songs = $array;
    }

    function initialize() {
        //initialize parent
        parent::initialize();
        
        //initialize other
        $array = ['Track_1', 'Track_2', 'Track_3', 'Track_4'];
        $this->set_play_list($array);
    }
}
?>
```

##Before
An even better place to do this and prevent overriding the function would be in the before function.
```php
<?php
//show_controller.php

class ShowController extends ApplicationController {
    private $songs = [];

    function set_play_list($array) {
        $this->songs = $array;
    }
    
    function before() {
        $array = ['Track_1', 'Track_2', 'Track_3', 'Track_4'];
        $this->set_play_list($array);
    }
}
?>
```

##Index
Index no longer has to be called index. You can now change the location where you call render to represent page_[page-name]. Lets see how that will look in php.
```php
<?php
//show_controller.php

class ShowController extends ApplicationController {
    function page_show() {
        //this overrides index
    }

    function index() {
        //this is being overridden by page_show()
    }
}
?>
```

###Render
In the render function an array with variables can be defined. So lets add a function that returns the tracks that will be played for tonight.
```php
<?php
//show_controller.php

class ShowController extends ApplicationController {
    private songs = [];

    function get_play_list() {
        return $this->songs;
    }

    function page_show() {
        return $this->render(
            array(
              'play_list' => $this->get_play_list(),
              //add another one separate with ','
            )
        );
    }
}
?>
```
Then you would use this value in the view like this.
```html
<?php
//show.html.php
?>

<ol class="track-list">
    <?php foreach ($play_list as $track): ?>
        <li>
            <?= $track ?>
        </li>
    <?php endforeach ?>
</ol>
```

[[PREVIOUS|application-controller.md]]\$#9098[[NEXT|controller-functions.md]]