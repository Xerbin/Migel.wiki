# conditional statements
to make a program, you'll probably need to check for different things, such as: is variable a equal to b? is the answer given by the user is the expected answer? etc.
to do all of these, we use **conditional statements**
> as mentioned in the introduction, Migel doesn't has a built-in boolean, but you can just use 0 (false) and 1 (true)
## syntax
```Migel
// a single "if" statement
// this statement is always true because of the 1 here
if (1) {
  write("its true!")
// and there's also "else", which is only executed when the "if" fails
} else {
// but since the condition for our "if" here is always true, you shouldn't see this get printed
  write("you see this")
}
```