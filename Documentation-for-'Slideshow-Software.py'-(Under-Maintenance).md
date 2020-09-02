This is the documentation for [Slideshow Software.py](https://github.com/VismayaAtreya/Python3-Slideshow-Software/blob/master/Slideshow%20Software.py), so that you can easily understand and modify what the code does. I have simplified it here so that even a person who doesn't even know all the python basics can understand. I hope it helps:

## Line 1, Line 170 and Line 171

The first line is simple and I am sure you know what it does

```
try:
```
Yes! It tries to run the indented code below it without running into errors. It is a lot like asking a person to do something, but in the case that the person was unable to do, you ask that person to do something else instead. Here is what the `except` clause does. It is equivalent to telling the person what to do if the person was unable to correctly do what you asked for. 

```
except Exception as e:
    showinfo('Error', e)
```
The `except` clause also takes in the `Exception`, as in error, and uses it as `e` in the following indented code.

`showinfo` is an object we will import in line 5, which is used to give alerts. Here, it was called with the title as 'Error', and the predicate as 'e'. This is an example of what the `showinfo` object does:

![alert.png](https://github.com/VismayaAtreya/Python3-Slideshow-Software/blob/master/User%20Guide%20Images/alert.png)

This Python file would be show all the errors in the shell if this clause had not been used. Because of this, the code only shows errors from tkinter. Now, let us start 'trying' to import the necessary modules.

# Line 2 to Line 7 - Importing the modules

```
    from tkinter import *
    from PIL import ImageTk, Image
    from tkinter.messagebox import showinfo
    import os
    import platform
    import webbrowser as wb
```

Yes, this has to happen in the beginning of the code, but I put it under the `try:` clause so that you don't get the huge `ImportError` or `ModuleNotFoundError` in your shell. These are the modules and classes we will be using:

* Everything from `tkinter` (built-in)
* `Image` and `ImageTk` from `PIL` (Install with `pip install Pillow`)
* `showinfo` from `tkinter.messagebox` (built-in)
* `os` module
* `platform` module
* `webbrowser` module

Yeah, you would surely have heard of `os`, but not the others, right? Let us start off with `tkinter`. [tkinter](https://docs.python.org/3/library/tkinter.html) is a binding to the [Tcl](https://tcl-lang.org) or Tk [GUI](https://en.wikipedia.org/wiki/Graphical_user_interface) toolkit. So, can can say that tkinter is a module that interacts with the Tcl script to create Graphical User Interfaces (GUIs), and user-friendly windows containing widgets such as labels (includes images), buttons, single line text fields, multi-line text fields, dropdown menus, sliders and much more. Tkinter is built-in for Windows, macOS and most Linux Distributions. We will be using tkinter to make the User Interface of the app, so the users can see a clean interface. You will see more about it later in the documentation.

I don't want to get into too much detail about `PIL` and it's classes. `Image` and `ImageTk` together replace tkinter's `PhotoImage` class, which is used to load images. However, in both of these, you need to insert the image as a label. There will be more about PIL later.

`showinfo` is an object of `tkinter.messagebox`, and is used to give alerts, like you saw in line [171](https://github.com/VismayaAtreya/Python3-Slideshow-Software/blob/master/Slideshow%20Software.py#L171).

![alert.png](https://github.com/VismayaAtreya/Python3-Slideshow-Software/blob/master/User%20Guide%20Images/alert.png)

# Line 9 to 13 - The `next_sl()` function

```
    def next_sl():
        panel.destroy()
        slide_var.set(str(int(slide_var.get())+1))
        open_img()
        print(slide_var.get())
```

As you know, here we defined a new function called `next_sl()`

In the latter part of the code, we will create a `tkinter` label called `panel`. You can permanently remove a `tkinter` widget from its parent window with the `withdraw()` object, and that is what we did to `panel` in the second line of this snippet

The third line sets a `tkinter` `IntVar` named `slide_var` (we will create it later) to the string form of the integer form of the data in `slide_var` + the integer `1`

The third line calls a function `open_img`, which we will define later.

The last line in this snippet is for users to know the data in the tkinter `IntVar` called `slide_var`, which actually tells you which slide you are on.

# Line 14 to 18 - The `prev_sl()` function

```
    def prev_sl():
        panel.destroy()
        slide_var.set(str(int(slide_var.get())-1))
        open_img()
        print(slide_var.get())
```

As you know again, here we defined a new function called `next_sl()`

In the latter part of the code, we will create a `tkinter` label called `panel`. You can permanently remove a `tkinter` widget from its parent window with the `withdraw()` object, and that is what we did to `panel` in the second line of this snippet

The third line sets a `tkinter` `IntVar` named `slide_var` (we will create it later) to the string form of the integer form of the data in `slide_var` + the integer `1`

The third line calls a function `open_img`, which we will define later.

The last line in this snippet is for users to know the data in the tkinter `IntVar` called `slide_var`, which actually tells you which slide you are on.

# Line 20 to 27 - The `next_func()` function (Part 1)

```
    def next_func():
        welcome.destroy()
        root = Tk()
        root.title('Python Presentation Software')
        notes_frame = Tk()
        notes_frame.title('Presenter Notes')
        notes = scrolledtext.ScrolledText(notes_frame, font = ('Helevectical', 14))
        notes.pack()
```

https://github.com/VismayaAtreya/Python3-Slideshow-Software/blob/60b9c2a4670339250687fe09299b4d52cad62cae/Slideshow%20Software.py#L20