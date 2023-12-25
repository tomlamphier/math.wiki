## Proofs

3.1.  What is a proof?

A proof is something you logically construct to establish a mathematical truth and communicate it to others.  Since you want others to understand your reasoning, you have to aim for readability over and above logical correctness.  Some proofs are very difficult to grasp;  at college level, you might need anything from 15 minutes to several hours to get the meaning of a given proof. 

There is no special format for proofs.  That said, a proof often is stated as a theorem, followed by the body, and ending with a [].  

3.2.  Proof by contradiction

You start with trying to prove some statement $`\phi`$.  It may be difficult to prove $`\phi`$ directly, so you take the approach of proving the opposite, namely $`\neg\phi`$.  If your chain of reasoning leads to something that is impossible then you have a contradiction.  Since you can't derive a contradiction from a true statement, the original $`\phi`$ must be correct after all.

Interestingly, this has a tie-in with the contrapositive of a conditional.  If $`p \Rightarrow q`$ then $`\neg q \Rightarrow \neg p`$.  Going back to the above case with $`\phi`$, we try to prove $`\neg \phi`$ and get a contradiction, in other words, $`\neg \phi \Rightarrow F`$  This leads us by the contrapositive to $`T \Rightarrow \phi`#  So by modus ponens, $`\phi`$ is true.  

Note:  By modus ponens, $`p \Rightarrow q \wedge p`$ establishes q as true. 

3.3.  Proving Conditionals

3.4.  Proving quantified statements

3.5.  Induction