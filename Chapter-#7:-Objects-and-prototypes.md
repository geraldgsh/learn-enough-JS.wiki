### 7.1.1 Exercises
By filling in the code in Listing 7.3, add a louder method to the Phrase object that returns a LOUDER (all-caps) version of the content. Confirm in the REPL that the result appears as in Listing 7.4.
```javascript
> .load palindrome.js

// Reverses a string.
function reverse(string) {
  return Array.from(string).reverse().join("");
}

// Defines a Phrase object.
function Phrase(content) {
  this.content = content;

  // Makes the phrase LOUDER.
  this.louder = function() {
  	return this.content.toUpperCase();
  }

  // Returns true if the phrase is a palindrome, false otherwise.
  this.palindrome = function palindrome() {
    let processedContent = this.content.toLowerCase();
    return processedContent === reverse(processedContent);
  }
}

undefined
> let p = new Phrase("yo adrian!");
undefined
> p.louder();
'YO ADRIAN!'
```

### 7.2.1 Exercises
1. After filling in the code in Listing 7.10, both Phrase and TranslatedPhrase have explicit calls to the toLowerCase method. Eliminate this duplication by filling in Listing 7.12 to define an appropriate processor method that returns the lower-case version of the content.
```javascript

> .load palindrome.js

// Reverses a string.
function reverse(string) {
  return Array.from(string).reverse().join("");
}

// Defines a Phrase object.
function Phrase(content) {
  this.content = content;

  this.processor = function(string) {  	
  	return this.content.toLowerCase();
  }

  this.processedContent = function processedContent() {
    return this.processor(this.content);
  }

  // Makes the phrase LOUDER.
  this.louder = function() {
  	return this.content.toUpperCase();
  }

  // Returns true if the phrase is a palindrome, false otherwise.
  this.palindrome = function palindrome() {
    return this.processedContent() === reverse(this.processedContent());
  }
}

// Defines a TranslatedPhrase object.
function TranslatedPhrase(content, translation) {
  this.content = content;
  this.translation = translation;

  // Returns translation processed for palindrome testing.
  this.processedContent = function processedContent() {
    return this.processor(this.translation);
  }
}

TranslatedPhrase.prototype = new Phrase();

> frase = new TranslatedPhrase("recognize", "reconocer");
Phrase {
  content: 'recognize',
  translation: 'reconocer',
  processedContent: [Function: processedContent]
}
> frase.palindrome();
false

```

### 7.3.1 Exercises
1. Add a blank method to the String object prototype that returns true if the string is empty or consists solely of whitespace (spaces, tabs, or newlines). Hint: Use a regular expression (Section 4.3.2). You will need the regex syntax for the start and end of a string (Figure 7.6).
```javascript
String.prototype.blank = function() {
  if (Array.from(this) == /\^s+^/)
    return true;
}
```

2. Using whichever method you prefer (direct indexing or slicing), add a last method to the Array object prototype that returns the last element of an array. Hint: Refer to Section 3.3.
```javascript
String.prototype.last = function() {
  return Array.from(this).slice(-1);
}
```
