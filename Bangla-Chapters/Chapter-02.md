# Chapter 02 (Bangla): Delegates, Variance, Nullable, Anonymous Types

## Chapter Goal
Chapter 2-এর মূল লক্ষ্য হলো C# 2-এর foundational language concepts বোঝা, যেগুলো পরের chapter (Generics/LINQ/Expression) এর base তৈরি করে:
- Behavior as data (delegates)
- Type compatibility intuition (variance)
- Unknown value modeling (nullable)
- Quick local data shaping (anonymous types)

## Big Picture
Chapter 1-এ তুমি evolution story দেখেছ। Chapter 2-এ সেই evolution-এর engineering tools হাতে নেবে।

## 1) Delegates Deep Dive

### Delegate কী
Delegate হলো type-safe function reference object।

```csharp
Func<int, int, int> add = (a, b) => a + b;
int result = add(10, 20);
```

### কেন দরকার
- Caller behavior inject করতে পারে
- Reusable algorithm + pluggable rule design হয়
- Callback/event/filtering strategy clean হয়

### Delegate family
- `Action<T...>`: return নেই
- `Func<T..., TResult>`: return আছে
- `Predicate<T>`: `T -> bool`

### Multicast delegate
এক delegate-এ একাধিক handler chain করা যায় (`+=`)।

```csharp
Action<string>? handlers = null;
handlers += msg => Console.WriteLine($"A: {msg}");
handlers += msg => Console.WriteLine($"B: {msg}");
handlers?.Invoke("Hello");
```

Important:
- invocation order registration order অনুযায়ী
- মাঝখানে exception হলে flow থামতে পারে

### Delegate vs Interface
- Delegate: single behavior pass করা
- Interface: richer contract + multiple members + lifecycle

Interview line:
"Single behavior injection হলে delegate, object contract চাইলে interface।"

## 2) Variance Intuition

### কেন এই topic
Large codebase-এ type compatibility practical না হলে API awkward হয়ে যায়। Variance এই friction কমায়।

### Core intuition
- Covariance (`out`): producer side, return type flexibility
- Contravariance (`in`): consumer side, parameter side flexibility

Interview memory trick:
- Producer = `out`
- Consumer = `in`

### Common confusion
- সব generic type variant না
- `List<T>` invariant
- কিছু interface/delegate (`IEnumerable<out T>`) variant

## 3) Nullable Value Types (`Nullable<T>` / `int?`)

### Problem
`int`, `DateTime`, `bool` ইত্যাদি value type default-এ null hold করতে পারে না। কিন্তু বাস্তব domain-এ “unknown” দরকার হয়।

### Solution
`int?`, `DateTime?`, `bool?`

```csharp
int? age = null;
int safeAge = age ?? 0;
if (age.HasValue)
{
    Console.WriteLine(age.Value);
}
```

### Must-know behavior
- `HasValue == false` হলে `Value` access exception
- `GetValueOrDefault()` safe extraction
- `default(int?)` হলো null
- nullable arithmetic null-propagate করতে পারে

```csharp
int? a = 10;
int? b = null;
int? c = a + b; // null
```

### Boxing nuance (tricky interview)
- `int? x = null; object o = x;` => `o` null
- `int? x = 5; object o = x;` => boxed `int`

## 4) Anonymous Types

### কী
Compiler-generated unnamed reference type, quick projection-এর জন্য।

```csharp
var row = new { Name = "Rafi", IsAdult = true };
```

### Use-case
- LINQ projection
- Local temporary transformation

### সীমাবদ্ধতা
- explicit type name নেই
- properties read-only
- public API contract হিসেবে stable না

## 5) Chapter 2 Tricky Concepts

1. Delegate immutable; `+=` মানে নতুন combined delegate তৈরি
2. Captured lambda closure allocation করতে পারে
3. Multicast delegate return value সাধারণত শেষ handler-এর
4. Nullable `Value` blindly access করলে exception
5. Anonymous type method boundary cross করার জন্য ideal না

## 6) Interview-ready Narrative (60 sec)
"Chapter 2 আমাকে শিখিয়েছে কিভাবে data-এর সাথে behavior model করতে হয় (delegates), type compatibility safely handle করতে হয় (variance), unknown domain state represent করতে হয় (nullable), আর local transformation দ্রুত করতে হয় (anonymous types)।"

