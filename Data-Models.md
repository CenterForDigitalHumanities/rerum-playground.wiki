These Models represent the internal data objects that will be passed around within the Playground. All internal methods should use these schemata and also convert to these types before using them in the interface.

## Manifesto
To be a good community member, for IIIF objects, the Playground uses the [Manifesto.js](https://github.com/viewdir/manifesto/releases) library. There are broad Classes available for
* Annotation
* AnnotationPage (Presentation 3.0)
* AnnotationList (Presentation 2.21)
* Canvas
* Collection
* Manifest
* Range
* Sequence
Wherever available, these Classes should be preferred. Manifesto is written in TypeScript and typings are available.

## Users
While most of the work on the Playground is not authenticated, the User is something that can be passed around for continuity and potential customization. LocalStorage (Maybe InnoDB) can hold a generated string for `creator` attributions, which can be replaced by a user wishing to use a public Agent or personal URI.

* Default `name`s may be generated through [UZBY](https://uzby.com/api.php?min=3&max=12) when the User first visits the Playground. The name is stored in the `localStorage` as "agent" and replaced from UZBY if missing. A derivative, generated value for `localStorage.agentURI` is also created to allow access from outside the Playground. It is not valuable to actually generate these Agents in RERUM so this will rely on the [[Agent Service|Services]].
  * ⟳ reload a random name; replace in `localStorage.agent`.
  * ✎ manually change a name; replace in `localStorage.agent`.
  * 🔗 manually link a URI; store URI in `localStorage.agentURI` and attempt to resolve to import a label or name for `localStorage.agent`.

Although some of these values are stored in localStorage, it may not always be available and it is not performant to return to it over and over. Instead, we keep a User that has a simple shape:

```json
{ "@id"       : "http://playground.rerum.io/agent/Gozermarie",
  "name"      : "Gozermarie",
  "createdAt" : 1615241067,
  "lastActive": 1615298015
}
```