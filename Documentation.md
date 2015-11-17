**NOTE:** You will probably gain more knowledge of 𝔼𝕊𝕄𝕚𝕟 through looking at the interpreter source itself rather than at this documentation.
#Overview
𝔼𝕊𝕄𝕚𝕟 is a hybrid language: it has a stack, but the program can choose whether to use it or not. Even the stack itself is not any stack: it is easily accessible, as you may probably find out through some experimentation with the stack.

There are 2 kinds of output: implicit and explicit.
- Implicit output means that the program does not say what to output; instead, the interpreter automatically does it. The interpreter uses implicit output when no output function is detected. There are 2 kinds of implicit output: stack and non-stack. Non-stack implicit output is used when no push-to-stack function is detected (and the end result of the program is outputted - similar to how `_=>(6,5)` returns 5 in ES6), while stack implicit output is used when a push-to-stack function is detected (and all of the stack items are outputted, joined by newlines).
- Explicit output means that the program specifically says what to output. This is done through the output function (see the Functions/Builtins section). If the output function is detected, then the interpreter does not use implicit output on that program.

#Functions/Built-ins
```
ï- input itself
î- ï[0]
í- ï[1]
ì- ï[2]
ô- output: if param is passed, output param ; otherwise, output stack contents
ℹ- push/return source: if param is passed, output char at index of param ; otherwise output entire source code
Ξ- the stack (an array that can be modified with special operations)
ᵖ- push params to the stack
ᵍ- get from stack at index
ʳ- remove from stack at index
ᶜ- clear stack
ȉ- Infinity
ʉ- undefined
ℇ- Euler's number
ȋ- imaginary unit
ɸ- phi
π- pi
τ- tau
ε- epsilon
```
#Numbers

#Other Syntax Changes
Arranged in `[token]- [directly translates to] - [optional comment]`
Most of these syntaxes are very abusable, meaning that you can take advantage of the way these tokens are translated in your program. Example: `⬯` is normally used to in place of a function with an empty string as a param (ex:`x⬯`), but it can also be used in place of empty strings (ex:`''`) in general.
```
Ⅹ- 10 - 
ℍ- 00 - 
𝕜- 000 - 
𝕄- 000000 - 
𝔾- 000000000 - 
𝕋- 000000000000 - 
ℙ- 000000000000000 - 
𝔼- 000000000000000000 - 
ℤ- 000000000000000000000 - 
𝕐- 000000000000000000000000 -
⊨- true - 
⊭- false - 
ɘ-  - Signals start of decompression block. Use LZString.compress to get compression block, and ɘ[...]# to decompress [...] stuff. (# signals end of decompression block.)
ß- [ß] - Which in turn evaluates to ["toString"]
⬮- () - 
⬯- (``) - 
⇏- (a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z,A,B,C,D,E,F,G,H,I,J,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z)=> - overkill arrow function
↛- =(a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z,A,B,C,D,E,F,G,H,I,J,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z)=> - declarative overkill arrow function
↪- ($,_,ã)=> - $_ arrow function
⤤- =($,_,ã)=> - declarative not-alphanumeric arrow function
⇝- ((a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z,A,B,C,D,E,F,G,H,I,J,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z)=> - parenthetical overkill arrow function
⇀- (($,_,ã)=> - parenthetical $_ arrow function
→- => - plain ol' arrow function
ᶉ- return  - Note the trailing space
”- `) - 
‘- \` - 
’- \`) - 
…- ... - 
⦃- ${ - 
⸩- )) - 
⎞- /) - 
⌿- /g - 
⍀- /ig - 
⟦- [... - 
˖- += - 
⧺- ++ - 
˗- -= - 
‡- -- - 
×- *= - 
÷- /= - 
٪- %= - 
«- << - 
»- >> - 
⫸- >>> - 
˜- ~~ - 
¡- !! - 
≔- == - 
≠- != - 
≤- <= - 
≥- >= - 
⅋- && - 
⋎- || - 
↺- for( - 
ᶀ- 0b - 
ᶍ- 0x -
```