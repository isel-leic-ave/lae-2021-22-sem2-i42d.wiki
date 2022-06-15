**Lessons:**
* _07-03-2022_ - [Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node](#aula-01)
* _08-03-2022_ - [Lesson 02 - Kotlin Type System](#aula-02)
* _08-03-2022_ - [Lesson 03 - Components and Metadata](#aula-03)
* _14-03-2022_ - [Lesson 04 - Programming with Metadata](#aula-04)
* _15-03-2022_ - [Lesson 05 - Programming with Metadata](#aula-05)
* _15-03-2022_ - [Lesson 06 - Logger](#aula-06)
* _21-03-2022_ - [Lesson 07 -  Logger and interface Getter](#aula-07)
* _22-03-2022_ - Lesson 08 - Lab 1 - [workout 1 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part1-reflection.md)
* _22-03-2022_ - Lesson 09 - Lab 2 - [workout 1 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part1-reflection.md)
* _28-03-2022_ - [Lesson 10 - Annotations](#aula-10)
* _29-03-2022_ - Lesson 11 - Lab 3 - [workout 1 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part1-reflection.md)
* _29-03-2022_ - Lesson 12 - Lab 4 - [workout 1 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part1-reflection.md)
* _04-04-2022_ - [Lesson 13 - Reflection Exercises](#aula-13)
* _05-04-2022_ - Lesson 14 - Lab 5 - [workout 1 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part1-reflection.md)
* _05-04-2022_ - Lesson 15 - Lab 6 - [workout 1 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part1-reflection.md)
* _19-04-2022_ - [Lesson 16 - Dynamic code E.g. JavaPoet](#aula-16)
* _19-04-2022_ - [Lesson 17 - `LoggerDynamic`](#aula-17)
* _26-04-2022_ - Lesson 14 -  Lab 1 - [workout 2 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part2-dynamic.md)
* _26-04-2022_ - Lesson 15 -  Lab 2 - [workout 2 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part2-dynamic.md)
* _02-05-2022_ - [Lesson 20 - `LoggerDynamic`](#aula-20)
* _03-05-2022_ - Lesson 21 -  Lab 3 - [workout 2 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part2-dynamic.md)
* _03-05-2022_ - Lesson 22 -  Lab 4 - [workout 2 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part2-dynamic.md)
* _09-05-2022_ - [Lesson 23 - Types and Objects at runtime](#aula-23)
* _10-05-2022_ - [Lesson 24 - Optimizing `LoggerDynamic` to avoid boxing](#aula-24)
* _10-05-2022_ - Lesson 25 -  Lab 5 - [workout 2 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part2-dynamic.md)
* _16-05-2022_ - [Lesson 26 - Sequences, `Iterable` and Generics](#aula-26)
* _17-05-2022_ - [Lesson 27 - Inline functions and Reified type parameters](#aula-27)
* _17-05-2022_ - [Lesson 28 - `Iterable<T>` lazy implementation and Sequence `yield`](#aula-28)
* _23-05-2022_ - [Lesson 29 - Exercises with lazy sequences](#aula-29)
* _24-05-2022_ - Lesson 30 -  Lab 1 - [workout 3 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part3-sequences-and-generics.md)
* _24-05-2022_ - Lesson 31 -  Lab 2 - [workout 3 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part3-sequences-and-generics.md)
* _30-05-2022_ - [Lesson 32 - Garbage Collection, `AutoCloseable` and `Cleaner`](#aula-32)
* _31-05-2022_ - Lesson 33 -  Lab 3 - [workout 3 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part3-sequences-and-generics.md)
* _31-05-2022_ - Lesson 34 -  Lab 4 - [workout 3 Jsonaif](https://github.com/isel-leic-ave/jsonaif/blob/main/assignments/jsonaif-part3-sequences-and-generics.md)
* _06-06-2022_ - [Lesson 35 - `Cleaner`](#aula-35)
* _07-06-2022_ - Lesson 36 - Exercícios
* _07-06-2022_ - Lesson 37 - Exercícios
* _14-06-2022_ - Lesson 38 - Exercícios
* _14-06-2022_ - Lesson 39 - Exercícios

---

## <a name="aula-01">Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node</a>

* Bibliography and Lecturing methodology: github and slack.
* Tools: `kotlinc`, JDK 17 and gradle.
* Program outline in 3 parts:
  * Kotlin Type System and Reflection;
  * JVM Type System and Metaprogramming;
  * Iterators versus Sequences (`yield`). Generics and Reified type parameters.
* Project in 3 parts according to program outline.
***
* Managed Runtime or Execution Environment.
* Informally _virtual machine_ (VM) or _runtime_
* Historic evolution since Java to nowadays
* Examples of languages targeting JVM: Java, kotlin, Scala, Clojure.
* Examples of languages targeting Node: JavaScript, TypeScript, Kotlin.
* Java syntax similar to C and C++.
* Distinguish between Programming Language `<versus>` VM
* Managed Runtime:
  * Software components = Metadata + IR (_intermediate representation_) (e.g. bytecodes)
  * Portability - Compile once and run everywhere.
  * Jitter - Just-in-time compiler
  * Safety - NO invalid memory accesses
  * GC - Garbage Collector.
  * ClassLoader and CLASSPATH - dynamic and lazy load.
* [CLASSPATH](https://kotlinlang.org/docs/compiler-reference.html#kotlin-jvm-compiler-options)
* Interoperability Java <> Kotlin supported by JVM.
* Using `javap -c -p Point.class` to inspect metadata and bytecodes definition of data class `Point`
  * Kotlin properties  `x`, `y` and `module` map to methods `getX()`, `getY()` and `getModule()`.

## <a name="aula-02">Lesson 02 - Kotlin Type System</a>

* **Type System** - Set of rules and principles that specify how types are defined and behave.
* **Types** are defined through **Classes** or **Interfaces**
  * On JVM types are defined through Classes.
* Classes have **Members**.
* **Members** in JVM may be **Fields** or **Functions** (aka as _methods_).
* **Members** in Kotlin may be **Properties** or **Functions**.
* There are NO **Properties** at JVM level.
* A Kotlin property may generate: 
  * Backing field -- accessed with `getfield` bytecode.
  * Getter, i.e. function `get...` -- called with `invoke...` bytecode.
  * Setter, i.e. function `set...` (if defined with `var`).
* Kotlin `val` `<=>` Java `final`.
* `Any` `<=>` Java `Object`, which is the base class of all classes.
* Implicit call to base constructor `...: Any()`:
  * bytecodes: `invokespecial Object.<init>()`
* `new` in Java and `new` in _bytecodes_.
* `new` is implicit in Kotlin.


## <a name="aula-03">Lesson 03 - Components and Metadata</a>

* **Component** - Reusable software unit, with:
  * IR - code in _intermediate representation_ (e.g. bytecodes, IL, other)
  * Metadata - auto description
  * Ready to use `=>` does not require static compilation.
  * API `=>` conforms to a public interface.
  * Indivisible `=>` 1 module (file)
* **Software development by Components**:
  * Reduce Complexity;
  * Promote Reuse.
* Developer roles:
  * Provider - provides a component with a well-known API (e.g. `Point`)
  * Client - uses the component from a provider to build an Application, or another component (e.g. `App`).
* **Unmanaged** `<versus>` **Managed**
* Static `<versus>` Dynamic link
***
* Building **unmanaged** components with static link:
    * NOT a unit, but two parts instead: _header_ + _obj_
    * Need of a header file that describes the component content
    * Different _builds_ for different architectures
    * **Structural** modifications (new _header_) `=>` compilation + link
    * **Behavioral** modifications `=>` link
* Demo with an **unmanaged** `App` using a `Point`.
* Demo with a **managed** `App` using a `Point`.
  * **Jitter** (just-in-time compiler) - compiles IR to native code (e.g. x86, amd64, ppc) at runtime
  * **Dynamic link** - `Point.class` on `App` compilation + link at runtime.
  * **Lazy Load** - `Point.class` is loaded only when needed 

## <a name="aula-04">Lesson 04 -  Programming with Metadata</a>

* **Reflection**  _object oriented_ API for _metadata_
* Kotlin Reflection API (`kotlin.reflect`): `KClass`, `KCallable`, `KFunction`.
* Java Reflection API (`java.lang.reflect`): `Class`, `Member`, `Method` and `Field`.
***
* `KClass` is representing a type in Kotlin, whereas `Class` is representing a type in JVM.
* `KClass` `--- .java --->` `Class`
* `Class` `---- .kotlin --->` `KClass`
* `ClassLoader` and `URLClassLoader`
* `loadClass(): Class`
* `Closeable` interface and Kotlin extension `use()`

## <a name="aula-05">Lesson 05 -  Programming with Metadata</a>

* Inspecting functions trough Reflection API
* `KFunction` properties: `name`, `type`, `parameters` and `instanceParameter`.
* `KFunction` `----->*` `KParameter`
* `KParameter` property `kind`: `INSTANCE` versus `EXTENSION_RECEIVER`
* `KParameter` property `isOptional`
* `KClass`::`createInstance()`
* `KFunction`::`call()`
***
* Collections extensions: `map`, `filter`, `forEach`
* Implementing a `ZipInputStream` extension `iterable()` with an explicit `Iterator` implementation.

## <a name="aula-06">Lesson 06 -  Logger</a>

* Distinguishing the role of `App` _domain_ `--->` `Logger` _utility_.
* Unit tests.
* Code coverage.
* Decouple the _output_ into a `Printer` interface.
* Implement `PrinterConsole` and `PrinterStringBuffer`.
* `class Logger(val out: Printer = PrinterConsole())`

## <a name="aula-07">Lesson 07 -  Logger and interface Getter</a>

* Refactor _Logger_ to avoid `if`/`else` validation on `log()` execution.
* Maintain _getters_ on `MutableMap<KClass<*>, List<Getter>>`
* `interface Getter {fun readAndPrint(target: Any) }`
* Distinct implementations: `createGetterProperties`, `createGetterFunctions`, ...

<a href="https://yuml.me/edit/64c173ef"><img src="logger.svg"></a>

## <a name="aula-10">Lesson 10 -  Annotations</a>

* [Annotations](https://kotlinlang.org/docs/annotations.html)

## <a name="aula-13">Lesson 13 -  Reflection Exercises</a>

* `fun KClass<*>.isSubclassOf(base: KClass<*>): Boolean`
* `fun KClass<*>.isSuperclassOf(derived: KClass<*>): Boolean`

<a href="http://yuml.me/preview/cb2e15bd"><img src="https://yuml.me/cb2e15bd.svg"></a>

1. You have to develop a `ComparerOrder(klass: KClass<Any>)` that implements
   [`Comparator`](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)
   and it is able to compare instances of type represented by `klass`, according
   to the properties which are **both**: `Comparable` and annotated with
   `Comparison`.
   Notice that you should compare respecting the order sepcified in annotation.
   Example:

<table>
<tr>
<td>

```kotlin
class Student (
  @Comparison(2) val nr:Int,
  val name: String,
  @Comparison(1) val nationality: String,
)
```

</td>
<td>

```kotlin
val s1 = Student(12000, "Ana", "pt")
val s2 = Student(14000, "Ana", "pt")
val s3 = Student(11000, "Ana", "en")
val cmp = ComparerOrder(Student::class)
assertTrue { cmp.compare(s1, s2) < 0 } // same nationality and 12000 is < 14000
assertTrue { cmp.compare(s2, s3) > 0 } // “pt” is > “en”
```

</td>
</tr>
</table>

2. You have to develop a `Comparer(klass: KClass<Any>)` that implements
   [`Comparator`](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)
   and it is able to compare instances of type represented by `klass`, according
   to the properties which are: `Comparable` **OR** annotated with
   a `Comparison` that specifies a `Comparator` for that property,
   according to the following example:
   
<table>
<tr>
<td>

```kotlin
class Person(
  val id: Int,
  val name: String,
  @Comparison(cmp = AddressByRoad::class) val address: Address,
  @Comparison(cmp = AccountByBalance::class) val account: Account) {
}

class AccountByBalance : Comparator<Account>{
  override fun compare(o1: Account, o2: Account): Int {
    return o1.balance.compareTo(o2.balance);
  }
}

class AddressByRoad : Comparator<Address> {
  override fun compare(o1: Address, o2: Address): Int {
    return o1.road.compareTo(o2.road)
  }
}
```

</td>
<td>

```kotlin
val p1 = Person(11000, "Ana", Address("Rua Amarela", 24), Account("FD3R", 9900))
val p2 = Person(11000, "Ana", Address("Rua Rosa", 24), Account("8YH5", 9900))
val p3 = Person(11000, "Ana", Address("Rua Rosa", 24), Account("JK2E", 100))
val p4 = Person(11000, "Ana", Address("Rua Rosa", 97), Account("BFR5", 100))
val p5 = Person(17000, "Ana", Address("Rua Rosa", 97), Account("BFR5", 100))
val cmp = Comparer<Person>(Person::class)

assertTrue { cmp.compare(p1, p2) < 0 } // Rua Amarela is < Rua Rosa
assertTrue { cmp.compare(p2, p3) > 0 } // 9900 is > 100
assertEquals(0, cmp.compare(p3, p4))   // All properties are equal
assertTrue { cmp.compare(p4, p5) < 0 } // 11000 is < 17000
```

</td>
</tr>
</table>

## <a name="aula-16">Lesson 16 - Dynamic code E.g. JavaPoet</a>

* JavaPoet API

<a href="http://yuml.me/edit/80894579"><img src="javapoet.svg"></a>

<a href="isel-LAE-2022-week6-meta-programming.pdf"><img src="isel-LAE-2022-week6-meta-programming.gif" width="300"></a>

## <a name="aula-17">Lesson 17 - `LoggerDynamic`</a>

* Refactoring Logger with new:
  * `GetterProperty` and `GetterFunction` implementations of interface `Getter`
  * `AbstactLogger` base class of `LoggerReflect` and `LoggerDynamic`
* Skeleton for `buildGetterProperty(klass: KClass<*>, prop: KProperty<*>)` that
  builds a custom implementation of `Getter` for given domain `klass` and
  property `prop`.
***
[**Homework 5**](homework#homework-05---loggerdynamic-20-4-2022)


## <a name="aula-20">Lesson 20 - `LoggerDynamic`</a>

* Finishing `buildGetterProperty()` and `buildGetterFunc()`.
* Finishing `LoggerDynamic` and unit tests.
***
* Benchmark - assess the relative performance
* Benchmark **!=** Unit Tests
* Minimize side effects: 
  - Garbage Collector may degrade performance => Run several iterations and discard most divergent results.
  - Optimizations may improve performance => Include warm-up.
  - Avoid IO 
  - Avoid extra tools such as IDE (e.g. InteliJ), gradle, or other => run directly on VM (e.g. `java`)
* JMH - Java Microbenchmark Harness.
* Benchmark tests annotated with `@Benchmark`.
* [JMH Gradle Plugin](https://github.com/melix/jmh-gradle-plugin)
* `gradlew jmhJar`
* `java -jar <path to JAR> -f 1 -wi 4 -i 4 -w 2 -r 2 -tu ms`:
  * `-f` - forks
  * `-wi` - warm-up iterations
  * `-i` - iterations
  * `-w` - each warm-up iteration duration
  * `-r` - each iteration duration
  * `-tu` - time unit
```
Benchmark                            Mode   Cnt     Score     Error   Units
benchLogSavingsAccountViaDynamic     thrpt    4  8511,015   254,220  ops/ms
benchLogSavingsAccountViaReflection  thrpt    4  4823,931   160,847  ops/ms
```
***
* Analyze bytecodes of `Getter` regarding `Object v = ((SavingsAccount) target).getBalance();`
* Equivalent to:
```java
long bal = ((SavingsAccount) target).getBalance();
Object v = bal; // IMPLICIT call to Long.valueOf(long)
```
* Primitive `<versus>` Reference types
* `int`, `long`, `double`, ... `<versus>` `Integer`, `Long`, `Double`, ...
* Local values in Stack `<versus>` Values in Heap.
* [_Autoboxing_](https://docs.oracle.com/javase/tutorial/java/data/autoboxing.html) is the automatic conversion that the Java compiler makes between the primitive types and their corresponding object wrapper classes.
* _unboxing_ - converting an object of a wrapper type (e.g. `Integer`) to its corresponding primitive (`int`) value is called .
***
[**Homework 6**](https://github.com/isel-leic-ave/lae-2021-22-sem2-i42d/wiki/homework#homework-06---exemplo-bytecodes-do-readandprint-2-5-2022)

## <a name="aula-23">Lesson 23 - Types and Objects at runtime</a>

* Categories of Types: 
  * **Value Types** (e.g. Primitive types, e.g. Java `int`, `long`, `double`,...)
  * **Reference Types** (e.g. `class`, `interface`,...)
* Values \<_versus_\> Objects (in Heap);
* Local variables managed on stack \<_versus_\> Objects managed on Heap by _Garbage Collector_
  * _Stack frame_ on function's execution => cleaned on function completion, including local variables.
  * Unreachable objects are candidates for _Garbage Collector_
* Object's **layout** and _header_ (containing type information):
  * _header_ is useful for operations such as `obj::class` (`<=>` `obj.getClass()` in Java)
* **Reference Types** are _instantiated_ in bytecodes with:
  * `new` - _Allocates_ storage on Heap, initializes space and the object's header, and returns the reference to newbie object.
  * `invokespecial` - Call to class `<init>` method (corresponding to constructor).
* Instantiating a refence type, e.g. `Student(765134, "Ze Manel")` may produce in bytecodes:
```
new           #8   // class Student
dup                // duplicates the value on top of the stack
...                // One load (push) for each parameter of <init> (constructor)
invokespecial #14  // Method Student."<init>"
```
* _Casting_ between reference types: 
  * upcasting in bytecodes it is only copying references, e.g. `aload_0` and `astore_1`
  * downcasting includes `checkcast` bytecode
* `checkcast` checks for compatibility (i.e. same type or subtype).
* `checkcast` throws `ClassCastException` on unsuccess, otherwise leaves the object's
reference on top of the stack.
***
* Primitive `<->` Reference: _boxing_ or _unboxing_:
  * There is no specific JVM bytecode for these conversions.
  * Supported in JVM through auxiliary functions (i.e. `valueOf()` and `<type>Value()`)
    of _Wrapper_ classes.
  * E.g. in .Net the IL language (`<=>` bytecodes) there are opcodes for `box` and `unbox`.
* Primitive Type `->` Reference: _boxing_ through `<Wrapper Type>.valueOf(primitive)`
  * e.g. `fun boxing(nr: Int) : Any { return nr }`
* Reference Type `->` Primitive: _unboxing_ through `<Wrapper>.<primitive>Value()`
  * e.g. `fun unboxing(nr: Int?) : Int { return nr ?: throw Exception("Null not supported for primitive Int!") }`

|Types|Java|Kotlin|
|----|----|---|
|Primitive|`int`, `long`, `double`, ...| `Int`, `Long`, `Double`, ...|
|Reference|`Integer`, `Long`, `Double`, ...| `Int?`, `Long?`, `Double?`, ...|

## <a name="aula-24">Lesson 24 - Optimizing `LoggerDynamic` to avoid boxing</a>

```java
Object v = ((SavingsAccount) target).getBalance(); // boxing: Integer.valueOf(...)
out.print("balance = " + v + ")");
```
* 1st approach - replace `Object` by `int`
```java
int v = ((SavingsAccount) target).getBalance();
out.print("balance = " + v + ")");
```
* Yet, the second statement still requires _boxing_ `v`.
* 2nd approach - overload `print(<primitive>)` for each primitive type:
```java
int v = ((SavingsAccount) target).getBalance();
out.print("balance = "); // invoke Printer::print(String)
out.print(v);            // invoke Printer::print(int)
out.print(")");          // invoke Printer::print(String)
```
* Speedup from 2x to 3x on `LoggerDynamic` for domain objects with primitive fields:
```
Benchmark                            Mode   Cnt     Score     Error   Units
benchLogSavingsAccountViaDynamic     thrpt    4  15069,625  7535,855  ops/ms
benchLogSavingsAccountViaReflection  thrpt    4   4705,736   753,258  ops/ms
```

## <a name="aula-26">Lesson 26 - Sequences, `Iterable` and Generics</a>

* [**Collection Pipeline**](https://martinfowler.com/articles/collection-pipeline/) -
  "_organize some computation as a sequence of operations which compose by taking
  a collection as output of one operation and feeding it into the next._"
  * e.g. **method chaining**: `sudents.filter(...).map(...).distinct(...).count()`
  * e.g. **nested function**: `count(distinct( map (... filter (...))))`
* Collection pipeline: 
  * `Data Source` `-->` `Intermediate Operation*` `-->` `Terminal Operation`
  * May have many _intermediate operations_.
  * After the _terminal operation_ we cannot chain any  intermediate operation.
* Similarities to SQL for relational data, e.g. `SELECT COUNT (DISTINCT ...) FROM ... WHERE ...`
* Distinguishing between: 
  * General-purpose language, e.g. Kotlin, Java C#,
  * Domain-specific languages, e.g. SQL, Linq, Jetpack Compose,
***
* **Query Example**: `From a students listing select the first surname starting with letter A of a student with number greater than 47000`.
* Divide and reorder requirements:
  * `From a students listing...` - _data source_
  * `... of a student with number greater than 47000` - - _intermediate operation_
  * `... surname ...` - _intermediate operation_
  * `... starting with letter A... ` - - _intermediate operation_
  * `... select the first...` - _terminal operation_
* One operation for each requirement:
```kotlin
File(…).readLines().parseCsv()  // List<Map<String, String>>
  .convertToStudent()           // List<Student>
  .whereNrGreaterThan(47000)    // List<Student>
  .convertToSurname()           // List<String>
  .whereStartsWith(“A”)         // List<String>
  .iterator().next()            // Select first occurence
```
* **Approach 1** problems:
  1. Eager processing overhead => traverses all elements regardless the number of selected items (i.e. first occurrence in this example).
  2. GC overhead => each intermediate operation stores all elements in an auxiliary `List` that is candidate for GC after operation's completion.
  3. Repeated code between `convert...` and `where...`
  4. Mixing _Domain_ and _Utility_ features
* **Approach 2** - implement generic methods `convert` and `where`:
  * `fun <T, R> Iterable<T>.convert(transform: (T) -> R): Iterable<R>`
  * `fun <T> Iterable<T>.where(predicate: (T) -> Boolean): Iterable<T>`
* Eager implementation of `select` similar to `mapTo` of Collections Extensions:
```kotlin
fun <T, R, C : MutableCollection<in R>> Iterable<T>.mapTo(destination: C, transform: (T) -> R): C {
    for (item in this)
        destination.add(transform(item))
    return destination
}
```
* Eager implementation of `filter` similar to `filterTo` of Collections Extensions:
```kotlin
public inline fun <T, C : MutableCollection<in T>> Iterable<T>.filterTo(destination: C, predicate: (T) -> Boolean): C {
    for (element in this)
        if (predicate(element))
           destination.add(element)
    return destination
}
```
***
* Slides [isel-LAE-2022-week9-sequences.pdf](isel-LAE-2022-week9-sequences.pdf)

## <a name="aula-27">Lesson 27 - Inline functions and Reified type parameters</a>

* **Approach 3** - Implement a generic auxiliary `toObject()`:
  * `fun <T : Any>  Map<String, String>.toObject(destination: KClass<T>) : T`
  * that replaces the use of `fun Map<String, String>.toStudent() : Student`
* _Type Erasure_:
  * Replace all type parameters in generic types with their bounds or `Object`
  * Insert type casts (i.e. bytecode `checkcast`) if necessary to preserve type safety.
* _Type Erasure_ and the need of parameter `destination: KClass<T>`
* Inline functions and [Reified type parameters](https://kotlinlang.org/docs/inline-functions.html#reified-type-parameters)
  to allow the use of `T::class`

## <a name="aula-27">Lesson 28 - `Iterable<T>` lazy implementation and Sequence `yield`</a>

* **Approach 4** -`Iterable<T>` lazy implementation of `convertLazy` and `filterLazy`
* Comparing the number of calls to `transform` between an _eager_ and _lazy_ pipeline.
* **Approach 5** - [sequence](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.sequences/sequence.html) builder that lazily yields values one by one.
```kotlin
fun <T, R> Sequence<T>.convert(transform: (T) -> R) = sequence {
    for (item in this@convert) {
        yield(transform(item))
    }
}
```
***
* Slides [isel-LAE-2022-week9-sequences.pdf](isel-LAE-2022-week9-sequences.pdf)



## <a name="aula-29">Lesson 29 - Exercises with lazy sequences</a>

1. `fun <T> Sequence<T>.concat(other: Sequence<T>) = Sequence<T>`
2. `fun <T : Any?> Sequence<T>.collapse() = Sequence<T>`
3. `fun <T> Sequence<T>.window(size: Int) = Sequence<Sequence<T>>`

## <a name="aula-32">Lesson 32 - Garbage Collection, `AutoCloseable` and `Cleaner`</a>

* [_Garbage
Collection_](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t2) - "_process of looking at **heap memory**, identifying which objects are **in use** and which are not, and deleting the **unused** objects._"
* Unused object, or _unreferenced_ object.
* In use object, or a _referenced_ object:
  * "_some part of your program still maintains a pointer to that object._"
  * Referenced by a _root_ or belongs to a graph with a _root_ reference.
  * _root reference_: 
    * _Local_ variables - stored in the stack of a thread.
    * _Static_ variables - belong to  the class type stored in _permanent_ generation.
* GC basic process: 1. _Marking_ and 2. _Deletion_.
* _Deletion_ approaches:
  * Normal Deletion => holds a list to free spaces. !! memory allocation slower !!
  *  Deletion with _Compacting_ => move referenced objects together ++ makes new memory allocation faster !!! longer garbage collection time !!!
* _Generational Garbage Collection_:
  * Most objects are short lived => GC is more effective in younger generations.
  * Enhance the performance
* [JVM Generations](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t3):
  * _Young Generation_ is where all new objects are allocated and aged.
  * _Old Generation_ is used to store long surviving objects.
  * _Permanent generation_ contains metadata, classes and methods.
* "_Stop the World_" events:
  * _minor garbage collection_ - collects the _young generation_.
  * _major garbage collection_ - collects the _old generation_.
* _Young Generation_ process: Eden, Survivor Space 0 and Survivor Space 1.
***
* [Finalization](https://www.oracle.com/technical-resources/articles/javase/finalization.html) - used to reclaim **_native resources_** associated with an object.
* Lifetime of a _finalizable_ object: 
  1. created
  2. unreachable 
  3. added to _finalization queue_ 
  4. _finalized_ (_closed_)
  5. GC deleted
* Finalization can delay the GC
* [Avoid Memory-Retention Problems When Subclassing](https://www.oracle.com/technical-resources/articles/javase/finalization.html)
* Demo `FileStream` keeping a handle to a native resource.
* Avoid using:
  * [`System.gc()`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/System.html#gc())
  * [`System.runFinalization()`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/System.html#runFinalization())
***
* [The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
* A _resource_ is an object that must be _closed_ after use.
* [Kotlin `use{}` extension](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/use.html)
***
* [`Cleaner`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ref/Cleaner.html) - manage cleaning actions.
*  Explicitly invoke the `clean()` method when the object is closed or no longer needed.
*  If the `close()` method is not called, the cleaning action is called by the `Cleaner`.

## <a name="aula-35">Lesson 35 - `Cleaner`</a>

* [`Cleaner`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ref/Cleaner.html) - manage cleaning actions.
   * `public Cleanable register(Object obj, Runnable action)` - Registers an object and a cleaning action, i.e. `Runnable`
   * `Cleanable` has a single method `clean()` that runs the cleaning action and unregisters the cleanable.
*  Explicitly invoke the `clean()` method when the object is closed or no longer needed.
*  If the `close()` method is not called, the cleaning action is called by the `Cleaner`.