# 200 Core Java Interview Questions & Answers
### For 10+ Years Experienced Developers — Simple Terms, Clear Examples

---

## Table of Contents
1. OOP & Java Basics (Q1–Q25)
2. String Handling (Q26–Q35)
3. Collections Framework (Q36–Q60)
4. Multithreading & Concurrency (Q61–Q85)
5. Exception Handling (Q86–Q95)
6. Java 8+ Features (Q96–Q115)
7. JVM Internals & Memory Management (Q116–Q130)
8. Generics (Q131–Q140)
9. I/O & Serialization (Q141–Q150)
10. Design Patterns (Q151–Q160)
11. JDBC & Database Basics (Q161–Q165)
12. Annotations & Reflection (Q166–Q170)
13. Enums, Interfaces & Inner Classes (Q171–Q180)
14. Misc, Best Practices & Modern Java (Q181–Q200)

---

## 1. OOP & Java Basics

**Q1. What are the four pillars of OOP?**
Encapsulation (hiding data behind methods), Inheritance (reusing code from a parent class), Polymorphism (same method behaving differently), and Abstraction (showing only essential details).
```java
class Animal {
    void sound() { System.out.println("Some sound"); }
}
class Dog extends Animal {
    void sound() { System.out.println("Bark"); } // Polymorphism + Inheritance
}
```

**Q2. Difference between JDK, JRE, and JVM?**
JVM runs bytecode. JRE = JVM + libraries needed to run a Java program. JDK = JRE + compiler and tools needed to develop Java programs. Simply: JDK is for developers, JRE is for running apps, JVM is the engine.

**Q3. Why is Java platform independent?**
Java code compiles to bytecode (.class files), not machine code. Any machine with a JVM can run that bytecode, regardless of OS. "Write once, run anywhere."

