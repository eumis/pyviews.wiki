# More about views

## WidgetNode

View is plain xml file.
All xml elements represent `WidgetNode` or tkinter widget.
Every tkinter widget is wrapped to `WidgetNode`.
If xml element doesn't present WidgetNode or tkinter widget exception is raised.
For mapping xml elements to widgets next rule is used: xml namespace = python module, element name = class name.

pyviews
```xml
<w:Root xmlns='tkinter'
      xmlns:w='pyviews.tk'>
    <Label />
</w:Root>
```

In this example used `pyviews.tk.Root` inherited from `WidgetNode`. Inside it `tkinter.Tk` is created and called mainloop method.

## Property setup

After widget creation we need to set its properties.
We do this with configure method in tkinter.
You have to set xml attribute in pyviews.

pyviews
```xml
<Label xmlns='tkinter'
       text='label text'
       background='#ffffff'
       foreground='#000000' />
```

`text` property can be set with xml element text

```xml
<Label xmlns='tkinter'
       text='label text' />

<Label xmlns='tkinter'>
    label text
</Label>
```

## Modifiers

Actually example above interpreted like this

```xml
<Label xmlns:set_attr='pyviews.tk.set_attr'
       set_attr:text='label text'
       set_attr:background='#ffffff'
       set_attr:foreground='#000000' />
```

`set_attr` is modifier.
All modifiers have following signature:

```python
def modifier(node: WidgetNode, key: str, value: str):
    pass
```
and define how to map xml attribute to `WidgetNode`.

`set_attr` maps by the next algorithm:  
- if `WidgetNode` has passed property, value is set to `WidgetNode`
- if widget has property, value is set to widget
- called `widget.configure(**{key: value})`

## Events

To subscribe to tkinter events we can use bind modifier.
Property is event name, value is callback.

```xml
<Button xmlns='tkinter'
        xmlns:bind='pyviews.tk.modifiers.bind' 
        bind:Button-1=''/>
```

Since callback is function we need way to define callback in xml attribute value.
Expressions can help us with it.

## Expressions

Expression is python code wrapped by curly braces.

```xml
<Button xmlns='tkinter'
        xmlns:bind='pyviews.tk.modifiers.bind' 
        bind:Button-1='{lambda e: print("button is clicked")}'/>
```

In case xml attribute value is expression, it's executed and result value is passed to modifier.

## Globals

Every `WidgetNode` has `globals` dictionary that passed to `eval` with expression as globals parameter.
In case WidgetNode doesn't have some value in globals, it's pulled from parent node globals.

There are few ways how to add values to globals.

`pyviews.core.modifiers.set_global` modifier

```xml
<Label xmlns='tkinter'
        xmlns:global='pyviews.core.modifiers.set_global'

        global:label_text='some text'>
    {label_text}
</Label>
```

`pyviews.core.modifiers.import_global` modifier

```xml
<Frame xmlns='tkinter'
       xmlns:import='pyviews.core.modifiers.import_globals'
       xmlns:bind='pyviews.tk.modifiers.bind'
       
       import:showinfo='tkinter.messagebox.showinfo'>

    <Button bind:Button-1='{lambda e: showinfo("title", "message")}' />

</Frame>
```

`view_model` property of `WidgetNode`

```xml
<Frame xmlns='tkinter'
       xmlns:import='pyviews.core.modifiers.import_globals'
       xmlns:bind='pyviews.tk.modifiers.bind'
       
       import:showinfo='tkinter.messagebox.showinfo'
       view_model='{["title", "message"]}'>

    <Button bind:Button-1='{lambda e: showinfo(vm[0], vm[1])}' />

</Frame>
```

it's the same as

```xml
<Frame xmlns='tkinter'
       xmlns:import='pyviews.core.modifiers.import_globals'
       xmlns:bind='pyviews.tk.modifiers.bind'
       xmlns:global='pyviews.core.modifiers.set_global'
       
       import:showinfo='tkinter.messagebox.showinfo'
       global:vm='{["title", "message"]}'>

    <Button bind:Button-1='{lambda e: showinfo(vm[0], vm[1])}' />

</Frame>
```

## Binding

