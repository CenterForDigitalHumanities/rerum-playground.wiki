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

* **?uri={URI}** describes the top-level `uri` for the resource to be loaded. In most applications, this should be a resolvable HTTP or HTTPS URI. For objects that adhere to standards like IIIF or Web Annotation, this must match the included `@id` or `id` value in the resolved object. Within the playground, these objects will always be well-formed JSON-LD but it may consume external resources that are not completely compliant.
* **?{type}={URI}** is a more specific case of the above, that may allow more specific targeting or handling of known types. Examples include `collection`, `manifest`, `canvas`, `annotationPage`, or `annotation`. These may be combined to drill into a specific interface visualization such as `http://playground.rerum.io/tools/multiup.html?manifest=https://example.com/manifest.json&canvas[]=https://example.com/canvas1.json&canvas[]=https://example.com/canvas2.json` but are not required for a visualization or interface that is simpler.