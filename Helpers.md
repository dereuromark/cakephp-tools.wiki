My AppHelper usually inherits the Tools MyHelper:
```php
App::uses('MyHelper', 'Tools.View/Helper');

class AppHelper extends MyHelper {
}
```

Furthermore, you can use aliasing to use any of the Tools plugin helpers as if they were normal App helpers:
```php
App::uses('MyController', 'Tools.Controller');

/**
 * AppController
 *
 */
class AppController extends MyController {

	public $helpers = array(
		'Session', 
		'Html' => array('className' => 'Tools.HtmlExt'), 
		'Form' => array('className' => 'Tools.FormExt'), 
		'Tools.Common',
		'Tools.Format', 
		'Tools.Datetime', 
		'Tools.Numeric', 
		'AssetCompress.AssetCompress',
		...
	);

}
```