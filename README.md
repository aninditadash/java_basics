# Introduction to Java

Java is a high-level, object-oriented programming language used to build web apps, mobile applications, and enterprise software systems. It is platform-independent, which means we can write code once and run it anywhere using the Java Virtual Machine (JVM) (**Write Once, Run Anywhere**). Widely used programming language and platform. A platform is an environment where we can develop and run programs written in any programming language. 

## **Datatypes in Java**

Java is statically typed where variable types are known at compile time, which allows compilers to catch type-related errors early on, potentially preventing runtime crashes and improving code reliability.

**Primitive Data Types:** Stores only single values, have fixed size and are stored in stack memory. Eight primitive data types:

- Integer Types: `byte`: 1 byte (8 bits), `short`: 2 bytes (16 bits), `int`: 4 bytes (32 bits) (default), `long`: 8 bytes (64 bits).
- Floating-Point Types: `float`: 4 bytes (32 bits) - Single-precision, `double`: 8 bytes (64 bits) - Double-precision (default). _Precision refers to the format and amount of space occupied by the relevant type._ Should not be used for precise and accurate calculations. (use BigDecimal)
- Character Type: `char` - single 16-bit Unicode character with the size of 2 bytes (16 bits). Unicode range (0 to 65535).
- Boolean Type: `boolean` - typically 1 byte (actual size can vary depending on JVM). Stores true or false.

**Why Java char size is 2 bytes:** Unlike languages such as C/C++ that use the _ASCII character set_ (7-bit code), Java uses the _Unicode character set to support internationalization_. Unicode requires more than 8 bits to represent a wide range of characters from different languages. As a result, Java uses char size of 2 bytes to represent any Unicode character.

**Overflow and Underflow in Java:** Refers to runtime conditions which occur when result of an arithmetic operation falls outside the permissible boundaries of a primitive data type. Java does not throw exceptions or crash when this happens to primitive numbers since it performs _integer-wraparound_. For Integers, when you exceed the upper limit, the value wraps around to the lowest negative number and vice versa. Floating-point numbers do not wrap around, if value becomes too large (positive or negative), it converts to Infinity or -Infinity and when a number gets too low, it rounds down to 0.0.

**Type casting in Java:** Process of converting a value from one datatype into another. Primitive Casting (for numeric and character types) and Reference/Object Casting (for classes that share an inheritance relationship).

Primitive Type Casting: `byte -> short -> char -> int -> long -> float -> double`. Widening (Implicit casting): Smaller to larger size performed by compiler and no data (int -> double). Narrowing (Explicit casting): Larger to smaller size, done by adding datatype in paranthesis and risk of data loss (double -> int).

