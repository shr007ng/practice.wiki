1 Fibonacci with recurssion
public class Solution1 {

    static int sum = 0, num1 = 0, num2 =1;
    public static void main(String[] args) {
        /* Enter your code here. Read input from STDIN. Print output to STDOUT. Your class should be named Solution. */
        Solution1 s = new Solution1();
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.print("Enter number to find fibonacci : ");
        try {
            int num = Integer.parseInt(br.readLine());
            int result = s.calFibonacciWithoutRecursion(num);
            System.out.println(result);
            br.close();
        } catch (IOException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
        
    }
    
    public int calFibonacciWithoutRecursion(final int num) {
        // take 2 numbers num1=0 and num2=1, add them sum=1. Now assing
        // num2=num1 and num1=sum add again sum=2, assign and sum again
        int n1 = 0, n2 = 1;
        if(num==1){
            sum = n1 + n2;
        }
        for (int i = 2; i < num + 1; i++) {
            sum = n1 + n2;
            n1 = n2;
            n2 = sum;
        }
        return sum;
    }
}


package hackerRank;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

/*
 * COPYRIGHT. HSBC HOLDINGS PLC 2017. ALL RIGHTS RESERVED.
 *
 * This software is only to be used for the purpose for which it has been
 * provided. No part of it is to be reproduced, disassembled, transmitted,
 * stored in a retrieval system nor translated in any human or computer
 * language in any way or for any other purposes whatsoever without the
 * prior written consent of HSBC Holdings plc.
 */

/**
 * <p><b>
 * TODO : Insert description of the class's responsibility/role.
 * </b></p>
 */
public class Solution2 {

    static int sum = 0, num1 = 0, num2 =1;
    public static void main(String[] args) {
        /* Enter your code here. Read input from STDIN. Print output to STDOUT. Your class should be named Solution. */
        Solution2 s = new Solution2();
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.print("Enter number to find fibonacci : ");
        try {
            int num = Integer.parseInt(br.readLine());
            int result = s.calFibonacciWithoutRecursion(num);
            System.out.println(result);
            int result2 = s.calFibonacciWithRecursion(num);
            System.out.println(result2);
            br.close();
        } catch (IOException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
        
    }
    
    public int calFibonacciWithoutRecursion(final int num) {
        // take 2 numbers num1=0 and num2=1, add them sum=1. Now assing
        // num2=num1 and num1=sum add again sum=2, assign and sum again
        int n1 = 0, n2 = 1;
        if(num==1){
            sum = n1 + n2;
        }
        for (int i = 2; i < num + 1; i++) {
            sum = n1 + n2;
            n1 = n2;
            n2 = sum;
        }
        return sum;
    }
    
    public int calFibonacciWithRecursion(final int num) {
        if (num == 1) {
            sum = num1 + num2;
        } else if (num>=2){
            sum = num1 + num2;
            num1 = num2;
            num2 = sum;
            if(num!=2)
            calFibonacciWithRecursion(num - 1);
        }
        return sum;
    }
}

public class Solution3 {

    static int sum = 0, num1 = 0, num2 =1;
    public void numberOfFibonacci(final int num) {
        if(num==1){
            System.out.println(1);
        }
        for (int i = 2; i < num + 1; ) {
            sum = num1 + num2;
            num1 = num2;
            num2 = sum;
            if(sum!=num){
                i++;
            } else {
                System.out.println(i);
            }
        }
        
        
    }
    
    public static void main(String[] args) {
        /* Enter your code here. Read input from STDIN. Print output to STDOUT. Your class should be named Solution. */
        Solution3 s = new Solution3();
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.print("Enter fibonacci to find number : ");
        try {
            int num = Integer.parseInt(br.readLine());
            s.numberOfFibonacci(num);
            br.close();
        } catch (IOException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
        
    }
    
    
}

Sol 4 : 
/**
 * <p><b>
 * fibonacci returns
 * given many numbers n, print the nth value of the Fibonacci sequence for each of them, in order, on their own line.
 * </b></p>
 */
public class Solution4 {

        static int sum = 0, num1 = 0, num2 =1;
        static List<Integer> temp = new ArrayList<Integer>();
        public static void main(String[] args) {
            Solution4 s = new Solution4();
            BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
            
            /*try {
                int[] numbers = new int[5];
                
                for(int i=0; i< 5; i++){
                    numbers[i] = Integer.parseInt(br.readLine());
                    //call fibonacci method for ith number
                    sum=0; num1=0;num2=1;
                    temp[i]=s.calFibonacciWithRecursion(numbers[i]);
                    
                }
                br.close();
            } catch (IOException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }*/
            
            Scanner sc = new Scanner(System.in);
            Pattern delimiters = Pattern.compile(System.getProperty("line.separator")+"|\\s");
            sc.useDelimiter(delimiters);
            String str=sc.toString();
            
            while(sc.hasNextInt()){
                int i = sc.nextInt();
                sum=0; num1=0;num2=1;
                temp.add(s.calFibonacciWithRecursion(i));
                i++;
            }
            for(int i : temp){
                System.out.println(i);
            }
        }
        
