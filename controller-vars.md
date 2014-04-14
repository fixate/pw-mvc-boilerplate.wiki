#Controller Variables
##Variables Available
Processwire has got a large amount of variables available from their API. But some of these are commonly used and we have made these common variables avalible to the controllers. Lets have a look at the list available to the controllers and views.
* config
* fields
* input
* page
* pages
* permissions
* roles
* sanitizer
* session
* templates
* user
* users

To know what these functions mean you can read the [processwire documentation](http://processwire.com/api).

##Access Available Variables
```php
<?php
// show_controller.php

class ShowController extends ApplicationController {
    function page_show() {
        return $this->render(
            array(
              'play_list' => $this->get_play_list(),
              // add page to the render variable array
              'page_name' => $page->name,
            )
        );
    }
}
?>
```

```html
<?php
// show.html.php
?>

<blockquote>
    <?= $page_name ?>
</blockquote>
```

Or you could access it directly from the view.
```html
<?php
// show.html.php
?>

<blockquote>
    <?= $page->name ?>
</blockquote>
```

[[PREVIOUS|controller-functions.md]]\$#9098[[NEXT|controller-overrides.md]]
