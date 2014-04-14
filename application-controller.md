#Application Controller
Warning! These functions will be overridden by the functions on \[Template-name\]_controller.php. [Read more](/controller-overrides.md) on handeling overrides.

We will be looking at an application controller containing the following code.
```php
<?php
//application_controller.php

class ApplicationController extends Controller {
    private $artist_show_preperation = [];

    function get_artist_show_preperation() {
        return $this->artist_show_preperation;
    }

    function set_artist_show_preperation($value) {
        $this->artist_show_preperation = $value;
    }
}
?>
```

##Initializer
According to the lifecyle defined on [[Controllers]] page, the initializer is run first. Here we will be adding a piece of code used by the artist page the view is loaded.
```php
<?php
//application_controller.php

class ApplicationController extends Controller {
    function initialize() {
        $this->helper('get_artist_show_preperation');
    }
}
?>
```
Calling this helper function in the view can be done as follow.
```html
<?php
//show.html.php
?>

<ol class="artist-preperation">
    <?php foreach ($this->get_artist_show_preperation() as $task): ?>
        <li>
            <?= $task ?>
        </li>
    <?php endforeach ?>
</ol>
```

This is an example of what can be done in the initialize function. Be careful of overriding this as it is not actually supposed to be used in a \[Template-name\]_controller.php.

##Before
According to the life cycle defined on [[Controllers]] page, the before is run second. This is the place where any desired functions can be added to run before render is run. Now let us

Lets look at an example for before. We will be creating an array that is a list of jobs before artist can perform for us.
```php
<?php
//application_controller.php

class ApplicationController extends Controller {
    function before() {
        $this->set_artist_show_preperation(array("Unload Van", "Setup Equipment", "Soundcheck"));
    }
}
?>
```

In the same way we can add a after the show variable.

##index
According to the life cycle defined on [[Controllers]] page, the index is run third. The function is run by the boilerplate and does not need you to code much.

###Render
For the application controller the render function is defined in the index. This is the fallback for any page's render function. Therefore you don’t need to define a index function for each page's controller.

The standard render function will look like the following.
```php
<?php
//application_controller.php

class ApplicationController extends Controller {
    // Fallback index
    function index() {
        return $this->render($this->config->page->template->name);
    }
}
?>
```

##After
According to the life cycle defined on [[Controllers]] page, the after is run last. Here you would not typically define variables or redefine them. As the page has already been output. A good example of code that would run here is javascript that would make a change to the page.

[[Controllers]][NEXT](/template-controller.md)