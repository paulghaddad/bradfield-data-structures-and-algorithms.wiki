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

# Notes from ADM Chapter 1 - Introduction to Algorithms

* There is a fundamental difference between algorithms, which always produce a correct result, and heuristics, which may usually do a good job without providing any guarantee.

* Reasonable-looking algorithms can easily be incorrect. Algorithm correctness is a property that must be carefully demonstrated. Look for counterexamples that break pretender algorithms throughout your design.

* The heart of any algorithm is an idea that can be expressed in English, pseudocode or real code. If your idea is not clearly revealed when you express an algorithm, then you are using too low-level a notation to describe it.

* An important and honorable technique in algorithm design is to narrow the set of allowable instances (inputs) until there is a correct and efficient algorithm. For example, we can restrict a graph problem from general graphs down to trees, or a geometric problem from two-dimensions down to one.

* Searching for counterexamples is the best way to disprove the correctness of a heuristic.

Modeling the problem: when solving a problem, try to model it abstractly so you can match it against common structures:
* Permutations
* Subsets
* Trees
* Graphs
* Points
* Polygons
* Strings

* Modeling the application in terms of well-defined structures and algorithms is the most important single step towards a solution.

# Notes from ADM Chapter 2 - Algorithm Analysis

We need to compare the efficiency of algorithms without implementing them. The most important tools are:

1. the RAM model of computation
2. the asymptotic analysis of worst-case complexity

* Algorithms can be understood and studied in a language and machine independent manner.
* The Big Oh notation and worst-case analysis are tools that greatly simplify our ability to compare the efficiency of algorithms.
* Although esoteric functions arise in advanced algorithm analysis, a small variety of time complexities suffice and account for most algorithms that are widely used in practice.

* A logarithm is simply an inverse exponential function. They reflect how many times we can double something until we get to `n`, or halve something until we get to `1`. For example:

```
How many times does it take to double 1 to get to 8?

1 => 2 => 4 => 8 (3 times) This is log base2 8

How many times do we have to halve 8 to get to 1?

8 => 4 => 2 => 1 (3 times) This is log base2 8

The same applies to tripling (log base 3), etc.
```
