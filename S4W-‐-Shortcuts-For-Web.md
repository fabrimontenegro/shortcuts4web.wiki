# Intro

S4W – Shortcuts For Web is a small library which allows you to easily add keyboard shortcuts to your web and shows the shortcuts on HTML Element inline.
The main purpose of it is any web developer can add keyboard shortcuts that can make simple actions like click on a button, focus on a textarea, assign value to a input text. But also, it even allows you to create custom JavaScript actions or execute a sequence of actions.
Some features:
* There are not library dependencies
* Visual tooltips customizable by CSS classes and JavaScript
* Developed in TypeScript, generated Javascript file also included
* Allows add and remove shortcuts in runtime
* You can enable/disable at convenience the library, default is disabled
* Allows you to get an array of shortcuts so you can show it to users
* Allows show to user the list of shortcuts on a popup

# Getting started

To use this library, you need to add the S4W.js file and define some CSS classes.

Here is how to include the S4W.js file

```
<script src="src/S4W.js"></script>
```

The source code includes the shortcuts4web.css file that has some classes you can personalize for your project. 

```
<link rel="stylesheet" href="css/shortcuts4web.css">
```

Next, add a button with an id attribute:

```
<button id="btnSayHello" onclick="alert('Hello!')">Say Hello</button>
```

Here is how this simple button looks like:

![imagen](https://github.com/user-attachments/assets/a9cffd5c-254a-46a9-ad66-a2516e2c054e)

Add the next JavaScript code to your project:

```

<script>
        window.onload = (()=>{
            console.log("onload");          
            subcribeEvents();
        })
       
        function subcribeEvents(){
            S4W.addShortcut({code:'KeyH', ctrlKey:true, shiftKey: true}, 'Click button Say Hello')
                .addClickHTMLElement(S4W.elementById('btnSayHello'));
            S4W.setActive(true);
        }
</script>

``` 

You can start using the S4W library after the window.onload event was fired.

The subscribeEvents fucntions adds a simple shortcut to intercept the Ctrl + Shift + ”H” key combination and execute a click on the button.
It is important to enable the library by setting S4W.setActive(true).

Also, the user can show tooltips of the shortcuts on the elements inline on your web by pressing Ctrl + Shift + K (you can assign another key combination). Here you can see the key combination presented in the same button:

![imagen](https://github.com/user-attachments/assets/1d042361-32a4-423e-803a-bda2f584d9e9)

The library includes examples you can see to learn how to use it.

The user can show the list of shortcuts by pressing Ctrl + Shift + L (configurable). 

Next, you will be able to see detailed information about the classes, functions and interfaces you need to use this library.


# S4W class reference

This is the main class of the library, it allows add shortcuts and assign actions to them, create reference to elements, show tooltips, etc.


## Enable/disable library

### S4W.setActive(active: boolean)
By default, the library is disabled, in that condition the library can be configurated with shortcuts but does not catch the keyboard shortcuts. If you want to enable you must execute

```
S4W.setActive(true);
```

You can enable/disable the library at convenience


### S4W.getActive():boolean
returns true if the library is active


## HTML Elements functions
Next, you can see different functions to make reference to elements, the simplest es elementByObject that can create a reference to an existing HTMLElement. This library was thought to access elements that couldn’t exist when you add the shortcut that is why there are others functions


### S4W.elementByObject(element: HTMLElement): HTMLElementReference
Creates a reference to an HtmlElement, this can be the only function to reference objects you need.
Example:

```
S4W.elementByObject(document.getElementById("btnSayHello"))
```

### S4W.elementById(idHtmlElement: string, doc?: Document): HTMLElementReference
Creates a reference to an element by id and document (optional), the second parameter is useful if the element is in an iframe.

This function doesn’t make the reference to the element until the user press the keyboard shortcuts, this could be useful if the element doesn’t exist at the moment you define the shortcut.


### S4W.elementByQuerySelector(strQuerySelector: string, doc?: Document): HTMLElementReference
Creates a reference to an element by query selector string and document (optional), the second parameter is useful if the element is in an iframe.
The query selector string can be any you could use in the document.querySelector(str) function
This function doesn’t make the reference to the element until the user press the keyboard shortcuts, this could be useful if the element doesn’t exist at the moment you define the shortcut.

### S4W.elementByTextEquals(strTextEquals: string, doc?: Document): HTMLElementReference
Creates a reference to an element by text that is the same and document (optional), the second parameter is useful if the element is in an iframe.
If there are more than one element with the same text, the reference will point only to the first in the DOM
This function doesn’t make the reference to the element until the user press the keyboard shortcuts, this could be useful if the element doesn’t exist at the moment you define the shortcut.

### S4W.elementByTextContains(strTextContains: string, doc: Document = null): HTMLElementReference
Create a reference to an element which text contains the specified, the second parameter (document) is useful if the element is in an iframe.
If there are more than one element which match, the reference will point only to the first in the DOM
This function doesn’t make the reference to the element until the user press the keyboard shortcuts, this could be useful if the element doesn’t exist at the moment you define the shortcut.


