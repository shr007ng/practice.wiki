https://www.mkyong.com/regular-expressions/10-java-regular-expression-examples-you-should-know/



JVM - Runtime env to execute byte-code. Platform dependent
JRE - Implementation of JVM
JDK - JRE + development tools

System.out.println() === 
		System is a class in java.lang package
		out is static-final member of System class and is of type java.io.PrintStream
		print() and println() are methods of PrintStream class
		
public static void main (String args[]) {} ====		
		public - access modifier
		static - keyword in java. means that the variable or function is shared between all 
				instances of that class as it belongs to the type, not the actual objects themselves.
				As shared in all objects not thread safe.
				A static method can access only static variables of class and invoke only static methods of the class
				Java static block is the group of statements that gets executed when the class is loaded into memory by Java ClassLoader.
		void - return type
		main - method name			
		
static method can't be overridden
Final method can't be overridden . Final class can't be inherited

overloading - same method name , different parameters...not done on return type				



########## java.lang.String : ##########

	- objects backed by char array
	- immutable and final
		class immutable means once instantiated its state cannot be changed...i.e content of a string cannot be changed
	
	- string pool / intern
		+ why immutable
			- use with string pool cache
			- thread safe
			- caches hashcodes...when large value stored in hashmap it lets you avoid hashcode calculation for same string again and again
				Also string is mostly used as a key in hashmap so caching gives performance boost.
				
			String pool is stored in perm gen till java 6 from java 7 in heap
			
	- String API's
		- indexOf, lastIndexOf, matches, contains
		- regular expressions			- gelps is searching,matching etc
		- substring
			- memory leak up until jdk 7
		- StringBuffer(<--synchronized)/StringBuilder (<--mutable data structures) and String
		
	- equals and == difference
	- + operator vs StringBuilder.append() vs concat (works only with string types)
	- best practice -- avoid null pointer exception
			String  s = someOperation()
			s.equals("success")  - if s returns null it will throw null pointer exception
			better to use "success".equals(s)
	- storing password	
		strings are not good for storing password..prefer using char array..
		reason --- strings are created using stril pool and are not garbage collected
					if someone gets dump of this memory s/he can make use of this password.
					

	========= How to make class Immutable =========
	- Class should be made final
	- mutable field should be final, so value can be assigned once
	- no setter mthods to be provided for variables
	- all fields should be marked private..restricting direct access.
	- initialize all fields using constructor performing deep copy
	- return clone from getter method to return a copy instead of returning actual object reference
	
	for details refer : http://www.journaldev.com/129/how-to-create-immutable-class-in-java
	
	========= Immutable Examples =========
	java.lang.String
	Wrapper classes for primitive types
	java.lang.StackTraceElement (used in building exception stacktraces)
	enum classes
	
Deep and Shallow copy : https://dzone.com/articles/java-copy-shallow-vs-deep-in-which-you-will-swim	
	


########## Abstract ##########
Abstarct class never be instantiated
Abstract method have no definition only declaration / signature

------------- Abstract -------------------			|	---------------- Interface ------------------------
- can have both abstract + non-abstract methods		|	only abstract methods till java 7, from java 8 can have both
- can have instance variables						|	cannot have
- can have constructors								|	cannot have
- can have static methods							|	can have from java8 not before
- limitation as only one abstract class can be		|	mutiple interfaces can be implemented 
	extended



########## Interface ##########
- static final constants and abstract methods
- marker interface : no method or data member, E.g Serializable, Cloneable

	- Java 8 Interface changes
		+ default Interface method
			e.g default <return_type> <method name>() {}
			- Also k/a Virtual extension methods or Deferred methods
			- When a class implements interface having default method it is not mandatory for class to implement this default method.
			- if same method is present in more than one interface implemented by class, then it is mandatory for class to provide 
				implementation for this default method else compiler will throw compile time error.
			+ Why this new method ?
				- to enhance Collections API to support lambda expressions.
				- helps in removing base implementation classes, now interface can be used
				- now Utility Classes like Collections can be avoided
				
		+ static interface method
			e.g static <return_type> <method name>(){}
			- this method is same as default method but can't be overridden in implementation classes.
			+ Why this new method ?
				- it is good for providing Utility methods like null check , sorting etc
		
		+ functional interfaces
			- An interface with exactly one abstract method is k/a functional interface.
			- Also k/a Single Abstract Method
			- package is java.util.function ..some e.g ..Consumer, Supplier, Function and predicate.
			- annotation used to mark the interface as functional interface @FunctionalInterface
			
		+ lambda expression
			- comprises of set of parameters, a lambda operator (->) and a function body
			- e.g : n -> n%2 !=0; this returns boolean indicating if it is odd
			
			https://dzone.com/articles/java-lambda-expressions-basics
			
			
