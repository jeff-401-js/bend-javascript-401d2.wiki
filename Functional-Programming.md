Functional programming, produces abstraction through clever ways of combining functions.

Functions that operate on other functions are called higher-order functions. By operating on functions, they can talk about actions on a whole new level.  Higher-order functions can be used to generalise many algorithms that regular functions can not easily describe.


**forEach** takes an algorithm, and abstract it. The 'gaps' in the algorithm, what to do for each of these elements, are filled by functions which are passed to the algorithm function.


**reduce** combines an array into a single value by repeatedly using a function that combines an element of the array with a base value.

One other generally useful 'fundamental algorithm' related to arrays is called **map**. It goes over an array, applying a function to every element, just like forEach. But instead of discarding the values returned by function, it builds up a new array from these values.