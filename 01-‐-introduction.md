# Migel is a programming language designed to be **simple**, **clear**, and **JS-compatible**

# quick syntax overview
```Migel
// this is a single-line comment, there isn't currently a multi-line comment
{
// this is a block. its usually used with things like statements (if/else) and functions
}
// semicolons are optional:
a = "works!"
b = "works too!";
// this is a string, again, not usually used alone, but in variables or I/O
string = "hello!"
// and these are pretty self-explanatory 
integer = 10
float = 10.10
// booleans are handled in JS and in here,
// even though there are true and false definitions in the built-in js file, its recommended to just use 0/1
boolean = 1
```
and thats it for the basic syntax!

# Notes

I mentioned a note about npm package and JS file usage -- as mentioned, Migel currently doesn't supports obj.prop relations, and it isn't one of the goals currently, so you might need to make some bindings in JS in some cases; even though I try my best to provide support for useful and common libs, though it can take time
