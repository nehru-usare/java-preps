# 10. LOGICAL / CODING (Java Patterns)

## 10.01. Find the First Non-Repeating Character in a String.
**Concept Summary:** Identifying the first character in a sequence that appears exactly once. 

**Detailed Answer:**
Use a `LinkedHashMap` to store character frequencies. `LinkedHashMap` preserves the insertion order, which is critical for finding the **First** occurrence.

**Real-Time Project Example / Best Practices:**
In our "Data Sanitization" service, we use this logic to find the first unique delimiter in a messy user-uploaded text stream. We process the string in a single pass (O(n)) to ensure the API stays fast.

**Code Example:**
```java
public char firstUnique(String s) {
    Map<Character, Integer> counts = new LinkedHashMap<>();
    for (char c : s.toCharArray()) {
        counts.put(c, counts.getOrDefault(c, 0) + 1);
    }
    for (Map.Entry<Character, Integer> entry : counts.entrySet()) {
        if (entry.getValue() == 1) return entry.getKey();
    }
    return '_';
}
```

---

## 10.02. Reverse a Linked List.
**Concept Summary:** Changing the pointers of each node in a singly linked list so they point to the previous node instead of the next.

**Detailed Answer:**
Use three pointers: `prev`, `curr`, and `next`. Iterate through the list, saving the `next` node, reversing the `curr.next` pointer, and then shifting `prev` and `curr` forward.

**Real-Time Project Example / Production Challenges:**
We rarely use custom Linked Lists in Java (we use `ArrayList` or `LinkedList` from the collection framework). However, understanding this logic is critical for "In-place" memory optimization where you cannot create a copy of the list due to memory constraints.

