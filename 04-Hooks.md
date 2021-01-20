## What are?
WordPress functions that allow us to add our own code to the execution of WordPress to neither cause errors within WordPress nor lose our changes on later updates of the framework.

## Types
- `add_action` Allows to add code or some functionality in the WordPress execution. It is invoked by `do_action`.
```
<?php
  function our_action_name() {
    // TODO: Our functionality.
  }
  
  // Adds the our_action_name function to the wp_head hook.
  add_action('wp_head', 'our_action_name');
?>
```

- `add_filter` Same as `add_action` but it receives an argument which can be modified and returned. It is invoked by `apply_filters`.
```
<?php
  function our_filter_name($title) {
    // TODO: Our functionality/transformation of the parameter.
	return $title;
  }
  
  // Adds the our_filter_name function to the the_title hook.
  add_filter('the_title', 'our_function_name');
?>
```
