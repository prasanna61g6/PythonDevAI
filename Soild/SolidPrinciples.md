# SOLID Principles — From Scratch

## 🧠 What Are We Actually Doing?
This project is a practical journey to understand the **SOLID principles of Object-Oriented Design**.
Instead of learning the five principles as separate definitions, we will build **one small Python application from scratch** and gradually improve its design.

We will initially use normal Object-Oriented Programming concepts such as:
- 🧱 Classes
- 📦 Objects
- 🧬 Inheritance
- 🔄 Method overriding
- 🎭 Polymorphism

At the beginning, we will **not try to write "SOLID code."**
We will first build a simple design that looks reasonable for the requirements we have.
Then, as the requirements of our application grow, we will deliberately examine what happens to our design.
Sometimes the existing code will become difficult to modify.
Sometimes adding a new feature will require us to change code that was already working.
Sometimes an inheritance relationship will no longer make sense.
Sometimes a class will depend on things it doesn't actually need.
💡 These problems are important because they help us understand **why SOLID principles exist in the first place.**

---
## 🧭 Our Learning Approach
We will follow the same project throughout the entire journey.

## 🏫 Example Problem
We will build a simple **College Course Management System** using basic OOP concepts.
The system will have different types of courses, such as **Theory, Lab, and Project courses**. We will start with a simple inheritance-based design and gradually introduce new requirements.
As the system grows, we will see where the design starts to break and use those problems to understand the **SOLID principles**.

# Single Responsibility Principle (SRP)

## 1. What is SRP?
The **Single Responsibility Principle (SRP)** is the first principle of SOLID.
It states:
> A class should have only one reason to change.
In simple words, every class should have one clearly defined responsibility. It should not handle multiple unrelated tasks.
The purpose of SRP is to make code easier to understand, maintain, debug, modify, and test.

## 2. Why Do We Need SRP?
Consider an application containing different services, such as:
- Order Service
- Payment Service
- Notification Service
- Invoice Service
Imagine implementing all these services inside a single class or mixing their responsibilities together.
As the application grows, several problems can occur:

1. **Readability:** Code becomes lengthy and difficult to understand.
2. **Maintainability:** Managing and updating the code becomes harder.
3. **Debugging:** Finding the source of errors becomes difficult.
4. **Modification Risk:** Changes to one functionality may accidentally affect another.
5. **Unit Testing:** Testing individual functionalities becomes more complicated.

SRP addresses these problems by assigning separate responsibilities to appropriate classes.
### Example
**Without SRP:**
An OrderService handles:
- Placing orders
- Processing payments
- Sending notifications
- Generating invoices
**With SRP:**
- OrderService → Handles order management.
- PaymentService → Handles payment processing.
- NotificationService → Handles notifications.
- InvoiceService → Handles invoice generation.
Each class focuses on its own responsibility.
**Important:** SRP does not simply mean creating a separate file for every service. It means designing classes with one responsibility and one reason to change. Related classes can also exist in the same file.

---
## 3. Practical Implementation
We will understand SRP through our **College Course Management System**.
Our application supports different types of courses, such as:
- Theory Courses
- Lab Courses
- Project Courses
We will initially create a simple implementation without following SRP.

### A. Before SRP — One Class Handles Everything
**File: `course.py`**
```python
class Course:
    def __init__(self, course_name, course_code, credits):
        self.course_name = course_name
        self.course_code = course_code
        self.credits = credits

    def display_course(self):
        print("Course Name:", self.course_name)
        print("Course Code:", self.course_code)
        print("Credits:", self.credits)

    def calculate_fee(self):
        return self.credits * 1000

    def generate_report(self):
        print("\nCourse Report")
        print("Name:", self.course_name)
        print("Code:", self.course_code)
        print("Fee:", self.calculate_fee())

    def save_to_file(self):
        with open("courses.txt", "a") as file:
            file.write(
                f"{self.course_name}, "
                f"{self.course_code}, "
                f"{self.credits}\n"
            )

course = Course("Python Programming", "CS101", 4)
course.display_course()
print("Course Fee:", course.calculate_fee())
course.generate_report()
course.save_to_file()
```

### Understanding the Problem
Our `Course` class performs multiple responsibilities:
| Method | Responsibility |
|---|---|
| `display_course()` | Display course details |
| `calculate_fee()` | Calculate course fees |
| `generate_report()` | Generate course reports |
| `save_to_file()` | Store course information |

Initially, this implementation works correctly.
However, imagine the college introduces new requirements:
1. Course reports must be generated in PDF format.
2. Lab courses must have a different fee calculation.
3. Course information must be stored in PostgreSQL instead of text files.
4. Course details must support different course types.
Now, our `Course` class needs modifications for multiple unrelated reasons.
This is the design problem SRP helps us solve.

---
## 4. After SRP — Separating Responsibilities
We will divide the responsibilities into separate classes.
| Class | Responsibility |
|---|---|
| `Course` | Manages course information |
| `FeeCalculator` | Calculates course fees |
| `CourseReport` | Generates course reports |
| `CourseRepository` | Stores course information |

### A. Course Class
**File: `course.py`**
```python
class Course:
    def __init__(self, course_name, course_code, credits):
        self.course_name = course_name
        self.course_code = course_code
        self.credits = credits

    def display_course(self):
        print("Course Name:", self.course_name)
        print("Course Code:", self.course_code)
        print("Credits:", self.credits)
```
Now, the `Course` class focuses only on course information.

