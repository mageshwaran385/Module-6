# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
<img width="680" height="527" alt="image" src="https://github.com/user-attachments/assets/d9efd3a5-8c12-459f-9c47-3a07274e0868" />

## Output
<img width="278" height="140" alt="image" src="https://github.com/user-attachments/assets/635aece5-1f0b-47b1-b556-753ee861d085" />


## Result
Thus, a Python program demonstrating operator overloading was successfully written and executed by defining the __lt__() special method in class A to overload the less than (<) operator and comparing two objects (ob1 and ob2).
