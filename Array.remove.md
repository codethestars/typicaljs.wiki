**[[Array|Array]].remove** removes from the specified array the first occurrence of the specified element. The original array is modified in the process.

## Syntax
    Array.remove(array, element)

### Parameters
**array** - The array from which the specified element will be removed. Elements are compared using [strict equality](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness#Strict_equality_using).

**element** - The element to remove from the array.

### Returns
True if the element was removed from the array, false otherwise.

### Examples
    Array.remove([1, '2', {}], '2'); //returns true
    Array.remove([1, '2', {}], 2); //returns false
    Array.remove([1, '2', {}], {}); //returns false