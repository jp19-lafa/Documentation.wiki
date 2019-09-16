# FarmLab Markdown style


This document describes the formatting style used for markdown in any FarmLab Repository.

We'll definitely be tweaking and amending this over time, so let's consider it a living document. :)


### Naming

[](#names-title) Each title must start with a capital letter in each word. Two spaces must be provided before a title and one after.

###### Right:

```markdown
# Hello

# Installation On Arch

```

###### Wrong:

```markdown
# hello

# Installation on arch
# Installation On Ubuntu
```

[](#names-subtitles) Each subtitle must have an additional `#` to denote the extra sublevel. A single `#` can only be used for the markdown main title and nothing else.

###### Right:

```markdown
# Page Title

Page title here


## Subtitle 1

Text Here


### SubSubtitle 1

SubSubtext here


## Subtitle 2

Text Here

```

###### Wrong:

```markdown
# Page Title

Page title here


# Subtitle 1

Text Here


#### SubSubtitle 1

SubSubtext here


# Subtitle 2

Text Here

```

### Lists

[](#list) A list must either use a `number` or a `*`

###### Right:

```markdown
* index 1
* index 2
* index 3

```

###### Wrong:

```markdown
- index 1
- index 2
- index 3
```

### Highlighting

[](#highlight-small-string) A simple string must be highlighted with a single backtick \` `* or -` are not allowed.

###### Right:

```markdown
When defining a function supply a `EFileSystemType`

```

###### Wrong:

```markdown
When defining a function supply a **EFileSystemType**
```


[](#highlight-code) When showing code as an example you must specify the language as well

###### Right:

````markdown
```bash
echo Hello
```
````

###### Wrong:

````markdown
```
echo Hello
```
````


### Variables

[](#var) All marco's and variables should be defined at the bottom of a file

###### Right:

```markdown
[I'm a reference-style link][variable]

## heading

Text

[variable]: https://www.somewebsite.org
```

###### Wrong:

```markdown
[I'm a reference-style link][variable]
[variable]: https://www.somewebsite.org
## heading

Text
```

[](#links) All links must use a variable and not a hardcoded link

###### Right:

```markdown
[I'm a reference-style link][variable]
[variable]: https://www.somewebsite.org
```

###### Wrong:

```markdown
[I'm a reference-style link](https://www.somewebsite.org)
```

### Tables

[](#links) A table must be aligned

###### Right:

```markdown
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
```

###### Wrong:

```markdown
Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
```

### Blockquotes

[](#quotes) When using blockquotes that are very long use multiple `>` below eachother.

###### Right:

```markdown
> This is a very long line that will still be quoted properly when it wraps. 
> Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. 
> Oh, you can *put* **Markdown** into a blockquote.
```

###### Wrong:

```markdown
> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote. 
```

### Inline HTML

[](#html) Inline HTML is allowed provided it doesn't make the source code unclear (what is html and what is markdown)

###### Right:

```markdown
<img src="">

# title
```

###### Wrong:

```markdown
<img src="">
<div>
# title
</div>
```








