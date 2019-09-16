# FarmLab Code Formatters

Code formatters are used to change the coding style of a file to a specified format.
This helps teams develop consistent coding styles.
This page will help you setup code formatters on your own system

## Table of content

* [C Based Languages](#c-based-languages)
  * [Install On Arch](#install-on-arch)
  * [Install On Ubuntu](#install-on-ubuntu)
  * [Usage](#usage)
* [Typescript](#typescript)
  * [Vscode extension](#vscode-extension)
  * [Install Prettier Via NPM](#install-prettier-via-npm)
  * [Usage](#usage-1)
* [Python](#python)
  * [Install On Arch](#install-on-arch-1)
  * [Install On Ubuntu](#install-on-ubuntu-1)
  * [Usage](#usage-2)


## C Based Languages

For the c based languages we use clang-format.
These languages are `c` `c++` and `javascript`

### Install On Arch
```bash
yay -Syu clang-format-all-git # or download it manually from the AUR
```

### Install On Ubuntu
```bash
sudo apt install clang-format-8.0 # or later
```

#### Usage

Simply run `clang-format -i <file>` to format a `c`, `cpp`, `h` or `js` file

## Typescript

Typescript uses prettier as its formatter.

### Vscode extension

```bash
ext install esbenp.prettier-vscode # run it in the dialog popup
```

### Install Prettier Via NPM

```bash
sudo npm install -g prettier
```

#### Usage

When using prettier in combination with vscode then add the following file to `usersettings.json`
```json
“editor.formatOnSave”: true
```

Otherwise use the following command
```bash
prettier --write "**/*.ts"
# or to check the linter withour changing the file
prettier --check "**/*.ts"
```


## Python

Python uses Black as it formatter

### Install on arch

```bash
sudo pacman -Syu python-black
```

### Install on ubuntu

```bash
sudo pip install black # or inside a virtual environment
```

#### Usage

Simple run `black` on a directory to format python code







