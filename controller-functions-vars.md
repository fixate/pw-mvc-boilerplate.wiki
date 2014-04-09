#Functions Avalable To Controllers
##helper()
A helper is a function you can call from the view. This is an alternative to making a variable avalibe that is set to call the function in render's array. The best place to do this in application_controller.php would be in initialize. The reason for this is:
* index might be overwritten by \[template\]_controller.php if it exists
* before is commonly used in a page specific controller as \[template\]_controller.php
* after is not logical as it is at the end of the cycle

###Application Controller Helpers
Lets add a helper in application_controller.php.
```php
//application_controller.php

class ApplicationController extends Controller {
    function initialize() {
        $this->helper('render_media_player');
    }

    function render_media_player() {
        echo "this is a media player";
    }
```

###Template Specific Controller Helpers
Now artist wants his visitors to share the mediaplayer from the page show. So we want another helper for a \[template\]_controller.php type page. The following code would do this.
```php
//show_controller.php

class ApplicationController extends Controller {
    function initialize() {
        parent::initialize();

        $this->helper('render_media_player_social');
    }

    function render_media_player_social() {
        echo "share this";
    }
```
But there are better ways. Helpers can be added in before...
```php
//show_controller.php

class ShowController extends ApplicationController {
    function before() {
        $this->helper('render_media_player_social');
    }

    function render_media_player_social() {
        echo "share this";
    }
```
or index/page_show
```php
//show_controller.php

class ShowController extends ApplicationController {
    function index() {
        $this->helper('render_media_player_social');

        return $this->render(array());
    }

    function render_media_player_social() {
        echo "share this";
    }
```


###Helpers In Views
```html
//show.html.php

<div>
    <?= $this->render_media_player() ?>
</div>
<div>
    <?= $this->render_media_player_social() ?>
</div>
```

##add_view_vars()
##get_view_vars()
##

