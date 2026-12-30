# Python Operators Guide: `*` and `**`

This guide explains the two asterisk operators in Python function calls and definitions. They are related but serve different purposes depending on where they appear.

## 1. Collect positional arguments with `*args`

In a function definition, a single asterisk collects extra positional arguments into a tuple:

```python
def describe(*args):
    return args

describe("red", "green", "blue")
# ("red", "green", "blue")
```

## 2. Unpack an iterable with `*`

In a function call, a single asterisk expands an iterable into positional arguments:

```python
def add(a, b, c):
    return a + b + c

values = [2, 3, 5]
add(*values)  # equivalent to add(2, 3, 5)
```

## 3. Collect keyword arguments with `**kwargs`

In a function definition, two asterisks collect extra keyword arguments into a dictionary:

```python
def describe_options(**kwargs):
    return kwargs

describe_options(color="blue", size="large")
# {"color": "blue", "size": "large"}
```

## 4. Unpack a mapping with `**`

In a function call, two asterisks expand a mapping into keyword arguments:

```python
def create_user(name, active):
    return {"name": name, "active": active}

options = {"name": "Ada", "active": True}
create_user(**options)
```

The mapping keys must be valid keyword parameter names, and they must not conflict with separately supplied keyword arguments.

## 5. Combine both forms

```python
def report(title, *items, **metadata):
    return {
        "title": title,
        "items": items,
        "metadata": metadata,
    }

report("Inventory", "pen", "book", owner="Ada", count=2)
```

Here, `title` receives the first positional argument, `items` collects the remaining positional arguments, and `metadata` collects keyword arguments.

## 6. Expand multiple iterables or mappings

```python
first = [1, 2]
second = [3, 4]
combined = [*first, *second]

defaults = {"timeout": 10, "retries": 2}
overrides = {"timeout": 30}
settings = {**defaults, **overrides}  # later keys replace earlier keys
```

## Quick reference

| Syntax | In a definition | In a call / expression |
|---|---|---|
| `*` | Collect extra positional arguments into a tuple | Expand an iterable |
| `**` | Collect extra keyword arguments into a dictionary | Expand a mapping into keyword arguments |

## Common mistakes

- Passing a list without `*` when a function expects separate positional arguments.
- Passing a dictionary without `**` when a function expects named keyword arguments.
- Supplying the same keyword twice after mapping expansion.
- Assuming `*args` is a list; it is a tuple.
- Assuming `**kwargs` is a special object; it is an ordinary dictionary.

## License

See the repository's `LICENSE` file.