### B. Fee Calculator
**File: `fee_calculator.py`**
```python
class FeeCalculator:
    def calculate_fee(self, course):
        return course.credits * 1000
```
Fee calculation is now handled independently.
### C. Course Report
**File: `course_report.py`**
```python
class CourseReport:
    def generate_report(self, course, fee):
        print("\nCourse Report")
        print("Name:", course.course_name)
        print("Code:", course.course_code)
        print("Fee:", fee)
```
Report generation is now handled independently.
### D. Course Repository
**File: `course_repository.py`**
```python
class CourseRepository:
    def save_to_file(self, course):
        with open("courses.txt", "a") as file:
            file.write(
                f"{course.course_name}, "
                f"{course.course_code}, "
                f"{course.credits}\n"
            )
```
Data storage is now handled independently.
### E. Main Application
**File: `main.py`**
```python
from course import Course
from fee_calculator import FeeCalculator
from course_report import CourseReport
from course_repository import CourseRepository

course = Course("Python Programming", "CS101", 4)

fee_calculator = FeeCalculator()
report = CourseReport()
repository = CourseRepository()

course.display_course()

fee = fee_calculator.calculate_fee(course)

print("Course Fee:", fee)
report.generate_report(course, fee)
repository.save_to_file(course)
```
---

## 5. Before vs After SRP
| Before SRP | After SRP |
|---|---|
| One class handles multiple responsibilities. | Each class has a focused responsibility. |
| Changes to different functionalities affect the same class. | Changes can be isolated to the relevant class. |
| Difficult to maintain as the application grows. | Easier to maintain and extend. |
| Testing individual functionalities is harder. | Individual responsibilities can be tested independently. |
| Tightly grouped responsibilities. | Better separation of concerns. |

## 6. Project Structure After SRP
```text
CollegeCourseManagement/
│
├── course.py
├── fee_calculator.py
├── course_report.py
├── course_repository.py
└── main.py
```

## 7. Key Takeaways
- SRP stands for Single Responsibility Principle.
- It is the first principle of SOLID.
- A class should have one responsibility and one reason to change.
- Avoid placing unrelated functionalities inside one class.
- Separate responsibilities to improve readability, maintainability, debugging, and testing.
- SRP focuses on class responsibilities, not simply the number of files.

**Remember:**
One class should focus on one responsibility, rather than trying to do everything.

# Open/Closed Principle (OCP)

## 1. What is OCP?
The **Open/Closed Principle (OCP)** is the second principle of SOLID.

It states:
> Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification.
In simple words, we should be able to add new functionality to an application without modifying the existing, already-tested code.
The purpose of OCP is to make applications easier to extend while reducing the risk of breaking existing functionality.

## 2. Why Do We Need OCP?
Imagine an application where a single class handles different types of operations using multiple `if-else` conditions.
Initially, it may work perfectly. However, as new requirements are introduced, we keep modifying the same class by adding more conditions.

For example:
- Theory Course
- Lab Course
- Project Course
- Internship Course
If every new course type requires another `if-elif` condition, the class keeps growing.

This can lead to:
1. **Code Complexity:** Increasing conditions make the code harder to understand.
2. **Maintainability:** Every new requirement requires modifying the existing implementation.
3. **Regression Bugs:** Changes to already-tested code may accidentally break existing functionality.
4. **Extensibility:** Adding new features becomes increasingly difficult.
5. **Testing:** Existing functionality may need to be tested again whenever the class is modified.
OCP addresses these problems by allowing us to extend existing behavior without repeatedly changing stable code.

### Example
**Without OCP:**
A FeeCalculator class handles every course type using `if-elif` conditions.
Whenever a new course type is introduced, we modify the same class.

**With OCP:**
We introduce an abstraction that defines a common method.
Different course classes implement that method according to their requirements.
When a new course type is introduced, we create another class without modifying the existing course implementations.
**Important:** Not every `if-else` statement violates OCP. The concern is repeatedly modifying stable code whenever new variations of functionality are introduced.
---

## 3. Practical Implementation
We will continue with our **College Course Management System**.
Our application supports different types of courses:
- Theory Courses
- Lab Courses
- Project Courses
Each course type has a different fee calculation.
We will initially implement the system without following OCP.

### A. Before OCP — Using If-Elif Conditions
**File: `fee_calculator.py`**
```python
class FeeCalculator:

    def calculate_fee(self, course_type, credits):

        if course_type == "theory":
            return credits * 1000

        elif course_type == "lab":
            return credits * 1500

        elif course_type == "project":
            return credits * 2000


calculator = FeeCalculator()

print(calculator.calculate_fee("theory", 4))
print(calculator.calculate_fee("lab", 4))
print(calculator.calculate_fee("project", 4))
```

### Understanding the Problem
Our `FeeCalculator` class handles the fee calculation of every course type.
Initially, this implementation works correctly.
However, imagine the college introduces a new requirement:
1. A new Internship Course is introduced.
2. Internship courses have a different fee calculation.
3. More course types may be introduced in the future.
Now, we need to modify the existing `FeeCalculator` class and add another `elif` condition.

```python
elif course_type == "internship":
    return credits * 2500
```
Every time a new course type is introduced, the same class needs modification.
This makes our design difficult to extend and increases the possibility of breaking existing functionality.
This is the design problem OCP helps us solve.
---