**Q4. Difference between == and .equals()?**
`==` compares references (memory address) for objects, and values for primitives. `.equals()` compares actual content (if overridden).
```java
String a = new String("hi");
String b = new String("hi");
System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

**Q5. What is method overloading vs overriding?**
Overloading = same method name, different parameters, resolved at compile time (same class). Overriding = subclass redefines parent method with same signature, resolved at runtime.
```java
class Calc {
    int add(int a, int b) { return a+b; }      // overload
    double add(double a, double b){ return a+b; }
}
```

**Q6. Can we overload the main method?**
Yes, but JVM always calls `public static void main(String[] args)` as the entry point. Overloaded versions must be called explicitly from within.

**Q7. What is constructor chaining?**
Calling one constructor from another using `this()` (same class) or `super()` (parent class), used to avoid duplicate initialization code.
```java
class Person {
    Person() { this("Unknown"); }
    Person(String name) { System.out.println(name); }
}
```

**Q8. Difference between abstract class and interface?**
Abstract class can have state (instance variables) and both abstract + concrete methods; supports single inheritance. Interface (pre-Java 8) had only abstract methods; now supports default/static methods too, and a class can implement multiple interfaces.

**Q9. Why does Java not support multiple inheritance with classes?**
To avoid the "Diamond Problem" — ambiguity when two parent classes have the same method. Java allows multiple inheritance through interfaces instead, where conflicts must be explicitly resolved.

**Q10. What is the diamond problem and how do default methods in interfaces solve/cause it?**
If a class implements two interfaces with the same default method, Java forces you to override it explicitly, removing ambiguity — the compiler won't guess which one to use.
```java
interface A { default void hi(){System.out.println("A");} }
interface B { default void hi(){System.out.println("B");} }
class C implements A, B {
    public void hi(){ A.super.hi(); } // must resolve explicitly
}
```

**Q11. What is polymorphism, compile-time vs runtime?**
Compile-time (static) polymorphism = method overloading. Runtime (dynamic) polymorphism = method overriding, resolved using the actual object type at runtime via dynamic method dispatch.

**Q12. What is dynamic method dispatch?**
When a parent reference holds a child object, the overridden method of the child class is called at runtime, not the parent's version.
```java
Animal a = new Dog();
a.sound(); // calls Dog's sound(), decided at runtime
```

**Q13. What is encapsulation and why is it important?**
Wrapping data (fields) and code (methods) together, keeping fields private and exposing controlled access via getters/setters. It protects data integrity and hides internal implementation.

**Q14. What is the `final` keyword used for?**
`final` variable = value can't change (constant). `final` method = can't be overridden. `final` class = can't be extended (e.g., `String`, `Integer`).

**Q15. What is `static` keyword used for?**
Belongs to the class, not instances. Static variables are shared across all objects; static methods can be called without creating an object.
```java
class Counter {
    static int count = 0;
    Counter(){ count++; }
}
```

**Q16. Can static methods be overridden?**
No. Static methods are resolved at compile time (method hiding, not overriding). If a subclass defines the same static method, it "hides" the parent's version rather than overriding it.

**Q17. What is the difference between instance and static initialization blocks?**
Static block runs once when the class is loaded. Instance block runs every time an object is created, before the constructor.

**Q18. What is object cloning in Java?**
Creating an exact copy of an object using `clone()` from `Cloneable` interface. Default clone is shallow (copies references, not nested objects); deep clone requires manually copying nested objects.

**Q19. Difference between shallow copy and deep copy?**
Shallow copy copies the object but nested object references still point to the same memory. Deep copy creates new copies of nested objects too, making them fully independent.

**Q20. What is the `this` keyword used for?**
Refers to the current object instance. Used to resolve naming conflicts between instance variables and parameters, or to chain constructors/methods.

**Q21. What is the `super` keyword used for?**
Refers to the immediate parent class. Used to call parent constructors, methods, or access parent fields hidden by the subclass.

**Q22. What is composition vs inheritance, and when to prefer which?**
Inheritance = "is-a" relationship (Dog IS-A Animal). Composition = "has-a" relationship (Car HAS-A Engine), achieved by holding a reference to another object. Prefer composition for flexibility — it avoids tight coupling and the fragile base class problem.

**Q23. What is the difference between a class and an object?**
A class is a blueprint/template defining structure and behavior. An object is a runtime instance of that class, occupying actual memory (on the heap).

**Q24. What are access modifiers in Java?**
`private` (class only), default/package-private (same package), `protected` (package + subclasses), `public` (everywhere). Used to control visibility and enforce encapsulation.

**Q25. What is the difference between pass by value and pass by reference in Java?**
Java is always pass-by-value. For objects, the *value of the reference* (memory address) is passed, so you can modify the object's fields, but reassigning the reference inside the method doesn't affect the caller's variable.
```java
void change(StringBuilder sb){ sb.append("x"); sb = new StringBuilder("new"); }
// caller's sb still has "x" appended, not "new"
```

## 2. String Handling

**Q26. Why is String immutable in Java?**
For security (used in class loading, network connections), thread-safety (safe to share across threads), caching (String pool reuse), and consistent hashcode (safe as HashMap keys). Once created, a String's internal char/byte array is never modified.

**Q27. What is the String Pool (String Constant Pool)?**
A special memory area in heap where String literals are stored. If a literal already exists, Java reuses it instead of creating a new object, saving memory.
```java
String a = "hello";
String b = "hello";
System.out.println(a == b); // true, same pool reference
```

**Q28. Difference between String, StringBuilder, and StringBuffer?**
String is immutable. StringBuilder is mutable and fast but not thread-safe. StringBuffer is mutable and thread-safe (synchronized methods) but slower. Use StringBuilder for single-threaded string manipulation.

**Q29. What happens when you use `new String("abc")`?**
It creates a new object on the heap (outside the pool), even if "abc" already exists in the pool. So `new String("abc") == "abc"` is false, though `.equals()` is true.

**Q30. What is `intern()` method in String?**
It returns the pooled reference for a String. If not already in the pool, it adds it and returns that reference.
```java
String s = new String("hi").intern();
System.out.println(s == "hi"); // true
```

**Q31. How does String concatenation work internally with `+`?**
The compiler converts `+` into `StringBuilder.append()` calls behind the scenes for concatenation. But doing this in a loop is inefficient since a new StringBuilder is created each iteration — better to declare one StringBuilder outside the loop.

**Q32. Why should you avoid String concatenation in loops?**
Each `+` creates a new String object (immutability), wasting memory and CPU. Use StringBuilder.append() instead for better performance in loops.

**Q33. How do you compare two Strings for equality correctly?**
Always use `.equals()` or `.equalsIgnoreCase()`, never `==`, since `==` checks reference equality, not content.

**Q34. What is the time complexity of String.equals() and hashCode()?**
`equals()` is O(n) in worst case (compares each character). `hashCode()` is also O(n) as it processes all characters, but Java caches the computed hashcode after first call so repeated calls are O(1).

**Q35. How would you reverse a String in Java without using library methods?**
```java
String str = "hello";
char[] chars = str.toCharArray();
int left = 0, right = chars.length - 1;
while (left < right) {
    char temp = chars[left];
    chars[left++] = chars[right];
    chars[right--] = temp;
}
System.out.println(new String(chars)); // olleh
```

## 3. Collections Framework

**Q36. What is the Collections Framework hierarchy?**
Root interfaces: `Collection` (List, Set, Queue) and `Map` (not part of Collection). List keeps order and allows duplicates, Set has unique elements, Queue is FIFO/priority based, Map stores key-value pairs.

**Q37. Difference between ArrayList and LinkedList?**
ArrayList uses a dynamic array — fast random access O(1), slow insert/delete in middle O(n). LinkedList uses doubly-linked nodes — slow random access O(n), fast insert/delete O(1) once position is found. Use ArrayList for frequent reads, LinkedList for frequent insert/delete.

**Q38. Difference between ArrayList and Vector?**
Vector is synchronized (thread-safe but slower), ArrayList is not synchronized (faster, use in single-threaded or with external synchronization). Vector is a legacy class, largely replaced by ArrayList + Collections.synchronizedList().

**Q39. How does HashMap work internally?**
It uses an array of buckets. `hashCode()` of the key determines the bucket index. Each bucket holds a linked list (or a balanced tree if that bucket has 8+ entries, since Java 8) of entries to handle collisions.
```java
map.put("A", 1); // hash("A") -> bucket index -> stores Entry(key, value)
```

**Q40. What happens when two keys have the same hashCode in HashMap?**
This is a "collision." Both entries go into the same bucket and are stored as a linked list (or tree). `equals()` is used to differentiate keys with the same hashcode when retrieving.

**Q41. Why did HashMap switch from LinkedList to TreeMap (Red-Black tree) in buckets in Java 8?**
To handle worst-case scenarios (many collisions) where lookup could degrade from O(1) to O(n). Converting a bucket to a tree when it has 8+ nodes brings worst-case lookup down to O(log n).

**Q42. Difference between HashMap and Hashtable?**
Hashtable is synchronized (thread-safe, legacy, slower) and doesn't allow null key/values. HashMap is not synchronized (faster) and allows one null key and multiple null values.

**Q43. Difference between HashMap, LinkedHashMap, and TreeMap?**
HashMap: no ordering guarantee. LinkedHashMap: maintains insertion order (or access order if configured). TreeMap: maintains sorted order (natural or via Comparator), backed by a Red-Black tree.

**Q44. How does HashSet work internally?**
HashSet is backed by a HashMap internally — each element is stored as a key in the map with a dummy constant value (`PRESENT`). Uniqueness is enforced via hashCode + equals.

**Q45. Difference between Comparable and Comparator?**
Comparable (`compareTo()`) defines a class's natural/default ordering, implemented inside the class itself. Comparator (`compare()`) defines custom/external ordering, implemented separately, and you can have multiple comparators for different sort orders.
```java
class Emp implements Comparable<Emp> {
    int salary;
    public int compareTo(Emp o){ return this.salary - o.salary; }
}
// or custom:
Comparator<Emp> byName = (a, b) -> a.name.compareTo(b.name);
```

**Q46. What is the difference between fail-fast and fail-safe iterators?**
Fail-fast (ArrayList, HashMap) throws `ConcurrentModificationException` if the collection is structurally modified while iterating. Fail-safe (CopyOnWriteArrayList, ConcurrentHashMap) iterates over a snapshot/copy, so it doesn't throw, but may not reflect the latest changes.

**Q47. What causes ConcurrentModificationException and how to avoid it?**
It happens when you modify a collection (add/remove) directly while iterating with a for-each loop or Iterator. Avoid it by using `Iterator.remove()`, or `CopyOnWriteArrayList`, or collecting changes separately and applying them after iteration.
```java
Iterator<String> it = list.iterator();
while(it.hasNext()){
    if(it.next().equals("x")) it.remove(); // safe removal
}
```

**Q48. What is the load factor and initial capacity in HashMap?**
Initial capacity is the number of buckets when created (default 16). Load factor (default 0.75) decides when to resize — when size exceeds capacity × loadFactor, the map doubles its capacity and rehashes all entries.

**Q49. Why is rehashing expensive, and how can you avoid unnecessary resizing?**
Rehashing recalculates bucket positions for every existing entry when the map resizes, which is O(n). You can avoid repeated resizing by specifying an appropriate initial capacity upfront if you know the expected size.

**Q50. What is the difference between Iterator and ListIterator?**
Iterator allows forward-only traversal and removal. ListIterator (only for List) allows both forward and backward traversal, plus add/set/remove operations, and gives element index.

**Q51. What is the difference between poll(), peek(), and remove() in Queue?**
`poll()` retrieves and removes head, returns null if empty. `remove()` does the same but throws an exception if empty. `peek()` retrieves head without removing, returns null if empty.

**Q52. What is a PriorityQueue and how is it ordered?**
A queue where elements are ordered by natural ordering or a given Comparator, backed by a binary heap. The smallest (or highest priority) element is always at the head, retrieval is O(log n).

**Q53. Difference between Set implementations: HashSet, LinkedHashSet, TreeSet?**
HashSet: no order, O(1) operations. LinkedHashSet: maintains insertion order, slightly slower than HashSet. TreeSet: sorted order, O(log n) operations, backed by TreeMap.

**Q54. What is the difference between Collections.synchronizedList() and CopyOnWriteArrayList?**
synchronizedList wraps a list with synchronized methods (locks on every operation, can still throw ConcurrentModificationException during iteration). CopyOnWriteArrayList creates a new copy of the underlying array on every write, making reads lock-free and iteration safe — ideal for read-heavy, write-rare scenarios.

**Q55. How do you make a collection immutable?**
Use `Collections.unmodifiableList()` (wraps, but underlying list can still change) or `List.of(...)` / `Map.of(...)` (Java 9+, truly immutable, throws UnsupportedOperationException on modification attempts).

**Q56. What is the difference between `Arrays.asList()` and `List.of()`?**
`Arrays.asList()` returns a fixed-size list backed by the array (you can set elements but not add/remove). `List.of()` returns a fully immutable list (Java 9+) — no modifications allowed at all.

**Q57. What is the time complexity of common operations on ArrayList vs LinkedList vs HashMap?**
ArrayList: get O(1), add at end O(1) amortized, insert/remove middle O(n). LinkedList: get O(n), add/remove at known position O(1). HashMap: get/put/remove average O(1), worst case O(log n) (Java 8+ treeified buckets).

**Q58. How do you sort a list of custom objects?**
```java
List<Employee> list = ...;
list.sort(Comparator.comparing(Employee::getSalary).thenComparing(Employee::getName));
```
Use `Comparator.comparing()` with method references, chain with `thenComparing()` for multi-level sorting, `.reversed()` for descending.

**Q59. What is the difference between Map.of() and new HashMap<>()?**
`Map.of()` (Java 9+) creates a small, immutable map with a fixed set of entries at creation — can't add/remove/update. `new HashMap<>()` is mutable and general-purpose.

**Q60. How does ConcurrentHashMap achieve thread safety without locking the whole map?**
It divides data into segments/buckets and only locks the specific bucket being modified (fine-grained locking), instead of locking the entire map like Hashtable does. This allows multiple threads to read/write different parts concurrently, greatly improving throughput.

## 4. Multithreading & Concurrency

**Q61. What is the difference between a process and a thread?**
A process is an independent program with its own memory space. A thread is a lightweight sub-unit of a process that shares the same memory but runs independently — multiple threads can exist within one process.

**Q62. What are the ways to create a thread in Java?**
Extend `Thread` class and override `run()`, or implement `Runnable` and pass it to a Thread, or implement `Callable` (returns a value, used with ExecutorService). Implementing Runnable/Callable is preferred since Java doesn't support multiple inheritance.
```java
Runnable r = () -> System.out.println("Running");
new Thread(r).start();
```

**Q63. Difference between start() and run()?**
`start()` creates a new thread and the JVM calls `run()` on it asynchronously. Calling `run()` directly just executes the code on the current thread — no new thread is created.

**Q64. What is the `synchronized` keyword and how does it work?**
It ensures only one thread can execute a block/method at a time by acquiring a lock on the object's monitor. It prevents race conditions but can cause performance bottlenecks if overused.
```java
synchronized void increment(){ count++; }
```

**Q65. What is a race condition?**
When two or more threads access shared data simultaneously and the final result depends on the unpredictable timing of thread execution, causing inconsistent/incorrect results.

**Q66. What is a deadlock, and how do you avoid it?**
Deadlock happens when two or more threads wait forever for each other to release locks they hold. Avoid it by always acquiring locks in the same consistent order, using timeouts (`tryLock()`), or minimizing nested locks.

**Q67. What is a livelock?**
Threads keep changing state in response to each other but none make actual progress — unlike deadlock where threads are simply blocked, in livelock they're "busy" but stuck, like two people stepping side to side trying to avoid each other in a hallway.

**Q68. What is thread starvation?**
A thread is perpetually denied access to resources because other higher-priority or greedy threads keep getting CPU time or locks first.

**Q69. What is the difference between wait(), notify(), and notifyAll()?**
`wait()` releases the lock and pauses the thread until notified. `notify()` wakes up one waiting thread. `notifyAll()` wakes up all waiting threads. These must be called inside a synchronized block, on the object being locked.

**Q70. What is the difference between synchronized and volatile?**
`volatile` ensures visibility (all threads see the latest value directly from main memory) but doesn't provide atomicity or mutual exclusion. `synchronized` provides both visibility and atomicity/locking, but is heavier in terms of performance.
```java
volatile boolean running = true; // other threads see updates immediately
```

**Q71. What does the `volatile` keyword actually prevent?**
It prevents threads from caching a variable's value locally (in CPU registers/cache) and disables certain compiler reordering optimizations, ensuring reads always fetch the latest value from main memory.

**Q72. What is the Java Memory Model (JMM)?**
It defines how threads interact through memory — what visibility and ordering guarantees exist for reads/writes across threads. It specifies "happens-before" relationships that determine when one thread's changes become visible to another.

**Q73. What is an ExecutorService and why use it over creating raw Threads?**
It's a higher-level API for managing a pool of threads, reusing them instead of creating a new thread per task (which is expensive). It handles thread lifecycle, queuing, and scheduling for you.
```java
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(() -> doWork());
pool.shutdown();
```

**Q74. What are the different types of thread pools in Executors?**
`newFixedThreadPool(n)` — fixed number of threads. `newCachedThreadPool()` — creates threads as needed, reuses idle ones. `newSingleThreadExecutor()` — one thread, tasks run sequentially. `newScheduledThreadPool()` — for delayed/periodic tasks.

**Q75. What is the difference between Runnable and Callable?**
Runnable's `run()` returns void and can't throw checked exceptions. Callable's `call()` returns a value (via `Future`) and can throw checked exceptions. Use Callable when you need a result from the background task.

**Q76. What is a Future and CompletableFuture?**
Future represents the result of an async computation — you can check if it's done and `get()` the result (blocking). CompletableFuture (Java 8+) is more powerful — supports chaining callbacks (`thenApply`, `thenCompose`), combining multiple futures, and non-blocking composition.
```java
CompletableFuture.supplyAsync(() -> fetchData())
    .thenApply(data -> process(data))
    .thenAccept(result -> System.out.println(result));
