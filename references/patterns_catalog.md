# Design Patterns Catalog

## Creational Patterns

### 1. Factory Method
Also known as: Virtual Constructor

**Intent**: Define an interface for creating an object in a superclass, but let subclasses decide which class to instantiate.

**When to use**:
- When you don't know the exact types and dependencies of objects beforehand
- When you want users to extend internal components of a library or framework
- When you want to reuse existing objects to save system resources (e.g., object pools, connection pools)
- When the creation process is complex and you want to hide details from the client

**Benefits**: Avoids tight coupling between the creator and concrete products; complies with SRP and OCP.

**Caution**: Don't overuse this pattern! Only use it when the creation process is actually complex. A simple `new` is often sufficient.

### 2. Abstract Factory

**Intent**: Create families of related objects without specifying their concrete classes.

**When to use**:
- Your code needs to interact with multiple families of related products
- You don't want your code to depend on concrete product classes
- You need to ensure that products from the same factory are compatible with each other

**Difference from Factory Method**: Factory Method creates a single product, while Abstract Factory creates a product family (a group of related products).

### 3. Builder

**Intent**: Construct complex objects step by step, allowing the same construction code to produce different types and representations.

**When to use**:
- To avoid "telescoping constructors" (too many constructor parameters)
- When you want your code to create different representations of a product
- When constructing composite trees or other complex objects
- When you need step-by-step construction with optional steps

**Difference from Abstract Factory**: Builder constructs the product step by step and returns it at the end; Abstract Factory returns the product immediately.

### 4. Prototype

**Intent**: Copy existing objects without making the code dependent on their classes.

**When to use**:
- When you need to copy objects while keeping code independent of their concrete classes
- When subclasses differ only in their initialization, and prototypes can reduce subclass count
- When you need to clone pre-generated prototypes to avoid repeated initialization

### 5. Singleton

**Intent**: Ensure a class has only one instance and provide a global access point to it.

**Drawbacks**: Violates SRP (solves two problems at once); masks poor design; requires special handling in multi-threaded environments; hard to unit test.

**Use with caution**! Consider dependency injection as an alternative to Singleton.

---

## Structural Patterns

### 6. Adapter

**Intent**: Allow objects with incompatible interfaces to collaborate.

**When to use**:
- When you want to use a class whose interface is incompatible with the rest of your code
- When you need to reuse several existing subclasses that lack common functionality

**Difference from Decorator**: Adapter changes the interface; Decorator enhances the interface while keeping it the same.

### 7. Bridge

**Intent**: Split a large class or a set of closely related classes into two separate hierarchies — abstraction and implementation — which can be developed independently.

**When to use**:
- When refactoring a monolithic class with multiple variants
- When extending a class across several independent dimensions
- When you need to switch implementations at runtime

**Key idea**: Replace inheritance with composition, separating extension across multiple dimensions.

### 8. Composite

**Intent**: Compose objects into tree structures and work with them as if they were individual objects.

**When to use**:
- When you need to implement tree-like object structures
- When you want client code to treat simple and complex elements uniformly

**Composite vs Decorator**: Composite aggregates child node results; Decorator adds extra responsibilities to the wrapped object.

### 9. Decorator

**Intent**: Attach new behaviors to objects by placing them inside wrapper objects that contain the behaviors.

**When to use**:
- When you need to add functionality to objects dynamically at runtime
- When inheritance is not feasible (e.g., final classes)
- When you need to combine multiple features in a stackable way

**Caution**: Decorator can lead to many small classes; the order of the decorator stack may affect behavior.

### 10. Facade

**Intent**: Provide a simplified, unified interface to a complex subsystem.

**When to use**:
- When you need a straightforward interface to a complex subsystem
- When you want to layer a subsystem

### 11. Flyweight

**Intent**: Efficiently support a large number of fine-grained objects through sharing.

### 12. Proxy

**Intent**: Provide a surrogate or placeholder for another object to control access to it.

**When to use**:
- Lazy initialization (virtual proxy)
- Access control (protection proxy)
- Local execution of a remote service (remote proxy)
- Logging requests (logging proxy)
- Caching request results (caching proxy)

---

## Behavioral Patterns

### 13. Chain of Responsibility

**Intent**: Pass requests along a chain of handlers, where each handler decides either to process the request or pass it to the next handler.

**When to use**:
- When multiple objects can handle a request, and the handler is determined at runtime
- When you need to process handlers in a specific order
- When the set of handlers needs to be dynamic

### 14. Command

**Intent**: Turn a request into a standalone object that contains all the information about the request.

**When to use**:
- When you need to parameterize objects with operations
- When you need to queue, log, or support undo for operations
- When you need transactional behavior

**Command vs Strategy**: Command turns an operation into an object (focuses on *what* to do); Strategy describes different ways to accomplish something (focuses on *how* to do it).

### 15. Iterator

**Intent**: Traverse elements of a collection without exposing its underlying representation.

### 16. Mediator

**Intent**: Reduce chaotic dependencies between objects by restricting direct interactions, forcing them to collaborate through a mediator object.

### 17. Memento

**Intent**: Save and restore an object's previous state without exposing its implementation details.

### 18. Observer

**Intent**: Define a subscription mechanism to notify multiple objects about events that happen to the object they're observing.

### 19. State

**Intent**: Allow an object to alter its behavior when its internal state changes, appearing as if it changed its class.

**When to use**:
- When an object's behavior depends on its current state
- When state-specific code changes frequently
- When many conditional statements control state-dependent behavior

**State vs Strategy**: In State, concrete states may depend on each other and can self-transition; Strategies are completely independent.

### 20. Strategy

**Intent**: Define a family of algorithms, put each of them into a separate class, and make their objects interchangeable.

**When to use**:
- When you need to switch between different algorithms at runtime
- When many related classes differ only in their behavior
- When you want to isolate algorithm implementation from usage

**Benefits**: OCP-compliant (new strategies don't require changing the context); runtime behavior switching; isolates algorithm details.

### 21. Template Method

**Intent**: Define the skeleton of an algorithm in a base class, letting subclasses override specific steps without changing the algorithm's structure.

**Template Method vs Strategy**: Template Method uses inheritance (static); Strategy uses composition (dynamic, switchable at runtime).

### 22. Visitor

**Intent**: Separate algorithms from the objects they operate on.

**When to use**:
- When you need to perform operations on all elements of a complex object structure
- When you want to clean up auxiliary business logic
- When a behavior only makes sense for some classes in the hierarchy

---

## Pattern Relationship Quick Reference

| Relationship | Patterns Involved |
|-------------|-------------------|
| Based on composition (delegation) | Bridge, State, Strategy, Adapter |
| Similar structure | Composite, Decorator |
| Easily confused | Factory Method vs Abstract Factory vs Builder / Strategy vs State vs Command / Adapter vs Decorator vs Proxy |
| Often used together | Abstract Factory + Factory Method / Composite + Decorator / Chain of Responsibility + Composite / Visitor + Composite |
| Can be implemented with Singleton | Abstract Factory, Builder, Prototype, Facade |
