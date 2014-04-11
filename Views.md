#Views
What do you see... Proudly brought to you by a view. As part of the MVC boilerplate the most esthetically pleasing part is the View. This is where you define the style the user will see every time he or she visits your website. Ipso Facto the mark-up. A view is a instance of a controller class. Therefore a user will not see anythig if there is no view for a controller. So lets make a view for show_controller.php.
```bash
$ [make-file] [project-directory]/src/site/templates/view/show.html.php
```

##Conventions
As it is a view and build for mark-up and not php we prefer to use the mark-up conventions of php.
```html
<?php
// show.html.php
?>

<div>
    <?= "this echo's" ?>
</div>
<div>
    <?php if (true): ?>
        <?= "this is a if statement"; ?>
    <?php endif ?>
</div>
```

The file name consist of a few elements like the file extention witch is composite of html and php ending with php. Also if the name has a space it is indicated with a undescore. This convention is for both and views and partials Here is an example. 
```
partial name: media_player.html.php
```

##Partials
A partial is a piece of reusable mark-up that can be used in any view. This keepts the actual markup pieces smal and highly maintainable. Imagine maintaining 5 pages using the same mark-up. As soon as you make a change you have to reiterate that action for every page that has that piece of markup. partials can be made as follow
```bash
$ [make-file] [project-directory]/src/site/templates/view/media_player.html.php
```
Now we must include the partial in our mark-up.
```html
<div class="media-partial">
    <?= $this->partial('media_partial'); ?>
</div>
```

##assets
##
