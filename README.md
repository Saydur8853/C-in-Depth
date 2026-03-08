# C# in Depth (Bangla Study Guide)

এই গাইড দিয়ে আমরা `C# in Depth` বইটা ধাপে ধাপে বাংলায় শিখব।

## Chapter-wise Markdown Files
- Index: [Bangla-Chapters/README.md](./Bangla-Chapters/README.md)
- Chapter 1: [Bangla-Chapters/Chapter-01.md](./Bangla-Chapters/Chapter-01.md)
- Chapter 2: [Bangla-Chapters/Chapter-02.md](./Bangla-Chapters/Chapter-02.md)

## কীভাবে পড়ব
- আমরা বইয়ের মূল লেখা হুবহু অনুবাদ করব না; কনসেপ্ট-ভিত্তিক Bangla explanation + code walkthrough করব।
- প্রতি অধ্যায়ে থাকবে:
  - Core idea
  - গুরুত্বপূর্ণ কনসেপ্ট
  - ছোট code practice
  - Revision checklist

## অধ্যায়ভিত্তিক রোডম্যাপ
1. Chapter 1: C# 1 থেকে C# 3.0 তে বিবর্তন (big picture)
2. Chapter 2: C# 2 এর core features (delegate, nullable, anonymous type basics)
3. Chapter 3: Generics গভীরে
4. Chapter 4: Nullable value types ও related আচরণ
5. Chapter 5: Delegates, anonymous methods, captured variables
6. Chapter 6: Iterators ও `yield`
7. Chapter 7: C# 3.0 language extras
8. Chapter 8: Implicitly typed local variable, object/collection initializer, anonymous types
9. Chapter 9: Lambda expressions ও expression trees
10. Chapter 10: Extension methods
11. Chapter 11: Query expressions (LINQ to Objects)
12. Chapter 12: LINQ beyond objects (providers, XML, SQL, parallel, etc.)

---

## Chapter 1 (বাংলা ক্লাস)

### 1) Chapter Goal
Chapter 1 এর লক্ষ্য হলো দেখানো: C# language কেন evolve করেছে, এবং নতুন feature গুলো কী problem solve করে।

### 2) Big Picture
- C# 1: verbose code, non-generic collection (`ArrayList`), manual casting
- C# 2: generics + delegates improve type safety
- C# 3: lambda + LINQ code কে concise এবং expressive করে

### 3) Core Concepts (সহজ ভাষায়)
- `ArrayList` সমস্যা: সবকিছু `object` হিসাবে যায়, runtime casting লাগে, bug হওয়ার chance বেশি
- `List<T>` সুবিধা: compile-time type safety
- Delegate / lambda: behavior (function) parameter হিসেবে pass করা যায়
- LINQ: data filtering/ordering/joining readable query style এ করা যায়

### 4) Mini Example (Before vs After)
```csharp
// পুরনো ধাঁচ (conceptual)
ArrayList list = new ArrayList();
list.Add("Mina");
string name = (string)list[0]; // cast দরকার

// আধুনিক ধাঁচ
List<string> names = new List<string> { "Mina", "Rafi", "Siam" };
var result = names.Where(n => n.Length >= 4)
                  .OrderBy(n => n)
                  .ToList();
```

### 5) Chapter 1 Practice
1. `ArrayList` vs `List<int>` দিয়ে একই কাজ লিখে পার্থক্য দেখো।
2. Delegate style filtering এবং lambda style filtering দুইভাবে লিখো।
3. একটি `List<Product>` নিয়ে LINQ দিয়ে:
   - price filter
   - name sort
   - unknown price items আলাদা করো

### 6) Chapter 1 Checklist
- আমি কি explain করতে পারি কেন generics দরকার?
- আমি কি delegate আর lambda এর সম্পর্ক বুঝি?
- আমি কি basic LINQ query লিখতে পারি?

---

## Chapter 1 as Story (গল্পে গল্পে শেখা)

ধরো, তুমি একটা ছোট সফটওয়্যার কোম্পানিতে নতুন join করেছ।  
তোমার টিম লিড বলল: “আমাদের পুরনো C# কোডটা একটু clean করে দাও।”

### Scene 1: পুরনো অফিস, পুরনো কোড
তুমি প্রথম ফাইল খুলে দেখলে `ArrayList`।
সব কিছু `object` হিসেবে রাখা হচ্ছে।  
তুমি ভাবলে: “ঠিক আছে, কাজ তো হচ্ছে।”  
কিন্তু কিছুক্ষণ পর crash:
- কেউ `string` রেখেছে
- তুমি `int` ধরে cast করেছ
- runtime exception

