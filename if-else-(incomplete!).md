# conditional statements
to make a program, you'll probably need to check for different things, such as: is variable a equal to b? is the answer given by the user is the expected answer? etc.
to do all of these, we use **conditional statements**
> as mentioned in the introduction, Migel has a built-in boolean, but its recommended you just use 0 (false) and 1 (true)
## syntax
```Migel
// a single "if" statement
// this statement is always true because of the 1 here
if (1) {
  write("its true!")

// and there's also "else", which is only executed when the "if" fails
} else {

// but since the condition for our "if" here is always true, you shouldn't see this get printed
  write("you don't see this")
}

// but when you want to check for something else if the last condition failed, using an "else" with a separate "if" inside of it doesn't looks too good:
// BAD!
if (0) {
  write("oh no!")
} else {
  if (1) {
    write("this is printed")
  }
}
// GOOD!
if (0) {
  // code here
} elif (1) {
  write("looks better!")
}

// this keeps your code clean and readable!
// you can also use "true" and "false" instead of 1 and 0 if you prefer that!
```