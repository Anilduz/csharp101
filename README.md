# C# 101

[![CI](https://github.com/Anilduz/csharp101/actions/workflows/ci.yml/badge.svg)](https://github.com/Anilduz/csharp101/actions/workflows/ci.yml)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet)

Exercises from my first months with C#, written while following the [Patika.dev](https://www.patika.dev) C# path. Each folder is a small console app. Code comments are in Turkish. Everything has been moved to .NET 10 and builds as one solution.

🇹🇷 [Türkçe açıklama](#türkçe)

```bash
dotnet build
dotnet run --project basics/06-loops
```

## Basics

| Project | Topic |
|---|---|
| [00-hello-world](basics/00-hello-world) | Hello world |
| [01-variables](basics/01-variables) | Variables and built-in types |
| [02-operators](basics/02-operators) | Arithmetic, logical and comparison operators |
| [03-type-conversion](basics/03-type-conversion) | Casting, Convert, Parse, TryParse |
| [04-if-else](basics/04-if-else) | Conditionals |
| [05-switch-case](basics/05-switch-case) | switch statements |
| [06-loops](basics/06-loops) | for, while, foreach |
| [07-loops-2](basics/07-loops-2) | More loop exercises |
| [08-arrays](basics/08-arrays) | Arrays |
| [09-arrays-2](basics/09-arrays-2) | Array class methods |
| [10-methods](basics/10-methods) | Methods, ref and out |
| [11-method-overloading](basics/11-method-overloading) | Overloading |
| [12-extension-and-recursive-methods](basics/12-extension-and-recursive-methods) | Extension methods and recursion |
| [13-exception-handling](basics/13-exception-handling) | try/catch/finally |
| [14-datetime-and-math](basics/14-datetime-and-math) | DateTime and Math |
| [15-console-programming](basics/15-console-programming) | Console input and output |
| [16-string-methods](basics/16-string-methods) | String methods |
| [17-arraylist](basics/17-arraylist) | ArrayList |
| [18-generic-list](basics/18-generic-list) | List<T> |
| [19-dictionary](basics/19-dictionary) | Dictionary<TKey, TValue> |
| [20-struct](basics/20-struct) | Structs |
| [21-enum](basics/21-enum) | Enums |

## Object-oriented programming

| Project | Topic |
|---|---|
| [01-classes](oop/01-classes) | Classes and access modifiers |
| [02-classes-2](oop/02-classes-2) | Classes with constructors |
| [03-constructors](oop/03-constructors) | Constructors |
| [04-constructors-2](oop/04-constructors-2) | Constructor chaining |
| [05-static-members](oop/05-static-members) | Static classes and members |
| [06-encapsulation](oop/06-encapsulation) | Encapsulation with properties |
| [07-inheritance](oop/07-inheritance) | Inheritance |
| [08-polymorphism-and-sealed](oop/08-polymorphism-and-sealed) | Polymorphism, virtual/override, sealed |
| [09-abstract-classes](oop/09-abstract-classes) | Abstract classes |
| [10-interfaces](oop/10-interfaces) | Interfaces |
| [11-interfaces-2](oop/11-interfaces-2) | Interfaces vs abstract classes |

## Exercises

| Project | Topic |
|---|---|
| [phone-book](exercises/phone-book) | Console phone book: add, delete, update, list, search |
| [customer-account-calculator](exercises/customer-account-calculator) | Meal cost with tip and tax |
| [age-calculator](exercises/age-calculator) | Age from date of birth |
| [area-calculator](exercises/area-calculator) | Area and perimeter of shapes |
| [average-calculator](exercises/average-calculator) | Average of numbers |
| [absolute-square](exercises/absolute-square) | Sum of squares and absolute differences |
| [draw-circle](exercises/draw-circle) | Draw a circle in the console |
| [reverse-characters](exercises/reverse-characters) | Reverse a string character by character |
| [reverse-words](exercises/reverse-words) | Reverse a sentence |
| [consecutive-consonants](exercises/consecutive-consonants) | Detect consecutive consonants in words |
| [unique-random-array](exercises/unique-random-array) | Array of unique random numbers |

## Algorithm homework

| Project | Topic |
|---|---|
| [homework-1](algorithms/homework-1) | Print the even numbers among n inputs |
| [homework-2](algorithms/homework-2) | Numbers equal to or divisible by m |
| [homework-3](algorithms/homework-3) | Print words in reverse order |
| [homework-4](algorithms/homework-4) | Count words and letters in a sentence |
| [homework-5](algorithms/homework-5) | Split 20 numbers into primes and non-primes, with averages |
| [homework-6](algorithms/homework-6) | Average of the 3 largest and 3 smallest of 20 numbers |
| [homework-7](algorithms/homework-7) | Collect and sort the vowels in a sentence |

Sorting and tree notes: [insertion sort](algorithms/notes/insertion-sort.md), [merge sort](algorithms/notes/merge-sort.md), [binary search tree](algorithms/notes/binary-search-tree.md).

## Later work

- [dotnetcore](https://github.com/Anilduz/dotnetcore): Web API learning path
- [TurkishI.Analyzers](https://github.com/Anilduz/TurkishI.Analyzers), [OutboxKit](https://github.com/Anilduz/OutboxKit), [EdgeGate](https://github.com/Anilduz/EdgeGate)

## Türkçe

Bu repo, C# ile geçirdiğim ilk aylardaki alıştırmaları topluyor. [Patika.dev](https://www.patika.dev) C# patikasını takip ederken yazdım. Her klasör küçük bir konsol uygulaması, kod yorumları Türkçe. Hepsi .NET 10'a taşındı ve tek bir solution olarak derleniyor.

### İçerik

- **Temeller (`basics/`)**: Değişkenler, operatörler, tip dönüşümleri, koşullar, döngüler, diziler, metotlar (`ref`/`out`, overloading, extension ve recursive metotlar), exception handling, DateTime/Math, string metotları, ArrayList, `List<T>`, `Dictionary`, struct ve enum.
- **Nesne yönelimli programlama (`oop/`)**: Sınıflar ve erişim belirleyiciler, constructor'lar, static üyeler, kapsülleme, kalıtım, polymorphism ve `sealed`, abstract sınıflar, interface'ler.
- **Alıştırmalar (`exercises/`)**: Konsol rehber uygulaması, yaş/alan/ortalama hesaplayıcılar, string ters çevirme, ardışık sessiz harf tespiti gibi küçük problemler.
- **Algoritma ödevleri (`algorithms/`)**: Yedi ödev ve insertion sort, merge sort, binary search tree notları.

### Çalıştırma

```bash
dotnet build
dotnet run --project basics/06-loops
```

Sonraki çalışmalar için [dotnetcore](https://github.com/Anilduz/dotnetcore) (Web API öğrenme yolu) ile [TurkishI.Analyzers](https://github.com/Anilduz/TurkishI.Analyzers), [OutboxKit](https://github.com/Anilduz/OutboxKit) ve [EdgeGate](https://github.com/Anilduz/EdgeGate) repolarına bakabilirsiniz.