########## Final ##########	
	
########## Hash Map : ########## 

-- hascode for null is always zero "0".



Different combinations
		1 pehlaMap.put("k1", "v1");	-- uses put method, as key not an existing entry it creates one
		2 pehlaMap.put("k1", "v2");	-- uses put method, as key is existing it overrides the existing entry
		3 pehlaMap.put(null, "v3"); -- uses putFornullkey method, as key is null
        4 pehlaMap.put("k3", null); -- uses put method and sets value as null.
        
        Similar combination present for get and getForNullKey method
        
        
Maps Types :

concurrent.ConcurrentHashMap
Collections.SynchronizedMap
HashMap		--- iterations not guaranteed in insertion order
HAshTable	-	synchronized / thread-safe; legacy class
IdentityHashMap		-- uses identity (reference equality) to strore and retrieve key value.
EnumMap		-- used with Enum type keys...all keys must come from single enum type..null keys not allowed...not synchronized..iterator does not fail-fast..i.e when trying to read from certain map which is written at same time it generally throuws Concurrent modification exception while not so in case of Enum Map..so EnumMap does not fail fast
WeakHashMap		--useful for cache/lookup storage..if no reference present for elemets of hashmap it is garbage collected
LinkedHashMap --- Iteration is guaranteed in insertion order
concurrent.ConcurrentSkipListMap
TreeMap		implementation of SortedMap and NavigableMap interfaces..iteration is guaranteed in natural sorted order of keys.
			keys should use comparable else we need to provide an explicit Comparator in constructor
			


        
########## Hash Set : ##########
 
--- Hashset makes use of HashMap in its implementation

For Important Combinations refer PehlaHashSet




###### Nested Classes #######
	different nested class types
	- static nested classes
	- Non-Static Nested Classes are k/a Inner Classes
    - Local classes
    - Anonymous classes
     
     Nested Class can be declared with any access modifier
     These can be inherited by sub-classes
       ------------
       Static :
       ------------
       		//Static class declaration
       		public class Outer {

				public static class Nested {

				 }

			}
			
			Outer.Nested instance = new Outer.Nested();
			
			Being static, a static nested class can only access instance variables of the enclosing class via a reference to an instance of the enclosing class
		
		------------
        Non-Static :
        ------------	
			//Non-Static class instance creation
			Outer outer = new Outer();
			Outer.Inner inner = outer.new Inner();
			
		------------
        Anonymous :
        ------------
        These are defined when they are instantiated.
        
######## Synchronised / Synchronization ######


####### Exception Handling #######

------------- Checked  -------------------			|	---------------- Unchecked ------------------------
- classes that extends Throwable class except 		|	extends Runtime ecep	
	Runtime excep and error							
- IO Excep, SQL Excep								|	NullPointer, Arithmetic
- checked @ compile time							|	Not checked @ compile time


- Finally block will not be executed if program exits by System.exit() or fatal error causing process to abort

------------- Throw  -------------------			|	---------------- Throws ------------------------
- used to explicitly throw an excep					|	used to declare an excep
- followed by an instance, used with in method 		|	followed by class and used with method signature
- cannot throw multiple exceptions					|	with throws can declare multiple exceptions
- checked excep's can't be propogate with throw only|	can be with Throws only

+ Exception Rules :
	- subclass can throw only unchecked excep if overriden parent class method do not throw any excep
	- 


