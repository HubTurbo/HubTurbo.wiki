## Filtering Issues

An essential part of HubTurbo's panel-based workflow is being able to control exactly what is shown in each panel. This is achieved through a tiny DSL for expressing a filter precisely.

### Predicates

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

### Operators

Logical operators (AND, OR, NOT) may be used to combine filter expressions. This can be used to compose complex queries. If an operator is left out between two expressions, their conjunction is implicitly taken.

Operators may be written in any of the following forms:

- AND: `and`, `&&`, `&`
- OR: `or`, `||`, `|`
- NOT: `~`, `!`, `-`

As in C-like languages, NOT is a prefix operator, AND and OR are infix and left-associative, and precedence goes: NOT > AND > OR.

### Valid Predicates

All of the following predicates may be freely used and combined.

- `id` (`number`)
- `title`
- `milestone`
- `parent` (`number`)
- `label` (`name`, `group.name`, or `group.`)
- `assignee`
- `state/status` (`open`, `closed`)
- `has` (`label`, `milestone`, `assignee`, `parent`)

`number`s may be written with a leading `#`.