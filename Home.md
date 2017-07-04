These notes definitely are not exhausted knowledge about Java.

## Genereal Infromation:
* 1996 Java 1.0
* Java is governed by Java Language Specification  (JLS)
* Class based and object oriented language
* Statically typed: variables have definite types. The compile-time error can occur when a value of an incompatible type is assigned to a variable. (but Java is not perfectly type-safe -> it is possible to cast)
* Interpreted languages: bytecode + interpreter => run
* Main properties: portable (class files), automatic memory management (garbage collection), can not directly address memory, pass-by-value, not full multiple inheritances, no operators overloading, generic classes, multithreaded, ...  


Java source code (class files with extension .class) has to be converted to Java bytecode for JVM 
class file: It is the smallest unit of functionality the platform will deal with
javac: produce bytecode, But! it isn't really compiler
Start an application: java <arguments> <program name>
bytecode: It is intermediate representation (half-source-half-machine code). One instruction has single byte. It means there is only 256 instructions. Why does bytecode exist? We want something efficient to run on JVM. (big-endian)
JVM: interpreter, memory management, provide cross-platform environment (and secure), self-management (optimization) 
JIT: just-in-time compilation, JVM defines the most usable part of code and focusing optimization on it.
Java 8: lambda expression, overhaul of core collection, 'default' in interfaces, …
