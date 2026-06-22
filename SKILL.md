---
name: design-patterns
description: "This skill should be used when the user asks to analyze, review, or refactor code for design patterns, code quality, or SOLID principles. Triggers include requests like 'analyze this code for design patterns', 'does this violate OCP/SRP', 'refactor using design patterns', 'which design pattern should I use', 'is this code redundant', 'how to decouple this', or any mention of specific patterns like Factory, Strategy, Observer, Singleton, Builder, Adapter, etc. when the context is about code refactoring or architecture improvement."
---

# Design Patterns Analysis & Refactoring Skill

## Overview

This skill provides code review and refactoring capabilities based on the GoF 23 design patterns and SOLID principles. When a user provides code and asks whether it's redundant, whether it violates design principles, or how to refactor it using design patterns, follow the systematic analysis flow below.

## Analysis Flow

Follow these four steps:

### Step 1: Code Smell Detection

Quickly scan the code to identify these typical code smells:

1. **Excessive if-else / switch branches** → Violates OCP, consider Strategy/Factory patterns
2. **Large class (>300 lines)** → May violate SRP
3. **Too many constructor parameters (>4)** → Needs Builder pattern
4. **Directly instantiating concrete classes (new)** → Violates DIP, needs DI/Factory
5. **Subclass behavior inconsistent with parent** → Violates LSP
6. **Large interfaces with empty implementations** → Violates ISP
7. **Duplicated code** → Extract common logic, consider Template Method pattern
8. **Tight coupling** (changing one thing affects many) → Introduce abstraction layer (Bridge/Adapter/Mediator)
9. **Global state / Singleton abuse** → Consider dependency injection instead

### Step 2: SOLID Principles Review

Check against each principle (see `references/solid_principles.md` for details):

- **SRP**: Does each class have only one reason to change?
- **OCP**: Do new features require modifying existing code?
- **LSP**: Can subclasses fully replace their parent classes?
- **ISP**: Are interfaces small and focused, without forcing implementations of unused methods?
- **DIP**: Do high-level modules depend on abstractions rather than concrete implementations?

### Step 3: Design Pattern Matching

Match the identified problem to the most suitable design pattern (see `references/patterns_catalog.md` for details):

| Problem Scenario | Recommended Pattern |
|------------------|-------------------|
| Creating different objects based on conditions | Factory Method / Abstract Factory |
| Too many constructor parameters | Builder |
| Need to copy objects without depending on concrete classes | Prototype |
| Incompatible interfaces, need to integrate legacy systems | Adapter |
| Class explosion from multi-dimensional extensions | Bridge |
| Tree structure / part-whole hierarchy | Composite |
| Dynamically adding behavior to objects | Decorator |
| Providing a simple interface to a complex subsystem | Facade |
| Switching algorithms/behavior at runtime | Strategy |
| Object behavior determined by state, many conditionals | State |
| One-to-many notification / event mechanism | Observer |
| Request needs to be handled by multiple objects | Chain of Responsibility |
| Need undo/queue/log operations | Command |
| Traversing complex collections without exposing internals | Iterator |
| Reducing direct dependencies between objects | Mediator |
| Adding new operations without modifying classes | Visitor |
| Controlling access to objects | Proxy |
| Defining algorithm skeleton with overridable steps | Template Method |

### Step 4: Refactoring Suggestion Output

For each issue, output in the following format:

```
【Issue】Brief description of the code smell or principle violation
【Violated Principle】OCP / SRP / DIP / LSP / ISP
【Recommended Pattern】Specific pattern name
【Refactoring Plan】How to refactor (key class structure + pseudocode)
【Comparison】Why this pattern is more suitable than alternatives (if competing patterns exist, explain trade-offs)
```

## Common Pattern Comparison Guide

### Factory Method vs Abstract Factory vs Builder
- **Factory Method**: Creates a single object, subclasses decide the type → Suitable for "one product with multiple variants"
- **Abstract Factory**: Creates families of related products → Suitable for "multiple related products that need consistency"
- **Builder**: Step-by-step construction, many parameters → Suitable for "complex construction with optional steps"

### Strategy vs State
- **Strategy**: Algorithms are independent, client actively switches → Suitable for "different calculation/payment methods"
- **State**: States have transitions, behavior is state-driven → Suitable for "order status flow / player states"

### Adapter vs Decorator vs Proxy
- **Adapter**: Changes the interface (different → same)
- **Decorator**: Enhances functionality (interface unchanged, adds features)
- **Proxy**: Controls access (same interface, adds control logic)

### Template Method vs Strategy
- **Template Method**: Inheritance-based, determined at compile time → Suitable for "fixed algorithm skeleton with extensible steps"
- **Strategy**: Composition-based, switchable at runtime → Suitable for "replaceable algorithms"

## Refactoring Guidelines

1. **Don't over-engineer**: Simple scenarios don't need design patterns. If a constructor can solve the problem, don't introduce a factory.
2. **Prefer composition over inheritance**: In most scenarios, composition (Strategy/Decorator/Bridge) is more flexible than inheritance (Template Method).
3. **Focus on change points**: Identify the parts of the code most likely to change, and isolate changes into separate classes.
4. **Refactor incrementally**: Don't change too much at once — solve one principle violation at a time.
5. **Maintain backward compatibility**: The original behavior should remain unchanged after refactoring.
