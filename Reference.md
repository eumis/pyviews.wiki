# Reference

## <a name='ioc' /> IoC

### Methods

IoC functionality is implemented in module `pyviews.core.ioc`.  
To register dependency use one of following methods:

```python
def register(key, initializer: callable, param=None)

def register_value(key, value, param=None)
```

To inject dependency use decorator:

```python
def inject(*injections)
```

Dependencies used in pyviews:

- parse - create instance from xml node and runs parsing steps
- convert_to_node - convert instance created from xml node to WidgetNode
- parsing_steps - list of methods, executed on node after creation
- set_attr - default modifier used to set WidgetNode attribute
- once - method to apply "once" binding type
- oneway - method to apply "oneway" binding type
- twoways - method to apply "twoways" binding type
- views_folder - relative way to folder with views
- view_ext - extension of view file

## <a name='views'/> Views

View is plain xml file. Every tag represents tkinter widget or incapsulates some logic. 