## 4. After OCP — Using Abstraction and Polymorphism
Instead of modifying the same class repeatedly, we will introduce an abstraction.
In Python, we can use an **Abstract Base Class (ABC)** to define a common structure that different course classes must follow.
We will use:
- Abstraction
- Inheritance
- Method Overriding
- Polymorphism

### A. Create an Abstract Course Class
**File: `course.py`**
```python
from abc import ABC, abstractmethod

class Course(ABC):

    @abstractmethod
    def calculate_fee(self, credits):
        pass
```
Here:
- `ABC` makes Course an abstract base class.
- `@abstractmethod` defines a method that concrete child classes must implement.
- `calculate_fee()` establishes a common contract for all course types.
We cannot directly create an object of this abstract class.

### B. Create Theory Course
**File: `theory_course.py`**
```python
from course import Course

class TheoryCourse(Course):

    def calculate_fee(self, credits):
        return credits * 1000
```
TheoryCourse inherits from Course and provides its own fee calculation.

### C. Create Lab Course
**File: `lab_course.py`**
```python
from course import Course

class LabCourse(Course):

    def calculate_fee(self, credits):
        return credits * 1500
```
LabCourse provides a different fee calculation.

### D. Create Project Course
**File: `project_course.py`**
```python
from course import Course

class ProjectCourse(Course):

    def calculate_fee(self, credits):
        return credits * 2000
```
ProjectCourse also implements its own fee calculation.

### E. Create Internship Course
**File: `internship_course.py`**
```python
from course import Course

class InternshipCourse(Course):

    def calculate_fee(self, credits):
        return credits * 2500
```

Notice something important!
We introduced a new course type without modifying the existing TheoryCourse, LabCourse, or ProjectCourse classes.
This is extension without modifying existing implementations.

### F. Main Application
**File: `main.py`**
```python
from theory_course import TheoryCourse
from lab_course import LabCourse
from project_course import ProjectCourse
from internship_course import InternshipCourse


courses = [
    TheoryCourse(),
    LabCourse(),
    ProjectCourse(),
    InternshipCourse()
]

credits = 4
for course in courses:
    print(
        course.__class__.__name__,
        "Fee:",
        course.calculate_fee(credits)
    )
```

### Understanding the Main Application
Here, we use polymorphism.
Although all objects belong to different classes, we call the same method:
`calculate_fee()`
Each object executes its own implementation.
The main application doesn't need to check whether the object is a TheoryCourse, LabCourse, ProjectCourse, or InternshipCourse.
It simply calls the common method.
---

## 5. Before vs After OCP
| Before OCP | After OCP |
|---|---|
| Uses multiple `if-elif` conditions for different course types. | Uses abstraction and polymorphism. |
| Adding a new course requires modifying FeeCalculator. | Adding a new course requires creating a new class. |
| Existing calculation logic keeps changing. | Existing course implementations remain unchanged. |
| More conditions increase complexity. | New behavior can be introduced through extension. |
| Higher risk of regression bugs. | Reduces unnecessary modifications to tested code. |

## 6. Project Structure After OCP
```text
CollegeCourseManagement/
│
├── course.py
│
├── theory_course.py
├── lab_course.py
├── project_course.py
├── internship_course.py
│
└── main.py
```

## 7. Key Takeaways
- OCP stands for Open/Closed Principle.
- It is the second principle of SOLID.
- Software entities should be open for extension but closed for modification.
- Avoid repeatedly modifying stable classes whenever new functionality is introduced.
- Abstraction provides a common contract.
- Inheritance allows child classes to implement that contract.
- Method overriding allows each child class to provide its own behavior.
- Polymorphism allows us to work with different objects through a common interface.

**Remember:**
Add new functionality by extending the existing design rather than repeatedly modifying already-tested code.

# Liskov Substitution Principle (LSP)

## 1. What is LSP?
The **Liskov Substitution Principle (LSP)** is the third principle of SOLID.

It states:
> Objects of a superclass should be replaceable with objects of its subclasses without breaking the correctness of the application.
> 
In simple words, if a child class inherits from a parent class, we should be able to use the child object wherever the parent object is expected without changing the expected behavior of the application.
The purpose of LSP is to ensure that inheritance is used correctly and that child classes maintain the behavioral expectations of their parent classes.

## 2. Why Do We Need LSP?
Inheritance allows us to reuse code and extend existing functionality. However, not every inheritance relationship is logically correct.
Sometimes, a child class inherits methods that it cannot properly support.
For example, imagine a parent class that defines a method for conducting practical experiments.
If a Theory Course inherits from this parent class, it is forced to provide a practical method even though theory courses do not have practical experiments.

This can lead to:
1. **Unexpected Behavior:** A child class may behave differently from what the parent class promises.
2. **Runtime Errors:** Child classes may raise exceptions when inherited methods are called.
3. **Incorrect Inheritance:** Classes may inherit behaviors that do not logically belong to them.
4. **Maintainability:** Developers need additional conditions and workarounds to handle unsupported functionality.
5. **Substitution Problems:** Replacing a parent object with a child object may break the application.

LSP addresses these problems by ensuring that child classes can correctly fulfill the behavioral expectations of their parent classes.

### Example
Imagine our College Course Management System supports:

- Theory Courses
- Lab Courses
- Project Courses

All courses support displaying course details and calculating fees.
However, only Lab Courses support practical experiments.
If we force every course to implement practical-related methods through a common parent class, some child classes will be forced to provide functionality they do not actually support.
Instead, we should design the inheritance relationships according to the actual behavior of each course.

