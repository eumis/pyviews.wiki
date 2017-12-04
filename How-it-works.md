# pyviews concepts

## application flow

<img src="flow.png" alt='application flow' />

## Setup IoC dependencies

To make pyviews customization and extensibility easy some functionality is registered as [ioc dependencies](Reference#ioc)

## Xml file

[Views](Reference) are plain xml files. By default views are stored in folder `views' - it can be changed by setting dependency 'views_folder'. Default extension of view file is '.xml' - it can be change by setting dependency 'view_ ext'.

## XmlNode

View is parsed and created [XmlNode](Reference) instance for every xml node.

## WidgetNode

Object is created for every XmlNode by following rules: xml namespace is module, tag name is class name. This object should be instance of [WidgetNode](Reference), if it's not -[convert_to_node](Reference) is called to get WidgetNode.

## Parsing steps

Parsing steps are list of methods that include by default attribute setup and parsing children.

### Attribute set

Attribute set is applied by [modifiers](Reference). Default modifier calls WidgetNode's method setattr. Value of attribute can be [expression](Reference).

### Expressions

[Expressions](Reference) are executed as python expressions. Property `globals` of WidgetNode is dictionary with values passed to the expression as globals.

### Binding

In case expression contains [Observable](Reference) entries [binding](Reference) is created. On every observable change expression is evaluated and result is set to binded property.

### Modifiers

[Modifiers](Reference) is method like 

```python
def modifier(node, key ,value)
```

that is called to set up attribute