```

**Q77. What is the difference between CountDownLatch and CyclicBarrier?**
CountDownLatch lets one or more threads wait until a set of operations (countdown) completes — it's a one-time use gate. CyclicBarrier lets a fixed number of threads wait for each other at a common point, and can be reused (cyclic) after all threads arrive.

**Q78. What is ThreadLocal and when would you use it?**
It gives each thread its own independent copy of a variable, so threads don't interfere with each other's values. Commonly used for per-thread context like database connections, user sessions, or SimpleDateFormat instances (which aren't thread-safe).
```java
ThreadLocal<SimpleDateFormat> formatter = ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));
```

**Q79. What is the difference between concurrent collections and synchronized collections?**
Synchronized collections (Collections.synchronizedList) lock the entire collection for every operation — simple but poor concurrency. Concurrent collections (ConcurrentHashMap, CopyOnWriteArrayList) use finer-grained locking or lock-free algorithms for much better throughput under high concurrency.

**Q80. What is the Fork/Join framework?**
A framework for parallelizing recursive divide-and-conquer tasks — it splits a big task into smaller subtasks, executes them in parallel using a work-stealing thread pool, then combines results.
```java
class SumTask extends RecursiveTask<Integer> {
    protected Integer compute() { /* split and combine */ }
}
```

**Q81. What is a thread-safe Singleton, and how do you implement it?**
A Singleton where only one instance is ever created even with concurrent access. Best implemented using an `enum` (JVM guarantees single instance) or double-checked locking with `volatile`.
```java
class Singleton {
    private static volatile Singleton instance;
    static Singleton getInstance(){
        if(instance == null){
            synchronized(Singleton.class){
                if(instance == null) instance = new Singleton();
            }
        }
        return instance;
    }
}
```

**Q82. What are atomic classes (AtomicInteger, etc.) and how do they avoid locks?**
Classes like AtomicInteger use CAS (Compare-And-Swap) hardware instructions to update values atomically without traditional locks, making them faster than synchronized blocks for simple counters.
```java
AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet(); // thread-safe, lock-free
```

**Q83. What is thread priority and does it guarantee execution order?**
Threads have priority (1–10) hinting the OS scheduler on preference, but it's NOT guaranteed — the actual scheduling depends on the OS and JVM implementation. Never rely on priority for correctness.

**Q84. What is the difference between user threads and daemon threads?**
User threads keep the JVM alive until they finish. Daemon threads (like Garbage Collector) run in the background and are automatically terminated when all user threads finish — the JVM doesn't wait for them.
```java
Thread t = new Thread(() -> {});
t.setDaemon(true); // must be set before start()
```

**Q85. How would you safely implement a producer-consumer pattern?**
Use a `BlockingQueue` (like `LinkedBlockingQueue`) — producers call `put()` which blocks if full, consumers call `take()` which blocks if empty. This handles synchronization internally without manual wait/notify.
```java
BlockingQueue<Integer> queue = new LinkedBlockingQueue<>(10);
// Producer: queue.put(item);
// Consumer: Integer item = queue.take();
```

## 5. Exception Handling

**Q86. Difference between checked and unchecked exceptions?**
Checked exceptions (IOException, SQLException) are checked at compile time — must be declared with `throws` or caught. Unchecked exceptions (RuntimeException, NullPointerException) are not checked at compile time, usually indicate programming bugs.

**Q87. Difference between Exception and Error?**
Exception represents recoverable conditions the application can handle (e.g., FileNotFoundException). Error represents serious problems the app usually can't recover from (e.g., OutOfMemoryError, StackOverflowError) — typically JVM-level issues.

**Q88. What is the exception hierarchy in Java?**
`Throwable` is the root, with two branches: `Exception` (checked + unchecked/RuntimeException) and `Error`. RuntimeException and its subclasses (NullPointerException, ArrayIndexOutOfBoundsException) are unchecked.

**Q89. What is try-with-resources and why use it?**
A try block that automatically closes resources (implementing `AutoCloseable`) at the end, even if an exception occurs — eliminates the need for manual `finally { resource.close(); }`.
```java
try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
    System.out.println(br.readLine());
} // auto-closed, no finally needed
```

**Q90. What happens if an exception occurs in both try and finally blocks?**
The exception from the `finally` block suppresses the one from `try` — only the finally's exception propagates up (the try's exception is lost, unless using try-with-resources which adds it as a "suppressed" exception).

**Q91. Can we have a try block without a catch block?**
Yes, if followed by a `finally` block (`try { } finally { }`), or if it's a try-with-resources block without catch — resources still get closed.

**Q92. What is exception chaining (cause)?**
Wrapping a lower-level exception inside a higher-level one to preserve the original cause while providing more context.
```java
try {
    readFile();
} catch (IOException e) {
    throw new ServiceException("Failed to process", e); // e is the "cause"
}
```

**Q93. What is a custom exception, and when should you create one?**
A user-defined exception extending Exception or RuntimeException, used to represent specific business errors clearly (e.g., `InsufficientFundsException`) instead of generic exceptions.
```java
class InsufficientFundsException extends RuntimeException {
    public InsufficientFundsException(String msg) { super(msg); }
}
```

**Q94. Why is it bad practice to catch generic Exception or Throwable?**
It can accidentally swallow serious errors (like OutOfMemoryError) and unrelated bugs, making debugging harder and hiding real problems. Always catch the most specific exception type possible.

**Q95. What is the difference between throw and throws?**
`throw` is used to actually throw an exception instance at a specific point in code. `throws` is used in a method signature to declare that a method might throw certain checked exceptions, informing the caller.
```java
void readFile() throws IOException {   // declares
    throw new IOException("failed");   // actually throws
}
```

## 6. Java 8+ Features

**Q96. What is a Lambda expression?**
A concise way to represent an anonymous function (implementation of a functional interface) without needing a full class definition.
```java
Runnable r = () -> System.out.println("Hello");
Comparator<Integer> c = (a, b) -> a - b;
```

**Q97. What is a functional interface?**
An interface with exactly one abstract method (can have multiple default/static methods), used as the target for lambda expressions. Marked with `@FunctionalInterface` (optional but recommended).
```java
@FunctionalInterface
interface Calculator { int operate(int a, int b); }
```

**Q98. What are the common built-in functional interfaces?**
`Function<T,R>` (takes T, returns R), `Predicate<T>` (takes T, returns boolean), `Consumer<T>` (takes T, returns void), `Supplier<T>` (takes nothing, returns T), `BiFunction<T,U,R>` (two inputs, one output).
```java
Predicate<Integer> isEven = n -> n % 2 == 0;
Function<Integer, Integer> square = n -> n * n;
```

**Q99. What are Java Streams and why use them?**
A pipeline API to process collections declaratively (filter, map, reduce, sort) instead of writing manual loops. Streams support functional-style operations and can be parallelized easily.
```java
List<String> names = List.of("John", "Amy", "Bob");
List<String> result = names.stream()
    .filter(n -> n.length() > 3)
    .map(String::toUpperCase)
    .collect(Collectors.toList()); // [JOHN]
