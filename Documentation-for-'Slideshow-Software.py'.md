This is the documentation for [Slideshow Software.py](https://github.com/VismayaAtreya/Python3-Slideshow-Software/blob/master/Slideshow%20Software.py), so that you can easily understand and modify what the code does. I have simplified it here so that even a person who doesn't even know all the python basics can understand. I hope it helps:

## Line 1, Line 172 and Line 173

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