/**
 * <p><b>
 * http://javaconceptoftheday.com/java-interview-programs-on-strings/
 * a java program to find the duplicate words and their number of occurrences in a string?
 * 
 * Strategy :
 * 1 Split sentence using space as splitter.
 * 2 take one splitted string at a time and compare with rest string..
 * 3 if match found for any string update its counter and print final 
 *  counter along with word
 * </b></p>
 */
public class StringEx1 {

    static void duplicateWords(String str){
        //split the sentence into words array
        String[] words = str.split(" ");
        
        //Store words as key in hashmap and counter as value
        HashMap<String, Integer> wordlist = new HashMap<String, Integer>();
        
        for(String word : words){
            if(wordlist.containsKey(word.toLowerCase())){
                //increase count
                wordlist.put(word.toLowerCase(), (wordlist.get(word.toLowerCase())+1));
                
            } else {
                //insert key and initial count i.e 1
                wordlist.put(word.toLowerCase(), 1);
            }
            
        }
        
        Set<String> wordSet = wordlist.keySet();
        
        for(String word : wordSet){
            if(wordlist.get(word) > 1){
                System.out.println(word + " : " + wordlist.get(word));
            }
        }
    }
    
    public static void main(String[] args) {
        // TODO Auto-generated method stub
        duplicateWords("Bread butter and bread");
        duplicateWords("Java is java again java");
        duplicateWords("Super Man Bat Man Spider Man");
    }

}

/**
 * <p><b>
 * a java program to count the number of words in a string?
 * </b></p>
 */
public class StringEx2 {

    
    public static void main(String[] args) {
        System.out.println("Enter the string : ");
        Scanner sc = new Scanner(System.in);

        String s = sc.nextLine();
        String[] words = s.split(" ");
        System.out.println("Number of words in the string : " + words.length);
    }

}

/*
 *  a java program to count the total number of occurrences of a given character in a string
 *  without using any loop
 *  Example: hippopotamus  -- count of p
 *  
 */
public class StringEx3 {

    public static void main(String[] args) {
        // TODO Auto-generated method stub
        String s = "hippopotamus";
        int count = s.length() - s.replace("p", "").length();
        System.out.println("Number of occurences of p in " + s + " : " + count);
            
    }

}

/**
 * <p><b>
 * A java program to reverse a string?
 * </b></p>
 */
public class StringEx4 {

    // recursive method
    static String recursiveMethod(String str) {
        
        if(null == str || str.length() <= 1) {
            return str;
        }
        
        return recursiveMethod(str.substring(1)) + str.charAt(0);
    }
    public static void main(String[] args) {
        // TODO Auto-generated method stub
        //iterative method
        /*System.out.println("Enter a string for reversal : ");
        Scanner sc = new Scanner(System.in);
        String str = sc.nextLine();
        String rev = "";
        int length = str.length();
        System.out.println(length);
        for (int i=0; i<length; i++){
            rev = rev + str.charAt(length-1-i);
        }
        System.out.println("Reversed string : " + rev);*/
        
        System.out.println(recursiveMethod("tomato"));
    }

}

/*
 * a java program to count the number of occurrences of each character in a string
 * 
 * */
public class StringEx5 {

    public static void main(String[] args) {
        // TODO Auto-generated method stub

        //Using Hashmap
        String s = "javaisjava";
        char[] cArray = s.toCharArray();
         
        HashMap<Character, Integer> hmap = new HashMap<Character, Integer>();
        for(char c : cArray){
            if(hmap.containsKey(c)){
                hmap.put(c, (hmap.get(c)+1));
            } else {
                hmap.put(c, 1);
            }
        }
        
        Set<Character> st = hmap.keySet();
        for(char c : st) {
            if(hmap.get(c)>1){
                System.out.println(c +" : "+hmap.get(c));
            }
        }
        
    }

}

/**
 * <p><b>
 * TODO : Insert description of the class's responsibility/role.
 * </b></p>
 */
public class StringEx10 {

    /**
     * <p><b>
     * TODO : Insert description of the method's responsibility/role.
     * </b></p>
     *
     * @param args
     */
    public static void main(String[] args) {
        String path = "flag=HSBCHMAP_1_0&sId=787415531487&what=click_square&lhs=Livestock&rhs=Livestock&f=~&v=414195387";
        String[] pathFields = path.split("&");
        for(int i=0;i<pathFields.length;i++){
            StringTokenizer stringTokenizer = new StringTokenizer(pathFields[i],"=");
            String[] tokens = new String[stringTokenizer.countTokens()];
            for(int j=0;j<tokens.length;j++){
                System.out.print(stringTokenizer.nextToken() + " ");
            }
            System.out.println();
        }
        
    }

}

/*
 * a java program to count the number of occurrences of each character in a string
 * 
 * */
public class StringEx5 {

