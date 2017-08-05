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


public class Conversion1 {

    public static void main(String[] args) {
        Integer iBig = new Integer(11);
        int i = iBig.intValue();
        System.out.println(iBig);
        System.out.println(i);
        String s = iBig.toString();
        System.out.println(s);
        
        String s1 = "20";
        int i1 = Integer.parseInt(s1);
        System.out.println(i1);
        
        //ArrayList to array
        ArrayList<String> aList = new ArrayList<String>();
        aList.add("test");
        aList.add("west");
        aList.add("rest");
        
        //list to array
        Object [] sArray= aList.toArray();
                
        //iterator
        Iterator it = aList.iterator();
        while (it.hasNext()) {
            Object object = (Object) it.next();
            System.out.println(object.toString());
        }
        
        //array to List
        Integer[] values = { 1, 3, 7 }; 
        List<Integer> list = Arrays.asList(values); 
        
        //array to set
        Set<Integer> mySet = new HashSet<Integer>(Arrays.asList(values)); 
        
        //list to set
        
        
    }
}


public class DateParser {

    public static void main(String[] args) {
       //Fri Jul 07 12:31:00 IST 2017
        //Fri Jul 07 12:31:00 IST 2017
        
        SimpleDateFormat formatter = new SimpleDateFormat("EEE MMM dd HH:mm:ss Z yyyy");
        SimpleDateFormat formatter2 = new SimpleDateFormat("YYYY-MM-dd HH:mm:ss");
        String dateInString = "Fri Jul 07 12:31:00 IST 2017";
        
        try {
            Date date = formatter.parse(dateInString);
            Date date2 = formatter2.parse(formatter2.format(date));
            Date date3 = new SimpleDateFormat("EEE MMM dd HH:mm:ss Z yyyy").parse(dateInString);
            Date d=new Date();
            SimpleDateFormat formatter3 = new SimpleDateFormat("yyyyMMddHHmmss");
            System.out.println(formatter3.format(d));
            
            //System.out.println(date);
            //System.out.println(formatter.format(date));
            //System.out.println(date2);
            System.out.println(date3);
            //System.out.println(getFormattedDateForFileWrite(date));
            System.out.println(getFormattedDateForFileWrite(date3));
        } catch (ParseException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
    }

    public static String getFormattedDateForFileWrite(Date date){
        String dateStr = "";
        if(date != null) {
            SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss");
            dateStr = format.format(date);
        }
        return dateStr;
    } 
}


public class DeleteOldFiles {
     public static void main(String[] args) throws ParseException {
        Date thresholdDate = getThreshold();
        File file = new File("");
        if (file.isDirectory()) {
            System.out.println("File is a directory  ");
            Iterator<File> filesToDelete = FileUtils.iterateFiles(file, new AgeFileFilter(thresholdDate), null);
            while (filesToDelete.hasNext()) {
                File aFile = filesToDelete.next();
                System.out.println("Deleting fileeeeeeeeeeeeeeeee : " + aFile);
                aFile.delete();
            }
        } else {
            System.out.println("File is not a directory  ");
        }
    }

    public static String getFormattedDateForFileWrite(Date date){
        String dateStr = "";
        if(date != null) {
            SimpleDateFormat format = new SimpleDateFormat("ddMMyyyy");
            dateStr = format.format(date);
        }
        return dateStr;
    } 
    
    public static Date getThreshold() throws ParseException{
        String input = getFormattedDateForFileWrite(new Date());
        System.out.println("Current Date : " + input);
        SimpleDateFormat dateFormat = new SimpleDateFormat("ddMMyyyy");
        Date myDate = dateFormat.parse(input);
      
        Calendar cal1 = Calendar.getInstance();
        cal1.setTime(myDate);
        cal1.add(Calendar.DAY_OF_MONTH, -7);
        Date previousDate = cal1.getTime();
        System.out.println("previousDate : " + previousDate);
        return previousDate;
    }
}


public class FileRename {