        public int calFibonacciWithoutRecursion(final int num) {
            // take 2 numbers num1=0 and num2=1, add them sum=1. Now assing
            // num2=num1 and num1=sum add again sum=2, assign and sum again
            int n1 = 0, n2 = 1;
            if(num==1){
                sum = n1 + n2;
            }
            for (int i = 2; i < num + 1; i++) {
                sum = n1 + n2;
                n1 = n2;
                n2 = sum;
            }
            return sum;
        }
        
        public int calFibonacciWithRecursion(final int num) {
            if(num==0){
                sum=0;
            } else if (num == 1) {
                sum = num1 + num2;
            } else if (num>=2){
                sum = num1 + num2;
                num1 = num2;
                num2 = sum;
                if(num!=2)
                calFibonacciWithRecursion(num - 1);
            }
            return sum;
        }
}

Solution 5:
public class Solution5 {
    
    public static void main(String[] args) {
        LinkedList<Integer> ls = new LinkedList<Integer>();
        //Solution5 s5 = new Solution5();
        Scanner sc = new Scanner(System.in);
        Pattern delimiter = Pattern.compile(System.getProperty("line.separator")+"|\\s");
        sc.useDelimiter(delimiter);
        while(sc.hasNextInt()){
           int i = sc.nextInt();
           ls.add(i);
        }
        int m_indx = ls.get(0);
        System.out.println("0th index : "+m_indx);
        ls.remove(0);
        System.out.println(ls.size());
        if(m_indx>ls.size()){
            System.out.println("NIL");
        }
        System.out.println(ls.get((ls.size()-m_indx)));

   }
public void find_mth_to_last(int index, String[] list){
        for(int i=list.length; i>=0; i--){
            if(i==index){
                System.out.println(list[i]);
            }
        }
    }
}

Solution 6

public class StringLexicography {
  
    public static String getSmallestAndLargest(String s, int k) {
        String smallest = "";
        String largest = "";
        //String strArr[];
        smallest = s.substring(0,k);
        largest = s.substring(0,k);
        for(int i=1; i<s.length()+1-k;i++){
            String str=s.substring(i,i+k);
            if(str.compareTo(smallest)<=0){
                smallest = str;
            } 
            if(str.compareTo(largest)>0){
                largest = str;
            }
        }
        // Complete the function
        // 'smallest' must be the lexicographically smallest substring of length 'k'
        // 'largest' must be the lexicographically largest substring of length 'k'
        
        return smallest + "\n" + largest;
    }

    public static void main(String[] args) {
        Scanner scan = new Scanner(System.in);
        String s = scan.next();
        int k = scan.nextInt();
        scan.close();
      
        System.out.println(getSmallestAndLargest(s, k));
    }
}

Solution 6:
package practiceSorting;

public class BubbleSort {

    public static void main(String[] args) {
        int[] toSort={2,6,9,11,4};
        for(int i=(toSort.length-1);i>=0;i--){
            //System.out.println("Inside first for loop");
            for(int j=1;j<=i;j++){
                //System.out.println("Inside second for loop");
                if(toSort[j]<toSort[j-1]){
                    toSort[j]=(toSort[j]+toSort[j-1]);
                    toSort[j-1]=toSort[j]-toSort[j-1];
                    toSort[j]=toSort[j]-toSort[j-1];
                }
            }
        }
        for(int i=0;i<toSort.length;i++){
            System.out.print(toSort[i]+" ");
        }

    }

}

Solution 7:
package practiceSorting;

public class InsertionSort {

    public static void main(String[] args) {
        int[] a={2,6,9,11,4,-2};
        int temp;
        for(int i=1;i<a.length;i++){
            for(int j=i;j>0;j--){
                if(a[j]<a[j-1]){
                    temp=a[j];
                    a[j]=a[j-1];
                    a[j-1]=temp;
                }
            }
        }
        
        for(int i=0;i<a.length;i++){
            System.out.print(a[i]+" ");
        }
    }

}

Solution 8:
package practiceSorting;

public class SelectionSort {

