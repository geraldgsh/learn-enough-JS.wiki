### 4.1.3 Exercises
1. See if you can guess the return value of String(Number('1.24e6')). Confirm using the Node REPL.
```javascript
> String(Number('1.24e6'))
'1240000'
```

2. Like most programming languages, JavaScript lacks support for imaginary numbers, i.e., numbers that are a real multiple of the imaginary unit i (satisfying the equation i2=−1, sometimes written as i=−1−−−√). What is the JavaScript value of the square root of −1? By guessing or Googling, figure out what this value stands for. What is its boolean value?
```javascript
> Math.sqrt(-1)
NaN

> !!Math.sqrt(-1)
false
```

### 4.2.1 Exercises
1. Create a new Date object by passing it a string for your birthday (including year). JavaScript supports a number of different formats, so it will probably work with whichever date format you prefer. Pretty cool, no?
```javscript
> let dob = new Date("3 November 1991 08:00");
undefined
```

2. How many seconds after the Moon landing were you born? (Or maybe you were even born before the Moon landing—in which case, lucky you! I hope you got to watch it on TV.)
```javscript
> dob - moonLanding
703336320000
```

### 4.3.3 Exercises
1. Write a regex that matches the extended-format ZIP code consisting of five digits, a hyphen, and a four-digit extension (such as 10118-0110). Confirm that it works using String#match and caption in Figure 4.8.9


2. Write a regex that splits only on newlines. Such regexes are useful for splitting a block of text into separate lines. In particular, test your regex by pasting the poem in Listing 4.2 into the console and using sonnet.split(/your regex/). What is the length of the resulting array?
```javascript
> const sonnet = `Let me not to the marriage of true minds
... Admit impediments. Love is not love
... Which alters when it alteration finds,
... Or bends with the remover to remove.
... O no, it is an ever-fixed mark
... That looks on tempests and is never shaken;
... It is the star to every wand'ring bark,
... Whose worth's unknown, although his height be taken.
... Love's not time's fool, though rosy lips and cheeks
... Within his bending sickle's compass come:
... Love alters not with his brief hours and weeks,
... But bears it out even to the edge of doom.
...   If this be error and upon me proved,
...   I never writ, nor no man ever loved.`;
undefined
> sonnet.split(/\n/)
[
  'Let me not to the marriage of true minds',
  'Admit impediments. Love is not love',
  'Which alters when it alteration finds,',
  'Or bends with the remover to remove.',
  'O no, it is an ever-fixed mark',
  'That looks on tempests and is never shaken;',
  "It is the star to every wand'ring bark,",
  "Whose worth's unknown, although his height be taken.",
  "Love's not time's fool, though rosy lips and cheeks",
  "Within his bending sickle's compass come:",
  'Love alters not with his brief hours and weeks,',
  'But bears it out even to the edge of doom.',
  '  If this be error and upon me proved,',
  '  I never writ, nor no man ever loved.'
]
> 
```

### 4.4.1 Exercises
1. Show that new Object() also works to create a new empty object. What happens if you give the object constructor an argument equal to the output of Listing 4.3?
```javascript
> let obj = new Object()
undefined
> obj.first = 'foo';
'foo'
> obj.second = 'bar';
'bar'
> obj
{ first: 'foo', second: 'bar' }
```

### 4.5.2 Exercises
1. Extend the regex used in Listing 4.6 to include an apostrophe, so it matches, e.g., “wand’ring”. Hint: Combine the first reference regex at regex101 (Figure 4.11) with \w, an apostrophe, and the plus operator +.
```javascript
{ "d'": 1, "h'": 1, "e'": 3 }
```

2. Rewrite Listing 4.6 using Map (Section 6.1) instead of native JavaScript objects.
```javascript
// Unique words
let uniques = new Map();
// All words in the text
let words = sonnet.match(/\w'+/g);

// Iterate through `words` and build up an associative array of unique words.
for (let i = 0; i < words.length; i++) {
  let word = words[i];
  uniques.set(word, 0);
  let currentValue = uniques.get(word)
  uniques.set(word, currentValue + 1);
  // if (uniques[word]) {
  //   uniques[word] += 1;
  // } else {
  //   uniques[word] = 1;
  // }
}

console.log(uniques)

Map { "d'" => 1, "h'" => 1, "e'" => 1 }
```