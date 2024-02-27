### Fundamental Theorem of Arithmetic

This theorem states that every number in $`\mathbb{N}`$ > 2 has a unique prime decomposition, except for the ordering of the primes.

**Proof**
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