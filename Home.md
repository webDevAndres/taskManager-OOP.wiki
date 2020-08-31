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
[`Array.isArray()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
[`setItem()`](https://www.w3schools.com/jsref/met_storage_setitem.asp)
[`object.create()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create)
[`prototype property`](https://www.w3schools.com/js/js_object_prototypes.asp)
[`this keyword`](https://www.w3schools.com/js/js_this.asp)
[`substring() method`](https://www.w3schools.com/jsref/jsref_substring.asp)
[`toUpperCase`](https://www.w3schools.com/jsref/jsref_touppercase.asp)
[`splice() method`](https://www.w3schools.com/jsref/jsref_splice.asp)
[`join() method`](https://www.w3schools.com/jsref/jsref_join.asp)
[`filter() method`](https://www.w3schools.com/jsref/jsref_filter.asp)
[`OR operator`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators#Comparison)

***

This application was made using the Object Oriented Programming paradigm. The application was split up into four files. Three of these files are libraries that are used to control storage, an individual task, and the task list. The last file is the main file for the program that will use the libraries to make stuff happen.

The library storage file is used to work with local storage. This file begins with an object called storagePrototype that will be used as a prototype to create another object. Within this object there are three methods named get, set, and clear. The get method retrieves a string from local storage, converts it to an array with one task in each element, and returns the array. This is accomplished by using the `getItem(keyname) method` of the storage object. The `getItem(keyname) method` returns the value of the key that is passed to the method. In this case, the keyname is "this.key" which refers to the key property of the getTaskStorage factory function. However, if there is not a key in local storage with that name an empty string is returned instead. This is because the `OR operator` will return one of its operands. If the first value can be coerced into true then it will return that operand otherwise the second operand is returned. After a value has been returned and stored in the str variable this method will check to see if the str variable is equal to an empty string. If it is an empty string than an array object is returned but if it is not an empty string then the `split() method` is used to convert the string into an array of substrings separated by the pipe character.

The set method starts by accepting an array and using an if statement to check if it is an array. This is done by using the `Array.isArray() method` which will return true if the value passed to it is an array. If the check returns true for the arr parameter then the array is converted into a string by the `join() method` and this value is stored in a str variable. To store the array into local storage, the `setItem() method` will set the value of the storage item. The `setItem() method` accepts two parameters a key name and a value. In this instance the key name will be referred to by the this.key property and the value will be the str variable. When the `this keyword` is used within an object, `this` refers to the object.

The clear method will use the `setItem() method` to set the value of the key back to an empty string.

After the protoype object, a factory function called getTaskStorage is created. This function accepts a parameter named key. Within the function, it uses the prototype object and the create method of the Object object to create a new storage object. The `Object.create() method` creates a new object using the prototype object before it. This new object inherits the methods and properties of the prototype object and can create its own properties. In this case, the new storage object will have a new property named key with the value of the key parameter that is passed to this function. This property will be used by the three protoype methods that are available to the object that's created. Finally, the factory function returns the new object.

***
Next up is the library task file for working with individual tasks. This library is using a constructor function instead of a factory function. The file beings by creating a constructor function named Task, which accepts a parameter named task. Within the constructor, a property named text is created and assigned the value in the task parameter. As you can see the property is created using the `this keyword` to refer to the text in the function. Following the constructor function are two methods that are added to the prototype object. The `prototype property` allows you to add new properties and methods to object constructors. the first of these methods is the isValid method which tests the value of the text property and returns a Boolean value. If the text property is equal to an empty string, it returns false. Otherwise, it returns true. The second method overrides the base Object's toString method and returns a string with the first letter capitalized. It does this by using the `substring method` to return the first letter of the text property and store it in a variable named first. Then in the return statement, it uses the `toUpperCase() method` to capitalize the letter in the first variable then it uses the substring method once more to get the remaining characters in the text property, and concatenates the remaining letters with the capitalized first letter. This will return the string value in the text property with its first letter capitalized.

***
The library task list file has the code that will modify the task list. This is accomplished by passing values to the methods of the other library files. The taskList object will hold, edit and display tasks. The first property named tasks contains an empty array that will hold the tasks in the task list. the storage property contains an instance of the storage object that is obtained by calling the factory function in the storage library. Next, the displayDiv property and the deleteClickHandler property are initially set to null because the main Js file will set their values.

The load method will check if the tasks array has an elements and if it doesn't it calls the get method of the storage object to retrieve the tasks from local storage. 

The save method will call the set method of the storage object to store the tasks in the array to local storage. Once again, the `this keyword` is used to refer to the storage method in this object.

The sort method calls the sort method of the array.

The add method accepts an instance of the Task object. It uses the push method of the tasks array to add the task description to the array. Inside the push method, it calls the toString method of the Task object to get the capitalized description.

The delete method accepts an index parameter. It calls the sort method to sort the tasks. Then it uses the `splice() method` of the array to remove the element at the specified index using the index parameter as the starting point and removing one element.

The clear method sets the length property of the tasks array to zero. Then it calls the clear method of the storage object to remove the string in local storage. Finally, it sets the innerHTML property o the element in the displayDiv property to an empty string to clear the tasks in the div.

The display method builds the html for the task list. It starts by created a variable called html that holds an empty string. Then it calls the sort method of the array to sort the tasks. Then, it loops through the tasks and constructs an html string using the concat method. The html string a delete link is create for each task. Each is differentiated by the title attribute that has the index that corresponds to the task item in the array. After the html string is created, the display method uses the innerHTML property of the element in the displayDiv property to display the tasks.

Next, the click event handler to delete the tasks is added. This is done by using the `getElementsByTagName() method` to get all the `<a>` tags. Then it loops through each `<a>` tag and assigns the function in the deleteClickHandler property as the link's click handler.

***
The task list file is the main Js file for the application. The event handlers will be coded here. At the top of the file, a $ function is coded for getting elements by their id. Following this, three event handlers will be used to handle the event for this application.

The first event handler is the addToTaskList function expression that adds a task to the task list when the user clicks the add button. First, it uses the $ function to retrieve the text box that holds the task entered by the user. Next, it creates a new Task object by using the new keyword and passing it the value in the task text box. Because of this, the newTask now has access to the isValid and toString methods added to the prototype object of the Task object. Then, it calls the Task object's isValid method to make sure the user entered a valid task. If the task is valid the function calls three methods of the tasklist object to add the new task, save the updated tasks array to local storage, and display the task list. After all that is done, the function clears the task text box and ends by setting the focus back on the task text box. However, if the task isn't valid the function notifies the user to enter a task and ends by setting the focus back on the task text box.

The clearTaskList function express is the event handler for when the user clicks the clear button. This function starts by calling the clear method of the taskList object and sets the focus back to the task text box.

The deleteFromTaskList function expression is the event handler for the delete links that are created by the display method of the tasklist object. This function starts by getting the index of the task to delete from the title attribute of the link has been clicked. Here, the `this keyword` refers to the link that was clicked. Then this function calls three methods of the taskList object to delete the task at the specified index, save the updated tasks array to local storage, and display the task list again. After that it sets the focus back to the task text box.

The window.onload function is the event handler for the onload event. First, it assigns the addToTaskList and clearTaskList functions to the click events of the add_task and clear_task buttons. Next, it assigns the deleteFromTaskList function to the tasklist object's deleteClickHandler property and assigns the tasks div to the displayDiv property of the tasklist object. This is how the tasklist object gets the div element and click handler function it uses in its display method.
Then the onload event handler calls two methods of the taskList object to retrieve the tasks array and display the tasks when the page is loaded, and it sets the focus on the task text box.