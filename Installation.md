There are 2 ways to install Clarkson Core into your `mu-plugins` folder.

* A. [Quick Download](#install_a)
* B. [Composer](#install_b)

> Remember, as with all Must Use plugins, you still need to [load Clarkson](#load_mu) yourself.

## <a name="install_a"></a> A. Quick Download
[Download](https://github.com/level-level/Clarkson-Core/releases/latest) the latest stable .zip and place it within your `mu-plugins` directory.

Then [load Clarkson Core](#load_mu) as a `mu-plugin`.

## <a name="install_b"></a> B. Install via Composer

Clarkson is available on [Packagist](https://packagist.org/packages/level-level/).

1. Require `composer/installers`
````
composer require composer/installers
````

2. Require Clarkson Core
````
composer require level-level/clarkson-core
````

It's labeled as a `mu-plugin` so it will be installed in the correct folder automatically.

> Keep in mind that there are multiple ways of using Composer and WordPress.

If you want to learn more about using Composer with WordPress, please checkout  http://composer.rarst.net or https://roots.io/bedrock/docs/composer/.

## <a name="load_mu"></a> Loading Clarkson Core as a Must Use plugin

As with all Must Use plugins in the `wp-content/mu-plugins` directory, you need to load them manually or use a [mu-plugin autoloader](https://github.com/level-level/ll-plugin-autoloader/).

If you want to load Clarkson Core manually, create a `load.php` in the `mu-plugins` folder with the following content:
````
<?php
require WPMU_PLUGIN_DIR.'/clarkson-core/clarkson-core.php';
````

Now go and have fun 🎉
