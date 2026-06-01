# Trivia Questions Catalog
- Total items: **66**

## Table of Contents

- [Q1) Preparing for Frontend Interviews](#q1-preparing-for-frontend-interviews)
- [Q2) Event Loop](#q2-event-loop)
- [Q3) Event Propagation](#q3-event-propagation)
- [Q4) Progressive Enhancement vs Graceful Degradation](#q4-progressive-enhancement-vs-graceful-degradation)
- [Q5) Explain "this"](#q5-explain-this)
- [Q6) Prototypal Inheritance](#q6-prototypal-inheritance)
- [Q7) null vs undefined vs undeclared](#q7-null-vs-undefined-vs-undeclared)
- [Q8) Closures](#q8-closures)
- [Q9) Array Methods — forEach vs map](#q9-array-methods--foreach-vs-map)
- [Q10) Call vs Apply](#q10-call-vs-apply)
- [Q11) Event Bubbling](#q11-event-bubbling)
- [Q12) Hoisting](#q12-hoisting)
- [Q13) Event Delegation](#q13-event-delegation)
- [Q14) CORS](#q14-cors)
- [Q15) Props and State](#q15-props-and-state)
- [Q16) Lifecycle Methods](#q16-lifecycle-methods)
- [Q17) Differences between various Instantiations](#q17-differences-between-various-instantiations)
- [Q18) let, var, and const](#q18-let-var-and-const)
- [Q19) Rest vs Spread Operators](#q19-rest-vs-spread-operators)
- [Q20) Resetting vs Normalizing CSS](#q20-resetting-vs-normalizing-css)
- [Q21) Block Formatting Context](#q21-block-formatting-context)
- [Q22) Anonymous Functions](#q22-anonymous-functions)
- [Q23) Attribute vs Property](#q23-attribute-vs-property)
- [Q24) Host Objects vs Native Objects](#q24-host-objects-vs-native-objects)
- [Q25) Mutable vs Immutable](#q25-mutable-vs-immutable)
- [Q26) Tag Attributes — disabled, async, defer, data-*](#q26-tag-attributes--disabled-async-defer-data-)
- [Q27) Synchronous vs Asynchronous](#q27-synchronous-vs-asynchronous)
- [Q28) Higher-Order Functions](#q28-higher-order-functions)
- [Q29) Classical vs Prototypal Inheritance](#q29-classical-vs-prototypal-inheritance)
- [Q30) Functional Programming vs OOP](#q30-functional-programming-vs-oop)
- [Q31) Lexical Scope](#q31-lexical-scope)
- [Q32) ES6 Maps over Objects](#q32-es6-maps-over-objects)
- [Q33) Sets vs Arrays](#q33-sets-vs-arrays)
- [Q34) Destructuring](#q34-destructuring)
- [Q35) ES6 Template Literals](#q35-es6-template-literals)
- [Q36) Curry Functions](#q36-curry-functions)
- [Q37) ES2015 vs ES6](#q37-es2015-vs-es6)
- [Q38) Unit vs Functional/Integration Tests](#q38-unit-vs-functionalintegration-tests)
- [Q39) Linting](#q39-linting)
- [Q40) Web Request Lifecycle](#q40-web-request-lifecycle)
- [Q41) Programming Paradigms](#q41-programming-paradigms)
- [Q42) Functional Programming](#q42-functional-programming)
- [Q43) PureComponent](#q43-purecomponent)
- [Q44) Higher-Order Components](#q44-higher-order-components)
- [Q45) React Hooks](#q45-react-hooks)
- [Q46) React Reconciliation](#q46-react-reconciliation)
- [Q47) Scaling a Website](#q47-scaling-a-website)
- [Q48) Polyfill](#q48-polyfill)
- [Q49) "use strict"](#q49-use-strict)
- [Q50) Block vs Inline Elements](#q50-block-vs-inline-elements)
- [Q51) typeof, instanceof, and Object.prototype.toString](#q51-typeof-instanceof-and-objectprototypetostring)
- [Q52) Reflow vs Repaint](#q52-reflow-vs-repaint)
- [Q53) Critical Rendering Path](#q53-critical-rendering-path)
- [Q54) Inserting DOM Elements](#q54-inserting-dom-elements)
- [Q55) SASS/LESS](#q55-sassless)
- [Q56) Micro vs Macro Tasks](#q56-micro-vs-macro-tasks)
- [Q57) Handling Memory Leaks](#q57-handling-memory-leaks)
- [Q58) HTTP GET vs POST](#q58-http-get-vs-post)
- [Q59) When to use Classical Inheritance](#q59-when-to-use-classical-inheritance)
- [Q60) When to use Prototypal Inheritance](#q60-when-to-use-prototypal-inheritance)
- [Q61) Asynchronous Calls — Callbacks, Promises, Async/Await](#q61-asynchronous-calls--callbacks-promises-asyncawait)
- [Q62) Function Declarations vs Expressions](#q62-function-declarations-vs-expressions)
- [Q63) Semantic Markup](#q63-semantic-markup)
- [Q64) Object.create vs new](#q64-objectcreate-vs-new)
- [Q65) Array slice vs splice](#q65-array-slice-vs-splice)
- [Q66) CSR vs SSR](#q66-csr-vs-ssr)

---

## Q1) Preparing for Frontend Interviews

Frontend interviews test a layered understanding of HTML, CSS, JavaScript, frameworks, performance, and system design. At Staff level the question isn't just "can you answer it?" but "can you connect the dots across the stack?" — explaining, for instance, why a CSS layout choice affects the Critical Rendering Path, or why a state-management decision shapes bundle size and TTI.

The canonical topic ladder: HTML semantics and accessibility → CSS box model, BFC, and layout systems → JS engine fundamentals (event loop, closures, prototypes) → React internals (reconciliation, hooks, fiber) → performance (CRP, reflow, memory) → system design (SSR vs CSR, scaling, micro-frontends).

### Staff-level note
Mid-level engineers answer questions in isolation; Staff engineers narrate how topics interconnect and proactively surface trade-offs before being asked.

### Quick recall
- HTML/CSS/JS fundamentals form the foundation — shaky basics always surface at Staff level
- Framework questions (React lifecycle, hooks, reconciliation) are table-stakes at mid-senior; Staff extends to architecture
- Expect system design questions about rendering strategies, performance budgets, and monorepo decisions

---

## Q2) Event Loop

The JavaScript event loop is the scheduler that enables non-blocking concurrency in a single-threaded runtime. When async work completes (timers, I/O, network), its callback is placed in a task queue; the event loop moves it to the call stack only when the stack is empty. Crucially, microtasks (Promise callbacks, `queueMicrotask`) are drained completely between each macrotask, which determines execution order and is a common source of subtle bugs in production.

```js
console.log('1');           // sync — call stack

setTimeout(() => {
  console.log('4');         // macrotask queue
}, 0);

Promise.resolve().then(() => {
  console.log('3');         // microtask queue — runs before setTimeout
});

console.log('2');           // sync — call stack
// Output: 1, 2, 3, 4
```

### Staff-level note
A mid-level answer explains the event loop mechanically; a Staff answer explains *why* long-running microtask chains (e.g., chained `.then()` without yielding) can starve rendering and how to use `scheduler.yield()` or chunked work with `MessageChannel` to keep frames smooth.

### Quick recall
- Call stack → Web APIs → callback/task queue → event loop picks up when stack is empty
- Microtasks (Promises, MutationObserver) drain fully before the next macrotask
- `setTimeout(fn, 0)` is still a macrotask; Promise `.then()` executes before it

---

## Q3) Event Propagation

Event propagation defines the path an event travels through the DOM: capturing phase (root → target), target phase, then bubbling phase (target → root). In practice almost all handlers use bubbling (default), which is what enables event delegation. Capturing handlers are registered with `addEventListener(type, handler, true)` and fire before bubbling handlers — useful in frameworks that need to intercept events before child components see them.

```js
// Bubbling (default, useCapture = false)
document.body.addEventListener('click', (e) => {
  console.log('bubbled to body:', e.target.id);
});

// Capturing — fires first
document.body.addEventListener('click', (e) => {
  console.log('captured at body:', e.target.id);
}, true);

// Stop propagation at a node — prevents parent handlers firing
button.addEventListener('click', (e) => {
  e.stopPropagation();  // stops bubbling
  // e.stopImmediatePropagation() also stops sibling handlers on same element
});
```

### Staff-level note
Mid-level answers describe bubbling and `stopPropagation`; Staff answers explain the performance trade-off of event delegation (one listener vs thousands), when `stopPropagation` creates maintenance hazards (breaking parent behavior invisibly), and how React's synthetic event system pools events at the root to normalise cross-browser behavior.

### Quick recall
- Three phases: capturing → target → bubbling
- `addEventListener(type, handler, true)` registers a capturing listener
- `stopPropagation` halts traversal; `preventDefault` halts default browser action — they are independent

---

## Q4) Progressive Enhancement vs Graceful Degradation

Progressive Enhancement starts from a universally accessible baseline (semantic HTML, no JavaScript required for core content) and layers in richer experiences for capable environments. Graceful Degradation builds the full-featured experience first and then ensures fallbacks exist for older or less capable clients. The philosophical difference matters for architecture: PE makes accessibility and SEO structural, not retrofitted; GD makes them catch-up work.

At scale, PE aligns better with SSR/SSG strategies because the HTML layer is meaningful without JavaScript, making it resilient to JS failures and friendly to crawlers. GD is common in internal enterprise tools where the target environment is known and controlled.

### Staff-level note
Mid-level answers define each term; Staff answers frame which strategy unlocks better Core Web Vitals (PE naturally ships less JS on first load), and how CSS feature queries (`@supports`) and `<picture>` / `srcset` are PE primitives already built into browsers.

### Quick recall
- PE: baseline first, enhance upward — content-first, aligns with mobile-first and SSR
- GD: full experience first, degrade downward — more common in controlled enterprise contexts
- PE is the safer default for public-facing products with diverse user agents

---

## Q5) Explain "this"

`this` in JavaScript is not lexically bound — it is determined at call time by how the function is invoked, not where it is defined. The six binding rules in priority order: `new` binding → explicit binding (`call`/`apply`/`bind`) → implicit binding (method call on an object) → default binding (global or `undefined` in strict mode). Arrow functions are the exception: they capture `this` from the enclosing lexical scope at definition time and cannot be rebound.

```js
const obj = {
  name: 'example',
  regular() { return this.name; },           // this = obj at call time
  arrow: () => { return this?.name; },       // this = outer lexical scope (e.g. window/undefined)
};

obj.regular();    // 'example'
obj.arrow();      // undefined (arrow inherits outer this)

const fn = obj.regular;
fn();             // undefined (strict) or window.name (non-strict) — lost binding
fn.bind(obj)();   // 'example' — explicit binding
```

### Staff-level note
Mid-level answers list the rules; Staff answers explain why accidental `this` loss is a common React bug (passing a class method as a prop without binding) and why arrow functions as class fields (`handleClick = () => {}`) exist precisely to avoid it — at the cost of creating per-instance function objects instead of shared prototype methods.

### Quick recall
- `this` is dynamic for regular functions, lexically fixed for arrow functions
- Arrow functions cannot be rebound with `call`, `apply`, or `bind`
- In strict mode, default binding is `undefined` not the global object

---

## Q6) Prototypal Inheritance

Every JavaScript object has an internal `[[Prototype]]` link. When you access a property, the engine walks the prototype chain until it finds it or reaches `null`. This is not syntactic sugar — ES6 `class` syntax compiles down to prototype manipulation. The prototype chain enables memory-efficient method sharing: methods live on the prototype once, not copied per instance.

```js
const animal = {
  speak() {
    return `${this.name} makes a sound`;
  }
};

const dog = Object.create(animal);  // dog.__proto__ === animal
dog.name = 'Rex';
dog.speak();  // 'Rex makes a sound' — walks up the chain

// ES6 class is syntax over the same mechanism
class Cat extends Object.create(animal).constructor {}
// Under the hood: Cat.prototype.__proto__ === animal
```

### Staff-level note
Mid-level answers explain `__proto__` lookups; Staff answers raise prototype pollution as a security concern (assigning to `Object.prototype` affects all objects), explain why `Object.create(null)` is used for pure dictionaries (no inherited `toString`, `hasOwnProperty` etc.), and know that class syntax still has dynamic dispatch — method calls are not inlined.

### Quick recall
- Property lookup walks the `[[Prototype]]` chain, stopping at `null`
- `Object.create(proto)` directly sets the prototype without a constructor
- ES6 classes are syntactic sugar — internally still prototype chains

---

## Q7) null vs undefined vs undeclared

These represent three distinct states. `undefined` means a variable was declared but never assigned — it is the engine's default. `null` is an intentional programmer signal meaning "no value here" — it is an explicit assignment. Undeclared means no binding exists in any scope; accessing it throws a `ReferenceError` (except inside `typeof`, which returns `"undefined"` safely).

```js
let x;
console.log(x);           // undefined — declared, not assigned
console.log(typeof x);    // "undefined"

let y = null;
console.log(y);           // null — intentional empty value
console.log(typeof y);    // "object" — historical bug in the spec, not fixable

console.log(typeof z);    // "undefined" — safe even if z is undeclared
console.log(z);           // ReferenceError — unsafe access of undeclared variable
```

### Staff-level note
Mid-level answers define the three terms; Staff answers explain that `typeof null === "object"` is a legacy spec bug, that APIs should use `undefined` for optional absent values and `null` for intentional empty references (aligns with JSON serialisation where `null` is a valid value but `undefined` is omitted), and that TypeScript `strictNullChecks` makes this distinction structural.

### Quick recall
- `undefined`: declared, no value assigned — engine default
- `null`: explicitly assigned empty reference — programmer intent
- Undeclared: no variable binding exists — `ReferenceError` on access

---

## Q8) Closures

A closure is a function that retains a reference to its outer lexical environment even after the outer function has returned. This enables private state, partial application, and module patterns. Closures don't copy values — they hold live references, which is why the classic loop-with-`var` bug captures the final value of `i`.

```js
function makeCounter(start = 0) {
  let count = start;           // private — not accessible from outside
  return {
    increment: () => ++count,
    decrement: () => --count,
    value: () => count,
  };
}

const counter = makeCounter(10);
counter.increment(); // 11
counter.increment(); // 12
counter.value();     // 12 — count persists in closure

// Classic bug: var in loop captures the same binding
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // logs 3, 3, 3 — not 0, 1, 2
}
// Fix: use let (block scope) or wrap in IIFE
```

### Staff-level note
Mid-level answers explain what a closure is; Staff answers discuss closure memory implications (the entire outer scope environment is kept alive, preventing GC), patterns like the module pattern that leverage closures for information hiding, and how React hooks use closures internally — a stale closure over state in `useEffect` is one of the most common senior-level bugs.

### Quick recall
- Closure = function + reference to its outer lexical environment
- Holds live references, not copies — mutations in outer scope are visible inside
- Stale closures in React hooks (capturing old state/props) are a common production bug

---

## Q9) Array Methods — forEach vs map

`forEach` iterates for side effects and returns `undefined`. `map` transforms each element and returns a new array of the same length. The choice signals intent: `map` in a pipeline implies transformation; `forEach` implies side effects. Using `map` when you discard the return value is a code smell — it creates a garbage array and signals misunderstood intent to the reader.

```js
const prices = [10, 20, 30];

// forEach — for side effects, no return value
prices.forEach(p => console.log(p * 1.1));  // undefined returned

// map — transformation, produces new array
const withTax = prices.map(p => p * 1.1);  // [11, 22, 33]

// filter + map pipeline — idiomatic functional style
const discounted = prices
  .filter(p => p > 10)
  .map(p => p * 0.9);  // [18, 27]

// reduce is the generalisation — can implement map and filter
const doubled = prices.reduce((acc, p) => [...acc, p * 2], []);
```

### Staff-level note
Mid-level answers explain return values; Staff answers explain that `map` should be a pure transformation (no side effects), discuss why `flatMap` replaced the `map().flat()` pattern for efficiency, and know when to reach for `reduce` to avoid multi-pass array traversals in hot paths.

### Quick recall
- `forEach` returns `undefined`; use it for side effects only
- `map` returns a new array of equal length; use it for transformations
- Never use `map` and discard the result — use `forEach` instead

---

## Q10) Call vs Apply

Both `call` and `apply` invoke a function immediately with an explicit `this` binding. The difference is argument passing: `call` takes individual arguments; `apply` takes an array. With ES6 spread (`fn.call(ctx, ...args)`), `apply` is rarely needed for its array-spreading purpose, but both remain relevant for explicit context binding. `bind` differs in that it returns a new function rather than invoking immediately.

```js
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}

const user = { name: 'Alice' };

greet.call(user, 'Hello', '!');       // 'Hello, Alice!'
greet.apply(user, ['Hello', '!']);    // 'Hello, Alice!' — same result
greet.bind(user)('Hello', '!');       // 'Hello, Alice!' — deferred invocation

// apply is useful for variadic built-ins
const nums = [3, 1, 4, 1, 5];
Math.max.apply(null, nums);           // 5 (ES6: Math.max(...nums) is cleaner)
```

### Staff-level note
Mid-level answers describe argument syntax; Staff answers connect `call`/`apply` to borrowing methods across prototype chains (`Array.prototype.slice.call(arguments)`), explain how this pattern was superseded by `Array.from` and rest params, and note that `Function.prototype.bind` creates a bound function with potential identity issues in React render (causing child re-renders).

### Quick recall
- `call(thisArg, arg1, arg2)` — individual arguments
- `apply(thisArg, [arg1, arg2])` — arguments as array
- `bind(thisArg)` — returns new function, does not invoke immediately

---

## Q11) Event Bubbling

Event bubbling is the phase where an event, after reaching its target element, propagates upward through each ancestor in the DOM tree until it reaches the `window`. This is the default propagation direction and enables event delegation — a fundamental pattern for performance. Understanding bubbling is prerequisite to understanding why attaching one listener to a `<ul>` instead of one per `<li>` matters at scale.

```js
// Event delegation using bubbling
document.querySelector('#list').addEventListener('click', (e) => {
  const item = e.target.closest('li[data-id]');
  if (!item) return;
  handleItemClick(item.dataset.id);
});

// stopPropagation — prevent bubbling past this node
document.querySelector('#modal').addEventListener('click', (e) => {
  e.stopPropagation();  // clicks inside modal don't reach the overlay dismiss handler
});
```

### Staff-level note
Mid-level answers describe upward propagation; Staff answers know that `stopPropagation` is often a design smell (it creates invisible coupling between components), and that in large component trees — especially with portals in React — event bubbling through the DOM tree and through the React component tree are not the same thing, which causes subtle bugs with event delegation on portals.

### Quick recall
- Bubbling: event fires on target then propagates upward to `window`
- Almost all events bubble; `focus`, `blur`, and media events do not
- Foundation of event delegation — enables handling dynamic child elements efficiently

---

## Q12) Hoisting

Hoisting is the JavaScript engine's behaviour of processing declarations before executing code. `var` declarations are hoisted and initialised to `undefined`. Function declarations are hoisted fully — both declaration and body — so they can be called before they appear in source. `let` and `const` are hoisted but not initialised, creating a Temporal Dead Zone (TDZ) from the top of the block until the declaration line — accessing them in the TDZ throws a `ReferenceError`.

```js
console.log(a);   // undefined — var hoisted, initialised to undefined
var a = 5;

hoisted();        // 'works' — function declaration fully hoisted
function hoisted() { console.log('works'); }

console.log(b);   // ReferenceError — in TDZ
let b = 10;

// Class declarations also have TDZ
const obj = new MyClass();  // ReferenceError
class MyClass {}
```

### Staff-level note
Mid-level answers explain that `var` is hoisted to `undefined`; Staff answers explain the Temporal Dead Zone in depth (the binding exists in scope but is uninitialised, which is different from undeclared), why `let`/`const` TDZ is a deliberate design to catch use-before-define bugs at runtime, and how hoisting affects module evaluation order in circular dependency scenarios.

### Quick recall
- `var`: hoisted to `undefined` — can read before declaration, gets `undefined`
- Function declarations: fully hoisted including body — callable before definition
- `let`/`const`: hoisted but in TDZ — `ReferenceError` if accessed before declaration

---

## Q13) Event Delegation

Event delegation attaches a single event listener to a parent element to handle events from all current and future descendant elements, relying on event bubbling to deliver the event. It is the standard solution for lists, tables, or any container with dynamic children — instead of attaching `n` listeners (one per item), you attach one. Memory usage is lower and there is no need to reattach listeners when new children are inserted.

```js
const list = document.getElementById('todo-list');

list.addEventListener('click', (e) => {
  // Identify which child was the actual target
  const deleteBtn = e.target.closest('[data-action="delete"]');
  if (!deleteBtn) return;

  const item = deleteBtn.closest('li');
  item.remove();  // Works for dynamically added items too
});

// Adding new items requires no extra listener setup
function addItem(text) {
  const li = document.createElement('li');
  li.innerHTML = `${text} <button data-action="delete">×</button>`;
  list.appendChild(li);
}
```

### Staff-level note
Mid-level answers describe the pattern; Staff answers quantify the benefit (a table with 10,000 rows needs 1 listener vs 10,000), explain why `closest()` is safer than checking `e.target` directly (the actual click may land on a child of the intended element), and know that delegation breaks down for non-bubbling events (`focus`, `blur`) where you need the capture phase or `focusin`/`focusout` instead.

### Quick recall
- One parent listener handles events from all current and future children
- Uses `e.target` + `closest()` to identify the actual source element
- Does not work for non-bubbling events — use capture phase or bubbling equivalents (`focusin`)

---

## Q14) CORS

Cross-Origin Resource Sharing (CORS) is a browser security mechanism built on top of the Same-Origin Policy. When a page at `https://app.example.com` makes a fetch to `https://api.example.com`, the browser blocks the response unless the server includes the `Access-Control-Allow-Origin` response header. For non-simple requests (e.g., `PUT`, `DELETE`, or custom headers), the browser first sends a preflight `OPTIONS` request to confirm the server allows it. CORS is enforced by the browser only — server-to-server requests are not affected.

```js
// Server must respond with:
// Access-Control-Allow-Origin: https://app.example.com
// Access-Control-Allow-Methods: GET, POST, PUT
// Access-Control-Allow-Headers: Content-Type, Authorization
// Access-Control-Allow-Credentials: true  (if sending cookies)

// Client: credentials must be explicitly opted in
fetch('https://api.example.com/data', {
  credentials: 'include',  // sends cookies cross-origin
});

// Preflight is triggered by: non-simple methods, custom headers,
// or Content-Type other than application/x-www-form-urlencoded, multipart/form-data, text/plain
```

### Staff-level note
Mid-level answers describe CORS headers; Staff answers explain the preflight performance cost (doubles round-trips for state-changing requests), how to cache preflight responses with `Access-Control-Max-Age`, the difference between credentialed and non-credentialed requests, and why `Access-Control-Allow-Origin: *` and `Allow-Credentials: true` cannot be combined by design.

### Quick recall
- CORS is browser-enforced — the server must opt in with `Access-Control-Allow-Origin`
- Preflight (`OPTIONS`) fires for non-simple requests — adds latency; cache with `Max-Age`
- `credentials: 'include'` requires explicit `Allow-Credentials: true` and a specific origin, not `*`

---

## Q15) Props and State

Props are the external interface of a component — immutable within that component and owned by the parent. State is internal, mutable, and triggers re-renders when changed. The key architectural decision is knowing which layer owns data: state that influences multiple sibling components must be lifted to a common ancestor; state that is purely local (UI toggle, input value before submit) should stay in the component. Over-lifting state is a common source of unnecessary re-renders across the tree.

```tsx
// Props — parent-owned, read-only in child
function Button({ label, onClick }: { label: string; onClick: () => void }) {
  return <button onClick={onClick}>{label}</button>;
}

// State — component-owned, mutable
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>{count}</p>
      <Button label="+" onClick={() => setCount(c => c + 1)} />
    </div>
  );
}
```

### Staff-level note
Mid-level answers describe props as immutable and state as mutable; Staff answers frame the ownership question — "who needs to read and write this value?" — as the key design decision, explain why derived state from props (computing values in render rather than syncing with `useEffect`) is almost always correct, and know the render-waterfall cost of prop drilling vs context vs state management libraries.

### Quick recall
- Props: parent-owned, immutable in child, one-way data flow downward
- State: component-owned, mutable, causes re-render on change
- Lift state to the nearest common ancestor of all consumers; avoid over-lifting

---

## Q16) Lifecycle Methods

React component lifecycle maps to three phases: mounting (initial render), updating (state/prop changes), and unmounting (removal from DOM). In class components this is explicit (`componentDidMount`, `componentDidUpdate`, `componentWillUnmount`). In functional components, `useEffect` unifies all three with a dependency array controlling when the effect runs and an optional cleanup function for unmount. The mental model shift is from "lifecycle events" to "synchronisation with external systems."

```tsx
// Functional equivalent covering all lifecycle phases
useEffect(() => {
  // Runs after mount, and after each render where [userId] changed
  const subscription = subscribeToUser(userId);

  return () => {
    // Cleanup: runs before next effect, and on unmount
    subscription.unsubscribe();
  };
}, [userId]);  // dependency array — empty [] = mount/unmount only

// componentDidMount equivalent
useEffect(() => { fetchData(); }, []);

// componentDidUpdate with previous value check
useEffect(() => {
  if (prevId !== id) { loadNewResource(id); }
}, [id]);
```

### Staff-level note
Mid-level answers list lifecycle methods; Staff answers explain why `componentWillReceiveProps` was deprecated (it conflated render and commit phases, breaking Concurrent Mode), why `getDerivedStateFromProps` is static (no access to `this`), and the key principle: effects synchronise with external systems — if there is no external system to sync, `useEffect` is probably not needed.

### Quick recall
- Mount: `componentDidMount` / `useEffect(() => {}, [])`
- Update: `componentDidUpdate` / `useEffect(() => {}, [dep])`
- Unmount: `componentWillUnmount` / cleanup return from `useEffect`

---

## Q17) Differences between various Instantiations

`function Person() {}` is a function declaration — it defines a reusable blueprint but executes nothing. `var person = Person()` invokes it as a regular function, assigning its return value (likely `undefined`) to `person` — no object is created unless `return` explicitly returns one. `var person = new Person()` invokes it as a constructor: a new empty object is created, its `[[Prototype]]` is set to `Person.prototype`, `this` inside the function refers to that new object, and the object is returned implicitly.

```js
function Person(name) {
  this.name = name;
}
Person.prototype.greet = function() { return `Hi, I'm ${this.name}`; };

const a = Person('Alice');      // undefined — 'this' is global/undefined in strict mode
                                 // side effect: window.name = 'Alice' in sloppy mode!

const b = new Person('Bob');    // { name: 'Bob' }
b.greet();                      // "Hi, I'm Bob" — inherits from Person.prototype

// ES6 class enforces new — calling without new throws TypeError
class PersonClass {
  constructor(name) { this.name = name; }
}
PersonClass('Carol');  // TypeError: Class constructor cannot be invoked without 'new'
```

### Staff-level note
Mid-level answers describe what each syntax does; Staff answers explain the dangerous side effect of calling a constructor without `new` in sloppy mode (polluting the global object), why ES6 `class` was designed to throw if called without `new` as a safeguard, and how `new.target` meta-property lets a function detect whether it was called with `new`.

### Quick recall
- `function Person(){}` — declaration only, nothing executed
- `Person()` — regular call, return value assigned; `this` is NOT a new object
- `new Person()` — allocates new object, sets prototype, binds `this`, implicitly returns the object

---

## Q18) let, var, and const

`var` is function-scoped and hoisted to `undefined` — it leaks out of blocks like `if` and `for`. `let` is block-scoped and in the TDZ until its declaration — safer in loops and conditionals. `const` is block-scoped and cannot be reassigned, but the binding is not deep-frozen — object properties and array elements are still mutable. The practical rule: prefer `const` by default; use `let` when you must reassign; never use `var` in modern code.

```js
// var leaks from block scope
if (true) { var leaked = 'I escape'; }
console.log(leaked); // 'I escape' — oops

// let is block-scoped
if (true) { let safe = 'contained'; }
console.log(safe); // ReferenceError

// const prevents reassignment, not mutation
const config = { debug: false };
config.debug = true;   // allowed — property mutation
config = {};           // TypeError — reassignment blocked

// let in for-loop creates a new binding per iteration
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // 0, 1, 2 ✓
}
```

### Staff-level note
Mid-level answers describe scope rules; Staff answers explain why `const` as a default is a communication tool (it signals "this binding doesn't change"), how `var` in loops captures by reference causing classic closure bugs, the performance implication being negligible, and why TypeScript's `readonly` arrays/objects complement `const` for genuine immutability at compile time.

### Quick recall
- `var`: function-scoped, hoisted to `undefined`, avoid in modern code
- `let`: block-scoped, TDZ, use when value must change
- `const`: block-scoped, no reassignment, objects/arrays still mutable — prefer as default

---

## Q19) Rest vs Spread Operators

Both use `...` syntax but in opposite directions: rest *collects* multiple values into an array; spread *expands* an iterable into individual values. Rest appears in function parameter lists and destructuring patterns. Spread appears in function call arguments, array literals, and object literals. Object spread (`{...obj}`) performs a shallow clone, which matters when properties are objects themselves.

```js
// Rest — collects remaining arguments into array
function log(level, ...messages) {
  console.log(`[${level}]`, messages.join(' '));
}
log('INFO', 'user', 'logged', 'in');  // [INFO] user logged in

