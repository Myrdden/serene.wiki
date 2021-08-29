## Core
### Atom
An Atom is a wrapper that represents a peice of state.

It can be used in one of two ways:
<a id='atom-plain'></a>
#### As a Plain Value
The most basic usage of an atom is to contain a stateful value.
<a id='atom-plain-construct'></a>
#### To Construct
```js
const value = new Atom(initial, equality);
```
Where:<br/>
<a id='atom-plain-initial'></a>
**initial**: The stateful data to be wrapped by the Atom. Can be anything one would normally assign to a variable:
```js
// A Primitive (number, string, boolean);
const value = new Atom(42);
const value = new Atom('abcde');
const value = new Atom(true);
// An Object or Array
const value = new Atom({
	a: 'one',
	b: 'two',
	c: 'three'
});
const value = new Atom([ 'a', 'b', 'c', 'd', 'e' ]);
```
> NOTE: Atoms that are Objects or Arrays have unique behaviours. See: Something
The value can also be a function, but due to the Computed Value behaviour described below, the function will need to be
wrapped in a closure.
```js
const functionToWrap = (x) => x + 1;
const value = new Atom(() => functionToWrap);
```

<a id='atom-plain-equality'></a>
**equality**: By default, whenever an Atom is set, it will always inform any reactive environments that observe it. By passing in the
equality argument, you can control when an Atom does and does not notify it's observers when it changes. The equality argument can be
one of two things:

Firstly, it can be a function with the signature of `(previousValue, nextValue) => Boolean`. When you set a value, it will be passed into this
function as `nextValue`, compared to the current value of the Atom (as `previousValue`) and if the function returns true (or truthy), then
the Atom will treat the two values as equal and hence not notify any of it's observers, preventing any of them from being refreshed.

