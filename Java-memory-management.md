## Java Memory Management
JVM can trace through and find all objects and arrays are still referred to, no matter how indirectly.
Different VM implementations handle garbage collection in different ways
### Garbage Collector
Parallel: garbage collector that uses multiple threads to perform collection
Concurrent: run at the same time as application threads are still running
### Memory Leaks in Java
leak - memory is allocated and never reclaimed
leaks in Java - if valid (but unused) reference to an unused object is left hanging around, i.e. when methods run ‘forever’, the local variables in the method can hold object references much longer than they are actually required.
Island of Isolation - group of objects that reference each other but they are not referenced by any active object in the application.
### GC algorithms
JVM has data structure that keeps track of allocated and free memory (kind of linked list)
Reference Counting Algorithm: one of first algorithms, every object has counter that show how many references points to it. When the counter is zero then the object can be reclaimed. (can not recognize cycles)
Mark and Sweep algorithm: iterate through allocation table and marking each objects as dead. Starting from the local variables that point into the heap, follow all references. When we reach object that we haven’t seen yet, we will mark it as alive. Sweep all what is marked as dead. It has stop-the-world pause problem and fragmented data. (CMS - Concurrent Mark and Sweep)
Stop and Copy algorithm: the heap is split on two parts. when the memory is full live object are copied from one part to another.
Generation algorithms: Move long live object into different memory space. Objects are created in Eden and removed by non-deterministic GC. GC cycle runs when necessary. Heap is divided into two generations young (Eden, two survivor spaces) and old. Object is promoted into old generation after survived few GC cycles.
**G1**
https://www.infoq.com/articles/G1-One-Garbage-Collector-To-Rule-Them-All
http://www.oracle.com/technetwork/tutorials/tutorials-1876574.html
http://www.journaldev.com/2856/java-jvm-memory-model-memory-management-in-java
(since Java 7) The Garbage-First collector is a server-style garbage collector, targeted for multi-processor machines with large memories. G1 is replacement for CMS. The heap is divided into regions (1MB - 32MB).  It solves problem with fragmentation. The flag  –XX:+UseG1GC 
String deduplication - G1 collector identifies strings which are duplicated across a heap and correct them to point into the same internal char[] array. Flag: -XX:+UseStringDeduplicationJVM
Method Thread.dumpStack() shows methods that have their frame on the stack
