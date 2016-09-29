**`class-wrapper`** is a set of wrappers for easier creation of different kind of classes. Currently there are three kinds of wrappers:

* `ClassBuilder` - the main wrapper that realize the inheritance and data encapsulation. It requires a function that defines how the instances will be created. It returns the clone of defined instance builder function with special features and properties.
* `Class` - it has a predefined instance builder function for `ClassBuilder`, that calls all parent's constructors first before calling the constructor of current class. For example there is `GrandParent` class, `Parent` class that is derived from `GrandParent` class and `Child` class that is derived from the `Parent` class. So when `new Child()` will be called then the constructor of `GrandParent` class will be executed, then constructor of `Parent` class and finally the constructor of `Child` class.
* `SingletonClass` - it has a predefined instance builder function for `ClassBuilder`, that by any `new` always returns the same instance. It uses the same constructing routine as `Class` to create the first instance.

Each wrapper accepts:
* the parent class from which a new class is going to be derived
* constructor function
* object of properties and methods for a new class

Defined class properties are treated as default values for a new instance and they are isolated between instances. For example if some class has an object in properties then each instance will have its own copy of that default object. Only methods are shared.

## Links
* [API](http://valerii-zinchenko.github.io/class-wrapper/doc/index.html)
* [Code coverage](http://valerii-zinchenko.github.io/class-wrapper/coverage/index.html)
* [Run unit tests](http://valerii-zinchenko.github.io/class-wrapper/test/index.html)