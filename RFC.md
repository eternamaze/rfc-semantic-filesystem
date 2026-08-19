User-Defined Semantic Namespaces for Persistent Filesystem Objects
==================================================================

Status: Informational / Informal Design Proposal
Category: Systems Design / Filesystem Metadata
Author: [Author]
Date: 2026-08-19

This document is an informal RFC-style design proposal intended for public
discussion. It is not an IETF RFC and does not claim formal standard status.


Abstract
--------

Modern operating systems provide a detailed model of persistent filesystem
objects, but they generally do not provide a general-purpose, user-defined
mechanism for recording the semantic context to which those objects belong.

Users, however, generally understand persistent data through higher-level
concepts:

    applications
    projects
    games
    development environments
    system components
    personal collections

The resulting mismatch is particularly visible when software is removed.
A configuration file, database, executable, cache, log, or application-data
directory may remain on the filesystem while the application that gave the
object meaning no longer exists.

This problem is often encountered through uninstallers and disk-cleaning
utilities. Such utilities must reconstruct application relationships from
paths, names, installation records, heuristics, or installation-time
snapshots. These mechanisms are useful but cannot provide a persistent,
general-purpose semantic model of the user's filesystem.

This document proposes a deliberately limited mechanism:

    User-Defined Semantic Namespaces.

A semantic namespace is persistent metadata which allows a user to establish
a semantic identity and semantic ancestry for filesystem objects. Objects
created within a semantic runtime context inherit that context by default.
Executable objects remain independently identifiable and may subsequently
become roots of new semantic contexts.

A semantic namespace in this document is not an operating-system namespace,
a security boundary, or an access-control mechanism. It is a persistent,
user-defined semantic context associated with filesystem objects.

The proposal does not attempt to determine what a file objectively "really"
belongs to. It provides a persistent mechanism through which the user can
define that relationship.

The intended result is a filesystem in which persistent objects can be
understood through persistent semantic relationships rather than requiring
the human user to remember the meaning of every path.

The proposal is intentionally not presented as a claim that the underlying
ideas have never appeared in operating-system research. Related concepts
exist in areas such as provenance, extended attributes, process tracking,
application packaging, sandboxing, and filesystem namespaces.

The proposal is instead a particular combination and deployment model:
a user-controlled, application-oriented semantic layer over persistent
filesystem objects which can be implemented incrementally without requiring
existing applications to adopt a new application model.


1. Introduction
---------------

A modern computer is normally used through applications.

A user may think:

    Chrome
    Visual Studio Code
    a game
    a development environment
    a virtual machine
    a project
    a system component

while the filesystem presents:

    directories
    files
    paths
    timestamps
    permissions
    sizes
    filesystem metadata

The latter is necessary for operating a computer, but it does not preserve
the semantic relationships by which users understand the persistent state
of that computer.

For example, after an application has been removed, a user may encounter:

    configuration files
    databases
    logs
    caches
    auxiliary executables
    support directories

and have no reliable system-level answer to:

    "What is this?"
    "Which application is this associated with?"
    "Why does this object exist?"
    "Can I remove it?"

This is one reason uninstallers and cleaners are forced to reconstruct
semantic information after the fact.

An installation monitor records what changed during installation.

A cleaner searches for known classes of files.

A package manager knows what its package database says it installed.

A process monitor knows which process accessed an object.

None of these mechanisms, by themselves, constitutes a persistent,
user-controlled semantic model of the entire filesystem.

This proposal addresses that missing layer.


2. Scope and Objective
----------------------

The objective is not to create a universal algorithm capable of determining
the objectively correct application owner of every file.

The objective is to provide a persistent place where semantic identity can
be recorded.

A user should be able to establish a namespace such as:

    com.example.chrome

and associate persistent filesystem objects with it.

The namespace is a user-defined semantic fact.

It may represent:

    an application
    a system component
    a project
    a game
    a development environment
    a manually defined collection
    any other semantic unit chosen by the user

The operating system does not need to decide whether this interpretation is
objectively correct.

It only needs to preserve the relationship.

The central requirement is therefore:

    A persistent filesystem object SHOULD be capable of carrying a
    persistent semantic relationship to a user-defined namespace.


3. Design Principle
-------------------

The filesystem remains the authoritative representation of persistent
objects.

This proposal adds semantic relationships to those objects; it does not
replace the filesystem's existing object model.

