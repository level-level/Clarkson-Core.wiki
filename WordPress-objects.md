Clarkson ships with a set of PHP classes that represent the available WordPress data types:

The main [Clarkson Object](https://github.com/level-level/Clarkson-Core/blob/master/wordpress-objects/Clarkson_Object.php) class represents `WP_Post` and has the `post_type`: `post`. This class looks like `WP_Post`, but with some more handy stuff.

Then there is the [Clarkson Term](https://github.com/level-level/Clarkson-Core/blob/master/wordpress-objects/Clarkson_Term.php) class which represents `WP_Term`.

And a [Clarkson User](https://github.com/level-level/Clarkson-Core/blob/master/wordpress-objects/Clarkson_User.php) class that represent `WP_User`.

## Implementing your own WordPress objects

You can implement and overwrite all classes with your own [custom objects](https://github.com/level-level/Clarkson-Core/wiki/Custom-objects).

## Filenaming convention

Because we can’t initialize a PHP class that has a minus within it’s name, we have to sanitize the class names:

* non-alpha and non-numeric characters become underscores `_`.
* String to lowercase is require by WordPress post-type [naming convention](https://developer.wordpress.org/reference/functions/register_post_type/#parameters).
* Minus `-` becomes underscores `_`.

> CPT `ll-company` becomes => `wordpress-objects/ll_company.php` and internaly gets initialized like `new ll_company();`.