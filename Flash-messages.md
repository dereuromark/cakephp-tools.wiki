Using the Common component's flashMessage() you can have colorful (success, warning, error, ...) flash messages. They also can stack up (multiple messages per type). This way no message is lost when redirecting twice etc.

```php
$this->Common->flashMessage('Yeah', 'success');
$this->Common->flashMessage('Yeah again!', 'success');
$this->Common->flashMessage('A Warning in yellow', 'warning');
$this->Common->flashMessage('An Error in red', 'error');
$this->Common->flashMessage('Just some white info box text', 'info');
```

Use this instead of the default code in your layout ctps:
```php
<?php echo $this->Common->flash(); ?>
```

And don't forget to style your flash messages, e.g.:
[cakephp-sandbox/blob/master/webroot/css/flash_messages.css](https://github.com/dereuromark/cakephp-sandbox/blob/master/webroot/css/flash_messages.css)

### Demo
[sandbox/examples/messages](http://sandbox.dereuromark.de/sandbox/examples/messages)