---

## 3. Practical Implementation
We will continue with our **College Course Management System**.
Our application supports different types of courses, and each course has its own fee calculation.
Additionally, Lab Courses support practical experiments, whereas Theory and Project Courses do not.
We will initially create an incorrect inheritance-based design that violates LSP.

### A. Before LSP — Incorrect Inheritance Design
**File: `course.py`**

```python
class Course:

    def display_course(self):
        print("Displaying course details")

    def calculate_fee(self):
        pass

    def conduct_practical(self):
        pass


class TheoryCourse(Course):

    def calculate_fee(self):
        return 4000

    def conduct_practical(self):
        raise NotImplementedError(
            "Theory courses do not support practicals"
        )


class LabCourse(Course):

    def calculate_fee(self):
        return 6000

    def conduct_practical(self):
        print("Conducting lab practical")


class ProjectCourse(Course):

    def calculate_fee(self):
        return 8000

    def conduct_practical(self):
        raise NotImplementedError(
            "Project courses do not support practicals"
        )
```

### B. Main Application
**File: `main.py`**

```python
from course import Course
from course import TheoryCourse
from course import LabCourse
from course import ProjectCourse


courses = [
    TheoryCourse(),
    LabCourse(),
    ProjectCourse()
]

for course in courses:
    course.display_course()
    print("Course Fee:", course.calculate_fee())

    course.conduct_practical()
```

### Understanding the Problem
Our parent class `Course` contains three methods:
- `display_course()` → Displays course details.
- `calculate_fee()` → Calculates course fees.
- `conduct_practical()` → Conducts practical experiments.

The problem is that not every course supports practical experiments.
When we call `conduct_practical()` on a TheoryCourse or ProjectCourse object, the application raises a `NotImplementedError`.
This means that although these child classes inherit from `Course`, they cannot correctly support all the behavior expected from the parent class.
Therefore, our inheritance design violates LSP.
The problem is not that the child classes lack the method. The problem is that they cannot fulfill its expected behavior.
---

## 4. After LSP — Separating Abstractions
Instead of forcing every course to support practical experiments, we will separate the common course behavior from practical-related behavior.
We will create two abstractions:
| Abstraction | Responsibility |
|---|---|
| `Course` | Defines common course behavior |
| `PracticalCourse` | Defines practical-related behavior |

Now, TheoryCourse and ProjectCourse only inherit from `Course`.
LabCourse inherits from both `Course` and `PracticalCourse`.

### A. Course Abstraction
**File: `course.py`**

```python
from abc import ABC, abstractmethod


class Course(ABC):

    def display_course(self):
        print("Displaying course details")

    @abstractmethod
    def calculate_fee(self):
        pass
```

Here:
- `ABC` creates an abstract base class.
- `@abstractmethod` ensures that child classes implement `calculate_fee()`.
- Every course must provide its own fee calculation.
- Common course behavior is defined in one place.

### B. Practical Course Abstraction
**File: `practical_course.py`**

```python
from abc import ABC, abstractmethod

class PracticalCourse(ABC):

    @abstractmethod
    def conduct_practical(self):
        pass
```

This abstraction defines the behavior required for courses that support practical experiments.
Only classes that support practical functionality need to inherit from it.

### C. Theory Course
**File: `theory_course.py`**

```python
from course import Course


class TheoryCourse(Course):

    def calculate_fee(self):
        return 4000
```

TheoryCourse inherits from Course and implements its fee calculation.
It does not inherit unnecessary practical functionality.

### D. Lab Course

**File: `lab_course.py`**

```python
from course import Course
from practical_course import PracticalCourse


class LabCourse(Course, PracticalCourse):

    def calculate_fee(self):
        return 6000

    def conduct_practical(self):
        print("Conducting lab practical")
```

LabCourse inherits from both abstractions because it supports both common course behavior and practical experiments.

### E. Project Course
**File: `project_course.py`**
```python
from course import Course

class ProjectCourse(Course):

    def calculate_fee(self):
        return 8000
```

ProjectCourse only implements the behavior it actually supports.

### F. Main Application
**File: `main.py`**

```python
from theory_course import TheoryCourse
from lab_course import LabCourse
from project_course import ProjectCourse
from practical_course import PracticalCourse


courses = [
    TheoryCourse(),
    LabCourse(),
    ProjectCourse()
]

for course in courses:

    course.display_course()

    print("Course Fee:", course.calculate_fee())

    if isinstance(course, PracticalCourse):
        course.conduct_practical()
```

### Understanding the Main Application
Here, we use polymorphism.
Although all courses belong to different classes, we can use the same `calculate_fee()` method.
Each course executes its own implementation.
We also use `isinstance()` to check whether a course supports practical experiments.
Only courses that implement the `PracticalCourse` abstraction execute `conduct_practical()`.
Now, no course is forced to support functionality that does not belong to it.
---

## 5. Before vs After LSP
| Before LSP | After LSP |
|---|---|
| Parent class forces every child to support practicals. | Practical behavior has a separate abstraction. |
| Some child classes raise exceptions for unsupported methods. | Classes implement only the behavior they support. |
| Incorrect inheritance relationships. | Inheritance follows actual behavior. |
| Substitution can break application functionality. | Child classes preserve the expected behavior of their abstractions. |
| Additional workarounds are required. | Responsibilities and behavior are clearly separated. |

