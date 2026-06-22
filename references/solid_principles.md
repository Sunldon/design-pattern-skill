# SOLID Principles

## 1. Single Responsibility Principle (SRP)

**Definition**: A class should have only one reason to change — meaning a class should be responsible for only one thing.

**Typical symptoms of violation**:
- A class has too many methods and properties
- Modifying one feature requires frequent changes to the same class
- The class contains multiple unrelated business logics
- Unit tests are hard to write because mocking too many dependencies is required

**Code smell example**:
```python
class ReportManager:
    def generate_report(self): ...
    def export_pdf(self): ...
    def export_excel(self): ...
    def send_email(self): ...
    def save_to_database(self): ...

# Problem: Report generation, export, email sending, and storage are mixed
# in one class. Changing any one responsibility affects the others.
```

**Refactoring direction**: Split different responsibilities into separate classes, such as `ReportGenerator`, `ReportExporter`, `EmailSender`, `ReportRepository`.

## 2. Open/Closed Principle (OCP)

**Definition**: Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification.

**Typical symptoms of violation**:
- Adding new features requires modifying existing code
- Extensive `if-else` or `switch-case` branches for different types
- Adding a new type requires changes scattered across business logic
- One change requires modifying multiple files

**Code smell example**:
```python
class PaymentProcessor:
    def process(self, payment_type, amount):
        if payment_type == "wechat":
            self._process_wechat(amount)
        elif payment_type == "alipay":
            self._process_alipay(amount)
        elif payment_type == "credit_card":
            self._process_credit_card(amount)
        # Every new payment method requires modifying this class!
```

**Refactoring direction**: Use the Strategy or Factory pattern to abstract each payment method into an independent strategy class. Adding new methods only requires adding new classes.

## 3. Liskov Substitution Principle (LSP)

**Definition**: Subclass objects should be substitutable for their parent class objects without affecting program correctness.

**Typical symptoms of violation**:
- A subclass overrides a parent method and throws an unsupported exception
- A subclass changes the expected behavior of a parent method (alters semantics)
- Using `isinstance` to check subclass types for special handling
- Subclass method signatures are inconsistent with the parent

```python
class Rectangle:
    def set_width(self, w): self.width = w
    def set_height(self, h): self.height = h

class Square(Rectangle):  # Violates LSP
    def set_width(self, w):
        self.width = w
        self.height = w  # Quietly modifies height, violates rectangle behavior expectations
```

## 4. Interface Segregation Principle (ISP)

**Definition**: Clients should not be forced to depend on methods they do not use. Interfaces should be small and focused.

**Typical symptoms of violation**:
- An interface contains too many methods, forcing implementations to provide empty stubs
- An implementation class needs to implement many methods that are irrelevant to it
- Callers only use a small subset of the interface's methods

## 5. Dependency Inversion Principle (DIP)

**Definition**: High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details; details should depend on abstractions.

**Typical symptoms of violation**:
- High-level classes directly `new` concrete low-level classes
- Code is filled with dependencies between concrete classes
- It is difficult to swap out low-level implementations (e.g., switching databases, storage backends)

```python
class OrderService:
    def __init__(self):
        self.db = MySQLDatabase()  # Directly depends on concrete implementation, violates DIP
    
    def create_order(self, order):
        self.db.insert(order)  # Switching to PostgreSQL requires changes here
```

**Refactoring direction**: Introduce a `Database` interface/abstract class and inject the concrete implementation via dependency injection.

## General Violation Review Checklist

When analyzing code, check in this order:

1. **Look for if-else/switch branches** → Possible OCP violation
2. **Check class size** → Over 300 lines may indicate SRP violation
3. **Check constructor parameters** → Too many parameters may indicate SRP violation or need for Builder
4. **Look for `new` keyword** → Direct instantiation of concrete classes may violate DIP
5. **Check inheritance hierarchy** → Subclass behavior inconsistent with parent may violate LSP
6. **Check interface size** → Too many methods or empty implementations may violate ISP
7. **Check change impact** → One requirement change affecting multiple classes indicates high coupling