    public static void main(String[] args) {
        String sourceDirectory = "";
        
        String fileReadySuffix = "ready";
        String fileReadingSuffix = "reading";
        String fileNamePrefix = "access_log_";

        File srcFileDir = new File(sourceDirectory);
        File[] srcFiles = srcFileDir.listFiles();

        for (File file : srcFiles) {
            if (file.getName().contains(fileReadySuffix)) {
                String fileResource = file.getName();
                if (fileResource.contains(fileNamePrefix) == true) {
                    long lastModified = file.lastModified();
                    Date lastModifiedDate = new Date(lastModified);

                    String dateTimeStr = formatDate(lastModifiedDate);
                    File newFile = new File(sourceDirectory+fileNamePrefix + dateTimeStr + "." + fileReadingSuffix);
                    System.out.println("file Name" + file);
                    System.out.println("newFile Name" + newFile);
                    file.renameTo(newFile);
                    // System.out.println("FileResource set in context inside PrerequisiteCheckTasklet : "
                    // + file);
                    System.out.println(file);

                }
            }
        }


    }

    private static String formatDate(final Date date) {
        SimpleDateFormat format = new SimpleDateFormat("yyyyMMddHHmmss");

        return (format.format(date) + "");
    }
}


/**
 * <p>
 * <b> FizzBuzz problem - Write a Java program that prints the numbers from 1
 * to 50. But for multiples of three print "Fizz" instead of the number and for
 * the multiples of five print "Buzz". For numbers which are multiples of both
 * three and five print "FizzBuzz" Multiples of 5 - last digit is 0 or 5
 * Muliples of 3 - sum of digits is divisible by 3 </b>
 * </p>
 */
public class FizzBuzzProblem {

    public void fizzBuzz(final int num) {
        // int sum = digitSum(num);
        // System.out.println("sum of digits is : " + sum);
        if (num % 3 == 0 && (num % 10 == 5 || num % 10 == 0)) {
            System.out.println(num + " FizzBuzz");
        } else if (num % 3 == 0) {
            System.out.println(num + " Fizz");
        } else if (num % 10 == 5 || num % 10 == 0) {
            System.out.println(num + " Buzz");
        }

    }

    public int digitSum(int num) {
        int sum = 0;
        while (num % 10 != 0) {
            sum = sum + num % 10;
            num = num / 10;
        }
        return sum;
    }

    public static void main(final String[] args) {
        FizzBuzzProblem fb = new FizzBuzzProblem();
        for (int i = 1; i <= 50; i++) {
            fb.fizzBuzz(i);
        }
    }
}


/**
 * <p>
 * <b> A palindromic number or numeral palindrome is a number that remains the
 * same when its digits are reversed. Like 16461, for example, it is
 * "symmetrical" </b>
 * </p>
 */
public class Palindrome {

    public long reverseNum(int num) {
        long rev = 0;

        while (num % 10 != 0) {
            rev = rev * 10 + num % 10;
            num = num / 10;
        }

        return rev;
    }

    public void isPalindromeNum(final int num) {
        long rev = reverseNum(num);
        System.out.println("Reverse of a number " + num + " is : " + rev);
        if (rev == num) {
            System.out.println("Is a Palindrome");
        } else {
            System.out.println("Not a Palindrome");
        }
    }

    /*
     * public String reverseStr(final String str) { int length = str.length();
     * System.out.println("length : " + length); char temp[] = new
     * char[length]; for (int i = 0; i < length; i++) { temp[i] =
     * str.charAt(length - 1 - i); } return new String(temp); }
     */

    public String reverseStr(final String str) {
        String rev = "";
        int length = str.length();
        for (int i = 0; i < length; i++) {
            rev = rev + str.charAt(length - 1 - i);
        }
        return rev;
    }

    public void isPalindromeStr(final String str) {
        String rev = reverseStr(str);
        System.out.println("Reverse of a string " + str + " is : " + rev);
        if (str.equalsIgnoreCase(rev)) {
            System.out.println("String is a Palindrome");
        } else {
            System.out.println("String is not a Palindrome");
        }
    }

    public static void main(final String[] args) {
        Palindrome p = new Palindrome();
        p.isPalindromeNum(16461);
        p.isPalindromeNum(1234);
        p.isPalindromeStr("dad");
        p.isPalindromeStr("radar");
    }
}


/**
 * <p>
 * <b> A prime number is a number which is divisible by 1 and itself. Numbers
 * like 2,3,5,7,11 are prime numbers </b>
 * </p>
 */
public class primeNumber {

