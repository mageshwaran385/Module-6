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
<img width="683" height="648" alt="image" src="https://github.com/user-attachments/assets/6a819460-8db8-42a5-b4f8-45b490d9bb51" />
<img width="656" height="492" alt="image" src="https://github.com/user-attachments/assets/9f3f16e5-7a34-45b9-92e0-ca2362399e65" />


## Output
<img width="262" height="132" alt="image" src="https://github.com/user-attachments/assets/22faea62-22b0-461f-999a-00da590cd238" />


## Result
Thus, the abstract class Shape with the abstract method calculate_area() was successfully created and implemented in the Rectangle and Circle subclasses to compute and display their areas.
