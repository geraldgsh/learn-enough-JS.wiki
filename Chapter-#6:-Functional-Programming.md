### 6.1.1 Exercises
Using map, write a function that takes in the states variable and returns an array of URLs of the form https://example.com/<urlified form>.
```javascript
let states = ["Kansas", "Nebraska", "North Dakota", "South Dakota"];

function functionalUrls(elements) {
  return elements.map(element => urlify(element));
}

function urls(elements) {
	return elements.map(element => "https://example.com/" + urlify(element));
}
console.log(urls(states));

[
  'https://example.com/kansas',
  'https://example.com/nebraska',
  'https://example.com/north-dakota',
  'https://example.com/south-dakota'
]
```

### 6.2.1 Exercises
1. Write two filter functions that return the Dakotas: one using String#includes (Section 2.5) to test for the presence of the string “Dakota” and one using a regex that tests for the length of the split array being 2.
```javascipt
function filterTwo(elements) {
	return elements.filter(element => element.split(/\s+/).length === 2);
}
console.log(filterTwo(states));

function filterDakota(elements) {
	return elements.filter(element => element.split(/\s+/).includes("Dakota"));
}
console.log(filterDakota(states));

[ 'North Dakota', 'South Dakota' ]
[ 'North Dakota', 'South Dakota' ]
```

### 6.3.4 Exercises
1. Using reduce, write a function that returns the product of all the elements in an array. Hint: Where += adds, *= multiplies.
```javascript
let nums = [1,2,3,4,5,6];

function product(elements) {
	return elements.reduce((total, n) => { return total *=n;});
}
console.log(product(nums));

720
```

2. Remove the newlines in the reduce solution from Listing 6.9 to turn it into a single long line. Does it still give the right answer? How long is the resulting line of code?
````javascript

Yes. Very long.

function functionalLengths(elements) {
	return elements.reduce((lengths, element) => { lengths[element] = element.length; return lengths; }, {});
}
console.log(functionalLengths(states));

{ Kansas: 6, Nebraska: 8, 'North Dakota': 12, 'South Dakota': 12 }
```
