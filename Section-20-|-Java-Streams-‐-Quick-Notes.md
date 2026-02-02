# Java Streams – Consolidated Notes

---

## 1. What is Java Stream
- Stream is a sequence of elements supporting **functional-style operations**.
- It does **not store data**; it processes data from Collections, Arrays, etc.
- Operations are executed only when a **terminal operation** is invoked.
- Stream operations do **not modify the original collection**.

---

## 2. Stream Creation

### From List
```java
List<String> names = Arrays.asList("Rama", "Sam", "Alex", "John");
names.stream();
```

### From Array
```java
Integer[] values = {3, 2, 2, 7, 5, 1, 9};
Arrays.stream(values);
```

---

## 3. Stream Operations Types

### 3.1 Intermediate Operations
- Return a **new Stream**
- Lazy in nature

Common Intermediate Operations:
- `filter()`
- `map()`
- `sorted()`
- `distinct()`
- `limit()`

### 3.2 Terminal Operations
- Trigger stream execution
- Return non-stream result

Common Terminal Operations:
- `forEach()`
- `collect()`
- `count()`
- `anyMatch()`

---

## 4. filter()
- Used to filter elements based on a condition

```java
names.stream()
     .filter(s -> s.length() > 4)
     .forEach(System.out::println);
```

---

## 5. forEach()
- Terminal operation
- Used to process each element of the stream

```java
names.stream()
     .forEach(name -> System.out.println(name));
```

---

## 6. limit()
- Restricts the number of elements in the stream

```java
names.stream()
     .filter(s -> s.length() > 4)
     .limit(1)
     .forEach(System.out::println);
```

---

## 7. map()
- Used to transform each element

```java
names.stream()
     .map(String::toUpperCase)
     .forEach(System.out::println);
```

---

## 8. anyMatch()
- Returns `true` if any element matches condition

```java
boolean result = names.stream()
                      .anyMatch(s -> s.equalsIgnoreCase("Rama"));
```

---

## 9. sorted()
- Sorts elements in natural order

```java
names.stream()
     .sorted()
     .forEach(System.out::println);
```

---

## 10. distinct()
- Removes duplicate elements

```java
Arrays.stream(values)
      .distinct()
      .forEach(System.out::println);
```

---

## 11. collect()
- Collects stream results back into a Collection

### Convert Stream to List
```java
List<String> newList = names.stream()
                            .map(String::toUpperCase)
                            .collect(Collectors.toList());
```

---

## 12. Using Collected List

```java
String firstElement = newList.get(0);
System.out.println(firstElement);
```

---

## 13. Stream with Integer Array Examples

### Print Unique Numbers
```java
Integer[] values = {3, 2, 2, 7, 5, 1, 9};

Arrays.stream(values)
      .distinct()
      .forEach(System.out::println);
```

### Sort and Get 3rd Element
```java
List<Integer> sortedList = Arrays.stream(values)
                                 .distinct()
                                 .sorted()
                                 .collect(Collectors.toList());

System.out.println(sortedList.get(2));
```

---

## 14. Stream Rules
- Stream can be **used only once**
- After terminal operation, stream is **closed**
- Order of operations matters

---

## 15. Common Stream Pipeline Pattern
```java
collection.stream()
          .intermediateOperation()
          .intermediateOperation()
          .terminalOperation();
```

---

## 16. Summary of Common Methods

| Method | Type | Purpose |
|------|------|--------|
| filter | Intermediate | Filter data |
| map | Intermediate | Transform data |
| sorted | Intermediate | Sort elements |
| distinct | Intermediate | Remove duplicates |
| limit | Intermediate | Limit result size |
| forEach | Terminal | Process elements |
| collect | Terminal | Convert to collection |
| anyMatch | Terminal | Condition check |

---

End of Java Streams consolidated notes.
