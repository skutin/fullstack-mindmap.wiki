
[JavaScript MDN docs](/https://developer.mozilla.org/docs/Web/JavaScript)
[JavaScript MDN reference](/https://developer.mozilla.org/docs/Web/JavaScript/Reference)

JS is a interpreted, object-oriented language with first-class functions. It is a single-thread, prototype-based, multi-paradigm scripting language that is dynamic, and supports object-oriented, event-driven, imperative, and functional programming styles.

**Paradigm**: event-driven, imperative.

**Typing discipline**: dynamic, weak (loosely), duck.


## Data types

- Primitives:
  - `undefined` — this type has exactly one value `undefined`
  - `boolean`
  - `string`
  - `number` — has three symbolic values: `NaN`, `+Infinity`, `-Infinity`
  - `bigint`
  - `symbol` — unique and immutable primitive value and may be used as the key of an Object property
- Structural Types:
  - `object` — non-data but Structural type for any constructed object instance also used as data structures
  - `function` — callable objects
- Structural Root Primitive:
  - `null` — special primitive type, BUT `typeof instance === "object"`, has exactly one value `null`

#### Primitives

Primitive data type means it is not an object and has no methods.
All primitives are **immutable** (they cannot be altered).
Except for `null` and `undefined`, all primitive values have object equivalents that wrap around the primitive values:
- `Boolean`
- `String`
- `Number`
- `BigInt`
- `Symbol`


## Strict mode

Strict mode makes several changes to normal JavaScript semantics:

- Eliminates some JavaScript silent errors by changing them to throw errors.
- Fixes mistakes that make it difficult for JavaScript engines to perform optimizations: strict mode code can sometimes be made to run faster than identical code that's not strict mode.
- Prohibits some syntax likely to be defined in future versions of ECMAScript.

Strict mode changes both syntax and runtime behavior.

To invoke strict mode put the exact statement `"use strict";` (or `'use strict';`) before any other statements (in entire scripts or in individual functions).

`class` is always strict mode code.

Strict mode doesn't apply to block statements enclosed in `{}` braces.

`eval` code, `Function` code, event handler attributes, strings passed to `setTimeout()`, and related functions are entire scripts, and invoking strict mode in them works as expected.


## Objects

Objects are key-value structure. Property values can be values of any type. Properties are identified using key values. A key value is either a `String` or a `Symbol` value.

Any non-primitive value in JS is actually object.
Functions are also objects, but callable.
Objects are passed by reference.

To provide inheritance, objects can have a **prototype object**, which acts as a template object that it inherits methods and properties from.

**Object prototype** is available via `Object.getPrototypeOf(obj)`, or via the deprecated `__proto__` property).

An object's prototype object may also have a prototype object (**prototype chain**).

Nearly all objects in JavaScript are instances of `Object`; a typical object inherits properties (including methods) from `Object.prototype`, although these properties may be shadowed (a.k.a. overridden). However, an Object may be deliberately created for which this is not true (e.g. by `Object.create(null)`), or it may be altered so that this is no longer true (e.g. with `Object.setPrototypeOf`).

**Constructor function** is a function which is used to create objects with `new` keyword.

All objects (with the exception of objects created with `Object.create(null))` will have a `constructor` property, pointed to constructor function. Objects created without the explicit use of a constructor function (such as object- and array-literals) will have a `constructor` property that points to the Fundamental Object constructor type for that object.

Constructor function has a `prototype` property, which is the blueprint for instances of this constructor function.


### Functions, closures, scope

Functions are first-class objects, because they can have properties and methods just like any other object. What distinguishes them from other objects is that functions can be **called**.

`typeof function(){} === 'function'`

Every JavaScript function is actually a `Function` object:
`(function(){}).constructor === Function`

**Closure Scope Chain**: each functions has its own **scope** and has access to all outer function scopes (Local Scope, Outer Functions Scope, Global Scope). 

**Closures** is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, a closure gives you access to an outer function’s scope from an inner function (even after outer function executed, and inner function has a reference). In JavaScript, closures are created every time a function is created, at function creation time.

**Hoisting**: All declarations (not initializations) (`function`, `var`, `let`, `const` and `class`) are hoisted to the top of current scope, while the `var` and `function` declarations are initialized with `undefined`, but `let` and `const` declarations remain uninitialized.

```javascript
function makeFunc() {
  var name = 'test';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc(); // 'test'
```

#### Defining functions

**Method** is a function that is a property of an object.

**Function definition** (also called a function declaration, or function statement). Hoisting works.
```javascript
function square(number) {
  return number * number;
}
```

**Function expression**
```javascript
const square = function(number) { return number * number }
```

**Function() constructor**
```javascript
const sum = new Function('a', 'b', 'return a + b');
```

#### Execution context

Every function has its local execution context which is created once the JS engine encounters a function call. Inside the local execution context, the JS engine will create an `arguments` object and a `this` property.

`this` - is a property of an execution context that, in **non–strict mode**, is always a reference to an object and in **strict mode** can be any value.

**Global context**
Outside of any function, `this` refers to the global object whether in **strict mode** or not.
Global object is `window` in web browsers, `globalThis` in any env.

**Function execution context**
- **Function Invocation** (operator `()`) - `this` refers to global object in **non-strict mode**, and `undefined` in **strict mode**.
- **Method Invocation** - `this` refers to object.
- **Constructor invocation** - When a function is invoked as a constructor with the `new` keyword this takes the value of the object being constructed.
- `apply`, `call`

Note that in **non–strict mode**, with call and apply, if the value passed as this is not an object, an attempt will be made to convert it to an object. Values `null` and `undefined` become the global object. Primitives like `7` or `'foo'` will be converted to an Object using the related constructor, so the primitive number `7` is converted to an object as if by `new Number(7)` and the string `'foo'` to an object as if by `new String('foo')`, e.g.

**Classes execution context**
Classes behaviors similar to functions, since classes are functions under the hood.
The body of a `class` is executed in **strict mode**.
Class methods are properties of prototype. Static methods are properties of the class itself.

**Arrow functions execution context**
In arrow functions, `this` retains the value of the enclosing lexical context's `this`. In global code, it will be set to the global object.

**Event handlers execution context**
When a function is used as an event handler, its this is set to the element on which the listener is placed (some browsers do not follow this convention for listeners added dynamically with methods other than `addEventListener()`).
When the code is called from an inline on-event handler, its this is set to the DOM element on which the listener is placed.


## Memory Management

#### Memory life cycle
1. Allocate memory
2. Use memory
3. Release memory

#### Stack: Static memory allocation
A **stack** is a data structure that JavaScript uses to store static data. Static data is data where the engine knows the size at compile time. In JavaScript, this includes primitive values (strings, numbers, booleans, undefined, and null) and references, which point to objects and functions.

The process of allocating memory right before execution is known as **static memory allocation**.

Because the engine allocates a fixed amount of memory for these values, there is a limit to how large primitive values can be.

#### Heap: Dynamic memory allocation
The **heap** is a different space for storing data where JavaScript stores objects and functions.

Unlike the **stack**, the engine doesn't allocate a fixed amount of memory for these objects. Instead, more space will be allocated as needed.

Allocating memory this way is also called **dynamic memory allocation**.


## Built-in objects

#### Values
- null
- undefined
- Infinity
- NaN
- globalThis

#### Functions
- eval()
- uneval() 
- isFinite()
- isNaN()
- parseFloat()
- parseInt()
- encodeURI()
- encodeURIComponent()
- decodeURI()
- decodeURIComponent()

#### Fundamental objects
- Object
- Function
- Boolean
- Symbol

#### Error objects
- Error
- AggregateError 
- EvalError
- InternalError
- RangeError
- ReferenceError
- SyntaxError
- TypeError
- URIError

#### Numbers and dates
- Number
- BigInt
- Math
- Date

#### Text processing
- String
- RegExp

#### Indexed collections
- Array
- Int8Array
- Uint8Array
- Uint8ClampedArray
- Int16Array
- Uint16Array
- Int32Array
- Uint32Array
- Float32Array
- Float64Array
- BigInt64Array
- BigUint64Array

#### Keyed collections
- Map
- Set
- WeakMap
- WeakSet

#### Structured data
- ArrayBuffer
- SharedArrayBuffer
- Atomics
- DataView
- JSON

#### Control abstraction objects
- Promise
- Generator
- GeneratorFunction
- AsyncFunction
- AsyncGenerator
- AsyncGeneratorFunction

#### Reflection
- Reflect
- Proxy

#### Other
- Intl
- WebAssembly
- arguments


## ECMAScript

##### ES5 (2009)
- Strict mode `'use strict';`
- Accessors (Getters and Setters)
- Reserved words as property keys
- Legal trailing commas
- Multiline string literals
- New Functionality (new methods in `Object`, `Array`, `Date` and `String.prototype.trim`, `Function.prototype.bind`)
- JSON support

##### ES6 (ES2015)
- Class
- Promise
- `let`, `const`
- Arrow functions ``` () => {} ```
- Default arguments
- Template Literals ``` `result is ${a + b}` ```
- Array destructing ``` const arr = [1, 2]; let [v1, v2] = arr; ```
- Object destructing ``` const obj = {v1: 1, v2: 2}; let {v1, v2} = obj; ```
- modules `import` and `export`
- Rest parameter ``` function f(a, b, ...theArgs) {} ```
- Spread syntax ``` myFunction(...iterableObj); [...iterableObj, '4', 'five', 6]; ```

##### ES2016
- Exponentiation Operator `**`
- `Array.prototype.includes()`

##### ES2017
- `async`, `await` - cleaner `Promise` syntax.
- `Object.values()` is a quick and more declarative way to extract an array of values from name–value pairs within an object.
- `Object.entries()` returns an array from an object containing name–value pairs.
- `Object.getOwnPropertyDescriptors()` method returns another object containing all property descriptors (.value, .writable, .get, .set, .configurable, .enumerable).
- `padStart()` and `padEnd()` String.prototype methods
- Trailing Commas are Permitted - they no longer raise a syntax error in object definitions, array declarations, function parameter lists, etc.
- SharedArrayBuffer and Atomics (disabled in January 2018 in response to the Spectre vulnerability.).

##### ES2018
- Object Rest/Spread Properties ``` let objClone = { ...obj }; ```
- Asynchronous iteration `for await...of`
- `Promise.prototype.finally()`
- Regular Expression improvements

##### ES2019
- `flat()` and `flatMap()` Array.prototype methods
- `Object.fromEntries()`
- `trimStart()` and `trimEnd()` String.prototype methods
- `Symbol.prototype.description` property
- `try { } catch { }` Optional catch binding
- `JSON.stringify()` well formed 
- `Array.prototype.sort()` stability
- `Function.prototype.toString()` revised
- JSON ⊂ ECMAScript (JSON Superset) - Extend ECMA-262 syntax into a superset of JSON.
 
##### ES2020
- `globalThis` - refers to `window` for browsers, `global` for Node, `self` for web workers
- `BigInt` type
- Nullish Coalescing operator `??`
- Optional Chaining operator `?.` `obj.first?.second`
- `String.prototype.matchAll()` method
- `Promise.allSettled()` method
- `for-in` Well defined order
- Dynamic `import()`
- Module Namespace Exports `export * as utils from './utils.mjs'`
- import.meta

##### ES2021 / ES12
- Logical assignment operators  `&&= ||= ??=`
- `String.replaceAll()`
- Numeric separator `const oneMillion = 1_000_000;`
- `Promise.any`
- `WeakRef`, `FinalizationRegistry`

##### ES2022
- Method `.at()` of indexable values
- RegExp match indices
- `Object.hasOwn(obj, propKey)`
- `error.cause`
- Top-level await modules
- New members of classes
