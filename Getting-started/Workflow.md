# Application flow

<img src="flow.png" alt='application flow' />

## Application setup

Two steps are required to run pyviews application:
- Register default dependencies by calling method `pyviews.tk.app.register_dependencies`.
- call `pyviews.tk.app.launch` method passing application view name - view with `Root` widget node

```python
from os import path
from pyviews.core.ioc import register_value
from pyviews.tk.app import register_dependencies, launch

def run():
    register_dependencies()
    register_value('views_folder', get_views_path())
    launch('app')

def get_views_path():
    root = path.dirname(path.realpath(__file__))
    return path.join(root, 'views')

if __name__ == '__main__':
    run()
```

## Dependency injection

Dependency injection is represented by `pyviews.core.ioc` module.

To register dependency use following methods:

```python

def register(key, initializer: callable, param=None)

def register_value(key, value, param=None)

def inject(*injections)
```

`register` gets function or constructor as initializer. It means initializer is called to get dependency instance.

`register_value` registers instance.

`inject` is function decorator.

usage example

```python
# one_module.py
from pyviews.core.ioc import register_value

def some_dep():
    pass

register_value('some_dep', some_dep)

# two_module.py
from pyviews.core.ioc import inject

@inject('some_dep')
def some_func(*args, some_dep=None):
    pass
```

## Parsing

Xml view is translated to tree of `pyviews.core.xml.XmlNode` instances.
XmlNodes are parsed one by one with perorder tree traversal.
XmlNode parsing consists from parsing steps, that are setup as dependency.
Parsing step is function of type:

```python
def parsing_step(node):
    # node.xml_node - XmlNode instance
    pass
```

## launch

`mainloop` method is called for root.

## Reference

[Reference](Reference) contains useful info about api, widgets, etc.customi