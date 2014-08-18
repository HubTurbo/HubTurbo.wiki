An essential part of HubTurbo's panel-based workflow is being able to control exactly what is shown in each panel. This is achieved through a tiny [DSL](http://en.wikipedia.org/wiki/Domain-specific_language) for expressing a filter precisely.

# Contents

- [Predicates](#predicates)
- [Operators](#operators)
- [Application](#application)
- [Predicate Listing](#predicate-listing)

# Predicates

Filter expressions are written as a series of predicates in the form `name(content)`. Panels will display only issues which satisfy their filter expression.

The query "all issues assigned to John that aren't closed and are due in milestones v0.1 and v0.2" is expressed simply as:

```
assignee(john) ~state(closed) (milestone(v0.1) or milestone(v0.2))
```

As shown, parentheses are also used for grouping.

Predicates may also be written in the form `name:content` if `content` contains no spaces. This allows a syntax resembling that of Google Code's filter language:

```
assignee:john -state:closed (milestone:v0.1 or milestone:v0.2)
```

# Operators

Logical operators (AND, OR, NOT) may be used to combine filter expressions. This can be used to compose complex queries. If an operator is left out between two expressions, their conjunction is implicitly taken.

Operators may be written in any of the following forms:

- AND: `and`, `&&`, `&`
- OR: `or`, `||`, `|`
- NOT: `~`, `!`, `-`

As in C-like languages, NOT is a prefix operator, AND and OR are infix and left-associative, and precedence goes: NOT > AND > OR.

# Application

Predicates are useful for specifying the exact subset of labels to show in a panel. This admits a useful secondary function -- dragging an issue onto a panel will cause HubTurbo to automatically apply the attributes required to make it show up in that panel! In other words, the issue will be modified such that it will be matched by the filter expression of the target panel.

This will not work for ambiguous expressions (containing OR or NOT operators) and expressions containing predicates for which this does not make sense (`title`, `id`, `has`).

# Predicate Listing

All of the following predicates may be freely used and combined.

- [`id`](#id) (`number`)
- [`title`](#title)
- [`milestone`](#milestone)
- [`parent`](#parent) (`number`)
- [`label`](#label) (`name`, `group.name`, or `group.`)
- [`assignee`](#assignee)
- [`state/status`](#state) (`open`, `closed`)
- [`has`](#has) (`label`, `milestone`, `assignee`, `parent`)

`number`s may be written with a leading `#`.

## id

*Expects a `number`*

Matches the issue with the given id number.

## title

*Expects a string*

Matches all issues with a title containing the given string.

## milestone

*Expects a string*

Matches all issues associated with any milestones whose names contain the given string.

## parent

*Expects a `number`*

Matches all issues with the parent issue identified by the given id number.

## label

*Expects a string in the form `name`, `group.name`, or `group.`*

Matches all issues with the given label. A group name may be used to qualify the label, in case labels of the same name appear in different groups. If only a group name is provided, matches issues containing any label in the given group.

## assignee

*Expects a string*

Matches all issues assigned to the given person, identified by the given alias, GitHub username, or real name, in that priority.

## state/status <a name="state"></a>

*Expects one of `open` or `closed`*

Matches all issues of the given state.

## has

*Expects one of `label`, `milestone`, `assignee`, or `parent`*

Matches all issues possessing the given attribute.