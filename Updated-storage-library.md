# Welcome to the taskManager-OOP wiki!

This page will explain how the code works for this project.

## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`Function Expression`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`if else conditional statement`](https://www.w3schools.com/js/js_if_else.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
[`localStorage property`](https://www.w3schools.com/jsref/prop_win_localstorage.asp)
[`getItem() method`](https://www.w3schools.com/jsref/met_storage_getitem.asp)
[`return`](https://www.w3schools.com/jsref/jsref_return.asp)
***

The storage library has been broken up into two prototype objects. The first prototype localStoragePrototype will only work with getting strings to and from local storage. There are only  few minor changes to the methods inside this prototype. 
The get method uses the `getItem() method of the localStorage property to get the key name of the item that will then be returned by the method.
The set method accepts a string parameter of a string that will be stored in localStorage using the `setItem() method`.
The clear method will use the `setItem() method` to set the value of the key to an empty string.

The second prototype object, stringArrayPrototype, inherits the localStoragePrototype object by using the object.create() method. Then it extends it by overriding the get and set methods.