// Spread in function calls
const nums = [1, 5, 3];
Math.max(...nums);  // 5

// Object spread — shallow clone + override
const defaults = { theme: 'dark', lang: 'en', debug: false };
const config = { ...defaults, debug: true };  // { theme: 'dark', lang: 'en', debug: true }

// Array spread
const merged = [...array1, ...array2];  // concatenation without mutation
```

### Staff-level note
Mid-level answers describe syntax; Staff answers emphasise that object spread is a *shallow* clone — nested objects are still shared references, which is a common source of Redux reducer bugs when people think they've created a new state tree but mutated a nested object. For deep cloning, `structuredClone` (modern) or libraries like Immer are needed.

### Quick recall
- Rest: `fn(...args)` in parameters — collects into array
- Spread: `fn(...arr)` in calls, `[...arr]`, `{...obj}` in literals — expands into individual values
- Object spread is shallow — nested objects share references with the source

---

## Q20) Resetting vs Normalizing CSS

CSS reset (e.g., Meyer Reset) strips all browser default styles to zero, giving a blank canvas. CSS normalize (e.g., `normalize.css`) preserves useful browser defaults while correcting inconsistencies across browsers. The choice affects baseline CSS weight, how much you must re-declare, and how opinionated your design system is. Most modern component libraries ship with their own normalization scoped to their components, making global resets less necessary than they were in the jQuery era.

```css
/* Reset approach — everything zeroed */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Normalize approach — fix inconsistencies, preserve sensible defaults */
/* e.g., normalize.css ensures <h1> in <section> has correct font size cross-browser */
/* rather than removing heading styles entirely */