Secondly, it can be a number between 0 and 3, these numbers stand in for very commonly used equality checks, each one more strict than the previous:
- **0**: Equivalent to `(prevousValue, nextValue) => Boolean(prevousValue) === Boolean(nextValue)`. Values are equivalent if they are either both truthy or both falsy.
- **1**: Equivalent to `(previousValue, nextValue) => prevousValue == nextValue`. Values are equal if the loose equality `==` operator says they are.
- **2**: Equivalent to `(previousValue, nextValue) => prevousValue === nextValue`. Values are equal if the strict equality `===` operator says they are.
- **3**: Equivalent to `(previousValue, nextValue) => deepEquals(previousValue, nextValue)`, where `deepEquals` is a version of the deep equality algoritm found at [epoberezkin/fast-deep-equal](http://github.com/epoberezkin/fast-deep-equal), modified slightly to account for collections which can contain atoms.

---
<a id='atom-plain-use'></a>
#### To Use
When an atom is constructed, the returned value is a function that is then used to interface with the atom.  

To get the value of the atom, the function is called with no arguments:
```js
const value = new Atom(1234);
console.log('The number in this atom is ' + value());
```
Whenever a value is accessed from an atom by calling it, it notifies whatever reactive scope it's in to observe it, and refresh whenver the value should change. Note that reactive scopes are not the same as JS function scopes, and as such any function that gets the value of an atom (unless said function wraps it in it's own reactive scope), is itself also reactive. This provides a very convenient way to extend or otherwise modify the value of an atom:  
*(See: [Effect](http://github.com/Myrdden/serene/wiki/Docs#effect))*
```js
const value = new Atom(1234);
// Can extend the value somehow
const excitingValue = () => value() + '!!!';
Effect(() => console.log(excitingValue())); // <- Will run whenever value changes, via call to excitingValue.
// Can also be used to combine multiple atoms
const otherValue = new Atom(4321);
const combinedValue = () => value() + otherValue();
Effect(() => console.log(combinedValue())); // <- Will run whenever value or otherValue changes, as both are called in combinedValue.
```

If the value wrapped by the atom is either an Array or a plain JS Object (the kind made with `{}`), you can access the properties of the internal object or array directly off of the atom function. When you do so, what you get back is itself an atom:
```js
const value = new Atom({ first: 'one', second: 'two', third: 'three' });
const secondThing = value.second; // <- Properties of atoms are also atoms
Effect(() => console.log(secondThing()));
```
This is true of any amount of nested objects within atoms, and accessing properties via bracket notation.

> NOTE: This property access is facilitated via a Proxy, which means that any properties accessed on an Atom are non-enumerable. This means that
> one cannot iterate over an Atom's properties, and things like the spread operator (`...`) used in assignment or destructuring will always
> return an empty object.

---
To set the value of an atom, it's called with an argument. This argument can be either a plain value:
```js
const value = new Atom(1234);
value(4321);
```
Or a function, which is called with the previous value as it's argument, and should return the next value.
```js
const value = new Atom(1234);
value((previous) => previous + 4321);
```
> NOTE: As with atom initialising, if you want to set the value to a function, it needs to be wrapped: `value(() => someFunction)`.
>
> Also as with atom initialising, the function used to set the next value of an atom is not reactive. Any atoms called within it
> are treated as if [omitted](http://github.com/Myrdden/serene/wiki/Docs#omit).

When the atom being set is a property of another object atom, then the notification to observers that the atom has changed will propagate up to that parent object, hence:
```js
const value = new Atom({ first: 'one', second: 'two', third: 'three' });
const secondThing = value.second;
Effect(() => console.log(value()));
secondThing('changed');
```
The Effect observing `value` will be refreshed when the value of `secondThing` is changed.

As discussed in synchronicity, when you set the value of an Atom, it's value does not actually change until the next reactive 'tick'.
This has a few important implications:

One, no matter how many times you set the value of an Atom, it will only trigger one refresh of any reactive scope observing it (In this example, [Effect](http://github.com/Myrdden/serene/wiki/Docs#effect)):
```js
const value = new Atom(1234);
Effect(() => console.log('Value is: ' + value()));
value(4321);
value(9876);
value('abcd');
value(1111);
```
What you'll see in the console when you run this is:
```
Value is: 1234
Value is: 1111
```
As you can see, the effect only runs twice. Once when we first create it, and once with the next value, which is whatever value was most recently set to when the tick occured.

Two, the return value when setting an Atom is the current (old) value, not the one set to.
```js
const value = new Atom(1234);
const returnedFromSet = value(4321);
console.log(returnedFromSet); // <- This will be 1234, NOT 4321, as the tick has not yet occurred.
```

Given this situation, the atom function when setting also accepts a second value, which can be either `true` or a callback function.
```js
const value = new Atom(1234);
const thingReturned = value(4321, true);
```
In this situation, `thingReturned` will be a Promise that will resolve to the next value (4321), instead of the current value of the atom.
```js
const value = new Atom(1234);
const thingReturned = value(4321, (nextValue) => console.log(nextValue));
```
In this situation, we've provided a callback explicitly. `thingReturned` will still be a Promise, but that Promise will also have an additional `.then()` attached to it, which will run the provided callback with the next value.

---
<a id='atom-computed'></a>
#### As a Computed Value
<a id='atom-computed-construct'></a>
#### To Construct
```js
const value = new Atom(computation, equality, initial);
```
Where:<br/>
<a id='atom-computed-computation'></a>
**computation**:

<a id='atom-computed-equality'></a>
**equality**:

<a id='atom-computed-initial'></a>
**initial**:

---
<a id='atom-computed-use'></a>
#### To Use

---
### Effect
An Effect wraps around some functionality to make it reactive, like so:
```js
const firstValue = new Atom(1);
const secondValue = new Atom(2);
const thirdValue = new Atom(3);

Effect(() => {
	const addThem = firstValue() + secondValue() + thirdValue();
	console.log(`1: ${firstValue()}, 2: ${secondValue()}, 3: ${thirdValue()}, summed: ${addThem}`);
});
```
The arrow function above, by being wrapped in a call to Effect, becomes a reactive function, and as such will observe changes on any Atom that's
accessed within it's scope. In the example above, the arrow function will be refreshed, i.e. ran again, every time the value of firstValue,
secondValue, or thirdValue changes. Combinations of Atoms and Effects which wrap around functionality that observes them are the two basic building
blocks of this framework.

#### Scope
The scope of what is and isn't reactive in this framework is different from the normal JS scope. Any plain function invoked within an Effect is
basically transparent to reactivity. Any Atoms called within this plain function will be observed by the outer Effect that invoked it, and every
time the outer Effect is refreshed, the plain function will be rerun. This is why Atoms can be nested arbitrarily deeply within any number of plain
functions and still be seen by an Effect.

Effects can also be nested inside of other Effects, in which case the scope does change. An Effect which invokes another Effect will not observe any
atoms called within the nested Effect.
```js
const first = new Atom(1);
const second = new Atom(2);
const third = new Atom(3);
const fourth = new Atom(4)

const condition = (arg) => second() === arg;

// Effect #1
Effect(() => {
  console.log(first());
  if (condition(2)) {
    // Effect #2
    Effect(() => console.log(third()));
    // Effect #3
    Effect(() => console.log(third(), fourth()));
  }
});
```
In this example, `Effect #3` observes changes to `third` and `fourth`, and will refresh when either of those two change. `Effect #2` only observes
`third`, and will only refresh on it's change. `Effect #1`, which wraps around both the aformentioned effects, does *not* observe `third` or
`fourth`, and will not respond to their changes, as they are contained within further Effects. It does observe `first`, and, via the call to
`condition()`, second.

When an Effect is refreshed, it gets cleaned, which entails it ceasing to listen to any atoms invoked within it, and then subsequently cleaning
and garbage collecting any other Effects called inside of it. As such, Effects can be used conditionally as in the example above. When the Effect
is first run, `second()` is 2, thus the conditional passes, and the other two Effects contained within it are run, and will continue to run provided
the atoms they observe change. Should `second` then be set to something other than two, though, then `Effect #1` will refresh, and in doing so,
clean and collect the two Effects nested inside of it. Then, the function is run again, the conditional fails, and neither of those two Effects are
reinvoked, hence the console logs they contain will not fire nor continue to observe their atoms.

#### Return Values & Accumulators
An Effect can be invoked with a second argument, that will be passed in as the only argument to the function the Effect wraps around. Any value
then returned from the wrapped function will be held within the Effect and passed in as the argument the next time it runs.
```js
const value = new Atom(1);
Effect((last) => {
	const next = [...last, value()];
	console.log('Values have been: ', next);
	return next;
}, []);
// The array will be past in as last on the first run,
// and then next will be passed in each subseqeuent run.
```

An Effect, when invoked, will also return the result of it's first run.
```js
const sum = Effect(() => (first() + second() + third()));
```
Note however that this value is **NOT** reactive. The Effect will only return the result of it's first run, and any subsequent runs after it is
refreshed can have different values which anything then consuming the returned value will not see. As such, it's recommended to avoid using the
return value of an Effect whenever possible, as this has very limited use cases.
Instead, should one need the return value of a reactive function to itself be reactive, use a [Computed Atom](http://github.com/Myrdden/serene/wiki/Docs#atom-computed).

### Root
As a consequence of [the internal scope](http://github.com/Myrdden/serene/wiki/Docs#scope),

## Utilities
### omit

### Cleanup

### Context

### Functor
A <a href='https://en.wikipedia.org/wiki/Functor_(functional_programming)'>Functor</a>, is, in the most JavaScript friendly terms I can concieve of, any object `x` that provides a method, which we will call `map`, such that calling `x.map(fn)` will return an object `y`, that has the same prototype as `x`, where every (enumerable) property of `y` is the result of applying `fn` to the same property in `x` (i.e. `y[prop] === fn(x[prop])` for every enumerable prop). As you may have already surmised, there is one built-in JavaScript object that is a obviously a Functor: an Array, as `Array.prototype.map` works exactly as described above.

The Functor provided by this library is a reactive implementation of this concept. To construct it, you provide it with a function and (optionally) a source:
```js
const mapped = new Functor(mapFn[, source]);
```
Where:<br/>
**mapFn**: The function to be mapped over the value of source. Takes two arguments, unlike the mapFn used by Array.prototype.map, which takes three:
 - **element**: The element to be mapped.
<li><strong>index</strong>: <strong>AN ATOM</strong> representing the index of the element in the source.
<details>
<summary><em>Why?</em></summary>

This is exposed as an Atom because the Functor assumes by default that mapFn is functionally pure, that is, for any element, mapFn(element) will always produce the same value. As such, the Functor assumes that if it's already calulated mapFn(element), it doesn't need to do so again, so when the source array is changed by swapping the position of two values, the Functor can change by also simply swapping those two values, without needing to recalculate them. If the index is important to the value, however, then the value of mapFn(element, index) *does* need to be recalculated, and exposing the index as an atom ensures that this only happens when it needs to. (Technically the index triggers the mapFn, not the other way around, so if the index is further embedded inside an Effect of some sort *within* mapFn, then mapFn won't be recalculated when it changes, unless the index changing would change the output of mapFn).
</details>
</li>

**source**: Any Atom, the value of which satisfies the definition of a Functor (described below). Note that the Functor is strict about the type of **source**. If a Functor is constructed with a source of one type, it will expect that source to *always* be of that type, and will throw an error if it changes.

If **source** is not provided, then the constructor will return a function, that expects you to provide a source, and will then return a Functor of the provided mapFn and the newly provided source.

> NOTE: This functionality is also provided through Atom.prototype.map

This constructor then returns a new (computed) Atom that contains the result of having mapped mapFn over source. Therefore:
```js
const atomArr = new Atom([1, 2, 3, 4, 5]);
const notAtomArr = [1, 2, 3, 4, 5];
const functor = new Functor((x) => (x + 1), atomArr);
const notFunctor = notAtomArr.map((x) => (x + 1));

functor() // => [2, 3, 4, 5, 6]
notFunctor // => [2, 3, 4, 5, 6]
```
Whenever the source atom changes, the mapped atom will also change to reflect it. In the case of an Array, the process to do this has been highly optimised, in fact the original intent of creating a dedicated Functor, instead of just using an atom like so...
```js
const atomArr = new Atom([1, 2, 3, 4, 5]);
const mapped = new Atom(() => atomArr().map((x) => (x + 1)));
```
...is that the implementation of Functor has been designed to make mapping maximally efficient. However, as this is a "Functor" and not a "MappedArrayAtom" or something of that sort, it should in theory be able to work with any object that satisfies the definition of a Functor. Unfortunately, as there's no way to actually *prove* this in JavaScript-land, this Functor does what all generics in JavaScript do, and duck-types it's way to success. Here's what a Functor will accept as it's **source** argument:
 - The built-in Array, where the result is equivalent to `source.map(mapFn)`.
 - The built-in Map, where the result is equivalent to:
 ```js
 let index = 0; const output = new Map();
 for (const [ key, val ] of source) { output.set(key, mapFn(val, index++)); }
 return output;
 ```
 - The built-in Set, where the result is equivalent to:
 ```js
 let index = 0; const output = new Set();
 for (const value of source) { output.add(mapFn(value, index++)); }
 return output;
```
 - Any Object which provides a method called `map`, where `map` is a function, that hopefully works like `Array.prototype.map` does. (Put differently, an object which is "mappable" in the same way that a Promise is "thenable", where an object is "thenable" if it provides a method called `then` that hopefully does what `Promise.prototype.then` does). The result is equivalent to `source.map(mapFn)`, as with Arrays.
 > NOTE: Keep in mind, **mapFn** takes only two arguments, `element` and `index`, and does not provide a third argument referring to the whole collection, like the mapFn used by Array.prototype.map does.

 > Also, any instance of Atom is "mappable", in that it provides a function `map`, where `atom.map(mapFn)` is equivalent to `new Functor(mapFn, atom)`

 - If none of the above are satisfied, then provided the source is still an object and not a primitive, Functor will map over the object's enumerable keys with `for .. in`. The result is equivalent to:
 ```js
 let index = 0; const output = new source.constructor();
 for (const key in source) { output[key] = mapFn(source[key], index++); }
 return output;
 ```
> NOTE: If `source.constructor` is anything other than `Object` (i.e., the kind you make with `{}`), this will almost certainly result in unpredictable and undefined behaviour. Therefore, while you *can* make Functors off of any object, it is highly recommended that you *don't*, unless said object is plain (has Object as it's constructor).

- If the source is a primitive, then the Functor will will be the result of calling `mapFn(source, () => 0);` (The Index "Atom" is still there, but always returns zero and is not reactive). At this point, it's just a computed atom.

### Atom.prototype.map
This key exists in order to satisfy the "definition" of a Functor as being something which is "mappable" by providing a method called "map". It is little more than a shortcut for a [Functor](http://github.com/Myrdden/serene/wiki/Docs#Functor), where `atom.map(mapFn)` is exactly equivalent to `new Functor(mapFn, atom)`. Note that this does not technically override `Array.prototype.map`, as calling `map` on an atom holding an array will map across the array in the same manner that Array map does, but it will instead return a computed Atom with the result, rather than a plain array. In theory, it also would not override any other `prototype.map` on any custom objects, for the same reason, provided the custom map function behaves in the same manner as `Array.prototype.map` does (and is therefore "mappable", see the docs for Functor for more on that).

### Atom.prototype.bind
As discussed in the section about property access on atoms, three functions that are present in `Function.prototype` are reserved, and not accessible on any object encapsulated by the atom. `call` and `apply` are equivalent to `Function.prototype.call` and `Function.prototype.apply`, except that they do not allow you to override `this`, but `Atom.prototype.bind` does something entirely different (which is fine, because the atom function that would be bound has it's `this` keyword reserved internally and won't let others override it, and it only takes one non-optional argument, so partial application with bind is pointless.)

`Atom.prototype.bind` is an implementation or version of the <a href='https://en.wikipedia.org/wiki/Monad_(functional_programming)#Definition'>Monad bind</a>.
As such, it takes some `Atom(x)`, and a function `(x) => y`, and gives you `Atom(y)`. This is basically a shorthand to create Computed Atoms out of other Atoms, such that:
```js
atom.bind(fn, eqFn)
```
is the same as doing:
```js
new Atom(() => fn(atom()), eqFn);
```
<details>
<summary>If you're interested, here's how Atom <em>technically</em> satisfies Monad laws, if you squint very very hard.</summary>

So, strictly speaking, the `fn` in `atom.bind(fn)`, in order for this to qualify as a Monad, must return an Atom. This requirement is not actually placed upon the function passed into bind: If `fn` does not return an atom, then it's return value is automatically turned into one before anyone else notices. As such, the end result is *as if* `fn` always returned an Atom, so with that in mind, the following should be true:
 - Left Identity:
```js
Atom(x).bind(fn) ↔ fn(x)
```
(Provided `fn` returns an Atom of it's own volition, which is assumed to be the case)
 - Right Identity:
```js
atom.bind(Atom) ↔ atom
```
 - Associativity:
```js
atom.bind((x) => fnA(x).bind(fnB)) ↔ atom.bind(fnA).bind(fnB)
```
(Provided `fnA` returns an Atom, assumed to be the case)

In general, all of these statements are true, with one very large caviat that ruins everything: Atoms can have differing equality functions, which don't change their values, but do fundimentally change how they behave. Therefore, the Monad laws are only true iff every Atom constructed by the Atom constructor and every Atom returned by a function have the same equality function. We could solve this by replacing the Atom constructor with a generic that takes an equality function and returns an Atom constructor with that equality function already bound, thus ensuring that every atom being constructed directly or via a function matches up, but we don't, and so they don't, and our beautiful functional purity is ruined. C'est la vie.
</details>