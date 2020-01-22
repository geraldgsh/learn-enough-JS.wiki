### 3.1.1 Exercises

1. Assign a to the result of splitting the string “A man, a plan, a canal, Panama” on comma-space. How many elements does the resulting array have?
```javascipt
> let a = "A man, a plan, a canal, Panama".split(", ");
undefined
> a
[ 'A man', 'a plan', 'a canal', 'Panama' ]

4 elements
```

2. Can you guess the method to reverse a in place? (Google around if necessary.)
```javascript
> a.reverse()
[ 'Panama', 'a canal', 'a plan', 'A man' ]
```

### 3.2.1 Exercises
1. Write a for loop to print out the characters obtained from splitting “honey badger” on the empty string.
```javascript
> for (let i = 0; i < animal.length; i++) {
...   ele = animal.split("");
...   console.log(ele[i])
... }
h
o
n
e
y

b
a
d
g
e
r
```

2. See if you can guess the value of undefined in a boolean context. Use !! to confirm.
```javascript
> for (let i = 0; i < animal.length; i++) {
...   ele = animal.split("");
...   console.log(!!ele[i])
... }
true
true
true
true
true
true
true
true
true
true
true
true
undefined
>
```

### 3.3.1 Exercises
`. Define an array with the numbers 1 through 10. Use slicing and length to select the third element through the third-to-last. Accomplish the same task using a negative index.
```javascript
> [1,2,3,4,5,6,7,8,9,10].slice(-7)
[
  4, 5,  6, 7,
  8, 9, 10
]
```

2. Show that strings also support the slice method by selecting just bat from the string "ant bat cat". (You might have to experiment a little to get the indices just right.)
```javascript
> "ant bat cat".slice(4,7)
'bat'
````

### 3.4.4 Exercises
1. The split and join methods are almost inverse operations, but not quite. In particular, confirm using == (not ===) that a.join(" ").split(" ") in Listing 3.2 is not the same as a. Why not?
```javascript
>  a = ["ant", "bat", "cat", 42];
[ 'ant', 'bat', 'cat', 42 ]
> a.join();
'ant,bat,cat,42'
> a.join(", ");
'ant, bat, cat, 42'
> a.join(" -- ");
'ant -- bat -- cat -- 42'
> a.join("");
'antbatcat42'
> a.join(" ").split(" ")
[ 'ant', 'bat', 'cat', '42' ]
```

2. Using the array documentation, figure out how to push onto or pop off the front of an array. Hint: The names aren’t intuitive at all, so you might have to work a bit.
```javscript
> a.shift()
'ant'
> a
[ 'bat', 'cat', 42 ]
```

### 3.5.1 Exercises
1. Show that the identifier i is undefined both before and after a for loop executes. (You might have to exit and re-enter the Node console.)
```javascript
> i
Thrown:
ReferenceError: i is not defined
> for (let i = 0; i < a.length; i++) {
...   console.log(a[i]);
... }
ant
bat
cat
42
undefined
> i
Thrown:
ReferenceError: i is not defined
```

2. Define an accumulator variable total and combine it with a loop to add all the elements of Listing 3.4. You can use the code in Listing 3.5 to get started (just replace the comment with the proper code). How does the value of total compare to a.join("")?
```javascript
> for (let i = 0; i < a.length; i++) {
...   // set total equal to the running total plus the current element
...   total++;
...   console.log(total);
... }
1
2
3
4
```