এখানেই Chapter 1-এর প্রথম শিক্ষা:
`ArrayList` তোমাকে compile time-এ protect করে না।

### Scene 2: নতুন দরজা - Generics
সিনিয়র dev এসে বলল: “`List<T>` use করো।”
তুমি `List<int>` লিখলে, compiler বলল:
- ভুল type add করা যাবে না
- cast লাগবে না
- code cleaner

তুমি বুঝলে, language evolve হয় শুধু style-এর জন্য না, bug কমানোর জন্য।

### Scene 3: filter করার ক্লান্তি
এখন তোমাকে বলা হলো: “price 1000-এর বেশি product দেখাও।”
পুরনো style:
- loop
- if
- temp list
- অনেক boilerplate

তুমি 20 লাইন লিখে ফেললে।
পাশের dev 1 লাইনে লিখে দিল:
`products.Where(p => p.Price > 1000)`

তুমি জিজ্ঞেস করলে: “এত ছোট করে কীভাবে?”
উত্তর: delegate/lambda + LINQ।

### Scene 4: আচরণের প্যাকেট
আগে তুমি method লিখে call করতে।
এখন তুমি behavior pass করছ:
- “এই rule দিয়ে filter করো”
- “এই rule দিয়ে sort করো”

এই behavior-passing এর নাম delegate world।
আর concise syntax হচ্ছে lambda।

### Scene 5: LINQ - রান্নাঘরের pipeline
সিনিয়র বলল:
“Data query মানে রান্না:
- `Where` = বাছাই
- `OrderBy` = সাজানো
- `Select` = পরিবেশন”

তুমি লিখলে:
`products.Where(...).OrderBy(...).Select(...)`

হঠাৎ তোমার মাথায় বসে গেল:
LINQ আসলে step-by-step clean thought process।

### Scene 6: একটা লুকানো টুইস্ট (Deferred Execution)
তুমি query লিখে ভাবলে “কাজ হয়ে গেছে”।
কিন্তু আসলে query তখনও execute হয়নি।  
`ToList()` বা `foreach` এ গিয়ে execute হলো।

মানে:
- query লেখা আর query চালানো একই সময় নাও হতে পারে।

ইন্টারভিউতে এটাই tricky প্রশ্ন হয়।

### Scene 7: Interview room
Interviewer জিজ্ঞেস করল:
“Why did C# move from old collections + loops to generics + LINQ?”

তোমার গল্পভিত্তিক উত্তর:
1. Old style বেশি error-prone (`ArrayList`, casting, runtime crash)  
2. Generics দিল compile-time safety + less boxing  
3. Delegates/lambda দিল behavior-as-data  
4. LINQ দিল readable, composable query model  
5. Deferred execution বুঝলে real-world bug avoid করা যায়

Interviewer হাসল: “Good. You understand not only syntax, but design intent.”

### Story Moral (এক লাইনে Chapter 1)
C# evolution = কম bug + কম boilerplate + বেশি readable intent-driven code।

---

## Chapter 1 Deep Dive (Interview Focus)

### A) Interview Narrative: 90-second answer
ইন্টারভিউতে Chapter 1 explain করার সবচেয়ে ভালো ফরম্যাট:
1. Problem in old C#:
   - Non-generic collection (`ArrayList`) type-safe না
   - Runtime cast দরকার, runtime exception risk
   - Verbose loop/filter/sort logic
2. Language evolution:
   - C# 2: `List<T>`, delegates, anonymous method
   - C# 3: lambda, extension method, LINQ
3. Business impact:
   - কম bug (compile-time checks)
   - কম boilerplate code
   - readable query logic => maintainability better

### B) `ArrayList` vs `List<T>` গভীরভাবে
- `ArrayList` internally `object` store করে।
- Value type (যেমন `int`) দিলে boxing হয়; আবার নিতে গেলে unboxing।
- ভুল cast করলে runtime এ crash করবে।
- `List<T>` compile time এ type check করে, তাই ভুল type add-ই করা যায় না।

Interview line:
`List<T>` শুধু syntax improvement না, এটা correctness + performance improvement (boxing কমে)।

