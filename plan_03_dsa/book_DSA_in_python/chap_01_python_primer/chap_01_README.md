# Chapter 01: Python Primer

Reference notes:

This chapter is a Python brush-up before DSA. It covers the core ideas that keep code predictable, debuggable, and safe when solving problems.

1. Python basics and naming
- Python is case-sensitive: `my_number` and `My_number` are different variables.
- Identifiers should be meaningful and consistent; small naming mistakes often lead to `NameError`.
- The built-in `dir(__builtins__)` command is a quick way to explore Python's built-in functions and exceptions.

```python
my_number = 42
# print(My_number)  # NameError: name 'My_number' is not defined
print(dir(__builtins__))
```

2. Equality vs identity
- `==` compares values.
- `is` checks whether two references point to the same object in memory.
- This is important when working with lists and other mutable objects.

```python
list_a = [1, 2, 3]
list_b = [1, 2, 3]
list_c = list_a

print(list_a == list_b)  # True
print(list_a is list_b)  # False
print(list_a is list_c)  # True
```

3. Exceptions and validation
- Use built-in exceptions such as `TypeError`, `ValueError`, and `ZeroDivisionError` to signal bad inputs or invalid operations.
- Input should be validated before performing calculations.
- `try`/`except` blocks help handle predictable errors without crashing the program.

```python
value = "123abc"
try:
    print(int(value))
except ValueError:
    print("ValueError: invalid integer conversion")
```

```python
class EmptyListError(ValueError):
    pass


def calculate_mean(nums):
    if not isinstance(nums, list):
        raise TypeError("Input must be a list")
    if not nums:
        raise EmptyListError("List cannot be empty")
    if not all(isinstance(x, (int, float)) for x in nums):
        raise ValueError("All values must be numbers")
    return sum(nums) / len(nums)
```

4. Iterators and custom iteration
- An iterator is an object that supports `__iter__()` and `__next__()`.
- `StopIteration` marks the end of a sequence.
- This pattern is useful when building stream-like or custom data traversal logic.

```python
my_list = [10, 20, 30]
iterator_obj = iter(my_list)

print(next(iterator_obj))
print(next(iterator_obj))
```

```python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        value = self.current
        self.current -= 1
        return value
```

Summary:
- Python basics, comparisons, and exceptions are core skills used across all DSA topics.
- Writing safe, validated code reduces bugs and makes algorithm debugging much easier.
- This chapter is meant to be a quick reference for Python confidence before moving into problem solving.
