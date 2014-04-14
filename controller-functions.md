#Functions Available To Controllers
Lets look at a short list for quick reference:
* helper()
* add_view_vars()
* get_view_vars()

##helper()
A helper is a function you can call from the view. This is an alternative to making a variable available that is set to call the function in renders array. The best place to do this in application\_controller.php would be in initialize. The reason for this is:
* index might be overwritten by \[template\]_controller.php if it exists
* before is commonly used in a page specific controller as \[template\]_controller.php
* after is not logical as it is at the end of the cycle

###Application Controller Helpers
Lets add a helper in application_controller.php.
```php
<?php
//application_controller.php

class ApplicationController extends Controller {
    function initialize() {
        $this->helper('render_media_player');
    }

    function render_media_player() {
        echo "this is a media player";
    }
}
?>
```

###Template Specific Controller Helpers
Now artist wants his visitors to share the mediaplayer from the page show. So we want another helper for a \[template\]_controller.php type page. The following code would do this.
```php
<?php
//show_controller.php
class ApplicationController extends Controller {
    function initialize() {
        parent::initialize();

        $this->helper('render_media_player_social');
    }

    function render_media_player_social() {
        echo "share this";
    }
}
?>
```
But there are better ways. Helpers can be added in before...
```php
<?php
//show_controller.php

class ShowController extends ApplicationController {
    function before() {
        $this->helper('render_media_player_social');
    }

    function render_media_player_social() {
        echo "share this";
    }
}
?>
```
or index/page_show
```php
<?php
//show_controller.php

class ShowController extends ApplicationController {
    function index() {
        $this->helper('render_media_player_social');

        return $this->render(array());
    }

    function render_media_player_social() {
        echo "share this";
    }
}
?>
```

###Helpers In Views
Lets look at how we would now use this helper in a view.
```html
<?php
//show.html.php
?>

<div>
    <?= $this->render_media_player() ?>
</div>
<div>
    <?= $this->render_media_player_social() ?>
</div>
```

##add_view_vars() And get_view_vars()
As part of the mvc-boilerplate for processwire, there is a build in function that can be used to add vars for use in the controller. Lets look at some examples of how we can add these vars and how they are represented in the array. We will add in before and render them after for each example.

For this example we will add a list of cd's the artist sells at a show.
```php
<?php
//show_controller.php 
// A recommended method

function before () {
    $this->add_view_vars(array('1st CD For Sale'=>'Paul'));        
    $this->add_view_vars(array('1st CD For Sale'=>'Paul\'s People'));        
    $this->add_view_vars(array('2nd CD For Sale'=>'Banner up High'));
    $this->add_view_vars(array('3rd CD For Sale'=>'Surrender'));   
}

function after () {
    foreach ($this->get_view_vars() as $key => $value) {
        if (strpos($key, 'CD For Sale') !== false) {
            echo "<div>".$value."</div>";
        }
    }
}
?>
```
```output
Output :
Paul's People
Banner up High
Surrender
```

Another example that adds to the array in a different way.
```php
<?php
//show_controller.php 
// A recommended method

function before () {
    $this->add_view_vars('1st CD For Sale', 'Paul');        
    $this->add_view_vars('1st CD For Sale', 'Paul\'s People');
    $this->add_view_vars('2nd CD For Sale', 'Banner up High');
    $this->add_view_vars('3rd CD For Sale', 'Surrender');   
}

function after () {
    foreach ($this->get_view_vars() as $key => $value) {
        if (strpos($key, 'CD For Sale') !== false) {
            echo "<div>".$value."</div>";
        }
    }
}
?>
```
```output
Output :
Paul's People
Banner up High
Surrender
```

Another example that adds to the array in a different way. Not recommended.
```php
<?php
//show_controller.php 
// A highly unrecommended duggy method

function before () {
    $this->add_view_vars(array('Paul\'s People', 'Banner up High'));
    $this->add_view_vars(array('Surrender'));   
}

function after () {
    foreach ($this->get_view_vars() as $key => $value) {
        if ($key >= 0) {
            echo "<div>".$value."</div>";
        }
    }
}
?>
```
```output
Output :
show
Paul's People
Banner up High
Surrender
```
As you can see show has been output. This is an issue caused by php as '0' will output the first value in the array along with any key 0. There are two solutions to this. Otherwise this will not be a suggested method as it can break any search for '0' or first. (Although you will not know for certain)

A method to handle this would be to initialize a dummy key '0' and exclude 0 from output.
```php
<?php
//show_controller.php 

function before () {
    //dummy key
    $this->add_view_vars(array('Dummy'));

    //array values
    $this->add_view_vars(array('Paul\'s People', 'Banner up High'));
    $this->add_view_vars(array('Surrender'));   
}

function after () {
    foreach ($this->get_view_vars() as $key => $value) {
        //exclude 0 from output
        if ($key >= 1) {
            echo "<div>".$value."</div>";
        }
    }
}
?>
```
```output
Output :
Paul's People
Banner up High
Surrender
```

[[PREVIOUS|template-controller.md]]\$#9098[[NEXT|controller-vars.md]]
