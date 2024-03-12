### Problem for Pythagorean Number Triples (page 41)

A Pythagorean Number Triple (a, b, c) is three integers that correspond to the sides of a right triangle--(3,4,5) is a familiar example.  The question arises of how to find other PNT's. The author says "that's easy."  He uses some interesting algebra to derive 3 formulas:
<p style="margin-left: 100px;">
$`&a = (v^2 - u^2)t`$
$`&b = (2uv)t`$
$`&c = (u^2 + v^2t`$
</p>
Where *u* and *v* are integers, coprime, not both odd, and *t* is some common factor.  He then shows that you can drop the *t*.  The magical thing about these formulas is that adding the squares of the
first two RHS's gives you the square of the third, *i.e.*, the sides of a right triangle.  So substituting in values of *u* and *v* (with constraints) will allow you to gen any number of PNT's.  

You can take a given PNT and gen any number of others by multiplying by an integer, for example (3, 4, 5) => (6, 8, 10).  A PNT that has no common factor other than 1 is called *primitive*.  The author claims that we can gen all the primitive PNT's using the above formulas with *t* = 1.  How to prove this assertion? 