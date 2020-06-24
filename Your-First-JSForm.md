# Your First JSForm

Creating a JavaScript Form (JSForm) is simple. JSForms are based on Java's swing package, which allows developers to create window applciations. JSForms kind of do the same thing, except instead of being rendered on the desktop, the window is rendered on the browser "desktop".

# "Hello World" - example

To create a new JSFrame (The default window you're using), simply call:

`let application = new JSFrame();`

The application variable is now a valid window you can use. But wait, it's not showing yet! To render it, you need to call:

`application.start();`

This will call the start function of the JSFrame and render it on the browser.

You will probably see something like this:
![](https://imgur.com/a/gk961kK)