```

**Q100. Difference between intermediate and terminal operations in Streams?**
Intermediate operations (filter, map, sorted) are lazy — they don't execute until a terminal operation is called, and return a new Stream. Terminal operations (collect, forEach, reduce, count) trigger actual processing and end the stream.

**Q101. What is lazy evaluation in Streams?**
Intermediate operations are not executed immediately; they're only evaluated element-by-element when a terminal operation is invoked. This allows optimizations like short-circuiting (`findFirst`, `limit`) without processing the entire stream.

**Q102. Difference between map() and flatMap()?**
`map()` transforms each element into another single element (one-to-one). `flatMap()` transforms each element into a Stream and flattens all those streams into one single stream (one-to-many, then merged).
```java
List<List<Integer>> nested = List.of(List.of(1,2), List.of(3,4));
List<Integer> flat = nested.stream()
    .flatMap(List::stream)
    .collect(Collectors.toList()); // [1, 2, 3, 4]
```

**Q103. What is the difference between Collection and Stream?**
Collection stores data (in-memory, can be iterated multiple times). Stream doesn't store data — it's a pipeline that processes data from a source, and can only be consumed/traversed once.

**Q104. What is the Optional class and why was it introduced?**
A container object that may or may not hold a non-null value, used to avoid NullPointerException and force explicit handling of "value might be absent" cases instead of returning raw null.
```java
Optional<String> name = Optional.ofNullable(getName());
String result = name.orElse("Default");
name.ifPresent(n -> System.out.println(n));
```

**Q105. What are default and static methods in interfaces, and why were they added?**
Default methods provide a method body in an interface (using `default` keyword) so existing implementing classes don't break when new methods are added. Static methods belong to the interface itself, called like `Interface.method()`. Added mainly to evolve interfaces like Collection/List (e.g., adding `stream()`) without breaking millions of existing implementations.
```java
interface Vehicle {
    default void start(){ System.out.println("Starting..."); }
    static Vehicle create(){ return new Car(); }
}
```

**Q106. What is a method reference and how does it relate to lambdas?**
A shorthand for a lambda that just calls an existing method. Types: static (`ClassName::staticMethod`), instance (`obj::method`), and constructor (`ClassName::new`).
```java
list.forEach(System.out::println);          // instance method ref
list.stream().map(String::toUpperCase);       // instance method on each element
Supplier<ArrayList<String>> s = ArrayList::new; // constructor ref
```

**Q107. What is the difference between Collectors.toList() and Collectors.toSet()?**
`toList()` collects stream results into a List (preserves order, allows duplicates). `toSet()` collects into a Set (no guaranteed order, removes duplicates).

**Q108. How do you group data using Streams (Collectors.groupingBy)?**
```java
Map<Boolean, List<Integer>> grouped = Stream.of(1,2,3,4,5,6)
    .collect(Collectors.groupingBy(n -> n % 2 == 0));
