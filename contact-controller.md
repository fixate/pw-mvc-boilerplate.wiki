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

[PREVIOUS](/controller-overrides.md)
