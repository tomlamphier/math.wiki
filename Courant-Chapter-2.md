## The Number System of Mathematics

A *number* is a mathematical object used to count, measure, or label. A *number system* is a way of representing numbers and the laws for manipulating them.

Number, as natural number, is too narrow a concept for practical and theoretical applications. Over time, extensions have been added to number, such as zero, negative integers and rational numbers. These extensions are something that we created to fill a need. The rules we apply to them are there to make the extensions work in a consistent way. Note: the concepts of zero, negative numbers, and rational numbers are not provable; they exist as definitions.

A number system that allows us to perform defined operations on its numbers and always get a result in the system is called a *field*.

The process of extending a mathematical concept with new definitions and operations is called *generalization*.   

### The Number Line
I know what a number line is from my early school days.  Courant introduces it pretty much as the nuns taught me.  One thing he adds is each unit interval is divided into *n* points for each number *n*.  In this way any rational number *m/n* can be represented by selecting the right *n* and measuring along *m* subunits.

*Commensurable* is a term that refers to comparing two line segments or non-zero numbers. If *a* and *b* are the lengths (or numbers), they are commensurable iff 
$$b = ma \text{ for some integer m}$$
$$\text{or}$$
$$b = \frac{m}{n}a \text{ for integers m and n}$$
In geometric terms, this means we are able to divide *a* into *n* equal parts and *m* of these is the length of *b*.

The Pythagoreans discovered that some line segments are incommensurable, notably the diagonal of a square and one of its sides.  The author presents a simple proof by contradiction where $`\sqrt{2}`$ cannot be equal to a fraction $`\frac{m}{n}`$ where *m* and *n* are coprime. Both *m* and *n* have to be divisible by 2, which negates that they are coprime. 

There is no direct formula for calculating square roots; however, you can easily derive them by iteratively estimating and refining your estimate until you get the desired precision.  

### Decimal Fractions
A decimal fraction is the format that we all grew up with, e.g. 1.235.  Some numbers, for example $`\sqrt{2}`$ require infinite decimal fractions.  And you have repeating decimals such as 1.333333... 
 Only in the mid-nineteenth century did mathematicians find that it wasn't a good enough model for theoretical work. 

### Limits
Sometimes you approximate a number with a series of closer and closer calculations in a way that the result approaches, but does not equal some value--the limit.  One example from Courant is
$$q^{n} \rightarrow 0 \text{ as } n \rightarrow \infty \text{ for q between -1 and 1}$$
He proves this statement using a lemma from earlier in the book:
$$(1 + p)^n \geq 1 + np, \text{ where n is any positive integer and p > 0} $$
He relates *q* to $`\frac{1}{(1 + p)}`$ and shows that *q* must lie between zero and $`\frac{1}{np}`$ for positive *q's*.  And then he extends the proof to cover cases where *q* is between -1 and zero.
