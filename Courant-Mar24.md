### Problem for Pythagorean Number Triples (page 41)

A Pythagorean Number Triple (a, b, c) is three integers that correspond to the sides of a right triangle--(3,4,5) is a familiar example.  The question arises of how to find other PNT's. The author says "that's easy."  He uses some interesting algebra to derive 3 formulas:
* $`a = (v^2 - u^2)t`$
* $`b = (2uv)t`$
* $`c = (u^2 + v^2)t`$

Where *u* and *v* are integers, coprime, not both odd, and *t* is some common factor.  He then shows that you can drop the *t*.  The magical thing about these formulas is that adding the squares of the
first two RHS's gives you the square of the third, *i.e.*, the sides of a right triangle.  So substituting in values of *u* and *v* (with constraints) will allow you to compute PNT's.  

You can take a given PNT and gen any others by multiplying by an integer, for example (3, 4, 5) => (6, 8, 10).  A PNT that has no common factor other than 1 is called *primitive*.  The author claims that we can gen all the primitive PNT's using the above formulas with *t* = 1.  How to prove this assertion? 

Drawing from the author's discussion, we know that if *a*, *b*, and *c* are a PNT, the following equality holds:
$$\frac{a}{v^2 - u^2} = \frac{b}{2uv} = \frac{c}{u^2 + v^2} = t$$
And from this we get the 3 formulas, above.  So given an arbitrary primitive PNT, we know that we can derive integer values for *u* and *v*.  But what about *t*?  We can set *t* to 1, but would that give us a primitive *(a, b, c)*?  Using a value of *t* greater than 1, gives us a non-primitive vs *t* equals 1, hence t must be <= 1.  

If *t* is less than one, *a*, *b*, and *c* must be all divisible by $`\frac{1}{t}`$.  But *a*, *b*, and *c* are coprime integers, so t cannot be < 1.  With $`t = 1`$, the three formulas without the *t* hold for any primitive PNT.
$`\square`$