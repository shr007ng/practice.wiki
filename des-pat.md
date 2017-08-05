creational	-	deals with object creation..Also addresses complexity and coupling associated with object creation
	- abstract factory
	- factory
	- builder
	- singleton
	- object pool
	- prototype
	
structural	-	About class and object creation.Use of inheritance, association to compose functionality
	- Adapter
	- bridge
	- composite
	- decorator
	- facade
	- flyweight
	- private class data
	- Proxy
	
behavioural	-	communication between objects @ runtime to achieve solution
	- Chain of Responsibility
	- Command
	- Interpreter
	- Iterator
	- Mediator
	- Momento
	- Null Object
	- Observer
	- Strategy
	- Template Method
	- Visitor
	
=======================================================================================	
#######	Singleton Design Pattern #######	
================================
Ensure class has only 1 instance and provides a global point of access to it
	instance : Singleton
	Singleton() ----constructor private 
	getInstance() -- returns Singleton instance
	

Implementation Rule :
	- restrict construction : constructor is private and class manages its instance
	- global point of access : a static method to get the sole instance
	
Refer Singleton.java class

Why Singleton is Hard to create ?
	- Reflection
	- Serialization/Deserialization
	- clone
	- multi-threaded access
	- multiple classloaders
	- garbage collection
	
# Reflection :	examine/modify classes at run-time

	Refer Singleton.java class - Reflection code

		Class clazz = Class.forName("designPatterns.Singleton");
        Constructor<Singleton> ctor = clazz.getDeclaredConstructor();
        ctor.setAccessible(true);
        Singleton s3 = ctor.newInstance();

        print("s3", s3);
	$$ Read more about Reflection
	
	Resolution : use a check in constructor and throw runtime eception if not null

# Serialization/Deserialization        

	Refer SerializedSingleton.java class
	
	Resolution : 

# Clone

	Refer CloneSingleton.java class
	
	Resolution :  throw exception from clone method and do not allow cloning

# Multi-threaded access


	$$ Read more about Lambda Expressions (java 8) and Executor Service
	
	$$ Why Lazy better over Eager Initialization
			- delaying creation until demanded is good if its an expensive operation, sometimes it not need it
			- if it failed in first creation during class load, we need to load class again for instance creation while in lazy you can call getInstance anytime.
			
	$$ Double Checked Locking can be broken by half initiaized object..to resolve this attach volatile keyword with soleInstance			
		
	Resolution : Double Checked Locking , other way is Holder Idiom or use Enums
	//Singleton Holder
	static class Holder {
        static final MultiThreadedSingleton INSTANCE = new MultiThreadedSingleton();
    }
    
    public static MultiThreadedSingleton getInstance(){
        return Holder.INSTANCE;
    }	
    
    //Enum - saves us from all above
    
		
# multiple classloaders
	Example : in App container - webapplication classloader and separate classloader for interprise app			
		these are not directly depended or linked thru parent child relation..so these will create 2 separate instances of Singketon in a jvm
		
# garbage collection

before java 1.2..singleton gets garbage collected somepoint and when called a new instance is created


Why to Singletn at all ??
	to represent one concept along your application we use this
	examples
		runtime class
		logManager
		cache/configuration , as we want to reuse and avoid recreation
		resource manager - db connection
		
		
		
		

Design Principle : 
- Identify the aspects that vary and separate them from what stays the same.
- program to an interface and not an implementation --- means program to supertype
- Favor composition over inheritance : using composition gives lot more flexibility..it lets us change behavior at runtime if interface correctly defined
HAS-A is better than IS-A
- Strive for loosely coupled designs between objects that interact; this gives flexible


Strategy Pattern - defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients
 that use it.
	use Duck example..Real world example - sorting,file encryption - small files have different and large files you put different
	
Observer Pattern - Publisher + Subscriber; It defines a 1-2-many dependency between objects so that when one object changes state..
all of its dependants are notified and updated automatically.

example : weather -- temperature, pressure , humidity or newspaper publication, when subscribed you receive updates for new article

Factory Pattern - defines an interface for creating an object, but let subclass decide which object to instantiate. It lets a class defer instantiation to subclasses.	
example - parser for text file, csv file, xml etc		
	
	


