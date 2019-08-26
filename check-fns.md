## about

this package contains a implementation of a data validation in a functional lisp-like style.

it's intended to be dependency-free, reusable and with a simple api.

## api

all checkers have the following api:

basic validation:

```ts
Checker = (b: any, smsg: String, merge: Function);

T = (f: Function, msg: String) => Checker;
```

all other validation and combinators:

```ts
ifFail    = (checker: T, emsg: String) => Checker;
all       = (...args: [T]) => Checker;
or        = (...args: [T]) => Checker;
object    = (obj: Object[string, T]) => Checker;
ordobject = (arr: [key: String, checker: Checker, ...args]) => Checker;
```

where 

- `f` is a simple function or a checker
- `msg` is a string for the error message
- `b` is any value to be tested
- `smsg` is a string for the success message
- `merge` is a function that knows how to combine the results

## example

```js
> const greaterThanOne = T(b => b >= 1, 'greater than one');
> const lessThanOne = T(b => b <= 1, 'less than one');

> greaterThanOne(0)
// { msg: 'greater than one', result: false } 

> greaterThanOne(2, 'ok')
// { msg: 'ok', result: true} 
```