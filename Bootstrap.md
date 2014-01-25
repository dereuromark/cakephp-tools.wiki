My application bootstrap usually looks like this:

```php
// Load plugins
CakePlugin::loadAll();

// Import Tools bootstrap
App::import('Lib', 'Tools.Bootstrap/MyBootstrap');

// Optionally, when using Auth
App::uses('Auth', 'Tools.Lib');
```

Furthermore I also include configs via configs.php and configs_private.php (excluded from version control!):

```php
Configure::load('configs'); // Needs at least 1 $config[] array to work

define('CONFIGS_PRIVATE', dirname(__FILE__) . DS . 'configs_private.php');
if (file_exists(CONFIGS_PRIVATE)) {
	require_once CONFIGS_PRIVATE;
}
```