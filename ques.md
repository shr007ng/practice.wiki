1)Why clone and serializable interface is not implemented by collection ?
--> Various collection implementations including all collecitons provided by the JDK will have public clone method available but all collections don’t need clone method. Let’s say for example, pull data from database which is gigabyte of SQL data what would be mean to clone collection of this large and if somebody do this then this cause company to demand new disk ? Same scenario would be applied for serializable interface.
When we implement collection and do not know actual type of collection then it’s more flexible and would be less error prone to have client to decide what type of collection is desired from their side and create empty Collection of this type of collections and use addAll method to copy elements of original collection into new one.

2)Class loders - bootstrap class loaders ?

Which class will be loaded if we have same packagae and same class in 2 different jar in java ?

3)Array vs arraylist
4)Spring batch exception handling
5)How to know spring batch job is failed
6)spring batch parallel job execution
7)scheduling tool
8)try without catch
-->
Yes its perfectly fine try without catch. But it should follow Finally.
If we wanted to perfrom a clean up operation even if the code in try block throws an exception. 
Any exception will not be handle by that block but they will only be propogated upwards after finally block executed.

9)Spring batch version for spring 3.0
10)How to handle transaction in Spring batch/java? 
12)If we have 2 Datasource in batch application and we are doing transaction management. If one connection is successful and another is failed then how we can handle it batch?
13)Java Quality code 
14)Java coding standard
15)How to publish message on MQ
16)Why commit interval is 1000
17)What is depth of MQ ? is it size or no of messages
18)what is serialization ? if an object is serialise and we made chnages in class then can we used that serialise objet ?
-->

    Methods - No method declared. Marker Interface
    Process responsibility - Default serialization process. JVM’s responsibility
    Performance - Programmer does not have control to improve the performance.

19)What is Serialize_version_UID ?
20)In what form we can serialize and object ? Is it only file ? And how we can send Serialize object over network?
21)Is Selializarion is JVM independent ?

22)What is Externalizable Interface ?
-->
Methods - Two methods declared in it writeExternal() and readExternal()
Process responsibility - Custom defined; programmer’s own responsibility to define serialization mechanism
Performance - Performance can be improved as programmer’s has full control over serialization process

23)What design pattern you created while designing you app?

24)What is type err in Generics?

25)Can we catch Error in Catch block? - 
->
public class Example {
    public static void main(String[] args) {
        // insert code here
        try {
            new Example().go();
            // throw new OutOfMemoryError();
        } catch (Error e) {
            System.out.println(e);
        }
    }

    void go() {
        go();
    }
}
Answer to your question is yes, you can catch error in java. And your code is almost correct. Your method go() calls itself infinitely and therefore causes StackOverflowError that is caught in your catch block and printed by System.out.println()
	
26)Overring method can throw Runtime exception?
-> Yes, it can throw runtime exception. 
public void print() throws IndexOutOfBoundsException{
		System.out.println("In Manager Class");
	}
	
27)What exception Overriding menthod should throw? 
-> It should throw same as overidden method or subclass of overridden method Exception.

28)What is static and dynamic binding ?
29)What is IOC in Spring ? Why it name IOC? Why it is called loose coupling? - https://www.codeproject.com/Articles/592372/Dependency-Injection-DI-vs-Inversion-of-Control-IO
30)What is loose coupling and tight coupling ?
31)What is singleton bean in spring ? Whgat if we have created bean 2 times with different name of same class ?
Configuration xml:
<bean name="testBean" class="com.test.TestBean"/>
<bean name="myBean" class="com.test.TestBean"/>

Spring will create two beans of the type com.test.TestBean and the autowiring will be for the type or method name (or Qualifiers), see Spring IOC

See this simple test:

With this class

public static class TestBean {
    static int INT = 1;
    public int test;
    public TestBean() {
        test = INT++;
    }
}

See this part in the Spring Doc:
    byName
    Autowiring by property name. Spring looks for a bean with the same name as the property that needs to be autowired. For example, if a bean definition is set to autowire by name, and it contains a master property (that is, it has a setMaster(..) method), Spring looks for a bean definition named master, and uses it to set the property.
    byType
    Allows a property to be autowired if exactly one bean of the property type exists in the container. If more than one exists, a fatal exception is thrown, which indicates that you may not use byType autowiring for that bean. If there are no matching beans, nothing happens; the property is not set.
    constructor
    Analogous to byType, but applies to constructor arguments. If there is not exactly one bean of the constructor argument type in the container, a fatal error is raised.
	
