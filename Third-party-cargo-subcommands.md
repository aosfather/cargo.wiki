Third-party cargo subcommands
=============================

Cargo is designed to be extensible with new subcommands without having to modify Cargo itself. This is achieved by translating a `cargo` invocation of the form `cargo (?<command>[^ ]+)` into an invocation of an external tool `cargo-${command}` that then needs to be present in one of the user's `$PATH` directories.

Known third-party subcommands
-----------------------------

Below is a list of known community-developed subcommands. Please add your own if it's intended and ready for general use.

* [cargo-dot](https://github.com/maxsnew/cargo-dot) – generate graphs of a Cargo project's dependencies
* [cargo-ls](http://github.com/jakub-/cargo-ls) – list the dependency tree of a package