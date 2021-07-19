# Basic Usage

```typescript
import {getType, Type} from "tst-reflect";

class Animal {
	sayHi() {
		return "";
	}
}

class Dog extends Animal {
	sayHi() {
		return "Bark!";
	}
}

const dogType = getType<Dog>();
console.log(dogType.name); // "Dog"
console.log(dogType.isAssignableTo(getType<Animal>())); // true
```