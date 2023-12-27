## Proofs

3.1.  What is a proof?

A proof is something you logically construct to establish a mathematical truth and communicate it to others.  Since you want people to understand your reasoning, you have to aim for readability over and above logical correctness.  Some proofs are very difficult to grasp;  at college level, you might need anything from 15 minutes to several hours to get the meaning of a given proof. 

There is no special format for proofs.  That said, a proof often is stated as a theorem, followed by the body, and ending with a [].  

The author's advice on creating proofs: 

> As long as you look for templates to construct proofs, you are going to encounter significant difficulties. You have to start each new problem by analyzing the statement that you want to prove. What exactly does it say? What kind of argument might establish that claim?

3.2.  Proof by contradiction

You start with trying to prove some statement $`\phi`$.  It may be difficult to prove $`\phi`$ directly, so you take the approach of proving the opposite, namely $`\neg\phi`$.  If your chain of reasoning leads to something that is impossible then you have a contradiction.  Since you can't derive a contradiction from a true statement, the original $`\phi`$ must be correct after all.

Interestingly, this has a tie-in with the contrapositive of a conditional.  If $`p \Rightarrow q`$ then $`\neg q \Rightarrow \neg p`$.  Going back to the above case with $`\phi`$, we try to prove $`\neg \phi`$ and get a contradiction, in other words, $`\neg \phi \Rightarrow F`$  This leads us by the contrapositive to $`T \Rightarrow \phi`$  So by modus ponens, $`\phi`$ is true.  

Note:  By modus ponens, $`p \Rightarrow q \wedge p`$ establishes q as true. 

3.3.  Proving Conditionals

A conditional has the form $`p \Rightarrow q`$.  If you remember the truth table for conditionals, the part that counts is when _p_ is true, _q_ must also be true.  If _p_ is false, it doesn't matter what _q_ is.  This simplifies the proof to showing that _q_ must be true if _p_ is true.

An alternative to proving $`p \Rightarrow q`$ is to prove the contrapositive, i.e. $`\neg q \Rightarrow \neg p`$. This works because a conditional and its contrapositive are equivalent.

Sometimes you want to prove the biconditional $`p \iff q`$ (aka iff or equivalence). This comes down to proving both $`p \Rightarrow q`$ and $`q \Rightarrow p`$.

3.4.  Proving quantified statements

The _exists_ quantifier is very direct, whereas the _for all_ requires some abstraction.  One way to work with a _for all_ proof is to choose an arbitrary value and prove that it fulfills the condition you are trying to prove.  Arbitrary, in this case, means any member of the set under consideration.  For example,
if our statement is $`(\forall x \in \mathbb R)P(x)`$ where P(x) is some property, we would choose an arbitrary real number and show that it has property P.

Note: One strategy that is useful from time to time is to divide a problem statement into cases and solve each one separately.  

3.5.  Induction

Induction is a specialized kind of proof that deals with repeating patterns with natural numbers.  A familiar example is:
$$\sum_{i=1}^{n} n_i = \frac{n(n+1)}{2}$$

Logically, you create a chain of statements, each used to prove the next link in the chain.  You establish a base case (usually n = 1) and show:
$$(\forall n \in \mathbb N) [(A(n) \Rightarrow A(n + 1)]$$


