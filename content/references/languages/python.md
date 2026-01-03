---
draft: false
title: 'Python Language Reference'
---

# Reference Docs

https://docs.python.org/3/tutorial/index.html

## Style

https://peps.python.org/pep-0008/

Google has additional rules to reference as needed, but aren't necessarily all used for my projects. Any rules that
are used should be specifically noted in this document.

https://google.github.io/styleguide/pyguide.html

# Basic Example

```python
names = []
while len(names) == 0 or names[-1] != "":
  name = input()
  names.append(name)
for name in names:
  if name == "World":
    print("Hello World!")
  elif len(name) > 12:
    print(f"Hello {name[:9]}...")
  else:
    print(f"Hello {name}")
```

# Language Features

## Slices

```python
data[0]   # item in position 0
data[-2]  # second-last item
data[2:5] # items from position 2 (included) to 5 (excluded)
data[4:]  # items from position 4 (included) to the end
```

## Strings

### Substrings

Single letters or substrings can be accessed using a slice. See the [Slices](#Slices) section for slicing syntax.

### Concatenation

Avoid using `+` to concatenate strings, maybe ok for a simple case of adding two strings. Never use `+` in a loop.

Two string literals can be concatenated without an operator, just having the strings next to each other.

```python
print(
  "Hello"
  "World"
)
```

## Collections

### Lists

```python
squares = [1, 4, 9, 16, 25]
```

See the [Slices](#Slices) section for slicing syntax to access a single thing in a list, or a sub-list.

Getting a slice returns a shallow copy. 

Assignment to slices modifies the list and any other existing references to the list. Can remove items or change the
size of the list.

# Style Guide

In addition to PEP 8, here are some addition personal rules.

## Strings

PEP 8 doesn't recommend using single or double quotes for strings, except in cases where it's possible to avoid
escaped single or double quotes.

Personal style is to generally use single quotes, especially for "code" strings, such as keys. Use double quotes 
for "human" strings, such as text that will be displayed to a user or will be saved in a log.
