# Intro

S4W – Shortcuts For Web is a small library which allows you to easily add keyboard shortcuts to your web and shows the shortcuts on HTML Element inline.
The main purpose of it is any web developer can add keyboard shortcuts that can make simple actions like click on a button, focus on a textarea, assign value to a input text. But also, it even allows you to create custom JavaScript actions or execute a sequence of actions.

Some features are:
* There are not library dependencies
* Visual tooltips customizable by CSS classes and JavaScript
* Developed in TypeScript, generated Javascript file also included
* Allows add and remove shortcuts in runtime
* You can enable/disable at convenience the library, default is disabled
* Allows you to get an array of shortcuts so you can show it to users in a custom way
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

### HTMLElementReference.tooltipOptions(tooltipPosition: number, tooltipOffsetX: number = 0, tooltipOffsetY: number = 0)
This function can be applied to any HTMLElementReference and allows change de default position an offset of the tooltip shown on the HTML Element.
The default position is at bottom of the element:

![imagen](https://github.com/user-attachments/assets/3db0162d-ba0b-41a5-abbc-8a33b0d4f150)

You can change the position by calling tooltipOptions, for example, in the follwing tooltipOptions functions sets the position of the shortcut at right with a offset of -3 px from the right edge of the element (x offset) and 4 px from the top edge (y offset):

```
S4W.addShortcut({code:'KeyR', ctrlKey:true, shiftKey: true}, 'Click button Tooltip right')
	.addClickHTMLElement(S4W.elementById('btnTooltipRight').tooltipOptions(S4W_TOOLTIP_RIGHT, -3, 4));
```

![imagen](https://github.com/user-attachments/assets/7f336008-bea6-43cc-9020-6c63808f8579)

## Add/remove shortcuts functions

### S4W.addShortcut(keyCombination: IKeyCombination, name: string): S4WShortcut

Adds a new shortcut.
Params:
keyCombination: IKeyCombination – the key combination to the shortcut, for example Ctrl + F is {ctrlKey:true, shiftKey:true, code:”KeyF”}.

Note that not every key combination is convenient because they could be used by the brower or the operating system, for example you can define a shortcut with the Ctrl + N in S4W, but this is used to create a new window in the Chrome browser. It is recommended to use a long key combination, for example it is preferable to use Ctrl + Shift + U instead of Ctrl + U.

### S4W.removeShortcut(shortcut: S4WShortcut)
This function removes a previously added shortcut

## Show Tooltips on elements attributes and functions

### public static S4W.showTooltips(){
Show the tooltips on the elements, this is an example showing tooltips on a button:

![imagen](https://github.com/user-attachments/assets/99d1a70f-3534-4a06-b9cf-da0153e6e063)

The style of the tooltip is customizable by css

Developer can make an explicit call to this function or the user can do it by pressing Ctrl+Shift+K (this key combination is configurable)

### public static S4W.removeTooltips()
Remove the shown tooltips.

### public static S4W.defaultTooltipsOffsetX and S4W.defaultTooltipsOffsetY attributes
These attributes can be replaced to indicate how many pixels the tooltip will offset from de bottom and left position on the HTML Element.
To the following  example, the default offsets values of x and y where changed:

![imagen](https://github.com/user-attachments/assets/5f884202-f24c-4ee3-84da-b75ce45eed82)

Default values are:
```
public static defaultTooltipsOffsetX = 3;
public static defaultTooltipsOffsetY = -3
```

To define the tooltip position on each HTML Element see [#HTMLElementReference.tooltipOptions(tooltipPosition: number, tooltipOffsetX: number = 0, tooltipOffsetY: number = 0)|outline](https://github.com/fabrimontenegro/shortcuts4web/wiki/S4W-%E2%80%90-Shortcuts-For-Web/_edit#HTMLElementReference.tooltipOptions(tooltipPosition:%20number,%20tooltipOffsetX:%20number%20=%200,%20tooltipOffsetY:%20number%20=%200)|outline)


### public static S4W.setKeyCombinationForTooltips(keyCombination:IKeyCombination)
Assigns the key combination to show the tooltips, default is Ctrl + Shift + K
For example, if you want to assign Ctrl + Shift + U key combination, you can execute:
S4W. setKeyCombinationForTooltips ({code:'KeyU', ctrlKey:true, shiftKey: true})

### Show the list of shortcuts on web
This library can show the list of shortcuts by calling S4W.showShortcutList() or the user can do it by pressing Ctrl + Shift + L (configurable). This feature can be disabled (default is enabled).

### public static S4W.showShortcutList()
Shows the list of shortcuts, this only works if the feature is enabled (default is enabled).
Possibly you don't need to call this function because the user can do it by pressing Ctrl + Shift + L (configurable)

### public static S4W.removeShortcutList()
Hides the list of shortcuts, you may not need to call this method because the user can close the pop-up by himself

### public static S4W.setKeyCombinationForListShortcuts(keyCombination:IKeyCombination)
Assigns the key combination to show the tooltips, default is Ctrl + Shift +L

### public static setEnableShowShortcutList(value: boolean)
Enable or disable the key combination shortcut for list the shortcuts, default is enabled. 

### S4W.getShortcutsAsArray()
This function returns an array with the keyboard shortctus so you can show them to the user in the format you want.
Also, the library can show the list of shortcuts if the user presses Ctrl + Shift + L or you can explicit call S4W.showShortcutList().

## Language functions

### public static S4W.setLang(lang: ILang)
Set custom translations to the library, the default lang is English

## Interface IKeyCombination

Represent a mix of simultaneous pressed keys.
```
interface IKeyCombination{
    code: string;
    ctrlKey: boolean;
    altKey: boolean;
    shiftKey: boolean;
    metaKey: boolean;
}
```

You can obtain the code of the key you want in the following useful link: https://www.freecodecamp.org/news/javascript-keycode-list-keypress-event-key-codes/
In the S4W library key combinations are used to assign a keyboard shortcuts to actions.


## Interface ILang
This interface allow you to define the text messages will appears on the tooltips, here are the default values you can change

```
const DEFAULT_LANG: ILang = {    
    txCtrlKey: "Ctrl",
    txAltKey: "Alt",
    txShiftKey: "Shift",
    txMetaKey: "Meta",
    txClickAction: "Click",
    txFocusAction: "Focus",
    txSetInnerTextElementAction: "Set text",
    txSetAttributeHTMLElementAction: "Set",
    txSetValueHTMLElementAction: "Set value",
    txSleepAction: "Sleep miliseconds: ",
    txCustomActionOnElement: "Custom action on element",
    txCustomAction: "Custom action",
    txShortcutListTitle: "Shortcut List",    
    txShortcutShowTooltips: "Shot/hide shortcut tooltips on web elements",
    txShortcutListShowHide: "Show/hide this shortcut list",
}
```

## Class S4WShortcut

This class maintains information about a shortcut and the actions that must be executed when the user presses its key combination.
Most of the time you will create simple actions, for example click on a button, but you can also create sequences like click on a menu, then wait 2 seconds and then click on a submenu (these are 3 actions)
Here are the functions to assign actions to a shortcut

### public addClickHTMLElement(elementRef: HTMLElementReference)
This function creates a click on an HTML Element action, example:
S4W.addShortcut({code:'KeyH', ctrlKey:true, shiftKey: true}, 'Click button Say Hello')
  .addClickHTMLElement(S4W.elementById('btnSayHello'));

### public addFocusHTMLElement(elementRef: HTMLElementReference)
This function creates a focus on a HTML Element such as a input text or a textarea
S4W.addShortcut({code:'KeyF', ctrlKey:true, shiftKey: true}, 'Focus on a text area')
  .addFocusHTMLElement(S4W.elementById('myTextArea'));

### public addSetAttributeHTMLElement(elementRef: HTMLElementReference, qualifiedName, value)
This function set an attribute of an HTML element, can be the class attribute, the checked status, the backgroundColor, etc.

### public addSetValueHTMLElement(elementRef: HTMLElementReference, value)
This function set a value attribute of an HTML Element, it is a particular case of [#public addSetAttributeHTMLElement(elementRef: HTMLElementReference, qualifiedName, value)](https://github.com/fabrimontenegro/shortcuts4web/wiki/S4W-%E2%80%90-Shortcuts-For-Web/_edit#_public_addSetAttributeHTMLElement(e)

### public addSetInnerTextElement(elementRef: HTMLElementReference, innerText: string)
Assigns the inner text of an HTML Element.

### public addSleep(delayMs: number)
This function, is useful if you want create a sequence of actions and between two actions you need to wait for x milliseconds

This example simulates click on a the menu “Help” then waits for 2 seconds and then click on the menu “About”:
```
S4W.addShortcut({code:'KeyA', ctrlKey:true, shiftKey: true}, 'Click sub menu about on web page')
  .addClickHTMLElement(S4W.elementById('menuHelp'))
      .addSleep(2000)
  .addClickHTMLElement(S4W.elementById('menuAbout'));
```

### public addCustomActionOnElement(elementRef: HTMLElementReference, fnOnElement: Function)
This function adds a custom JavaScript function associated with an HTML Element.
When the user shows the tooltips the key combination will be showed on the HTML Element, this is de difference with the [#public addCustomAction(fn: Function)](https://github.com/fabrimontenegro/shortcuts4web/wiki/S4W-%E2%80%90-Shortcuts-For-Web/_edit#_public_addCustomAction(fn:_Function)

### public addCustomAction(fn: Function)
Add a custom JavaScript function to the shortcut.

## Customization
The library can be customized in different ways:
* Set your own style by CSS classes.
* Default text language is English.
* You can set the offset of the tooltips and the HTML Element.
* The default shortcut to show the tooltips is Ctrl + Shift + K, you can change it.
* The default shortcut to show the list of shortcuts is Ctrl + Shift + L, you can change it.


###  CSS classes definition
In the file shortcuts4Web.css there are the following defined styles, some are used to define how the tooltips are displayed (shown by default with Ctrl + Shift + K), others to indicate the styles of the shortcut list (shown by default with Ctrl + Shift + L)

Styles to define how the tooltips are shown:

**sh4web-tooltip-label class: defines how the tooltips looks:**
```
.s4w-tooltip-label{
    font-weight: 300;
    color: #ffffff;
    background-color: #B190CF;
    border: 1px solid #6E498F;
    min-height: 10px;
    min-width: 10px;
    padding: 2px;
    display: inline;
    position: absolute;
    font-size: 11px;
    z-index: 9999;
    white-space: nowrap;
    cursor:default;
    line-height:12px;
}
```

**sh4web-tooltip-label-close class: defines the close button in the tooltip:**
```
.s4w-tooltip-label-close{    
    background-color: #7e6199;
    margin-left: 3px;
    color: #dcdcdc;    
    min-width: 18px;    
    display: inline-block;
    text-align: center;
}
```

**Here is how you can define how looks the close button when the user hover on it**
```
.s4w-tooltip-label-close:hover{    
    background-color: #420b76;        
}
```


Styles to define how the list of shortcuts are shown

**Define the base style of all the shortcut list , includes the position on will be displayed:**
```
.s4w-shortcut-list-base{
    width:400px;
    background-color: #FAF2FF;
    border:1px solid #6E498F;
    position:fixed;
    top:5px;
    right:5px;
    bottom:5px;
    font-size: 12px;
    color:#333333;
}
```

**Define the title bar:**
```
.s4w-shortcut-list-title-bar{
    width:100%;
    height: 25px;
    background-color: #B190CF;
    text-align: center;
    color:#ffffff;
    font-weight: bold;
    font-size: 14px;
    line-height: 25px;
    position:relative;
}
```

**Define the close button:**
```
.s4w-shortcut-list-close{    
    font-weight: normal;
    cursor: default;
    width:25px;
    height:22px;
    position:absolute;
    right:1px;
    top:1px;
    display: inline-block;
    background-color: #7e6199;
    color: #dcdcdc;
    text-align: center;
    line-height: 21px
}
```

**Here is how you can define how looks the close button when the user hover on it**
```
.s4w-shortcut-list-close:hover{    
    background-color: #420b76;        
}
```

**Define the content of the content of the list of shortcuts**
```
.s4w-shortcut-list-content{
    position: absolute;
    top: 29px;
    bottom: 0;
    left: 0;
    right: 0;
    overflow-y: auto;
}
```

**Define the general style of each item (shortcut information)**
```
.s4w-shortcut-list-item{
    margin: 14px 0;
}
```

**Define the shortcut list key combination style**
```
.s4w-shortcut-list-item-keys{
    font-weight: bold;
}
```







