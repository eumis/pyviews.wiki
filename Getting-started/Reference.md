# Useful information

- [Dependencies](#dependencies)
- [Widget nodes](#widget-nodes)

## Dependencies

Here are dependencies keys that can be used to customize pyviews.

- "views_folder" - path to folder with views. Default is "views" folder relative to "\_\_main\_\_" module
- "set_attr" - default modifier used to set `WidgetNode` properties. Default is `pyviews.tk.modifiers.set_attr`
- "parsing_steps" - list of steps to init `WidgetNode` from `XmlNode`. Parameter is type of WidgetNode. If parameter is not specified steps are used to parse any `WidgetNode`. For example see `pyviews.tk.app` module
- "parse" - method gets `XmlNode` as parameters, creates `WidgetNode` instance and runs parsing steps. Default is `pyviews.core.parsing.parse`

## Widget nodes

- `pyviews.tk.widgets.Root` - wrapper under `tkinter.Tk` instance. Should be root element of application view.

```xml
<Root xmlns='pyviews.tk'>
    <!--children-->
</Root>
```

- `pyviews.tk.containers.Container` - logic container for grouping other nodes.

```xml
<Container xmlns='pyviews.tk'>
    <!--children-->
</Container>
```

- `pyviews.tk.containers.View` - same as `Container` but inner xml can be moved to separate file.

```xml
<!--app.xml-->
<View xmlns='pyviews.tk'
      name='some_view' />

<!--some_view.xml-->
<Container xmlns='pyviews.tk'>
    <!--children-->
</Container>
```

- `pyviews.tk.containers.For` - parse inner xml for every item in passed collection.

```xml
<For xmlns='pyviews.tk'
     xmlns:tk='tkinter'
     items='{range(100)}'>
    <tk:Label text='{str(index) + "_" + str(item)}'/>
</For>
```

- `pyviews.tk.containers.If` - parse inner xml if condition property is true

```xml
<If xmlns='pyviews.tk'
    condition='{True}'>
    <!--children-->
</If>
```

## Modifiers

- `pyviews.core.modifiers.set_global` - add passed value to node globals

```xml
<Container xmlns='pyviews.tk'
           xmlns:tk='tkinter'
           xmlns:global='pyviews.core.modifiers.set_global'
           
           global:value='label text'>
    <tk:Label text='{value}'/>
</Container>
```

- `pyviews.core.modifiers.import_global` - import path and add value to node globals

```xml
<Container xmlns='pyviews.tk'
           xmlns:tk='tkinter'
           xmlns:import='pyviews.core.modifiers.import_global'
           
           import:join_path='os.path.join'>
    <tk:Label text='{join_path("folder", "file.txt")}'/>
</Container>
```

- `pyviews.core.modifiers.inject_global` - gets value from ioc container by passed key and add it to node globals

```xml
<Container xmlns='pyviews.tk'
           xmlns:tk='tkinter'
           xmlns:inject='pyviews.core.modifiers.inject_global'
           
           import:views='views_folder'>
    <tk:Label text='{views}'/>
</Container>
```

- `pyviews.tk.modifiers.bind`, `pyviews.tk.modifiers.bind_all` - binds widget to event

```xml
<Container xmlns='pyviews.tk'
           xmlns:tk='tkinter'
           xmlns:bind='pyviews.tk.modifiers.bind'>
    <tk:Button bind:Button-1='once:{lambda e: print("clicked")}'/>
</Container>
```

- `pyviews.tk.modifiers.set_attr` - "default" modifier. Called when implicitly

```xml
<Container xmlns='pyviews.tk'
           xmlns:tk='tkinter'
           xmlns:set_attr='pyviews.tk.modifiers.set_attr'>
    <tk:Label text='label text'/>
    <tk:Label set_attr:text='label text'/>
</Container>
```

- `pyviews.tk.modifiers.config` - calls `config` method of tkinter widget

```xml
<Container xmlns='pyviews.tk'
           xmlns:tk='tkinter'
           xmlns:config='pyviews.tk.modifiers.config'>
    <tk:Label config:text='label text'/>
</Container>
```

- `pyviews.tk.modifiers.visible` - if condition is true - applies geometry, in other case calls `grid_forget`, `pack_forget`, etc. method of widget, xml attribute is not used

```xml
<Container xmlns='pyviews.tk'
           xmlns:tk='tkinter'
           xmlns:import='pyviews.core.modifiers.import_global'
           xmlns:visible='pyviews.tk.modifiers.visible'

           import:Pack='pyviews.tk.geometry.PackGeometry'>
    <tk:Label geometry='{Pack()}'
              visible:_='{True}'/>
</Container>
```

## How to

Next topic is [How to](How-to)