Using the Common component's flashMessage() you can have colorful (success, warning, error, ...) flash messages. They also can stack up (multiple messages per type). This way no message is lost when redirecting twice etc.

### Demo
[sandbox/examples/messages](http://sandbox.dereuromark.de/sandbox/examples/messages)

### Flash messages
Both Common Component and the Common Helper are added in the AppController:
```php
public $components = array(..., 'Tools.Common');
public $helpers = array(..., 'Tools.Common');
```

```php
// Using Common component
$this->Common->flashMessage('Yeah', 'success');
$this->Common->flashMessage('Yeah again!', 'success');
$this->Common->flashMessage('A Warning in yellow', 'warning');
$this->Common->flashMessage('An Error in red', 'error');
$this->Common->flashMessage('Just some white info box text', 'info');
```

Use this instead of the default code in your layout ctps:
```php
// Using Common helper
echo $this->Common->flash();
```

And don't forget to style your flash messages, e.g.:
[cakephp-sandbox/blob/master/webroot/css/flash_messages.css](https://github.com/dereuromark/cakephp-sandbox/blob/master/webroot/css/flash_messages.css)

### Transient flash messages
You can also put flash messages on top that are not stored in session but Configure (for this request only).
This can be useful if you don't intend to redirect and don't want them to show up if that happens.
```php
// Using Common component
$this->Common->transientFlashMessage('A Success message', 'success');
// etc
```
You can also add those in the view layer if needed (prior to the output, of course):
```php
// Using Common helper
$this->Common->addFlashMessage('A Success message', 'success');
```

### Output in a specific order or only specific types
You can filter the output, both in order and types:
```php
// Using Common helper
echo $this->Common->flash(array('warning', 'error'));
```
In this case it would only output the warning and error messages, in this order (Usually the order is "error, warning, success, info").

### References
http://www.dereuromark.de/2014/04/21/cakephp-flash-messages-2-0/