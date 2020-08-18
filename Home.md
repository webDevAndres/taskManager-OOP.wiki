# Welcome to the taskManager-OOP wiki!

This page will explain how the code works for this project.
## The HTML
**code:**
[`<meta charset="UTF-8">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)
[`<meta name="viewport" content="width=device-width, initial-scale=1.0">`](https://www.w3schools.com/html/html_responsive.asp)
[`<title></title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title)
[`<link rel="stylesheet" href="style.css">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link)
[`<script></script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
[`disabled`](https://www.w3schools.com/tags/att_input_disabled.asp)
***

 The Html for this app contains a text box for the user to enter tasks. There are two buttons, one that adds the task to the list and one that clears the list. There is also a textarea that will be used to display the tasks that have been entered.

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
[`split() method`](https://www.w3schools.com/jsref/jsref_split.asp)
[`setItem()`](https://www.w3schools.com/jsref/met_storage_setitem.asp)
[`substring() method`](https://www.w3schools.com/jsref/jsref_substring.asp)
[`toUpperCase`](https://www.w3schools.com/jsref/jsref_touppercase.asp)
[`splice() method`](https://www.w3schools.com/jsref/jsref_splice.asp)
[`join() method`](https://www.w3schools.com/jsref/jsref_join.asp)
[`filter() method`](https://www.w3schools.com/jsref/jsref_filter.asp)
[OR operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators#Comparison)

***

This application was made using the Object Oriented Programming paradigm. The application was split up into four files. Three of these files are libraries that are used to control storage, an individual task, and the task list. The last file is the main file for the program that will use the libraries to make stuff happen.

The library storage file is used to work with local storage. This file begins with an object called storagePrototype thath will be used as a prototype to create another object. Within this object there are three methods named get, set, and clear. The get method retrieves a string from local storage, converts it to an array with one task in each element, and returns the array. This is accomplished by using the `getItem(keyname) method` of the storage object. The `getItem(keyname) method` returns the value of the key that is passed to the method. In this case, the keyname is "this.key" which refers to the key property of the getTaskStorage factory function. However, if there is not a key in local storage with that name an empty string is returned instead. This is because the `OR operator` will return one of its operands. If the first value can be coerced into true then it will return that operand otherwise the second operand is returned. After a value has been returned and stored in the str variable this method returns a value by using the ternary operator.


At the bottom of the file, the window.onload function attaches the event handlers to the events.