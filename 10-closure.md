# Closure

1) Function bundled along with it's lexical scope is closure.

2) JavaScript has a Lexical Scope Environment. 
- When a function needs to access a variable, it first looks for that variable in its own local memory. If it does not find the variable there, then it goes to its parent function's memory.
- See the below code. Here, function y along with its lexical scope (function x) is called a Closure.
function x() {
    var a = 7;

    function y() {
        console.log(a);
    }

    return y;
}

var z = x();

console.log(z); // Value of z is the entire code of function y.


- In the above code, when function y is returned, not only the function is returned, but its entire closure (function y + its lexical scope) is also returned and stored inside z.
- So, when we use z somewhere else in the program, function y still remembers variable a, which was inside function x(), even though function x() has already finished executing.

# Functions Can Be Returned From Another Function

As we have discussed before, functions are the heart of JavaScript.

There are many things we can do with functions:
- We can assign a function to a variable.
- We can pass a function as an argument to another function.
- We can also return a function from another function.


Let's understand how we can return a function.
```js
function x() {
    var a = 7;

    function y() {
        console.log(a);
    }

    return y;
}

var z = x();

console.log(z);

```
 <img src="./assets/images/lexical1.png" width="400" height="300">
 
- Here, instead of calling function y, we are returning it.
- When we call function x(), it returns function y.
- We store the returned function inside variable z.
- When we print z, it gives us the entire code of function y.


# Closure Can Access Multiple Parent Scopes

Now let's go one level deeper into the Scope Chain.

Suppose we have another function z outside function x.
function z() {
    var b = 900;

    function x() {
        var a = 7;

        function y() {
            console.log(a, b);
        }

        return y;
    }

    var result = x();

    result();
}

z();


Output:
7 900


Let's understand this:
- Function y is trying to access variable a and variable b.
- Variable a is present inside its parent function x.
- Variable b is present inside its parent's parent function z.
- So function y can access both variables through its lexical scope chain.
When we check this in the browser debugger, we can see that Closure contains variables from both parent scopes.
- Variable a comes from function x.
- Variable b comes from function z.
So Closure is not limited to just one parent scope. It can access variables from multiple parent scopes.

If we return function y outside, these variables will not be garbage collected because the returned function still needs them.


# Summary

- Function + Its Lexical Scope = Closure
- A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). 
- In other words, a closure gives a function access to its outer scope

# TODO:
Uses of closures:
- module design pattern
- currying
- Function like once
- memoize
- maintaining state in async world
- setTimeouts
- Iterators
- and many more..