32)Is Javascript is Object oriented ? What all features of javascript if its OOP ?
34)Where to used Abstract class and Interface? Examples?
35)What is OOP and Functional programming?
Fnctional - 

One key feature in a functional language is the concept of first-class functions. The idea is that you can pass functions as parameters to other functions and return them as values.

Functional programming involves writing code that does not change state. The primary reason for doing is so that successive calls to a function will yield the same result. You can write functional code in any language that supports first-class functions, but there are some languages, like Haskell, which do not allow you to change state. In fact, you're not supposed to make any side effects (like printing out text) at all - which sounds like it could be completely useless.

Haskell instead employs a different approach to IO: monads. These are objects that contain the desired IO operation to be executed by your interpreter's toplevel. At any other level they are simply objects in the system.

What advantages does functional programming provide? Functional programming allows coding with fewer potentials for bugs because each component is completely isolated. Also, using recursion and first-class functions allows for simple proofs of correctness which typically mirror the structure of the code.

36)What is lambda Expression in java 8?
37)What is functional interface in java 8 ?
38)Select 2 highest sal from employee table?
39)Is JVM is platform independent?
40)How Set manage duplicate objects? Internal memory structure ?
41)What is default implementation of equal() in object class
42)what is default implememntaion of hashcode() in object class ? what is datatype of hascode?
43)Why we need to implement hashcode method with equal method?
44)What is hashing?
45)What is Self join ?
46)What is Group by?
47)Select all emp details where emp have same name?
50)Immutable class implementation ?

51)What is diff between hashmap and concurreny hasmap ?
--> 
Concurrent hashmap is Thread safe version of Hashmap 
In concurrentHashmap modification on map is done by locaking portion of map where as in Collection.SynchronizedMap() it will lock the whole Map.

52)Can multiple threads update or access Concurrenthashmap?
-->

53)what is copyonWriteArrayList ?
-->
This is thread safe verion of Arraylist.

54)What is diff hashSet and linkHashSet ?
-->
HashSet is an unordered collection , where as Linkhas set is insertion order collection.
Both used Hashtable as data strucure.

55) Tell me the scenerio where you used HashSet and Linkhashset?
-->
In situation when we need a unorder collection, No duplicate element then we ill go with HashSet.
In situation when we need sequential/insertion order collection, with No duplicate then will go with LinkHashSet

56)What is diff bet Arraylistand Linklist ?
-->  
ArrayList is index based connection , where as Linklist is sequentials collection.
Arraylist is faster when it comes to element retrival, where as Link is slow as compare to Arraylist due to index based collection.
Adding element in mid of arraylist is easy as compare to link list.

57)Write prototype class ?
-->
Public class Employee{
public Employee(){};
public Employee getInstance(){
return new Employee();
}
}

58) Write Single class ?
59) How to make singleton class as thread safe ?
--> Ans for 8 and 9 as ,

Public class Employee{
private static Employee e; 
private Employee(){};
public Synchronised Employee getInstance(){
if(e == null){
e = new Employee();
return e;
}else{
return e;
}
}

60) What is diff between wait() and sleep() ?
-->
Sleep(1000)- can pause/block current running thread for a particular time period. 
Wait() - it will wait till the other thread finish execution or free the shared resources that thread is waiting for.
Sleep is Static method of Thread class where as Wait is method of Object class. 

61) How can we configure bean in Spring ?
62) If we have 3 beans defined in xml with same id, what will happen ? And what if 3 bean with same id defined in different XML ?
64) Spring MVC architure ?
65) How handler mapping can be configure in Spring ?
66) What is NamedParameterJdbcTemplate ?
-->
The NamedParameterJdbcTemplate class helps you specify the named parameters insted of classic placeholder('?') argument. Named parameters improves readiablity and are easier to maintain.

1 What are life-cycle interfaces in spring? Give small examples?

2 What are the benefits / advantages of using Spring Framework?

3 How to set up MessageSources in Spring?

4 Explain Bean Life Cycle in Spring?

5 How to integrate Spring with Hibernate?

6 Define checked and unchecked exception.

7 On which design pattern struts is based on

8 How to handle exception in struts

9 What is IOC ?

10 How to create an action with Struts-2?

11 In struts.xml does the attribute "method" stands for in the "action" tag?

12 What is the advantage of having a POJO class as an action?

13 What are the differences between GET and POST service methods?












