# Flake8 Builtins plugin

Check for python builtins being used as variables or parameters.

Imagine some code like this:

```python
def max_values(list, list2):
    max = list[0]
    for x in list:
        if x > 0:
            max = x

    all_values = list()
    all_values.append(max)

    max = list2[0]
    for x in list2:
        if x > 0:
            max = x
    all_values.append(max)

    return all_values

max_values([3, 4, 5, ], [5, 6, 7])
```

The last statement is not returning `[5, 7]` as one would expect,
instead is raising this exception::

```python
Traceback (most recent call last):
  File "test.py", line 17, in <module>
    max_values([3,4,5], [4,5,6])
  File "bla.py", line 6, in max_values
    all_values = list()
TypeError: 'list' object is not callable
```

**Why?** Because `max_value` function's first argument is `list` a Python builtin.
Python allows to override them, but although could be useful in some really specific use cases,
the general approach is to **not** do that as code then can suddenly break without a clear trace.

## Example

Given the following code:

```python
def my_method(object, list, dict):
    max = 5
    min = 3
    zip = (4, 3)
```

The following warnings are shown (via flake8)::

```shell
test.py:1:15: A002 argument "object" is shadowing a python builtin
test.py:1:23: A002 argument "list" is shadowing a python builtin
test.py:1:29: A002 argument "dict" is shadowing a python builtin
test.py:2:5: A001 variable "max" is shadowing a python builtin
test.py:3:5: A001 variable "min" is shadowing a python builtin
test.py:4:5: A001 variable "zip" is shadowing a python builtin
```

## Install

Install with pip::

```shell
python -m pip install flake8-builtins
```

## Options

One can use `--builtins-ignorelist` option, or configuration option,
to ignore a custom list of builtins::

```shell
flake8 --builtins-ignorelist id,copyright *.py
```

`A005` has its own option, `--builtins-allowed-modules` (also a configuration
option), to allow modules named like a standard library module::

```shell
flake8 --builtins-allowed-modules logging,socket *.py
```

## Requirements

- Python 3.11, 3.12, 3.13, 3.14, 3.15 and pypy3
- flake8

## Rules

A001:
  A variable is shadowing a Python builtin.

A002:
  An argument is shadowing a Python builtin.

A003:
  A class attribute is shadowing a Python builtin.

A004:
  An import statement is shadowing a Python builtin.

A005:
  A module is shadowing a Python standard library module (e.g: `logging` or `socket`).
  The names checked are those in
  [`sys.stdlib_module_names`](https://docs.python.org/3/library/sys.html#sys.stdlib_module_names)
  for the Python version flake8 runs on.
  Allow some of them with `--builtins-allowed-modules`.

A006:
  A lambda argument is shadowing a Python builtin.

## License

GPL 2.0
