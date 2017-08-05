ArrayList : 
	- stores the entry in order of insertion
	- element selection is on index basis
	- allows duplicates
	- fast iteration or read; slow insertion-deletion @ random places
	
If we have a list that oscillates between many and a few elements, prefer using LinkedList on ArrayList..due to its m/m requirements..as too small arrayList 
requires array relocation while too big array with less elements is m/m waste.
- In LinkedLIst you have to traverse the length of the list to reach index while in ArrayLIst random access is instant.
- LinkedList allows us to insert objects at the head or in the middle of the list without shuffling all subsequent elements along, as would be required
	with the ArrayList.

	
	
HashSet :
	- have no concept of index
	- do not allow duplicates
	- order is not guaranteed	
	
	
--------------- Comparable	---------			|	---------------	Comparator -------------
- 	Provides single sorting sequence			|	Provides multiple sorting sequence
-	compareTo() method 					|	compare() method
-	java.lang package					|	java.util package
-	affects the original class i.e the actual class is modifies	|	does'nt affect the original class


- Enumeratr is twice as fast as Iterator
- Iterator is thread safe


http://www.javainuse.com/java/javaConcurrentHashMap