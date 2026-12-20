# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```
from abc import ABC, abstractmethod
import math


# Abstract Class
class Shape(ABC):
  @abstractmethod
  def calculate_area(self):
    pass


# Subclass Rectangle
class Rectangle(Shape):
  def __init__(self, length=5, breadth=3):
    self.length = length
    self.breadth = breadth

  def calculate_area(self):
    area = self.length * self.breadth
    print(f"Area of Rectangle: {area}")


# Subclass Circle
class Circle(Shape):
  def __init__(self, radius=4):
    self.radius = radius

  def calculate_area(self):
    area = math.pi * (self.radius**2)
    print(f"Area of Circle: {area:.2f}")


# Create Objects & Call Methods
rect = Rectangle()
rect.calculate_area()

circle = Circle()
circle.calculate_area()
```
## Output
```
Area of Rectangle: 15
Area of Circle: 50.27
```
## Result
Here is the Python program, output, and result you can paste directly into your `Abstraction .md` file to match your algorithm:

## 💻 Program

```python
from abc import ABC, abstractmethod
import math


# Abstract Class
class Shape(ABC):
  @abstractmethod
  def calculate_area(self):
    pass


# Subclass Rectangle
class Rectangle(Shape):
  def __init__(self, length=5, breadth=3):
    self.length = length
    self.breadth = breadth

  def calculate_area(self):
    area = self.length * self.breadth
    print(f"Area of Rectangle: {area}")


# Subclass Circle
class Circle(Shape):
  def __init__(self, radius=4):
    self.radius = radius

  def calculate_area(self):
    area = math.pi * (self.radius**2)
    print(f"Area of Circle: {area:.2f}")


# Create Objects & Call Methods
rect = Rectangle()
rect.calculate_area()

circle = Circle()
circle.calculate_area()

```

---

## Output

```text
Area of Rectangle: 15
Area of Circle: 50.27

```

---

## Result

Thus, the abstract class `Shape` with the abstract method `calculate_area()` was successfully created and implemented in the `Rectangle` and `Circle` subclasses using Python's `abc` module.
