By now it should be clear that the language is very basic and simple, and as mentioned before, it is the libraries that come with the language that provide it with some more power (the libs are also written in Malang of course).


The language comes with [five libraries](TODO link to libs dir) out of the box, and here they are:

# The standard library [std]

[include std](TODO link to file)

This is the standard basic library that contains some of the basic functions that you'd expect to have in each programming language, like comparison, "if statements", logical operators, and others..

It also contains the constants `TRUE` and `FALSE`, each equal to `1` and `0` respectively.

# The math library [math]

[include math](TODO link to file)

This is the math library, contains the **important** mathematical constants as well some basic functions, like `%` [modulo](https://en.wikipedia.org/wiki/Modulo), floor, ceil, round, and others..

It also contains some math functions, like sin, cos, exp and others... But ATM  one very important one which is the `log` is not yet implemented (along side some other functions). Im open to suggestions as to how to do so (the implementation should be able to handle arbitrary big numbers).

# The random library [rand]

[include rand](TODO link to file)

This library contains a basic [LCG](https://en.wikipedia.org/wiki/Linear_congruential_generator) pseudo-random generator, and some other functions that are built on top of it; like `rand(a, b)` that would return a random number between `a` and `b`, and so on..

Unfortunately, the [seed](https://en.wikipedia.org/wiki/Random_seed) is always set to the same thing, and so it always produces the same sequence of random numbers..

# The assertion library [assert]

[include assert](TODO link to file)

A library that has a single function, one that asserts that a condition is `TRUE`. It does that by dividing on it, if it's `FALSE` then it's a  [ZeroDivisionError](https://docs.python.org/3/library/exceptions.html#ZeroDivisionError), lol.

# The string library [str]

[include str](TODO link to file)

And finally, the best for last, the string library. This library contains functions that allow for manipulation of Strings!
> But you said the only available data type is number
Yes, but what are Strings but a series of small numbers (chars or bytes), we only need a way to gather those small numbers in one.