    public static void main(String[] args) {
        int[] toSort={2,6,9,11,4,-2};
        int index;
        int temp;
        for(int i=0;i<toSort.length;i++){
            index=i;
            for(int j=i+1;j<toSort.length;j++){
                if(toSort[j]<toSort[index]){
                    index=j;
                }
            }
            temp=toSort[i];
            toSort[i]=toSort[index];
            toSort[index]=temp;
        }
        
        for(int i=0;i<toSort.length;i++){
            System.out.print(toSort[i]+" ");
        }

    }

}

Solution 8:
public class Find2MaxValueArray{
    public static void main(String[] args){
        int[] arr = {8,5,1,6,2,6,2};
        int max = Integer.MIN_VALUE;
        int max2 = Integer.MIN_VALUE;
        for(int i=0;i<arr.length;i++){
            if(max<arr[i]){
                max2=max;
                max=arr[i];
            } else if(arr[i]>max2){
                max2=arr[i];
            }
        }
        System.out.println(max);
        System.out.println(max2);
    }
}

Solution 9:
public class FindMaxValueArray{
    public static void main(String[] args){
        int[] arr = {8,5,1,6,2,6,2};
        int max = arr[0];
        for(int i=1;i<arr.length;i++){
            if(max<arr[i]){
                max=arr[i];
            }
        }
        System.out.println(max);
    }
}

Solution 10:
public class OptimizeFindMaxValueArray {

    public static void main(String[] args) {
        int[] arr = {8,5,1,6,2,6,2};
        //TreeSet ts=;
        Arrays.sort(arr);
        for(int i=0;i<arr.length;i++){
            System.out.print(arr[i] + " ");
        }
        System.out.println();
        System.out.println(arr[arr.length-2]);

    }

}

Solution 11:
public class PehlaOddEven {

    public static void main(String[] args) {
        Object multex = new Object();
        EvenPrinter evenPrint = new EvenPrinter(multex);
        OddPrinter oddPrint = new OddPrinter(multex);
        
        Thread t_odd = new Thread(oddPrint, "Odd value thread");
        Thread t_even = new Thread(evenPrint, "Even value thread");
        
        t_odd.start();
        t_even.start();

    }

}

class EvenPrinter implements Runnable {
    private int num=2;
    private final Object multex;        
    
    public EvenPrinter(Object object) {
        multex=object;
    }
    
    @Override
    public void run(){
        while(num<20){
            synchronized (multex) {
                System.out.println("Even : "+num);
                num=num+2;
                multex.notify();
                try{
                    multex.wait(100);
                }catch(InterruptedException e){
                    e.printStackTrace();
                }
            }
        }
        
    }
}

class OddPrinter implements Runnable{
    private int num=1;
    private final Object multex;
    
    public OddPrinter(Object object){
        multex=object;
    }
    
    public void run(){
        while(num<20){
            synchronized (multex) {
                System.out.println("Odd : "+num);
                num=num+2;
                multex.notify();
                try{
                    multex.wait();
                }catch(InterruptedException e){
                    e.printStackTrace();
                }
            }
            
        }
    }
}

Solution 11:
public class DusraOddEvenLogic {

    public static void main(String[] args) {
        Printer print=new Printer();
        OddEvenPrinter oThread = new OddEvenPrinter(print, 10, false);
        OddEvenPrinter eThread = new OddEvenPrinter(print, 10, true);
        oThread.start();
        eThread.start();
    }

}

class OddEvenPrinter extends Thread{
    private final int max;
    private final Printer print;
    private final boolean isEven;
    
    public OddEvenPrinter(Printer print,int max,boolean isEven){
        this.print=print;
        this.max=max;
        this.isEven=isEven;
    }
    
    public void run(){
        int num=isEven==true?2:1;
        while(num<max){
            if(isEven){
                print.printEven(num);
            } else {
                print.printOdd(num);
            }
            num=num+2;
        }
    }
    
    
    
}

class Printer{
    boolean isOdd=false;
    synchronized void printEven(int num){
        if(isOdd==false){
            try{
                wait();
            }catch(InterruptedException e){
                e.printStackTrace();
            }
        }
        System.out.println("Even : "+num);
        isOdd=false;
        notify();
    }
    
    synchronized void printOdd(int num){
        if(isOdd==true){
            try{
                wait();
            }catch(InterruptedException e){
                e.printStackTrace();
            }
        }
        System.out.println("Odd : "+num);
        isOdd=true;
        notify();
    }
}

Solution 12:
three thread sequence - using atomicInt

Solution 13:
public String getBase64Encoding(String fileName){

        String base64format = null;
        File file = new File("C:\\automation\\upload\\"+fileName);
        byte[] encoded = new byte[0];
        try {
            encoded = Base64.encodeBase64(FileUtils.readFileToByteArray(file));
        } catch (IOException e) {
            e.printStackTrace();
        }
        base64format = new String(encoded, StandardCharsets.US_ASCII);

        return base64format;
    }