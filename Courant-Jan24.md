#### Exercise 1

I know about writing natural numbers in different bases from my computer background, specifically binary coding and hexadecimal.  Given a base _a_, we represent a number with a positional notation where the digits are coefficients of the powers of _a_:

$$a_{n}a_{n-1}a_{n-2}...a_{0} = a_{n} . a^{n} + a_{n-1} . a^{n-1} +a_{n-2} . a^{n-2} + \dots + a^0$$

The author demonstrates a way to convert a decimal number to base-7 by repeatedly dividing by 7. Each time you save the remainder.  When there are no more digits, you reverse the saved remainders to get the base -7 number.  He leaves it up to the reader to prove that this method of converting bases works for any base.  