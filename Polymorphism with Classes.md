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
<img width="690" height="667" alt="image" src="https://github.com/user-attachments/assets/fc20b614-be57-403a-a133-8cde1ea36bcb" />
<img width="346" height="307" alt="image" src="https://github.com/user-attachments/assets/a7a715ac-fdac-4857-96b2-564867e640cb" />


## Output
<img width="172" height="222" alt="image" src="https://github.com/user-attachments/assets/bb7bc2d5-db9a-4b58-b965-6f5b52e7019a" />


## Result
Thus, a Python program demonstrating polymorphism with classes was successfully written and executed by creating the Beans and Mango classes with type() and color() methods and passing their objects to the generic function func(obj) to display their type and color.
