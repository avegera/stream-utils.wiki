## Status
PROPOSED

## Context
| Approach                          | Description | Pros | Cons |
|-----------------------------------|-------------|------|------|
| All methods in one class          |             |      |      |
| Classes by feature                |             |      |      |
| Classes by input parameter        |             |      |      |
| Classes by output parameter       |             |      |      |
| Mix by output parameter + feature |             |      |      |


## Decision
At the end it's some mix of output type + features.

Streams для типов возвращающих Stream 
Sets для типов возвращающих Set
Lists для типов возвращающих List
Counters для операци типа count()
Классы Matchers возвращающие boolean
Finders для findFirst() и findAny()
Iterations для методов forEach() и прочее

## Consequences
What becomes easier or more difficult to do because of this change?