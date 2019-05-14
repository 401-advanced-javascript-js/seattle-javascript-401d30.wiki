## [3 Different Kinds of Prototypal Inheritance: ES6+ Edition by Eric Elliott](https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9)

As a JavaScript developer, it is important to understand how JS's native inheritance capabilities work. One of JS's best features is the ability to create and inherit from objects _without classes and class inheritance_.

JS's combination of **delegate prototypes**,**runtime object extension**, and **closures** allow three distinct kinds of prototypes to be expressed, which provide significant advantages over classical inheritance.

### Delegation / Differential Inheritance

A **delegate prototype** is an object that serves as a base of another object. When you inherit from a delegate prototype, the new object gets a reference to the prototype. When accessing a property on an object, it goes up the prototype chain until it is found.

Method delegation **can preserve memory resources** because you only need one copy of each method to be shared by all instances. However, a major drawback to delegation is that it's **not very good for storing state**. If you store a state as objects or arrays, mutating any member of the object or array will mutate the member for every instance that shares the prototype. In order to preserve instance safety, you need to make a copy of the state for each object.

### Concatenative Inheritance / Cloning

Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects. Very powerful, but even better when combined with closures.

Cloning is a great way to store default state for object: commonly achieved using `Object.assign()`.

### Functional Inheritance

Functional inheritance makes use of a factory function, and then tacks on new properties using concatenative inheritance.

Functions created for the purpose of extending existing objects are commonly referred to as _functional mixins_. Primary advantage is that they allow you to use the function closure to encapsulate private data (enforce private state).

**Privileged methods** are any methods defined within the closure's function scope, which gives them access to the private data.

### Composition Over Class Inheritance

Classical inheritance creates **is-a** relationships with restrictive taxonomies. But, we usually employ inheritance for **has-a**, **uses-a**, or **can-do** relationships.

Composition is:
* Simpler
* More expressive
* More flexible

## [Functional Programming In JavaScript](https://medium.freecodecamp.org/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276)
***

