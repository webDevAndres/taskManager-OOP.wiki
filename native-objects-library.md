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

***
This file contains a function that adds a capitalize method to the native string object. When a method is added to a native object's prototype object, the new method is available to all instances of the native object.

The function starts by adding the capitalize method to the String.prototype object. Inside this method, the `this keyword` is used along with the `substring() method` to return the first character of the original string and place it in a variable called first. Then the `toUpperCase() method` capitalizes the first letter and concatenates the remaining characters which are then returned by the method.


