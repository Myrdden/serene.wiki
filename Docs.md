## Core
### Signal
A Signal is a wrapper that takes some peice of data and turns it into a reactive atom.
#### To Construct
```js
const value = new Signal(initial, equality);
```
Where:  
<a id='signal-construct-initial'></a>
**initial**: The data to be wrapped in a signal. Can be either a plain value:
```js
const value = new Signal(42);
```
Or, it can be a function, which takes no arguments, and will return the value to be wrapped:
```js
const value = new Signal(() => maybeSomeVariable + 42);
```
> NOTE: The function that is passed in to initialise a signal is **NOT** executed in a reactive context.  
> Any reactive value that is accessed inside of a signal initialising function is treated as if [omitted](http://github.com/Myrdden/serene/wiki/Docs#omit)

Given the functional argument, if you want the value of the signal to be a function itself, it will need to be wrapped in another function.
```js
const functionValue = new Signal(() => someFunction);
```
---
<a id='signal-construct-equality'></a>
**equality**: By default, whenever a signal is set, it will always inform any sockets that observe it. By passing in the equality argument,
you can control when a Signal does and does not notify it's observers when it changes. The equality argument can be one of two things:

Firstly, it can be a function with the signature of `(previousValue, nextValue) => Boolean`. When you set a value, it will be passed into this
function as `nextValue`, compared to the current value of the Signal (as `previousValue`) and if the function returns true (or truthy), then
the Signal will treat the two values as equal and hence not notify any of it's observers, preventing any of them from being refreshed.

Secondly, it can be a number between 0 and 3, these numbers stand in for very commonly used equality checks, each one more strict than the previous:
- **0**: Equivalent to `(prevousValue, nextValue) => Boolean(prevousValue) === Boolean(nextValue)`. Values are equivalent if they are either both truthy or both falsy.
- **1**: Equivalent to `(previousValue, nextValue) => prevousValue == nextValue`. Values are equal if the loose equality `==` operator says they are.
- **2**: Equivalent to `(previousValue, nextValue) => prevousValue === nextValue`. Values are equal if the strict equality `===` operator says they are.
- **3**: Equivalent to `(previousValue, nextValue) => deepEquals(previousValue, nextValue)`, where `deepEquals` is a version of the deep equality algoritm found at [epoberezkin/fast-deep-equal](http://github.com/epoberezkin/fast-deep-equal), modified slightly to account for collections which can contain signals.

Calling this constructor will return a signal function wrapping around the provided value.
---
#### To Use
When a signal is constructed, the returned value is a function that is then used to interface with the signal.  

To get the value of the signal, the function is called with no arguments:
```js
const value = new Signal(1234);
console.log('The number in this signal is ' + value());
```
Whenever a value is accessed from a signal by calling it, it notifies whatever reactive scope it's in to observe it, and refresh whenver the value should change. Note that reactive scopes are not the same as JS function scopes, and as such any function that gets the value of a signal (unless said function wraps it in it's own reactive scope), is itself also reactive. This provides a very convenient way to extend or otherwise modify the value of a signal:  
*(See: [Effect](http://github.com/Myrdden/serene/wiki/Docs#effect))*
```js
const value = new Signal(1234);
// Can extend the value somehow
const excitingValue = () => value() + '!!!';
Effect(() => console.log(excitingValue())); // <- Will run whenever value changes, via call to excitingValue.
// Can also be used to combine multiple signals
const otherValue = new Signal(4321);
const combinedValue = () => value() + otherValue();
Effect(() => console.log(combinedValue())); // <- Will run whenever value or otherValue changes, as both are called in combinedValue.
```

If the value wrapped by the signal is either an Array or a plain JS Object (the kind made with `{}`), you can access the properties of the internal object or array directly off of the signal function. When you do so, what you get back is itself a signal:
```js
const value = new Signal({ first: 'one', second: 'two', third: 'three' });
const secondThing = value.second; // <- Properties of signals are also signals
Effect(() => console.log(secondThing()));
```
This is true of any amount of nested objects within signals, and accessing properties via bracket notation.

> NOTE: This property access is facilitated via a Proxy, which means that any properties accessed on a Signal are non-enumerable. This means that
> one cannot iterate over a Signal's properties, and things like the spread operator (`...`) used in assignment or destructuring will always
> return an empty object.

---
To set the value of a signal, it's called with an argument. This argument can be either a plain value:
```js
const value = new Signal(1234);
value(4321);
```
Or a function, which is called with the previous value as it's argument, and should return the next value.
```js
const value = new Signal(1234);
value((previous) => previous + 4321);
```
> NOTE: As with signal initialising, if you want to set the value to a function, it needs to be wrapped: `value(() => someFunction)`.
>
> Also as with signal initialising, the function used to set the next value of a signal is not reactive. Any signals called within it
> are treated as if [omitted](http://github.com/Myrdden/serene/wiki/Docs#omit).

When the signal being set is a property of another object signal, then the notification to observers that the signal has changed will propagate up to that parent object, hence:
```js
const value = new Signal({ first: 'one', second: 'two', third: 'three' });
const secondThing = value.second;
Effect(() => console.log(value()));
secondThing('changed');
```
The Effect observing `value` will be refreshed when the value of `secondThing` is changed.

As discussed in synchronicity, when you set the value of a Signal, it's value does not actually change until the next reactive 'tick'.
This has a few important implications:

One, no matter how many times you set the value of a Signal, it will only trigger one refresh of any reactive scope observing it (In this example, [Effect](http://github.com/Myrdden/serene/wiki/Docs#effect)):
```js
const value = new Signal(1234);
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

Two, the return value when setting a Signal is the current (old) value, not the one set to.
```js
const value = new Signal(1234);
const returnedFromSet = value(4321);
console.log(returnedFromSet); // <- This will be 1234, NOT 4321, as the tick has not yet occurred.
```

Given this situation, the signal function when setting also accepts a second value, which can be either `true` or a callback function.
```js
const value = new Signal(1234);
const thingReturned = value(4321, true);
```
In this situation, `thingReturned` will be a Promise that will resolve to the next value (4321), instead of the current value of the signal.
```js
const value = new Signal(1234);
const thingReturned = value(4321, (nextValue) => console.log(nextValue));
```
In this situation, we've provided a callback explicitly. `thingReturned` will still be a Promise, but that Promise will also have an additional `.then()` attached to it, which will run the provided callback with the next value.

### Effect
An Effect is a wrapper that makes some functionality reactive, like so:
```js
const firstValue = new Signal(1);
const secondValue = new Signal(2);
const thirdValue = new Signal(3);

Effect(() => {
	const addThem = firstValue() + secondValue() + thirdValue();
	console.log(`1: ${firstValue()}, 2: ${secondValue()}, 3: ${thirdValue()}, summed: ${addThem}`);
});
```
The arrow function above, by being wrapped in a call to Effect, becomes a reactive function, and as such will observe changes on any Signal that's
accessed within it's scope. In the example above, the arrow function will be refreshed, i.e. ran again, every time the value of firstValue,
secondValue, or thirdValue changes. Combinations of Signals and Effects which wrap around functionality that observes them are the two basic building
blocks of this framework.

#### Scope
The scope of what is and isn't reactive in this framework is different from the normal JS scope. Any plain function invoked within an Effect is
basically transparent to reactivity. Any Signals called within this plain function will be observed by the outer Effect that invoked it, and every
time the outer Effect is refreshed, the plain function will be rerun. This is why Signals can be nested arbitrarily deeply within any number of plain
functions and still be seen by an Effect.

Effects can also be nested inside of other Effects, in which case the scope does change. An Effect which invokes another Effect will not observe any
signals called within the nested Effect.
```js
const first = new Signal(1);
const second = new Signal(2);
const third = new Signal(3);
const fourth = new Signal(4)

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

When an Effect is refreshed, it gets cleaned, which entails it ceasing to listen to any signals invoked within it, and then subsequently cleaning
and garbage collecting any other Effects called inside of it. As such, Effects can be used conditionally as in the example above. When the Effect
is first run, `second()` is 2, thus the conditional passes, and the other two Effects contained within it are run, and will continue to run provided
the signals they observe change. Should `second` then be set to something other than two, though, then `Effect #1` will refresh, and in doing so,
clean and collect the two Effects nested inside of it. Then, the function is run again, the conditional fails, and neither of those two Effects are
reinvoked, hence the console logs they contain will not fire nor continue to observe their signals.

#### Return Values & Accumulators
An Effect can be invoked with a second argument, that will be passed in as the only argument to the function the Effect wraps around. Any value
then returned from the wrapped function will be held within the Effect and passed in as the argument the next time it runs.
```js
const value = new Signal(1);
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
Instead, should one need the return value of a reactive function to itself be reactive, use [Computed](http://github.com/Myrdden/serene/wiki/Docs#computed).

### Computed
Computed is a combination of a Signal and an Effect. It's invoked with a function, like Effect, except the return value functions as a Signal.
```js
const first = new Signal(1);
const second = new Signal(2);
const third = new Signal(3);

const sum = new Computed(() => (first() + second() + third()));

Effect(() => console.log(sum()));
```
In this example, when any of the signals changed, the Computed function will be refreshed, and it's return value will become the next value that the
signal `sum` is set to, which will then in turn cause the Effect to refresh and the result to be logged. All of these steps occur within a single
tick of the reactive clock, therefore one will never see an intermediate or stale value (i.e. one can't set first, but still see the value of sum
before the change to first is resolved. All the changes are resolved in one step). Also note that `sum()` is immutable. It's value always reflects
the return value of the Computed function and any attempt to set a value to it (i.e. `sum(456)` or similar), will throw an error.

### Root

## Utilities
### omit

### Cleanup

### Context