## 6. Project Structure After LSP
```text
CollegeCourseManagement/
│
├── course.py
├── practical_course.py
│
├── theory_course.py
├── lab_course.py
├── project_course.py
│
└── main.py
```

## 7. Key Takeaways
- LSP stands for Liskov Substitution Principle.
- It is the third principle of SOLID.
- Child objects should be usable wherever parent objects are expected.
- Child classes must preserve the behavioral expectations of their parent classes.
- Inheritance should represent a meaningful relationship.
- Avoid forcing child classes to implement functionality they cannot support.
- Separate abstractions when different classes support different behaviors.
- In Python, Abstract Base Classes and multiple inheritance can help implement these designs.

**Remember:**
A child class should be able to replace its parent class without breaking the expected behavior of the application.

# Interface Segregation Principle (ISP)

## 1. What is ISP?
The Interface Segregation Principle (ISP) is the fourth principle of SOLID.

**Definition:**
A class should not be forced to implement methods which it does not use. Instead of creating one large interface, we should create smaller and more specific interfaces.

In simple words, every class should depend only on the methods that are relevant to it.
For example, consider a college course management system that supports three types of courses:
- Theory Course
- Lab Course
- Project Course

Each course has different operations:
- Theory Course needs to display course details and calculate fees.
- Lab Course needs to display details, calculate fees, conduct practicals, and schedule labs.
- Project Course needs to display details, calculate fees, and generate project reports.

If we create one large interface containing all these operations, every course will be forced to implement methods that it does not need.
This is where ISP becomes important.

## 2. Why Do We Need ISP?
Suppose we create a large interface containing all the operations required by different course types.
As the application grows, we may introduce new course types with different requirements.

If every course is forced to implement every method, several problems can occur:
1. **Unnecessary methods:** Classes need to implement methods that are not relevant to them.
2. **Unnecessary code:** We may end up writing empty methods or raising `NotImplementedError`.
3. **Poor maintainability:** Changes to a large interface can affect multiple classes, even when those classes do not need the new functionality.
4. **Tight coupling:** Classes depend on methods they don't actually use.
5. **Difficult testing:** We need to consider irrelevant methods while testing individual classes.

To avoid these problems, we divide one large interface into smaller and more specific interfaces.

## 3. Difference Between LSP and ISP
Liskov Substitution Principle (LSP) and Interface Segregation Principle (ISP) may look similar because both can involve separating abstractions. However, they solve different design problems.

### LSP — Liskov Substitution Principle
LSP focuses on **behavioral compatibility**.
It ensures that child classes can replace their parent classes without breaking the expected behavior of the application.

**Example:**
Suppose a parent `Course` class promises that every course can conduct practical experiments.
However, TheoryCourse does not support practicals.
If a TheoryCourse object replaces a Course object and the application expects it to conduct practicals, the application may break.
This violates LSP because the child class cannot fulfill the behavior promised by its parent.

### ISP — Interface Segregation Principle
ISP focuses on **interface design**.
It ensures that classes are not forced to implement methods they don't need.

**Example:**
Suppose a large `CourseOperations` interface contains methods for:
- Calculating fees
- Displaying course details
- Conducting practicals
- Scheduling labs
- Generating project reports
TheoryCourse does not need practical or project-related methods.
Forcing TheoryCourse to implement all these methods violates ISP.

### LSP vs ISP
| LSP | ISP |
|---|---|
| Focuses on behavioral compatibility. | Focuses on interface segregation. |
| Ensures child objects can safely replace parent objects. | Prevents classes from depending on unnecessary methods. |
| Child classes should preserve the behavior promised by the parent. | Classes should implement only relevant interfaces. |
| Prevents broken inheritance behavior. | Prevents unnecessarily large interfaces. |
| Question: Can a child replace its parent safely? | Question: Does this class need all these methods? |

**Remember:**
- LSP: Don't break the behavior promised by the parent class.
- ISP: Don't force a class to implement methods it doesn't need.
Both principles improve object-oriented design, but they address different problems.

## 4. Before Applying ISP
Let's create one large interface named `CourseOperations`.
It contains all the operations required by different course types.

### File: course_operations.py
```python
from abc import ABC, abstractmethod

class CourseOperations(ABC):

    @abstractmethod
    def display_course(self):
        pass

    @abstractmethod
    def calculate_fee(self):
        pass

    @abstractmethod
    def conduct_practical(self):
        pass

    @abstractmethod
    def generate_project_report(self):
        pass

    @abstractmethod
    def schedule_lab(self):
        pass
```
Now, let's implement this interface in our course classes.

### File: theory_course.py
```python
from course_operations import CourseOperations

class TheoryCourse(CourseOperations):

    def display_course(self):
        print("Displaying theory course details")

    def calculate_fee(self):
        return 4000

    def conduct_practical(self):
        raise NotImplementedError(
            "Theory courses do not support practicals"
        )

    def generate_project_report(self):
        raise NotImplementedError(
            "Theory courses do not generate project reports"
        )

    def schedule_lab(self):
        raise NotImplementedError(
            "Theory courses do not require lab scheduling"
        )
```

### File: lab_course.py
```python
from course_operations import CourseOperations

class LabCourse(CourseOperations):

    def display_course(self):
        print("Displaying lab course details")

    def calculate_fee(self):
        return 6000

    def conduct_practical(self):
        print("Conducting lab practical")

    def generate_project_report(self):
        raise NotImplementedError(
            "Lab courses do not generate project reports"
        )

    def schedule_lab(self):
        print("Scheduling lab session")
```

