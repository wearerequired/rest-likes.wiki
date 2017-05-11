By default, the plugin doesn't display any like button on the front end by itself.

The following example code adds the post like count at the beginning of `the_content` and the post like button at the end of `the_content`:

```php
add_filter( 'the_content', function( $content ) {
	return get_rest_post_like_count() . $content . get_rest_post_like_button();
} );
```

This is pretty basic and would look something like this:

![Example implementation screenshot](https://www.dropbox.com/s/y747q142g3e8zyl/Screenshot%202016-10-13%2017.58.24.png?dl=1)

As you can see, the theme's default styling is utilized. The plugin itself doesn't contain any CSS.