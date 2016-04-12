Feature list is not complete as project is still in RFC stage.

# 1.0 (Released)

Initial release. 

* Android Service that manage execution pool and bound Event Bus events back. 
* Support IPC for heavy event processing.
* Support Request origin validation.
* Annotation support that binds Event Bus producers and listeners. 
* Annotation support for request creations.
* Annotation support for event creations.

# 1.1 (Released)

Reflection on usages: 

* Support parameterized class fields. 
* Method renames and annotation renames.
* Support request canceling. (1.1.2, removed from Maven due to a critical bug)

# 1.2 (Released)

Feature release based on usages:

* Support request dependencies.
* Support request chaining.
* Support request prioritization.

# 1.3

* Backwards compatible from now until 2.x. 

# 1.4

Feature release: Sugars.

* Support action dependencies.
* Support request caching.
* Support result caching. 
* Backwards compatible.
* RxJava Adapter.
* Support lambdas.
* Support ktolin.

# 1.5

That one right before you are ready for the world:

* Backwards compatible.
* Reach full test coverage. 
* Code Audit / Fully production ready.