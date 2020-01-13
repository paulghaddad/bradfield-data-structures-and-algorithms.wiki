# Analysis

## The Big Picture

Algorithm analysis is a way to compare the time and space efficiency of programs with respect to their possible inputs, but irrespective of other context.

## Big O Notation

Sometimes the performance of an algorithm depends on the problem’s exact data values rather than its size. For these kinds of algorithms, we need to characterize their performances as worst case, best case, or average case.

The worst case performance refers to a particular data set where the algorithm performs especially poorly, while the best case performance refers to a data set that the algorithm can process extremely fast. The average case, as you can probably infer, performs somewhere in between these two extremes. Understanding these distinctions can help prevent any one particular case from misleading us.

There are several common order of magnitude functions that will frequently appear as you study algorithms. These functions are listed below from lowest order of magnitude to highest. Knowing these goes a long way toward recognizing them in your own code.

![](https://github.com/paulghaddad/dotfiles/blob/master/images/algos/big-o.png)

and their respective plots:

![](https://github.com/paulghaddad/dotfiles/blob/master/images/algos/big-o-plot.png)

## An Anagram Detection Example

## Performance of Python Types

[Python wiki on type performance](https://wiki.python.org/moin/TimeComplexity)