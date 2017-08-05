Problem 1:   
       HashSet s = new HashSet();
        Object o1 = new Object();
        Object o2 = o1;
        o1="abc";
        //o2=o1;
        System.out.println(o1.toString());
        System.out.println(o2.toString());
        s.add(o1);
        s.add(o2);
        System.out.println(s.size());
        System.out.println(o2.equals(null));

Problem 2:
public static void main(String[] args) {
        // TODO Auto-generated method stub
        Sample3 s3 = new Sample3();
        int[] ints = {2,67,45,3,12};
        System.out.println(s3.maxInt(ints));
    }

    public int maxInt(int[] ints){
        int max = ints[0];
        for(int i=1; i<ints.length;i++){
            if(max<ints[i]){
                max=ints[i];
            }
        }
        return max;
    }

Problem 3:
abstract class Animal{}

class Dog extends Animal{
    String name;
    
    Dog(String name){
        this.name=name;
    }
    
    String getName(){
        return name;
    }
}

class Cat extends Animal{
    String name;
    
    Cat(String name){
        this.name=name;
    }
    
    String getName(){
        return name;
    }
}
public class Sample4 {

    static String getAnimalName(Animal a){
        String name = null;
        if(a instanceof Dog){
            name = ((Dog)a).getName();
        } else if (a instanceof Cat){
            name = ((Cat)a).getName();
        }
        return name;
    }
    
    public static void main(String[] args) {
        Dog d = new Dog("doggy");
        Cat c = new Cat("catty");
        System.out.println(getAnimalName(d));
        System.out.println(getAnimalName(c));
    }

}

Problem 4:
abstract class Animal1{
    String name;
    String getName(){
        return name;
    }
}

class Dog1 extends Animal1{

    Dog1(String name){
        this.name=name;
    }
 
}

class Cat1 extends Animal1{
   
    Cat1(String name){
        this.name=name;
    }
    
}

public class Sample5 {
    static String getAnimalName(Animal1 a){
        String name = null;
        if(a instanceof Dog1){
            name = ((Dog1)a).getName();
        } else if (a instanceof Cat1){
            name = ((Cat1)a).getName();
        }
        return name;
    }
    
    public static void main(String[] args) {
        Animal1 a = new Dog1("doggy");
        System.out.println(getAnimalName(a));
        a = new Cat1("catty");
        System.out.println(getAnimalName(a));
    }
}

Problem 5:
public class HeapSort {

    public static void main(String[] args) {
        // TODO Auto-generated method stub
        int[] ints = {23, 45, 13, 65, 2, 17};
        int low = 0;
        int high = ints.length;
        HeapSort hs = new HeapSort();
        hs.doHeap(low, high, ints);
        
    }

    public void doHeap(int low, int high, int[] ints){
        int[] tempArr = new int[high-1];
        int middle = low;
        int pivot = ints[low + ((high-low)/2)]; //13
        while(true){
            if(pivot>ints[high-1]){
                int temp=pivot;
                pivot=ints[high-1];
                ints[high-1]=pivot;
                
            }
            if(pivot<ints[low]){
                int temp=pivot;
                pivot=ints[low];
                ints[low]=pivot;
            }
        }
    }
}

Problem 6:
package dataStructure;

public class MyQuickSort {
    private int[] arrays;
    private int length;
    
    public void sort(int[] ints) {
        if(ints==null || ints.length==0){
            return;
        }
        length = ints.length;
        this.arrays = ints;
        quicksort(0, length-1);
    }
    
    private void quicksort(int lowerIdx, int higherIdx) {
        int i = lowerIdx;
        int j = higherIdx;
        int pivot = arrays[lowerIdx+(higherIdx-lowerIdx)/2];
        while(i<=j) {
            while(arrays[i]<pivot){
                i++;
            }
            while(arrays[j]>pivot){
                j--;
            }
            if(i<=j){
                exchange(i,j);
                i++;
                j--;
            }
        }
        if(lowerIdx<j){
            quicksort(lowerIdx, j);
        }
        if(i<higherIdx){
            quicksort(i, higherIdx);
        }
        
    }
    public void exchange(int i, int j){
        int temp = arrays[i];
        arrays[i]=arrays[j];
        arrays[j]=temp;
    }
    
    public static void main(String[] args) {
        int[] ints = {23, 45, 6, 3, 56, 96, 21, 78, 1};
        MyQuickSort sorter = new MyQuickSort();
        sorter.sort(ints);
        for(int i : ints){
            System.out.print(i + " ");
        }
    }

}