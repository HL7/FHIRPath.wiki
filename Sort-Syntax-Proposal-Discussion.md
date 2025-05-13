### Compare Operator (Saucer Operator)

Could consider defining a "compare" operator that is equivalent to:

A ?= B == if A == B then 0 else if A > B then 1 else -1 end

But to support multi-column sort this would require at least tuple selection, but that doesn't get to complete multi-column sort, need ascending vs descending per column

Patient.name.sort(-($left.select(family, given.first()) ?= $right.select(family, given.first()))

Patient.name.sort($on(family, given.first())

### LinQ Flavor

Patient.name.orderBy(o => o.family).thenBy(o => o.given)

Patient.name.orderBy(family).thenBy(given.first()).sort()

Patient.name.orderByDescending(family).thenByDescending(given.first()).sort()

Patient.name.orderBy(family, false).thenBy(given.first(), false).sort()

### Ruby Flavor

ascending_sort  = ->(a,b) { a <=> b }
descending_sort = ->(a,b) { b <=> a }

[1, 3, 2, 4].sort( & ascending_sort ) # => [1, 2, 3, 4]
[1, 3, 2, 4].sort( & descending_sort ) # => [4, 3, 2, 1]

foo = ascending_sort
[1, 3, 2, 4].sort( & foo ) # => [1, 2, 3, 4]


### JQ Flavor

from man jq

sort, sort_by(path_expression) The sort functions sorts its input, which must be an array.

In general and invoking a separate jq command, you have to use -s, --slurp that will make these sequential objects an array, and then you can sort it by a key.

... | jq -s 'sort_by(.date)'
Now, if you have a selection already and you want that result to be an array, then I guess wrapping it all with brackets will make it:

jq '[ <some_existing_selection> ] | sort_by(.date)' file.json
example

For the json you are starting with, assuming that initially you are doing something like this (producing a sequence of objects):

jq '.data[] | {id: .id, date: .date}' file.json
you have to wrap the whole jq selection in brackets to make it an array:

jq '[.data[] | {id: .id, date: .date}]' file.json
and now this array can be sorted:

jq '[.data[] | {id: .id, date: .date}] | sort_by(.date)' file.json

### Webby Flavor:

Patient.name.sort(-family, -given.first())

### Proposal New Keyword

A new sort function that allows an asc | desc keyword to appear (optionally, default is ascending) after each argument.

Patient.name.sort(family desc, given.first() desc)

Patient.name.sort(desc(family), desc(given.first()))

Patient.name.sort(family.rank(), given.first().rank())

This also avoids needing to introduce n-ary functions
This also avoids overloading the unary operator in a very strange way

Note that the use of unary minus for sort for numeric values still works as expected as shown in the following examples:

( 1 | 2 | 3).sort(-$this)
( 1 | 2 | 3).sort($this desc)
( 1 | 2 | 3).sort(-$this desc)

