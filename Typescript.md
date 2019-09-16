# FarmLab Typescript coding style

For low-level styling (spaces, parentheses, brace placement, etc), all code should follow the format specified in `.prettierrc` in the project root.


This document describes the coding style used for typescript code in any FarmLab Repository. If it contains `typescript`. Than please add the`.prettierrc` in the project root.  All new code should conform to this style.

We'll definitely be tweaking and amending this over time, so let's consider it a living document. :)


### Names

[](#names-basic) A combination of CamelCase and snake\_case. Use CamelCase (Capitalize the first letter, including all letters in an acronym) in a class, struct, or namespace name. Use snake\_case (all lowercase, with underscores separating words) for variable and function names.

###### Right:

```ts
class Mqtt{}
buffer_size: number;
class ConnectionEditor{}
connection_path(): string;
```

###### Wrong:

```ts
class data{}
bufferSize: number;
class Connectioneditor{}
MIME_Type(): string;
```

[](#names-full-words) Use full words, except in the rare case where an abbreviation would be more canonical and easier to understand.

###### Right:

```ts
character_size: string;
length: string;
tab_index: number; // More canonical.
```

###### Wrong:

```ts
char_size: string;
len: string;
tabulation_index: number; // Goofy.
```

[](#names-data-members) Data members in typescript classes should be private. Static data members should be prefixed by "s\_". Other data members should be prefixed by "m\_". Global variables should be prefixed by "g\_".

###### Right:

```ts
// only export outer classes
export class Dialog {
    private m_length: number = 0;
    public length(){ return this.m_length; }
};
```

###### Wrong:

```ts
class Dialog {
public length: number = 0 ;
};
```

[](#names-setter-getter) Precede setters with the word "set". Use bare words for getters. Setter and getter names should match the names of the variables being set/gotten.

###### Right:

```ts
set_port(port: number): void { this.m_port = port; } // Sets m_port.
port(): number { return this.m_port; } // Returns m_port.
```

###### Wrong:

```ts
set_port(port: number): void { this.m_port = port; }// Sets m_port.
get_port(): number { return this.m_port; } // Returns m_port.
```

[](#names-out-argument) Precede getters that return values through out arguments with the word "get".

###### Right:

```ts
get_filename_and_inode_id(name: string, id: InodeIdentifier): void {}
```

###### Wrong:

```ts
filename_and_inode_id(name: string, id: InodeIdentifier): void {}
```

[](#names-verb) Use descriptive verbs in function names.

###### Right:

```ts
convert_to_ascii(text: char[], size: number): bool {}
```

###### Wrong:

```ts
to_ascii(text: char[], size: number): bool {}
```

[](#names-enum-to-bool) Prefer enums to bools on function parameters if callers are likely to be passing constants, since named constants are easier to read at the call site. An exception to this rule is a setter function, where the name of the function already makes clear what the boolean is.

###### Right:

```ts
do_something(something, EFooBar.Yes) {}
paint_text_with_shadows(context, ..., text_stroke_width > 0, is_horizontal()) {}
set_resizable(false) {}
```

###### Wrong:

```ts
do_something(something, false) {}
set_resizable(NotResizable) {}
```

[](#names-enum-members) Enum members should use InterCaps with an initial capital letter. The name of the enum itself must be prefixed with the letter E.

[](#names-interface) Interfaces should start with the letter I.

[](#semicolon) Put a semicolon after every instruction even when it would work without.

###### Right:

```ts
buffer_size: number;
console.log('hello');
```

###### Wrong:

```ts
buffer_size: number
console.log('hello')
```

[](#punctuation-vector-index) Prefer index or range-for over iterators in Vector iterations for terse, easier-to-read code.

###### Right:

```ts
for (child : children)
    child.do_child_thing();
```


#### OK:

```ts
for (let i = 0; i < children.size(); i++)
    children[i].do_child_thing();
```

###### Wrong:

```ts
for (let it = children.begin(); it != children.end(); it++)
    it.do_child_thing();
```

### Singleton pattern

[](#singleton-static-member) Use a static member function named "the()" to access the instance of the singleton.

###### Right:

```ts
class UniqueObject {
public static the(): UniqueObject {}
```

###### Wrong:

```ts
class UniqueObject {
public static shared(): UniqueObject {}
...
```

### Comments

[](#comments-sentences) Make comments look like sentences by starting with a capital letter and ending with a period (punctation). One exception may be end of line comments like this `if (x === y) // false for NaN`.

[](#comments-fixme) Use FIXME: (without attribution) to denote items that need to be addressed in the future.

###### Right:

```ts
draw_jpg(); // FIXME: Make this code handle jpg in addition to the png support.
```

###### Wrong:

```ts
draw_jpg(); // FIXME(joe): Make this code handle jpg in addition to the png support.
```

```ts
draw_jpg(); // TODO: Make this code handle jpg in addition to the png support.
```