## 7) Practice (Hands-on)
1. `Func<int, bool>` দিয়ে even filter
2. `Action<string>` দিয়ে custom logger callback
3. `Predicate<string>` দিয়ে validation list
4. `int?` দিয়ে safe division function
5. optional `DateTime?` field দিয়ে domain model
6. list projection করে anonymous type output
7. multicast delegate exception behavior demo

## 8) Chapter 2 Advanced Interview Q&A (80)

1. প্রশ্ন: Delegate কী?
   উত্তর: Type-safe callable reference object।
2. প্রশ্ন: Delegate কেন method pointer থেকে আলাদা?
   উত্তর: এটি object, invocation list support করে, type-safe signatures enforce করে।
3. প্রশ্ন: `Action` কী?
   উত্তর: return-less delegate family।
4. প্রশ্ন: `Func` কী?
   উত্তর: return value সহ generic delegate family।
5. প্রশ্ন: `Predicate<T>` কী?
   উত্তর: condition delegate (`T -> bool`)।
6. প্রশ্ন: Delegate কবে use করব?
   উত্তর: behavior parameterize/callback/event scenario-তে।
7. প্রশ্ন: Anonymous method vs lambda?
   উত্তর: lambda concise syntax; both anonymous callable logic।
8. প্রশ্ন: Multicast delegate কী?
   উত্তর: একাধিক method invocation chain।
9. প্রশ্ন: Exception multicast-এ কীভাবে কাজ করে?
   উত্তর: uncaught exception chain stop করতে পারে।
10. প্রশ্ন: Invocation list inspect কীভাবে?
    উত্তর: `GetInvocationList()`।
11. প্রশ্ন: Delegate immutable?
    উত্তর: হ্যাঁ, combine/remove new instance দেয়।
12. প্রশ্ন: Event আর delegate পার্থক্য?
    উত্তর: event encapsulated delegate exposure; external invoke block করে।
13. প্রশ্ন: Delegate thread-safe?
    উত্তর: invoke/subscribe pattern অনুযায়ী synchronization দরকার হতে পারে।
14. প্রশ্ন: Race condition event raise-এ কিভাবে?
    উত্তর: null-check ও invoke মাঝখানে subscriber change হতে পারে।
15. প্রশ্ন: Safe raise pattern?
    উত্তর: local copy + invoke।
16. প্রশ্ন: Variance কী?
    উত্তর: generic type assignment flexibility rules।
17. প্রশ্ন: Covariance কী?
    উত্তর: output/return side flexibility (`out`)।
18. প্রশ্ন: Contravariance কী?
    উত্তর: input/parameter side flexibility (`in`)।
19. প্রশ্ন: `List<string>` কি `List<object>`?
    উত্তর: না, invariant।
20. প্রশ্ন: `IEnumerable<string>` কি `IEnumerable<object>`?
    উত্তর: হ্যাঁ, covariance।
21. প্রশ্ন: সব generic types variant?
    উত্তর: না। type definition rules নির্ভর।
22. প্রশ্ন: কেন variance দরকার?
    উত্তর: API usability ও assignment compatibility উন্নত করতে।
23. প্রশ্ন: Nullable value types কী solve করে?
    উত্তর: unknown/missing state represent।
24. প্রশ্ন: `int?` আসলে কী?
    উত্তর: `Nullable<int>`।
25. প্রশ্ন: `Nullable<T>` reference type নাকি value type?
    উত্তর: value type (struct)।
26. প্রশ্ন: `HasValue` false হলে `Value`?
    উত্তর: exception।
27. প্রশ্ন: fallback extraction কীভাবে?
    উত্তর: `??` বা `GetValueOrDefault()`।
28. প্রশ্ন: `default(int?)`?
    উত্তর: null।
29. প্রশ্ন: nullable comparison tricky কেন?
    উত্তর: তিন-অবস্থা logic (`bool?`) এবং lifted semantics।
30. প্রশ্ন: nullable arithmetic result null কেন?
    উত্তর: operand unknown হলে expressionও unknown।
31. প্রশ্ন: `bool?` use-case?
    উত্তর: true/false/unknown states।
32. প্রশ্ন: Sentinel value vs nullable?
    উত্তর: nullable explicit semantics দেয়; sentinel ambiguous।
