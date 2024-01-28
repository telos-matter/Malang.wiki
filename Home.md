# What's Malang?

**Malang** is an [esoteric programming language](https://en.wikipedia.org/wiki/Esoteric_programming_language) that gets _compiled_ down to a **single** mathematical operation.

That is; any program that you write in the language, becomes a mathematical operation that, when computed / evaluated, gives the expected result of the program.

> Wild, huh?

Further more, that operation will only be composed of / contain basic<sup>*</sup> algebraic operations, which are: `+` addition, `-` subtraction, `*` multiplication, `/` division, `^` exponentiation, and `//` euclidean division, a.k.a. integer division.

<details>
  <summary>*</summary>
Technically, integer division, <code>//</code>, is not part of the <a href="https://en.wikipedia.org/wiki/Algebraic_operation">basic algebraic operations</a>. But never the less, it's a basic operation.
</details>

Let's see some concrete examples to actually understand. I will be giving some Python code and its equivalent _compiled_ Malang code, which would be an operation:

**1. Adding two numbers:**

In Python, you can do that like so:
```python
def add(a, b):
    return a + b
```
And its equivalent, as a mathematical operation, would be the same thing:
```math
a + b
```
Whatever result the `add` function would return, the operation `a + b` would return. Because it's the same thing, duh. Nothing special / interesting so far..

**2. Logical operator and:**

In Python:
```python
def logical_and(bool_1, bool_2):
    return bool_1 and bool_2
```
Very simple.

Now, since there is no logical values in math, we will instead use their numerical representations, `1` being `True` and `0` being `False`.

An equivalent of the logical operator and is:
```math
bool_1 * bool_2
```
This simple multiplication operation behaves the same way the logical operator `and` does. Because if either boolean values is `0` (which is `False`), then the result would be `0` (which is also `False`). And the only time the result would be `1` (`True`), is if both boolean values are also equal to `1`.

| bool_1    | bool_2    | bool_1 * bool_2 | bool_1 and bool_2 | result    |
|-----------|-----------|-----------------|-------------------|-----------|
| 0 / False | 0 / False | 0 * 0           | False and False   | 0 / False |
| 0 / False | 1 / True  | 0 * 1           | False and True    | 0 / False |
| 1 / True  | 0 / False | 1 * 0           | True and False    | 0 / False |
| 1 / True  | 1 / True  | 1 * 1           | True and True     | 1 / True  |

**3. Logical operator not:**

Again, in Python it's very straight forward:
```python
def logical_not(bool):
    return not bool
```

As mentioned previously, we will be using the numerical representation of the logical values, and so, an equivalent of the logical operator `not` as a mathematical operation would be:

```math
\frac{bool -1}{-1}
```
Once again, this operation (which is actually composed of two operations; `-` subtraction, and `/` devision) when evaluated with any logical value would give the same result that the logical operator `not` would.

If `bool` is `True`, then
```math
\frac{1 -1}{-1}
```
simply equals `0`, which is `False`, it negated it.

If `bool` is `False`, then
```math
\frac{0 -1}{-1}
```
equals `1`, which is `True`, it also negated it.

Logical `not` using math Ladies and Gentlemen.

**4. Checking if a number is zero:**

Now, IMHO, it gets a bit more interesting..

In Python:
```python
def equal_zero(x):
    return x == 0
```

And an operation that would preform the same thing is:
```math
\left(
1 - \frac{\left(x^2\right)^{0.5}}{\left(x^2\right)^{0.5} + 1}
\right) // 1
```

This operation, believe it or not, would evaluate to `0` (`False`) for any value of `x` that is different than zero. And at zero it is equal to `1` (`True`).

But what is actually happening in that operation? Let's decompose it.
First of all, we have this part:
```math
\left(x^2\right)^{0.5}
```
All what it does is, it squares the value of `x`, and then takes its square root, a.k.a the absolute value of `x`. So let's replace it with `|x|` so that it's clearer.

Then we have this part:
```math
\frac{|x|}{|x| + 1}
```
This is the main part of the whole operation. It is simply a fraction, where the numerator is the absolute value of `x`, and the denominator is the absolute value of `x` plus one. So, it's a fraction that is always less than `1`, because the numerator is always less than the denominator. More over it is only equal to zero when `x` is zero. 

Now, if we were to subtract that fraction from `1`, like so:
```math
1 - \frac{|x|}{|x| + 1}
```
it would basically flip it over the `y` axis, and shift it up by `1`. So, now it is always greater than zero, and it is only equal to one when `x` is zero.

We are half way there to our goal. We only need a `floor` function or something similar to "flatten" the parts where it's between `1` and `0` down to `0`. That `floor` function is the `// 1` part at the end of the operation.

And that's that! Here is a [desmos link](https://www.desmos.com/calculator/ota6ardfqi) if you want to visualize the operation.