/* Modern baseline — CSS Layers let you scope resets */
@layer reset {
  *, *::before, *::after { box-sizing: border-box; }
  body { margin: 0; line-height: 1.5; }
}
```

### Staff-level note
Mid-level answers describe the two approaches; Staff answers frame this as a design system decision — resets force you to define every style explicitly (expensive but consistent), normalize gives you browser-tested defaults (faster to start, may create surprises). In a design token system with a component library, a minimal reset (`box-sizing` + `margin: 0`) is usually sufficient; full resets belong in zero-dependency HTML projects.

### Quick recall
- Reset: strips everything to zero — maximum control, maximum CSS to write
- Normalize: corrects cross-browser inconsistencies, preserves useful defaults
- Modern projects typically use a minimal custom baseline rather than full reset or normalize

---

## Q21) Block Formatting Context

A Block Formatting Context (BFC) is an independent layout region in CSS where block-level elements are laid out, and floats and margins do not bleed in or out. Creating a BFC on a container is the canonical fix for float containment ("clearfix"), collapsing margins, and preventing overlap with floated elements. Understanding BFC is fundamental to understanding why certain CSS properties like `overflow: hidden` fix float bugs.

```css
/* Triggers that create a new BFC */
.container {
  overflow: hidden;      /* classic clearfix */
  /* or: */
  display: flow-root;    /* modern, explicit, no side effects */
  /* or: display: flex / grid / inline-block */
  /* or: position: absolute / fixed */
  /* or: float: left / right */
}

