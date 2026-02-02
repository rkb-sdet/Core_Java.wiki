# Java Streams – `forEach`, `filter`, and `limit`

## 1. Objective of This Lecture

In this lecture, you learn:
- How to **print elements of a collection using Streams**
- How to use **`forEach()`** terminal operation
- How to apply **conditions using `filter()`**
- How to **limit results using `limit()`**

All this is done **without using loops**.

---

## 2. Problem Statement

We already have a list of names.

### Requirements:
1. Print all names in the list
2. Print **only names whose length is greater than 4**
3. Print **only the first matching result**

---

## 3. Traditional Java Approach (Without Streams)

To print names based on condition, normally we would:
- Use `for` loop
- Check length using `if`
- Print using `System.out.println()`

➡️ This usually takes **8–10 lines of code**.

Streams allow us to do the same in **one single line**.

---

## 4. Stream Pipeline Concept (Very Important)

A Stream works like a **pipeline**:

```
Collection → Stream → Filter → Terminal Operation
```

- **Stream**: Converts collection into stream
- **Filter**: Applies condition and creates a new stream
- **Terminal Operation**: Produces result (`forEach`, `count`, etc.)

---

## 5. Printing Names Using Streams (`forEach`)

### Example List:

```java
List<String> names = new ArrayList<>();
names.add("Ankit");
names.add("Don");
names.add("Alicea");
names.add("Adam");
names.add("Object");
```

---

## 6. Print Names Whose Length > 4 (Using Streams)

### Single-Line Stream Code:

```java
names.stream()
     .filter(s -> s.length() > 4)
     .forEach(s -> System.out.println(s));
```

### Output:
```
Object
Alicea
```

---

## 7. Line-by-Line Explanation

### `names.stream()`
- Converts the list into a **main stream**

### `.filter(s -> s.length() > 4)`
- `s` represents **each name**
- Keeps only names whose length is **greater than 4**
- Creates a **new filtered stream**

### `.forEach(s -> System.out.println(s))`
- `forEach` is a **terminal operation**
- Pulls each element from the filtered stream
- Prints each value

---

## 8. What is `forEach()`?

### Key Points:
- Terminal operation
- Iterates over each element of the stream
- Replaces traditional loops
- Accepts **Lambda Expression**

### Syntax:

```java
.forEach(element -> action)
```

---

## 9. Limiting the Output Using `limit()`

### Requirement:
Print **only the first matching name** whose length > 4

### Stream Code:

```java
names.stream()
     .filter(s -> s.length() > 4)
     .limit(1)
     .forEach(s -> System.out.println(s));
```

### Output:
```
Object
```

---

## 10. Explanation of `limit()`

### `limit(1)`
- Restricts the stream to **only one result**
- Even if many names match, only first one is processed

➡️ Very useful when you want **sample data** or **top results**

---

## 11. Important Notes

- `filter()` → Intermediate operation
- `forEach()` → Terminal operation
- Streams do **not modify the original list**
- Operations execute only when a terminal operation is called

---

## 12. Comparison: Normal vs Stream Approach

| Normal Java | Java Streams |
|-----------|--------------|
| Uses loops | No loops |
| More code | Very less code |
| Harder to read | Very readable |
| Manual iteration | Automatic iteration |

---

## 13. Key Takeaways

- `forEach()` is used to **process and print elements**
- `filter()` creates a **new stream based on condition**
- `limit()` controls how many results you want
- Streams make code **short, clean, and optimized**

---

## 14. What’s Next?

➡️ Next lecture introduces **`map()` operation**
➡️ Used to **transform data** inside streams

🚀 Streams + Lambda = Powerful Java Code
