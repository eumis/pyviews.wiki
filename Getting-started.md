# Getting started

## Introduction

pyviews package is created to simplify desktop application development. Now it has only [tkinter](https://docs.python.org/3.6/library/tkinter.html) wrapper but it can be used to create wrapper under any other python ui framework.

## Example

For instance we need to create tkinter application with only one button. Clicking on it we will get message box.  
We should create file app.py with following code.

```python
from tkinter import Tk, Button
from tkinter.messagebox import showinfo

def run():
    tk = Tk()

    btn = Button(tk, text='show message')
    btn.bind('<Button-1>', lambda e: showinfo('title', 'message'))
    btn.pack()

    tk.mainloop()

if __name__ == '__main__':
    run()
```

To create the same applictaion using pyviews we need create one more file in folder.  
app.xml

```xml
<?xml version="1.0"?>
<w:Root xmlns='tkinter'
        xmlns:w="pyviews.tk"
        xmlns:import='pyviews.core.modifiers.import_global'
        xmlns:bind='pyviews.tk.modifiers.bind'

        import:showinfo='tkinter.messagebox.showinfo'
        import:Pack='pyviews.tk.geometry.PackGeometry'>
        <Button geometry='{Pack()}'
                bind:Button-1='{lambda e: showinfo("title", "message")}'>
                show message
        </Button>
</w:Root>
```

app.py is also changed.

```python
from os import path
from pyviews.core.ioc import register_value
from pyviews.tk.app import register_dependencies, launch

def run():
    register_dependencies()
    register_value('views_folder', get_views_path())
    launch('app')

def get_views_path():
    return path.dirname(path.realpath(__file__))

if __name__ == '__main__':
    run()
```