### C) Delegate, Anonymous Method, Lambda: evolution chain
- Step 1: named method + delegate instance
- Step 2: anonymous method (`delegate(...) { ... }`)
- Step 3: lambda (`x => ...`)

এগুলো তিনটিই আসলে behavior pass করার টেকনিক। Lambda syntax concise, কিন্তু delegate model একই থাকে।

### D) LINQ কেন game changer
LINQ introduces:
- Declarative style (what to do) instead of imperative steps (how to do)
- Composable query pipeline (`Where -> OrderBy -> Select`)
- Uniform API over different data sources (`IEnumerable<T>` / `IQueryable<T>`)

Interview trap:
- LINQ সবসময় faster না; কিন্তু clarity ও correctness অনেক ক্ষেত্রে better।

### E) Deferred Execution (must-know interview topic)
অনেক LINQ operator (`Where`, `Select`) query তৈরি করে, সাথে সাথে execute করে না।
Execution হয় যখন enumerate করা হয় (`foreach`, `ToList()`, `Count()` ইত্যাদি)।

```csharp
var adults = people.Where(p => p.Age >= 18); // এখনো execute হয়নি
people.Add(new Person { Name = "New", Age = 22 });
var list = adults.ToList(); // এখানে execute হবে, নতুন data include হতে পারে
```

Interview follow-up:
- Snapshot চাইলে `ToList()` দিয়ে materialize করো।
- Live query behavior চাইলে deferred রাখো।

### F) Closure / Captured Variable (basic intro from Chapter 1 angle)
Lambda outer variable capture করতে পারে।

```csharp
int min = 10;
var filtered = numbers.Where(x => x >= min);
min = 20;
var result = filtered.ToList(); // min=20 ব্যবহার হবে (deferred execution + capture)
```

এখানে দুইটা concept একসাথে:
- closure capture
- deferred execution timing

### G) IEnumerable vs IQueryable (high-level)
- `IEnumerable<T>`: in-memory objects, LINQ to Objects
- `IQueryable<T>`: expression tree তৈরি করে provider (SQL, remote source) এ translate হতে পারে

Chapter 1 interview level এ high-level enough, details Chapter 9/12 এ।

### H) Complexity awareness (practical interview edge)
`Where().OrderBy().Take()` pipeline এ:
- `Where` linear scan O(n)
- `OrderBy` typically O(n log n)
- data size বড় হলে ordering cost dominant

Good answer pattern:
“Readable LINQ লিখব, তারপর profiler/data-size অনুযায়ী optimize করব।”

### I) Common interview mistakes
- “var মানে dynamic” বলা (ভুল)
- “LINQ সবসময় eager” বলা (ভুল)
- “List<T> আর ArrayList only syntax difference” বলা (ভুল)
- Query multiple times enumerate হচ্ছে কি না না দেখা

### J) Interview Q&A (Bangla short answers)
1. `var` কি runtime type?
   - না। compile time এ type infer হয়; পরে fixed type।
2. `IEnumerable<T>` আর `List<T>` পার্থক্য?
   - `IEnumerable<T>` শুধু enumeration contract; `List<T>` concrete resizable collection।
3. Lambda কি delegate object বানায়?
   - Context অনুযায়ী delegate বা expression tree তে convert হতে পারে।
4. LINQ query কবে execute হয়?
   - Enumeration/materialization সময়।
5. `ToList()` কেন use করি?
   - Query result snapshot নিতে, multiple enumeration avoid করতে, immediate execution চাইলে।

### K) Practical drills (Interview-ready)
1. একই filtering কাজ 3 ভাবে লেখো:
   - loop
   - delegate
   - lambda + LINQ
2. `ArrayList` code কে `List<T>` এ refactor করো এবং boxing/casting explain করো।
3. deferred execution demo code লিখে expected output আগে predict করো, তারপর run করে verify করো।
4. query 2 বার enumerate করলে performance impact কী হয় দেখো (`Count()` + `ToList()` case)।

### L) Self-test (Yes/No)
- আমি কি 1 মিনিটে C# evolution explain করতে পারি?
- আমি কি বলতে পারি কেন generics interview-এ “safety + perf” দুটোই?
- আমি কি deferred execution with closure example whiteboard-এ লিখতে পারি?
- আমি কি `var` বনাম `dynamic` clearভাবে explain করতে পারি?

---

## Chapter 1 Interview Question Bank (Basic + Tricky + Advanced)

নিচের Q&A গুলো short-model answer style এ দেয়া হলো, যেন তুমি interview-তে দ্রুত structured উত্তর দিতে পারো।