####### Multi- Threading #######
- join() method causes the currently running threads to stop executing until the thread it joins with completes its tasks
- wait(), notify and notifyAll() belongs to Object class..wait releases lock
- sleep() belongs to Thread class and holds the lock
- It is not possible to start a thread twice, trying so throws an exception
- user thread once started cannot be made Daemon thread (if done throws Illegal state exception)


	+ Runnable and Thread diff
		- Runnable is interface and Thread is a class
		- Thread Safety - with runnable object is shared in multiple threads while not so with THread class
		- implementing Runnable is light weight operation as it have only one method run()
		- Java recommends coding to interface
		
	+ Volatile keywird
		- Java allows threads to access shared variables. if this variable is declared volatile it ensures all threads see a
			consistent value for the variable.
			Q. Can we have volatile methods in java?
			1.No, volatile is only a keyword, can be used only with variables.
			
			Q. Can we have synchronized variable in java?
			1.No, synchronized can be used only with methods, i.e. in method declaration.
			
			- Volatile does not acquire any lock on variable or object, but Synchronization acquires lock on method or block in which it is used.
			- Volatile variables are not cached, but variables used inside synchronized method or block are cached.
			- When volatile is used will never create deadlock in program, as volatile never obtains any kind of lock . But in case if synchronization is not done properly, we might end up creating dedlock in program.
			- Synchronization may cost us performance issues, as one thread might be waiting for another thread to release lock on object. But volatile is never expensive in terms of performance. 
	
	- Yes, it’s mandatory to acquire object lock before calling these methods on object. wait(), notify()  and notifyAll() methods are always called from Synchronized block only
	- Wait() method needs to enclosed in try-catch block, because it throws compile time exception i.e. InterruptedException.

https://dzone.com/articles/what-are-reentrant-locks
####### Serializable #######



####### Lambda Expressions #######




####### Java IO #######

####### Java Enums #######


	Java 6													|				Java 7
	Java 6													|	Binary Literals (0B or 0b)
	Java 6													|	String in Switch
	Java 6													|	Multi Catch Exception in a Single Catch; these are separated by |
	Java 6													|	try-with-resources statement ensures that each resource is closed at the end of the statement execution
	Java 6													|	Type Inference
	Java 6													|
	
	
	
	Java 7													|				Java 8
	Java 7													|	Lambda Expression (argument list -> function)
	Java 7													|
	Java 7													|
	Java 7													|	        
	
######## Polymorphism #############
- Any java object that passes more than 1 Is-A test are polymorphic.
- Other than objects of tyoe Object, all Java objects are polymorphic in that they pass the IS-A test for their own type
	and for class Object.
	
- A reference variable can refer to any object of the same type as the declared reference or it can refer to any subtype of
	the declared type.
- A reference variable can be declared as a class type or an interface type.

Examples :
class PlayerPiece extends GameShape implements Animatable{}

Few legal declarations :
	PlayerPiece player = new PlayerPiece();
	Object o = player;
	GameShape shape = player;
	Animatable mover = player;
	
- Compiler allows method invocation solely on the basis of declared type of reference..its regardless object type.
- Compiler only knows about the declared reference type.
- JVM at runtime knows the real object; the ONLY things that are dynamically selected based on the actual object (rather)
	than the reference type) are instance methods. Not static methods. Not variables.			
	
- Compiler will allow only methods in parent class to be invoked when using reference to a parent type.

############### Overriding #############
Rules of overriding
- the overriding method cannot have a more restrictive access modifier than the method being overridden(e.g we cant override
	a method marked public and make it protected) while it can have less restrictive access
- return type must be same or subtype of original superclass method return type
- subclass overridden method can throw only Unchecked(runtime) exception if parent class method throw's no exception
- subclass overridden method cannot throw new/broader checked exceptions can throw only narrower/fewer exceptions.
- Final method - can never be overridden
- static method - can never be overridden
- 

############### Overloading #############
Rules of overloading
- overloaded methods must change the argument list.
- overloaded methods may change the return type.
- overloaded methods can change access modifiers.
- can declare new or broader checked exceptions.
- can be overloaded in same class or the child class.
- reference type determines which overloaded method to invoke..if reference is parent class and object child..
	parent class method is invoked.
- overridding decides which method to call at runtime while overloading decides on the basis of argument passed @
	compile time.

