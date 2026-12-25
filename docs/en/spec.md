# Arabic Programmer Language (APL) Specification

**Version:** 1.0 (draft) — matches the reference implementation (the official compiler and interpreter) version 1.0.0
**Author:** Mohammed Haider — 2026
**License:** this specification is licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](../../LICENSE).

This document describes the programming language APL: how a program is written, what every statement and expression means, and what any implementation of the language must do.
The complete formal grammar is in [`grammar.ebnf`](../grammar.ebnf). The reference of built-in functions is generated from the reference implementation itself.

> **Note on this translation.** The keywords, identifiers and all code examples are in Arabic, because they are part of the language. Only the explanatory text is in English. The Arabic specification ([`../ar/spec.md`](../ar/spec.md)) is the authoritative text; if the two differ, report it as a bug.

---

## Contents

0. [Introduction](#0-introduction)
1. [Lexical structure](#1-lexical-structure)
2. [Programs and blocks](#2-programs-and-blocks)
3. [Values and types](#3-values-and-types)
4. [Variables and scopes](#4-variables-and-scopes)
5. [Expressions](#5-expressions)
6. [Control statements](#6-control-statements)
7. [Functions](#7-functions)
8. [Classes and interfaces](#8-classes-and-interfaces)
9. [Structs, enums and namespaces](#9-structs-enums-and-namespaces)
10. [Files, imports and libraries](#10-files-imports-and-libraries)
11. [Errors](#11-errors)
12. [Concurrency](#12-concurrency)
13. [Diagnostics before running](#13-diagnostics-before-running)
14. [Execution and runtime environments](#14-execution-and-runtime-environments)
15. [Standard library](#15-standard-library)
16. [Implementation-defined behaviour and open points](#16-implementation-defined-behaviour-and-open-points)
- [Appendix A: Keyword table](#appendix-a-keyword-table)
- [Appendix B: Contextual words](#appendix-b-contextual-words)

---

## 0. Introduction

### 0.1 Goal
APL is a general-purpose programming language whose keywords are Arabic. It also accepts English synonyms for its keywords. It aims to let an Arabic speaker go from the first line to real programs: text, graphics, physics, sound and artificial intelligence.

### 0.2 Terms
- **must**: a requirement for every conforming implementation.
- **should**: recommended behaviour; it may be departed from for a clear reason.
- **implementation-defined**: behaviour this version of the specification does not define (see section 16). Programs that depend on it are not portable.
- **reference implementation**: the official compiler and interpreter. If it disagrees with this document, the document is the authority, and the difference is a bug to fix in one of them.

### 0.3 Two ways to execute
The reference implementation has two modes: the **compiler** (translates the program to JavaScript and runs it) and the **interpreter** (executes the program tree directly, and supports breakpoints and step-by-step execution).
For every valid program both must produce the same output. The reference implementation's test suite checks this.

---

## 1. Lexical structure

### 1.1 Source file
- A program is text encoded in UTF-8. The usual extension is `.ع`; `.apl` is also accepted.
- A newline has meaning: it ends a statement (section 2).
- Spaces, tabs and `\r` are ignored, as are invisible direction marks (U+200E and U+200F) and the byte-order mark (U+FEFF).

### 1.2 Normalisation of writing
Before matching **keywords**, **word-operators** and **contextual words**, the text is normalised:
1. Diacritics (U+064B to U+0670, and U+065F) and tatweel (ـ) are removed.
2. The letters «أ», «إ», «آ» and «ٱ» are converted to «ا».

So «إذا», «اذا» and «إِذَا» are the same keyword, and «ارمِ» and «ارم» are the same.

**Programmer's identifiers are not normalised**: `أحمد` and `احمد` are two different names, because field names are used as dictionary keys and must stay as written. On an error the implementation should suggest a close name («هل تقصد 'أحمد'؟»), and the message should be the same at compile time and at run time.

**Names of standard-library functions are normalised**: if a programmer writes a name that is not defined by the programmer and does not match a built-in function literally, but matches a built-in function's name after normalisation, it refers to that function: `اقرا`, `الآن` and `ابدا_حلقة` reach `اقرأ`, `الان` and `ابدأ_حلقة`. This also applies to calls as methods (`ق.أضف(1)`). A definition the programmer writes with the exact same name always takes precedence.

```apl
متغير ق = [3, 1]
ق.أضف(2)                // «اضف» in the library
اطبع_سطر(ق.رتب())
```

### 1.3 Comments
```apl
// a comment up to the end of the line
# another comment up to the end of the line
/* a comment
   over several lines */
```
A `#` inside a string is not a comment.

### 1.4 Identifiers
- An identifier starts with a letter (any Unicode character of category L) or `_`.
- It may continue with letters, combining marks (category M), digits (category Nd), `_` or tatweel.
- A keyword cannot be an identifier, except after a dot: `كائن.لكل` is a valid member name.

### 1.5 Keywords
The reserved words and their synonyms are listed in [Appendix A](#appendix-a-keyword-table). There are also **contextual** words that are reserved only in a particular position ([Appendix B](#appendix-b-contextual-words)), so «حلقة» or «من» may be used as a variable name.

### 1.6 Operators written as words
These words act as operators **only when they follow a value** (a number, a string, an identifier, `)` or `]`); otherwise they are ordinary names:

| Word | Operator | Word | Operator |
|---|---|---|---|
| زائد | `+` | اكبر | `>` |
| ناقص | `-` | اصغر | `<` |
| ضرب | `*` | اكبر_يساوي | `>=` |
| قسمة | `/` | اصغر_يساوي | `<=` |
| باقي | `%` | يساوي_يساوي | `==` |
| اس | `**` | لا_يساوي | `!=` |
| يساوي | `=` | زائد_يساوي، ناقص_يساوي، ضرب_يساوي، قسمة_يساوي، باقي_يساوي | `+=` `-=` `*=` `/=` `%=` |

```apl
اطبع_سطر(3 زائد 4 ضرب 2)   // 11
```

### 1.7 Numbers
- The Western digits `0-9`, the Arabic-Indic digits `٠-٩` and the Persian digits `۰-۹` are equivalent, and may be mixed.
- The decimal separator is `.` or `٫`.
- `_` is a visual separator: `1_000_000`.
- Scientific notation: `1e3` and `2.5E-4`.
- Hexadecimal `0xFF`, and binary `0b101`.

```apl
اطبع_سطر(١٢٣ + ٤٫٥, 1_000_000, 0xFF, 0b101, 1e3)   // 127.5 1000000 255 5 1000
```

### 1.8 Strings
- Delimited by `"..."`, `'...'` or `«...»`.
- A triple-quoted string `"""..."""` or `'''...'''` spans several lines.
- An ordinary string does not cross a line; if the line ends before it is closed, it is an error («نص غير مغلق», unclosed string).
- Escape sequences: `\n` newline, `\t` tab, `\r`, `\0`, `\uXXXX`, `\xXX`. Any other character after `\` is written as it is (`\"` and `\\`).

**Template strings** are enclosed in backticks and contain expressions between `${` and `}`:
```apl
متغير اسم = "سارة"
اطبع_سطر(`أهلاً ${اسم}، بعد سنة عمرك ${12 + 1}`)
```

### 1.9 Symbols
```
+ - * / % ** = == != < > <= >= += -= *= /= %= **= ++ --
( ) [ ] { } , . : ; ? ?? => -> ... ^ !
```
Arabic and alternative equivalents:

| Written | Equivalent to |
|---|---|
| `،` | `,` |
| `؛` | `;` |
| `؟` | `?` |
| `^` | `**` |
| `!` | `ليس` (not) |
| `&&` | `و` (and) |
| `\|\|` | `أو` (or) |
| `->` | `=>` |

---

## 2. Programs and blocks

### 2.1 Statements
A program is a sequence of statements. A statement ends at a newline, at `;` or `؛`, or at the end of a block.
An expression may continue on the next line after a binary operator, or inside `()`, `[]` and the braces of a dictionary:
```apl
متغير مجموع = 1 +
    2 +
    3
متغير ق = [
    1, 2,
    3
]
```

### 2.2 Blocks
Each compound statement (إذا = if, بينما = while, دالة = function, صنف = class, and so on) has three forms of block.

**Braces:**
```apl
إذا 5 > 3 {
    اطبع_سطر("نعم")
}
```

**A colon, closed by «نهاية» (end)**, as in the C++ desktop version:
```apl
إذا 5 > 3:
    اطبع_سطر("نعم")
نهاية
```
All forms of «نهاية» are accepted: `نهاية`, `نهاية_إذا`, `نهاية_دالة`, `نهاية_صنف`, `نهاية_بينما`, `نهاية_لكل`, `نهاية_فضاء`, `نهاية_هيكل` and `end`. Their kind is not checked against the block they close.
In the colon form one «نهاية» is enough for a chain of إذا / وإلا إذا / وإلا.

**A single statement on the same line:**
```apl
متغير س = 7
إذا س > 5 اطبع_سطر("كبير")
```

Indentation has no meaning in the language; it is used for readability only.

### 2.3 Standalone block
`{ ... }` in statement position is a block with its own scope, not a dictionary. To write a dictionary at the start of a statement, put it inside an expression: `متغير ق = {أ: 1}`.

---

## 3. Values and types

The language is dynamically typed: the type belongs to the value, not to the variable. The function `نوع(ق)` returns the name of a value's type as a string.

| Type | `نوع()` | Examples | Notes |
|---|---|---|---|
| number | `رقم` | `3` `-2.5` `١٢` | double-precision decimal (IEEE 754) |
| string | `نص` | `"مرحبا"` | immutable |
| boolean | `منطقي` | `صحيح` `خطأ` | |
| nil | `عدم` | `عدم` | absence of a value |
| list | `قائمة` | `[1, "أ", [2]]` | ordered, mutable, elements of any type |
| dictionary | `قاموس` | `{اسم: "سارة", عمر: 12}` | keys are strings; keeps insertion order (except numeric keys, section 16) |
| function | `دالة` | `س => س * 2` | first-class value |
| object | the class name | `جديد قطة()` | |
| set | — | `مجموعة([1, 2])` | from the standard library |
| date | — | `الآن()` | from the standard library |

### 3.1 True and false
When a value is used as a condition (in إذا, بينما, `و`, `أو`, `ليس`, ...), only these values are **false**:
`خطأ`, `عدم`, `0`, `""` (the empty string), NaN, and `[]` (the empty list).
Everything else is **true**, including the empty dictionary `{}` and the string `"0"`.

```apl
اطبع_سطر(لمنطقي([]), لمنطقي({}), لمنطقي(0), لمنطقي("0"))   // خطأ صحيح خطأ صحيح
```

### 3.2 Equality
- `==` and `!=` are **equality by value**: lists are equal if their lengths and their elements in order are equal; dictionaries if their keys and values are equal; sets if their elements are equal; dates if their times are equal. Objects are compared by identity.
- Values of two different types are not equal: `1 == "1"` is false.
- `عدم == عدم` is true.
- `هو` and `ليس_هو` are **identity comparison**: whether the two are the same object.

```apl
اطبع_سطر([1, [2]] == [1, [2]], {أ: 1} == {أ: 1}, 1 == "1")   // صحيح صحيح خطأ
متغير أ = [1]
اطبع_سطر(أ هو أ, [1] هو [1])                                 // صحيح خطأ
```

### 3.3 Printing
`اطبع_سطر` must print values as follows: numbers without trailing zeros; `صحيح`, `خطأ` and `عدم`; lists as `[1, 2]`; strings inside lists between quotation marks `["أ"]`; dictionaries as `{ "أ": 1 }`; objects as `class_name { field: value }`.

---

## 4. Variables and scopes

### 4.1 Declaration
```apl
متغير س = 5          // or: دع س = 5, var, let
متغير ص              // its value is عدم
ثابت ط = 3.14159     // const — cannot be changed
متغير أ = 1, ب = 2   // several variables
```
Changing the value of a constant is a run-time error: «لا يمكن تغيير قيمة ثابت» (a constant's value cannot be changed).

### 4.2 Scope
- The scope is **block-scoped**: a variable declared inside a block is not visible outside it.
- A function sees the variables of the scope where it was defined (a closure).
- **Re-declaring** a variable with the same name in the same scope means assigning a new value to it; it is not an error.
- Assigning to a name that is not declared (`س = 5` without `متغير`) declares it in the current scope.
- Using an undeclared name is a run-time error, and is preceded by a warning at compile time (section 13).

### 4.3 Destructuring and swapping
```apl
متغير [أ, ب] = [1, 2]
[أ, ب] = [ب, أ]          // swap
اطبع_سطر(أ, ب)           // 2 1
```
If the list is shorter than the names, the remaining names get `عدم`.

### 4.4 Compound assignment and increment
`+=`, `-=`, `*=`, `/=`, `%=` and `**=` mean `س = س operator value`. `س++` and `س--` increase and decrease by one.

---

## 5. Expressions

### 5.1 Operator precedence
From highest to lowest:

| Level | Operators | Associativity |
|---|---|---|
| 1 | call `ف()`, index `ق[ي]`, slice `ق[أ:ب]`, member `ك.س`, `++` `--` after a value | left to right |
| 2 | power `**` or `^` | right to left |
| 3 | unary `-` `+` before a value | — |
| 4 | `*` `/` `%` | left to right |
| 5 | `+` `-` | left to right |
| 6 | `==` `!=` `<` `>` `<=` `>=` `في` (in) `ليس في` (not in) `هو` `ليس_هو` `مثيل_من` | left to right |
| 7 | `ليس` (not) | — |
| 8 | `و` (and) | left to right |
| 9 | `أو` (or) | left to right |
| 10 | `??` | left to right |
| 11 | conditional: `أ إذا ش وإلا ب` and `ش ? أ : ب` | right to left |
| 12 | assignment `=` `+=` ... | right to left |

Notes:
- `-2 ** 2` equals `-4`, and `2 ** 3 ** 2` equals `512`.
- `ليس` binds more loosely than comparison: `ليس س > 5` means `ليس (س > 5)`.
- **Comparisons do not chain**: `أ < ب < ج` means `(أ < ب) < ج`, and the implementation should warn about it. Write `أ < ب و ب < ج`.
- **Inside the condition** of إذا, بينما, لكل and similar statements, `=` means equality: `إذا س = 5 {...}` is the same as `إذا س == 5 {...}`.

### 5.2 Arithmetic
- `+`:
  - two numbers: addition.
  - if either side is a string: the other side is converted to a string as it would be printed, and the two are joined (`"أ" + 1` gives `"أ1"`).
  - two lists: a new list containing both.
  - an object with a method named `جمع`: that method is called as `أ.جمع(ب)` (the definition of `+` for classes).
  - a date plus a number: adds days.
  - `عدم` with a non-string: an error.
- `-` and `*` for numbers.
- `/` is decimal division: `7 / 2` gives `3.5`. Division by zero is an **error**: «قسمة على صفر» (division by zero).
- `%` is the remainder, with the sign of the dividend: `-7 % 3` gives `-1`. A remainder by zero is an error.
- `**` is power.

### 5.3 Comparison and membership
- `<`, `>`, `<=` and `>=` for numbers; for strings they compare Unicode code points in order.
- `أ في ب` (`أ` in `ب`):
  - list: whether some element equals `أ` by value.
  - string: whether `أ` is a part of it.
  - dictionary: whether `أ` is one of its keys.
  - set: whether `أ` is one of its elements.
- `ليس في` is the negation of `في`.
- `ك مثيل_من ص` (`ك` instance-of `ص`): whether the object is of class `ص` or of a class that extends it. It also accepts a type name as a string: `5 مثيل_من "رقم"`.

### 5.4 Logic
- `و`, `أو` and `ليس` always give a boolean (`صحيح` or `خطأ`), and decide their operands by the rules of section 3.1.
- `و` and `أو` **short-circuit**: the second operand is not evaluated if the first decides the result.
- For a default value use `??`: `أ ?? ب` gives `أ` unless `أ` is `عدم`, in which case it gives `ب`. Zero and the empty string are not `عدم`.

```apl
اطبع_سطر(عدم أو "افتراضي", 0 و صحيح)     // صحيح خطأ
اطبع_سطر(عدم ?? "افتراضي", 0 ?? 9)       // افتراضي 0
```

### 5.5 Indexing, slicing and members
- `ق[0]` is the first element. A negative index counts from the end: `ق[-1]` is the last element.
- An index out of bounds gives `عدم`; it is not an error.
- Assigning to an index past the end extends the list with `عدم` values.
- Strings can be indexed but not modified.
- `ق[أ:ب]` takes the elements from index `أ` up to, but not including, `ب`; either may be omitted: `ق[1:]` and `ق[:3]`.
- `قاموس["مفتاح"]` and `قاموس.مفتاح` are equivalent; a missing key gives `عدم`.
- `.طول` (or `.الطول` or `.حجم`) gives the length of a string or a list, the number of keys of a dictionary, or the number of elements of a set.
- Indexing `عدم` or reading a member of `عدم` is an error.

### 5.6 Calling built-in functions as methods
Every function in the standard library can be called on a value as if it were a method of that value. The value becomes the first argument:
```apl
متغير ق = [3, 1, 2]
ق.اضف(0)            // same as: اضف(ق, 0)
اطبع_سطر(ق.رتب())   // [0, 1, 2, 3]
```
If the object has a method with the same name, that method takes precedence.

### 5.7 Lists and dictionaries
```apl
متغير ق = [1, 2, ...[3, 4]]                 // ... spreads a list inside a list
متغير اسم = "سارة"
متغير ح = {اسم, "عمر": 12, [1 + 1]: "ب"}    // {اسم} is short for {اسم: اسم}; [expr] is a computed key
متغير د = {...ح, مدينة: "بغداد"}            // spreads a dictionary
```
Dictionary keys are always strings; a numeric key is converted to a string.

### 5.8 List comprehensions
```apl
متغير مربعات = [س * س لكل س في [1, 2, 3, 4]]
متغير زوجية = [س لكل س من 1 إلى 10 إذا س % 2 == 0]
متغير أزواج = [م + "=" + ق لكل م، ق في {أ: "1", ب: "2"}]
```
Form: `[expression لكل variable في collection إذا condition]`, or with a range `لكل variable من start إلى end [خطوة step]`, following the same rules as section 6.3. The condition is optional.

### 5.9 Anonymous functions
```apl
متغير أ = (س، ص) => س + ص
متغير ب = س -> س * 2
متغير ج = لامدا س: س + 1
متغير د = دالة(س) { أرجع س - 1 }
متغير هـ = (س) => {
    متغير ص = س * 10
    أرجع ص
}
```

### 5.10 Conditional expression
```apl
متغير عمر = 20
اطبع_سطر("بالغ" إذا عمر >= 18 وإلا "قاصر")
اطبع_سطر(عمر > 5 ? "أ" : "ب")
```

### 5.11 Creating objects
`جديد صنف(arguments)`; `جديد فضاء.صنف(...)` is also allowed. The parentheses are optional when there are no arguments.

---

## 6. Control statements

### 6.1 Condition
```apl
متغير درجة = 75
إذا درجة >= 90 {
    اطبع_سطر("ممتاز")
} وإلا إذا درجة >= 60 {
    اطبع_سطر("ناجح")
} وإلا {
    اطبع_سطر("راسب")
}
الا_اذا درجة < 50 { اطبع_سطر("فوق النصف") }   // unless: runs if the condition is false
```
`والا_اذا` is a synonym of `وإلا إذا`.

### 6.2 Conditional loops
```apl
متغير ع = 3
بينما ع > 0 { ع -= 1 }               // or: طالما (while)
حتى ع == 3 { ع += 1 }                 // until: repeats as long as the condition is false
افعل { ع -= 1 } بينما ع > 0           // do-while: the body runs at least once
افعل { ع += 1 } حتى ع == 2
كرر { ع -= 1 } حتى ع == 0             // repeat-until
```

### 6.3 Counting loops
```apl
لكل ي من 1 إلى 5 { اطبع_سطر(ي) }            // 1 then 2 ... then 5; both ends included
لكل ي من 10 إلى 0 خطوة -5 { اطبع_سطر(ي) }   // 10 then 5 then 0
لكل ي من 3 إلى 1 { اطبع_سطر(ي) }            // 3 then 2 then 1; direction is automatic when no step is given
كرر 3 مرات { اطبع_سطر("*") }                 // «مرات» is optional
```
- `إلى`, `حتى` and `to` in a range loop are equivalent, and the range **includes both ends**.
- If no step is given it is `1` when the end is greater than or equal to the start, otherwise `-1`.
- The loop header may be wrapped in parentheses: `لكل (ي من 1 إلى 3) {...}`.
- `خطوة`, `بخطوة` and `step` are equivalent.

### 6.4 Iterating over collections
```apl
لكل س في [10, 20] { اطبع_سطر(س) }                 // elements
لكل ف، س في ["أ", "ب"] { اطبع_سطر(ف, س) }         // index and element
لكل م، ق في {أ: 1, ب: 2} { اطبع_سطر(م, ق) }       // key and value
لكل ح في "سلام" { اطبع_سطر(ح) }                // characters of a string, one per line
لكل ي في 3 { اطبع_سطر(ي) }                       // number n: from 0 to n-1
```
With a single variable over a dictionary, the values are the keys. Iterating over `عدم` is an error.

### 6.5 Infinite loop and jumps
```apl
متغير ن = 0
حلقة {
    ن += 1
    إذا ن == 2 { استمر }    // or: تخطى, continue
    إذا ن > 4 { توقف }      // or: اكسر, اوقف, break
}
```
`توقف` and `استمر` apply to the nearest loop.

### 6.6 Selection
```apl
متغير س = 7
اختر س {
    حالة 1 => اطبع_سطر("واحد")
    حالة 2، 3 => اطبع_سطر("اثنان أو ثلاثة")
    حالة 4 إلى 8 => اطبع_سطر("بين 4 و8")
    حالة _ => اطبع_سطر("غير ذلك")
}
```
- `طابق`, `عندما`, `match` and `when` are synonyms of `اختر`.
- Values are compared with `==` (by value). `حالة أ إلى ب` is an inclusive range.
- Only the **first** matching case is executed; execution does not fall through to the next one.
- `حالة _` or `افتراضي` runs if no case matches.
- After a case, `:`, `=>` or `->` may follow, then a statement on the same line, or a `{}` block, or statements on the following lines up to the next case.

### 6.7 Other statements
- `مرر` (pass): does nothing; for an empty block.
- `تأكد شرط، "رسالة"` (assert): if the condition is false, the message is thrown as an error («فشل التأكيد» if no message is given).
- `مؤجل expression` (defer): the expression is evaluated when the current function (or the program) exits, however it exits, including by an error. If several are deferred they run in the reverse order of their writing.

```apl
دالة ف() {
    مؤجل اطبع_سطر("أخيراً 1")
    مؤجل اطبع_سطر("أخيراً 2")
    اطبع_سطر("الجسم")
}
ف()    // الجسم, then أخيراً 2, then أخيراً 1
```

---

## 7. Functions

```apl
دالة جمع(أ, ب) {
    أرجع أ + ب
}
دالة تحية(اسم، نص = "أهلاً") {      // default value
    أرجع نص + " " + اسم
}
دالة مجموع(...أعداد) {              // remaining arguments in a list
    أرجع اختزل(أعداد, (أ, ب) => أ + ب, 0)
}
اطبع_سطر(جمع(1, 2), تحية("علي"), مجموع(1, 2, 3))
```
- `أرجع` (or `ارجع`, return) ends the function and returns the value; without a value it returns `عدم`. A function that ends without `أرجع` returns `عدم`.
- A missing argument has the value `عدم`, or its default value. The default value is evaluated at each call.
- A call with a number of arguments that does not fit the definition should be reported at compile time.
- **Hoisting**: a function defined with `دالة name()` is available in its whole block, even before its definition line.
- Defining a function again with the same name at the same level is allowed; the last definition is used.
- Functions are values: they can be passed, returned, and stored in lists and dictionaries, and they keep the scope in which they were defined.
- `...list` in a call spreads its elements as arguments: `ف(...[1, 2])`.

---

## 8. Classes and interfaces

### 8.1 Class
```apl
صنف حيوان {
    متغير صوت = "..."                  // a field with an initial value for every new object
    دالة بناء(اسم) {                   // the constructor
        هذا.اسم = اسم
    }
    دالة تكلم() {
        أرجع هذا.اسم + " يقول " + هذا.صوت
    }
}
صنف قطة يمتد حيوان {
    صوت = "مياو"                        // «متغير» is optional for fields
    تكلم() {                            // «دالة» is optional for methods
        أرجع "🐱 " + الاب.تكلم()
    }
}
اطبع_سطر(جديد قطة("مشمش").تكلم())
```
- The **constructor** is a method with one of these names: `بناء`, `انشاء`, `مشيد`, `constructor`, `init` or `__init__`. It is called by `جديد`.
- `هذا` is the current object. `الاب(...)` calls the constructor of the parent class, and `الاب.method()` calls the parent's method.
- **Inheritance** is single: `يمتد` names one class. The parent class must be defined, otherwise it is a compile error.
- **Static members**: `ساكن` before a field or method makes it belong to the class itself: `عداد.زد()`.
- The access keywords `خاص`, `عام`, `محمي`, `تجاوز`, `مجرد` and `نهائي` (and their English equivalents) are **accepted and have no effect** in this version.
- **Definition of `+`**: a method named `جمع` is called for `object + value`.
- Creating an object without `جديد` is an error: «يجب استخدام «جديد» عند إنشاء كائن من الصنف» (you must use «جديد» to create an object of a class).

### 8.2 Interface
```apl
واجهة شكل {
    دالة مساحة()                       // a method without a body
}
صنف مربع يطبق شكل {
    دالة بناء(ض) { هذا.ض = ض }
    دالة مساحة() { أرجع هذا.ض * هذا.ض }
}
اطبع_سطر(جديد مربع(3).مساحة())
```
- A method without a body in an interface is **abstract**.
- A class that `يطبق` (implements) an interface, or several interfaces separated by commas, **must** define all of their abstract methods, itself or through its parent classes. Otherwise it is a compile error.
- The interface name must be defined, and must name an interface, not a class.
- An interface may contain methods that have a body.

```apl-error
واجهة شكل { دالة مساحة() }
صنف دائرة يطبق شكل { }
```

---

## 9. Structs, enums and namespaces

### 9.1 Struct
```apl
هيكل نقطة { س، ص = 0 }
متغير ن = جديد نقطة(3)
اطبع_سطر(ن.س, ن.ص, ن)     // 3 0 نقطة { س: 3, ص: 0 }
```
A struct is a class whose fields are listed in order, and they are filled from the arguments of `جديد` by position. A field that received no argument gets its default value or `عدم`.

### 9.2 Enum
```apl
تعداد لون { أحمر، أخضر = 5، أزرق }
اطبع_سطر(لون.أحمر, لون.أخضر, لون.أزرق)   // 0 5 6
```
The first element is `0` unless it is given a value, and each element without a value is one more than the previous number. An enum is a frozen dictionary that cannot be modified.

### 9.3 Namespace
```apl
فضاء هندسة {
    ثابت ط = 3.14159
    دالة مساحة_دائرة(نق) { أرجع ط * نق * نق }
}
اطبع_سطر(هندسة.مساحة_دائرة(2))
```
What is defined inside a namespace is reached as `namespace_name.name`.

### 9.4 Duplicate names
At the same level, the name of a class, interface, struct, enum or namespace may not repeat, and none of them may have the name of a function. This is a compile error.

---

## 10. Files, imports and libraries

### 10.1 File types
| Extension | Latin alternative | Type | Merged into the program? |
|---|---|---|---|
| `.ع` | `.apl` | source code | yes |
| `.ر` | `.aplh` | header: declarations only (section 10.3) | yes |
| `.مث` | `.apla` | compiled static library (section 10.4) | yes, at build time |
| `.مد` | `.apld` | compiled dynamic library (section 10.4) | no: an external file loaded at run time |
| `.ك` | `.aplo` | object: a compiled file before linking (section 10.6) | only when linking |
| `.حز` | `.aplpak` | asset pack, a zip file (section 14.6) | as the programmer chooses |
| `.مش` | `.aplproj` | project file (section 10.5) | — |

A file's type is known from its extension only.

### 10.2 Importing source
```apl-file
استورد "مكتبة/هندسة.ع"
من "أدوات.ع" استورد مربع، مكعب
```
- The path is relative to the file that imports it, and the `.ع` extension may be omitted.
- Each file is included once, even if it is imported several times. If two files import each other, the implementation gives a «استيراد دائري» (circular import) warning and does not loop.
- **Source files are included in full** in this version: all top-level names become available, and the names listed after `استورد` in the second form are documentation of what is used. (With libraries, selective import is real: section 10.4.)
- `تصدير` (export) before a definition is **accepted and has no effect**.
- Importing a missing file is a compile error.

### 10.3 Headers (.ر)
A header file describes what a library provides without defining it, like `.h` files in C:
```apl-file
// هندسة.ر
ثابت ط                    // no value: defined by the library
ثابت الإصدار = "2.0"      // with a value: defined here
دالة مساحة(نق، دقة = عدم)  // function without a body: a declaration
صنف نقطة يمتد شكل          // class without a body: a declaration
واجهة قابل_للرسم {
    دالة ارسم()
}
```
- A header may contain only: functions and classes **without bodies**, constants and variables (without a value = a declaration), enums, structs, interfaces, and imports of other headers or libraries. Any other statement is an error.
- A function without a body is an error in a `.ع` file.
- **Every declaration must find a definition**: from an imported library, or from a definition in the program. Otherwise it is a compile error.
- The number of parameters of a function in a header is used to check calls, and a warning is given if it does not match the library.
- A library's header is included automatically if it sits next to the library with the same name (`هندسة.ر` with `هندسة.مث`).

### 10.4 Libraries (.مث and .مد)
A library is APL code **compiled in advance**, with a list of what it exports. It is built from its sources with the command `apl lib`, or from the Kitchen, and its header is written alongside.
```apl-file
استورد "هندسة.مث"                     // static: merged into the program when it is built
استورد "صوتيات.مد"                    // dynamic: read from its own file at run time
من "نصوص.مث" استورد تحية، وداع        // selective: only these two names
```
- **What a library exports**: every definition at the top level of its sources (functions, classes, structs, enums, namespaces, constants and variables), except names starting with `_`. Interfaces are not exported as values; they are written in full in the header.
- Top-level statements of a library are executed **once**, when it is loaded, before the program continues.
- A selective import brings in only the requested names; the program may define other names from the same library for itself.
- **A conflict is an error**: a name imported from a library that is also defined in the program, or a name present in two libraries.
- Classes from a library are used like classes of the program: `جديد`, `يمتد` and `مثيل_من`.
- Library functions that are asynchronous (section 12) are awaited automatically, like any function.
- **A static library** must exist at build time and becomes part of the resulting program.
- **A dynamic library**:
  - remains a separate file that must accompany the program when it runs, like dll or so files;
  - if its file is missing at build time, its header `.ر` next to it is enough to know what it contains;
  - it must contain everything the program imports; if a name is missing, the program stops with a message naming the missing names and the library version. This is detected at compile time when the library file is available, and at run time otherwise.
  - the command line and the executable look for it next to the program, then next to the executable, then in the run folder.
- File format: APL bytecode (section 10.7). Newer formats than the implementation supports are rejected with a clear message.

### 10.5 Project file (.مش)
```apl-file
{
  "format": "apl-project", "formatVersion": 1,
  "name": "لعبتي", "version": "1.0.0",
  "entry": "رئيسي.ع",
  "output": "program",
  "platforms": ["win-x64", "macos-arm64", "linux-x64"],
  "assets": "embed"
}
```
- `output`: `program`, `static-library`, or `dynamic-library`.
- `platforms`: the operating systems for which executables are required.
- `assets`: `embed` (assets included) or `external` (separate files), when exporting a web page.
- The Kitchen reads it when a folder is opened; `apl مشروع.مش` runs it; `apl build` builds its output.

### 10.6 Objects (.ك)

An object is **a single source file after compilation and before linking** with other files, like a `.o` file in C.

- **Compiling**: `apl compile file.ع` produces `file.ك`. The file is compiled on its own. What it needs from other files is **not imported as source** (importing a `.ع` file inside an object is an error); it is declared in a header `.ر` that the file imports. The names declared by headers that the file does not itself define, and that do not come from an imported library, are its **external references**.
- **Exports**: everything the file defines at its top level (functions, classes, structs, enums, namespaces, constants and variables), except names starting with `_`, as with libraries (section 10.4).
- **Linking**: `apl link a.ك b.ك ...` resolves the external references among the given objects, and checks:
  - that every reference has a definition in another object; otherwise the error «مرجع غير معرّف» (undefined reference);
  - that a name is not defined in two objects; otherwise «تعريف مكرر» (duplicate definition);
  - that the kind of a reference (function, class, ...) matches the kind of its definition, and a warning if the number of parameters of a function differs;
  - that there is no circular dependency between objects; otherwise an error;
  - the APL version the object was built with, and a warning if it differs from the linker's version.
- **Output**: a static library `.مث` with its header `.ر` (option `--out`), or a direct run (`--run`).
- **Execution order**: each object runs after the objects it depends on, so its top-level statements (such as printing) run in that order. Ties keep the order given on the command line.
- **Limits**:
  - A variable that an object uses but that is defined in another object is **copied at link time**, so it does not see later changes. Use a constant or a function instead.
  - Structs and enums defined inside a header are compiled as a copy in each object that imports the header, so their identity is not shared between objects.
  - Errors in linked objects do not carry line numbers.
  - Objects are compiled by the compiler only, not by the interpreter; a linked result runs with the same capabilities as libraries.
- File format: APL bytecode (section 10.7), and so is the library produced by linking. Newer formats than the implementation supports are rejected with a clear message. Linking accepts any extension (so the Latin alternative `.aplo` works too).

### 10.7 APL bytecode (the .مث, .مد and .ك format)

Libraries, objects, and the program embedded in an executable are **binary** files in one format, called APL bytecode. The file contains neither the program's text nor code in another language. It contains **APL instructions**: each instruction has a fixed number followed by its operands in a fixed order, much like Java `.class` files.

**Why:** a file carrying ready-made code in the host language (such as JavaScript) runs as it is, so anyone who edits it can run whatever they like with the program's permissions. Bytecode is verified before it runs: its instructions come only from the known list, its names, strings and operators follow the language's rules, and it then goes through the same checks as source code. So the file cannot carry code in the host language, and the most a tampered file can express is APL instructions.

**Layout** (integers are unsigned LEB128, numbers are 64-bit little-endian floats, text is UTF-8):

| Part | Contents |
|---|---|
| Signature | the bytes `41 50 4C 42` (`APLB`) |
| Format version | one byte, currently `1` |
| Kind | one byte: 1 static library, 2 dynamic library, 3 object, 4 library linked from objects, 5 program |
| String table | a count, then each string's byte length and bytes. Every name and string in the file is an index into this table |
| Metadata | a simple value (nothing, boolean, number, string, list, object): name, entry file, version, APL version |
| Units | a count, then for each source file (headers included) its path and instruction list |
| Attachments | a count, then for each imported static library its path and its bytecode as is; in a linked library, the objects in order |
| Checksum | CRC-32 of everything above, 4 bytes |

**Instruction:** its number, then the line and column (for error messages), then its operands as in the table below. Operand classes: `n` instruction, `n?` instruction or nothing, `L` list of instructions, `L?` list or nothing, `b` boolean, `f` number, `s` free text, `i` name, `i?` name or nothing, `I` list of names, `I?` list of names or nothing, `T` template parts (text or instruction), `P` function parameters (name, default value `n?`, and `b` for a rest parameter), and `{...}` a value from a closed set. Records: `R:pair` key and value, or spread; `R:enum` name and value `n?`; `R:field` name, value `n?` and line; `R:case` tests `L?`, body `L` and line.

**Verification on load** (an implementation should reject the file if any of these fails):
- The signature and checksum are correct and the format version is supported. A newer one is rejected with a message asking to update APL.
- Every instruction number is known, every operand has its class, and there is no data after the end.
- Every name follows the naming rules of section 2, and every closed-set value (operators, declaration kind) is in its set.
- Lengths stay inside the file, and nesting has a maximum depth.
- The program then goes through the same checks as source code (section 13), and exports and external references are derived from the instructions, not taken from the file.
- The old format (JSON carrying ready-made JavaScript) is **rejected** and must be rebuilt from source.

**Limits:** bytecode makes a program harder to read but does not prevent it. Names and strings are kept, so the program's logic can be roughly reconstructed, as Java class files can be decompiled. It is neither encryption nor a signature: it proves the file is a well-formed APL program, not who wrote it.

**Instruction table (version 1):**

| Number | Instruction | Operands in order |
|---|---|---|
| 1 | `Array` | els:L |
| 2 | `Assert` | cond:n, msg:n? |
| 3 | `Assign` | op:{`=` `+=` `-=` `*=` `/=` `%=` `**=`}, target:n, value:n |
| 4 | `Binary` | op:{`+` `-` `*` `/` `%` `**` `==` `!=` `<` `>` `<=` `>=` `in` `notin` `is` `isnot` `instanceof` `??`}, l:n, r:n, paren:b |
| 5 | `Block` | body:L, compound:b |
| 6 | `Bool` | v:b |
| 7 | `Break` | — |
| 8 | `Call` | callee:n, args:L |
| 9 | `CaseRange` | a:n, b:n |
| 10 | `ClassDecl` | name:i, base:i?, members:L, impl:I, isIface:b, compound:b |
| 11 | `ClassProto` | name:i, base:i?, compound:b |
| 12 | `Comp` | expr:n, vars:I, iter:n, cond:n? |
| 13 | `Continue` | — |
| 14 | `Defer` | expr:n |
| 15 | `DestructAssign` | targets:L, names:I, value:n |
| 16 | `Dict` | pairs:R:pair |
| 17 | `DoWhile` | body:L, cond:n, compound:b |
| 18 | `EnumDecl` | name:i, members:R:enum, compound:b |
| 19 | `ExprStmt` | expr:n |
| 20 | `Field` | name:i, init:n?, isStatic:b |
| 21 | `ForIn` | vars:I, iter:n, body:L, compound:b |
| 22 | `ForRange` | v:i, from:n, to:n, step:n?, body:L, compound:b |
| 23 | `FuncDecl` | name:i, params:P, body:L, compound:b |
| 24 | `FuncProto` | name:i, params:P, compound:b |
| 25 | `Id` | name:i |
| 26 | `If` | cond:n, then:L, else:L?, compound:b |
| 27 | `Import` | path:s, names:I? |
| 28 | `Index` | obj:n, idx:n |
| 29 | `Lambda` | params:P, body:L?, expr:n? |
| 30 | `Logical` | op:{`&&` `\|\|`}, l:n, r:n, paren:b |
| 31 | `Loop` | body:L, compound:b |
| 32 | `Member` | obj:n, name:i |
| 33 | `Method` | name:i, params:P, body:L, isStatic:b, abstract:b |
| 34 | `NamespaceDecl` | name:i, body:L, compound:b |
| 35 | `New` | callee:n, args:L |
| 36 | `Nil` | — |
| 37 | `Num` | v:f |
| 38 | `Pass` | — |
| 39 | `RangeList` | from:n, to:n, step:n? |
| 40 | `Repeat` | count:n, body:L, compound:b |
| 41 | `RepeatUntil` | body:L, cond:n, compound:b |
| 42 | `Return` | value:n? |
| 43 | `Slice` | obj:n, a:n?, b:n? |
| 44 | `Spread` | x:n |
| 45 | `Str` | v:s |
| 46 | `StructDecl` | name:i, fields:R:field, compound:b |
| 47 | `Super` | — |
| 48 | `Switch` | disc:n, cases:R:case, compound:b |
| 49 | `Ternary` | cond:n, a:n, b:n, paren:b |
| 50 | `This` | — |
| 51 | `Throw` | value:n |
| 52 | `Tpl` | parts:T |
| 53 | `Try` | body:L, catchVar:i?, catchBody:L?, finallyBody:L?, compound:b |
| 54 | `Unary` | op:{`-` `+` `!`}, x:n |
| 55 | `Update` | op:{`++` `--`}, target:n |
| 56 | `VarDecl` | name:i, init:n?, kind:{`var` `const`}, extern:b |
| 57 | `VarDestructure` | names:I, init:n, kind:{`var` `const`} |
| 58 | `While` | cond:n, body:L, compound:b |

---

## 11. Errors

```apl
حاول {
    اقذف "حدث خطأ"            // or: ارمِ, throw
} امسك (خ) {                   // or: التقط, catch — the parentheses and the variable are optional
    اطبع_سطر("أُمسك:", خ)
} أخيراً {                      // finally — always runs
    اطبع_سطر("انتهى")
}
```
- **Any value** may be thrown: a string, a number, a dictionary or an object. It reaches `امسك` unchanged.
- Run-time errors (division by zero, reading from `عدم`, a function that does not exist, ...) reach `امسك` as an **Arabic string** describing the error.
- `حاول` requires `امسك`, `أخيراً`, or both.
- An error that is not caught ends the program, and its message must be shown with a line number: `خطأ (السطر 4): قسمة على صفر`.

```apl
حاول { اقذف {رمز: 404, رسالة: "غير موجود"} } امسك (خ) { اطبع_سطر(خ.رمز) }
حاول { اطبع_سطر(1 / 0) } امسك (خ) { اطبع_سطر(خ) }       // division by zero
```

---

## 12. Concurrency

Some built-in functions **wait** for something outside the program: `انتظر` (time), `اقرأ` (user input), `طلب` and `طلب_json` (network), and loading images, sounds, or training neural networks, among others. These functions are marked «تنتظر» (waits) in the standard library reference.

- The programmer calls them like ordinary functions, **without an await keyword**. The implementation must wait for their result before running the next line.
- A function that calls an asynchronous function becomes asynchronous too: its callers wait for it, automatically, and so on.
- To run work together: `مهمة(دالة)` starts work without waiting for it; `انتظر_مهمة(م)` waits for one; `انتظر_الكل(قائمة_مهام)` waits for all of them; `انتظر_الأسرع(قائمة_مهام)` waits for the first to finish; and `بمهلة(م، ميلي_ثانية)` waits for a limited time.
- `ابدأ_حلقة(دالة(زمن) {...})` calls the function with each rendering frame, and `زمن` is the time since the previous frame, in seconds.
- **Program end**: the program ends when it reaches its end and no tasks, render loops, timers or windows are still waiting for events.
- An implementation should not freeze its user interface during long loops, and should allow the program to be stopped at any moment.

---

## 13. Diagnostics before running

Before running, the whole program is checked (after the imported files are included). The result of the check must be the same in both modes of execution.

**Errors that prevent running:**
- Writing errors: an unknown token, an unclosed string or template, a missing parenthesis, an incomplete statement, ...
- An imported file that does not exist.
- A base class that is not defined.
- A duplicate class, interface, struct, enum or namespace name (section 9.4).
- A class that does not define the methods of an interface it implements, or an undefined interface (section 8.2).
- A declaration in a header without a definition, or a statement that is not allowed in a header, or a function without a body in a `.ع` file (section 10.3).
- A library that is missing, corrupt or in a newer format, or an imported name it does not contain, or a name that conflicts between a library and the program or between two libraries (section 10.4).

**Warnings that do not prevent running:**
- An undefined name, with a suggestion of a close name.
- A number of arguments that does not match the definition of a function.
- Chained comparisons (section 5.1).

Each message should carry the file, line and column, and be written in Arabic.

**Diagnostic output for tools:** an implementation that provides a command line should offer a check that prints its result as a single JSON object on one line, for editors to read. In the reference implementation this is the command `apl --check --json`:

```json
{"ok": false, "entry": "رئيسي.ع", "diagnostics": [
  {"file": "رئيسي.ع", "line": 3, "col": 11, "severity": "error", "message": "تعبير غير متوقع: نهاية السطر"}
]}
```

`line` and `col` start at 1. `severity` is `error` or `warning`. `file` is a path relative to the folder of the entry file. The field `endCol` is optional. The exit code is 0 if there are no errors, and 1 if there is at least one error.

---

## 14. Execution and runtime environments

### 14.1 Entry file
The program is executed from its entry file, line by line from the top, after the files it imports are included before it, in their import order.

### 14.2 Environments
| Environment | What is available |
|---|---|
| Browser (the Kitchen, or a standalone HTML page) | the whole library: graphics, physics, sound, interfaces, network and storage |
| Command line `apl` (Node.js) | text, arithmetic, lists, files on disk, input and network; no graphics, sound or interfaces |
| Executable file (Windows, macOS, Linux) | like the command line, with the program embedded as bytecode (section 10.7) along with its data files, but not its source text |

Calling a function the environment does not support is a run-time error that gives the reason («الرسوميات تحتاج إلى متصفح» — graphics need a browser).

### 14.3 Files
- In the browser, files are read and written inside the project itself.
- On the command line, files are read from the program's folder, and `اكتب_ملف` writes into it only. Writing outside it (for example with `../`) is an error.
- In an executable, the embedded files are read, and `اكتب_ملف` writes into the current run folder only.

### 14.4 Program arguments
`وسائط_البرنامج()` returns the list of words written after the program name when it is run from the command line or as an executable file. It is empty in the browser.

### 14.5 Exit code
On the command line and in an executable: `0` if the program ends without errors, and `1` if an error occurs (including what `اطبع_خطأ` prints).

### 14.6 Assets
- An asset is a file the program uses that is not code: an image, a model, a sound, a font, or data. Its type is known from its extension; `نوع_الملف(path)` returns it, and `الامتدادات_المدعومة(type?)` lists the supported extensions.
- An implementation in the browser should understand:
  - **Images**: PNG, JPEG, GIF, WebP, AVIF, BMP, ICO, SVG, TGA, TIFF, HDR, EXR. High dynamic range images (HDR and EXR) are converted to ordinary colours.
  - **Models**: OBJ, glTF/GLB, FBX, STL, PLY, DAE, 3MF, 3DS.
  - **Sounds**: MP3, WAV, OGG, M4A, AAC, FLAC, Opus.
  - **Fonts**: TTF, OTF, WOFF, WOFF2.
- `تحميل_نموذج` merges all parts of a model into one mesh, centres it and scales it to fit a cube of side 1 unless the original size is requested. The model takes the colour and texture of its first material if no colour is given.
- Files linked from a model (such as `.bin` and images of glTF) are requested by their paths relative to it.
- **Asset pack `.حز`** is an ordinary zip file. `حمل_حزمة(path، prefix?)` opens it at run time, so its files become available as if they were in the project (under the prefix, if one is given).
- **Embedding or external files**: when exporting a web page, the programmer chooses: all assets embedded in one HTML file, or external files next to the page that are loaded at run time. Dynamic libraries remain external in the second option.

---

## 15. Standard library

The standard library is part of the language: its names are available in every program without an import.
- Each function has an Arabic name, usually an English synonym (`اطبع_سطر` = `println`), and sometimes Arabic synonyms (`طول` and `الطول`).
- All of them can be called as methods on values (section 5.6).
- A variable or function may be defined with the name of a built-in function; the built-in name is then hidden in its scope.

Groups: input and output, types and conversion, mathematics, randomness, text, lists, dictionaries, sets, time and date, timing and control, parallel tasks, files and storage, assets and files, two- and three-dimensional graphics, the draw and input loop, physics, sound, artificial intelligence, graphical interfaces, and networking.

The complete list with signatures, descriptions and examples is generated automatically from the reference implementation.

---

## 16. Implementation-defined behaviour and open points

These matters are not defined by the specification in version 1.0, and may be defined later. Portable programs should not depend on them.

1. **Arithmetic on non-numbers**: `"3" * 2`, `صحيح + 1`, or comparing a list with a number. The reference implementation follows JavaScript's conversion rules.
2. **Length of text**: `طول("😀")` gives `2` in the reference implementation (UTF-16 code units), while iterating over the text with `لكل` gives one character. This may be unified in a later version.
3. **Number precision**: double precision decimals, so `0.1 + 0.2` is not exactly `0.3`. There is no large integer type yet.
4. **Order of numeric-looking dictionary keys**: keys that look like integers may be ordered before the others.
5. **Access keywords** (`خاص`...) and **export** (`تصدير`) and **selective source import**: syntactically accepted, with no effect.
6. **Static types**: there are no type annotations in this version.
7. **Compatibility with the C++ desktop version**: the syntax of colon blocks closed by «نهاية» (section 2.2) comes from it; full compatibility is not guaranteed.

---

## Appendix A: Keyword table

The reserved words. They are matched after normalisation (section 1.2), so «أرجع» and «ارجع» are the same.

| Meaning | Arabic | English |
|---|---|---|
| variable declaration | متغير، دع | var، let |
| constant | ثابت | const |
| function | دالة | func، function، def |
| return | ارجع (أرجع) | return |
| if | اذا (إذا) | if |
| else | والا (وإلا) | else، otherwise |
| else if | والا_اذا | elif |
| while loop | بينما، طالما | while |
| for | لكل، لكل_عنصر | for |
| in | في | in |
| repeat | كرر | repeat |
| stop loop | توقف، اوقف، اكسر | break |
| continue loop | استمر، تخطى | continue |
| class | صنف | class |
| create object | جديد | new |
| current object | هذا | this |
| parent class | الاب (الأب) | super |
| inheritance | يمتد | extends |
| true | صحيح، صواب، نعم | true |
| false | خطا (خطأ)، كلا | false |
| nil | عدم، لا_شيء، فارغ، غير_معرف | nil، null، none |
| and | و | and، && |
| or | او (أو) | or، \|\| |
| not | ليس | not، ! |
| try | حاول | try |
| catch | امسك، التقط | catch |
| finally | اخيرا (أخيراً) | finally |
| throw | اقذف، ارم (ارمِ)، ارمي | throw |
| lambda | لامدا | lambda |
| namespace | فضاء | namespace |
| struct | هيكل | struct |
| import | استورد | import |
| switch | اختر | switch |
| case | حالة | case |
| default | افتراضي | default |
| pass | مرر | pass |
| do | افعل | do |
| until | حتى | until |
| unless | الا_اذا (إلا_إذا) | unless |
| enum | تعداد | enum |
| defer | مؤجل | defer |
| assert | تاكد (تأكد) | assert |
| end of block | نهاية، نهاية_دالة، نهاية_صنف، نهاية_فضاء، نهاية_اذا، نهاية_بينما، نهاية_لكل، نهاية_هيكل | end، endif، endfunc |

## Appendix B: Contextual words

These are not reserved, so they may be names. They have a special meaning in one position only:

| Word | Position |
|---|---|
| حلقة، loop | before a block: an infinite loop |
| طابق، عندما، match، when | at the start of a statement: like «اختر» |
| واجهة، interface | before a name and a block: an interface definition |
| يطبق، implements | after a class name |
| ساكن، static | before a member of a class |
| خاص، عام، محمي، تجاوز، مجرد، نهائي (private، public، protected، override، abstract، final) | before a class member, with no effect |
| تصدير، صدر، export | before a definition, with no effect |
| من، from | in «لكل ي من ...» and in «من "ملف" استورد ...» |
| إلى، to | in ranges: «من 1 إلى 5» and «حالة 1 إلى 5» |
| خطوة، بخطوة، step | in ranges |
| مرات، مرة، مره، times | after a count in «كرر» |
| هو، is، ليس_هو، is_not | identity comparison |
| مثيل_من، instanceof | class or type check |
| `_` | «حالة _» the default case |
