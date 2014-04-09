#Application Controller
##Initializer
According to the lifecyle defined on [[Controllers]] page, the initializer is run first.

##Before
This is the place where any desired functions can be added to run before render is run. 

Lets look at an example 
'''php
//application_controller.php

class HomeController extends ApplicationController {
    ...

    before() {
        set_artist_show_preperation();
    }

    ...
}
'''

Warning! This will be overridden by the render on \[Template-name\]_controller.php. [Read more](/controller-overrides.md) on handeling overrides.

##Render
For the application controller the render function is defined in the index. This is the fallback for any page's render function. Therefore you dont need to define a index function for each page's controller.

##After

##Functions Avalible
###