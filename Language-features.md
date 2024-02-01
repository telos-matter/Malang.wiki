As stated before, the language by it self is very basic, and it pretty much only has a couple of features that facilitate manipulating numbers (which is the only available data type..) with the given 6 operations. So what are these features? Before I explain them I need to first explain a ~feature~ mechanic that is present in the language:

# Return variable
The language, as you will soon see, supports functions, and since we can't have something like `null` or `None` in the language, because once again the only data type that can exist is number, and to ensure that functions always return something; an implicit special variable called `res` (stands for ~rizz~ **res**ult) always exist in every new [scope](https://en.wikipedia.org/wiki/Scope_(computer_science)), and is initialized to `0`. And if no value is returned by the end, the `res` variable of that scope is instead returned.

For example, this section of empty code in the main scope:
```malang
# This empty script is valid code, because
# the variable res is always there
# and is returned if nothing is returned.
```
would work and the operation that it will _compile_ to is:
```math
0 + 0
```
Or for example this code, again in the main scope:
```malang
foo = res + 2 # I can even reference res before explicitly assigning a value to it, because it implicitly exist with an initial value of 0
res = res + 3
```
would get _compiled_ to:
```math
0 + 3
```
As you can see, because I'm not returning anything, `res` is automatically returned.

And as mentioned this variable exist and is initialized to `0` for every new scope, you can define a section of code or a scope using `{}`, like so:

```malang
res = 5

{
    res = 10 # Not the same as the one above
}
```
That code will return `5` and not `10`. Scopes also return their `res` value if nothing is retuned, so we can assign their result to a variable, for example:
```malang
foo = {
    ret 1 + 5
}
ret foo
```
will evaluate to `6` at the end.


Okay with that out of the way let's see the actual features!

# Functions
One can define functions as such:
```malang
def func_name (param_1, param_2, param_3) {
    # some code ...
}
```
and call them as such:
```malang
res = func_name(10, res, 20)
```
Each instruction spans one line, but you can define multiple instructions in one line by terminating them with `;`. In similar fashion to JavaScript.

You can define functions inside of functions. And functions overloading is supported too:
```malang
def func () {
    ret # If we specify nothing to return, or if the return statement is omitted, res is returned
}

def func (param) {
    ret param + 2
}

ret func(10) # This will know to call the second function. And the result of the compiled operation will be 12
```

A quality of life feature with function is that you can define aliases to call functions with instead of their name. However, only functions with 1 parameter or 2 parameters can have aliases. For example:

```malang
$this_is_a_unary_alias
def function_with_1_param (param) {
    # some code ...
}

@and_this_is_the_binary_alias
def function_with_2_params (param_1, param_2) {
    # some code ...
}
``` 
We use `$` for unary aliases (for functions with 1 parameter) and `@` for binary aliases (functions with 2 parameters). An alias can contain special characters and pretty much anything that you want, they are only terminated by a space.

These aliases are useful to make the code more readable, for example:
```malang
TRUE = 1
FALSE = 0

$!
def not (bool) {
    # Inverts a boolean
    ret (bool - 1) / -1
}

ret $! FALSE
```
In this example, the unary alias `$!` will call the function `not` with the value on its right. And that is the case for all unary aliases, they call their function with whatever immediate value to their right.

As for binary aliases (`@`), they calls their function with whatever is on their left as the first parameter, and the value immediately to their right as the second parameter, for example:
```malang
@+
def special_add (v1, v2) {
    ret v1 + v2 - 5
}

ret 1 @+ 2 @+ 3
```
The above is the same thing as:
```malang
ret special_add(special_add(1, 2), 3)
```
The aliases don't shadow the functions' actual name and you can still call functions with their name, even if they have aliases.

One last _teeny tiny, very small, not important, negligible, not useful_ detail about functions, is that there is no recursion.. Functions are defined only after their body is done (after they hit the `}`), and so, you can't call a function before it's defined, which means no recursion. But why not, tho? [Here](TODO link to final section discussing how that I want it to be numbers that does everything not a compiler).

nn start with scope, special vars, then functions, then for loops
also mention CST vars are to be treated as such
main "function"

# Chars

# Strings

# For loops

# Include


