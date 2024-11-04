# Overview
The Casino `Promotions_Handler` is our first usage of federated content!

We're hitting the casino site with specific locations ("Hochatown" and "All Locations") to pull promos for the Hochatown casino to display on the landing site.

The API "model" layer is handled with `inc/class-promotions-handler.php` and displayed ("view" layer) with the template part `aside-casino-promotions.php`

## Tech Details Summary

- Responses are stored in WP Transient `hochatown_promotions` that expires every 3 hours
- Data is transformed to a simpler associative array and sorted so that "all locations" posts always appear at the end
- Endpoint is `/wp/v2/promotions` with the following url params:
```php
$url_params = array(
  'casino_location' => array( 25, 56 ),
  '_fields'         => array(
    'id',
    'title',
    'acf',
    'link',
    '_embedded',
    '_links',
    'excerpt',
  ),
  '_embed'          => array( 'wp:featuredmedia', 'wp:term' ),
);
```