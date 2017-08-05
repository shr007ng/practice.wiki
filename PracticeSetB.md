public class WeakHashMapEx {

    public static void main(String[] args) {
        // TODO Auto-generated method stub
        Map<Order, Integer> orders = new WeakHashMap();
        // Order object created using Weak Reference
        orders.put(new Order(1, "jhhad"),  100);
        orders.put(new Order(2, "chshk"),  200);
        
        Order o = new Order(3, "theDesc"); // hard reference
        orders.put(o, 9030);
        System.out.println(orders.size());
        
        System.gc();
        
        System.out.println(orders.size());
    }

}

class Order {
    
    private int oID;
    private String desc;
    
    public Order(int anID , String theDesc){
        oID = anID;
        desc = theDesc;
    }
    
}


/*
 * COPYRIGHT. HSBC HOLDINGS PLC 2017. ALL RIGHTS RESERVED.
 *
 * This software is only to be used for the purpose for which it has been
 * provided. No part of it is to be reproduced, disassembled, transmitted,
 * stored in a retrieval system nor translated in any human or computer
 * language in any way or for any other purposes whatsoever without the
 * prior written consent of HSBC Holdings plc.
 */
package packageCollection;

import java.util.Comparator;

/**
 * <p><b>
 * TODO : Insert description of the class's responsibility/role.
 * </b></p>
 */
public class Fruit implements Comparable<Fruit>{

    private String fruitName;
    private String fruitDesc;
    private int quantity;
    
    /**
     * <p><b>
     * TODO : Insert description of the method's responsibility/role.
     * </b></p>
     *
     * @param fruitName
     * @param fruitDesc
     * @param quantity
     */
    public Fruit(String fruitName, String fruitDesc, int quantity) {
        super();
        this.fruitName = fruitName;
        this.fruitDesc = fruitDesc;
        this.quantity = quantity;
    }
    /**
     * @return the fruitName
     */
    public String getFruitName() {
        return this.fruitName;
    }
    /**
     * @param fruitName the fruitName to set
     */
    public void setFruitName(String fruitName) {
        this.fruitName = fruitName;
    }
    /**
     * @return the fruitDesc
     */
    public String getFruitDesc() {
        return this.fruitDesc;
    }
    /**
     * @param fruitDesc the fruitDesc to set
     */
    public void setFruitDesc(String fruitDesc) {
        this.fruitDesc = fruitDesc;
    }
    /**
     * @return the quantity
     */
    public int getQuantity() {
        return this.quantity;
    }
    /**
     * @param quantity the quantity to set
     */
    public void setQuantity(int quantity) {
        this.quantity = quantity;
    }
    /* (non-Javadoc)
     * @see java.lang.Comparable#compareTo(java.lang.Object)
     */
    public int compareTo(Fruit compareFruit) {
        // TODO Auto-generated method stub
        int compareQuantity = compareFruit.getQuantity();
        //ascending order
        return this.quantity - compareQuantity;
        //descending order
        //return compareQuantity - this.quantity;

    }
    
    public static Comparator<Fruit> FruitNameComparator = 
                       new Comparator<Fruit>() {

                        public int compare(Fruit fruit1, Fruit fruit2) {
                            // TODO Auto-generated method stub
                            String fruitName1 = fruit1.fruitName.toUpperCase();
                            String fruitName2 = fruit2.fruitName.toUpperCase();
                            //ascending order
                            return fruitName1.compareTo(fruitName2);
                            //descending order
                            //return fruitName2.compareTo(fruitName1);

                        }
        
    };
    
}



public class SortFruitObject {

    /**
     * <p><b>
     * TODO : Insert description of the method's responsibility/role.
     * </b></p>
     *
     * @param args
     */
    public static void main(String[] args) {
        // TODO Auto-generated method stub
        Fruit[] fruits = new Fruit[4];

        Fruit pineappale = new Fruit("Pineapple", "Pineapple description",70);
        Fruit apple = new Fruit("Apple", "Apple description",100);
        Fruit orange = new Fruit("Orange", "Orange description",80);
        Fruit banana = new Fruit("Banana", "Banana description",90);

        fruits[0]=pineappale;
        fruits[1]=apple;
        fruits[2]=orange;
        fruits[3]=banana;

        Arrays.sort(fruits);
        int j=0;
        for(Fruit f : fruits){
            System.out.println("fruits " + ++j + " : " + f.getFruitName() + " Quantity : " + f.getQuantity());
        }
        Arrays.sort(fruits, Fruit.FruitNameComparator);
        
        int i=0;
        for(Fruit f : fruits){
            System.out.println("fruits " + ++i + " : " + f.getFruitName() + " Quantity : " + f.getQuantity());
        }
    }

}


/*
 * COPYRIGHT. HSBC HOLDINGS PLC 2017. ALL RIGHTS RESERVED.
 *
 * This software is only to be used for the purpose for which it has been
 * provided. No part of it is to be reproduced, disassembled, transmitted,
 * stored in a retrieval system nor translated in any human or computer
 * language in any way or for any other purposes whatsoever without the
 * prior written consent of HSBC Holdings plc.
 */
package morganStanley;

/**
 * <p><b>
 * TODO : Insert description of the class's responsibility/role.
 * </b></p>
 */
public class Employee {

    String name;
    Integer id;
    Employee manager;

