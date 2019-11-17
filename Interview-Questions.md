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

# What is "this"
1. “this” refers to global object
