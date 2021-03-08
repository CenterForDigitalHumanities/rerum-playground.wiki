These are the expectations of the calls and endpoints that we control. They are hopefully close to those used by external tools.

## Paths
The patterns within the main `location.path` are used for guiding calls into specific interfaces or services.

* **/api/** accesses machine-focused endpoints for working with the playground.
* **/tools/** houses the interfaces focused on user interaction with internal tools.
* **/docs/** represent the meta-descriptions for tools and services targeting a human user.
* **/fixtures/** organizes the demo objects used for examples.

## Hashes
A value in the `location.hash` is used by browsers to jump to a specific element `id` or `name`, but may also be used in a limited way to preselect a subdocument of interest within an interface. Hashes should attempt to avoid collision with bookmark elements (the default behavior) and must not be used for services without interfaces.

* **#{@ID}** loads an interface with the object matching the `@id` or `id` mentioned as the "focus" or "selected" item in the interface being loaded. Watching this hash is possible within a tool as well, if it is helpful for navigating within a complex object without reloading the page. This pattern also allows for a user to share an address that primes the workspace for the item of interest without an additional step.

## Query Strings
The `location.search` or `URLParams()` in the portion of the address after the `?` is easy to use for simple key-value pairs and can be passed easily with `GET`s, hyperlinks, or uncomplicated `fetch()` requests.