    public Employee(String name, Integer id, Employee manager) {
        super();
        this.name = name;
        this.id = id;
        this.manager = manager;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public Employee getManager() {
        return manager;
    }

    public void setManager(Employee manager) {
        this.manager = manager;
    }

}

/*
 * COPYRIGHT. HSBC HOLDINGS PLC 2017. ALL RIGHTS RESERVED.
 *
 * This software is only to be used for the purpose for which it has been
 * provided. No part of it is to be reproduced, disassembled, transmitted,
 * stored in a retrieval system nor translated in any human or computer
 * language in any way or for any other purposes whatsoever without the
 * prior written consent of HSBC Holdings plc.
 */
package morganStanley;

import java.util.ArrayList;
import java.util.Scanner;

/**
 * Write a Program in Java, You have an Employee class | 
class Employee{ 
String name; 
Integer id, 
Employee manager 
} 
Each employee has a manager and the manager of CEO is null. Find all direct and indirect reportees of a manager. 
Eg. Say Employee e1 reports to CEO, 
e2 and e3 reports to e1, 
e4 and e5 reports to e2, 
e6 reports to e3. 
Then by giving e1 as input, output should be e2, e3, e4, e5 and e6.
 */
public class Employee_Util {

    public static void main(String[] args) {

        Employee ceo = new Employee("CEO", 1, null);
        Employee e1 = new Employee("emp1", 1, ceo);
        Employee e2 = new Employee("emp2", 1, e1);
        Employee e3 = new Employee("emp3", 1, e1);
        Employee e4 = new Employee("emp4", 1, e2);
        Employee e5 = new Employee("emp5", 1, e2);
        Employee e6 = new Employee("emp6", 1, e3);

        ArrayList<Employee> al = new ArrayList<>();
        al.add(ceo);
        al.add(e1);
        al.add(e2);
        al.add(e3);
        al.add(e4);
        al.add(e5);
        al.add(e6);

        System.out.println("enter the manager");
        Scanner s = new Scanner(System.in);
        String name = s.nextLine();
        int count = 0;
        for (Employee i : al) {
            if (i.getName().equalsIgnoreCase(name)) {
                count++;
            }
        }
        if (count > 0)
            getReportees(name, al);
        else
            System.out.println("Invalid Input!! ");
    }

    private static void getReportees(String name, ArrayList<Employee> al) {

        for (Employee e : al) {

            if (e.getName().equalsIgnoreCase("ceo"))
                ;

            else if (e.getManager().getName().equalsIgnoreCase(name)) {
                System.out.println(e.getName());
                getReportees(e.getName(), al);
            }

        }

    }

}

public class ArmstrongNum {

    public int digitCount(final int num) {
        int count = 0;
        int i = num;
        while (i % 10 != 0) {
            count++;
            i = i / 10;
        }
        return count;
    }

    public long multiplier(final int num, final int power) {
        int i = num;
        long sum = 0;
        while (i % 10 != 0) {
            sum = sum + (long) Math.pow((i % 10), power);
            i = i / 10;
        }
        return sum;
    }

    public boolean isArmstrong(final int num) {
        int power = digitCount(num);
        // System.out.println("number of digits in number is : " + power);
        long sum = multiplier(num, power);
        // System.out.println("sum of digits raised power " + power + " is : "
        // + sum);
        if (num == sum) {
            System.out.println("Number is an armstrong number " + num + " with sum " + sum + " power used " + power);
        } /*
         * else { System.out.println("Not an armstrong number"); }
         */
        return true;
    }

    public void printArmstrongs(final int num) {
        for (int i = 0; i <= num; i++) {
            isArmstrong(i);
        }
    }

    public static void main(final String[] args) {
        ArmstrongNum armNum = new ArmstrongNum();
        // armNum.isArmstrong(371);
        armNum.printArmstrongs(9999);
    }
}

public class BatchLogic {

    public static void main(String[] args) {
        int listSize = 108976;
        int defaultBatchSize = 100;
        int loopCount = listSize/defaultBatchSize;//1089
        int batchValueListSize = (listSize%defaultBatchSize); // 76
        //int loopCount =0;
        /*if (batchValueListSize!=0){
            loopCount=multiples+1;
        } else {
            loopCount=multiples;
        }*/
        System.out.println(loopCount);
        System.out.println(batchValueListSize);
        int fromIndex=0;
        int toIndex = defaultBatchSize;
        int i=1;
        while(i<=loopCount){
            System.out.println("Loop Count for loop : " + i + " greater than 1 ; fromIndex : " + fromIndex + " toIndex : " + toIndex);
            fromIndex=i*defaultBatchSize+1;
            toIndex = toIndex+defaultBatchSize;
            i++;
        } 
        if(batchValueListSize!=0){
            toIndex = listSize;
            System.out.println("Loop Count for loop : " + i + " greater than 1 ; fromIndex : " + fromIndex + " toIndex : " + toIndex);
        }
        
        

    }

}

public class CiEquiArray {
    public int solution(int[][] A){
        int rows = A.length;
        int cols = A[0].length;
        int row_sum[]= new int[rows];
        int col_sum=0;
        int total=0;
        for(int i=0;i<rows;i++){
            for(int j=0;j<cols;j++){
                row_sum[i] = row_sum[i]+A[i][j];
            }
        }
        
        for(int i=0;i<rows;i++){
            for(int j=0;j<cols;j++){
                row_sum[i] = row_sum[i]+A[i][j];
            }
        }
        return 0;
    }
}

public class ciSolution {

    int solution(int[]A, int X){
        int N=A.length;
        if(N==0){
            return -1;
        }
        int l=0;
        int r = N-1;
        while(l<r){
            int m = (l+r)/2;
            if(A[m]>X){
                r=m-1;
            } else{
                l=m;
            }
        }
        if(A[l]==X){
            return l;
        }
        return -1;
    }
    public static void main(String[] args) {
        ciSolution s = new ciSolution();
        int[] A={1,2,5,9,9};
        int X =5;
        System.out.println(s.solution(A, X));

    }

}
