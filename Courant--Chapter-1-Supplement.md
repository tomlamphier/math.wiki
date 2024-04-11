### Fundamental Theorem of Arithmetic

This theorem states that every number in $`\mathbb{N}`$ > 2 has a unique prime decomposition, except for the ordering of the primes.

**Proof:**
Assume that there are numbers with more than one distinct prime decomposition. Let m be the smallest such number.
$$m = p_1p_2p_3\dots p_r = q_1q_2q_3\dots q_s
$$
We can order the primes so that $`p_1 <= p_2 <= \dots p_r`$ and $`q_1 <= q_2 <= \dots q_s`$.
$`p_1`$ can't be equal to $`q_1`$, otherwise we could divide thru by $`p_1`$ and get a number smaller than *m*, which would contradict our initial assumption. 

Since $`p_1 \neq q_1`$, one must be smaller, say $`p_1`$ (If it were the reverse, our logic below could still be applied.) Let $$\enclose{circle}{1} \ \ \   m' = m - (p_1q_2q_3\dots q_s)
$$
Substituting for m, we can write
$$\enclose{circle}{2} \ \ \ m' = (p_1p_2p_3\dots p_r) - (p_1q_2q_3\dots q_s) = p_1(p_2p_3\dots - q_2q_3\dots q_s)
$$
and 
$$\enclose{circle}{3} \ \ \ m' = (q_1q_2q_3\dots q_s) - (p_1q_2q_3\dots q_s) = (q_1 - p_1)(q_2q_3\dots q_s)
$$
Since $`p_1 < q_1`$, from $`\enclose{circle}{3}`$ m' is a positive integer, and m' is smaller than m, so the prime decomposition of m' must be unique.  

From $`\enclose{circle}{2}`$ it follows that $`p_1`$ is a factor of m'. so from $`\enclose{circle}{3} \ p_1 `$ must be a factor of $`(q_1 - p_1)`$ or $`(q_2q_3\dots q_s`$. $`p_1`$ is smaller than all the *q's*, so it would have to be a factor of $`(q_1 - p_1)`$. 
$$q_1 - p_1 = p_1h \text{ for some integer h}
$$
$$\text{and } q_1 = p_1(1 + h)
$$
But then $`p_1`$ would be a factor of $`q_1`$, which is impossible because $`q_1`$ is a prime. This shows that our original assumption was wrong. $`\square`$

### Corollary
If prime *p* is a factor of product *ab*, then *p* must be a factor of either *a* or *b*.

Why? If *p* is not a factor of *a* or *b*, then the product *ab*'s prime decomposition does not contain *p*.  But $`ab = ph \text{ for some } h`$ because *p* is a factor of *ab*.  This would mean that *ab* has more than one prime decomposition, which is impossible.

### Distribution of Primes

Is there any way to tell how dense prime numbers are, *i.e.* the expected number of primes for a given range of $`\mathbb{N}`$ ? If we denote the number of primes up to n by $`A_n`$, density is $`\frac{A_n}{n}`$, the probability of picking a prime at random from 1 to *n*. 

Gauss conjectured that this is related to ln(), the natural log function.  If you graph *xy = 1*, you get a hyperbolic curve, and the area under the curve from 1 to *n* is *ln(n)*. 

<p align="center">
<img src="https://github.com/tomlamphier/math/assets/14303696/c42a0ca7-a1d8-49d4-8f02-f817b5595a49"
width="300">
</p>

Gauss believed that $`\frac{A_n}{n} \sim \frac{1}{ln(x)}`$ It took 100 years for a proof to be done, and another 75 for simplifications. The proof is too advanced for college-level math. 

### Congruences
Two integers *a* and *b* are congruent modulo *d* if they have the same remainder when divided by *d*. Given *a = 3*, *b = 8*, and *d = 5*,
$$a \cong b \cong 3 \text{(mod d)   Note: Courant uses three stacked lines as the congruence symbol.}$$
The % operator is used for taking the remainder of division by *d*:
*a % d = 3*

A circle can be used to show the properties of congruencies. 
<p align="center">
<img src="https://github.com/tomlamphier/math/assets/14303696/64258a97-567a-483b-ad2e-fff606e50637" width="200">
</p>

Certain laws of algebra work for congruencies:

