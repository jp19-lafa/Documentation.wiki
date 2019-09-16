# FarmLab Python coding style

For low-level styling (spaces, parentheses, brace placement, etc), all code should follow the format specified in the`black` formatter.


This document describes the coding style used for python code in any FarmLab Repository. If it contains `python`. Than please use `black` as the formatter.  All new code should conform to this style.

We'll definitely be tweaking and amending this over time, so let's consider it a living document. :)


### Names

[](#names-basic) A combination of CamelCase and snake\_case. Use CamelCase (Capitalize the first letter, including all letters in an acronym) in a class, or module name. Use snake\_case (all lowercase, with underscores separating words) for variable and function names.

###### Right:

```python
class Mqtt:
buffer_size
class ConnectionEditor:
def connection_path():
```

###### Wrong:

```python
class data:
bufferSize
class Connectioneditor:
def MIME_Type()
```

[](#names-full-words) Use full words, except in the rare case where an abbreviation would be more canonical and easier to understand.

###### Right:

```python
character_size
length
tab_index # More canonical.
```

###### Wrong:

```python
char_size
len
tabulation_index # Goofy.
```

[](#names-data-members) Data members in python classes should be private. Static data members should be prefixed by "s\_". Other data members should be prefixed by "m\_". Global variables should be prefixed by "g\_".

###### Right:

```python
class Dialog:
    __length = 0;
    def length(self):
        return self.__length
```

###### Wrong:

```python
class Dialog:
    length = 0
```

[](#names-setter-getter) Precede setters with the word "set". Use bare words for getters. Setter and getter names should match the names of the variables being set/gotten.

###### Right:

```python
def set_port(self, port): 
  self.__port = port # Sets __port.
def port(self):
  return self.__port # Returns __port.
```

###### Wrong:

```python
def set_port(self, port):
 self.__port = port # Sets __port.
def get_port(self)
 return self.__port # Returns __port.
```

[](#names-out-argument) Precede getters that return values through out arguments with the word "get".

###### Right:

```python
def get_filename_and_inode_id(self, name, id):
```

###### Wrong:

```python
def filename_and_inode_id(self, name, id):
```

[](#names-verb) Use descriptive verbs in function names.

###### Right:

```python
def convert_to_ascii(self, text, size):
```

###### Wrong:

```python
def to_ascii(self, text, size):
```

[](#names-enum-to-bool) Prefer enums to bools on function parameters if callers are likely to be passing constants, since named constants are easier to read at the call site. An exception to this rule is a setter function, where the name of the function already makes clear what the boolean is.

###### Right:

```python
do_something(something, EFooBar.Yes)
paint_text_with_shadows(context, ..., text_stroke_width > 0, is_horizontal())
set_resizable(False)
```

###### Wrong:

```python
do_something(something, False):
set_resizable(NotResizable):
```

[](#names-enum-members) Enum members should use InterCaps with an initial capital letter. The name of the enum itself must be prefixed with the letter E. Enums are regular classes that don't inherit from Enum and has only public variables

[](#names-interface) Interfaces should start with the letter I.

[](#names-docstring) Each method and class must contain a docstring telling the user what the class/method does followed by how to use it.

###### Right:

```python
class Mqtt:
 """
 Start and manage a mqtt connection to a mqtt server
 Supply the connection info to the constructor and call
 @start() to start the connection
 add callback to specific event via the 
 @event(name, callback) function
 """
 def start():
  """
  Start a connection to the mqtt broker. 
  This method must be called first before calling any other method
  """
 def event(name, callback):
  """
  Run a callback whenever a certain event happens
  @name is a value from EMqttEvent telling us what callback to run after a event happens
  @callback is a function that is ran every time a event runs. The callback receives one argument
  This argument is the payload from the mqtt broker 
  """
```

###### Wrong:

```python
class Mqtt:
 """
 @start() to start the connection
 add callback to specific event via the 
 @event(name, callback) function
 """
 def start():
  """
  Must be called first
  """
 def event(name, callback):
  """
  name is a name
  callback is a function that is called
  """
```

### Singleton pattern

[](#singleton-static-member) Use a static member function named "the()" to access the instance of the singleton.

###### Right:

```python
class UniqueObject:
    @classmethod
    def the(self):
```

###### Wrong:

```python
class UniqueObject:
    @classmethod
    def shared(self):
```

### Comments

[](#comments-sentences) Make comments look like sentences by starting with a capital letter and ending with a period (punctation). One exception may be end of line comments like this `if x == y: # false for NaN`.

[](#comments-fixme) Use FIXME: (without attribution) to denote items that need to be addressed in the future.

###### Right:

```python
draw_jpg() # FIXME: Make this code handle jpg in addition to the png support.
```

###### Wrong:

```python
draw_jpg() # FIXME(joe): Make this code handle jpg in addition to the png support.
```

```python
draw_jpg() # TODO: Make this code handle jpg in addition to the png support.
```