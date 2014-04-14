#Contact Controller
This controller implements the module InputField that can be found in the wire folder under modules of your processwire install. This is part of processwire and the reason for it being applied in this way and not in a way where you configure the module is so you don't override that code and hinder its reuse ability.
```bash
$ cd [processwire-install]/wire/module/Inputfield
```

##get_contact_form()
The function is made available to the contact page by default as part of your processwire install as follow.
```php
<?php 
//contact_controller.php

class ContactController extends ApplicationController {
    function index() {
        return $this->render(array(
            'form' => $this->get_contact_form()
        ));
    }
}
?>
```
```html
<?php
//contact.html.php
?>

<?= $form ?>
```

##Form Items
The form can contain a list of items. You can see what items can be added in the modules directory. Here is a list of all the possible items. 
* InputfieldButton
* InputfieldCheckbox
* InputfieldEmail
* InputfieldFieldset
* InputfieldFloat
* InputfieldForm
* InputfieldHidden
* InputfieldInteger
* InputfieldMarkup
* InputfieldName
* InputfieldPassword
* InputfieldSelect
* InputfieldSelectMultiple
* InputfieldText
* InputfieldTextArea
* InputfieldURL

###Adding an Item
First thing to do when adding an item to the form would be to define that item. Lets define a form_name InputfieldText to be added.
```php
<?php
//contact_controller.php

function get_contact_form() {
    $form_name = $modules->get("InputfieldText");
}
?>
```
Now that the field has been defined we must add attributes for mark-up.
```php
<?php
//contact_controller.php

function get_contact_form() {
    //labels can be an empty space or a string "name"
    $form_name->label = " "; 
    //required can be true(1) or false(0)
    $form_name->required = 1; 
    //format is ([html attribute], name)
    $form_name->attr('class', 'form__item'); 
    //now the item must be appended to be output
    $form->append($form_name);
}
?>
```
Now that it has been added it is time to sanitize the field. A list of sweet sanitizers can be found in the process wire documentation [here](http://processwire.com/api/variables/sanitizer/). It is also simple to implement. You will find a list of sanitizers being called lower in the get_contact_form() function. Lets show you how.
```php
<?php
// contact_controller.php

/* 
 * It is vital for the check error to be done before you can
 * sanitize the inputs. To find the proper place to add the
 * code insert "// sanitise inputs" into your IDE's search function
 */
if($form->getErrors()) {
                $output = $form->render();
} else {
    // sanitise inputs
    $sender_name = $sanitizer->text($input->post->name);
    //more code
}
?>
```
Fields like dropdowns does not need to be sanitized but they should be checked for existence, like all fields that are user dependant should be.



[PREVIOUS](./controller-overrides.md)