**Code Example:**
```java
public Node reverse(Node head) {
    Node prev = null, curr = head;
    while (curr != null) {
        Node next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

---

## 10.03. Check if a String is a Palindrome (Recursive vs Iterative).
**Concept Summary:** A string that reads the same backward as forward.

**Detailed Answer:**
- **Iterative:** Use two pointers (start and end) and move them toward the center.
- **Recursive:** Compare the first and last characters, then call the function for the substring.

**Best Practices:**
Always use the **Iterative** approach for production Java. Recursion in Java can lead to `StackOverflowError` if the string is millions of characters long.

**Code Example:**
```java
public boolean isPalindrome(String s) {
    int i = 0, j = s.length() - 1;
    while (i < j) {
        if (s.charAt(i++) != s.charAt(j--)) return false;
    }
    return true;
}
```

---

## 10.04. Find the Missing Number in an Array (1 to N).
**Concept Summary:** Identifying the single missing integer in a sequence of unique numbers from 1 to N.

**Detailed Answer:**
Calculate the mathematical sum of the first N numbers: `n * (n + 1) / 2`. Subtract the sum of the actual array elements. The result is the missing number.

---

## 10.05. Remove Duplicates from an ArrayList.
**Concept Summary:** Creating a unique list of items from a list that contains duplicates.

**Detailed Answer:**
The fastest way (O(n)) is to wrap the List in a `Set` (which automatically ignores duplicates) and then convert it back to a List.

**Real-Time Project Example / Best Practices:**
In our "Subscription Manager", we get a list of "Topic IDs" from multiple sources. To avoid sending the same notification twice, we always run this logic: `new ArrayList<>(new HashSet<>(duplicates))`.

---

## 10.06. Find the Intersection of Two Arrays.
**Concept Summary:** Finding the common elements between two sets of data.

**Detailed Answer:**
Put the smaller array into a `HashSet` (O(n)). Iterate through the second array and check if the element exists in the set (O(1) lookup). 

---

## 10.07. Balanced Parentheses (Stack Pattern).
**Concept Summary:** Checking if every opening bracket `(`, `[`, `{` is closed correctly in the proper order.

**Detailed Answer:**
Push every opening bracket onto a `Stack`. For every closing bracket, pop the top of the stack and check if it's the matching pair. If the stack is empty at the end, it's balanced.

**Real-Time Project Example:**
We used this logic to build a simple "Math Expression Validator" in our accounting software to ensure users didn't enter invalid formulas like `(1 + 2`.

---

## 10.08. Two Sum Problem (HashMap Pattern).
**Concept Summary:** Finding two numbers in an array that add up to a specific target sum.

**Detailed Answer:**
Iterate through the array once. For each number, calculate its "Complement" (`target - num`). Check if the complement is already in a HashMap. If yes, you found the pair. (Time: O(n)).

---

## 10.09. Merge Two Sorted Arrays.
**Concept Summary:** Combining two already sorted lists into one final sorted list without re-sorting from scratch.

**Detailed Answer:**
Use two pointers, one for each array. Compare the current values and add the smaller one to the result. Continue until both arrays are exhausted. (Time: O(n+m)).

---

## 10.10. Level Order Traversal of a Binary Tree (BFS).
**Concept Summary:** Printing the nodes of a tree level-by-level (Top to Bottom, Left to Right).

**Detailed Answer:**
Use a **Queue**. Add the root node. While the queue is not empty: 1) Pop the node. 2) Print it. 3) Add its children to the queue. (O(n)).

---

## 10.11. Design a LRU Cache (LinkedHashMap).
**Concept Summary:** A cache that "Evicts" the least recently used item when it reaches capacity.

**Detailed Answer:**
Java's `LinkedHashMap` has a built-in "Access Order" feature. By overriding `removeEldestEntry()`, you can implement a production-ready LRU cache in 5 lines of code.

**Code Example:**
```java
public class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    public LRUCache(int cap) { 
        super(cap, 0.75f, true); // true = access order
        this.capacity = cap; 
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

---

## 10.12. Check if Two Strings are Anagrams.
**Concept Summary:** Two strings that have exactly the same characters but in a different order (e.g., "listen" and "silent").

**Detailed Answer:**
Sort both strings and compare them, or use a "Frequency Array" (size 26 for English letters). Increment for string A, decrement for string B. If the array is all zeroes, they are anagrams.

---

## 10.13. Find the Longest Substring Without Repeating Characters.
**Concept Summary:** Finding the length of the largest sequence of unique characters in a string.

**Detailed Answer:**
Use a **Sliding Window** approach with two pointers (`left` and `right`) and a `HashSet` to store the current window's unique characters.

---

## 10.14. Detect a Cycle in a Linked List (Floyd’s Cycle-Finding).
**Concept Summary:** Determining if a linked list circles back on itself.

**Detailed Answer:**
Use two pointers: `Slow` (moves 1 step) and `Fast` (moves 2 steps). If there is a cycle, the Fast pointer will eventually "lap" the Slow pointer and they will point to the same node.

---

## 01.15. Calculate Factorial (Iterative vs Recursive).
**Concept Summary:** The product of all positive integers up to N.

**Detailed Answer:**
Always use **Iterative** for N > 50 in Java. For very large results, use **`BigInteger`** instead of `long`, as factorials grow exponentially.

---

## 10.16. Find the Second Largest Element in an Array.
**Concept Summary:** Identifying the value that is just below the maximum.

**Detailed Answer:**
Iterate once. Keep track of `largest` and `secondLargest`. If a new number is larger than `largest`, then `largest` becomes `secondLargest`, and the new number becomes `largest`.

---

## 10.17. Binary Search (O(log n)).
**Concept Summary:** Finding a target value in a **Sorted** array by repeatedly dividing the search interval in half.

**Detailed Answer:**
If the target is smaller than the middle element, search the left half. Otherwise, search the right half.

---

## 10.18. Implement a Queue using two Stacks.
**Concept Summary:** Simulating "First-In-First-Out" behavior using two "First-In-Last-Out" data structures.

**Detailed Answer:**
Use Stack 1 for `enqueue`. For `dequeue`, if Stack 2 is empty, pop everything from Stack 1 and push it into Stack 2 (reversing the order). Then pop from Stack 2.

---

## 10.19. Find all Prime Numbers up to N (Sieve of Eratosthenes).
**Concept Summary:** Most efficient way to find all primes below a certain limit.

**Detailed Answer:**
Create a boolean array of size N. Start from 2, and "mark" all of its multiples (4, 6, 8...) as false. Move to the next unmarked number and repeat.

---

## 10.20. Design a "Singleton" Class (Thread Safe).
**Concept Summary:** Ensuring only one instance of a class exists across the entire JVM.

**Detailed Answer:**
Use the **"Double-Checked Locking"** pattern with the `volatile` keyword to ensure thread safety and performance.

**Code Example:**
```java
public class MySingleton {
    private static volatile MySingleton instance;
    private MySingleton() {} // Private constructor
    public static MySingleton getInstance() {
        if (instance == null) {
            synchronized (MySingleton.class) {
                if (instance == null) instance = new MySingleton();
            }
        }
        return instance;
    }
}
```
