Each source file should be prefixed with a License claim.
An example of such a tool is can be found on [github][url]

Here is a short example on how to install such a tool and how to execute it on your repos.

1. Clone the repository
```sh
$ git clone https://github.com/F0xedb/source-marking-system.git
```

2. Give correct permissions
```sh
$ chmod 755 source-marking-system/source-notate
```

3. Copy the executable to $PATH
```sh
$ sudo cp source-marking-system/source-notate /usr/bin/source-notate
```

4. Go to the root directory of your source code and write license to all source files
```sh
source-notate -c LICENSE . # where . is the current directory
```

If `LICENSE` is not in that directory you should copy it from the documentation repository.

## extra tips

If your coding language is not found you can use the following command

```sh
source-notate -c LICENSE --language ts src/type.ts # ts is an alias for typescript
```
Here is a list of aliases and there respective language used in farmlab

* html - HTML
* css - CSS
* js - Javascript
* ts - Typescript
* py - Python
* c - C, Arduino
* cpp - C++


For more information on how to use this tool refer to the `README` of that repository




<!-- Variables -->
[url]: https://github.com/F0xedb/source-marking-system