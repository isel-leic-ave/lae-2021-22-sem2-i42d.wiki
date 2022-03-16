Share your code with user `fmcarvalho` in a private Github repository named `isel-lae-2122-your_number`.

## Homework 01 - Kotlin and Java interoperability (_7-3-2022_)

Implement the `Point.java` (equivalent to `Point.kt`) and use it in an `App.kt` program.

## Homework 02 - Kotlin Type System and Java interoperability (_8-3-2022_)

Consider the following definition of `Point` class and its client application `App`, both in Kotlin. Build, run `AppKt.class` and check its output.

Then, without changing any code of `App.kt`, replace the `Point.kt` with a new equivalent implementation of `Point.java` in Java, which maintains the same output when running `AppKt.class`.

<table>
<tr>
<td>

```kotlin
data class Point(val x: Int, val y: Int) {
    fun distance(other: Point = Point(0,0)) : Double {
        val dX = x - other.x
        val dY = y - other.y
        return sqrt((dX*dX + dY*dY).toDouble())
    }
}
```

</td>
<td>

```kotlin
fun main() {
    val p1 = Point(5, 7)
    val p2 = Point(3, 9)
    println("Distance $p1 to $p2 = ${p1.distance(p2)}")
    println("Distance $p1 to (0,0) = ${p1.distance()}")
}
```

</td>
</tr>
</table>

## Homework 03 - Kotlin Reflection (_14-3-2022_)

Implement a `fun inspectKlass(klass: KClass<*>)` that prints the qualified name of `klass`
followed by its properties and member functions.

1. For each function it should print its return type and parameters.

2. For each parameterless function it should present its invocation result through `call()`. For functions requiring a target instance (i.e. `this`) you should create an object with `createInstance()` of `KClass` and pass it to `call()`.


## Homework 04 - Kotlin Reflection, Logger (_15-3-2022_)

Implement `logFunctions(target: Any)` of `Logger` of lesson 6, to print the result
of parameterless functions calls on `target`.

Notice, you should only call functions that are declared in the `target` class
(i.e. not inherited) and without void (i.e. `Unit`) result.

Your implementation should pass the unit test
`testLogAccountPropertiesAndFunctions()`. Notice that for class `SavingsAccount`
of unit tests, the logger output should include the result of the function call `monthlyInterest()`, and also `balance` and `annualInterestRate`
properties, whose getters are also functions.



***
***

## Homework ...  - Reflection

Create a console application that prints the names of all types and their members names contained in `https://repo1.maven.org/maven2/com/squareup/javapoet/1.13.0/javapoet-1.13.0.jar`.

## Homework  ... - Reflection

Modify the `Logger` from lesson 5 to present only information of members annotated with `ToLog` _custom attribute_.

## Homework  ...  - Reflection

Modify the `Logger` from lesson 6 to present the `label` annotated in `ToLog` _custom attribute_ (if exists).

## Homework  ... - Reflection

No exemplo dado neste exercício considere as classes `Student` e `School`
definidas por:

 <table>
 <tr>
 <td>

```csharp
class Student {
  public int Nr { get; }
  public string Name { get; }
  public School School { get; }
  public string Nationality { get; }
  ...
}
```

</td>
<td>

```csharp
class School {
  public string Name { get; }
  public string Location { get; }
  public override bool Equals(object obj) { /* iguais se Name e Location iguais */ }
  ...
}
```

</td>
</tr>
</table>

Dada `interface IEquality {bool AreEqual(object x, object y);}`,
implemente a classe `Equality` que implementa a interface `IEquality` e
considera dois objectos iguais quando as **propriedades** com o nome passado ao
construtor forem iguais entre os objectos `x` e `y`, conforme apresentado no exemplo
seguinte.
(defina `Equality` com um construtor `public Equality(Type entity, params [] props)`)

```csharp
...
IEquality eq1 = new Equality(typeof(Student), "Nr", "Name", "School");
bool res1 = eq1.AreEqual(s1, s2); // res1 = true se s1 e s2 tiverem o mesmo Nr, Name e School
IEquality eq2 = new Equality(typeof(Student), "Nr", "Nationality");
bool res2 = eq2.AreEqual(s1, s2); // res2 = true se s1 e s2 tiverem o mesmo Nr e Nationality
```

## Homework  ...  - Reflection and Annotations

No exemplo dado neste exercício considere a classe `Student` definida por:


```csharp
class Student {
  [Comparison(2)] int nr;             // int é IComparable
  string name;                        // string é IComparable
  [Comparison(1)] string nationality; // string é IComparable
  ...
}
```

Dada a definição da interface 
`IComparer` (`interface IComparer { int Compare(object x, object y); }`),
implemente a classe `Comparator` que implementa `IComparer` e cujo método
`Compare` compara dois objectos retornando um valor que indica quando um é
menor, igual ou maior que o outro.

Use como critério de comparação os valores dos **campos** anotados com o _custom attribute_
`ComparisonAttribute` e que sejam do tipo `IComparable`
(`interface IComparable{int CompareTo(object obj)}`).
Implemente também o _custom attribute_ `ComparisonAttribute`.

```csharp
Student s1 = new Student(12000, "Ana", "pt");
Student s2 = new Student(14000, "Ana", "pt");
Student s3 = new Student(11000, "Ana", "en");
IComparer cmp = new Comparator(typeof(Student)); // Usa como critérios: 1o nationality e 2o nr
int res1 = cmp.Compare(s1, s2); // res < 0 porque têm a mesma nationality e 12000 é menor que 14000
int res2 = cmp.Compare(s2, s3); // res > 0 porque “pt” é maior que “en”
```

## Homework  ...  - Reflection and Annotations

Na continuação do exercício anterior implemente uma nova classe `Comparator`
que usa como critério de comparação os valores dos **campos** que
verifiquem uma das condições:
*	Ser do tipo `IComparable`. 
*	Estar anotados com o custom attribute `ComparisonAttribute`.

O atributo `ComparisonAttribute` recebe o critério de comparação por parâmetro
correspondente ao tipo de uma classe que implementa a interface `IComparer`.
Exemplo:

```csharp
class Student {
  int nr;             // int é IComparable
  string name;        // string é IComparable
  [Comparison(typeof(AdressByStreet))] Address a; // Address NÃO é IComparable
  [Comparison(typeof(AccountByBalance))] Account acc; // Account NÃO é IComparable
  ...
}
```

Neste caso, a classe `AdressByStreet` define um critério de comparação com o comportamento:

```csharp
((Address) x).street.CompareTo(((Address) y).street)
```

Considere o exemplo dos seguintes resultados de comparação de instâncias de `Student`:

```csharp
Student s1 = new Student(14000, "Ana", new Adress("Rua Amarela", 24), new Account(9900));
Student s2 = new Student(14000, "Ana", new Adress("Rua Rosa", 24), new Account(9900));
Student s3 = new Student(14000, "Ana", new Adress("Rua Rosa", 24), new Account(100));
Student s4 = new Student(14000, "Ana", new Adress("Rua Rosa", 97), new Account(100));
IComparer cmp = new Comparer(typeof(Student)); 
int res1 = cmp.Compare(s1, s2); // res < 0 porque Rua Amarela é menor que Rua Rosa
int res2 = cmp.Compare(s2, s3); // res > 0 porque 9900 é maior que 100
int res3 = cmp.Compare(s3, s4); // res = 0 porque os critérios de comparação de todos os campos dão 0 
```
