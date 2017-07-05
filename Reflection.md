## Reflection
* Ability of examining, operating and modifying objects at runtime
* Working even when type and methods name are not known at compile time
* Instance can be created **reflexively** by Class::newInstance()
Class object contain Method object for every method 
When to use reflection: for flexibility and code that is unknown until runtime. Use it for accessing objects where virtually no information is known in your own code.
How to use reflection:
first step is get to Class object and then you can get instance  
I.e.: reflective invocation method: method.invoke(rcrv, args)
Problems with reflection:
Heavy use Object[] to represent call arguments and Class[] when you need to specify types
problematic representing of primitive types - automatic box
void and void.class can be problem
work with non-public method - the access control has to be override
Dynamic Proxies: java.lang.reflect.Proxies is used for testing (mocking). Another use case can be to provide partial implementation of interface.
Method Handle: 
Better and safer than reflection
java.lang.invoke.MethodHandle
One difference from reflection is access control (no setAccessible() hack)
MethodType: represents return type and argument types
Method lookup: MethodHandles.lookup() give us context of execution mode. It has several method findVirtual(), findStatic(), findConstructor()
