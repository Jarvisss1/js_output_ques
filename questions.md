# Core JavaScript Advanced Interview Questions

This document contains **45 highly difficult, output-based JavaScript questions** designed for full-time conversion interviews. These questions focus strictly on core JavaScript engines, scope mechanisms, and execution environments—excluding React or DOM manipulation.

---

## Table of Contents
1. [Scope and Execution Context](#1-scope-and-execution-context)
2. [Asynchronous JavaScript](#2-asynchronous-javascript)
3. [Advanced Promises](#3-advanced-promises)
4. [Data Types and Equality](#4-data-types-and-equality)
5. [ES6+ Mechanics](#5-es6-mechanics)
6. [The Prototype Chain and Descriptors](#6-the-prototype-chain-and-descriptors)
7. [Advanced `this` Contexts and Binding](#7-advanced-this-contexts-and-binding)
8. [Generators and Two-Way Communication](#8-generators-and-two-way-communication)
9. [Advanced Execution Context and Lexical Scope](#9-advanced-execution-context-and-lexical-scope)

---

## 1. Scope and Execution Context
*Concepts: Hoisting, Closures, Lexical Scope, Shadowing, Illegal Shadowing*

### Q1.1: Block-hoisted `var` inside unreachable condition shadowing a global
```javascript
var x = 10;
function check() {
  console.log(x);
  if (false) {
    var x = 20;
  }
  console.log(x);
}
check();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
undefined
undefined
```

#### Explanation:
The variable `x` declared with `var` inside the `if` block is hoisted to the top of its closest function scope (`check`). Even though the condition is `false` and the assignment `x = 20` is never executed, the declaration `var x` has already occurred, shadowing the outer global `x = 10`. Thus, `x` is initialized to `undefined` at the start of `check()`.
</details>

---

### Q1.2: Parameter TDZ interaction and declaration hoisting conflicts
```javascript
function foo(a = x, x) {
  console.log(a, x);
}
foo(undefined, 2);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
ReferenceError: Cannot access 'x' before initialization
```

#### Explanation:
JavaScript function parameters have their own lexical scope. They are evaluated from left to right. When `a` is initialized to `x`, the parameter `x` has been declared but is not yet initialized (it is in the Temporal Dead Zone). Thus, reading `x` to assign it to `a` throws a `ReferenceError`.
</details>

---

### Q1.3: Loop closures where the counter variable is mutated within the loop block
```javascript
const arr = [];
for (let i = 0; i < 3; i++) {
  arr.push(() => console.log(i));
  i++;
}
arr.forEach(f => f());
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
1
3
```

#### Explanation:
In ES6, `for (let i = ...)` creates a new lexical scope for each loop iteration, binding a new `i` value.
- **Iteration 0**: `i` starts at `0`. The function `() => console.log(i)` is pushed, capturing this iteration's `i`. Then `i++` runs inside the loop block, mutating this iteration's `i` to `1`.
- **Increment step**: The loop header's `i++` runs, taking the mutated value (`1`) and incrementing it, so the next iteration starts with `i = 2`.
- **Iteration 1**: `i` starts at `2`. The function is pushed, capturing this iteration's `i`. `i++` inside the block mutates it to `3`.
- **Increment step**: Loop header's `i++` runs, incrementing the value (`3`) to `4`.
- **Termination**: The condition `i < 3` (4 < 3) is false.
When executing the callbacks, they log the mutated values of `i` in their respective scopes: `1` and `3`.
</details>

---

### Q1.4: Lexical scoping and hoisting of function declarations within block conditionals
```javascript
var foo = 1;
function bar() {
  if (!foo) {
    var foo = 10;
  }
  console.log(foo);
}
bar();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
10
```

#### Explanation:
Within `bar()`, `var foo` is hoisted to the top of the function scope. This shadows the global `foo`. Because the hoisted local `foo` is initialized to `undefined`, the condition `!foo` evaluates to `!undefined`, which is `true`. The block runs, and the local `foo` is assigned `10`.
</details>

---

### Q1.5: Closures capturing parameter variables that undergo post-increment operations
```javascript
function setup(x) {
  return function() {
    return x++;
  };
}
const next = setup(10);
console.log(next());
console.log(next());
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
10
11
```

#### Explanation:
The closure captures the parameter `x` from the lexical scope of `setup`. When `next()` is called, it returns the current value of `x` (which is `10` on the first call) and then increments it (`x++`). The second call returns the incremented value (`11`) and increments it to `12`.
</details>

---

## 2. Asynchronous JavaScript
*Concepts: The Event Loop, Microtasks vs. Macrotasks, Async/Await*

### Q2.1: Sequence of `async/await` microtasks when calling nested async functions
```javascript
async function asyncFn1() {
  console.log('async1 start');
  await asyncFn2();
  console.log('async1 end');
}
async function asyncFn2() {
  console.log('async2');
}
console.log('script start');
setTimeout(() => console.log('setTimeout'), 0);
asyncFn1();
new Promise(resolve => {
  console.log('promise1');
  resolve();
}).then(() => console.log('promise2'));
console.log('script end');
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
script start
async1 start
async2
promise1
script end
async1 end
promise2
setTimeout
```

#### Explanation:
1. `console.log('script start')` executes synchronously.
2. `setTimeout` callback is pushed to the macrotask queue.
3. `asyncFn1()` is called. `console.log('async1 start')` logs.
4. `await asyncFn2()` is encountered. `asyncFn2()` runs synchronously, logging `'async2'`, and returning an implicit resolved Promise.
5. The `await` yields execution, placing the remainder of `asyncFn1` (`console.log('async1 end')`) into the microtask queue.
6. The `Promise` executor runs synchronously, logging `'promise1'`. The `.then()` callback is queued as a microtask.
7. `console.log('script end')` logs synchronously.
8. The call stack clears. The microtask queue is drained:
   - First microtask: remainder of `asyncFn1` -> logs `'async1 end'`.
   - Second microtask: Promise's `.then()` -> logs `'promise2'`.
9. The event loop moves to the macrotask queue: `setTimeout` -> logs `'setTimeout'`.
</details>

---

### Q2.2: Interleaved schedules of macrotasks within microtasks and vice-versa
```javascript
console.log('start');
setTimeout(() => {
  console.log('timeout1');
  Promise.resolve().then(() => console.log('promise inside timeout'));
}, 0);
Promise.resolve().then(() => {
  console.log('promise1');
  setTimeout(() => console.log('timeout inside promise'), 0);
});
console.log('end');
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
start
end
promise1
timeout1
promise inside timeout
timeout inside promise
```

#### Explanation:
1. Synchronous: `'start'` and `'end'` are logged.
2. `timeout1` macrotask and `promise1` microtask are queued.
3. Call stack empties, microtasks run: `promise1` callback logs `'promise1'` and schedules `timeout inside promise` (which goes to the back of the macrotask queue).
4. The event loop processes the next macrotask: `timeout1`. It logs `'timeout1'` and schedules a microtask (`promise inside timeout`).
5. Before running another macrotask, the event loop drains any new microtasks. Thus, `promise inside timeout` executes and logs.
6. Finally, the remaining macrotask (`timeout inside promise`) runs.
</details>

---

### Q2.3: Timing of resolved values resolved using `await` on primitives
```javascript
async function foo() {
  console.log(1);
  const result = await 2;
  console.log(result);
}
foo();
console.log(3);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
1
3
2
```

#### Explanation:
`console.log(1)` runs synchronously. When the engine encounters `await 2`, it wraps `2` in a resolved promise (`Promise.resolve(2)`) and yields control back to the main script context. `console.log(3)` runs. Then, the microtask queue resolves the awaited value, printing `2`.
</details>

---

### Q2.4: Unhandled errors, promise catches, and return-state propagation
```javascript
async function test() {
  try {
    await Promise.reject('error1');
  } catch (err) {
    console.log('caught:', err);
    return 'safe';
  }
}
test().then(val => console.log('then:', val));
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
caught: error1
then: safe
```

#### Explanation:
The rejected promise thrown by `await Promise.reject('error1')` is caught by the local `try...catch` block. The catch block prints `'caught: error1'` and returns `'safe'`. Returning from an async function wraps the value in a resolved Promise, triggering the `.then` handler attached to `test()`, printing `'then: safe'`.
</details>

---

### Q2.5: Nested awaits and sequential yielding of microtask control
```javascript
async function test() {
  console.log('A');
  await null;
  console.log('B');
  await null;
  console.log('C');
}
test();
console.log('D');
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
A
D
B
C
```

#### Explanation:
- `test()` executes synchronously up to the first `await`, logging `'A'`.
- `await null` yields control, queuing the rest of `test()` (printing B) as a microtask.
- Outer context resumes and logs `'D'`.
- The first microtask executes: logs `'B'`, and then hits the second `await null`. This again yields control, scheduling the print of `'C'` in a new microtask.
- The second microtask executes, logging `'C'`.
</details>

---

## 3. Advanced Promises
*Concepts: The Return Value Trap in .then(), .catch() Continuation, Promise Combinators, .finally() Invisibility*

### Q3.1: The `.then()` return value trap (resolving nested promises vs returning them)
```javascript
Promise.resolve('A')
  .then(val => {
    console.log(val);
    Promise.resolve('B').then(val => console.log(val));
  })
  .then(val => {
    console.log(val);
  });
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
A
undefined
B
```

#### Explanation:
In the first `.then()`, we spawn `Promise.resolve('B')` but do **not** return it. Because we don't return the promise, the first `.then()` immediately resolves with `undefined`. The outer chain schedules the second `.then()` as a microtask, printing `undefined`, while the inner promise's `.then()` is also scheduled and executed subsequently, printing `B`.
</details>

---

### Q3.2: Catch block recoveries and subsequent exception bubbling
```javascript
Promise.reject('Error 1')
  .catch(err => {
    console.log(err);
    return 'Recovered';
  })
  .then(val => {
    console.log(val);
    throw new Error('Error 2');
  })
  .catch(err => {
    console.log(err.message);
  });
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
Error 1
Recovered
Error 2
```

#### Explanation:
- The initial rejection is caught by the first `.catch()`, printing `'Error 1'`.
- The `.catch()` handler recovers by returning `'Recovered'`, which transitions the promise status to resolved.
- The next `.then()` is triggered, logging `'Recovered'` and throwing `'Error 2'`.
- The second `.catch()` catches the new error and logs its message `'Error 2'`.
</details>

---

### Q3.3: Combinator race conditions between `Promise.race` and `Promise.any` with immediate rejections
```javascript
const p1 = Promise.reject('Fail 1');
const p2 = Promise.resolve('Success 1');

Promise.race([p1, p2])
  .then(res => console.log('race then:', res))
  .catch(err => console.log('race catch:', err));

Promise.any([p1, p2])
  .then(res => console.log('any then:', res))
  .catch(err => console.log('any catch:', err));
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
race catch: Fail 1
any then: Success 1
```

#### Explanation:
- `Promise.race` resolves or rejects as soon as the first promise in the array settles. Since `p1` is rejected synchronously first, `race` immediately rejects with `'Fail 1'`.
- `Promise.any` waits for the first *successful* (resolved) promise. It ignores the rejection of `p1` and waits for `p2`, resolving with `'Success 1'`.
</details>

---

### Q3.4: Invisibility of `.finally()` return statements and how thrown errors affect chains
```javascript
Promise.resolve('Start')
  .finally(() => {
    console.log('Finally');
    return 'Override';
  })
  .then(val => {
    console.log('Then:', val);
  });
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
Finally
Then: Start
```

#### Explanation:
A `.finally()` block does not receive the resolved value, and its return value is ignored by the promise chain. The original resolved value (`'Start'`) is passed through transparently to the next `.then()`.
</details>

---

### Q3.5: Microtask queue delays (the two-cycle delay of resolving returned thenables)
```javascript
Promise.resolve()
  .then(() => {
    console.log('then1');
    return Promise.resolve();
  })
  .then(() => {
    console.log('then2');
  });

Promise.resolve()
  .then(() => {
    console.log('then3');
  })
  .then(() => {
    console.log('then4');
  })
  .then(() => {
    console.log('then5');
  });
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
then1
then3
then4
then5
then2
```

#### Explanation:
When a handler in a promise chain returns a Promise (or any thenable), the execution of the next link in the chain is deferred. It requires inserting a promise resolution task into the microtask queue, which takes two microtask ticks:
1. One tick to resolve/bind the returned promise.
2. Another tick to schedule the callback on the outer chain.
This allows other independent microtasks (like `then4` and `then5`) to interleave and execute before `then2` runs.
</details>

---

## 4. Data Types and Equality
*Concepts: Type Coercion, Loose vs Strict Equality, Pass by Value vs Pass by Reference*

### Q4.1: Implicit coercion traps with array addition and boolean negation (`[] == ![]`)
```javascript
console.log([] + []);
console.log([] + {});
console.log([] == ![]);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
""
"[object Object]"
true
```

#### Explanation:
1. `[] + []` converts both empty arrays to empty strings (`""`), resulting in `""`.
2. `[] + {}` converts `[]` to `""` and `{}` to `"[object Object]"`, yielding `"[object Object]"`.
3. For `[] == ![]`:
   - `![]` is evaluated first. `[]` is truthy, so `![]` is `false`.
   - Comparison becomes `[] == false`.
   - `false` coerces to number `0`.
   - `[]` coerces to primitive via `valueOf()` / `toString()`, giving `""`.
   - Comparison becomes `"" == 0`.
   - `""` coerces to number `0`.
   - `0 == 0` evaluates to `true`.
</details>

---

### Q4.2: Property lookup stringification of objects (`a[b] = 123` where `b` is an object)
```javascript
const a = {};
const b = { key: 'b' };
const c = { key: 'c' };

a[b] = 123;
a[c] = 456;

console.log(a[b]);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
456
```

#### Explanation:
In JavaScript, object keys are automatically converted to strings (unless they are Symbols). When `b` and `c` are used as keys, they are stringified to `"[object Object]"`. Thus, `a[b]` and `a[c]` both write to `a["[object Object]"]`, overwriting each other.
</details>

---

### Q4.3: Comparison edges: `Object.is` vs loose/strict equality on `NaN` and signed zeros (`-0` vs `+0`)
```javascript
console.log(NaN === NaN);
console.log(Object.is(NaN, NaN));
console.log(-0 === +0);
console.log(Object.is(-0, +0));
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
false
true
true
false
```

#### Explanation:
- `NaN` is unique because it is not equal to itself under strict (`===`) or loose (`==`) equality. However, `Object.is(NaN, NaN)` correctly identifies them as the same value.
- `-0` and `+0` are equal under strict equality, but `Object.is(-0, +0)` distinguishes them because they have different bit representations.
</details>

---

### Q4.4: Reassigning references inside parameter boundaries vs property mutation
```javascript
function modify(obj, arr, num) {
  obj.value = 'modified';
  arr = ['new'];
  num = 99;
}
const o = { value: 'original' };
const a = ['original'];
const n = 10;
modify(o, a, n);
console.log(o.value, a[0], n);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
modified original 10
```

#### Explanation:
- `obj.value = 'modified'` mutates the property of the object passed by reference.
- `arr = ['new']` reassigns the local variable `arr` to a new array reference, breaking its link to the original array `a`.
- `num = 99` reassigns the local primitive copy of the number.
- Hence, the original `o` is mutated, but `a` and `n` remain unchanged.
</details>

---

### Q4.5: Operations mixed with string subtraction, addition, and ordering
```javascript
console.log("5" - 3);
console.log("5" + 3);
console.log("5" - "3" + 2);
console.log("5" + 3 - 2);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
2
"53"
4
51
```

#### Explanation:
- Subtraction `-` coerces string operands to numbers. So `"5" - 3` is `5 - 3 = 2`.
- Addition `+` triggers string concatenation if any operand is a string. So `"5" + 3` becomes `"53"`.
- `"5" - "3" + 2` evaluates to `2 + 2 = 4`.
- `"5" + 3 - 2` evaluates to `"53" - 2`, which coerces `"53"` to `53`, and `53 - 2 = 51`.
</details>

---

## 5. ES6+ Mechanics
*Concepts: Destructuring Defaults, Spread & Rest Operators, TDZ*

### Q5.1: Default parameter boundaries and how `undefined` triggers them but `null` does not
```javascript
const { a = 1, b = 2, c = 3 } = { a: undefined, b: null };
console.log(a, b, c);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
1 null 3
```

#### Explanation:
Destructuring default values are applied only when the property is strictly `undefined` or missing. If a property is present and set to `null`, the default is bypassed and the value remains `null`.
</details>

---

### Q5.2: Shallow-copy reference leaking with nested objects during object spreading
```javascript
const original = { a: 1, b: { c: 2 } };
const copy = { ...original };
copy.a = 99;
copy.b.c = 99;
console.log(original.a, original.b.c);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
1 99
```

#### Explanation:
The spread operator (`...`) performs a shallow copy. Primitives like `a` are copied by value, but objects like `b` are copied by reference. Modifying `copy.b.c` directly mutates the shared nested object, affecting the `original` object.
</details>

---

### Q5.3: Scope evaluation of default parameter references leading to temporal dead zones
```javascript
let x = 1;
function foo(x = x) {
  console.log(x);
}
foo();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
ReferenceError: Cannot access 'x' before initialization
```

#### Explanation:
The parameters of a function have their own scope. When evaluating `x = x`, the local parameter `x` is declared, but when we attempt to initialize it with `x`, it refers to the local parameter `x` itself, which is not yet initialized. This results in a Temporal Dead Zone (TDZ) ReferenceError.
</details>

---

### Q5.4: Rest parameters vs `arguments` synchronization in ES6 environment execution
```javascript
function test(a, ...rest) {
  a = 99;
  rest[0] = 100;
  console.log(arguments[0], arguments[1]);
}
test(1, 2);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
1 2
```

#### Explanation:
In ES6, if a function utilizes rest parameters, destructuring, or default parameters, the `arguments` object is always non-tracked (non-mapped). It acts as a static snapshot of the arguments passed at invocation time. Changing local parameters does not sync back to `arguments`.
</details>

---

### Q5.5: Outer parentheses requirements for object destructuring without keyword declarations
```javascript
let a, b;
// { a, b } = { a: 1, b: 2 }; // SyntaxError if unparenthesized
({ a, b } = { a: 1, b: 2 });
console.log(a, b);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
1 2
```

#### Explanation:
Without declarations like `let` or `var`, if a line begins with `{`, the JavaScript engine parses it as a block statement instead of an object destructuring assignment. Wrapping the assignment in parentheses tells the engine it is an expression, allowing it to parse correctly.
</details>

---

## 6. The Prototype Chain and Descriptors
*Concepts: Object.defineProperty() Defaults, Prototype Shadowing, Object.create(null)*

### Q6.1: Property descriptor defaults when defined via `Object.defineProperty`
```javascript
const obj = {};
Object.defineProperty(obj, 'prop', {
  value: 42
});
obj.prop = 99;
console.log(obj.prop);
console.log(Object.keys(obj));
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
42
[]
```

#### Explanation:
When adding properties using `Object.defineProperty`, all boolean descriptor keys (`writable`, `enumerable`, `configurable`) default to `false`. Therefore, the property is read-only, non-configurable, and does not show up in keys or loops.
</details>

---

### Q6.2: `Object.create(null)` objects lacking delegation paths to `Object.prototype` methods
```javascript
const obj = Object.create(null);
obj.prop = 'hello';
try {
  console.log(obj.hasOwnProperty('prop'));
} catch(e) {
  console.log(e.name);
}
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
TypeError
```

#### Explanation:
`Object.create(null)` creates an object with a prototype link of `null`. This object does not inherit from `Object.prototype`, so it does not possess built-in utilities like `hasOwnProperty`, `toString`, or `valueOf`.
</details>

---

### Q6.3: Shadowing restrictions on properties where the prototype chain holds a non-writable field
```javascript
const base = {};
Object.defineProperty(base, 'role', { 
  value: 'user', 
  writable: false 
});

const admin = Object.create(base);
admin.role = 'admin';

console.log(admin.role);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
user
```

#### Explanation:
If a property exists on the prototype chain and is marked as non-writable (`writable: false`), simple assignment (`=`) on the inherited instance will not shadow the property. The assignment fails silently (or throws a TypeError in strict mode).
</details>

---

### Q6.4: Descriptor editing restrictions on non-configurable properties when changing writable configurations
```javascript
const obj = {};
Object.defineProperty(obj, 'x', {
  value: 10,
  configurable: false,
  writable: true
});
Object.defineProperty(obj, 'x', { value: 20 });
Object.defineProperty(obj, 'x', { writable: false });
try {
  Object.defineProperty(obj, 'x', { enumerable: true });
} catch (e) {
  console.log('Error');
}
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
Error
```

#### Explanation:
If a property is non-configurable (`configurable: false`), you cannot change its descriptor configurations (like converting it from non-enumerable to enumerable). However, there is a specific exception: if `writable` is currently `true`, you are allowed to change the `value` and toggle `writable` to `false`.
</details>

---

### Q6.5: Mutating function `prototype` pointers after instances are created
```javascript
function Parent() {}
Parent.prototype.value = 10;

const child = new Parent();
Parent.prototype = { value: 20 };

const newChild = new Parent();
console.log(child.value, newChild.value);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
10 20
```

#### Explanation:
When `new Parent()` is executed, the instance's internal `[[Prototype]]` link (accessible via `__proto__`) is pointed to the object current at `Parent.prototype`. Overwriting `Parent.prototype` later updates what *future* instances point to, but the existing `child` still maintains its reference to the original prototype object.
</details>

---

## 7. Advanced `this` Contexts and Binding
*Concepts: Double Binding, Arrows in Classes vs. Object Literals, IIFEs and this, Call/Apply*

### Q7.1: Multi-binding `.bind().bind()` execution targets
```javascript
function show() {
  console.log(this.name);
}
const bound = show.bind({ name: 'A' }).bind({ name: 'B' });
bound();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
A
```

#### Explanation:
`.bind()` returns a new target function with its context bound to the argument. This binding is immutable. Nesting `.bind()` further simply creates wrapper functions around the already bound function; when the inner core function executes, it still uses the context of the very first `.bind()`.
</details>

---

### Q7.2: Class field arrows capturing constructors vs Object literal arrows capturing global scope
```javascript
class Person {
  name = 'Class';
  greet = () => console.log(this.name);
}
const obj = {
  name: 'Object',
  greet: () => console.log(this.name)
};
const p = new Person();
const g1 = p.greet;
const g2 = obj.greet;
g1();
g2();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
Class
undefined
```

#### Explanation:
- Class fields defined with arrow functions are initialized in the constructor during instantiation, where `this` points to the class instance. Therefore, `g1` logs `'Class'`.
- Object literal properties defined with arrow functions capture the `this` from the enclosing lexical scope at the time the object is defined (which is the global/module scope, where `name` is undefined).
</details>

---

### Q7.3: IIFEs invoking self-contained functions in non-strict/strict environments and their `this`
```javascript
const obj = {
  name: 'Dhruv',
  logName() {
    (function() {
      console.log(this ? this.name : 'No context');
    })();
  }
};
obj.logName();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
No context
```

#### Explanation:
Inside a regular function expression or IIFE, if it is invoked without a call-site context (as a plain function call), `this` defaults to `undefined` in strict environments (like inside ES Modules). Even in non-strict environments, `this` refers to the global object (`window` or `global`), which also wouldn't have a `.name` matching `'Dhruv'`.
</details>

---

### Q7.4: Method borrowing context resolution when borrowing bound vs unbound functions
```javascript
const obj = {
  x: 10,
  getX() {
    return this.x;
  }
};
const retrieve = obj.getX;
const boundRetrieve = retrieve.bind(obj);
console.log(retrieve.call({ x: 20 }));
console.log(boundRetrieve.call({ x: 30 }));
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
20
10
```

#### Explanation:
- `retrieve.call({ x: 20 })` calls the unbound function with a custom context, logging `20`.
- `boundRetrieve.call({ x: 30 })` attempts to override the bound context, but since `boundRetrieve` was explicitly created using `.bind()`, its context cannot be overridden by `.call()`, logging `10`.
</details>

---

### Q7.5: Class constructors returning an explicit object override
```javascript
function User(name) {
  this.name = name;
  return { name: 'Override' };
}
const u = new User('Dhruv');
console.log(u.name);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
Override
```

#### Explanation:
When invoking a function with the `new` operator, the engine returns the newly created `this` instance *unless* the constructor explicitly returns a non-primitive object. In this case, since an object `{ name: 'Override' }` is returned, it overrides the default instance.
</details>

---

## 8. Generators and Two-Way Communication
*Concepts: The First .next(), Injecting Values via .next(value), yield* Delegation*

### Q8.1: Ignoring values supplied to the initial execution of `generator.next()`
```javascript
function* gen() {
  const val = yield 'Start';
  console.log('val:', val);
}
const g = gen();
console.log(g.next('First').value);
console.log(g.next('Second').value);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
Start
val: Second
undefined
```

#### Explanation:
The very first `.next()` call starts the generator, executing it until the first `yield` expression is reached. Because the generator has not yet paused inside a yield expression, any argument passed to the first `.next()` call is ignored. The second `.next('Second')` resumes the generator and replaces the `yield 'Start'` expression with the value `'Second'`.
</details>

---

### Q8.2: Evaluation phases of `yield*` delegating iterators and outer value returns
```javascript
function* innerGen() {
  yield 2;
  return 'inner-result';
}
function* outerGen() {
  yield 1;
  const result = yield* innerGen();
  console.log(result);
  yield 3;
}
const it = outerGen();
console.log(it.next().value);
console.log(it.next().value);
console.log(it.next().value);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
1
2
inner-result
3
```

#### Explanation:
1. First `it.next()` executes until `yield 1`, returning `1`.
2. Second `it.next()` enters the `yield* innerGen()` delegation, running `innerGen` until its first yield, returning `2`.
3. Third `it.next()` resumes `innerGen`, which completes and returns the string `'inner-result'`. The `yield*` expression evaluates to this returned value, assigning it to `result`. The outer generator prints `'inner-result'` and then continues to `yield 3`, returning `3`.
</details>

---

### Q8.3: State resolution and final values of generators when throwing exceptions inside
```javascript
function* gen() {
  try {
    yield 1;
    yield 2;
  } catch (e) {
    yield 'error caught';
  }
}
const g = gen();
console.log(g.next().value);
console.log(g.throw('fail').value);
console.log(g.next().value);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
1
error caught
undefined
```

#### Explanation:
1. `g.next()` starts the generator, yielding `1`.
2. `g.throw('fail')` throws an exception back into the generator at the active suspension point. The `try...catch` blocks catches it, and yields `'error caught'`.
3. Calling `g.next()` again resumes execution after the catch block. Since the generator has reached the end of its block, it returns `{ value: undefined, done: true }`.
</details>

---

### Q8.4: Re-initializing generator loops by passing values into Yield expressions
```javascript
function* fib() {
  let a = 0, b = 1;
  while (true) {
    const reset = yield a;
    if (reset) {
      a = 0; b = 1;
    } else {
      [a, b] = [b, a + b];
    }
  }
}
const f = fib();
console.log(f.next().value);
console.log(f.next().value);
console.log(f.next().value);
console.log(f.next(true).value);
console.log(f.next().value);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
0
1
1
0
1
```

#### Explanation:
- First `next()` yields `0`.
- Second `next()` yields `1` (a=1, b=1).
- Third `next()` yields `1` (a=1, b=2).
- Fourth `next(true)` passes `true` into `reset`. The generator resets `a` to `0` and `b` to `1` and loops, yielding `0`.
- Fifth `next()` yields `1`.
</details>

---

### Q8.5: Handling of explicit `return` items inside generators during iterable iterations
```javascript
function* gen() {
  yield 1;
  return 2;
  yield 3;
}
const g = gen();
console.log(g.next());
console.log(g.next());
console.log(g.next());
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
{ value: 1, done: false }
{ value: 2, done: true }
{ value: undefined, done: true }
```

#### Explanation:
`return 2` inside a generator ends the generator immediately, returning `{ value: 2, done: true }`. Any subsequent code (like `yield 3`) is unreachable. Once `done` is true, further calls to `.next()` return `{ value: undefined, done: true }`. Note that a `for...of` loop ignores the `value` on the step where `done: true` is returned.
</details>

---

## 9. Advanced Execution Context and Lexical Scope
*Concepts: The typeof TDZ Trap, Named Function Expressions (NFE)*

### Q9.1: The `typeof` TDZ Trap
```javascript
function check() {
  console.log(typeof x);
  console.log(typeof y);
  let y = 10;
}
check();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
"undefined"
ReferenceError: Cannot access 'y' before initialization
```

#### Explanation:
- `x` is not declared anywhere, so the safety feature of `typeof` allows it to return `"undefined"`.
- `y` is declared via `let` within the block, which means it is hoisted but remains uninitialized. It resides in the Temporal Dead Zone (TDZ). Any attempt to reference it—even via `typeof`—causes a `ReferenceError`.
</details>

---

### Q9.2: Named Function Expressions (NFE) and read-only name binding
```javascript
const myFn = function nameTest() {
  nameTest = 99;
  console.log(typeof nameTest);
};
myFn();
console.log(typeof nameTest);
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
"function"
"undefined"
```

#### Explanation:
- The identifier of a Named Function Expression (`nameTest`) is bound to the function's internal scope. This binding is **read-only**; attempts to reassign it fail silently in non-strict mode (or throw an error in strict mode). So `typeof nameTest` remains `"function"`.
- The identifier is *not* bound to the outer scope, so `typeof nameTest` in the outer scope returns `"undefined"`.
</details>

---

### Q9.3: Overriding an NFE inner name identifier via explicit local declarations
```javascript
const fn = function foo() {
  const foo = 'local string';
  console.log(foo);
};
fn();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
local string
```

#### Explanation:
While the NFE name identifier is bound as a read-only variable in the function's closure scope, you can declare a new variable with the same name (`const foo`) in the function block. This local variable shadows the outer NFE name, printing `'local string'`.
</details>

---

### Q9.4: Relative hoisting priority order between functions and variables
```javascript
function test() {
  console.log(foo);
  var foo = 10;
  function foo() {}
  console.log(foo);
}
test();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
[Function: foo]
10
```

#### Explanation:
Function declarations are hoisted first, followed by variable declarations. Since `function foo() {}` hoists to the top, it creates the local binding `foo`. The `var foo` declaration is a duplicate declaration and is ignored during hoisting. However, the runtime assignment `foo = 10` executes, overriding the function value.
</details>

---

### Q9.5: NFE variable shadowing via variable hoisting in its inner scope
```javascript
const f = function foo() {
  console.log(foo);
  var foo = 10;
  console.log(foo);
};
f();
```
<details>
<summary><b>Show Output & Explanation</b></summary>

#### Output:
```text
undefined
10
```

#### Explanation:
The variable `var foo` is hoisted to the top of the function's local scope. This shadows the NFE parameter/identifier binding `foo` (which contains the function reference). Because the hoisted `var foo` is initialized to `undefined` during hoisting, the first `console.log(foo)` prints `undefined`. The second prints `10` after assignment.
</details>
