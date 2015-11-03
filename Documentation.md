**NOTE:** You will probably gain more knowledge of 𝔼𝕊𝕄𝕚𝕟 through looking at the interpreter source rather than at this documentation.
#Ξ
𝔼𝕊𝕄𝕚𝕟 has a stack, but is not entirely built around it (unlike CJam or most other stack-based languages). Enter Ξ, a glorified Javascript array. It can be used as an alternative to variable declaration, and input representations are stored as the first 2 items in Ξ. In addition, several functions push to Ξ. If an output function is not found, then Ξ is automatically outputted at the end of the program.
#I/O
```
ï //this is a variable with the input
ô //this is the output function
```
#Reading the Source Code
```
ℹ⬮ //returns i⬮ and pushes it to Ξ
ï.xyz,ℹ1 //returns . and pushes it to Ξ
```
#Operations for Ξ
```
ᵖ //push to Ξ
ᵍ //get from Ξ
ʳ //remove from Ξ
ᶜ //clear Ξ
```
#Aliasing
```
ī //Infinity
ü //[]._ or undefined
М //math - using the math.js library
Ϛ //String
Ѧ //Array
П //Number
Ø //Object
Ĵ //JSON
ɼ //RegExp
Ɗ //Date
ɘ //decompress using LZString
ש //window
```
In addition, the global objects above have methods that are aliased to one Unicode char. To see these alias pairings, go to the [interpreter](http://molarmanful.github.io/ESMin/interpreter.html), open the console, type `/*METHOD NAME HERE*/.prototype`, and click the Array result. The contents should pop up to the right.
#Syntax changes
- For methods `ᵖᵍʳᶜôℹΣɘϚѦПØɼƊ`, you can use something like `ᵖ5` or `ᵍ20` instead of `ᵖ(5)` or `ᵍ(20)`.
- For methods `ᵖᵍʳᶜôℹΣɘϚѦПØɼƊ`, you can use `⦆`. Example: ôx*5⦆
- For `window` methods, you can omit `ש` in most cases.
- You can use `⬮` instead of `()`, and `⬯` instead of ```(``)```.
- You can use `⇏` (aka the overkill arrow) instead of `(a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z,A,B,C,D,E,F,G,H,I,J,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z)=>`, `↛` instead of `=(a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z,A,B,C,D,E,F,G,H,I,J,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z)=>`, `⇝` instead of `((a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z,A,B,C,D,E,F,G,H,I,J,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z)=>`, `↪` instead of `($,_,ã)=>`, `⤤` instead of `=($,_,ã)=>`, `⇀` instead of `(($,_,ã)=>` and `→` instead of `=>`.
- You can use `“` instead of `(\`` and `”` instead of `\`)`. `‘` and `’` represent escaped forms of the previously mentioned double-quotes.
- You can use `⸨` and `⸩` instead of `((` and `))`, and `⎛` and `⎞` instead of `(/` and `/)`.
- You can use `⦃` instead of `${`.
- You can use `…` instead of `...`.
- You can use `˖˗×÷٪` instead of their respective assignment operators, and `⧺` and `‡` instead of the increment/decrement operators.
- You can use `¡` instead of `!!`, and `≔≠≤≥⅋ǁ` instead of the normal logical operators.
- You can use `↺` instead of `for(`.
- You can use `Ʀ` instead of `return ` (note the trailing space!).
- You can use `²` and `³` for squaring and cubing numbers, and `ⁿ` (use as `5ⁿ6`) for general exponents.
- You can use `√` and `∛` for square rooting and cube rooting numbers.
- You can use `¼ ½ ¾ ⅐ ⅑ ⅒ ⅓ ⅔ ⅕ ⅖ ⅗ ⅘ ⅙ ⅚ ⅛ ⅜ ⅝ ⅞` instead of their respective normal Javascript equivalents.