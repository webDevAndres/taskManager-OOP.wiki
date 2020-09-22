
This page will explain how the code works for the updated storage library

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
['call method'](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
['Array.isArray()'](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
['join () method'](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)

***

The storage library has been broken up into two prototype objects. 
The first prototype localStoragePrototype will only work with getting strings to and from local storage. There are only a few minor changes to the methods inside this prototype from the previous version.
The get method uses the `getItem() method of the localStorage property to get the key name of the item that will then be returned by the method.
The set method accepts a string parameter of a string that will be stored in localStorage using the `setItem() method`.
The clear method will use the `setItem() method` to set the value of the key to an empty string.

After the localStoragePrototype object, a new object is created that will inherit the methods of the localStoragePrototype. This is done by using the `Object.create() method' and storing the result in the stringArrayStoragePrototype. This new object will extend the methods of the localStoragePrototype by overriding the get and set methods. 

The stringArrayStorageProtoype.get will convert the storage string to an array of strings. This function will retrieve the string in local storage by using localStoragePrototype.get.call(this) OR return an empty string if there are no items in localStorage storage. The localStoragePrototype.get.call(this) works by using the `call() method` to set the this context for the get method to the storage object so that the function can use this.key to get the string from local storage.

The stringArrayStoragePrototype.set method works the same way but with a few minor differences. This function accepts an array as a parameter that will contain the array of tasks. Next, this function uses the `Array.isArray() method` to check if the parameter is an array. If it is, then this function uses the `join method ()` to return the array of strings as a string separated by the pipe character. This returned string is then stored in an array called str. Next, the call method is used to call the set method of localStoragePrototype with the this keyword and the str variable as arguments. This will store the string as a key value pair in localStorage.

The getTaskStorage function is the same as before except that the StringArrayStoragePrototype is used to create the storage object.