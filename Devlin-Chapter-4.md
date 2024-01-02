## Applying Proofs

### Summary of Division Theorem in Section 4.1.1

The theorem states: Let $`a, b`$ be integers, $`b > 0`$. Then there exist unique integers $`q, r`$ such that $`a = qb + r,  0 <= r < b`$.

The proof consists of two parts: first, showing that there are q and r values that fulfill $`a = qb + r`$ and second, that $`q`$ and $`r`$ are unique.

1. Rearrange the equation to $`a - qb = r`$.  Look for a value for $`q`$ (we will call it k) that gives us an r >= 0.  We can demonstrate that $`k = -|a|`$ works. Now we take the k that gives us the smallest r >= 0 and relabel it q.  

2. Returning to $`a = qb + r`$, we can show by contradiction that 0 <= r < b.  So we have done the first part of our proof.

3. On to the uniqueness property.  We assume that there is another q and r (primed) that give us a.  
$$a = qb + r = q'b + r'$$
Rearranging

$$r' - r = b(q - q')$$
$$|r' - r| = b|q - q'|$$
With some manipulation, we derive $`|q - q'| < 1`$, hence q = q' and q and r are unique. 
$$\square$$

### Extending Division Theorem

We can extend the above theorem to allow b < 0.  The new version reads: Let $`a, b`$ be integers, $`b \neq 0`$. Then there exist unique integers $`q, r`$ such that $`a = qb + r,  0 <= r < |b|`$.

Given integers a, b, where b < 0 we can solve the equation $`(1) a = q'|b| + r'`$ for q' and r' because we've already proven that we can find a unique q and r when b is positive.  Now we set q = -q', and r = r'.  Putting q and r into $`a = qb + r`$ gives us a. We can show that q and r are unique by going back to equation (1). 

Note: When non-zero integer b divides evenly into integer a (no remainder), we say "b divides a" or write b|a.

### Fundamental Theorem of Arithmetic

Any natural number greater than 1 is either a prime or decomposable into prime factors which are unique except possibly for the order in which they are written.  

#### Part 1 Decomposition

Assume that there is an n composite that cannot be reduced into prime factors.  Let's take the smallest n.  Since it is a composite, it can be expressed as n = ab.  The factors a and b are either primes or decomposable into prime factors because they are smaller than n, the smallest non-decomposable.  Thus we have a contradiction, as n can be decomposed into prime factors.  

#### Part 2 Uniqueness

Euclid's Lemma states that if p is a prime and divides some composite n = ab, then p must divide either or both factors a and b.  We will use this lemma to prove the uniqueness of prime decomposition.  Suppose we have a composite that can genuinely be decomposed into different prime factors.  Let's take the smallest such number, n.  
$$n = p_1 . p_2 . p_3 . ... p_n = q_1 . q_2 . q_3. ... q_n$$ 
$`p_1`$ divides n. By Euclid's Lemma, it must divide one of $`q_i`$.  So if we divide n by $`p_1`$, we get a smaller number that must have unique prime factorization.  So we reach a contradiction: our original n did have unique prime factorization.

$`\square`$

## 4.2-3 Background for Completeness Property

The integers and real numbers originally were two distinct number systems; integers for counting,
and reals for measurement.  It was only in the 19th century that the two were unified.  

One of the concepts we use to discuss the properties of numbers is the number line, an uninterrupted stretch of numbers.  An open interval is denoted by parens, for example (a, b).  This includes everything
between a and b, but excludes the endpoints.  A closed interval, denoted by brackets, includes everything between the endpoints and the endpoints.  Half-open is one side open, the other closed.  

An interval is a set of numbers, for example [1, 3] is $`{(\forall a \in \mathbb R| 1 <= a <= 3)}`$

The rational number line has holes, places where there are no numbers (where irrationals would go).  Between any two rational numbers there exists another rational--this is the _density_ property.

Given a set A, an upper bound is some number b where every member of A is <= b.  This would apply whether we are talking about real numbers, integers, or rationals.  Note: b must be in the same number system (eg real for a real set). b is a least upper bound if it has the additional property where any c that is an upper bound of A is >= b. The notation is:

$$((\forall a \in A)(a <= b)) \wedge (c \text{ is upper bound of A} \Rightarrow (b <=c))$$ 

And we say b is lub(A).

The _Completeness Property_ of real numbers says that any nonempty set of real numbers that has an upper bound has a least upper bound in $`\mathbb R`$. 

### Theorem:  The rational line $`\mathbb Q`$ does not have the completeness property.

We start with a set A:  $`A = \{\forall r \in \mathbb Q | r >= 0, r^2 < 2\}`$. 2 is an upper bound, but what about a least upper bound?  Let's assume x is an upper bound of A.  x could be greater than $`\sqrt 2`$ or less than $`\sqrt 2`$, but not equal.  

Let's deal with the less than case first.  Using some algebra and a sufficiently large n, we compute a number that is greater than x, but still in A, thus the less than case leads to a contradiction.  Taking the greater than case, we use a similar approach to show that there is a number smaller than x that is still an upper bound, again leading to a contradiction. Net result is that for any upper bound we choose, we can find a value that invalidates it as the least upper bound. 

## 4.2. Sequences

Suppose we associate each natural number n with a real number $`a_n`$. The set of all these numbers $`a_n`$, arranged according to the index n is called a *sequence*. We denote the sequence by:
$$\\{a_n\\}_{n=0}^\infty = a_1, a_2, a_3, \dots, a_n, \dots $$

Some sequences have the property that the numbers in the sequence get arbitrariy closer and closer to some fixed number.  The notation for this is:
$$a_n \rightarrow a \texttt{ as }n \rightarrow \infty$$ 
or $$\lim\limits_{n \to \infty} a_n \rightarrow a$$
formally $`(\forall \epsilon > 0)(\exists n \in \mathbb N)(\forall m >= n)(|a_m - a| < \epsilon)`$