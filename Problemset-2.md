1 cow bull problem

2 public class Pattern_IPAddress {

 

    public static boolean isValidIP(String ipAddr){

         

        Pattern ptn = Pattern.compile("^(\\d{1,3})\\.(\\d{1,3})\\.(\\d{1,3})\\.(\\d{1,3})$");
        
        Matcher mtch = ptn.matcher(ipAddr);

        return mtch.find();

    }

 

    public static void main(String a[]){

        System.out.println("256.23.45.12 is valid? "+Pattern_IPAddress.isValidIP("256.23.45.12"));

        System.out.println("i.am.valid.ip is valid? "+Pattern_IPAddress.isValidIP(" . . . "));

        System.out.println("10.23.45 is valid? "+Pattern_IPAddress.isValidIP("10.23.45"));

    }
}

