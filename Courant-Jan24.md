#### Exercise 1

I know about writing natural numbers in different bases from my computer background, specifically binary coding and hexadecimal.  Given a base _a_, we represent a number with a positional notation where the digits are coefficients of the powers of _a_:

(1) $$a_{n}a_{n-1}a_{n-2}...a_{0} = a_{n} . a^{n} + a_{n-1} . a^{n-1} +a_{n-2} . a^{n-2} + \dots + a^0$$

The author demonstrates a way to convert a decimal number to base-7 by repeatedly dividing by 7. Each time you save the remainder.  When there are no more digits, you reverse the saved remainders to get the base -7 number.  He leaves it up to the reader to prove that this method of converting bases works for any base.  

Using (1), we can see that any digit _d_ is greater than or equal to zero and less than _a_.  So if we divide the number by _a_ the following happens:

   * We get a remainder equal to the rightmost digit.
   * The rest of the digits get shifted one position to the right.

Repeating this process gives us a list of remainders; if we reverse the list, we get the original number expressed in base-a.

Note:  This works for going from decimal to another base, but not _vice versa_, unless you know how to divide in the other base.

#### More Exercises
I did each exercise in Ch 1, about ten in all, including ones suggested in the text.  I began using a small whiteboard as a substitute for the traditional blackboard.  That worked very well, and helped me save paper.  

I also started taking notes on slips of paper as soon as I finished each section.  This helped me reinforce the content in my mind while also serving as a source for when I write up my chapter notes in my wiki.  Worked very well for the first chapter.  