The conceptual layers are:

    Persistent filesystem objects
            |
            | semantic relationships
            v
    User-defined semantic namespaces
            |
            | runtime context
            v
    Processes
            |
            | object creation/modification
            v
    Persistent filesystem objects

The persistent objects are the things being modeled.

The namespace is the semantic context.

The process is only a transient runtime manifestation of an executable
persistent object.

An application is a higher-level semantic abstraction constructed from
these persistent relationships and executable entry points.

The semantic layer is therefore not intended to replace the filesystem
object model. It gives persistent objects additional semantic relationships
which can survive the lifetime of the processes that created or used them.


4. Application Model
--------------------

This proposal deliberately does not define "application" as:

    a directory
    an executable file
    a process
    an installer record
    a package-manager entry
    a registry entry

An application is a semantic concept.

Nevertheless, an application requires persistent anchors if the operating
system is to represent it mechanically.

Executable persistent objects provide a natural anchor.

For example:

    Example.exe
        |
        v
    Process instance
        |
        v
    configuration.db
    cache.dat
    log.txt

The executable is persistent.

The process is transient.

The files created or modified by the process are persistent.

A semantic namespace can connect these objects into a persistent model.


5. Semantic Namespace
---------------------

A Semantic Namespace is a persistent identifier representing a user-defined
semantic context.

A namespace SHOULD have at least:

    namespace_id
    human-readable name

It MAY additionally contain:

    parent namespace
    creation metadata
    user description
    application identity
    executable roots
    other user-defined metadata

For example:

    namespace_id = UUID
    name = "Google Chrome"

or:

    namespace_id = "com.example.chrome"

The syntax of the identifier is not fundamental to the mechanism.

A namespace is not necessarily an application.

An application-oriented namespace is simply one common use.

A semantic namespace is not an operating-system namespace, a security
boundary, or an access-control domain. It exists to represent persistent
semantic relationships between user-defined contexts and filesystem
objects.


6. Object Identity and Semantic Identity
-----------------------------------------

Filesystem object identity and semantic identity are different concepts.

A filesystem object has its ordinary operating-system identity.

The semantic layer additionally records relationships such as:

    object belongs to namespace X
    object was created by executable Y
    object is a descendant of semantic root Z
    object is shared by namespaces X and Y

These relationships SHOULD be represented as references rather than merely
as copied strings.

For example:

    Object A
        namespace -> X

is preferable to embedding an immutable textual copy of the namespace name
inside A.

This permits the user to rename or otherwise modify the semantic namespace
without rewriting the entire object graph.


7. Namespace Inheritance
------------------------

The fundamental mechanism is inheritance.

When a process operating within namespace X creates a new persistent object Y,
the default semantic relationship SHOULD be:

    X -> Y

For example:

    Namespace: Chrome
        |
        +-- Process: chrome.exe
                  |
                  +-- cache.db
                  +-- preferences
                  +-- download.zip

The application does not need to explicitly tag each object.

The runtime environment supplies the semantic context.

This mechanism is intentionally designed to permit existing software to
benefit without being rewritten.

Inheritance describes the default semantic relationship. It does not imply
that every object created by a process is permanently or exclusively
associated with that namespace. Implementations may provide explicit policy
for shared objects, user data, namespace transitions, and other exceptions.


8. Runtime Semantic Context
---------------------------

When an executable object is started, the resulting process receives a
semantic runtime context.

Conceptually:

    executable object
          |
          v
    process context
          |
          v
    persistent objects created by the process

The runtime context is derived from persistent semantic state.

Conversely, newly created persistent objects can acquire semantic metadata
from the runtime context.

The resulting relationship survives process termination.

This distinction is important:

    Process context is temporary.
    Semantic namespace membership is persistent.


9. Executable Objects
---------------------

Executable objects have a special role because they can create new runtime
contexts.

An executable object may be:

    native machine code
    a script interpreted by another executable
    another executable entry point supported by the operating system

An executable object SHOULD remain independently identifiable even when it
inherits an existing namespace.

For example:

    Namespace A
        |
        +-- B.exe

does not mean:

    B.exe == A

Instead:

    B.exe
        namespace = A

means that B currently exists within A's semantic context.

B can therefore later become the root of a distinct semantic context.


10. Semantic Root Promotion
---------------------------

