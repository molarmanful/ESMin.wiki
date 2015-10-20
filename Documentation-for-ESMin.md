#Input
```
_()
```
Uses Javascript prompt.
#Output
```
$`Hello, world!`
```
Uses Javascript alert. Note that at the end of the program, all items in the stack are printed.
#Stack
FOES-6 is stack-based, which eliminates the need for variable declarations. The stack is represented by a Javascript array.
##Push to stack
```
p(5)
```
##Get from stack
```
g(5) // equivalent to stack[0]
g(-3) // equivalent to stack[stack.length-3]
g() // equivalent to stack[stack.length-1]
```
##Splice from stack
```
s(3)
```
This is basically `stack.splice(index)`, except with only the first argument taken.
##Clear stack
```
c()
```
#Operators
Operators are unchanged from ES6.
