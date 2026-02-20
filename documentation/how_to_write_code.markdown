# Python Style Guide and Best Practices

## Introduction
This document outlines the HORIZON python Style Guide based on **PEP 8** and best practices for writing clean, readable, and maintainable Python code. It covers code layout, naming conventions, comments, error handling, and more.

## PEP 8 Style Guide

### Code Layout

#### Fucntions Rules
1. Always describe the functionality of funciton by adding comment in begining of funciton
2. Always add function parameter hints type.
3. Always add fucntion return type in start of function

```python
def add_numbers(a: int, b: int) -> int:
    """
    Adds two integers and returns the result.

    Parameters:
        a (int): The first number to add.
        b (int): The second number to add.

    Returns:
        int: The sum of the two input numbers.
    """
    return a + b
```


#### Indentation
Use **4 spaces** per indentation level. Avoid tabs.

```python
def example_function():
    print("Indented with 4 spaces")
```

#### Maximum Line Length
Limit lines to **79 characters** for code and **72 characters** for docstrings/comments.

```python
# Good
total = a + b + c

# Bad
total_calculation_result = a + b + c + d + e + f + g + h + i + j
```

Break long lines logically:

```python
total = (a + b + c +
         d + e)
```

#### Blank Lines
- Use **2 blank lines** between top-level function/class definitions.
- Use **1 blank line** between class methods.

```python
class MyClass:
    def method_one(self):
        pass

    def method_two(self):
        pass


def top_level_function():
    pass
```

#### Imports
- Place imports at the file's top.
- Group imports: **standard library**, **third-party**, **local modules**.
- Avoid wildcard imports (`from module import *`).

```python
import os
import sys

import requests

from my_package import my_module
```

### Whitespace
- Use spaces around operators (`=`, `+`, `-`, etc.) and after commas.
- No spaces inside parentheses, brackets, or before commas.

```python
x = 1 + 2
my_list = [1, 2, 3]
```

- Avoid trailing whitespace.

### Naming Conventions
- **Variables/Functions**: Use `snake_case`.
- **Classes**: Use `CamelCase`.
- **Constants**: Use `UPPER_SNAKE_CASE`.
- **Private Identifiers**: Use a leading underscore (e.g., `_private_method`).

```python
user_name = "Alice"
class UserProfile:
    pass
MAX_CONNECTIONS = 100
```

### Comments
- Explain **why**, not **what**, unless the code is complex.
- Use complete sentences for block comments.
- Use inline comments sparingly, with two spaces before.

```python
# Calculate total price including tax.
total = price + (price * tax_rate)
```

- Use triple quotes for docstrings (PEP 257).

```python
def add(a: int, b: int) -> int:
    """Add two integers and return the result.

    Args:
        a: First integer.
        b: Second integer.

    Returns:
        Sum of a and b.
    """
    return a + b
```

### String Quotes
Use single (`'`) or double (`"`) quotes consistently. Prefer double quotes for docstrings.

```python
name = 'Alice'
description = "User's profile information"
```

## Best Practices

### Code Organization
- Modularize code into functions, classes, or modules.
- Use `if __name__ == "__main__":` for main program logic.
- Avoid global variables.

```python
if __name__ == "__main__":
    main()
```

### Error Handling
- Handle specific exceptions, avoid bare `except`.
- Use context managers (`with` statements) for resources.

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")

with open('file.txt', 'r') as file:
    content = file.read()
```

### Type Hints (PEP 484)
Use type hints for readability and static checking.

```python
from typing import Optional

def greet(name: str) -> str:
    return f"Hello, {name}"
```

### Performance
Use list comprehensions or generator expressions for efficiency.

```python
squares = [x**2 for x in range(10)]
```

### Testing
Write unit tests with frameworks like `unittest` or `pytest`.

```python
import unittest

class TestMathOperations(unittest.TestCase):
    def test_add(self):
        self.assertEqual(add(2, 3), 5)
```

### Version Control and Collaboration
- Use linters (`flake8`, `pylint`) and formatters (`black`, `isort`).
- Follow consistent commit message styles.

```bash
pip install black flake8 isort
black .
flake8 .
isort .
```

### Security
- Validate and sanitize user input.
- Use secure libraries like `secrets`.

```python
import secrets

token = secrets.token_hex(16)
```

### Maintainability
- Refactor regularly.
- Use descriptive names.
- Follow DRY (Don't Repeat Yourself) principles.

## Tools
- **Formatters**: `black`, `isort`.
- **Linters**: `flake8`, `pylint`, `mypy`.
- **Pre-commit Hooks**: Automate checks before commits.

```yaml
repos:
- repo: https://github.com/psf/black
  rev: 23.3.0
  hooks:
  - id: black
```

## Resources
- [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- [PEP 257](https://www.python.org/dev/peps/pep-0257/)
- Books: *Clean Code* by Robert C. Martin, *Fluent Python* by Luciano Ramalho.