/* BFC prevents margin collapse */
.parent { overflow: hidden; }  /* creates BFC — child margin stays inside */
.child  { margin-top: 20px; }  /* without BFC parent, this collapses with parent margin */
```

### Staff-level note
Mid-level answers list what triggers a BFC; Staff answers explain the two main practical consequences — float containment and margin collapse prevention — know that `display: flow-root` was added specifically as a side-effect-free BFC trigger (unlike `overflow: hidden` which clips content), and can relate BFC to the stacking context concept for `z-index` reasoning.

### Quick recall
- BFC creates an isolated layout region — floats and margins don't escape
- `display: flow-root` is the modern, clean BFC trigger with no side effects
- BFC prevents margin collapse between parent and first/last child elements

---

## Q22) Anonymous Functions

Anonymous functions are functions without a named identifier. They are the default in function expressions, arrow functions, and callbacks. They are useful for short-lived, single-use operations passed as arguments. The trade-off is debuggability: anonymous functions show as `(anonymous)` in stack traces, making errors harder to trace in production. Named function expressions (`const fn = function namedFn() {}`) give you the best of both worlds.

```js
// Anonymous — convenient but opaque in stack traces
setTimeout(function() { doWork(); }, 1000);
[1,2,3].map(x => x * 2);

// Named function expression — easier debugging
const handleClick = function handleClick(event) {
  // 'handleClick' appears in stack traces and profiler
  processEvent(event);
};

