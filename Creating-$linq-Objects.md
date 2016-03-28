# Constructing $linq objects
There are a couple of ways to create a linq object from an array:
```javascript
var arr = [1, 2, 3, 4, 5];

var col1 = linq.from(arr);  // using 'from' method
var col2 = $linq(arr);      // using $linq shortcut
var col3 = new linq(arr);   // using constructor
```
Using the constructor to create a $linq object is sometimes useful because the constructor has a second parameter that indicates whether or not to make an internal copy of the array (with the default of making a copy).  Using the linq.from() and $linq() methods to create a linq object always makes an internal copy of the array.
```javascript
var arr = [1, 2, 3, 4, 5];

var col = new linq(arr, false);  // don't make an internal copy of the array

// result1.length is '2'
var result1 = col.where("x => x > 3").toArray();

arr.push(6);
arr.push(7);

// result2.length is '4'
var result2 = col.where("x => x > 3").toArray();
```
In addition to an array, the $linq() and linq.from() methods will accept:

Parameter Value | linq Object Result
--------------- | ------------------
null | an empty linq object
a jQuery object | a linq object containing the same elements that the jQuery object enumerates
another linq object | a copy of the given linq object
any other object | a linq object containing the parameter value as a single object

```javascript
// arr1 = []
var arr1 = $linq(null).toArray();  // also, $linq().toArray()

// using jQuery--arr2 contains all of the "links" on the page
var temp1 = $('a');
var arr2 = $linq(temp1).toArray();

// arr3 = [1, 2, 3]
var temp2 = linq.from([1, 2, 3]);
var arr3 = $linq(temp2).toArray();

// arr4 = [{text: "testing"}]
var temp3 = {text: "testing"};
var arr4 = $linq(temp3).toArray();
```
## linq.range()
The linq.range() method creates a linq object that contains a range of integer values.
```javascript
// arr == [1, 2, 3, 4, 5]
var arr = linq.range(1, 5).toArray();
```
The linq.range() method has an optional third parameter that indicates the amount by which to increment each value in the range.
```javascript
// arr == [1, 4, 7, 10]
var arr = linq.range(1, 10, 3).toArray();
```
## linq.repeat()
The linq.repeat() method creates a linq object that contains an object repeated a given number of times.
```javascript
// arr == ["test", "test", "test", "test"]
var arr = linq.repeat("test", 4).toArray();
```
## linq.matches()
The linq.matches method creates a linq object that contains the results of a regular expression match.  This method can be passed the regular expression pattern as either a string or a RegExp object.  While specific RegExp flags can be passed to the linq.matches method, the "g" flag is implied.
```javascript
var text = "This is a test";
var pattern1 = "\\w+";
var pattern2 = /\w+/;

// arr1 and arr2 will both equal ['This', 'is', 'a', 'test']
var arr1 = linq.matches(text, pattern1).toArray();
var arr2 = linq.matches(text, pattern2).toArray();
```

## linq.properties()
The linq.properties method creates a linq object that contains the properties of an object (represented in the resultant collection as "key-value" pairs).  This method can be passed two optional parameters that specify the names of the "key" property and the "value" property in the resultant collection.

```javascript
var obj = { id: 100, name: 'John', locationCode: 'UT1002' };

// col1 = [{key: 'id', value: 100}, {key: 'name', value: 'John'}, {key: 'locationCode', value: 'UT1002'}]
var col1 = linq.properties(obj).toArray();

// col2 = [{n: 'id', v: 100}, {n: 'name', v: 'John'}, {n: 'locationCode', v: 'UT1002'}]
var col2 = linq.properties(obj, 'n', 'v').toArray();
```