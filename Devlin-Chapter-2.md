## Logic

2.1.  A statement is an assertion about an object.  A stmt may be determined as true or false.  The author presents a short proof about primes as an example of using stmts.  There are four generic types of stmts:

* Object _a_ has property _P_. 
* Every object of type _T_ has property _P_.
* There is an object of type _T_ having property _P_.
* If statement _A_ then statement _B_.

2.2.  Logical Combinators

These are _and, or, not_. The symbols are $`\wedge, \vee, \neg`$. And the LaTex symbols are \wedge, \vee, and \neg.  I know these operators from programming.  Parentheses and square brackets can be typed in from the keyboard, no need for a cmd.  

Sometimes when you have a complex logical statement, it's difficult to make sense of it.  In this case, you can parse the stmt with a truth table.  [Example LaTex code for truth table](https://people.engr.tamu.edu/hlee42/csce222/truth-table.pdf) 

2.3.  Implication

Implication is the if-then of logic.  Devlin uses $`\Rightarrow`$, which is \Rightarrow in LateX.  The truth table for $`p \Rightarrow q`$ is:

$$\begin{array}{|c c|c|}
% |c c|c| means that there are three columns in the table and
% a vertical bar ’|’ will be printed on the left and right borders,
% and between the second and the third columns.
% The letter ’c’ means the value will be centered within the column,
% letter ’l’, left-aligned, and ’r’, right-aligned.
p & q & p \Rightarrow q\\
\hline % Use & to separate the columns
% \hline % Put a horizontal line between the table header and the rest.
T & T & T\\
T & F & F\\
F & T & T\\
F & F & T\\
\end{array}
$$

I get confused sometimes with the above table. I feel like the last two lines should be F.  Devlin points out that $`\Rightarrow`$ is a conditional; p and q may be unrelated statements and still fulfill the truth table.  Conditional + causation is the stronger statement that says they are related.  Devlin says that the conditional by itself works out in practice. I have to take that on faith.

There are a few ways to read $`p \Rightarrow q`$:

* if p then q
* p implies q
* p is sufficient for q
* p only if q
* q if p
* q whenever p
* q is necessary for p
 
If, and only if (iff) is special case of implication that works both ways.  Synonyms are _equivalent_ and _necessary and sufficient_. The symbol for iff is $`\iff`$, LaTex \iff.

2.4.  Quantifiers

Quantifiers mean _how many?_. There are two:

* for all, represented by $`\forall`$, which is \forall in LaTex code.
* there exists, represented by $`\exists`$, \exists in LaTex.

