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

The important distinction is that the **filesystem object is persistent**,
while the **process is only a transient runtime manifestation**.

When a process operating in namespace `X` creates a new persistent object,
the default relationship is:

    Process(namespace = X)
            |
            +-- creates --> Object Y

    Object Y
            |
            +-- belongs to --> Namespace X

The relationship persists after the process exits.

## Why this matters

Today, software removal and filesystem management often have to reconstruct
semantic relationships using:

- installation records
- paths and filenames
- heuristics
- filesystem snapshots
- process observation
- package databases

These mechanisms can be useful, but none provides a general-purpose,
persistent, user-controlled semantic model of filesystem objects.

The purpose of this proposal is not specifically to build a better cleaner
or uninstaller.

Those are examples of what becomes possible once the filesystem can preserve
semantic relationships.

The broader goal is:

> A persistent filesystem object should not have to be meaningful only in
> the human user's memory.

## User-defined, not automatically inferred

The system does not attempt to determine the objectively correct "owner" of
a file.

Instead, it gives the user a persistent mechanism to say:

    this object belongs to this semantic context

The assignment can be refined later.

This also means that semantic membership is deliberately different from:

- filesystem ownership
- access control
- cryptographic identity
- process provenance
- application packaging

Those concepts may coexist with the semantic layer.

## Application-oriented namespaces

An executable object can act as an anchor for a semantic context.

For example:

    Chrome
        |
        +-- chrome.exe
        +-- configuration.db
        +-- cache
        +-- logs

An executable created inside another context does not automatically become
the same application.

For example:

    Development Environment
        |
        +-- Foo.exe

may later be promoted by the user to an independent semantic root:

    Development Environment
        |
        +-- Foo
              |
              +-- config.db
              +-- cache

The filesystem objects remain persistent objects throughout this process.

Only their semantic interpretation changes.

## Not a claim of fundamental novelty

The proposal does not claim that semantic metadata, filesystem extended
attributes, provenance, process tracking, namespaces, application identity,
or application packaging are individually new.

Related mechanisms already exist in operating systems and systems research.

The proposal is a particular combination and deployment model:

    persistent filesystem objects
            +
    user-defined semantic namespaces
            +
    executable semantic anchors
            +
    runtime context
            +
    default inheritance
            +
    user-controlled refinement

The intention is to explore whether this combination provides a useful
general-purpose semantic layer for the filesystem.

## Possible implementation path

The model can be explored incrementally.

A user-space prototype could maintain:

    process -> semantic context
    executable -> semantic identity
    filesystem object -> semantic relationship

and observe process and filesystem activity.

A native implementation could eventually use filesystem metadata and
operating-system process context to provide stronger guarantees.

The proposal does not require existing applications to be rewritten.

## Status

This repository contains a design proposal, not a finished implementation.

I am primarily interested in whether the underlying model is useful and
technically coherent.

I do not currently intend to implement a complete operating-system-level
solution myself.

If the idea is useful, others are welcome to experiment with it, disagree
with it, simplify it, extend it, or implement parts of it.

## Document

See [RFC.md](RFC.md) for the full proposal.
