Copies the [own, enumerable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Enumerability_and_ownership_of_properties) properties and their values from one or more objects into a new object.

## Syntax
    Object.copy([object1[, ...][, objectN]])

### Parameters
**objectN** - The objects whose properties will be copied. If two or more of the provided objects share a property name, the value from the object that is provided **last** will be used. [Primitives](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Primitive_values) are ignored, as they have no properties.

### Returns
A new object that has the own, enumerable properties and corresponding values copied from the provided objects.

### Example
    Object.copy({asdf: 'zxcv', qwerty: 'aoeu'}, false, null, 5, undefined, {qwerty: 'htns'})
    //returns {asdf: 'zxcv', qwerty: 'htns'}