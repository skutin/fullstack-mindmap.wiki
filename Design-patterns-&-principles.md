
**DRY**: Don’t repeat yourself.
**KISS**: Keep it simple, stupid.
**YAGNI**: You aren't gonna need it.

#### SOLID
- **Single responsibility (SRP)**: every class should have only one responsibility.
- **Open–closed (OCP)**: entities should be open for extension, but closed for modification.
- **Liskov substitution (LSP)**: functions that use pointers or references to base classes must be able to use objects of derived classes without knowing it.
- **Interface segregation (ISP)**: Many client-specific interfaces are better than one general-purpose interface.
- **Dependency inversion (DIP)**: Depend upon abstractions, not concretions.

> RU:
- **Принцип единственной ответственности**: Для каждого класса должно быть определено единственное назначение. Все ресурсы, необходимые для его осуществления, должны быть инкапсулированы в этот класс и подчинены только этой задаче.
- **Принцип открытости/закрытости**: Программные сущности должны быть открыты для расширения, но закрыты для модификации. Другими словами, новая функциональность вводится путем добавления нового кода, а не изменением старого.
- **Принцип подстановки Лисков**: Необходимо, чтобы подклассы могли бы служить заменой для своих суперклассов. Наследующий класс должен дополнять, а не замещать поведение базового класса. При использовании разных объектов-потомков их поведение не должно противоречить базовому классу, чтобы их можно было использовать таким же образом, как базовый класс (ничего не зная про классы-наследники).
- **Принцип разделения интерфейса**: Интерфейсы должны быть как можно более специфичны, чтобы не создавать избыточных методов. Клиенты не должны зависеть от интерфейсов, которые они не используют.
- **Принцип инверсии зависимостей**: Объектом зависимости должна быть абстракция, а не что-то конкретное. Должна быть возможность заменить реализацию зависимости без модификации зависящего функционала.

### Object-Oriented Programming

Languages that support object-oriented programming (OOP) typically use inheritance for code reuse and extensibility in the form of either classes or prototypes.

In **class-based languages** the classes are defined beforehand and the objects are instantiated based on the classes. If two objects apple and orange are instantiated from the class Fruit, they are inherently fruits and it is guaranteed that you may handle them in the same way; e.g. a programmer can expect the existence of the same attributes such as color or sugar_content or is_ripe.

In **prototype-based languages** the objects are the primary entities. No classes even exist. The prototype of an object is just another object to which the object is linked.

#### Basic terms
**Class** – the definitions for the data format and available procedures for a given type of object, i.e. template for objects.
**Object** – data structure, has state (data) and behavior (code). I.e. entity or instance of class.
**Method** – procedure, or function of class or object.
**Property** – i.e. variable, field, member, attribute.

**Dynamic dispatch** is the process of selecting which implementation of a polymorphic operation (method or function) to call at run time. It is commonly employed in, and considered a prime characteristic of, object-oriented programming (OOP) languages and systems.

**Static dispatch** is a form of polymorphism fully resolved during compile time. It is a form of method dispatch, which describes how a language or environment will select which implementation of a method or function to use.

**Dynamic dispatch** contrasts with **static dispatch**, in which the implementation of a polymorphic operation is selected at compile time. The purpose of dynamic dispatch is to defer the selection of an appropriate implementation until the run time type of a parameter (or multiple parameters) is known.

**Dynamic dispatch** is different from **late binding** (also known as **dynamic binding**). Name binding associates a name with an operation. A polymorphic operation has several implementations, all associated with the same name. Bindings can be made at compile time or (with late binding) at run time. With dynamic dispatch, one particular implementation of an operation is chosen at run time. While dynamic dispatch does not imply late binding, late binding does imply dynamic dispatch, since the implementation of a late-bound operation is not known until run time.

#### Basic principles of OOP
- **Abstraction**: focus on the object properties relevant for current task, remove unnecessary details.
- **Encapsulation**: hiding of internal data and implementation details of the component from other application components (`public`, `protected`, `private`).
- **Polymorphism**: allows to call an overridden method via a variable of a parent class and thus provoke a behavior which would correspond to the real subclass, to which this variable refers.
- **Inheritance**: hierarchical relationship between two objects (`extends`, `implements`).

> RU:
- **Абстрация**: набор значимых характеристик сущности, достаточный для её описания в рамках задачи, но и не избыточный.
- **Инкапсуляция**: закрытость объектов от прямых изменений извне, только с помощью интерфейса.
- **Полиморфизм**: возможность использовать объекты с одинаковым интерфейсом без информации о типе и внутренней структуре объекта.
- **Наследование**: возможность расширять функциональность классов-родителей с помощью классов-потомков.

## Design patterns

#### Gang of Four patterns
- **Creational**
	- Singleton
	- Abstract factory
	- Builder
	- Prototype
- **Structural**
	- Adapter
	- Bridge
	- Composite
	- Decorator
	- Facade
	- Proxy
- **Behavioral**
	- Chain of responsibility
	- Iterator
	- Mediator
	- Observer
	- State

#### Concurrency patterns
- Active Object
- Binding properties
- Join
- Lock
- Event-based asynchronous
- Thread pool
- Monitor
- Reactor
- Scheduler

#### Architectural patterns
- MVC
- MVP
- MVVM
- ADR
- Front controller
- Active record
- Data access object
- Data transfer object
- Interceptor

#### Other patterns
- Dependency injection
- Lazy loading
- Mock object
- Null object
- Object pool