33. প্রশ্ন: boxing nullable with null কী হয়?
    উত্তর: null object।
34. প্রশ্ন: boxing nullable with value কী হয়?
    উত্তর: underlying value boxed হয়।
35. প্রশ্ন: Anonymous type কী?
    উত্তর: compiler-generated unnamed immutable property container।
36. প্রশ্ন: anonymous type-এ `var` কেন?
    উত্তর: explicit type name unavailable।
37. প্রশ্ন: anonymous type properties mutable?
    উত্তর: না, read-only।
38. প্রশ্ন: anonymous type public API-তে কেন খারাপ?
    উত্তর: stable contract নয়।
39. প্রশ্ন: anonymous type equality behavior?
    উত্তর: same shape হলে value-based semantics পেতে পারে (assembly scope)।
40. প্রশ্ন: anonymous type vs tuple?
    উত্তর: anonymous named local projection; tuple lightweight positional data structure।
41. প্রশ্ন: Delegate allocation concern কবে?
    উত্তর: hot path/high-frequency call-এ।
42. প্রশ্ন: closure allocation কীভাবে হয়?
    উত্তর: outer variable capture করলে compiler closure class তৈরি করে।
43. প্রশ্ন: closure কেন tricky?
    উত্তর: variable lifetime extend + unexpected captured value।
44. প্রশ্ন: callback API design tip?
    উত্তর: narrow signature, clear cancellation/error policy।
45. প্রশ্ন: delegate vs virtual method?
    উত্তর: delegate runtime-injected behavior; virtual inheritance polymorphism।
46. প্রশ্ন: DI-তে delegate useful?
    উত্তর: factory/strategy injection-এ lightweight solution।
47. প্রশ্ন: `DynamicInvoke` avoid কেন?
    উত্তর: runtime overhead + compile-time safety হারায়।
48. প্রশ্ন: custom delegate vs `Func/Action`?
    উত্তর: domain-specific readability দরকার হলে custom delegate।
49. প্রশ্ন: variance interview mnemonic?
    উত্তর: “Producer out, Consumer in.”
50. প্রশ্ন: `IComparer<in T>` contravariant কেন useful?
    উত্তর: base comparer broader hierarchy-তে reuse হয়।
51. প্রশ্ন: Chapter 2-তে LINQ relation কী?
    উত্তর: LINQ predicates/selectors delegates-এর উপর দাঁড়িয়ে।
52. প্রশ্ন: nullable + LINQ caution?
    উত্তর: null-aware projection/filtering logic দরকার।
53. প্রশ্ন: `??` chain example?
    উত্তর: `var v = a ?? b ?? c ?? 0;`
54. প্রশ্ন: nullable + exception handling strategy?
    উত্তর: explicit guard + meaningful domain default।
55. প্রশ্ন: delegate chain logging pattern?
    উত্তর: each subscriber isolate করতে manual iteration + try/catch।
56. প্রশ্ন: কেন Chapter 2 foundational?
    উত্তর: events, LINQ, async callbacks, API design সবকিছুর core।
57. প্রশ্ন: Contravariance real example?
    উত্তর: `Action<object>` কে `Action<string>` required context-এ ব্যবহার করার concept।
58. প্রশ্ন: Covariance real example?
    উত্তর: `IEnumerable<string>` কে `IEnumerable<object>` হিসেবে consume।
59. প্রশ্ন: nullable reference types কি same feature?
    উত্তর: না, আলাদা generation/feature set; goal similar (null safety)।
60. প্রশ্ন: empty string আর null same?
    উত্তর: domain-wise না; null means missing, empty means present but blank।
61. প্রশ্ন: delegate combinator কী?
    উত্তর: multiple behaviors compose করা (`+=`)।
62. প্রশ্ন: event unsubscription কেন জরুরি?
    উত্তর: memory leak/retained reference avoid।
63. প্রশ্ন: anonymous type debugging tips?
    উত্তর: quick watch/debug display; long-term DTO better।
64. প্রশ্ন: nullable database mapping benefit?
    উত্তর: SQL NULL semantics cleanly map হয়।
65. প্রশ্ন: `DateTime.MinValue` sentinel কেন risky?
    উত্তর: valid business value-এর সাথে conflict হতে পারে।
66. প্রশ্ন: delegate parameter naming importance?
    উত্তর: readability ও intent clarity বাড়ায়।
