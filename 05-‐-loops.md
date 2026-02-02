# Loops
loops in programming are a way to do one thing multiple times, without adding extra code. in Migel we have "loop" and "while", which you can use based on your needs
# syntax
```Migel
// loop has one argument, which can either be an integer variable, or just a literal number
loop(3) {
  write("this is printed 3 times")
}

// or
x = 2
loop(x) {
  write("this is printed 2 times")
}

// loop has a feature, where you can get the current index. like this:
loop(5) {
  write(index)
}

// the variable "index" here starts from zero, which means the output is:
// 0
// 1
// 2
// 3
// 4
// and ends at 4 which I don't think needs explaining here

// if you want to end a loop if a condition is met, you need to use while
x = 1
y = 0
while(x) {
  if (y == 5) {
    x = 0
  } else {
    y = y + 1
    write("not 5!")
  }
}
// this while loop prints the text while the variable 'y' isn't 5

// you can also make an infinite while loop like this:
while(1) {
  write("this gets printed until you exit the program")
} 
// this is really useful for something like a REPL loop
// where you need continues input 
```