# Custom Generic Methods & Functions

It is possible to declare any method and function and just use the generic `T` in `getType<T>()` call. 

```typescript
function printTypeFullName<TType>() {
	console.log(getType<TType>().fullName);
}

class Animal {}

printTypeFullName<Animal>();
```

But there are some limitations on abstract classes and interfaces.

```typescript
interface IFace {
    doSomethingWithType<TType>();
}

class Clss implement IFace {
    doSomethingWithType<TType>() {
        const type = getType<TType>();
    }
}

const foo: IFace = new Clss; // Clss as Iface

class Animal {}

foo.doSomethingWithType<Animal>(); // Will not work!
```

Example will not work, because transformer is looking for usage of `getType<>()` inside called functions and methods but `doSomethingWithType` is called over the interface which has no implementation so there is no usage of `getType<>()`.
For this cases there is JSDoc tag `@reflectGeneric` which force transformer to pass information about all generic types.

```typescript
/**
 * @reflectGeneric
 */
interface IFace {
    doSomethingWithType<TType>();
}
```

_Decorator would be nicer, but it is not generated on interfaces and abstract things by the TypeScript, because it does not exist on runtime._
