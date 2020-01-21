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