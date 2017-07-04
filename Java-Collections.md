## Java Collections
Collection:
parameterized interface that represents generalized grouping of object
methods specified adding, removing, testing object for membership, iterating, return elements as array, return size of the collection
Set, List, Queue
Set:
Doesn’t allow duplicates, otherwise nothing really special
HashSet: represent by hash table
TreeSet: implements SortedSet, it is red-black tree
LinkedHashSet: keeps order, hash table
EnumSet: only enum values
CopyOnWriterArraySet: thread safe without synchronized methods, implemented as array
List:
Each element of list has position or index. It is similar as Array but size can be changed.
LinkedList: needs more memory than ArrayList (double-linked list). It is efficient for working with beginning and end of list, but inefficient for random access. Good for adding and removing elements. 
ArrayList: array allocate more 1.5x more space, when is full
CopyOnWriteArrayList: thread safe, fast traversal, slow modification
Vector: just legacy (Java 1.0) -> should not be used
Stack: legacy, extends Vector, use Deque instead!
Queue & BlockingQueue:
It has fixed capacity. It is possible to access only first element
PriorityQueue: needs comparator
ArrayDeque: can be used as stack
Methods: add(), offer(), put(), remove(), poll(), take()
Map:
is interface and does not implement Collection interface
is a set of key objects that map value object
Methods: put(), get(), remove(), isEmpty(), size()
HashMap: we can not be sure about order that objects will be iterated. careful about method hashCode()
TreeMap: is sorted Map according method comapreTo() or class Comparator. Implemented interface SortedMap
LinkedHashMap: elements are iterated in same order as they were inserted
EnumMap: represented as array
ConcurentHashMap: thread safe implementation, (ConcurrentMap interface)
Iterator & Iterable: If object/collection implements Iterable, it means that it has method iterator() which return iterator that can loop through objects in collection.
Comparable & Comparator: 
Arrays & Collections: static util methods for work with Array/Collection

## Lambda Expressions
is anonymous functions that is not associated with a class and can be treated as value
can be used whenever the type is a functional interface (single abstract method, SAM). It provides the implementation of the abstract method
lambda expression should satisfy:
lambda must appear where an instance of an interface (@FunctionalInterface) type is expected
expected interface type should have exactly one mandatory method (single non default method)
expected interface method should have a signature that exactly matches that of lambda expression
Variable in the surrounding scope can be used in a Lambda expression, but they must be either final or effectively final
method (static or instance) reference: target_reference::method_name 
Consumer<T>: takes single value and returns nothing
Supplier: opposite to consumer
Function<T, R>: accepts one argument and returns one
UnaryOperator<T>: specialised form of function
BinaryOperator<T>: Specialised form of BiFuntion
Predicate<T>: boolean valued function of one argument

## Streams
New lazy evaluated abstraction of collection. It has similar role to Iterator.
It can be generated from collection via stream() method
Sequence of operator (pipeline) can be applied on the collection
The result needs to be gathered back into collection on the end of pipeline. We can use Collector or terminal method as reduce()
Streams supports parallel access -> multithreaded way
Streams do not manage storage for data. It is possible to build infinite stream and collect() won’t work for them.
Filter: method accepts instance of Predicate (fits for a lambda expression too) that takes in one value and returns Boolean value. Predicate has also method or().
Map: use interface Function<T, R> and transforming collection one type into collection of different type.
ForEach: takes argument of type Consumer<T> it means that one value is accepted, but nothing is returned.
Reduce: takes two arguments identity and aggregator. The aggregator is type of  BinaryOperator<T>.