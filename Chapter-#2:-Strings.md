### 2.1.1 Exercises
JavaScript supports common special characters such as tabs (\t) and newlines (\n). Show that both of these special characters work with both single- and double-quoted strings. What are their effects?
```sh
alert("Hello World. \n My name is Jennifer. \n What is your name?")

Hello World. 
My name is Jennifer. 
What is your name?

alert('Hello World. \n My name is Jennifer. \n What is your name?')

Hello World. 
My name is Jennifer. 
What is your name?

alert('Hello World. \t My name is Jennifer.')

Hello World. 	 My name is Jennifer.

alert("Hello World. \t My name is Jennifer.")

Hello World. 	 My name is Jennifer.
```

### 2.2.2 Exercises
1. What happens if you use let a second time with the same variable name? What if you use var instead?
```sh
> let firstName = "Peter";
Uncaught SyntaxError: Identifier 'firstName' has already been declared

> var firstName = "Peter";
Uncaught SyntaxError: Identifier 'firstName' has already been declared
```

2. Assign variables city and state to your current city and state of residence. (If residing outside the U.S., substitute appropriate analogues.) Using interpolation, print a string consisting of the city and state separated by a comma and a space, as in “Los Angeles, CA”.
```sh
> let city = "Los Angeles"
undefined
> let state = "CA"
undefined
> city + ", " + state
'Los Angeles, CA'
```

3. Repeat the previous exercise but with the city and state separated by a tab character.
```sh
> console.log(city + "\t" + state)
Los Angeles     CA
```

### 2.3.1 Exercises
1. Define firstName and lastName variables (as in Section 2.2) inside index.html, and output them in the browser console using console.log.
Shows variables in browser console
```sh
Micheal Hartl
```

### 2.4.3 Exercises
1. If x is "foo" and y is "" (the empty string), what is the value of x && y? Verify using the “bang bang” notation that x && y is false in a boolean context. Hint: When applying !! to a compound expression, wrap the whole thing in parentheses.

```sh
> let x = "foo"
undefined
> let y = ""
undefined
> x && y
''

> !!x && !!y
false
```


2. What is x || y? What is it in a boolean context? Rewrite Listing 2.14 to use x || y, ensuring that the result is the same. (Hint: Switch the order of the strings.)

```sh
> x || y
'foo'

> y || x
'foo'
```

### 2.5.1 Exercises
1. Write the JavaScript code to test whether the string “hoNeY BaDGer” includes the string “badger” without regard to case.
```sh
> "hoNeY BaDGer".includes("badger")
false
```

2. What does includes(string, i) do for any integer i? Hint: Counting in JavaScript starts at 0 rather than 1.
```sh
At which position to start the search
```

### 2.6.1 Exercises
1. Use let to define a variable N that’s equal to the length of soliloquy, and show that the code in Mike Vanier’s for loop actually works in JavaScript exactly as written. (In particular, you can sometimes get away with omitting let, though this isn’t a good practice.)
```sh
> let N = 42;
undefined
> for (let i = 0; i < N; i++) {
...   console.log(soliloquy.charAt(i));
... }
T
o

b
e
,

o
r

n
o
t

t
o

b
e
,

t
h
a
t

i
s

t
h
e

q
u
e
s
t
i
o
n
:
undefined
```

2. Show that you can replace the charAt method in Listing 2.18 with a literal bracket notation, like this: soliloquy[i].
```sh
> for (let i = 0; i < N; i++) {
...   console.log(soliloquy[i]);
... }
T
o

b
e
,

o
r

n
o
t

t
o

b
e
,

t
h
a
t

i
s

t
h
e

q
u
e
s
t
i
o
n
:
undefined
> 
```