    public static void main(String[] args) {
        // TODO Auto-generated method stub

        //Using Hashmap
        String s = "javaisjava";
        char[] cArray = s.toCharArray();
         
        HashMap<Character, Integer> hmap = new HashMap<Character, Integer>();
        for(char c : cArray){
            if(hmap.containsKey(c)){
                hmap.put(c, (hmap.get(c)+1));
            } else {
                hmap.put(c, 1);
            }
        }
        
        Set<Character> st = hmap.keySet();
        for(char c : st) {
            if(hmap.get(c)>1){
                System.out.println(c +" : "+hmap.get(c));
            }
        }
        
    }

}

public class StringEx6 {

    /*
     * a java program to remove all white spaces from a string?
     * 
     */
    public static void main(String[] args) {
        // using replaceAll method
        String s = "      Java is java    mar java    ";
        System.out.println(s.replaceAll(" ", ""));
        //Without replaceAll
        char c[] = s.toCharArray();
        StringBuilder sb = new StringBuilder();
        for(int i=0; i<s.length();i++){
            if((c[i]!=' ' && c[i]!='\t')){
                sb.append(c[i]);
            }
        }
        System.out.println(sb);
    }

}

/**
 * <p><b>
 * a java program to find duplicate characters in a string
 * store string in char array..start loop..store ith value in temp variable compare temp variable 
 * with array and increase count 
 * </b></p>
 */
public class StringEx7 {

    public static void main(String[] args) {
        // TODO Auto-generated method stub
        String str = "Zeei JZZJJcava x xkvr k";
        str= str.replaceAll(" ", "");

        for (int i = 0; i<str.length(); ){
            int count=1;
            char temp=str.charAt(i);
            for(int j = i+1; j<str.length(); j++){
                
                if(temp==str.charAt(j)){
                    count++;
                    //str = str.replaceAll(temp+"", "");
                }
            }
            
            if(count>1){
                System.out.println(temp +" : "+ count);
                str = str.replaceAll(temp+"", "");
            } else {
                i++;
            }
        }
        
    }

}

/**
 * <p><b>
 * Write a java program to check whether one string is a rotation of another
 * Example : If “JavaJ2eeStrutsHibernate” is a string then below are some rotated versions of this string.
 * “StrutsHibernateJavaJ2ee”, “J2eeStrutsHibernateJava”, “HibernateJavaJ2eeStruts”.
 * Solution : Check if s1 and s2 are of same length..if not rotation not exists
 * else create s3 = s1+s1;
 * check if s3 contains s2 if yes..string is a rotation else not
 * </b></p>
 */
public class StringEx8 {

    public static void main(String[] args) {
        String s1 = "JavaJ2eeStrutsHibernate";
        String s2 = "StrutsHibernateJavaJ2Ee";
        
        if(s1.length()==s2.length()){
            String s3 = s1 + s1;
            s3=s3.toLowerCase();
            if(s3.contains(s2.toLowerCase())){
                System.out.println("string is a rotation");
            } else {
                System.out.println("string is not a rotation");
            }
        } else {
            System.out.println("String length mismatch..not a rotation!!");
        }
    }

}

/**
 * <p><b>
 * a java program to check whether two strings are anagram or not?
 * Two strings are called anagrams if they contain same set of characters but in different order. 
 * For example, “Dormitory – Dirty Room”, “keep – peek”
 * 
 * Total time compexity then is O(n/2) + O(n/2) = O(n) where n is the number of letters in both strings. 
 * Because every call to charAt() method contains internall check for ArrayOutOfBoundException.
 * its better to use charArray
 * </b></p>
 */
public class StringEx9 {

    static boolean isAnagram(String a, String b) {

     // test for invalid input   
     if( a == null || b == null || a.equals("") || b.equals("") )
         throw new IllegalArgumentException();

     // initial quick test for non-anagrams
     if ( a.length() != b.length() )
         return false;

     a = a.toLowerCase();
     b = b.toLowerCase();

     // populate a map with letters and frequencies of String b
     Map<Character, Integer> map = new HashMap<>();

     for (int k = 0; k < b.length(); k++){
          char letter = b.charAt(k);    

         if( ! map.containsKey(letter)){
             map.put( letter, 1 );
         } else {
             Integer frequency = map.get( letter );
             map.put( letter, ++frequency );
         }
     }

     // test each letter in String a against data in the map
     // return if letter is absent in the map or its  frequency is 0
     // otherwise decrease the frequency by 1

     for (int k = 0; k < a.length(); k++){
         char letter = a.charAt(k);

         if( ! map.containsKey( letter ) )
             return false;

         Integer frequency = map.get( letter );

          if( frequency == 0 )
             return false;
         else    
             map.put( letter, --frequency);
     }
     // if the code got that far it is an anagram
     return true;

    }
    
    public static void main(String[] args) {
        // TODO Auto-generated method stub

    }

}