### File: project_course.py
```python
from course_operations import CourseOperations

class ProjectCourse(CourseOperations):

    def display_course(self):
        print("Displaying project course details")

    def calculate_fee(self):
        return 8000

    def conduct_practical(self):
        raise NotImplementedError(
            "Project courses do not support lab practicals"
        )

    def generate_project_report(self):
        print("Generating project report")

    def schedule_lab(self):
        raise NotImplementedError(
            "Project courses do not require lab scheduling"
        )
```

### What is the problem here?
- TheoryCourse does not need practical, project report, or lab scheduling methods.
- LabCourse does not need project report generation.
- ProjectCourse does not need practical or lab scheduling methods.
However, all three classes are forced to implement every method because they inherit the same large interface.
We are using `NotImplementedError` for methods that are not relevant to those classes.
This makes the design unnecessarily complicated and violates ISP.

## 5. After Applying ISP
To solve this problem, we divide the large interface into smaller and more specific interfaces.
Instead of creating one large interface, we create separate interfaces based on the responsibilities of the courses.
We will create four interfaces:
1. `CourseInfo` – For displaying course details.
2. `FeeCalculable` – For calculating course fees.
3. `PracticalOperations` – For conducting practicals and scheduling labs.
4. `ProjectOperations` – For generating project reports.
Now, each course can implement only the interfaces that it actually needs.

### File: course_info.py
```python
from abc import ABC, abstractmethod

class CourseInfo(ABC):

    @abstractmethod
    def display_course(self):
        pass
```
This interface contains the method required to display course details.
All course types need this functionality.

### File: fee_calculable.py
```python
from abc import ABC, abstractmethod

class FeeCalculable(ABC):

    @abstractmethod
    def calculate_fee(self):
        pass
```
This interface contains the method required to calculate course fees.
All course types need this functionality.

### File: practical_operations.py
```python
from abc import ABC, abstractmethod

class PracticalOperations(ABC):

    @abstractmethod
    def conduct_practical(self):
        pass

    @abstractmethod
    def schedule_lab(self):
        pass
```
This interface contains practical-related operations.
Only courses that require practical sessions should implement this interface.

### File: project_operations.py
```python
from abc import ABC, abstractmethod

class ProjectOperations(ABC):

    @abstractmethod
    def generate_project_report(self):
        pass
```

This interface contains the method required to generate project reports.
Only courses that require project report generation should implement this interface.

## 6. Implementing the Smaller Interfaces
Now, let's implement the interfaces in our course classes.

### File: theory_course.py
```python
from course_info import CourseInfo
from fee_calculable import FeeCalculable

class TheoryCourse(CourseInfo, FeeCalculable):

    def display_course(self):
        print("Displaying theory course details")

    def calculate_fee(self):
        return 4000
```

TheoryCourse implements only:
- CourseInfo
- FeeCalculable
It does not need to implement practical or project-related methods.

### File: lab_course.py
```python
from course_info import CourseInfo
from fee_calculable import FeeCalculable
from practical_operations import PracticalOperations

class LabCourse(
    CourseInfo,
    FeeCalculable,
    PracticalOperations
):

    def display_course(self):
        print("Displaying lab course details")

    def calculate_fee(self):
        return 6000

    def conduct_practical(self):
        print("Conducting lab practical")

    def schedule_lab(self):
        print("Scheduling lab session")
```

LabCourse implements:
- CourseInfo
- FeeCalculable
- PracticalOperations
It implements only the interfaces relevant to a lab course.

### File: project_course.py
```python
from course_info import CourseInfo
from fee_calculable import FeeCalculable
from project_operations import ProjectOperations

class ProjectCourse(
    CourseInfo,
    FeeCalculable,
    ProjectOperations
):

    def display_course(self):
        print("Displaying project course details")

    def calculate_fee(self):
        return 8000

    def generate_project_report(self):
        print("Generating project report")
```

ProjectCourse implements:
- CourseInfo
- FeeCalculable
- ProjectOperations
It does not need practical-related methods.

## 7. Updating main.py
Now, let's use the course objects and execute the operations supported by each course.

### File: main.py
```python
from theory_course import TheoryCourse
from lab_course import LabCourse
from project_course import ProjectCourse

from practical_operations import PracticalOperations
from project_operations import ProjectOperations

courses = [
    TheoryCourse(),
    LabCourse(),
    ProjectCourse()
]

for course in courses:

    course.display_course()

    print("Course Fee:", course.calculate_fee())

    if isinstance(course, PracticalOperations):
        course.conduct_practical()
        course.schedule_lab()

    if isinstance(course, ProjectOperations):
        course.generate_project_report()
```

### Output
```text
Displaying theory course details
Course Fee: 4000

Displaying lab course details
Course Fee: 6000
Conducting lab practical
Scheduling lab session

Displaying project course details
Course Fee: 8000
Generating project report
```

### How does this work?
- Every course implements `CourseInfo` and `FeeCalculable`, so we can call those methods on every course.
- Only LabCourse implements `PracticalOperations`, so it can conduct practicals and schedule labs.
- Only ProjectCourse implements `ProjectOperations`, so it can generate project reports.
- TheoryCourse does not need to implement methods that are irrelevant to it.
We use `isinstance()` to check whether a course supports a particular interface before calling its methods.
This allows each course to implement only the functionality it requires.

## 8. Project Structure
After applying ISP, our project structure looks like this:

```text
CourseManagement/
│
├── course_info.py
├── fee_calculable.py
├── practical_operations.py
├── project_operations.py
│
├── theory_course.py
├── lab_course.py
├── project_course.py
│
└── main.py
```

## 9. Before ISP vs After ISP
| Before ISP | After ISP |
|---|---|
| One large interface. | Multiple smaller interfaces. |
| Every class implements all methods. | Classes implement only relevant interfaces. |
| Unnecessary methods are implemented. | Unnecessary methods are avoided. |
| Uses `NotImplementedError` for unsupported operations. | Unsupported operations are not part of the class's interfaces. |
| More difficult to maintain as requirements grow. | Easier to maintain and extend. |

## 10. Key Takeaways
- ISP stands for Interface Segregation Principle.
- A class should not be forced to implement methods it does not use.
- Avoid creating large interfaces containing unrelated methods.
- Divide large interfaces into smaller and more specific interfaces.
- Each class should implement only the interfaces relevant to its functionality.
- ISP reduces unnecessary dependencies between classes.
- ISP improves code readability, flexibility, testing, and maintainability.

**Final Understanding:**
Instead of creating one large interface for every type of course, we create smaller interfaces based on specific functionalities.
Each course implements only the interfaces it needs.
This is the main idea behind the Interface Segregation Principle.

# Dependency Inversion Principle (DIP)

## 1. What is DIP?
The Dependency Inversion Principle (DIP) is the fifth and final principle of SOLID.

**Definition:**
High-level modules should not depend on low-level modules. Both should depend on abstractions.
Abstractions should not depend on details. Details should depend on abstractions.
In simple words, instead of one class directly depending on another concrete class, we should make both classes depend on an interface or abstraction.
DIP helps us achieve **loose coupling** between classes.

### What are High-Level and Low-Level Modules?
Before understanding DIP, we need to understand these two terms.

**High-Level Module:**
A high-level module contains the main business logic of an application. It decides what needs to happen.

Example:
`CourseService` is responsible for registering courses in our college course management system.

**Low-Level Module:**
A low-level module handles the implementation details of how something happens.
Example:
`FileCourseRepository` is responsible for saving course details into a file.

Here:
- `CourseService` is the high-level module.
- `FileCourseRepository` is the low-level module.
The high-level module should not directly depend on the low-level module.
Instead, both should depend on an abstraction.

## 2. Why Do We Need DIP?
Suppose our college course management system needs to save course details.
Initially, we decide to store all course information in a text file.
We create a `FileCourseRepository` class to handle file operations and a `CourseService` class to handle course registration.
If `CourseService` directly creates an object of `FileCourseRepository`, both classes become tightly coupled.
As the application grows, we may decide to change the storage mechanism.

For example:
- Initially, we store course details in a file.
- Later, we decide to use a database.
- In the future, we might use an API or cloud storage.
If our high-level module directly depends on a specific storage class, changing the storage mechanism may require modifying the business logic.

This creates several problems:
1. **Tight Coupling:** One class becomes directly dependent on another concrete class.
2. **Difficult Maintenance:** Changing the low-level implementation may require changes in the high-level module.
3. **Poor Flexibility:** Replacing one implementation with another becomes difficult.
4. **Difficult Testing:** Testing the high-level module independently becomes harder because it depends on a specific implementation.
5. **Code Reusability:** The high-level module becomes less reusable because it is tied to a particular implementation.
To avoid these problems, we introduce abstractions and make both high-level and low-level modules depend on them.

## 3. Before Applying DIP
Let's first understand the problem using our course management system.
We have two classes:
- `FileCourseRepository` – Saves course details into a file.
- `CourseService` – Handles course registration.

### File: file_course_repository.py
```python id="v6ks8a"
class FileCourseRepository:

    def save(self, course):
        print("Saving course to file")
```
This class handles the storage implementation.

### File: course_service.py
```python id="4n7j2s"
from file_course_repository import FileCourseRepository

class CourseService:

    def __init__(self):
        self.repository = FileCourseRepository()

    def register_course(self, course):
        self.repository.save(course)
```
Here, `CourseService` directly creates an object of `FileCourseRepository`.
This means the high-level module directly depends on a concrete low-level module.

### File: main.py
```python id="8m5q2v"
from course_service import CourseService
service = CourseService()
service.register_course("Python")
```

### Output
```text id="2v8j1m"
Saving course to file
```

### What is the problem here?
Suppose we now want to store course details in a database instead of a file.
We create another class named `DatabaseCourseRepository`.
However, our `CourseService` is directly dependent on `FileCourseRepository`.
Therefore, we need to modify `CourseService` to use the new database repository.
As we introduce more storage mechanisms, the high-level module may need repeated modifications.
This creates tight coupling and makes the application difficult to maintain.
This violates DIP.

## 4. After Applying DIP
To solve this problem, we introduce an abstraction.
Instead of making `CourseService` directly depend on `FileCourseRepository`, we create a common interface named `CourseRepository`.
Both `CourseService` and the concrete repository classes will depend on this abstraction.

We will create three classes:
1. `CourseRepository` – Defines the common storage operation.
2. `FileCourseRepository` – Implements file storage.
3. `DatabaseCourseRepository` – Implements database storage.
Our `CourseService` will depend only on `CourseRepository`.

### File: course_repository.py
```python id="7h2k9p"
from abc import ABC, abstractmethod

class CourseRepository(ABC):

    @abstractmethod
    def save(self, course):
        pass
```

