# Mastering `java.util` Package 🧠⚡

The `java.util` package is one of the most **powerful** and **foundational** parts of the Java Standard Library.  
It provides **Collections**, **Utilities**, **Date & Time APIs**, and **Service classes**.  

This README + diagrams + code snippets will help you **master** `java.util` at a glance.  

---

## 📝 Collections Framework (The Core)

The **Collections Framework** is the **heart** of `java.util`.  
It defines **interfaces** for common data structures, provides **ready-to-use implementations**, and **utility classes** to operate on them.

### 🌳 Mind Map of Collections Framework

```mermaid
mindmap
  root((java.util))
    📝 Collections Framework
      Interfaces
        Collection<E>
        List<E>
        Set<E>
        SortedSet<E>
        NavigableSet<E>
        Queue<E>
        Deque<E>
        Map<K,V>
        SortedMap<K,V>
        NavigableMap<K,V>
        Iterator / ListIterator / Spliterator
      Implementations
        List
          ArrayList
          LinkedList
          Vector / Stack
        Set
          HashSet
          LinkedHashSet
          TreeSet
        Queue/Deque
          PriorityQueue
          ArrayDeque
        Map
          HashMap / LinkedHashMap
          TreeMap
          WeakHashMap
          IdentityHashMap
          Hashtable / Properties
          EnumMap
      Utility Classes
        Collections
        Arrays
        Objects
        Optional
      Legacy
        Enumeration<E>
        BitSet
        Stack
        Dictionary<K,V>
        Vector
