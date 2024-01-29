## The Natural Numbers

The author begins with the natural numbers 1,2,3,.... He points out that they are the foundation of modern math, much as the point and the line were the foundation of Greek geometry.  We use base-10 notation for $`\mathbb(N)`$. It is one of the great successes of practical math.  The author mentions that base-12 and base-60 may have been used in antiquity.

We take a side trip to consider calculating in bases other than 10.  If you want to work natively in base-7, for example, you can create addition and multiplication tables.  From there, you could use the rules of arithmetic to perform the + and X operations. 

To convert a base-10 representation to another base, you repeatedly divide by the new base and write down the remainders as you go.  When done, reverse the list of remainders to get the result.  Going from some other base to base 10 is done by computing the power at each position, multiplying it by that digit, and summing all the amounts. 

### Some new terms

**sequence**
> An enumerated collection of objects in which repetitions are allowed and order matters.

**arithmetic progression**
>A sequence of numbers such that the difference between one number and the next is a constant amount. For example, $`5, 7, 9, ...`$
The difference from term to term above is called the common difference.  It is 2.

**geometric progression**
>A sequence of non-zero numbers where each term after the first is obtained by multiplying the previous term by a constant non-zero number called the common ratio. Example: $`a, ar, ar^2, ar^3, \dots`$.

**harmonic progression**
> A progression formed by taking the reciprocals of an arithmetic progression. Example: $`\frac{1}{a}, \frac{1}{a+d}, \frac{1}{a+2d}, \frac{1}{a+3d}, \dots`$

**proposition**
A mathematical statement that can either be true or false.

### Courant's Definition of Inductive Proof
>Let us suppose that we want to establish a whole infinite sequence of mathematical propositions
$$A_1, A_2, A_3, \dots$$
which together constitute the general proposition A.  Suppose that a) by some mathematical argument it is shown that if r is any integer and if the assertion $`A_r`$ is true, then the truth of assertion $`A_{r+1}`$ will follow, and b) The first proposition $`A_1`$ is known to be true, then all of the propositions in the sequence must be true, and A is proved.

### In Other Words
>We shall not hesitate to accept this, just as we accept the simple rules of ordinary logic, as a basic principle of mathematical reasoning.  For we can establish the truth of every statement $`P_r`$, starting from the given assertion (base case) that $`A_1`$ is true, and proceeding by repeated use of the induction step to establish the truth of $`A_2, A_3, A_4`$, and so on until we reach the statement $`A_n`$. The principle of mathematical induction thus rests on the fact that after any integer r, there is a next, r + 1, and that any desired integer may be reached by a finite number of such steps, starting from the integer 1.

Note: In an induction proof, the part where you assume that your propositions are true up to a certain point is called the induction hypothesis.  The part where you prove the next step is called the induction step.  

The author proceeds to apply the inductive proof to several mathematical statements.

1.  Sum of an arithmetic progression

Let $`P_n = a, a+d, a+2d, a+3d, + \dots + a+nd`$ represent the sum of an arithmetic progression with _a_ as the first element and _d_ as the common difference.  
$$P_n = \frac{(n + 1)(2a + nd)}{2}$$

He also shows how you could derive the same formula without induction by simple algebra.

2.  Sum of a geometric progression 

Let $`G_r = a + ar + ar^2 + ar^3 + \dots + ar^n`$

Then $`G_n = \frac{1-r^{n+1}}{1-r}`$

Again, he shows how you could prove it without induction.  

3.  Sum of the first n squares

$$\sum_{i=0}^{n} i^2. = \frac{1}{6}n(n+1)(2n + 1)$$

4.  The inequality $`(1 + p)^n \ge 1 + np  \text{ where } p > -1  \text{ and } n \in \mathbb{N}`$

### Binomial Theorem
A binomial is the algebraic sum or difference of two variables, e.g. (a + b) or (a - b).  If you raise a binomial to a power $`n \in \mathbb{n}`$ and write it in expanded form, you see a pattern in the coefficients. This pattern is defined by Pascal's Triangle.  Pascal's Triangle is an arrangement of numbers where the first row has two 1's.  The next row has three numbers arranged so that the middle one is under the two 1's above and is equal to their sum.  The edge numbers on either side are 1's.  You can keep adding rows so that the edges are 1's and the internal numbers are the sum of the numbers above to the immediate left and right.  

The nth row represents the coefficients for the nth power of the binomial.  We can use $`C_i^n`$ to denote the ith coefficient from the left (zero based) of row n.  There is a formula to derive this coefficient:
$$C_i^n = \frac{n!}{(n-i)!1!}$$

This is familiar to me as the formula for $`nCr`$ the combination of pick r items from a set of n where order doesn't matter.  After some thought, I realized that each row represents a unique, once only, option and the index keeps tabs on how many times you went to the right or the left.  Thus $`C_2^4`$ means that there are that many ways to traverse the triangle to get $`a^2b^2`$, namely 6.

By the triangle, we know 
$$C_0^n = C_n^n = 1$$
and $$C_i^n = C_{i-1}^{n-1} + C_i^{n-1}$$

I used induction to prove $$C_i^n = \frac{n!}{(n-i)!1!}$$.