// {false=[1,3,5], true=[2,4,6]}
```
`groupingBy` classifies elements into a Map based on a classifier function, similar to SQL GROUP BY.

**Q109. What is the difference between reduce() and collect()?**
`reduce()` combines stream elements into a single value using an accumulator function (good for immutable results like sum). `collect()` accumulates elements into a mutable container (List, Set, Map) using a Collector — more flexible for building complex results.
```java
int sum = Stream.of(1,2,3).reduce(0, Integer::sum); // 6
```

**Q110. What are the new Date/Time API classes introduced in Java 8, and why?**
`LocalDate`, `LocalTime`, `LocalDateTime`, `ZonedDateTime`, `Duration`, `Period` — all immutable and thread-safe, replacing the old mutable, thread-unsafe `Date` and `Calendar` classes.
```java
LocalDate today = LocalDate.now();
LocalDate nextWeek = today.plusDays(7);
```

**Q111. What is the difference between parallel streams and regular streams?**
Regular streams process elements sequentially on one thread. Parallel streams (`.parallelStream()`) split data across multiple threads using the ForkJoinPool for potentially faster processing — but only beneficial for large datasets with CPU-intensive, stateless operations; overhead can hurt for small collections.

**Q112. What are the risks of using parallel streams carelessly?**
Thread-safety issues if operations mutate shared state, unpredictable ordering unless explicitly preserved, overhead from thread coordination that can make small workloads slower, and all parallel streams share the same common ForkJoinPool which can cause contention with other parallel tasks.

**Q113. What is var (local variable type inference), introduced in Java 10?**
Lets the compiler infer the type of a local variable from the right-hand side, reducing boilerplate. It's still statically typed (not like JavaScript's dynamic typing) — the type is fixed at compile time.
```java
var list = new ArrayList<String>(); // inferred as ArrayList<String>
```

**Q114. What are Records (Java 14/16)?**
A concise way to create immutable data-carrier classes — automatically generates constructor, getters, equals(), hashCode(), and toString().
```java
record Point(int x, int y) {}
Point p = new Point(1, 2);
System.out.println(p.x()); // 1
```

**Q115. What are Sealed Classes (Java 17)?**
Restrict which classes/interfaces can extend or implement them, giving more control over class hierarchies — useful with pattern matching for exhaustive switch handling.
```java
sealed interface Shape permits Circle, Square {}
record Circle(double radius) implements Shape {}
record Square(double side) implements Shape {}
```

## 7. JVM Internals & Memory Management

**Q116. What are the main memory areas in JVM?**
Heap (objects), Stack (method calls, local variables per thread), Method Area/Metaspace (class metadata, static variables), PC Register (current instruction per thread), Native Method Stack (for native/JNI code).

**Q117. Difference between Stack and Heap memory?**
Stack stores primitive local variables and object references, is thread-specific, and follows LIFO — fast access, automatically cleared when a method returns. Heap stores actual objects, is shared across all threads, and is managed by the Garbage Collector.

**Q118. What is Garbage Collection and how does it work?**
The JVM automatically reclaims memory occupied by objects no longer reachable from any live reference, freeing developers from manual memory management. It works by identifying "garbage" (unreachable objects) and reclaiming their memory.

**Q119. What are the different generations in the Heap (Young, Old)?**
Young Generation (Eden + 2 Survivor spaces) holds newly created, short-lived objects — collected frequently (Minor GC). Old/Tenured Generation holds long-lived objects that survived multiple GC cycles — collected less frequently but more expensively (Major/Full GC).

**Q120. What is the difference between Minor GC, Major GC, and Full GC?**
Minor GC cleans the Young Generation only (fast, frequent). Major GC cleans the Old Generation. Full GC cleans the entire heap (Young + Old + Metaspace) — it's the most expensive and can cause noticeable application pauses ("stop-the-world").

**Q121. What is Metaspace and how is it different from PermGen?**
Metaspace (Java 8+) stores class metadata and grows dynamically in native memory (not heap), replacing PermGen which had a fixed size and often caused `OutOfMemoryError: PermGen space`. Metaspace largely eliminates that specific error since it can auto-expand.

**Q122. What are the different types of garbage collectors in JVM?**
Serial GC (single-threaded, small apps), Parallel GC (multi-threaded, throughput-focused), CMS (Concurrent Mark Sweep, low-pause, deprecated), G1 (Garbage First, default since Java 9, balances throughput and pause time), ZGC and Shenandoah (ultra-low pause, for very large heaps).

**Q123. What causes a memory leak in Java if GC is automatic?**
When objects are still reachable (referenced) even though they're no longer needed — e.g., objects stuck in a static collection, unclosed resources, or listeners never unregistered. Since GC only removes unreachable objects, these "logically dead but technically referenced" objects leak.

**Q124. What is the difference between strong, weak, soft, and phantom references?**
Strong reference: normal reference, prevents GC. Soft reference: collected only when JVM is low on memory (good for caches). Weak reference: collected in the next GC cycle regardless of memory pressure (good for metadata maps). Phantom reference: object already finalized, used for cleanup tracking, `get()` always returns null.
```java
WeakReference<Object> weakRef = new WeakReference<>(new Object());
```

**Q125. What is a StackOverflowError and what commonly causes it?**
Thrown when the call stack exceeds its limit, most commonly from infinite or excessively deep recursion without a proper base case.

**Q126. What is an OutOfMemoryError and what are common causes?**
Thrown when the JVM can't allocate more memory. Common causes: memory leaks, loading too much data at once, too many objects retained in collections, or heap size set too small for the workload.

**Q127. How does the JIT (Just-In-Time) compiler improve performance?**
JVM initially interprets bytecode (slower), but JIT identifies "hot" code (frequently executed methods/loops) and compiles them directly into native machine code at runtime, dramatically speeding up repeated execution.

**Q128. What is class loading and what are the class loaders in JVM?**
The process of loading .class files into JVM memory. Bootstrap ClassLoader (loads core JDK classes), Extension/Platform ClassLoader (loads extension libraries), Application/System ClassLoader (loads application classes from classpath) — they follow a parent-first delegation model.

**Q129. What is the difference between == and equals() in terms of heap memory?**
`==` checks if two references point to the exact same object in heap memory. `.equals()` checks logical/content equality as defined by the class — two different objects in heap can still be `.equals()` even though `== ` is false.

**Q130. How can you monitor and analyze memory usage / find memory leaks in a production JVM?**
Use tools like `jstat`, `jmap` (heap dump), `jconsole`/`VisualVM`/`JProfiler` for live monitoring, and analyze heap dumps with Eclipse MAT to find objects with unexpectedly high retained memory and their GC roots (what's keeping them alive).

## 8. Generics

**Q131. Why were Generics introduced in Java?**
To provide compile-time type safety and eliminate the need for explicit casting. Before generics, collections stored `Object`, requiring manual casts that could fail at runtime; generics catch type mismatches at compile time.
```java
List<String> list = new ArrayList<>(); // only Strings allowed, no cast needed
list.add("hello");
String s = list.get(0); // no cast needed
```

**Q132. What is type erasure?**
Generic type information is used only at compile time for type-checking, then "erased" and replaced with Object (or bounds) in the compiled bytecode. This is why you can't do `new T()` or check `instanceof T` at runtime.

**Q133. What are bounded type parameters?**
Restrict what types can be used as a generic parameter using `extends` (upper bound).
```java
<T extends Number> double sum(List<T> list) {
    double total = 0;
    for(T t : list) total += t.doubleValue();
    return total;
}
```

**Q134. What is the difference between `<? extends T>` and `<? super T>` (wildcards)?**
`<? extends T>` (upper bounded) — accepts T or its subtypes, used when you only need to READ from the structure (Producer). `<? super T>` (lower bounded) — accepts T or its supertypes, used when you need to WRITE into it (Consumer). Remember: PECS — "Producer Extends, Consumer Super."
```java
void printList(List<? extends Number> list) { /* read only */ }
void addNumbers(List<? super Integer> list) { list.add(5); /* write */ }
```

**Q135. Can you create a generic array in Java, like `new T[10]`?**
No, directly, because of type erasure — the JVM doesn't know the actual type T at runtime to create the array. Workaround: create an `Object[]` and cast, or use `Array.newInstance()` with a Class object.

**Q136. What is a generic method vs a generic class?**
A generic class parameterizes the whole class (`class Box<T>`). A generic method parameterizes just that method, independent of the class, with its own type parameter declared before the return type.
```java
static <T> T getFirst(List<T> list) { return list.get(0); }
```

**Q137. Why can't you overload methods that differ only by generic type, like `void process(List<String>)` and `void process(List<Integer>)`?**
Due to type erasure, both methods compile down to the same signature `process(List)`, causing a compile error for duplicate method declaration.

**Q138. What is a raw type and why should you avoid it?**
Using a generic class without specifying its type parameter (e.g., `List list = new ArrayList()`). It bypasses compile-time type checking, reintroducing the risk of ClassCastException at runtime — should be avoided in favor of parameterized types.

**Q139. Can generic types be primitives?**
No, generics only work with reference types (objects). You must use wrapper classes (`Integer`, `Double`) instead of primitives (`int`, `double`) — autoboxing handles the conversion automatically.

**Q140. What is the difference between `List<Object>` and raw `List`?**
`List<Object>` is type-checked — you can add any object, but the compiler knows it's a `List<Object>`. Raw `List` skips generics entirely, giving no compile-time type safety and generating unchecked warnings.

## 9. I/O & Serialization

**Q141. Difference between byte streams and character streams?**
Byte streams (`InputStream`/`OutputStream`) handle raw binary data (images, files). Character streams (`Reader`/`Writer`) handle text data and automatically deal with character encoding (like UTF-8).

**Q142. Difference between FileInputStream and BufferedInputStream?**
FileInputStream reads bytes directly from disk one at a time (or small chunks) — slow due to frequent I/O calls. BufferedInputStream wraps it and reads larger chunks into an internal buffer, reducing actual disk I/O calls and improving performance.
```java
InputStream in = new BufferedInputStream(new FileInputStream("file.txt"));
```

**Q143. What is serialization and deserialization?**
Serialization converts an object into a byte stream (to save to disk or send over network). Deserialization reconstructs the object back from that byte stream.
```java
class Employee implements Serializable {
    int id; String name;
}
ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("emp.ser"));
oos.writeObject(employee);
```

**Q144. What is serialVersionUID and why is it important?**
A unique identifier for a Serializable class, used during deserialization to verify the sender and receiver of a serialized object have compatible class versions. If not declared explicitly, JVM generates one automatically, which can cause `InvalidClassException` if the class changes slightly between versions.

**Q145. What is the `transient` keyword used for?**
Marks a field to be excluded from serialization — useful for sensitive data (passwords) or non-serializable fields (like Thread references).
```java
class User implements Serializable {
    String username;
    transient String password; // not serialized
}
```

**Q146. What happens to static fields during serialization?**
Static fields belong to the class, not the instance, so they are NOT serialized at all — only instance fields are included in the byte stream.

**Q147. What is the difference between Serializable and Externalizable?**
Serializable is a marker interface — the JVM handles serialization automatically by default. Externalizable requires you to implement `writeExternal()` and `readExternal()` yourself, giving full control over the serialization process (often faster but more work).

**Q148. What is try-with-resources and how does it relate to I/O?**
Automatically closes any resource implementing `AutoCloseable` (like streams, readers, writers) at the end of the try block, preventing resource leaks even if exceptions occur — critical for file/network I/O.

**Q149. What is NIO (New I/O) and how is it different from traditional I/O?**
`java.nio` introduced Channels and Buffers for non-blocking I/O, memory-mapped files, and better performance for large files, unlike traditional `java.io` streams which are blocking and byte-by-byte oriented.
```java
Path path = Paths.get("file.txt");
List<String> lines = Files.readAllLines(path);
```

**Q150. What is the difference between Files.readAllLines() and BufferedReader for reading files?**
`Files.readAllLines()` (NIO, Java 7+) reads the entire file into memory as a List<String> in one call — simple but memory-heavy for large files. `BufferedReader.readLine()` reads line-by-line lazily — more memory-efficient for large files since you don't load everything at once.

## 10. Design Patterns

**Q151. What is the Singleton pattern and where is it used in Java?**
Ensures only one instance of a class exists globally. Used in Java for `Runtime.getRuntime()`, logging frameworks, connection pools, and configuration managers. (See Q81 for thread-safe implementation.)

**Q152. What is the Factory pattern?**
Delegates object creation logic to a separate method/class instead of using `new` directly, so the client code doesn't need to know the exact class being instantiated.
```java
interface Shape { void draw(); }
class ShapeFactory {
    static Shape getShape(String type) {
        if(type.equals("circle")) return new Circle();
        return new Square();
    }
}
```

**Q153. What is the Builder pattern and why use it?**
Constructs complex objects step-by-step, avoiding "telescoping constructors" (too many overloaded constructors) and improving readability, especially for objects with many optional fields.
```java
Pizza pizza = new Pizza.Builder().size("Large").cheese(true).pepperoni(true).build();
```

**Q154. What is the Observer pattern?**
Defines a one-to-many dependency — when one object (subject) changes state, all its dependents (observers) get notified automatically. Used in event listeners, GUI frameworks, and pub-sub systems.
```java
interface Observer { void update(String event); }
class EventBus {
    List<Observer> observers = new ArrayList<>();
    void notifyAll(String event) { observers.forEach(o -> o.update(event)); }
}
```

**Q155. What is the Strategy pattern?**
Defines a family of interchangeable algorithms and lets the client choose which one to use at runtime, without changing the code that uses them.
```java
interface PaymentStrategy { void pay(int amount); }
class CreditCard implements PaymentStrategy { public void pay(int a){ /* ... */ } }
// context uses whichever strategy is injected
```

**Q156. What is the Decorator pattern?**
Dynamically adds new behavior/responsibility to an object without modifying its class, by wrapping it in another object of the same interface. Java's I/O streams (`BufferedReader` wrapping `FileReader`) are a classic example.

**Q157. What is Dependency Injection and how does it relate to design patterns?**
A technique where an object's dependencies are provided (injected) externally rather than the object creating them itself — promotes loose coupling and testability. It's a form of Inversion of Control, heavily used in Spring Framework via constructor/setter/field injection.

**Q158. What is the difference between the Adapter and Facade patterns?**
Adapter converts one interface into another that a client expects (bridges incompatible interfaces). Facade provides a simplified, unified interface over a complex subsystem of multiple classes, without changing their interfaces.

**Q159. What is the Template Method pattern?**
Defines the skeleton of an algorithm in a base class method, letting subclasses override specific steps without changing the overall structure/order.
```java
abstract class Game {
    final void play(){ initialize(); startPlay(); endPlay(); } // template
    abstract void initialize();
    abstract void startPlay();
    abstract void endPlay();
}
```

**Q160. Why do we prefer composition/interfaces over inheritance in design patterns (design principle)?**
"Favor composition over inheritance" reduces tight coupling to a rigid class hierarchy, allows runtime flexibility (swap behavior via injected objects), and avoids issues like fragile base classes — it's a core principle behind Strategy, Decorator, and Dependency Injection patterns.

## 11. JDBC & Database Basics

**Q161. What are the steps to connect to a database using JDBC?**
Load driver (optional in modern JDBC 4+, auto-discovered) → get Connection via `DriverManager.getConnection()` → create Statement/PreparedStatement → execute query → process ResultSet → close resources.
```java
try (Connection con = DriverManager.getConnection(url, user, pass);
     PreparedStatement ps = con.prepareStatement("SELECT * FROM users WHERE id=?")) {
    ps.setInt(1, 101);
    ResultSet rs = ps.executeQuery();
    while(rs.next()) System.out.println(rs.getString("name"));
}
```

**Q162. Difference between Statement and PreparedStatement?**
Statement executes plain SQL strings — rebuilt/recompiled every time, vulnerable to SQL injection if concatenating user input. PreparedStatement is precompiled, supports parameterized queries (`?` placeholders), is faster for repeated execution, and prevents SQL injection.

**Q163. What is SQL injection and how does PreparedStatement prevent it?**
SQL injection is when malicious input is concatenated directly into a SQL query, altering its logic (e.g., `' OR '1'='1`). PreparedStatement treats parameters strictly as data values, never as executable SQL, so injected SQL syntax is neutralized.

**Q164. What is connection pooling and why is it important?**
Reusing a pool of pre-established database connections instead of opening/closing a new connection for every request — creating connections is expensive (network + auth handshake), so pooling (via HikariCP, Apache DBCP) dramatically improves performance under load.

**Q165. What is the difference between executeQuery(), executeUpdate(), and execute()?**
`executeQuery()` is for SELECT statements, returns a ResultSet. `executeUpdate()` is for INSERT/UPDATE/DELETE/DDL, returns the number of rows affected. `execute()` is generic — used when the statement type isn't known upfront, returns a boolean indicating if a ResultSet was produced.

## 12. Annotations & Reflection

**Q166. What is Reflection in Java?**
An API that allows inspecting and manipulating classes, methods, fields, and constructors at runtime, even private ones — used heavily by frameworks like Spring and Hibernate to wire dependencies or map objects dynamically.
```java
Class<?> clazz = Class.forName("com.example.User");
Method[] methods = clazz.getDeclaredMethods();
```

**Q167. What are Annotations and how are they used?**
Metadata attached to code (classes, methods, fields) that doesn't directly change program logic but provides information for the compiler or runtime tools (e.g., `@Override`, `@Deprecated`, or custom annotations processed by frameworks).

**Q168. How do you create a custom annotation?**
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface LogExecutionTime {}
```
Define it with `@interface`, and specify `@Retention` (how long it's kept — SOURCE/CLASS/RUNTIME) and `@Target` (where it can be applied).

**Q169. What is the difference between @Retention(RUNTIME) and @Retention(SOURCE)?**
RUNTIME retains the annotation in the compiled .class file AND makes it available via reflection at runtime (needed for frameworks). SOURCE annotations are discarded after compilation — only used by the compiler (e.g., `@Override`, `@SuppressWarnings`).

**Q170. Why is Reflection considered risky, and when should it be used carefully?**
It bypasses normal access control (can access private fields/methods), is slower than direct code (dynamic lookups have overhead), and can break encapsulation and make code harder to refactor safely. Use it only when necessary (frameworks, testing tools) — not for regular application logic.

## 13. Enums, Interfaces & Inner Classes

**Q171. What is an enum in Java and how is it more powerful than in other languages?**
A special class representing a fixed set of constants. Unlike C/C++ enums (just integers), Java enums are full classes — they can have fields, constructors, methods, and even implement interfaces.
```java
enum Status {
    ACTIVE("A"), INACTIVE("I");
    final String code;
    Status(String code) { this.code = code; }
}
```

**Q172. Can an enum implement an interface?**
Yes. Each enum constant can even provide its own implementation of an interface/abstract method.
```java
interface Operation { int apply(int a, int b); }
enum Op implements Operation {
    ADD { public int apply(int a, int b){ return a+b; } },
    SUB { public int apply(int a, int b){ return a-b; } };
}
```

**Q173. Why is enum preferred over a set of static final int constants?**
Enums provide compile-time type safety (you can't accidentally pass an invalid int), better readability, built-in methods (`values()`, `ordinal()`, `name()`), and can carry data/behavior — int constants offer none of this.

**Q174. What are the four types of inner classes in Java?**
Member inner class (regular, tied to an instance), Static nested class (doesn't need outer instance), Local inner class (defined inside a method), Anonymous inner class (no name, defined and instantiated in one expression).

**Q175. Difference between static nested class and non-static inner class?**
Static nested class doesn't hold a reference to the outer class instance — can be instantiated independently (`Outer.Nested obj = new Outer.Nested()`). Non-static inner class requires an outer instance to exist (`Outer.Inner obj = outer.new Inner()`) and can access outer instance members directly.

**Q176. What is an anonymous inner class, and where is it commonly used?**
A class without a name, defined and instantiated in a single expression — commonly used for quick one-off implementations of interfaces (event listeners, Runnable) before lambdas became common.
```java
Runnable r = new Runnable() {
    public void run() { System.out.println("Running"); }
};
```

**Q177. What is a marker interface? Give an example.**
An interface with no methods at all — it just "marks" a class as having a certain capability, checked via `instanceof`. Examples: `Serializable`, `Cloneable`, `Remote`.

**Q178. Can an interface have a constructor?**
No. Interfaces cannot be instantiated directly and have no state to initialize, so constructors don't make sense for them.

**Q179. What is the difference between abstract methods in interfaces vs abstract classes?**
In an interface, all non-default/static methods are implicitly `public abstract`. In an abstract class, you explicitly declare `abstract` and can mix access modifiers (protected, public) and combine with concrete methods and instance state.

**Q180. Can a functional interface extend another interface?**
Yes, as long as the total count of abstract methods remains exactly one. It can extend a non-functional interface and add default/static methods without breaking the functional interface contract.

## 14. Misc, Best Practices & Modern Java

**Q181. What is the difference between == and equals() for autoboxed Integers, and why does `Integer a=127; Integer b=127; a==b` return true but `200==200` return false?**
Java caches Integer objects for values -128 to 127 (Integer Cache) for autoboxing efficiency. Values in that range reuse the same cached object (`==` true), while values outside the range create new objects each time (`==` false). Always use `.equals()` for Integer comparison to avoid this trap.

**Q182. What is autoboxing and unboxing?**
Autoboxing automatically converts a primitive to its wrapper class (`int` → `Integer`). Unboxing converts back (`Integer` → `int`). Happens implicitly, but can cause NullPointerException if unboxing a null wrapper, and performance overhead in tight loops.
```java
Integer i = 5;       // autoboxing
int j = i;            // unboxing
```

**Q183. What is the difference between a shallow and a deep understanding of hashCode() and equals() contract?**
If two objects are equal (`.equals()` true), their `hashCode()` MUST be equal too. The reverse isn't required (different objects can share a hashcode = collision). Violating this contract breaks HashMap/HashSet behavior — objects might not be found even though they're "equal."

**Q184. Why should you override both equals() and hashCode() together?**
If you override only `equals()`, two "equal" objects might get different hashcodes, causing them to land in different HashMap buckets — making lookups fail. IDEs and Lombok's `@EqualsAndHashCode` help generate both correctly together.

**Q185. What is the difference between compile-time constant and runtime constant?**
A compile-time constant (`static final` primitive/String initialized with a literal) is inlined directly into the bytecode wherever used. A runtime constant (`static final` initialized via a method call, e.g., `final int x = compute()`) is resolved only when the class loads.

**Q186. What is the difference between `final`, `finally`, and `finalize()`?**
`final` = keyword for constants/no-override/no-extend. `finally` = block that always executes after try/catch. `finalize()` = deprecated method called by GC before reclaiming an object (unreliable, removed in newer Java versions — use try-with-resources or Cleaner instead).

**Q187. What is the Diamond operator (`<>`) introduced in Java 7?**
Lets the compiler infer generic type arguments from the left-hand side, reducing verbosity.
```java
Map<String, List<Integer>> map = new HashMap<>(); // instead of new HashMap<String, List<Integer>>()
```

**Q188. What are Text Blocks (Java 15)?**
Multi-line string literals using triple quotes `"""`, making it easier to write JSON, SQL, or HTML without excessive escaping and concatenation.
```java
String json = """
    {
        "name": "John"
    }
    """;
```

**Q189. What is Pattern Matching for instanceof (Java 16)?**
Eliminates the need for a separate explicit cast after an `instanceof` check — the compiler automatically casts the variable in the same expression.
```java
if (obj instanceof String s) {
    System.out.println(s.length()); // 's' auto-cast, no manual (String) obj needed
}
```

**Q190. What is a Switch Expression (Java 14) and how is it different from a traditional switch statement?**
Switch expressions use `->` (no fall-through by default), can return a value directly, and support multiple labels per case — reducing boilerplate and eliminating accidental fall-through bugs.
```java
int numDays = switch (month) {
    case JAN, MAR, MAY -> 31;
    case FEB -> 28;
    default -> 30;
};
```

**Q191. What is Virtual Threads (Project Loom, Java 21)?**
Lightweight threads managed by the JVM (not the OS) that make it cheap to create millions of concurrent threads for blocking I/O tasks, drastically simplifying highly concurrent server applications compared to traditional platform threads or reactive programming.
```java
Thread.ofVirtual().start(() -> System.out.println("Running in virtual thread"));
```

**Q192. What is the difference between horizontal and vertical scaling in the context of JVM tuning (common senior-level discussion)?**
Vertical scaling = giving the JVM more resources (heap, CPU) on a single machine, limited by hardware and often requiring careful GC tuning. Horizontal scaling = running multiple JVM instances across machines behind a load balancer, which scales better but adds complexity around state management and distributed coordination.

**Q193. What are best practices for writing efficient equals()/hashCode() for a class used as a HashMap key?**
Use immutable fields, include all significant fields consistently in both methods, use `Objects.equals()` and `Objects.hash()` helper methods to avoid boilerplate bugs, and never use mutable fields whose values might change after insertion into a HashMap (it would make the entry unfindable).

**Q194. What is the difference between checked exceptions and the "why Java's checked exceptions are controversial" debate?**
Checked exceptions force explicit handling, improving reliability for expected failure modes (like IOException). Critics argue they lead to boilerplate (empty catch blocks, exception swallowing) and don't compose well with lambdas/streams — many modern APIs (like Streams) avoid checked exceptions in functional interfaces for this reason.

**Q195. What is the difference between a memory leak caused by static collections vs one caused by unclosed resources?**
Static collection leak: objects added to a `static` List/Map are never removed, so they stay reachable via the class's static reference for the JVM's lifetime. Unclosed resource leak: file handles, sockets, or DB connections not closed properly exhaust OS-level resource limits — separate from heap memory, but equally critical to fix (usually with try-with-resources).

**Q196. What is Copy-on-Write and when is it useful?**
A strategy (used in `CopyOnWriteArrayList`) where every write operation creates a new copy of the underlying data structure instead of modifying it in place. Useful for scenarios with many concurrent reads and rare writes, since reads never need locking.

**Q197. How would you design a thread-safe cache with expiry in Java (common senior design question)?**
Use `ConcurrentHashMap` for thread-safe storage, wrap values with a timestamp, and either lazily check expiry on `get()` or use a scheduled background thread (via `ScheduledExecutorService`) to evict expired entries periodically. For production use, prefer battle-tested libraries like Caffeine or Guava Cache.

**Q198. What is the difference between horizontal composition of interfaces (mixins via default methods) vs traditional inheritance for code reuse?**
Default methods let you "mix in" reusable behavior from multiple interfaces without the single-inheritance limitation of classes — closer to a mixin pattern. Traditional inheritance ties you to one rigid hierarchy and risks the fragile base class problem when the parent changes.

**Q199. What are common JVM tuning flags a senior developer should know?**
`-Xms`/`-Xmx` (initial/max heap size), `-XX:+UseG1GC` (choose garbage collector), `-XX:MetaspaceSize` (metaspace tuning), `-XX:+HeapDumpOnOutOfMemoryError` (auto-dump on OOM for debugging), `-Xss` (thread stack size).

**Q200. As a 10-year experienced developer, how would you approach debugging a production issue where the application suddenly becomes slow/unresponsive?**
Check for high CPU (thread dump via `jstack` to spot infinite loops/deadlocks), check GC logs for excessive Full GC pauses (memory pressure), check for blocked threads waiting on locks or slow DB queries, check connection pool exhaustion, and correlate with recent deployments/config changes before diving into code-level fixes — always reproduce and confirm the root cause with data (metrics, logs, dumps) rather than guessing.