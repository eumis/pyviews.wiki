# Topics

- [Create custom Widget or WidgetNode](#custom_node)

Here are examples how to substitute, add and etc pyviews functionality

## <a name='custom_node' />Create custom Widget or WidgetNode

### Custom Widget

It's the same way as creating custom widget in tkinter.
Add new class, that inherits `tkinter.Widget` class and use it in view.

```python
# custom_widgets.py
from tkinter import Widget

class CustomWidget(Widget):
    pass
```

```xml
<w:Root xmlns='tkinter'
        xmlns:w='pyviews.tk'
        xmlns:cw='custom_widgets'>
    <cw:CustomWidget />
</w:Root>
```

### Custom WidgetNode

You may need to create WidgetNode to incapsulate some logic inside it.
For instance see source code of `pyviews.tk.containers`.
You can find `For`, `If` widget nodes code.

Or you need to add two ways binding to existing widget.
`WidgetNode` inherits `ObservableEntity` so all you need is to handle widget state(input change, selected item change, etc) and call `notify` method.
For example you can see `pyviews.tk.widgets.EntryWidget` source code.

### convert_to_node

For example above we need to do one more step.
Parser every widget wraps to `WidgetNode` but `Entry` should be wrapped to `EntryWidget`.
To make it possible we need to substitute `convert_to_node` method with own implementation.
This method is called if instance created from `XmlNode` doesn't inherit `pyviews.core.node.Node`.

```python
from pyviews.core.ioc import register_value
from pyviews.tk.parsing import convert_to_node as base_convert

def custom(inst, args: NodeArgs):
    if is_ok(inst):
        # return WidgetNode
    else:
        return base_convert(inst, args)

register_value('convert_to_node', custom)
```