67. প্রশ্ন: composition-friendly API pattern?
    উত্তর: `Func<T, bool>` filter + `Func<T, TResult>` selector।
68. প্রশ্ন: anonymous type method return এ workaround?
    উত্তর: `object` return করা যায়, কিন্তু type safety/readability কমে।
69. প্রশ্ন: nullable input validation কোথায়?
    উত্তর: boundary layer/service entry point।
70. প্রশ্ন: delegate misuse example?
    উত্তর: hidden side-effects in predicates/selectors।
71. প্রশ্ন: advanced interview close line?
    উত্তর: “Chapter 2 introduced behavioral abstraction and explicit unknown-state modeling.”
72. প্রশ্ন: top pitfall 1?
    উত্তর: `Value` blindly access।
73. প্রশ্ন: top pitfall 2?
    উত্তর: delegate exceptions propagation ignore।
74. প্রশ্ন: top pitfall 3?
    উত্তর: variance rules না বুঝে invalid assignment attempt।
75. প্রশ্ন: top pitfall 4?
    উত্তর: anonymous types API boundary-তে leak করা।
76. প্রশ্ন: top pitfall 5?
    উত্তর: closure capture side-effects ignore।
77. প্রশ্ন: chapter summary এক লাইনে?
    উত্তর: “C# 2 made behavior first-class and null semantics explicit while preserving strong typing.”
78. প্রশ্ন: interviewে strong ending কী বলবে?
    উত্তর: “I use delegates for extensibility, nullable for domain correctness, and variance for API ergonomics.”
79. প্রশ্ন: practical architecture impact?
    উত্তর: cleaner callbacks, safer models, less casting, better composability।
80. প্রশ্ন: next chapter readiness check?
    উত্তর: delegate/nullability clear হলে generics deep dive সহজ হয়।

## 9) Self-Test
- আমি কি `Func/Action/Predicate` without confusion explain করতে পারি?
- আমি কি `in`/`out` intuition 30 sec-এ বলতে পারি?
- আমি কি nullable pitfalls 3টা বলতে পারি?
- আমি কি anonymous type কখন ব্যবহার না করা উচিত সেটা জানি?

## 10) Next Step
Chapter 3-এ যাওয়ার আগে 5টা coding drill solve করো (delegates, nullable, projection, variance explanation, event pattern)।

---

## 11) Scenario-based Tricky Interview Q&A (Extra 40)

81. প্রশ্ন: Event handlers-এর মধ্যে একটায় exception হলে production-safe pattern কী?
    উত্তর: `GetInvocationList()` iterate করে per-handler try/catch + logging।
82. প্রশ্ন: কেন সব exception swallow করা উচিত না?
    উত্তর: silent failure debugging কঠিন করে; policy-based handling দরকার।
83. প্রশ্ন: Delegate unsubscribe না করলে কী risk?
    উত্তর: memory leak/long-lived publisher reference retention।
84. প্রশ্ন: UI app-এ callback threading issue কী?
    উত্তর: wrong thread access; marshal/dispatch required।
85. প্রশ্ন: `Func<Task>` vs `Action` async callback-এ কোনটা?
    উত্তর: async flow হলে `Func<Task>` prefer, exception propagation better।
86. প্রশ্ন: Nullable model-এ `0` vs `null` design decision কীভাবে নেবে?
    উত্তর: domain meaning থেকে; unknown হলে null, known zero হলে 0।
87. প্রশ্ন: API contract-এ nullable exposure strategy?
    উত্তর: optionality explicit করো, docs/tests-এ null behavior define করো।
88. প্রশ্ন: `bool?` business rule-এ mistake কী?
    উত্তর: unknown state ignore করে boolean coercion করা।
89. প্রশ্ন: `age ?? throw ...` pattern কবে useful?
    উত্তর: required value boundary validation-এ।
90. প্রশ্ন: Null-object pattern vs nullable কবে?
    উত্তর: polymorphic behavior দরকার হলে null-object, raw missing data হলে nullable।
91. প্রশ্ন: Anonymous type chaining বেশি হলে risk?
    উত্তর: readability drop, type intent obscure।
92. প্রশ্ন: Refactor কখন DTO-তে যাবে?
    উত্তর: যখন shape method/class boundary cross করে repeatedly use হয়।
