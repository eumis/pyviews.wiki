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

- `Root` - wrapper under `tkinter.Tk` instance. Should be root element of application view.

```xml
<Root xmlns='pyviews.tk'>
    <!--children-->
</Root>
```

- `Container` - logic container for grouping other nodes.

```xml
<Container xmlns='pyviews.tk'>
    <!--children-->
</Container>
```

- `View` - same as `Container` but inner xml can be moved to separate file.

```xml
<!--app.xml-->
<View xmlns='pyviews.tk'
      name='some_view' />

<!--some_view.xml-->
<Container xmlns='pyviews.tk'>
    <!--children-->
</Container>
```

- `For` - parse inner xml for every item in passed collection.

```xml
<For xmlns='pyviews.tk'
     xmlns:import="pyviews.core.modifiers.import_global"

     import:Pack='pyviews.tk.geometry.PackGeometry'
     items='{range(100)}'>
    <Label geometry='{Pack()}' text='{str(index) + "_" + str(item)}'/>
</For>
```

- `If` - parse inner xml if condition property is true

```xml
<If xmlns='pyviews.tk'
    condition='{True}'>
    <!--children-->
</If>
```

## How to

Next topic is [How to](How-to)