## Methods
Method modifiers: abstract, final, native, public, protected, private, static, strictfp, synchronized
abstract: if method is abstract then class has to be as well
final: can not be overridden or hidden. All private method are final.
native: implementation is some platform-dependent (i.e. written in C), has no body
static: method associated with class itself rather than with instance of class 
strictfp: method strictly uses floating-point arithmetic even when it could be less accurate
synchronized: thread-safe method. Before invoking synchronized method a lock for method (static class) or instance (non-static method) has to be obtained
default: can be used only in interfaces. It says that there is provide default implementation (since Java 8)
Method signature can contain checked exception
‘...’: variable-length argument lists, can be used in parameter of method e.g. (int...  rest), the last argument can be repeated, the rest is declared as array
Virtual method: Interpreter checks the actual runtime type of the object referred to by the variable and then finds the method that is appropriate for that type.
Overriding (method) is not hiding (for static methods, fields). Hidden code is still possible to access.
Overloading (method) means that there are more methods with same name, but they have different parameters.