# User-Defined Semantic Namespaces for Persistent Filesystem Objects

A design proposal for giving persistent filesystem objects a
user-defined semantic identity and namespace.

## The idea

Filesystems are good at representing persistent objects:

- files
- directories
- executables
- metadata
- permissions
- timestamps

But they generally do not preserve the higher-level semantic relationships
by which users understand those objects.

A user may think in terms of:

- an application
- a project
- a game
- a development environment
- a system component

while the filesystem primarily presents paths and objects.

This proposal introduces a simple semantic layer:

> Persistent filesystem objects can carry persistent, user-defined
> relationships to semantic namespaces.

A namespace may represent an application, project, environment, collection,
or any other semantic unit defined by the user.

## Core model

The model consists of five basic concepts:

```text
Persistent filesystem object
        |
        | semantic relationship
        v
User-defined semantic namespace
        |
        | runtime context
        v
Process
        |
        | creates / modifies
        v
Persistent filesystem object