### Part 1: Core Concept Questions
1. প্রশ্ন: Chapter 1-এর মূল message কী?
   উত্তর: C# language evolution হয়েছে readability, type-safety, এবং productivity বাড়ানোর জন্য।

2. প্রশ্ন: C# 1 style code-এর প্রধান limitation কী ছিল?
   উত্তর: বেশি boilerplate, non-generic collections, runtime casting risk।

3. প্রশ্ন: `ArrayList` কেন problem তৈরি করে?
   উত্তর: এটা `object` store করে, তাই cast লাগে এবং runtime error হওয়ার chance বাড়ে।

4. প্রশ্ন: `List<T>` কী solve করে?
   উত্তর: compile-time type safety, কম casting, clearer intent।

5. প্রশ্ন: `List<T>` performance কীভাবে improve করে?
   উত্তর: value type ক্ষেত্রে boxing/unboxing কমিয়ে।

6. প্রশ্ন: Delegate কী?
   উত্তর: method reference ধারণ করার type-safe function pointer।

7. প্রশ্ন: Delegate কেন গুরুত্বপূর্ণ?
   উত্তর: behavior parameter হিসেবে pass করে reusable logic বানানো যায়।

8. প্রশ্ন: Anonymous method কী?
   উত্তর: named method ছাড়া inline method body লেখা।

9. প্রশ্ন: Lambda কী?
   উত্তর: anonymous function লেখার compact syntax।

10. প্রশ্ন: Lambda আর delegate relation কী?
    উত্তর: lambda compile হয়ে delegate (বা expression tree) target-এ bind হয়।

11. প্রশ্ন: LINQ কী?
    উত্তর: data query করার unified, declarative programming model।

12. প্রশ্ন: Declarative vs Imperative?
    উত্তর: declarative বলে কী চাই; imperative বলে step-by-step কীভাবে করতে হবে।

13. প্রশ্ন: LINQ pipeline বলতে কী বোঝায়?
    উত্তর: chained operators, যেমন `Where -> OrderBy -> Select`।

14. প্রশ্ন: LINQ কি শুধু SQL-like syntax?
    উত্তর: না, method syntax-ও equal গুরুত্বপূর্ণ।

15. প্রশ্ন: Chapter 1 interview-এ business impact কীভাবে বলবে?
    উত্তর: readability বাড়ে, defects কমে, maintenance সহজ হয়।

### Part 2: `var`, Type Inference, Common Traps
16. প্রশ্ন: `var` কি dynamic typing?
    উত্তর: না। `var` compile-time type inference; runtime type dynamic হয় না।

17. প্রশ্ন: `var x = null;` কেন invalid?
    উত্তর: compiler type infer করতে পারে না।

18. প্রশ্ন: `var` কি readability খারাপ করে?
    উত্তর: context-dependent; obvious type হলে ভালো, ambiguous হলে explicit type better।

19. প্রশ্ন: `var` কি IL-এ আলাদা type?
    উত্তর: না, compile হওয়ার পর concrete type-ই থাকে।

20. প্রশ্ন: `var` আর `object` একই?
    উত্তর: না। `var` inferred concrete type, `object` explicitly base type।

### Part 3: Deferred Execution / Execution Semantics
21. প্রশ্ন: Deferred execution কী?
    উত্তর: query define করা আর execute করা ভিন্ন সময় হওয়া।

22. প্রশ্ন: কোন operator সাধারণত deferred?
    উত্তর: `Where`, `Select`, `OrderBy` (enumeration না হওয়া পর্যন্ত)।

23. প্রশ্ন: Immediate execution operator উদাহরণ?
    উত্তর: `ToList`, `ToArray`, `Count`, `First`।

24. প্রশ্ন: Deferred execution-এর সুবিধা?
    উত্তর: composability, lazy processing, unnecessary work avoid।

25. প্রশ্ন: Deferred execution-এর ঝুঁকি?
    উত্তর: source data পরে বদলালে resultও বদলে যেতে পারে।

26. প্রশ্ন: Query multiple enumeration কেন সমস্যা?
    উত্তর: repeated compute cost, side effects থাকলে unexpected behavior।

27. প্রশ্ন: Multiple enumeration avoid কীভাবে?
    উত্তর: একবার `ToList()` করে materialize করে reuse।

