The continuum library is designed to help with extracting data from some source, transforming it however necessary and loading it into state.

The key concepts are as follows:

* The core construct supported by the library is called a `domain`. Domains are meant to be a semantic foundation for how you organize your code both logically and on disk.
* Domains are the *thing* that wires everything thing together. Often called an *orchestrator*, domains serve as the entry point to all other sub-components so that each of them can remain agnostic to implementation and single-responsibility. Ie, the `Store` doesn't have to care about what `Model` does.
* Strongly typed: Because each child component remains agnostic to the implementation of others, it is recommended to use the `Domain` wrapper for all domain interactions as the Domain will ensure that each sub-module is receiving the appropriate type of data/configuration. 
    * For example, `Domain` will ensure that only data of type `Data` will be written to the store. The store itself has no idea that `Data` exists to preserve functional purity.
    * This means that you could *technically* write anything you want into the store. Using each module in a standalone fashion is what makes this an ideology and confluence of tools as opposed to a framework.
