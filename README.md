import java.util.Scanner;
class check
{
    public static void main(String[] args) {
        int a;
       Scanner sc = new Scanner(System.in); 
        System.out.println("Enter Number To Check");
a=sc.nextInt();
if(a%2==0)
System.out.println("Even");
else
System.out.println("Odd");
    }
}