93. প্রশ্ন: Delegate-based strategy pattern example?
    উত্তর: tax calculation function injected by region rule।
94. প্রশ্ন: Interface strategy vs delegate strategy tradeoff?
    উত্তর: interface extensible contract; delegate lightweight simple cases।
95. প্রশ্ন: Hot path-এ closure allocation detect কীভাবে?
    উত্তর: profiler allocation view + benchmark micro-test।
96. প্রশ্ন: Captureless lambda optimization why important?
    উত্তর: closure object avoid করে allocation কমায়।
97. প্রশ্ন: `static` lambda conceptually কী solve করে?
    উত্তর: accidental capture prevent করে।
98. প্রশ্ন: Variance misunderstanding real bug কী?
    উত্তর: unsafe cast attempt leading to runtime invalid cast/logic error।
99. প্রশ্ন: `IEnumerable<object>` parameter নিলে `List<string>` পাঠাতে পারবে?
    উত্তর: enumeration levelে yes (`IEnumerable<string>` covariance), কিন্তু `List<string>` নিজে `List<object>` না।
100. প্রশ্ন: Invariance practical pain কোথায়?
     উত্তর: mutable collections-এ type safety enforce করতে।
101. প্রশ্ন: Why producer/consumer rule matters in API design?
     উত্তর: wrong variance annotation unsafe assignments তৈরি করে।
102. প্রশ্ন: Delegate argument validation কোথায় করবে?
     উত্তর: registration point বা invocation boundary depending on API contract।
103. প্রশ্ন: Callback may be null হলে style কী?
     উত্তর: nullable delegate type + null-conditional invoke।
104. প্রশ্ন: Custom delegate naming guideline?
     উত্তর: domain intent reflect করো (e.g., `PriceRule`, `RetryPolicy`)।
105. প্রশ্ন: anonymous projection-এ calculated field কেন useful?
     উত্তর: query result consumption সহজ করে (`IsAdult`, `DisplayName`)।
106. প্রশ্ন: Anonymous type serialization কেন avoid?
     উত্তর: unstable contract and internal compiler type semantics।
107. প্রশ্ন: Nullable with arithmetic in finance domain caution?
     উত্তর: null অর্থ unknown, তাই defaulting policy explicit হওয়া জরুরি।
108. প্রশ্ন: `GetValueOrDefault()` misuse কী?
     উত্তর: domain-meaningful default ছাড়া blind fallback।
109. প্রশ্ন: Delegate chain order dependency risk?
     উত্তর: handler side effects থাকলে execution order bug create করতে পারে।
110. প্রশ্ন: Production event design checklist?
     উত্তর: subscribe/unsubscribe lifecycle, thread context, exception policy, logging।
111. প্রশ্ন: Why Chapter 2 questions often senior round-এ আসে?
     উত্তর: এগুলো language semantics + design tradeoff দুটোই পরীক্ষা করে।
112. প্রশ্ন: `Func<T, bool>` everywhere ব্যবহার করা উচিত?
     উত্তর: না, domain-specific delegate readability বাড়াতে পারে।
113. প্রশ্ন: Nullable + validation pipeline কীভাবে লিখবে?
     উত্তর: guard clauses + explicit conversion + failure reason mapping।
114. প্রশ্ন: Contravariance API usability কীভাবে বাড়ায়?
     উত্তর: broader handlers narrower contexts-এ reuse করা যায়।
115. প্রশ্ন: Covariance overuse risk?
     উত্তর: conceptual confusion; mutation expectations mismatch।
116. প্রশ্ন: Delegate invocation async করলে কী বদলাবে?
     উত্তর: exception and ordering semantics carefully manage করতে হবে।
117. প্রশ্ন: Interview-এ live coding delegate taskে কী দেখাবে?
     উত্তর: clean signatures, null safety, simple composition।
118. প্রশ্ন: nullable field DB থেকে map করার সময় কী check করবে?
     উত্তর: null semantics business rule-এর সাথে মিলছে কিনা।
119. প্রশ্ন: anonymous type দিয়ে grouping result এ benefit?
     উত্তর: quick intermediate shape without DTO bloat।
120. প্রশ্ন: Chapter 2 mastery one-liner?
     উত্তর: “I can model behavior with delegates, optionality with nullable, and type compatibility with variance.”
