# Your First JSForm

Creating a JavaScript Form (JSForm) is simple. JSForms are based on Java's swing package, which allows developers to create window applciations. JSForms kind of do the same thing, except instead of being rendered on the desktop, the window is rendered on the browser "desktop".

## The "Hello World" - example: Creating a JSForm

To create a new JSFrame (The default window you're using), simply call:

`let application = new JSFrame();`

The application variable is now a valid window you can use. But wait, it's not showing yet! To render it, you need to call:

`application.start();`

This will call the start function of the JSFrame and render it on the browser.

You will probably see something like this:

![image](https://i.imgur.com/0LRCy27.png)

This is normal. Keep in mind that this project is still in an early alpha stage. However, you'll probably want to resize the window a bit. This can be done simply by calling

`application.setSize(width, height);`

This will resize the window based on the width and height.

To set the title of the application, use

`application.setTitle(title);`

If you're a fan of function chaining (like me), instead of writing:

```javascript
let application = new JSFrame();
application.setSize(640, 480);
application.setTitle('New Application');
application.start();
```

you could simply write

```javascript
let application = new JSFrame()
  .setSize(640, 480)
  .setTitle('New Application')
  .start();
```

Keep in mind that the `start()` function renders the window and all of its components. If you want to add a new component after you have called this function, be sure to call the `invalidate()` function on the JSFrame. This will refresh all the components of the JSFrame. A handy tip is to **always call the `start()` function last!**

## Creating a new label
(todo...)

## Adding an image
(todo...)

## Adding a new button
(todo...)

## Adding functional magic to the button
(todo...)

## Getting and setting local variables on the JSForm
(todo...)

## Your first JTextBox
(todo...)

## Your First JMenu
(todo...)

## Adding a new JMenu Item
(todo...)

## Layouts and Panels
(todo...)

## Working with the magical Table Layout
(todo...)

## Communicating with other windows
(todo...)