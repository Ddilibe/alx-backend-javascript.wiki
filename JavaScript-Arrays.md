# JavaScript Arrays

### What are arrays?
A javascript object called an array allows you to store a collection of several objects under a single name and provides members for performing standard array operations.

### Characteristics of arrays
1. Arrays can be resized and hold a variety of data kinds.
2. Arrays do not constitute associative arrays.
3. Arrays have a zero index
4. Shallow copies are produced by array-copy operations.

```javascript
const test_array = new Array('Pawpaw', 'Mango', 'Apple', 'Pear', 'Coconut')
```
### Array Properties

1. Array.prototype.length: The length attribute is used to calculate the array's length, or the total number of entries. Additionally, it can be used to lengthen and shorten the array.
2. get_Array\[@@species\]: Returnd the array constructor

3. Array.prototype\[@@unscopables\]:Contains property names for statement binding and that were not part of the ECMAScript standard before the ES 2015 edition.
```javascript
// Display the length of the array test_array
console.log(test_array.length) // 4

// Assigning a positive intger value either increases or decreases the length of the array
test_array.length = 6
console.log(test_array.length)
// 6
```
### Array Methods
- Array.from(): Creates a new instance of an Array from an object that resembles an array or an iterable object.

- If the argument is an array, the function  Array.isArray() returns true; otherwise, it returns false.

- Array.of(): No of the quantity or nature of the parameters, this function creates a new instance of the Array class with a variable number of arguments.

- Array.prototype.at(): Returns the array element corresponding to the specified index. accepts negative integers that start counting at zero and go backward.

- The function Array.prototype.concat() creates a new array by joining the calling array with additional array(s) and/or values (s).

- Array.prototype.copyWithin() copies an array's items one after the other.

- The function Array.prototype.entries() creates a new object of type array iterator with the key/value pairs for each index in the array.

- Every element in the calling array must satisfy the testing function for the Array.prototype.every() function to return true.

- The function Array.prototype.fill() applies a static value to each element of an array from start to end.

- Returns a new array of all elements from the calling array for which the supplied filtering function returns true.

- Array.prototype.find(): Returns undefined if an appropriate element cannot be found, or the value of the first element in the array that meets the testing function specified.

- Array.prototype.findIndex(): Returns -1 if no suitable element could be identified, or the index of the first element in the array that satisfies the testing method specified.

- Array.prototype.findLast(): Returns undefined if no suitable element could be identified, or the value of the last element in the array that fulfills the testing method specified.

- Array.prototype.findLastIndex(): Returns -1 if no suitable element could be identified, or the index of the last element in the array that satisfies the testing method specified.

- Array.prototype.flat(): Returns a new array with all entries from sub-arrays up to the specified depth concatenated into it.

- Array.prototype.flatMap(): Returns a new array created by running a callback function on each member of the calling array, flattening the result by one level, and then returning the new array.

- The forEach() method of an array prototype calls a function for each element in the calling array.

- Group.Array.prototype () Test method that groups the array's elements into an object in accordance with the strings it has returned.

- The prototype group to map in array () Array elements are grouped into a Map in an experimental manner based on the results of a test function.

- Array.prototype.includes(): Checks to see if the calling array has a value and returns true or false depending on the result.

- Array.prototype.indexOf(): Returns the first (least) index in the caller array where a provided element can be found.

- Array.prototype.join(): Concatenates all array elements into a single string.

- Array.prototype.keys(): Returns a new iterator of an array that contains the keys for each index in the array that was called.

- Array.prototype.lastIndexOf(): Returns the last (largest) index in the calling array at which a specific element can be located, or -1 if none can be found.

- Array.prototype.map(): This function returns a new array that contains the outcomes of performing a function on each element in the calling array.

- Array.prototype.pop(): Returns the element that was removed from an array's last element.

- Array.prototype.push(): Increases the length of an array by adding one or more members to its end.

- Array.prototype.reduce(): Reduces an array to a single value by calling a user-supplied "reducer" callback function on each element (from left to right).
- Array.prototype.reduceRight(): Reduces each element of the array (from right to left) to a single value by using a user-supplied "reducer" callback function.

- Reverses the order of the elements of an array in situ using the Array.prototype.reverse() method. (Last becomes first, first becomes the last.)

- Array.prototype.shift(): Returns the element that was removed from an array after the first element was removed.

- Slices a portion of the caller array from the prototype array and returns a new array.

- Array.prototype.some(): Returns true if the calling array contains at least one member that meets the testing function.

- Array.prototype.sort(): Returns the array after sorting the array's items in situ.

- Adding and/or removing members from an array using Array.prototype.splice().

- Array.prototype.toLocaleString(): Produces a localized string that encapsulates the components of the array being called as well as the array itself. replaces the call to Object.prototype.toLocaleString().

- Array.prototype.toString(): Produces a string that contains the items of the array being called. replaces the call to Object.prototype.toString().

– Array.prototype.unshift(): Increases the number of elements at the front of an array and returns the array's new length.

- The function Array.prototype.values() returns a new object that is an array iterator and contains the values for each index in the array.

- By default, the values() method has an alias of the form Array.prototype[@@iterator]().
``` javascript
// Testing some of the mentioned methods
// Using Test Array declared at the begining of the article

test_array.at(2) //Apple
test_array.concat(["Guava", "Watermelon"]) // Returns the shallow copy of the new array
test_array.forEach((value) => {console.log(value)})
// Prints out Everyvalue

```

#### To Deep Copy an array
```javascript
const sam2 = JSON.parse(JSON.stringify(sam))
```
### Note

The difference between static and instance methods is that the latter must be called from an array instance while the former can be called without one.
