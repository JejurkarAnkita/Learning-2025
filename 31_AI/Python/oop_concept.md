Absolutely! Here are your **Python OOP (Object-Oriented Programming) complete beginner notes** in simple language, with short examples and interview-friendly definitions.

You can use these notes for quick revision before your Python interview.

# **Python OOP Concepts – Complete Notes**

## **1. Basic OOP concepts**

| Concept     | Simple meaning                                  | Example               |
| ----------- | ----------------------------------------------- | --------------------- |
| Class       | Blueprint or template for creating objects.     | `class Car:`          |
| Object      | An instance of a class.                         | `car1 = Car()`        |
| Attribute   | Variable inside a class.                        | `self.color = "Red"`  |
| Method      | Function inside a class.                        | `def start(self):`    |
| Constructor | Automatically called when an object is created. | `def __init__(self):` |
| `self`      | Refers to the current object.                   | `self.name = name`    |

**Small example:**

```
class Student:
    def __init__(self, name):
        self.name = name

    def display(self):
        print(self.name)

s1 = Student("Ankita")
s1.display()

```

Output: `Ankita`

Here:

- Student = Class
- s1 = Object
- name = Attribute
- display() = Method
- `__init__()` = Constructor
- `self` = Current object

## **2. Four pillars of OOP**

These are the four most important OOP concepts.

## **Four pillars of OOP**

**1. Inheritance**

Reusing parent class properties.

**2. Polymorphism**

One name, different behaviours.

**3. Encapsulation**

Protecting data inside a class.

**4. Abstraction**

Hiding implementation details.

### **A. Inheritance**

**Meaning:** One class can acquire properties and methods from another class.

Example:

```
class Animal:
    def eat(self):
        print("Eating")

class Dog(Animal):
    def bark(self):
        print("Barking")

d = Dog()
d.eat()
d.bark()

```
Output:

```
Eating
Barking
```

Here:

- Animal = Parent class
- Dog = Child class
- Dog can reuse the `eat()` method.

**Types of inheritance in Python:**

| Type         | Meaning                             | Simple example       |
| ------------ | ----------------------------------- | -------------------- |
| Single       | One parent, one child.              | A → B                |
| Multiple     | One child, multiple parents.        | A + B → C            |
| Multilevel   | Inheritance across multiple levels. | A → B → C            |
| Hierarchical | One parent, multiple children.      | A → B and A → C      |
| Hybrid       | Combination of inheritance types.   | Combination of above |

Example of multiple inheritance:

```
class Father:
    def skills(self):
        print("Driving")

class Mother:
    def talent(self):
        print("Cooking")

class Child(Father, Mother):
    pass

c = Child()
c.skills()
c.talent()

```

Output:

```
Driving
Cooking
```

### **B. Polymorphism**

**Meaning:** One method name can have different behaviours depending on the object or input.

There are two commonly discussed forms in Python:

**1. Method Overriding**

Child class provides its own implementation of a parent class method.

```
class Animal:
    def sound(self):
        print("Animal sound")

class Dog(Animal):
    def sound(self):
        print("Bark")

d = Dog()
d.sound()
```

Output: `Bark`

**2. Method Overloading**

Same method name with different parameters. Python does not support traditional method overloading directly, but we can achieve similar behaviour using default arguments.

```
class Calculator:
    def add(self, a, b=0):
        print(a + b)

c = Calculator()
c.add(10)
c.add(10, 20)
```

Output:

```
10
30
```

| Type        | Meaning                                                   |
| ----------- | --------------------------------------------------------- |
| Overriding  | Child changes parent method behaviour.                    |
| Overloading | Same method handles different numbers/types of arguments. |

**Real-life example:** The `+` operator adds numbers but joins strings.

```
print(10 + 20)       # 30print("Hi" + " All") # Hi All
```

This is also called operator overloading.

### **C. Encapsulation**

**Meaning:** Wrapping data and methods inside a class and controlling access to data.

Example:

```
class Bank:
    def __init__(self):
        self.__balance = 1000

    def get_balance(self):
        return self.__balance

b = Bank()
print(b.get_balance())
```

Output: `1000`

Here:

- `__balance` is a name-mangled attribute.
- We access it through `get_balance()`.
- It helps protect data from accidental direct modification.

**Python access conventions:**

