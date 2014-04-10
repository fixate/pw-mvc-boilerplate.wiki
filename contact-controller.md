#Contact Controller
This controller implements the module InputField that can be found in the wire folder under modules of your processwire install.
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
Now that the field has been defined we must add attributes for markup.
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


[PREVIOUS](/controller-overrides.md)
