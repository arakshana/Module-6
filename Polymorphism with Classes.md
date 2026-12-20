# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```
# Create Class Beans
class Beans:
  def type(self):
    print("Vegetable")

  def color(self):
    print("Green")


# Create Class Mango
class Mango:
  def type(self):
    print("Fruit")

  def color(self):
    print("Yellow")


# Define Generic Function
def func(obj):
  obj.type()
  obj.color()


# Create Objects
obj_beans = Beans()
obj_mango = Mango()

# Pass objects to the generic function
func(obj_beans)
func(obj_mango)
```
## Output
```
Vegetable
Green
Fruit
Yellow
```
## Result
Here is the Python program, output, and result you can paste directly into your `Polymorphism with Classes.md` file to match your algorithm:

## 💻 Program

```python
# Create Class Beans
class Beans:
  def type(self):
    print("Vegetable")

  def color(self):
    print("Green")


# Create Class Mango
class Mango:
  def type(self):
    print("Fruit")

  def color(self):
    print("Yellow")


# Define Generic Function
def func(obj):
  obj.type()
  obj.color()


# Create Objects
obj_beans = Beans()
obj_mango = Mango()

# Pass objects to the generic function
func(obj_beans)
func(obj_mango)

```

---

## Output

```
Vegetable
Green
Fruit
Yellow

```

---

## Result

Thus, polymorphism with classes in Python was successfully demonstrated by creating the `Beans` and `Mango` classes and using a generic function `func(obj)` to invoke their `type()` and `color()` methods dynamically.
