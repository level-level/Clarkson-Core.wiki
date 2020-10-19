# Twig Templating

## Template Hierarchy

Uses the [internal Template Hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/) so `index.php` will become `index.twig` or `archive-company.php` will become  `archive-company.twig`, and still have all Posts or Custom Post Types available in `objects` variable a.k.a. “all the posts from The Loop”.

## Custom templates

If you would like to create a custom page template then create a file that is prefixed with `template-`, so it will become `template-headquarter.twig`. This template can be selected through the regular Page template dropdown.

With each custom template you can create a custom WordPress Object that get’s loaded on that specific page.

## Register a custom template for Custom Post Types 

If you would like to make a custom template available for a Custom Post Type (WP 4.7) then you will have to register this specific post type via the `clarkson_core_templates_types_for_%TEMPLATE_NAME.twig%`.

````
<?php
add_filter('clarkson_core_templates_types_for_template-headquarter.twig', function( $post_types ){
    $post_types[] = 'company';
    return $post_types;
});
````