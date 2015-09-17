**[[Array|Array]].equal** determines whether all of the provided arrays are the same length and contain the same elements in the same order. Two elements are considered to be the same if they are [strictly equal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness).

## Syntax
    Array.equal([array1[, ...][, arrayN]])

### Parameters
**arrayN** - The arrays whose contents will be compared.

### Returns
True if all of the provided arrays are the same length and contain the same elements in the same order, false otherwise.

### Examples
    Array.equal([1, 2], [1, 2], [1, 2]); //returns true
    Array.equal([1, 2], [1, 2, 3]); //returns false
    Array.equal([1, 2], [2, 1]); //returns false
    Array.equal([{}], [{}]); //returns false