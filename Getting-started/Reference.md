# Useful information

- [Dependencies](#dependencies)

## <a name='dependencies'></a>Dependencies

Here are dependencies keys that can be used to customize pyviews.

- "views_folder" - path to folder with views. Default is "views" folder relative to "\_\_main\_\_" module
- "set_attr" - default modifier used to set `WidgetNode` properties. Default is `pyviews.tk.modifiers.set_attr`
- "parsing_steps" - list of steps to init `WidgetNode` from `XmlNode`. Parameter is type of WidgetNode. If parameter is not specified steps are used to parse any `WidgetNode`. For example see `pyviews.tk.app` module
- "parse" - method gets `XmlNode` as parameters, creates `WidgetNode` instance and runs parsing steps. Default is `pyviews.core.parsing.parse`

## How to

Next topic is [How to](How-to)