An executable object MAY be promoted by the user to a semantic root.

Consider:

    Chrome
        |
        +-- 7-Zip
              |
              +-- Foo.exe

Initially, Foo.exe may have inherited the namespace of the context in which
it was created.

The user may later decide:

    "Foo.exe represents a separate application."

The user can establish:

    Chrome
        |
        +-- 7-Zip
              |
              +-- Foo
                    |
                    +-- config.db
                    +-- cache.dat

The descendants do not need to be individually retagged.

Their relationship to Foo already exists.

Only the semantic interpretation of Foo's position in the namespace graph
has changed.


11. Inheritance Is Not Identity
-------------------------------

Inheritance MUST NOT collapse the identity of an object into the identity
of its parent namespace.

For example:

    Chrome
        |
        +-- downloaded.zip
              |
              +-- extracted.exe

does not require:

    extracted.exe == Chrome

Similarly:

    7-Zip
        |
        +-- Foo.exe

does not require:

    Foo == 7-Zip

Inheritance describes semantic ancestry.

It does not assert identity.


12. Execution and Namespace Transfer
-------------------------------------

Process-to-process execution MUST NOT by itself redefine persistent semantic
identity.

Suppose:

    Process D
        starts
            Foo.exe

This does not imply:

    Foo.exe belongs to D.

Foo retains its persistent semantic identity and namespace relationships.

This distinction prevents arbitrary process execution from contaminating
the semantic model.

Runtime provenance and semantic membership are separate relations.


13. Delayed Semantic Resolution
-------------------------------

The system SHOULD allow semantic relationships to remain unresolved or
provisional.

An executable may therefore have:

    inherited namespace = A
    independent executable identity = B
    semantic root status = unresolved

The user may later choose:

    retain inheritance
    promote B to a new namespace
    attach B to another namespace
    explicitly detach B

This avoids forcing the user to make a classification decision at every
automatic process creation.


14. User Authority
------------------

The semantic model is intentionally user-controlled.

The system does not claim that:

    "the user-defined namespace is objectively the legal owner of this file."

It claims only:

    "the user has assigned this object to this semantic context."

This is sufficient for many user-facing operations.

For example, a user may decide:

    "Everything in this namespace is part of the software environment
     I created for this purpose."

If the user later removes that semantic namespace, the user may inspect,
archive, or remove its associated persistent objects.

The mechanism therefore gives the user control over semantic organization
without requiring the operating system or software vendor to become an
authority on the meaning of the user's data.

Semantic membership is an assertion made within the user's semantic model.
It is not a claim of legal ownership, cryptographic identity, or security
authority.


15. Shared Objects
------------------

Not every persistent object has an exclusive relationship with one
application.

Examples include:

    shared libraries
    shared databases
    common caches
    user documents
    system resources

The model SHOULD therefore distinguish different relationships.

At minimum, implementations should be capable of representing:

    membership
    ancestry
    creation/provenance
    runtime usage
    dependency
    sharing

These relationships MUST NOT be reduced to a single concept of "owner".

An object may have:

    primary namespace = A

while also having:

    used-by = B, C

This permits the semantic model to represent shared resources without
destroying the user's application-oriented view.


16. The "Every Object Has a Home" Principle
-------------------------------------------

The user-facing goal is semantic coverage of the persistent filesystem.

An implementation SHOULD make it possible for a user or higher-level
management tool to ask of any persistent object:

    What is this?
    Where does it belong?
    What semantic context created or adopted it?
    What executable or application context is it associated with?
    What is its semantic ancestry?
    Is it shared?
    Does its semantic root still exist?

The desired result is not that every object has a universally correct
application owner.

The desired result is that the system does not force the user to maintain
this knowledge entirely in human memory.

An object may explicitly be:

    associated with an application namespace
    associated with a project namespace
    shared
    user-defined
    system-defined
    unresolved

"Unresolved" is a state of incomplete semantic knowledge.

It should not be silently confused with:

    "Other"

The principle does not require that every object have exactly one namespace.
It requires that the system provide a persistent place in which the user's
semantic interpretation of an object can be represented.


17. Existing Applications
-------------------------

A central property of this proposal is that existing applications SHOULD NOT
need to implement the semantic model themselves.

An application which creates files using ordinary filesystem APIs can still
benefit from namespace inheritance if the semantic context is supplied by
the execution environment.

