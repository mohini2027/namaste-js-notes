# setTimeout
- setTimeout() is a JavaScript function that executes a callback function after a specified amount of time.

```js
function x() {
    var i = 1;

    setTimeout(function () {
        console.log(i);
    }, 3000);

    console.log("Namaste JavaScript");
}

x();
```

Here the output will be
```js
Namaste JavaScript
1
```

# Another examples

```js
function x() {
  for (var i = 1; i <= 5; i++) {
    setTimeout(function () {
      console.log(i);
    }, i * 1000);
  }
  console.log("Namaste Javascript");
}
x();
```

Output
```js
Namaste Javascript
6
6
6
6
6
```

- This happens because of **closures**. When `setTimeout` stores the callback function and starts the timer, the function remembers the reference to variable `i`, not its value. All five callback functions refer to the same variable `i`. JavaScript executes the loop without waiting for the timers and prints the remaining code. By the time the callbacks execute, the loop has finished and the value of `i` has become `6`. Therefore, all five callbacks print `6`.

- To avoid this, we can use **`let` instead of `var`** because `let` has block scope. With each iteration, a new `i` binding is created. Every time `setTimeout` runs, the callback function forms a closure with its own `i`. Therefore, each callback remembers its respective value (1, 2, 3, 4, or 5).


### But we can also implement same using var like this

```js
function x() {
  for (var i = 1; i <= 5; i++) {
    function close(i) {
      setTimeout(function () {
        console.log(i);
      }, i * 1000);
      // put the setT function inside new function close()
    }
    close(i); // everytime you call close(i) it creates new copy of i. Only this time, it is with var itself!
  }
  console.log("Namaste Javascript");
}
x();
```


# Summary
- setTimeout() executes a callback function after a specified delay without blocking the remaining JavaScript code.
- JavaScript does not wait for the timer; it continues executing the next statements.
- Closure allows a callback function to remember and access variables from its outer lexical scope.
- With var, all five callbacks share the same variable i, so they print 6 after the loop finishes.
- With let, each loop iteration gets a separate i binding, so callbacks print 1, 2, 3, 4, 5.
- We can also solve the same problem using var + closure by passing i as a parameter to another function.
- Every call to close(i) creates a new function execution context with its own local i.