28. প্রশ্ন: `OrderBy` deferred হলেও enumerate time-এ কী হয়?
    উত্তর: সাধারণত enumerate শুরুতে full sort করতে source consume করে।

29. প্রশ্ন: `Take(1)` কি সবসময় fast?
    উত্তর: `Where(...).Take(1)` প্রায়ই early-stop করে, কিন্তু `OrderBy(...).Take(1)` sort cost থাকতে পারে।

30. প্রশ্ন: Interview-এ deferred execution explain করার best line?
    উত্তর: “Query is a recipe; execution happens when you start serving it.”

### Part 4: Closure / Captured Variable Tricky Questions
31. প্রশ্ন: Closure কী?
    উত্তর: lambda outer scope variable capture করে রাখার mechanism।

32. প্রশ্ন: Captured variable value কখন evaluate হয়?
    উত্তর: সাধারণত execution সময়, declaration সময় না।

33. প্রশ্ন: কেন loop variable capture bug হয়?
    উত্তর: সব lambda একই variable instance capture করতে পারে।

34. প্রশ্ন: Fix কী?
    উত্তর: loop-এর ভিতরে local copy তৈরি করে সেটা capture করা।

35. প্রশ্ন: Closure memory impact কী?
    উত্তর: captured variable lifetime extend হয়; unintended allocation হতে পারে।

36. প্রশ্ন: Deferred + closure combo কেন tricky?
    উত্তর: query later execute হলে changed outer state reflect করতে পারে।

### Part 5: IEnumerable vs IQueryable (High-value Interview Zone)
37. প্রশ্ন: `IEnumerable<T>` কী?
    উত্তর: in-memory iteration contract; delegates দিয়ে local execution।

38. প্রশ্ন: `IQueryable<T>` কী?
    উত্তর: expression tree-based query model যা provider translate করতে পারে।

39. প্রশ্ন: `Where` on `IEnumerable<T>` vs `IQueryable<T>` পার্থক্য?
    উত্তর: প্রথমটি delegate execute করে; দ্বিতীয়টি expression build করে provider-এ দেয়।

40. প্রশ্ন: কেন এটা interview-এ জিজ্ঞেস করে?
    উত্তর: candidate query translation boundary বোঝে কিনা যাচাই করতে।

41. প্রশ্ন: `AsEnumerable()` কেন use করি?
    উত্তর: query provider translation থেকে local LINQ execution-এ switch করতে।

42. প্রশ্ন: ভুল pattern: early `ToList()`?
    উত্তর: database থেকে অতিরিক্ত data pull হয়ে performance degrade হতে পারে।

### Part 6: Design and Code Quality Questions
43. প্রশ্ন: LINQ সবসময় best choice?
    উত্তর: না। readability ভালো হলে use; hot path-এ profiling ভিত্তিতে optimize।

44. প্রশ্ন: Long LINQ chain কিভাবে readable রাখবে?
    উত্তর: step-wise variable naming, focused selectors, ছোট projection objects।

45. প্রশ্ন: Side effects inside LINQ predicate কেন খারাপ?
    উত্তর: predictability কমে; repeated enumeration-এ inconsistent ফল আসতে পারে।

46. প্রশ্ন: Query comprehension syntax vs method syntax?
    উত্তর: দুটো equivalent; complex joins/grouping-এ query syntax readable হতে পারে।

47. প্রশ্ন: LINQ debugging strategy?
    উত্তর: stage-wise materialize করে intermediate results inspect।

48. প্রশ্ন: Testability কীভাবে বাড়বে?
    উত্তর: pure predicates/selectors আলাদা method করে unit test।

### Part 7: Performance and Complexity Questions
49. প্রশ্ন: `Where` time complexity?
    উত্তর: সাধারণত O(n)।

50. প্রশ্ন: `OrderBy` complexity?
    উত্তর: সাধারণত O(n log n)।

51. প্রশ্ন: `Any()` vs `Count() > 0`?
    উত্তর: existence check-এ `Any()` better; early exit করতে পারে।

52. প্রশ্ন: `First()` vs `FirstOrDefault()`?
    উত্তর: `First()` empty sequence-এ exception; `FirstOrDefault()` default return করে।

53. প্রশ্ন: `Single()` কেন risky?
    উত্তর: 0 বা 1-এর বেশি হলে exception; invariant নিশ্চিত হলে use।

54. প্রশ্ন: `Select` projection benefit?
    উত্তর: প্রয়োজনীয় fields-এ data shape reduce; memory/work কমে।