Reference (Object) Casting: Allows an object to be an instance of either a parent class (superclass) or a child class (subclass) only if the two classes are connected by inheritance (using `extends` or `implements`). Upcasting (Implicit): Converting a subclass reference to a superclass reference, happens automatically because a child class "is-a" version of the parent. Downcasting (Explicit): Converting a superclass reference back into a subclass reference, done manually. However if the object is not actually an instance of that subclass at runtime, Java throws a `ClassCastException` (always check an object's actual type using the `instanceof` operator before downcasting).

**Assigning a`char` in Java:** Using character literal or integer literal representing a _Unicode_ value - char takes 2 bytes (16-bit UTF encoding), while int takes 4 bytes (32-bit) and we need to typecast int to char. Every character has its own unique code called a Unicode value, which is represented by a numeric value. Here, we convert the numerical value to its equivalent ASCII representation.
- Using a Unicode escape sequence: we can directly specify the Unicode value using a `\u` escape sequence followed by four hexadecimal digits.

```java
char myChar1 = 'A';
char myChar2 = 65; // 65 is the Unicode value for 'A'
char myChar3 = '\u0041'; // \u0041 is the Unicode escape sequence for 'A'
```

In Java, the **`L` (or l) suffix is required when assigning a literal integer value that exceeds the range of an int to a long variable**. When trying to assign an integer literal larger than Integer.MAX_VALUE to a long variable without the L suffix, the compiler will interpret that literal as an int. Since the value exceeds the int range, it will result in a compile-time error because of an integer overflow.

```java
// 2147483647 -> Integer.MAX_VALUE
long longIntegerNum = 2147483648; // Error: The literal 2147483648 of type int is out of range 
long longIntegerNumL = 2147483648L; // Works fine
```

**Wrapper classes in Java:** provides an object representation for each of the eight primitive data types. These classes are part of the `java.lang` package and allow primitive values to be used in object-only contexts like Java Collections/Serialization (which allow only object data) and provide feature of `autoboxing` (primitive to object) - Java compiler automatically converts a primitive type into its corresponding wrapper class object when assigned directly and `unboxing` (object to primitive) - Java compiler automatically extracts the primitive value from a wrapper object when assigned to a primitive variable. These wrapper classes also include helpful methods like `parseInt()`, `compareTo()`, `equals()`, `toString()`, etc.

---

**Non-Primitive (Reference) Data Types:** Unlike primitive types that hold their values in the memory where the variable is allocated, references don’t hold the value of the object they refer to. A reference points to an object by storing the memory address where the object is located, these are stored in stack memory and objects are stored on the heap memory.

**`null` in Java:** `null` is a reserved keyword that denotes a variable or attribute that has a type but doesn't reference any object. Essentially, `null` signifies the absence of an instance/object associated with that variable or field.

**Strings in Java:** String is an object that represents a sequence of characters. Two ways to create a string: using string literal and using new keyword (created using constructor). Strings are immutable meaning their values cannot be changed once they are created, so updating the string does not modify the original one, it creates a new string object instead. Java String Pool — the special memory region where Strings are stored by the JVM.

Due to the immutability of Strings, JVM can optimize the amount of memory allocated for them by storing only one copy of each literal String in the pool - process called _interning_. When we create a String variable literal and assign a value to it, the JVM searches the pool for a String of equal value. If found, Java compiler will return a reference to its memory address, without allocating additional memory. If not found, it'll be added to the pool (interned) and its reference will be returned. However, if we create String via constructor, Java compiler will create new object and store it in the heap space reserved for the JVM. We can manually intern a String in the Java String Pool by calling the `intern()` method on the object we want to intern.

- `==` compares object references, while `String.equals()` compares content of strings.
- `String.equals()` performs exact content matching and `String.equalsIgnoreCase()` for case-insensitive matching. `Object.equals()` for null-safe checks, `String.compareTo()` for alphabetical sorting/lexicographical comparison - compare strings alphabetically based on the Unicode value of each character and return an int.
- `isEmpty()` checks if a string contains no characters at all. It returns true only if the string's length is zero. But if the string contains whitespace characters (spaces, tabs, newlines, etc.), it will return false. `isBlank()` method provides a more comprehensive check for "blankness." It returns true if the string is either empty (has a length of zero) or consists of only whitespace characters.

**Garbage Collection for strings:** Before Java 7, JVM placed Java String Pool in PermGen space, which has fixed size and it can't be expanded at runtime and is not eligible for garbage collection. Risk of interning Strings in the PermGen (instead of the Heap) is that we can get an _OutOfMemory_ error from the JVM if we intern too many Strings. From Java 7 onwards, Java String Pool is stored in the Heap space, which is garbage collected by JVM resulting in reduced risk of _OutOfMemory_ error because unreferenced Strings will be removed from the pool, thereby releasing memory. 

**Java 8 Changes (Strings):** Java 8 introduced a JVM parameter for reducing unnecessary use of memory by creating too many instances of the same String which optimizes heap memory by removing duplicate String values to a global single char[] array. Enable it `-XX:+UseStringDeduplication`.

**Java 9 Strings:** Until Java 8, Strings were internally represented as an array of characters – `char[]`, encoded in UTF-16, so that every character uses two bytes of memory. With Java 9 a new representation is provided, called _Compact Strings_ which will choose appropriate encoding between `char[]` and `byte[]` depending on the stored content. Since the new String representation will use the UTF-16 encoding only when necessary, amount of heap memory will be significantly lower, which in turn causes less Garbage Collector overhead on the JVM.

**Advantages of String immutability:** Strings are frequently used to store sensitive data like passwords, usernames, and file paths, so immutability ensures that once these values are set, they cannot be accidentally or maliciously altered by other parts of the program, enhancing security. In a multi-threaded environment, mutable objects can lead to race conditions and data corruption if multiple threads try to modify them concurrently without proper synchronization. Since String objects are immutable, they are inherently thread-safe and can be shared across threads without requiring explicit synchronization mechanisms. When a thread tries to "update" the value of a string, the thread does not actually modify the original object; instead, it creates an entirely new String object in memory, and other threads looking at it will see no change at all. 

**Mutable String alternatives:** `StringBuilder` and `StringBuffer`.
- `StringBuilder` used for single-threaded tasks. Since its methods are not synchronized, it is faster than `StringBuffer`. Use cases: whenever object is confined to one thread: local variables in a method, building strings in loops, constructing SQL/JSON/CSV text, and string manipulation like reversing.
- `StringBuffer` is safe for multi-threaded applications because its methods are synchronized. Use cases: when multiple threads modify the same instance, such as a shared in-memory log or a message accumulator written to by several worker threads.

## **OOP(Object Oriented Programming) in Java**

Object-Oriented Programming (OOPs) is a programming approach that organizes code into classes and objects and makes it more structured and easy to manage. The core idea of OOPs is to bind data and the functions that operate on it, preventing unauthorized access from other parts of the code. A class is a blueprint that defines properties and behaviors of an entity, while an object is an instance of that class representing the real-world entity. In Java, the `Object` class (`java.lang.Object`), is the root of the entire class hierarchy . 

**Instance Variables:** non-static and are declared in a class outside of any method, constructor, or block. Scope is throughout the class except static contexts. Its lifetime lasts as long as the object stays in memory - these variables are created when the object is created and destroyed when the object is destroyed. Default value is assigned when not initialized (e.g. String/Wrapper classes - null, float - 0.0f, etc). Can be initialised through constructors/instance blocks.

**Static Variables:** class variables declared using static keyword and only one copy of static variable is available for a class. Its lifetime is same as that of the class, its scope is restricted by the access modifier used. When accessing a static variable through an object, compiler will show a warning message, but will replace the object name with the class name automatically. Static variables cannot be declared locally inside an instance method. Static blocks can be used to initialize static variables. Default value is assigned when not initialized.

Static variables and static and instance methods are stored in `Method Area`/`Class Area` where as objects are stored in the heap memory. This part of JVM memory is shared across all threads. When a Java program is executed, JVM loads the class into memory and static variables of this class are initialized in the Method area. These variables remain in memory until the program terminates.

**Static/Non-static Methods:** are commonly used for utility functions that perform a specific operation, also can be used for Factory methods that create instances of a class, or methods that perform a global operation that affect all instances of a class. _How to access instance variables/methods from a static method:_ create an instance of the class and call the method/access the variable through the instance. Instance methods can however access the static variables/methods directly without any issues.

**Valid combinations of the instance, class methods, and variables:**

- instance methods can directly access both instance methods and instance variables.
- instance methods can also access static variables and static methods directly.
- static methods can access all static variables and other static methods.
- static methods can't access instance variables and instance methods directly. They need some object reference to do so.

**Scope vs Lifetime:** scope defines where in the code a variable can be accessed, while lifetime defines how long that variable exists in memory during program execution. 

**Method Signature and Method Overloading:** In Java, a method signature is uniquely defined by the method's name and its parameter list (specifically the number, data types, and exact order of the parameters). Return Type, access modifiers, parameter names and thrown exceptions are not part of the method signature. Java compiler enforces that every method within a class must have a unique method signature - this forms the basis for `Method Overloading` - creating multiple methods with the same name but different parameters.

- **Compile-time vs. Runtime:** Overloading is 100% static (compile-time) using declared types.
- **Three-Phase Resolution:** Strict (widening) → Loose (boxing) → Varargs.
- **Specificity Rule:** Subtypes beat supertypes; sibling types cause ambiguity errors.
- **Bytecode Erasure:** Generic parameters erase to raw types, causing signature collisions at the JVM level.

**Type Promotion in Method Overloading:** Method overloading provides type promotion, which is widening primitive conversion. One given type is implicitly promoted to another one when there's no matching between the types of the arguments passed to the overloaded method and a specific method implementation. type promotion rules that apply for method overloading:

- byte can be promoted to short, int, long, float, or double
- short can be promoted to int, long, float, or double
- char can be promoted to int, long, float, or double
- int can be promoted to long, float, or double
- long can be promoted to float or double
- float can be promoted to double

```java
void display(int a)          // Signature: display(int)
void display(String b)       // Signature: display(String) -> Valid (different type)
void display(int a, float b) // Signature: display(int, float) -> Valid (different count)
void display(float b, int a) // Signature: display(float, int) -> Valid (different order)
```

- **The null Literal & Most Specific Type Resolution:** Passing null to overloaded methods with unrelated or sibling reference types results in compile-time error. For below example, compiler looks for the most specific `process()` method to be invoked. Since, `Integer` and `String` are both subtypes of `Object` but are not subtypes of each other, then the compiler cannot choose a winner and hence gives error. Now, if we remove the `Integer` method, then `process()` will call the string representation.

```java
public class NullTrap {
    static void process(Object o) { System.out.println("Object"); }
    static void process(String s) { System.out.println("String"); }
    static void process(Integer i) { System.out.println("Integer"); }

    public static void main(String[] args) {
        process(null); // What happens?
    }
}
```

- **Widening vs. Autoboxing vs. Varargs (The 3-Phase Rule):** Calling an overloaded method with a primitive literal when exact matches do not exist. Below example prints Widening. To preserve backward compatibility, compiler resolves overloaded methods in three strict phases: Phase 1 (Strict Invocation): Widening primitive conversions (int → long), without boxing or unboxing. Phase 2 (Loose Invocation): Autoboxing/unboxing (int → Integer), followed by widening reference conversions (Integer → Number → Object). Phase 3 (Variable Arity): Varargs (int...).

```java
public class PrecedenceTrap {
    static void handle(Integer i) { System.out.println("Autoboxing"); }
    static void handle(long l)    { System.out.println("Widening"); }
    static void handle(int... v)  { System.out.println("Varargs"); }

    public static void main(String[] args) {
        handle(5); // Output?
   }
}
```
- However, for above example, compile-time error will come if `static void handle(Long l)` is the sole method available for `handle(5)`: compiler tries all three resolution phases on `handle(Long)` and fails every single one: Phase 1 (Widening only): fails because Long is a reference type, not a primitive. Phase 2 (Boxing + Reference Widening): Boxes 5 (int) into Integer. It then tries to widen Integer to Long, which fails because Integer and Long are sibling classes under Number (not parent-child). Phase 3 (Varargs): Fails because Long is not a varargs parameter.

- **Type Erasure Collisions in Generics:** Overloading methods that differ only by generic type arguments. Result is compile-time error (both methods have same erasure). After type erasure, both methods have the exact same bytecode descriptor. Even though the source code signatures look distinct, the JVM cannot differentiate them at runtime.

```java
public class ErasureTrap {
    public void sort(List<String> list) { }
    public void sort(List<Integer> list) { } // Compile error?
}
```

- **Primitive char Widening vs. Byte/Short:** Passing a char literal to overloaded numeric methods. Prints `int`. `char` is an unsigned 16-bit integer (0 to 65,535), whereas `short` is a signed 16-bit integer (-32,768 to 32,767). Because `short` cannot represent all `char` values, `char` does not widen to `short` — it widens directly to `int`. Now, `byte` is misleading here and has no purpose.

```java
public class CharTrap {
    static void test(byte b)  { System.out.println("byte"); }
    static void test(short s) { System.out.println("short"); }
    static void test(int i)   { System.out.println("int"); }

    public static void main(String[] args) {
        test('a'); // Output?
    }
}
```

**`main` method in Java:** `main()` has `public` and `static` modifiers and acts as the entry point of the application. `public` modifier facilitates access to this method to the JVM. Creating and managing objects is one of JVM's primary functions. Declaring it as `static` lets JVM invoke it directly using `ClassName.main()` without needing to instantiate the class first.

---

**Components of Java classes and objects:**  _Access Modifiers_ are used to control the visibility of the variables, methods and classes within a class or package. A class can only _extend/inherit_ another class using `extends` keyword. A class can _implement_ a list of interfaces using `implements` keyword. _Fields_ are variables defined within a class that hold the data/object state. _Constructor_ is a special method in a class with name same as class name and is automatically invoked by JVM when an object is created. _Objects_ are instances of a class that have their state represented by attributes, behaviour represented by the methods and identity represented by its name which enables it to interact with other objects. We can't create objects of an abstract class or an interface. 

`new keyword is responsible for allocating memory for the new object through a constructor. A constructor is typically used to initialize instance variables representing the main properties of the created object. A class can have many constructors, as long as their parameters lists are different (overload). Every constructor that doesn;t call another constructor in the same class has a call to its parent constructor, whether it was written explicitly or inserted by the compiler through `super()`. An initializer is a block of code that has no associated name or data type and is placed outside of any method, constructor, or another block of code. Java offers two types of initializers, static and instance initializers.

If a class is marked `public`, we can use it in any package. Also, if the constructor is `public`, we can create an object from this class inside any other object. The fields are generally marked private, which means they're not accessible from the object directly, but we provide access to them through getters and setters. Fields can also be initialized using constructors during object creation.

**Constructors in Java:** They help in object creation and are invoked by JVM when an object is created. Purpose is to initialize the object's state by assigning values to the declared properties. Access level of the default constructor (generated by Java Compiler) will be same as the access level of the class and if we don't explicitly provide any constructor, compiler will add a default, no-argument constructor. A constructor in Java can not be abstract, final, static, or Synchronized. Access modifiers can be used in constructor declaration to control its access. Types of constructors: 
_Default Constructor:_ automatically created by Java compiler if no other constructor is defined, its not created if a parameterised/no-arg constructor is defined. _Parameterized Constructor:_ A constructor with parameters. _Copy Constructor:_ used to create objects in other ways e.g., create a new object from an existing one, so we can pass another object to this constructor which will copy the data from the passed object to the newly created object.

**Constructor Chaining and Overloading:** `this` keyword is used in constructor chaining where we invoke one constructor from another. We must follow 3 rules when calling one constructor from another: the call to another constructor must be the first line in the constructor, a constructor cannot call itself, same constructor cannot be called more than once. To chain a superclass constructor we have to use `super` instead of `this`. `this` or `super` expression should always be the first statement.

**What if constructor is private:** Making a constructor private restricts other classes from directly instantiating the class using the `new` keyword - trying to do so causes a compile-time error. Methods and nested classes inside the same class can still call the private constructor freely. Code outside the class can't use `new ClassName()` to create objects directly. Class itself decides when and how instances are made, such as through a public static factory or getter method. Inheritance is prevented - because subclass constructors must implicitly or explicitly call a super() constructor, a class with only private constructors cannot be extended. Common use cases: Singleton Pattern - ensures only one instance of a class exists throughout the application, accessed via a public static method like `getInstance()`, Builder Pattern - construct complex objects step-by-step through an inner Builder class rather than passing dozens of parameters directly, Utility Classes and Static Factory Methods.

```java
public class DatabaseConnection {
    private static DatabaseConnection instance;

    // Private constructor prevents external instantiation
    private DatabaseConnection() {}

    // Controlled access point
    public static DatabaseConnection getInstance() {
        if (instance == null) {
            instance = new DatabaseConnection();
        }
        return instance;
    }
}
```

**Instance Initialization Block (IIB):** nameless code block to run instance setup code every time an object is created, before the constructor body executes. Primary purpose is to intialize instance variables of an object. Multiple initialisation blocks executed in order as defined in the class definition. Cannot have a return statement.

**Static Initialization Block:** nameless code block associated with a class rather than with instances and executed when the class is loaded by JVM for the first time (executed only once). Primary purpose is to intialize static variables of a class. Defined as a nameless block with static { ... } keyword. Useful when we need to perform one-time intialization for static variables or when the initialization logic is complex and cannot be accomodated within a single line. Multiple static blocks executed in order as defined in the class definition. The java command tries to load the definition of class before it executes `main()`, at this time when class is initialized, its static initializer will be executed, hence static initializer code is executed before `main()` is called. 

**Order of Initialization:** static variables and static initializers in order -> instance variables and instance initializers in order -> constructors.

**Other Methods for Creating Objects:** Other than the `new` keyword for creating objects, we have reflection, cloning, and serialization. Reflection is a mechanism we can use to inspect classes, fields, and methods at run-time. Cloning is a way to create an exact copy of an object.

**Anonymous Objects in Java:** are objects that are instantiated without storing their reference in a variable. They are used for one-time operations (e.g., method calls) and are discarded immediately after use. Since there is no reference variable, we cannot reuse the object. Saves memory for short-lived tasks. Common in event handling (e.g., button clicks).

**Access Modifiers:** are used to enforce the level of accessibility or visibility of the variables, classes, and methods within a class or package. Types: `public` - accessible from anywhere, inside any class or package. `private` - accessible inside class where it is declared. `protected` - accessible by classes in package and subclasses inside or outside the package. `default` - this modifier is not defined explicitly (), accessible within the same package but not outside the package (also called package-private).

| Modifier | Same Class | Same Package | Subclass (Different Package) | Other Classes (Different Package) |
| :--- | :---: | :---: | :---: | :---: |
| **`private`** | Yes | No | No | No |
| **`default`** *(no keyword)* | Yes | Yes | No | No |
| **`protected`** | Yes | Yes | Yes | No |
| **`public`** | Yes | Yes | Yes | Yes |

**POJOs:** Plain Old Java Object - simple, lightweight Java class that is not bound by any special restrictions or tied to external frameworks. Includes private fields with getters and setters, a default no-argument constructor alongside an optional parameterized constructor and often overrides `toString()`, `equals()`, and `hashCode()`. Common Uses: DTOs (Data Transfer Objects) - passing structured data cleanly between different layers of an application or over APIs, Database Entities - mapping database rows to Java objects when working with persistence tools like Hibernate or JPA, Easy Testing - because they lack external dependencies, POJOs are lightweight and straightforward to instantiate and unit test.

**JavaBean:** special type of POJO that follows specific conventions. All JavaBeans are POJOs, but not all POJOs are JavaBeans. Rules for a JavaBean: must implement Serializable interface, must have no-argument constructor, all fields must be private and each property should have corresponding getter and setter methods. These fields must be accessed only through these methods (not directly). This design provides encapsulation and controlled access to object properties. _POJO vs. JavaBean:_ While the terms are often used interchangeably, a JavaBean is a stricter subset of a POJO. Every JavaBean is a POJO, but not every POJO is a JavaBean.

**Packages in Java:** In Java, packages are used to organise classes into `namespaces`. A package is a collection of related classes, interfaces, annotations and enums grouped together into logical units, making it easier to manage and maintain code. This also provides encapsulation - hiding implementation details from other parts of the code. They provide a way to avoid naming conflicts between classes, interfaces, etc. by giving them unique names within a package.

**Final Keyword in Java:** final keyword applied to a field means that the field's value can no longer be changed after initialization. Used to define constants in Java. Constants must be initialized either when they’re declared or in a constructor.

**Static import in Java:** allows us to access public static fields and methods of a class directly without qualifying them with the class name. `import static packageName.ClassName.staticMember;` or `import static packageName.ClassName.*;`. Uses: if we frequently rely on constants or utility helpers from a single class. However, overusing static imports — especially with wildcards (.*) — makes it hard to tell which class a method or variable originally belongs to.

```java
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;

public class CircleCalc {
    public static void main(String[] args) {
        // Used directly without 'Math.' prefix
        double root = sqrt(16);
        double area = PI * root * root;
        System.out.println(area);
    }
}
```

---

### **Encapsulation and Abstraction**

**Encapsulation:** is a mechanism that packs data and methods into a single unit. Hides the internal details of an object or system and exposes only the necessary information to the outside world. Focuses on protecting the internal state and behavior of an object or system. In Hava, we achieve encapsulation using access modifiers, getters, and setters. They determine the level of access to a class, method, or variable.

**Abstraction:** means only the essential details are displayed to the user and hiding the complex implementation details. Common form of abstraction in OOP is data abstraction where a set of abstract operations fully define the behavior of an abstract data object. We achieve data abstraction using abstract classes and interfaces. _Difference:_ encapsulation is about hiding information, while abstraction is about hiding implementation.

**Abstract Class:** An abstract class is a class we can't instantiate. We use abstraction to provide a common interface for related classes. Abstract classes can have both abstract and non-abstract methods. Abstract methods are those without an implementation. We implement them in the classes inheriting the abstract base class. A subclass derived from an abstract class must either implement all the base class’s abstract methods or be abstract itself.

- Declared with an `abstract` keyword.
- An abstract class may not have any abstract methods.
- Abstract classes can also have final methods (methods that cannot be overridden).
- An abstract method in an abstract class can not be declared as final, as it will yield a compiler error: "Illegal combination of modifiers: abstract and final" (it cant be final because the child class needs to provide implementation for the abstract method).
- We can define static methods in an abstract class that can be called independently without an object, so an abstract class can have a `main` method.

**Interface:** An interface is a collection of abstract methods and constants. They define a set of functionalities that a class must implement. So, an interface is like a contract a class agrees to fulfill so that other classes know how to use it and communicate with it. A class that implements an interface must implement all its methods. They are used to achieve abstraction, polymorphism and multiple inheritances. In an interface, we're allowed to use: constants variables, abstract methods, static methods and default methods.

- Interfaces can't be instantiated directly.
- An interface can be empty, with no methods or variables in it.
- We can't use the final word in the interface definition, as it will result in a compiler error.
- All interface declarations should have the `public` or `default `access modifier; the `abstract` modifier will be added automatically by the compiler.
- An interface method can't be `protected` or `final`.
- Java 8 introduced `default` methods in interfaces where we can provide a method implementation within the interface itself.
- Java 9 introduced the possibility to define `private` methods in interfaces and they must have a method body (implementation).
- Interface variables are public, static, and final by definition; we're not allowed to change their visibility.
- Private methods are primarily used to share common code between multiple default or static methods within the interface, preventing code duplication.
- Interfaces can also have private static methods, which can be called from other static methods or default methods within the interface.
- Java 8 also introduced `static` methods in interfaces, that can be called independently without an object. These methods are not inherited.
- An interface can inherit another by the use of keyword `extends`. When a class implements an interface that inherits another interface, it must provide an implementation for all methods required by the interface inheritance chain.

**Why default methods added in interfaces:** Default methods were introduced in Java 8 to address the challenge of evolving interfaces without breaking existing code that implements those interfaces. Prior to Java 8, if a new abstract method was added to an interface, all classes that implemented that interface were required to provide an implementation for the new method. This could lead to significant refactoring, especially in large codebases with many implementing classes. Default methods allow new methods to be added to an interface with a default implementation, meaning that existing implementing classes do not need to be modified unless they specifically want to override the default behavior.

---

### **Inheritance**

Inheritance is an important pillar of OOP - enables us to reuse existing code or extend an existing type. In Java, a class can inherit another class and multiple interfaces, while an interface can inherit other interfaces. We achieve inheritance by using `extends` keyword. Classes in Java support single inheritance. In the absence of an `extends` keyword, a class implicitly inherits class `java.lang.Object`. A subclass class inherits the non-static protected and public members from the superclass class. The members with default (package-private) access are inherited if the two classes are in the same package. private and static members of a class are not inherited. An interface inherits other interfaces by using the keyword `extends`. Classes use the keyword `implements` to inherit an interface.

**Types of Inheritance:** Single inheritance - a subclass inherits from one superclass (A → B). Multilevel inheritance - a class inherits from a subclass, forming a chain (A → B → C). Hierarchical inheritance - multiple subclasses inherit from a single superclass (A → B and A → C). Multiple inheritance - a subclass inherits from multiple parent classes (A, B → C). Hybrid inheritance - a mix of two or more inheritance types - supported in Java by combining class inheritance (`extends`) with multiple interfaces (`implements`). All other inheritance types are supported except multiple inheritance.

**Why Java does not support Multiple Inheritance and how to avoid Multiple Inheritance in Java:** Java does not support multiple inheritance with classes primarily to keep the language simple and avoid the ambiguity of the "Diamond Problem". The diamond problem is the classic issue that can arise with multiple inheritance. It occurs when the class inherits from the two classes that have a common ancestor (A → B,C and B,C → D). This situation forms the diamond-shaped inheritance hierarchy. It can lead to ambiguity in the method resolution. _How Java Solves This Instead:_ we have flexibility of multiple inheritance through:

- Interfaces: In Java, interfaces are used to define the contract for the set of behaviors without implementing them. Classes can implement multiple interfaces and it can allow them to inherit method signatures from multiple sources. Even with default methods (Java 8), Java forces the developer to explicitly override any conflicting method, eliminating guesswork.
- Composition: Instead of inheriting behavior from multiple classes (`is-a` relationship), we can utilize composition where the objects are composed of the other objects (`has-a` relationship) to achieve the code reuse without the complexities of the inheritance. This can promote better encapsulation and flexibility of the code.

**Issues With Multiple Inheritance (w.r.t Interfaces):** In Java, although classes can inherit only one class, they can implement multiple interfaces (Java supports multiple inheritance through interfaces). Until Java 7, interfaces could only define abstract methods - methods without any implementation. So if a class implemented multiple interfaces with the same method signature, it would implement this method once. Java 8 added default methods. This means that if a class implements multiple interfaces, which define defaults methods with the same signature, the child class would inherit separate implementations. This is not allowed, i.e. Java disallows inheritance of multiple implementations of the same methods, defined in separate interfaces. For below example, the code won't compile. To implement both interfaces, override the repair() method. If the interfaces define variables with the same name, access the variable name using the interface name.

```java
public interface Floatable {
	int duration = 10;
    default void repair() {
    	System.out.println("Repairing Floatable object");	
    }
}

public interface Flyable {
	int duration = 20;
    default void repair() {
    	System.out.println("Repairing Flyable object");	
    }
}

public class ArmoredCar extends Car implements Floatable, Flyable {
    // this won't compile
}
```

```java
public class ArmoredCar extends Car implements Floatable, Flyable {
    public void aMethod() {
    	System.out.println(duration); // won't compile
    	System.out.println(Floatable.duration); // outputs 10
    	System.out.println(Flyable.duration); // outputs 20
    }
}
```

**Tricky questions around Multiple Inheritance using interfaces** 

Two interfaces `A` and `B` and a interface `C` extends both and we have 3 scenarios:
	- `A` and `B` both define `abstract` method `m1()`, which method will `C` inherit: Override the conflicting abstract methods with same abstract method or ignore it.
	- `A` defines `abstract` method `m1()` and `B` defines `default` method `m1()`, which method will `C` inherit: Override the conflicting method with a default method and provide a new implementation or we can also call the `B`'s default method using `B.super.m1()`.
	- Both interfaces `A` and `B` define `default` methods `m1()`, which method will `C` inherit: Override the conflicting method with a default method with new implementation or call one of the methods of the superinterfaces.

One class `A` and interface `B` and a class `C` extends `A` and implements `B`. class `A` defines the concrete method `m1()` and interface `B` defines default method `m1()`, which method will `C` inherit: If a class inherits or declares a method, the methods with the same signature in the superinterfaces will be ignored.

**Accessing superclass and subclass members:** If both superclass and subclass define a variable or method with the same name (instance variables), we can access it by prefixing the variable or method with the keywords `this` or `super` - `this` refers to the instance in which it's used and `super` refers to the parent class instance. In case of static variables and methods with the same name - we cant access a static member from the base class in the derived class using `super`, because static members belong to a class and not to instances. We can access it using the parent class name.

```java
public class ArmoredCar extends Car {
    private String model;
    public String getAValue() {
    	return super.model;   // returns value of model defined in base class Car
    	// return this.model;   // will return value of model defined in ArmoredCar
    	// return model;   // will return value of model defined in ArmoredCar
    }
}
```

```java
public class Car {
    public static String msg() {
        return "Car";
    }
}
public class ArmoredCar extends Car {
    public static String msg() {
        return super.msg(); // this won't compile - use return Car.msg();
    }
}
```

**Object Type Casting and `instanceof` Pattern Matching (Java 16+):** the process of converting an object reference of one type into another type within an inheritance hierarchy. Note that casting does not change the underlying object in memory; it only changes the type of the reference variable pointing to it. Two types of object casting: 

- Upcasting: converts a subclass (child) reference to a superclass (parent) reference. Java handles this implicitly without needing parentheses because a subclass _is-a_ type of its superclass. No access to methods specific to the child class; only methods defined in the parent class are accessible.
- Downcasting: converts a superclass (parent) reference back to a subclass (child) reference. We must explicitly specify the target type in parentheses. Restores access to methods and fields unique to the subclass. If the underlying object is not actually an instance of the target subclass, Java throws a ClassCastException at runtime. Use `instanceof` operator to verify an object's actual type before downcasting to prevent this exception. Java 16+ introduced Pattern Matching for instanceof, which simplifies conditional type checking and casting and eliminates need for an explicit cast.

```java
class Animal {
    void eat() { System.out.println("Eating..."); }
}

class Dog extends Animal {
    void bark() { System.out.println("Barking..."); }
}

// Upcasting (Automatic)
Animal myAnimal = new Dog(); 
myAnimal.eat();

// Downcasting (Manual)
Dog myDog = (Dog) myAnimal; 
myDog.bark();

if (myAnimal instanceof Dog) {
    Dog myDog = (Dog) myAnimal;
    myDog.bark();
}

// Java 16+ Pattern Matching
if (myAnimal instanceof Dog myDog) {
    myDog.bark(); // myDog is automatically cast and scoped here
}
```

Rules for inherited methods are enforced in terms of access modifiers −

- Methods declared public in a superclass also must be public in all subclasses.
- Methods declared protected in a superclass must either be protected or public in subclasses; they cannot be private.
- Methods declared private are not inherited at all, so there is no rule for them.



**Composition, Aggregation, and Association in Java:** 



---

### **Polymorphism**

Polymorphism is one of the fundamental concepts of Object-Oriented Programming (OOP) that allows a single entity to take multiple forms. It enables the same method or interface to behave differently depending on the object involved. It is achieved through method overloading and method overriding.

**Static and Dynamic Binding in Java:** In Java, binding connects a method call to its method body - the Java compiler has to map the name of the method to the final implementation. Static binding resolves at compile time using the reference type, while dynamic binding resolves at runtime using the actual object type. _Unlike instance methods, variables and static methods never use dynamic binding. If a subclass defines a static method or variable with the same name as the parent class, it hides the parent's member rather than overriding it. Calling it through a parent reference will always execute the parent class's version based on the reference type (Hiding class members)._

- Static or early binding (Compile Time): When type of object is determined at compile time and applicable to private, final, and static methods  methods, as well as overloaded methods and instance variables. Slightly faster (no runtime lookup overhead).
- Dynamic or late binding (Runtime): When a subclass overrides a superclass method, the compiler cannot determine which version to call if the object is held by a parent reference. JVM resolves the call at runtime based on actual object instantiated. Minimal runtime overhead for dynamic dispatch.

**Polymorphism in Java:** Compile-Time Polymorphism (_Static Polymorphism_) - occurs when the method to be executed is determined during compilation, achieved through method overloading - method selection occurs at compile time. Runtime Polymorphism (_Dynamic Polymorphism_) - occurs when the method call is resolved during program execution, chieved through method overriding - method selection occurs at runtime and depends on the actual object type on which the method is invoked.

**Method Overloading (For both static and instance methods):** We can overload static or instance methods - but instance and static methods with same name and different parameters will lead to compile-time error. Methods can be overloaded by subclasses - because a subclass inherits one version of the method from the parent class, and then the subclass can have another overloaded version of that method. Overloading of methods is not influenced by return type/`throws` clauses.

**Method Overriding (For instance methods):** occurs when a subclass provides its own implementation of a method already defined in its superclass. The overridden method is selected based on the actual object created. Here overridden method in the child class should have the same name, return-type and parameters as in parent class.  Here, method resolution is done on the basis of the object type.

- static methods cannot be overriden.
- Return type of the child class can be same or a subtype of the return type in the parent method (this subtype also called `covariant` return type).
- Access modifier of overridden method can either be same as parent method or it should not be restrictive than the super class method, e.g. public in superclass, protected in subclass - compiler error. protected in superclass, public in subclass - works.
- constructor, `private` and `final` methods cannot be overridden because they are not inherited.
- When an overridden method is called through a superclass reference, Java determines which version (superclass/subclass) of that method is to be executed and it depends on the object type and not the reference type.
- The overidden method is not allowed to introduce new checked exceptions to the set of checked exceptions specified in the parent method, it can either eliminate one or more checked exceptions or substitute a checked exception with another checked exception which is a descendant/subclass of the checked exception listed in the parent method.

**Method hiding in Java (For static methods):** occurs when a subclass defines a static method with the exact same name and parameter signature as a static method in its superclass. Instead of overriding the parent class's method, the child class's method shadows (hides) it. Because static methods belong to the class rather than an individual object instance, they are resolved at compile time (static binding). Static method bind during the compile time using the reference type not object type, i.e. method resolution is done on the basis of reference type.

| Feature | Method Hiding | Method Overriding |
| :--- | :--- | :--- |
| **Method Type** | `static` methods only. | Instance (non-static) methods only. |
| **Resolution Time** | Compile time (Static binding). | Runtime (Dynamic binding). |
| **Determined By** | Type of the reference variable. | Type of the actual object. |
| **Polymorphism** | Does not support runtime polymorphism. | Core mechanism for runtime polymorphism. |
| **`super` Keyword** | Cannot use `super` inside `static` methods. | Can use `super` to call the parent's version. |

**Field hiding in Java (For both static and instance fields):** occurs when a subclass declares a field (instance or static variable) with the exact same name as a field in its superclass. Unlike instance methods, variables cannot be overridden in Java—instead, the child class's field hides the parent class's field, even if they have different data types. Field access in Java is resolved at compile time based entirely on the type of the reference variable, not the actual object created at runtime. Both fields still exist in memory on a subclass instance, and you can access the hidden superclass field using the super keyword or by casting the object to the parent type.

| Concept | Where It Happens | Applies To | Resolved At |
| :--- | :--- | :--- | :--- |
| **Field Hiding** | Superclass → Subclass | Instance & `static` variables | Compile time (by reference type) |
| **Method Hiding** | Superclass → Subclass | `static` methods only | Compile time (by reference type) |
| **Method Overriding** | Superclass → Subclass | Instance methods only | Runtime (by actual object type) |
| **Variable Shadowing** | Within the same class/method | Local variables/parameters hiding class fields | Compile time (by innermost scope) |

**Covariant Return Type in Java:** allows an overriding method in a subclass to return a more specific type (a subtype) than the return type declared by the overridden method in the superclass.

__Covariant Return Type:__ 

Covariant return types in Java refer to the ability of an overriding method in a subclass to return a more specific type than the return type of the method it overrides in the superclass. This feature was introduced in Java 5.0. 
Key principles of covariant return types:
Subtype Relationship:
The return type of the overriding method must be a subtype (or the same type) of the return type of the overridden method in the superclass.
Method Signature:
The method name and parameter types of the overriding method must be identical to the overridden method. Only the return type can differ, provided it adheres to the subtype rule.
Non-Primitive Types:
Covariant return types are applicable only to non-primitive return types (classes, interfaces, arrays, etc.), not to primitive types like int, boolean, char, etc. 

**`final` Keyword in Java:** While inheritance enables us to reuse existing code, sometimes we do need to set limitations on extensibility, `final` helps to achieve this and can be applied to classes, methods, and variables. 

- _Final Classes:_ A `final` class in Java is a class that cannot be extended or inherited by any other class. Methods of a `final` class cannot be overridden. Objects of this class are not immutable - its fields can still be modified unless we also make the fields `private` and `final` and avoid providing setter methods. A `final` class cannot be abstract because `abstract` class is meant to be extended, whereas a `final` class forbids it -using both modifiers together results in a compile-time error.
- _Final Methods:_ Methods marked as `final` cannot be overridden or hidden by subclasses. Subclasses still inherit the method and can call it normally, but they cannot change its implementation. Overloading is allowed for `final` methods. Constructors cannot be `final` (invalid in Java).
- _Final Static methods:_ Adding final to a static method prevents subclasses from hiding it by declaring another static method with the exact same signature.
- _Final Variables:_ Variables marked as `final` can't be reassigned. Once a final variable is initialized, it can't be altered. Final Reference Variables can't be reassigned but the object it refers to is not immutable - properties can be changed.
- _Final Fields:_ Final fields can be either constants or write-once fields. Any final field must be initialized before the constructor completes. For static final fields, we can initialize them: upon declaration or in the static initializer block. For instance final fields, we can initialize them: upon declaration, in the instance initializer block or in the constructor.
- _Final Parameters:_ A final parameter can't be changed inside a method.

```java
public void methodWithFinalArguments(final int x) {
    x=1; // compiler error
}
```

---

### Enums in Java (Java 5)

An enum (short for enumeration) is a special data type used to define a fixed set of named constants. Instead of relying on raw numbers or strings, enums provide compile-time type safety and make code easier to read. Internally, Java compiles enums into full classes that implicitly extend `java.lang.Enum`. Like standard classes, enums can contain instance variables, private constructors, and methods. Enums cannot extend other classes or be subclassed, though they can implement interfaces. Each constant is a `public` `static` `final` instance created once when the enum loads, allowing safe comparison using `==`. Constructors in enums are `private` by default and we cannot change their accessibility to other types. Java enums natively support several classic Gang of Four design patterns, providing built-in thread safety, serialization protection, and clean polymorphism with minimal boilerplate. Built-in Methods:

- `values()` — Returns an array of all enum constants in declaration order.
- `valueOf(String name)` — Converts a matching string into its corresponding enum constant.
- `name()` — Returns the exact name of the constant as a String.
- `ordinal()` — Returns the zero-based position of the constant in its declaration.

**Abstract methods inside enums (constant-specific behavior):** Declaring an `abstract` method inside a Java enum forces every single constant to provide its own implementation, allowing each enum value to execute distinct behavior without needing `switch` or `if-else` statements. When an enum contains an abstract method, the Java compiler treats the base enum as an abstract class and generates an anonymous subclass for each constant. Because every constant must override the abstract method, the compiler guarantees at compile time that you will never forget to define behavior when adding a new constant later.

```java
public enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

public class Main {
    public static void main(String[] args) {
        Day today = Day.FRIDAY;

        // Works cleanly inside switch statements
        switch (today) {
            case MONDAY -> System.out.println("Start of the workweek.");
            case FRIDAY -> System.out.println("Almost the weekend!");
            default -> System.out.println("Midweek day.");
        }
    }
}
```

**`EnumSet` and `EnumMap` for high-performance collections:** are specialized, ultra-fast collection implementations built for Java enums that outperform `HashSet` and `HashMap` in both speed and memory efficiency. Because all possible keys are known at compile time and mapped to integer ordinals, these collections skip hashing, collision resolution, and extra object wrappers.

- EnumSet (Bit-Vector Implementation): implements `Set` interface and stores elements internally as a bit vector rather than a hash table. Operations like `add()`, `remove()`, and `contains()` have `O(1)` time complexity. Elements are always traversed in their natural enum declaration order. `EnumSet` has no public constructors, we can use static factory methods like `EnumSet.of()`, `EnumSet.allOf()`, or `EnumSet.noneOf()`.

- EnumMap (Flat-Array Implementation): implements the `Map` interface and uses a flat internal `Object[]` array sized strictly to the number of constants in the enum. Instead of calling `hashCode()`, `EnumMap` uses `key.ordinal()` directly as the array index (`values[key.ordinal()]`). Because every enum constant has a unique ordinal, hash collisions are mathematically impossible, and the underlying array never needs to rehash or resize. Standard `HashMap` instances allocate a `Node` wrapper object for every key-value pair. `EnumMap` stores values directly in the array, saving substantial heap memory and reducing garbage collection pressure. `EnumMap` permits `null` values, `null` keys will throw `NullPointerException`.


IMPLEMENT Code example on Enums from chatgpt and from the practice examples:

---

### Marker Interfaces in Java

**Marker interfaces:** A marker interface (also known as a tagging interface) is an empty interface in Java that contains no methods, fields, or constants. Its sole purpose is to attach metadata (or provide run-time type information about objects) to a class, signaling to the JVM or compiler that objects of that class should be granted special behavior or capabilities. At runtime, the JVM or application code checks whether an object implements the marker interface using the `instanceof` operator: If implemented. The system allows the special operation to proceed. If not implemented. The system restricts the operation or throws a runtime exception. Java has built-in marker interfaces, such as `Serializable`, `Cloneable`, and `Remote`. 

Difference between Marker and Normal interfaces: Marker interfaces contains no methods or fields, identifies a capability or characteristic and does not require additional method implementations (Serializable, Cloneable). Normal interfaces can contain methods and constants, defines a behavioral contract and requires concrete implementing classes to implement unresolved abstract methods (Runnable, Comparable).

```java
// 1. Define an empty marker interface
public interface Deletable {
}

// 2. Implement it on a target class
class UserAccount implements Deletable {
    String username = "alex_99";
}

// 3. Check for the marker at runtime
public class SecurityManager {
    public static void deleteRecord(Object obj) {
        if (obj instanceof Deletable) {
            System.out.println("Deletion permitted.");
        } else {
            throw new SecurityException("Object is not marked as Deletable.");
        }
    }
}
```

- Serializable (`java.io`): Indicates that objects of the implementing class can be serialized (converted to bytestream) and deserialized (reconstructed from bytestream). Crucial for storing objects in files, transmitting them over networks, etc. Serialization widely used in JPA.
- Cloneable (`java.lang`): Indicates that objects of the implementing class can be cloned using the `Object.clone()` method. If a class does not implement `Cloneable` and its `clone()` method is called, a `CloneNotSupportedException` is thrown.
- Remote (`java.rmi`): Identifies an interface whose methods can be invoked from a remote JVM. This is fundamental for Java Remote Method Invocation (RMI), allowing objects in one JVM to call methods on objects in another JVM.

---

### Annotations in Java






---

### Immutable classes, Immutable collections and Records in Java

**Immutable classes:** An immutable class is a blueprint for objects whose state cannot be changed after they are constructed and they are thread-safe. _Rules for Creating a Traditional Immutable Class:_ Declare the class `final` so subclasses cannot override methods and break immutability. Make all fields private and final so they can only be assigned once. Omit all setter methods (provide only getters). Perform defensive copies in the constructor if any field is a mutable object (like java.util.Date or a List) so external changes to the passed reference don't affect the object. Return defensive copies from getters for mutable fields so callers cannot mutate the internal state.

```java
public final class Order {
 private final String id;
 private final List<LineItem> items; // LineItem is itself immutable
 private final Instant createdAt; // Instant is immutable, no copy needed

 public Order(String id, List<LineItem> items, Instant createdAt) {
	 this.id = Objects.requireNonNull(id);
	 this.items = List.copyOf(items); // defensive, unmodifiable copy; rejects nulls
	 this.createdAt = createdAt;
 }

 public List<LineItem> items() { return items; } // already unmodifiable, safe to expose

 public Order withItem(LineItem item) { // "wither" instead of a setter
	 var copy = new ArrayList<>(items);
	 copy.add(item);
	 return new Order(id, copy, createdAt);
 }
}
```

**Immutable Collections:** Java 9 introduced factory methods to easily create immutable collections, namely `List.of()`, `Set.of()`, and `Map.of()`. Any attempt to add (`add()`), remove (`remove()`), or modify (`put()`) elements in these collections after their creation will result in `UnsupportedOperationException`.  Use `List.copyOf()`, `Set.copyOf()`, or `Map.copyOf()` to create an immutable copy of an existing collection. Changes to the original collection will not affect the copy. Since their state cannot change, are thread-safe. 

`Arrays.asList()` vs `List.of()`: `Arrays.asList()` returns a fixed-size list that is backed by the original array and allows null elements. We cannot add or remove elements from the list, but can modify the elements which updates the original array. `List.of()` returns an immutable List and does not allow null elements (throws `NullPointerException` on creation).

**Java Records (Java 16+):** special type of class introduced in Java 16, designed to act as concise, transparent carriers for immutable data and eliminate boilerplate code (constructors, getters, `equals()`, `hashCode()`, or `toString()`) needed for DTOs. Records are immutable by default and are implicitly `final` - Records cannot be extended by other classes, nor can they be declared `abstract`. Java compiler generates: `final` class, `private` `final` fields for every component present in the header, a canonical constructor (public constructor whose signature matches the header components), accessor methods (named `user.username()` not `user.getUsername()`), and implementations for `equals()`, `hashCode()`, and `toString()` based on all header components. _Customizing Records:_ Compact constructors - omit the parameter list and field assignments to easily validate or normalize data before it is assigned.

```java
public record User(String username, int age) {}
```

```java
public record User(String username, int age, List<String> permissions) {
	// Compact constructor for validation and defensive copying
    public User {
		if (username == null || username.isBlank()) {
            throw new IllegalArgumentException("Username required");
        }
        if (age < 0) {
            throw new IllegalArgumentException("Age cannot be negative");
        }
        username = username.trim();
		permissions = List.copyOf(permissions); // Guarantees deep immutability
    }
}
```
---

### Nested Classes in Java

**Inner classes and Static Nested classes:** In Java, nested classes are divided into two categories: non-static nested classes (called Inner Classes) and static nested classes. Primary difference is whether the nested class holds an implicit reference to an instance of its enclosing outer class. _Rule of Thumb:_ Prefer a static nested class by default unless the nested class genuinely needs direct access to the enclosing instance's fields or methods. This avoids unnecessary memory overhead and prevents accidental memory leaks.

- Inner Classes (Non-Static): associated with an instance of its enclosing class. Because it lives inside an instance, it has direct access to all members (fields and methods) of the outer class, even if they are marked `private`. Create an instance of the outer class before instantiating the inner class. _Memory Implication:_ Every inner class instance holds a hidden reference (`OuterClass.this`) to the outer object that created it. If an inner class object outlives the outer object, it can prevent the outer object from being garbage collected, causing a memory leak. _Subtypes of Inner Classes:_ Local classes (defined inside a method), and Anonymous classes (defined and instantiated on the fly).

- Static Nested Classes: A static nested class is associated with the outer class itself, not with any specific instance. Behaviorally, it is identical to a top-level class that has been nested inside another class purely for packaging convenience and logical grouping. It can only access static members of the outer class directly. To access instance members of the outer class, it must do so through an explicit object reference. Instantiate it directly without creating an instance of the outer class. Widely used in the Builder Design Pattern (e.g., `User.Builder`) or for helper data structures like `Node` inside a `LinkedList` or `HashMap`.

```java
class Outer {
	private static String staticOuterField = "Static Outer Data";
    private String instanceOuterField = "Outer Data";

    class Inner {
        void display() {
            // Directly accesses private member of Outer
            System.out.println("Accessing: " + instanceOuterField);
        }
    }

	static class StaticNested {
        void display() {
            // Can access static members directly
            System.out.println("Accessing: " + staticOuterField);
            
            // Compilation Error: Cannot make a static reference to non-static field
            // System.out.println(instanceOuterField); 
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();
        // Requires the outer instance to create the inner instance
        Outer.Inner inner = outer.new Inner();
        inner.display();

		// No Outer instance required
        Outer.StaticNested nested = new Outer.StaticNested();
        nested.display();
    }
}
```

**Why are static nested classes preferred over non-static inner classes in standard frameworks (like `HashMap.Node` or the Builder pattern)?** • Memory efficiency: non-static inner class carries a hidden synthetic reference (`this$0`) to its outer class instance, which increases its memory footprint. Leak prevention: If an inner class instance is passed to a long-lived thread or cache, it prevents the outer class instance from being garbage collected, causing a memory leak. Static nested classes have an independent lifecycle.

**Can a top-level class be declared `static` in Java?** No. Declaring a top-level class as `static` causes a compilation error (modifier static not allowed here). `static` keyword on a class makes sense in the context of nesting, where it tells the compiler not to bind the nested class to an instance of the enclosing class.

**Why must local variables accessed inside a local or anonymous inner class be final or "effectively final"?** Local variables live on the stack and are destroyed when the method finishes executing. However, an instance of an inner class lives on the heap and can outlive the method call. To make this work, Java copies the value of the local variable into the inner class instance at creation time. Forcing the variable to be final or effectively final guarantees that the copied value never goes out of sync with the original variable.

**How do you resolve variable shadowing if an outer class, an inner class, and a method parameter all share the same variable name (x)?** `x` refers to the local method parameter. `this.x` refers to the inner class's instance variable. `Outer.this.x` refers to the outer class's instance variable.

**Can a non-static inner class declare static fields or methods?** Prior to Java 16, non-static inner classes could only declare static final compile-time constants and static methods and non-final static fields were forbidden. Java 16 introduced non-static inner classes are allowed to declare static members, including static methods and fields.

**Can an interface contain a nested class, and if so, is it static or non-static?** Yes, and it is implicitly static. Any class or interface nested inside an interface is automatically public and static, even if those keywords are omitted, because an interface cannot be instantiated on its own.

**Extending a non-static inner class:** If a class extends a non-static inner class, its constructor must explicitly invoke outerInstance.super(). Because `Inner` cannot exist without an `Outer` instance, the subclass constructor needs an explicit `Outer` reference to pass up to the superclass constructor. Without `outer.super()`, the code will fail to compile.

```java
class Outer {
    class Inner {
        void greet() { System.out.println("Hello"); }
    }
}

public class Test extends Outer.Inner {
    public Test(Outer outer) {
        outer.super(); // Crucial line!
    }
}
```

IMPLEMENT Code example on Inner class from chatgpt and below ex: 

```java
class Outer {
    class Inner {
        void greet() { System.out.println("Hello"); }
    }
}

class Test extends Outer.Inner {
    public Test(Outer outer) {
        outer.super(); // Crucial line!
    }
}

public class Main {
    public static void main(String[] args) {
      Outer outer = new Outer();
      Outer.Inner inner = outer.new Inner();
      Test test = new Test(outer);
      test.greet();
    }
}
```

**Anonymous classes in Java:** anonymous class in Java is an inner class without a name and for which only a single object is created. Usecase: making an instance of an object with certain "extras" such as overriding methods of a class or interface, without having to actually subclass a class.
An anonymous class can either extend one class or implement one interface, never both at the same time. Because the class has no name, we cannot write a constructor for it. We must use an instance initializer block { ... } if we need to setup logic. An anonymous class can access variables from its enclosing scope, provided any local variables it uses are final or effectively final (never reassigned after initialization). We cannot declare static initializers or member interfaces inside an anonymous class, and any static fields must be compile-time constants (`static` `final`). 

_Anonymous Classes vs. Lambda Expressions:_ Since Java 8, lambda expressions have largely replaced anonymous classes for single-method interfaces (functional interfaces) because they are much shorter. However, you still need an anonymous class when: extending an abstract or concrete class (lambdas only work with interfaces), implementing an interface with two or more abstract methods, need to maintain state using instance fields inside the class.

IMPLEMENT Code example on Anonymous class from chatgpt and below examples.

```java
interface Greeting {
  void sayHello();
}

abstract class GreetingClass {
  public abstract void sayHello();
}

public class Main {
    public static void main(String[] args) {
        // Declaring and instantiating an anonymous class from an interface
        Greeting englishGreeting = new Greeting() {
            @Override
            public void sayHello() {
                System.out.println("Hello!");
            }
        };
        englishGreeting.sayHello();

        GreetingClass spanishGreeting = new GreetingClass() {
          @Override
          public void sayHello() {
            System.out.println("Hola!");
          }
        };
        spanishGreeting.sayHello();
    }
}
```

```java
public class Main {
    public static void main(String[] args) throws InterruptedException
    {
      Runnable r = new Runnable() {
        @Override
        public void run() {
          System.out.println("Child Thread 1");
        }
      };

      Thread t1 = new Thread(r);
      t1.start();

      Thread t2 = new Thread(new Runnable() {
          @Override
          public void run() {
            System.out.println("Child Thread 2");
          }
      });
      t2.start();

      t1.join();
      t2.join();

      System.out.println("Main Thread");
  }
}
```
---

### Sealed classes and Object Class in Java

**Sealed Classes & Interfaces (Java 17+):** restrict which other classes or interfaces may extend or implement them. They provide a middle ground between completely open inheritance and locking a class down entirely with `final`, so we get explicit control over inheritance by restricting which classes or interfaces can extend or implement them. 

- To seal a type (class/interface), add the `sealed` modifier to its declaration and use the `permits` clause to explicitly list its direct subtypes.
- Every permitted subtype must explicitly declare itself as `final` (no further subclassing), `sealed` (restricted further), or `non-sealed` (open to normal extension again).
- Permitted sub-interfaces must be either `sealed` or `non-sealed` (interfaces cannot be `final`).
- All permitted types must directly extend or implement the sealed parent.
- If the sealed type is in a named module, all permitted subtypes must belong to the same module, or they must reside in the exact same package.
- Sealed classes work with Records.
- Sealed classes are supported by Reflection API where `java.lang.Class` provides `isSealed()` to check if a type is sealed and `getPermittedSubclasses()` to inspect its allowed direct subtypes at runtime.

```java
public sealed interface PaymentMethod 
    permits CreditCard, UpiPayment, BankTransfer {
    void process(double amount);
}

// 1. final: Cannot be extended further
public final class CreditCard implements PaymentMethod {
    @Override
    public void process(double amount) { /* ... */ }
}

// 2. sealed: Continues the restricted hierarchy with its own permits clause
public sealed class UpiPayment implements PaymentMethod 
    permits GooglePay, PhonePe {
    @Override
    public void process(double amount) { /* ... */ }
}

// 3. non-sealed: Reopens the hierarchy so any class can extend it
public non-sealed class BankTransfer implements PaymentMethod {
    @Override
    public void process(double amount) { /* ... */ }
}
```

**Object Class in Java:** root of the class hierarchy in Java, every class in Java — whether built-in or user-defined — directly or indirectly inherits from `java.lang.Object`. _`Object` vs. `Objects`:_ `java.lang.Object` is the base class of all objects, whereas `java.util.Objects` (introduced in Java 7) is a utility class containing static helper methods like `Objects.equals()`, `Objects.hash()`, etc and `Objects.requireNonNull()` to avoid NullPointerException. Core Methods of the Object Class:

- `toString()` - returns a string representation of the object. By default, it outputs `ClassName@HexHashCode`.
- `equals(Object obj)` - compares two objects for equality. By default, it checks reference equality (`==`), meaning whether both references point to the exact same memory location.
- `hashCode()` - returns an integer hash value used by hash-based collections like `HashMap` and `HashSet`.
- `clone()` - creates and returns a shallow copy of the object (requires implementing the `Cloneable` interface).
- `finalize()` - called by the garbage collector before reclaiming an object's memory (deprecated in newer Java versions).
- `getClass()` - returns the runtime `Class<?>` metadata object representing the instance's actual class (final).
- `wait()` - causes the current thread to wait until another thread invokes `notify()` or `notifyAll()` on this object (final).
- `notify()` - wakes up a single thread waiting on this object's monitor (final).
- `notifyAll()`	- Wakes up all threads waiting on this object's monitor (final).

**Why are `getClass()`, `notify()`, `notifyAll()`, and `wait()` marked final in `Object`?** so subclasses cannot override them protecting core JVM guarantees around runtime type identity and thread synchronization. These methods interact directly with the JVM's internal object header, runtime type metadata, and thread monitor mechanics. Allowing subclasses to override them would compromise type safety and thread synchronization guarantees. Also, the notify(), notifyAll(), and wait() have native code implementation.

**Why are `wait()`, `notify()`, and `notifyAll()` defined in `Object` instead of `Thread`?** In Java, locks (monitors) are associated with objects, not threads. A thread acquires a lock on an object, and multiple threads may wait on that same shared object's monitor. Placing these methods in `Object` allows any object to act as a synchronization monitor.

**What is the difference between `wait()` and `Thread.sleep()`?** `wait()` is an instance method on `Object`, releases the object's monitor lock, and wakes up upon `notify()`/`notifyAll()` or timeout. `sleep()` is a static method on `Thread`, retains all currently held locks, and simply pauses execution for a fixed duration.

**The `equals()` / `hashCode()` Contract:** governs how objects are compared for logical equality and how they behave inside hash-based collections like `HashMap`, `HashSet`, and `Hashtable`. Core Contract Rules: If `a.equals(b)` is true, then `a.hashCode()` == `b.hashCode()` must be true. If `a.hashCode()` == `b.hashCode()`, `a.equals(b)` is not required to be true (this is a hash collision). If `a.equals(b)` is false, their hash codes do not have to be distinct, though distinct values improve hash table performance. Multiple invocations of `hashCode()` on the same object during a single execution must return the same integer, provided no fields used in `equals()` are modified. _Always override `hashCode()` whenever you override `equals()`_. Critical Edge Cases: 

- Mutable Fields Used in `hashCode()`: If an object's fields change after it is inserted into a `HashSet` or used as a `HashMap` key, its hash code changes, making it impossible to retrieve from its original bucket. _Rule of thumb:_ Only use `final` (immutable) fields in `equals()` and `hashCode()`.
- Inheritance Breaking Symmetry: Using `instanceof` across an inheritance hierarchy can violate the `equals()` symmetry contract (`a.equals(b)` must equal `b.equals(a)`) because `parent.equals(child)` returns `true`, while `child.equals(parent)` returns `false`.

**What happens if you override `equals()` without overriding `hashCode()`?** breaks the `Object` contract and causes subtle bugs in hash-based collections like `HashMap` and `HashSet`. Contract violation: If `a.equals(b)` is true, Java requires `a.hashCode()` == `b.hashCode()`. Leaving `hashCode()` as the default `Object.hashCode()` usually produces different integers for two distinct instances, even when `equals()` treats them as equal. Different buckets: Hash-based collections first use `hashCode()` to pick a bucket, and only then call `equals()` inside that bucket. Equal objects with different hash codes often land in different buckets, so `equals()` never even gets called between them. Consequences: Duplicate entries in `HashSet` - adding two equal objects can insert both if they hash to different buckets. Failed lookups in `HashMap` - Calling `map.get(key)` or `map.containsKey(key)` with a newly created equal key can return `null` or `false` because it searches the wrong bucket (Details - https://www.baeldung.com/java-equals-hashcode-contracts).


## Functional programming (FP) in Java

Functional programming (FP) in Java is a declarative programming style (from Java 8) — that treats computation as the evaluation of mathematical functions while avoiding state changes and mutable data. Instead of writing step-by-step instructions on how to mutate variables (imperative style), we describe what transformations we want to apply to the data.

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);

// 1. Imperative Style (mutates state, specifies "how")
int sumImperative = 0;
for (Integer n : numbers) {
    if (n % 2 == 0) {
        sumImperative += n * 2;
    }
}

// 2. Functional Style (declarative pipeline, no mutable state)
int sumFunctional = numbers.stream()
        .filter(n -> n % 2 == 0)   // Predicate: keep even numbers
        .mapToInt(n -> n * 2)      // Function: double each number
        .sum(); 				   // Terminal operation: aggregate
```

### Core Principles of Functional Programming

- **Pure Functions:** A function that always returns the same output for the same input and produces no side effects (e.g., modifying global variables, writing to disk, or mutating arguments).
- **Immutability:** Data cannot be changed after it is created. Instead of modifying an existing object or array, you create a new copy with the updated values.
- **First-Class & Higher-Order Functions:** Functions are treated like any other variable. They can be assigned to variables, passed as arguments to other functions (Higher-Order Functions), and returned from functions.
- **Function Composition:** Combining two or more simple functions to build a more complex one, where the output of one function becomes the input of the next.
- **Declarative vs. Imperative:** Focusing on what the program should accomplish (e.g., using map, filter, reduce) rather than how to do it step-by-step (e.g., for loops and mutating state).
- **Referential Transparency:** An expression can be replaced with its corresponding value without changing the program's behavior—a direct result of pure functions and immutability.

**Function Composition vs Function Currying:** Currying transforms how a single function takes its arguments (breaking a multi-argument function into a chain of single-argument functions). Composition combines multiple separate functions into a single new function (chaining outputs to inputs). Examples:

- Function Currying (Breaking down arguments): Instead of calling `add(2, 3)`, currying lets you pass 2 first to create a specialized function, and pass 3 later.
- Function Composition (Chaining functions): We take two independent functions (`multiplyByTwo` and `addOne`) and combine them so the output of the first feeds directly into the second.
- Currying actually enables better function composition. Because composed functions expect to pass a single output into a single input, currying a multi-argument function down to a single-argument function allows it to fit seamlessly into a composition pipeline.

### Java Features

**Lambda expressions (Java 8):** short block of code introduced in Java 8 that takes in parameters and returns a value, acting as an anonymous function. It allows you to treat functionality as a method argument or pass code as data without creating a separate class. Exs - `() -> System.out.println("Hello")`, `x -> x * x`, `(a, b) -> a + b`. A lambda can access local variables from its enclosing method only if those variables are final or effectively final (their values never change after initialization).

**Functional Interfaces (Java 8):** interface that contains exactly one abstract method (also known as a Single Abstract Method or SAM interface). They provide the target types for lambda expressions and method references, making it useful for functional programming. Must have exactly one `abstract `method, excluding methods matching public methods of `Object` and can contain any number of `default` or `static` methods without breaking the functional interface rule. It can extend another interface if the resulting interface has only one abstract method. `@FunctionalInterface` is an optional annotation tells the compiler to enforce the single-abstract-method rule and throws a compile-time error if we accidentally add a second abstract method. Types of Functional Interfaces: found under `java.util.function` package

- Consumer (Accepts a value and performs an action without returning a result - `void accept(T t)`)
- Predicate (Tests a condition and returns a boolean - `boolean test(T t)`)
- Function (Converts an input value into a result - `R apply(T t)`)
- Supplier (Provides a value without accepting an argument - `T get()`)

```java
@FunctionalInterface
interface MathOperation {
    int operate(int a, int b);
}

public class Main {
    public static void main(String[] args) {
        // Implementing the abstract method using a lambda expression
        MathOperation addition = (a, b) -> a + b;
        
        System.out.println(addition.operate(5, 3)); // Output: 8

		// Pass a lambda expression to Thread
        new Thread(
            () -> System.out.println("New thread created"))
            .start();
    }
}
```
Lambda expressions can only be used to implement functional interfaces. Instead of writing verbose anonymous inner classes, we can assign a lambda directly to the interface type.

```java
// Before Java 8 (Anonymous Inner Class)
Runnable oldTask = new Runnable() {
    @Override
    public void run() {
        System.out.println("Running task");
    }
};

// Java 8+ (Lambda Expression)
Runnable newTask = () -> System.out.println("Running task");
newTask.run();
```

**Method references (Java 8):** a compact, readable shorthand for a lambda expression that only calls an existing method. It uses the double-colon operator (`::`) to pass a method by name wherever a functional interface is expected. 4 Types of Method References: 

- Reference to a Static Method (`ClassName::staticMethod`) - `x -> Math.abs(x)` `Math::abs` (A static method reference refers to an existing static method of a class).
- Reference to an Instance Method of a Particular Object (`objectRef::instanceMethod`) - `s -> System.out.println(s)` `System.out::println` (This type refers to an instance method of an existing object).
- Reference to an Instance Method of an Arbitrary Object (`ClassName::instanceMethod`) - `s -> s.toLowerCase()` `String::toLowerCase` (This type uses a class name to reference an instance method. The receiver object is supplied when the functional interface method is invoked). 
- Reference to a Constructor (`ClassName::new`) - `() -> new ArrayList<>()` `ArrayList::new` (A constructor reference creates an object when the corresponding functional interface method is invoked).

CHECK THE EXAMPLES And update it in IntelliJ

**`Optional` class:** A container object used to represent the presence or absence of a value explicitly, helping avoid `NullPointerException` without imperative null checks.

**Streams API:** A pipeline (`stream()`) for processing sequences of elements declaratively using intermediate operations (`filter`, `map`, `sorted`) and terminal operations (`collect`, `reduce`, `sum`).

**Anonymous Inner classes vs Lambda expressions:** 
- anonymous inner class without a name, can implement the interfaces with any number of abstract methods inside them, can be instantiated and can extend abstract and concrete classes, instance variables can be declared and `this` inside it always refer to the current inner class, memory inside heap will be allocated on demand whenever we create an object for it. 
- lambda expression is a anonymous method without a name, can implement the interfaces which has only 1 abstract method (functional interface), cant be instantiated and cant extend abstract and concrete classes, only local variables can be declared and `this` inside it always refer to the outer enclosing class, permanent memory (method area) will be allocated for it.


## **Java Development Environment** 

Java Development Environment is required to compile and run Java programs on a system. It involves installing the JDK and configuring environment variables like PATH and JAVA_HOME so the system can access Java tools properly. Important JVM topics - https://www.baeldung.com/jvm-series.

**Java Development Kit (JDK):** JDK provides environment and tools for developing, compiling, debugging, and executing a Java program. Core components of JDK include: JRE, Development Tools/Utilities - javac, java, javadoc, jar, etc.

**Java Runtime Environment (JRE):** JRE is a bundle of software components used to run Java applications. Core components of JRE include: implementation of JVM, Classes required to run  Java programs and Property Files. We will find bootstrap classes under `jre/lib/`. This path is also known as _bootstrap classpath_ and it includes Runtime classes, Internationalization classes, Character conversion classes, etc. Bootstrap ClassLoader loads these classes when the JVM starts up. JVM is part of JRE.

### **Java Virtual Machine (JVM)**

JVM is an implementation of a virtual machine which executes a Java program. JVM first interprets the bytecode, then stores class information in the memory area and then finally executes the bytecode generated by java compiler. Components of the JVM are: Class Loaders, Run-Time Data Areas
and Execution Engine. It is an abstract computing machine with its own instruction set and manipulates various memory areas at runtime.

#### **Class Loaders**

Initial tasks of the JVM includes loading, verifying and linking the bytecode. Class loaders handle these tasks. Class loader is an object that is responsible for loading classes dynamically to the JVM during runtime, hence JVM doesn't need to know about the underlying file systems to run Java programs. They're also part of the JRE. Also, class loaders load the Java classes into memory (JVM) only when the application requires them. The Java run-time supports three built-in class loaders: (_How Class Loaders Work:_ https://www.baeldung.com/java-classloaders.)

- Bootstrap class loader: JVM's built-in class loader, represented as null. Instance of `java.lang.ClassLoader` loads Java classes. Bootstrap/Primordial class loader loads the JDK internal classes. Bootstrap class loader serves as the parent of all the other ClassLoader instances. It is part of the core JVM and is written in native code.
- Platform class loader: Loads the platform classes, which include the Java SE platform APIs, their implementation classes, and JDK-specific run-time classes. The platform class loader is the parent of the system class loader.
- System class loader: Also known as application class loader, takes care of loading all the application-level classes into the JVM. It loads files found in the classpath environment variable, -classpath, or -cp command line option.

#### **JVM Run-Time Data Areas**

JVM defines various memory areas to execute a Java program. These are used during runtime and are known as run-time data areas. Some of these areas are created on the JVM start-up and destroyed when the JVM exits while some are created when a thread is created and destroyed when a thread exits. So, JVM is responsible for allocating and deallocating memory for Java programs.

- Heap Area: Area of memory where objects are allocated. Each object is allocated on the heap and its memory is reclaimed by GC when it is no longer being used. JVM creates heap area as soon as it starts up. All JVM threads share this area. Memory for heap area does not need to be contiguous. Basically, GC has three phases to reclaim memory from objects viz. two minor GC and one major GC _(Refer Lifecyle of an Object)_.

- Stack Area: Area of memory where local variables and method calls are stored. When a method is called, a new stack frame is created on the stack, which contains the method's local variables and parameters. When the method returns, the stack frame is removed from the stack. JVM creates the stack area whenever it creates a new thread, so this area is private for each thread. Memory for JVM stack does not need to be contiguous.

- Method Area: Basically, method area is analogous to the storage area for compiled code. It stores structures such as run-time constant pool, field and method data, the code for methods and constructors as well as class definitions. JVM stores these structure for each and every class. This area is also known as permanent generation space (PermGen), is created when the JVM starts up. The memory for this area does not need to be contiguous. All the JVM threads share this memory area.

- PC Registers: Each JVM thread has a separate PC Register which stores the address of the currently executing instruction. If the currently executing instruction is a part of the native method then this value is undefined.

- Native method stacks: Native methods are those which are written in languages other than Java. Native method stacks are also known as `C stacks`. They store the native method information. Whenever the native methods are compiled into machine codes, they usually use a native method stack to keep track of their state. JVM creates these stacks whenever it creates a new thread. And thus JVM threads don’t share this area.

#### **Execution Engine:**

Execution engine executes the instructions using information present in the memory areas. It has three parts:

- Interpreter:  Once classloaders load and verify bytecode, the interpreter executes the bytecode line by line. This execution is quite slow. Disadvantage of interpreter is that when one method is called multiple times, every time new interpretation is required. However, JVM uses JIT Compiler to mitigate this disadvantage.

- Just-In-Time (JIT) Compiler: JIT compiler compiles the bytecode of the often-called methods into native code at run-time. Hence it is responsible for the optimization of the Java programs. JVM automatically monitors which methods are being executed. Once a method becomes eligible for JIT compilation, it is scheduled for compilation into machine code. This method is then known as a hot method. This compilation into machine code happens on a separate JVM thread. As a result, it does not interrupt the execution of the current program. After compilation into machine code, it runs faster.

- Garbage Collector: Java takes care of memory management using Garbage Collection. It's a process of looking at heap memory, identifying which objects are in use and which are not, and finally deleting unused objects. GC is a daemon thread. It can be called explicitly using `System.gc()` method, however, it won't be executed immediately and the JVM decides when to invoke GC.

---

#### **Stack Memory vs Heap Space:**

Stack Memory is used for static memory allocation and the execution of a thread, contains primitive values that are specific to a method and references to objects referred from the method that are in a heap. Access to this memory is in Last-In-First-Out (LIFO) order. Whenever we call a new method, a new block is created on top of the stack which contains values specific to that method, like primitive variables and references to objects. When the method finishes execution, its corresponding stack frame is flushed, the flow goes back to the calling method, and space becomes available for the next method. _Features:_ It grows and shrinks as new methods are called and returned, respectively. If this memory is full, Java throws `java.lang.StackOverFlowError`. Access to this memory is fast when compared to heap memory. This memory is threadsafe, as each thread operates in its own stack.

Heap space is used for the dynamic memory allocation of Java objects and JRE classes at runtime. New objects are always created in heap space, and the references to these objects are stored in stack memory. These objects have global access and we can access them from anywhere in the application.
_Features:_ If heap space is full, Java throws `java.lang.OutOfMemoryError`. Unlike stack, a heap isn’t threadsafe and needs to be guarded by properly synchronizing the code. The heap is split into two main regions: 

- Young Generation holds new objects. It's made of three spaces: Eden plus two Survivor spaces, usually called S0 and S1.
- Old Generation (also called Tenured) holds objects that have lived long enough to be considered long-lived.

**Note:** Metaspace (not part of the heap) - Stores class metadata in native memory. Replaced PermGen in Java 8 (which was part of heap memory till Java 7).

**Lifecycle of an Object in Java:** 

- Allocation: When you write `new Foo()`, the object is created in Eden.
- First minor GC: When Eden fills up, a minor GC runs. Live objects are copied into one Survivor space (say S0), and dead objects are discarded. Eden is then cleared.
- Surviving more minor GCs: On each later minor GC, live objects in Eden and the active Survivor space are copied into the other Survivor space, and their age counter goes up by one. The two Survivor spaces take turns being the destination.
- Promotion to Old Gen: When an object's age reaches the tenuring threshold (default up to 15, adjustable with `-XX:MaxTenuringThreshold`), it's moved to the Old Generation. The JVM can also promote earlier if a Survivor space is too full. Very large objects may go straight to Old Gen.
- Collection in Old Gen: Old Gen is cleaned less often, by a major or full GC, which is more expensive.

This is why the design works. Most objects die young, so the frequent, cheap minor GCs clean up most garbage, and only long-lived objects pay the cost of promotion.

**PermGen vs Metaspace in Java:** Starting with Java 8, Metaspace replaces PermGen (Permanent Generation). PermGen is a special heap space separated from the main memory heap. JVM keeps track of loaded class metadata in the PermGen. Additionally, JVM stores all the static content in this memory section. This includes all the static methods, primitive variables, and references to the static objects. Also contains data about bytecode, names, and JIT information. Before Java 7, String Pool was also part of this memory. However, Oracle completely removed PermGen in the JDK 8 release. 

Metaspace is a new memory space – starting from Java 8 version - has replaced PermGen, significant difference is how it handles memory allocation. Specifically, this native memory region grows automatically by default. New flags to tune the memory: _MetaspaceSize_ and _MaxMetaspaceSize_ are Metaspace upper bounds.  GC now automatically triggers the cleaning of the dead classes once the class metadata usage reaches its maximum metaspace size, helps JVM to reduce `OutOfMemory` error. However, we still need to monitor and tune the metaspace to avoid memory leaks.

---

### **JVM Garbage Collectors**

Java being a garbage-collected language, we are shielded from the burden of manually allocating and deallocating memory to applications. The whole chunk of memory allocated to a JVM process by the OS is called the heap. The JVM then breaks this heap into two groups called generations. This breakdown enables it to apply a variety of techniques for efficient memory management. The collector continuously tracks the fullness of the young generation and triggers minor collections during which live objects are moved to one of the survivor spaces and dead ones removed. If an object has survived a certain number of minor GCs, the collector moves it to the old generation. When the old space is considered full, a major GC happens and dead objects are removed from the old space.

During each of these GCs, there are stop-the-world phases during which nothing else happens — the application can’t service any requests. We call this pause time.

The young (Eden) generation is where newly created objects are allocated. It’s usually small (100-500MB) and also has two survivor spaces. The old generation is where older or aged objects are stored — these are typically long-lived objects. This space is much larger than the young generation.

Garbage Collection tracks each and every object available in the JVM heap space, and removes the unused ones. Basically, GC works in two simple steps, known as **Mark and Sweep:** _Mark_ – this is where the garbage collector identifies which pieces of memory are in use and which aren’t.
_Sweep_ – this step removes objects identified during the "mark" phase. **Advantages:** No manual memory allocation/deallocation handling because unused memory space is automatically handled by GC. No overhead of handling Dangling Pointer. Automatic Memory Leak management. **Disadvantages:** Since JVM has to keep track of object reference creation/deletion, this activity requires more CPU power than the original application. It may affect the performance of requests which require large memory. We have no control over the scheduling of CPU time dedicated to freeing objects that are no longer needed. Automatized memory management won't be as efficient as the proper manual memory allocation/deallocation. JVM has four types of GC implementations (commands provided to enable the specific GC implementation):

- __Serial Garbage Collector:__ simplest GC implementation, works with a single thread. As a result, this GC implementation freezes all application threads when it runs. Not a good idea to use in multi-threaded applications, like server environments. `java -XX:+UseSerialGC -jar Application.java`
- __Parallel Garbage Collector:__ default GC of JVM from Java 5 until Java 8. It uses multiple threads for managing heap space, but it also freezes other application threads while performing GC. `java -XX:+UseParallelGC -jar Application.java`
- __G1 Garbage Collector:__ G1 (Garbage First) GC is designed for applications running on multi-processor machines with large memory space (Java 9). G1 collector partitions the heap into a set of equal-sized heap regions, each a contiguous range of virtual memory. During Marking phase, G1 determines the liveness of objects throughout the heap. After the mark phase is complete, G1 knows which regions are mostly empty. During Sweeping phase, it collects in these areas first, which usually yields a significant amount of free space, hence called Garbage-First. `java -XX:+UseG1GC -jar Application.java` (Default GC).
- __Z Garbage Collector:__ ZGC (Z Garbage Collector) is a scalable low-latency garbage collector (experimental since Java 11 and in production from Java 15). Performs all expensive work concurrently, without stopping execution of application threads for more than 10 ms (suitable for low latency applications). It uses load barriers with colored pointers (Reference coloring) to perform concurrent operations when the threads are running, and they’re used to keep track of heap usage. Similar to G1, Z Garbage Collector partitions the heap, except that heap regions can have different sizes. `java -XX:+UseZGC Application.java`.

**Generational ZGC in Java:** Java 21 introduced Generational ZGC which focuses on optimizing memory management by introducing separate generations for young and old objects. Garbage collection is the process by which programs try to free up allocated memory that is no longer used by objects. An object is considered 'in-use' or 'referenced' if some part of the program still maintains a pointer to it. Conversely, an 'unused' or 'unreferenced' object is no longer accessed by any part of the program, allowing the memory it occupies to be reclaimed.

_Generational Garbage Collection:_ In the context of memory management, a generation refers to a categorization of objects based on the time of their allocation. In Java, memory is partitioned into two main generations: young and old. Newly created objects find their place in the young generation, where frequent garbage collection takes place. Objects that persist beyond multiple garbage collection cycles are promoted to the older generation. This division optimizes efficiency by acknowledging the short lifespan of most of the objects.

_Generational Z Garbage Collector:_ ZGC is a scalable, low-latency garbage collector which became production-ready in Java 15. As a non-generational approach, it stores all objects together, regardless of age, so each cycle collects all objects (_In a non-generational collector, the heap is one pool. Newly created and long-lived objects sit together, so each garbage collection cycle has to scan and process all live objects, even though most young objects are already dead by then. The collector can't focus on the area where garbage is most likely to be found_).

Generational ZGC aims to improve application performance, extending the existing ZGC by maintaining separate generations for young and old objects. _Motivation:_ Weak generational hypothesis states that most objects die young hence, collecting and reclaiming memory from these short-lived young resources requires fewer computational resources and unlocks more memory quickly. On the other hand, collecting older objects, which have survived multiple cycles and have a more extended lifespan, demands more computational resources. However, the amount of memory unlocked by collecting older objects is comparatively less. This generational strategy proves more efficient in quickly freeing up memory, contributing to enhanced overall application performance (Details - https://www.baeldung.com/java-21-generational-z-garbage-collector). `java -XX:+UseZGC -XX:+ZGenerational Application.java`

---

**Important JVM Parameters:** 


**Understanding Memory Leaks in Java:** 

**Why was `finalize()` deprecated in Java 9 and marked for removal:** `finalize()` has unpredictable execution timing, severely degrades garbage collection performance, can "resurrect" dead objects by reassigning `this` to a static reference, and swallows uncaught exceptions. Modern Java uses `try-with-resources` (`AutoCloseable`) and `java.lang.ref.Cleaner` instead.




https://www.geeksforgeeks.org/java/serialization-and-deserialization-in-java/
https://www.geeksforgeeks.org/java/clone-method-in-java-2/
https://www.geeksforgeeks.org/java/reflection-in-java/



## Collections in Java