The application does not need to know:

    what a namespace is
    why it exists
    how its metadata is stored
    which user-facing tool manages it

This is important for incremental deployment.

The proposal is therefore not dependent on obtaining simultaneous cooperation
from application vendors.


18. User-Space Implementation
-----------------------------

The mechanism can initially be implemented without modifying the filesystem
format.

A user-space implementation may consist of:

    process observation
    filesystem event observation
    persistent object identification
    namespace database
    runtime context management
    user interface
    optional filesystem integration

A simplified implementation could maintain:

    process -> semantic context
    executable -> semantic identity
    filesystem object -> semantic relationship

and observe object creation and modification.

Such an implementation would not provide the same guarantees as a native
filesystem implementation. In particular, observation from user space may
miss events, race with filesystem operations, or fail to cover operations
performed outside the observer's control.

Its purpose is therefore to validate the semantic model and user-facing
behavior, not to claim kernel-level correctness.


19. Filesystem-Native Implementation
------------------------------------

If the model proves useful, filesystem support can provide stronger semantics.

Possible mechanisms include:

    extended attributes
    filesystem metadata records
    object identifiers
    inherited metadata
    native process execution context
    filesystem queries over semantic relationships

The exact representation is implementation-dependent.

The essential requirement is that semantic metadata be:

    persistent
    associated with the filesystem object
    inheritable where appropriate
    independently addressable
    available to authorized user-space software

A native implementation may also provide guarantees which cannot be
reliably reproduced by an external observer.


20. Compatibility
-----------------

The proposal is intended to be compatible with existing filesystem APIs.

Existing applications SHOULD continue to perform ordinary operations such as:

    CreateFile
    WriteFile
    Rename
    Move
    Copy
    CreateProcess

without requiring semantic-aware versions of those APIs.

The semantic context can initially be established outside the application.

Where native operating-system support is later introduced, existing APIs may
continue to function with default semantic behavior.

Applications that do not understand semantic namespaces therefore remain
functional.

They simply participate in the semantic model through inheritance.


21. Namespace Propagation
-------------------------

Propagation is deliberately a policy rather than a universal rule.

The default rule may be:

    newly created object
        inherits current semantic context

but implementations may define controlled transitions.

For example, a user may explicitly establish:

    create new semantic root

when launching an executable.

Similarly, system components such as:

    archive managers
    installers
    application launchers

may expose operations which allow the user to establish a new semantic
context.

These are policy and user-interface concerns built on top of the underlying
namespace mechanism.

They should not be confused with the fundamental filesystem metadata model.


22. Archives and Distribution Objects
-------------------------------------

Consider:

    Chrome
        |
        +-- foo.zip

The archive may initially inherit Chrome's namespace because Chrome created
the persistent object.

If the user opens the archive and extracts its contents, the extracted
objects may initially inherit the context of the extraction operation.

For example:

    Chrome
        |
        +-- 7-Zip
              |
              +-- Foo.exe

Foo.exe remains an independently identifiable executable object.

If the user later establishes Foo as a new application namespace:

    Chrome
        |
        +-- 7-Zip
              |
              +-- Foo
                    |
                    +-- ...

the previous ancestry remains available without requiring historical
reconstruction.


23. Why Inheritance Alone Is Not Provenance
-------------------------------------------

A namespace relation answers a semantic question:

    "Within which user-defined context does this object exist?"

It does not necessarily answer:

    "Which process physically created these bytes?"

Those are different questions.

A system may additionally maintain provenance information such as:

    created-by-process
    created-by-executable
    modified-by-process

Such information can complement namespaces.

The proposal does not require that semantic membership be reducible to
runtime provenance.

Runtime observation provides evidence and automatic propagation.

User-defined namespace membership provides semantic interpretation.


24. Cleanup and Uninstallation
------------------------------

Cleanup and uninstallation are motivating use cases, not the purpose of the
semantic layer.

Once semantic relationships exist, an uninstaller can query:

    objects associated with Application A

instead of attempting to reconstruct them from installation-time snapshots.

A filesystem management tool can query:

    objects whose semantic root no longer exists

instead of assuming:

    cache = junk
    temporary = junk
    old = junk

The distinction is fundamental.

This proposal does not define "junk" as a file type.

It allows higher-level tools to reason about whether an object still has a
semantic reason to exist.