If expression contains `python.core.observable.Observable' entry, binding is created.
It means if any property of that entry is changed, expression is reevaluated and modifier is called with result value.
'globals' property of `WidgetNode` is also inherits `Observable`.

```python
# viewmodel module
from pyviews.core.observable import ObservableEntity

class MessageViewModel(ObservableEntity):
    def __init__(self, title, message):
        super().__init__()
        self.title = title
        self.message = message
```

```xml
<Frame xmlns='tkinter'
       xmlns:import='pyviews.core.modifiers.import_globals'
       xmlns:bind='pyviews.tk.modifiers.bind'
       xmlns:global='pyviews.core.modifiers.set_global'
       
       import:showinfo='tkinter.messagebox.showinfo'
       import:MessageViewModel='viewmodel.MessageViewModel'
       global:label_text='some text'

       view_model='{MessageViewModel("title", "message")}'>

    <Label>{label_text}</Label>

    <Button bind:Button-1='{lambda e: showinfo(vm.title, vm.message)}' />

</Frame>
```

In the example above we have two values in globals - vm and label_text.
Since globals is inherited from `Observable` text inside Label widget will be changed with change of 'label_text' value.
With `bind` modifier we have few issues.
Every time title or message property value of vm is changed `bind` modifier is called.
'Button-1' event callback has link to our vm value so on button click current values from vm will be used and we don't need to rebind properties every time vm are changed.
In this case we can use other binding type.

## Binding types

You can define binding type for every expression by writing type before expression:

`type:{}`

There are three binding types by default.

### oneway

Used by default if binding type is not defined explicitly.
Property value is binded to expression - everytime expression value is changed modifier is called.

`oneway:{}` or `{}`

### once

Expression is evaluated and modifier is called at first time only.

`once:{}`

It's useful for events binding:

```xml
<Frame xmlns='tkinter'
       xmlns:import='pyviews.core.modifiers.import_globals'
       xmlns:bind='pyviews.tk.modifiers.bind'
       
       import:showinfo='tkinter.messagebox.showinfo'
       import:MessageViewModel='viewmodel.MessageViewModel'

       view_model='{MessageViewModel("title", "message")}'>

    <Button bind:Button-1='once:{lambda e: showinfo(vm.title, vm.message)}' />

</Frame>
```

### twoways

Property value is binded to expression and expression is binded to property value.

`twoways:{}` or `{{}}`

To make twoways binding work expression should be property expression - `{{vm.message}}` where vm is inherited from `Observable`.
`WidgetNode` should be also inherited from `Observable` - by default it is, but it should notify about property changes.
For example `Entry` tkinter widget is wraped to `pyviews.tk.Entry` node and tkinter variable is used to track input changes.

```xml
<Frame xmlns='tkinter'
       xmlns:import='pyviews.core.modifiers.import_globals'
       
       import:MessageViewModel='viewmodel.MessageViewModel'

       view_model='{MessageViewModel("title", "message")}'>

    <Label>{{vm.title}}</Label>
    <Label text='{{vm.message}}' />

</Frame>
```

## Geometry

There are three geometry managers in tkinter:
- Place
- Pack
- Grid

To use one of managers set `geometry` property with instance of appropriate class.

```xml
<Frame xmlns='tkinter'
       import:Place='pyviews.tk.geometry.PlaceGeometry'
       import:Pack='pyviews.tk.geometry.PackGeometry'
       import:Grid='pyviews.tk.geometry.GridGeometry'
       geometry='once:{Pack(fill="x", side="left")}'>

    <Label geometry='once:{Grid(row=0, column=0)}' />

    <Button geometry='once:{Place(relx=0.1, rely=0.1, height=30)}' />
</Frame>
```

### Grid manager

To call `grid_rowconfigure` and `grid_columnconfigure` use `pyviews.tk.Row` and `pyviews.tk.Column` widget nodes.

```xml
<Frame xmlns='tkinter'
       xmlns:w='pyviews.tk'>
    <w:Row index='{0}' weight='{1}'/>
    <w:Column index='{0}' weight='{1}'/>
</Frame>
```

## Workflow

Next learn more about [application workflow](Workflow)
