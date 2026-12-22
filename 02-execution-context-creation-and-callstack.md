# How execution context is created
- When a JS program is ran, a global execution context is created.
- The execution context is created in two phases.
     - Memory creation phase - JS will allocate memory to all the variables and functions.
     - Code execution phase - 
- 
```JS
var n = 2;
function square(num) {
  var ans = num * num;
  return ans;
}
var square2 = square(n);
var square4 = square(4);
```

The **first thing JavaScript does** is execute the **Memory Creation Phase**.

During this phase, JavaScript scans the code and allocates memory for variables and functions.

1. It starts with the first line and allocates memory for the variable `n`. It stores a special value called `undefined` in that memory location.
2. Next, it encounters the function `square` and allocates memory for it. Unlike variables, JavaScript stores the **entire function definition** in its allocated memory.
3. Then, it encounters the variables `square2` and `square4` and allocates memory for them as well, initializing both with `undefined`.

Once memory has been allocated for all the variables and functions, the **Memory Creation Phase is complete**. JavaScript then moves to the next phase: the **Code Execution Phase**.

<img src="./assets/images/executioncontext1.png" width="400" height="300">

Now, JavaScript enters the **second phase**, known as the **Code Execution Phase**. During this phase, it executes the code line by line.

When it encounters `var n = 2`, it assigns the value `2` to the variable `n`. Until this point, `n` had the value `undefined`, which was assigned during the Memory Creation Phase.

When JavaScript encounters the function declaration, there is nothing new to execute because the function's code was already stored in memory during the Memory Creation Phase.

Now, let's move to line 6:

```javascript
var square2 = square(n);
```

Here, things get interesting! **Whenever a function is invoked, JavaScript creates a new Function Execution Context** to execute that function.

Inside this new execution context, JavaScript again goes through two phases:

**1. Memory Creation Phase**

It allocates memory for the two local variables, `num` and `ans`, and initializes both with `undefined`.

**2. Code Execution Phase**

- First, the value `2` is passed as an argument to the function, so `num` gets assigned the value `2`.
- Next, JavaScript executes `var ans = num * num`, which calculates `2 * 2` and stores the result `4` in `ans`.
- Finally, `return ans` returns the value `4` and transfers control back to the point where the function was invoked.

The Function Execution Context is then removed from the Call Stack, and the returned value `4` is assigned to the variable `square2` in the Global Execution Context.

<img src="./assets/images/executioncontext3.png" width="400" height="300">

When return keyword is encountered, It returns the control to the called line and also the function execution context is deleted. Same thing will be repeated for square4 and then after that is finished, the global execution context will be destroyed. So the final diagram before deletion would look something like:

<img src="./assets/images/executioncontext4.png" width="400" height="300">

------------------------------------------------------------------------------------------------------------

- JavaScript manages the creation and deletion of Execution Contexts with the help of the **Call Stack**.
- The **Call Stack** is a mechanism that keeps track of the program's execution, especially when multiple functions call one another.
- It maintains the order in which Execution Contexts are created and executed. It follows the **LIFO (Last In, First Out)** principle, meaning the most recently added Execution Context is the first one to be removed.
- The Call Stack is also known as the **Program Stack, Control Stack, Runtime Stack, Machine Stack,** or **Execution Context Stack**.

<img src="./assets/images/callstack.png"  height="300">