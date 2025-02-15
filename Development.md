# Plugins

Adding a new plugin must follow the standard directory layout
-> plugins
  -> <plugin_name>
    -> input
    -> processor 
    -> output

Within each folder input|processor|output you create a new python file with a name that is not already used by another plugin, and then inside that file a class is created with the same name.

test.py
```
from classes import processor

class test(processor.processor):
    pass
```

All section classes input|processor|output support a constructor __init__ that passes in any properties defined in the yaml config as kwargs

```
from classes import processor

class test(processor.processor):
    def __init__(self,**kwargs):
        pass
```

Using the constructor you can require users to pass in values such as field that can then be later used.

```
from classes import processor

class test(processor.processor):
    def __init__(self,**kwargs):
        self.field = kwargs.get("field")
```

## Processors

Creating new processors is the simplest pipeline section type to create. Within the processor class we create a function called process, this takes in an event and returns an event.

```
from classes import processor

class sample(processor.processor):
    def process(self,event):
        return event
```

Within the process function you are free to modify and manipulate the event as needed. 