55. প্রশ্ন: Repeated sort avoid কীভাবে?
    উত্তর: sorted result materialize করে reuse।

### Part 8: Advanced Tricky Scenarios
56. প্রশ্ন: একই query 2 বার enumerate করলে result বদলাতে পারে?
    উত্তর: হ্যাঁ, source mutable হলে এবং query deferred হলে বদলাতে পারে।

57. প্রশ্ন: Thread-safe কি LINQ query?
    উত্তর: নিজে thread-safety guarantee দেয় না; source collection behavior critical।

58. প্রশ্ন: Null handling in LINQ interview answer?
    উত্তর: source null-check, selector null-safe pattern, প্রয়োজন হলে null-coalescing।

59. প্রশ্ন: Exception inside predicate কোথায় throw হবে?
    উত্তর: enumeration সময়, query construction সময় না।

60. প্রশ্ন: Why “query is data” mindset useful?
    উত্তর: composition, reuse, deferred optimization, cleaner abstraction।

61. প্রশ্ন: `Func<T, bool>` আর predicate method choice?
    উত্তর: inline lambda concise; reusable logic হলে named method বেশি readable/testable।

62. প্রশ্ন: Large object graph query-তে risk?
    উত্তর: over-fetching, repeated traversal, hidden allocation pressure।

63. প্রশ্ন: Interview-এ “LINQ slow” comment কিভাবে handle করবে?
    উত্তর: blanket statement reject; benchmark/profile contextে compare করতে হবে।

64. প্রশ্ন: “Readable but efficient” answer template?
    উত্তর: “First correct and clear LINQ, then measure, then optimize targeted hotspot.”

65. প্রশ্ন: Legacy code migration plan কী?
    উত্তর: risky casts remove -> generics introduce -> tests -> targeted LINQ refactor।

### Part 9: Rapid Fire (One-line Answers)
66. প্রশ্ন: Boxing কী?
    উত্তর: value type কে object/reference wrapper এ convert করা।

67. প্রশ্ন: Unboxing কী?
    উত্তর: boxed object থেকে আবার value type extract করা।

68. প্রশ্ন: Compile-time safety লাভ?
    উত্তর: bug early ধরতে পারা, runtime surprises কমানো।

69. প্রশ্ন: Query composition কী?
    উত্তর: existing query-এর উপর নতুন filter/projection layer করা।

70. প্রশ্ন: Materialization কী?
    উত্তর: deferred query result concrete collection-এ আনা (`ToList`)।

71. প্রশ্ন: Predicate কী?
    উত্তর: boolean-returning condition function।

72. প্রশ্ন: Projection কী?
    উত্তর: এক data shape থেকে অন্য shape-এ map করা (`Select`)।

73. প্রশ্ন: Stable interview tip?
    উত্তর: syntax না, tradeoff explain করো।

74. প্রশ্ন: Chapter 1 থেকে top 3 must-know?
    উত্তর: generics value, delegate/lambda model, deferred execution।

75. প্রশ্ন: One-line Chapter 1 summary?
    উত্তর: C# evolved from verbose unsafe patterns to expressive type-safe querying.

### Part 10: Mock Interview Prompts (নিজে প্র্যাকটিস করার জন্য)
1. “Explain C# evolution to a junior in 2 minutes.”
2. “Show a bug caused by `ArrayList` and fix it with generics.”
3. “Write three versions of product filtering: loop, delegate, lambda.”
4. “Demonstrate deferred execution with mutable source.”
5. “Explain when to call `ToList()` and when not to.”
6. “Differentiate `IEnumerable` and `IQueryable` without database details.”
7. “Refactor unreadable LINQ chain to production-grade readable form.”
8. “Defend LINQ performance in a high-traffic API discussion.”
9. “Show closure capture pitfall and safe fix.”
10. “Answer: `var` is not dynamic - prove with example.”

---

## Next Class
পরের ধাপে আমি Chapter 2 বাংলায় পড়াব:
- Delegates পরিষ্কারভাবে
- Covariance/contravariance intuition
- Nullable ও anonymous type basics

চাইলে আমি পরের message-এ Chapter 2 শুরু করে দিতে পারি।

---

## Chapter 2 (বাংলা ক্লাস): Core C# 2 Features

### 1) Chapter Goal
Chapter 2-এ আমরা C# 2-এর foundation features বুঝব, যেগুলো পরের chapter গুলোর base:
- Delegates (behavior pass করা)
- Variance intuition
- Nullable value types
- Anonymous types-এর basic idea

