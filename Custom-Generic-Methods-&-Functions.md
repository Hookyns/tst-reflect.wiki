# Custom Generic Methods & Functions

It is possible to declare custom methods and functions working with generic parameters. Such methods and functions must have JSDoc comment with property **@reflectGeneric**. It is needed because of optimization.

_Decorator would be nicer, but it is not generated on interfaces and abstract things by the TypeScript, because it does not exist on runtime_

```typescript

/**
 * @reflectGeneric
 */
function printTypeFullName<TType>() {
	console.log(getType<TType>().fullName);
}

class Animal {}

printTypeFullName<Animal>();
```