    // checks given number is prime or non-prime
    public void checkPrime(final int num) {
        int count = 0;
        for (int i = 1; i <= num; i++) {
            if (num % i == 0) {
                count++;
            }
        }
        if (count == 2) {
            System.out.println("Number : " + num + " is a prime number");
        } else {
            System.out.println("Number : " + num + " is not a prime number");
        }
    }

    // Lists all prime numbers less than given number
    public void listPrime(final int num) {
        for (int i = 1; i <= num; i++) {
            int count = 0;
            for (int j = 1; j < i; j++) {
                if (i % j == 0) {
                    count++;
                }
            }
            if (count == 1) {
                System.out.print(i + ",");
            }
        }
    }

    // sum of all prime numbers within given number
    public long sumPrime(final int num) {
        long sum = 0;
        for (int i = 1; i <= num; i++) {
            int count = 0;
            for (int j = 1; j < i; j++) {
                if (i % j == 0) {
                    count++;
                }
            }
            if (count == 1) {
                sum = sum + i;
            }
        }
        return sum;
    }

    public long sumThousand() {
        long sum = 0;
        int count = 0, num = 2;
        while (count < 1000) {
            if (isPrime(num)) {
                sum = sum + num;
                count++;
            }
            num++;
        }
        return sum;
    }

    /*
     * public boolean isPrime(final int num) { int count = 0; for (int i = 1; i
     * <= num; i++) { if (num % i == 0) { count++; } } if (count == 2) { return
     * true; } else { return false; } }
     */

    public boolean isPrime(final int num) {
        for (int i = 2; i <= num / 2; i++) {
            if (num % i == 0) {
                return false;
            }
        }
        return true;
    }

    public static void main(final String[] args) {
        Scanner scan = new Scanner(System.in);
        System.out.println("Enter a number to check : ");
        int num = Integer.parseInt(scan.nextLine());
        primeNumber pN = new primeNumber();
        pN.checkPrime(num);
        System.out.println();
        pN.listPrime(num);
        System.out.println();
        System.out.println("Sum of prime numbers : " + pN.sumPrime(num));
        System.out.println("Sum of first 1000 prime numbers " + pN.sumThousand());
        scan.close();
    }

}


public class QueryStringParser {


    public static void main(String[] args) {
        Map<String,String> queryParameters = Splitter.on("&").withKeyValueSeparator("=").split(queryString);
        Set<String> keys = queryParameters.keySet();
        for(String key : keys){
            System.out.println("name "+ key + " value "+ queryParameters.get(key));
        }
    }

}
public class Swap {

    public void Numwith3var(int num1, int num2) {
        int temp = 0;
        temp = num1;
        num1 = num2;
        num2 = temp;
        System.out.println("Swapped numbers are : " + num1 + " " + num2);
    }

    public void Numwithout3var(int num1, int num2) {
        num1 = num1 + num2;
        num2 = num1 - num2;
        num1 = num1 - num2;
        System.out.println("Swapped numbers are : " + num1 + " " + num2);
    }

    public void strWith3var(String str1, String str2) {
        String temp = str1;
        str1 = str2;
        str2 = temp;
        System.out.println("Swapped strings are : " + str1 + " " + str2);
    }

    public void strWithout3var(String str1, String str2) {
        str1 = str1.concat(str2);
        str2 = str1.replaceFirst(str2, "");
        str1 = str1.replace(str2, "");
        System.out.println("Swapped strings are : " + str1 + " " + str2);
    }

    public static void main(final String[] args) {

        Swap s = new Swap();
        s.Numwith3var(3, 5);
        s.Numwithout3var(5, 7);
        s.strWith3var("abc", "pqr");
        s.strWithout3var("pqr", "xyz");
    }
}


public static void main(String[] args) {
    
      try{
          throw new Exc1();
      }catch(Exc0 e0){
          System.out.println("Exc0 caught");
      }catch(Exception e){
          System.out.println("Exception caught");
      }
}  
    
}

class Exc0 extends Exception{}
class Exc1 extends Exc0{}