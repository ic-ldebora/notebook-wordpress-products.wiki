## CSS
- `wp_register_style()` Registers the library to make it available as a dependency, but without execute it. Its arguments are:
  - `$handle: string` Name with which the library will be identified in WordPress.
  - `$src: string|boolean` String to specify the source of libraries. Boolean to call all needed dependencies without creating a new one. It's like an alias to make a set of libraries without callings a new one.
  - `$deps: array` Array of strings that will contain the names or handles that were previously registered, or directly register a new one.
  - `$ver: string|boolean|null` Important in case you have a cache version to be able to ask the browser to regenerate the request in case of modifications.
  - `$media: string` Allows CSS to run everywhere, or at a specific resolution or device.

- `wp_enqueue_style()` It will execute the indicated libraries if they are registered. Its arguments are:
  - `$handle: string` Name with which the library will be identified in WordPress.
  - `$src: string|boolean` String to specify the source of the libraries. Boolean to call all needed dependencies without creating a new one. It's like an alias to make a set of libraries without calling a new one.
  - `$deps: array` Array of strings that will contain the names or handles that were previously registered, or directly register a new one.
  - `$ver: string|boolean|null` Important in case you have a cache version to be able to ask the browser to regenerate the request in case of modifications.
  - `$media: string` Allows CSS to run every everywhere, or at a specific resolution or device.

## Script
- `wp_register_script()` Registers the library to make it available as a dependency, but without execute it. Its arguments are:
  - `$handle: string` Name with which the library will be identified in WordPress.
  - `$src: string|boolean` String to specify the source of the libraries. Boolean to call all needed dependencies without creating a new one. It's like an alias to make a set of libraries without calling a new one.
  - `$deps: array` Array of strings that will contain the names or handles that were previously registered, or directly register a new one.
  - `$ver string|boolean|null` Important in case you have a cache version to be able to ask the browser to regenerate the request in case of modifications.
  - `$in_footer: boolean` Indicates whether to run in the header of footer.

- `wp_enqueue_script()` It will execute the indicated libraries if they are registered. Its arguments are:
  - `$handle: string` Name with which the library will be identified in WordPress.
  - `$src: string|boolean` String to specify the source of the libraries. Boolean to call all needed dependencies without creating a new one. It's like an alias to make a set of libraries without calling a new one.
  - `$deps: array` Array of strings that will contain the names or handles that were previously registered, or directly register a new one.
  - `$ver: string|boolean|null` Important in case you have a cache version to be able to ask the browser to regenerate the request in case of modifications.
  - `$in_footer: boolean` Indicates whether to run in the header of footer.

## Manage libraries dynamically
Managing libraries dynamically allows you to use templates in different places. As soon as the site is changed, the URLs are automatically regenerated. Furthermore, the use of dependency registration allows PHP to control the flow in which the different libraries are loaded and avoid problems such as duplicate libraries.
