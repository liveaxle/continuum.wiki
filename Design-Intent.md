Now that we've covered the *what* we should talk a bit about the *why*. I've never liked biting off an entire framework when [I just needed one thing solved](http://discuss.joelonsoftware.com/default.asp?joel.3.219431.12), on the other hand I don't exactly like having to solve for problems (routing, etc) that have been solved time and time again by these frameworks.

The general idea behind this *ideology* is to provide each piece of functionality as separate modules while also exposing an entry to help use them all together if desired. Ultimately, what I wanted to provide was:

* A system for ingesting, validating and factory-izing schemas: [`Model`].
* A means for saving application state *abstracted* from ephemeral things like UI components: [`Store`].
* A means for making requests semantically that can be consumed by multiple clients: [`Resource`].
* A means for having consistent API around data structures: [`Data`].
* A place to add custom methods for interacting with domain data: [`Service`]
* A means for handling sensitive data: [`Security`].
* Basic utility functions: [`Utils`].

And lastly, *a means of composing the above intents into an interface for a consistent architecture.*

The tl;dr of this is that the above modules are unopinionated and can be used independently. Using the `Domain` interface will wire each module together with some opinions as to how, which are covered in the [Implementation] page.

