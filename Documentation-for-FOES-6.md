FOES-6 can be treated as an extension to ES6; that is, you can still run normal ES6 code alongside FOES-6 code. However, the whole point of FOES-6 is to delegate everything into functions -- so ES6 code would be run in an `e()` or eval function in pure FOES-6.
#Input
```
_()
```
Uses Javascript prompt.
#Output
```
$('Hello, world!')
```
Uses Javascript alert.
#Stack
FOES-6 is stack-based, which eliminates the need for variable declarations. The stack is represented by a Javascript array.
##Push to stack
```
p(5)
```
##Get from stack
```
g(5) //equivalent to stack[0]
g(-3) //equivalent to stack[stack.length-3]
g() //equivalent to stack[stack.length-1]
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