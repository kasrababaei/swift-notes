# Swift

- [Swift](#swift)
  - [Protocol Oriented Programming (POP)](#protocol-oriented-programming-pop)
  - [Functional Programming](#functional-programming)
  - [Comments](#comments)
  - [Compound Types](#compound-types)
  - [Type Annotations](#type-annotations)
  - [Tuple Types](#tuple-types)
  - [Function Type](#function-type)
    - [Autoclosures](#autoclosures)
  - [Codable](#codable)
  - [Type Erasure](#type-erasure)
  - [Delegates](#delegates)
  - [Inlining](#inlining)
    - [@inline(\_\_always)](#inline__always)
    - [@inlinable](#inlinable)
    - [@usableFromInline](#usablefrominline)
    - [@\_transparent](#_transparent)
  - [Line Statement](#line-statement)
  - [Type Checking](#type-checking)
  - [Reducing Dynamic Dispatch](#reducing-dynamic-dispatch)
  - [Struct vs Class](#struct-vs-class)
  - [Writing Symbol Documentation](#writing-symbol-documentation)
  - [Non-breaking Space](#non-breaking-space)
  - [@\_spi Attribute](#_spi-attribute)
  - [AttributedString](#attributedstring)
  - [Conditional Compilation Block](#conditional-compilation-block)
  - [Access-Level Modifiers on Import Declarations](#access-level-modifiers-on-import-declarations)
    - [Problem](#problem)
    - [Solution](#solution)
    - [Benefits](#benefits)
    - [Example](#example)
  - [@convention(block) -\> Void](#conventionblock---void)
  - [Borrowing vs Consuming](#borrowing-vs-consuming)
  - [Generate Public Interface](#generate-public-interface)
  - [Raw identifiers](#raw-identifiers)
  - [Mangled names](#mangled-names)
  - [Compiling a Swift File to an Executable](#compiling-a-swift-file-to-an-executable)

This page contains contents that are mostly about the language itself or the
compiler. It also contains a few concepts like delegates that at the moment
can't find a better place to document them.

Swift's general philosophy is to prioritize safety and ease-of-use over performance,
while still providing tools to write more efficient code<sup>[*](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md#introduction)</sup>.

## Protocol Oriented Programming (POP)

Swift is known to be a POP programming language. Protocol-Oriented Programming
(POP) in Swift is a paradigm that emphasizes protocols and protocol extensions
as a means of designing flexible, reusable, and modular code. Swift’s design
encourages developers to compose functionality using protocols, rather than
relying exclusively on inheritance hierarchies as in traditional
Object-Oriented Programming (OOP).

> [!NOTE]
> POP was part of a talk that Dave Abrahams gave in WWDC 2015 when Swift protocols
> started having default implementation (the famous story about Crusty).
> However, everyone misunderstood it and thought POP is _a thing_ which made it
> a buzzword in Swift.
>
> ![image Crusty](./.images/.crusty.png)
>
> In fact, that video is removed from Apple's website. The goal of that session
> was to push for using generics and creating creating generic algorithms.

In essence, the paradigm advocates using protocols and value types that conform
to protocols whereas OOP is mainly talking about inheritance.

## Functional Programming

Functional programming (FP) in Swift is a paradigm that emphasizes writing code
using pure functions, immutability, and avoiding side effects. In FP, functions
are treated as first-class citizens, meaning they can be passed as parameters,
returned from other functions, and assigned to variables.

Key concepts in Swift:

- **Pure Functions**: Functions that always return the same output for the
same input and have no side effects, making them predictable and easy to test.
- **Immutability**: Variables and constants, especially with `let`, are
preferred to avoid unintended state changes, which improves code safety and concurrency.
- **Higher-Order Functions**: Swift includes functions like `map`, `filter`,
and `reduce` that allow transforming collections without mutating them, central
to FP.
- **Closures**: Anonymous functions, or closures, make Swift flexible and enable
functional-style chaining of operations.

## Comments

Comments don't add much to the compile time. In fact, `LLVM` even has a vectorized
comment skipper. It lets the CPU work on a chunk of the input with a single operation,
rather than each byte/character. For comment skipping you’re basically trying to
scan a byte stream for the literals `/*` or `//`, and then if you find a `/*`
you switch to looking for a `*/`. This problem vectorized fairly cleanly and
avoids linear processing.

## Compound Types

A compound type is a type without a name, defined in the Swift language itself.
There are two compound types: function types and tuple types. A compound type may
contain named types and other compound types. For example, the tuple type
`(Int, (Int, Int))` contains two elements: The first is the named type Int, and
the second is another compound type (Int, Int).

## Type Annotations

A type annotation explicitly specifies the type of a variable or expression.
Type annotations begin with a colon (:) and end with a type, as the following
examples show:

```Swift
let someTuple: (Double, Double) = (3.14159, 2.71828)
func someFunction(a: Int) { /* ... */ }
```

## Tuple Types

A tuple type is a comma-separated list of types, enclosed in parentheses.
You can use a tuple type as the return type of a function to enable the function
to return a single tuple containing multiple values. You can also name the elements
of a tuple type and use those names to refer to the values of the individual elements.
An element name consists of an identifier followed immediately by a colon (:).

When an element of a tuple type has a name, that name is part of the type.

```Swift
// someTuple is of type (top: Int, bottom: Int)
var someTuple = (top: 10, bottom: 12) 
someTuple = (top: 4, bottom: 42) // OK: names match
someTuple = (9, 99)              // OK: names are inferred
someTuple = (left: 5, right: 5)  // Error: names don't match
```

All tuple types contain two or more types, except for Void which is a type alias
for the empty tuple type, ().

## Function Type

A function type represents the type of a function, method, or closure and consists
of a parameter and return type separated by an arrow `(->)`:

```Swift
(<#parameter type#>) -> <#return type#>
```

### Autoclosures

An [autoclosure](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/closures/#Autoclosures)
is a closure that’s automatically created to wrap an expression that’s being
passed as an argument to a function. It doesn’t take any arguments, and when
it’s called, it returns the value of the expression that’s wrapped inside of it.
This syntactic convenience lets you omit braces around a function’s parameter by
writing a normal expression instead of an explicit closure.

An autoclosure lets you delay evaluation, because the code inside isn’t run until
you call the closure. Delaying evaluation is useful for code that has side effects
or is computationally expensive, because it lets you control when that code is
evaluated. The code below shows how a closure delays evaluation.

```Swift
var customersInLine = ["Chris", "Alex", "Ewa", "Barry", "Danielle"]
print(customersInLine.count)
// Prints "5"

let customerProvider = { customersInLine.remove(at: 0) }
print(customersInLine.count)
// Prints "5"

print("Now serving \(customerProvider())!")
// Prints "Now serving Chris!"
print(customersInLine.count)
// Prints "4"
```

Even though the first element of the customersInLine array is removed by the code
inside the closure, the array element isn’t removed until the closure is actually
called. If the closure is never called, the expression inside the closure is never
evaluated, which means the array element is never removed. Note that the type of
customerProvider isn’t String but () -> String — a function with no parameters
that returns a string.

You get the same behavior of delayed evaluation when you pass a closure as an argument
to a function.

## Codable

A type that conforms to this protocol, is a type that can convert itself into and
out of an external representation. This protocol is just a typealias for:

- `Encodable`: A type that can encode itself to an external representation.
- `Decodable`: A type that can decode itself from an external representation.

When dealing with a JSON like the following, can change the `keyDecodingStrategy`
to map snake_case to camel_case.

```Swift
let json = """
[
    {
        "first_name": "Paul",
        "last_name": "Hudson"
    },
    {
        "first_name": "Andrew",
        "last_name": "Carnegie"
    }
]
"""

struct User: Codable {
    var firstName: String
    var lastName: String
}

let decoder = JSONDecoder()
decoder.keyDecodingStrategy = .convertFromSnakeCase
```

Alternatively, can map different key names by using types that conform to `CodingKey`.

```Swift
struct User: Codable {
    var id: Int
    var name: String
    var isActive: Bool

    enum CodingKeys: String, CodingKey {
        case id = "user_id"
        case name = "full_name"
        case isActive = "is_active"
    }
}

let jsonData = """
{
    "user_id": 123,
    "full_name": "John Doe",
    "is_active": true
}
""".data(using: .utf8)!

do {
    let decoder = JSONDecoder()
    let user = try decoder.decode(User.self, from: jsonData)
} catch {
    print("Error decoding JSON: \(error)")
}
```

There are many ways of working with dates on the internet, but ISO-8601 is the
most common. It encodes the full date in YYYY-MM-DD format, then the letter “T”
to signal the start of time information, then the time in HH:MM:SS format, and
finally a timezone. The timezone “Z”, short for “Zulu time” is commonly used to
mean UTC.

```Swift
let data = """
{"time_of_birth": "1999-04-03T17:30:31Z"}
""".data(using: .utf8)!

struct Birth: Decodable {
  let timeOfBirth: Date
}

let decoder = JSONDecoder()
decoder.keyDecodingStrategy = .convertFromSnakeCase
decoder.dateDecodingStrategy = .iso8601
let timeOfBirth = try decoder.decode(Birth.self, from: data).timeOfBirth
```

Alternatively, it's possible to use a custom date formatter:

```Swift
let data = """
{"time_of_birth": "31-08-2001"}
""".data(using: .utf8)!

struct Birth: Decodable {
  let timeOfBirth: Date
}

let decoder = JSONDecoder()
decoder.keyDecodingStrategy = .convertFromSnakeCase
let formatter = DateFormatter()
formatter.dateFormat = "dd-MM-yyyy"
decoder.dateDecodingStrategy = .formatted(formatter)
let timeOfBirth = try decoder.decode(Birth.self, from: data).timeOfBirth
```

When dealing with more complicated and hierarchical data structure, can implement
the decoding/encoding calls. This requires CodingKeys as well but for that, can
also use a less type-safe approach:

```Swift
let data = """
{
  "name": "Ginger",
  "details": {
    "breed": "Corgi",
    "age": 2
  }
}
""".data(using: .utf8)!

struct AnyCodingKey: CodingKey, ExpressibleByStringLiteral {
  var intValue: Int?
  var stringValue: String
  
  init?(intValue: Int) { nil }
  
  init?(stringValue: String) {
    self.stringValue = stringValue
  }
  
  init(stringLiteral value: StringLiteralType) {
    self.stringValue = value
  }
}

struct Dog: Decodable {
  let name: String
  let breed: String
  let age: Int
  
  init(from decoder: any Decoder) throws {
    let container = try decoder.container(keyedBy: AnyCodingKey.self)
    self.name = try container.decode(String.self, forKey: "name")
    let details = try container.nestedContainer(
      keyedBy: AnyCodingKey.self,
      forKey: "details"
    )
    self.breed = try details.decode(String.self, forKey: "breed")
    self.age = try details.decode(Int.self, forKey: "age")
  }
}

let decoder = JSONDecoder()
let dog = try decoder.decode(Dog.self, from: data)
print(dog)
```

## Type Erasure

Type erasure is an abstraction principle where some information about a type is
removed at run-time. By hiding the specific type of an instance, can work with
instances of different types in a more flexible way while still maintaining
type safety. It's also useful when types are long and complex, for instance publishers.

Another use-case for type erasure is when dealing with generics. It allows using
a single type with some extra functionality that wraps other concrete types. In
the example below, the property `prettyName` has some common logic that gets shared
between different types of `Factory` but the exact type of `Factory` gets hidden
from the caller:

```Swift
protocol Factory {
  associatedtype Product
  var product: Product { get }
}

extension Factory {
  func eraseToAnyFactory() -> AnyFactory<Self.Product> {
    AnyFactory(product)
  }
}

struct Tesla: Factory {
  let product = "Model3"
}

struct Ford: Factory {
  let product = "F150"
}

struct AnyFactory<Product>: Factory {
  private let _product: () -> Product
  var product: Product { _product() }
  var prettyName: String { "Product name is: \(product)" }
  
  init(_ product: Product) {
    self._product = { product }
  }
}

for factory in [Tesla().eraseToAnyFactory(), Ford().eraseToAnyFactory()] {
  print(factory.prettyName)
}
```

## Delegates

A delegate is an object that acts on behalf of, or in coordination with, another
object when that object encounters an event in a program<sup>[*](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/DelegatesandDataSources/DelegatesandDataSources.html)</sup>.

## Inlining

An optimization technique where the Swift compiler replaces a function call with
the actual body of the function. This avoids the overhead of a function call and
can sometimes improve performance, especially for small or frequently used functions.

### @inline(__always)

It simply tells the compiler to ignore inlining heuristics and always
inline the function. In other words, it forces the function to be
inlined. If it's not possible to always inline the function, e.g. if
it's a self-recursive function, the attribute is ignored. This
attribute has no effect in debug builds.<sup>[*](https://github.com/swiftlang/swift/blob/main/docs/ReferenceGuides/UnderscoredAttributes.md#inline__always)</sup>.

### @inlinable

As explained in [the proposal](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0193-cross-module-inlining-and-specialization.md),
the `@inlinable` attribute exports the body of a function as
part of a module's interface, making it available to the optimizer
when referenced from other modules.

A function that is marked `@inline(__always) @inlinable` will be almost
certainly inlined if optimization isn't set to none.

Note that adding or removing `@inlinable` changes the API of a module.
Adding or removing `@inline(__always)` does not.

### @usableFromInline

The `@usableFromInline` attribute marks an internal declaration as
being part of the binary interface of a module, allowing it to be
used from `@inlinable` code without exposing it as part of the module's
source interface<sup>[*](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0193-cross-module-inlining-and-specialization.md#introduction)</sup>.

`@usableFromInline` exposes the symbol, but not the implementation.
So it can be called, but can’t itself be inlined. The closest
analogue in C to `@usableFromInline` is a non-`static` function
that is not declared in a framework's header file. External clients
cannot see it directly, but they can call it if they provide a
local `extern` declaration.

### @_transparent

Marks a function to be "macro-like", i.e., it is guaranteed to be
inlined in debug builds.<sup>[*](https://github.com/swiftlang/swift/blob/main/docs/ReferenceGuides/UnderscoredAttributes.md#_transparent)</sup>.
The symbol that `@_transparent` is getting applied to must be either
`public` or `@usableFromInline`.

Semantically, `@_transparent` means something like "treat this
operation as if it were a primitive operation". The name is meant
to imply that both the compiler and the compiled program will
"see through" the operation to its implementation.

`@_transparent` is an extremely strong form of `@inlinable` that
ensures the call’s stack frame isn’t even preserved in the debug
info. For example, if you try to set a breakpoint in `Int.+(_:_:)`,
you’ll probably never see it hit in your program; this is because
the operator is marked `@_transparent`<sup>[*](https://forums.swift.org/t/whats-transparent-for/38154/3)</sup>.

`@_transparent` works as if the function was marked `@inline(__always) @inlinable`
(assuming the `SWIFT_OPTIMIZATION_LEVEL` is set to `-O`).

In case the assembly code is needed to verify what's being inlined, could use
the following command:

```Bash
swiftc -emit-assembly -o Output.s ContentView.swift
```

It's also possible to look at the abstract syntax tree (AST) representation of
the Swift source file. The AST is a structured representation of the source code
that the compiler uses for further processing, such as semantic analysis and
optimization. It is not machine code or human-readable but rather an intermediate
internal representation.

```Bash
swiftc -emit-ast -o Output.s ContentView.swift
```

## Line Statement

A line control statement is used to specify a line number and filename that can
be different from the line number and filename of the source code being compiled.
Use a line control statement to change the source code location used by Swift
for diagnostic and debugging purposes.

A line control statement has the following forms:

```Swift
#sourceLocation(file: <#file path#>, line: <#line number#>)
#sourceLocation()
```

Note that since it's a compile time statement, cannot use variables.
The path and line number must be string literals.

## Type Checking

One technique to improve type-checking time is to be explicit about the types
of literals in long expressions. Since literals are untyped and have their
type inferred from the surrounding expression, being explicit removes work
from the type checker<sup>[*](https://forums.swift.org/t/why-would-this-take-410ms-to-type-check/66099/3)</sup>:

```swift
extension BinaryInteger {
  @inlinable
  var isPowerOfTwo: Bool {
    self > Self(0) && (self & (~self + Self(1))) == self
  }
}
```

Here's some [quote](https://iosdevelopers.slack.com/archives/C3SCDSEQL/p1686943154282249?thread_ts=1686940219.985059&cid=C3SCDSEQL)
from [Holly Borla](https://github.com/hborla) about this:

> Holly Borla: Yes, the compiler does a lot of type checking lazily, so if an
> expression happens to be the first thing to kick off some computation, the
> timers include that work, but that work is then cached and other expressions
> can request the result for free\* later on. So the timers can be super
> misleading and flag expressions that are not actually problematic.
>
> \*There's minimal overhead for the request caching infrastructure but it's
> pretty negligible
>
> Jon Shier: Is there a reason why there’s any cost to using static inits?
> I would’ve thought that, since the type is known statically, it wouldn’t
> be any different than the normal `Type()` init, but there does seem to be
> different behavior, especially in contexts where there’s already a lot
> of inference.
>
> Holly Borla: I would need to look at the type inference debug output, but
> I suspect the performance cost is just a difference in binding order. When
> you write `let x: Type = .init()`, the generated constraint system looks
> slightly different than `let x = Type()` because of the way it generates
> type variables for type annotations vs types written directly in expressions,
> so the order in which those types are inferred can be slightly different.
> We try very hard to not make constraint system behavior nor performance
> dependent on type variable binding order but of course bugs slip through
>

Using `.init` for initializing a type, especially in closures, can cause other
issues, which could be Swift bug actually. This gets worse when generics
come in. Regarding that, Holly mentioned:

> I actually just ran into a problem where closures had unexpected
> type inference behavior with parameter packs and that was indeed caused by
> type variable binding order for generic arguments, so a generic argument
> was attempted as `Int` before the constraint system discovered an `Int?`
> binding somewhere else in the expression which caused a failure. These
> issues are usually fixable by tweaking the type variable binding ranking.
> In case it isn't clear, "type variable" is just constraint system jargon
> for a type that needs to be inferred, and everything you write in your
> expression gets a fresh type variable even if there's an explicit type
> written (but those are usually the first bindings that are attempted)

Often it's some combination of binding order + overload resolution performance
heuristics that determine when overload choices can be skipped if a solution
is already found with a different overload.

The [Swift Type Inference Benchmarks](https://github.com/LucasVanDongen/SwiftTypeInferenceBenchmarks)
has done some benchmarking that compares various aspects of type inference
affecting compiler performance.

## Reducing Dynamic Dispatch

There are three ways to improve performance by eliminating dynamic dispatch<sup>[*](https://github.com/swiftlang/swift/blob/main/docs/OptimizationTips.rst#advice-use-final-when-you-know-the-declaration-does-not-need-to-be-overridden)</sup>:

1. Using the `final` keyword to indicate the class cannot be overridden.
   This allows the compiler to safely elide dynamic dispatch indirection.
2. Applying the `private` keyword to a declaration restricts the visibility of
   the declaration to the current file. This allows the compiler to find all
   potentially overriding declarations. The absence of any such overriding
   declarations enables the compiler to infer the `final` keyword automatically
   and remove indirect calls for methods and property accesses.
3. Whole Module Optimization: if Whole Module Optimization is enabled, all of
   the module is compiled together at the same time. This allows the compiler
   to make inferences about the entire module together and infer `final` on
   declarations with `internal` if there are no visible overrides.

A [benchmark] was done which shows how this optimization can improve
the compile time for about ~400 classes.

[benchmark]: https://forums.swift.org/t/final-optimization-recommendations/18835/11

## [Struct vs Class](https://developer.apple.com/documentation/swift/choosing-between-structures-and-classes)

Structs are value types. Value types are infinitely understandable since they
have such well-defined semantics.

While Swift can synthesize `Equatable` or `Hashable` conformance automatically
for value-types (with some exceptions), it can't do it for reference types such
as classes and actors.

That's because reference types cannot be made equatable using their data
on the inside. Reference types are not data, they are the data plus the
behavior, i.e., the semantic.

## Writing Symbol Documentation

Writing symbol documentation in your source files:

- [developer.apple.com](https://developer.apple.com/documentation/xcode/writing-symbol-documentation-in-your-source-files)
- [swift.org](https://www.swift.org/documentation/docc/writing-symbol-documentation-in-your-source-files)

Adding tips to the symbol documentation:

```Swift
/// Overwrites the isolated value with a new value.
/// > Tip: Use the closure parameter if the new value is 
/// > derived from the current value instead of using the subscript.
/// > For instance:
/// > ```swift
/// > counter.withLock { $0.count += 1 }
/// > ```
/// > instead of:
/// > ```swift
/// > counter.withLock { $0.count = counter.count + 1 }
/// > ```
/// > which causes a deadlock.
@discardableResult
func withLock<R>(_ closure: (inout T) -> R) -> R {
    lock.lock()
    defer { lock.unlock() }

    return closure(&_value)
}
```

By adding tags, it's possible to [link symbols](https://swiftpackageindex.com/swiftlang/swift-docc/main/documentation/swiftdocc/linkresolution):

```Swift
/// Instantiates and returns a [Bar](x-source-tag://Bar).
func bar() -> Bar {
  let bar = Bar()
  return bar
}

/// A container
/// - Tag: Bar
struct Bar {}
```

DocC offers support for various types of elements such as tables, notes,
and asides _[[source](https://www.swift.org/documentation/docc/other-formatting-options)]_.

Supported asides:

```Swift
/// > Note:
/// > Hello
func foo() {}

/// > Important:
/// > Hello
func foo() {}

/// > Warning:
/// > Hello
func foo() {}

/// > Tip:
/// > Hello
func foo() {}

/// > Experiment:
/// > Hello
func foo() {}
```

## Non-breaking Space

A narrow non-breaking space, `\u{202F}`, is not equal to a normal space.

```swift
print("\u{202F}" == " ") // returns false
```

## @_spi Attribute

Functions marked as `@_spi(RawSyntax)` (where `RawSyntax` can be any name) are
considered SPI (System Programming Interface) and are only accessible if
the module that declares them is imported as `@_spi(RawSyntax)`.

Since functions marked as SPI are not part of the public API, swift-syntax
makes no guarantee to their source stability. swift-syntax makes no effort
to keep its SPI stable [Source](https://swiftpackageindex.com/swiftlang/swift-syntax/600.0.1/documentation/swiftsyntax/spi).

[Example](https://forums.swift.org/t/implement-a-private-api-in-swift/47920/3):

```swift
public struct MyStruct {
  public init() {}

  @_spi(Private) public func myPrivateFunc() {}
}
```

Clients that just import `ThisFramework` will have access to MyStruct and
`MyStruct.init`, but if they want to call `myPrivateFunc`, they need to
annotate their import with a corresponding `@_spi` annotation with the
same Private "SPI tag":

```swift
@_spi(Private) import ThisFramework

let s = MyStruct()
s.myPrivateFunc()
```

## AttributedString

In iOS 15, AttributedString was introduced which is a value type with
attributes for portions of its text. It allows localization by using
Markdown syntax in the text. For example:

```Swift
let visitString = AttributedString(localized: "_Please visit our [website](https://www.example.com)._")
```

In which the The resulting attributed string contains an `inlinePresentationIntent`
attribute to apply the emphasized presentation intent over the entire string.
It also applies the link attribute to the text.

To apply the automatic grammar agreement feature when loading a localized
string, use Apple’s Markdown extension syntax: `^[text to inflect](inflect: true)`.
For example:

```Swift
let years = Int.random(in: 1...5)
let suffix = "year"
let string = AttributedString(localized: "^[\(years) \(suffix)](inflect: true)")
// Prints out one of the followings:
// 1 year
// 5 years
```

When the string loads, the automatic grammar agreement feature adjusts the text
for `year` to match the number.

## Conditional Compilation Block

A conditional compilation block allows code to be conditionally compiled
depending on the value of one or more compilation conditions <sup>[*](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/statements/#Conditional-Compilation-Block)</sup>.

When creating blocks such as `#if DEBUG`, the word `DEBUG` needs to be added
to the build settings. Either as `SWIFT_ACTIVE_COMPILATION_CONDITIONS` or
as `OTHER_SWIFT_FLAGS` which is the legacy way for doing this and the flag
name needs to be prefixed by `-D`, example: `-DDEBUG`.

## Access-Level Modifiers on Import Declarations

[SE-0409](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0409-access-level-on-imports.md)
allows applying access-level modifiers (`internal`, `private`,
`fileprivate`) to `import` statements to control the visibility of imported
symbols within your module.

### Problem

Without this feature, all imports are implicitly `internal`, making imported
types available throughout your module even when you only need them in a
single file or implementation detail.

### Solution

Restrict import visibility using access modifiers:

```swift
// Only visible in this file
private import Foundation

// Only visible to this file and extensions in the same source file
fileprivate import UIKit

// Explicit internal (default behavior)
internal import SwiftUI
```

### Benefits

- **Encapsulation**: Hide implementation details from other files in your module
- **Clarity**: Signal which imports are core dependencies vs. implementation details
- **Build performance**: May enable better incremental compilation in the future
- **Reduce coupling**: Prevents accidental usage of private dependencies across
  files

### Example

```swift
// DataStore.swift
private import SQLite3  // Only needed here, not part of public API

public struct DataStore {
    // SQLite3 types only accessible within this file
    private var db: OpaquePointer?
}
```

Without `private import`, other files in your module could accidentally use
`SQLite3` types, creating unintended coupling.

## @convention(block) -> Void

`@convention(block)` is an attribute applied to a closure to specify that it
must be compiled as an Objective-C block rather than a native Swift closure.
It guarantees binary compatibility when interacting with Objective-C APIs or
C APIs that expect block-based callbacks.

## Borrowing vs Consuming

In Swift, borrowing grants temporary, read-only access to a value without
transferring ownership, while consuming permanently transfers ownership of
that value to the called function, ending its availability in the caller.
This was introduced in [SE-0377](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md).

## Generate Public Interface

It's possible to create a '*.swiftinterface' file for a target. This is handy
for creating AI skills. In the following examples, given a few file paths,
we can generate the interface for module Ginger

```cli
swiftc -emit-module-interface \
         -emit-module-interface-path Ginger.swiftinterface \
         -module-name Ginger \
         <source-files>
```

## Raw identifiers

The [SE-0451](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0451-escaped-identifiers.md)
proposal added a new feature in Swift 6.2 that allows using
backtick-delimited identifiers for declaring methods or types. Example:

```swift
@Test func `square returns x * x`() {
  #expect(square(4) == 4 * 4)
}
```

## Mangled names

Swift provides a tool and process that converts encrypted, "mangled" Swift
programming symbols back into a clean, human-readable format.

`@_silgen_name` is an internal compiler attribute in the Swift programming
language used to override or specify the exact link-time symbol name (mangled
name) of a function or declaration.

It's possible to de-mangle it by running the following in Terminal:

```bash
swift demangle ss5ClockPsE7measurey8DurationQzyyYaKXEYaKF
# Returns:
# $ss5ClockPsE7measurey8DurationQzyyYaKXEYaKF ---> 
#   (extension in Swift):Swift.Clock.measure(() async throws -> ()) async throws -> A.Duration
```

## Compiling a Swift File to an Executable

A single Swift file can be compiled into a standalone binary with `swiftc`.
`-O` turns on optimizations and `-o` names the output. The result is already
executable, so there's no need for `chmod +x`.

```bash
swiftc -O count-files.swift -o count-files
./count-files
```

A single-file program can use top-level code, so it doesn't need `main.swift`
or `@main`.

The alternative is running the file as a script with a
`#!/usr/bin/env swift` shebang. That works without a build step, but Swift
compiles the file on every run, which takes roughly 0.5–2 seconds. A compiled
binary starts in milliseconds, which matters for things like Cursor hooks that
run after every edit. The trade-off is recompiling after each source change.
