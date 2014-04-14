#Views
What do you see... Proudly brought to you by a view. As part of the MVC boilerplate the most aesthetically pleasing part is the View. This is where you define the style the user will see every time he or she visits your website. Ipso Facto the mark-up. A view is a instance of a controller class. Therefore a user will not see anything if there is no view for a controller. So lets make a view for show_controller.php.
```bash
$ [make-file] [project-directory]/src/site/templates/view/show.html.php
```

##Kinds of Partials
There are three kind of views in this boilerplate.
* Application Layout
* Email Layout
* Page Layout
* Partial Layout

###Application Layout
An application layout defines the common layout elements for every page of the website. You will find this in views under layouts folder. 

###Page Layout
Defines the content layout of the page that the user is visiting. This is where you will add page specific code.

###Partial Layout
This defines a small part of the website mark-up that is reusable.

###Email Layout

###View Structure
Lets have a look at mark-up to show how the views are being brought together.
```html
<?php 
//application.html.php
?>

<html>
<?= $this->partial('meta') ?>
<body>
    <?= $this->partial('header') ?>
    <main>
        <?php $this->spit();//gets the content based on template ?> 
    </main>
    <?= $this->partial('footer') ?>
</body>
</html>
```
Lets output show as the content.
```html
<?php 
//show.html.php
?>

<blockquote>
    This is a great concert!!
    <?= $this->partial('media_player') ?>
</blockquote>
```
With this code run it will now render to be:
```html
<?php 
// browsers output
?>

<html>
<meta>
<body>
    <header>
        This is header.
    </header>
    <main>
        <blockquote>
            This is a great concert!!
            This is a media Player.
        </blockquote>
    </main>
    <footer>
        This is footer.
    </footer>
</body>
</html>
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
<?php
// show.html.php
?>

<div class="media-partial">
    <?= $this->partial('media_partial'); ?>
</div>
```

##Assets
Assets is a built in function to help tighten the workload in views. The assets function goes toe the location of your assets folder and gets whatever you put into the $path variable. Lets look at header and how it gets logo.svg.
```html
<?php
// header.html.php
?>

<a class="logo" href="<?= $config->urls->root; ?>">
  <svg width="100" height="100">
    <image xlink:href="<?= $this->assets('img/logo.svg'); ?>" src="<?= $this->assets('img/logo.png'); ?>" width="100" height="100" />
  </svg>
</a>
```
The assets function is also getting the min css and js for your website when it is in production mode. This helps you to debug your javascript and css more effectively when you enable production mode.

##Helper
The helper functions are set in controller. In essence a helper is a function defined as part of the controller class but for the purpose of being called in the view and outputting data. To define a helper it must be added to the controller. [Read more](/controller-functions.md) about that. Lets call a function that returns an array in a view.
```html
<?php
// show.html.php
?>
<h1>
    A list of tasks
</h1>
<ul>
    <?php foreach ($this->get_artist_show_preperation() as $task): ?>
        <li>
            <?= $task ?>
        </li>
    <?php endforeach ?>
</ul>
```


##Spit
This function is called in the application.html.php folder. What this function does is get the content of the page. The content layout is set in the views specific to the visited page.
```html
<?php
// application.html.php
?>

<main class="area-content" role="main">
        <?php $this->spit(); ?>
</main><!-- .area-content -->
```
The spit function above would output the page visited. So lets say the user visited show then the following markup will be output.
```html
<?php
// show.html.php
?>

<div>
    This is the show.html.php's markup
</div>
```
