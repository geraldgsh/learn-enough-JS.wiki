### 10.2.1 Exercises
1. It’s often useful to have a separate variable with a list of the items you’re selecting for (in this case, palindromes). Using the filter method discussed in Section 6.2, create a palindromes variable with an array of palindromes, as shown in Listing 10.3. Is the output the same as the output of Listing 10.2?
```javscript

let request = require("request");
let Phrase = require("ggoh-palindrome");
let url = 'https://cdn.learnenough.com/phrases.txt'

request(url, function(error, response, body) {
  let lines = body.split("\n");
  let palindromes = lines.filter(line => line.split(/\s+/).length === 1);

  palindromes.forEach(function(palindrome) {
    console.log("palindrome detected:", palindrome);
  });
});

palindrome detected: deified
palindrome detected: level
palindrome detected: racecar
palindrome detected: radar
palindrome detected:
```

### 10.3.1 Exercises
1. By moving the file or changing your system’s configuration, add the wikp script to your environment’s PATH. (You may find the steps in Learn Enough Text Editor to Be Dangerous helpful.) Confirm that you can run wikp without prepending ./ to the command name.
```javascript
```

2. What happens if you run wikp with no argument? Add code to your script to detect the absence of a command-line argument and output an appropriate usage statement. Hint: After printing out the usage statement, you will have to exit, which you can learn how to do with the search node how to exit script.
```javascript
Error: undefined is not a valid uri or options object.
```

3. The “pipe to pbcopy” trick mentioned in the text works only on macOS, but any Unix-compatible system can redirect the output to a file. What’s the command to redirect the output of wikp to a file called article.txt? (You could then open this file, select all, and copy the contents, which has the same basic result as piping to pbcopy.)
```javascript
./wikp https://en.wikipedia.org/wiki/JavaScript  >> sonnet_1.txt
```