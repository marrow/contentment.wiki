Contentment allows for easy import and export of individual assets or whole trees. This document contains notes on the format.

The smallest acceptable XML file is:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Extract xmlns="https://xml.webcore.io/component/asset/1.0">
</Extract>
```

This describes an export that exported nothing.  The root tag of valid Contentment XML must always be `Extract`.


# Object Protocol

All objects persisted in the database must support data interchange. There are legal reasons for this, but it does provide a convenient method to perform backups. Objects participating in this protocol **must** define an `__xml__` method that accepts one named argument, `recursive`, defaulting to `False`. This method **must** return an iterable of the unicode XML fragments used to describe that object. Template functions built using [cinje](https://github.com/marrow/cinje) are suitable.

A Python example:

```python
class Something:
	def __xml__(self, recursive=False):
		return ["<Something />"]
```

Or, given the following cinje template:

```python
# encoding: cinje

: def export obj, recursive=False
	<Something />
```

The following Python would be valid:

```python
from template import export

class Something:
	__xml__ = export
```