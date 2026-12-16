# Software Engineering: Beginner to Advanced (2027 Edition)

> A practical, structured course for learning how to design, build, test, secure, deploy, and maintain software.
>
> **Main teaching language:** Python 3.12+  
> **Approach:** Concepts first, complete examples second, professional workflow throughout.

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Course](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-success)](#learning-roadmap)
[![Platform](https://img.shields.io/badge/Platform-Cross--platform-lightgrey)](#installation-and-setup)

---

## Table of Contents

1. [What Is Software Engineering?](#1-what-is-software-engineering)
2. [How to Use This Course](#2-how-to-use-this-course)
3. [The Software Development Life Cycle](#3-the-software-development-life-cycle)
4. [Programming Fundamentals](#4-programming-fundamentals)
5. [Data Structures and Algorithms](#5-data-structures-and-algorithms)
6. [Programming Paradigms and OOP](#6-programming-paradigms-and-oop)
7. [Clean Code and SOLID](#7-clean-code-and-solid)
8. [Git and GitHub](#8-git-and-github)
9. [Requirements and Project Planning](#9-requirements-and-project-planning)
10. [Software Architecture](#10-software-architecture)
11. [Databases and SQL](#11-databases-and-sql)
12. [APIs and Backend Engineering](#12-apis-and-backend-engineering)
13. [Testing and Quality Assurance](#13-testing-and-quality-assurance)
14. [Debugging and Logging](#14-debugging-and-logging)
15. [Software Security](#15-software-security)
16. [Performance and Scalability](#16-performance-and-scalability)
17. [Docker and Deployment](#17-docker-and-deployment)
18. [CI/CD and DevOps](#18-cicd-and-devops)
19. [Advanced Engineering](#19-advanced-engineering)
20. [Complete TaskForge Learning Project](#20-complete-taskforge-learning-project)
21. [Professional Engineering Checklist](#21-professional-engineering-checklist)
22. [Learning Roadmap and Projects](#22-learning-roadmap-and-projects)
23. [Glossary](#23-glossary)
24. [Official Learning Resources](#24-official-learning-resources)

---

## 1. What Is Software Engineering?

**Software engineering** is the disciplined process of understanding a problem and creating software that solves it reliably, securely, efficiently, and maintainably.

Programming is writing instructions that a computer can execute. Software engineering includes programming, but it also includes requirements, design, architecture, testing, teamwork, delivery, monitoring, and long-term maintenance.

### 1.1 Programming vs. Software Engineering

| Programming | Software Engineering |
|---|---|
| Writes code to perform a task. | Designs and maintains a complete software solution. |
| May focus on one function or script. | Considers users, requirements, architecture, and operations. |
| Often asks, "Does it work?" | Also asks, "Is it secure, testable, maintainable, and reliable?" |
| Can be completed alone. | Often involves collaboration and review. |

### 1.2 Main Goals

- **Correctness:** the software behaves according to its requirements.
- **Maintainability:** developers can understand and change it safely.
- **Reliability:** it continues to work under expected conditions and handles failures properly.
- **Security:** it protects users, data, and systems from misuse.
- **Performance:** it uses resources efficiently and responds within acceptable limits.
- **Usability:** people can use it without unnecessary difficulty.
- **Scalability:** it can handle growth when the design and infrastructure support it.
- **Accessibility:** people with different abilities can use the product.

### 1.3 The Engineer's Mindset

A professional engineer does not immediately start coding. First, they identify the problem, clarify assumptions, understand constraints, and decide how success will be measured.

A useful problem-solving sequence is:

1. Understand the problem.
2. Identify users and requirements.
3. Break the problem into smaller parts.
4. Design a solution.
5. Implement the simplest correct version.
6. Test normal cases, edge cases, and failure cases.
7. Review security, performance, and usability.
8. Deploy, monitor, and improve.

---

## 2. How to Use This Course

This repository is both a learning guide and a runnable example project.

- Read each concept before copying the code.
- Type the examples yourself and predict their output.
- Run the tests after changing code.
- Use Git commits to record meaningful progress.
- Complete the exercises without looking at the solution first.
- Do not move to advanced tools before understanding the problem they solve.

### Prerequisites

You should be comfortable using a computer and a terminal. No previous professional software engineering experience is required.

### Tools Used

| Tool | Purpose |
|---|---|
| Python | Main language for examples |
| VS Code or another editor | Write and navigate code |
| Git | Track changes |
| GitHub | Host code and collaborate |
| SQLite | Learn relational database concepts locally |
| pytest | Run automated tests |
| Ruff | Check Python style and formatting |
| Docker | Package the application into a container |
| GitHub Actions | Automate quality checks |
| FastAPI (optional) | Add an HTTP API to the example project |

---

## 3. The Software Development Life Cycle

The **Software Development Life Cycle (SDLC)** describes the activities involved in building and maintaining software. Teams may use different processes, but the underlying activities remain similar.

### 3.1 Common Stages

| Stage | Main question | Typical output |
|---|---|---|
| Discovery | What problem should be solved? | Problem statement and scope |
| Requirements | What must the system do? | Functional and non-functional requirements |
| Design | How should the system work? | Architecture, data model, interface design |
| Implementation | How will we build it? | Source code |
| Testing | Does it work as expected? | Test results and defect reports |
| Release | How will users receive it? | Release package or deployment |
| Operations | Is it working in production? | Monitoring, logs, alerts |
| Maintenance | What should be fixed or improved? | Patches and new versions |

These stages are not necessarily performed once in a strict sequence. Agile teams often repeat them in short cycles.

### 3.2 Agile and Scrum

**Agile** is an approach that emphasizes delivering useful software, learning from feedback, and adapting to change.

**Scrum** is one framework that organizes work into time-boxed sprints. Common Scrum accountabilities are Product Owner, Scrum Master, and Developers. Typical events include Sprint Planning, Daily Scrum, Sprint Review, and Sprint Retrospective.

A sprint is not a guarantee that every item will be completed. The team should select work based on capacity and priorities.

### 3.3 Example: A Task Management Application

**Problem:** People need a simple way to record tasks and track completion.

**First release scope:**

- Create a task with a title.
- Display all tasks.
- Mark a task as complete.
- Keep tasks after the application closes.

**Not included in the first release:** user accounts, team sharing, payments, notifications, and cloud synchronization. Keeping the first release small makes it easier to build and validate.

---

## 4. Programming Fundamentals

Programming fundamentals are the building blocks of every software system.

### 4.1 Your First Python Program

```python
print("Hello, Software Engineering!")
```

**Explanation:** `print()` displays text in the terminal. This proves that Python can execute a simple instruction.

Run it:

```bash
python hello.py
```

### 4.2 Variables and Data Types

A variable is a name that refers to a value.

```python
name = "Alex"          # str: text
age = 22                # int: whole number
height = 1.75           # float: decimal number
is_student = True       # bool: True or False
skills = ["Python", "Git"]  # list: ordered collection
profile = {"city": "Phnom Penh", "active": True}  # dict: key-value data

print(name)
print(age)
print(height)
print(is_student)
print(skills)
print(profile["city"])
```

### 4.3 Operators

```python
price = 100
quantity = 3
subtotal = price * quantity

tax_rate = 0.10
total = subtotal + (subtotal * tax_rate)

print("Subtotal:", subtotal)
print("Total:", total)

print(10 + 5)   # addition: 15
print(10 - 5)   # subtraction: 5
print(10 * 5)   # multiplication: 50
print(10 / 5)   # division: 2.0
print(10 // 3)  # floor division: 3
print(10 % 3)   # remainder: 1
print(2 ** 3)   # exponent: 8
```

### 4.4 Conditions

Conditions allow a program to make decisions.

```python
score = 82

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "Needs improvement"

print("Grade:", grade)
```

### 4.5 Loops

Use a `for` loop when iterating over a collection. Use a `while` loop when repetition depends on a condition.

```python
languages = ["Python", "Java", "JavaScript"]

for language in languages:
    print("I am learning", language)

count = 1
while count <= 3:
    print("Attempt", count)
    count += 1
```

### 4.6 Functions

A function groups reusable behavior into a named unit.

```python
def calculate_total(price: float, quantity: int, tax_rate: float = 0.0) -> float:
    """Return the total price including tax."""
    if price < 0:
        raise ValueError("Price cannot be negative.")
    if quantity < 0:
        raise ValueError("Quantity cannot be negative.")
    if not 0 <= tax_rate <= 1:
        raise ValueError("Tax rate must be between 0 and 1.")

    subtotal = price * quantity
    return subtotal * (1 + tax_rate)


amount = calculate_total(price=20.0, quantity=3, tax_rate=0.10)
print(f"Total: {amount:.2f}")
```

**Important:** type hints make the intended input and output clearer. Python does not automatically enforce all type hints at runtime.

### 4.7 Exceptions and Error Handling

An exception represents an error or unusual condition during execution.

```python
def divide(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("The divisor cannot be zero.")
    return a / b


try:
    result = divide(10, 2)
except ValueError as error:
    print("Invalid calculation:", error)
else:
    print("Result:", result)
```

Do not hide errors with a broad empty `except` block. Catch the specific exceptions you can handle, and allow unexpected failures to be visible to the appropriate error-reporting system.

### 4.8 Modules

A module is a Python file that groups related code. Import functions or classes instead of copying the same implementation into multiple files.

```python
# calculator.py

def add(a: float, b: float) -> float:
    return a + b


def subtract(a: float, b: float) -> float:
    return a - b
```

```python
# main.py

from calculator import add, subtract

print(add(10, 5))
print(subtract(10, 5))
```

### Practice

1. Write a function that converts Celsius to Fahrenheit.
2. Write a function that checks whether a number is even.
3. Given a list of prices, calculate the total and average.
4. Handle invalid input without crashing the program.

---

## 5. Data Structures and Algorithms

A **data structure** organizes data. An **algorithm** is a sequence of steps used to solve a problem.

### 5.1 Common Data Structures

| Structure | Description | Common use |
|---|---|---|
| List / Array | Ordered sequence | Store items in order |
| Tuple | Immutable ordered sequence | Fixed records or coordinates |
| Dictionary / Hash Map | Key-value lookup | Find a value by key |
| Set | Unique values | Remove duplicates and membership checks |
| Stack | Last in, first out | Undo operations and parsing |
| Queue | First in, first out | Job processing |
| Linked List | Nodes connected by references | Certain insertion/deletion patterns |
| Tree | Hierarchical nodes | File systems and indexes |
| Graph | Vertices and edges | Maps and relationships |

### 5.2 Complete Examples

**List:**

```python
numbers = [10, 20, 30]
numbers.append(40)
numbers.remove(20)
print(numbers)  # [10, 30, 40]
```

**Dictionary:**

```python
user = {"id": 7, "name": "Mina"}
user["role"] = "developer"
print(user["name"])
print(user.get("email", "No email available"))
```

**Set:**

```python
emails = ["a@example.com", "b@example.com", "a@example.com"]
unique_emails = set(emails)
print(sorted(unique_emails))
```

**Stack:**

```python
stack: list[str] = []
stack.append("page-1")
stack.append("page-2")
current_page = stack.pop()
print(current_page)  # page-2
```

**Queue:**

```python
from collections import deque

jobs = deque(["email", "report"])
jobs.append("backup")
next_job = jobs.popleft()
print(next_job)  # email
```

### 5.3 Big O Notation

Big O describes how an algorithm's resource use grows as the input size grows. It is commonly used to discuss time complexity and space complexity.

| Complexity | Common name | Example idea |
|---|---|---|
| O(1) | Constant | Read an item by array index |
| O(log n) | Logarithmic | Binary search in sorted data |
| O(n) | Linear | Scan every item once |
| O(n log n) | Linearithmic | Efficient comparison sorting |
| O(n²) | Quadratic | Compare every pair in a simple nested loop |
| O(2ⁿ) | Exponential | Some brute-force subset searches |

Big O is a growth-rate description, not an exact runtime measurement. Constants, memory use, input distribution, and implementation details still matter.

### 5.4 Linear Search — O(n)

```python
def linear_search(items: list[int], target: int) -> int:
    """Return the target index, or -1 when the target is absent."""
    for index, item in enumerate(items):
        if item == target:
            return index
    return -1


print(linear_search([4, 8, 15, 16, 23, 42], 16))  # 3
print(linear_search([4, 8, 15], 99))              # -1
```

The algorithm may inspect every item, so its worst-case time complexity is O(n).

### 5.5 Binary Search — O(log n)

Binary search works only when the input is sorted according to the same ordering used by the search.

```python
def binary_search(items: list[int], target: int) -> int:
    """Find target in a sorted list; return -1 if it is not present."""
    left = 0
    right = len(items) - 1

    while left <= right:
        middle = left + (right - left) // 2
        value = items[middle]

        if value == target:
            return middle
        if value < target:
            left = middle + 1
        else:
            right = middle - 1

    return -1


sorted_numbers = [2, 5, 8, 12, 16, 23, 38, 56]
print(binary_search(sorted_numbers, 23))  # 5
print(binary_search(sorted_numbers, 7))   # -1
```

Each step removes approximately half of the remaining search space. The worst-case time complexity is O(log n).

### 5.6 Recursion

Recursion occurs when a function calls itself. A recursive function needs a base case to stop.

```python
def factorial(number: int) -> int:
    if number < 0:
        raise ValueError("Factorial is not defined here for negative integers.")
    if number <= 1:
        return 1
    return number * factorial(number - 1)


print(factorial(5))  # 120
```

Recursion is useful for some tree and divide-and-conquer problems. For very deep input, an iterative solution may use less call-stack space.

### Practice

Implement a stack, a queue, a binary search, and a function that finds the most frequent item in a list. Explain each algorithm's expected time complexity.

---

## 6. Programming Paradigms and OOP

A **programming paradigm** is a way of organizing and expressing a program.

### 6.1 Procedural Programming

Procedural code organizes a program around procedures or functions.

```python
def calculate_area(width: float, height: float) -> float:
    return width * height


print(calculate_area(5, 4))
```

### 6.2 Object-Oriented Programming

Object-oriented programming (OOP) organizes software around objects that combine data and behavior.

Core concepts:

- **Class:** a definition for creating objects.
- **Object:** an instance of a class.
- **Encapsulation:** keeping an object's state and behavior together and controlling access to its state.
- **Inheritance:** deriving a class from another class.
- **Polymorphism:** using a shared interface with different implementations.
- **Abstraction:** exposing essential behavior while hiding unnecessary implementation details.

### 6.3 Class and Object

```python
from decimal import Decimal


class BankAccount:
    def __init__(
        self,
        owner: str,
        initial_balance: Decimal = Decimal("0.00"),
    ) -> None:
        if initial_balance < Decimal("0"):
            raise ValueError("Initial balance cannot be negative.")
        self.owner = owner
        self._balance = initial_balance

    @property
    def balance(self) -> Decimal:
        return self._balance

    def deposit(self, amount: Decimal) -> None:
        if amount <= Decimal("0"):
            raise ValueError("Deposit must be positive.")
        self._balance += amount

    def withdraw(self, amount: Decimal) -> None:
        if amount <= Decimal("0"):
            raise ValueError("Withdrawal must be positive.")
        if amount > self._balance:
            raise ValueError("Insufficient funds.")
        self._balance -= amount


account = BankAccount("Alex", Decimal("100.00"))
account.deposit(Decimal("50.00"))
account.withdraw(Decimal("25.00"))
print(account.balance)  # 125.00
```

The leading underscore in `_balance` communicates that it is intended for internal use. Python does not enforce strict private access in the same way as some other languages.

### 6.4 Inheritance and Polymorphism

```python
from abc import ABC, abstractmethod


class Notification(ABC):
    @abstractmethod
    def send(self, message: str) -> str:
        """Send a message using a specific channel."""


class EmailNotification(Notification):
    def send(self, message: str) -> str:
        return f"Email sent: {message}"


class SmsNotification(Notification):
    def send(self, message: str) -> str:
        return f"SMS sent: {message}"


def notify(channel: Notification, message: str) -> None:
    print(channel.send(message))


notify(EmailNotification(), "Your report is ready")
notify(SmsNotification(), "Your report is ready")
```

Both implementations follow the same abstract interface. The calling code does not need to know the internal sending details.

### 6.5 Composition

Composition means building a class using other objects. Prefer composition when a component *has a* dependency rather than forcing an *is a* relationship through inheritance.

```python
class Engine:
    def start(self) -> str:
        return "Engine started"


class Car:
    def __init__(self, engine: Engine) -> None:
        self.engine = engine

    def start(self) -> str:
        return self.engine.start()


car = Car(Engine())
print(car.start())
```

### 6.6 Functional Programming Concepts

Functional programming emphasizes functions, predictable transformations, and avoiding unnecessary mutation.

```python
prices = [10, 20, 30, 40]

# A list comprehension creates a new list without changing prices.
prices_with_tax = [price * 1.10 for price in prices]

# map transforms each item; filter selects matching items.
rounded_prices = list(map(round, prices_with_tax))
expensive_prices = list(filter(lambda price: price >= 30, prices))

print(prices_with_tax)
print(rounded_prices)
print(expensive_prices)
```

Use the paradigm that makes the system easier to understand. Real applications commonly combine procedural, object-oriented, and functional techniques.

---

## 7. Clean Code and SOLID

**Clean code** is code that communicates intent clearly and is practical to change safely. It is not code that merely looks short.

### 7.1 Clean Code Rules

1. Use names that explain intent.
2. Keep functions focused on one responsibility.
3. Avoid unnecessary global state.
4. Avoid repeating the same business rule in many places.
5. Keep side effects visible.
6. Validate data at system boundaries.
7. Handle errors intentionally.
8. Write tests for important behavior.
9. Document decisions and non-obvious constraints.
10. Refactor when it improves clarity without changing expected behavior.

**Unclear:**

```python
def f(x, y):
    return x * y
```

**Clearer:**

```python
def calculate_subtotal(unit_price: float, quantity: int) -> float:
    return unit_price * quantity
```

### 7.2 SOLID Principles

SOLID is a set of five object-oriented design principles.

| Principle | Meaning |
|---|---|
| S — Single Responsibility | A module should have one clear reason to change. |
| O — Open/Closed | Make it possible to extend behavior without repeatedly modifying stable code. |
| L — Liskov Substitution | A subtype should be usable wherever its base type is expected without breaking required behavior. |
| I — Interface Segregation | Prefer small, focused interfaces over large interfaces clients do not need. |
| D — Dependency Inversion | High-level policy should depend on abstractions, not on low-level implementation details. |

### 7.3 Strategy Pattern Example

The Strategy pattern allows an algorithm to be selected through a shared interface.

```python
from typing import Protocol


class DiscountStrategy(Protocol):
    def apply(self, subtotal: float) -> float:
        """Return the final subtotal after a discount."""


class NoDiscount:
    def apply(self, subtotal: float) -> float:
        return subtotal


class PercentageDiscount:
    def __init__(self, percentage: float) -> None:
        if not 0 <= percentage <= 100:
            raise ValueError("Percentage must be between 0 and 100.")
        self.percentage = percentage

    def apply(self, subtotal: float) -> float:
        return subtotal * (1 - self.percentage / 100)


def checkout(subtotal: float, strategy: DiscountStrategy) -> float:
    if subtotal < 0:
        raise ValueError("Subtotal cannot be negative.")
    return strategy.apply(subtotal)


print(checkout(100.0, NoDiscount()))
print(checkout(100.0, PercentageDiscount(15)))
```

The checkout function accepts any object that follows the expected interface. It does not need to know how each discount is calculated.

### 7.4 Common Design Patterns

| Pattern | Purpose | Example use |
|---|---|---|
| Factory | Centralize object creation | Select a payment provider |
| Strategy | Swap algorithms | Tax or discount calculation |
| Observer | Notify interested objects | Event notifications |
| Adapter | Make incompatible interfaces work together | Integrate an external service |
| Repository | Separate persistence from business rules | Database access |
| Decorator | Add behavior without changing the wrapped object | Logging or caching |
| Builder | Construct complex objects step by step | Configuration objects |

Patterns are tools, not goals. Do not add a design pattern when a simple function or class is clearer.

---

## 8. Git and GitHub

**Git** is a distributed version control system. **GitHub** is a platform that hosts Git repositories and provides collaboration features.

### 8.1 Essential Commands

```bash
# Check whether Git is installed
git --version

# Configure your commit identity
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Start a repository
git init

# Check changed files
git status

# Stage changes
git add README.md
git add .

# Create a commit
git commit -m "docs: add software engineering course"

# View commit history
git log --oneline

# View differences
git diff
```

### 8.2 Connect to GitHub

Create an empty repository on GitHub, then connect your local repository to it:

```bash
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace the placeholder URL with your actual repository URL.

### 8.3 Branch-Based Workflow

Do not normally develop every feature directly on `main`. Create a short-lived branch for a focused change.

```bash
git switch main
git pull origin main
git switch -c feature/add-task-search

# Make and test your changes.
git add .
git commit -m "feat: add task search"
git push -u origin feature/add-task-search
```

Then open a Pull Request (PR) on GitHub. Explain the change, link related issues, and include test evidence. Ask for review before merging when the project requires it.

### 8.4 Useful Commit Message Format

A common convention is:

```text
<type>: <short description>
```

Examples:

```text
feat: add task creation endpoint
fix: prevent empty task titles
test: cover missing task identifiers
docs: explain local installation
refactor: move database logic into repository
chore: update development dependencies
```

This is a convention, not a rule enforced by Git itself.

### 8.5 Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes. Open the conflicted file, decide what the final content should be, remove conflict markers, run tests, and then stage and commit the resolution.

```bash
git status
# Edit each conflicted file and resolve the marked sections.
git add path/to/resolved-file.py
git commit
```

### 8.6 `.gitignore`

A `.gitignore` file prevents matching untracked files from being added accidentally. It does not automatically remove a file that Git already tracks.

Typical Python entries:

```gitignore
__pycache__/
*.py[cod]
.venv/
.pytest_cache/
.ruff_cache/
.env
*.db
*.sqlite3
dist/
build/
```

Never commit passwords, access tokens, private keys, or real production secrets.

---

## 9. Requirements and Project Planning

Good engineering begins with clear requirements.

### 9.1 Functional Requirements

Functional requirements describe what the system must do.

Examples for TaskForge:

- A user can create a task with a title.
- A user can view all saved tasks.
- A user can mark an existing task as complete.
- The application stores tasks so they remain after a restart.

### 9.2 Non-Functional Requirements

Non-functional requirements describe qualities or constraints.

Examples:

- The application validates task titles.
- The application must not expose database credentials or secrets.
- The application should provide clear errors for invalid operations.
- The service should be testable and maintainable.
- The API should define request and response formats.

Make non-functional requirements measurable whenever possible. For example, replace "fast" with an agreed latency target under a stated workload.

### 9.3 User Stories and Acceptance Criteria

**User story:**

> As a user, I want to create a task so that I can remember work that needs to be completed.

**Acceptance criteria:**

- Given a non-empty title, when the user creates a task, the system saves it.
- Given a title with surrounding spaces, the system trims those spaces.
- Given an empty title, the system rejects the request with a clear error.
- Given a title longer than 120 characters, the system rejects it.

### 9.4 Definition of Done

A work item is not automatically complete because code has been written. A practical Definition of Done may require:

- Requirements and acceptance criteria are satisfied.
- Code follows project conventions.
- Relevant tests pass.
- Security implications are considered.
- Documentation is updated.
- Changes are reviewed and merged according to team policy.
- Deployment and rollback considerations are understood.

---

## 10. Software Architecture

Software architecture describes the major parts of a system, their responsibilities, and how they communicate.

### 10.1 Layered Architecture

A simple application can separate responsibilities into layers:

```mermaid
flowchart TD
    U[User / Client] --> P[Presentation Layer]
    P --> A[Application / Service Layer]
    A --> D[Domain Layer]
    A --> R[Repository Interface]
    R --> DB[(Database)]
```

- **Presentation:** receives user input and formats output.
- **Application/service:** coordinates use cases.
- **Domain:** contains important business concepts and rules.
- **Repository:** reads and writes data.
- **Infrastructure:** provides concrete implementations such as SQLite, PostgreSQL, queues, and external APIs.

The layers are a way to manage dependencies and responsibilities. A small project does not need a huge architecture.

### 10.2 Monolith

A monolith is an application deployed as one unit. A well-structured monolith can be easier to develop, test, and operate than a distributed system.

### 10.3 Microservices

A microservices architecture divides a system into independently deployable services around business capabilities.

Potential benefits:

- Teams can own services independently.
- Individual components can scale separately.
- Different services can have different release cycles.

Costs and challenges:

- Network calls can fail or become slow.
- Data consistency becomes harder.
- Monitoring and deployment require more infrastructure.
- Distributed debugging is more complex.
- Service boundaries require careful design.

Do not choose microservices simply because they are popular. Start with the simplest architecture that meets current requirements and can evolve.

### 10.4 Domain-Driven Design (DDD)

Domain-Driven Design focuses software design around the business domain.

Important terms:

- **Entity:** an object with an identity that remains meaningful over time.
- **Value Object:** an object defined by its values, often immutable.
- **Aggregate:** a group of domain objects treated as one consistency boundary.
- **Repository:** an abstraction for retrieving and storing domain objects.
- **Bounded Context:** an explicit boundary within which a domain model and its terminology are consistent.

DDD is useful when business rules are complex. It may be unnecessary for a small utility application.

### 10.5 Architecture Decision Records (ADRs)

An ADR records an important technical decision and its reasoning.

Example template:

```markdown
# ADR-001: Use SQLite for the learning project

## Status
Accepted

## Context
The first version is a local learning application with a small data set.

## Decision
Use SQLite for local persistence.

## Consequences
- No separate database server is required.
- The project can demonstrate relational storage and SQL.
- A production multi-user deployment may require a different database strategy.
```

---

## 11. Databases and SQL

A database stores and organizes information so an application can retrieve and update it.

### 11.1 Relational Database Concepts

- **Table:** a collection of records with a defined structure.
- **Row:** one record.
- **Column:** one attribute of a record.
- **Primary key:** identifies a row uniquely.
- **Foreign key:** links a row to a related row.
- **Index:** helps the database locate records efficiently, at the cost of extra storage and write work.
- **Transaction:** a group of operations treated as one unit of work.

### 11.2 SQL CRUD

CRUD means Create, Read, Update, and Delete.

```sql
CREATE TABLE tasks (
    id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    completed INTEGER NOT NULL DEFAULT 0
);

-- Create
INSERT INTO tasks (title, completed)
VALUES ('Learn SQL', 0);

-- Read
SELECT id, title, completed
FROM tasks
ORDER BY id;

-- Update
UPDATE tasks
SET completed = 1
WHERE id = 1;

-- Delete
DELETE FROM tasks
WHERE id = 1;
```

### 11.3 Relationships

One customer can have many orders. This is a one-to-many relationship.

```sql
CREATE TABLE customers (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    total_amount NUMERIC NOT NULL CHECK (total_amount >= 0),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

### 11.4 Joins

```sql
SELECT
    customers.name,
    orders.id AS order_id,
    orders.total_amount
FROM customers
JOIN orders ON orders.customer_id = customers.id;
```

An `INNER JOIN` returns matching rows. A `LEFT JOIN` keeps all rows from the left table and includes matching right-side data where available.

### 11.5 SQL Injection Prevention

Never build SQL by inserting untrusted input into a query string.

**Unsafe pattern — do not use:**

```python
# UNSAFE: user input changes the SQL statement itself.
query = f"SELECT * FROM users WHERE name = '{user_input}'"
```

**Safe parameterized query:**

```python
import sqlite3

connection = sqlite3.connect("example.db")
try:
    rows = connection.execute(
        "SELECT id, name FROM users WHERE name = ?",
        (user_input,),
    ).fetchall()
finally:
    connection.close()
```

The database treats the value as data rather than executable SQL. Different database drivers use different parameter placeholder styles.

### 11.6 Transactions

A transaction protects a group of related database changes.

```python
import sqlite3


def transfer_money(
    database_path: str,
    sender_id: int,
    receiver_id: int,
    amount: float,
) -> None:
    if amount <= 0:
        raise ValueError("Transfer amount must be positive.")

    connection = sqlite3.connect(database_path)
    try:
        with connection:
            sender = connection.execute(
                "UPDATE accounts SET balance = balance - ? "
                "WHERE id = ? AND balance >= ?",
                (amount, sender_id, amount),
            )
            if sender.rowcount != 1:
                raise ValueError("Sender does not exist or has insufficient funds.")

            receiver = connection.execute(
                "UPDATE accounts SET balance = balance + ? WHERE id = ?",
                (amount, receiver_id),
            )
            if receiver.rowcount != 1:
                raise ValueError("Receiver does not exist.")
    finally:
        connection.close()
```

The `with connection:` block commits if the block succeeds and rolls back if an exception occurs. In financial systems, use an appropriate exact numeric representation such as integer minor currency units or a database decimal type; binary floating-point is not suitable for exact money calculations.

### 11.7 Database Design Topics to Learn Next

- Normalization and avoiding unnecessary duplicate data.
- Index selection and query plans.
- Isolation levels and concurrency.
- Schema migrations.
- Backups and restore testing.
- Connection pooling for server workloads.
- Replication and partitioning when justified by scale.

---

## 12. APIs and Backend Engineering

An **API (Application Programming Interface)** defines how software components communicate. An HTTP API commonly receives requests and returns responses using methods, URLs, headers, status codes, and data formats such as JSON.

### 12.1 Common HTTP Methods

| Method | Typical meaning |
|---|---|
| GET | Read a resource |
| POST | Create a resource or trigger an operation |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

### 12.2 Common HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized / authentication required |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content / validation failure |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

Use the status code that describes the result. Do not return `200 OK` for every situation.

### 12.3 Example JSON Request and Response

**Request:**

```http
POST /tasks HTTP/1.1
Content-Type: application/json

{
  "title": "Learn API design"
}
```

**Response:**

```json
{
  "id": "generated-task-id",
  "title": "Learn API design",
  "completed": false,
  "created_at": "2026-12-16T10:00:00+00:00"
}
```

The ID and timestamp above are illustrative response values, not fixed values generated by the application.

### 12.4 REST Design Principles

- Use resource-oriented URLs such as `/tasks` and `/tasks/{task_id}`.
- Use HTTP methods consistently.
- Validate incoming data.
- Return meaningful status codes and error messages.
- Keep response structures consistent.
- Document authentication and authorization requirements.
- Consider pagination for large collections.
- Consider rate limits and request size limits.
- Version an API when changes would break existing clients.

### 12.5 Optional FastAPI Example

The complete optional API adapter is in [`examples/api.py`](examples/api.py). Install it with:

```bash
python -m pip install -e ".[api]"
```

Run it from the project root:

```bash
uvicorn api:app --app-dir examples --reload
```

Open `http://127.0.0.1:8000/docs` to explore the generated interactive API documentation.

The demo API supports:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/tasks` | Create a task |
| GET | `/tasks` | List tasks |
| POST | `/tasks/{task_id}/complete` | Mark a task complete |

**Security warning:** this educational API has no authentication, authorization, rate limiting, or production deployment hardening. Keep it local until those controls have been designed and implemented.

---

## 13. Testing and Quality Assurance

Testing provides evidence that software behaves as expected. No single test type proves that a system is defect-free.

### 13.1 Testing Levels

| Test type | What it checks | Example |
|---|---|---|
| Unit | A small unit in isolation | Validate a task title |
| Integration | Components working together | Service saves to SQLite |
| API | HTTP behavior and contracts | POST `/tasks` returns 201 |
| End-to-end | A complete user workflow | Create then complete a task |
| Acceptance | Agreed business criteria | User story is satisfied |
| Performance | Speed and resource use | Response time under load |
| Security | Security controls and weaknesses | Authorization and input handling |

### 13.2 Install pytest

The project uses pytest:

```bash
python -m pip install -e ".[dev]"
```

### 13.3 A Complete Unit Test Example

```python
# test_calculator.py

import pytest


def divide(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("Cannot divide by zero.")
    return a / b


def test_divide_returns_correct_result():
    assert divide(10, 2) == 5


def test_divide_rejects_zero_divisor():
    with pytest.raises(ValueError, match="zero"):
        divide(10, 0)
```

Run:

```bash
pytest -v
```

### 13.4 Test Fixtures and Parameterization

Fixtures prepare reusable test data. Parameterization runs the same test against multiple inputs.

```python
import pytest


@pytest.mark.parametrize(
    ("value", "expected"),
    [
        (2, True),
        (3, False),
        (0, True),
        (-4, True),
    ],
)
def test_even_number(value: int, expected: bool) -> None:
    assert (value % 2 == 0) is expected
```

Official pytest documentation: https://docs.pytest.org/en/stable/how-to/parametrize.html

### 13.5 Test Pyramid

A useful rule of thumb is to have many fast unit tests, a smaller number of integration tests, and a focused number of end-to-end tests. The correct balance depends on the product and its risks.

```text
             /\
            /E2E\        Few, broad, slower tests
           /------\
          / API /  \     Important boundary tests
         /----------\
        / Integration\  Component collaboration
       /--------------\
      /   Unit tests   \ Many, focused, fast tests
     /__________________\
```

### 13.6 Test Important Cases

For every feature, consider:

- Normal valid input.
- Empty input.
- Invalid input.
- Boundary values.
- Missing records.
- Duplicate requests.
- Database or network failures.
- Permission failures.
- Unexpected but possible state transitions.

### 13.7 Test-Driven Development (TDD)

TDD is commonly summarized as:

1. **Red:** write a test that fails for the missing behavior.
2. **Green:** implement the simplest code that makes it pass.
3. **Refactor:** improve the design while keeping tests passing.

TDD is a useful technique, but teams may combine it with other testing approaches.

---

## 14. Debugging and Logging

Debugging is the systematic process of finding and correcting the cause of incorrect behavior.

### 14.1 A Practical Debugging Process

1. Reproduce the problem consistently.
2. Record the actual behavior and expected behavior.
3. Find the smallest failing example.
4. Inspect inputs, state, and the call stack.
5. Form a hypothesis and test it.
6. Fix the root cause.
7. Add a regression test.
8. Verify related behavior.

### 14.2 Logging Example

Use the logging module instead of relying on temporary `print()` statements in production code.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)
logger = logging.getLogger(__name__)


def process_order(order_id: str) -> None:
    logger.info("Processing order_id=%s", order_id)
    try:
        # Replace this line with real business logic.
        logger.info("Order processed order_id=%s", order_id)
    except Exception:
        logger.exception("Order processing failed order_id=%s", order_id)
        raise


if __name__ == "__main__":
    process_order("ORDER-1001")
```

Do not log passwords, access tokens, session cookies, payment card data, or unnecessary personal information.

### 14.3 Debugger Basics

In Python, the built-in debugger can be started with:

```python
breakpoint()
```

Execution pauses at that line when the debugger is active. Inspect variables, step through code, and continue execution. Remove temporary breakpoints before shipping code unless they are intentionally part of a development workflow.

---

## 15. Software Security

Security must be considered during requirements, design, implementation, testing, deployment, and operations. It is not a final step that can be added after everything else.

### 15.1 Essential Security Principles

- **Least privilege:** give each user, service, and process only the permissions it needs.
- **Defense in depth:** use multiple complementary security controls.
- **Secure defaults:** choose the safer behavior when configuration is missing.
- **Fail safely:** errors must not reveal secrets or grant unintended access.
- **Input validation:** validate data at trust boundaries.
- **Output encoding:** encode output appropriately for its context.
- **Authentication:** establish who or what is making a request.
- **Authorization:** decide what that identity is allowed to do.
- **Auditability:** keep appropriate records of important security events.

### 15.2 OWASP Top 10:2025

The OWASP Top 10 is an awareness document for common and important web application security risks. The 2025 edition lists:

1. Broken Access Control
2. Security Misconfiguration
3. Software Supply Chain Failures
4. Cryptographic Failures
5. Injection
6. Insecure Design
7. Authentication Failures
8. Software or Data Integrity Failures
9. Security Logging and Alerting Failures
10. Mishandling of Exceptional Conditions

Read the official project: https://owasp.org/Top10/2025/

The Top 10 is an awareness resource, not a complete security testing checklist or a guarantee that an application is secure.

### 15.3 Password Handling

Never store passwords as plain text. Do not invent your own password hashing algorithm. Use a well-maintained authentication framework or a dedicated password-hashing implementation with a modern password hashing scheme such as Argon2id, configured according to current security guidance.

For production systems, also plan for password reset, multi-factor authentication where appropriate, secure sessions, login rate limiting, credential-stuffing defenses, and account recovery.

### 15.4 Secrets Management

Bad practice:

```python
# Never put real credentials in source code.
API_KEY = "real-secret-value"
```

Better for a simple local example:

```python
import os

api_key = os.environ.get("PAYMENT_API_KEY")
if not api_key:
    raise RuntimeError("PAYMENT_API_KEY is not configured.")
```

For production, use an approved secrets manager or platform secret store. Restrict access, rotate credentials, and avoid exposing secrets in logs or build output.

### 15.5 Secure Development Checklist

- Validate and normalize untrusted input.
- Use parameterized database queries.
- Enforce authorization on the server, not only in the user interface.
- Use HTTPS for network traffic.
- Use secure, modern cryptographic libraries and protocols.
- Keep dependencies updated and review supply-chain risks.
- Set appropriate security headers for web applications.
- Apply request size limits and rate limiting.
- Avoid exposing stack traces and internal details to users.
- Back up important data and test restoration.
- Review logs and alerts for suspicious activity.

---

## 16. Performance and Scalability

Performance engineering begins with measurement. Do not optimize based only on guesses.

### 16.1 Measure Before Optimizing

Python's `timeit` can compare small operations:

```python
import timeit

list_membership = timeit.timeit(
    "999 in values",
    setup="values = list(range(1000))",
    number=10000,
)
set_membership = timeit.timeit(
    "999 in values",
    setup="values = set(range(1000))",
    number=10000,
)

print(f"List lookup: {list_membership:.6f} seconds")
print(f"Set lookup:  {set_membership:.6f} seconds")
```

This is a small demonstration, not a complete production benchmark. Real performance tests should use representative data and workloads.

### 16.2 Common Performance Techniques

- Select appropriate data structures and algorithms.
- Avoid unnecessary repeated database queries.
- Add indexes based on measured query patterns.
- Paginate large API responses.
- Cache expensive results when correctness permits.
- Compress suitable network responses.
- Use background jobs for work that does not need to block a request.
- Profile CPU and memory before changing code.

### 16.3 Caching

Caching stores a result so a later request can reuse it. A cache needs a clear expiration or invalidation strategy.

```python
from functools import lru_cache


@lru_cache(maxsize=128)
def get_tax_rate(country_code: str) -> float:
    # Demonstration only. Real rates must come from an authoritative source.
    rates = {"KH": 0.10, "US": 0.00}
    return rates.get(country_code.upper(), 0.0)


print(get_tax_rate("KH"))
```

This cache is in process and disappears when the process restarts. It is not automatically shared across multiple application instances.

### 16.4 Scalability Concepts

- **Vertical scaling:** give one machine more resources.
- **Horizontal scaling:** add more instances.
- **Load balancing:** distribute requests among instances.
- **Stateless service:** avoid relying on local process memory as the only source of durable user state.
- **Queue:** buffer work for asynchronous processing.
- **Backpressure:** control incoming work when downstream systems cannot keep up.
- **Resilience:** recover gracefully from partial failures.

### 16.5 Reliability Patterns

- Timeouts prevent requests from waiting indefinitely.
- Retries can recover from temporary failures, but need limits and backoff.
- Circuit breakers can stop repeated calls to a failing dependency.
- Idempotency helps safely handle repeated requests.
- Dead-letter queues retain messages that cannot be processed normally.

A retry is not automatically safe. Retrying a payment or other non-idempotent operation can create duplicate effects unless the operation is designed to prevent them.

---

## 17. Docker and Deployment

Docker packages an application and its runtime dependencies into an image. A container is a running instance of an image.

### 17.1 Important Terms

- **Image:** a packaged filesystem and metadata used to create containers.
- **Container:** an isolated running process created from an image.
- **Dockerfile:** instructions for building an image.
- **Volume:** a way to persist or share data outside the container's writable layer.
- **Registry:** a service that stores and distributes images.

### 17.2 Build and Run TaskForge

From the project root:

```bash
docker build -t taskforge:local .
docker run --rm taskforge:local
```

The example image runs as a non-root user and stores its SQLite database under `/data`. To preserve data between container runs, mount a volume:

```bash
docker volume create taskforge-data
docker run --rm -v taskforge-data:/data taskforge:local
```

To add a task:

```bash
docker run --rm -v taskforge-data:/data taskforge:local add "Learn Docker"
```

### 17.3 Dockerfile Used in This Project

```dockerfile
# Stage 1: install the application into a separate prefix.
FROM python:3.13-slim AS builder

WORKDIR /build
COPY pyproject.toml README.md ./
COPY src ./src
RUN python -m pip install --no-cache-dir --prefix=/install .

# Stage 2: keep the runtime image separate from the build environment.
FROM python:3.13-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \\
    PYTHONUNBUFFERED=1 \\
    TASKFORGE_DB=/data/tasks.db

WORKDIR /app
RUN groupadd --system app \\
    && useradd --system --gid app --create-home app \\
    && mkdir -p /data \\
    && chown app:app /data

COPY --from=builder /install /usr/local

USER app
VOLUME ["/data"]
CMD ["taskforge", "list"]
```

The runtime stage copies the installed application instead of the entire build environment. The non-root user reduces the privileges of the application process. Production images should also use an intentional base-image update and vulnerability-management policy.

### 17.4 Deployment Checklist

- Configure environment variables and secrets outside the image.
- Use HTTPS at the appropriate network boundary.
- Configure health checks and resource limits.
- Persist data that must survive container replacement.
- Back up databases and test restore procedures.
- Collect application logs and metrics.
- Define a rollback plan.
- Keep base images and dependencies patched.

---

## 18. CI/CD and DevOps

**Continuous Integration (CI)** automatically checks changes when developers push code or open a pull request.

**Continuous Delivery/Deployment (CD)** automates the process of preparing or releasing validated software.

### 18.1 Typical CI Pipeline

```mermaid
flowchart TD
    A[Developer pushes code] --> B[Checkout repository]
    B --> C[Install dependencies]
    C --> D[Lint and format checks]
    D --> E[Run automated tests]
    E --> F[Build package or image]
    F --> G{All checks pass?}
    G -- No --> H[Report failure]
    G -- Yes --> I[Review and approve]
    I --> J[Deploy to target environment]
    J --> K[Monitor release]
```

### 18.2 GitHub Actions Workflow

The complete workflow is stored at [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

```yaml
name: Python CI

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  quality:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.12", "3.13"]

    steps:
      - name: Check out repository
        uses: actions/checkout@v7

      - name: Set up Python
        uses: actions/setup-python@v7
        with:
          python-version: ${{ matrix.python-version }}
          cache: pip

      - name: Install project and development tools
        run: |
          python -m pip install --upgrade pip
          python -m pip install -e ".[dev]"

      - name: Check code style
        run: ruff check .

      - name: Check formatting
        run: ruff format --check .

      - name: Run tests
        run: pytest
```

The workflow uses version tags for readability. Organizations with stricter supply-chain policies should pin third-party actions to verified full commit SHAs and manage updates deliberately. Review action permissions and dependencies before using a workflow in a sensitive repository.

### 18.3 DevOps Practices

- Automate repeatable build and test steps.
- Keep development, staging, and production configuration separate.
- Make deployments reproducible.
- Monitor application health after release.
- Practice incident response and recovery.
- Treat infrastructure and configuration as code where appropriate.
- Make ownership and operational responsibilities clear.

---

## 19. Advanced Engineering

This section introduces topics commonly encountered in larger systems. Each should be studied with practical projects and production-specific documentation.

### 19.1 Concurrency and Parallelism

- **Concurrency:** managing multiple tasks whose execution overlaps.
- **Parallelism:** executing multiple tasks at the same time, often on multiple CPU cores.
- **Thread:** a unit of execution within a process.
- **Process:** an operating-system execution environment with its own memory space.
- **Async I/O:** allows a program to manage many waiting operations without blocking one thread for every operation.

Simple asynchronous Python example:

```python
import asyncio


async def fetch_item(item_id: int) -> str:
    print(f"Starting item {item_id}")
    await asyncio.sleep(1)  # Simulates waiting for network I/O.
    return f"item-{item_id}"


async def main() -> None:
    results = await asyncio.gather(
        fetch_item(1),
        fetch_item(2),
        fetch_item(3),
    )
    print(results)


if __name__ == "__main__":
    asyncio.run(main())
```

The sleep represents an asynchronous wait, not useful CPU work. Async programming is especially useful for I/O-bound workloads. It does not automatically make CPU-heavy code faster.

### 19.2 Distributed Systems

A distributed system consists of multiple computers or processes that communicate over a network.

Important concepts:

- Network partitions and partial failure.
- Latency and timeouts.
- Replication and consistency.
- Leader election and coordination.
- Message delivery guarantees.
- Idempotency and deduplication.
- Eventual consistency.
- Observability across service boundaries.

A network request can fail even when the remote service is healthy. Design for timeouts, retries, duplicate delivery, and partial failure.

### 19.3 Message Queues and Event-Driven Systems

A message queue lets a producer send work that a consumer processes later.

Example workflow:

```mermaid
flowchart LR
    A[Order API] --> B[(Message Queue)]
    B --> C[Email Worker]
    B --> D[Inventory Worker]
    B --> E[Analytics Worker]
```

Possible technologies include RabbitMQ, Apache Kafka, Amazon SQS, and cloud-managed messaging services. Choose based on delivery requirements, throughput, ordering, operations, and team experience.

### 19.4 Observability

Observability helps engineers understand a system's internal state from its external outputs.

The three commonly discussed signals are:

- **Logs:** records of events.
- **Metrics:** numerical measurements over time.
- **Traces:** the path of a request across components.

Define service-level indicators (SLIs), service-level objectives (SLOs), and alerts that reflect user impact. An alert should lead to an actionable response rather than simply generate noise.

### 19.5 System Design Interview Framework

For a system design problem, work through the following:

1. Clarify functional requirements.
2. Clarify non-functional requirements and constraints.
3. Estimate traffic, storage, and growth.
4. Define APIs and data models.
5. Draw the high-level architecture.
6. Identify bottlenecks and failure modes.
7. Discuss security and privacy.
8. Explain trade-offs and alternatives.
9. Describe monitoring, deployment, and recovery.

Do not start by naming fashionable technologies. Explain the requirement that makes each component necessary.

### 19.6 Cloud Computing

Cloud platforms provide managed compute, storage, networking, databases, and other services.

Common service models:

- **IaaS:** virtualized infrastructure.
- **PaaS:** managed application platform.
- **SaaS:** complete software service delivered to users.

Learn one cloud platform well before trying to learn every platform. Core concepts transfer, but service names, security controls, and pricing differ.

### 19.7 Software Supply Chain

A software supply chain includes source code, dependencies, build systems, artifacts, and release processes.

Good practices include:

- Review dependency changes.
- Remove unused dependencies.
- Prefer trusted package sources.
- Scan dependencies and container images.
- Protect release credentials.
- Produce and verify build provenance where required.
- Restrict CI permissions.
- Keep a response process for vulnerable dependencies.

---

## 20. Complete TaskForge Learning Project

TaskForge is the small application used throughout this course. It demonstrates requirements, modular code, separation of responsibilities, persistence, tests, optional API support, container packaging, and CI.

### 20.1 Project Structure

```text
software-engineering-2027/
├── .github/
│   └── workflows/
│       └── ci.yml
├── examples/
│   └── api.py
├── src/
│   └── taskforge/
│       ├── __init__.py
│       ├── __main__.py
│       ├── cli.py
│       ├── domain.py
│       ├── repository.py
│       └── service.py
├── tests/
│   ├── test_repository.py
│   └── test_service.py
├── .gitignore
├── Dockerfile
├── pyproject.toml
└── README.md
```

### 20.2 Installation and Setup

Use Python 3.12 or newer. Check your version:

```bash
python --version
```

Create a virtual environment.

**Windows PowerShell:**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

If PowerShell blocks activation, use the Python executable inside `.venv` directly or follow the official Python and PowerShell environment guidance for your machine. Do not weaken machine-wide security settings just to activate a virtual environment.

### 20.3 Run the Application

Add a task:

```bash
taskforge add "Learn software engineering"
```

List tasks:

```bash
taskforge list
```

Complete a task using the ID printed by the `add` command:

```bash
taskforge complete YOUR_TASK_ID
```

You can also use Python's module execution:

```bash
python -m taskforge add "Practice clean code"
python -m taskforge list
```

By default, the database file is `tasks.db` in the current working directory. To use another path, set `TASKFORGE_DB` before running the application.

**Windows PowerShell:**

```powershell
$env:TASKFORGE_DB = "data\tasks.db"
taskforge list
```

**macOS / Linux:**

```bash
export TASKFORGE_DB="data/tasks.db"
taskforge list
```

### 20.4 Complete Source Code

The following listings show the complete project configuration, Python source, and test files in this repository.

#### `pyproject.toml`

```toml
[build-system]
requires = ["setuptools>=69"]
build-backend = "setuptools.build_meta"

[project]
name = "taskforge-learning-project"
version = "1.0.0"
description = "A small task manager for learning professional software engineering."
readme = "README.md"
requires-python = ">=3.12"
dependencies = []

[project.optional-dependencies]
dev = ["pytest>=8.0", "ruff>=0.6"]
api = ["fastapi>=0.115", "uvicorn[standard]>=0.30"]

[project.scripts]
taskforge = "taskforge.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra"

[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP"]
```

#### `.gitignore`

```gitignore
# Python cache and compiled files
__pycache__/
*.py[cod]

# Virtual environments
.venv/
venv/

# Test and lint caches
.pytest_cache/
.ruff_cache/
.coverage
htmlcov/

# Build artifacts
build/
dist/
*.egg-info/

# Local databases and environment files
*.db
*.sqlite3
.env

# Editor and operating-system files
.idea/
.DS_Store
Thumbs.db
```

#### `src/taskforge/domain.py`

```python
"""Core domain models used by TaskForge."""

from dataclasses import dataclass


@dataclass(frozen=True, slots=True)
class Task:
    """A task in the system.

    The object is immutable so that changes must pass through the service and
    repository layers instead of silently modifying in-memory state.
    """

    id: str
    title: str
    completed: bool
    created_at: str
```

#### `src/taskforge/repository.py`

```python
"""SQLite persistence for TaskForge."""

from collections.abc import Iterator
from contextlib import contextmanager
from pathlib import Path
import sqlite3

from .domain import Task


class TaskRepository:
    """Store and retrieve tasks using SQLite."""

    def __init__(self, database_path: str | Path) -> None:
        self.database_path = str(database_path)
        if self.database_path != ":memory:":
            Path(self.database_path).parent.mkdir(parents=True, exist_ok=True)

        with self._connection() as connection:
            connection.execute(
                """
                CREATE TABLE IF NOT EXISTS tasks (
                    id TEXT PRIMARY KEY,
                    title TEXT NOT NULL,
                    completed INTEGER NOT NULL DEFAULT 0,
                    created_at TEXT NOT NULL
                )
                """
            )

    @contextmanager
    def _connection(self) -> Iterator[sqlite3.Connection]:
        connection = sqlite3.connect(self.database_path)
        connection.row_factory = sqlite3.Row
        try:
            yield connection
            connection.commit()
        except BaseException:
            connection.rollback()
            raise
        finally:
            connection.close()

    @staticmethod
    def _to_task(row: sqlite3.Row) -> Task:
        return Task(
            id=str(row["id"]),
            title=str(row["title"]),
            completed=bool(row["completed"]),
            created_at=str(row["created_at"]),
        )

    def add(self, task: Task) -> None:
        """Insert a task. SQL values are parameterized, never concatenated."""
        with self._connection() as connection:
            connection.execute(
                """
                INSERT INTO tasks (id, title, completed, created_at)
                VALUES (?, ?, ?, ?)
                """,
                (task.id, task.title, int(task.completed), task.created_at),
            )

    def get(self, task_id: str) -> Task | None:
        with self._connection() as connection:
            row = connection.execute(
                "SELECT id, title, completed, created_at FROM tasks WHERE id = ?",
                (task_id,),
            ).fetchone()
        return self._to_task(row) if row is not None else None

    def list_all(self) -> list[Task]:
        with self._connection() as connection:
            rows = connection.execute(
                """
                SELECT id, title, completed, created_at
                FROM tasks
                ORDER BY created_at ASC, id ASC
                """
            ).fetchall()
        return [self._to_task(row) for row in rows]

    def mark_completed(self, task_id: str) -> bool:
        with self._connection() as connection:
            cursor = connection.execute(
                "UPDATE tasks SET completed = 1 WHERE id = ?",
                (task_id,),
            )
        return cursor.rowcount == 1
```

#### `src/taskforge/service.py`

```python
"""Application rules for TaskForge."""

from datetime import datetime, timezone
from uuid import uuid4

from .domain import Task
from .repository import TaskRepository


class TaskNotFoundError(LookupError):
    """Raised when a requested task does not exist."""


class TaskService:
    """Coordinate task operations and enforce business rules."""

    def __init__(self, repository: TaskRepository) -> None:
        self.repository = repository

    def create_task(self, title: str) -> Task:
        clean_title = title.strip()
        if not clean_title:
            raise ValueError("Task title cannot be empty.")
        if len(clean_title) > 120:
            raise ValueError("Task title cannot exceed 120 characters.")

        task = Task(
            id=str(uuid4()),
            title=clean_title,
            completed=False,
            created_at=datetime.now(timezone.utc).isoformat(),
        )
        self.repository.add(task)
        return task

    def list_tasks(self) -> list[Task]:
        return self.repository.list_all()

    def complete_task(self, task_id: str) -> Task:
        if not self.repository.mark_completed(task_id):
            raise TaskNotFoundError(f"Task '{task_id}' was not found.")

        task = self.repository.get(task_id)
        if task is None:
            raise TaskNotFoundError(f"Task '{task_id}' was not found.")
        return task
```

#### `src/taskforge/cli.py`

```python
"""Command-line interface for TaskForge."""

import argparse
import os
from collections.abc import Sequence

from .repository import TaskRepository
from .service import TaskNotFoundError, TaskService


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="taskforge",
        description="A small task manager used in the Software Engineering course.",
    )
    subparsers = parser.add_subparsers(dest="command", required=True)

    add_parser = subparsers.add_parser("add", help="Create a task")
    add_parser.add_argument("title", help="A short description of the task")

    subparsers.add_parser("list", help="List all tasks")

    complete_parser = subparsers.add_parser("complete", help="Complete a task")
    complete_parser.add_argument("task_id", help="The task ID")
    return parser


def main(argv: Sequence[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    database_path = os.environ.get("TASKFORGE_DB", "tasks.db")
    service = TaskService(TaskRepository(database_path))

    if args.command == "add":
        try:
            task = service.create_task(args.title)
        except ValueError as error:
            print(f"Error: {error}")
            return 2
        print(f"Created: {task.title}")
        print(f"Task ID: {task.id}")
        return 0

    if args.command == "list":
        tasks = service.list_tasks()
        if not tasks:
            print("No tasks yet. Add one with: taskforge add \"Learn Python\"")
            return 0

        for task in tasks:
            status = "done" if task.completed else "open"
            print(f"[{status}] {task.title} (ID: {task.id})")
        return 0

    if args.command == "complete":
        try:
            service.complete_task(args.task_id)
        except TaskNotFoundError as error:
            print(f"Error: {error}")
            return 1
        print(f"Completed task: {args.task_id}")
        return 0

    return 2


if __name__ == "__main__":
    raise SystemExit(main())
```

#### `src/taskforge/__main__.py`

```python
"""Allow running the application with `python -m taskforge`."""

from .cli import main

raise SystemExit(main())
```

#### `src/taskforge/__init__.py`

```python
"""TaskForge: a small task-management example for learning software engineering."""

__version__ = "1.0.0"
```

#### `tests/test_service.py`

```python
"""Tests for TaskForge business rules."""

import pytest

from taskforge.repository import TaskRepository
from taskforge.service import TaskNotFoundError, TaskService


def test_create_task_trims_whitespace_and_persists_it(tmp_path):
    service = TaskService(TaskRepository(tmp_path / "tasks.db"))

    task = service.create_task("  Learn software engineering  ")

    assert task.title == "Learn software engineering"
    assert task.completed is False
    assert service.list_tasks() == [task]


def test_create_task_rejects_empty_title(tmp_path):
    service = TaskService(TaskRepository(tmp_path / "tasks.db"))

    with pytest.raises(ValueError, match="cannot be empty"):
        service.create_task("   ")


def test_create_task_rejects_title_over_120_characters(tmp_path):
    service = TaskService(TaskRepository(tmp_path / "tasks.db"))

    with pytest.raises(ValueError, match="120 characters"):
        service.create_task("x" * 121)


def test_complete_task_changes_status(tmp_path):
    service = TaskService(TaskRepository(tmp_path / "tasks.db"))
    task = service.create_task("Write tests")

    service.complete_task(task.id)

    saved_task = service.list_tasks()[0]
    assert saved_task.completed is True


def test_complete_task_raises_for_unknown_id(tmp_path):
    service = TaskService(TaskRepository(tmp_path / "tasks.db"))

    with pytest.raises(TaskNotFoundError):
        service.complete_task("does-not-exist")
```

#### `tests/test_repository.py`

```python
"""Integration-style tests for SQLite persistence."""

from taskforge.domain import Task
from taskforge.repository import TaskRepository


def test_repository_stores_and_retrieves_task(tmp_path):
    database_path = tmp_path / "tasks.db"
    repository = TaskRepository(database_path)
    task = Task(
        id="task-1",
        title="Build a reliable application",
        completed=False,
        created_at="2026-12-16T00:00:00+00:00",
    )

    repository.add(task)

    # A new repository instance proves that the data is stored in the database.
    second_repository = TaskRepository(database_path)
    assert second_repository.get("task-1") == task


def test_mark_completed_returns_false_for_missing_task(tmp_path):
    repository = TaskRepository(tmp_path / "tasks.db")

    assert repository.mark_completed("missing") is False
```

### 20.5 Run the Tests and Quality Checks

```bash
pytest -v
ruff check .
ruff format --check .
```

`ruff check` reports lint problems. `ruff format --check` verifies that files already follow Ruff's formatting rules. To apply formatting locally:

```bash
ruff format .
```

### 20.6 Add the Optional HTTP API

Install the API dependencies:

```bash
python -m pip install -e ".[api]"
```

The full adapter is in [`examples/api.py`](examples/api.py). Its complete code is:

```python
"""Optional FastAPI adapter for the TaskForge application.

Install the optional dependencies with: python -m pip install -e ".[api]"
Run from the project root with: uvicorn api:app --app-dir examples --reload
This demo has no authentication. Do not expose it to the public internet as-is.
"""

import os

from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field

from taskforge.domain import Task
from taskforge.repository import TaskRepository
from taskforge.service import TaskNotFoundError, TaskService


app = FastAPI(title="TaskForge API", version="1.0.0")
service = TaskService(
    TaskRepository(os.environ.get("TASKFORGE_DB", "tasks.db"))
)


class CreateTaskRequest(BaseModel):
    title: str = Field(min_length=1, max_length=120)


class TaskResponse(BaseModel):
    id: str
    title: str
    completed: bool
    created_at: str


def to_response(task: Task) -> TaskResponse:
    return TaskResponse(
        id=task.id,
        title=task.title,
        completed=task.completed,
        created_at=task.created_at,
    )


@app.post(
    "/tasks",
    response_model=TaskResponse,
    status_code=status.HTTP_201_CREATED,
)
def create_task(request: CreateTaskRequest) -> TaskResponse:
    try:
        task = service.create_task(request.title)
    except ValueError as error:
        raise HTTPException(status_code=422, detail=str(error)) from error
    return to_response(task)


@app.get("/tasks", response_model=list[TaskResponse])
def list_tasks() -> list[TaskResponse]:
    return [to_response(task) for task in service.list_tasks()]


@app.post("/tasks/{task_id}/complete", response_model=TaskResponse)
def complete_task(task_id: str) -> TaskResponse:
    try:
        task = service.complete_task(task_id)
    except TaskNotFoundError as error:
        raise HTTPException(status_code=404, detail=str(error)) from error
    return to_response(task)
```

### 20.7 Extend the Project

After the starter works, implement these in order:

1. Add task descriptions and due dates.
2. Add task editing and deletion.
3. Add filtering by completion status.
4. Add pagination to the API.
5. Add authentication and per-user authorization before supporting multiple users.
6. Replace SQLite with PostgreSQL when the deployment requirements justify it.
7. Add database migrations.
8. Add structured logs and health endpoints.
9. Add API integration tests.
10. Deploy to a test environment and document rollback steps.

---

## 21. Professional Engineering Checklist

Use this checklist before calling a feature complete.

### Planning

- [ ] The problem and user are understood.
- [ ] Requirements and acceptance criteria are clear.
- [ ] Scope and non-goals are documented.
- [ ] Important risks and dependencies are identified.

### Design

- [ ] Responsibilities are separated appropriately.
- [ ] Data model and API contracts are defined.
- [ ] Errors and edge cases are considered.
- [ ] Security and privacy are considered.
- [ ] The design is no more complex than necessary.

### Development

- [ ] Names and functions communicate intent.
- [ ] Input is validated at trust boundaries.
- [ ] Secrets are not stored in source control.
- [ ] Database access uses parameterized queries.
- [ ] Errors are handled intentionally.
- [ ] Dependencies are justified and maintained.

### Quality

- [ ] Unit tests cover important logic.
- [ ] Integration tests cover important boundaries.
- [ ] Tests include invalid and edge-case input.
- [ ] Linting and formatting checks pass.
- [ ] Changes have been reviewed where required.

### Release and Operations

- [ ] CI checks pass.
- [ ] Configuration is separated by environment.
- [ ] Deployment and rollback steps are understood.
- [ ] Logs, metrics, and alerts are appropriate.
- [ ] Backups and recovery are considered.
- [ ] Documentation is updated.

---

## 22. Learning Roadmap and Projects

A suggested sequence is below. The time required depends on your existing experience and the amount of practice you do.

| Level | Topics | Project |
|---|---|---|
| Beginner | Syntax, variables, conditions, loops, functions | Calculator and number guessing game |
| Beginner+ | Collections, files, exceptions, modules | Contact book CLI |
| Intermediate | OOP, algorithms, Git, SQL | Library management system |
| Intermediate+ | Architecture, APIs, tests, clean code | Task management API |
| Advanced | Security, performance, Docker, CI/CD | Production-style backend service |
| Professional | Distributed systems, observability, cloud, system design | Multi-service application with documented trade-offs |

### Portfolio Project Ideas

**1. Inventory Management System**

- Products, categories, suppliers, and stock movements.
- Validation and transaction handling.
- Search, pagination, and reporting.
- Role-based authorization if multiple users are supported.

**2. Point of Sale System**

- Products, carts, orders, payments, and receipts.
- Transaction-safe stock updates.
- Audit history and sales reporting.
- Secure handling of payment provider integration.

**3. Learning Management System**

- Students, instructors, courses, lessons, and enrollment.
- Course access control.
- Progress tracking and assessments.
- Notifications and reporting.

**4. E-Commerce Backend**

- Product catalog, cart, orders, and inventory.
- Payment provider integration using approved APIs.
- Idempotent order and payment workflows.
- Observability and operational runbooks.

### How to Make a Project Professional

For each project, publish:

- A clear README with features and screenshots where useful.
- A diagram showing the main architecture.
- Setup instructions that another developer can follow.
- Sample environment configuration without secrets.
- Database schema or migration instructions.
- Automated tests and CI configuration.
- API documentation where relevant.
- Security assumptions and known limitations.
- A short explanation of important engineering decisions.

---

## 23. Glossary

| Term | Meaning |
|---|---|
| API | A defined interface through which software components communicate. |
| Algorithm | A sequence of steps for solving a problem. |
| Architecture | The major components of a system and how they interact. |
| CI/CD | Automated processes for validating and delivering software. |
| CRUD | Create, Read, Update, Delete. |
| Database | An organized system for storing and retrieving data. |
| Deployment | Making a software version available in an environment. |
| Encapsulation | Keeping data and related behavior together while controlling access. |
| Framework | A reusable structure that provides conventions and tools for an application. |
| Git | A distributed version control system. |
| HTTP | A protocol used for communication on the web. |
| Integration test | A test that checks collaboration between components. |
| Refactoring | Improving internal code structure without intentionally changing external behavior. |
| Repository | A location for source code and version history; in application design, also an abstraction for persistence. |
| Scalability | The ability of a system to handle growth under defined constraints. |
| SDLC | Software Development Life Cycle. |
| SOLID | Five principles for object-oriented software design. |
| TDD | Test-Driven Development. |
| Technical debt | Future maintenance cost caused by shortcuts or design compromises. |

---

## 24. Official Learning Resources

Use official documentation as the source of truth for tools and APIs. Version numbers and platform behavior can change, so check the documentation when starting a new project.

### Python and Packaging

- [Python Documentation](https://docs.python.org/3/)
- [Python Packaging User Guide](https://packaging.python.org/en/latest/)
- [Writing your `pyproject.toml`](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)
- [pytest Documentation](https://docs.pytest.org/en/stable/)
- [Ruff Documentation](https://docs.astral.sh/ruff/)

### Git and Collaboration

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com/)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Google Engineering Practices](https://google.github.io/eng-practices/)

### APIs, Databases, and Security

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

### Containers and Automation

- [Docker Documentation](https://docs.docker.com/)
- [Docker Build Best Practices](https://docs.docker.com/build/building/best-practices/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [actions/setup-python](https://github.com/actions/setup-python)

---

## Final Advice

Do not measure your progress only by how many programming languages or frameworks you know. Measure it by whether you can understand a problem, design a reasonable solution, write readable code, test it, secure it, collaborate with others, deploy it, and maintain it.

**A strong software engineer does not just make software work. A strong software engineer makes software that other people can understand, trust, operate, and improve.**