This is our abstraction.
It defines what a repository should do without specifying how the course details should be stored.
Any class implementing this interface must provide its own `save()` method.

### File: file_course_repository.py
```python id="3j9w5k"
from course_repository import CourseRepository

class FileCourseRepository(CourseRepository):

    def save(self, course):
        print("Saving course to file")
```

This class implements the `CourseRepository` abstraction.
It provides the actual implementation for saving course details into a file.

### File: database_course_repository.py
```python id="9q2x6r"
from course_repository import CourseRepository

class DatabaseCourseRepository(CourseRepository):

    def save(self, course):
        print("Saving course to database")
```

This class also implements the same abstraction.
However, instead of saving course details into a file, it saves them into a database.
Both repository classes follow the same interface but provide different implementations.

### File: course_service.py
```python id="5m8n3c"
from course_repository import CourseRepository

class CourseService:

    def __init__(self, repository: CourseRepository):
        self.repository = repository

    def register_course(self, course):
        self.repository.save(course)
```

Now, observe the difference.
Earlier, `CourseService` created an object of `FileCourseRepository` inside its constructor.
But now, it receives a repository object from outside through its constructor.
It depends on the `CourseRepository` abstraction rather than a specific concrete class.
Therefore, `CourseService` does not need to know whether the course details are saved in a file or a database.
It only knows that the repository provides a `save()` method.

### File: main.py
```python id="6k3p8w"
from course_service import CourseService
from file_course_repository import FileCourseRepository
from database_course_repository import DatabaseCourseRepository

file_repository = FileCourseRepository()
file_service = CourseService(file_repository)
file_service.register_course("Python")

database_repository = DatabaseCourseRepository()
database_service = CourseService(database_repository)
database_service.register_course("Java")
```

### Output
```text id="4x9n2m"
Saving course to file
Saving course to database
```

### How Does This Work?
- `CourseRepository` defines the abstraction.
- `FileCourseRepository` implements file storage.
- `DatabaseCourseRepository` implements database storage.
- `CourseService` depends only on the `CourseRepository` abstraction.
- `main.py` decides which repository implementation should be provided to `CourseService`.
Now, we can change the storage mechanism without modifying the business logic inside `CourseService`.
This is how DIP helps us achieve loose coupling.

## 5. Understanding Dependency Injection (DI)
While applying DIP, we used another important concept called Dependency Injection.
**Dependency Injection (DI)** is a technique in which a class receives its dependencies from outside instead of creating them internally.

Let's understand it using our example.
### Before DI
```python
class CourseService:

    def __init__(self):
        self.repository = FileCourseRepository()
```
Here, `CourseService` creates its own dependency.

### After DI
```python
class CourseService:

    def __init__(self, repository):
        self.repository = repository
```
Here, the repository object is provided from outside.
This is called Dependency Injection.
In our project, we use **constructor injection**, because we provide the dependency through the constructor.

### Difference Between DIP and DI
| DIP | DI |
|---|---|
| Dependency Inversion Principle. | Dependency Injection. |
| A design principle. | A technique or implementation approach. |
| Tells us to depend on abstractions instead of concrete implementations. | Provides dependencies from outside a class. |
| Helps achieve loose coupling. | Helps implement loosely coupled designs. |

**Remember:**
DIP tells us how classes should depend on each other.
DI is one way to provide those dependencies.

## 6. Understanding the Dependency Flow
### Before DIP
```text
CourseService
     |
     | Direct dependency
     v
FileCourseRepository
```
The high-level module directly depends on the low-level module.

### After DIP
```text
CourseService
     |
     | Depends on
     v
CourseRepository
   (Abstraction)
     ^
     | Implements
     |
FileCourseRepository

DatabaseCourseRepository
```
Both high-level and low-level modules depend on the abstraction.
The concrete implementations depend on the abstraction because they implement its defined methods.

## 7. Project Structure
After applying DIP, our project structure looks like this:
```text
CourseManagement/
│
├── course_repository.py
│
├── file_course_repository.py
├── database_course_repository.py
│
├── course_service.py
│
└── main.py
```

## 8. Before DIP vs After DIP
| Before DIP | After DIP |
|---|---|
| High-level modules depend directly on low-level modules. | Both depend on abstractions. |
| Classes are tightly coupled. | Classes are loosely coupled. |
| Changing implementations may require modifying business logic. | Implementations can be replaced more easily. |
| Dependencies are created inside the class. | Dependencies can be provided from outside. |
| Testing independently is more difficult. | Testing becomes easier by providing alternative implementations or test doubles. |

## 9. Key Takeaways
- DIP stands for Dependency Inversion Principle.
- High-level modules should not depend on low-level modules.
- Both high-level and low-level modules should depend on abstractions.
- Abstractions should not depend on details; details should depend on abstractions.
- Avoid directly depending on concrete classes when an abstraction is appropriate.
- Use interfaces or abstract classes to define common behavior.
- DIP helps us achieve loose coupling.
- Dependency Injection is a technique that can help us implement DIP.
- DIP improves flexibility, maintainability, reusability, and testability.

**Final Understanding:**
Instead of making one class directly depend on another concrete class, we introduce an abstraction between them.
Both classes depend on that abstraction, and the actual implementation can be provided from outside.
This allows us to change implementations without modifying the high-level business logic.
This is the main idea behind the Dependency Inversion Principle.
