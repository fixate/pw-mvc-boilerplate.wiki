#Overrides in the controller
```
This is a more in depth explanation why certain code gets overridden and how you should handle it.
```
##Reasons for Overrides
###Functions being overwritten
Firstly the following list defines all the functions that can be overridden.
* initialize
* index
* before
* after

###Why this happens
Now the reason an override happens is that application controller extends Controller a class from the core and every controller extends ApplicationController. The class of the file application\_controller.php. This means that all the code in the code from ApplicationController is being used in the \[Template_name\]_controller.php's class. Then if you redefine that function it will be overridden because it is being implemented from Controller. The same goes for all the above mentioned classes.

##Handling Overrides
A way to handle an override to not override the code in the parent is to include the code from the parent class. Lets look at. For the show\_controller.php we want to initialize a value. Now using initialize will override initialize in application controller so we will handle it with the following code.
```php
<?php 
// show_controller.php

class ShowController extends ApplicationController {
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
As you can see we are initializing parent initialize in the child initialize that is overriding the parent initialize.

##Best Practice For The Boilerplate
###initialize
The best practice would be to not use initialize in your lower level controllers and use the before function instead. But there is still a work around if you need to. 

###index
In the case of index you would want to override the fallback in almost all cases. There is however an extra piece of functionality to the index. As briefly touched in a previous page of the documentation. One can call a page specific index that is names page\_[page-name]. This can be useful where one wants functions to be different and have different values for pages that use the same name. A controller has a fallback render in ApplicationController therefore one doesn't need to define index every controller. In fact you don't even need to have a controller for every page.

###before and after
Before and after functions are best used for controllers that are page specific or as also commonly referenced lower level controllers. But as always there is a workaround as shown above.

[[PREVIOUS|controller-vars.md]]\$#9098[[NEXT|contact-controller.md]]