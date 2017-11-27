# Example

This page contains small application development to introduce main features of pyviews

## Using xml view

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

## Binding

Now button will show us popup with title and message entered to entries(textboxes).  
We have to create view model.  
viewmodel.py

```python
from pyviews.core.observable import ObservableEntity

class MessageViewModel(ObservableEntity):
    def __init__(self):
        super().__init__()
        self.title = 'title'
        self.message = 'message'
```

Updating app.xml
```xml
<?xml version="1.0"?>
<w:Root xmlns='tkinter'
        xmlns:w="pyviews.tk"
        xmlns:import='pyviews.core.modifiers.import_global'
        xmlns:bind='pyviews.tk.modifiers.bind'

        import:showinfo='tkinter.messagebox.showinfo'
        import:Grid='pyviews.tk.geometry.GridGeometry'
        import:MessageViewModel='viewmodel.MessageViewModel'
        view_model='{MessageViewModel()}'>

        <Label geometry='{Grid(row=0, column=0)}'>Title</Label>
        <Entry geometry='{Grid(row=0, column=1)}'>{{vm.title}}</Entry>

        <Label geometry='{Grid(row=1, column=0)}'>Message</Label>
        <Entry geometry='{Grid(row=1, column=1)}'>{{vm.message}}</Entry>
        
        <Button geometry='{Grid(row=2, column=0, columnspan=2)}'
                bind:Button-1='once:{lambda e: showinfo(vm.title, vm.message)}'>
                {'show "' + vm.message + '"'}
        </Button>
</w:Root>
```

Here we added two entries and binded them to MessageViewModel properties. Also we added "once:" prefix to button callback expression. MessageViewModel is ObservableEntity and it's used in callback expression so this callback will be binded to click on every title and message properties change. To avoid this we added "once:" prefix to expression and callback will be binded only on button widget creation.