For example:

    object X
        belongs to Application A

If the user intentionally removes Application A's namespace, X becomes a
candidate for review.

Whether X should actually be deleted remains a user or policy decision.


25. Existing Systems and Related Concepts
------------------------------------------

The proposal should not be understood as claiming that semantic metadata,
provenance, namespaces, process tracking, extended attributes, application
packaging, or application identity are individually new concepts.

Existing systems contain parts of this design in different forms.

Examples include:

    filesystem extended attributes
    Windows file metadata mechanisms
    process and filesystem auditing
    provenance systems
    sandbox and container namespaces
    package managers
    application bundles
    application manifests
    software installation databases
    desktop application databases

However, these mechanisms generally serve different primary purposes.

This proposal combines a subset of these ideas around a specific user-facing
objective:

    persistent, user-controlled semantic organization of filesystem objects
    around application-oriented namespaces, with inheritance across runtime
    execution.

The proposal therefore makes no claim that the individual primitives are
novel.

Its intended contribution is the design and deployment model.


26. Security Considerations
---------------------------

Semantic namespace metadata MUST NOT be treated as a security boundary.

A malicious program may:

    forge metadata
    remove metadata
    create misleading relationships
    deliberately create objects in another namespace

Therefore semantic metadata MUST NOT replace:

    access control
    code signing
    executable provenance
    sandboxing
    malware detection
    operating-system security boundaries

The mechanism is primarily a semantic and organizational facility.

User-defined semantic identity is not equivalent to cryptographic identity.


27. Failure and Recovery
------------------------

An implementation SHOULD preserve semantic metadata across ordinary
filesystem operations where technically possible.

Important cases include:

    rename
    move
    copy
    backup
    restore
    filesystem migration
    archive creation
    archive extraction
    hard links
    symbolic links
    network filesystems

These cases may require policy decisions.

The proposal does not require that all such policies be solved before the
basic namespace model can be implemented.

A system may initially define conservative behavior and extend it later.

A native implementation should also define what happens when semantic
metadata is unavailable, corrupted, or intentionally removed. Loss of
semantic metadata should not invalidate the underlying filesystem object.


28. Open Questions
------------------

The following are implementation and protocol questions rather than
fundamental requirements of the abstraction:

    * How should metadata be represented on filesystems without native
      extended attributes?

    * How should semantic metadata survive copying between filesystems?

    * What is the correct inheritance rule for hard links?

    * What is the correct relationship for symbolic links?

    * How should shared application data be represented?

    * How should system services acquire semantic contexts?

    * How should interpreted scripts and interpreters be modeled?

    * When should an executable automatically become a new semantic root?

    * How should automatic execution differ from explicit user execution?

    * How should installers and archive managers expose namespace transitions?

    * How should namespace conflicts be resolved?

    * How should a user inspect and edit the semantic graph?

    * How should metadata be backed up and restored?

    * How should an implementation recover when semantic metadata is lost?

These questions are expected to require experimentation and implementation
experience.


29. Incremental Deployment
---------------------------

The proposal is deliberately structured so that it can be implemented in
stages.

Stage 1: User-space prototype

    process observation
    filesystem observation
    persistent semantic database
    executable identity
    namespace inheritance
    user interface

Stage 2: Stronger user-space integration

    Explorer integration
    namespace browsing
    semantic search
    object history
    explicit namespace management

Stage 3: Filesystem-native metadata

    persistent object metadata
    native inheritance
    stronger guarantees across filesystem operations

Stage 4: Operating-system integration

    process semantic context
    native namespace propagation
    filesystem-level semantic queries
    system management interfaces

The first stage is sufficient to evaluate whether users find the semantic
model useful.

Later stages are engineering improvements rather than prerequisites for the
concept.


30. Design Constraints
----------------------

The proposal deliberately avoids several assumptions that would make
deployment dependent on broad industry cooperation.

It does not require:

    application vendors to define a universal application ontology
    installers to record every file they will ever create
    package managers to own the entire filesystem
    applications to be rewritten
    users to manually classify every newly created file
    the operating system to infer the objective meaning of arbitrary files

The mechanism instead relies on:

    user-defined namespaces
    persistent metadata
    inheritance
    executable identity
    runtime context

This permits the semantic model to be introduced independently of the
existing application ecosystem.


31. Limitations
---------------

