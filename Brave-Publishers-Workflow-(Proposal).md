## Brave Publishers Workflow 👷 🏗 🏙👷‍♀️


In this document we propose a system for organization and workflow to be used in Brave Publishers development.

### Definitions 

#### Epic  
The highest organizational unit of work, an `epic` represents a broad addition to the codebase. An `epic` is often requested by another team in the `Brave Organization`, and can be thought of as our implementation of a `Spec`. 
* `Epics` are composed of several `issues`.
* `Epics` should be represented as a `master-issue` on GitHub, and use the `Epic` label.
* `Epics` should also have an associated `milestone` which tracks all `issues` in the `epic`.
*  Completion of all `issues` in an `epic` will complete the `epic`, `master-issue`, `milestone`, and `spec`.

#### Issue
The simplest organizational unit of work, an `issue` represents a single task, feature, fix, or change.
* `Issues` are completed by submitting a related Pull Request, having it approved, and merged into the codebase.

#### Master-Issue
`Master-issue` is a special `issue` that describes its associated `epic`.
* `Master-Issues` should link to their `spec`.
* `Master-Issues` should list all of their component `issues`.
* `Master-Issues` should detail the motivation and goals for the `epic`.
* `Master-Issues` should have an associated `Milestone`.
* `Master-Issues` should be approved and signed-off on by the `Spec` stakeholder.

#### Spec
The `Spec` is a document created by an external stakeholder.
* A `Spec` details the requirements for a large feature or change.
* A `Spec` will be translated into an `Epic` and `Master-Issue`.


