### 9.1.1 Exercises
1. By following the steps from Section 1.2.1, deploy the palindrome detector to production. It might be necessary to add a file to tell GitHub Pages to treat the site as ordinary HTML instead of using the Jekyll static site builder (which causes errors when processing Node modules), as shown in Listing 9.5. (Some readers have reported that it currently works without this step.) Does the code work on the live site?
```sh
$ touch .nojekyll
$ git add -A
$ git commit -m "Prevent Jekyll build"
```

### 9.2.1 Exercises
The most common way to handle a button is to put it in an HTML form (discussed futher in Section 9.4). Confirm using the code in Listing 9.10 and Listing 9.11 that it’s possible to combine a form, a button, and a listener on the submit event to achieve the same behavior as a plain button. (Don’t forget to re-run browserify to update bundle.js.)
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Palindrome Tester</title>
    <meta charset="utf-8">
    <script src="bundle.js"></script>
  </head>
  <body>
    <h1>Palindrome Tester</h1>

    <form id="palindromeTester">
      <button type="submit">Is it a palindrome?</button>
    </form>

  </body>
</html>
```

```javascript
let Phrase = require("<username>-palindrome");

function palindromeTester() {
  let string = prompt("Please enter a string for palindrome testing:");
  let phrase = new Phrase(string);

  if (phrase.palindrome()) {
    alert(`"${phrase.content}" is a palindrome!`);
  } else {
    alert(`"${phrase.content}" is not a palindrome.`)
  }
}

document.addEventListener("DOMContentLoaded", function() {
  let form = document.querySelector("#palindromeTester");
  form.addEventListener("submit", function() {
    palindromeTester();
  });
});
```

### 9.3.1 Exercises
In order to make the result in Figure 9.12 easier to read, make the palindrome itself bold using the strong tag, as in “ ‘SATOR AREPO TENET OPERA ROTAS’ is a palindrome!”
```html
<h2>Result</h2>
<strong><p id="palindromeResult"></p></strong>
```

### 9.4.1 Exercises
1. Confirm by submitting an empty form that an empty string is currently considered to be a palindrome (Figure 9.16). This is true in a vacuous sense, but it’s probably not the behavior we want.
```sh
"" is a palindrome!
```

2. To fix this issue, follow the procedure outlined in Box 8.2 and write a red test asserting that the empty string is not a palindrome (Listing 9.16), then confirm that the application code in Listing 9.17 gets the test green.
````javascript
~/palindrome/test/test.js
let assert = require("assert");
let Phrase = require("../index.js");

describe("Phrase", function() {

  describe("#palindrome", function() {
    .
    .
    .
    it("should return false for an empty string", function() {
      let emptyPhrase = new Phrase("");
      assert(FILL_IN);
    });
  }
}
```
```javascript
~/palindrome/index.js
module.exports = Phrase;

// Adds `reverse` to all strings.
String.prototype.reverse = function() {
  return Array.from(this).reverse().join("");
}

function Phrase(content) {
  this.content = content;
  .
  .
  .
  // Returns true if the phrase is a palindrome, false otherwise.
  this.palindrome = function palindrome() {
    if (this.processedContent()) {
      return this.processedContent() === this.processedContent().reverse();
    } else {
      return false;
    }
  }
}
```

3. Bump the version number using the guidelines in Box 8.1, publish your new module as in Section 8.5.1, and then update it using the npm update command (Listing 9.18). Does your application now correctly identify "" as not being a palindrome (Figure 9.17)? (Hint: Don’t forget to rerun Listing 9.2.)
```sh
$ npm update ggoh-palindrome
```