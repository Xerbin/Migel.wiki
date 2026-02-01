# Migel is a programming language designed to be **simple**, **clear**, and **JS-compatible**

## What is Migel?

Migel is a tiny language that *tries* to be a simple JS alternative for people who want simplicity without sacrificing compatibility 

## How Does It Work?

No compiler or interpreter. Just *transpilation*

Your Migel code gets translated into (sometimes messy) JavaScript, which then runs mainly on node.js

---

## Features

**Dynamic typing**

**JS-style syntax**

**Super simple names**

**No obj.prop relations**

**Built-in stdlib ("charcoal")**  

**JS/npm access** — `I mentioned a note about this part -- as mentioned above, Migel currently doesn't supports obj.prop relations, and it isn't one of the goals currently, so you might need to make some bindings in JS in some cases; even though I try my best to provide support for useful and common libs, though it can take time`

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
// booleans are handled in JS and in here, you can just use 0/1
boolean = 1
```
and thats it for the basic syntax!