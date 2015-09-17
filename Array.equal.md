Determines whether all of the provided arrays are the same length and contain the same elements in the same order.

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