# 1. What is Strict mode
Strict Mode is a new feature in ECMAScript 5 that allows you to place a program, or a function, in a “strict” operating context. This strict context prevents certain actions from being taken and throws more exceptions. It is a reduced and safer feature set of JavaScript.
### How to use strict mode
1. writing ‘use strict’ at the top of the script

`'use strict'
function myGlobalFunction () {}`

2. You can also enable it inside a single function, so we can prevent breaking concatenated scripts

`function myGlobalFunction () {
    'use strict'
}`
### Differences between strict mode & non strict mode
1. Global variables

`var myVariable = 'Miau';
myVriable = 'Woof';`
* non-strict-mode: result in a new global variable (as in window.myVriable) created, and myVariable would remain untouched. 
* strict-mode: assigning a value to an undefined variable will throw a ReferenceError.

2. Illegal assignments

`var undefined = '5';
var NaN = 42;`

* non-strict-mode: usually fail silently
* strict-mode: it throws a TypeError exception

3. Duplicated properties in objects

`var myObject = {
   x: '5',
   y: 'a string',
   x: 'another string'
}
console.log(myObject.x); // 'another string'
`
* non-strict-mode: just take the last definition and override the previous ones.
* strict-mode: this will throw a syntax error

4. Arguments in functions

`function doTheThing (a, b, a, a) {
    // ...
}`

* non-strict-mode: we can repeat arguments names in functions. The late occurrence of this arguments will override the previous ones.
* strict-mode: get a syntax error. Similarly, we can’t override the arguments property in a function, and neither access the arguments of other functions

5. some protected variables are blocked
Strict mode forbids us to use some words that will be protected in future versions of the ECMAScript (some of them already implemented in some or all browsers), like: implements, interface, let, package, private, protected, public, static, and yield.

# 2. What is "this"
1. “this” refers to global object
