Now that we've covered the what we should talk a bit about the *why*. I've never liked biting off an entire framework when [I just needed one thing solved](http://discuss.joelonsoftware.com/default.asp?joel.3.219431.12), on the other hand I don't exactly like having to solve for problems (routing, etc) that have been solved time and time again by these frameworks.

The general idea behind this *ideology* is to provided each piece of functionality as separate modules while also providing an entry to help use them all together if desired. Ultimate, what I wanted to provide was:

* A system for ingesting, validating and factory-izing schemas: [`Model`].
* A means for saving application state *abstracted* from ephemeral things like UI components: [`Store`].
* A means for making requests semantically that can be consumed by multiple clients: [`Resource`].
* A means for having consistent API around application data: [`Data`].
* A means for handling sensitive data: [`Security`].
* Basic utility functions: [`Utils`].