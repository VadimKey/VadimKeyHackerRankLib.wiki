Welcome to the VadimKey HackerRankLib wiki!

All code is conforming to C++ 2011 standard and compiled with clang++ 3.7.0 and g++ 4.9.2

To compile any test just run `clang++ filename.cxx -std=c++11` or the same command for g++. No dependencies except standard C++ library are required.

> This is not a production code and not a true library, but collection of code snippets what could serve as base for speed up coding of many tasks on HackerRank.

## Numbers

Set of function especially useful for solving [Project Euler+](https://www.hackerrank.com/projecteuler) challenges

* `abundant.h` has a class helpful for finding of [abundant numbers](https://en.wikipedia.org/wiki/Abundant_number).
* `abundant.t.cxx` unit tests and example of usage of class Abundant.


* `bigint.h` set of function for working with number what can't be represented with unsigned long long (or uint64_t)
* `bigint.t.cxx` unit tests and example of usage functions from bigint.h


* `divisors.h` class Divisors that provides methods for working with various aspects of the numbers divisors. Implements to methods: `count(x)` calculates the number of divisors of x and `sum(x)` returns the sum of divisors of x below than x itself.
* `divisors.t.cxx` unit tests and examples of usage of Divisors. 


* `eratosthen.h` Sieve of Eratosthen algorithm for finding of prime numbers
* `eratosthen.t.cxx` Unit test and example of usage

* `fact.h` Contains a template function for calculation of factorial (iterative version). Note that 20! is the max number what could be represented by uint64_t. Also contains the function decToFns() that converts from decimal to [factorial number system](https://en.wikipedia.org/wiki/Factorial_number_system) and helper function getFnsDigit().
* `fact.t.cxx` Unit test and example of usage

* `num.h` implementation of gcd() (greatest common divisor) and lcm() (least common multiple) functions
* `num.t.h` unit tests for num.h

## Combinatorics

* `pascal.h` define class PascalTriangle used for effective calculations of "k choose m" or binominal coeffecient with time complexity O(1). [Wikipedia article about Pascal's triangle](https://en.wikipedia.org/wiki/Pascal%27s_triangle)
* `pascal.t.h` Unit test and example of usage

## Dates

* `dates.h` contains functions for work with dates: leap years, week days etc
* `dates.t.cxx` Unit test and examples of usage

## Sorting

* `sort.h` implementations of:
  + insert sort
  + quick sort (using Lomuto partition scheme)
  + counting sort
  + kth element (quickselect)
  + median of the elements
* `sort.t.cxx` Unit test and examples of usage

## Utilities

* `utils.h` utility functions. `pv()` is print vector as space separated line to an output stream. 
* `utils.t.cxx` Unit test and examples of usage

## Stub

* `stub-vec.cxx` A stub progtam for the task where input is N and vector of N integer elements
* `stub-tn.cxx` A stub progtam for the task where input is T (the number of tests) and then we solve the task for some N (also read from stdin). 