>>|No.|Rule                     |Comments|
>>|---|:------------------------|:-------|
>>|1. |$`a \cong a`$            |identity|
>>|2. |if *a* $`\cong`$ *b* (mod d) then *b* $`\cong`$ *a* (mod d) |commutative  |
>>|3. |if *a* $`\cong`$ *b* (mod d) and *b* $`\cong`$ *c* then *a* $`\cong`$ *c*   |transitive  |
>>|4. |*a* + *b* $`\cong`$ *a'* + *b'*  |*a* $`\cong`$ *a'* and *b* $`\cong`$ *b'* |
>>|5. |*a* - *b* $`\cong`$ *a'* - *b* | |
>>|6. |*ab* $`\cong`$ *a'b'* | |
>>|7. |if *ab* $`\cong`$ *ac* and *a* not $`\cong`$ 0 then *b* $`\cong`$ *c*|cancellation rule|
>>|8. |*ab* $`\cong`$ 0 iff *a* $`\cong`$ 0 or *b* $`\cong`$ 0|only for prime modulus| 
>>|9. |if *ab* $`\cong`$ *ac* and *a* not $`\cong`$ 0, then *b* $`\cong`$ *c*|cancellation rule|

Note:  Adding (mod d) is unnecessary if known from the context.

I use  the *Mod* app on my cellphone when I have to do a lot of modulus calculations.  Sometimes it's convenient to restate a mod as it's negative equivalent, for example, $`22 \cong -1 \text{ mod 23}`$
The conversion is *d* - the number. 

### Fermat's Theorem

If *p* is any prime that does not divide integer a, then 
$$a^{p-1} \cong 1
$$ 
**Proof:** 
$$\text{Let } m_1=a, m_2=2a, m_3=3a \dots m_{p-1}=(p-1)a\text{.}$$
No two of the m's are congruent. If 
$$m_r \cong m_s \text{ for some pair, }$$
$$m_s - m_r = (s - r)a \text{ which is congruent to zero and thus divisible by p}$$
$$\text{so either } (s - r) \text{ or } a \text{ is divisible by } p$$
Can't be (s - r) because it is < p
Can't be a, because our initial condition is that *p* does not divide *a*.

The m's can be arranged so that exactly one m will be congruent to one of 1, 2, 3, ... p-1. This is
so because we have p-1 m's, none congruent to another and p-1 pigeon holes to put them.  

$$m_1,m_2,m_3,\dots m_{p-1} \cong 1.2.3\dots (p-1)$$
$$1.2.3\dots (p-1)a^{p-1} \cong 1.2.3\dots (p-1) \text{ rewriting the LHS}$$
$$a^{p-1} \cong 1 \text{ applying cancellation rule}$$ 
$`\square`$

### Quadratic Residuals

