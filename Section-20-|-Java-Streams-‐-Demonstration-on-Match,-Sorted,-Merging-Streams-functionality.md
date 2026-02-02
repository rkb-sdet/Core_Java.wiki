# Java Streams – `match()`, `sorted()`, and Merging Streams (Lecture 75)

## 1. Objective of This Lecture

In this lecture, you will learn:
- How to **merge two ArrayLists using Streams**
- How to **sort merged streams**
- How to use **`anyMatch()`** for validation
- Difference between **`filter()`** and **`match()`**
- Real-time **Selenium validation use cases**

---

## 2. Problem Statement

### Requirements:
1. You have **two different lists**
2. Merge both lists into one
3. Sort the merged list
4. Check whether a **specific value is present or not**
5. Return **true / false** based on result

---

## 3. Sample Data – Two Lists

```java
List<String> names = Arrays.asList("Adam", "Don", "Alex", "Brian");
List<String> names1 = Arrays.asList("Rama", "Zara", "Alicea", "Mike");
```

---

## 4. Merging Two Lists Using Streams

### Key Method:
👉 `Stream.concat()`

This method **combines two streams into one single stream**.

---

### Code Example – Merge and Print

```java
Stream<String> newStream = Stream.concat(
        names.stream(),
        names1.stream()
);

newStream.forEach(System.out::println);
```

### Output:
```
Adam
Don
Alex
Brian
Rama
Zara
Alicea
Mike
```

---

## 5. Sorting the Merged Stream

```java
Stream.concat(names.stream(), names1.stream())
      .sorted()
      .forEach(System.out::println);
```

### Output (Sorted):
```
Adam
Alex
Alicea
Brian
Don
Mike
Rama
Zara
```

---

## 6. Important Rule About Streams ⚠️

❗ **Streams can be consumed only once**

- Once a terminal operation is used (`forEach`, `count`, `match`),
- You **cannot reuse the same stream again**
- You must **create a new stream**

---

## 7. Using `anyMatch()` – Boolean Validation

### Requirement:
Check whether **"Adam"** is present in the merged list.

---

### Code Example:

```java
boolean flag = Stream.concat(names.stream(), names1.stream())
                     .anyMatch(s -> s.equalsIgnoreCase("Adam"));

System.out.println(flag);
```

### Output:
```
true
```

---

## 8. Using Assertion with `anyMatch()` (Test Validation)

```java
Assert.assertTrue(flag);
```

- If value exists → test **passes**
- If value does not exist → test **fails**

---

## 9. Difference Between `filter()` and `match()`

| Feature | filter() | match() |
|------|--------|--------|
| Return type | Stream | boolean |
| Purpose | Get subset of data | Validation |
| Used for | Further processing | Assertions |
| Terminal operation | ❌ No | ✅ Yes |

---

## 10. Why `match()` is Important in Automation?

### Real-Time Selenium Scenario:

- Get all row values using `getText()`
- Store them in a list
- Validate whether **expected text is present**

### Stream Solution:

```java
boolean result = list.stream()
                     .anyMatch(s -> s.equals("ExpectedText"));
```

➡️ No loops
➡️ Clean validation
➡️ Interview-friendly solution

---

## 11. Types of Match Operations

- `anyMatch()` → returns true if **any element matches**
- `allMatch()` → returns true if **all elements match**
- `noneMatch()` → returns true if **no elements match**

---

## 12. Key Takeaways

- `Stream.concat()` merges two lists
- `sorted()` orders stream data
- `anyMatch()` returns boolean for validations
- Streams simplify **assertions and checks**
- Very powerful for **Selenium test validations**

---

## 13. Interview Tip 💡

If interviewer asks:
> "Check whether element exists in a list"

Answer with:
```java
list.stream().anyMatch(condition)
```

This shows **modern Java + optimization mindset**.

---

## 14. What’s Next?

➡️ More Stream utilities and real-world examples
➡️ Advanced automation use cases

🚀 Keep practicing Streams – this is senior-level Java
