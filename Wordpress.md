Rimg is also fully capable to implement in your [Wordpress](https://wordpress.com) setup. Just enable as you've read in the [README](https://github.com/joeyvandijk/rimg/blob/master/README.md) and follow the next steps (mostly about Wordpress hooks):

* use ```add_image_size( 'micro', 160,0,true);``` that you miss in the default settings. When you add an image it will follow these instructions to render them in all formats, while showing only 1 in your media library in Wordpress!
* disable the image sizes you do not need to minimize the use of space and time to render all the versions of an image
* ```php
function custom_rename_images($image) {
    // Split the $image path
    $info = pathinfo($image);
    $dir = $info['dirname'] . '/';
    $ext = '.' . $info['extension'];
    $name = wp_basename($image, '$ext');

    // New Name
    $name_prefix = substr($name, 0, strrpos($name, '-'));
    $size_extension = substr($name, strrpos($name, '-') + 1);
    $image_sizes = explode('x', $size_extension);
    $image_type = '';
    switch($image_sizes[0]){
        case '160':
            $image_type = 'micro';
            break;

        ......

        default:
            $image_type = 'small';
            break;
    }
    $new_name = $dir . $name_prefix . '-' . $image_type . $ext;

    // Rename the intermediate size
    $did_it = rename($image, $new_name);

    // Return if successful
    if ($did_it) return $new_name;

    // Return on fail
    return $image;
}
add_filter('image_make_intermediate_size', 'custom_rename_images');```
* use [Upscale-images](https://github.com/bjornjohansen/upscale-images) to ensure all images are scaled correctly when no high resolution versions exist.

Now you enabled responsive images (rendering) and added the ```Javascript``` (Rimg) to make it all work in your Wordpress-site.
