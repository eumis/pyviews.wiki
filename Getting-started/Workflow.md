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

## IoC
