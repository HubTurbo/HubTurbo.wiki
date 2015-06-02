
# Architecture

HubTurbo loosely follows an MVC architecture.

## Model

![m](https://cloud.githubusercontent.com/assets/4328341/7933502/194a5e4c-0952-11e5-8427-df15ac5a21cf.png)

The above diagram is of the so-called 'back end', or the 'M' in MVC: application logic that isn't directly tied to JavaFX. These components are responsible for the end-to-end process of loading repositories, fetching updates to issues, caching, and so on.

The circular dependency between `UI`, `Logic`, and `UIManager` illustrates how data flows in the application: `UI` maintains a reference to `Logic`, calling methods directly to trigger application-level actions. Upon carrying these out, `Logic` communicates with the `UI` via `UIManager`, a thin abstraction layer responsible for propagating the changes to the underlying data model back out, to be rendered by the user interface.

### `Logic`

`Logic` is a facade to the entire back end, providing an interface *whose methods correspond directly to application-level actions*. For example, a user might open a repository, then select Refresh from the menu. These actions are reified in the methods `Logic::openRepository` and `Logic::refresh`.

`Logic` also maintains most application-level state such as the user's credentials, which repositories are open, and so on.

### `RepoIO`

As far as `Logic` methods are concerned, actions such as opening a repository result in a collection of issue objects, ready for use. The details of where this data actually comes from are handled by `RepoIO`, which abstracts away the differences between the actual repository on GitHub and the local store.

Logic related to when caching occurs, what happens on issue objects arriving, and so on is all contained here.

### `RepoSource`

`RepoSource` represents an abstract source of repository data: issues, labels, milestones, and such. One such concrete source is GitHub itself.

In addition to the interface it exposes, `RepoSource` provides a work queue and utility methods for carrying out repository operations concurrently.

Subclassing `RepoSource` and implementating its methods is conceptually how we may support an alternative source of issues in future.

### `RepoStore`

`RepoStore` represents an abstract store for repository data. One such concrete store is a JSON file.

`RepoStore` also serves double duty, providing a work queue so caching may be carried out safely, without race conditions, while allowing the UI to remain responsive.

Subclassing `RepoStore` may be used to implement an alternative store.

## Views and Controllers

![vc](https://cloud.githubusercontent.com/assets/4328341/7933500/17632c4e-0952-11e5-92fb-ad64449b87a6.png)

HubTurbo's user interface is implemented using JavaFX. The 'V' and 'C' in MVC, views and controllers, are conflated here, and are essentially the same thing in the current implementation. Future work could involve better conceptual separation with FXML.

The user interface is implemented in an intuitive hierarchical fashion. Much like the HTML DOM tree, it is constructed with many levels of nested containers, and the leaves of the tree are where concrete, interactive, and more general UI widgets may be found. Structure is implicit due to not using FXML.

# Filters

![ast](https://cloud.githubusercontent.com/assets/4328341/7933517/2c6005b8-0952-11e5-9d1e-6635d4558782.png)

Filtering is implemented via a tiny external [DSL](http://en.wikipedia.org/wiki/Domain-specific_language) implemented in Java. Language expressions consist of a series of predicates (called *qualifiers* in GitHub parlance), composed with operators. Issues are then checked against these expressions to determine if they match.

The high-level process of filtering is as follows:

1. Lexical analysis is performed on the filter string, turning it into a series of tokens.
2. Parsing is then carried out with a [top-down operator precedence](http://en.wikipedia.org/wiki/Pratt_parser) algorithm. This turns the tokens into an abstract syntax tree consisting of the classes shown in the above diagram.
3. The AST is then interpreted, with issues as input, in one of a few ways.
    - Filtering issues will evaluate the AST with `FilterExpression::isSatisfiedBy`. This recursively checks if an issue matches what is represented by the AST.
    - An alternative means of evaluation is `FilterExpression::applyTo`, which compares the characteristics of issues against what the AST represents and applies the characteristics that are absent *to* the issue.

# Key Classes

## `Model`

This is HubTurbo's representation of a single repository. It consists of immutable collections of `Turbo-` resources. This is the main type of object that is relayed from the back end to the `UI`.

May be converted back and forth from its `Serializable`- version for persistence.

## `MultiModel`

An aggregation of `Models`, to represent the fact that HubTurbo supports having multiple repositories loaded at once. It is a mutable collection, and so should be thread-safe. An interface is used to hide its mutability from the `UI`, since it is directly exposed to it.

## `Turbo-` Resources

`RepoSource`-agnostic representations of the various types of resources that may be found in a repository. They consist mostly of immutable fields. They also consist of transient fields, not present in their `Serializable`- versions, which store non-persistent information about them, such as events and comments.

# General Guidelines

## Communication between `UI` and `Logic`

The `UI` has a reference to an instance of `Logic`, which is passed deep into the `UI` hierarchy, and communicates by calling its methods. This is intuitive because the interface of `Logic` has a direct mapping to application-level actions.

When `Logic` has to notify the `UI` of some change that has occurred, however, it communicates via a Google Guava `EventBus`, sending an `Event` subclass. This way `Logic` can communicate with arbitary parts of the `UI` via event handlers registered there.

An alternative way of communication from `Logic` to `UI`, or `UI` to another part of `UI`, is via the UI singleton instance. This is primarily for triggering events, though, and should not be used if it introduces unwanted coupling.

## `Optional`

`Optional` is preferred to `null` for indicating the absence of a value.

Key benefits are:

- Absence of `NullPointerException`s. `Optional` leverages Java's type system to maintain invariants on whether values are present. This is in contrast to `null`, which the type system cannot provide guarantees about.
- Much like assertions, `Optional` makes causes of failure explicit.
- It results in interfaces that are much more illustrative of what they do and how they should be used.
- `Optional` has a rich API for composition. Multiple functions returning `Optional` can be chained together, propagating the 'nullness' of a value in a type-safe way.

An article which summarises the plus points of `Optional` can be found [here](https://www.voxxed.com/blog/2015/05/why-even-use-java-8-optional/).

## Immutability and Functional Style

Much of the back end is written in functional style, favouring immutability. There are many benefits to this:

- Immutable objects are thread-safe by default, and we have lots of concurrency going on.
- Immutability makes the flow of data through code explicit. Pure functions are easier to reason about in isolation, improving locality.
- As explicit return values are preferred to updating internal state, immutable interfaces are easier to test.
- With the right interfaces, functionality can be trivially composed. See the use of `CompletableFuture` in `Logic` and `RepoIO` for examples of asynchronous 'actions' being strung together by chaining method calls.

General tips:

- Make as many fields immutable as possible. Mark fields as final by default. This rule should be followed unless it makes dealing with programs much more inconvenient, or if it increases code complexity more than it helps.
    + For example, updating a deeply-nested field immutably can be painful if all containing classes up to that point are immutable.
- Prefer `forEach` over loops with explicit indices; off-by-one errors are impossible with the former. Many abstractions for reduction, grouping, mapping, and filtering are available with the new `Stream` class, and reusing those over potentially-buggy reimplementations with explicit loops is also preferred.

Sometimes immutability is inapplicable, for example if the UI is inherently stateful, or if performance is required. For those cases...

## Thread-safety

In general, composing immutable interfaces gives thread-safety trivially. In the presence of state, however, thread-safety can be very tricky to reason about, due to the implicit nature of the thread that a particular block of code is executing in.

- Try to ensure by design that the effects of multiple threads **cannot** interfere. If two threads do not modify the same state, there cannot be race conditions between them.
- Stopping threads in Java is *cooperative*. This means that it is not in general possible to stop a concurrent task *now* with any guarantee. That should be kept in mind when designing interactions between threads.
- When the effects of multiple threads *can* interfere, ensure that two threads do not operate on the same state. If they do, ensure that explicit synchronisation is used.