The mechanism does not magically solve semantic ambiguity.

A process may create:

    user data
    shared data
    unrelated downloads
    another application's installer
    temporary objects
    objects intended to outlive the process

Automatic inheritance may therefore initially produce relationships that
the user later wishes to refine.

This is an intentional trade-off.

The proposal prefers:

    persistent, editable semantic information

over:

    permanent absence of semantic information.

A namespace assignment is allowed to be imperfect because it is explicitly
user-controlled and can later be changed.

The system therefore does not promise perfect automatic understanding.

It provides persistent semantic memory and mechanisms for refining that
memory.


32. Design Rationale
--------------------

The central observation is that users already reason about computers through
semantic units which are not represented directly by the filesystem.

A user does not normally think:

    "I am using objects 18342, 91822, and directory 4711."

The user thinks:

    "I am using Chrome."

Likewise, when removing software, the user does not primarily want to
remove:

    DLLs
    caches
    temporary files
    directories

The user wants to remove:

    "the persistent state associated with this application."

The filesystem currently provides no general user-controlled mechanism for
preserving that abstraction.

This proposal does not attempt to make the filesystem itself understand
everything.

It instead gives the filesystem a place to remember what the user means.

The important distinction is:

    semantic knowledge does not need to be objectively inferred
    if the user is permitted to establish it directly.

The operating system can preserve the relationship even when it cannot
determine its truth independently.


33. Conclusion
--------------

This proposal introduces a small semantic layer over the existing persistent
filesystem object model.

Its fundamental idea is:

    Persistent filesystem objects can carry persistent, user-defined
    relationships to semantic namespaces.

From this primitive, a system can derive:

    application-oriented filesystem views
    application-oriented search
    application-oriented backup
    application-oriented migration
    application-oriented uninstallation
    orphan detection
    semantic filesystem management

The proposal does not require the operating system to become an oracle about
the meaning of every file.

It does not require application vendors to cooperate before the mechanism can
exist.

It does not require existing applications to adopt a new application model.

It does not claim that the individual mechanisms involved are unprecedented.

Instead, it proposes a practical combination:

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
    user-controlled semantic refinement

The intended result is a filesystem whose persistent state can be understood
through semantic relationships rather than solely through physical layout.

The ultimate user-facing principle is simple:

    A persistent object should not have to be meaningful only in the
    human user's memory.

The system should be able to remember the semantic context that the user
assigned to it.

That semantic layer can initially exist entirely in user space, and, if
experience demonstrates sufficient value, may subsequently become a native
operating-system/filesystem facility.


Appendix A. Minimal Conceptual Model
------------------------------------

A minimal implementation needs only the following conceptual entities:

    Namespace
        persistent semantic identity

    Object
        persistent filesystem object

    Executable
        persistent executable object capable of anchoring a runtime context

    Process
        transient execution instance of an executable

    Relation
        persistent semantic relationship between objects and namespaces

The minimal runtime rule is:

    Process(namespace = X)
        creates
            Object Y

    =>

    Relation(Y, namespace = X)

The minimal refinement rule is:

    Executable Y
        currently inherits namespace X

    user declares:

        Y is a semantic root

    =>

    create Namespace Y
    preserve Y's identity
    reinterpret descendants through Y

No application modification is required for these rules to exist.


Appendix B. Terminology
-----------------------

Filesystem Object
    A persistent object represented by the filesystem.

Semantic Namespace
    A persistent, user-defined semantic context to which filesystem objects
    may be related. It is not an operating-system namespace or security
    boundary.

Executable Object
    A persistent filesystem object capable of serving as an execution entry
    point.

Process
    A transient runtime instance of an executable object.

Runtime Context
    The semantic context associated with a running process.

Semantic Root
    An object, normally an executable entry point, which serves as the root
    of an independently identifiable semantic context.

Inheritance
    The default propagation of a semantic namespace from a runtime context
    to newly created persistent objects.

Application
    A higher-level semantic abstraction constructed from executable entry
    points and persistent semantic relationships.

Provenance
    Information describing runtime or historical events such as which process
    created or modified an object.

Membership
    A semantic relationship indicating that an object belongs to a namespace.

Semantic Identity
    The persistent semantic identity assigned to an object or namespace
    within the user-defined semantic model.

The terms "ownership" and "provenance" SHOULD NOT be used interchangeably
with semantic membership.
