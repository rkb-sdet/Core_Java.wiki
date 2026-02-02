# Lecture 76: Collecting Stream Parsed Data Back into Collections

## Why `collect()` is needed

* Till now, we were:

  * Taking a **List**
  * Converting it to a **Stream**
  * Applying operations like `filter`, `map`, `sorted`
  * Printing results directly
* **Real-time projects don’t work like this** ❌
* In real scenarios, you:

  * Modify data
  * **Create a new collection** (List / Set / Map)
  * Pass that modified collection to other methods, layers, or validations

➡️ This is where **`collect()`** becomes important.

---

## What is `collect()`?

* `collect()` is a **terminal operation**
* It:

  * Collects the output of all previous stream operations
  * Converts it back into a **Collection**
* Commonly used with **Collectors**

```java
collect(Collectors.toList())
```

---

## Converting Stream back to List

### Example: Convert names to uppercase and store in a new list

```java
List<String> names = Arrays.asList("Rama", "Krishna", "Sita", "Radha");

List<String> newList = names.stream()
                            .map(s -> s.toUpperCase())
                            .collect(Collectors.toList());
```

* `map()` modifies data
* `collect()` stores final output into a **new List**
* Now `newList` can be used anywhere in your code

---

## Using List methods after `collect()`

Once data is back into a List, you can use **all List operations**.

### Get first element from the list

```java
System.out.println(newList.get(0));
```

* Earlier, we printed everything blindly
* Now we can access **specific elements** using index

---

## Alternative: Getting first result without `collect()`

If your requirement is **only to print the first result**, `collect()` is not mandatory.

### Use `limit(1)`

```java
names.stream()
     .filter(s -> s.endsWith("a"))
     .map(String::toUpperCase)
     .limit(1)
     .forEach(System.out::println);
```

✔ Same output
✔ No need to convert back to List

⚠️ But in **real projects**, data is usually reused → `collect()` is preferred

---

## Other Collection Types with `collect()`

* `Collectors.toList()` → List
* `Collectors.toSet()` → Set (unique values)
* `Collectors.toMap()` → Map

---

## Interview Problem: Print Unique Numbers from Array

### Given Array

```java
Integer[] values = {3, 2, 2, 7, 5, 1, 9};
```

### Print unique numbers using Streams

```java
Arrays.asList(values)
      .stream()
      .distinct()
      .forEach(System.out::println);
```

### Output

```
3 2 7 5 1 9
```

* `distinct()` removes duplicates
* No loops, no conditions
* **Very powerful for interviews** ⭐

---

## Sorting the Unique Numbers

```java
Arrays.asList(values)
      .stream()
      .distinct()
      .sorted()
      .forEach(System.out::println);
```

### Output

```
1 2 3 5 7 9
```

---

## Interview Question: Get 3rd Element After Sorting

### Step 1: Collect sorted unique numbers into List

```java
List<Integer> sortedList = Arrays.asList(values)
        .stream()
        .distinct()
        .sorted()
        .collect(Collectors.toList());
```

### Step 2: Get element at index 2 (3rd position)

```java
System.out.println(sortedList.get(2));
```

### Output

```
3
```

📌 Indexing reminder:

* Index starts from `0`
* 3rd element → `get(2)`

---

## Key Interview Takeaways

* `collect()` is used to **reuse modified data**
* Helps convert stream output into:

  * List
  * Set
  * Map
* Streams solve common interview problems easily:

  * Print unique elements
  * Sort array
  * Fetch nth index
* Shows **strong Java & functional programming skills**

---

## Final Note

* Interview panels may include:

  * Developers
  * Database engineers
  * DevOps
* They often test **Core Java**, not just Selenium or API tools
* Streams are a **favorite area for interviewers**

➡️ Practice stream programs regularly to stand out 🚀

---

**End of Java Streams Section**
