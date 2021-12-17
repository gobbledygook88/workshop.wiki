Python Cheatsheet
=================

## Types

### Basic types

| Name    | Examples        | Built-in function |
| ------- | --------------- | ----------------- |
| Integer | `1`, `2`, `3`   | `int()`           |
| Float   | `1.1`, `40.3`   | `float()`         |
| Boolean | `True`, `False` | `bool()`          |
| String  | `"hello"`       | `str()`           |
| None    | `None`          |                   |

### Enums

```python
from enum import Enum


class Flowers(Enum):
   sunflower = "sunflower"
   daisy = "daisy"
```

## Containers

### List

* Ordered
* Can be added to and items can be removed

```python
a = [1, 2, 3]
a.append(5)  // [1, 2, 3, 5]
a.pop()      // 5
a[0]         // 1
2 in a       // True
8 in a       // False
```

### Tuple

* Immutable
* Items can be accessed similarly to lists

```python
b = (1, 2, 3)
b = tuple([1, 2, 3])
```

### Set

* Items are unique

```python
numbers = [1,1,2,3,3,4]
a = set(numbers)  // {1, 2, 3, 4}
b = {3, 4, 5, 6}

a.add(5)  // {1, 2, 3, 4, 5}
a.add(1)  // {1, 2, 3, 4, 5}

a.union(b)         // {1, 2, 3, 4, 5, 6}
a.intersection(b)  // {3, 4}
```

### Dictionary

* Key-value pairs / hash-map
* Keys must be hashable

```python
a = {
  "key": "value",
  1: "foo",
}

a["key"]  // "value"
```

## Flow control

### Conditionals

```python
if marcus:
    print('yay')
elif rosie:
    print('hurrah')
else:
    print('james')
```

### Loops

```python
for number in numbers:
    print(number * 2)
```

```python
d = {'foo': 1, 'bar': 2}

// prints the keys of the dictionary
for key in d:
    print(key)

// prints the values of the dictionary
for value in d.values():
    print(value)

// prints both the values and the keys
for key, value in d.items():
    print(key, value)
```

## Functions

* Positional and keyword arguments

```python
def foo(a, b, foo=None, bar=5):
    print(a, b, foo, bar)

foo(1, 2)                   // 1, 2, None, 5
foo(1, 2, bar=10)           // 1, 2, 10, 5
foo(1, 2, bar=10, foo=100)  // 1, 2, 10, 100
```

* 'Wildcard' arguments

```python
def func(*args, **kwargs):
    pass

func(1, 2, 3)              // args: (1, 2, 3)
func(foo=1, bar=2, baz=3)  // args: () kwargs: {"foo": 1, "bar": 2, "baz": 3} 
```