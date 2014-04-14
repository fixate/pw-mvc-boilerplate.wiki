#Controllers

## Introduction

As part of MVC this is the 'C' that is short for controller. Controllers are used to initialize any data that the front end developer might need. This data can either be made available in a function or in a variable that calls a function. We will be having a look at both of these methods and how they fit into the controller life cycle.

##Controller Information
###Reasons to separate code from views:
* Add the data used within separate a place from mark-up.
* Keep views code concise and mark-up focused.
* Keep view code small and easy to maintain.
* Prevent copying of code by making functions available to views that need them. 

###Controller Life cycle
* initialize
* before
* call index
    - render
* after
[Read more] on the life cycle.

###Controller Location
If you used the [yoeman fixate generator](../../../generator-fixate-pw). Controllers are found at: 
```bash
$ cd [project-directory]/src/site/templates/controllers/
```
otherwise the directory would be:
```bash
$ cd [your-processwire-install]/site/templates/controllers/
```

###Different controllers:
There are two kind of controllers, the first is the application_controller.php and the second is the [template-name]\_controller.php. The small difference between the two is any function or variable you might require on more than one page you add in the application\_controller.php, and any page specific logic you would add to the [template-name]\_controller.php. [template-name]\_controller.php needs to be created as you require them. Be careful of adding code and copying it across your controllers.

Lets take a look at the different type of controllers.
* [Application Controller](./application-controller.md)
* [Template specific](./template-controller.md)
* [Controller Functions](./controller-functions.md)
* [Controller Variables](./controller-vars.md)
* [Controller Overrides](./controller-overrides.md)
* [Contact Controller](./contact-controller.md)