// IIFE — immediately invoked, anonymous, creates isolated scope
(function() {
  const localVar = 'contained';
})();

// Arrow function — always anonymous, cannot be named directly
const double = x => x * 2;  // variable name used in traces, but the function itself is anonymous
```

### Staff-level note
Mid-level answers describe use cases; Staff answers raise the observability concern (anonymous functions in stack traces during production incidents make RCA harder), recommend named function expressions for any handler that might appear in error reporting, and note that arrow functions cannot be used as constructors or generators — they are strictly callbacks and method shorthands.

### Quick recall
- Anonymous functions have no name — concise but produce `(anonymous)` in stack traces
- Named function expressions are better for complex callbacks — name appears in profiler/debugger
- Arrow functions are always anonymous and cannot be constructors

---

## Q23) Attribute vs Property

Attributes are defined in HTML and represent the initial state serialised in markup. Properties are JavaScript DOM object fields that represent the live current state. They start in sync but diverge after user interaction or JavaScript mutation. `getAttribute('value')` on an `<input>` returns the initial HTML value; `.value` returns what the user typed. This distinction matters when building form libraries, custom elements, or diffing engines.

```js
// HTML: <input id="name" value="Alice" type="text">
const input = document.getElementById('name');

// Initial state — attribute and property in sync
input.getAttribute('value');  // 'Alice'
input.value;                   // 'Alice'

// After user types 'Bob':
input.getAttribute('value');  // 'Alice' — attribute unchanged
input.value;                   // 'Bob'  — property reflects live state

// setAttribute updates the attribute but resets visual state
input.setAttribute('value', 'Carol');  // resets default; .value still 'Bob' until re-render

// Boolean attributes — presence = true, absence = false
// <button disabled>
button.getAttribute('disabled');  // '' (empty string) — attribute present
button.disabled;                   // true — property is boolean
```

### Staff-level note
Mid-level answers describe the divergence after user interaction; Staff answers explain why React uses `value` property (not `value` attribute) for controlled inputs — it needs to synchronise with JavaScript state, and attributes don't reflect live values. Also: custom elements follow specific attribute-to-property reflection rules, and incorrect handling of boolean attributes (`disabled=""` vs `disabled="false"`) is a common accessibility bug.

### Quick recall
- Attributes: HTML source representation, static after parse (use `getAttribute`)
- Properties: DOM JS object, live, reflects current state
- After user interaction, `input.value` (property) diverges from `input.getAttribute('value')` (attribute)

---
