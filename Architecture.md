## Responsibilities


### `ClassBuilder`

* should always return a clone of an instance builder function, that is responsible for preparing a new `this`. A clone of it, because:
  * `ClassBuilder(...) !== ClassBuilder(...)` should always be true
  * the modifications of instance builder function (change `prototype`; add new properties) in the class builder function should not influence other instance builder function
* should accept a constructor function or `null`. It is under the instance builder responsibility to handle when the constructor should be called and when it should be skipped
* should accept an object of properties and methods for a new class
* should be able to accept a parent class. Methods should be shared between all instances, while the properties should be copied to the storage of default properties
* the native `instanceof` should return `true` when an instance is testing against a new or any parent class
* should be able to accept a set of objects, functions and classes in order to encapsulate all theirs properties and methods into a new class. The precedence is increasing in ascending order, i.e. the first defined item has the lowest precedence and the last defined item has the highest precedence. But the first item has higher precedence than a parent class
* properties and methods defined for a new class have highest precedence than a parent class and any item that is going to be encapsulated
* all defined properties (from a parent class, from encapsulated objects and from an object of new properties) should not be shared between instances

#### Example

```js
var SomeClass = ClassBuilder(
	function(){},				// instance builder function
	ReferenceToParentClass,		// define the optional parent class
	function(){},				// constructor of a new class
	{							// properties and methods for a new class
		Encapsulate: [			// define what objects/functions/classes should be encapsulated
			ReferenceToObject,
			ReferenceToFunction,
			ReferenceToClass
		],
		// properties and methods
	}
);
```


### `Class`

* predefines only an instance builder function for [`ClassBuilder`](#classbuilder)
* it should meet all other responsibilities defined for [`ClassBuilder`](#classbuilder)

The predefined instance builder function does the following:

1. Copy all class properties to `this`
1. Call all parent's constructors starting from the root parent class and finishing with the parent class. All arguments passed into the constructor of a new class are passed to all parent's constructors
1. Call a constructor of a new class with provided arguments

#### Example

```js
var SomeClass = Class(
	ReferenceToParentClass,		// define the optional parent class
	function(){},				// constructor of a new class
	{							// properties and methods for a new class
		Encapsulate: [			// define what objects/functions/classes should be encapsulated
			ReferenceToObject,
			ReferenceToFunction,
			ReferenceToClass
		],
		// properties and methods
	}
);

console.log(new SomeClass() !== new SomeClass());	// --> true
```


### `SingletonClass`

* predefines only an instance builder function for [`ClassBuilder`](#classbuilder)
* it should meet all other responsibilities defined for [`ClassBuilder`](#classbuilder)

The predefined instance builder function does the following:

1. If some instance was already created - return it
1. Run the same instance builder routine that is used for [`Class`](#class) to create a first instance

#### Example

```js
var SomeSingletonClass = SingletonClass(
	ReferenceToParentClass,		// define the optional parent class
	function(){},				// constructor of a new class
	{							// properties and methods for a new class
		Encapsulate: [			// define what objects/functions/classes should be encapsulated
			ReferenceToObject,
			ReferenceToFunction,
			ReferenceToClass
		],
		// properties and methods
	}
);

console.log(new SomeSingletonClass() === new SomeSingletonClass());		// --> true
```
