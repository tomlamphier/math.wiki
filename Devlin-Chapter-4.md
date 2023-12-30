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