Building on Fermat, we can observe that sometimes an exponent *e* other than *p - 1* will give us $`a^e \cong 1`$. If we choose any *p* > 2, we will have an odd prime which can be expressed as 
$`p = 2p' + 1`$. We can show
$$a^{p -1} -1 = a^{2p'} -1 \cong 0$$
$$(a^{p'} - 1)(a^{p'} + 1) \cong 0$$
hence either $`(a^{p'} - 1) \cong 0 `$ or $`(a^{p'} + 1) \cong 0`$
so either $`a^{p'} \cong -1`$ or $`a^{p'} \cong 1`$  
$`a^{(p-1)/2}`$ is another way of writing $`a^{p'}`$.

The *a's* that have the property $`a^{(p - 1)/2} \cong 1`$ are called quadratic residuals of *p*. 
Conversely, those that do not are quadratic non-residuals.  How do we know if a given *a* is a QR?
It turns out that if $`a \cong x^2`$ for some *x*, then *a* is QR.  

Spose $`a \cong x^2`$ for some number *x*. Then $`a^{(p - 1)/2} \cong x^{p - 1} \cong 1`$

We can illustrate this with *p = 7*.  
$$0^2 \cong 0, 1^2 \cong 1, 2^2 \cong 4, 3^2 \cong 2, 4^2 \cong 2, 5^2 \cong 4, 6^2 \cong 1$$
We only need 0..p-1 because the pattern repeats.

Which *a's* are congruent to the above list? a = 1, 2, 4, thus these are QR. Values 3, 5, 6 are not QR. 

The number of QR *a's* equals the number of non-QR's. Note that it works out for p = 7, above.
To prove this assertion, we observe that the *x's* can be paired $`x^2 \cong (p - x)^2`$. Note that $`(p - x) \cong -x`$ so the squares are equal. So half at most of the numbers 1..p - 1 can represent QR's.  And the range 1..(p - 1)/2 is unique, so exactly half the *a's* map to the range 1..(p - 1)/2. 

### Phi
Function $`\varphi ()`$ (phi) of a positive integer *n* is the number of relative primes numbers 1..*n*. Example: $`\varphi (10) = 4 \ \ \ [1,3,5,7].`$

If we write a positive integer *n* as
$$n = p_1^{\alpha_1}p_2^{\alpha_2} \dots p_r^{\alpha_r}$$
then
$$\varphi (n) = n(1 - \frac{1}{p_1})(1 - \frac{1}{p_2}) \dots (1 - \frac{1}{p_r})$$

Interestingly, the alpha exponents fo not affect the calculation for phi.


### Pythagorean Number Triples
A Pythagorean number triple is (a, b, c) where a, b, and c are integers that correspond to the sides of a right triangle, so $`a^2 + b^2 = c^2`$.  (3, 4, 5) is an example.  Courant uses some interesting algebra to state a, b, and c in terms of integers u and v, such that
*  $`a = v^2 - u^2`$
* $`b = 2uv`$
* $`c = u^2 + v^2`$

where *v* > *u*, *u* and *v* are not both odd, and *u* and *v* are coprime. Note: Squaring the RHS of the first two formulas and adding them gives you the square of the third RHS.

### The Euclidean Algorithm
The Euclidean Algorithm is a way to find the greatest common denominator of two integers, not both zero. 
$$d = (a, b) \text{ d is the GCD of a and b.}$$
The basis of the EA is a property where
$$d = (a, b) = (b, r) \text{ where r is the remainder after dividing b into a.}$$
This is a repeatable step which can be done until you have $`(r_n, 0)`$. At this point, $`r_n`$ is the GCD we're looking for. The remainders are always decreasing by at least one, hence we must arrive at a stopping point.   

A byproduct of the EA is a way of calculating coefficients *k* and *l*, non-zero integers such that $`d = ka + lb`$. This is done by calculating intermediate *k* and *l* values for each step of the EA using results from prior steps. When you get to the last positive remainder, you have the final *k* and *l* values. 

An example is to find *k* and *l* for (61, 24). After 4 steps, you have 
$$1 = -11(61) + (28)(42)$$
I had a lot of trouble doing the EA on paper, as I kept making calc errors.  I finally learned to verify each step before going on to the next. That way my errors were at least contained.

Courant says that the above k&l property is very important.  One use he covers in the book is proving the Fundamental Theorem of Arithmetic (All integers > 1 have a unique prime decomposition.). First we  prove a lemma, if prime *p* divides product *ab*, *p* must divide either *a* or *b*.

Let's assume that *p* divides product *ab* and that *p* does not divide *a*. The GCD (*a*, *p*) is 1.
And from the k&l property, 
$$1 = ka + lp \text{ for some k and l}$$
$$b = kab + lpb \text{ multiply by b}$$
$$b = pr + lpb \text{ replace kab by pr, since p divides ab}$$
$$b = p(r + lb) \text{ so p does divide b}$$

Now we proceed to the FTA. Assume we have a number *a* that has more than one unique prime decomposition. 
$$\enclose{circle}{1} \ \ \ a = p_1p_2\dots p_r = q_1q_2\dots q_s$$
if $`p_1`$ is a prime factor of *a*, then by the above lemma it must divide one of the prime factors of *a*, hence $`p_1`$ equals at least some $`q_i`$. We now factor out $`p_1`$ from both decompositions in (1).  Now we repeat the same procedure until we are left with 1 on the *p* side.  The *q* side must also be 1 because all the *q's* are greater than one, so there couldn't be any left.  The two prime decompositions are thus the same, contradicting the assertion that they were different. 
$$\square$$  
### Continued Fractions
A continued fraction is a rational number of the form
$$a = a_0 + \frac{1}{a_1 + \frac{1}{a_2 + \frac{1}{\dots}}}$$
$$\text{+ }\frac{1}{a_n}$$
where the *a's* are positive integers. It turns out that the *a's* are the q coefficients from the Euclidean Algorithm. You can verify this by doing the EA for a pair of integers, producing a corresponding continued fraction, and evaluating it.
### Diophantine Equations
A Diophantine equation is an algebraic equation in one or more unknowns with integer coefficients for which integer solutions are sought. Example: $`ax + by = c`$. If $`c = (a, b)`$ then we can find *k* and *l* using the EA so that $`x = k, y = l`$ is a solution. And we can show that multiples of *c* will work similarly.  Conversely, the equation has no solution if *c* is not the GCD of *a* and *b* or a multiple thereof.

So we can find a solution iff $`c = r(a, b)`$.  Can we find all the solutions? Let $`x^* = k, y^* = l`$. And $`x', y'`$ be another solution. 
$$\enclose{circle}{1} \ \ \ ax' + by' = c$$
$$\enclose{circle}{2} \ \ \ ax^* + by^* = c$$
$$\enclose{circle}{3} \ \ \ ax + by = 0 \text{ after subtracting (2) from (1)}$$
Now x = x' - $`x^*`$ and y = y' - $`y^*`$

Using some more algebra, we can find a general solution for $`ax + by = 0`$
$$\enclose{circle}{4} \ \ \ x = \frac{rb}{(a,b)}, y = \frac{-ra}{(a,b)} \text{ where r is a rational number}$$

And having *x* and *y*, we can work back to *x'* and *y'*.

I tried to prove the above (4), but got stuck. I can see how it provides solutions, but does it necessarily provide *all* solutions? 