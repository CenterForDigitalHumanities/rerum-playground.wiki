# Local Services
These services are generally confined to the playground and are not intended as a publicly accessible endpoints.

* **GetAsModel** returns the object of interest as a [[Data Model | Data Models]] for universal use within an Interface.

# Public Services
The playground exposes some services for public use. Where possible, the playground should use its own public endpoints without special accommodations.

* **Fixtures** are collected as a repository of objects that can be used as reliable examples of well-formed (or predictably deformed) JSON-LD objects.
  * *{ID}*: Every fixture should always be available by a direct call. These `uri`s are not secret and should be stable. They may not always be within the playground's namespace.
  * *{/TYPE}*: Some types of objects (Manifest, image, text) can be called by `type` without specificity if the content is not critical. The delivered object may not be the same every time, but it will match the standard format.
  * More about this, including possible parameters for specifying a request, is covered on the [[Fixtures]] page.

# Shared Services
Some core services of the playground may be dependent on other OngCDH services being reliable.

* **RERUM** for annotation and object storage.
* **Tiny Things** for sandbox saving and simple queries.
* **TPEN28** `/manifest/` endpoint for loading transcription projects, `/pageImage/` for some images like `http://t-pen.org/TPEN/pageImage?folio=105420`. 

# Linked Services
These comprise interfaces or services that will be used unmodified with existing outputs from RERUM or third-party tools.
* https://iiif.io/api/presentation/validator/service/
* https://iiif.io/api/image/validator/
* https://json-ld.org/playground/

