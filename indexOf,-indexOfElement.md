# indexOf()

The *indexOf* linq operator returns the zero-based index of the first element that satisfies the predicate.  The *indexOf* operator returns the value *-1* if none of the elements satisfy the predicate.

```javascript
var arr1 = ["First", "Second", "Third", "Fourth"];

var arr2 = [{name: "Alesia", favoriteColor: "yellow"},
    {name: "Tim", favoriteColor: "red"},
    {name: "Zachary", favoriteColor: "blue"},
    {name: "Lily", favoriteColor: "blue"}];
    
// val1 = 1
var val1 = $linq(arr1).indexOf("x => x[0] == 'S'");

// val2 = 2
var val2 = $linq(arr2).indexOf("x => x.favoriteColor == 'blue'");
```

# indexOfElement()

The *indexOfElement* linq operator returns the zero-based index of the first element that is equal (according to the *===* operator) to the "item" parameter.  The *indexOfElement* operator can also take a "comparer" function that is used to determine equality between the elements of the collection and the "item" parameter.

```javascript
var arr1 = [99, 121, 771, 889, 1024];
var arr2 = ["YELLOW", "RED", "BLUE", "BLUE"];

// val1 = 3
var val1 = $linq(arr1).indexOfElement(889);

// val2 = 2
var val2 = $linq(arr2).indexOfElement("blue", "(x, y) => x.toLowerCase() == y.toLowerCase()");
```