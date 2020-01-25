### 8.2.2 Exercises
1. By filling in the code in Listing 8.7, add a test for a mixed-case palindrome like “RaceCar”. Is the test suite still green?
```javascript

Turned green.

    it("should return true for a mixed-case palindrome", function() {
      let mixedPalindrome = new Phrase("RaceCar");
      assert(mixedPalindrome.palindrome());
    });

$ npm test

  Phrase
    #palindrome
      ✓ should return false for a non-palindrome
      ✓ should return true for a plain palindrome
      ✓ should return true for a mixed-case palindrome
      - should return true for a palindrome with punctuation

  3 passing (7ms)
  1 pending
```

2. In order to make 100% sure that the tests are testing what we think they’re testing, it’s a good practice to get to a failing state (red) by intentionally breaking the tests. Change the application code to break each of the existing tests in turn, and then confirm that they are green again once the original code has been restored. An example of code that breaks the test in the previous exercise (but not the other tests) appears in Listing 8.8. (One advantage of writing the tests first is that this red–green cycle happens automatically.)
```javascrript
$ npm test


    #palindrome
      ✓ should return false for a non-palindrome
      1) should return true for a plain palindrome
      2) should return true for a mixed-case palindrome
      - should return true for a palindrome with punctuation

  1 passing (21ms)
  1 pending
  2 failing

  1) Phrase
       #palindrome
         should return true for a plain palindrome:

      AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:

  assert(plainPalindrome.palindrome())

      + expected - actual

      -false
      +true
      
      at Context.<anonymous> (test/test.js:15:7)
      at processImmediate (internal/timers.js:456:21)

  2) Phrase
       #palindrome
         should return true for a mixed-case palindrome:

      AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:

  assert(mixedPalindrome.palindrome())

      + expected - actual

      -false
      +true
      
      at Context.<anonymous> (test/test.js:19:7)
      at processImmediate (internal/timers.js:456:21)

npm ERR! Test failed.  See above for more details
```

### 8.3.1 Exercises
1. What is the error message when using the direct === assertion shown in Listing 8.11? Why is this less useful than the message in Listing 8.16?
```sh
AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:
```

Its the same?

2. What happens if you reverse the actual and expected values (Listing 8.12) in Listing 8.16? Why is the resulting error message confusing?
```sh
Because actual and expected answer have been flipped.
```

### 8.4.1 Exercises
1. By require-ing the palindrome module in a Node REPL, verify by hand that the Phrase#palindrome code can successfully detect palindromes of the form “Madam, I’m Adam.” (You may have to quit and restart the REPL to refresh all relevant object definitions.) Hint: Use the same require command as in the second line of Listing 8.3 but with ./ in place of ../.
```javascript
```

### 8.5.2 Exercises
1. Eliminate the || [] part of Listing 8.25 and confirm that the tests are still green. This is a problem, because in fact the application code is now broken. Add the test shown in Listing 8.27 to catch the error and confirm that it’s red, then restore || [] to get the suite back to green.
```javascript
  this.letters = function letters() {
    return (this.content.match(/[a-z]/gi) || []).join("");
  }
GREEN!

  this.letters = function letters() {
    return (this.content.match(/[a-z]/gi)).join("");
  }
READ!

    it("should return the empty string on no match", function() {
      let noLetters = new Phrase("1234.56");
      assert.strictEqual(noLetters.letters(), "");
    });
GREEN!
```


2. Reintroduce the lettersRegEx variable from Listing 8.21 (now with the added g flag from Listing 8.25) and apply it to the functional version of the letters method by filling in the code shown in Listing 8.28. Does the test suite still pass?
```javascript
  this.letters = function letters() {
    const letterRegex = /[a-z]/gi;
    return (this.content.match(letterRegex) || []).join("");
  }

YES!
```
