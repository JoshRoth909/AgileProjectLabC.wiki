# Are you playing Banjo? 

Create a function which answers the question "Are you playing banjo?".
If your name starts with the letter "R" or lower case "r", you are playing banjo!

The function takes a name as its only argument, and returns one of the following strings:

```
name + " plays banjo" 
name + " does not play banjo"
```
Names given are always valid strings.

# Test Plan
- when given an empty string, expect: " does not play banjo"
- when given a string of a space, expect: "  does not play banjo"
- when given a string starting with a number, expect:  " /*number*/ does not play banjo"
- when given a string starting with a symbol, expect:  "/*symbol*/ does not play banjo"
- when given a string starting with a letter other than r or R, expect: name + " does not play banjo" 
- when given a string starting with a r, expect: name + " does not play banjo"
- when given a string starting with a R, expect: name + " does not play banjo"