| Type      | Syntax        | Meaning                                   |
| --------- | ------------- | ----------------------------------------- |
| Public    | `self.name`   | Accessible normally.                      |
| Protected | `self._name`  | Intended for internal/subclass use.       |
| Private   | `self.__name` | Name-mangled to discourage direct access. |

### **D. Abstraction**

**Meaning:** Hiding implementation details and providing only essential functionality.

Example:

```
from abc import ABC, abstractmethod

class Car(ABC):
    @abstractmethod
    def start(self):
        pass

class BMW(Car):
    def start(self):
        print("BMW started")

b = BMW()
b.start()
```

Output: `BMW started`

Here:

- `Car` is an abstract class.
- `start()` is an abstract method.
- BMW must implement `start()` before its object can be created.
- The user only needs to call `start()`, not understand its internal implementation.

**Real-life example:** When you use an ATM, you withdraw money without knowing the internal banking process.

## **3. Types of methods in Python**

| Method          | Decorator       | Parameter | Purpose                            |
| --------------- | --------------- | --------- | ---------------------------------- |
| Instance method | No decorator    | `self`    | Accesses object variables.         |
| Class method    | `@classmethod`  | `cls`     | Accesses class variables.          |
| Static method   | `@staticmethod` | Neither   | Utility function related to class. |

### **A. Instance Method**

Works with object-specific data.

```
class Student:
    def show(self):
        print("Hello Student")

s = Student()
s.show()
```

### **B. Class Method**

Works with class-level data.

```
class Student:
    school = "ABC School"

    @classmethod
    def show(cls):
        print(cls.school)

Student.show()
```

Output: `ABC School`

### **C. Static Method**

Does not need object or class data.

```
class Calculator:
    @staticmethod
    def add(a, b):
        return a + b

print(Calculator.add(10, 20))
```

Output: `30`

## **4. Other important Python OOP concepts**

| Concept        | Simple meaning                                               | Example                    |
| -------------- | ------------------------------------------------------------ | -------------------------- |
| `__init__()`   | Constructor called during object creation.                   | `def __init__(self):`      |
| `super()`      | Calls parent class methods or constructor.                   | `super().__init__()`       |
| `self`         | Current object reference.                                    | `self.name = name`         |
| `cls`          | Current class reference.                                     | `cls.school`               |
| `isinstance()` | Checks whether an object belongs to a class or its subclass. | `isinstance(obj, Student)` |
| `issubclass()` | Checks whether a class inherits from another class.          | `issubclass(Dog, Animal)`  |
| `del`          | Deletes an attribute or object reference.                    | `del obj.name`             |
| `__str__()`    | Defines the readable string representation of an object.     | `def __str__(self):`       |

### **Example of super()**

```
class Parent:
    def show(self):
        print("Parent method")

class Child(Parent):
    def show(self):
        super().show()
        print("Child method")

c = Child()
c.show()
```

Output:

```
Parent method
Child method
```

## **5. Quick interview revision table**

| Interview question     | Short answer                                                        |
| ---------------------- | ------------------------------------------------------------------- |
| What is OOP?           | Programming approach based on classes and objects.                  |
| What is inheritance?   | Reusing parent class properties in child class.                     |
| What is polymorphism?  | One method name with different behaviours.                          |
| What is encapsulation? | Bundling data and methods and controlling access.                   |
| What is abstraction?   | Hiding implementation details and exposing essential functionality. |
| What is overriding?    | Redefining parent method in child class.                            |
| What is overloading?   | Same method handling different arguments.                           |
| What is `self`?        | Reference to current object.                                        |
| What is `cls`?         | Reference to current class.                                         |
| What is `super()`?     | Used to access parent class methods.                                |
| What is static method? | Method that doesn't use self or cls.                                |
| What is class method?  | Method that uses cls to access class-level data.                    |

## **6. Test your understanding**

Try these five beginner interview questions.

**Python OOP mini quiz**

0/5 answered

**1. Which OOP concept allows a child class to reuse a parent class?**

Polymorphism

Inheritance

Abstraction

**2. Which decorator is used to create a static method?**

@classmethod

@abstractmethod

@staticmethod

**3. Which keyword is used to produce values one at a time in Python?**

return

yield

next

**4. Which concept forces child classes to implement mandatory abstract methods?**

Encapsulation

Abstraction

Inheritance

**5. Which parameter refers to the current object?**

cls

self

super

Submit answers

**My suggestion:** First understand the four pillars with their examples, then practise writing each code example without looking at the notes. This will help you explain OOP confidently in interviews.