### 2) Delegates: সহজভাবে
Delegate হলো type-safe method reference।

```csharp
Func<int, int, int> add = (a, b) => a + b;
int result = add(2, 3); // 5
```

Key points:
- method কে data-এর মতো pass করা যায়
- callback/event/filtering এ heavily use হয়
- `Func<>` এবং `Action<>` generic delegates interview-এ খুব common

### 3) Variance Intuition (high-level)
- Covariance: “more derived” কে “less derived” হিসেবে ব্যবহার করা যায় (return side)
- Contravariance: “less derived” accept করে “more derived” call handle করা যায় (parameter side)

Quick interview line:
“Covariance helps output side, contravariance helps input side.”

### 4) Nullable Value Types (`int?`)
Value types default-এ null নিতে পারে না।  
`Nullable<T>` (`int?`) use করে null represent করা যায়।

```csharp
int? age = null;
int safeAge = age ?? 0;
```

Must know:
- `HasValue`, `Value`
- null-coalescing `??`
- lifted operators (যেমন `int? + int?`)

### 5) Anonymous Types (intro-level)
Compiler generated read-only property object, usually projection-এ use হয়।

```csharp
var person = new { Name = "Rafi", Age = 30 };
```

Note:
- same property names/order/type হলে anonymous type shape same হতে পারে (within assembly)
- mostly local scope usage

### 6) Interview Tricky Points
1. Delegate invocation exception handling:
   - multicast delegate-এ target method exception দিলে invocation stop হতে পারে।
2. Nullable arithmetic:
   - operand null হলে অনেক operation result null হয়।
3. `var` with anonymous type:
   - explicit type নাম দিতে পারো না, তাই `var` practically required।
4. Boxing with nullable:
   - `int? x = null; object o = x;` => `o` null হবে।
5. Delegate vs interface:
   - single behavior pass করতে delegate cleaner; rich contract দরকার হলে interface।

### 7) Chapter 2 Practice
1. `Func<int, bool>` দিয়ে even/odd filter লিখো।
2. `Action<string>` দিয়ে logging callback demo বানাও।
3. nullable input নিয়ে safe calculator function লিখো (`int? a, int? b`)।
4. list projection করে anonymous type list বানাও: `{ Name, IsAdult }`।
5. covariance/contravariance intuition explain করতে ছোট class hierarchy example বানাও।

### 8) Chapter 2 Interview Q&A (Short)
1. প্রশ্ন: কেন delegates important?
   উত্তর: behavior parameterize করে reusable, extensible code লেখা যায়।
2. প্রশ্ন: `Func<>` আর `Action<>` difference?
   উত্তর: `Func` return করে; `Action` return করে না (`void`)।
3. প্রশ্ন: `Predicate<T>` কী?
   উত্তর: `T -> bool` signature-এর delegate type।
4. প্রশ্ন: `int` আর `int?` difference?
   উত্তর: `int?` null represent করতে পারে।
5. প্রশ্ন: nullable default value extraction কীভাবে?
   উত্তর: `??` operator।
6. প্রশ্ন: anonymous type কোথায় useful?
   উত্তর: LINQ projection ও local temporary data shaping।
7. প্রশ্ন: variance কেন দরকার?
   উত্তর: type compatibility বাড়াতে এবং API-কে practical করতে।
8. প্রশ্ন: delegates কি OOP break করে?
   উত্তর: না, বরং behavior abstraction আরও flexible করে।
9. প্রশ্ন: callback design-এ delegate advantage?
   উত্তর: loose coupling, caller-defined behavior।
10. প্রশ্ন: Chapter 2-এর top takeaway?
    উত্তর: data-এর সাথে behavior model করতে পারা + null safety improve করা।

### 9) Chapter 2 Checklist
- আমি কি `Func`, `Action`, `Predicate` explain করতে পারি?
- আমি কি nullable flow (`??`, `HasValue`) confidently use করতে পারি?
- আমি কি anonymous type এর সীমাবদ্ধতা জানি?
- আমি কি covariance/contravariance intuition interview-এ বলতে পারি?

---

## Next Class
পরের ধাপে আমি Chapter 3 বাংলায় পড়াব:
- Generics deep dive
- constraints
- generic methods vs generic types
- performance and type-safety tradeoffs
#   C - i n - D e p t h  
 