# Java Streams & Lambda Expressions (Java 8)

## 1. What is this section about?
This section introduces **Java Streams** and **Lambda Expressions**, which were added in **Java 8** to write:
- Cleaner code
- Less lines of code
- More readable and optimized programs

Streams are mainly used to **process data from collections** like:
- `ArrayList`
- `List`
- `Set`

---

## 2. What is a Java Stream?

### Simple Meaning:
A **Stream** is a way to **process data from a collection** (like filtering, counting, sorting) **without using complex loops**.

### Important Points:
- Introduced in **Java 8**
- Used for **aggregate operations** (filter, count, map, etc.)
- Works with **Collections**, not with individual variables
- Helps reduce **code complexity**

> Think of Stream as a **pipeline** where data flows and operations are applied step by step.

---

## 3. Why do we need Streams?

Before Java 8:
- We used `for` loops
- More lines of code
- Harder to read and maintain

With Streams:
- Very few lines of code
- No explicit loops
- More readable and professional code

---

## 4. Problem Statement (Example Used in Lecture)

### Task:
1. Store multiple names in a list
2. Find **how many names start with letter 'A'**

---

## 5. Traditional Java Approach (Without Streams)

### Step-by-step Logic:
1. Create an `ArrayList`
2. Add names into the list
3. Loop through the list using `for` loop
4. Check each name using `startsWith("A")`
5. Increase count when condition matches

---

### Example Code (Old Java Style):

```java
import java.util.ArrayList;
import java.util.List;

public class TestOne {
    public static void main(String[] args) {

        List<String> names = new ArrayList<>();
        names.add("Ankit");
        names.add("Don");
        names.add("Alex");
        names.add("Adam");
        names.add("Brian");

        int count = 0;

        for (int i = 0; i < names.size(); i++) {
            String actualName = names.get(i);
            if (actualName.startsWith("A")) {
                count++;
            }
        }

        System.out.println(count);
    }
}
```

### Output:
```
3
```

### Explanation:
- `names.get(i)` → fetches each element from list
- `startsWith("A")` → checks first letter
- `count++` → increments count when condition matches

---

## 6. Problems with Traditional Approach

- Too many lines of code
- Manual looping required
- More chances of error
- Harder to read for large logic

---

## 7. Introduction to Lambda Expressions

### What is Lambda?
A **Lambda Expression** is a **short way to write methods** without creating a full method.

### Simple Example:

```java
(name) -> name.startsWith("A")
```

This replaces:
```java
if(name.startsWith("A"))
```

Lambda works **very well with Streams**.

---