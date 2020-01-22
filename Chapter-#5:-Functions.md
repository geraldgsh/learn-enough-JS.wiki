### 5.1.3 Exercises
1. Using function, define a square function that returns the square of a number. Do the same with an analogous altSquare function using the fat arrow notation.
```javascript
> let altSquare = (num) => {
...   return num**2;
... }
undefined
> altSquare(2);
4
```

### 5.2.1 Exercises
1. What happens if the src line in Listing 5.5 comes after the main script? What is the error in the console?
```sh
in web console;

ReferenceError: dayName is not defined
```

2. Let’s replace the interpolated string in Listing 5.4 with a greeting function in day.js. Fill in the code in Listing 5.6 to get Listing 5.7 to work.
```sh
Popup alert: Hello, world! Happy Thursday!
```

### 5.4.1 Exercises
1. Rewrite the forEach loop in Listing 5.13 using the fat arrow notation from Section 5.1.2.
```javascript
let soliloquy = "To be, or not to be, that is the question:";
Array.from(soliloquy).forEach((character) => {
  console.log(character);
});

let animal = "honey badger"
Array.from(animal).forEach((pet) => {
	console.log(pet);
});
```

2. We saw in Listing 5.1 how to define a number comparison function that let us sort JavaScript arrays numerically. There we used return values of 1, -1, and 0, but it turns out sort only cares about the sign of the comparison, so 17 is the same as 1, -42 is the same as -1, etc. For numbers a and b, the value a - b has the right sign, so show that the code in Listing 5.17, which uses an anonymous function, correctly sorts the array.
```javascript
> let a = [8, 17, 42, 99];
undefined
> a.sort((a, b) => { return a - b; });
[ 8, 17, 42, 99 ]
```

3. Write a forEach loop to print the values of the previous exercise.
````javascript
a.sort(function(a, b) { return a - b; }).forEach((a, b) => {
  console.log(a)
})
8
17
42
99
undefined
```